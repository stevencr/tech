---
title: "DNS Is a Cache of Answers, Failures and Uncertainty"
slug: "dns-is-a-cache-of-answers-failures-and-uncertainty"
subtitle: "Trace recursive resolution, negative caching, failure suppression and stale answers to understand why DNS changes can appear inconsistent—and why outages can outlive the incident that caused them."
category: "Networking & Distributed Systems"
description: "A senior-level deep dive into DNS resolver behaviour: delegation, RRset caching, NXDOMAIN versus NODATA, negative TTLs, SERVFAIL caching, serve-stale, DNSSEC denial proofs, cache stampedes and practical diagnostics."
date: "2027-01-03"
readingTime: 24
tags: [dns, networking, caching, distributed-systems, dnssec, reliability, operations]
---

# DNS Is a Cache of Answers, Failures and Uncertainty

A service has moved to a new address. The authoritative zone has been updated. Some clients reach the new service, some still reach the old one, and a few report that the hostname does not exist at all.

The usual explanation is “DNS propagation”. That phrase is convenient, but it hides the machinery that matters.

DNS does not have one global cache, one global clock or one authoritative copy that every client consults on every lookup. A typical lookup crosses several independently operated caches and resolver layers. Each layer can hold different facts, with different expiration rules. Some facts are positive answers. Others are evidence that a name or record does not exist. More recent standards also require resolvers to remember certain failures to resolve, not merely successful answers.

That last point is especially interesting: **DNS caches not only data, but also the absence of data and the temporary inability to obtain data.**

This is a distributed-systems problem disguised as a naming protocol. It involves consistency windows, negative knowledge, failure suppression, stale reads, trust boundaries and load amplification.

We will follow a query from a stub resolver through a recursive resolver, inspect the different kinds of cache entries it can create, and finish with a practical diagnostic method for confusing DNS incidents.

## 1. A lookup is a chain of roles, not a single query

Applications usually do not perform iterative DNS resolution themselves. They ask a local stub resolver, often through the operating system's resolver API. The stub sends a query to a configured recursive resolver: perhaps one on the local network, a router, an enterprise resolver, an ISP, or a public DNS service.

The recursive resolver does the expensive work on the client's behalf. If it has a usable cached answer, it can respond immediately. Otherwise, it follows the DNS delegation hierarchy.

A simplified cold lookup for `api.example.com` looks like this:

1. Find a root server address from the resolver's root hints.
2. Ask a root server where to find the `.com` zone.
3. Ask a `.com` server where to find `example.com`.
4. Ask an authoritative server for the relevant record in `example.com`.
5. Cache the useful response material and return an answer to the client.

The real process is more nuanced. Referrals may include glue records; nameserver addresses may already be cached; the resolver may contact multiple authoritative servers; and it may ask for A and AAAA records independently or in parallel. DNS over TCP, UDP, and encrypted transports may be involved depending on the path.

The important distinction is between **iterative resolution** and **recursive service**:

- A recursive client asks a resolver to do the work and return a final answer.
- An iterative resolver follows referrals, choosing the next server to ask.
- An authoritative server serves data for zones for which it is responsible; it does not normally perform recursion for arbitrary names.

A recursive resolver is therefore a cache-backed distributed client of the DNS hierarchy. It is not simply a transparent relay.

## 2. The cache is not one map from hostname to IP address

A simplistic mental model says:

`hostname -> IP address, TTL`

That is insufficient for real DNS.

A resource record is identified by a name, type and class, and answers are grouped into resource record sets (RRsets). The resolver may cache A records, AAAA records, CNAMEs, NS records, DS records, DNSKEY records, SOA records and other data. Different records can have different TTLs.

Consider:

~~~text
api.example.com.  60  IN  A     192.0.2.10
api.example.com.  60  IN  A     192.0.2.11
api.example.com.  300 IN  AAAA  2001:db8::10
~~~

The A RRset and AAAA RRset have different lifetimes. A client that asks for A and another that asks for AAAA may observe different cache ages and refresh schedules.

A CNAME introduces another name into the resolution path:

~~~text
api.example.com.  300 IN CNAME edge.provider.net.
edge.provider.net. 30 IN A 198.51.100.20
~~~

The alias and the target address are separate pieces of cached data. Updating one does not necessarily invalidate the other in every cache. A resolver can have a still-valid CNAME and need to refresh the target address, or it can have an alias cached while the target is temporarily unavailable.

This is one reason a single “DNS TTL” in an application configuration does not describe the complete end-to-end lifetime of a resolution result.

### TTL is a cache-use lifetime, not a propagation timer

