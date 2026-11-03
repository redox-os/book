# Our Goals

Redox is an attempt to make a complete, fully-functioning, general-purpose operating system that prioritizes correctness, security, safety, freedom, stability, and pragmatism.

We want to be able to use it, without obstructions, as a complete alternative to Linux/BSD on our computers. It should be able to run most Linux/BSD programs with minimal modifications.

We aim for a complete, safe, and stable Rust ecosystem. This is a design choice, which hopefully improves correctness and security (see the [Why Rust](./why-rust.md) page).

We intend to improve upon the security design compared to other Unix-like operating systems by using safe defaults and limiting insecure configurations where possible.

### Complete Alternative to Linux/BSD

Redox has its own kernel, drivers, and filesystem written in Rust. The driver implementations are complete for QEMU, and [some hardware platforms](./hardware-support.md) are known to work well. Redox aims to provide equal support for three major CPU architectures: **x86** (32 and 64 bit), **ARM** (64 bit) and **RISC-V** (64 bit).

Redox can run C, C++, and Rust programs with the aid of [`relibc`], an almost [POSIX-compliant C Standard Library](https://en.wikipedia.org/wiki/C_POSIX_library) written in Rust and intended to support most C, C++, and Rust based software. While many programs and libraries can be built and executed without any changes, some may require patches to work around differences in functionality, especially involving non-POSIX functionality.

Redox can also run GUI programs on top of [Orbital](https://gitlab.redox-os.org/redox-os/orbital). C, C++, and Rust programs can draw windows with the help of [`orbclient`](https://gitlab.redox-os.org/redox-os/orbclient/) and [`liborbital`](https://gitlab.redox-os.org/redox-os/liborbital/), our official Orbital client libraries.

Both system services and drivers work well to support running [important programs](./important-programs.md). We aim to have more POSIX and Linux compatibility to support more programs and to attract more users.

### Rust Ecosystem

Rust officially supports Redox as both Tier II and Tier III [platforms](https://doc.rust-lang.org/nightly/rustc/platform-support/redox.html), and the Rust community has accepted Redox-specific code for years. Some well-known Rust libraries (crates) that support Redox are [`winit`](https://github.com/rust-windowing/winit/), [`nix`](https://github.com/nix-rust/nix), and [`rustix`](https://github.com/bytecodealliance/rustix), and there are many more. These crates are backed by either [Rust's C Standard Library Bindings](https://github.com/rust-lang/libc) or a specific implementation of the [Rust Standard Library](https://doc.rust-lang.org/std/). We upstream changes into these libraries as the system gets new features.

Libraries using Rust libc are statically linked with `relibc` at compile-time. With this design choice, compiling any Rust program to Redox requires that `relibc` be available at linking time. This allows rapid development without the need to push changes each time `relibc` is improved. To alleviate associated inconvenience, we provide [`redoxer`](https://crates.io/crates/redoxer), which allows developers to compile and test Rust programs on Redox without requiring the complete build system.

[`relibc`]: https://gitlab.redox-os.org/redox-os/relibc "The relibc GitLab repo"

### Security Design

The [Redox kernel] is a microkernel influenced by [microkernel-based and other notable operating systems](./influences.md). Thus, many system services have been moved from the kernel to [userspace daemons and drivers][userspace]. Both drivers and system services are normal userspace programs, with elevated permissions, that reside in a special namespace which allows them to access hardware interrupts managed by the kernel.

All programs, including the kernel, drivers, and system services, talk to each other using an IPC system called [Scheme]. [Schemes][Scheme] live inside the `/scheme` filesystem directory, and any program can access or create one using the standard file API. For more advanced functionality, software can use [`libredox`](https://crates.io/crates/libredox) and many other `redox-*` crates, detailed in [Libraries and APIs](./libraries-apis.md#crates).

[Schemes][Scheme] are secured mainly by namespaces, which are invisible to one another. For programs that talk to each other within the same namespace, the kernel and drivers use the caller's user ID or group ID, similarly to `sudo` on Linux. A migration to [Capability-based security](https://en.wikipedia.org/wiki/Capability-based_security) is being gradually done.

[Redox kernel]: ./kernel.md "System Design: The Redox Kernel"
[userspace]: ./user-space.md "System Services in User Space"
[Scheme]: ./schemes.md "Chapter 3. Schemes and Resources"
[Capability-based security]: https://en.wikipedia.org/wiki/Capability-based_security "Capability-based security on Wikipedia"

## The non-goals of Redox

Redox is not a Linux/BSD replacement or clone, nor is it intended to be fully POSIX-compliant. Nor are we crazy scientists who wish to redesign everything. Generally we stick to well-tested and proven correct designs: if it's not broken, we don't fix it.

This means that a large number of unmodified programs and libraries will be compatible with Redox, and that some things that do not align with our design decisions may require some porting work.

The key trade-off is between correctness and compatibility. Ideally, one would be able to achieve both; in practice, that isn't always possible.

### Software Ports That Are Non-Goals

Redox aims to support most software, especially that which is important. Software that is not ported either:

1. Is not open source or free software, or is known to have legal issues
2. Is no longer maintained (depending on importance we can fork and maintain it), or a better alternative exists
3. Only uses non-portable APIs, like using the Linux kernel or Windows API directly
4. Lacks users or maintainers
5. Is written in a language, or targets a compiler, that lacks Redox support

A well-known example of software that doesn't meet these criteria is Chromium, which is heavily tuned to use OS-specific function calls, and which doesn't accept OS support beyond Linux in upstream; FreeBSD maintains [hundreds of patches](https://github.com/freebsd/freebsd-ports/tree/main/www/chromium/files) to make sure it works on that platform. It's more sensible to port less complicated alternatives like Firefox, WebKit, and Servo given that limited resources are better spent on improving Redox itself.

This doesn't eliminate the possibility of porting more programs, however, even if they are non-POSIX. For example, Wayland is challenging to port as it depends on many Linux features. Given time, however, it will become available in Redox as X11 is now.

### System Designs That Are Non-Goals

Redox intends to provide an answer for every system design challenge if possible. However, correctness and security are its top priorities, above other aspects such as performance, usability, or stability. That may change as Redox gets close to releasing the 1.0 stable version.

A great example of prioritization of security over usability is _userspace exec_, which has been fully implemented. _Userspace exec_ refers `exec` being fully managed in userspace. This in turn means that the kernel has no way of knowing how software executes (e.g. software arguments and environment variables), as the kernel is restricted from reading any userspace memory.

Redox has been through many major system design changes since its inception. For example, it was not originally designed to be a microkernel, or to be POSIX-compliant, but both of those plans changed in early iterations. We recently moved to our [Scheme] system service interface design, and soon intend to migrate security design to a [capability-based][Capability-based security] approach.

Today, some major changes to Redox happen via [RFCs] and are reviewed by Redox OS Board Members. Any [Request For Changes][RFCs] that reduces correctness or security is unlikely to be accepted, but these terms are flexible and unenforced until the 1.0 stable version.


[RFCs]: https://gitlab.redox-os.org/redox-os/rfcs "Requests for Changes"
