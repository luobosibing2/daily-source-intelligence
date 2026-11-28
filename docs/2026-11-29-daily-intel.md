# 每日情报 | 2026-11-29

## 直接答案

今天可读的一篇目标日文章记录了代码代理生成可继续编辑的视觉内容：Simon Willison 用 Gemini 4 Neon 制作 SVG 海报，并指出代码生成的 SVG、HTML、Canvas、Blender 脚本等结果可以继续通过代码或设计工具修改。它是作者的实践观察，属于二手来源，不能据此推断所有视觉任务都优于专用图像模型。

## 采集范围

统一入口 `DAILY_INTEL_OPENCLI_PROFILE=t26bdsv2 python3 scripts/dsi.py run --date 2026-11-29` 已运行两次。首轮后 6 个 RSS 源出现 TLS 或连接错误，按要求在系统网络路径重跑同一命令；重跑后相同 6 个源仍失败。第一次状态更新新增 27 条记录，重跑新增 0 条，当前 `state/seen.json` 记录 8,801 条。

- **RSS / Atom：** RSS 33 个源中 27 个成功；48/48 条匹配原文均读取成功。GitHub Releases Atom 7/7 成功。
- **AIHOT 精选：** `https://aihot.news/feed.xml` 返回成功，读取最新 50 条；50 条均在北京时间目标日外，0 条匹配主题，0 条读取关联原文。站内标题和摘要只作为 `secondary-source` 发现线索；本轮保存的源快照为 [AIHOT feed](../raw/2026-11-29/rss-feeds/aihot-selected.xml)，每条的 GUID、站内链接、原文链接状态和窗口状态保存在 [RSS 原始结果](../raw/2026-11-29/rss-items.json)。该最新 50 条列表不代表完整行业覆盖。
- **一手发布全文：** 10 条 OpenAI Codex / Claude Code 发布正文中，5 条 `ok`、5 条 `limited`；GitHub API 跳过，使用 Atom。
- **GitHub Trending：** 解析 10 个项目，榜单描述 10/10、README 10/10 可读。
- **官方页面：** 5 个来源中 4 个 `ok`、1 个 `limited`。Anthropic Engineering 索引解析到 0 个有效文章卡片，不能据此认定当天没有文章。
- **X/Twitter：** `twitterapi.io` 50/50 个账号请求成功，返回 917 条原始推文并保留 134 条 `direct-x`。这不是完整时间线。
- **播客：** follow-builders 中央 feed 状态为 `ok`，HTTP 200；本轮 offered 1 集，inside/outside/unknown 为 0/1/0，transcript ok/limited 为 1/0，canonical link ok/limited 为 0/1，上游错误 0。覆盖数据见 [播客状态](../raw/2026-11-29/podcast-items.json)。

## 今日高信号

1. **代码生成的视觉结果可以保留后续编辑能力。** Simon Willison 在目标日文章中记录了 Gemini 4 Neon 生成 SVG 海报的过程，并比较了代码产物与直接输出位图的编辑方式；他特别指出 SVG、HTML/CSS、Canvas、Blender 脚本等文件可在模型继续改码或设计软件中逐项调整。该文含作者实作与个人判断，归为 `secondary-source`；具体体验未由本轮独立复现。[文章](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)；[本地全文](../raw/2026-11-29/rss-fulltext/simonwillison/simonwillison-code-driven-ai-illustrations-are-more-useful-than-images-from-dedicate-8b6b82f76d.extracted.md)。

## 按主题分组摘要

### AI 编程与多模态内容

Simon Willison 的文章把“生成一张图”扩展为“生成可编辑的图形文件或脚本”：文章记录了用 SVG 做海报的迭代，也列出 HTML/CSS、Canvas、Blender、WebGPU 和 PDF 等可由代码表示的形式。作者同时承认，写代码生成并不适合所有场景，写实位图仍有专用图像模型的用途；此处是个人实作观察，不是独立比较实验。[原文](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)；[本地正文](../raw/2026-11-29/rss-fulltext/simonwillison/simonwillison-code-driven-ai-illustrations-are-more-useful-than-images-from-dedicate-8b6b82f76d.extracted.md)（`secondary-source`）。

### 一手重点源 / First-party OpenAI & Claude Code