The TTL in a DNS resource record tells a caching resolver how long the record may be reused. It is not a command that pushes an update to clients when the timer expires.

When a record expires, a resolver may need to query upstream again. If the upstream server is slow or unavailable, the lookup can take longer or fail. Some resolvers may have stale-answer policies that permit use of expired data under defined failure conditions.

Also, the TTL returned to a client is commonly the remaining TTL, not necessarily the original value configured by the zone operator. A record that started with 300 seconds may be returned with 47 seconds remaining.

The practical consequence is that changing an authoritative TTL today does not rewrite copies already cached under the previous TTL. The old value controls how long those copies remain eligible for reuse.

## 3. Positive answers: cache the RRset, not a story about the hostname

Positive caching is the familiar case. The resolver obtains an answer containing one or more resource records and stores them until their TTLs expire.

But a resolver must preserve more than an address. It needs to understand the answer's scope and dependencies. A CNAME chain, delegation data, address records for nameservers and DNSSEC validation material can all affect later resolution.

Resolvers also need to avoid treating every record in a response as equally trustworthy. DNS responses have sections—answer, authority and additional—and the meaning of records in those sections differs. Bailiwick checking and other validation rules constrain which additional data can safely be accepted into a cache.

This is a security property as well as a correctness property. If arbitrary additional records could overwrite unrelated cache entries, a malicious or compromised authoritative server could poison data outside its authority.

### Cache keys and query dimensions

The question “does this hostname exist?” is often too imprecise. DNS queries include a QNAME, QTYPE and QCLASS. The existence of a name and the existence of a particular record type are not identical questions.

For example, a name can have an A record but no AAAA record. It exists, but it has no data for the requested type.

That distinction leads to two important negative responses.

## 4. NXDOMAIN and NODATA are not interchangeable

Two DNS responses are frequently collapsed into the phrase “not found”:

- **NXDOMAIN** says the queried name does not exist.
- **NODATA** says the name exists, but there is no record of the requested type.

Imagine these queries:

~~~bash
dig missing.example.com A
dig mail.example.com AAAA
~~~

The first may return NXDOMAIN if the name does not exist. The second may return NOERROR with an empty answer section and an SOA record in the authority section: the name exists, but no AAAA record is present.

Why does the distinction matter?

Because NXDOMAIN is generally negative knowledge about the name, while NODATA is negative knowledge about a name/type combination. If a resolver cached “this name does not exist” when the actual answer was only “this name has no AAAA record”, it could suppress valid A or MX lookups.

Negative caching is specified by RFC 2308. The negative response's lifetime is derived from the SOA record returned in the authority section. The effective negative TTL is based on the lesser of the SOA RR TTL and the SOA MINIMUM field, subject to resolver policy and limits.

A simplified example:

~~~text
example.com.  900 IN SOA ns1.example.com. hostmaster.example.com. (
                    2027010201 3600 900 1209600 120 )
~~~

If the SOA record's TTL is 900 seconds and MINIMUM is 120 seconds, the negative cache lifetime is 120 seconds.

This means a newly created name can remain invisible to a resolver for the duration of a previously cached NXDOMAIN response—even though the authoritative zone has already been updated.

### The operational trap: testing before deployment

Suppose a deployment pipeline performs a preflight lookup for:

~~~text
preview-481.example.com
~~~

The record has not been created yet, so the recursive resolver caches NXDOMAIN. The deployment then creates the record immediately. The same resolver can continue returning NXDOMAIN until its negative cache entry expires.

Nothing is wrong with the authoritative zone. The client is receiving a valid cached answer to a previous state of the world.

This is a good reason to avoid using a public recursive resolver as a real-time deployment coordination mechanism. If a workflow needs to know that a record is ready, use an authoritative control-plane API or an explicit readiness check with well-defined semantics.

## 5. DNS caches failures too

Negative answers are not the only kind of negative knowledge.

There is a third category: the resolver could not determine whether the data exists.

Examples include:

- an authoritative server times out;
- a network path is unreachable;
- a delegation is broken;
- all reachable authoritative servers return an error;
- DNSSEC validation fails;
- a required dependency cannot be resolved.

Historically, caching of some resolution failures was optional. That created a nasty feedback loop. If an authoritative server became unreachable, recursive resolvers could repeatedly retry it. Many clients doing the same thing could amplify a small outage into a large query storm.

RFC 9520, published in December 2023, updates the DNS negative-caching rules. It requires caching of DNS resolution failures and DNSSEC validation failures, and broadens restrictions on aggressive re-querying of failed ancestor zones.

This is a subtle but important design decision: a resolver can remember that a resolution attempt failed, so it does not immediately repeat the same expensive work for every client.

