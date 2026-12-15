# Redox kernel

Redox OS kernel contains code for boot, context switching, CPU synchronization, and certain services that strictly require a privileged kernel. Efforts to make it minimal have been made, but parts of these components can be moved to userspace if performance is not greatly reduced. 

## Boot Initialization

Recalling [previous section](./boot-process.md), Redox OS bootloader parses hardware descriptors, which are then sent to the Kernel. Here's what is handed over from the bootloader:

- Display Framebuffer
- ACPI or DTB table
- Pointer to InitFS

These are handed out, then parsed by the kernel, which can be examined later by userspace programs in `/scheme/sys/env`.

To boot properly, the kernel has a basic ACPI parser for certain tasks like paging, timer, serial devices, and AP CPUs. The rest of parsing will be done in userspace by accessing `/scheme/kernel.acpi`.

In ARM and RISC-V, initialization via DTB can be used, but the decision is made by the bootloader and currently not customizable without recompiling. The rest of parsing can also be done in userspace via `/scheme/kernel.dtb`.

Each CPU will be initialized by the kernel and given an initial context called `[kmain]`. The primary CPU then starts a new context called `bootstrap` for initializing initFS, then jumps into the main context switch loop.

Read [System Services in User Space](./user-space.md) for more information about Userspace Initialization.

## Context

Each thread in userspace is one context in the kernel. Each context has one address space, which may be shared with other contexts grouped together as one process ID (PID).

Redox InitFS contains two things: InitFS read-only data and an ELF binary. The ELF binary contains `ProcMgr`, which manages processes and threads in a secure way, communicating with kernel context via `/scheme/kernel.proc`, then bootstrapping the driver and services found in the InitFS mounted in `/scheme/initfs`.

Contexts in the kernel are deliberately minimal. It does not know what kind of userspace code it's containing. When `fork()` is called, relibc sends a message to `ProcMgr` via `/scheme/proc`, which then issues a new context to clone the context it was called from, while `exec()` is fully done in userspace via relibc.

Read [Scheduling](./scheduling.md) for more information about Context Scheduler.

## System Calls

System calls (syscall) are the backbone of communication between Userspace Application with Kernel. There are no applications compiled without syscalls, as the kernel is responsible for managing multiple apps running in a secure way. To ensure applications use syscalls correctly, the Operating System is expected to maintain an [Application Binary Interface (ABI)](https://en.wikipedia.org/wiki/Application_binary_interface).

Redox Kernel ABI is maintained in [redox_syscall crate](https://crates.io/crates/redox_syscall). There are [37 syscalls](https://docs.rs/redox_syscall/latest/syscall/number/index.html), and the crate has a convenient function wrapping the syscall into Rust functions. However, Redox syscall ABI is unstable and might be reduced or abstracted into other forms of IPC such as `/scheme`. Userspace apps and drivers are expected to use [libredox](https://crates.io/crates/libredox) that will route calls into relibc, which aims to be stabilized in the future.

Read [Communication](./communication.md) for more information about Syscall, Scheme, and other forms of communication.

## Redox Memory Manager

Redox kernel comes with a memory manager, and programs can access it through a series of syscalls.

<!-- this section needs expansion -->

Read [Memory Management](./memory.md) for more information about RMM.

## Events and Interrupts

Redox kernel comes with an event system which is accessed using `/scheme/event`. Drivers and core userspace services register and access hardware interrupts using `/scheme/irq`.

<!-- this section needs expansion -->

<!-- be careful that interrupt might be reworked soon -->

Events and interrupts are explained thoroughly in [Scheduling](./scheduling.md).