- OpenAI Blog 返回 5 篇一手页面，全文均成功读取，页面日期为 11 月 24 日；不属于 11 月 29 日新增。相关链接及正文状态见 [RSS 原始结果](../raw/2026-11-29/rss-items.json)。
- OpenAI Codex 的 `0.174.0-alpha.5` 至 `0.174.0-alpha.9` 共 5 条，时间落在 11 月 25–28 日，均在目标日外；5/5 发布正文均为 `limited`，只返回版本标题，不据此推断功能变化。[GitHub 发布结果](../raw/2026-11-29/github-items.json)。
- Claude Code 的 `v2.1.328` 至 `v2.1.332` 共 5 条，时间落在 11 月 19–25 日，正文 5/5 可读；均不是目标日新增。可读发布正文归档在 `raw/2026-11-29/github-release-fulltext/anthropics-claude-code/`，索引见 [GitHub 发布结果](../raw/2026-11-29/github-items.json)。
- Anthropic Engineering 页面索引已保存，但没有解析出有效文章卡片；本轮无法确认它是否发布了目标日文章。[索引快照](../raw/2026-11-29/official-page-text/anthropic-engineering/anthropic-engineering-anthropic-engineering-9bba7c6d8f.index.html)（`limited`）。

### X/Twitter 推主主题摘要

以下只记录在北京时间 11 月 29 日内的主题项。推文内容、转发及作者判断均保留 `direct-x` 证据等级，不因分类或转发升级成官方事实；未核实的转帖也不视为原帖全文。

