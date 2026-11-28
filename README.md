# usql for TerraMaster TOS

在终端运行 usql，连接受支持的数据库并执行 SQL 查询。上游开发者为 Kenneth Shaw，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）和 `SHA256SUMS`，核对摘要后在应用中心手动安装，也可从应用中心卸载。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-usql/releases)

```sh
usql 'sqlite://sample.sqlite3' -c 'SELECT 2 + 3;'
```

连接外部数据库时，数据库凭据按所用驱动配置。示例使用本地 SQLite 文件。

## 上游与许可证

安装包使用 soarpkgs 固定清单的上游 Linux 可执行文件，并附有许可证。 [上游项目](https://github.com/xo/usql) · [对应版本源码](https://github.com/xo/usql/tree/v0.21.6) · [源码归档](https://github.com/xo/usql/archive/refs/tags/v0.21.6.tar.gz)
