# ESP32-S3 register format

The [map](../esp-pac/esp32s3.regs) records byte addresses from Espressif's
[ESP32-S3 registers](https://github.com/espressif/esp-idf/tree/7101770dc6db2667b3c477cc31365dd1acd6db4e/components/soc/esp32s3/register/soc).
The [header lock](../esp-pac/headers.sha256) lists each SHA-256 and its
path relative to the upstream `components/` directory.

## Read a block

Each block starts with an uppercase instance name prefixed by `@` and a
hexadecimal base address. I2C0 and I2C1 share one layout. SPI2 and SPI3
share another. Put each pair of names and addresses on one line. The
generator emits a separate group of constants per instance.

Register rows contain a name and a three-digit hexadecimal byte offset
in ascending order. Fields follow their register as `NAME=high:low`, with
inclusive decimal bit positions. The generator rejects overlapping windows,
unaligned or out-of-range offsets, repeated names and overlapping fields.
RTC_CNTL, RTC_IO and SENS use 1 KiB address windows. Other blocks use 4 KiB.

## Consume the output

The [generator](../esp-pac/generate.blood) emits private unsigned 32-bit
constants in the `esp32s3_hal` namespace. A register such as
`PAC_UART0_STATUS` holds an absolute address. A field such as
`PAC_UART0_TXFIFO_CNT_MASK` already includes its shift. An indexed
register may only include its first entry. The consumer must validate
the index and apply the documented stride.

The file records the hashes of the generator, map and header lock.
Regenerate after changing any of those inputs. Before updating a consumer
snapshot, run both [source comparisons](../README.md#compare-with-upstream).
The [header check](../esp-pac/upstream.blood) reads the preprocessor’s macro
dump. It rejects missing or unsupported expressions. It resolves
`DR_REG_I2C_BASE` to `REG_I2C_BASE(0)` or `REG_I2C_BASE(1)` before checking
the corresponding I2C registers. The Rust comparison maps GDMA to `DMA`.
A consumer should record the full generator repository commit alongside
the digest of its generated file.
