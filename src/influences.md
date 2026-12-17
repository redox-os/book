# Influences

This page explains how Redox was influenced by other operating systems.

(The list is ordered by influence level)

## [Minix](https://en.wikipedia.org/wiki/Minix)

The most influential Unix-like system with a microkernel. It has advanced features such as system modularity, [kernel panic](https://en.wikipedia.org/wiki/Kernel_panic) resistance, driver reincarnation, protection against bad drivers and secure interfaces for [process communication](https://en.wikipedia.org/wiki/Inter-process_communication).

Redox is largely influenced by Minix - it has a similar architecture but with a feature set written in Rust.

- [How Minix influenced the Redox design](./microkernels.md)

## [seL4](https://en.wikipedia.org/wiki/seL4)

The most performant microkernel of the world.

Redox follows the same principles, trying to make the kernel-space small as possible (moving components to user-space and reducing the number of system calls, passing the complexity to user-space) and keeping the overall performance good (reducing the context switch cost).

## [Plan 9](https://en.wikipedia.org/wiki/Plan_9_from_Bell_Labs)

This Bell Labs OS brings the concept of "Everything is a File" to the highest level, doing all the system communication from the filesystem.

- [Drew DeVault explains the Plan 9](https://drewdevault.com/2022/11/12/In-praise-of-Plan-9.html)
- [Plan 9's influence on Redox](./schemes-resources.md)

## [BSD](https://en.wikipedia.org/wiki/Berkeley_Software_Distribution)

This [Unix family](https://en.wikipedia.org/wiki/Research_Unix) created several improvements to Unix systems and the open-source variants of BSD added many improvements to the original system (like Linux did).

- [FreeBSD](https://en.wikipedia.org/wiki/FreeBSD) - The [Capsicum](https://man.freebsd.org/cgi/man.cgi?capsicum(4)) (a capability-based system) and [jails](https://en.wikipedia.org/wiki/Freebsd_jail) (a sandbox technology) influenced the Redox namespaces implementation. Also part of the system tooling was ported/reimplemented in Rust in the beginning.

- [OpenBSD](https://en.wikipedia.org/wiki/OpenBSD) - The [system call](https://man.openbsd.org/pledge.2), [filesystem](https://man.openbsd.org/unveil.2), [display server](https://www.xenocara.org/) and [audio server](https://man.openbsd.org/sndiod.8) sandbox and [others](https://www.openbsd.org/innovations.html) (except unnecessary or excessive exploit mitigations) influenced the Redox security.

## [GNU/Linux](https://en.wikipedia.org/wiki/Linux)

The most advanced and modern Unix-like operating system and monolithic kernel, and also the biggest open-source project of the world (Linux kernel). It brought several improvements and optimizations to the Unix-like world.

Redox tries to reimplement the GNU/Linux's good/best design decisions and performance improvements adapted to a modern microkernel design.
