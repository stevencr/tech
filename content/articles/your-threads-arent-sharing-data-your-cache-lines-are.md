---
title: "Your Threads Aren't Sharing Data. Your Cache Lines Are."
slug: "your-threads-arent-sharing-data-your-cache-lines-are"
subtitle: "False sharing explains how independent counters can fight over the same cache line—and why adding padding can outperform a cleverer algorithm."
category: "Computer Architecture"
description: "A senior-level investigation of cache coherence, false sharing, cache-line ownership, perf c2c, data layout, per-thread aggregation and the trade-offs behind padding."
date: "2027-01-01"
readingTime: 23
tags: [computer-architecture, concurrency, performance, cpu-cache, linux, profiling]
---

# Your Threads Aren't Sharing Data. Your Cache Lines Are.

Imagine a perfectly reasonable piece of parallel code. You divide a workload between eight worker threads. Each thread owns its own counter. There is no lock, no atomic increment, no shared queue and no reason for one worker to inspect another worker's state.

The serial version takes 800 ms. The parallel version takes 1.4 seconds.

You profile it. The workers are busy. There is no obvious lock convoy, no allocator storm and no I/O bottleneck. The counters are independent, so how can they be contended?

The answer may be that the CPU does not move individual variables between caches. It maintains coherence at the granularity of cache lines. If two independent counters occupy different words in the same line, writes by one core can invalidate the other core's cached copy. The source code says the data is private; the coherence protocol sees a shared line.

This is **false sharing**: logically independent data accidentally shares a hardware coherence unit.

It is a useful reminder that concurrency performance is not determined only by algorithms, locks and memory ordering. Physical data layout is part of the algorithm once multiple cores are involved.

This deep dive builds the mental model from cache lines and coherence states, then works through a reproducible experiment, Linux profiling, language-level layout controls and the costs of fixing it.

## 1. The unit of coherence is not your variable

Modern processors have multiple cache levels. Each core typically has private L1 and L2 caches, while some or all cores share a larger last-level cache. The exact topology varies by processor, but the important point is that a core can hold a local copy of memory while it executes loads and stores.

Caches operate on **cache lines**, not on individual C fields, Java fields or Rust struct members. A common line size on contemporary x86-64 systems is 64 bytes, but software should not treat that as a universal architectural constant. The coherency granule is a property of the target system.

Consider two counters:

```c
struct Counters {
    uint64_t requests;
    uint64_t errors;
};
```

If the structure begins at a cache-line boundary, both eight-byte fields fit inside the same 64-byte line. Suppose CPU 0 repeatedly increments `requests` and CPU 1 repeatedly increments `errors`.

Neither thread reads the other's counter. At the language level, these are distinct memory locations. But each store needs the cache line in a writable state. The coherence protocol must ensure that another core does not retain a stale copy of that line.

The line—not the field—is the unit whose ownership is transferred or invalidated.

### True sharing versus false sharing

These two cases look similar in a profiler but are different problems:

| Pattern | What is shared? | Typical remedy |
|---|---|---|
| True sharing | The same memory location is read or written by multiple cores | Change ownership, reduce synchronisation, shard or redesign the algorithm |
| False sharing | Different locations in one coherence line are written by different cores | Change data placement or access patterns |

Padding can fix false sharing. It cannot make a genuinely shared queue or reference count stop being shared.

The distinction matters because the wrong fix can increase memory use without removing the actual bottleneck.

## 2. A coherence protocol is a distributed ownership protocol

The MESI family of protocols is a useful conceptual model. Implementations vary and modern systems may use extensions such as MOESI, directory-based tracking or proprietary variants, but the states help explain the traffic.

A cache line can be thought of as being in one of four states:

- **Modified (M):** this cache has the only valid copy and it is dirty.
- **Exclusive (E):** this cache has the only copy, but it is clean.
- **Shared (S):** multiple caches may hold clean copies.
- **Invalid (I):** this cache's copy is not valid.

A core that wants to write a line must obtain exclusive write ownership. If another core has a copy, that copy must be invalidated or otherwise reconciled by the coherence mechanism.

Take two cores, A and B, writing different counters in the same line:

1. A obtains the line for writing and increments its counter.
2. B requests write ownership for its counter.
3. A's copy is invalidated or ownership is transferred.
4. B writes its counter.
5. A needs the line again and requests ownership back.
6. The process repeats.

The cores are not fighting over the counter values. They are fighting over the right to modify the cache line that contains them.

This can produce cache-to-cache transfers and invalidation traffic even though the application has no logical data dependency between the counters.

### Why memory bandwidth is not the right first explanation

