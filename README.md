# Kotvo Releases

Kotvo 的发布件仓库：安装包、签名与更新清单都放在这里。源码在 [kotvoapp/Kotvo](https://github.com/kotvoapp/Kotvo)（私有仓库）。

本仓库只存产物，文件全部由 GitHub Actions 写入，请勿手工修改。

## 这里有什么

| 资产 | 说明 |
| --- | --- |
| `Kotvo_<version>_x64-setup.exe` / `_arm64-setup.exe` | Windows NSIS 安装器（同时上传 `.sig`） |
| `Kotvo_<version>_<arch>.dmg` | macOS 手动下载用磁盘镜像 |
| `Kotvo_<version>_<arch>.app.tar.gz` | macOS 自动更新包（更新器解包安装用） |
| `kotvo-channel` release 下的 `stable.json` / `beta.json` / `nightly.json` | 客户端拉取的更新清单 |

## 更新清单

客户端按 `nightly → beta → stable` 的顺序请求启用的渠道，取第一个拿到清单的渠道：

```
https://github.com/kotvoapp/releases/releases/download/kotvo-channel/<channel>.json
```

某个渠道还没发过版本时，它的清单文件不存在（HTTP 404），客户端把它当作「该渠道没有更新」并继续问下一个渠道。
