---
title: "io_uring Is a Protocol, Not a Faster read()"
slug: "io-uring-is-a-protocol-not-a-faster-read"
subtitle: "Shared submission and completion rings are only the surface. Follow request ownership, task_work, polling, registered resources and cancellation to understand where io_uring gets its performance—and complexity."
category: "Linux & Unix Internals"
description: "A senior-level tour of Linux io_uring internals: shared-memory queue mechanics, SQE/CQE lifetimes, execution contexts, io-wq, fixed buffers and files, multishot operations, cancellation races, backpressure and practical diagnostics."
date: "2026-12-30"
readingTime: 26
tags: [linux, io_uring, asynchronous-io, kernel, networking, performance, concurrency]
---

The usual explanation of `io_uring` is that it is a faster interface for asynchronous I/O. That is true, but it is a poor mental model for designing a correct application.

The interesting part is not that a read can happen asynchronously. Linux already had asynchronous mechanisms, and a thread pool can make a synchronous API look asynchronous. The interesting part is the **protocol between userspace and the kernel**: shared queue memory, explicit ownership transfers, request lifetimes, deferred completion work, and a set of choices about where execution is allowed to happen.

That protocol is why `io_uring` can reduce system-call and data-movement overhead. It is also why bugs involving buffer reuse, cancellation, queue exhaustion and shutdown can be subtle.

The useful mental model is:

> An io_uring instance is a shared-memory command and completion channel. Submission does not mean execution, execution does not mean completion, and cancellation does not mean the operation has already stopped.

This article follows a request through the ring, explains the kernel execution paths that sit behind it, then examines the resource and lifetime rules that matter in production.

## 1. The architecture: two rings and a control doorbell

An `io_uring` instance is created with `io_uring_setup(2)`. The kernel returns a file descriptor and parameters describing the queue layout. Userspace maps the submission queue (SQ) and completion queue (CQ) into its address space using `mmap(2)`.

The queues are shared memory. The application writes submission queue entries (SQEs); the kernel publishes completion queue entries (CQEs). A small set of shared indices coordinates which entries are available and which have been consumed.

Conceptually:

~~~text
                 userspace                         kernel
          -----------------------          -----------------------
          application prepares SQE
                    |
                    v
          submission queue entries  ------> kernel consumes SQEs
          SQ tail / SQ head                   validates and issues
                                               requests
          completion queue entries <------ completion publication
          CQ tail / CQ head
                    |
                    v
          application handles CQE
          and advances CQ head
          -----------------------          -----------------------
                   shared mapped memory
~~~

The ring mappings are not the same thing as the I/O payload. An SQE describes an operation: opcode, file descriptor, address, length, offset, flags and application-defined `user_data`. The pointed-to buffer remains an application resource with its own lifetime requirements.

The kernel also exposes control operations through `io_uring_enter(2)`. This is the doorbell: userspace can ask the kernel to consume submissions, wait for completions, or perform related ring operations. Some configurations can reduce how often the application needs to enter the kernel, but the system-call boundary has not magically disappeared from every possible execution path.

The library most applications use is liburing. It hides the low-level mapping and index bookkeeping behind helpers such as `io_uring_queue_init()`, `io_uring_get_sqe()`, `io_uring_submit()`, `io_uring_wait_cqe()` and `io_uring_cqe_seen()`.

That convenience layer is valuable, but it is worth knowing what it does not do: it cannot make a buffer safe to reuse while the kernel still owns a request referring to it.

## 2. Submission is a publication protocol

A submission queue entry is a compact description of work. Userspace obtains an SQE, fills it in, and makes it visible by advancing the shared submission tail through liburing's submission machinery.

The kernel observes the published tail and consumes entries up to that point. The shared indices are coordinated with the memory-ordering rules required by the ABI. This is not just a pair of integers: the producer must publish the contents of an entry before publishing the fact that the entry exists, and the consumer must observe the entry contents after observing the publication.

That is the same shape of problem found in a single-producer/single-consumer ring buffer:

1. Producer checks that a slot is available.
2. Producer writes the payload into the slot.
3. Producer publishes the new tail with the required ordering.
4. Consumer observes the tail.
5. Consumer reads the published slot.
6. Consumer advances the head when it has consumed the entry.

