## 直接答案

本轮统一采集整理出 12 个信号：11 条发布时间落在北京时间 2026-12-01，另有 1 条原始 X 发布时间未知，不能归入目标日。两条值得优先关注：Google Antigravity 负责人介绍了多模型编排、并行智能体和可验证代码库的组合；Anthropic 官方账号宣布 Claude Projects 面向 Team 与 Enterprise 计划进入测试版。前者有 Google Blog 原文归档，后者目前只有官方账号的 `direct-x` 公告。

## 采集范围

- 目标日为北京时间 2026-12-01。按要求运行统一入口两次：首轮出现多个 RSS/Twitter 连接失败，按规则在系统网络路径重试同一命令；第二轮仍有失败，最终以第二轮 raw 和状态为准。
- RSS/Atom 启用源 33 个，成功 27 个；49 条匹配内容尝试读取原文，48 条可读、1 条失败。失败源是 `huggingface-blog`、`dwarkesh-patel`、`gwern`、`ted-mabrey`、`thomas-otter`、`sarah-constantin`。详情见[RSS 原始结果](../raw/2026-12-01/rss-items.json)。
- AIHOT 精选 RSS 成功，保留最新 50 条及 GUID、站内链接、feed 快照和原文链接。50 条中 46 条在窗口外；4 条在窗口内，其中 3 条匹配主题，2 条原文读取成功、1 条原文读取失败；另 1 条窗口内条目未命中主题。AIHOT 仅作为二手发现源，最新 50 条不代表完整 AI 新闻覆盖。见[RSS 快照](../raw/2026-12-01/rss-feeds/aihot-selected.xml)和[AIHOT 条目](../raw/2026-12-01/rss-items.json)。
- GitHub 发布 feed 7/7 成功；10 条一手重点 release body 中 5 条可读、5 条内容过短而受限。GitHub Trending 页面成功解析 10 个项目，描述与 README 均为 10/10。见[发布结果](../raw/2026-12-01/github-items.json)和[Trending 结果](../raw/2026-12-01/github-trending.json)。
- 官方页面 4/5 成功。Anthropic Engineering 页面已读取，但未解析出有效文章卡片，按受限处理；不能据此判断当天没有文章。见[官方页面结果](../raw/2026-12-01/official-pages.json)。
- `twitterapi.io` 读取状态为 partial：50 个账号中 30 个成功、20 个请求在 30 秒内超时；结果中保留 91 条推文。主题摘要中的滚动窗口为 24–36 小时，不能代表完整账号时间线。见[X 结果](../raw/2026-12-01/twitterapi-io-results.json)和[X 主题简报](../raw/2026-12-01/twitter-topic-brief.json)。
- follow-builders 播客 feed 状态为 ok：本轮 offered 1 集、allowed 1 集；目标日内 0 集、窗口外 1 集、时间未知 0 集；transcript 1/1 可读，单集链接 1/1 可用，上游错误 0。这里只表示上游本轮提供 1 集，不表示已逐一检查所有节目。见[播客状态](../raw/2026-12-01/podcast-items.json)及[上游 feed 快照](../raw/2026-12-01/podcasts/follow-builders/feed-podcasts.json)。

## 今日高信号

