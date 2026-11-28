---
title: "The Memory Limit Is Not a Heap Limit"
slug: "the-memory-limit-is-not-a-heap-limit"
subtitle: "A container's memory budget includes page cache, tmpfs, kernel memory and anonymous allocations. Follow cgroup v2 reclaim, throttling, OOM and PSI to understand why a healthy heap can still be killed."
category: "Docker & Linux Internals"
description: "A senior-level deep dive into Linux cgroup v2 memory accounting: what containers are charged for, how reclaim and OOM work, why RSS and heap metrics disagree, and how to diagnose pressure with memory.stat, memory.events and PSI."
date: "2026-11-29"
readingTime: 25
tags: [docker, linux, cgroups, memory, containers, oom, psi, kubernetes]
---

A service has a 512 MiB container limit. Its runtime reports a heap of 190 MiB. The process RSS is around 330 MiB. The host has several gigabytes free. Then the container is killed.

The first reaction is often that the runtime's memory limit is wrong, or that the kernel has somehow ignored the host's available RAM. Neither explanation is necessary. The container may have reached its own memory boundary because the kernel is accounting for much more than the language heap.

A container does not receive a private slice of physical RAM. It is a set of processes running on the host kernel, grouped by a **control group** (cgroup). The memory controller accounts for a workload's memory charges and applies reclaim, protection and limit policies to that group. Those charges include anonymous allocations, filesystem cache, tmpfs, and several kinds of kernel memory.

That leads to a more useful mental model:

> A container memory limit is a policy over a cgroup's memory footprint, not a ceiling on the objects managed by its language runtime.

Once that distinction is clear, a lot of otherwise confusing behaviour becomes predictable: why writing a file can push a container towards OOM, why a small heap can coexist with a large cgroup charge, why a process can be throttled before it is killed, and why Kubernetes memory metrics can disagree with the number in `memory.current`.

This article follows the accounting and reclaim path in Linux cgroup v2, then connects it to Docker, Kubernetes and managed runtimes.

## 1. The boundary is a cgroup, not a virtual machine

A container is not a small virtual machine. It does not normally have its own kernel or a separate physical memory pool. Its processes share the host kernel, and the runtime assembles an isolated process environment using several Linux mechanisms.

Namespaces change what processes can see: PID namespaces provide a separate process-ID view, mount namespaces provide a separate mount tree, and network namespaces provide a separate network stack view. Cgroups answer a different question: **which processes belong to this workload, and how should the kernel account for or constrain their resource consumption?**

The cgroup hierarchy is a tree. Every process belongs to one cgroup at a time, and controllers apply policies down the hierarchy. A limit on a parent cannot be escaped by creating a child cgroup with a larger limit. A parent can account for the combined usage of its descendants.

With cgroup v2, the controllers share a unified hierarchy mounted at `/sys/fs/cgroup`. This is different from the older cgroup v1 arrangement, where controllers could be mounted in separate hierarchies and used different file names. Modern Docker and Kubernetes deployments commonly use v2, but do not assume: inspect the host.

The runtime does not implement memory accounting in user space. It asks the kernel to create or configure cgroups, places the container's processes into them, and writes resource settings. Docker's `--memory` option is a convenient interface to that lower-level machinery. Kubernetes does something similar through the kubelet and container runtime.

A simplified path looks like this:

~~~text
Docker CLI / Kubernetes API
          |
          v
Docker daemon / kubelet
          |
          v
containerd / CRI runtime
          |
          v
OCI runtime (for example, runc)
          |
          | create cgroup, configure controllers,
          | attach process
          v
Linux cgroup v2 memory controller
          |
          +-- account memory charges
          +-- reclaim pages under pressure
          +-- throttle at memory.high
          +-- enforce memory.max
~~~

The runtime is responsible for setting up the boundary. The kernel enforces it. That is why the same basic behaviour appears whether the process was started by Docker, Kubernetes, systemd or a hand-written cgroup manager.

The kernel's [cgroup v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html) is the authoritative reference for the interface and its semantics.

## 2. What exactly is being counted?

The most important file is:

~~~sh
cat /sys/fs/cgroup/memory.current
~~~

On a non-root cgroup, `memory.current` reports the memory currently charged to that cgroup and its descendants. It is a cgroup-level number, not the sum of the RSS values of processes you happen to see in `ps`.