A common mistake is to think that because the queue is shared memory, every operation is automatically lock-free or syscall-free. The memory protocol can avoid copying an entire request array through a syscall, but submission still has to be driven, the kernel still validates and issues operations, and the device or filesystem still performs work.

### SQE flags change the protocol

An SQE can carry flags that affect how it is linked or interpreted:

- `IOSQE_IO_LINK` links the next request so that the chain has dependency semantics.
- `IOSQE_IO_HARDLINK` uses a stronger link behaviour when a preceding request fails.
- `IOSQE_ASYNC` requests asynchronous issue behaviour rather than allowing an operation to complete inline in the submitting context.
- `IOSQE_FIXED_FILE` interprets the file field as an index into the registered-file table.
- `IOSQE_BUFFER_SELECT` asks the kernel to select a buffer from a registered provided-buffer group.

These are not decorative performance hints. They alter dependency, lookup and resource semantics. A linked write is not equivalent to two independent writes that happen to be submitted next to one another.

## 3. Completion is a separate ownership transfer

When an operation completes, the kernel publishes a CQE. The CQE contains the application's `user_data`, a result, and flags. The result is generally either a non-negative operation-specific result or a negative error number.

For a read, the result is the number of bytes read or a negative error. It is not automatically the requested length: short reads are normal. For an accept, the result is the new file descriptor. For a multishot operation, flags can indicate that more completions will follow.

Userspace must consume the CQE and advance the CQ head. In liburing, `io_uring_cqe_seen()` handles the one-entry case; batch-oriented code can use the corresponding CQ advance helpers.

This creates three distinct lifetimes:

- **SQE lifetime:** the SQE slot can be reused after the kernel has consumed the submission entry according to the ring protocol.
- **Request lifetime:** the kernel's in-flight request can remain alive long after submission has been consumed.
- **Payload lifetime:** memory referenced by the request must remain valid until the operation no longer accesses it.

The third is the one that tends to produce use-after-free bugs in applications. The SQE being consumed does not mean the buffer is no longer in use.

### user_data is a correlation token, not a pointer contract

Applications often place a pointer in `user_data` so that a CQE can identify the request context. That is convenient, but the pointed-to object must remain alive until every possible completion and cancellation path has been accounted for.

An integer request ID plus a generation counter can be safer than a raw pointer when contexts are recycled. It makes stale completions detectable and reduces the chance that an old CQE is accidentally interpreted as belonging to a new request that reused the same address.

This is the same ABA-shaped problem found in lock-free structures: an address or small identifier can appear to refer to the same logical object after the original object has been destroyed and its storage reused. A generation component makes identity explicit.

## 4. Where does the operation actually run?

An asynchronous API does not imply that every operation executes asynchronously in the same way.

The kernel tries to issue an operation in an appropriate context. Depending on the opcode, file type, flags and current conditions, work may complete inline, be retried, be deferred, wait for readiness, or be handed to an asynchronous worker.

For operations that may block in ways the kernel cannot safely perform in the current context, io_uring can use `io-wq`, its worker-pool infrastructure. This is important: an operation submitted through io_uring is not guaranteed to become non-blocking device work. A filesystem operation can still need blocking work; a file on a network filesystem can have very different behaviour from a local NVMe device.

The practical implication is that `io_uring` can change where blocking happens without eliminating the underlying blocking operation.

### Polling and readiness

For sockets and other pollable file descriptors, the kernel can arm readiness notifications and issue an operation when the file becomes ready. This resembles readiness-based event loops such as epoll, but io_uring integrates submission and completion into the same request/completion protocol.

A receive request may initially find no data. Rather than blocking the submitting thread, the kernel can arrange to be woken when the socket becomes readable and then retry the receive. The completion arrives when the operation has a result.

This is not the same as saying that every io_uring receive is a readiness notification. A normal receive request represents an attempt to perform a receive. Polling is an implementation path used when the operation cannot complete immediately.

### Task work and completion context

