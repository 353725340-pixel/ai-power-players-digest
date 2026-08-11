---
name: ai-power-players-digest
description: 执行每日 AI Power Players Digest 推送任务。当用户要求执行 AI 领域重要人物/机构内容聚合、生成中英文双语摘要并通过钉钉私信发送时使用。
version: 1.0.0
---

# AI Power Players Digest Skill

## 触发条件

用户要求执行以下任一任务时：

- "执行 AI Power Players Digest 推送"
- "发今天的 digest"
- "AI 日报/AI 人物日报"
- 类似指向聚合 AI 领域重要人物（研究员、CEO、投资人、机构）最新观点并推送的指令

## 执行流程

### 1. 确定日期

- 使用系统当前日期（`date` 命令或系统提示中的 `currentDate`）。
- Digest 文件命名格式：`power-players-digest-YYYY-MM-DD.md`。

### 2. 维护去重文件

- 读取去重账本：`/Users/cathy/.qoderwork/power-players-sent-urls.txt`。
- 该文件记录已发送过的 podcast/report URL，避免重复推送。
- 完成当日推送后，将本次使用的新 podcast/report URL 追加到文件末尾。

### 3. 内容采集

#### 3.1 关注对象

优先追踪以下类别的最新内容：

- 研究机构/实验室：OpenAI、Anthropic、DeepMind、Meta AI、Mistral、Cohere、AI2、Stanford HAI、BAIR、NYU CILVR、MIT CSAIL 等
- 知名研究者：Yann LeCun、Yoshua Bengio、Geoffrey Hinton、Andrej Karpathy、Fei-Fei Li、Percy Liang、Noam Shazeer、Dario Amodei 等
- CEO/创业者：Sam Altman、Sundar Pichai、Satya Nadella、Mark Zuckerberg、Demis Hassabis、Mustafa Suleyman、Robin Li、杨植麟 等
- 投资人/机构：a16z、Sequoia、Greylock、Khosla Ventures、Benchmark、Thrive Capital、NVIDIA 等
- 内容渠道：官方博客、X/Twitter、Substack、Podcast（a16z、Latent Space、Sequoia、No Priors、Dwarkesh）、公司新闻室

#### 3.2 时间窗口

- 文章/博客/新闻：过去 24 小时至 3 天内
- Podcast/深度报告：过去 30 天内
- 若窗口内高质量内容稀缺，宁可少发也要保证质量；严禁为凑数而放宽标准

#### 3.3 来源验证

- 优先使用官方来源（公司博客、官方新闻室、官方 YouTube/Spotify）。
- 官方不可用时，使用权威媒体（Reuters、Bloomberg、CNBC、TechCrunch、The Verge、Ars Technica、VentureBeat 等）作为二手来源。
- 使用 `WebSearch` 发现候选，必要时用 `WebFetch` 验证原文/转写。
- 某些网站会返回 403 或仅 CSS/JS，遇到时换用其他可访问来源，不要反复重试同一失败 URL。

### 4. 内容撰写

#### 4.1 格式要求

- 标题：`AI Power Players Digest — Month DD, YYYY`
- 分区：至少包含 `ESSAYS & BLOGS` 和 `PODCASTS`，必要时可增加 `REPORTS`、`NEWS` 等
- 每条内容一人一条（one-person-one-entry）
- 每条为一个自然段，先英文后中文，中间不加空行
- 英文说明人物观点/摘要，中文为对应翻译
- 保留关键英文术语（open source、frontier labs、cyber 等）不强行翻译
- 每条末尾附上来源 URL（单独一行）
- 文件末尾加：`Generated through the AI Power Players Digest tracking.`

#### 4.2 质量要求

- 摘要要准确反映原文核心论点
- 必须基于已验证的内容撰写，禁止编造人物言论
- Podcast 引用应尽量核实转写文本
- 总字节数不超过 7700 bytes（可用 `wc -c` 检查）

### 5. 推送

- 使用 DingTalk 单聊发送给目标用户：

```bash
dws chat message send --user 288259 --title "AI Power Players Digest — $(date +'%B %d, %Y')" \
  --text "$(cat /path/to/power-players-digest-YYYY-MM-DD.md)" --format json
```

- 发送后记录完整 dws JSON 输出用于最终汇报。

### 6. 去重更新

- 将本次新增的 podcast/report URL 追加到 `/Users/cathy/.qoderwork/power-players-sent-urls.txt`。

### 7. 结果汇报

向用户汇报：

- 生成文件路径
- 文件字节数
- 推送结果（成功/失败，dws 返回的 JSON）
- 新增去重 URL 数量

## 关键文件

| 路径 | 用途 |
|------|------|
| `/Users/cathy/.qoderwork/power-players-sent-urls.txt` | 已发送 podcast/report URL 去重账本 |
| `/tmp/power-players-digest-YYYY-MM-DD.md` | 当日生成的 digest 文件 |

## 注意事项

- 所有 `dws` 命令按 `dws` skill 的要求执行：加 `--format json`，危险操作先确认。
- 若某来源返回 403 或无效内容，换源而不是反复尝试。
- 严格遵循时间窗口，不推送过期内容。
- 若当日无合适内容，向用户说明情况，不要强行生成低质量 digest。