The memory controller tracks major categories of memory use. The detailed breakdown is in `memory.stat`:

~~~sh
cat /sys/fs/cgroup/memory.stat
~~~

Some of the most useful keys are:

| Key | What it represents | Why it matters |
|---|---|---|
| `anon` | Anonymous memory, such as heap and anonymous `mmap` allocations | Often rises with application allocations, but is not synonymous with a language heap |
| `file` | Filesystem page cache, including tmpfs and shared memory | File I/O can consume the container's memory budget |
| `shmem` | Swap-backed cached data such as tmpfs and shared-memory segments | Memory-backed volumes can be surprisingly expensive |
| `kernel` | Kernel memory accounted to the cgroup | Not all container memory belongs to user-space processes |
| `sock` | Network transmission buffers | High network throughput and socket buffering can contribute to usage |
| `slab` | Kernel object caches, such as dentries and inodes | Filesystem and networking activity can create kernel-side memory pressure |
| `pagetables` | Page-table memory | Large address spaces and mappings have a cost of their own |
| `inactive_file` | File-backed pages on the inactive reclaim list | Used by some working-set metrics as a rough reclaimability signal |

Do not add every line in `memory.stat` together. Many counters are overlapping views or subsets: `shmem` is part of file-backed accounting, and the active/inactive fields describe reclaim lists rather than disjoint memory classes. Treat the file as a set of diagnostic dimensions, not a spreadsheet of independent buckets. The kernel explicitly warns that the entries are not a fixed positional interface; read them by key.

### Anonymous memory is only one part

Anonymous memory is what most application developers picture when they hear “memory”: allocations that are not backed by an ordinary file. A runtime heap, a native allocator, thread stacks, JIT code and anonymous memory mappings can all contribute to a process's resident footprint.

But the kernel does not know that a 64 MiB region belongs to a JavaScript object graph or a .NET generation. It sees pages and their accounting state. The runtime's own heap counters are useful for understanding the managed heap; they are not the enforcement boundary.

### The page cache is not free just because it is cache

Linux uses otherwise idle RAM to cache filesystem data. That is normally a good thing: a second read can be served from memory rather than storage.

The memory controller still accounts for that cache. If a process in a container writes a large file, the resulting cached pages can contribute to the container's `file` charge. Reading a large dataset can also populate page cache. A workload can therefore grow its cgroup usage without allocating an equivalent amount of application heap.

There is an important distinction between clean file cache and dirty file cache:

- A clean file-backed page can usually be discarded; it can be read from the backing file again later.
- A dirty page has modifications that have not yet been written back. Reclaim may need to initiate writeback before the page can be freed.
- A page in tmpfs is not an ordinary disk-backed cache entry. Its contents must be preserved, so it is accounted as swap-backed memory and can only be reclaimed through mechanisms such as swap or removal of the data.

This is why a memory-backed `emptyDir` in Kubernetes is not “free temporary storage”. On Linux, a memory-backed volume uses tmpfs and its contents count against memory. Kubernetes explicitly warns that memory-backed `emptyDir` usage can consume the Pod's memory budget.

### Kernel memory belongs in the picture too

The memory controller also tracks major kernel allocations, including kernel stacks, page tables, slab objects and socket buffers. A high-connection-count service, a workload with many threads, or a process that maps large amounts of memory can consume resources outside the managed heap.

Accounting coverage is substantial, but it is not a perfect ledger of every byte in the machine. The kernel documentation describes the controller as tracking the major usages needed to account for and control memory reasonably. It is safer to think of `memory.current` as the kernel's authoritative cgroup charge than to expect it to equal a sum of user-space RSS values.

### Shared pages make attribution less intuitive

A file-backed page can be mapped by processes in more than one cgroup. Which cgroup receives the charge is not always obvious from the process that later reads it. The kernel's documented ownership model charges a memory area to the cgroup that instantiated it and generally keeps that charge until the area is released; moving a process to another cgroup does not simply move all of its existing memory charges with it.

This matters with shared caches, sidecars, shared memory and workloads that pre-warm files on behalf of other processes. A process can use a page without being the cgroup that originally received the charge.

The practical lesson is to diagnose the cgroup hierarchy and its counters, not to infer ownership from a single process's RSS.

## 3. Reclaim comes before the OOM killer