1. **Google Antigravity 把长任务交给可检查的多模型和多智能体流程。** Google Blog 对 Antigravity 负责人的访谈称，Orchestrator 会在同一任务中按阶段切换模型，`/swarm` 让多个智能体在隔离工作区并行工作并由验证智能体检查，Remote Agents 则在云端运行；受访者还把快速、确定性的测试和清晰的仓库上下文视为可靠自我修正的前提。访谈报告了 Terminal-Bench 4.0 的速度和配额数据，但这是公司人员给出的结果，未作独立复核。AIHOT 是发现入口，Google Blog 原文已读取并归档；具体说法以[原文](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)及本地[正文](../raw/2026-12-01/rss-fulltext/aihot-selected/aihot-selected-google-antigravity-varun-mohan-8aca65860e.extracted.md)为准。
2. **Claude Projects 宣布面向 Team 与 Enterprise 计划进入测试版。** Claude 官方账号称，用户可以交付 RFP 回复或代码迁移等大型任务，Projects 会拆成多个并行线程执行。证据是官方账号的 `direct-x` 公告；当前没有配套文档或实际产品运行证据。[公告](https://x.com/claudeai/status/2127510153205608636)

## 按主题分组摘要

### AI Agent 与软件工程

Google Antigravity 的访谈重点不是单次代码生成，而是长任务中的阶段切换、并行工作区、验证智能体和人工可观察性。受访者称，Swarm UI 提供消息板、智能体列表和执行轨迹，便于检查并介入；这些是产品负责人对自家产品的描述。详见[Google Blog 原文](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)与[本地正文](../raw/2026-12-01/rss-fulltext/aihot-selected/aihot-selected-google-antigravity-varun-mohan-8aca65860e.extracted.md)。

### AI 编程工具与产品更新

- Claude Projects 测试版公告见[官方 X 帖文](https://x.com/claudeai/status/2127510153205608636)，证据等级为 `direct-x`。这是发布信息，不足以证明并行任务的可靠性或效果。
- AIHOT 将 GitHub Copilot code review 描述为增加多智能体审查，并重建 Lite、Balanced 档位及推出面向高风险 PR 的 Max 档。链接指向[GitHub Blog 原文](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)，但本地 OpenCLI 读取结果仅有页面导航和相关链接卡片，未取得该文的实质正文；细节仍是 `secondary-source` 发现线索，不能据此确认机制。[本地读取结果](../raw/2026-12-01/rss-fulltext/aihot-selected/aihot-selected-github-copilot-code-review-lite-balanced-max-83b28f1b45.opencli.md)
- AIHOT 报称 Cursor 桌面端将更名为 Grok Build，原文链接指向[该 X 帖文](https://x.com/build/status/2127470306210312323)。公共 HTTP 请求失败；按规则未使用登录态浏览器回退，也未将 AIHOT 摘要升级为 `direct-x`。该项保留为 `secondary-source` 待验证线索，见[聚合条目](https://aihot.news/items/m8c24apq027wraj5ahmyt15v7)与[失败记录](../raw/2026-12-01/rss-items.json)。

### 一手重点源 / First-party OpenAI & Claude Code

目标日内出现 OpenAI Codex `rust-v0.174.0-alpha.10` release，更新时间为北京时间 05:11。Atom 正文只有版本行，状态为 `limited`，因此不推断此次版本改动。当天没有可确认的新 Claude Code release；最新归档版本 `v2.1.332` 的正文可读，但发布时间在目标日之前。OpenAI Blog 的 5 条一手重点内容正文均可读，最近的条目发布时间为 11 月 30 日北京时间，均不算 12 月 1 日新增。Codex 与 Claude Code 的 release feed 均保留在[一手发布归档](../raw/2026-12-01/github-items.json)，全部 10 条尝试读取的正文中 5 条 ok、5 条 limited。

### 开源与安全发现

GitHub Trending 的项目只作当日发现信号；上榜不代表质量背书或长期趋势。10 个项目的 Trending 描述和 README 都已读取：

1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) 为 Claude Code 安全测试技能包。README 自述覆盖 85 个技能、16 个命令和多个漏洞类别，面向获授权的外部测试；也明确排除未授权攻击和持久化等范围。它是双用途安全工具，使用时须核对授权与目标范围。[README](../raw/2026-12-01/github-trending-readmes/elementalsouls__Claude-BugHunter.md)
2. [obra/superpowers](https://github.com/obra/superpowers) 提供编程智能体开发流程技能，包含需求澄清、设计确认、计划、隔离工作区、测试驱动实现和审查收尾。效果取决于宿主和实际工具权限，自动化实现会改变代码与测试。[README](../raw/2026-12-01/github-trending-readmes/obra__superpowers.md)
3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) 通过分阶段流程为桌面软件和服务生成智能体可用的命令行接口，并提供 CLI-Hub 发现和安装接口。README 描述了真实软件操作、会话状态与多层测试；若接口能编辑数据或控制设备，需检查具体命令和授权。[README](../raw/2026-12-01/github-trending-readmes/HKUDS__CLI-Anything.md)
4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 是用于学习小型语言模型训练的代码库，包含 Dense/MoE、分词器、预训练、微调、强化学习、工具调用和蒸馏流程。README 给出的单张 RTX 3090 训练耗时和成本属于项目自报估算，不代表能力接近前沿模型。[README](../raw/2026-12-01/github-trending-readmes/jingyaogong__minimind.md)
5. [cursor/plugins](https://github.com/cursor/plugins) 是 Cursor 插件目录，以清单组织技能、规则和 MCP 服务，列出邮件、文档、CRM、招聘与浏览器等集成。部分集成可能创建或更新记录；启用前需查看各插件权限，目录定位本身不是对每个集成的独立验证。[README](../raw/2026-12-01/github-trending-readmes/cursor__plugins.md)
6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) 提供网页搜索、抓取、爬取与结构化内容接口。README 说明 Firecrawl Local 也可能在本机读取失败时回退到云端抓取，可用 `FIRECRAWL_CLOUD=off` 禁用；使用前应确认查询与页面数据是否会发往云端。[README](../raw/2026-12-01/github-trending-readmes/firecrawl__firecrawl.md)
7. [nginx/nginx](https://github.com/nginx/nginx) 是 NGINX 官方仓库，覆盖 Web 服务、反向代理、负载均衡、限流与缓存。README 说明主进程读取配置并管理工作进程，功能受编译模块影响；这是基础设施工程发现，不是 AI 发布信号。[README](../raw/2026-12-01/github-trending-readmes/nginx__nginx.md)
8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) 是 Intel 推理优化与部署工具包，支持将常见框架模型转换后部署到 CPU、Intel GPU 与 NPU。README 还说明会收集性能和使用数据并提供退出遥测选项；实际性能需按设备测试。[README](../raw/2026-12-01/github-trending-readmes/openvinotoolkit__openvino.md)
9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) 是多种智能体宿主可用的绘图技能，可按描述生成含 SVG 的独立 HTML 图表，并检查重叠和裁切。README 列出 52 类图表；生成质量受模型影响，输出不是原生可拖拽编辑的画布文件。[README](../raw/2026-12-01/github-trending-readmes/cathrynlavery__diagram-design.md)
10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) 聚合 Reddit、X、YouTube、Hacker News 和 GitHub 等来源形成带出处的研究简报。部分来源需要 API 凭据或可选登录态；README 也说明有推理服务可用时，主题和候选片段可能发送给该服务排序。覆盖由上游与凭据决定，不能视为完整或一手证据。[README](../raw/2026-12-01/github-trending-readmes/mvanhorn__last30days-skill.md)

