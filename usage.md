# Notes on Usage

## Building in conjunction with [buildroot](https://buildroot.org/).

Using https://github.com/mdavidsaver/buildroot/tree/zcu102

Demo configuration based on buildroot 2021.05 with xilinx 2017.4 kernel.

**Note** This configuration does not produce a u-boot executable (`boot.bin`).
This needs to be obtained separately, or the provided `zynqmp_zcu102_defconfig` needs to be updated to do so.

**Note** With the ZYNQ platform, there is coupling between the xilinx first stage bootloader, u-boot, and the Linux kernel
involving a power management co-processor (PMU) which restricts the range of versions of all three pieces of software which may be used together.

```sh
git clone --branch zcu102 https://github.com/mdavidsaver/buildroot.git
cd buildroot
make zynqmp_zcu102_defconfig
make
# go get some coffee, this will take some time
```

This will produce:

```sh
$ ls output/images/
Image  rootfs.cpio  rootfs.cpio.gz  rootfs.cpio.uboot  zynqmp-zcu102-rev1.0.dtb
```

### Patching the resulting DTB

The resulting device tree binary file `zynqmp-zcu102-rev1.0.dtb` is generic, and does not reflect any user FPGA logic.
This can be added like using the `fdtoverlay` executable.

eg. to apply the example [`system-user.dtsi`](https://github.com/mdavidsaver/linux_iio_bpm/blob/master/system-user.dtsi):

```sh
./output/host/bin/dtc -@ -Hboth -I dts -O dtb \
 -o output/images/system-user.dtbo
 /path/to/linux_iio_bpm/system-user.dtsi
./output/host/bin/fdtoverlay \
  -i output/images/zynqmp-zcu102-rev1.0.dtb \
  -o output/images/zynqmp-zcu102-rev1.0.patched.dtb \
  output/images/system-user.dtbo
```

## Network boot

U-boot configuration to load bitstream and OS from TFTP w/ IP address from DHCP.

Assumes dhcp bootfile is "buildroot/Image".
Setup of DHCP and TFTP services is described elsewhere.

```sh
$ ls /srv/tftp/buildroot
Image  rootfs.cpio.uboot  system.bit.bin  zynqmp-zcu102-rev1.0.dtb
$ sudo cp output/images/{Image,rootfs.cpio.uboot,zynqmp-zcu102-rev1.0.patched.dtb} /srv/tftp/buildroot/
```

Long form configuration for manual execution.  Note that `$fdt_addr` is used twice.  First as scratch space for a bitstream file, then overwritten with a device tree binary.

```
setenv autoload no
setenv kernel_addr 0x80000
setenv initrd_addr 0x2000000
setenv fdt_addr 0x4000000
setenv boot_dir "buildroot/"
setenv bin_name "system.bit.bin"
setenv image_name "Image"
setenv initrd_name "rootfs.cpio.uboot"
setenv fdt_name "zynqmp-zcu102-rev1.0.patched.dtb"
dhcp
tftpboot ${fdt_addr} ${boot_dir}/${bin_name}
fpga info 0
fpga load 0 ${fdt_addr} ${filesize}
tftpboot ${kernel_addr} ${boot_dir}/${image_name}
tftpboot ${initrd_addr} ${boot_dir}/${initrd_name}
tftpboot ${fdt_addr} ${boot_dir}/${fdt_name}
booti ${kernel_addr} ${initrd_addr} ${fdt_addr}'
```

Condensed configuration

```
setenv autoload no
setenv kernel_addr 0x80000
setenv initrd_addr 0x2000000
setenv fdt_addr 0x4000000
setenv boot_dir "buildroot/"
setenv bin_name "system.bit.bin"
setenv image_name "Image"
setenv initrd_name "rootfs.cpio.uboot"
setenv fdt_name "zynqmp-zcu102-rev1.0.patched.dtb"
setenv netboot 'dhcp && tftpboot ${fdt_addr} ${boot_dir}/${bin_name} && fpga info 0 && fpga load 0 ${fdt_addr} ${filesize} && tftpboot ${kernel_addr} ${boot_dir}/${image_name} && tftpboot ${initrd_addr} ${boot_dir}/${initrd_name} && tftpboot ${fdt_addr} ${boot_dir}/${fdt_name} && booti ${kernel_addr} ${initrd_addr} ${fdt_addr}'
setenv modeboot netboot
setenv bootcmd 'run $modeboot'
saveenv
```