A memory limit is not normally enforced by instantly killing the first allocation that would cross a number. Linux has a reclaim system. When a cgroup approaches a boundary, the kernel tries to free memory that can be reclaimed while preserving the workload's data.

That can mean dropping clean file cache, writing dirty pages back, swapping anonymous pages if swap is permitted, or reclaiming suitable kernel objects. Some memory is difficult or impossible to reclaim at that moment: it may be pinned, locked, actively used, or otherwise unavailable.

The key cgroup v2 controls form a useful progression.

| Interface | Meaning | Typical role |
|---|---|---|
| `memory.min` | Hard protection from reclaim, up to an effective boundary | Protect a critical workload's minimum footprint |
| `memory.low` | Best-effort protection from reclaim | Preferentially retain a workload's working set |
| `memory.high` | Throttle boundary that induces heavy reclaim | Apply pressure before the hard limit |
| `memory.max` | Hard memory limit | Final containment boundary |
| `memory.swap.max` | Maximum swap usage for the cgroup | Control how much anonymous memory can be swapped |

These settings are hierarchical. A child cannot demand protection that its ancestors do not make available. Overcommitting `memory.min` or `memory.low` can also produce surprising results: the kernel has to distribute effective protection within the limits imposed by the parent.

### memory.high is a pressure boundary, not a kill switch

When a cgroup goes over `memory.high`, the kernel throttles its processes and pushes them into heavy direct memory reclaim. The workload spends time trying to free pages rather than doing useful application work.

That is a very different failure mode from an OOM kill. The process may remain alive, but latency and throughput can deteriorate badly. If the workload repeatedly allocates pages only to have them reclaimed, it can spend a large fraction of its time in reclaim.

The kernel documentation is explicit: exceeding `memory.high` does not invoke the OOM killer. It is intended as a control point where an external manager can observe pressure and take action. In its usage guidance, the kernel describes `memory.high` as the main mechanism for controlling memory use, with `memory.max` as the final safety net.

This is a powerful distinction for production systems. A service that slows dramatically under memory pressure may be hitting `memory.high` long before it reaches the configured hard limit.

### memory.max is the hard backstop

`memory.max` is the hard limit for a cgroup. When usage reaches it, the kernel tries to reclaim enough memory to satisfy the allocation. If reclaim cannot make sufficient progress, the cgroup enters an OOM condition and the OOM killer is invoked within that cgroup.

There are subtleties:

- Usage can temporarily exceed the configured limit under certain conditions, especially with concurrent charges.
- Not every allocation failure invokes the OOM killer. Some allocation paths fail or retry differently.
- The kernel may reclaim file cache or swap anonymous pages before killing anything.
- The limit applies to the cgroup hierarchy, not just one PID.

So `memory.max` is a hard containment policy, but it is not a synchronous byte counter that prevents every transient overshoot.

### Swap is a separate resource in cgroup v2

In cgroup v2, swap has its own controls and counters, including `memory.swap.current` and `memory.swap.max`. This is different from the old combined memory-plus-swap accounting model.

Docker's command-line interface has its own semantics: `--memory-swap` describes the total memory-plus-swap allowance when used with `--memory`. For example, a 300 MiB memory limit with a 1 GiB `--memory-swap` value permits up to 300 MiB of RAM and 724 MiB of swap. Setting `--memory-swap` equal to `--memory` prevents swap use. If the option is omitted, Docker's documented behaviour depends on host swap availability.

Do not assume that the word “swap” means a second pool of fast RAM. It is a pressure valve with a potentially severe latency cost. A workload that repeatedly swaps hot pages can remain alive while becoming unusably slow.

See Docker's [resource constraints documentation](https://docs.docker.com/engine/containers/resource_constraints/) for the CLI behaviour and the kernel's cgroup v2 documentation for the underlying interfaces.

## 4. What actually happens during a cgroup OOM?

Imagine a container with `memory.max = 512 MiB`. It has already been charged 500 MiB. A process faults in another anonymous page.

A simplified path is:

1. The allocation or page fault requests more memory.
2. The memory controller checks the cgroup's current charge against the relevant limits.
3. The kernel attempts reclaim in the affected cgroup, subject to the hierarchy and protection settings.
4. If reclaim cannot make enough room under `memory.max`, the cgroup OOM path is entered.
5. The OOM killer chooses a victim within the constrained scope, unless group-kill behaviour changes the unit of termination.
6. The killed process receives SIGKILL; user-space cleanup handlers do not get an opportunity to run.