It is tempting to describe false sharing as repeatedly writing the same data to RAM. That is usually misleading.

Coherence traffic often happens between caches, and a line can bounce between cores without every write going all the way to DRAM. The cost is ownership movement, latency and disruption of local cache residency—not simply the number of bytes written to main memory.

This is why a workload can show poor scaling while DRAM bandwidth remains far below its theoretical maximum.

## 3. The deceptively innocent counter benchmark

A minimal benchmark can demonstrate the effect. It must be designed carefully: an unpadded version should put independently updated counters close together, while a padded version should give each worker a separate aligned region.

The following C++ example uses one counter per worker and a fixed amount of work. It is intentionally simple; a real benchmark should pin threads, repeat trials, control frequency scaling and measure more than one machine.

```cpp
#include <cstdint>
#include <iostream>
#include <thread>
#include <vector>
#include <chrono>

constexpr std::size_t workers = 8;
constexpr std::uint64_t iterations = 200'000'000;

struct CompactCounter {
    std::uint64_t value = 0;
};

struct alignas(64) PaddedCounter {
    std::uint64_t value = 0;
};

template <typename Counter>
double run() {
    std::vector<Counter> counters(workers);
    std::vector<std::thread> threads;

    const auto start = std::chrono::steady_clock::now();

    for (std::size_t i = 0; i < workers; ++i) {
        threads.emplace_back([&, i] {
            for (std::uint64_t n = 0; n < iterations; ++n) {
                ++counters[i].value;
            }
        });
    }

    for (auto& thread : threads) {
        thread.join();
    }

    const auto elapsed = std::chrono::steady_clock::now() - start;
    std::uint64_t total = 0;
    for (const auto& counter : counters) {
        total += counter.value;
    }

    std::cout << "total=" << total << '\n';
    return std::chrono::duration<double>(elapsed).count();
}

int main() {
    std::cout << "compact: " << run<CompactCounter>() << "s\n";
    std::cout << "padded:  " << run<PaddedCounter>() << "s\n";
}
```

The compact counters are eight bytes each. Several will normally occupy the same line. The padded type has 64-byte alignment, so each element begins at a cache-line boundary and has a size rounded up to a multiple of its alignment.

Do not expect a particular speedup. Depending on the CPU, compiler, scheduler, thread placement, memory allocator and benchmark details, the difference may be dramatic, small or absent. If the workers run on one physical core, if the compiler keeps the values in registers, or if the test is too short, the expected effect may disappear.

The point is not to produce a magic benchmark number. It is to create a hypothesis that can be tested with hardware evidence.

### A subtle benchmark trap: the compiler may remove the traffic

If a worker increments a local variable and stores it once at the end, the compiler may keep the counter in a register for the entire loop. That is excellent optimisation, but it means the benchmark no longer exercises repeated writes to the shared cache line.

The example above makes each counter address visible to a separate thread. Still, inspect the generated code and use a benchmark that reflects the access pattern you actually care about. Avoid adding `volatile` as a reflex: it changes compiler behaviour, does not create inter-thread synchronisation and is not a general substitute for atomics.

For production diagnosis, profile the application rather than assuming a synthetic benchmark maps perfectly to its workload.

## 4. Why atomics can make it worse—or be irrelevant

A common version of the problem is a collection of per-thread atomic counters:

```cpp
struct Metrics {
    std::atomic<std::uint64_t> requests;
    std::atomic<std::uint64_t> failures;
};
```

Atomics guarantee particular ordering and indivisibility properties for accesses to each atomic object. They do not promise that separate atomic objects occupy separate cache lines.

If different cores frequently update different members in the same line, the line can still bounce between them. The atomic operation may be locally uncontended at the variable level while the cache line is highly contended at the hardware level.

There are two costs to distinguish:

1. **Atomic-operation cost:** the instruction and memory-ordering semantics required for the atomic access.
2. **Coherence cost:** obtaining ownership of the line and invalidating other copies.

Replacing an atomic with a plain integer is not a valid false-sharing fix if multiple threads still access the same object without synchronisation. That would introduce a data race in C++.

A better approach is often to keep a non-atomic counter private to one worker, then aggregate after the workers finish. If live observation is required, use a design that makes the update and observation semantics explicit.

## 5. Layout is a performance contract

The classic mitigation is to separate frequently-written values so that different workers do not write the same cache line.

In C++, `alignas` can express an alignment requirement:

```cpp
struct alignas(64) WorkerMetrics {
    std::uint64_t requests = 0;
    std::uint64_t failures = 0;
};
```

When an array of `WorkerMetrics` is allocated, each element's alignment and size ensure that adjacent elements do not overlap the same 64-byte line, assuming the target's relevant coherence granule is 64 bytes.