此外，`@cnyzgkc` 的 `direct-x` 帖文链接发现了 [MopMonk-DS-1.0-Preview](https://github.com/MopMonkAI/MopMonk-DS-1.0-Preview)。README 将其描述为基于 DeepSeek V4.1 Flash 的网络安全专用模型，并自报漏洞研究和利用评测结果；原始 X 发布时间未知，因此不算目标日信号，README 与其发布时间也未作独立核实。[原始 X 帖文](https://x.com/cnyzgkc/status/2126979497907929546)；[本地 README](../raw/2026-12-01/official-link-candidates/cnyzgkc-2126979497907929546-mopmonk-ds-1.0-preview.extracted.md)

### X/Twitter 推主主题摘要

下面按主题列出滚动 24–36 小时简报中的高分帖子。每项证据等级均为 `direct-x`，但除 `@Claude` 官方公告外，均为个人观点或转帖，不能据此确认其主张。部分帖子属于 11 月 30 日北京时间，不算 12 月 1 日新增信号。

- **前沿模型：** `@Claude` 宣布 Projects 进入 Team、Enterprise 测试版，可将 RFP 或代码迁移等任务拆为并行线程；见[帖文](https://x.com/claudeai/status/2127510153205608636)。`@gregisenberg` 提到用 Claude Code 与 GitHub 仓库通过 Wi-Fi、无摄像头识别房间内人员；仓库未读取，隐私和能力主张未核验，见[帖文](https://x.com/gregisenberg/status/2127453369501425945)。
- **智能体工作流 / FDE：** `@levie` 列举非编码长任务落地中的集成、升级、评测、上下文老化和人工介入难点，并判断深度定制与 FDE 需求会增加；这是个人判断，见[帖文](https://x.com/levie/status/2127123010494865813)。该条同时是 FDE 主题组唯一内容。目标日内的 `@gregisenberg` 帖称某 GitHub 项目可用 Wi-Fi、无摄像头识别房间内人员；仓库未读取，隐私和能力主张未核验，证据为 `direct-x`，见[帖文](https://x.com/gregisenberg/status/2127453369501425945)。
- **AI 编程工具：** 滚动窗口最高分为 `@levelsio` 转述一位开发者新产品三天收入约 2 万美元的故事，并将结果与紧迫感联系起来；金额、因果和代表性未核实，证据为 `direct-x`，见[帖文](https://x.com/levelsio/status/2127006772091339034)。目标日内 `@levelsio` 转发 Frontshelf 的 AEO 服务宣传，声称每月 1,000 美元、限 5 个客户；这是转帖与商业宣传，未独立核验，见[帖文](https://x.com/levelsio/status/2127444368927949206)。
- **治理与公共合法性：** `@simonw` 回顾一次涵盖编程智能体、Deep Blue、AI 辅助安全研究等话题的谈话，但该帖没有提出明确治理主张；这是较宽的主题匹配，证据为 `direct-x`，见[帖文](https://x.com/simonw/status/2127200261739618540)。次高帖是 `@lennysan` 的观点转帖，文本截断，见[转帖](https://x.com/simonw/status/2127200535380197852)。目标日内 `@danshipper` 认为前沿 AI 写作输出已达到专业写作可用水平，并链接到写作指南；属个人判断，且被标入治理主题是宽匹配，见[帖文](https://x.com/danshipper/status/2127477880775164332)。
- **独立开发与产品增长：** 主题组最高分仍是 `@levelsio` 上述三天收入故事，与 AI 编程主题共用该条 `direct-x` 帖文，见[同一帖文](https://x.com/levelsio/status/2127006772091339034)。目标日内 `@marclou` 转帖自报 11 月多个产品合计收入 105,143 美元；属于未经核验的个人收入数据，见[帖文](https://x.com/marclou/status/2127505575076639112)。
- **系统与自动化：** 滚动简报最高分是 `@kloss_xyz` 转发关于智能体时代持续尝试的泛化建议，没有具体系统实现细节，证据为 `direct-x`，见[转帖](https://x.com/kloss_xyz/status/2127221703629832647)。目标日内同一账号描述“电脑隔夜学习习惯、预先准备会议和邮件”的设想，但没有产品链接或运行证据，见[帖文](https://x.com/kloss_xyz/status/2127478347299176485)。
- **前沿模型补充：** 目标日内 `@karpathy` 转发 Dario Amodei 关于放慢前沿 AI 进展、给安全争取时间的讨论；文本被截断，属于转帖而非独立论证，见[帖文](https://x.com/karpathy/status/2127439959070277764)。
- **AI 基础设施 / 开源：** 本轮主题简报没有该主题条目。

### 播客 / 长对话

本轮 follow-builders 提供 1 集，发布时间为 2026-11-19 11:44 UTC，窗口外；目标日内 0 集，未知时间 0 集。该集 transcript 可读、单集链接可用，但没有目标日内 transcript，因此不写当天洞察卡，也不能据此判断所有配置节目都没有更新。

- 节目与单集：No Priors — *Superintelligence Needs the Physical World with CEO and Co-Founder of Arda Bob McGrew*。
- 上游提供与归档：`podcast:no-priors:8fd14988-e40e-11f1-99ee-ebfb28833f04`；[单集链接](https://www.youtube.com/watch?v=_wLzJINt9iQ)；[本地 transcript](../raw/2026-12-01/podcasts/follow-builders/transcripts/superintelligence-needs-the-physical-world-with-ceo-and-co-founder-of-arda-bob-m-c269dff631d6.md)；[原始 feed 快照](../raw/2026-12-01/podcasts/follow-builders/feed-podcasts.json)。
- 证据等级为 `secondary-source`：这是 follow-builders 提供的聚合 transcript，带说话人与时间戳，但未做音频复核；窗口外内容不进入当日高信号。

## 来源证据表

| 来源 | 本轮状态与覆盖 | 证据及工件 |
| --- | --- | --- |
| RSS/Atom | 27/33 源成功；49 次匹配原文读取中 48 ok、1 failed | [条目与失败原因](../raw/2026-12-01/rss-items.json) |
| AIHOT | feed ok，最新 50 条；46 窗口外、4 窗口内；3 条匹配中 2 原文 ok、1 原文失败 | `secondary-source`；[feed 快照](../raw/2026-12-01/rss-feeds/aihot-selected.xml)、[采集条目](../raw/2026-12-01/rss-items.json) |
| GitHub releases | Atom 7/7；release body 5/10 ok、5/10 limited | [release 原始记录](../raw/2026-12-01/github-items.json) |
| GitHub Trending | 页面 ok，10 个项目；描述 10/10、README 10/10 | `secondary-source` discovery；[Trending 结果](../raw/2026-12-01/github-trending.json) |
| 官方页面 | 4/5 ok；Anthropic Engineering 解析 0 个有效文章卡片，状态 limited | [页面索引与状态](../raw/2026-12-01/official-pages.json) |
| X/Twitter | `twitterapi.io` partial，50 账号中 30 ok、20 timeout；保留 91 条 | `direct-x`；[API 原始结果](../raw/2026-12-01/twitterapi-io-results.json)、[主题简报](../raw/2026-12-01/twitter-topic-brief.json) |
| 播客 | follow-builders `ok`；offered/allowed/inside/outside/unknown = 1/1/0/1/0；transcript 1 ok、link 1 ok、errors 0 | `secondary-source`；[规范化状态](../raw/2026-12-01/podcast-items.json)、[feed 快照](../raw/2026-12-01/podcasts/follow-builders/feed-podcasts.json)、[窗口外 transcript](../raw/2026-12-01/podcasts/follow-builders/transcripts/superintelligence-needs-the-physical-world-with-ceo-and-co-founder-of-arda-bob-m-c269dff631d6.md) |

## X/Twitter 覆盖说明

只使用 `twitterapi.io` 公开读取接口，未使用登录态浏览器或 X 写操作。最终有 30/50 个账号成功，20 个账号因 30 秒内响应未完成而失败；不能把失败账号解释为没有更新。91 条是本轮接口返回并保留的记录，不是完整时间线。目标日信号中的 X 项标为 `direct-x`；AIHOT 对 X 原帖的转述仍为 `secondary-source`，不可混为一谈。

## 不确定性与待验证项

- 系统网络重试没有恢复 RSS/X 覆盖。6 个 RSS 源失败：`huggingface-blog` 为自签名证书错误，`dwarkesh-patel` 返回空响应，`gwern` 与 `ted-mabrey` 为 TLS 连接错误，`thomas-otter` 与 `sarah-constantin` 的证书主机名不匹配。twitterapi.io 另有 20 个账号读取超时，失败账号和原始错误见[X 结果](../raw/2026-12-01/twitterapi-io-results.json)。
- AIHOT 最新 50 条是有限发现窗口。窗口内的 Grok Build 更名线索只有站点摘要，X 原帖公共 HTTP 读取失败；未使用登录态回退，无法核实品牌变更。Copilot code review 条目的原文读取只有相关链接卡片，AIHOT 对多智能体审查与档位的描述未由正文确认。
- Codex `rust-v0.174.0-alpha.10` 的 Atom 正文过短；当前不能归纳功能变化。Anthropic Engineering 页面索引未解析出有效卡片，覆盖受限。
- X 主题简报包含滚动窗口内容和转帖；个人观点、金额、产品能力或隐私相关主张均未作独立验证。MopMonk README 所述发布时间未知，虽已读取项目页面，仍不纳入目标日信号。
- 播客本轮有效提供 1 集，但该集在目标窗口外；这不是“所有节目均无更新”的证据。聚合 transcript 未经音频复核。状态见[podcast-items.json](../raw/2026-12-01/podcast-items.json)，上游快照见[feed-podcasts.json](../raw/2026-12-01/podcasts/follow-builders/feed-podcasts.json)，窗口外文本见[本地 transcript](../raw/2026-12-01/podcasts/follow-builders/transcripts/superintelligence-needs-the-physical-world-with-ceo-and-co-founder-of-arda-bob-m-c269dff631d6.md)。
- GitHub Trending 项目是当日发现线索。README 中的项目能力、基准和成本多为项目自述，需要另行验证；上榜不构成质量、采用度或长期趋势判断。

## 当天产物

- [运行状态摘要](../raw/2026-12-01/run-summary.json)
- [报告阅读清单](../raw/2026-12-01/report-reading-list.json)
- [采集 manifest](../raw/2026-12-01/manifest.json)
- [候选审计 JSON](../reviews/2026-12-01-candidate-audit.json) 与[审计表](../reviews/2026-12-01-candidate-audit.md)
- [趋势报告](../trend/reports/2026-12-01-trend-report.md)
- [日期索引 JSON](2026-12-01-daily-intel.index.json) 与[HTML bundle](2026-12-01-daily-intel.html)
- 播客：[规范化记录](../raw/2026-12-01/podcast-items.json)、[feed 快照](../raw/2026-12-01/podcasts/follow-builders/feed-podcasts.json)、[窗口外 transcript](../raw/2026-12-01/podcasts/follow-builders/transcripts/superintelligence-needs-the-physical-world-with-ceo-and-co-founder-of-arda-bob-m-c269dff631d6.md)

## 边界与验证

`report-reading-list.json` 共 12 条：3 条有本地正文、9 条为证据边界；3 个正文文件已逐项读取。窗口外播客 transcript 不属于目标日正文候选。

候选审计共 56 条：12 条覆盖在正文，44 条未入正文；44 条均已处置，其中 43 条为窗口外、1 条与关注方向无关。marker 为 `covered=12 missed=44`。严格校验通过，无错误或警告；日期化 [JSON 索引](2026-12-01-daily-intel.index.json) 与 [HTML bundle](2026-12-01-daily-intel.html) 已生成。

9 个 enabled trend 各有且只有一个当天标记。Phase 1 记录 9 个候选；Phase 2 校验通过，重写 `memory-dream`、`enterprise-delivery-system`、`codex-feature-watch` 三个专题正文，其余 6 个专题标记无新增且未触发正文重写。Trend check 与 `dsi.py check` 均通过；具体判断和限制见[当天趋势报告](../trend/reports/2026-12-01-trend-report.md)。

<!-- dsi-candidate-audit: covered=12 missed=44 -->
