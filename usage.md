# Notes on Usage

## Building in conjunction with [buildroot](https://buildroot.org/).

Some additional kernel configuration is required.

```
CONFIG_UIO=y
CONFIG_IIO=y
CONFIG_IIO_BUFFER=y
CONFIG_IIO_BUFFER_DMAENGINE=y
```

Note that prior to Linux 5.10, the `IIO_BUFFER_DMA` and `CONFIG_IIO_BUFFER_DMAENGINE` options can not be selected directly.  Apply patch:

https://github.com/torvalds/linux/commit/3cd137f591e18588f730a2c53f291d65382050d0

[mdavidsaver/buildroot](https://github.com/mdavidsaver/buildroot/tree/nsls2-20210818) includes configuration to build and install this package as part of the normal buildroot process.

## Network boot

U-boot configuration to load bitstream and OS from TFTP w/ IP address from DHCP.

Assumes dhcp bootfile is "buildroot/Image".

```sh
$ ls /srv/tftp/buildroot
Image  rootfs.cpio.uboot  system.bit.bin  zynqmp-zcu102-rev1.0.dtb
```

Long form configuration for manual execution.  Note that `$fdt_addr` is used twice.  First as scratch space for bitstream file, the overwritten with a device tree binary.

```
setenv bin_name "buildroot/system.bit.bin"
setenv kernel_addr 0x80000
setenv initrd_addr 0x2000000
setenv initrd_name "buildroot/rootfs.cpio.uboot"
setenv fdt_addr 0x4000000
setenv fdt_name "buildroot/zynqmp-zcu102-rev1.0.patch.dtb"
dhcp ${kernel_addr}
tftpboot ${fdt_addr} ${bin_name}
fpga info 0
fpga load 0 ${fdt_addr} ${filesize}
tftpboot ${initrd_addr} ${initrd_name}
tftpboot ${fdt_addr} ${fdt_name}
booti ${kernel_addr} ${initrd_addr} ${fdt_addr}'
```

Condensed configuration

```
setenv bin_name "buildroot/system.bit.bin"
setenv kernel_addr 0x80000
setenv initrd_addr 0x2000000
setenv initrd_name "buildroot/rootfs.cpio.uboot"
setenv fdt_addr 0x4000000
setenv fdt_name "buildroot/zynqmp-zcu102-rev1.0.patch.dtb"
setenv netboot 'dhcp ${kernel_addr} && tftpboot ${fdt_addr} ${bin_name} && fpga info 0 && fpga load 0 ${fdt_addr} ${filesize} && tftpboot ${initrd_addr} ${initrd_name} && tftpboot ${fdt_addr} ${fdt_name} && booti ${kernel_addr} ${initrd_addr} ${fdt_addr}'
setenv modeboot netboot
setenv bootcmd 'run $modeboot'
saveenv
```

