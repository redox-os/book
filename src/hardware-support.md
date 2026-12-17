# Hardware Support

There are billions of devices with hundreds of models and architectures in the world. We try to write drivers for the most used devices to support more people. Support depends on the specific hardware, since some drivers are device-specific and others are architecture-specific.

Have a look at the [HARDWARE.md](https://gitlab.redox-os.org/redox-os/redox/-/blob/master/HARDWARE.md) document to see all tested computers.

## CPU Requirements

The following requirements are mandatory to make Redox work, non-x86 CPUs have equivalents for them.

- A CPU that is not a [microcontroller](https://en.wikipedia.org/wiki/Microcontroller)
- FXSAVE extension or non-x86 CPU equivalent
- [Page Size Extension](https://en.wikipedia.org/wiki/Page_Size_Extension) or non-x86 CPU equivalent
- Paging global extension or non-x86 CPU equivalent

## I have a low-end computer, would Redox work on it?

A CPU is the most complex machine of the world, even the oldest processors are powerful for some tasks but not for others.

The main problem with modern programs in old computers is the amount of DRAM memory available and supported by the CPU memory controller (they were sold in a era where DRAM chips were very expensive) and the lack of SSE/AVX extensions (modern programs use them to speed up the algorithms). Because of this some modern programs may not work (if a SIMD compatibility layer is not used) or require a lot of RAM to perform complex tasks, but how much memory Redox and programs will use depends on multi-threading usage (single-threading uses much less memory), quantity of CPU cores (more cores uses more memory) and hardware performance (slower hardware have higher buffers/cache size to achieve high performance, they can be reduced or disabled to free memory in detriment of performance).

Redox itself will work normally if the CPU architecture is supported by the system, but the performance and stability may vary per program.

## Why choosing i586 as the minimal supported x86 CPU?

- i686 ([Pentium Pro](https://en.wikipedia.org/wiki/Pentium_Pro)) introduced MMX, SSE, and SSE2 [extensions](https://en.wikipedia.org/wiki/P6_(microarchitecture)). Fortunately the kernel and other critical system components don't use them.
- i586 ([Original Pentium](https://en.wikipedia.org/wiki/Pentium_(original))) introduced a more efficient FPU and MMX extension which are critical for programs, also the most minimal CPU architecture supported by [Rust](https://doc.rust-lang.org/beta/rustc/platform-support.html) and perhaps most Rust packages.
- [i486](https://en.wikipedia.org/wiki/I486) introduced FPU and atomic operations, which are used by the kernel and other critical system components. It would be possible to go all the way back to i486, but Redox will run with much less programs.
- [i386](https://en.wikipedia.org/wiki/I386) has no atomics and floating instructions (at all), which makes it not a target for both the kernel and other critical system components.

## Compatibility Table

| **Category** | **Items** |
|--------------|-----------|
| CPU | - Intel 64-bit (x86_64) <br>- Intel 32-bit (i586) from Pentium II and after with limitations <br>- AMD 32/64-bit <br>- ARM 64-bit (aarch64) with limitations <br>- RISC-V 64-bit (riscv64gc) with limitations |
| Hardware Interfaces | - ACPI, PCI, USB |
| Storage | - IDE (PATA), SATA (AHCI), NVMe |
| Video | - BIOS VESA, UEFI GOP, Intel GPU |
| Sound | - Intel, Realtek chipsets |
| Input | - PS/2 keyboards, mouse, and touchpad <br> - USB keyboards, mouse and touchpad |
| Ethernet | - Intel Gigabit and 10 Gigabit ethernet <br>- Realtek ethernet |