- **LLM / Frontier Models（大语言模型与前沿模型）：** `amasad` 发帖质疑有关 Claude 行为的说法，并称其见到的数据“看起来很糟”；帖子未附可复核数据，故只记为未核实争议。[原帖](https://x.com/amasad/status/2126732153560170710)（`direct-x`）。`Hesamation` 转发了对同一争议的评论，也没有附可复核证据。[转帖](https://x.com/Hesamation/status/2126790494550171778)（`direct-x`）。`kloss_xyz` 转发 Gemini App 征集 Gemini 4 Neon 用例的帖子，属于产品互动线索，不是能力评测。[转帖](https://x.com/kloss_xyz/status/2126732671770595458)（`direct-x`）。
- **AI Agent / Agentic Workflow（智能体与代理工作流）：** `steipete` 转发了将 Amazon 禁止代理访问归因于其广告业务的评论；本轮未打开原帖或验证 Amazon 政策，不能据此写成公司事实。[转帖](https://x.com/steipete/status/2126772987374498182)（`direct-x`）。`kloss_xyz` 转发了代理应用在日常网页浏览时遭拦截的个人经历，`steipete` 还转发了有关代理安全限制与 Gmail 自动化的评论；两条都未核实原始政策或完整上下文。[受限访问转帖](https://x.com/kloss_xyz/status/2126781299474231607)、[安全限制转帖](https://x.com/steipete/status/2126756931826270209)（均为 `direct-x`）。`kloss_xyz` 另转发一条声称 Grok Bot 可拨打电话、处理语音菜单并做实时转录的帖子；本轮没有查看演示或产品文档。[转帖](https://x.com/kloss_xyz/status/2126778436438163491)（`direct-x`）。
- **AI Coding / Developer Tools（AI 编程与开发工具）：** `trq212` 认为社会对 AI 错误的容忍度低于人类，并以自动驾驶与编程代理为例；这是个人观点，没有测量依据。[原帖](https://x.com/trq212/status/2126714525894533192)（`direct-x`）。`petergyang` 称自己试用了 GPT-6.2 后仍遇到任务未完成的问题，但没有给出可复核任务或测试过程。[原帖](https://x.com/petergyang/status/2126748772466298885)（`direct-x`）。`simonw` 分享了代码生成视觉内容的文章链接；正文已按 RSS 命中规则读取，见上方文章卡。[原帖](https://x.com/simonw/status/2126735062469370191)（`direct-x`）。
- **AI Governance / Public Legitimacy（AI 治理与公共合法性）：** 唯一窗口内候选仍是 `simonw` 的代码生成视觉内容链接，没有形成治理主张或政策证据；不据此得出治理结论。[原帖](https://x.com/simonw/status/2126735062469370191)（`direct-x`）。
- **AI Infrastructure / Open Source（AI 基础设施与开源）：** 本轮该主题没有目标日内且具备明确 AI 基础设施内容的高分条目；较早推文不计入当天摘要。
- **Indie Hacking / Solo Founder（独立创业）：** `levelsio` 分享新建酒店入住体验的观察，与 AI 主题无直接关联。[原帖](https://x.com/levelsio/status/2126740332264198353)（`direct-x`）。`marclou` 转发了一则小型移动应用收购信息，但帖子片段没有可核实的交易背景或 AI 关联。[转帖](https://x.com/marclou/status/2126712736650268715)（`direct-x`）。
- **Product / Growth / GTM（产品与增长）：** `EXM7777` 发帖判断 OpenAI 已退出 2026 年竞争；这是未附依据的个人预测，不作为市场事实。[原帖](https://x.com/EXM7777/status/2126737387288223755)（`direct-x`）。`simonw` 的代码生成视觉内容文章也被分类到该主题，内容及边界见上方。[原帖](https://x.com/simonw/status/2126735062469370191)（`direct-x`）。
- **AI Systems / Automation（AI 系统与自动化）：** `steipete` 转发的 Amazon 代理限制评论是本轮可见的窗口内候选；没有政策原文或独立证据，不据此推断平台规则。[转帖](https://x.com/steipete/status/2126772987374498182)（`direct-x`）。
- **Forward Deployed Engineering / Enterprise AI Deployment（前沿部署工程与企业 AI 落地）：** 本轮没有目标日内可用的 X 主题条目；不把较早帖文计入当天信号。

### GitHub Trending 每日热门项目

当天快照包含 10 个项目，榜单描述和 README 均为 10/10。下列项目说明来自榜单描述与本地 README；榜单和星标增长只作发现信号，不证明项目效果、安全或维护质量。

- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)：面向授权漏洞测试的 Claude Code 技能包。README 描述按漏洞类别组织检测方法、范围检查、分阶段测试和报告流程，并提供 Burp MCP 集成；使用前应审查工具行为，只对自有或书面授权目标开展测试。[README](../raw/2026-11-29/github-trending-readmes/elementalsouls__Claude-BugHunter.md)
- [obra/superpowers](https://github.com/obra/superpowers)：为多个编码代理提供可组合的开发技能。README 描述先澄清需求、确认规格，再制定计划，并以测试驱动实现和审查推进；这展示的是项目设计流程，不能证明不同宿主下都能产生同样效果。[README](../raw/2026-11-29/github-trending-readmes/obra__superpowers.md)
- [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)：尝试为桌面软件、代码库或内部工具生成可由代理调用的命令行接口，并用 CLI-Hub 浏览与管理已有接口。README 描述了七阶段生成流程及结构化输出；生成的命令可能操作真实软件或后端，执行前要确认目标和权限。[README](../raw/2026-11-29/github-trending-readmes/HKUDS__CLI-Anything.md)
- [jingyaogong/minimind](https://github.com/jingyaogong/minimind)：面向学习者的小型语言模型训练教程与实现，README 覆盖预训练、微调、LoRA、强化学习和工具调用。标题中的“两小时”指 README 所述在单张 RTX 3090 上完成 SFT 一个 epoch 的耗时，不是从零完成全部训练。[README](../raw/2026-11-29/github-trending-readmes/jingyaogong__minimind.md)
- [cursor/plugins](https://github.com/cursor/plugins)：Cursor 插件规范与插件仓库；每个插件位于独立目录，以 `.cursor-plugin/plugin.json` 清单组织。列表同时包含官方和社区作者内容，安装前需逐项确认来源和权限。[README](../raw/2026-11-29/github-trending-readmes/cursor__plugins.md)
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)：提供本地网页抓取工具、托管云服务和可自托管服务，可把网页内容整理为 Markdown，并连接 MCP/API。README 区分本地、云端和自托管形态；使用云端前应确认网址与内容的数据处理边界。[README](../raw/2026-11-29/github-trending-readmes/firecrawl__firecrawl.md)
- [nginx/nginx](https://github.com/nginx/nginx)：官方 NGINX 开源仓库，README 将它定位为 Web 服务器、负载均衡器、反向代理、API 网关和缓存。当天榜单只显示项目热度，没有显示当天新增版本或功能。[README](../raw/2026-11-29/github-trending-readmes/nginx__nginx.md)
- [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)：用于优化和部署深度学习推理的工具包，README 描述从 PyTorch、TensorFlow、ONNX 等模型格式到 x86/ARM CPU、Intel GPU 和 NPU 等部署设备的路径。实际兼容性与性能仍需按模型和硬件查官方文档。[README](../raw/2026-11-29/github-trending-readmes/openvinotoolkit__openvino.md)
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)：面向多种编码代理的图表技能，可生成包含 52 种图形类型的独立 HTML/SVG，并支持导入和导出。README 还描述从网站提取品牌色与字体的流程；用于私有站点前应检查其联网访问和数据发送行为。[README](../raw/2026-11-29/github-trending-readmes/cathrynlavery__diagram-design.md)
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)：近期话题研究技能，README 描述从 Reddit、X、YouTube、Hacker News、Polymarket、GitHub 和网页等来源检索、排序并生成带来源的摘要。部分数据源需要 API 凭据或登录态；部署前应审查授权、数据范围和外发路径，摘要仍需回到原始来源核实。[README](../raw/2026-11-29/github-trending-readmes/mvanhorn__last30days-skill.md)

### 播客 / 长对话

follow-builders 本轮 offered 1 集，inside/outside/unknown 为 0/1/0；没有目标日内 transcript，因此不写节目洞察。单集为 Latent Space 的《Inside the AI Training Data Market — Gabe Greenberg, G2i》，GUID `01a21efa-24c7-73e6-9c0f-67c191aeb8ff`，发布时间为 `2026-11-27T22:19:18Z`（北京时间 11 月 28 日）。聚合 transcript 状态 `ok`，canonical link 状态 `limited`，没有说话人或时间戳覆盖；这只说明中央 feed 实际提供的 1 集，不代表已逐一检查全部节目或它们没有更新。

- [单集来源链接](https://www.youtube.com/@LatentSpacePod)（上游提供的节目频道链接；canonical URL 未解析，`secondary-source`）
- [follow-builders feed 快照](../raw/2026-11-29/podcasts/follow-builders/feed-podcasts.json)
- [播客状态与覆盖](../raw/2026-11-29/podcast-items.json)
- [本地聚合 transcript](../raw/2026-11-29/podcasts/follow-builders/transcripts/inside-the-ai-training-data-market-gabe-greenberg-g2i-e28c91f7ab4c.md)（窗口外；本日报不据此写节目观点）

## 来源证据表

| 来源 | 实际状态与覆盖 | 证据及边界 |
| --- | --- | --- |
| RSS | 33 个源中 27 个成功；48/48 条匹配全文成功。 | [RSS 结果](../raw/2026-11-29/rss-items.json)。失败源和连接错误见“不确定性与待验证项”。 |
| AIHOT 精选 RSS | `aihot-selected` 状态 `ok`，最多 50 条均在窗口外；无主题命中，未读取关联原文。 | [feed 快照](../raw/2026-11-29/rss-feeds/aihot-selected.xml)与[RSS 结果](../raw/2026-11-29/rss-items.json)。AIHOT 标题/摘要固定为 `secondary-source`；最新 50 条是有界发现范围。 |
| GitHub Releases | Atom 7/7；OpenAI / Claude Code 重点发布正文 5 `ok`、5 `limited`。 | [GitHub 发布结果](../raw/2026-11-29/github-items.json)。limited 条目不据版本标题推断功能。 |
| GitHub Trending | 10 个项目；榜单描述 10/10、README 10/10。 | [Trending 原始结果](../raw/2026-11-29/github-trending.json)；项目级 README 链接见上文。仅为发现信号。 |
| 官方页面 | 4 个 `ok`、1 个 `limited`、0 个 `failed`；Anthropic Engineering 解析 0 个文章卡片。 | [官方页面状态](../raw/2026-11-29/official-pages.json)；[Anthropic Engineering 索引](../raw/2026-11-29/official-page-text/anthropic-engineering/anthropic-engineering-anthropic-engineering-9bba7c6d8f.index.html)。 |
| X/Twitter | twitterapi.io 50/50 账号成功，917 条原始推文、134 条保留。 | [采集结果](../raw/2026-11-29/twitterapi-io-results.json)；[主题摘要](../raw/2026-11-29/twitter-topic-brief.json)。结构化帖子均为 `direct-x`；不承诺完整时间线。 |
| follow-builders 播客 | 状态 `ok`；offered/inside/outside/unknown 为 1/0/1/0，transcript 1/0，canonical link 0/1，上游错误 0。 | [播客状态](../raw/2026-11-29/podcast-items.json)；[feed 快照](../raw/2026-11-29/podcasts/follow-builders/feed-podcasts.json)；[窗口外 transcript](../raw/2026-11-29/podcasts/follow-builders/transcripts/inside-the-ai-training-data-market-gabe-greenberg-g2i-e28c91f7ab4c.md)。该 transcript 属于 `secondary-source`。 |

## X/Twitter 覆盖说明

本轮通过 `twitterapi.io` 公开读取接口轮询 50 个配置账号，均返回成功；共得到 917 条原始推文，保留 134 条 `direct-x`。上方主题摘要按北京时间目标日筛选主题候选；转发、作者自述和没有展开的链接仍是帖子证据，不等同于原始文件、官方声明或独立验证。未出现在结果中的推文不代表账号没有更新，也不代表完整时间线覆盖。

## 不确定性与待验证项

- 首轮与系统网络重跑后，以下 6 个 RSS 源仍失败：`huggingface-blog`、`dwarkesh-patel`、`gwern`、`ted-mabrey`、`thomas-otter`、`sarah-constantin`。其中 `dwarkesh-patel` 返回空响应，其余报告 TLS/SSL 连接错误；两次统一采集均保留其失败状态。
- AIHOT 50 条均有发布时间和原文链接状态 `ok`，但都在目标日外；因此原文抓取按规则跳过，50 条 `fulltext_status` 均为 `skipped`。不得把 AIHOT 摘要当作原文或当作完整行业覆盖。
- OpenAI Codex 5/5 条发布正文 `limited`，只得到版本标题；Anthropic Engineering 只得到索引且解析 0 个有效卡片，不能判断该页目标日内是否有新文。
- 播客虽然提供 1 份可读 transcript，但发布时间在窗口外，canonical URL 缺失、链接状态 `limited`，且 transcript 没有说话人和时间戳标注。它是 follow-builders 聚合材料，未做音频复核；本轮没有可写为目标日洞察的单集。详情见[播客状态](../raw/2026-11-29/podcast-items.json)、[feed 快照](../raw/2026-11-29/podcasts/follow-builders/feed-podcasts.json)和[本地 transcript](../raw/2026-11-29/podcasts/follow-builders/transcripts/inside-the-ai-training-data-market-gabe-greenberg-g2i-e28c91f7ab4c.md)。
- X/Twitter 内容限于 API 返回和主题筛选结果；`amasad` 对 Claude 行为的指称、`steipete` 转发的 Amazon 观点和其他作者预测均未在本轮独立核实。
- GitHub Trending 描述和 README 是项目方材料；榜单热度不验证成熟度、效果、安全性或维护状态。涉及漏洞测试、命令执行、联网抓取或外部服务的项目，使用前需审查范围、权限与数据路径。
- Riley Brown 帖子关联的 [agentnativeinc/v2 仓库](https://github.com/agentnativeinc/v2) README 已读取：[本地正文](../raw/2026-11-29/official-link-candidates/rileybrown-2126431351914233943-v2.extracted.md)。它用 Git 保存项目代码与文本，用独立存储保存素材和渲染结果，并提供版本比较、定时评论和恢复。关联候选的 `published_at` 为空、`window_status=unknown`；虽然文章/仓库内容可读，不能据此列为 11 月 29 日新增。

## 当天产物

- 运行摘要：[run-summary.json](../raw/2026-11-29/run-summary.json)
- 正文阅读清单：[report-reading-list.json](../raw/2026-11-29/report-reading-list.json)
- 采集清单与播客覆盖计数：[manifest.json](../raw/2026-11-29/manifest.json)
- RSS / AIHOT 原始结果与 AIHOT feed 快照：[rss-items.json](../raw/2026-11-29/rss-items.json)、[aihot-selected.xml](../raw/2026-11-29/rss-feeds/aihot-selected.xml)
- X/Twitter 结果与主题摘要：[twitterapi-io-results.json](../raw/2026-11-29/twitterapi-io-results.json)、[twitter-topic-brief.json](../raw/2026-11-29/twitter-topic-brief.json)
- 播客状态、follow-builders 快照与 transcript：[podcast-items.json](../raw/2026-11-29/podcast-items.json)、[feed-podcasts.json](../raw/2026-11-29/podcasts/follow-builders/feed-podcasts.json)、[本地 transcript](../raw/2026-11-29/podcasts/follow-builders/transcripts/inside-the-ai-training-data-market-gabe-greenberg-g2i-e28c91f7ab4c.md)
- 候选审计：[JSON](../reviews/2026-11-29-candidate-audit.json)；[Markdown](../reviews/2026-11-29-candidate-audit.md)
- 当日报告：[2026-11-29-daily-intel.md](2026-11-29-daily-intel.md)

## 边界与验证

本报告按北京时间 2026-11-29 目标日整理。正文阅读清单包含 11 个条目，其中 2 个有本地可读正文、9 个为结构化 X 或其他证据边界；其中 1 篇 RSS 正文进入目标日高信号，1 个 X 关联仓库候选的发布时间未知。播客 artifact 存在，状态与 offered/inside/outside/unknown、transcript 和 canonical-link 计数已写入 manifest。候选审计、严格校验与日期 bundle 已通过；9 个 enabled trend 均有 `no-new-signal` 标记，Phase 2 与趋势验证完成且未触发专题正文重写。
<!-- dsi-candidate-audit: covered=12 missed=48 -->
