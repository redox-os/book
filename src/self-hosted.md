# Self-hosted Development

This page explains how to configure the Redox build system or Redox for native compilation and development with Redox.

> 📝 **Note:** This section is incomplete, as developers still need to figure out issues within the toolchain.

## Development From Host QEMU Running Redox Guest

This method is used if you are doing self-hosted development in QEMU from an existing Redox build system outside of Redox OS (e.g., Linux).

The build system is contained in a recipe called `cookbook`. This recipe contains dependencies similar to what is shown in [Native Build](./building-redox.md) page.

- Install the `cookbook` recipe to your Redox image and boot:

```sh
make rp.cookbook qemu
```

- Inside QEMU, open a terminal and run the Redox build system bootstrap script (we recommend to run this script when the working (current) directory is `/home/user` to avoid `sudo` usage in all build system commands):

```sh
redox_bootstrap
```

If you are `user` it will ask for password, just press the Enter key.

### Testing Your Changes Using Redox's QEMU

This workflow is based on testing your changes on Redox's QEMU inside a Redox VM on Linux's QEMU, this method is still slow but prevent system breakage and possible data corruption of your changes.

It uses the same commands of Linux development, except that the `make all` command don't run the `prefix` target because the Redox toolchain was already installed by the `cookbook` recipe.

### Testing Your Changes Using Installation

This workflow is based on testing your changes using recipe installation to Redox, this method is the fastest but prone to system breakage and possible data corruption of your changes (consider to backup before installation or Redox reboot).

- Build the changes in one recipe:

```sh
make r.recipe-name
```

- Install the changes in one recipe:

If you are `user` it will ask for password, just press the Enter key.

```sh
sudo make i.recipe-name
```

Or if you changed multiple system recipes:

```sh
make r.sys
```

```sh
sudo make i.sys
```

Or install all packages defined in filesystem configuration:

```sh
sudo make install
```

If the process is successful, you can start the modified application or reboot the system to load your changes:

```sh
sudo shutdown -r
```

## Development From Real Hardware

You can follow the [Native Build](./building-redox.md#bootstrap-prerequisites-and-fetch-sources) page instructions to start a self-hosted build system.

## Caveats

In this section, we explain existing problems of using self-hosted development and a possible workaround for it.

### No Recovery Point

Redox OS currently has no mechanism for recovering itself if a build broke the system. Before that happens, it's a good idea to have a backup or prepare a clean image from the daily build.

Having a secondary Linux OS in the same system can ease recovering the system from an unbootable position. See [RedoxFS: Working with Linux Partition](./redoxfs.md#working-with-linux-partition) for more details.

### No GCC Cross-Compilation Support

The Redox's GCC built to run on Linux is configured for cross-compilation (cross compiler), while the Redox's GCC built to run on Redox is configured for native compilation (hosted compiler). The difference between these two compilation modes affects which `relibc` variant is used during compilation, in self-hosted development the GCC uses the `relibc` from the system installed at `/usr` to do the compilation, instead of the commonly used `prefix` directory.

There is no way to enable cross-compilation without rebuilding, so the easiest way to workaround it is by using Clang as the default compiler. Add the following environment variable to `.config` file to enable that:

```sh
REDOXER_USE_CLANG=1
```
