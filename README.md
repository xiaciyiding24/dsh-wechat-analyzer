# dsh-wechat-analyzer

**Project links / 项目入口**: [Star this repository / 点 Star](https://github.com/xiaciyiding24/dsh-wechat-analyzer/stargazers) · [Download source ZIP / 下载源码 ZIP](https://github.com/xiaciyiding24/dsh-wechat-analyzer/archive/refs/heads/main.zip)

> This is a source archive, not a prebuilt plugin package. Use the DSH marketplace installation instructions below. / 此链接为源码归档，不是预构建插件包；安装请按下文 DSH 插件市场说明操作。


> **中文** · 隐私优先的本地聊天分析插件：话题地图、MBTI/大五、情感趋势、关系健康度、群聊结构、隐私扫描、回复预测，31 个 MCP 工具，规则分析零联网
>
> **English** · Privacy-first local chat analysis plugin: topic maps, MBTI/Big Five, sentiment trends, relationship health, group structure, PII scan, reply prediction — 31 MCP tools, rule analysis fully offline

![微信聊天分析流程：从聊天记录到多维分析与报告](docs/preview.svg)

---

## 中文

把**微信 / QQ / iMessage / 短信 / 邮件**聊天记录的多维分析装进 DeepSeek Harness：12 个本地分析器（话题地图、MBTI、大五人格、情感、风险、场景、模式、推演、解读、关系健康度、群聊结构、隐私扫描）+ 四层融合回复预测（Rule / RAG / MiroFish / HistoryAware）+ 跨会话趋势对比 + 多格式导出（JSON / HTML / Markdown / CSV）+ Windows 桌面微信捕获，通过 31 个 `mcp__wechat__*` 工具接入，并附带使用指南技能。

### 在 DSH 中安装

1. 在 dsh-market 搜索 **微信聊天分析助手**（英文标题 **WeChat chat analyzer**），安装并启用 `dsh-wechat-analyzer`。
2. 插件要求 DSH `^0.3.0-rc.4` 和本机 **Python 3.10+**。插件会依次探测 PATH（Windows 上含 `py -3`）与常见安装位置；若找不到合适解释器，请在启动 DSH 前把 `WECHAT_ANALYZER_PYTHON` 设为 python.exe 的绝对路径，然后重新加载插件。
3. 选定的解释器必须装有 MCP SDK：`pip install "mcp>=1.0" jieba`。缺少 `mcp` 时插件会以退出码 127 拒绝启动并给出安装提示。

### 依赖与降级

- **必装**：`mcp`（服务端框架）、`jieba`（中文分词，缺失时话题/词频分析降级为内置词表并降低置信度）。
- **可选**（见 `requirements.txt`）：文档导入（python-docx、pdfplumber、pypdf、python-pptx、openpyxl 等）、RAG 预测（sentence-transformers、chromadb）、AI 洞察（无需额外包，走标准库 urllib）。缺哪个，对应工具就自动降级或返回友好错误，其余工具不受影响。
- 随时调用 `mcp__wechat__get_skill_status` 查看真实版本、分析器名单、工具数、MCP SDK 代际与各依赖安装状态。

### 工具一览（31 个）

| 分组 | 工具 |
|---|---|
| 聊天分析（13） | `analyze_chat`、`get_mbti_analysis`、`get_bigfive_analysis`、`get_sentiment_analysis`、`get_risk_analysis`、`get_relationship_health`、`get_scenario`、`get_pattern_analysis`、`get_inference_analysis`、`get_interpretation_analysis`、`get_group_analysis`、`get_topic_analysis`、`scan_privacy` |
| AI 洞察（6） | `ai_personality_insight`、`ai_emotion_narrative`、`ai_relationship_advice`、`ai_risk_interpretation`、`ai_prediction_explanation`、`ai_insight_from_chat` |
| 预测与画像（3） | `predict_reply`、`train_reply_predictor`、`get_prediction_profile` |
| 导入导出（2） | `import_chat_from_text`、`export_chat_report` |
| 会话趋势（3） | `save_analysis_session`、`list_analysis_sessions`、`compare_analysis_sessions` |
| 桌面捕获（3） | `capture_clipboard`、`capture_wechat_window`、`get_desktop_status`（仅 Windows） |
| 系统（1） | `get_skill_status` |

### 环境变量

| 变量 | 作用 |
|---|---|
| `WECHAT_ANALYZER_PYTHON` | 指定 Python 解释器绝对路径（找不到 PATH 上的 3.10+ 时使用） |
| `DEEPSEEK_API_KEY` | 启用 6 个 AI 洞察工具的真实模型调用；未设置时降级为本地模板并标注「非模型生成」 |
| `WECHAT_ANALYZER_DATA_DIR` | 运行时数据根目录；默认系统临时目录下的 `wechat-analyzer/` |

### 数据与隐私

- 全部规则分析在本机完成，**不联网、不上传聊天原文**；运行时数据（聊天库、快照、画像、导出报告）落系统临时目录或 `WECHAT_ANALYZER_DATA_DIR` 指定位置，**绝不写入插件包目录**。
- 只有显式配置了 `DEEPSEEK_API_KEY`（或 config.json 中的 LLM 配置）时，AI 洞察才会请求外部 API；发送前自动做 PII 脱敏（`privacy_scan.mask_before_llm`，默认开启，不建议关闭）。
- 桌面捕获（剪贴板监控、微信窗口读取）仅 Windows 可用，捕获内容同样只在本机处理。
- 停用/卸载插件会移除全部 `mcp__wechat__*` 工具与随包指南，**不会删除**已记录的数据目录。
- 所有结论（人格、情感、风险、预测等）均为**启发式估计，仅供参考**，不构成心理、法律或职业评估。

---

## English

Local, privacy-first analysis of **WeChat / QQ / iMessage / SMS / email** chat records inside DeepSeek Harness: 12 local analyzers (topic map, MBTI, Big Five, sentiment, risk, scenario, pattern, inference, interpretation, relationship health, group structure, PII scan), four-layer reply prediction (Rule / RAG / MiroFish / HistoryAware), cross-session trend comparison, multi-format export (JSON / HTML / Markdown / CSV) and Windows desktop WeChat capture — exposed as 31 `mcp__wechat__*` tools with a bundled usage-guide skill.

### Install in DSH

1. Search dsh-market for **WeChat chat analyzer** and install/enable `dsh-wechat-analyzer`.
2. Requires DSH `^0.3.0-rc.4` and a local **Python 3.10+** interpreter. The plugin probes PATH (`py -3` on Windows) and common install locations; if nothing suitable is found, set `WECHAT_ANALYZER_PYTHON` to the absolute path of python.exe before starting DSH and reload the plugin.
3. The selected interpreter must have the MCP SDK: `pip install "mcp>=1.0" jieba`. Without `mcp` the plugin refuses to start (exit code 127) and prints the install hint.

### Dependencies and graceful degradation

- **Required**: `mcp` (server framework) and `jieba` (Chinese tokenization; without it, topic/keyword analysis falls back to a built-in lexicon with reduced confidence).
- **Optional** (see `requirements.txt`): document import (python-docx, pdfplumber, pypdf, python-pptx, openpyxl, ...), RAG prediction (sentence-transformers, chromadb). AI insights need no extra package (stdlib urllib). Missing dependencies degrade only the affected tools with friendly errors.
- Call `mcp__wechat__get_skill_status` any time to see the real version, analyzer roster, tool count, MCP SDK generation and dependency status.

### Tools (31)

13 chat-analysis tools, 6 AI-insight tools, 3 prediction/profile tools, 2 import/export tools, 3 session-trend tools, 3 desktop-capture tools (Windows only) and 1 system status tool — full list in the table above and in `skill/wechat-analyzer/references/mcp-tools.md`.

### Environment variables

- `WECHAT_ANALYZER_PYTHON` — absolute path to the Python interpreter.
- `DEEPSEEK_API_KEY` — enables real model calls for the 6 AI-insight tools; without it they fall back to local templates, clearly marked as non-model output.
- `WECHAT_ANALYZER_DATA_DIR` — runtime data root; defaults to `wechat-analyzer/` under the system temp directory.

### Data and privacy

- All rule-based analysis runs on your machine: **no network access, no chat content uploaded**. Runtime data (chat DB, snapshots, profiles, exported reports) lives in the system temp directory or `WECHAT_ANALYZER_DATA_DIR`, **never inside the plugin package**.
- External API calls happen only when you configure `DEEPSEEK_API_KEY` (or the LLM section of config.json); PII is automatically masked before any LLM request (`privacy_scan.mask_before_llm`, on by default — keep it on).
- Desktop capture (clipboard monitoring, WeChat window reading) is Windows-only and also processed locally.
- Disabling/removing the plugin removes all `mcp__wechat__*` tools and the bundled guide but **never deletes** recorded data.
- All conclusions (personality, emotion, risk, prediction, ...) are **heuristic estimates for reference only** — not professional psychological, legal or career assessments.

---

## License

MIT — see [LICENSE](LICENSE). Python server © xiaciyiding24 (wechat-analyzer v6.0.0).