The cache entry is not claiming that the name does not exist. It is recording a temporary inability to obtain a trustworthy answer.

### Why failure caching is a resilience feature

Imagine a recursive resolver serves 50,000 clients. A popular hostname is delegated to an authoritative provider that becomes unreachable.

Without failure suppression, thousands of client requests can each trigger fresh upstream attempts. The resolver's work increases precisely when its dependencies are least able to respond.

With failure caching, the resolver can suppress repeated attempts for a period, returning an error to clients without hammering the failed dependency on every request.

This is analogous to a circuit breaker, but it is not the same abstraction:

- A circuit breaker usually tracks a dependency or operation and applies application-defined open/half-open behaviour.
- DNS failure caching follows resolver rules and caches resolution outcomes in the DNS resolution process.
- Both reduce load during failure, but their keys, timers, scopes and recovery semantics differ.

It is also not a guarantee that every client sees the same error. Different recursive resolvers may have different cache state, upstream paths and timing.

### SERVFAIL is not NXDOMAIN

SERVFAIL means the server failed to complete the query successfully. It does not mean the queried name does not exist.

A common diagnostic mistake is to see SERVFAIL and immediately change the record. The failure may be caused by DNSSEC validation, a broken delegation, unreachable authoritative servers or a resolver-side problem.

Likewise, a timeout from a client is not itself a DNS response code. It can mean the client did not receive a response at all. The resolver may be retrying upstream, the network may be dropping packets, or a firewall may be interfering.

Preserve these distinctions when logging and alerting. “Name not found”, “resolver failed” and “no response” point to different layers.

## 6. DNSSEC adds authenticated denial, not just signed positive answers

DNSSEC is often described as a way to sign DNS records. That is true, but incomplete.

A validating resolver needs to authenticate not only positive data, but also claims that data does not exist. Otherwise an attacker could forge a negative response and make a real service disappear.

DNSSEC uses authenticated denial-of-existence mechanisms such as NSEC and NSEC3. These records allow a validating resolver to establish that a queried name or record type is absent, according to the zone's signed data.

This introduces another layer of cacheable information. A resolver may use validated denial proofs to synthesize certain negative answers without asking the authoritative server again. RFC 8198 describes aggressive use of DNSSEC-validated cache.

The result is a powerful optimisation: one authenticated denial proof can sometimes answer queries for other names or types within the proven range.

It also makes negative caching more interesting. A newly created name may remain hidden not only because an explicit NXDOMAIN response was cached, but because a still-valid denial proof can be reused.

### DNSSEC failure caching

If a resolver cannot validate a response, it may return SERVFAIL rather than pass potentially forged data to the client. RFC 9520 requires caching of DNSSEC validation failures.

This can make a DNSSEC misconfiguration appear persistent after the underlying issue is corrected. The resolver may have cached the failure and will not necessarily retry immediately.

When debugging DNSSEC, distinguish:

- a genuinely missing record;
- an invalid signature;
- an expired signature;
- a missing or incorrect DS/DNSKEY chain;
- a resolver that has cached a previous validation failure.

Useful commands include:

~~~bash
dig +dnssec www.example.com A
dig +cdflag www.example.com A
delv www.example.com
~~~

The checking-disabled flag can help isolate validation behaviour, but it does not prove that the data is safe. It asks the resolver to return data without its normal checking behaviour. Treat it as a diagnostic comparison, not a production workaround.

## 7. Serve-stale: when an expired answer is better than no answer

Traditional TTL thinking says that once a record expires, it must no longer be used. RFC 8767 defines a resilience mechanism called serve-stale.

If a recursive resolver cannot refresh an expired record because authoritative servers are unavailable, it may return the stale data under the RFC's conditions and policy.

The intuition is straightforward: if a service's address has not changed, returning yesterday's address may be better than failing every lookup because the authoritative DNS provider is temporarily unreachable.

But stale data is not automatically correct. The address might have changed precisely because the old service was unhealthy or compromised. Serve-stale trades freshness for availability.

A resolver implementing serve-stale needs to distinguish a normal cache hit from an expired entry that may be served only under exceptional refresh-failure conditions. It also needs to manage refresh attempts, stale-answer TTLs and limits on how long data can remain usable beyond its original lifetime.

RFC 8767 recommends a short TTL when serving stale data (30 seconds is the recommended value) and discusses a suggested upper cap for stale retention. Actual behaviour depends on resolver implementation and configuration.

### Stale answers and deployment strategy

Consider a migration:

1. Old address: 192.0.2.10
2. New address: 192.0.2.20
3. DNS is updated.
4. The old service is shut down.
5. Some recursive resolver cannot refresh the record and serves stale data.