Some completion processing is deferred to task context. The kernel may need to run request callbacks or completion work in a context associated with the task that owns the ring. Ring setup flags influence when this work is run and how much the application participates in driving it.

This is where options such as `IORING_SETUP_COOP_TASKRUN`, `IORING_SETUP_DEFER_TASKRUN` and `IORING_SETUP_SINGLE_ISSUER` matter. They can reduce cross-context wakeups and improve batching, but they impose expectations on how the application enters and services the ring.

A design that defers task work must ensure that the relevant task returns to the ring often enough to make progress. If the event loop blocks somewhere else and never services the ring, deferred completions can remain pending even though the underlying operation has finished.

The general lesson: understand the completion-driving model before selecting ring flags. Optimising wakeups by changing who must run completion work is a trade-off, not a free switch.

## 5. Queue depth is a latency and memory decision

The SQ and CQ have finite capacity. The application must decide how many operations to keep in flight and how to respond when it cannot obtain another SQE or when completions accumulate.

More in-flight requests can expose parallelism to a storage device or network stack. Past a certain point, however, extra queue depth mostly increases waiting, memory retention and tail latency.

Suppose a service can complete 40,000 operations per second and has an average operation latency of 2 ms. Little's Law suggests roughly 80 operations in the system on average:

[
L = lambda W = 40{,}000 	imes 0.002 = 80
]

That is not a universal target queue depth. It is a useful scale estimate. Real systems have latency distributions, bursts, multiple stages and varying operation costs. Measure the queue depth that sustains throughput without creating an unacceptable tail.

A robust event loop needs explicit policies for:

- SQE exhaustion: stop producing, wait for completions, or shed work.
- CQ pressure: consume completions frequently enough that the CQ does not overflow.
- In-flight limits: bound both request count and retained bytes.
- Shutdown: stop admission, cancel or drain outstanding work, then release resources.
- Fairness: prevent one class of operations from monopolising the ring.

A ring is not a backpressure policy. The application still has to define one.

## 6. Registered files and buffers: pay setup cost to reduce repeated work

Registering resources lets the kernel hold references or mappings that can be reused across many operations.

### Fixed files

Without registered files, an operation normally identifies a file through a process file descriptor. The kernel performs the relevant file lookup and reference handling as it issues the request.

A registered-file table allows an SQE with `IOSQE_FIXED_FILE` to refer to an index in that table. This can reduce repeated descriptor lookup and reference-management overhead on hot paths.

The cost is lifecycle complexity. The application must register, update and unregister entries correctly. Closing or replacing a descriptor in userspace is not the same operation as updating a registered-file slot. A stale index can refer to a different resource after table reuse if the application does not coordinate updates.

### Fixed buffers

Registered buffers let the kernel pin and map user pages ahead of time. A request can then refer to a registered buffer index, avoiding some per-operation page pinning and mapping work.

This is useful for high-throughput workloads that reuse a bounded pool of buffers. It is not automatically useful for an application that allocates a fresh buffer for every request.

Pinned memory is a resource. Excessive registration can increase memory pressure, hit resource limits and reduce the memory available to the rest of the system. A buffer pool should have a clear size, ownership model and recycling policy.

The important distinction is between *avoiding repeated setup* and *avoiding copies*. Registered buffers do not automatically make every operation zero-copy. They reduce particular mapping and pinning costs. Zero-copy behaviour is operation- and path-specific.

## 7. Provided buffers separate receive capacity from receive requests

A server that accepts many connections may not know which connection will receive data next. Allocating a dedicated receive buffer for every possible outstanding operation can be wasteful.

Provided buffers let userspace register a group of buffers and ask the kernel to select one when a receive operation needs storage. The CQE reports which buffer was selected through its flags.

This changes the ownership protocol:

1. Application allocates a buffer pool.
2. Application registers buffers in a buffer group.
3. Receive SQE requests buffer selection.
4. Kernel selects a buffer and performs the receive.
5. CQE identifies the selected buffer and reports the result.
6. Application processes the payload.
7. Application returns the buffer to the group when it is safe to reuse.

The last step is critical. A buffer is not available just because the application has read the CQE. The application must finish processing anything that refers to its contents before returning it to the kernel's pool.

