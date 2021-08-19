# Notes on Usage

## Building in conjunction with [buildroot](https://buildroot.org/).

Some additional kernel configuration is required.

```
CONFIG_UIO=y
CONFIG_IIO=y
CONFIG_IIO_BUFFER=y
CONFIG_IIO_BUFFER_DMAENGINE=y
```

Note that prior to Linux 5.10, the `IIO_BUFFER_DMA` and `CONFIG_IIO_BUFFER_DMAENGINE` options can not be selected directly.
One way to work around this is to append the following to `drivers/iio/buffer/Kconfig` in the Linux source tree.
Then select the new `BNL_IIO_BUFFER_DMAENGINE` option.

```
config BNL_IIO_BUFFER_DMAENGINE
        tristate "Enables IIO to DMA Engine bridge"
        select IIO_BUFFER_DMAENGINE
        help
          Linux 4.8 provides IIO_BUFFER_DMAENGINE, but has no way to enable
          it for external usage.
```

Alternately, edit the `config` entries for `IIO_BUFFER_DMA` and `CONFIG_IIO_BUFFER_DMAENGINE` and add a description string one the two `tristate` lines.

[mdavidsaver/buildroot](https://github.com/mdavidsaver/buildroot/tree/nsls2-20210818) includes configuration to build and install this package as part of the normal buildroot process.

