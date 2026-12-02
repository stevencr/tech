---
title: "A Successful Write Is Not a Commit"
slug: "a-successful-write-is-not-a-commit"
subtitle: "Trace a file update from userspace buffers through the page cache, filesystem journal, block layer and device cache—and learn which steps actually establish crash durability."
category: "Linux & Storage Internals"
description: "A senior-level deep dive into Linux file-write semantics, fsync, atomic rename, directory durability, journaling, flush/FUA, and the failure windows hidden behind a successful write()."
date: "2026-12-02"
readingTime: 24
tags: [linux, filesystems, storage, durability, fsync, crash-consistency]
---

A program calls `write()`. It returns the requested number of bytes. The program closes the file, logs “saved”, and returns success.

Then the machine loses power.

After reboot, the file is missing, empty, truncated, or contains an older version.

This is not necessarily a filesystem bug. It may be the application confusing **acceptance**, **visibility**, **atomicity**, and **durability**—four different properties that are often compressed into the word “write”.

The same distinction appears in databases, package managers, configuration writers, loggers, message brokers, and deployment tools. A commit is not merely the moment the API returns. It is a promise about what survives a particular failure model.

The useful question is not “Did the write succeed?” It is:

> Which layer has accepted the bytes, what ordering guarantees exist, and what event makes those bytes recoverable after a crash?

This article follows that question down the Linux storage stack, then comes back up to application-level protocols.

## Four properties that are easy to confuse

Before looking at the machinery, separate four properties.

| Property | Meaning |
| --- | --- |
| **Visibility** | Can another process observe the new data through the filesystem now? |
| **Atomicity** | Can observers see a partially applied operation, or does it appear as one indivisible change? |
| **Ordering** | Is operation A guaranteed to reach a required state before operation B? |
| **Durability** | After success, does the result survive the failures covered by the system's contract? |

A buffered write can be visible immediately without being durable. A rename can be atomic to concurrent path lookups without being durable across power loss. A journal can preserve filesystem structure while an application-level record is lost. A database can ensure a transaction is logically atomic only if the underlying storage stack honours its persistence requests.

The mistake is treating one of these properties as evidence for all the others.

## The path from a byte to persistent media

For a typical buffered file write on Linux, the path looks roughly like this:

```text
application buffer
    |
    | write(2)
    v
VFS + filesystem write path
    |
    v
page cache (dirty folios)
    |
    | writeback
    v
filesystem mapping / allocation / journal
    |
    v
block layer + I/O scheduler
    |
    v
device driver
    |
    v
controller / device write cache
    |
    v
non-volatile media
```

This is a conceptual path, not a universal sequence of functions. Filesystems, direct I/O, DAX, network filesystems, device-mapper layers and storage hardware alter the details. The important point is that a successful userspace write may finish many steps before the final persistence boundary.

### 1. Userspace buffering

Libraries can buffer writes before the kernel sees them. For example, C stdio's `fwrite()` may copy data into a `FILE*` buffer and return without calling `write()` yet.

A `fflush()` flushes the C library's userspace buffer to the kernel. It does **not** mean the data has reached stable storage.

Node.js and other runtimes also have buffering and asynchronous layers. Their API completion semantics need to be understood separately from the kernel's.

### 2. The page cache

With ordinary buffered I/O, the kernel generally copies data into cached file pages (now often described internally as folios). Those pages become dirty.

The write can complete once the kernel has accepted the data into its memory-management and filesystem path. The data may be readable by another process immediately because reads can be satisfied from the same page cache.

That creates a deceptively strong illusion: “I wrote it, and I can read it back.”

Read-after-write from the same running kernel proves visibility through the cache. It does not prove that the bytes will survive losing the cache.

### 3. Writeback

Dirty pages are written back later. Writeback can be triggered by background flusher threads, memory pressure, explicit synchronization, filesystem transaction activity, or other policy.

The kernel's [VFS documentation](https://docs.kernel.org/filesystems/vfs.html) describes writeback as filesystem operations driven by memory-management and synchronization requests. The process that originally dirtied the page may not be the process doing the eventual I/O.

This matters for error handling. A writeback error can occur after the original `write()` returned. Applications that care about integrity need to observe synchronization errors, not just immediate write errors.

### 4. Filesystem and block layer

The filesystem maps file offsets to storage blocks or extents, updates metadata, and coordinates its consistency mechanism. It then submits I/O through the block layer.

The block layer may merge, reorder, split or schedule requests. These optimisations are essential for throughput, but they mean the application cannot infer physical write order from the order of its `write()` calls.

### 5. The device's volatile cache

A storage device may report completion when data has reached a volatile write-back cache inside the device or controller. The kernel sees a completed request, but a sudden loss of power can still erase that cache.