Buffer rings provide a more scalable way to manage provided buffers than repeatedly adding individual buffers through registration calls. They are especially relevant to high-rate receive paths.

This is a classic producer/consumer pool problem expressed through the kernel I/O interface. The kernel is a consumer of free buffers and a producer of completed buffers; the application moves buffers between those states.

## 8. Multishot operations turn a request into a subscription

Most io_uring operations are one-shot: one SQE eventually produces one CQE. Multishot operations are different. One submitted request can produce multiple CQEs over time.

A multishot accept, for example, can remain armed and report multiple accepted connections without userspace submitting a new accept SQE after every completion. Multishot receive can report repeated receive events, often in combination with provided buffers.

The CQE flag `IORING_CQE_F_MORE` is central. If it is set, the request remains active and more completions may arrive. If it is absent, the request has ended and the application must not assume another CQE will arrive for that request.

That makes multishot requests resemble subscriptions or long-lived state machines more than ordinary function calls.

The application must handle at least three outcomes:

- A completion arrives and the request remains active.
- A completion arrives and the request is finished.
- The request terminates with an error or cancellation outcome.

Do not release the request context after the first CQE if `IORING_CQE_F_MORE` is set. Conversely, do not retain it forever after the final completion.

### Why multishot changes the performance model

A high-volume server can reduce the number of SQEs it submits by keeping a receive or accept request armed. This reduces submission traffic and userspace bookkeeping.

It does not remove per-message processing, socket state, buffer ownership, CQE consumption or backpressure. A multishot receive can actually make overload worse if the application drains completions more slowly than the kernel produces them.

The completion queue and the buffer pool both need capacity planning. A fast kernel producer with a slow application consumer is still an overloaded pipeline.

## 9. Cancellation is a race, not a time machine

Cancellation is one of the most misunderstood parts of asynchronous I/O.

An application may submit an operation and later submit `IORING_OP_ASYNC_CANCEL` to request cancellation. The result tells the application about the cancellation request, but it does not retroactively erase the original operation's lifetime.

Several races are possible:

- The original operation completes just before cancellation is processed.
- Cancellation finds an operation that is still pending.
- The operation is already running in a worker.
- The operation is parked waiting for readiness.
- Cancellation races with a transition between execution states.
- A completion is already queued while the application is trying to tear down the request context.

Therefore, the application must continue to account for the original request's terminal completion. A cancellation CQE is not a substitute for the operation's own completion lifecycle.

A safe state model might look like:

~~~text
             submit
               |
               v
           IN_FLIGHT
           /   |   \
          /    |    \
     complete  |   cancel requested
        |      |        |
        v      |        v
     FINISHED  |   CANCELLING
               |     /    \
               |  original  original
               | completes  cancel wins
               |     |        |
               +-----+--------+
                     |
                     v
                  RETIRED
~~~

The exact kernel paths are more involved, but the application-level invariant is simple: **do not free request state until the original operation can no longer produce a completion that refers to it.**

This is also why cancellation should be designed into the request state machine rather than bolted on as a cleanup call. The same principle applies to HTTP requests, database queries, worker pools and distributed RPCs: asking work to stop is not proof that it has stopped.

## 10. Ordering: submission order is not completion order

Submitting A before B does not mean A will complete before B. Independent requests can execute concurrently and finish in a different order.

If the application requires a dependency, express it. Linked SQEs can model some chains. For more complicated workflows, wait for the relevant completion before submitting dependent work or use an application-level state machine.

Even when operations target the same file, do not infer stronger ordering than the operation and filesystem semantics actually provide. A storage device can complete requests out of order; the filesystem and block layer manage their own ordering requirements, but application-level dependencies still need to be explicit.

The distinction is familiar from distributed systems: message send order is not the same as processing or completion order. A shared-memory queue does not make asynchronous work sequential.

## 11. A minimal liburing example—and what it leaves out

This example submits one read and waits for its completion. It is deliberately small so that the request and buffer lifetimes are visible.