This explains why the host can have free memory while a container is killed. The host's global memory pool and the cgroup's permitted budget are different constraints. The cgroup can be unable to acquire another page even though the machine as a whole has plenty of RAM.

### Group OOM and partial failure

The `memory.oom.group` control determines whether the cgroup should be treated as an indivisible workload for OOM killing. When enabled, tasks in the cgroup and its descendants are killed together, subject to the documented exception for tasks protected with `oom_score_adj = -1000`.

Why would that matter? Consider a container with a supervisor and several workers. If the kernel kills only one worker, the supervisor may remain alive with a partially functioning application. Depending on the design, that can be worse than a clean container restart. Group OOM provides a way to make the workload's failure unit match the cgroup boundary.

Do not assume every runtime configures this identically. Inspect the actual cgroup and runtime behaviour on the node you operate.

### Read the event counters

The most useful OOM evidence is often in `memory.events`:

~~~sh
cat /sys/fs/cgroup/memory.events
~~~

The counters include:

- `low`: reclaim occurred despite the low-protection boundary being in effect.
- `high`: tasks were throttled and sent into direct reclaim after crossing `memory.high`.
- `max`: usage was about to exceed `memory.max`.
- `oom`: the cgroup reached a state where an allocation was about to fail at the limit.
- `oom_kill`: processes belonging to the cgroup were killed by an OOM killer.
- `oom_group_kill`: a group OOM occurred.

By default, `memory.events` is hierarchical: changes in descendants can be reflected in the parent. `memory.events.local` reports events local to the cgroup itself. This distinction is useful when a Pod cgroup contains multiple container cgroups.

Counters are cumulative. For alerting, compare deltas over time rather than treating a non-zero value as proof that the workload is currently under pressure.

A container exit code of 137 is not, by itself, proof of a cgroup OOM. It means the process exited after SIGKILL. The cause could be an OOM killer, an operator or runtime sending SIGKILL, a timeout escalation, or another supervisor. Correlate the container's termination reason with `memory.events`, kernel logs and runtime events.

## 5. Usage is not pressure: PSI is the missing signal

A cgroup can use a lot of memory without being unhealthy. A file-processing service may populate page cache aggressively and still operate well because the kernel can discard that cache when needed.

Conversely, a service can be badly affected by memory pressure before it reaches its hard limit. Reclaim can consume CPU, trigger storage writeback, cause refaults and stall application threads.

This is why memory usage alone is a weak health signal.

Linux exposes **Pressure Stall Information (PSI)**. It measures time tasks spend stalled because a resource is unavailable. The system-wide interfaces are under `/proc/pressure/`; cgroup v2 also exposes a `memory.pressure` file for a cgroup.

~~~sh
cat /proc/pressure/memory
cat /sys/fs/cgroup/memory.pressure
~~~

A memory PSI file has lines like:

~~~text
some avg10=1.25 avg60=0.80 avg300=0.30 total=1234567
full avg10=0.40 avg60=0.20 avg300=0.05 total=234567
~~~

The exact values above are illustrative.

- **some** is the share of time during which at least one non-idle task in the measured scope is stalled on memory.
- **full** is the share of time during which all non-idle tasks in that scope are simultaneously stalled. Sustained full pressure indicates that the workload is making little or no forward progress.
- `avg10`, `avg60` and `avg300` describe recent percentages over rolling windows.
- `total` is cumulative stall time in microseconds.

PSI is not a percentage of RAM used. It is a measure of lost productive time.

That makes it useful for autoscaling, load shedding and early warning. A service that is at 85% of its memory limit with near-zero PSI may be healthy. A service at 65% with rapidly rising full memory PSI may already be in trouble.

