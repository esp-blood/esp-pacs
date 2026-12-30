# esp-pacs

<a href="README.md">English</a> · [发布说明](RELEASE_NOTES.md) · [寄存器格式](docs/registers.md) · [生成器](esp-pac/generate.blood)

**esp-pacs** 为 [Blood 语言](https://github.com/anomalyco/blood) 生成 ESP32-S3 外设寄存器地址和位掩码。
[寄存器映射表](esp-pac/esp32s3.regs)覆盖 18 个外设模块的 435 个常量。
例如，GPIO 基地址 `0x60004000` 加上字节偏移量 `0x008`，得到 `PAC_GPIO_OUT_W1TS` 的地址 `0x60004008`。

[esp-hal](https://github.com/esp-blood/esp-hal) 已包含生成的 `pac.blood` 文件，可以离线构建。
寄存器读写、访问顺序和副作用由 HAL 处理。使用本仓库可以查看映射表、重新生成文件或验证文件内容。

## 生成与检查

安装主机版 [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27) 及其配套的标准库，
并将 `blood` 和 [esp-tools](https://github.com/esp-blood/esp-tools) 提供的 `esp` 启动器加入 `PATH`。
启动器需要 Bash、SHA-256 工具和主机编译器。在仓库根目录用 POSIX shell 执行以下命令。

```bash
esp run esp-pac test
out=$(mktemp -d)
esp run esp-pac "$out/pac.blood"
esp run esp-pac --check "$out/pac.blood"
```

测试检查共用的寄存器布局，并确认生成器能拒绝 16 个无效映射表。
后续命令把 `pac.blood` 写入临时目录，再与重新生成的内容逐字节比对。
生成操作会覆盖目标文件。`--check` 只读，文件缺失或过期时会失败。

## 比对上游

将 `IDF_SOURCE` 设为本地的[指定版本 Espressif 源码](https://github.com/espressif/esp-idf/tree/7101770dc6db2667b3c477cc31365dd1acd6db4e)
根目录。将 `ESP_PACS_SOURCE` 设为本地的[指定版本 esp-rs 仓库](https://github.com/esp-rs/esp-pacs/tree/a3fedc7cd9050873a2a09970f7daca1abaf3a3ff)
根目录。两个选项可单独使用。

```bash
esp run esp-pac test --headers "$IDF_SOURCE" \
    --esp-pacs "$ESP_PACS_SOURCE/esp32s3/src/lib.rs"
```

- `--headers` 核验 [19 个头文件的摘要](esp-pac/headers.sha256)，调用主机预处理器（`cc -E -dM`）导出宏定义，再用 Blood 计算宏表达式，逐项比对全部 435 个值。
- `--esp-pacs` 核验 Rust 模块的摘要，并比对全部 18 个外设基地址。

两项检查都使用本地文件，无需连接开发板。映射表仅覆盖 ESP32-S3 的部分寄存器。
板级引脚分配和外设初始化由应用及其驱动负责。

寄存器数据来源见[第三方声明](THIRD_PARTY.md)。

源码预览 · `v0.1.0-alpha` · [MIT OR Apache-2.0](LICENSE.md) · [生态入口](https://github.com/esp-blood/esp-blood)