~~~c
#include <fcntl.h>
#include <liburing.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(int argc, char **argv) {
    struct io_uring ring;
    struct io_uring_sqe *sqe;
    struct io_uring_cqe *cqe;
    char buffer[4096] = {0};

    if (argc != 2) {
        fprintf(stderr, "usage: %s FILE\n", argv[0]);
        return 2;
    }

    int fd = open(argv[1], O_RDONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    int ret = io_uring_queue_init(8, &ring, 0);
    if (ret < 0) {
        fprintf(stderr, "queue_init: %s\n", strerror(-ret));
        close(fd);
        return 1;
    }

    sqe = io_uring_get_sqe(&ring);
    if (!sqe) {
        fprintf(stderr, "no SQE available\n");
        io_uring_queue_exit(&ring);
        close(fd);
        return 1;
    }

    io_uring_prep_read(sqe, fd, buffer, sizeof(buffer), 0);
    io_uring_sqe_set_data64(sqe, 42);

    ret = io_uring_submit(&ring);
    if (ret < 0) {
        fprintf(stderr, "submit: %s\n", strerror(-ret));
        io_uring_queue_exit(&ring);
        close(fd);
        return 1;
    }

    ret = io_uring_wait_cqe(&ring, &cqe);
    if (ret < 0) {
        fprintf(stderr, "wait: %s\n", strerror(-ret));
        io_uring_queue_exit(&ring);
        close(fd);
        return 1;
    }

    if (cqe->user_data != 42) {
        fprintf(stderr, "unexpected completion\n");
    } else if (cqe->res < 0) {
        fprintf(stderr, "read: %s\n", strerror(-cqe->res));
    } else {
        printf("read %d bytes: %.*s\n",
               cqe->res, cqe->res, buffer);
    }

    io_uring_cqe_seen(&ring, cqe);
    io_uring_queue_exit(&ring);
    close(fd);
    return 0;
}
~~~

Build on a Linux system with liburing development headers installed:

~~~sh
cc -O2 -Wall -Wextra -o ring-read ring-read.c -luring
./ring-read /etc/hostname
~~~

The example keeps the stack buffer alive until after the completion has been consumed. That is intentional. A production implementation would also need to handle partial reads, multiple in-flight requests, shutdown, cancellation, request-context lifetime and queue-full conditions.

It is not a benchmark. Comparing this one-request program with `read(2)` tells you almost nothing about the performance of a real workload.

## 12. Security and deployment constraints are part of the design

io_uring exposes a large and evolving kernel interface. The available operations and restrictions depend on kernel version, configuration, credentials, seccomp policy and distribution hardening.

Some environments restrict io_uring because its broad opcode surface and kernel attack history make it a meaningful security boundary. A container that works on a developer laptop may fail in production if its seccomp profile blocks setup or particular operations.

Do not respond by blindly granting broad privileges. First identify which operation or setup feature is required, check the kernel and runtime policy, and decide whether the workload actually benefits from io_uring.

Also remember that the kernel interface evolves. Feature-probe the operations and flags your application needs rather than assuming that a recent userspace liburing means the running kernel supports every feature.

## 13. Recent evolution: the ring is becoming a general async command channel

The io_uring model has expanded beyond basic file reads and writes. Networking operations, timeouts, cancellation, polling, buffer management and driver-specific commands can all participate in the same submission/completion model.

The Linux 7.5 development cycle illustrates this direction. The io_uring pull request dated 21 December 2026 includes work such as multishot `waitid`, an io_uring copy-file-range operation, fixed-file support for epoll control, NAPI busy-poll improvements and networking fixes. These are kernel-development changes, not a guarantee that every deployed kernel already provides them.

The broader architectural idea is important: io_uring is not simply an alternative spelling of `read()`. It is a general asynchronous interface through which the kernel can expose operations while preserving a common completion and resource model.

That flexibility is powerful, but it increases the importance of feature detection, request-state design and version-aware testing.

## 14. When io_uring is—and is not—the right tool

It is worth investigating when a workload has many concurrent operations, high syscall overhead, significant per-operation setup costs, or a need to integrate file and socket operations into one completion-driven loop.

It may be a poor fit when:

