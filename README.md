# esp-pacs

<a href="README.zh_CN.md">简体中文</a> · [Release notes](RELEASE_NOTES.md) · [Register format](docs/registers.md) · [Generator](esp-pac/generate.py)

Generate **ESP32-S3 peripheral register constants for Blood** from a
reviewed map. This repository owns the register data and generator for
esp-blood. Its output is a single Blood source file that the HAL can
compile offline.

The v0.1.0-alpha preview covers 435 constants across 18 peripheral blocks.
For example, `PAC_GPIO_OUT_W1TS` is the address `0x60004008`.
The HAL owns register reads, writes, ordering and side effects.

## Generate and check

From the repository root, run the offline checks and generate a file in
a temporary directory. These steps need only Python 3.12 and a POSIX shell.

```bash
python3 tests/check-pac.py
out=$(mktemp -d)
python3 esp-pac/generate.py "$out/pac.blood"
python3 esp-pac/generate.py --check "$out/pac.blood"
```

The generator replaces the named destination. Check mode leaves it
untouched and fails on missing or stale output. CI runs the offline
tests, including shared register layouts and 16 deliberately invalid maps.

## Compare with upstream

Set `IDF_SOURCE` to a local copy of the [pinned Espressif tree](https://github.com/espressif/esp-idf/tree/7101770dc6db2667b3c477cc31365dd1acd6db4e).
Set `ESP_PACS_SOURCE` to the root of the [pinned esp-rs checkout](https://github.com/esp-rs/esp-pacs/tree/a3fedc7cd9050873a2a09970f7daca1abaf3a3ff).
Either option can run independently.

```bash
python3 tests/check-pac.py --headers "$IDF_SOURCE" \
    --esp-pacs "$ESP_PACS_SOURCE/esp32s3/src/lib.rs"
```

The first check verifies 19 header digests and compiles C17 assertions
with host `cc` for every value. The second verifies the Rust module
digest and compares all 18 base addresses. The tests use local files
and do not access a board. The map covers selected registers on ESP32-S3
only. It provides no board pin assignments or peripheral initialization.

See [license terms](LICENSE.md) and [third-party notices](THIRD_PARTY.md).

Private source preview · `v0.1.0-alpha` · [Current terms](LICENSE.md) · [Ecosystem](https://github.com/esp-blood/esp-blood)
