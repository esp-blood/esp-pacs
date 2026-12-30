# esp-pacs v0.1.0-alpha

**Source only · ESP32-S3**

Generate a single Blood source file with 435 register addresses and bit
masks across 18 ESP32-S3 peripheral blocks. The [generator](esp-pac/generate.blood)
expands shared I²C and SPI layouts from a [reviewed map](esp-pac/esp32s3.regs).
[esp-hal](https://github.com/esp-blood/esp-hal) pins the generator commit
and the SHA-256 digest of the output for offline builds.

## Migration and verification

The generator and checks now run in Blood. The 435 declarations are
unchanged. [Regenerate the file](README.md#generate-and-check) to refresh
the source paths and digests in its header. Use host Blood 0.0.27 and
`esp` from [esp-tools](https://github.com/esp-blood/esp-tools).

- `esp run esp-pac test` checks the generated declarations and shared layouts and rejects 16 invalid maps.
- `esp run esp-pac --check "$out/pac.blood"` detects missing or stale output without writing to the destination.
- Before updating a consumer snapshot, run both [upstream comparisons](README.md#compare-with-upstream). They check the 435 values against 19 pinned Espressif headers and 18 base addresses against esp-rs.

The map covers selected registers. Drivers still need to handle register
side effects, validate array indices and use the board's pin assignments.

## License

Original source is available under [MIT OR Apache-2.0](LICENSE.md).
See [third-party notices](THIRD_PARTY.md) for separate terms.