PSI also supports threshold triggers that can be monitored through a file descriptor and `poll()`, `select()` or `epoll()`. The [kernel PSI documentation](https://docs.kernel.org/accounting/psi.html) includes a small C example. This is a more event-driven way to react to pressure than polling a usage number every few seconds.

## 6. Why your metrics disagree

There are several different memory measurements in a typical container stack. They answer different questions.

| Measurement | Scope | What it tells you |
|---|---|---|
| Runtime heap metric | Managed runtime | How much memory the runtime's heap currently uses |
| Process RSS | One process | How much resident memory is mapped into that process |
| `memory.current` | Cgroup and descendants | What the kernel currently charges to the workload |
| `memory.stat` | Cgroup accounting breakdown | Which broad categories contribute to the charge |
| Working set | Derived container metric | A heuristic intended to estimate the actively used portion |
| PSI | Tasks in a scope | How much time the workload loses to resource stalls |

These values are not expected to match.

### RSS is not cgroup usage

RSS is process-scoped. It does not naturally account for all kernel memory charged to the cgroup, and summing RSS across processes can double-count shared pages. Cgroup accounting includes categories such as page cache and kernel memory that do not map neatly to a single process's RSS.

### Working set is a heuristic

On Linux, cAdvisor's container working-set metric is derived by subtracting inactive file-backed memory from the container usage figure. On cgroup v2, that uses `inactive_file`. The idea is that inactive file cache is more readily reclaimable, so excluding it can produce a more useful approximation of the workload's active footprint.

It is still a heuristic. Active file cache remains in the working set even though some of it may be reclaimable. Tmpfs and shared-memory accounting complicate interpretation. The working set is not the hard-limit accounting number and is not a perfect prediction of how much memory the kernel can reclaim.

This is why a Kubernetes dashboard showing a working set below the limit does not prove that `memory.current` is below `memory.max`. They are different measurements.

The [OpenTelemetry container metric conventions](https://opentelemetry.io/docs/specs/semconv/system/container-metrics/) describe the distinctions between current usage, RSS and working-set metrics.

## 7. A practical Docker experiment

The best way to understand the accounting is to watch it change. This lab deliberately runs inside a small cgroup limit. Use a disposable Linux development machine or VM, not a production host.

The commands assume Docker on a Linux host using cgroup v2 and a working memory controller. Docker Desktop on macOS or Windows runs Linux containers inside a Linux VM; inspect the container's Linux environment rather than expecting macOS or Windows process tools to expose the same cgroup files.

Start an interactive container with a conservative 256 MiB limit and no swap allowance:

~~~sh
docker run --name memlab --memory=256m --memory-swap=256m -it python:3.13-alpine sh
~~~

Inside the container, confirm the cgroup filesystem and inspect the current process's cgroup:

~~~sh
stat -fc %T /sys/fs/cgroup
cat /proc/self/cgroup
~~~

For cgroup v2, the filesystem type should be `cgroup2fs`, and `/proc/self/cgroup` normally contains a unified hierarchy entry beginning with `0::`. The path you see depends on whether the runtime uses a private cgroup namespace.

Now read the limit and counters:

~~~sh
for f in memory.current memory.max memory.high memory.swap.current memory.swap.max memory.events memory.stat memory.pressure; do
  echo "===== $f"
  cat "/sys/fs/cgroup/$f" 2>/dev/null || true
done
~~~

You should see a `memory.max` value around 268435456 bytes. `memory.high` may be `max` unless the runtime or an orchestrator has configured it. The initial `memory.current` includes the shell, Python image processes and other charges already associated with the cgroup.

Open a second terminal on the Docker host and watch the cgroup while the first terminal runs an allocation workload:

~~~sh
docker exec memlab sh -c 'cat /sys/fs/cgroup/memory.current; cat /sys/fs/cgroup/memory.events'
~~~

Back in the container, allocate and touch pages in 8 MiB chunks:

~~~sh
python - <<'PY'
import time

chunks = []

while True:
    block = bytearray(8 * 1024 * 1024)

    # Touch one byte per page so the pages become resident.
    for offset in range(0, len(block), 4096):
        block[offset] = 1

    chunks.append(block)
    print("retained MiB:", len(chunks) * 8, flush=True)
    time.sleep(0.25)
PY
~~~

The important detail is touching the pages. Virtual address space can be reserved without every page becoming resident. Touching one byte per page forces the kernel to back those pages with physical memory and charge them to the cgroup.

Watch `memory.current` climb. Eventually the workload should encounter reclaim pressure and may trigger a cgroup OOM. Depending on the runtime's OOM group configuration, the Python process or the container's process group may be killed. If the container stops, inspect the host-side cgroup path while the experiment is running or use Docker's container state and daemon events; a removed cgroup no longer has counters to read.

Clean up afterwards:

~~~sh
docker rm -f memlab
~~~

### Now make the charge without growing the heap

Run a second container with the same limit:

~~~sh
docker run --name filelab --memory=256m --memory-swap=256m -it python:3.13-alpine sh
~~~

Inside it, write and read a file:

~~~sh
dd if=/dev/zero of=/tmp/cache.bin bs=1M count=64
sync
cat /tmp/cache.bin > /dev/null
grep -E '^(anon|file|shmem|inactive_file|active_file) ' /sys/fs/cgroup/memory.stat
cat /sys/fs/cgroup/memory.current
~~~

The exact counters depend on kernel version, filesystem and reclaim activity, but the file-backed charge should become visible. The application heap did not need to grow by 64 MiB. The kernel cached file data on behalf of the workload.

You can perform a related experiment with a tmpfs mount by starting a container with `--tmpfs /ram:size=64m` and writing a file under `/ram`. Inspect `file` and `shmem` in `memory.stat`. The data is memory-backed, so it consumes the cgroup's budget.

~~~sh
docker rm -f filelab
~~~

The lab demonstrates the central point: the kernel enforces the cgroup charge, not the runtime heap size.

## 8. Kubernetes translates API limits into kernel policy

Kubernetes exposes memory requests and limits, but they have different jobs.

- A **request** is used by the scheduler when choosing a node and by the kubelet's resource-management logic.
- A **limit** is enforced at runtime by the kubelet and container runtime, ultimately through the kernel's cgroup controls on Linux.

The scheduler does not continuously monitor a container's heap and resize its memory boundary. On Linux, the kernel's memory controller enforces the configured limit. If the workload cannot reclaim enough memory, an OOM event can kill a process. This is reactive: a container can temporarily use more than its limit if the kernel has not yet needed to intervene.

That is different from CPU limits, which are enforced through CPU throttling. A memory limit is not simply “pause the process when it reaches 512 MiB”. The kernel must decide what can be reclaimed and whether an allocation can proceed.

### Memory QoS brings memory.high into the picture

There is a particularly interesting development in current Kubernetes. In Kubernetes v1.37, Memory QoS graduated to Beta and the feature gate became enabled by default. However, the default kubelet configuration still does not enable throttling or memory protection: the relevant settings must be configured explicitly.

On cgroup v2 nodes:

- `memory.max` remains the hard limit.
- `memory.high` can throttle Burstable workloads before they reach that hard limit.
- `memory.min` provides hard reclaim protection.
- `memory.low` provides best-effort reclaim protection.

With a configured `memoryThrottlingFactor`, the kubelet can calculate a Burstable container's high boundary from its request and limit:

~~~text
memory.high = request + factor * (limit - request)
~~~

For example, a 256 MiB request, a 1 GiB limit and a factor of 0.9 produce a high boundary of roughly 947 MiB. That gives the kernel an earlier point at which to apply reclaim pressure rather than waiting for the hard limit.

The optional `TieredReservation` policy uses `memory.min` for Guaranteed Pods and `memory.low` for Burstable Pods. This is not a free performance boost. Protection applies to memory charges, including page cache. Kubernetes specifically warns that a Guaranteed workload with a large page cache can be OOM-killed if its `memory.min` protection prevents enough cache from being reclaimed before `memory.max` is reached.

That is a fascinating example of a policy interacting with the kernel's accounting model: protecting a workload's memory can also protect its cache.

Read the current [Kubernetes Pod QoS documentation](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) before relying on Memory QoS behaviour. The defaults and feature state have changed over time, and the configuration is specific to Linux cgroup v2 nodes.

### OOM kill and node-pressure eviction are not the same event

A container can be killed because it reaches its own cgroup limit. A Pod can also be evicted because the node as a whole is under memory pressure. These are different control paths.

For a container-level OOM, inspect the container's termination state and the cgroup's event counters. For node-pressure eviction, inspect Pod events, node conditions and kubelet logs. The remediation differs: increasing a container limit may not solve node-wide pressure, while adding node capacity does not automatically fix a container whose own limit is too small.

## 9. Managed runtimes only see part of the budget

This is where the issue often surfaces in application code.

### Node.js and V8

V8 has its own heap limits and garbage collector. A flag such as `--max-old-space-size` constrains the old generation; it does not set the total memory limit of the process, let alone the cgroup.

Node.js also uses memory outside the V8 heap. Buffers and ArrayBuffers, native addons, TLS and compression libraries, allocator metadata, thread stacks, executable code, memory mappings and the runtime itself all contribute to process memory. Some of those allocations are reflected in Node's `external` and `arrayBuffers` counters; some are not neatly attributable to a JavaScript object.

A useful snapshot is:

~~~js
const {
  rss,
  heapTotal,
  heapUsed,
  external,
  arrayBuffers
} = process.memoryUsage();

console.log({
  rss,
  heapTotal,
  heapUsed,
  external,
  arrayBuffers
});
~~~

Do not add `external` and `arrayBuffers` as if they were disjoint categories: Node reports ArrayBuffer memory as part of external memory. The values answer different questions from the cgroup counters.

A process can have a modest `heapUsed` while RSS is high. A container can have a modest RSS while `memory.current` is higher because the cgroup also owns file cache, tmpfs or kernel memory. These are not contradictory readings.

### .NET, Java and other runtimes

The same pattern applies elsewhere:

- The .NET GC heap is not the entire process working set. Native allocations, JIT code, stacks, memory mappings and runtime structures sit outside the managed object heap.
- The JVM heap is not the entire container footprint. Metaspace, code cache, thread stacks, direct buffers and native libraries matter too.
- A Go heap profile does not include every byte charged to the process's cgroup. Goroutine stacks, runtime metadata, mapped files and kernel-side charges still matter.

A language runtime can be perfectly correct when it reports a heap below its configured maximum while the kernel is preparing to kill the container. It is reporting its own domain, not the cgroup's enforcement domain.

## 10. A production investigation workflow

When a container is unexpectedly OOM-killed or becomes slow under memory pressure, work from the kernel boundary upwards.

### Step 1: identify the cgroup version and path

Inside a Linux container:

~~~sh
stat -fc %T /sys/fs/cgroup
cat /proc/self/cgroup
findmnt -t cgroup2
~~~

If the filesystem is cgroup v2, inspect the relevant files under the cgroup mount. If it is v1, the controller mount and filenames differ; do not apply v2 commands blindly.

On the host, you can find the container's init PID with Docker:

~~~sh
pid=$(docker inspect --format '{{.State.Pid}}' my-service)
cat /proc/$pid/cgroup
~~~

The path in `/proc/$pid/cgroup` helps locate the host-side cgroup. A private cgroup namespace may make the path seen inside the container look different from the path seen on the host.

### Step 2: capture a coherent snapshot

For cgroup v2, start with:

~~~sh
for f in memory.current memory.peak memory.high memory.max memory.swap.current memory.swap.max; do
  printf '%-22s ' "$f"
  cat "/sys/fs/cgroup/$f"
done

cat /sys/fs/cgroup/memory.events
cat /sys/fs/cgroup/memory.events.local
cat /sys/fs/cgroup/memory.pressure

grep -E '^(anon|file|shmem|kernel|sock|slab|pagetables|inactive_file|active_file|workingset_refault_file|pgscan_direct|pgsteal_direct) '   /sys/fs/cgroup/memory.stat
~~~

Take repeated snapshots and compare deltas. A single snapshot tells you the current state; changes over time reveal the mechanism.

### Step 3: interpret the shape

| Observation | Likely direction of investigation |
|---|---|
| `anon` rises with runtime heap or RSS | Application allocations, native allocations, leaks or workload growth |
| `file` rises while heap is flat | File cache, mapped files, tmpfs or shared memory |
| `shmem` rises | tmpfs, shared memory or memory-backed volumes |
| `sock` rises | Socket buffers and network traffic patterns |
| `kernel` or `slab` rises | Kernel-side objects, filesystem activity, connections or other kernel allocations |
| `high` events increase | The cgroup is being throttled by `memory.high` |
| `max`, `oom` or `oom_kill` increase | The hard limit is being reached and OOM handling is occurring |
| Memory PSI rises sharply | The workload is losing productive time to memory stalls |
| `workingset_refault_file` rises rapidly | Previously evicted file pages are being needed again; cache churn may be hurting performance |

The `pgscan_direct` and `pgsteal_direct` counters are also useful. They describe pages scanned and reclaimed by direct reclaim. If direct reclaim rises alongside latency, the workload may be doing expensive memory management in the allocation path rather than benefiting from background reclaim.

### Step 4: correlate with the application and orchestrator

For Node.js, compare cgroup usage with `rss`, `heapUsed`, `external` and `arrayBuffers`. For .NET, compare process and GC counters. For Kubernetes, compare container working-set metrics with cgroup `memory.current`, `memory.stat` and `memory.events`.

Then inspect:

~~~sh
kubectl describe pod my-pod
kubectl top pod my-pod --containers
kubectl get events --sort-by=.lastTimestamp
~~~

A `kubectl top` working-set value is useful for trend analysis, but it is not a replacement for the cgroup's hard-limit counters. Also check node conditions and kubelet logs to distinguish a container-level OOM from node-pressure eviction.

### Step 5: alert on pressure and events, not only percentage used

A robust alerting strategy combines several signals:

- cgroup usage relative to `memory.max`;
- deltas in `memory.events`, especially `high`, `max` and `oom_kill`;
- memory PSI `some` and `full`;
- runtime-specific heap and native-memory metrics;
- restart counts and OOM termination reasons.

A high usage percentage is not necessarily an incident. Rising pressure and OOM counters are much closer to evidence that the workload is being harmed.

## 11. Design implications: budget the whole workload

The operational mistake is to size a container from one application metric. A 300 MiB V8 heap does not imply a 350 MiB container limit is safe. A process with a small RSS can still be charged for cache, tmpfs and kernel memory. A file-processing service may have a stable heap but a large, rapidly changing page cache.

A more useful budget is:

~~~text
container memory budget
  = anonymous application memory
  + runtime and native allocations
  + thread stacks and mappings
  + file cache and tmpfs
  + kernel memory charged to the cgroup
  + headroom for bursts and reclaim inefficiency
~~~

This is a conceptual budget, not a formula whose terms can all be measured independently and summed without overlap. Use the cgroup's own counters as the enforcement truth, and use runtime metrics to explain the application-owned part.

A few practical rules follow:

1. **Measure under realistic I/O.** A service tested only with in-memory fixtures may behave very differently when it reads large files or writes temporary data.
2. **Include native memory.** Heap limits are not process limits. Leave room for buffers, stacks, JIT code and libraries.
3. **Treat tmpfs as RAM.** A memory-backed volume is part of the memory budget.
4. **Use `memory.high` deliberately.** It can provide a pressure boundary before OOM, but direct reclaim can create serious latency. Test the threshold under load.
5. **Use `memory.max` as containment, not capacity planning.** A hard limit protects the host; it does not guarantee the application will remain healthy right up to the boundary.
6. **Be cautious with `memory.min` and `memory.low`.** Protection can preserve useful working sets, but it can also protect page cache that the kernel might otherwise reclaim for the workload.
7. **Choose swap behaviour explicitly.** Swap can provide a buffer, but a workload that thrashes can be alive and still unavailable.
8. **Observe the cgroup hierarchy.** A parent Pod or service cgroup can be under pressure even when an individual child container looks comfortable.

The best memory limit is not the smallest number that avoids an OOM during a quiet test. It is a measured boundary that leaves enough room for the whole workload while preserving enough host capacity for its neighbours.

## The mental model to keep

A container's memory limit is enforced by the Linux memory controller, not by the programming language runtime. The controller sees a cgroup: a group of processes and the memory charges associated with them. It accounts for much more than heap objects, attempts reclaim, applies throttling at `memory.high`, and invokes OOM handling when `memory.max` cannot be satisfied.

The debugging sequence is therefore:

**measure the cgroup, inspect the charge breakdown, look for reclaim and PSI pressure, then correlate with runtime metrics.**

If you start with the heap and stop there, you are looking at only one tenant of the memory budget.

## Primary references

- [Linux kernel: Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) — hierarchy, memory accounting, reclaim, protection, limits, events and swap.
- [Linux kernel: Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) — `some`, `full`, rolling averages and pressure triggers.
- [Docker Engine: Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/) — `--memory`, `--memory-swap`, reservation and OOM behaviour.
- [Kubernetes: Resource management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — requests, limits and Linux cgroup enforcement.
- [Kubernetes: Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — current Memory QoS behaviour and cgroup v2 mapping.
- [OpenTelemetry: Container metric semantic conventions](https://opentelemetry.io/docs/specs/semconv/system/container-metrics/) — current usage, RSS and working-set metric distinctions.
