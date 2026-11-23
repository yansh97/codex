# 模型目录维护指引

在仓库根目录为每个预设生成一个 JSON 文件。每个文件的顶层对象都包含一个 `models` 数组。

| 预设 | 文件 | 收录模型 |
| --- | --- | --- |
| 核心 | `models.core.json` | Sol、Astra |
| 完整 | `models.full.json` | Luna、Terra、Sol、Astra |

每个 GPT 系列都要从 [Codex 主分支的模型目录](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json) 选取最新版，并复制完整条目。比较版本时，把模型标识字段 `slug` 中的版本号按点拆开，从左到右逐段比较数值。

只可覆盖或补写下表中的字段。填好字段后，将 `models` 数组按 `priority` 升序排列。

| 字段 | 取值 |
| --- | --- |
| `priority` | Luna、Terra、Sol、Astra 依次为 `1` 至 `4` |
| `display_name` | 格式为 `GPT <版本> <系列>`，版本号沿用 `slug` 中的写法 |
| `auto_review_model_override` | 排序后第一个模型的 `slug`。核心预设用 Sol，完整预设用 Luna |
| `default_reasoning_level` | `"high"` |
| `context_window` | `272000` |
| `max_context_window` | `872000` |
| `effective_context_window_percent` | `95` |
| `auto_compact_token_limit` | 显式写入 `null` |

如果展示名称不明确，或模型提供方支持的上下文窗口上限低于表中的配置，须先确认取值再生成文件。

## 校验

核对每个预设收录的模型、排列顺序和展示名称，并确认同一文件中的 `slug` 各不相同。表中列出的字段须符合指定取值，其余字段须与上游条目一致。

```sh
for catalog in models.core.json models.full.json; do
  jq -r '.models[] | [.priority, .slug, .display_name, .auto_review_model_override] | @tsv' "$catalog"
done
```
