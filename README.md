# PlugHub 软件更新

这里提供 PlugHub 的 macOS 安装包和应用内更新清单。

- 从 [Releases](https://github.com/hpf284255-pixel/plughub-updates/releases) 下载已发布的 DMG。
- 安装带内置更新源的版本后，从 PlugHub 侧栏底部打开「软件更新」。有新版时，选择「下载更新并重启」。

固定更新清单地址为 `https://raw.githubusercontent.com/hpf284255-pixel/plughub-updates/main/updates.json`。首个版本的安装包和签名清单正在准备。

## 发行

先将 Mac 构建的 DMG 加到对应的 GitHub Release，完整下载并核对 SHA-256。用与 App 内置公钥对应的 Ed25519 私钥生成 `updates.json`，再提交到 `main` 的根目录。签名私钥由发布方保存在签名电脑上。