Clients using that resolver may still receive the old address. Lowering the TTL immediately before the migration does not invalidate copies that were cached under the previous TTL.

A safer migration usually keeps the old endpoint operational during the expected cache lifetime, uses overlapping service availability, and validates from multiple recursive resolvers. DNS should not be treated as an instantaneous traffic switch.

## 8. Cache stampedes, query coalescing and expiry synchronisation

DNS caching also has a performance problem familiar from application caches.

Suppose a very popular RRset expires. Thousands of clients query the same name at approximately the same time. If the resolver does not coordinate refreshes, it may send many duplicate upstream queries.

Recursive resolvers commonly implement some form of query coalescing or fetch sharing: one upstream lookup is performed while multiple client requests wait for the result. The exact mechanism is implementation-specific.

This is analogous to single-flight patterns in application services.

But there is a wider operational issue: TTLs can synchronise expiry. If a deployment publishes a large number of records with identical TTLs, caches that learned them at similar times may refresh them together.

At scale, this can create periodic load spikes on authoritative infrastructure.

Potential mitigations include:

- choosing TTLs based on the expected update and query profile;
- avoiding unnecessary mass changes to records;
- using authoritative infrastructure sized for refresh bursts;
- monitoring query rates and cache hit ratios;
- understanding resolver query coalescing and prefetch behaviour;
- avoiding assumptions that all recursive resolvers refresh at the same time.

Do not randomly jitter authoritative TTL values without understanding the DNS semantics and provider support. Resolver-side prefetch, serve-stale and cache policy are implementation choices; authoritative TTLs are protocol data.

## 9. The same DNS name can have different answers at different layers

A real application may encounter several resolver caches:

1. Application-level DNS cache.
2. Runtime or language resolver behaviour.
3. Operating-system stub resolver.
4. Local network or enterprise recursive resolver.
5. ISP or public recursive resolver.
6. Authoritative server infrastructure.

Not every application uses every layer, and some runtimes call operating-system resolver APIs while others implement DNS clients directly.

For example, a browser may maintain its own host-resolution cache. A Node.js application using the operating system's resolver APIs can behave differently from code using a DNS packet library directly. A connection pool can keep an existing TCP connection alive even after DNS has changed.

This creates a debugging trap: the DNS query may now return the new address, but the application continues using an established connection to the old endpoint.

DNS controls name-to-address resolution. It does not retroactively move existing sockets.

### Resolver caches versus connection pools

A DNS TTL does not generally mean that an HTTP client must close an established connection when the TTL expires. A keep-alive connection is already connected to a peer address. The client may reuse it according to its connection-pool policy.

Similarly, a load balancer or service mesh may have its own endpoint discovery and refresh mechanism.

When a deployment appears stuck on an old server, investigate both DNS and connection reuse. The stale component may not be DNS at all.

## 10. A practical diagnostic lab

The goal is to identify which layer is answering, what kind of answer it is, and whether the issue is positive caching, negative caching or a resolution failure.

### Step 1: Compare recursive resolvers

~~~bash
dig api.example.com A
dig @1.1.1.1 api.example.com A
dig @8.8.8.8 api.example.com A
~~~

Different answers do not automatically indicate a broken authoritative zone. The resolvers may have different cache ages, policies or paths.

### Step 2: Ask an authoritative server directly

First identify the authoritative nameservers:

~~~bash
dig example.com NS
~~~

Then query one directly:

~~~bash
dig @ns1.example.com api.example.com A +norecurse
~~~

The `+norecurse` option requests an authoritative response without asking that server to perform recursion. Verify the response's AA flag and make sure you are querying a server authoritative for the relevant zone.

This comparison separates authoritative zone state from recursive cache state.

### Step 3: Inspect negative answers

~~~bash
dig missing.example.com A
dig missing.example.com A +noall +answer +authority
~~~

Look for the SOA record in the authority section. Its TTL and MINIMUM field help explain the negative cache lifetime.

For NODATA, query a record type that the name does not have:

~~~bash
dig existing.example.com TXT
dig existing.example.com AAAA
~~~

An empty answer with NOERROR is not the same as NXDOMAIN.

### Step 4: Separate SERVFAIL from timeout

~~~bash
dig broken.example.com A +time=2 +tries=1
dig broken.example.com A +tcp +time=2 +tries=1
~~~

A UDP failure and a TCP failure can point to different network or server behaviour. A timeout is not a response code. Record the resolver address, transport, response status and timing.

### Step 5: Investigate DNSSEC

~~~bash
dig +dnssec signed.example.com A
delv signed.example.com
~~~

