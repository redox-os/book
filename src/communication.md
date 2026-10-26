# Communication

This page explains how a program communicates with the system components, from the barebones of `syscall` into more complex abstraction such as schemes, and how security (Capabilities) are designed in between.

## System call

System calls (syscall) are an ABI defined by computer architectures to do regular function calls that jumps into privileged system (kernel) and back. On x86-64, it simply uses the `syscall` instruction, causing a mode switch from user-mode (ring 3) to kernel-mode (ring 0), and when the system call handler is finished, its mode switches back, as if the `syscall` instruction was a regular `call` instruction, using `sysretq`.

Redox as a microkernel system does not recommend that userspace application relies on system call, which is why in `relibc` (the POSIX-compatible ABI for Redox OS) and `libredox` (the stable Redox-specific ABI) does not even try to expose a general `syscall()` function. Instead applications are encouraged to use `relibc` and `libredox` as the primary communication method with the kernel.

The most basic function a syscall is used is to open files. The `syscall` crate defines `SYS_OPENAT_INTO` which then wrapped as [`openat_into`](https://docs.rs/redox_syscall/latest/syscall/call/fn.openat_into.html) which comes with these parameters:

- `fd`: The file descriptor (FD) number for context to open
- `out`: The new FD number to be assigned into
- `path`: The pointer and length to a string containing path to open
- `flags`: Open flags
- `fcntl_flags`: Fcntl open flags

Relibc maps out [POSIX `openat` function](https://pubs.opengroup.org/onlinepubs/9799919799/functions/open.html) into this syscall with `out` automatically managed by relibc as it does the tracking of open files for close-on-exec (`CLOEXEC`) in addition to the kernel tracking the new FD for inter-process states such as read offsets. 

To do syscall, relibc uses intricate assembly code not to just do `syscall`, but to also manage edge scenario such as triggering POSIX signal handling. It also the real reason why applications ported to Redox should not do syscall unless the developer wanted to have weird bugs in exchange for micro-optimization. In fact, the kernel nowadays have incorporated so many optimization and delegation to relibc make the syscall cost being as minimum as possible.

## Schemes and Namespace Manager

Redox incorporates a concept for inter-process communication (IPC) called schemes. Schemes are the main concept of Redox OS doing system service, requested and handled using `redox-scheme` crate, which itself will communicate with the Namespace Manager (NsMgr), which also happen to be the process manager (ProcMgr). 

This section explains the communication part of schemes in general. More specific and technical for each scheme communication is in [Schemes page](./schemes.md).

To create a new scheme, the application just need to call `redox_scheme::register_sync_scheme` which will call relibc `open(":scheme-name")` and do syscall [`openat_into`] with `fd` being set from the FD of NsMgr (always available via libredox `getns()`). After registered, NsMgr will take care of all `open` of `/scheme` and redirected to registered schemes in the same namespace.

After scheme are opened, the scheme handle will receive events either from the namespace manager or relibc (with Redox kernel in-between), seen from this diagram:

![File access diagram](./assets/file-access-design.svg)

Each program that accessing schemes can communicate using regular POSIX call, but the scheme handler will receive a message in form of "Submission Queue Entry" (SQE) messages and must send back with "Completion Queue Entry" (CQE messages), which abstracted cleanly by `redox-scheme::SchemeSync` or `redox-scheme::SchemeAsync`. The kernel is responsible for translating POSIX call (from syscall) to SQE, then translate CQE back to an error code.

Roughly, `libredox` is designed to be as close as POSIX call, which what `relibc` will wrap into. Roughly the mapping rules for both [`redox-scheme::SchemeSync`](https://docs.rs/redox-scheme/latest/redox_scheme/scheme/trait.SchemeSync.html) and [`redox-scheme::SchemeAsync`](https://docs.rs/redox-scheme/latest/redox_scheme/scheme/trait.SchemeAsync.html) as follow:

<!-- To update: Check https://docs.rs/libredox/0.2.0/libredox/call/index.html and SchemeSync/SchemeAsync above -->

- `open` and `openat` will call `SchemeSync::openat`
  - for `open`, the FD will be given from `SchemeSync::scheme_root`
- `read` and `write`  will call `SchemeSync::read` (writing to the `buf`) and `SchemeSync::write` (reading from the `buf`)
- `mmap` will call `SchemeSync::mmap_prep`, the scheme should return a pointer of its own heap buffer.
  - the kernel will share the memory with the caller and communicate for change through other means (`fevent`).
- `fpath` will call `SchemeSync::fpath`, the scheme should return absolute path to a location of when it was opened (including `/scheme`)
  - in relibc, `readlink` is solved using `fpath`, but `fpath` usage is more than that.
  - the `file` scheme (redoxfs) is the only exception to not return with `/scheme` handle (because it's the default scheme).
  - `relpathat` is the newer equivalent to return a path relative to another file descriptor.
- `fchown`, `fchown`, `getdents`, `fstat`, `fstatvfs`, `fsync`, `ftruncate`, `futimens`, `flinkat`,`frenameat`, `unlinkat` is processed from `STD_FS_CALL`
  - in relibc, each equivalent function is translated to single `STD_FS_CALL`
- `fcntl` will call `fcntl` in addition to standard `fcntl` flags such as `CLOEXEC`
  - `fcntl` to do file locking (`flock`) is handled by `redox-scheme` implicitly
- the event system (poll/epoll) will call `fsync` to check if there's a new data to read or write to a particular FD
  - The scheme can return flags if `Event::READ` and/or `Event::WRITE` is available
  - The scheme can also notify asynchonously using `post_fevent` encoded in CQE
  - In contrast, `Event::HUP` and `Event::ERR` is handled implicitly
- `close` will call `on_close` and `munmap` will call `munmap`
  - the scheme can report error on failure, or `Ok(())` otherwise
- `call_ro`, `call_wo` and `call_rw` will call generic `call`
  - If called with `FD` flag, it will send an FD to `on_sendfd` or `on_recvfd`
  - If called with `MULTIPLE_FDS2` flag, it will call `call_multiple_ids` (only 2 FD supported at the moment)

## Security and Capabilities

Each application is executed in a designated namespace. As explained in [Boot Process](./boot-process.md), the whole init process is booted in `root` namespace, then when a login screen show up, the user will log in with a new namespace, with subset of scheme available from root configured in `/etc/login_schemes.toml`.

When `sudo` requested, the sudo client communicates with `sudo` daemon, which if verification passed, the sudo daemon (which already lives in `root` namespace) will ask NsMgr to move the namespace of sudo client back to `root` namespace to run application as root. The NsMgr will reject request to move to `root` if it not in there, but (hyphotetically) application can initiate another namespace with more lesser namespace.

In similar way, init services and drivers starts in `root` namespace, but then it will move itself to `null` namespace after it opened necessary file handles (e.g. interrupts) in `root` namespace (including the scheme handle). When it moved to `null` namespace, there's no schemes available to open (except `/scheme/memory` and `/scheme/pipe`, and any files it already open) so that it isolated and other scheme (e.g. `/scheme/file`) is safe in case services go rogue.

The `redox-scheme` facilitates a context on each event it received: `id` (arbitrary id), `pid` (caller process ID), `uid` (caller user ID), `gid` (caller group ID). This is used for example by `redoxfs` to enforce file system permission by `uid` and `gid`. However, not all event receives all context. For example, `uid` and `gid` is only available in `openat`, and additionally `pid` is not available in `on_close`.

So far what have implemented is capabilites via explicit configuration (e.g. NsMgr via `/etc/login_schemes.toml`). An upcoming work is on going to use `fcntl` as true capabilities that can be configured by each scheme to each file descriptor it assigned to, the similar way with what NsMgr does.
