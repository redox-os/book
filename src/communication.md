# Communication

This page explains how a program communicates with the system components, from the barebones of `syscall` to more complex abstractions such as schemes, and how security (Capabilities) is designed in between.

## System call

System calls (syscalls) are an ABI defined by computer architectures to do regular function calls that jump into privileged system (kernel) and back. On x86-64, it simply uses the `syscall` instruction, causing a mode switch from user-mode (ring 3) to kernel-mode (ring 0), and when the system call handler is finished, its mode switches back, as if the `syscall` instruction were a regular `call` instruction, using `sysretq`.

Redox, as a microkernel system, does not recommend that userspace applications rely on system calls, which is why `relibc` (the POSIX-compatible ABI for Redox OS) and `libredox` (the stable Redox-specific ABI) do not even try to expose a general `syscall()` function. Instead, applications are encouraged to use `relibc` and `libredox` as the primary communication method with the kernel.

The most basic function a syscall is used is to open files. The `syscall` crate defines `SYS_OPENAT_INTO` which then wrapped as [`openat_into`](https://docs.rs/redox_syscall/latest/syscall/call/fn.openat_into.html) which comes with these parameters:

- `fd`: The file descriptor (FD) number for context to open
- `out`: The new FD number to be assigned
- `path`: The pointer and length to a string containing the path to open
- `flags`: Open flags
- `fcntl_flags`: Fcntl open flags

Relibc maps out the [POSIX `openat` function](https://pubs.opengroup.org/onlinepubs/9799919799/functions/open.html) into this syscall, with `out` automatically managed by relibc as it does the tracking of open files for close-on-exec (`CLOEXEC`) in addition to the kernel tracking the new FD for inter-process states such as read offsets. 

To do syscall, relibc uses intricate assembly code not just to do `syscall`, but also to manage edge scenarios such as triggering POSIX signal handling. It is also the real reason why applications ported to Redox should not do syscalls unless the developer wants to have weird bugs in exchange for micro-optimization. In fact, the kernel nowadays has incorporated so many optimizations and delegation to relibc makes the syscall cost as minimal as possible.

## Schemes and Namespace Manager

Redox incorporates a concept for inter-process communication (IPC) called schemes. Schemes are the main concept of Redox OS for system services, requested and handled using `redox-scheme` crate, which itself will communicate with the Namespace Manager (NsMgr), which also happens to be the process manager (ProcMgr). 

This section explains the communication part of schemes in general. More specific and technical details for each scheme's communication are in [Schemes page](./schemes.md).

To create a new scheme, the application needs to call `redox_scheme::register_sync_scheme`, which will call relibc `open(":scheme-name")` and do syscall [`openat_into`] with `fd` being set from the FD of NsMgr (always available via libredox `getns()`). After registered, NsMgr will take care of all `open` of `/scheme` and redirected to registered schemes in the same namespace.

After schemes are opened, the scheme handle will receive events either from the namespace manager or relibc (with Redox kernel in-between), as shown in this diagram:

![File access diagram](./assets/file-access-design.svg)

Each program that accesses schemes can communicate using regular POSIX calls, but the scheme handler will receive a message in the form of "Submission Queue Entry" (SQE) messages and must send back "Completion Queue Entry" (CQE) messages, which are abstracted cleanly by `redox-scheme::SchemeSync` or `redox-scheme::SchemeAsync`. The kernel is responsible for translating POSIX calls (from syscall) to SQE, then translating CQE back to an error code.

Roughly, `libredox` is designed to be as close as possible to POSIX calls, which is what `relibc` will wrap into. Roughly the mapping rules for both [`redox-scheme::SchemeSync`](https://docs.rs/redox-scheme/latest/redox_scheme/scheme/trait.SchemeSync.html) and [`redox-scheme::SchemeAsync`](https://docs.rs/redox-scheme/latest/redox_scheme/scheme/trait.SchemeAsync.html) as follow:

<!-- To update: Check https://docs.rs/libredox/latest/libredox/call/index.html and SchemeSync/SchemeAsync above -->

- `open` and `openat` will call `SchemeSync::openat`
  - for `open`, the FD will be given from `SchemeSync::scheme_root`
- `read` and `write` will call `SchemeSync::read` (writing to the `buf`) and `SchemeSync::write` (reading from the `buf`)
- `mmap` will call `SchemeSync::mmap_prep`; the scheme should return a pointer to its own heap buffer.
  - the kernel will share the memory with the caller and communicate changes through other means (`fevent`).
- `fpath` will call `SchemeSync::fpath`; the scheme should return the absolute path to the location where it was opened (including `/scheme`)
  - in relibc, `readlink` is solved using `fpath` with `O_SYMLINK` so it returns the symlink path it points to
  - the `file` scheme (redoxfs) is the only exception to not return with a `/scheme` handle (because it's the default scheme).
  - `relpathat` is the newer equivalent to return a path relative to another file descriptor.
- `fchown`, `fchown`, `getdents`, `fstat`, `fstatvfs`, `fsync`, `ftruncate`, `futimens`, `flinkat`,`frenameat`, and `unlinkat` are processed from `STD_FS_CALL`
  - in relibc, each equivalent function is translated to a single `STD_FS_CALL` syscall
- `fcntl` will call `fcntl` in addition to standard `fcntl` flags such as `CLOEXEC`
  - `fcntl` to do file locking (`flock`) is handled by `redox-scheme` implicitly
- the event system (poll/epoll) will call `fsync` to check if there's new data to read or write to a particular FD
  - The scheme can return flags if `Event::READ` and/or `Event::WRITE` are available
  - The scheme can also notify asynchronously using `post_fevent` encoded in CQE
  - In contrast, `Event::HUP` and `Event::ERR` are handled implicitly
- `close` will call `on_close` and `munmap` will call `munmap`
  - the scheme can report an error on failure, or `Ok(())` otherwise
- `call_ro`, `call_wo` and `call_rw` will call generic `call`
  - If called with `FD` flag, it will send an FD to `on_sendfd` or `on_recvfd`
  - If called with `MULTIPLE_FDS2` flag, it will call `call_multiple_ids` (only 2 FDs supported at the moment)

## Security and Capabilities

Each application is executed in a designated namespace. As explained in [Boot Process](./boot-process.md), the whole init process is booted in the `root` namespace; then when a login screen shows up, the user will log in with a new namespace, with a subset of schemes available from root configured in `/etc/login_schemes.toml`.

When `sudo` requested, the sudo client communicates with `sudo` daemon, which if verification passed, the sudo daemon (which already lives in `root` namespace) will ask NsMgr to move the namespace of sudo client back to `root` namespace to run application as root. The NsMgr will reject the request to move to `root` if it is not there, but (hypothetically) the application can initiate another namespace with a lesser namespace.

Similarly, init services and drivers starts in `root` namespace, but then it will move itself to `null` namespace after it opened necessary file handles (e.g. interrupts) in `root` namespace (including the scheme handle). When it moves to `null` namespace, there are no schemes available to open (except `/scheme/memory` and `/scheme/pipe`, and any files it already has open), so that it is isolated and other schemes (e.g. `/scheme/file`) are safe in case services go rogue.

The `redox-scheme` facilitates a context on each event it receives: `id` (arbitrary ID), `pid` (caller process ID), `uid` (caller user ID), `gid` (caller group ID). This is used, for example, by `redoxfs` to enforce file system permissions by `uid` and `gid`. However, not all events receive all context. For example, `uid` and `gid` are only available in `openat`, and additionally `pid` is not available in `on_close`.

So far, what Redox has implemented is capabilities via explicit configuration (e.g., NsMgr via `/etc/login_schemes.toml`). An upcoming work is on going to use `fcntl` as true capabilities that can be configured by each scheme to each file descriptor it assigned to, the similar way with what NsMgr does.
