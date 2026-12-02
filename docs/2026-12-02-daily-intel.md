## 直接答案

本轮统一采集整理出 28 个候选信号：26 条发布时间落在北京时间 2026-12-02，另有 2 条关联官方链接没有可确认的发布时间，保留为时间边界。值得优先关注的有两项：OpenAI 与 AWS 将网络防御、Codex 和联合驻场工程放进同一企业交付方案；Codex 0.173.0 加入可阻止工具执行的 hook 控制，并默认共享 MCP 连接。前者来自已读 OpenAI 原文，后者来自可读的一手 release 正文；产品宣传和发布说明都不等于独立运行验证。

## 采集范围

- 目标日为北京时间 2026-12-02。按统一入口运行两次：首轮发现多个独立来源连接失败，按规则在系统网络路径重跑同一命令。重跑退出码为 0；以重跑后的 raw 为准。完整状态见[运行摘要](../raw/2026-12-02/run-summary.json)和[采集 manifest](../raw/2026-12-02/manifest.json)。
- RSS/Atom 启用源 33 个，成功 28 个；51 条匹配或一手重点条目尝试读取正文，48 条成功、3 条失败。5 个抓取失败源为 `dwarkesh-patel`（空响应）、`gwern`、`ted-mabrey`、`thomas-otter`、`sarah-constantin`（TLS 连接失败）。条目和错误见[RSS 结果](../raw/2026-12-02/rss-items.json)。
- AIHOT 精选 feed 状态为 ok，保留最新 50 条和[原始 feed 快照](../raw/2026-12-02/rss-feeds/aihot-selected.xml)：39 条窗口外、11 条窗口内；窗口内 6 条未命中主题、5 条命中。5 条匹配中，2 条链接到可读原文，3 条 X 原文因公共 HTTP/TLS 失败而未读。AIHOT 的标题和摘要始终是 `secondary-source` 发现证据，最新 50 条不代表完整 AI 新闻覆盖。
  - Gemini 4 Hydrogen：GUID `ggc5pum8i0io0a3i00ym5ryh5`；[AIHOT 条目](https://aihot.news/items/ggc5pum8i0io0a3i00ym5ryh5)指向[Antigravity X 原文](https://x.com/antigravity/status/2127893300874977416)，读取失败。
  - Amazon Ergo 评测：GUID `mqbic4to3t36cs9yolhl86lsp`；[AIHOT 条目](https://aihot.news/items/mqbic4to3t36cs9yolhl86lsp)指向[Artificial Analysis X 原文](https://x.com/ArtificialAnlys/status/2127880592868229498)，读取失败。
  - Claude Code 动态工作流：GUID `c9nzfjb17ij3wgah6fnb4go8y`；[AIHOT 条目](https://aihot.news/items/c9nzfjb17ij3wgah6fnb4go8y)指向[原始 X 帖文](https://x.com/adocomplete/status/2127799202994405826)，读取失败。
  - CellGemma：GUID `dty6g0cbqyqw94lwnyc6r6qg2`；[AIHOT 条目](https://aihot.news/items/dty6g0cbqyqw94lwnyc6r6qg2)链接到[Google DeepMind 原文](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)，已归档并阅读。研究结果和实验结论仍以原文的报告为准。
  - OpenAI 与 AWS 合作：GUID `dgbsz4t9tt6668g8lrvwonamh`；[AIHOT 条目](https://aihot.news/items/dgbsz4t9tt6668g8lrvwonamh)链接到[OpenAI 原文](https://openai.com/index/openai-aws-reinvent-2026)，正文已通过 OpenCLI 读取。日报判断以这篇官方正文为依据，同时保留 AIHOT 的二手发现来源。
- GitHub release Atom 源 7/7 成功。OpenAI Codex 与 Claude Code 的 10 条一手重点 release 正文中，6 条可读、4 条过短而 limited；GitHub REST API 按 Atom 回退路径跳过。见[GitHub release 结果](../raw/2026-12-02/github-items.json)。
- GitHub Trending 成功解析 10 个仓库，描述 10/10、README 10/10 已归档。上榜仅作发现线索；项目机制、指标和安全声明以 README 自述为限。见[Trending 原始结果](../raw/2026-12-02/github-trending.json)。
- 官方页面 4/5 成功。`Anthropic Engineering` 索引没有解析出有效文章卡片，状态为 limited，不能据此判断当天没有文章。见[官方页面状态](../raw/2026-12-02/official-pages.json)。
- `twitterapi.io` 状态为 ok：50/50 个账号请求成功，共返回 920 条原始推文，筛选后保留 223 条。这个接口结果和滚动 24–36 小时主题摘要都不代表完整账号时间线。见[X 原始结果](../raw/2026-12-02/twitterapi-io-results.json)与[X 主题简报](../raw/2026-12-02/twitter-topic-brief.json)。
- follow-builders 播客 feed 状态为 ok：上游 offered 1 集、allowed 1 集；目标日内 0 集、窗口外 1 集、时间未知 0 集；transcript 1 条可读、单集链接 1 条可用、上游错误 0。这里只表示中央 feed 本轮提供 1 集，不表示逐一检查了所有配置节目。播客状态见[规范化记录](../raw/2026-12-02/podcast-items.json)，原始 feed 见[完整快照](../raw/2026-12-02/podcasts/follow-builders/feed-podcasts.json)。

## 今日高信号

1. **OpenAI 与 AWS 把网络防御和企业部署接到同一交付路径。** OpenAI 称，符合条件的 AWS 客户可在 Bedrock 使用 Daybreak Red/Blue 网络安全模型，并把 AWS Continuum 的环境证据、漏洞优先级与 Codex 中的补丁审查衔接；另推出最高 2,500 万美元的 AWS credits 计划。GPT-6.2 Cyber 被描述为即将登陆 Bedrock。证据是[OpenAI 正文](https://openai.com/index/openai-aws-reinvent-2026)、[合作页面](https://openai.com/business/partners/aws/#daybreak-credit-interest)、对应的[本地正文](../raw/2026-12-02/rss-fulltext/openai-blog/openai-blog-openai-and-aws-expand-partnership-at-re-invent-574d73863e.opencli.md)及[本地合作页面归档](../raw/2026-12-02/official-link-candidates/openai-2127923202923860274-aws.opencli.md)。OpenAI 官方账号也发布了[帖子一](https://x.com/OpenAI/status/2127922309256388620)和[帖子二](https://x.com/OpenAI/status/2127923202923860274)，证据等级为 `direct-x`；金额、资格和产品描述均为发布方说明。
2. **Codex 0.173.0 增强工具接入与执行控制。** 一手 release 说明 Codex 默认共享 MCP 连接，并允许同步 command/MCP hook 在检查失败时阻止工具运行；管理员也可通过 managed requirements 或本机 MDM 禁用 daemon 更新。[release 正文](../raw/2026-12-02/github-release-fulltext/openai-codex/openai-codex-0.173.0-7fa6756858.atom.md)可读，实际配置效果和部署覆盖未在本轮运行验证。

## 按主题分组摘要

### AI Agent 与软件工程

OpenAI 的 AWS 公告称，Amazon Bedrock Managed Agents for OpenAI 已进入 public preview，可支持跨较长任务保留上下文；AWS 工程团队也在用 Codex 构建内部工具并推进代码审查。安全工作流将 AWS Continuum 的网络路径、权限和漏洞证据交给 Daybreak 排序，再由开发者在 Codex 中检查建议补丁和测试结果。公告还称 AWS 与 OpenAI 将派 FDE 团队进入客户自己的 AWS 环境，围绕客户数据、系统和控制措施协助把项目投入生产；这是联合交付计划声明，实际项目成效未独立验证。[OpenAI 原文](https://openai.com/index/openai-aws-reinvent-2026)；[本地正文](../raw/2026-12-02/rss-fulltext/openai-blog/openai-blog-openai-and-aws-expand-partnership-at-re-invent-574d73863e.opencli.md)。

### AI 编程工具与产品更新

- Codex `0.173.0` 除 MCP 连接共享和失败时阻断工具外，还增加状态行对齐、终端 Mermaid 标签渲染、配置服务器 OAuth 端点发现，并修正 WebSocket 上传失败后的响应读取。[GitHub release](https://github.com/openai/codex/releases/tag/rust-v0.173.0)；[本地正文](../raw/2026-12-02/github-release-fulltext/openai-codex/openai-codex-0.173.0-7fa6756858.atom.md)。
- Claude Code `v2.1.334` 在超过 25 个模型时为 `/model` 增加搜索；`/config` 可查看和修改自动压缩窗口，自托管 runner 增加健康与指标页面地址，Gateway 可先校验配置。release 还集中修复 worktree 分支恢复、Code Mode 工具结果、MCP 重连、子代理超时和会话恢复问题。[GitHub release](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)；[本地正文](../raw/2026-12-02/github-release-fulltext/anthropics-claude-code/anthropics-claude-code-v2.1.334-33cf1593c0.atom.md)。
- 通用 Python 类型检查器 `ty` 发布 1.0。Simon Willison 报道称 OpenAI 已将它设为默认检查器；迁移后中位速度提高 24 倍、峰值内存减少 73% 是 OpenAI 自报数据，尚无本轮独立复核。它是 AI 工程团队工具链的相关线索，不代表模型或智能体功能更新。[Simon Willison 原文](https://simonwillison.net/2026/Dec/1/ty/)；[本地正文](../raw/2026-12-02/rss-fulltext/simonwillison/simonwillison-ty-1.0-65d50cc0e2.extracted.md)。
- OpenAI Codex `0.174.0-alpha.15/.16/.17` 都只返回版本行，正文 limited；不能据此推断 alpha 的功能变化。当天 Codex release 和 Claude Code release 状态汇总见[一手 release 记录](../raw/2026-12-02/github-items.json)。

### 一手重点源 / First-party OpenAI & Claude Code

- OpenAI Blog 当日条目是 `OpenAI and AWS expand partnership at re:Invent`，北京时间 12 月 2 日 00:30，正文 ok；另外 4 条一手重点文章（Netomi、People must remain in control of the future、Smart Biz iT、GPT-6 蛋白质设计）虽已读取，但发布时间早于目标日，不计作当天新信号。正文和时间见[RSS 原始结果](../raw/2026-12-02/rss-items.json)。
- OpenAI Codex 当日 release 为 `0.173.0`（正文 ok）和 `0.174.0-alpha.15/.16/.17`（3 条 limited）；同一 feed 的 `alpha.14` 也 limited，但不在目标日窗口内。
- Claude Code 当日 release 为 `v2.1.334`，正文 ok。`v2.1.330` 至 `v2.1.333` 的正文也在 raw 中，但不作为目标日发布信号。10 条一手重点 release 尝试中 6 条 ok、4 条 limited。

### 开源与安全发现

GitHub Trending 的 10 个仓库都已读取 README 和页面描述。它们是当日发现信号，README 的功能、规模、性能和安全说明均为项目自述，不是质量背书或长期趋势结论。

1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) 是面向授权安全测试的 Claude Code 技能包。README 描述了按漏洞类别加载技能、侦察、验证、分级和报告流程，并自称包含 85 个技能与 16 个命令；它明确要求资产所有权或书面授权，但这些防护约束和效果未独立验证。工具具双用途，安装还可接入 HackerOne 凭据。[本地 README](../raw/2026-12-02/github-trending-readmes/elementalsouls__Claude-BugHunter.md)
2. [obra/superpowers](https://github.com/obra/superpowers) 为编码代理提供从需求澄清、设计确认、隔离工作区、计划拆解，到测试驱动实施、子代理审查和收尾的技能流程。技能会自动触发，实际效果取决于宿主与工具权限；可选视觉伴侣会发送版本号遥测，README 称不含项目内容或提示词。[本地 README](../raw/2026-12-02/github-trending-readmes/obra__superpowers.md)
3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) 用七阶段流程分析桌面或后端软件，生成 Click 命令行接口、JSON 输出、测试、文档和安装包，并提供 CLI-Hub 搜索与管理工具。生成的命令可能操作目标软件中的数据，权限和副作用要逐个核对；覆盖和测试情况是项目自述。[本地 README](../raw/2026-12-02/github-trending-readmes/HKUDS__CLI-Anything.md)
4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 面向从零学习小型语言模型训练，README 展示 Dense/MoE、预训练、微调、LoRA、偏好优化、强化学习、工具调用、蒸馏和多卡训练脚本。64M 参数主模型、198M 总参数 MoE，以及单张 RTX 3090 的时长和成本均为项目自报；这些不代表前沿模型能力。[本地 README](../raw/2026-12-02/github-trending-readmes/jingyaogong__minimind.md)
5. [cursor/plugins](https://github.com/cursor/plugins) 是 Cursor 插件目录，以 marketplace 清单登记插件；每个插件可带自己的 manifest、技能、规则、MCP 配置和文档，覆盖开发及邮件、文档、CRM 等集成。个别集成可能创建或更新外部数据，实际权限取决于单个插件；目录索引不证明插件安全或行为。[本地 README](../raw/2026-12-02/github-trending-readmes/cursor__plugins.md)
6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) 提供网页抓取、搜索、爬取、映射和本地 API/MCP 接入；本机抓取遇到特定失败时默认可回退到 Firecrawl Cloud，设置 `FIRECRAWL_CLOUD=off` 可关闭该回退。搜索等能力仍依赖云端，自托管需要数据库、队列和浏览器服务；使用时应核对网页内容是否会外发。[本地 README](../raw/2026-12-02/github-trending-readmes/firecrawl__firecrawl.md)
7. [nginx/nginx](https://github.com/nginx/nginx) 是通用 Web 服务器、反向代理、负载均衡和缓存项目。README 描述 master 进程读取配置并管理处理请求的 worker；可用功能还取决于构建模块。这是基础设施工程发现，不是 AI 新功能或特定版本变更。[本地 README](../raw/2026-12-02/github-trending-readmes/nginx__nginx.md)
8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) 用于把 PyTorch、TensorFlow 等模型转换成设备可执行表示，再编译到 CPU、Intel GPU 或 NPU 推理。README 列出 GenAI 接口和多种集成，并说明会收集使用数据、可用 `opt_in_out --opt_out` 退出；设备支持与性能要在目标硬件上验证。[本地 README](../raw/2026-12-02/github-trending-readmes/openvinotoolkit__openvino.md)
9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) 是面向多种智能体宿主的图表技能，可生成含 SVG 的 HTML，支持 54 类图表及多种图格式重绘，并带布局和裁切检查。输出默认是静态 HTML，质量依赖模型，也不便于按图形元素逐项做 Git 差异审阅；README 另提到字体和品牌导入功能。[本地 README](../raw/2026-12-02/github-trending-readmes/cathrynlavery__diagram-design.md)
10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) 并行搜索 Reddit、X、YouTube、GitHub 等来源，按互动度、相关性和时效整理跨来源研究简报，也可用 SQLite 做本地保存和趋势跟踪。覆盖取决于各来源凭据与工具；README 说明自动重排会把主题和候选片段发送给所选推理服务，互动度也不等于证据强度。[本地 README](../raw/2026-12-02/github-trending-readmes/mvanhorn__last30days-skill.md)

另一个值得留意的研究工件来自 [anthropics/formal-math/lattices](https://github.com/anthropics/formal-math/tree/main/lattices)，由 Anthropic 官方账号的 `direct-x` 链接发现。README 称 AI 模型发现了四篇格问题论文中的结果，并用 Lean 4 形式化定理和证明；它同时说明这些渐近算法不适用于 ML-KEM/ML-DSA 实用参数，项目不维护、也不接受贡献。形式化代码是否准确表达论文，仍需读者逐项核对。[X 帖文](https://x.com/AnthropicAI/status/2127538548119339339)；[本地页面与 README 摘录](../raw/2026-12-02/official-link-candidates/anthropicai-2127538548119339339-lattices.extracted.md)。

### X/Twitter 推主主题摘要

主题简报为滚动 24–36 小时窗口，主题计数可重叠，部分帖子早于北京时间目标日。下列每项均为 `direct-x`；公司公告是直接账号材料，个人意见、转帖和自报数字仍未独立验证。

- **前沿模型（71 条）：** `@OpenAI` 宣布 GPT-6.2 Cyber，并称其网络安全能力和 token 效率提升；两条[官方帖文一](https://x.com/OpenAI/status/2127922309256388620)与[官方帖文二](https://x.com/OpenAI/status/2127923202923860274)均为 `direct-x`，细节以官方博客为准。
- **智能体工作流（122 条）：** 同一条 OpenAI 帖文被主题规则归入网络安全智能体工作流；具体 Daybreak/Continuum 流程是官方博客说明，不应由 X 摘要补出实现细节。[帖文](https://x.com/OpenAI/status/2127923202923860274)
- **AI 编程与开发工具（97 条）：** OpenAI 帖文也因 Codex 相关词命中此组；`@thenanyu` 转发 `@OpenAIDevs` 的消息，称 Codex Cloud 可用 browser/desktop 构建、测试功能或复现 bug，这是转帖形式的 `direct-x`，实际功能仍需产品文档或运行验证。`@EXM7777` 另分享了 Claude Code token/速度的个人抱怨和 CLAUDE.md 建议，未做基准验证。[OpenAI 帖文](https://x.com/OpenAI/status/2127923202923860274)、[Codex Cloud 转帖](https://x.com/thenanyu/status/2127813502341710177)、[个人帖子](https://x.com/EXM7777/status/2127855853973967112)
- **治理与公共合法性（9 条）：** 最高分仍是 OpenAI Cyber 产品公告；这是网络安全产品发布，不是政策或公共治理文本，主题匹配较宽。[官方帖文](https://x.com/OpenAI/status/2127923202923860274)
- **AI 基础设施与开源（2 条）：** `@Hesamation` 提到多家实验室参与 post-training competition，称将提供真实算力；帖子文字被截断，也没有附原始公告，细节未核。[帖子](https://x.com/Hesamation/status/2127809435573596632)
- **独立开发与创业（36 条）：** `@frxiaobei` 讨论 Cursor 更名 Grok Build 对 Slack、GitHub、Linear、Jira 中提及名称的影响；这是第三方解读，实际迁移安排未在本轮独立核对。[帖子](https://x.com/frxiaobei/status/2127617686129816018)
- **产品与增长（63 条）：** `@EXM7777` 分享对 Claude Code token 消耗和响应风格的意见及配置建议；属个人经验，没有可重复测试数据。[帖子](https://x.com/EXM7777/status/2127764737677205845)
- **AI 系统与自动化（71 条）：** 简报最高分仍为同一条 Claude Code 个人经验帖，缺少具体环境和可复现结果，不把它当作普遍性能结论。[帖子](https://x.com/EXM7777/status/2127764737677205845)
- **FDE 与企业 AI 部署（2 条）：** `@OpenAI` 发布 AWS 合作公告；联合驻场工程和客户环境细节来自[官方原文](https://openai.com/index/openai-aws-reinvent-2026)，X 链接仅作为 `direct-x` 发布证据。[帖子](https://x.com/OpenAI/status/2127923202923860274)

### 播客 / 长对话

本轮 follow-builders 实际提供 1 集：`Latent Space` 的 *Your Brain Is Not RAM: Your Personality Is In the Wetware — Viren Jain, Google Research*。该集发布时间为 2026-11-30 18:51 UTC，目标日窗口外；目标日内 0 集、时间未知 0 集，因此不写当天洞察卡，也不据此判断所有节目均无更新。

- GUID 身份：`podcast:latent-space:01a22d9e-c7cb-7bc6-88d0-c2532495e98e`；[单集链接](https://www.youtube.com/watch?v=wxGF8K5Yk-0)；[本地 transcript](../raw/2026-12-02/podcasts/follow-builders/transcripts/your-brain-is-not-ram-your-personality-is-in-the-wetware-viren-jain-google-resea-0823b849a79f.md)；[feed 快照](../raw/2026-12-02/podcasts/follow-builders/feed-podcasts.json)；[播客 artifact](../raw/2026-12-02/podcast-items.json)。
- 证据等级为 `secondary-source`。规范化记录显示 transcript 可读、单集链接可用，但没有 speaker/timestamp 覆盖；该集窗口外，未作为目标日正文候选。聚合 transcript 未经音频复核。

## 来源证据表

| 来源 | 本轮状态与覆盖 | 证据及工件 |
| --- | --- | --- |
| RSS/Atom | 28/33 源成功；51 次匹配正文尝试，48 ok、3 failed | [条目、正文状态与失败原因](../raw/2026-12-02/rss-items.json) |
| AIHOT | feed ok；最新 50 条中 39 条窗口外、11 条窗口内；5 条匹配，2 条原文 ok、3 条原文 failed | `secondary-source`；[feed 快照](../raw/2026-12-02/rss-feeds/aihot-selected.xml)、[GUID 与原链接记录](../raw/2026-12-02/rss-items.json) |
| GitHub releases | Atom 7/7；一手重点正文 6/10 ok、4/10 limited | [release 原始记录](../raw/2026-12-02/github-items.json) |
| GitHub Trending | 页面成功；10 个项目；描述 10/10、README 10/10 | `secondary-source` discovery；[Trending 结果](../raw/2026-12-02/github-trending.json) |
| 官方页面 | 4/5 ok；Anthropic Engineering 解析 0 张有效文章卡片，状态 limited | [官方页面状态](../raw/2026-12-02/official-pages.json) |
| X/Twitter | `twitterapi.io` 50/50 账号成功；920 条原始推文、223 条保留 | `direct-x`；[API 原始结果](../raw/2026-12-02/twitterapi-io-results.json)、[主题简报](../raw/2026-12-02/twitter-topic-brief.json) |
| 播客 | follow-builders `ok`；offered/allowed/inside/outside/unknown = 1/1/0/1/0；transcript 1 ok、link 1 ok、errors 0 | `secondary-source`；[规范化记录](../raw/2026-12-02/podcast-items.json)、[feed 快照](../raw/2026-12-02/podcasts/follow-builders/feed-podcasts.json)、[窗口外 transcript](../raw/2026-12-02/podcasts/follow-builders/transcripts/your-brain-is-not-ram-your-personality-is-in-the-wetware-viren-jain-google-resea-0823b849a79f.md) |

## X/Twitter 覆盖说明

只使用 `twitterapi.io` 的公开读取接口，50/50 个配置账号请求成功。本轮原始接口返回 920 条、筛选后保留 223 条；主题简报是滚动窗口，不能代表完整账号历史或目标日全部帖子。报告中的官方账号原帖标为 `direct-x`；AIHOT 对 X 原帖的摘要始终是 `secondary-source`。未使用登录态浏览器、X 写操作或 Exa MCP。

## 不确定性与待验证项

- 重跑后仍有 5 个 RSS feed 失败：`dwarkesh-patel` 返回空响应；`gwern`、`ted-mabrey`、`thomas-otter`、`sarah-constantin` 出现 TLS 连接错误。错误细节见[RSS 原始记录](../raw/2026-12-02/rss-items.json)。这次只按规则重跑一次，剩余失败作为来源覆盖边界。
- AIHOT 仅覆盖 feed 当前返回的最新 50 条。窗口内 3 条 X 原文公共 HTTP/TLS 抓取失败；没有使用登录态浏览器回退。它们仍是聚合摘要线索，不能当作已读原帖。另 2 条成功的原文链接分别为 Google DeepMind 和 OpenAI 页面；其中 OpenAI 内容也由一手 RSS 正文独立归档。
- `twitterapi.io` 账号请求都成功，但返回条目和筛选仍受 API、查询窗口与关键词限制；不能解释成完整时间线。主题分组会把一条帖子映射到多个方向，且个人意见和转帖未独立验证。
- GitHub release 的 4 条正文只有短版本行，包括 Codex `0.174.0-alpha.14` 至 `.17`；不能据此写功能变化。Anthropic Engineering 索引没有有效卡片，不能写作正常零新增。
- OpenAI/AWS 关于模型、credits、客户案例和联合 FDE 的表述属于发布方及其客户材料；实际资格、产品行为和部署效果未在本轮做独立测试。CellGemma 原文描述的实验结果也未独立复现。
- 两条发布时间未知的关联链接不计为目标日新信号。Anthropic 格密码 repo 虽可读 README，但 README 也要求读者自行核对论文与形式化陈述的对应关系；未运行 Lean 构建或独立验证定理。
- follow-builders 只表示本轮上游 offered 1 集。唯一单集在目标日窗口外；尽管 transcript 可读、canonical 链接可用，其 speaker/timestamp 覆盖为 false，且未做音频复核。状态和路径见[播客 artifact](../raw/2026-12-02/podcast-items.json)、[上游 feed](../raw/2026-12-02/podcasts/follow-builders/feed-podcasts.json)及[本地 transcript](../raw/2026-12-02/podcasts/follow-builders/transcripts/your-brain-is-not-ram-your-personality-is-in-the-wetware-viren-jain-google-resea-0823b849a79f.md)。
- GitHub Trending 只作发现信号。README 中的规模、成本、性能、安全措施和功能支持多为项目自述；使用涉及联网、外部服务、凭据或安全测试的项目时，需另行核对权限和数据流。

## 当天产物

- [运行状态摘要](../raw/2026-12-02/run-summary.json)
- [报告阅读清单](../raw/2026-12-02/report-reading-list.json)
- [采集 manifest](../raw/2026-12-02/manifest.json)
- [候选审计 JSON](../reviews/2026-12-02-candidate-audit.json) 与[审计表](../reviews/2026-12-02-candidate-audit.md)
- [当天趋势报告](../trend/reports/2026-12-02-trend-report.md)
- 日期化输出：[索引 JSON](2026-12-02-daily-intel.index.json)、[HTML bundle](2026-12-02-daily-intel.html)；站点总索引为[docs/index.html](index.html)。
- 播客：[规范化记录](../raw/2026-12-02/podcast-items.json)、[feed 快照](../raw/2026-12-02/podcasts/follow-builders/feed-podcasts.json)、[窗口外 transcript](../raw/2026-12-02/podcasts/follow-builders/transcripts/your-brain-is-not-ram-your-personality-is-in-the-wetware-viren-jain-google-resea-0823b849a79f.md)

## 边界与验证

报告基于 28 条阅读清单记录：10 条有可读本地正文，逐项阅读；18 条是直接 X 结构化证据或 fulltext 限制边界。目标日内没有可读播客 transcript。

候选审计共 116 条：17 条覆盖在正文，99 条未入正文；99 条均有处置，包含 65 条窗口外、31 条滚动简报中未选入的帖子，以及 3 条已读但不符合关注范围的 RSS 内容。marker 为 `covered=17 missed=99`。

9 个 enabled trend 各有且只有一个当天 marker。Phase 1 生成 9 个候选；Phase 2 内部验证通过，重写 7 个专题正文：[Memory & Dream](../trend/memory-dream.md)、[Financial Agents](../trend/financial-agents.md)、[Forward Deployed Engineering](../trend/forward-deployed-engineering.md)、[Enterprise Delivery System](../trend/enterprise-delivery-system.md)、[Codex Feature Watch](../trend/codex-feature-watch.md)、[Claude Code Feature Watch](../trend/claude-code-feature-watch.md)、[Claude Tag Identity](../trend/claude-tag-identity.md)。AI Governance 与 Codex/Claude Code Usage Tactics 标为已检查无新增，未触发 LLM rewrite：[治理 marker](../trend/raw/2026-12-02/ai-governance-legitimacy/no-new-signal.json)、[使用技巧 marker](../trend/raw/2026-12-02/codex-claude-usage-tactics/no-new-signal.json)。`run-trend-stage.py --check` 与 `dsi.py check` 均通过；严格日报校验和日期 bundle 将在最终回填后重跑。

<!-- dsi-candidate-audit: covered=17 missed=99 -->
