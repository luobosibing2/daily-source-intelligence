## 直接答案

2026-12-03 统一采集后的阅读清单有 28 项；其中 11 项有本地正文路径，CMU Safety Nudges 归档只有页首元信息，实际有 10 项实质正文。另有 17 项是 direct-X 结构化证据或正文受限项。首次 prepare 新增 57 条去重状态记录；同日重跑新增 0 条。今日高信号集中在 Anthropic 两个新模型的新闻页标题、Claude Code v2.1.335、OpenAI 对企业推理模型使用的研究、Anthropic 用户福祉研究、Ramp 的 AI 工程实践，以及企业工作流和本地化部署的产品消息。不同来源的发布时间存在前一天文章在目标日再次被转发的情况，下面分别标出文章日期和帖文日期。

## 采集范围

- 目标日为北京时间 2026-12-03。按要求两次运行统一入口 DAILY_INTEL_OPENCLI_PROFILE=t26bdsv2 python3 scripts/dsi.py run --date 2026-12-03：首次采集后，RSS 有多个独立源出现空响应或 TLS 连接错误，因此在系统网络上原样重试。两次命令都退出 0；重试没有改善覆盖，最终 RSS 成功数由 29/33 变为 28/33。以下均按重试后的 raw 工件写作。运行状态见[运行摘要](../raw/2026-12-03/run-summary.json)和[采集 manifest](../raw/2026-12-03/manifest.json)。
- RSS/Atom 启用源 28/33 成功；52 条匹配或一手重点正文尝试中，49 条可读、3 条失败。最终失败源为 dwarkesh-patel（空响应）、gwern、ted-mabrey、thomas-otter、sarah-constantin（TLS/SSL 连接错误）。完整状态和错误见[RSS 原始结果](../raw/2026-12-03/rss-items.json)。
- AIHOT 精选 feed 状态 ok，读取最新 50 条；[feed 快照](../raw/2026-12-03/rss-feeds/aihot-selected.xml)与 RSS 条目记录保留其站点链接、GUID 和原文链接。50 条均有发布时间、GUID 和原文链接记录；目标日窗口内 6 条，其中 4 条匹配关注方向、2 条未命中；44 条窗口外。4 条匹配候选中，3 条 X 原帖经公共 HTTP 抓取失败，另 1 条 CMU 页面虽标记 fulltext_status=ok，但本地归档只有标题、作者、日期和原文链接，没有实质正文。AIHOT 摘要始终只是 secondary-source 发现证据；最新 50 条不是完整 AI 新闻覆盖。
  - Gemini 任务代办扩展：GUID rwk3pz40azp5tgk42sevckodh；[AIHOT 站内条目](https://aihot.news/items/rwk3pz40azp5tgk42sevckodh)指向[X 原帖](https://x.com/joshwoodward/status/2128229982975689048)。原帖读取失败，不能把 AIHOT 所述的覆盖范围当作已核实事实。
  - Safety Nudges：GUID qic7e801g4tes4ut069vhgixi；[AIHOT 站内条目](https://aihot.news/items/qic7e801g4tes4ut069vhgixi)指向[CMU 页面](https://blog.ml.cmu.edu/2026/12/02/safety-nudges-supporting-user-judgment-in-the-age-of-ai-chatbots/)。OpenCLI 归档仅保留页首元信息；按有限正文处理。
  - Gemini 4 Live / Live Translate：GUID ubu8f35tq1clz0ejtx6su14jv；[AIHOT 站内条目](https://aihot.news/items/ubu8f35tq1clz0ejtx6su14jv)指向[X 原帖](https://x.com/GoogleAI/status/2128176366466093527)，原帖读取失败。
  - Claude Code 技巧提示：GUID qd7mnkuakqnuyvjawt4rmk183；[AIHOT 站内条目](https://aihot.news/items/qd7mnkuakqnuyvjawt4rmk183)指向[X 原帖](https://x.com/adocomplete/status/2128161673454489903)，原帖读取失败。该摘要称技能可以预先执行 !gh pr diff；仍属二手线索，未计作已核实用法。
  - Perplexity 云凭据事件（GUID z74xxdlb3xi6iw7jylpqb5613）和 Princeton/Anthropic 记忆安全论文（GUID m7zued5ym2syjanky5u9cf7bq）都在目标日窗口内，但未命中已配置日报主题，fulltext_status=skipped；对应 [Perplexity 站内条目](https://aihot.news/items/z74xxdlb3xi6iw7jylpqb5613)和[记忆论文站内条目](https://aihot.news/items/m7zued5ym2syjanky5u9cf7bq)只作覆盖处置记录。
- GitHub release Atom 源 7/7 成功；10 条一手重点 release 正文有 5 条可读、5 条 limited。Claude Code v2.1.335 正文可读；OpenAI Codex 当日 5 个 alpha 条目只有版本行，不能据此推断功能变化。见[release 记录](../raw/2026-12-03/github-items.json)。
- GitHub Trending 成功解析 10 个仓库，description 10/10、README 10/10 归档并阅读。Trending 仅用于发现项目；功能、指标和安全声明以 README 自述为限。见[Trending 原始结果](../raw/2026-12-03/github-trending.json)。
- 官方页面 4/5 成功，Anthropic Engineering limited：页面抓取到 HTML，但没有解析出有效文章卡片，因此不能据此写“当天无新文章”。Anthropic News 首页通过 OpenCLI 读取到 12 月 3 日的标题和摘要；Anthropic Fable 5.2 / Mythos 5.2 与 S-1 信息只按索引级线索处理，未读取单篇正文。见[官方页面状态](../raw/2026-12-03/official-pages.json)和[Anthropic News 页面归档](../raw/2026-12-03/official-page-text/anthropic-news-page-anthropic-news-cfba690417.opencli.md)。
- twitterapi.io 状态 ok，50/50 个配置账号读取成功，按主题保留 244 条 direct-x。主题简报是滚动 24–36 小时结果，不代表完整账号时间线。见[X 原始结果](../raw/2026-12-03/twitterapi-io-results.json)和[X 主题简报](../raw/2026-12-03/twitter-topic-brief.json)。
- follow-builders 播客工件存在且状态 ok：上游 offered 1 集、allowed 1 集；目标日内 0 集、窗口外 1 集、时间未知 0 集；transcript 1 条可读、单集链接 1 条可用、上游错误 0。这个数字只表示中央 feed 本轮提供 1 集，不表示逐一检查所有配置节目。路径和归档见[播客规范化记录](../raw/2026-12-03/podcast-items.json)、[原始 feed 快照](../raw/2026-12-03/podcasts/follow-builders/feed-podcasts.json)和[transcript](../raw/2026-12-03/podcasts/follow-builders/transcripts/how-gemini-4-put-google-deepmind-back-at-the-frontier-melvin-johnson-amp-omar-sa-a386414abe6c.md)。

## 今日高信号

1. **Anthropic 新闻页列出 Claude Fable 5.2 与 Claude Mythos 5.2。** 12 月 3 日的 Anthropic News 首页称两款模型面向高难度技术工作，在编程、金融和科学领域设定新水平；当前只读到新闻页标题和一句摘要，具体能力及评测仍待单篇正文验证。[新闻页归档](../raw/2026-12-03/official-page-text/anthropic-news-page-anthropic-news-cfba690417.opencli.md) · [单篇入口](https://www.anthropic.com/claude-fable-and-mythos-5-2)
2. **Claude Code v2.1.335 增加远程 MCP、交互和审计能力。** 一手 release 正文包括 claude mcp add --web、更多命令补全、终端内点选文件路径、云端会话加载仓库 .claude/skills，以及 claude-api harness-audit；正文可读，实际运行效果本轮未测试。[GitHub release](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) · [本地 release 正文](../raw/2026-12-03/github-release-fulltext/anthropics-claude-code/anthropics-claude-code-v2.1.335-708d098abf.atom.md)
3. **OpenAI 报告企业用户对大型推理模型的请求增长。** OpenAI Economic Research 称，4 月至 11 月，活跃企业用户每周向大型推理模型发送的请求增加 3.5 倍，总请求增加 1.4 倍；19 个部门中，基准测试进步与模型使用增长的相关系数为 0.34。样本和分析来自 OpenAI 自身业务用户，相关不代表因果；RSS 时间和正文日期落在目标日窗口，但提取头部还残留 9 月 16 日日期，存在元数据不一致。[OpenAI 正文](https://openai.com/index/the-demand-for-frontier-intelligence) · [本地正文](../raw/2026-12-03/rss-fulltext/openai-blog/openai-blog-the-demand-for-frontier-intelligence-f2921a4160.opencli.md)
4. **Anthropic 发布约 2,000 名 Claude 用户的福祉研究。** 公司在目标日北京时间的官方 X 帖文介绍该研究；研究正文日期为 12 月 2 日。正文称更有意图地使用 AI 与较高福祉相关，而使用时长与福祉几乎没有关联；研究为付费观察性样本，约 600 人完成六个月回访，不能据此得出 AI 使用导致某种福祉结果。[官方 X 帖文](https://x.com/AnthropicAI/status/2128191064435802542) · [Anthropic 研究正文](https://www.anthropic.com/research/wellbeing-ai-use) · [本地正文](../raw/2026-12-03/official-link-candidates/anthropicai-2128191064435802542-wellbeing-ai-use.extracted.md)
5. **Ramp 展示 AI 编程代理和审核流程如何进入金融科技公司的交付系统。** The Pragmatic Engineer 对 Ramp CTO Rahul Sengottuvelu 与应用 AI 负责人 Veeral Patel 的访谈整理，提到内部编码代理 Inspect、代理互审、模型路由和成本管理；Ramp 计划让部分低风险变更无需人工直接上线，但该做法仍在试验、尚未投入生产。材料是二手访谈报道，不是 Ramp 独立审计结果。[报道与访谈页面](https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai) · [本地正文](../raw/2026-12-03/rss-fulltext/pragmatic-engineer/pragmatic-engineer-how-ramp-builds-with-ai-408e34ea7e.extracted.md)
6. **OpenAI 与 Anthropic 当日都提到 AWS AI Factories 的本地部署。** OpenAI 称客户可通过 Bedrock 在自有数据中心运行模型，Anthropic 则称 Claude 已在批准地区通过 AI Factories 提供；OpenAI 合作页面进一步说明基础设施由 AWS 部署和运营。帖文是 direct-x 产品说明，页面是官方材料，型号覆盖和运行边界仍待技术文档或实际部署验证。[OpenAI 帖文](https://x.com/OpenAI/status/2128193948124619259) · [Claude 帖文](https://x.com/claudeai/status/2128280613883162826) · [AWS 合作页面](https://openai.com/business/partners/aws) · [本地页面归档](../raw/2026-12-03/official-link-candidates/openai-2127923202923860274-aws.opencli.md)
7. **OpenAI 当日帖文提到 Salesforce 工作流、dots 扩展和 Build 模型接入。** 一条帖文重提 Salesforce 插件与 dots，Sam Altman 同日发帖称 dots 扩展到 Plus 和欧盟，另一条 OpenAI 帖文称 OpenAI 模型将接入 Build（前 Cursor）。Salesforce 详细功能和权限边界来自前一北京时间日期的官方正文；Build 帖文未附本地产品说明，报告只记录帖文本身。[Salesforce 帖文](https://x.com/OpenAI/status/2128235894683648028) · [Sam Altman 帖文](https://x.com/sama/status/2128248766792618217) · [Build 帖文](https://x.com/OpenAI/status/2128275305320399293) · [前一日 Salesforce 正文](https://openai.com/index/expanding-our-salesforce-partnership) · [本地正文](../raw/2026-12-03/official-link-candidates/openai-2128235894683648028-expanding-our-salesforce-partnership.opencli.md)

## 按主题分组摘要

### 企业智能体与工作流

OpenAI 与 Salesforce 的详细合作文章按 RSS 正文日期属于 12 月 2 日，不是 12 月 3 日的新文章。其内容包括 beta 插件在 ChatGPT 中连接 Sales、Marketing、Revenue Cloud 工作流；dots 可以在 ChatGPT 或 Slack 中持续跟进任务；管理员可决定是否允许写操作，Salesforce 继续执行账户权限、业务规则和审批，用户在屏幕上确认拟议记录更新。[官方正文](https://openai.com/index/expanding-our-salesforce-partnership) · [本地归档](../raw/2026-12-03/official-link-candidates/openai-2128235894683648028-expanding-our-salesforce-partnership.opencli.md)。

Leave a Nest 的 OpenAI 客户案例称，公司有 44 个活跃 dots；dot 根据 Slack 中既有讨论标出幻灯片内容过期，也能在一个 Slack 线程中汇总使用限额申请、负责人审查和调整。此案例说明厂商展示的工作方式，不能代表独立评估或普遍成效。[OpenAI 案例](https://openai.com/business/customer-stories/leave-a-nest) · [本地正文](../raw/2026-12-03/rss-fulltext/openai-blog/openai-blog-how-leave-a-nest-s-cio-caught-an-outdated-slide-with-his-dot-94e1925493.opencli.md)。

Ramp 访谈还谈到：CTO 每月合并 100–300 个 PR（其中不少来自 Inspect 自动化）；代码审核代理可与编写代理互审；AI 费用集中在少数人、功能和模型上，因此定点优化可能比零散调整有效。作者转述的低风险自动上线仍未启用；这些数字和判断归属于受访者及报道者。[访谈报道](https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai) · [本地归档](../raw/2026-12-03/rss-fulltext/pragmatic-engineer/pragmatic-engineer-how-ramp-builds-with-ai-408e34ea7e.extracted.md)。

### 模型使用与社会影响

OpenAI 的企业用户研究将使用增长与部门表现关联起来，但没有证明更强的模型造成了业务增长；研究使用 OpenAI 的企业产品数据，不应直接推广到所有行业或模型产品。[本地研究正文](../raw/2026-12-03/rss-fulltext/openai-blog/openai-blog-the-demand-for-frontier-intelligence-f2921a4160.opencli.md)。

Anthropic 的福祉研究中，73% 受访者在 AI 使用意图指标上得分不低于 3.5/5；意图与自知、关系、能力和生活满意度的相关系数依次为 0.36、0.29、0.21、0.17。研究说明了付费招募、样本只包括 Claude 活跃用户、回访流失及非因果限制；发布页的研究结论只能作为早期观察。[研究正文](https://www.anthropic.com/research/wellbeing-ai-use)。

Anthropic News 首页在 12 月 3 日还列出拟 IPO 的 S-1 提交以及 Public Benefit Fund 公告，当前归档仅含新闻索引标题和摘要，没有读取两篇正文，因此不从中推断公司治理或融资条款。[首页归档](../raw/2026-12-03/official-page-text/anthropic-news-page-anthropic-news-cfba690417.opencli.md) · [S-1 新闻入口](https://www.anthropic.com/news/s1-sec)。

### 编程工具和基础设施

- Claude Code v2.1.335 的 release 正文列出远程 MCP connector 添加命令、TAB 补全、全屏终端内点击打开文件、云端会话读取仓库 skills、Interrupt hook、组织网关登录续接，以及 /claude-api harness-audit。README 或 release 文本描述不等于本轮环境已实测这些功能。[release 正文](../raw/2026-12-03/github-release-fulltext/anthropics-claude-code/anthropics-claude-code-v2.1.335-708d098abf.atom.md)。
- OpenAI Codex 0.175.0-alpha.9 至 alpha.13 在目标日窗口内出现，但 Atom 正文只有版本字符串，均为 limited；不对 Codex 功能变化下结论。[GitHub 条目](../raw/2026-12-03/github-items.json)。
- Simon Willison 报道 Datasette Charts 插件会按数据形状建议可视化，演示包括地图、折线、箱线图与日历热图；Datasette 1.0a47 增加关联记录标签模板及列排序，并将顺序写入 URL 和 localStorage。两项属于项目自身发布/作者博客，和智能体能力不是同一证据层。[Charts 文章](https://simonwillison.net/2026/Dec/2/datasette-charts/) · [1.0a47 文章](https://simonwillison.net/2026/Dec/2/datasette/) · [本地正文](../raw/2026-12-03/rss-fulltext/simonwillison/simonwillison-datasette-1.0a47-0f0397f300.extracted.md)。

### GitHub Trending 每日热门项目

当日 Trending 共 10 个项目，描述和 README 覆盖均为 10/10。以下说明来自各项目 README，不代表验证了安装或运行行为；上榜只是发现信号。

1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) 面向授权的漏洞赏金和红队测试，把漏洞模式、身份/基础设施攻击路径和侦察到报告的流程封装成 Claude Code 技能与命令。README 声称有 85 个技能和 16 个命令，并明确限于自有或获授权的目标；工具仍属双用途，效果与约束未经独立验证。[本地 README](../raw/2026-12-03/github-trending-readmes/elementalsouls__Claude-BugHunter.md)
2. [obra/superpowers](https://github.com/obra/superpowers) 为编码智能体提供可组合的开发流程技能，从澄清需求和设计确认到 worktree、任务拆分、TDD、代码审阅与收尾。README 展示跨多个代理宿主的安装路径，但兼容性和结果没有在本轮验证。[本地 README](../raw/2026-12-03/github-trending-readmes/obra__superpowers.md)
3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) 用生成式流程为现有桌面/后端软件建立 CLI 包装，让代理可用参数和 JSON 与软件交互；README 描述七阶段生成器、CLI-Hub 和 editable 安装。应用覆盖、测试数据及命令副作用以项目自述为限。[本地 README](../raw/2026-12-03/github-trending-readmes/HKUDS__CLI-Anything.md)
4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 面向教学的小型语言模型训练代码，覆盖 tokenizer、预训练、监督微调、LoRA、偏好优化与多卡训练。主模型为 64M 参数，README 估算单张 RTX 3090 上训练耗时和费用；作者也说明其模型泛化和事实能力有限。[本地 README](../raw/2026-12-03/github-trending-readmes/jingyaogong__minimind.md)
5. [cursor/plugins](https://github.com/cursor/plugins) 是 Cursor 官方插件目录，插件目录通过 .cursor-plugin/plugin.json 描述，可包含技能、规则、MCP 配置或文档。它适合观察插件目录和发布格式；目录存在不能证明每个插件权限或外部集成行为。[本地 README](../raw/2026-12-03/github-trending-readmes/cursor__plugins.md)
6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) 为网页内容提供抓取、搜索、爬取和映射接口；本地 CLI 支持单页/站点任务并可配置是否回退云端，完整自托管依赖 Redis、Postgres、浏览器服务或 Kubernetes。实际网页覆盖、费用、数据是否外送和解析质量需要按部署和站点检查。[本地 README](../raw/2026-12-03/github-trending-readmes/firecrawl__firecrawl.md)
7. [nginx/nginx](https://github.com/nginx/nginx) 是 Web 服务器、反向代理、负载均衡与缓存基础设施；README 说明 master 进程读取配置并管理处理请求的 worker，共享内存用于跨 worker 状态。它是基础设施项目的热门发现，不是新的 AI 发布。[本地 README](../raw/2026-12-03/github-trending-readmes/nginx__nginx.md)
8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) 将模型转换、编译并部署到 CPU、GPU 或 NPU，面向异构设备推理；README 列出 Python/C++ 等接口和 GenAI 功能。模型与设备支持、实际性能仍需按目标硬件验证。[本地 README](../raw/2026-12-03/github-trending-readmes/openvinotoolkit__openvino.md)
9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) 是生成 HTML/SVG 技术图示的智能体技能，支持多种图表类型、draw.io/Mermaid/Excalidraw/PlantUML 导入和 PNG/SVG 导出，并带布局检查。文档建议频繁变化的流程图仍用 Mermaid；内容准确性需要人工审阅。[本地 README](../raw/2026-12-03/github-trending-readmes/cathrynlavery__diagram-design.md)
10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) 将 Reddit、X、YouTube、TikTok、HN、Polymarket 等发现源并行搜索，再按互动、相关性和时效聚类为简报；额外来源可能依赖自带密钥或浏览器会话。覆盖由配置和凭据决定，互动度不能替代证据质量。[本地 README](../raw/2026-12-03/github-trending-readmes/mvanhorn__last30days-skill.md)

### 一手重点源 / First-party OpenAI & Claude Code

- OpenAI Blog 在本轮有 5 条候选：The demand for frontier intelligence 和 Leave a Nest 客户案例的 RSS 时间为北京时间 12 月 3 日 04:00，正文可读；Salesforce、dots 扩展和 AWS re:Invent 文章正文可读，但 feed 时间落在前一北京时间日期。Salesforce 与 dots 文章后续仍出现在滚动 X 摘要中，不因此改写其首次发布时间。详情见[RSS 状态](../raw/2026-12-03/rss-items.json)。
- OpenAI Codex 5 条 alpha release 都落在目标日窗口，Atom 内容只有版本行，状态 limited。
- Claude Code 当日 release v2.1.335 正文可读；同一 feed 还归档了 v2.1.331–v2.1.334，但这些不属于目标日新发布。正文和发布时间见[GitHub release 记录](../raw/2026-12-03/github-items.json)。

### X/Twitter 推主主题摘要

简报按配置主题统计，主题计数可重叠，窗口为滚动 24–36 小时，所以下列帖文中包含前一北京时间日内容。每项均保留 direct-x 链接；API 返回/转发不代表完整时间线或原始网页正文。

- **LLM / Frontier Models（73 条）：** OpenAI 关于 Salesforce 插件与 dots 的帖文发布时间为 12 月 3 日 05:12（北京时间），原文博客在前一日已发布。[direct-x](https://x.com/OpenAI/status/2128235894683648028)
- **AI Agent / Agentic Workflow（132 条）：** 同一条 OpenAI 帖文提到在 ChatGPT 与 dots 中使用 Salesforce 工作流；详细权限和 beta 范围以[官方博客](https://openai.com/index/expanding-our-salesforce-partnership)为准。另有 @Hesamation 转发 Arav Srinivas 对 Perplexity 遭遇自主智能体攻击的描述，帖文称尝试发生在 10 月底和 11 月初；这条 direct-x 是转帖且内容截断，本轮未读其原始报告，不据此核实事件。[OpenAI direct-x](https://x.com/OpenAI/status/2128235894683648028) · [转帖](https://x.com/Hesamation/status/2128218006312321486)
- **AI Coding / Developer Tools（95 条）：** OpenAI 帖文称 OpenAI 与 SpaceX 达成协议，将模型（包括 Astra）带到 Build（前 Cursor）；kloss_xyz 随后转发相关消息。两条均为 direct-x，转帖截断且未附本地产品说明。[OpenAI direct-x](https://x.com/OpenAI/status/2128275305320399293) · [转帖](https://x.com/kloss_xyz/status/2128279391214170388)
- **AI Governance / Public Legitimacy（14 条）：** Anthropic 官方账号介绍对约 2,000 名 Claude 用户的付费观察研究；帖子为 12 月 3 日 02:14（北京时间），研究正文标注日期为 12 月 2 日。[direct-x](https://x.com/AnthropicAI/status/2128191064435802542)
- **AI Infrastructure / Open Source（3 条）：** OpenAI 和 Claude 账号提到 AWS AI Factories/Bedrock 的客户数据中心部署；同主题还包括 Guillermo Rauch 宣布 Vercel MCP 增加 AI Gateway MCP 工具。帖文只确认账号发布内容，未测试调用链。[OpenAI direct-x](https://x.com/OpenAI/status/2128193948124619259) · [Claude direct-x](https://x.com/claudeai/status/2128280613883162826) · [Vercel 账号 direct-x](https://x.com/rauchg/status/2128193805446746423)
- **Indie Hacking / Solo Founder（41 条）：** 最高相关的 Box CEO 营收帖发布于 12 月 2 日北京时间，属于滚动窗口的早前信号，不是目标日新帖；季度数字为账号自述。[direct-x](https://x.com/levie/status/2127974157589860732)
- **Product / Growth / GTM（82 条）：** Sam Altman 的帖文称 dots 扩展至 Plus 和欧盟；OpenAI Salesforce 合作帖也在目标日北京时间发布，但详细博客在前一日已刊出。[Sam Altman direct-x](https://x.com/sama/status/2128248766792618217) · [OpenAI direct-x](https://x.com/OpenAI/status/2128235894683648028)
- **AI Systems / Automation（69 条）：** OpenAI 帖文称模型将接入 Build；kloss_xyz 随后转发相关消息。转帖内容被截断，本轮没有产品文档或运行验证。[OpenAI direct-x](https://x.com/OpenAI/status/2128275305320399293) · [转帖](https://x.com/kloss_xyz/status/2128279391214170388)
- **Forward Deployed Engineering / Enterprise AI Deployment（2 条）：** 本主题最高分帖子是 OpenAI 的 GPT-6.2 Cyber 公告，发布时间属 12 月 2 日北京时间；不是目标日新帖。今天的 AI Factories 帖文在本主题简报中没有命中 FDE 分类，不能把它强行归作 FDE 信号。[direct-x](https://x.com/OpenAI/status/2127923202923860274)

### 播客 / 长对话

follow-builders 本轮实际 offered 1 集：Latent Space 的 How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero。发布时间为 2026-12-01T20:18:12Z，落在目标日窗口外；inside=0、outside=1、unknown=0，因此不形成目标日洞察卡，也不表示所有配置节目都无更新。

- 身份 GUID：01a23329-d529-7732-a524-03b750980c12；规范身份 podcast:latent-space:01a23329-d529-7732-a524-03b750980c12。
- [单集链接](https://www.youtube.com/watch?v=RxhG9QCs7bI) 的 canonical link 状态为 ok；transcript 状态为 ok，来源方法为 aggregator-transcript，长度 32,906 字符；说话人和时间戳覆盖均为 false，且未作音频复核。
- [规范化记录](../raw/2026-12-03/podcast-items.json)、[原始 feed 快照](../raw/2026-12-03/podcasts/follow-builders/feed-podcasts.json)、[窗口外 transcript](../raw/2026-12-03/podcasts/follow-builders/transcripts/how-gemini-4-put-google-deepmind-back-at-the-frontier-melvin-johnson-amp-omar-sa-a386414abe6c.md)。证据等级为 secondary-source；聚合 transcript 不作为目标日事实来源。

## 来源证据表

| 来源 | 本轮状态与覆盖 | 证据与工件 |
| --- | --- | --- |
| RSS/Atom | 28/33 源成功；52 次正文尝试，49 ok、3 failed；重试后仍有 5 个 feed 源失败 | [RSS 条目、原文和失败原因](../raw/2026-12-03/rss-items.json) |
| AIHOT | 最新 50；6 inside、44 outside；4 matched、2 not relevant；3 个 X 原文读取失败，1 个页面归档只有元信息 | secondary-source；[feed 快照](../raw/2026-12-03/rss-feeds/aihot-selected.xml)、[采集记录](../raw/2026-12-03/rss-items.json)、[Safety Nudges 有限归档](../raw/2026-12-03/rss-fulltext/aihot-selected/aihot-selected-cmu-safety-nudges-472901a002.opencli.md) |
| GitHub releases | Atom 7/7；一手重点正文 5/10 ok、5/10 limited | [release 记录](../raw/2026-12-03/github-items.json)、[Claude Code v2.1.335 正文](../raw/2026-12-03/github-release-fulltext/anthropics-claude-code/anthropics-claude-code-v2.1.335-708d098abf.atom.md) |
| GitHub Trending | 页面 ok；10 个仓库；描述 10/10，README 10/10 | secondary-source discovery；[Trending 结果](../raw/2026-12-03/github-trending.json) |
| 官方页面 | 4/5 ok；Anthropic Engineering limited/0 张有效卡片；Anthropic News 首页有 12/03 标题/摘要，但非单篇正文 | [官方页面状态](../raw/2026-12-03/official-pages.json)、[News 页面归档](../raw/2026-12-03/official-page-text/anthropic-news-page-anthropic-news-cfba690417.opencli.md) |
| X/Twitter | twitterapi.io 50/50 账号 ok；保留 244 条 | direct-x；[API 原始结果](../raw/2026-12-03/twitterapi-io-results.json)、[主题简报](../raw/2026-12-03/twitter-topic-brief.json) |
| 播客 | follow-builders ok；offered/allowed/inside/outside/unknown = 1/1/0/1/0；transcript 1 ok、link 1 ok、errors 0 | secondary-source；[规范化记录](../raw/2026-12-03/podcast-items.json)、[feed 快照](../raw/2026-12-03/podcasts/follow-builders/feed-podcasts.json)、[窗口外 transcript](../raw/2026-12-03/podcasts/follow-builders/transcripts/how-gemini-4-put-google-deepmind-back-at-the-frontier-melvin-johnson-amp-omar-sa-a386414abe6c.md) |

## X/Twitter 覆盖说明

本轮仅使用 twitterapi.io 公开读取端点，50/50 配置账号读取成功，主题简报保留 244 条推文。简报覆盖滚动 24–36 小时，主题之间会重复计数；它不表示账号完整时间线。报告中的直接账号材料标为 direct-x；转帖、个人观察和 API 摘要不能替代原链接正文。AIHOT 的 X 摘要始终标为 secondary-source。未使用登录态浏览器读取 X，亦未使用写操作或 Exa MCP。

## 不确定性与待验证项

- 重试后仍有 5 个 RSS feed 失败：dwarkesh-patel 返回空响应；gwern、ted-mabrey、thomas-otter、sarah-constantin 返回 TLS/SSL 错误。重试未修复环境覆盖，需以来源失败状态理解，不解释为无更新。详情见[RSS 结果](../raw/2026-12-03/rss-items.json)。
- RSS 命中正文的 3 次失败均为 AIHOT 指向的 X 原文：Gemini 任务代办、Gemini 4 Live/Live Translate、Claude Code !gh pr diff 技巧。原始错误说明只允许公共 HTTP，因此没有用登录态浏览器；三条 AIHOT 摘要不能提升为 direct-x 或原文事实。
- AIHOT 另有一条 CMU 页面虽被采集器记录为 fulltext_status=ok，本地文件只有 298 字符的页首元信息。报告按正文不足处理；AIHOT 摘要所说的扩展机制未由本地原文验证。AIHOT 50 条全部有时间、GUID 和原文链接记录；其中 44 条窗口外、2 条未命中日报主题。
- Anthropic Engineering 已抓到 347 KB 索引 HTML，但没有解析出有效文章卡片，状态 limited。Anthropic News 页面读到 Claude Fable 5.2 / Mythos 5.2、S-1 和 Public Benefit Fund 标题/摘要，未归档或阅读对应单篇正文。未验证这些单篇的详细功能、条件或治理安排。
- OpenAI News 页面通过 OpenCLI 只形成简短首页摘要；详细文章以 RSS 原文为准。The demand for frontier intelligence 的 RSS 日期与正文日期落在目标窗口，但提取头部保留 9 月 16 日元数据，采用 RSS pubDate 和正文主体日期，保留该元数据异常。
- Leave a Nest 客户案例的 RSS 时间落在目标窗口，但页面提取头部仍显示 11 月 16 日，正文展示 12 月 2 日；日报保留其客户案例内容，不把它当作首次发布日已确认的新闻。
- OpenAI Salesforce、AWS 和 dots 三篇博客的发布时间有的在 12 月 2 日北京时间；即使相关帖文在滚动 X 简报中出现，也不会把博客初次发布时间改成 12 月 3 日。AWS 数据中心帖文自身是目标日 direct-x；其链接页面未给出可确认的具体更新时间。
- OpenAI Codex 的 5 个目标日 alpha release 正文只有版本号。不能从版本顺序、X 主题匹配或相邻版本推断任何功能。
- Ramp 的 PR 数、模型成本、自动上线试验和效果是 The Pragmatic Engineer 对受访者的二手报道；低风险自动部署尚未投产，未独立验证。
- follow-builders 的 offered=1 仅覆盖本轮中央 feed；该集窗口外，speaker/timestamp 覆盖为 false，transcript 是聚合文本且没有音频复核。
- Trending 页面热度只作 discovery signal。README 中的项目功能、参数、测试量、速度/成本、权限和安全机制多数是项目自述；漏洞测试工具具双用途，部署或接入服务时需单独核查权限和数据路径。

## 当天产物

- [运行摘要](../raw/2026-12-03/run-summary.json)
- [report-reading-list](../raw/2026-12-03/report-reading-list.json)
- [采集 manifest](../raw/2026-12-03/manifest.json)
- [播客规范化工件](../raw/2026-12-03/podcast-items.json)、[原始 feed 快照](../raw/2026-12-03/podcasts/follow-builders/feed-podcasts.json)、[窗口外 transcript](../raw/2026-12-03/podcasts/follow-builders/transcripts/how-gemini-4-put-google-deepmind-back-at-the-frontier-melvin-johnson-amp-omar-sa-a386414abe6c.md)
- [候选审计 Markdown](../reviews/2026-12-03-candidate-audit.md) 与 [JSON](../reviews/2026-12-03-candidate-audit.json)
- [当天趋势报告](../trend/reports/2026-12-03-trend-report.md)
- 日期化产物：[索引 JSON](2026-12-03-daily-intel.index.json)、[HTML bundle](2026-12-03-daily-intel.html)和站点[总索引](index.html)

## 边界与验证

报告依据最终 report-reading-list 的 28 项记录：11 项存在本地正文路径，其中 10 项是实质正文、1 项只有页首元信息；其余 17 项保留 direct-X 结构化材料或正文边界。AIHOT 报告同时保留聚合站 GUID、feed snapshot 和 original-link provenance；follow-builders 报告保留上游 offered 数、窗口、transcript 与 canonical-link 状态。

候选审计共 111 条：21 条覆盖在正文，90 条未进入正文。90 条均有 JSON 处置和说明：9 条 RSS 在时间窗外、2 条重复、54 条未选入主题摘要、19 条与关注范围无关、6 条证据不足。

所有 9 个 enabled trend 都恰有一个 2026-12-03 marker。Phase 1 生成 13 条候选；Phase 2 内部 verification 为 ok，已更新当天[趋势报告](../trend/reports/2026-12-03-trend-report.md)。5 个专题正文完成重写：

- [Claude Code Feature Watch](../trend/claude-code-feature-watch.md)：new-signal。
- [Codex & Claude Code Usage Tactics](../trend/codex-claude-usage-tactics.md)：needs-fulltext；AIHOT 使用技巧原帖没有可读正文。
- [Codex Feature Watch](../trend/codex-feature-watch.md)：needs-fulltext；5 条目标日 Codex alpha release 只有版本行。
- [Enterprise Delivery System](../trend/enterprise-delivery-system.md)：new-signal。
- [Memory & Dream](../trend/memory-dream.md)：needs-fulltext；AIHOT 记忆风险线索没有论文正文。

4 个专题已检查并记录无新增，保留现有正文：

- [AI Governance Legitimacy](../trend/ai-governance-legitimacy.md) · [no-new-signal marker](../trend/raw/2026-12-03/ai-governance-legitimacy/no-new-signal.json)
- [Financial Agents](../trend/financial-agents.md) · [no-new-signal marker](../trend/raw/2026-12-03/financial-agents/no-new-signal.json)
- [Forward Deployed Engineering](../trend/forward-deployed-engineering.md) · [no-new-signal marker](../trend/raw/2026-12-03/forward-deployed-engineering/no-new-signal.json)
- [Claude Tag Identity](../trend/claude-tag-identity.md) · [no-new-signal marker](../trend/raw/2026-12-03/claude-tag-identity/no-new-signal.json)

run-trend-stage.py --check 与 dsi.py check 均通过；严格报告校验和日期 bundle 将在上述链接回填后重跑。

<!-- dsi-candidate-audit: covered=21 missed=90 -->
