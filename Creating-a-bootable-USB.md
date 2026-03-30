# Bootloader problems

Unfortunately, the Firebox T40 cannot boot a `aarch64` live USB directly, as implemented by most Linux distributions, as they rely on an EFI secondary bootloader (like GRUB), and while the U-Boot shipped by WatchGuard on this product does feature EFI support, it is broken, and crashes while trying to launch GRUB. However, there are other boot methods available on the device's bootloader, fortunately for us - in this case, we used the extlinux boot method.

# Building the device tree

The Freescale Layerscape series is reasonably well supported by the mainline kernel, so we should be able to boot most Linux distributions (bootloader bugs aside) without modifications, other than a device tree file for our device. We cannot rely on the device tree provided by U-Boot, as the downstream kernel from the Freescale LSDK (as used by WatchGuard to build their software stacks) contains a few differences that make it not fully compatible. It is enough to boot the system, although some peripherals are not functional.

To that end, a device tree suitable for the mainline kernel is made available in this repository - `ls1043aqds_t40.dts`. It should provide for a usable experience, with fully working serial console, USB, Ethernet interfaces and `cpufreq`.

# Building an openSUSE image

The `kiwi-ng` image building tool can be used to construct an openSUSE image that can be booted using extlinux.