The Linux block layer exposes mechanisms for filesystems to control this boundary: cache flushes and Force Unit Access (FUA). See the kernel's [volatile write-back cache control documentation](https://docs.kernel.org/block/writeback_cache_control.html).

A durability promise therefore depends on the entire stack: filesystem, block layer, driver, controller, device firmware and the physical persistence medium. A layer that lies about completion can undermine the guarantee above it.

## What `fsync()` actually promises

On Linux, `fsync(fd)` asks the filesystem to synchronise modified in-core data and associated metadata for the file represented by the descriptor. It waits for the operation to complete and includes flushing a disk cache when the stack supports it.

The [fsync(2) manual page](https://man7.org/linux/man-pages/man2/fsync.2.html) makes a subtle but crucial qualification: synchronising a file does not necessarily synchronise the directory entry that names it.

This gives us two separate persistence objects:

- The file's contents and required metadata.
- The directory's name-to-inode relationship.

For an existing file whose content is being overwritten, `fsync(file_fd)` is usually the central primitive. For a newly created file, the directory entry itself may also need to be made durable.

### `fdatasync()` versus `fsync()`

`fdatasync()` synchronises data and metadata needed to retrieve that data correctly. It can omit metadata that is not required for subsequent reads, such as some timestamp changes.

A file-size change is not optional metadata: without the size, a reader cannot correctly retrieve the written bytes. The kernel must synchronise metadata needed to make the data accessible.

Use `fdatasync()` when its narrower contract matches the application and the filesystem supports it efficiently. Use `fsync()` when you need the broader file metadata guarantee or don't have a compelling reason to narrow it.

Neither call magically synchronises every related pathname or every file in the directory.

### Synchronisation errors are part of the protocol

A robust writer must check the return value from `fsync()`. Storage errors such as `ENOSPC` or `EIO` may be reported at synchronization time rather than the original write.

A simplified protocol is:

```c
if (write_all(fd, data, length) < 0)
    fail();

if (fsync(fd) < 0)
    fail();

if (close(fd) < 0)
    fail();
```

This is still only a sketch. A real `write_all()` must handle partial writes and `EINTR`, and `close()` error handling is platform-sensitive. The key lesson is that synchronization is an explicit step whose failure must affect the application's result.

## Atomic rename is not durable rename

One of the most useful filesystem patterns is writing a new file and replacing the old one with `rename()`.

On Linux, when source and destination are on the same filesystem, replacing an existing destination with `rename()` is atomic with respect to pathname lookup: observers don't see a moment when the destination name is absent. The [rename(2) manual page](https://man7.org/linux/man-pages/man2/rename.2.html) describes this property.

Atomicity here is a namespace property. It says what concurrent processes can observe while the system is running.

It does not, by itself, say which directory entry will survive a power failure.

Imagine a configuration file `settings.json`:

1. Write a replacement to `settings.json.tmp`.
2. Rename the temporary file over `settings.json`.
3. Return success.

If the system crashes immediately after step 2, the rename may have been visible before the crash but not fully persisted. Depending on filesystem and storage behaviour, after recovery you may see the old version, the new version, or—in an insufficiently synchronised protocol—an unexpected namespace state.

The correct solution is not to abandon rename. It is to combine atomic namespace replacement with explicit persistence ordering.

## The durable replacement protocol

For a single file in one directory, a robust Linux pattern is:

1. Create a temporary file in the destination directory.
2. Write the complete new contents.
3. Synchronise the temporary file.
4. Rename the temporary file over the destination.
5. Synchronise the containing directory.

In shell-like form:

```text
open(temp, O_CREAT | O_EXCL | O_WRONLY)
write_all(temp, new_contents)
fsync(temp)
rename(temp, destination)
fsync(parent_directory)
```

Each step establishes a different condition.

**Write all bytes** ensures the kernel has accepted the intended contents. **File fsync** asks the storage stack to persist those contents and required metadata. **Rename** changes the visible name atomically. **Directory fsync** asks the filesystem to persist the namespace update.

If the application returns “committed” only after the final directory sync succeeds, its promise is much stronger than “rename returned zero”.

### Why create the temporary file in the same directory?

Same-directory placement normally keeps the rename on one filesystem, where atomic replacement is supported. A cross-filesystem rename fails with `EXDEV`; implementing it as copy-then-delete is not atomic.

Same-directory placement also makes the directory durability step clear. If you rename between two directories on the same filesystem, consider synchronising both source and destination directories when the durability of both namespace changes matters.

### A Python example

The following illustrates the ordering. It deliberately uses a temporary file in the destination directory and synchronises both the file and directory.

```python
import os
import tempfile
from pathlib import Path

def durable_replace(path: Path, data: bytes) -> None:
    parent = path.parent

    fd, temp_name = tempfile.mkstemp(
        prefix=f".{path.name}.",
        suffix=".tmp",
        dir=parent,
    )

    try:
        with os.fdopen(fd, "wb") as file:
            file.write(data)
            file.flush()       # Python buffer -> kernel
            os.fsync(file.fileno())  # kernel -> persistence request

        os.replace(temp_name, path)

        dir_fd = os.open(parent, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(dir_fd)  # persist directory entry change
        finally:
            os.close(dir_fd)

    except BaseException:
        try:
            os.unlink(temp_name)
        except FileNotFoundError:
            pass
        raise
```

This is a useful starting point, not a universal portability guarantee. Filesystem semantics differ, directory fsync support differs across platforms, and the storage stack must honour flushes. Production code should also consider file permissions, ownership, extended attributes, symlinks, concurrent writers, cleanup after crashes, and whether the temporary file must inherit metadata from the old file.

The protocol is especially useful for configuration files, state snapshots, manifests, package metadata and small durable checkpoints.

## Crash windows: what can be recovered?

A useful way to reason about durability is to enumerate failure points.

| Crash point | Expected recovery goal |
| --- | --- |
| Before temp write | Old destination remains |
| During temp write | Old destination remains; temp may be incomplete |
| After temp file fsync | Old destination remains; complete temp should be durable |
| After rename, before directory fsync | New name was visible, but namespace durability is not yet confirmed |
| After directory fsync succeeds | New destination name and synchronised contents should survive the documented failure model |

The temp file can remain after a crash. That is not necessarily a correctness problem if the application treats unreferenced temporary files as garbage and cleans them safely on startup.

Notice the ordering: file contents become durable before the directory points at them. This avoids persisting a new name that references data that was never synchronised.

This resembles a miniature database commit protocol. The file sync establishes the durable payload; the directory sync establishes the durable pointer to that payload.

## Filesystem journaling is not application durability

Journaling filesystems are often misunderstood as “the filesystem makes writes safe”.

A journal primarily protects filesystem consistency. It records enough metadata (and, depending on mode, data) to recover a structurally valid filesystem after interruption. That does not mean every application write is committed to stable storage.

For example, ext4 has several data modes:

- `data=writeback`: data is not journalled and ordering between data and metadata is not preserved.
- `data=ordered`: data blocks are written before the metadata transaction that exposes them is committed.
- `data=journal`: data and metadata are written through the journal.

The [ext4 documentation](https://docs.kernel.org/admin-guide/ext4.html) explains these modes and their trade-offs. The default ordered mode reduces certain stale-data exposure patterns, but it does not replace an application calling `fsync()` at its commit boundary.

Filesystem journal commit and application transaction commit are different layers.

A database can write multiple pages and a log record, then use carefully ordered synchronization to make a transaction recoverable. The filesystem may journal its own metadata while the database maintains a separate logical log. The two protocols cooperate; neither automatically subsumes the other.

### Write ordering and the hardware boundary

Why does the kernel need explicit flushes?

Because the storage device can reorder requests and can acknowledge writes from volatile cache. Linux uses block-layer flags such as:

- **Preflush**: ensure earlier writes have reached non-volatile storage before a dependent write.
- **FUA**: request that the target write itself complete only when committed to non-volatile storage.

The kernel documentation describes how these flags are translated or propagated through drivers. A filesystem can express the required ordering without needing to know the exact hardware implementation.

This is the bottom of the stack's promise. If a device or hypervisor incorrectly reports that a flush completed, software cannot reconstruct the lost bytes after power failure.

## Why databases care so much about this

A database commit is a carefully engineered durability boundary.

In a write-ahead logging design, the database generally ensures that the log record describing a transaction is durable before it acknowledges commit. Data pages may be written later because recovery can replay the log.

The invariant is not “all changed pages are on disk”. It is closer to:

> After acknowledging commit, enough durable information exists to reconstruct the committed state and reject uncommitted state.

SQLite's [atomic commit documentation](https://www.sqlite.org/atomiccommit.html) is a particularly readable walkthrough of how flushes, write ordering, journal records and filesystem assumptions combine to simulate an atomic multi-sector update.

The database must still trust the filesystem and device to honour sync operations. SQLite explicitly discusses this assumption and the risks of broken flush implementations.

This is why a database can be more durable than a naïve file writer even though both ultimately use the same storage device: the database has a protocol for ordering and recovery.

## `close()`, `sync()`, `O_SYNC` and other sharp edges

### Closing a file is not the commit point

`close()` releases a descriptor. It is not a substitute for `fsync()`. Buffered writes may still be pending, and writeback errors can surface during later synchronization.

Always check the error path. A program that ignores `fsync()` failure and logs “saved” has turned a durability failure into silent data loss.

### `sync()` is not a precise per-file protocol

The global `sync()` operation asks the system to flush filesystem state broadly. It can be useful for system administration, but it is not a replacement for an application defining exactly which files and directory entries form one logical commit.

A per-file protocol is easier to reason about, test and attribute to a request.

### `O_SYNC` and `O_DSYNC`

Opening a file with synchronous write flags changes the completion semantics of each write. `O_SYNC` requests data and associated metadata synchronisation; `O_DSYNC` requests data-integrity completion with a narrower metadata requirement.

These can simplify certain workloads, but they can also impose a sync cost on every write. Many applications instead batch updates and issue a single `fsync()` at a transaction boundary.

### `O_DIRECT` is not a durability switch

Direct I/O primarily changes buffering and alignment behaviour. It can bypass the page cache for data transfer, but it does not automatically mean that the device's volatile cache has been flushed.

Do not infer durability from “direct”. Use the relevant synchronization flags or calls and verify the filesystem and device contract.

### `sync_file_range()` is not equivalent to `fsync()`

It can initiate or wait for writeback of file ranges, which is useful for controlling writeback and avoiding large latency spikes. But it is not designed to provide the full data-integrity guarantee of `fsync()`, including flushing device caches and required metadata.

Use it as a writeback scheduling tool, not as the application's durable commit primitive.

### Memory-mapped writes need their own care

With `mmap()`, modifications are made through mapped memory rather than `write()`. `msync(MS_SYNC)` requests synchronisation of mapped changes, while file synchronization may still be relevant for the broader file metadata and persistence protocol.

Mapped I/O is not “automatically durable because it is memory”. It is another route into the page cache and filesystem.

## A safe experiment: observe the system calls

You can inspect the application/kernel boundary without risking your own filesystem.

Create a temporary file and trace the relevant syscalls:

```bash
strace -e trace=openat,write,fsync,fdatasync,rename,renameat,renameat2,close   python3 write_and_replace.py
```

The exact syscall names depend on the runtime and libc. You may see a sequence like:

```text
openat(..., "config.tmp", ...)
write(..., ...)
fsync(...)
rename("config.tmp", "config")
openat(..., ".", O_RDONLY|O_DIRECTORY, ...)
fsync(...)
close(...)
```

The trace tells you when your program requested synchronization. It does not prove that the storage hardware honoured it, nor does it simulate a power failure.

For deeper investigation, use a disposable virtual machine with a separate test disk and a controlled crash mechanism. Compare the outcomes of:

1. write + close;
2. write + file fsync;
3. write + file fsync + rename;
4. write + file fsync + rename + directory fsync.

Repeat across filesystems and mount configurations if you are studying their guarantees. Do not use `kill -9` on the application as a substitute for power loss: the kernel and device remain alive and may flush dirty pages afterward. A VM hard reset is closer to a system crash, but a true power-loss test also needs to account for the virtual and physical storage caches.

## The application-level contract

Durability is not merely an implementation detail. It should shape the API contract.

For a configuration update, “success” might mean:

- the new value is visible to readers;
- the replacement is atomic;
- the file and directory sync completed;
- the operation can be reported as committed.

For a high-throughput event log, the contract may allow group commit: several requests share one durable sync boundary. The service must be explicit that acknowledgements are delayed until the shared boundary succeeds.

For a cache, durability may be unnecessary. A write can return after visibility because losing the entry is acceptable. The right protocol depends on the data's value and the product's failure model.

The mistake is not choosing a weaker guarantee. It is accidentally promising a stronger one than the implementation provides.

## A checklist for durable file updates

When implementing a persistent file protocol, ask:

- Is userspace buffering flushed before the kernel sync?
- Are partial writes and immediate errors handled?
- Is the file synced after its complete contents are written?
- Does the operation create or replace a directory entry?
- Is the rename atomic on the actual filesystem and within one mount?
- Is the containing directory synced after the namespace change?
- Are all relevant directories synced for cross-directory moves?
- Are synchronization errors propagated to the caller?
- Does the storage stack honour flush/FUA, including virtualised or network storage?
- What recovery state is valid if a crash happens between every pair of steps?
- Is the API's “success” response aligned with the durability boundary?

## The deeper connection: commit is a protocol, not a syscall

The Linux storage stack is a layered system of caches and deferred work. Each layer can accept an operation before the layer below it has completed. That is what makes modern storage efficient—and what makes durability a protocol.

`write()` usually means “the kernel accepted these bytes”.

`rename()` can mean “the namespace change is atomic to observers”.

`fsync()` means “request that this file's relevant state reach stable storage”.

`fsync(directory)` means “request that the directory entry update reach stable storage”.

A reliable application combines these primitives in the right order, checks every error, and defines exactly when it is willing to acknowledge a commit.

**A successful write is evidence of progress. A durable commit is a promise about recovery.**
