# bottom for TerraMaster TOS

使用 `btm` 在终端查看系统指标和进程。上游开发者为 Clement Tsang，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-bottom/releases)

以简洁模式打开终端界面，查看 CPU、内存和进程。按 `q` 退出。

```sh
btm --basic
```

## 隐私与来源

程序按当前用户权限读取本机资源和进程数据，在终端展示。可以在用户配置目录保存界面偏好。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://clementtsang.github.io/bottom) · [二进制发行](https://github.com/ClementTsang/bottom/releases/tag/0.15.0)