Compare the normal validating result with a diagnostic query using checking disabled only when you understand the implications:

~~~bash
dig +cdflag signed.example.com A
~~~

If checking-disabled returns data but the normal query returns SERVFAIL, investigate the DNSSEC chain rather than assuming the name is missing.

### Step 6: Watch the TTL change

Run the same query repeatedly:

~~~bash
watch -n 2 'dig +noall +answer api.example.com A'
~~~

A decreasing TTL suggests a cache is serving an existing RRset. A reset or changed answer suggests a refresh or a different cache path. This is a useful clue, not a complete trace of every resolver between the client and the authority.

## 11. Production design: DNS is not a control plane

DNS is excellent at distributing naming information with caching and delegation. It is not a strongly consistent service registry.

A design that depends on immediate global visibility after changing a record is fragile. The protocol deliberately permits caches to reuse data for a period, and modern resolver resilience features may extend availability by serving stale data or suppressing repeated failures.

For deployments, prefer patterns that tolerate overlap:

- Keep old and new endpoints available during the transition.
- Use health-aware load balancers or service discovery for rapid endpoint changes.
- Reduce TTLs ahead of a planned migration, not at the last minute.
- Do not assume a resolver's cache can be flushed by changing authoritative data.
- Monitor authoritative state and recursive observations separately.
- Make clients resilient to temporary resolution failures.
- Understand application DNS caches and connection-pool lifetimes.
- Treat DNSSEC validation errors as security and availability incidents, not merely record typos.

If an application requires a hard guarantee that a configuration change is visible before a workflow proceeds, use an explicit control-plane API and acknowledgement. DNS can distribute the resulting endpoint, but it should not be the only coordination primitive.

## 12. Common misconceptions

**“DNS propagation means servers are copying the new record around.”**  
There is no single global propagation event. Independent caches refresh according to their own state and TTLs.

**“NXDOMAIN and no A record mean the same thing.”**  
NXDOMAIN says the name does not exist. NODATA says the name exists but lacks the requested record type.

**“SERVFAIL means the domain does not exist.”**  
No. It means the resolver could not complete the query successfully. The cause may be upstream availability, delegation or DNSSEC validation.

**“When a TTL reaches zero, the service changes immediately.”**  
No. The cache entry becomes ineligible for ordinary reuse. The next query must refresh or follow a stale-answer policy.

**“A DNS TTL controls existing TCP connections.”**  
No. DNS resolution and socket lifetime are separate concerns.

**“Negative caching is always bad.”**  
No. It prevents repeated expensive queries for names and records that are absent, and failure caching reduces load during outages.

**“Serve-stale is simply ignoring TTLs.”**  
No. It is a defined resilience behaviour used under refresh-failure conditions, with specific constraints and resolver policy.

## 13. The deeper connection: caches store knowledge, not just values

Application developers often model a cache as a map of keys to values with expiration timestamps. Distributed systems need a richer model.

A cache may store:

- a value that was observed;
- a verified absence of a value;
- a temporary inability to obtain a value;
- a stale value retained to preserve availability;
- metadata describing how much trust to place in the result.

DNS makes these distinctions explicit. NXDOMAIN is not the same as NODATA. Neither is the same as SERVFAIL. A stale positive answer is not a fresh positive answer. A DNSSEC denial proof is not merely an empty response.

This is closely related to negative caching in databases, HTTP caching, service discovery and distributed configuration systems. In each case, the system must decide whether it knows something is absent, whether it simply cannot reach the source, and whether old information is better than no information.

The hardest cache bugs often come from collapsing these states into a single null value or generic error. Once the distinction is lost, retry logic, observability and recovery behaviour become much harder to reason about.

DNS has been operating this way for decades. Its lessons are broadly useful: cache semantics are part of the protocol, failure states need explicit treatment, and availability often requires carefully bounded use of old knowledge.

## Further reading

- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034.html)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035.html)
- [RFC 2308 — Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308.html)
- [RFC 8767 — Serving Stale Data to Improve DNS Resiliency](https://www.rfc-editor.org/rfc/rfc8767.html)
- [RFC 8198 — Aggressive Use of DNSSEC-Validated Cache](https://www.rfc-editor.org/rfc/rfc8198.html)
- [RFC 9520 — Negative Caching of DNS Resolution Failures](https://www.rfc-editor.org/rfc/rfc9520.html)
- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/)

---

**The takeaway:** DNS is not just a cache of IP addresses. It is a distributed cache of positive data, authenticated absence and resolution failures, with carefully defined rules for expiry and resilience. When a hostname behaves inconsistently, identify which kind of knowledge is cached, at which resolver layer, before changing the authoritative record.
