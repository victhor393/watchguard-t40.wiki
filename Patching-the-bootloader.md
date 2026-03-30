# U-Boot password

To interrupt the boot process, hold Ctrl+C as the boot menu appears. A password prompt will appear; this password is currently unknown.

[This appears to be a feature of WatchGuard products](https://lists.infradead.org/pipermail/lede-commits/2023-March/017537.html), and, as described in the OpenWrt mailing list, it is a hard-coded SHA1 hash. So, as described in the linked post, we need to patch this hash to one that maps to a known value, so we can access the bootloader command line. This is a risky process that may damage your device.

# Checking if secure boot is enabled

The author's unit, at least on the firmware version that had been installed at the time of purchase, does not have secure boot enabled.

However, the Layerscape series SoCs feature **QorIQ Trust Architecture** in some (but not all) variants, which can be employed to prevent firmware modification by the end user.

To check secure boot status, look at the Reset Control Word (RCW) printout during boot:

```
Reset Configuration Word (RCW):                                                 
       00000000: 0610000a 0a000000 00000000 00000000                            
       00000010: 45580002 00000012 40044000 c1002000                            
       00000020: 00000000 00000000 00000000 0003fffe                            
       00000030: 20004504 0418320a 00000096 00000001 
```

As per the LS1043A reference manual, the RCW is organized as a 512-bit long bit field. In this case, we are interested in field 202, described as "secure boot enable".

Look for the byte at offset 0x19 on the RCW printout - the third bit corresponds to field 202, and should be set to "0", which indicates secure boot is **disabled**.

**Do not** attempt to modify your device's software if secure boot is **enabled** - this could permanently ruin your device.

# Reading the NOR flash device

To work around the U-Boot password, we must first read out the bootloader that's currently loaded on the NOR flash.

Locate the NOR flash device, an IC with a SO-8 package located close to the big heatsink.

Using an appropriate SPI flash programmer, such as a CH341, FT2232, etc. and a SO-8 clip of some sort (alternatively, it can be desoldered and read off-board), read the flash device. It has a capacity of 4 MB. The SoC uses 1.8 V logic levels, so you must use a 1.8 V level shifter for your programmer.

Look for the hard-coded hash (on the author's own device, it was located at offset `0x16BE18`): `E597301A1D89FF3F6D318DBF4DBA0A5ABC5ECBEA` - same as is described for the Firebox T10 on the OpenWrt mailing list. It is stored in big-endian byte order. Replace it with some other, known, hash, like `7110EDA4D09E062AA5E4A390B0A572AC0D2C0220`, which maps to "1234".

Now, write the image back into the SPI flash. If you have done everything correctly, the device should boot up as normal, however the U-Boot command line can now be accessed with a known password.