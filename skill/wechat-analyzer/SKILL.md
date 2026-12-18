---
name: wechat-analyzer
description: 微信/QQ/iMessage/短信/邮件聊天记录多维分析。通过 mcp__wechat__* 工具（31 个）提供话题地图、MBTI 与大五人格估计、情感趋势、风险扫描、场景识别、行为模式、推演解读、关系健康度、群聊结构、隐私泄露扫描、四层融合回复预测、跨会话趋势对比、多格式报告导出，以及 Windows 桌面微信捕获。全部规则分析本地完成、不联网、不上传聊天原文；AI 洞察工具需 DEEPSEEK_API_KEY，无 Key 时降级为本地模板并明确标注。用户说"分析聊天记录"、"MBTI"、"人格分析"、"情感分析"、"话题地图"、"群聊分析"、"隐私扫描"、"回复预测"、"聊天报告"时使用。
version: 1.0.0
triggers:
  - 分析聊天记录
  - 聊天记录分析
  - MBTI
  - mbti
  - 人格分析
  - 性格分析
  - 大五人格
  - 情感分析
  - 情绪分析
  - 情感曲线
  - 话题地图
  - 聊天话题
  - 群聊分析
  - 群结构
  - 隐私扫描
  - 隐私泄露
  - 敏感信息
  - 关系健康度
  - 关系分析
  - 场景识别
  - 聊天模式
  - 行为模式
  - 回复预测
  - 预测回复
  - 训练预测
  - 回复风格
  - 聊天报告
  - 导出报告
  - 会话对比
  - 趋势对比
  - 风险扫描
  - 聊天记录导入
  - 微信分析
  - QQ 分析
  - iMessage 分析
  - 短信分析
  - 剪贴板捕获
  - 微信窗口捕获
---

# 微信聊天分析助手（DSH 插件版）

> 本技能随 `dsh-wechat-analyzer` 插件装船，基于上游 wechat-analyzer v6.0.0 改造。所有能力通过 MCP 工具暴露，工具名前缀固定为 `mcp__wechat__`。

## ⚠️ 硬约束（每次交付结论前自查）

1. **全部结论为启发式估计，仅供参考**。人格（MBTI/大五）、情感、风险、关系、预测等结果来自词表与统计规则或（配置后）LLM 解读，不构成专业心理、临床、法律或职业评估。
2. **隐私扫描是正则/词表匹配，不是穷尽式检测**。扫出为 0 不等于没有敏感信息。
3. **交付任何分析结论时，必须附带一句简短免责声明**（例如："以上为启发式估计，仅供参考，不构成专业评估"）。
4. **不把聊天原文写入技能目录或插件包目录**；运行时数据只落数据目录（见下）。
5. AI 洞察工具在无 `DEEPSEEK_API_KEY` 时返回**本地模板文案**——交付时必须明确告知用户"非模型生成"。

## 1. 能力边界

- **12 个本地分析器**：mbti / bigfive / sentiment / risk / scenario / pattern / inference / interpretation / relationship / group / privacy / topic。纯本机规则，不联网。
- **31 个 MCP 工具**（stdio，兼容 mcp 1.x / 2.x SDK），分组见 §2。
- **四层融合回复预测**：Rule + RAG + MiroFish + HistoryAware 动态加权；缺 sentence-transformers/chromadb 时自动只剩规则层。
- **导出**：JSON / HTML / Markdown / CSV 报告。
- **数据落点**：默认系统临时目录下的 `wechat-analyzer/`（聊天库、快照、画像、报告），可用 `WECHAT_ANALYZER_DATA_DIR` 覆盖。**注意：临时目录可能被操作系统清理**，需要长期保留报告时请设置该环境变量或让用户指定导出路径。
- **桌面捕获**（剪贴板监控、微信窗口读取）：仅 Windows；其他平台调用返回友好错误。
- 上游的 CLI（main.py）与 Web 界面**不随本插件装船**，不要向用户提供命令行用法。

## 2. 场景路由

| 用户意图 | 工具 |
|---|---|
| 聊天里都在聊什么 / 话题 | `mcp__wechat__get_topic_analysis` |
| 综合分析 / 一次看全貌 | `mcp__wechat__analyze_chat` |
| MBTI / 大五 / 性格 | `mcp__wechat__get_mbti_analysis` / `mcp__wechat__get_bigfive_analysis` |
| 情感 / 情绪曲线 | `mcp__wechat__get_sentiment_analysis` |
| 风险 / 敏感内容 | `mcp__wechat__get_risk_analysis` |
| 关系怎么样 | `mcp__wechat__get_relationship_health` |
| 场景 / 模式 / 推演 / 解读 | `mcp__wechat__get_scenario` / `get_pattern_analysis` / `get_inference_analysis` / `get_interpretation_analysis` |
| 群聊结构 | `mcp__wechat__get_group_analysis` |
| 隐私泄露检查 | `mcp__wechat__scan_privacy` |
| AI 解读（人格/情感/关系/风险/预测/综合） | `mcp__wechat__ai_personality_insight` / `ai_emotion_narrative` / `ai_relationship_advice` / `ai_risk_interpretation` / `ai_prediction_explanation` / `ai_insight_from_chat` |
| 预测对方怎么回 | `mcp__wechat__predict_reply` |
| 用我的历史训练预测 | `mcp__wechat__train_reply_predictor`，画像看 `get_prediction_profile` |
| 粘贴文本入库 | `mcp__wechat__import_chat_from_text` |
| 导出报告 | `mcp__wechat__export_chat_report` |
| 保存/对比历次分析 | `mcp__wechat__save_analysis_session` / `list_analysis_sessions` / `compare_analysis_sessions` |
| 抓取剪贴板 / 微信窗口 | `mcp__wechat__capture_clipboard` / `capture_wechat_window` / `get_desktop_status`（仅 Windows） |
| 环境/依赖/版本排查 | `mcp__wechat__get_skill_status`（**排障第一步**） |

