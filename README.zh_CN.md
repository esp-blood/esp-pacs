# esp-pacs

<a href="README.md">English</a> · [发布说明](RELEASE_NOTES.md) · [寄存器格式](docs/registers.md) · [生成器](esp-pac/generate.blood)

从经过审查的映射表生成 **ESP32-S3 外设寄存器的 Blood 常量**。本仓库维护
esp-blood 的寄存器数据和生成器。输出为单个 Blood 源文件，可供 HAL 离线编译。

v0.1.0-alpha 预览版覆盖 18 个外设模块的 435 个常量。例如，
`PAC_GPIO_OUT_W1TS` 表示地址 `0x60004008`。寄存器读写、访问顺序和副作用由 HAL 处理。

## 生成与检查

在仓库根目录运行离线检查，并将文件生成到临时目录。请使用 Blood 0.0.27
和 POSIX shell，并将 `esp-tools` 提供的 `esp` 启动器加入 `PATH`。

```bash
esp run esp-pac test
out=$(mktemp -d)
esp run esp-pac "$out/pac.blood"
esp run esp-pac --check "$out/pac.blood"
```

生成器会覆盖指定的目标文件。检查模式只读，文件缺失或过期时会失败。CI 运行离线测试，
包括共用寄存器布局检查和 16 个无效映射表用例。

## 比对上游

将 `IDF_SOURCE` 设为本地的[指定版本 Espressif 源码](https://github.com/espressif/esp-idf/tree/7101770dc6db2667b3c477cc31365dd1acd6db4e)
根目录。将 `ESP_PACS_SOURCE` 设为本地的[指定版本 esp-rs 仓库](https://github.com/esp-rs/esp-pacs/tree/a3fedc7cd9050873a2a09970f7daca1abaf3a3ff)
根目录。两个选项可单独使用。

```bash
esp run esp-pac test --headers "$IDF_SOURCE" \
    --esp-pacs "$ESP_PACS_SOURCE/esp32s3/src/lib.rs"
```

第一项检查核验 19 个头文件的摘要，调用主机预处理器（`cc -E -dM`）导出宏定义，
再用 Blood 计算宏表达式，逐项比对全部 435 个值。
第二项检查核验 Rust 模块的摘要，并比对全部 18 个基地址。测试只读取本地文件，无需连接开发板。
映射表仅覆盖 ESP32-S3 的部分寄存器，不提供板级引脚分配或外设初始化。

请参阅[许可条款](LICENSE.md)和[第三方声明](THIRD_PARTY.md)。

私有源码预览 · `v0.1.0-alpha` · [当前许可](LICENSE.md) · [生态入口](https://github.com/esp-blood/esp-blood)
