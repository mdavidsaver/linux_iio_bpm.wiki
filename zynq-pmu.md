# ZYNQ platform an PMU firmware version madness

Those who unwisely mix and match u-boot and Linux versions for Xilinx ZYNQ and ZYNQMP may become familiar with:

```
[    0.015917] bootconsole [cdns0] disabled
```

## Early boot console

The first order of business is to figure out why.
This may be done by changing the linux kernel command line arguments to include an appropriate `console=...`.
For a zcu102 board, this is `console=ttyPS0,115200n8`.

There are three places where the linux command line may be set.

1. From the device tree `/chosen` section

```
    chosen {
        bootargs = "earlycon clk_ignore_unused console=ttyPS0,115200n8";
        stdout-path = "serial0:115200n8";
    };
```

2. In the Linux kernel configuration

```
CONFIG_CMDLINE="earlycon clk_ignore_unused console=ttyPS0,115200n8"
CONFIG_CMDLINE_FORCE=y
```

3. In the U-boot `bootargs` environment variable.

```
setenv bootargs "earlycon clk_ignore_unused console=ttyPS0,115200n8"
```

I recommend setting them all, although it seems like u-boot wins.  `CONFIG_CMDLINE_FORCE=y` apparently isn't always forceful enough...

## PMU version mis-match

With luck, the boot process will go further and show an error like the following.

```
[    0.048617] Kernel panic - not syncing: zynqmp_plat_init power management API version error. Expected: v0.3 - Found: v1.1
...
```

The "Found:" PMU firmware version is also printed by the Xilinx FSBL.  eg.

```
Xilinx Zynq MP First Stage Boot Loader 
Release 2019.1   Aug 16 2021  -  20:32:07
...
PMUFW:  v1.1
```

This error actually comes from [`zynqmp_firmware_probe()`](https://github.com/Xilinx/linux-xlnx/blob/85077014c1d2f88d7ab1c10ec7643c73c4da66ac/drivers/firmware/xilinx/zynqmp.c#L2160) in `drivers/firmware/xilinx/zynqmp.c`.

`ZYNQMP_PM_VERSION` is found either in [`include/linux/firmware/xlnx-zynqmp.`](https://github.com/Xilinx/linux-xlnx/blob/af88f405134da108f814cfdf5eac9f2b60f2b800/include/linux/firmware/xlnx-zynqmp.h#L19-L20)
