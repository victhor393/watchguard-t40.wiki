# Bootloader problems

Unfortunately, the Firebox T40 cannot boot a `aarch64` live USB directly, as implemented by most Linux distributions, as they rely on an EFI secondary bootloader (like GRUB), and while the U-Boot shipped by WatchGuard on this product does feature EFI support, it is broken, and crashes while trying to launch GRUB. However, there are other boot methods available on the device's bootloader, fortunately for us - in this case, we used the extlinux boot method.

# Building the device tree

The Freescale Layerscape series is reasonably well supported by the mainline kernel, so we should be able to boot most Linux distributions (bootloader bugs aside) without modifications, other than a device tree file for our device. We cannot rely on the device tree provided by U-Boot, as the downstream kernel from the Freescale LSDK (as used by WatchGuard) contains a few differences that make it not fully compatible with mainline. It is enough to boot the system, although some peripherals are not functional.

To that end, a device tree suitable for the mainline kernel is made available in this repository - `ls1043aqds_t40.dts`. It should provide for a usable experience, with a working serial console, USB, Ethernet interfaces and `cpufreq`.

1. Download and extract a suitable kernel source archive, such as the version used by the distribution you intend to run
2. Copy the `ls1043aqds_t40.dts` file to `arch/arm64/boot/dts/freescale/`
3. Add the device tree file to the `Makefile` inside this path by adding this line: `dtb-$(CONFIG_ARCH_LAYERSCAPE) += ls1043aqds_t40.dtb`, near the other LS1043A boards.
4. Build the device tree binaries with `ARCH=arm64 make dtbs`, which should generate the `ls1043aqds_t40.dtb` file.

# Building an openSUSE image

The KIWI-ng image building tool can be used to construct an openSUSE image that can be booted using extlinux.

In this repository, an `appliance.kiwi` file is provided, which should allow a very bare-bones openSUSE image to be built. It is not specific to this device, as it uses the default openSUSE kernel and file system. The only thing we need to add is the extlinux configuration file for U-Boot and the device tree file.

The following command can be used to generate an image:

`sudo kiwi-ng --debug --target-arch=aarch64 --profile=Disk --type=kis system build --description ./ --set-repo https://download.opensuse.org/ports/aarch64/tumbleweed/repo/oss/ --target-dir /tmp/myimage`

(read the [KIWI-ng](https://osinside.github.io/kiwi/) documentation for more information)

Check the target directory for the following build artifacts:
1. `kiwi-test-image-live-disk.aarch64-x.y.z.initrd` (initrd, which is not copied into the target filesystem, for some reason)
2. `kiwi-test-image-live-disk.aarch64-x.y.z` (disk image)

# Copying the image to a USB drive

These steps can be modified to run other Linux distributions, adapt as needed. The only thing that's really important is the `extlinux.conf` file, it should be configured correctly so that U-Boot finds the kernel and initrd we want to boot.

1. Write the disk image to a USB flash drive of some kind, and mount the filesystem on the USB drive afterwards.
2. Create a file named `extlinux.conf` inside directory `/boot/extlinux/` on the USB drive.
3. Write the following to the `extlinux.conf` file created previously:
```
TIMEOUT 10
DEFAULT primary
MENU TITLE openSUSE
LABEL Watchguard T40
      MENU LABEL Watchguard T40 (LS1043A)
      LINUX /boot/Image
      INITRD /boot/initrd
      FDT /boot/dtb/ls1043aqds_t40.dtb
      APPEND root=UUID=<insert UUID of filesystem on USB drive here> rw modprobe.blacklist=optee modprobe.blacklist=at803x
```
4. Use `ls -l` to identify where the `/boot/initrd` symlink in the USB drive leads to (it should be broken), copy and rename the generated initrd into `/boot`, such that the `/boot/initrd` symlink links to this file.
5. Copy the `ls1043aqds_t40.dtb` file we generated previously to `/boot/dtb` in the USB drive. At this point, it should be ready to go.
6. Unmount, unplug the USB drive and plug it into the device.

# Bootloader configuration

With the USB drive prepared, turn on the device and interrupt the boot process by pressing Ctrl+C at the boot options menu, enter the password  set during the bootloader patching step, and use the following command to boot from USB:

`setenv ramdisk_addr_r 0x85000000; run bootcmd_usb0`

If you have more than one USB storage device plugged in, you may have to set a different device number to get it to boot:

`setenv ramdisk_addr_r 0x85000000; setenv devnum <your device number here>; run usb_boot`

That's it, your device should boot from the USB drive now. Keep in mind this change is not permanent - you may need to change the default `bootcmd` if you want to boot from USB by default.