- The workload is dominated by CPU computation rather than I/O.
- Operations are infrequent and syscall overhead is immaterial.
- The application cannot justify the complexity of asynchronous lifetimes.
- The target kernel or container policy does not support the required operations.
- A conventional blocking thread pool already meets latency and throughput targets.
- The underlying file or device path does not support the expected asynchronous behaviour.

The comparison should include more than throughput. Measure CPU per operation, context switches, tail latency, memory pinned or retained, queue depth, cancellation latency, and behaviour under overload.

A useful benchmark compares equivalent workloads and semantics. If the io_uring version uses registered buffers, deeper concurrency and batching while the synchronous version performs one operation at a time, the result measures the whole design change—not merely the syscall interface.

## 15. A production investigation checklist

When an io_uring application stalls or performs worse than expected, investigate the protocol in layers.

**Submission**
- Are SQEs actually being published and submitted?
- Is the application exhausting available SQE slots?
- Are setup flags changing who must drive submission or task work?
- Are linked requests waiting on a dependency that cannot complete?

**Completion**
- Is the application consuming CQEs promptly?
- Is the CQ close to capacity?
- Are multishot CQEs being treated as a stream until `IORING_CQE_F_MORE` clears?
- Are negative results handled as errors rather than mistaken for byte counts?

**Execution**
- Are operations being punted to io-wq?
- Are file types or filesystem behaviour causing blocking paths?
- Is readiness polling armed but not being serviced?
- Are CPU affinity and NUMA placement making shared queue memory expensive?

**Resources**
- Are registered files and buffers actually reducing measured overhead?
- Is pinned memory excessive?
- Can a buffer be returned to the pool while application code still references it?
- Are file-table updates coordinated with in-flight requests?

**Lifecycle**
- Does cancellation still wait for the original request's terminal outcome?
- Can shutdown drain or account for every outstanding request?
- Can a recycled `user_data` identifier be confused with an older completion?
- Are error and partial-completion paths as carefully handled as success?

Useful tools include `strace` for observing `io_uring_setup`, `io_uring_enter` and registration calls; kernel tracepoints and ftrace for deeper request-path investigation; and application metrics for in-flight count, queue depth, completion latency, operation result and cancellation outcomes.

## Takeaways

- io_uring is a shared-memory submission/completion protocol, not simply a faster version of a blocking syscall.
- Submission, kernel execution, completion publication and buffer reuse are separate lifecycle events.
- The kernel may issue work inline, defer it, poll for readiness or use io-wq; the API does not guarantee a particular execution path.
- Registered resources reduce repeated setup costs but introduce pinning and lifecycle obligations.
- Provided buffers and multishot requests reduce submission overhead by making resource ownership more explicit, not by removing backpressure.
- Cancellation is a race. Keep request state alive until the original operation is definitively finished.
- Submission order does not imply completion order.
- Measure the whole workload and its tail latency before deciding that io_uring is faster.

The performance gains come from controlling the boundaries between userspace and the kernel, reusing resources and batching work. The correctness burden comes from the same place: once the application participates in an asynchronous protocol, it must model ownership and completion precisely.

## Primary references

- [Linux kernel: io_uring documentation](https://docs.kernel.org/io_uring/) — interface concepts, setup, operations and ring behaviour.
- [io_uring(7), Linux manual pages](https://man7.org/linux/man-pages/man7/io_uring.7.html) — overview of the interface and operation model.
- [liburing](https://github.com/axboe/liburing) — userspace library, examples and manual pages.
- [liburing example: io_uring-test.c](https://github.com/axboe/liburing/blob/master/examples/io_uring-test.c) — minimal submission and completion flow.
- [Linux kernel: FUSE-over-io-uring design](https://docs.kernel.org/filesystems/fuse/fuse-io-uring.html) — buffer pools, registered buffers and zero-copy design.
- [Linux kernel: ublk](https://docs.kernel.org/block/ublk.html) — an example of io_uring as a userspace/kernel block-I/O command channel.
- [io_uring updates for Linux 7.5, 21 December 2026](https://lore-kernel.gnuweeb.org/all/9acbf5bb-520d-49e0-878d-010e4a5ced16%40kernel.dk/T/) — recent development direction and feature work.
