# Bootloader problems

Unfortunately, the Firebox T40 cannot boot a `aarch64` live USB directly, as implemented by most Linux distributions, as they rely on an EFI secondary bootloader (like GRUB), and while the U-Boot shipped by WatchGuard on this product does feature EFI support, it is broken, and crashes while trying to launch GRUB. However, there are other boot methods available on the device's bootloader, fortunately for us - in this case, we used the extlinux boot method.

# Building the device tree

The Freescale Layerscape series is reasonably well supported by the mainline kernel, so we should be able to boot most Linux distributions (bootloader bugs aside) without modifications, other than a device tree file for our device. We cannot rely on the device tree provided by U-Boot, as the downstream kernel from the Freescale LSDK (as used by WatchGuard to build their software stacks) contains a few differences that make it not fully compatible. It is enough to boot the system, although some peripherals are not functional.

To that end, a device tree suitable for the mainline kernel is made available in this repository - `ls1043aqds_t40.dts`. It should provide for a usable experience, with fully working serial console, USB, Ethernet interfaces and `cpufreq`.

1. Download and extract a suitable kernel source archive, such as the version used by the distribution you intend to run
2. Copy the `ls1043aqds_t40.dts` file to `arch/arm64/boot/dts/freescale/`
3. Add the device tree file to the `Makefile` inside this path by adding this line: `dtb-$(CONFIG_ARCH_LAYERSCAPE) += ls1043aqds_t40.dtb`, near the other LS1043A boards.
4. Build the device tree binaries with `ARCH=arm64 make dtbs`. The binary file `ls1043aqds_t40.dtb` will be generated.

# Building an openSUSE image

The `kiwi-ng` image building tool can be used to construct an openSUSE image that can be booted using extlinux.