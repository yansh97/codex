# Codex 模型目录

| 预设 | 模型目录 | 收录模型 | 自动审查模型 |
| --- | --- | --- | --- |
| 核心 | [models.core.json](./models.core.json) | Sol、Astra | Sol |
| 完整 | [models.full.json](./models.full.json) | Luna、Terra、Sol、Astra | Luna |

各预设只收录所列系列的最新版。默认推理强度为 `high`，上下文窗口默认为 272,000 token，最大可设为 872,000 token。

## 使用

在仓库根目录选定预设后，把对应的模型目录文件复制到 `~/.codex/models.json`。以下命令以完整预设为例。

```sh
mkdir -p ~/.codex
cp -i models.full.json ~/.codex/models.json
```

要让 Codex 读取这个文件，请在 `~/.codex/config.toml` 的顶层设置 `model_catalog_json`。

```toml
model_catalog_json = "~/.codex/models.json"
```