But be precise about what this does:

- It aligns the start of each object.
- The object's size is rounded up to satisfy its alignment.
- It does not automatically isolate every member inside the object.
- It does not prove that 64 bytes is correct for every processor.
- It can increase memory footprint and cache/TLB pressure.

If two fields inside one worker's object are written by two different cores, aligning the outer object does not solve that internal sharing. The layout must reflect actual ownership.

### C++ standard library support

C++17 introduced `std::hardware_destructive_interference_size`, intended as a minimum separation to avoid destructive interference between concurrently accessed objects. It can be used as an alignment hint:

```cpp
#include <new>
#include <cstdint>

struct alignas(std::hardware_destructive_interference_size) Shard {
    std::uint64_t count = 0;
};
```

Treat this as a platform/compiler-provided hint, not a universal physical truth. Its value can be implementation-defined, and ABI implications matter if it appears in public types or across separately compiled components.

For a private performance-sensitive structure, it can be useful. For a cross-platform library ABI, changing alignment can affect object size, layout and binary compatibility.

### Rust

Rust exposes the same concept with `#[repr(align(N))]`:

```rust
#[repr(align(64))]
struct PaddedCounter {
    value: u64,
}
```

This is a representation guarantee for the type's alignment, not a guarantee that all machines use 64-byte coherence lines. As in C++, measure the target hardware and be careful when a type crosses FFI boundaries.

### Java and managed runtimes

Managed runtimes make physical layout less directly controllable. The JVM may reorder fields, add headers and choose object placement. Some runtimes have provided mechanisms such as `@Contended` to separate hot fields, but availability and configuration depend on the JVM and runtime flags.

The general principle still applies: reason about the physical layout that the runtime produces, not merely the source declaration. Use runtime-specific diagnostics and benchmarks before assuming a particular field arrangement.

## 6. Padding is not free

Padding is easy to add and easy to overuse.

Suppose a system has 200,000 worker-local counters. Expanding each from 8 bytes to 64 bytes increases the raw counter storage from about 1.6 MB to 12.8 MB. That is not catastrophic in every system, but it changes cache residency and memory traffic.

More padding can mean:

- more cache lines touched when aggregating counters;
- more TLB entries for large arrays;
- higher memory consumption;
- more pressure on allocator metadata and page placement;
- worse locality when fields are usually read together.

The goal is not to make every object cache-line-sized. It is to isolate independently-written hot data when measurements show that line sharing is harmful.

A good compromise is often **shard locally, aggregate occasionally**. Each worker updates a private counter, and a reader sums the counters at an appropriate interval. This trades exact instantaneous global values for much lower write contention.

## 7. Per-thread data: change the ownership model

Padding addresses physical placement. A broader fix is to change who owns the data.

Instead of a global counter updated by every worker:

```cpp
std::atomic<std::uint64_t> total_requests{0};

// Every worker:
total_requests.fetch_add(1, std::memory_order_relaxed);
```

use one local counter per worker:

```cpp
struct alignas(64) WorkerCounter {
    std::uint64_t value = 0;
};

std::vector<WorkerCounter> counters(worker_count);

// Worker i:
++counters[i].value;
```

Then aggregate:

```cpp
std::uint64_t total = 0;
for (const auto& counter : counters) {
    total += counter.value;
}
```

This changes the hot path from many writers contending on one shared location to one writer per shard. It also avoids atomic instructions in the hot loop, provided the ownership and read phases are correctly synchronised.

However, a continuously-running reader introduces a new question: how can it safely read counters while workers update them? A plain non-atomic read racing with a write is undefined behaviour in C++. Use an appropriate atomic representation, a snapshot protocol, a lock, or a phase boundary. A performance optimisation must preserve the memory model.

For high-throughput telemetry, slightly stale aggregated metrics are often acceptable. For financial balances, inventory or correctness-critical state, they usually are not.

## 8. Find it with perf c2c, not guesswork

Linux provides a particularly useful tool: `perf c2c`, which analyses cache-to-cache transfers and HITM activity (modified lines observed by another core).

A typical workflow is:

```bash
# Record cache-to-cache activity while running the workload
sudo perf c2c record -ag -- ./your-program --workload

# Inspect the hottest contended cache lines
sudo perf c2c report
```

The exact events and support depend on the CPU, kernel, perf build and permissions. On some platforms, hardware sampling support is limited or unavailable.

Look for cache lines with substantial HITM activity. The report can show which processes, threads and instruction addresses are accessing a line. It is especially interesting when different threads access different offsets within that same line.

