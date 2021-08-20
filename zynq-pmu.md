# ZYNQ platform an PMU firmware version madness

Those who unwisely mix and match u-boot and Linux versions for Xilinx ZYNQ and ZYNQMP may become familiar with:

```
PMUFW:  v1.1
...
[    0.015917] bootconsole [cdns0] disabled
```

In brief.  With ZYNQ, Kenrel >= xilinx-v2018.1 requires PMU firmware `>= v1.0`.
Kernel <= xilinx-v2017.4 requires PMU firmware `v0.3`

## Early boot console

The first order of business is to figure out why.
This may be done by changing the linux kernel command line arguments to include an appropriate `console=...`.
For a zcu102 board, this is `console=ttyPS0,115200n8`.

There are three places where the linux command line may be set.
If in doubt, set them all.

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

`ZYNQMP_PM_VERSION` was found first in `include/linux/soc/xilinx/zynqmp/firmware.h`, then later moved to `include/linux/firmware/xlnx-zynqmp.h`.
