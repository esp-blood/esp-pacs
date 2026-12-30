# esp-pacs v0.1.0-alpha

**Private draft · Source only · ESP32-S3**

Generate 435 ESP32-S3 constants across 18 blocks from a reviewed map.
The [generator](esp-pac/generate.blood) emits a single Blood module.
Its consumer in esp-hal pins this repository by commit and the output by SHA-256.

## Migration and verification

The generator and checks now run in Blood. Regenerate snapshots to refresh
the generator path and hash. The register constants are unchanged.

Run `esp run esp-pac test` here. Use the [upstream comparison](README.md#compare-with-upstream)
to check the 19 Espressif inputs and esp-rs base addresses. CI tests valid
layouts and 16 rejected maps offline. Regenerate the downstream snapshot
when inputs change. This subset does not describe every register, side
effect or valid pin assignment.

## Distribution

See [current terms](LICENSE.md) and [third-party notices](THIRD_PARTY.md).
The proposed dual license for original work is `MIT OR Apache-2.0`.
This draft grants no permission to publish.