That is the signature that distinguishes false sharing from true sharing: separate data members, same physical line, concurrent writes.

### Map the line back to a structure

Use `pahole` to inspect C/C++ structure layouts when debug information is available:

```bash
pahole -C WorkerMetrics ./your-program
```

This can show member offsets, padding and total structure size. Combine the offsets with the cache-line address and access locations reported by `perf c2c`.

For inlined code or optimised binaries, use debug symbols and `addr2line` to map instruction addresses back to source:

```bash
addr2line -e ./your-program -f -C 0xADDRESS
```

Do not treat a high HITM count as automatic proof that padding is the answer. It is evidence of cache-line contention. The line may contain truly shared state, a lock, a reference count or several unrelated fields. Read the access map and call stacks.

## 9. A practical investigation sequence

When a parallel workload scales badly, use a sequence that rules out simpler causes:

1. **Establish a baseline.** Measure throughput and latency at one, two, four and more workers. Record CPU model, topology, affinity and compiler/runtime version.
2. **Check the algorithm.** Look for locks, atomics, queues, allocators and global counters. False sharing is not the only source of coherence traffic.
3. **Inspect CPU utilisation.** Low utilisation may indicate blocking or scheduling. High utilisation with poor scaling may indicate contention, bandwidth limits or instruction cost.
4. **Profile hot code.** Use `perf record` and `perf report` to identify where time is spent.
5. **Inspect cache-line contention.** Use `perf c2c` when supported.
6. **Map addresses to data.** Use debug symbols, `pahole` and source-level access patterns.
7. **Change one thing.** Separate the suspected fields or introduce per-worker shards.
8. **Repeat under the same conditions.** Compare multiple runs and include the aggregation cost.
9. **Test realistic scale.** A microbenchmark improvement can disappear in a full application where another bottleneck dominates.

Pinning threads can make experiments more repeatable, but it can also hide scheduler behaviour that matters in production. Test both controlled placement and realistic deployment conditions.

## 10. Common misconceptions

### "The variables are different, so there cannot be contention."

They are different language-level objects, but the coherence protocol operates on a larger granule. Distinct addresses can still share ownership traffic.

### "A cache miss means DRAM was accessed."

Not necessarily. A request may be satisfied by another core's cache. Cache-to-cache transfers are often central to false sharing.

### "All cache lines are 64 bytes."

That is common, not universal. Treat line size as target-specific and use platform facilities or measured hardware information where portability matters.

### "Just add volatile."

`volatile` is not a thread-synchronisation primitive in C++. It does not establish a happens-before relationship or make a data race safe.

### "Padding always makes things faster."

Padding increases footprint and may harm locality. Only isolate hot independently-written data when the profile justifies it.

### "False sharing is only a C++ problem."

It is a hardware-level phenomenon. It can affect C, C++, Rust, Java, Go, .NET, native extensions and managed runtimes whenever concurrent workers touch data placed on the same coherence line.

## 11. The wider lesson: data layout is part of concurrency design

Most concurrency discussions start with ownership, synchronisation and ordering. Those are essential, but they are not the whole story.

At the language level, two workers can own separate variables. At the operating-system level, they can be scheduled on separate CPUs. At the hardware level, their writes can still compete for one cache line.

This is a useful example of a broader systems principle: **abstraction boundaries do not erase the costs of the layer beneath them**.

A database row lock can hide page-level contention. A container memory limit can hide page-cache accounting. A JavaScript object can hide its engine-specific shape. And two independent counters can hide a shared cache-coherence unit.

The practical response is not to write cache-line-aware code everywhere. It is to know when the abstraction leaks, recognise the evidence and choose the narrowest intervention that fixes the measured problem.

## Further reading

- [Linux kernel documentation: False Sharing](https://www.kernel.org/doc/html/latest/kernel-hacking/false-sharing.html) — pitfalls, mitigation and `perf c2c` examples.
- [Linux perf-c2c manual](https://man7.org/linux/man-pages/man1/perf-c2c.1.html) — supported analysis workflow and hardware considerations.
- [Intel 64 and IA-32 Architectures Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — cache hierarchy, coherence and optimisation guidance.
- [Red Hat: Detecting false sharing](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/monitoring_and_managing_system_status_and_performance/detecting-false-sharing) — practical use of cache-to-cache analysis.
- [C++ reference: hardware interference sizes](https://en.cppreference.com/w/cpp/thread/hardware_destructive_interference_size) — the standard library's interference-size constants.

The best fix for false sharing is often surprisingly boring: put the right bytes on different lines. But knowing which bytes, which lines and whether the change is worth its cost is the real engineering work.
