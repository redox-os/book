# Build System Reference

The build system downloads and creates several files that you may want to know about. There are also several `make` commands mentioned below, and a few extras that you may find useful. Here's a quick summary. All file paths are relative to your `redox` base directory.

- [Build System Organization](#build-system-organization)
  - [Root directory](#root-directory)
  - [GNU Make Configuration](#gnu-make-configuration)
  - [Podman Configuration](#podman-configuration)
  - [Filesystem Configuration](#filesystem-configuration)
  - [Cookbook](#cookbook)
  - [Build System Files](#build-system-files)
- [GNU Make Commands](#gnu-make-commands)
  - [Build System](#build-system-1)
  - [Podman](#podman)
  - [QEMU/VirtualBox](#qemuvirtualbox)
- [Environment Variables](#environment-variables)
- [Git Auto-checkout](#git-auto-checkout)
- [Update The Build System](#update-the-build-system)
  - [Update Redox](#update-redox)
- [Fix Breaking Changes](#fix-breaking-changes)
  - [All Recipes](#all-recipes)
  - [One Recipe](#one-recipe)
- [Configuration](#configuration)
  - [Format](#format)
  - [Filesystem Customization](#filesystem-customization)
- [Cross-Compilation](#cross-compilation)
- [Build Phases](#build-phases)
- [Scripts](#scripts)

## Context

- `$ARCH` is the environment variable for a CPU architecture directory
- `$BOARD` is the environment variable for a board model directory
- `$TARGET` is the environment variable for CPU-specific recipe binaries

## Build System Organization

### Root directory

- `podman_bootstrap.sh` - The script used to configure the Podman build
- `native_bootstrap.sh` - The script used to configure the Native build
- `Makefile` - The main Makefile of the build system, it loads all the other Makefiles.
- `.config` - Where you override your build system settings. It is loaded by the Makefile (it is ignored by `git`).

### GNU Make Configuration

- `mk/config.mk` - The build system settings are here. You can override these settings in your `.config`, don't change them here to avoid conflicts in the `make pull` command.
- `mk/*.mk` - The rest of the Makefiles. You should not need to change them.

### Podman Configuration

- `podman/redox-base-containerfile` - The file used to create the image used by the Podman build. The installation of packages needed for the build is done here. See the [Adding Packages to the Build](./advanced-podman-build.md#adding-packages-to-the-build) section if you need to add additional packages.

### Filesystem Configuration

- `config` - This directory contains all filesystem configurations.
- `config/*.toml` - Filesystem configurations (a template can use other template to reduce duplication)
- `config/base.toml` - Essential configuration
- `config/minimal.toml` - The variant without server tools and Orbital. Aimed for low-end computers, embedded hardware, testers and developers.
- `config/server.toml` - The variant with some important tools without Orbital. Aimed for servers, low-end computers, testers and developers (try this config if you have boot problems on QEMU or real hardware).
- `config/$ARCH/server-demo.toml` - Configuration with for server demonstration
- `config/desktop-minimal.toml` - The minimal `desktop` variant for low-end computers and embedded hardware. Aimed for servers, low-end computers, embedded hardware and developers.
- `config/desktop.toml` - The variant with some important CLI and GUI programs (this is the default configuration of the build system). Aimed for end-users, gamers, testers and developers.
- `config/$ARCH/desktop-contain.toml` - `desktop` variant with sandbox enabled by default
- `config/dev.toml` - The variant with development tools included. Aimed for developers.
- `config/demo.toml` - The variant with a complete system and optional programs and games. Aimed for end-users, gamers, testers and developers.
- `config/x11.toml` - Configuration for X11 sessions and applications
- `config/wayland.toml` - Configuration for Wayland sessions and applications
- `config/acid.toml` - Configuration with the `acid` Redox test suite. Aimed for developers.
- `config/os-test.toml` - Configuration with the `os-test` test suite
- `config/auto-test.toml` - Configuration with automated test suites execution
- `config/sys-build.toml` - Configuration with automated system compilation testing
- `config/tests.toml` - Configuration for tests
- `config/redoxer.toml` - Configuration used to create the Redoxer image
- `config/redoxer-gui.toml` - Configuration used to create the Redoxer GUI image
- `config/aarch64/$BOARD/*.toml` - ARM64 board model specific configurations
- `config/riscv64gc/$BOARD/*.toml` - RISC-V board model specific configurations
- `config/$ARCH/redoxer.toml` - CPU-specific Redoxer configuration
- `config/$ARCH/full.toml` - Configuration with all recipes enabled in the package server
- `config/$ARCH/ci.toml` - Package server configuration, recipes added here become packages on the [build server](https://static.redox-os.org/pkg/). Aimed for packagers and developers.
- `config/$ARCH/jeremy.toml` - The configuration of [Jeremy Soller](https://soller.dev/) (creator/BDFL of Redox) with the recipes that he is testing in the moment.

### Build System Files

- `build` - The directory where the build system will place the final image. Usually `build/$(ARCH)/$(CONFIG_NAME)`, e.g. `build/x86_64/desktop`
- `build/$ARCH/your-config/harddrive.img` - The Redox image file, to be used by QEMU or VirtualBox for virtual machine execution on a Unix-like host.
- `build/$ARCH/your-config/redox-live.iso` - The Redox bootable image file, to be used on real hardware for testing and possible installation.
- `build/$ARCH/your-config/fetch.tag` - An empty file that, if present, tells the build system that the downloading of recipe sources is done.
- `build/$ARCH/your-config/repo.tag` - An empty file that, if present, tells the build system that all recipes required for the Redox image have been successfully built. **The build system will not check for changes to your code when this file is present.** Use `make rebuild` to force the build system to check for changes.
- `build/podman` - The directory where Podman Build places the container user's home directory, including the container's Rust installation. Use `make container_clean` to remove it. In some situations, you may need to remove this directory manually, possibly with root privileges.
- `build/container.tag` - An empty file, created during the first Podman build, so a Podman build knows when a reusable Podman image is available. Use `make container_clean` to force a rebuild of the Podman image on your next `make rebuild` run.
- `build/logs/$TARGET/recipe.log` - Where recipe build logs are stored.

### Cookbook

- `prefix/*` - Tools used by the Cookbook system. They are normally downloaded during the first system build (if you are having a problem with the build system, you can remove the `prefix` directory and it will be recreated during the next build).
- `repo` - Contains all packaged recipes.
- `web` - Contains optional generated web content for `repo`.
- `recipes/recipe` - A recipe (software port) directory (represented as `recipe`), this directory holds the `recipe.toml` file.
- `recipes/recipe/recipe.toml` - The recipe configuration file, this configuration contains instructions for downloading Git repositories or tarballs, then creating executables or other files to include in the Redox filesystem. Note that a recipe can contain dependencies that cause other recipes to be built, even if the dependencies are not otherwise part of your Redox build.

(To learn more about the recipe system read the [Porting Applications using Recipes](./porting-applications.md) page)

- `recipes/recipe/recipe.sh` - The old recipe configuration format (can't be used as dependency of a recipe with a TOML syntax).
- `recipes/recipe/source.tar` - The tarball of the recipe (renamed).
- `recipes/recipe/source` - The directory where the recipe source is extracted or downloaded.
- `recipes/recipe/target` - The directory where the recipe binaries are stored.
- `recipes/recipe/target/${TARGET}` - The directory for the recipe's binaries of the CPU architecture.
- `recipes/recipe/target/${TARGET}/build` - The directory where the recipe build system runs its commands.
- `recipes/recipe/target/${TARGET}/stage` - The directory where recipe binaries go before the packaging, after `make all`, `make rebuild` and `make image` the [installer](https://gitlab.redox-os.org/redox-os/installer) will extract the recipe package on the QEMU image, generally at `/usr/bin` or `/usr/lib` in a Redox filesystem hierarchy.
- `recipes/recipe/target/${TARGET}/sysroot` - The directory where recipe build dependencies (libraries) are shared, for example: `*.so`, `*.a` and `cmake` files.
- `recipes/recipe/target/${TARGET}/toolchain` - The directory where recipe tool dependencies (toolchain) are shared, for example: binaries.
- `recipes/recipe/target/${TARGET}/stage.pkgar` - Redox package file.
- `recipes/recipe/target/${TARGET}/stage.toml` - Contains the runtime dependencies of the package and is part of both package formats.

## GNU Make Commands

You can combine `make` commands, but order is significant. For example, `make r.games image` will build the `games` recipe and create a new Redox image, but `make image r.games` will make the Redox image before the recipe building, thus the new recipe binary will not be included on your Redox filesystem.

### Build System

- `make pull` - Update the source code of the build system without building.
- `make cookbook` - Update Cookbook binaries with local changes (when `make pull` is not used)
- `make all` - Builds the entire system, checking for changes and only building as required. Only use this for the first build. If the system was successfully built previously, this command may report `Nothing to be done for 'all'`, even if some recipes have changed. Use `make rebuild` instead.
- `make rebuild` - Update all binaries from recipes with source code changes (it doesn't detect changes on the Redox toolchain). This should be your normal `make` target.
- `make rebuild-push` - Similar to `make rebuild` but push updated recipes instead of a image rebuild, use this to preserve your changes on the Redox image after a full update (it will update downloaded packages if `REPO_BINARY` is enabled)
- `make prefix` - Download the Rust/GCC forks and build relibc.
- `make fstools` - Build the Redox image builder (installer), Cookbook and RedoxFS.
- `make fstools_clean` - Clean the image builder, Cookbook and RedoxFS binaries.
- `make fetch` - Update recipe sources, according to each recipe, without building them. Only the recipes that are included in your `(CONFIG_NAME).toml` are downloaded. Does nothing if `$(BUILD)/fetch.tag` is present. You won't need this.
- `make unfetch` - Clean all recipe sources.
- `make cook` - Build recipes enabled in the active filesystem configuration
- `make repo` - Package the recipe binaries, according to each recipe. Does nothing if `$(BUILD)/repo.tag` is present. You won't need this.
- `make repo_clean` - Clean all recipe binaries
- `make repo_clean_target` - Clean all recipe binaries compiled to the active CPU architecture (`ARCH=value` environment variable)
- `make repo-lock` - Lock the commit hashes of recipe sources using a Git repositories
- `make repo-unlock` - Unlock the commit hashes of recipe sources using a Git repositories
- `make repo-rollback` - Return to a specific Cookbook commit hash for debugging, don't work with commits from before 2026
- `make clean` - Clean all recipe binaries and packages (Note that `make clean` may require some tools to be built).
- `make static_clean` - Clean all statically linked recipe binaries
- `make distclean` - Clean all recipe sources, binaries, and packages (**please backup or submit your source changes before the execution of this command**).
- `make find` - Show the recipe packages location
- `make tree` - Show all recipe and package dependencies from the current filesystem configuration that will be built and pushed
- `make repo-tree` - Show all recipe dependencies (`build.dependencies` data type) that will be built, also check what dependencies were built or not
- `make image-tree` - Show the package dependencies (`package.dependencies` data type) that will be pushed into the Redox image
- `make image` - Builds a new QEMU image, `build/harddrive.img`, without checking if any recipes have changed. It can save you some time if you are just updating one recipe with `make r.recipe`
- `make push` - Only install recipes with new changes in an existing Redox image (it can still be used after `make c.--all` or `make u.--all` execution)
- `make install` - Install the recipe binaries in the system for self-hosted development testing
- `make mount` - Mounts the Redox image as a filesystem at `$(BUILD)/filesystem`. **Do not use this if QEMU is running**, and remember to use `make unmount` as soon as you are done. This is not recommended, but if you need to get a large file onto or off of your Redox image, this is available as a workaround.
- `make unmount` - Unmounts the Redox image filesystem. Use this as soon as you are done with `make mount`, and **do not start QEMU** until this is done.
- `make live` - Creates a bootable image, `build/livedisk.iso`. Recipes are not usually rebuilt.
- `make popsicle` - Flash the Redox bootable image on your USB device using the [Popsicle](https://github.com/pop-os/popsicle) tool (the program executable must be present on your shell `$PATH` environment variable, you can get the executable by extracting the AppImage, installing from the package manager or building from source)
- `make mount_live` - Mount the live disk ISO
- `make env` - Creates a shell with a build environment configured to use the Redox toolchain. If you are using Podman Build it will change your current terminal shell to the container shell, you can use it to update crates of Rust programs or debug build issues such as missing packages (if you are using the Podman Build you can only use this command in one terminal shell, because it will block the build system directory access from other Podman shell)

### Podman

- `make container_shell` - Open the GNU Bash shell of the Podman container as the active shell of your terminal, it's logged as the `podman` user without `root` privileges (don't use this command to replace the `make env` command because it don't setup the Redox toolchain in the Podman container shell)
- `make container_clean` - This will discard images and other files created by Podman.
- `make container_touch` - If you have removed the file `build/container.tag`, but the container image is still usable, this will recreate the `container.tag` file and avoid rebuilding the container image.
- `make container_kill` - If you have started a build using Podman Build, and you want to stop it, `Ctrl-C` may not be sufficient. Use this command to terminate the most recently created container.

### Recipe

(The `recipe` part in `make x.recipe` is the recipe directory name)

(Recipe target options use the `make x.--option-name` syntax, any recipe target (x) can be run in all previously used recipes (remembered at `cookbook.lock`) using the `--all` option, which has variants)

- `make lc.recipe` (**use before doing local changes to a recipe source**) - Set the recipe rule to `local`, which does the following things:

  - Disable automatic remote Git repository fetch to prevent the breakage of local changes and clean existing recipe binaries
  - Automatically download sources if they don't exist
  - Enable source compilation with pre-built dependencies when `REPO_BINARY` is enabled

- `make f.recipe` (abbreviation of `fetch`) - Download one or multiple recipe sources
- `make f.--all-binaries` - Update all previously downloaded recipe packages
- `make r.recipe` (abbreviation of `repo`) - Build one or multiple recipes, checking if the recipe source has changed, and creating the executable, etc. e.g. `make r.games` (you can't use this command to replace the `make all`, `make fstools` and `make prefix` commands because it don't trigger them, make sure to run them before to avoid errors)

  - Meta-packages need the `--with-package-deps` option, for example: `make r.meta-package,--with-package-deps`
  - The recipe is built even if it's not in your filesystem configuration.
  - This command will continue where you stopped the build process, it's useful to save time if you had a compilation error and patched a crate

- `make ri.recipe` - Build or rebuild and install the recipe to Redox
- `make p.recipe` (abbreviation of `push`) - Install one or multiple recipe packages to an existing Redox image (it can still be used after `make c.recipe` or `make u.recipe` execution)
- `make p.--all-compiled` - Install all compiled recipes to Redox image
- `make i.recipe` (abbreviation of `install`) - Install a recipe to Redox for self-hosted development testing
- `make bc.recipe` - Set the recipe rule to `binary` (pre-built package) and clean existing recipe binaries
- `make sc.recipe` - Set the recipe rule to `source` (enable compilation) and clean existing recipe binaries
- `make nc.recipe` - Set the recipe rule to `ignore` (disable installation on Redox image) and clean existing recipe binaries
- `make cc.recipe` - Reset recipe rule to default (`source`) and clean existing recipe binaries
- `make c.recipe` (abbreviation of `clean`) - Clean one or multiple recipe binaries, while preserving packages.
- `make u.recipe` (abbreviation of `unfetch`) - Clean one or multiple recipe source code and binaries, while preserving packages (**please backup or submit your source changes before the execution of this command**)
- `make u.--all` - Remove all previously downloaded source/binaries and preserve recipe packages
- `make rt.recipe` (abbreviation of `repo-tree`) - Show the recipe dependencies that will be built, also check what dependencies were built or not
- `make pt.recipe` (abbreviation of `push-tree`) - Show the package dependencies that will be pushed into the Redox image
- `make rp.recipe` - A shortcut for `make r.recipe p.recipe`
- `make rp.--all-binaries` - Install all downloaded recipe packages to Redox image
- `make cr.recipe` - A shortcut for `make c.recipe r.recipe`
- `make crp.recipe` - A shortcut for `make c.recipe r.recipe p.recipe`
- `make cri.recipe` - A shortcut for `make c.recipe r.recipe i.recipe`
- `make uc.recipe` - A shortcut for `make u.recipe c.recipe`
- `make ur.recipe` - A shortcut for `make u.recipe r.recipe` (**please backup or submit your source changes before the execution of this command**)
- `make ucrp.recipe` - A shortcut for `make u.recipe c.recipe r.recipe p.recipe`
- `make ucri.recipe` - A shortcut for `make u.recipe c.recipe r.recipe i.recipe`
- `make ucf.recipe` - A shortcut for `make u.recipe c.recipe f.recipe`
- `make bcr.recipe` - A shortcut for `make bc.recipe r.recipe`
- `make bcrp.recipe` - A shortcut for `make bc.recipe rp.recipe`
- `make scr.recipe` - A shortcut for `make sc.recipe r.recipe`
- `make scrp.recipe` - A shortcut for `make sc.recipe rp.recipe`
- `make lcrp.recipe` - A shortcut for `make lc.recipe rp.recipe`
- `make x.--category` - Run any recipe target (x) in all recipes
- `make x.--category-directory-name` - Run any recipe target (x) in all recipes of some category directory at `recipes` (like `make u.--category-wip` which clean all recipe sources and binaries from the `wip` directory, for example), if you need to use a sub-category use `--category-directory-name/subdirectory`

All recipe targets also support multiple recipe entries by separating each recipe name with a comma. for example: `make f.recipe1,recipe2` will download the sources of `recipe1` and `recipe2`

### QEMU/VirtualBox

- `make qemu` - Boot Redox in QEMU, if a `build/harddrive.img` file exists QEMU will run using that image. If you want to force a rebuild first, run the `make rebuild qemu` command. Sometimes `make qemu` will detect changes and rebuild, but this is not typical. If you are interested in a particular combination of QEMU command line options, have a look through `mk/qemu.mk`
- `make qemu gpu=no` - Start QEMU without a GUI (disables Orbital).
- `make qemu gpu=virtio` - Start QEMU with the VirtIO GPU driver.
- `make qemu audio=no` - Disable all sound drivers.
- `make qemu usb=no` - Disable all USB drivers.
- `make qemu uefi=yes` - Enable the UEFI boot loader (it supports more screen resolutions).
- `make qemu live=yes` - Fully load the Redox image to RAM.
- `make qemu disk=nvme` - Boot Redox from a NVMe interface (high-performance SSD emulation).
- `make qemu disk=usb` - Boot Redox from a virtual USB device.
- `make qemu disk=cdrom` - Boot Redox from a virtual CD-ROM disk.
- `make qemu kvm=no` - Start QEMU without the [Linux KVM](https://en.wikipedia.org/wiki/Kernel-based_Virtual_Machine) acceleration if it's not supported.
- `make qemu iommu=yes` - Start QEMU with [IOMMU](https://en.wikipedia.org/wiki/Input-output_memory_management_unit) enabled.
- `make qemu share=/path/to/directory` - Share a host directory with Redox using VirtIO-FS (it requires `virtiofsd` on the host), the directory is available at `/scheme/virtio-fs.host` inside of Redox. Add `:ro` to the end of the directory (`share=/path/to/directory:ro`) to make it read-only.
- `make qemu share="tag1=/path/one tag2=/path/two"` - Share several host directories, each one is available at `/scheme/virtio-fs.<tag>`. Read the [VirtIO-FS Shared Directories](./virtio-fs.md) page for the rules and the troubleshooting.
- `make qemu share=redox` - Share the build system directory itself, it is available at `/scheme/virtio-fs.redox` (it includes the running disk image, read the warning in the [VirtIO-FS Shared Directories](./virtio-fs.md) page). `share="redox=/path"` is a normal share with the tag `redox`.
- `make qemu gdb=yes` - Start QEMU with the GDB configuration enabled, you need to run the `make rp.gdbserver` command before to install the GDB server in the Redox image (persist until the next image creation) or add the `gdbserver` recipe on your filesystem configuration (`gdbserver = {}`) to persist in new images, then run the `make gdb` command in another shell to connect the GDB processes.
- `make gdb` - Connects the host system GDB to the GDB server (`gdbserver` recipe) running inside of Redox in QEMU.
- `make qemu option1=value option2=value` - Cumulative QEMU options are supported.
- `make ch` - Boot Redox in [Cloud Hypervisor](./cloud-hypervisor.md) (x86-64 only), with the serial console on the terminal and the network provided by `passt`. The first run downloads Cloud Hypervisor and its firmware to `build/cloud-hypervisor` directory.
- `make ch-fetch` - Only download Cloud Hypervisor, `ch-remote` and the firmware, without building or starting anything.
- `make ch share=/path/to/directory` - Boot Redox in Cloud Hypervisor and share host directories, the `share` option works the same as in `make qemu`.
- `make ch net=tap` - Boot Redox in Cloud Hypervisor using the `redox0` tap device instead of `passt`. Use the `scripts/ch-tap-setup.sh` script in the build system to create the tap device.
- `make ch net=no` - Boot Redox in Cloud Hypervisor without a network device.
- `make ch-shutdown` - Stop the Cloud Hypervisor virtual machine, run it from another terminal.
- `make virtualbox` - Boot Redox in VirtualBox, it requires the VirtualBox service to be running, run `systemctl status vboxdrv.service` to verify or `akmods; systemctl restart vboxdrv.service` to enable on systems using systemd.

## Environment Variables

- `$(BUILD)` - Represents the `build` directory.
- `$(ARCH)` - Represents the CPU architecture directory at `build`
- `${TARGET}` - Represents the CPU architecture directory at the `recipes/recipe/target` directory
- `$(CONFIG_NAME)` - Represents your filesystem configuration directory at `build/$ARCH`

We recommend that you use these variables with the `"` symbol to clean any spaces on the path, spaces are interpreted as command separators and will break the commands.

Example:

```
"${VARIABLE_NAME}"
```

If you have a directory inside the variable directory you can call it with:

```
"${VARIABLE_NAME}"/directory-name
```

Or

```
"${VARIABLE_NAME}/directory-name"
```

## Git Auto-checkout

The `make rebuild` and `make r.recipe` commands will Git checkout (change the active branch) of the recipe source to `master` (only recipes that fetch Git repositories are affected, thus all Redox components).

If you are working in a separated branch on the recipe source and want to disable this, change the type of your recipe on your filesystem configuration :

```
[packages]
...
your-recipe = "local"
...
```

## Update The Build System

This is the recommended way to update your build system/recipe sources and binaries.

```sh
make pull
```

### Update Redox

This is the recommended way to update the system and applications sources and binaries.

```sh
make rebuild-push
```

(If you need a new Redox image, run the `make rebuild` command)

Or (if you enabled the `REPO_BINARY` environment variable)

```sh
make fetch push
```

(If you need a new Redox image, run the `make fetch push` command)

If you want to just update the system without non-essential programs, run the following command:

```sh
make rp.sys,--with-package-deps
```

Or if you are using Orbital:

```sh
make rp.sys,sys-gui,--with-package-deps
```

Sometimes you need to update the statically linked recipes manually with the `make static_clean rebuild` command or also rebuild all dynamically linked recipes with the `make repo_clean all` command (not needed if `REPO_BINARY` is enabled, except compiled recipes).

If you want to just rebuild the system without non-essential programs, run the following command:

```sh
make crp.sys,--with-package-deps
```

Or if you are using Orbital:

```sh
make crp.sys,sys-gui,--with-package-deps
```

(The Podman container is updated automatically if upstream add new packages to the Containerfile, but you can also force the container image to be updated with the `make container_clean` command)

## Fix Breaking Changes

To learn how to fix breaking changes before and after build system updates read [this](./troubleshooting.md#fix-breaking-changes) section.

### All recipes

To pass the new relibc changes for all recipes (programs are the most common case) you will need to rebuild all recipes, unfortunately it's not possible to use `make rebuild` because it can't detect the relibc changes to trigger a complete rebuild.

To clean all recipe binaries and trigger a complete rebuild, run:

```sh
make repo_clean repo
```

### One Recipe

To pass the new relibc changes to one recipe, run:

```sh
make cr.recipe
```

## Configuration

You can find the global settings on the [Configuration Settings](./configuration-settings.md) page.

### Format

The Redox configuration files use the [TOML](https://toml.io/en/) format, which has a very easy syntax and is very flexible.

You can see what the format supports on the [TOML](https://toml.io/en/v1.0.0) website.

### Filesystem Customization

Read the [Filesystem Customization](./configuration-settings.md#filesystem-customization) section.

## Cross-Compilation

The Redox build system is an example of [cross-compilation](https://en.wikipedia.org/wiki/Cross_compiler). The Redox [toolchain](https://static.redox-os.org/toolchain/) runs on Linux, and produces Redox executables. Anything that is installed with your package manager is just part of the toolchain and does not go on Redox.

In the background, the `make all` command downloads the Redox toolchain to build all recipes (patched forks of rustc, GCC and LLVM).

If you are using Podman (e.g. by using the `podman_bootstrap.sh` script), `make all` will install the Redox toolchain and compile all recipes in a container.

The recipes produce Redox-specific executables. At the end of the build process, these executables are installed inside the QEMU image.

The `relibc` (Redox C Library) provides the Redox [system calls](https://docs.rs/redox_syscall/latest/syscall/) to any software.

- [OSDev article about cross-compilation](https://wiki.osdev.org/Why_do_I_need_a_Cross_Compiler%3F)

## Build Phases

Every build system command/script has phases, read this page to know them.

- [Build Phases](./build-phases.md)

## Scripts

You can use these scripts to perform actions not implemented as `make` commands in the build system.

- To run a script use the following command:

```sh
scripts/script-name.sh input-text
```

The "input-text" is the word used by the script.

### Changelog

- `scripts/changelog.sh` - Show the changelog of all Redox components.

### Recipe Files

Show all files installed by a recipe.

```sh
scripts/find-recipe.sh recipe
```

### Recipe Categories

Run `make` options on some recipe category.

```sh
scripts/category.sh -x category-name
```

Where `x` is your `make` option, it can be `f`, `r`, `c`, `u`, `cr`, `ur` or `uf`

### Include Recipes

Create a list with `recipe = {} #TODO` for quick testing of WIP recipes.

```sh
scripts/include-recipes.sh "TODO.text"
```

You will insert the text after the `#TODO` in the `text` part, it can be found on the `recipe.toml` file of the recipe.

If you want to add recipes to the `ci.toml` filesystem configuration to be available on the package build server, the recipe names must be sorted in alphabetical order, to do this from the output of this script use the following command:

```sh
scripts/include-recipes.sh "TODO.text" | sort
```

### Recipe Analysis

Show the directories and files on the `stage` and `sysroot` directories of some recipe (to identify packaging issues or violations).

```sh
scripts/show-package.sh recipe
```

### Recipe Commit Hash

Show the current Git branch and commit of the recipe source.

```sh
scripts/commit-hash.sh recipe
```

### Package Size

Show the package size of the recipes (`stage.pkgar` and `stage.tar.gz`), it must be used by package maintainers to enforce the [library linking size policy](https://gitlab.redox-os.org/redox-os/cookbook#library-linking).

```sh
scripts/pkg-size.sh recipe
```

### Recipe Location

Show the location of the written recipe.

```sh
scripts/recipe-path.sh recipe
```

### Recipe Match

Search for some text inside the `recipe.toml` of all recipes and show their content.

(Requires `bat` and `ripgrep` to be installed, run `cargo install bat ripgrep` to install)

```sh
scripts/recipe-match.sh "text"
```

### Print Recipe

Show the content of the recipe configuration.

```sh
scripts/print-recipe.sh recipe
```

### Recipe Executables

List the recipe executables to find duplicates and conflicts.

- By default the script will only verify duplicates, if the `-a` option is used it will print the executable names of all compiled recipes
- The `-arm64` option will show the ARM64 recipe executables
- The `-i586` option will show the i586 recipe executables

```sh
scripts/executables.sh
```

### Cargo Update

Download the recipe source and run `cargo update`

```sh
scripts/cargo-update.sh recipe
```

### Dual Boot

- `scripts/dual-boot.sh` - Install Redox in the free space of your storage device and add a boot entry (if you are using the [systemd-boot](https://www.freedesktop.org/wiki/Software/systemd/systemd-boot/) boot loader).

### Ventoy

- `scripts/ventoy.sh` - Create and copy the Redox bootable image to a [Ventoy](https://www.ventoy.net/en/index.html)-formatted device.

### Recipe Debugging (Rust)

- `scripts/backtrace.sh` - Allow the user to copy a Rust backtrace from Redox and retrieve the symbols (use the `-h` option to show the "Usage" message).
