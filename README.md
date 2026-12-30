# esp-pacs

<a href="README.zh_CN.md">简体中文</a> · [Release notes](RELEASE_NOTES.md) · [Register format](docs/registers.md) · [Generator](esp-pac/generate.blood)

**esp-pacs** generates ESP32-S3 peripheral register addresses and bit
masks for the [Blood programming language](https://github.com/anomalyco/blood).
The [register map](esp-pac/esp32s3.regs) covers 435 constants across 18
peripheral blocks. For example, the GPIO base `0x60004000` and byte offset
`0x008` give `PAC_GPIO_OUT_W1TS` the address `0x60004008`.

[esp-hal](https://github.com/esp-blood/esp-hal) includes the generated
`pac.blood` file so it can build offline. The HAL handles register reads,
writes, ordering and side effects. Use this repository to inspect the map,
regenerate the file or verify its contents.

## Generate and check

Install host [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27)
with its standard store. Put `blood` and the `esp` launcher from
[esp-tools](https://github.com/esp-blood/esp-tools) on `PATH`.
The launcher needs Bash, a SHA-256 utility and a host compiler.
In a POSIX shell, run these commands from the repository root.

```bash
esp run esp-pac test
out=$(mktemp -d)
esp run esp-pac "$out/pac.blood"
esp run esp-pac --check "$out/pac.blood"
```

The test checks shared layouts and rejects 16 invalid maps. The next steps
write `pac.blood` in a temporary directory and compare it byte for byte with
freshly generated output. Generation replaces the destination. `--check`
leaves the file untouched and fails if it is missing or stale.

## Compare with upstream

Set `IDF_SOURCE` to a local copy of the [pinned Espressif tree](https://github.com/espressif/esp-idf/tree/7101770dc6db2667b3c477cc31365dd1acd6db4e).
Set `ESP_PACS_SOURCE` to the root of the [pinned esp-rs checkout](https://github.com/esp-rs/esp-pacs/tree/a3fedc7cd9050873a2a09970f7daca1abaf3a3ff).
Either option can run independently.

```bash
esp run esp-pac test --headers "$IDF_SOURCE" \
    --esp-pacs "$ESP_PACS_SOURCE/esp32s3/src/lib.rs"
```

- `--headers` verifies the [19 header digests](esp-pac/headers.sha256), runs the host preprocessor (`cc -E -dM`) and evaluates the macros in Blood to compare all 435 values.
- `--esp-pacs` verifies the Rust source digest and compares all 18 peripheral base addresses.

Both checks use local files and need no board. The map covers selected
ESP32-S3 registers. Board pin assignments and peripheral initialization
belong to the application and its drivers.

See [third-party notices](THIRD_PARTY.md) for the register data sources.

Source preview · `v0.1.0-alpha` · [MIT OR Apache-2.0](LICENSE.md) · [Ecosystem](https://github.com/esp-blood/esp-blood)