## 3. 执行流程

1. **确认意图与授权**：明确用户要分析什么、是否同意在本地处理这些聊天记录；涉及桌面捕获时先说明会读取剪贴板/微信窗口。
2. **获取输入（三选一）**：用户粘贴文本、给出文件路径、或桌面捕获。不要替用户编造输入。
3. **预检**：不确定环境时先调 `mcp__wechat__get_skill_status`（返回真实版本、分析器名单、工具数、mcp_sdk_generation、依赖安装状态）。
4. **执行**：按 §2 路由调用对应工具；平台参数拿不准就用 `auto`。
5. **验证输出**：结果非空、JSON 合法；出错按 §7 降级表处理，不要假装成功。
6. **交付**：≤5 条关键结论 + 数据/报告落点 + 一句免责声明；AI 洞察降级时注明"非模型生成"。

## 4. 输入校验与阈值

- 支持 platform：`auto` / `wechat` / `qq` / `imessage` / `simple` / `wechat_html` / `csv` / `tsv` / `json` / `jsonl`。**不要猜平台，用 auto**。
- 空输入直接失败，不要硬分析；话题地图 <5 条消息 → 返回"样本不足"；群聊分析 <3 个发言人 → `is_group=false`；建议单次 ≤500 条消息。
- 缺 jieba → 词表最长匹配降级、置信度下降；缺 RAG 依赖 → 预测只剩规则层；超大 JSON → 返回合法错误包体，绝不输出半截 JSON。
- 导出/写入路径：默认数据目录；相对路径绝不解析进插件包内；自动创建父目录；含空格路径要加引号。
- **不要给工具传空 `chat_text`**。

## 5. config.json 开关（插件包根目录，随包只读参考）

| 键 | 默认 | 说明 |
|---|---|---|
| analysis.topic_enabled / group_enabled / privacy_scan_enabled | true | 话题/群聊/隐私分析开关 |
| privacy_scan.mask_before_llm | true | **LLM 请求前自动脱敏，不要关闭** |
| llm.enabled | false | 内置 LLM 分析器开关（AI 洞察工具走 DEEPSEEK_API_KEY，不依赖此项） |
| rag.enabled | true | 缺依赖自动降级，无需改 |
| mirofish.enabled | false | 多智能体模拟，默认关 |
| desktop_capture.enabled | true | 桌面捕获（仅 Windows 生效） |
| session_memory.max_snapshots | 50 | 跨会话快照上限（只存指标，不存聊天原文） |

环境变量：`WECHAT_ANALYZER_DATA_DIR`（数据目录）、`DEEPSEEK_API_KEY`（AI 洞察）、`LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL`（备用 LLM 配置）、`WECHAT_ANALYZER_PYTHON`（指定解释器，由插件 launcher 读取）。

## 6. MCP 使用约定

- 工具全名一律带前缀：`mcp__wechat__<tool>`；**31 个工具的清单以 `references/mcp-tools.md` 与 `mcp__wechat__get_skill_status` 实测为准，不要发明工具名**。
- 排障先调 `get_skill_status`；若 MCP 服务本身没起来（工具全部不可见），提示用户检查 Python ≥3.10 与 `pip install "mcp>=1.0" jieba`，或设置 `WECHAT_ANALYZER_PYTHON` 后重载插件。
- AI 洞察工具无 Key 时自动返回本地模板——必须转告用户这是模板文案、非模型生成。

## 7. 错误处理与降级

| 情况 | 表现/处理 |
|---|---|
| 缺 jieba | 分词降级为内置词表，置信度标注下降 |
| 缺 sentence-transformers/chromadb | RAG 层关闭，预测只剩规则层 |
| 缺 mcp SDK | 服务无法启动，launcher 直接退出码 127 并给出安装提示 |
| 文件不存在 / 编码错误 | 返回结构化错误，提示核对路径与编码 |
| LLM 调用失败 | 降级本地模板并注明 |
| 非 Windows 调捕获工具 | 返回"仅支持 Windows" |
| 2 人群做群分析 | `is_group=false`，按双人对话处理 |
| 快照文件个别行损坏 | 自动跳过坏行 |

## 8. 参考文档（本技能目录内，按需读取，勿一次全载）

| 文档 | 何时读 |
|---|---|
| `references/mcp-tools.md` | 需要 31 个工具的参数签名与返回约定时（**调用前拿不准就读它**） |
| `references/input-formats.md` | 用户粘贴内容解析不出来时 |
| `references/config-reference.md` | 需要调整分析开关、隐私或预测参数时 |
| `references/error-handling.md` | 工具报错或结果异常时 |
| `references/scope-and-privacy.md` | 首次使用、交付结论、隐私敏感场景 |
| `references/cli-reference.md` | 上游独立版 CLI 的历史文档——**CLI 不随本插件装船**，仅供理解，不要照它给命令 |
| `references/INDEX.md` | 参考文档总索引 |

## 9. 已知问题

- 上游 mirofish 旧脚本为死代码，本插件未装船；`config.json` 中 mirofish.enabled 保持 false 即可。
- 上游 Flask Web 界面未装船（无鉴权风险面）。
- 数据目录默认在系统临时目录，可能被 OS 清理——重要报告请导出到用户指定路径。

## 10. 版本

- 1.0.0：DSH 插件化封装（工具前缀 mcp__wechat__，launcher + 环境探测，随包技能与参考文档）；基于上游 v6.0.0（31 工具，含 get_topic_analysis；mcp 1.x/2.x 兼容）。
