# Introduction

This guide aims to detail some of my findings on the WatchGuard Firebox T40, its hardware and software. I'm hoping this information will be useful for owners of such devices, who may be interested in reusing these devices as servers or otherwise extend the useful lifespan of this hardware.

# About the device

The WatchGuard Firebox T40 is an enterprise firewall (router), based around a Freescale Layerscape LS1043A SoC. It has a very distinctive appearance, shared with other Firebox products, consisting of a case that is half red plastic, half black metal and a very prominent logo and model designator.

> ## Related models
> WatchGuard produced a few other models in this series that, at least superficially, appear very similar to the T40. These are the:
> * Firebox T20 (has a dual core LS1023A SoC)
> * Firebox T25 (very similar to the T40, if not identical)
> * Firebox T45 (has a higher 1.6 GHz clock speed)
> * Wireless models, ending with -W
> * Cellular models, ending with -CW (these have a different board with one USB port, a SIM card slot, and a few other visible changes)
> 
> While these devices are not covered by this guide, information about them can be found in the WatchGuard hardware guides and sites such as wikidevi.wi-cat.ru and TechInfoDepot.
> 
> This guide may also be useful as a starting point for these other variants.

There are 15 LEDs on the front, arranged in two separate rows, plus an additional "failover" LED.

The back features a total of 5 Gigabit Ethernet ports (one of which is capable of supplying power via POE), 2 USB 5 Gbps ports, a RJ45 serial port with an "industry standard" (Cisco) pinout and a Kycon 3-pin power connector, which accepts a 48 V power supply.

The serial port provides console access to the bootloader (U-Boot) and the operating system. It runs at 115200 baud, 8 data bits, no parity, 1 stop bit, as is typical.

# Inside the case

The case is secured by four Torx (likely T9 or T10? I took mine off with a flathead...) screws on the sides, one of the screws is covered by a tamper-evident ("VOID") sticker. 

The case is opened by sliding the red half of the case forwards, which can be a little difficult, as there is no proper way to grip the front of the case.

Inside, we can find the following components of interest:

* Freescale Layerscape LS1043A SoC (1 GHz), beneath the heatsink
* 4 GB DDR4 RAM
* 4 MB NOR flash, SPI
* an empty spot for a Wi-Fi controller, soldered directly to the PCB
* M.2 2242 slot with a 16 GB SATA SSD

Opening the case is (currently) a requirement, as we need to modify the bootloader image inside this SPI flash.