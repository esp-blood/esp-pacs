# Register map sources

[esp-rs/esp-pacs](https://github.com/esp-rs/esp-pacs/tree/a3fedc7cd9050873a2a09970f7daca1abaf3a3ff)
is the architectural reference for a separate peripheral access layer.
The checked inputs for the Blood generator are listed in the header lock.

## ESP32-S3 register data

The register map selects block addresses, register offsets and bit fields
from the [ESP-IDF 6.0.2 headers](https://github.com/espressif/esp-idf/tree/7101770dc6db2667b3c477cc31365dd1acd6db4e/components).
The generator expands shared layouts and emits Blood constants with
absolute addresses and shifted masks. The original C headers stay
external. Their [Apache-2.0](LICENSE-APACHE) notices identify Espressif
Systems (Shanghai) CO LTD as the copyright holder.

| Copyright years | Header names |
| --- | --- |
| 2010-2022 | `esp_bit_defs.h` |
| 2010-2025 | `soc.h` |
| 2015-2022 | `esp_assert.h` |
| 2015-2024 | `rtc_cntl_reg.h` |
| 2017-2024 | `apb_saradc_reg.h`, `gdma_reg.h`, `gpio_reg.h`, `ledc_reg.h`, `rtc_io_reg.h`, `sens_reg.h`, `spi_reg.h`, `system_reg.h` |
| 2017-2025 | `i2s_reg.h`, `io_mux_reg.h` |
| 2021-2022 | `reg_base.h`, `rmt_reg.h` |
| 2021-2024 | `i2c_reg.h`, `timer_group_reg.h`, `uart_reg.h` |
