# 基础设施

[全部分类](INDEX.md) · [返回首页](../../../README.md)

模型接入、认证、运行环境与系统支撑。

<a id="category-index"></a>

**同类比较**

> 比较表与下方短评均按插件名字母顺序排列；点击插件名跳转到本页短评。

| 插件 | 主要用途 | 关键使用条件 |
| --- | --- | --- |
| [@hyzyn/dsh-docker](#plugin-1335046216-packages-docker) | 在 DSH 中巡检本地或 SSH 主机容器，查看日志与资源，并提供默认只读的模型工具。 | 已有CLI核对能力的人可在非关键环境只观察容器列表与限定时间日志，保持Docker变更和一次性exec关闭，并且不点击或调用容器终端。 |
| [@hyzyn/dsh-kit-settings](#plugin-1335046216-packages-kit-settings) | 在 DSH 设置中提供插件配置宿主页，集中显示其他 kit 插件注册的配置卡片。 | 已有kit卡片的用户可以先只做查找任务，对照原插件页是否更容易找到正确表单。 |
| [@hyzyn/dsh-loglens](#plugin-1335046216-packages-loglens) | 在 DSH 中查询 Elasticsearch 与 OpenSearch 日志，提供行、计数、分页边界及模型查询工具。 | 先用可信ES/OS短窗口和已知文档对照原平台，核对方言、索引、时区、计数与截断。 |
| [@hyzyn/dsh-mcp](#plugin-1335046216-packages-mcp) | 在 DSH 中维护 MCP 服务配置、测试连接并查看工具状态，可按会话选择托管工具的可见范围。 | 先备份共享补丁，仅在非关键profile用已知可信server核对保存、宿主连接和真实Agent工具表三种状态。 |
| [@hyzyn/dsh-profile](#plugin-1335046216-packages-profile) | 在 DSH Web 中查看、创建、复制、重命名和删除 profile，并生成带端口的启动命令。 | 先完整备份profiles根，暂缓在有价值目录上使用复制和改名管理。 |
| [@sueleven/dsh-auto-update](#plugin-1428034710-root) | 启动时检查已下载并启用的npm插件，展示新版并在确认后调用DSH官方通道更新。 | 先观察作更新候选，核Windows环境与路由、备份后才隔离验批量；不在生产profile依旧提示直接全更。 |
| [Agent Guard for DSH](#plugin-1342869266-root) | 为受覆盖的 DSH 工具加入破坏性操作防护、审批与恢复入口。 | [Q03](../../plugins/mokuyoaxis--agent-guard/INSIGHT.md#research-q03) 比较已授权有限样本恢复与人工流程 |
| [AI Infrastructure Agent Skills](#plugin-1129378320-root) | 面向 AI 基础设施工程师的 Skill 集合，涵盖 GPU 开发、显存估算、训练指导和技术图表。 | [Q03](../../plugins/yzlnew--infra-skills/INSIGHT.md#research-q03) 先观察，按一项已知结果任务筛选并固定独立环境。 |
| [Almost Full Access](#plugin-1336031182-root) | 在DSH完全访问预设上，为部分命名shell工具加入确定性/子代理审查、人工审批面板和命令记忆。 | 日常安全权限用途不推荐；只保留无敏感权限的隔离研究边界。 |
| [ANOLISA](#plugin-1195873793-root) | 为 Agent 环境提供上下文优化、技能、工作区恢复、安全和观测组件的系统软件栈。 | [Q04](../../plugins/agentic-os-org--anolisa/INSIGHT.md#research-q04) 仅对已能维护运行环境和保留原文的开发者，建议以任务副本小范围试用所查压缩链路；内容丢失、取回失败或净成本不降就停用。 |
| [Ark Managed Agents](#plugin-1269979871-dsh-plugins-ark-managed-agents) | 通过 DSH 的 stdio MCP 入口接入火山方舟托管 Agent。 | 先跟踪确切发行构建及一次端到端验收。 |
| [Ark Plan API](#plugin-1269979871-dsh-plugins-ark-plan-api) | 为 DSH 的原生模型适配器声明火山方舟 Plan 和后付费路由。 | [Q03](../../plugins/volcengine--ark-cli--dsh-plugins-ark-plan-api/INSIGHT.md#research-q03) 先做无钥匙组合核对，再按需验收。 |
| [Awesome DSH Plugins](#plugin-1333144072-root) | 提供 DSH 插件分类目录与可订阅到官方发现页的安装目标索引。 | [Q04](../../plugins/bruc3van--awesome-dsh-plugin/INSIGHT.md#research-q04) 独立profile只试单个任务候选，上游核权限/版本，不批装；不清回原仓库。 |
| [Awesome DSH Plugins](#plugin-1333490005-root) | 按人工分类清单生成双语索引和可搜索静态插件目录 | [Q04](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q04) [Q04](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q04) 仅发现与跳转，安装目标另固定版本隔离验收。 |
| [Axern](#plugin-1314587317-root) | 面向 Agent 评估、训练与数据合成的隔离沙箱执行平台 | 限定一次性非敏感评估任务，保存Run/Allocation ID、显式有限argv和输出，测试匿名/跨分配拒绝及取消/失联/重启后释放。 |
| [billion-context-dsh](#plugin-1333322877-root) | 为 DSH 提供模型驱动的上下文压缩、恢复与压缩提示。 | [Q03](../../plugins/tyan66666--billion-context-dsh/INSIGHT.md#research-q03) 新部署保留宿主原生路径，既有安装先检查历史。 |
| [Blue 终端组合](#plugin-1338641236-packages-bundle-blue) | 在 DSH 上提供可交互的终端会话、状态面板、覆盖层和插件扩展接口。 | 把归档固定提交用作 Cordis 组合和会话控制接线参照，实际宿主与程序包需另行验收。 |
| [Browser4](#plugin-124882400-root) | 通过 Rust CLI 和浏览器后端提供网页交互与批量提取。 | [Q04](../../plugins/platonai--browser4/INSIGHT.md#research-q04) 从隔离只读站点开始，写操作状态不明时人工核查。 |
| [chicheng-gate](#plugin-1334862230-root) | 以密码门禁、反向代理和 frpc 隧道把 DSH 暴露到远端。 | 当前不建议采用；不要在持有代码、凭据或生产访问权的 DSH 上暴露，优先使用 VPN/SSH 并等待独立安全审计。 |
| [ClawMetry](#plugin-1156882085-root) | 读取多种Agent运行时会话日志，统一展示轨迹、工具调用、token和可用成本数据。 | DSH先观察：核合法reader和无敏感样本、逐事件覆盖及网络/控制/退出。 |
| [Codex Connect](#plugin-1333646693-root) | 为 DSH 增加 ChatGPT OAuth 授权的 Codex 模型路由及可选辅助能力。 | [Q03](../../plugins/franksong2702--dsh-codex-connect/INSIGHT.md#research-q03) 先做无钥匙诊断再决定是否授权。 |
| [Command Code Provider](#plugin-1334118559-root) | 在 DSH 中提供已授权的 Command Code 模型入口，显示模型目录并处理流式异常。 | [Q03](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md#research-q03) 与 [Q04](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md#research-q04) 支持在授权范围内小样核查。 |
| [Cordis Rust](#plugin-1335001737-root) | 为长期运行的 Rust 应用提供插件生命周期、服务依赖、类型化事件及资源清理框架。 | 先在隔离Rust应用里选一个确需动态依赖的组件，显式保存FiberHandle并安排关闭；检查缺依赖Pending、服务realm、apply失败和清理诊断。 |
| [Cue Omni Reader Guard](#plugin-1244140731-dsh-cue-omni-reader-guard) | 在 DeepSeek Harness 调用 Omni Reader 解析前检查 URL、文件根与审批策略。 | [Q03](../../plugins/sensedeal--cue-skills--dsh-cue-omni-reader-guard/INSIGHT.md#research-q03) 用隔离测试验证应用层门槛。 |
| [DeepSeek Harness](#plugin-1333065091-root) | 基于 Cordis 插件架构的开源 Agent 宿主，可组合模型、工具、执行策略、会话与交互界面。 | 开发者在独立脱敏profile只接一个已审只读工具，核答案/审批拒绝/flush重启；任何未预期副作用或状态不一致就停并回已知配置，见 [Q06](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md#research-q06)。 |
| [DeepSeek Harness Auth](#plugin-1334726163-root) | 为 DeepSeek Harness Web 提供本地账号登录、会话管理和认证代理。 | [Q04](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md#research-q04) 先验收隔离环境的允许、拒绝和回收，不确认边界就保留自有代理。 |
| [DeepSeek Harness Channel BCN](#plugin-1290565606-apps-bcs-crates-plugins-deepseek-harness-channel-bcn) | 将 DeepSeek Harness Agent 接入 Avernet Bot Collaboration Network。 | [Q04](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md#research-q04) 先在受控服务和兼容宿主用低敏消息试通，并对照终态；异常时双方核查后再处理。 |
| [DeepSeek Harness Desktop](#plugin-1341972254-root) | 以 Tauri 管理独立 DSH 实例、桌面入口及多实例协作。 | [Q03](../../plugins/baihejiangnan--deepseek-harness-desktop/INSIGHT.md#research-q03) 空home验证后再考虑第二套实例。 |
| [DeepSeek Harness for fnOS](#plugin-1333252932-root) | 将 DSH 打包为 fnOS 常驻应用，并提供网关与管理面板。 | [Q02](../../plugins/techysy--deepseek-harness-fnos/INSIGHT.md#research-q02) 先核实身份及直连端口，再考虑隔离NAS试用。 |
| [DeepSeek Harness Studio](#plugin-1334747723-root) | 将 Harness 打包为桌面工作区，提供插件需求检索、确定版本安装和事务恢复界面。 | 首次要安装完整Studio、配置模型和选择profile，迁移既有插件时需记录原版本与数据；候选自然语言搜索另产生模型与npm网络成本。 |
| [DeepSeek Harness 桌面版](#plugin-1333310793-root) | 将 Harness Web 与 Node 打包进独立 Electron 桌面应用。 | [Q03](../../plugins/wess09--deepseekharnessdesktop/INSIGHT.md#research-q03) 先核对制品。 |
| [deepseek-harness-docker](#plugin-1333277183-root) | 将官方 DSH 发行物封装为带 Web UI 和 Chromium 桌面的容器运行环境。 | [Q03](../../plugins/runzhliu--deepseek-harness-docker/INSIGHT.md#research-q03) 用空卷在回环验收实际会话、浏览器和恢复，再扩大访问。 |
| [distill-kura](#plugin-1342235893-root) | 为 Agent 提供按证据蒸馏的长期记忆、语义召回及按模式分库，含 HTTP、MCP 与 DSH 适配。 | 试用限定为有本地推理/日志运维能力的维护者在独立脱敏副本禁cues，先核召回路径、再人工审一轮草稿。 |
| [DSH Agent Plugins Market](#plugin-1338615988-root) | 在 DSH 中管理复合插件目录及其会话和宿主运行界面。 | 管理已审核扩展的 DSH 维护者可观察该市场对单项 Skill 的接入。 |
| [DSH Antigravity](#plugin-1338409555-root) | 为 DSH Web 接入 Google Antigravity 模型适配器，提供 OAuth 登录、模型选择和配额显示。 | 先确认服务与账号授权及凭据隔离，再研究目标宿主下的请求结果。 |
| [DSH Approve for Me](#plugin-1334373890-root) | 为 DSH 沙箱扩权请求提供规则检查和可选模型复核，无法判断时沿用宿主人工审批。 | 先保留原生人工方式，只通过既有脱敏记录确认实际需求和责任边界。 |
| [DSH Armory](#plugin-1413052822-root) | 管理 DSH 项目与共享 MCP、技能和工具使用状态。 | [Q03](../../plugins/2026heshao--dsh-armory/INSIGHT.md#research-q03) 单项目、单受控服务观察。 |
| [DSH Auth Cookie Guard](#plugin-1439298434-root) | 在本机 DSH 监听器上放宽请求头预算并清理历史启动 Cookie，帮助桌面欢迎页保留当前登录。 | 先核实已安装宿主是否有启动状态修复。 |
| [DSH Auth Gate](#plugin-1334007069-root) | 为受管 DSH Web 部署挂载认证守卫和会话状态。 | 管理 DSH Web 的部署人员可在隔离服务观察。 |
| [DSH Auto Approve](#plugin-1334058681-root) | 在宿主审批链内分类部分操作，满足条件时可能代用户一次批准。 | [Q03](../../plugins/jiao-xxx--dsh-auto-approve/INSIGHT.md#research-q03) 核对历史操作结果并确认普通宿主人审仍有效 |
| [DSH Backup](#plugin-1333963585-root) | 备份、校验和恢复 DeepSeek Harness 会话、设置与技能，并提供预览和独立救援入口。 | [Q04](../../plugins/xiaoyuyu6420--dsh-backup/INSIGHT.md#research-q04) 先用测试目录和固定归档验证，不开启同步。 |
| [DSH Balance](#plugin-1334193467-root) | 在 DeepSeek Harness 查询多供应方账户余额和模型，并按会话汇总本地用量及参考费用。 | 先在本机用一个可核对会话比较本地用量明细与供应商后台。 |
| [DSH Bridge](#plugin-1337930857-root) | 通过局域网、隧道或聊天机器人，在手机上接入并继续本机 DeepSeek Harness 任务。 | 先观察非敏感测试宿主的一条受保护入口。 |
| [DSH Capability Menu](#plugin-1339185691-root) | 按常驻、按需和禁用管理工具与技能 | [Q04](../../plugins/pkufudawei--dsh-capability-menu/INSIGHT.md#research-q04) 隔离 profile 对照三层策略及权限。 |
| [DSH ChatGPT Subscription](#plugin-1334025844-root) | 在 DSH 中统一管理多种模型订阅和 API 线路，并提供账号池、进展更新、上下文管理和会话预设。 | 建议已有授权的用户从隔离会话核查单线路和单账户，先验证身份、模型和失败反馈。 |
| [DSH Codex Auth](#plugin-1374007757-plugins-dsh-codex-auth-plugin) | 在 DSH 设置管理已授权的 Codex 登录，并同步宿主模型所需授权状态。 | [Q03](../../plugins/fnosp--fnos-dsh--plugins-dsh-codex-auth-plugin/INSIGHT.md#research-q03) 仅观察正常授权流程。 |
| [DSH Codex Desktop](#plugin-1333748978-root) | 以 Electron 启动本地 DSH，在独立桌面窗口接入工作台和预置插件。 | [Q03](../../plugins/michengai--dsh-codex-desktop/INSIGHT.md#research-q03) 隔离测试首次启动和迁移。 |
| [DSH Codex 订阅适配器](#plugin-1333528857-root) | 将现有 ChatGPT/Codex 订阅接入 DSH 模型路由，集成配额管理、网页读取和可选移动接手。 | [Q04](../../plugins/wsl043--dsh-codex-subscription/INSIGHT.md#research-q04) 安静环境从模型路由与配额显示观察，逐项核对自己账户和当前宿主。 |
| [DSH Compaction Weave](#plugin-1453189612-root) | 为 DeepSeek Harness 长会话提供分层上下文压缩、约束保留、历史回查及失败恢复。 | [Q05](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md#research-q05) 保留会话副本，逐个核对早期要求、回查与恢复状态，失配便回到原生引擎。 |
| [DSH Connect Qoder](#plugin-1413949479-root) | 在 DSH 按区域接入已授权 Qoder 账号和模型目录，并管理其本地状态。 | [Q03](../../plugins/dingminhua--dsh-connect-qoder/INSIGHT.md#research-q03) 先观察已有授权主路径。 |
| [DSH Connect WorkBuddy](#plugin-1349641014-root) | 提供 WorkBuddy 模型适配和账户积分显示。 | 只观察已有授权记录，缺凭据或账单时停止判断。 |
| [DSH Cost Meter](#plugin-1333235870-root) | Host 观察调用和会话用量并记录本地估算，Web 在会话与费用页呈现明细与额度。 | 重复对账的 DSH 开发者可先核合成用量。 |
| [DSH Crew](#plugin-1336068061-root) | 把DSH Agent作为Claude Code、Codex等编排器可分派的子任务worker并展示进度。 | [Q03](../../plugins/zseven-w--dsh-crew/INSIGHT.md#research-q03)正式写任务observe；仅丢弃目录单进程只读评估，固定强制hub、禁CLI与升级，任何未知状态先人工核查。 |
| [DSH DeepSeek Web 模型适配](#plugin-1364181676-root) | 将网页模型适配入口挂到 DSH。 | 具备官方认可访问条件的维护者可先在离线替身观察。 |
| [DSH Desktop](#plugin-1331608070-root) | 独立 Electron 客户端，发现或启动 DSH 并呈现 Web UI。 | [Q03](../../plugins/bruc3van--dsh-desktop/INSIGHT.md#research-q03) 选择固定平台制品，在独立数据环境用合成配置试启动和连接。 |
| [DSH Desktop](#plugin-1334496914-root) | 通过桌面控制器与 sidecar 启停内置 DeepSeek Harness，并管理插件和预设。 | [Q03](../../plugins/web-casa--deepseek-harness-desktop/INSIGHT.md#research-q03) 先验证固定制品。 |
| [DSH Desktop Hub](#plugin-1335654115-root) | 用桌面窗口运行 DSH Web UI，集中管理插件、MCP 和 Skills，提供转换预览、操作进度与配置备份。 | 先在隔离HOME试预览和小型扩展，分别检查配置文件、进程终态与功能；异常就停止新操作回原生工具和备份。 |
| [DSH Download Server](#plugin-1449986921-root) | 为 DSH 提供全局持久下载队列，支持分段下载、任务状态查询、暂停和恢复。 | 只在临时授权目录用已知摘要的可信文件试用，不从任务进度猜测成品正确。 |
| [DSH Ecosystem Spec](#plugin-1336850842-root) | 汇集 DSH 社区协议、实现与准入 Profile，并提供索引结构校验。 | [Q03](../../plugins/t-auto--dsh-ecosystem-spec/INSIGHT.md#research-q03) 小样本声明对照后评估维护负担。 |
| [DSH Enhance](#plugin-1438350341-root) | 提供 DSH 的本地角色文字、附加提示和审批设置，并显示宿主接线与配置状态。 | 仅需改文风时在原生项目提示完成。 |
| [DSH Full Remote](#plugin-1334709708-root) | 以设备认证代理开放同一DSH宿主完整Web特权访问，并提供跨会话远程待答控制台。 | [Q05](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q05)可信个人设备/隔离Host受限试用；生产全权限长期暴露先观察，核撤销和不明提交后才扩大。 |
| [DSH Harbor](#plugin-1343028017-root) | 在 DeepSeek Harness 查看插件能力声明、源码线索、运行时注册信息与冲突，并可执行升级前兼容预检。 | [Q03](../../plugins/zseven-w--dsh-harbor/INSIGHT.md#research-q03) 先用本地报告核一项声明。 |
| [DSH HoneyBee / DSHB](#plugin-1355618827-packages-dshb) | 在 DSH 中管理 SSH/Docker 节点并路由文件、命令与终端，提供工作区指令和多实例会话同步。 | [Q03](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md#research-q03) 保持观察。 |
| [DSH Interconnect](#plugin-1333084899-root) | 通过持久 WebSocket 连接 DeepSeek Harness 实例，提供配对、会话发现和消息交接。 | [Q04](../../plugins/chinesezjc--dsh-interconnect/INSIGHT.md#research-q04) 用隔离双实例合成消息试用，超时先核对目标，不盲目重发。 |
| [DSH Kiro](#plugin-1345093340-root) | 把 Kiro 模型供应线路接入 DeepSeek Harness，统一管理账号、模型选项和用量显示。 | [Q04](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md#research-q04) 先核许可和目录来源，再比较用量；任何账号或资费不清都回原客户端。 |
| [DSH LLM Fallbacks](#plugin-1326942966-root) | 为 DeepSeek Harness 增加命名模型备用链，按失败码、时段与冷却策略选择备用模型。 | 只在可重放的非敏感只读任务试一条已批准的链。 |
| [DSH MCP Manager](#plugin-1333306299-root) | 在 DeepSeek Harness 中管理 OAuth 或 stdio MCP 服务、工作区工具范围及按需工具。 | 关注已知两个工作区在 native 显示的工具集能否正确分开，使用无凭据且只读的受控服务。 |
| [DSH MCP Manager](#plugin-1338080210-root) | 在当前 DSH profile 查看 MCP 服务状态，管理归属当前层的条目。 | 需要排查现有 MCP 条目的维护者可先看合并列表。 |
| [DSH MemOS Bridge](#plugin-1340387345-root) | 通过 DSH 的 MCP 客户端连已有 MemOS 服务，并提供启动前检查。 | [Q03](../../plugins/swd146296--dsh-memos-bridge/INSIGHT.md#research-q03) 在测试实例分开核对连接退出与数据库中的测试条目 |
| [DSH Net Proxy](#plugin-1334044795-root) | 在 DSH 内管理受管代理并观察部分宿主、桌面网络状态与流量。 | [Q03](../../plugins/mafeis--dsh-net-proxy/INSIGHT.md#research-q03) 在测试配置用自有站点核对停用后宿主网络状态 |
| [DSH Observe](#plugin-1336147683-root) | 将 DSH 会话的回合、工具、模型调用和用量导出到 OpenTelemetry 或 Langfuse，并提供脱敏和离线缓冲。 | [Q04](../../plugins/perrylink--dsh-observe/INSIGHT.md#research-q04) 只在有授权和受控接收端的测试先看 PII 空样本。 |
| [DSH Plugin Hub](#plugin-1340244547-root) | 在 DeepSeek Harness 设置中浏览社区插件并管理本地安装、更新、卸载及任务日志。 | 用可丢弃 Profile 和已获批准的一个固定版本做试用，留存依赖与授权基线。 |
| [DSH Plugin Manager](#plugin-1331636953-packages-dsh-plugin-manager) | 在 DSH 插件页检查安装版本和注册表版本，并提示宿主兼容条件。 | 只在副本盘点，若清单缺失改为逐包复核。 |
| [DSH Plugin Radar](#plugin-1323404274-root) | 收集 DSH 插件候选，归并兼容性记录并发布可浏览目录与机器可读数据。 | [Q04](../../plugins/adamplatin123--dsh-plugin-radar/INSIGHT.md#research-q04) 先按固定提交读取少量候选，再回原仓核对版本和权限；数据日期或逐条证据不明时停止自动安装并人工查找。 |
| [DSH Plugin Shop](#plugin-1345710688-packages-dsh-plugin-shop) | 在 DeepSeek Harness 中浏览插件目录、安装候选并管理已安装插件。 | [Q04](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md#research-q04) 先浏览并核对身份，只有来源、版本与可退出条件均可查时才在隔离 profile 验证安装。 |
| [DSH Plugins Marketplace](#plugin-1333295863-root) | 在 DSH 设置页浏览第三方插件与 Skill 索引，识别安装形态并组织材料、确认、安装和版本状态。 | [Q03](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md#research-q03)正式管理observe，先修并在丢弃profile验multi-skill只删所属项。 |
| [DSH Plugins Store](#plugin-1333579278-root) | 自动收录、分类并以固定源码验证状态组织插件市场 | [Q04](../../plugins/zasenjc--dsh-plugins-store/INSIGHT.md#research-q04) 先读固定记录，安装第三方仍隔离验收。 |
| [DSH Providers Hub](#plugin-1419341910-root) | 集中呈现授权模型目录和账号状态，并提供本地兼容入口。 | 维护已授权模型目录的 DSH 团队，可从单一离线模拟供应商观察。 |
| [DSH Purge Lite](#plugin-1446391705-root) | 涉及系统提示和宿主文件变更，提供状态显示及分阶段恢复报告。 | 仅对已有环境核对可信基线。 |
| [DSH Qoder Connect](#plugin-1376861123-root) | 通过个人访问令牌，将 Qoder 国内版与国际版模型及账号状态接入 DSH。 | 当前先观察。 |
| [DSH Remote Plugin](#plugin-1334902330-packages-plugin) | 在DSH添加手机连接入口并管理独立远程网关 | [Q04](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q04) [Q04](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q04) 暂观察，仅隔离loopback且禁自启核直连路由；不开放使用。 |
| [DSH Remote Web UI](#plugin-1331636953-packages-dsh-remote-web-ui) | 为 DSH Web 界面提供扫码配对、设备会话管理及跨设备访问入口。 | [Q06](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q06) 与 [Q07](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q07) 仅支持旧部署迁移观察。 |
| [DSH RotaKit](#plugin-1387227102-root) | 把本机 WorkBuddy/CodeBuddy 账号组成模型池，提供 Chat、Responses、Messages 本地代理与积分状态。 | 建议观察，本人账号与明确上游条件下隔离验证实际客户端闭环和积分成本；不以返回码或余额面板单独判断可用。 |
| [DSH Save Token](#plugin-1347955066-root) | 在 DSH 中压缩与去重工具文本，保存原文定位，提供展开工具和 token 用量仪表。 | 当前建议观察。 |
| [DSH Server Deployment](#plugin-1333954044-root) | 为 DeepSeek Harness Web 提供多用户登录门户、独立实例和系统账号，以及工作区文件管理。 | [Q04](../../plugins/ankocd--dsh-server-deployment/INSIGHT.md#research-q04) 先在隔离 VM 检查实际跨租户访问，任何偏差都停止生产部署。 |
| [DSH Session Cost](#plugin-1335631829-root) | 在 DSH Web 输入框旁显示当前会话的 DeepSeek 用量估价，并列出今日本地累计和账号余额。 | 先用供应商账单与一段已有会话核对。 |
| [DSH Skill Pack Security](#plugin-1333469830-root) | 在 DSH 提供安全审查技能与安装前风险报告，留待操作者核对来源和授权。 | [Q03](../../plugins/perrylink--dsh-skill-pack-security/INSIGHT.md#research-q03) 限辅助防御性审查。 |
| [DSH Skills MCP Manager](#plugin-1334231497-root) | 在 DSH Web 设置中管理技能与已授权 MCP 服务，并反映存储和连接状态。 | [Q03](../../plugins/zebbkira--dsh-skills-mcp-manager/INSIGHT.md#research-q03) 可丢弃环境对照。 |
| [DSH SSH](#plugin-1331636953-packages-dsh-ssh) | 在 DSH Web 管理已授权的远程主机与项目状态。 | 暂观察，只核查已有脱敏记录，无法确认时沿用组织台账。 |
| [DSH SSH Ops](#plugin-1335161359-root) | 主对话与人工终端共用远端连接，集成SSH/SFTP/数据库和危险操作审批。 | [Q05](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q05)观察；先测试服务器低权诊断及可逆小变更，显式目标，失败核远端，不批量生产放行。 |
| [DSH Standard](#plugin-1336081431-root) | 提供可独立实现的协议声明、协商器与 DeepSeek Harness 映射。 | [Q04](../../plugins/t-auto--dsh-std/INSIGHT.md#research-q04) 先用于单领域 CI，并另验运行映射。 |
| [DSH UI Usage Billing](#plugin-1335651249-root) | 聚合 DSH 会话用量和估算费用，并可按低谷时段提交用户显式入队的任务。 | 需要定期按日和模型核对 DSH 用量的个人用户，可以在隔离 profile 只查看一组合成会话的估算。 |
| [DSH Web All](#plugin-1331636953-packages-dsh-web-all) | 聚合装配 DSH 网页插件，提供响应式布局及旧配置兼容层。 | 先对照实际成员创建并读回测试卡，再检查退出后的页面。 |
| [DSH Web UI All](#plugin-1334309081-packages-dsh-web-ui-all) | 组合设置、看板、统计和皮肤等网页组件，提供旧布局兼容处理。 | 先核对挂载清单再测试页面重绘。 |
| [DSH Web UI 设置（DamonKoy 分叉）](#plugin-1335248751-packages-dsh-web-ui-settings) | 在 DSH Web 设置页集中展示 Web UI 系列插件的开关与配置表单，并列出社区插件链接。 | [Q04](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md#research-q04) 建议先观察，后续在临时 Web profile 验证一个非敏感开关和实际名单。 |
| [DSH Web 根聚合载具](#plugin-1331636953-root) | 通过 Git 根清单为 DeepSeek Harness 装配 Web 界面组件和兼容层。 | [Q05](../../plugins/zhu1090093659--dsh-web/INSIGHT.md#research-q05) 从两条用户动作验收，原 profile 保留作退路。 |
| [DSH Web 登录网关](#plugin-1334521013-root) | 组件为 DSH Web 增加登录和部署端的认证入口。 | 若保护路径或代理边界无法复核，就回已验证的原宿主入口。 |
| [DSH WebUI Market](#plugin-1333447648-root) | 在 Web 内浏览插件并向 profile 安装或卸载 | [Q04](../../plugins/sanqi-normal--dsh-webui-market-plugin/INSIGHT.md#research-q04) 临时 profile 检查试装、真实写与恢复。 |
| [DSH XD Pool](#plugin-1356951582-root) | 在 DSH 中汇总已配置的模型与账户状态，提供额度视图、路线管理、本地或 Magpie 后端。 | 先观察一个已获授权的模型账号，核对单位、目录就绪及原服务账单。 |
| [DSH 插件工具管理](#plugin-1366979533-root) | 观察并管理当前会话的工具表，区分手动条目、宿主限制及派发守卫。 | 先只观察无敏感测试 profile，状态异常回宿主原有配置和日志，见 [Q05](../../plugins/ouli-1242--dsh-plugin-tool-management/INSIGHT.md#research-q05)。 |
| [DSH 插件市场](#plugin-1333807290-root) | 在 DeepSeek Harness 内浏览并检索社区插件、安装和更新包，管理 profile 配置备份与更新提醒。 | 在独立的 Web profile 选一个已能手工安装的非关键插件。 |
| [DSH 插件订阅服务](#plugin-1333964468-root) | 在 DSH 管理多家订阅服务的登录、账户模型及部分用量，并提供选模与账户范围设置。 | 先观察单条账号线路的接收者、模型与原账单。 |
| [DSH 用量与消耗](#plugin-1334268109-root) | 在 DSH 内记录逐调用 token 与缓存用量、估算费用、查询余额并导出历史。 | 在隔离本机先核一次已知模型请求，出现价格缺项或读档异常时停止把面板作为支出依据。 |
| [DSH 计费统计](#plugin-1445321770-root) | 汇总 DSH 模型调用、token 与估算费用，支持价格录入、官方账单手工对齐和 HTML/PDF/CSV 导出。 | [Q04](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md#research-q04) 建议在独立 profile 选定单一平台和短日期核验。 |
| [dsh-agy](#plugin-1334109809-root) | 为 DSH 接入 Google Antigravity 模型服务，提供 OAuth、账号池、额度与用量管理及独立 CLI。 | 当前先观察。 |
| [dsh-anatomy-panel](#plugin-1366089972-workspace-plugins-dsh-anatomy-panel) | 从 Agent-Body 运行时文件实时展示器官体征、心跳和脉冲的宿主网页。 | 限隔离本机开发 Host 观察，不能作为独立健康判据；共享可达环境应先核认证、渲染和来源状态。 |
| [dsh-api-dashboard](#plugin-1346196699-root) | 在DSH界面汇聚多平台余额/额度、会话及子代理用量估算，支持刷新告警、自定义端点与手动确认更新。 | 可信单用户本地试用，限定Key接收方和刷新，未知模型先缺价核查，估算与官方账单分开，更新优先宿主管理器。 |
| [dsh-approval-gate](#plugin-1333918421-root) | 按会话预设、规则和 Flash 判断处理 DSH 审批，附审查和快照界面。 | [Q03](../../plugins/moon09300731--dsh-approval-gate/INSIGHT.md#research-q03) 只做隔离对照，确认严格解析前维持人工。 |
| [dsh-AuthInOne](#plugin-1333722443-root) | 在 DSH 原生模型与用量设置增加账号接入、模型切换和费用分析。 | [Q03](../../plugins/stormycry-cryp--dsh-authinone/INSIGHT.md#research-q03) 先现有 API Provider，再单账号授权验收。 |
| [dsh-auto-mode](#plugin-1333939283-root) | 在 DSH 的 workspace-write 中为部分工具提供确定性与语义审批策略。 | [Q03](../../plugins/nanmicoder--dsh-auto-mode/INSIGHT.md#research-q03) 新配置使用适合任务的宿主手工模式，旧会话先备份后退出。 |
| [dsh-balance-plugin（yxxbc）](#plugin-1334675743-root) | 在 DSH 中查询 DeepSeek 多账户余额、显示低余额提醒和本机会话用量，并提供插件管理入口。 | 先观察并核清凭据文件和HTTP管理权限，保持官方页面及原生管理为退路；不要用本地统计作为账单。 |
| [dsh-cap-profile](#plugin-1349267122-root) | 扫描 DSH 本地会话历史，按模型展示工具调用、错误签名和时间范围对比。 | 先确认面板显示真实数据，再选数份脱敏会话核对调用、模型和错误归属；用它缩小排查范围。 |
| [dsh-clean-desktop-shell-pro](#plugin-1389469406-root) | 将 DSH web profile 包装为 Electron 桌面壳，并增加后端自动启动、托盘退出选择与运行时准备。 | 隔离桌面 profile 分别验本地/远程、离线下载、托盘退出与升级后再替换原版。 |
| [dsh-codex](#plugin-1333367960-root) | 通过插件自身 OAuth 凭据把 Codex 模型、搜索和图像能力接入 DSH。 | [Q03](../../plugins/yan-zero--dsh-codex/INSIGHT.md#research-q03) 单模型核心流程完成后再加可选能力。 |
| [dsh-compaction-route](#plugin-1391040578-root) | 在 DSH 为会话压缩选择主摘要模型及失败后的备用模型。 | [Q03](../../plugins/643048695--dsh-compaction-route/INSIGHT.md#research-q03) 用允许发送的虚拟历史验证。 |
| [dsh-daruma](#plugin-1348357631-packages-dsh-daruma) | 在 DSH 请求路径内按故障与预算切换模型通道。 | [Q03](../../plugins/sischoi--daruma--packages-dsh-daruma/INSIGHT.md#research-q03) 先用可计数的模拟模型。 |
| [dsh-device-bridge](#plugin-1384810806-root) | 在 DSH 中列出配置设备、探测 Companion 状态并请求命名动作。 | [Q03](../../plugins/173787247--dsh-device-bridge/INSIGHT.md#research-q03) 先用隔离 mock 对照请求与设备日志，再评估真实服务。 |
| [dsh-find-plugin](#plugin-1333689922-root) | 在 DSH 对话中搜索插件仓库，补充目录描述和安装命令，并在在线搜索失败时回退目录关键词匹配。 | [Q03](../../plugins/awesome-dsh-plugin--dsh-find-plugin/INSIGHT.md#research-q03) 把工具当候选入口，读来源note并回仓库核固定提交、兼容与权限。 |
| [dsh-get-it-for-free](#plugin-1431937652-root) | 将账号渠道接入模型选择器并提供模型池同步。 | 暂保留渠道原始清单，看到陈旧或错误标记便停止据此选型。 |
| [dsh-gitbash-preset](#plugin-1334692596-root) | 复制旧式用户预设文件并提供 Git Bash 执行器，已记录版本发现障碍。 | [Q03](../../plugins/liceses--dsh-gitbash-preset/INSIGHT.md#research-q03) 先验收预设发现和权限，适配前维持官方入口。 |
| [dsh-gov](#plugin-1336647931-root) | 为DSH提供规则式工具allow/deny/ask、JSONL审计查询与按Agent累计token的预算警告。 | 观察，只作可信单用户辅助诊断继续探讨，强权限/预算/审计在宿主受权面另保证。 |
| [dsh-green-meter](#plugin-1333913099-root) | Electron DSH 桌面整合 GPU 采样、能碳估算账本和费用控制台。 | [Q03](../../plugins/dclichang2022--dsh-green-meter/INSIGHT.md#research-q03) 校准前仅观察趋势。 |
| [dsh-launcher](#plugin-1333146829-root) | Windows轻量启动器，双击启动DSH并管理服务生命周期与诊断。 | [Q03](../../plugins/ruler4396--dsh-launcher/INSIGHT.md#research-q03)新增部署observe；既有用户先离线清点、备份与人工审诊断，副本评估退出，不为假设安装停更版本。 |
| [dsh-llm-balance](#plugin-1366370702-root) | 在DSH常驻卡片显示DeepSeek/Moonshot余额与Kimi/OpenCode订阅窗口，按源缓存并保留失败旧值。 | 先观察；可信个人单账号route对照，限定sources并明确OAuth写回，默认先禁token持久化。 |
| [dsh-llm-workbuddy](#plugin-1333868738-root) | 为 DSH 提供 WorkBuddy API Key、账号登录和会话独立凭据选择。 | [Q03](../../plugins/axiaohungry--dsh-llm-workbuddy/INSIGHT.md#research-q03) 单号验收后测试双号并发。 |
| [dsh-login](#plugin-1336864972-root) | 为 DeepSeek Harness Web 提供多用户登录、账户管理与按角色控制的界面和会话访问。 | [Q03](../../plugins/islibaodong--dsh-login/INSIGHT.md#research-q03) 仅用私有隔离配置观察并核对常规角色动作。 |
| [dsh-mask](#plugin-1336541518-root) | 按匹配规则在 DSH 消息和工具回传文本中替换敏感字段，并允许将会话占位符还原到本地文件。 | 先用合成值核对模型、日志和文件；保留受控原始资料，不以映射恢复代替备份。 |
| [dsh-mcp-manager](#plugin-1336044501-packages-dsh-mcp-manager) | 在 DSH Web 中管理 MCP 服务目录、配置和生命周期。 | 先在回环的独立 profile 配置一个无需凭据的可信本地示例，核对作用域、连接与一次工具响应。 |
| [dsh-mcp-studio](#plugin-1389238192-root) | 在 DeepSeek Harness 管理 MCP 服务器和 Skills，并导入其他本地 Agent 的 MCP 配置。 | [Q03](../../plugins/functy23--dsh-mcp-studio/INSIGHT.md#research-q03) 只用隔离合成配置观察。 |
| [dsh-mcp-tunnel](#plugin-1344713826-root) | 将本地 HTTP MCP 端点经 Docker/Cloudflare Quick Tunnel 暴露，并生成待确认的 DSH MCP Client 配置。 | 仅可在无敏感数据的隔离测试环境验证。 |
| [dsh-model-auto-enricher](#plugin-1425159954-root) | 按名称规则批量补齐DSH模型配置，提供预览、自动写入、备份和停用入口。 | 不推荐默认自动；只读/复制profile研究不等真实渠道可靠采用。 |
| [dsh-model-channel-manager](#plugin-1358316691-root) | 管理 DSH 模型渠道和轮询组，提供故障转移、模型测试、测速及健康统计界面。 | 在固定RC和受控额度下先用等价候选试用，验收首内容前切换、内容后失败只终止一次、用户取消及重启不重放测试。 |
| [dsh-model-info-fill](#plugin-1358816037-root) | 从models.dev按模型名补自定义供应商缺失容量、图片和思考声明，展示冲突、未匹配与旧猜档待确认。 | 先观察；个人有备份profile关自动补，目录同步完成后逐项手动审阅再补，实际供应商优先。 |
| [dsh-model-manager](#plugin-1349266980-root) | 在 DSH 管理本地推理服务、参数 Profile、GPU 检测和性能测试。 | 先在隔离端口登记已有服务、保存参数并核对测速口径。 |
| [dsh-network-settings](#plugin-1337292910-root) | 在 DSH 设置中提供平台网络诊断、配置预览与快照恢复。 | [Q03](../../plugins/kanneiren--dsh-network-settings/INSIGHT.md#research-q03) 报告与人工命令对照后再改配置。 |
| [dsh-ollama-cloud](#plugin-1394197658-root) | 为 DSH 接入 Ollama Cloud，提供模型发现、推理档位、额度视图及搜索和抓取。 | [Q03](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q03) 先保留可恢复的宿主配置并锁定已声明版本。 |
| [dsh-opencode-zen-plugin](#plugin-1402771540-root) | 把 OpenCode Console 对话模型接入 DSH 的四协议 LLM adapter，附设置卡与模型目录刷新。 | 先隔离试用单个获授权模型，再做四协议/工具/图片/错误矩阵；保护本地诊断文件。 |
| [dsh-openviking-enhance](#plugin-1401255267-root) | 在 DSH Web 界面展示 OpenViking Studio、会话记忆提交状态和当前召回结果。 | [Q05](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md#research-q05) 建议可信个人单机以非敏感会话对照一条归档和当前搜索；身份、端点或权限不符时停止并回服务端核查。 |
| [dsh-ops](#plugin-1409893258-root) | 为 DeepSeek Harness 提供本机文件工具、可配置的工具模式和 PTC 预设，并提供作用域诊断与磁盘资源盘点。 | 只在你维护的隔离 profile 检查一份工具模式和一个临时目录。 |
| [dsh-passwords](#plugin-1333875303-root) | 为共享DSH提供账号网关、逐资源权限、粗用量配额和管理界面，需独立部署与宿主桥接。 | [Q07](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md#research-q07) 仅观察可丢弃部署；先负向矩阵与密钥恢复，失败关闭外部入口，不依赖健康检查升级生产。 |
| [dsh-permission-rules](#plugin-1333515275-root) | 把可配置的工具权限规则、审批分流和代理网络判断接入 DSH。 | [Q03](../../plugins/perrylink--dsh-permission-rules/INSIGHT.md#research-q03) 在测试 profile 先预演并记录差异。 |
| [dsh-permissions](#plugin-1335349535-root) | 为DSH工具调用提供分级参数规则、全局/工作区作用域、审批和可视化草稿编辑器。 | 先观察，在无秘密非生产profile盘工具schema和规则对抗，保留原生沙箱。 |
| [dsh-plugin-gating-hub](#plugin-1333974533-root) | DSH 插件控制台将插件配置、框架升级恢复和工具治理放进同一个宿主入口。 | 维护多插件 DSH profile 且负责框架升级的操作者，可先在可还原副本中核对待适配记录和检查点。 |
| [dsh-plugin-loopback-trust](#plugin-1394489199-root) | 在反代域名网页上将连接标为 host-owning，以恢复 DSH 设置的 Host 持久化。 | 仅受控反代部署且双层授权明确时试用；先查官方 trusted-host，验未授权浏览器被拒。 |
| [dsh-plugin-mall](#plugin-1335098475-root) | 在DSH中搜索GitHub插件、查看兼容预检，并通过后台任务安装、更新或移除profile插件。 | 能备份profile并理解guard重启的维护者可在可丢弃环境小范围试用，先只读发现再评估已审查候选；报告/脚本不清或快照提前消失就停止后续安装。 |
| [dsh-plugin-manager](#plugin-1334267268-root) | 在 DSH 设置中展示插件中文用途与备注，并提供启停、目录覆盖及配置备份导入导出。 | 建议观察，在副本先核对owner权限、全局影响和锁占用/中断恢复，确认后再定义小范围试用；关键配置保留独立备份。 |
| [dsh-plugin-marketplace](#plugin-1334156126-root) | 在 DeepSeek Harness Web 浏览 GitHub 插件候选，并管理 profile 插件安装与更新。 | [Q03](../../plugins/awesomehou--dsh-plugin-marketplace/INSIGHT.md#research-q03) 先隔离观察只读能力，按 [Q02](../../plugins/awesomehou--dsh-plugin-marketplace/INSIGHT.md#research-q02) 回避未核实写路径；需装固定版本时沿用已审查 CLI。 |
| [dsh-plugin-mobile-gateway](#plugin-1338398749-root) | 为 DSH 提供设备配对、移动会话同步和可选实验传输。 | [Q03](../../plugins/clarklevis1995--dsh-plugin-mobile-gateway/INSIGHT.md#research-q03) 先只在受控 LAN 检查。 |
| [dsh-plugin-proxy](#plugin-1374274543-root) | 为DSH提供直连、系统及HTTP/SOCKS手工代理设置，切换Undici全局路由并可导出子进程环境。 | 可信单一管理者且允许失败回原出口可试用。 |
| [DSH-Portable](#plugin-1333591877-root) | 提供便携DSH桌面运行环境、分离更新及数据维护工具。 | [Q03](../../plugins/wsl043--dsh-portable/INSIGHT.md#research-q03) 稳定线同平台副本演练后再搬日常数据。 |
| [dsh-proxy](#plugin-1334882617-root) | 为 DSH Web 提供带认证的局域网反向代理入口。 | 限可信隔离网或先在回环做演练，固定入口、设置两项测试凭据，保留上游令牌，用第二设备检查无效凭据拒绝、WebSocket 和实际关停。 |
| [dsh-purge Community](#plugin-1421822085-root) | 为 DSH 提供宿主状态检查、规则与提示词管理、维护备份和回滚入口。 | [Q04](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md#research-q04) 先在独立副本只读核实布局、备份和待迁移状态。 |
| [dsh-reasoning-tiers](#plugin-1367305514-root) | 按模型知识规则补齐pi-ai推理档位声明，并提供模型上下文、输出与图片能力编辑页。 | 先观察，关闭自动写并备份，先修最终写集/撤销失败保留，再评估单profile单模型。 |
| [dsh-recipe](#plugin-1336583700-root) | 把本地场景配方展开成去重插件清单和安装命令，支持关键词搜索与多配方组合。 | 作为选型草案试用，补齐profile/版本/配置再执行。 |
| [dsh-remote](#plugin-1335750234-root) | 为 DSH Web 提供远程登录、多因素认证、账户角色、文件预览和浏览器内目录选择。 | [Q04](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q04) 建议在受控部署保持观察，先审核账户、代理和实际覆盖。 |
| [dsh-remote-mobile](#plugin-1342131929-root) | 为 DSH Web 提供移动界面适配、扫码配对和 HTTP/WebSocket 接入代理。 | [Q05](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md#research-q05) 保持观察。 |
| [dsh-remote-ssh-run](#plugin-1384810201-root) | 在 DSH 中对配置主机执行白名单 SSH 命令。 | [Q04](../../plugins/173787247--dsh-remote-ssh/INSIGHT.md#research-q04) 用隔离测试机与低权限账户预核 host key，只运行审查过的只读探针；未知状态先查远端。 |
| [dsh-repeat-stop](#plugin-1339262076-root) | 在 DSH 工具执行前，按 Agent 对连续相同工具和参数的调用计数，并拒绝超过阈值的调用。 | [Q04](../../plugins/173787247--dsh-repeat-stop/INSIGHT.md#research-q04) 当前观察，先核对宿主消息窗口和双钩子对象身份；确认后只在可丢弃任务检查阈值与合法等待。 |
| [dsh-router-loomy](#plugin-1376777535-root) | 将 Loomy 云端 Chat Completions 通道接入 dsh-router，自动读本机客户端登录态。 | 隔离 profile/模拟上游完成协议和脱敏验证，再以授权账户小流量试用。 |
| [dsh-sakurafrp](#plugin-1365163902-root) | 在 DSH 中管理现有移动网关，提供链路状态、开关、配对二维码、设备撤销与自愈入口。 | 先观察，并在隔离链路验证关闭后跨重启仍关闭、标记不可写有明确失败、非3080端口不操作别的实例。 |
| [dsh-sev](#plugin-1346872712-root) | 通过 SSH 隧道在本地 DSH 查看远端会话、打开界面并提交任务。 | [Q03](../../plugins/buzzso--dsh-sev/INSIGHT.md#research-q03) 先观察隔离远端，只用无副作用测试输入，未知状态回远端查证。 |
| [dsh-skill-mcp-panel](#plugin-1333673564-root) | 在 DSH 侧栏与 dsh-panel 命令行管理工作区技能及 profile 的 MCP 服务器配置。 | [Q04](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md#research-q04) 可在完整备份和临时作用域中试用管理便利，先只读再导入可丢弃Skill；测试MCP前核对命令/地址/表达式。 |
| [dsh-ssh](#plugin-1335248751-packages-dsh-ssh) | 在 DeepSeek Harness 网页管理 SSH 主机、打开终端、执行命令、传输文件与转发端口。 | [Q04](../../plugins/damonkoy--dsh-web-ui--packages-dsh-ssh/INSIGHT.md#research-q04) 建议先观察已有测试环境里的授权与对端身份。 |
| [dsh-studio](#plugin-1334791300-root) | 独立 Tauri 客户端监督本机 Harness，提供插件浏览和配对网关。 | [Q03](../../plugins/moresyl--dsh-studio/INSIGHT.md#research-q03) 先在测试 profile 对照原流程并验收进程恢复。 |
| [dsh-subagent-role-router](#plugin-1421306160-root) | 为 DSH 子代理分配模型路由，提供失败切换与当前会话的改路由工具。 | [Q03](../../plugins/643048695--dsh-subagent-role-router/INSIGHT.md#research-q03) 先用虚拟请求检查回退。 |
| [dsh-subscriptions](#plugin-1341764343-root) | 在 DSH 集中显示已连接订阅账号的模型、配额和运行状态，并提供进程内服务。 | [Q04](../../plugins/goodandready--dsh-subscriptions/INSIGHT.md#research-q04) 先在一个已授权账号上只观察已经公开或允许查看的状态，不新增外部通知。 |
| [dsh-sysmon](#plugin-1334434271-root) | DSH Web 悬浮显示宿主 CPU、内存与根文件系统使用率。 | Linux 单宿主仅作辅助观察；正式容量/告警仍用现有监控，试点时注入采样失败并确认 stale 状态。 |
| [dsh-telemetry-redactor](#plugin-1333368566-root) | 在DSH遥测记录导出副本中替换受支持的敏感键和凭据模式，保留原始会话日志。 | 已有遥测需求且可审计监听器顺序的维护者可小范围试用，先用合成凭据核对后端副本、canonical与拒绝记录；不能借此主动扩大共享，遇绕过或无法发现的误删就停止依赖。 |
| [dsh-tinytitan](#plugin-1320201099-plugins-dsh-tinytitan) | 为本地 TinyTitan 配置 DSH 模型路由、低思考压缩与可选目标交接 | [Q05](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md#research-q05) 建议精确版本且已有本地服务的用户有限试用默认路由/压缩，先备份profile并保持autoGoal/autonomy/handoff关闭。 |
| [dsh-token-bi](#plugin-1428375235-root) | 聚合 DSH 会话的 Token 用量，并按模型、日期和会话显示报告。 | [Q03](../../plugins/361533652--dsh-token-bi/INSIGHT.md#research-q03) 先用虚拟数据验收。 |
| [dsh-token-stat](#plugin-1348535666-root) | 读取DSH会话日志累计token用量，按模型和日期展示，并保留报告及归档账本。 | 建议需长期用量趋势的维护者受控试用并核对多入口一致性；暂不用于财务结算或精确账单。 |
| [dsh-tool-budget](#plugin-1350325873-root) | 为 DSH Agent 的工具调用设置按对象计数的上限。 | [Q04](../../plugins/173787247--dsh-tool-budget/INSIGHT.md#research-q04) 先在隔离会话校验计数与过滤，把它作为附加提示而非资金预算。 |
| [dsh-tool-explorer](#plugin-1351594249-root) | 在DSH Web集中浏览、编辑、安装与切换技能，管理和探测MCP服务器。 | 观察，先备份技能/lock/patch，受信本机可继续核展示与独立开关，避免唯一bundle直接改名升级。 |
| [dsh-tts-flash](#plugin-1363291561-root) | DSH 桌面端流式回复语音朗读与等待短语播放插件，支持 Edge 和云端 TTS。 | 先在隔离桌面试听 Edge，再用受控云密钥验证长回复、中断、权限与费用。 |
| [dsh-ui-auth](#plugin-1343420855-root) | 为 DSH Web 提供账户登录、用户管理、TOTP/Passkey、会话授权及按用户模型配置。 | 建议观察，先固定目标宿主完成可达面和状态恢复核查；互不信任用户还需独立系统权限边界，不能把登录页当隔离验收。 |
| [dsh-usage](#plugin-1335815757-root) | 在 DSH Web 中展示会话 Token 用量与供应商余额。 | [Q03](../../plugins/aisland-sjl--dsh-usage/INSIGHT.md#research-q03) 从关闭余额的临时目录开始。 |
| [dsh-usage-billing](#plugin-1333954586-root) | 统计 DSH 本机会话的模型用量与费用估算，提供预算提醒、图表、导出和模型查询工具。 | 当前建议观察，暂不把它作为结算或硬预算依据。 |
| [dsh-usage-dashboard-plus](#plugin-1334023305-root) | 在DSH侧栏显示DeepSeek余额和日志估算消费，并汇总外部视觉调用与每会话模型/延迟统计。 | 先观察，可信单用户只作趋势对照。 |
| [dsh-usage-stats](#plugin-1333685863-root) | 在 DSH 中展示供应商账户、Token 用量、费用估算和预算，支持聚合导出。 | [Q03](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md#research-q03) 先关闭账户轮询做本地统计对照，再按 [Q02](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md#research-q02) 检查真实部署的回环和导出边界。 |
| [dsh-vps](#plugin-1377159975-root) | 为自有 VPS 部署带登录网关、HTTPS 和服务管理的 DSH。 | 先在隔离 VPS 钉所有文件来源、演练令牌缺失/备份失败/回滚，并对照原生隧道或手工部署；正式公网持续采用需独立安全及恢复验收。 |
| [dsh-web-lan-access](#plugin-1334255288-root) | 为 DSH Web 提供多接口访问与远程宿主设置支持。 | [Q03](../../plugins/acidgr--dsh-web-lan-access/INSIGHT.md#research-q03) 优先核对原生单接口是否足够，确需多接口时做 [Q02](../../plugins/acidgr--dsh-web-lan-access/INSIGHT.md#research-q02) 的隔离验证。 |
| [dsh-web-plugin-manager](#plugin-1333491534-root) | 为旧版 DSH 提供 Web 插件管理、环境和市场入口，安装后做质量检查；作者已停止维护。 | 新的部署使用自身原生管理通道；旧环境研究先备份，不能为了本包降级宿主或把清理结果当无损回滚。 |
| [dsh-web-restart](#plugin-1335060007-root) | Windows DSH Web 的侧栏重启按钮，调用硬编码 PowerShell 外部脚本。 | 暂不直接采用；只在隔离 Windows 复核脚本、授权和失败状态后考虑。 |
| [dsh-web-startup-auth](#plugin-1338367781-root) | 替换 DSH Web 启动器并提供单管理员账号登录、会话认证与设置页 | 采用观察。 |
| [dsh-win32](#plugin-1334876923-root) | 诊断原生 Windows 的 DSH 组件，提供快捷方式、组件验证和旧 bundle 停用。 | [Q03](../../plugins/sjh9714--dsh-win32/INSIGHT.md#research-q03) 先检查测试 profile，组件验证成功后再独立验收真实会话。 |
| [dsh-workspace-tools](#plugin-1363511446-root) | 按已注册工作区为新根会话自动选择 Agent 与权限预设的设置页和事件监听器。 | 先在低权限工作区限定试用；全权限规则和大小写敏感环境先验证匹配及首 turn 顺序。 |
| [dsh-wsl-clock](#plugin-1351854066-root) | 提供 clock_doctor 工具，诊断 WSL 与 Windows UTC 时间偏移。 | [Q04](../../plugins/173787247--dsh-wsl-clock/INSIGHT.md#research-q04) 只读试用并手工交叉核对，不自动重启；不一致回原诊断。 |
| [dsh-wsl-compose](#plugin-1381842592-root) | 在 DSH 中读取 Docker Compose 服务状态与日志，并按配置启停项目。 | [Q03](../../plugins/173787247--dsh-wsl-compose/INSIGHT.md#research-q03) 在隔离测试项目只评估只读工具，变更时使用经核对目标的原生命令。 |
| [dsh-wsl-db](#plugin-1381859591-root) | 在 DSH 中探测 PostgreSQL 和 Redis，并运行受规则限制的查询。 | [Q03](../../plugins/173787247--dsh-wsl-db/INSIGHT.md#research-q03) 在合成实例验收显式目标和读权限，避免用真实业务凭据作首次试验。 |
| [dsh-wsl-defender](#plugin-1391141174-root) | 从 WSL 查看 Windows Defender、防火墙、检测记录与排除项。 | [Q03](../../plugins/173787247--dsh-wsl-defender/INSIGHT.md#research-q03) 先在隔离 Windows 主机对照每个探针，空结果不用于结论。 |
| [dsh-wsl-dns](#plugin-1351854118-root) | 提供 dns_doctor，对照 WSL 与 Windows 的 DNS IPv4 解析和 resolv.conf。 | [Q04](../../plugins/173787247--dsh-wsl-dns/INSIGHT.md#research-q04) 观察并先补错误和预算，不以ok/mismatch自动修DNS；回原生查询核实。 |
| [dsh-wsl-editor](#plugin-1351854212-root) | 在 Windows Cursor、VS Code 或 Notepad 中打开 WSL 路径并支持可选行列。 | [Q04](../../plugins/173787247--dsh-wsl-editor/INSIGHT.md#research-q04) 显式绝对路径/可信样例试用，人工确认文档；取消或失败先核窗口再重试。 |
| [dsh-wsl-eventlog](#plugin-1391143266-root) | 从 WSL 查看 Windows 事件日志的有限条目与消息摘要。 | [Q03](../../plugins/173787247--dsh-wsl-eventlog/INSIGHT.md#research-q03) 用测试事件对照样本与原始日志。 |
| [dsh-wsl-fetch](#plugin-1362694736-root) | 让 WSL 中 DSH 的 web_fetch 通过 Windows HTTP 代理读取公开网页。 | 先用无敏感 URL 的公开文本页确认 provider 和结果。 |
| [dsh-wsl-helm](#plugin-1381843528-root) | 在 DSH 中列出 Helm 发布并查看状态与历史。 | [Q03](../../plugins/173787247--dsh-wsl-helm/INSIGHT.md#research-q03) 仅用测试 kubeconfig 对照同名发布，确定目标后再解释结果。 |
| [dsh-wsl-k8s](#plugin-1381726881-root) | 在 DSH 中查询 kubectl 上下文、资源状态、对象详情和 Pod 日志。 | [Q03](../../plugins/173787247--dsh-wsl-k8s/INSIGHT.md#research-q03) 只在无生产凭据的测试 profile 验证两类 context 和非零退出，确认读取边界后再评估采用。 |
| [dsh-wsl-llamacpp](#plugin-1381832318-root) | 在 DSH 中探测 llama.cpp 兼容服务并请求单次聊天生成。 | [Q03](../../plugins/173787247--dsh-wsl-llamacpp/INSIGHT.md#research-q03) 用测试 profile 验证列表及一个已知可用模型的非空输出。 |
| [dsh-wsl-mnt](#plugin-1351854159-root) | 提供 mnt_doctor，按路径分类 Windows 挂载工作区并给出 Linux home 建议。 | [Q04](../../plugins/173787247--dsh-wsl-mnt/INSIGHT.md#research-q04) 显式path并核挂载/基准，不按ok自动迁移，冲突或误判回原检查。 |
| [dsh-wsl-net](#plugin-1338965593-root) | 为 WSL 中的 DeepSeek Harness 诊断代理环境、宿主进程、端口监听与 HTTPS 可达性，并生成修复建议。 | [Q03](../../plugins/173787247--dsh-wsl-net/INSIGHT.md#research-q03) 个人无凭据测试环境先关闭注入并核对PID，只把报告作为排障线索。 |
| [dsh-wsl-ollama](#plugin-1381724774-root) | 为 DSH 提供 Ollama 状态、模型列表、非流式对话和向量工具。 | 先固定可信本地地址，用短文本确认结果；路由或宿主数据范围不清时回本地 CLI。 |
| [dsh-wsl-perf](#plugin-1391142601-root) | 从 WSL 的 DSH 会话查看 Windows 主机 CPU、内存、磁盘和进程快照。 | [Q03](../../plugins/173787247--dsh-wsl-perf/INSIGHT.md#research-q03) 在测试机对照工作集排行和 CIM 指标，遇到未知零值回原生。 |
| [dsh-wsl-power](#plugin-1391140034-root) | 从 WSL 查询 Windows 活动电源方案、电池和交流供电睡眠设置。 | [Q03](../../plugins/173787247--dsh-wsl-power/INSIGHT.md#research-q03) 在测试机核对 AC、语言和无电池情况。 |
| [dsh-wsl-registry](#plugin-1391142974-root) | 从 WSL 查询部分 Windows 注册表键、子键和键值。 | [Q03](../../plugins/173787247--dsh-wsl-registry/INSIGHT.md#research-q03) 在合成键上先验证段边界和字面路径，避免读取生产值。 |
| [dsh-wsl-secret](#plugin-1381733290-root) | 在 DSH 中查找 pass 条目、解密 pass 或 age 内容，并按需写入环境变量。 | [Q03](../../plugins/173787247--dsh-wsl-secret/INSIGHT.md#research-q03) 只在独立测试进程中用虚拟密钥核对作用域与日志。 |
| [dsh-wsl-service](#plugin-1391140376-root) | 从 WSL 查看 Windows 服务列表、状态、启动配置和依赖。 | [Q03](../../plugins/173787247--dsh-wsl-service/INSIGHT.md#research-q03) 先通过测试列表核对真实 Name，再查询详情和依赖。 |
| [dsh-wsl-shot](#plugin-1351854253-root) | 将 Windows 剪贴板图片保存为 WSL 文件，供后续多模态会话引用。 | [Q04](../../plugins/173787247--dsh-wsl-shot/INSIGHT.md#research-q04) 非敏感样图/独立目录先核Public权限/失败残留与后续接图；异常回手工。 |
| [dsh-wsl-systemd](#plugin-1381843201-root) | 在 DSH 中查询 systemd 用户单元、状态和近期日志。 | [Q03](../../plugins/173787247--dsh-wsl-systemd/INSIGHT.md#research-q03) 先对照原命令验证可读范围和日志截断，再用于测试服务排障。 |
| [dsh-wsl-terraform](#plugin-1381843937-root) | 在 DSH 中验证 Terraform 或 OpenTofu 配置，并读取计划摘要和状态地址。 | [Q03](../../plugins/173787247--dsh-wsl-terraform/INSIGHT.md#research-q03) 用隔离工程验证真正无变更与信号退出，遇不确定结果回原计划。 |
| [dsh-wsl-vllm](#plugin-1381832640-root) | 在 DSH 中查看 vLLM 服务可达性和模型，并调用聊天补全。 | [Q03](../../plugins/173787247--dsh-wsl-vllm/INSIGHT.md#research-q03) 使用独立测试 profile 对比直接请求，核对模型和非空回复。 |
| [dsh-zspace](#plugin-1406500233-root) | 用 19 个模型工具管理极空间 NAS 文件、容器和系统状态。 | 保持观察，不连接承载唯一数据或家庭核心服务的 NAS；先只开只读工具，在测试共享目录验证通道切换和重复请求。 |
| [DSHBox](#plugin-1336708336-root) | 在 Android 设备上运行 DeepSeek Harness，集成 Debian 环境、双渲染变体、终端和移动工具。 | 用测试机和非敏感工作区做一次本地会话及重启恢复，保持开发者通道关闭。 |
| [dshgo 局域网插件](#plugin-1371253848-root) | 为 DSH Web 提供局域网转发、移动端适配和可选访问密码。 | 保持观察，仅用隔离回环上游和假数据复现 HTTP、WS 和关停；不能验证边界时继续用本机界面。 |
| [EchoBird](#plugin-1158472225-root) | 桌面应用提供 AI 工具安装、账号与额度管理、多模型路由、语音输入和本地模型运行。 | [Q04](../../plugins/edison7009--echobird/INSIGHT.md#research-q04) 从独立合成任务开始，保留原端点配置并记录到达的供应方。 |
| [Engramory DSH 适配目录](#plugin-1268424426-adapters-dsh) | Engramory 仓库中存放 DeepSeek Harness 插件实现的适配器分组目录。 | [Q02](../../plugins/tinqiao-oss--engramory--adapters-dsh/INSIGHT.md#research-q02)仅observe资源导航，运行需求直接转固定plugin子包；不要把根和容器重复安装或把一份运行贡献计三次。 |
| [EverOS](#plugin-1085086903-root) | 面向 Agent 和应用的本地 Markdown 记忆运行时，提供提取、后台索引、检索与删除接口。 | [Q06](../../plugins/evermind-ai--everos/INSIGHT.md#research-q06) 独立临时根与虚构低敏对话，固定1.6.0/算法版本，loopback+预算先add/flush→task→文件→keyword核，别把owner当ACL。 |
| [feishu-dsh-plugin](#plugin-1364766828-root) | 通过自建飞书应用为 DSH 提供 IM、文档、Bitable、Sheets 和权限工具的集成插件。 | 按测试租户只读→写入→权限操作分级试用，所有发送/修改/分享需按用户范围授权。 |
| [FinSafe DSH Windows](#plugin-1232475572-integrations-dsh-windows) | Windows 桌面插件将 FinSafe 保护状态以及启动、更新、卸载入口接入 DSH。 | 负责受管 Windows DSH 桌面、需要核对当前进程保护状态的管理员，可先观察虚构状态及观测失败的呈现。 |
| [fnOS CLI Skill](#plugin-1384435305-root) | 在 DeepSeek Harness 注册 fnOS 管理 Skill，指引助手通过同包 CLI 查询或管理已授权设备。 | [Q05](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md#research-q05) 先核对固定包的版本、帮助和实际执行环境。 |
| [fnOS DSH 桌面适配](#plugin-1374007757-plugins-dsh-fnos-plugin) | 把 DSH 产物打开、NAS 目录和主题操作接入 fnOS 宿主界面。 | 以隔离单用户场景观察，真实隔离确认前避免用于共享环境。 |
| [Hatoba Agent 插件](#plugin-1409494183-packaging-agent-plugin) | 让 DeepSeek Harness 等代理使用 Hatoba 保存的 SSH 主机执行命令和复制文件。 | 先把测试账号限制为只读，再选一台有唯一 ID 的测试主机查看磁盘用量。 |
| [HOL Guard](#plugin-1194748811-root) | 为 Agent 动作提供策略审查、审批、扫描和证据入口。 | [Q04](../../plugins/hashgraph-online--hol-guard/INSIGHT.md#research-q04) 隔离验证实际钩子，不能以静态扫描代替执行覆盖。 |
| [Huawei Cloud DevKit](#plugin-1314502072-root) | 连接 DSH 与华为云 MCP 工具，提供云服务文档、CLI 辅助、命令计划和沙箱相关入口。 | [Q04](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md#research-q04) 以公开文档、无凭据测试环境观察状态。 |
| [HXM 本地模型](#plugin-1490775284-root) | 管理本机推理服务，按硬件选择运行包并写入 DSH 模型设置。 | 从小模型和独立配置开始。 |
| [K8E](#plugin-292529340-root) | 自托管 AI Agent 沙箱平台，提供会话、执行、文件与 DSH 接入 | [Q05](../../plugins/xiaods--k8e/INSIGHT.md#research-q05) 建议已有运维条件的团队以独立 profile 试用读写、断连和销毁；发生本机误写、串扰或残留会话则停止并退回 CLI。 |
| [Local Shell MCP for DSH](#plugin-1249040497-root) | 将 Local Shell MCP 服务的执行工具和会话工作区接入 DeepSeek Harness。 | [Q03](../../plugins/fwerkor--local-shell-mcp/INSIGHT.md#research-q03) 先检查隔离会话归属与远端认证，再决定是否引入工具。 |
| [LoongSuite DSH Observability](#plugin-1334798242-root) | 将 DSH 会话、模型流和工具生命周期转换为 OpenTelemetry 跟踪和指标。 | 只在本地隔离 collector 检查失败回合，明确关内容并核对仍有的路径和 ID，见 [Q04](../../plugins/loongsuite--dsh-plugin/INSIGHT.md#research-q04)。 |
| [Mac Intel Desktop Update](#plugin-1474503557-plugin) | 在 Intel 版桌面应用内检查并校验更新，授权后替换应用。 | 限备用机且先确认恢复路径。 |
| [Mayfly / DSH Plugin Marketplace](#plugin-1335596223-root) | 以分层清单、来源检查和生成索引，为 Mayfly 与 DSH 提供插件发现及安装元数据。 | 试用作只读发现：挑一明确缺口条目，核前端/行/固定来源与验证模式；不直接据收录授权安装运行。 |
| [MCP Connector](#plugin-1340838178-root) | 在 DSH 编辑、授权和发现 MCP 连接，按工作区控制工具，并预览 JSON 导入。 | [Q05](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md#research-q05) 继续小组样本试用，独立检查实际查询与停用。 |
| [mem9](#plugin-1175756746-root) | 为 AI Agent 提供跨会话、跨设备的持久共享记忆和检索。 | [Q05](../../plugins/mem9-ai--mem9/INSIGHT.md#research-q05) 先关闭自动写入，在隔离空间用合成事实验证读取、更正和删除；数据授权或传播不明时回本地笔记。 |
| [MemOS](#plugin-1014729376-root) | 独立Agent记忆基础设施；仓内另提供DSH本地自动召回、后台捕获与Viewer适配。 | [Q05](../../plugins/memtensor--memos/INSIGHT.md#research-q05)低敏独立home/profile受限试用，原笔记为对照，未知外发/过期/恢复先停，根云/自托管另审。 |
| [Mirage](#plugin-1231135337-root) | 为 Agent 组合多数据源虚拟文件系统、命令行工具与可路由运行时。 | 先用本地只读假源，比较一份已知预期的报告与两个独立接口。 |
| [Mirage DSH Providers](#plugin-1231135337-typescript-packages-dsh) | 为 DeepSeek Harness 提供 Mirage 工作区的文件、命令、受管进程及长输出存储接口。 | [Q06](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q06) 用独立 profile 核对 cwd、权限拒绝和输出恢复，任何不明就先回到原生 provider。 |
| [Mnemosyne OS](#plugin-1329669219-root) | 提供 Agent 记忆的 Python API、CLI 与 MCP 接入，支持存取、过滤、多信号检索和可选后端。 | [Q04](../../plugins/mnemosyneos--mnemosyne/INSIGHT.md#research-q04) 用独立数据先核对 explain 和阈值回退，保留原始资料作为退路。 |
| [ModelGo](#plugin-1464974957-root) | 将 ModelGo 模型接入 DSH 选择器，管理显示偏好、查看用量估算并按需开启生图。 | 保留原供应商，关闭生图并核对密钥来源。 |
| [MultiVibe Companion for DSH](#plugin-1168322081-plugins-dsh-multivibe) | 连接 DSH 与 MultiVibe 网关，并查看可用模型及连接状态。 | [Q05](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md#research-q05) 建议已有网关者在隔离 profile 使用专用密钥试配置，确认容量、状态与费用后再做获授权测试。 |
| [NekroNXT](#plugin-1335265978-root) | 以 DSH 为内核的群聊智能体系统，提供频道绑定、入站去重、按频道递交和带回执的外发流程。 | [Q04](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q04) 限定内置频道和隔离数据根，先确认模型与停止流程。 |
| [OmniMux Market](#plugin-1456329059-plugins-plugins-omnimux-market) | 在 DSH 中浏览技能、插件、专家和连接器，并管理对应的安装入口。 | 先观察目录浏览。 |
| [OneClickVirt](#plugin-1062346086-root) | 在 DSH 内查看和管理 OneClickVirt 虚拟机、容器、节点与任务。 | 仅观察。 |
| [Open Managed Agents](#plugin-1206555053-root) | 提供自托管 Agent 会话、工具执行和恢复基础设施。 | [Q03](../../plugins/openma-ai--open-managed-agents/INSIGHT.md#research-q03) 先以固定组合和模拟外部服务观察；认证、沙箱或对账不满足时停止并保留现有方案。 |
| [OpenCode Bridge](#plugin-1424161884-root) | 在 DSH 注册模型适配器与动态目录，刷新失败时保留上次的模型列表。 | [Q04](../../plugins/vikrant-aleph--dsh-opencode-bridge/INSIGHT.md#research-q04) 先在不联网的模拟目录验证新鲜度，再依据已批准提供者进行对照。 |
| [OpenCode Free Models](#plugin-1355933265-plugin-dsh-opencode-free-models) | 向 DSH 选择器注册独立的 OpenCode Zen 模型组。 | 等管理员核准两处服务再评估。 |
| [OpenCode Go](#plugin-1371644959-root) | 在 DSH 接入已授权的 OpenCode Go 与可选 Free，查看额度和官方用量。 | [Q04](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md#research-q04) 继续在授权范围先验收一个普通模型，账务口径不明时使用上游回执。 |
| [OpenGuardrails](#plugin-1081166515-root) | 以本地规则、模型裁决、秘密替换、网关和 sandbox 为 AI Agent 提供安全检查与行为记录。 | [Q03](../../plugins/openguardrails--openguardrails/INSIGHT.md#research-q03) 仅在一次性工作区以合成秘密评本地规则，保留宿主审批，明确 observe/enforce 差异。 |
| [OpenQuantum Web Branding](#plugin-1335086034-packages-openquantum-web-branding) | 用宿主扩展点替换OpenQuantum品牌和浏览器/PWA元信息 | [Q04](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q04) [Q04](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q04) 先隔离核pack依赖和完整刷新回退，再考虑分发。 |
| [OpenViking](#plugin-1128123594-root) | 为 AI Agent 组织、浏览、检索与复用知识、记忆和技能的上下文数据库。 | [Q04](../../plugins/volcengine--openviking/INSIGHT.md#research-q04) 使用已有原文件可恢复的隔离样本。 |
| [Our Free Model](#plugin-1385896447-root) | 为 DeepSeek Harness 接入模型与账号渠道，提供目录、候选组合、设置及本机转发。 | 在独立 Profile 用公开输入试一个已批准模型。 |
| [pi2dsh](#plugin-1333452358-root) | 在 DSH 中提供 Pi 扩展兼容层，发现已安装 Pi 包并映射工具、命令、会话和界面能力。 | [Q04](../../plugins/weijiafu14--pi2dsh/INSIGHT.md#research-q04) 已有Pi任务的用户可在独立profile逐包试用，固定宿主/surface/扩展，先inspect再对照真实关键任务。 |
| [Qiushi DSH Evidence Audit](#plugin-1333357514-root) | 监听会话与工具结果，写入规范化、哈希串联的只观察证据回执。 | 需要本地防篡改线索者可在非关键环境试用，但必须把它视为检测记录而非事件真实性或完整性的证明。 |
| [Rapid-MLX DSH Provider](#plugin-1337511446-root) | 为 DSH 接入本地 Rapid-MLX，读取模型容量与推理信息，并提供模型缓存管理工具。 | 当前建议观察。 |
| [SandBase Harness](#plugin-1297278222-root) | 从 DSH 通过 stdio MCP 调用独立的持久 Agent 会话、工作状态与产物。 | 先用公开文档报告比较原脚本和隔离环境中的持久会话。 |
| [SCNet Connect](#plugin-1451042733-root) | 按目录价格标签筛选 SCNet 候选并记录模型用量。 | 限授权账号且先核对计价。 |
| [Sealos Skills](#plugin-1150374613-root) | 向 DSH 注册 Sealos 部署与运维技能，提供模板部署、数据库、存储及故障诊断指引。 | [Q04](../../plugins/labring--sealos-skills/INSIGHT.md#research-q04) 限定本地、无生产数据的小应用；同时验收页面和工作负载，托管资源缺失立即停止。 |
| [SeekTTY](#plugin-1334096871-root) | 复用DeepSeek Harness原生服务的终端工作区，提供会话、设置及审批交互。 | [Q03](../../plugins/hilbert-beinghappy--seektty/INSIGHT.md#research-q03)复制profile固定Host/spec并禁自动更新，先核审批/恢复/退出，失败退原入口。 |
| [SkillCorpus](#plugin-1330431542-root) | 聚合、筛选和评估技能语料，并按任务从本地与远端来源检索技能，供不同 Agent 宿主使用。 | [Q03](../../plugins/evermind-ai--skillcorpus/INSIGHT.md#research-q03) 先限定本地审核目录，关闭远端与共享，用少量可独立验收任务比较固定目录。 |
| [Skills Management](#plugin-1351967092-root) | 在 DSH 浏览本机与市场技能、复制到执行器，并管理模型可调用状态的宿主插件。 | [Q01](../../plugins/weibaohui--skills-management/INSIGHT.md#research-q01) 多执行器维护者可先在独立目录观察一项已审本地技能。 |
| [sofagent（根治理基础设施）](#plugin-1273149259-root) | 以本地约束文件、审计规则、可续跑任务流程和多宿主接入组成 FDE 治理层。 | 先非敏感副本audit-only，与原CI核已知样本和退出码；loop/daemon/自动确认逐项另验，回执不完整则回原流程。 |
| [Tingly Box](#plugin-1100971867-root) | 统一模型网关，为客户端与团队提供协议入口、路由和管理能力。 | [Q05](../../plugins/tingly-dev--tingly-box/INSIGHT.md#research-q05) 在隔离本机先测单客户端与失败路径；不满足身份、预算或恢复条件时退回原端点。 |
| [Token Bank](#plugin-1233571420-root) | 独立运行的 AI 网关客户端，集中配置模型来源、路由与用量，并提供 DSH 配置接入。 | 只用模拟上游和临时配置检验接管、失败与退出，不能确认恢复就保留直连。 |
| [TokenLedger](#plugin-1333969047-root) | 从 DSH 会话日志聚合 Token 用量，按路由、模型和项目展示，并提供费用估算与可选账户余额查询。 | [Q03](../../plugins/zh667--tokenledger/INSIGHT.md#research-q03) 先用副本日志核usage与归因，读failed/未知/未定价。 |
| [Usage Billing](#plugin-1363429979-plugin-usage-billing) | 从 DSH 会话日志聚合 token 用量，以价格与汇率快照估算费用并显示历史回填、预算和未计价状态。 | 先观察并用合成夹具核规则和锁价，不用于结算/硬预算；对账不一致保留旧账本回provider原始记录，见 [Q03](../../plugins/0x7a7a6572--dsh-forge-studio--plugin-usage-billing/INSIGHT.md#research-q03)。 |
| [UUMit remote access for DSH](#plugin-1425349796-root) | 在 DSH 进程内连接 UUMit 通道，为网页实例提供配对、远程访问与邀请管理。 | 仅在独立web实例先试私有访问，核对配对、实例、管理隔离及撤销；不满足即停插件并回本机。 |
| [vlln's DSH plugins](#plugin-1323129961-root) | 供 DSH 发现页消费的插件市场索引，自动探测 npm 版本或 Git 提交并生成版本条目。 | 常查这个集合的用户可先只添加索引并核版本，不自动装目标。 |
| [VRAM Switcher](#plugin-1433923128-root) | 在 DSH 用本地租约协调 LLM、ComfyUI 和 TTS 的进程切换，并在作业结束后尝试恢复服务。 | [Q04](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md#research-q04) 推荐先观察隔离替身结果，再决定生产性试用。 |
| [WorkBuddy to DSH](#plugin-1404193210-dsh-plugin) | 把 WorkBuddy 账号模型接入 DSH，管理本地桥、模型目录、账号用量和媒体工具。 | 先保持观察；若继续验证，使用独立profile、单一已知账号和低额度文本请求核钱包与账本，媒体和跨账号接管另验。 |
| [WorkDSH 企业连接](#plugin-1363739656-packages-enterprise-connection) | 从个人空间安装管理员归档后连接 WorkDSH 企业账号与协作。 | [Q03](../../plugins/techflag--workdsh--packages-enterprise-connection/INSIGHT.md#research-q03) 有匹配 Desktop 与测试后台才验证归档、身份和退出；任一边界未确认即暂停分发并退回个人空间。 |
| [Yao Agents](#plugin-403559729-root) | 自托管的 Agent、任务与工作区管理平台，通过自己的设备运行任务，并接入 DeepSeek Harness。 | [Q04](../../plugins/yaoapp--yao/INSIGHT.md#research-q04) 若需要验证，先让隔离节点只处理可公开样例，分别核对正常、掉线和取消。 |
| [ybkkasi](#plugin-1416699252-root) | 基于 DSH 和 Cordis 的企业 Agent 治理平台，提供组织、任务、审批、用量及审计。 | [Q03](../../plugins/01men--ybkkasi/INSIGHT.md#research-q03) 在隔离实例先完成双组织拒绝验收与单任务回读，再评估真实接入。 |
| [鲸鱼记事本 DeepTrace](#plugin-1334073773-root) | 从 DSH 会话事件生成日报、周报和自选区间使用报告。 | 优先比较只读报表和已知日志。 |

<a id="plugin-1335046216-packages-docker"></a>

## [@hyzyn/dsh-docker](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyzyn/dsh-plugin-kit) [![npm 30d 4,113](https://img.shields.io/static/v1?label=npm+30d&message=4%2C113&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-docker) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-docker)

> **用途**：开发运维人员可在DSH会话旁查看容器与日志，把选定证据交给模型分析；合格结果要求目标、时间窗与截断边界正确，不把建议当故障已解决。场景和替代办法见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md#research-q01)。

> **亮点**：可借鉴增量是将多目标巡检组织为可继续决策的Agent工具链，按目标保留部分失败和截断信息；日志交接保留发送与草稿两种责任边界。它不是单纯流程编排，但也没有证明端到端排障收益，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md#research-q01)与[Q02](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md#research-q02)。

> **思考**：关闭allowExec只约束本插件的一次性docker_exec与HTTP exec，不能约束可选ttyTerminal承载的交互式docker exec -it；已有tty部署不能据此视为整体只读。一次性exec也实际使用sh -c，首次SSH信任与日志审计各有边界；本次试用只查列表和日志，不调用容器终端，见 [Q03](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md#research-q03)和[Q04](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md#research-q04)。

> **建议**：未验证方向是把直接日志投递改为可回查证据包，固定目标、容器、时间窗、截断和脱敏片段，再由模型提出下一步只读查询。额外确认是否值得，以及可推翻条件见 [Q07](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/hyzyn--dsh-plugin-kit--packages-docker/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335046216-packages-kit-settings"></a>

## [@hyzyn/dsh-kit-settings](../../plugins/hyzyn--dsh-plugin-kit--packages-kit-settings/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyzyn/dsh-plugin-kit) [![npm 30d 2,427](https://img.shields.io/static/v1?label=npm+30d&message=2%2C427&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-kit-settings) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-kit-settings)

> **用途**：已有 kit 插件用户可在设置页集中查找配置卡片；本包提供宿主页与组合入口，不提供卡片内部操作。用户习惯及替代办法见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-kit-settings/INSIGHT.md#research-q01)。

> **亮点**：相对逐个进入插件页，它将配置卡片放入统一设置宿主页，并保持供给方拥有表单逻辑。这是局部组合与导航便利，不是新配置引擎；净收益未知，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-kit-settings/INSIGHT.md#research-q01)与[Q02](../../plugins/hyzyn--dsh-plugin-kit--packages-kit-settings/INSIGHT.md#research-q02)。

> **思考**：页面可加载不等于有卡片供给，更不等于配置保存正确。单装可能为空，其他插件仍须注册到指定子槽；重复入口也可能增加误选，见 [Q03](../../plugins/hyzyn--dsh-plugin-kit--packages-kit-settings/INSIGHT.md#research-q03)。

> **建议**：本轮未形成新机制或产品假设。先比较原入口与集中入口的真实导航任务，若原入口同样快且更少误选，就应停止扩展入口功能；依据及边界见 [Q05](../../plugins/hyzyn--dsh-plugin-kit--packages-kit-settings/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/hyzyn--dsh-plugin-kit--packages-kit-settings/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335046216-packages-loglens"></a>

## [@hyzyn/dsh-loglens](../../plugins/hyzyn--dsh-plugin-kit--packages-loglens/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyzyn/dsh-plugin-kit) [![npm 30d 1,703](https://img.shields.io/static/v1?label=npm+30d&message=1%2C703&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-loglens) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-loglens)

> **用途**：已有ES/OS日志来源和权限的开发运维人员可在DSH内查询并交模型判断，合格结果要求来源、时间窗、分母与不完整状态可回查，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-loglens/INSIGHT.md#research-q01)。

> **亮点**：主要增量是共用查询执行层和显式结果边界：精确总数、下界、分页、过期与分片失败分别表达，模型能依据实际结果继续查询。Docker并非本包适配器，Loki新来源未在界面主动提供；收益不能由统一UI推出，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-loglens/INSIGHT.md#research-q01)和[Q02](../../plugins/hyzyn--dsh-plugin-kit--packages-loglens/INSIGHT.md#research-q02)。

> **思考**：级别过滤只在返回页内进行，counts与truncation仍是未筛整页；日志文档也不等于异常次数。忽略这些分母和截断会把局部结果写成全量结论，统一格式并未消除该问题，见 [Q03](../../plugins/hyzyn--dsh-plugin-kit--packages-loglens/INSIGHT.md#research-q03)。

> **建议**：未验证方向是给来源、索引、时间、方言、筛选与PIT绑定不可变查询身份，让每页和模型结论引用同一说明，并区分页内与后端筛选分母。其负担与可推翻验证见 [Q06](../../plugins/hyzyn--dsh-plugin-kit--packages-loglens/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/hyzyn--dsh-plugin-kit--packages-loglens/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335046216-packages-mcp"></a>

## [@hyzyn/dsh-mcp](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyzyn/dsh-plugin-kit) [![npm 30d 3,978](https://img.shields.io/static/v1?label=npm+30d&message=3%2C978&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-mcp) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-mcp)

> **用途**：已有可信MCP服务的DSH配置者可通过卡片维护连接与工具面，合格结果分别核对落盘、宿主连接和真实Agent工具表，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md#research-q01)。

> **亮点**：增量是把配置、探测与工具数量集中，并给模型提供选择当前会话托管server的入口。按需模式减少的是模型视图中的部分常驻schema，不是按需启停进程；默认仍为eager，效果与费用未知，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md#research-q01)至[Q03](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md#research-q03)。

> **思考**：可见性限制缺少宿主scope服务或下发失败时保持原工具表，台账和返回投影不等于实际生效；外部工具也不在按需层的托管白名单内。测试还会求值js并执行命令，而共享补丁写入非严格事务，见 [Q03](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md#research-q03)和[Q04](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md#research-q04)。

> **建议**：未验证方向是把配置版本、宿主连接和实际Agent工具表分别回读，明确预期与生效的差异，避免保存或探测成功掩盖运行失败。验证与否定条件见 [Q06](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/hyzyn--dsh-plugin-kit--packages-mcp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335046216-packages-profile"></a>

## [@hyzyn/dsh-profile](../../plugins/hyzyn--dsh-plugin-kit--packages-profile/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyzyn/dsh-plugin-kit) [![npm 30d 3,253](https://img.shields.io/static/v1?label=npm+30d&message=3%2C253&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-profile) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-profile)

> **用途**：需要维护多个DSH运行环境的人可通过卡片组织profile目录与启动参数；合格结果要求目录与manifest一致，失败不影响既有内容，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-profile/INSIGHT.md#research-q01)。

> **亮点**：已有贡献是把模板、目录操作和命令生成收在一张管理卡片，降低操作分散；依赖安装与profile机制归上游工具，未证明管理更快或无损，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-profile/INSIGHT.md#research-q01)。

> **思考**：复制目标若已存在但没有package.json，会被recursive mkdir后错误标为本次创建，后续安装或复制失败可能递归删除原有目录。改名也会吞manifest更新失败，故管理成功与无损不等价；触发条件和未复现边界见 [Q02](../../plugins/hyzyn--dsh-plugin-kit--packages-profile/INSIGHT.md#research-q02)。

> **建议**：未验证方向是独占暂存目录完成复制、安装与manifest校验后再原子发布，只回滚自己持有的暂存目录。它针对目录所有权错误，不能仅靠增加确认解决，验证与否定条件见 [Q05](../../plugins/hyzyn--dsh-plugin-kit--packages-profile/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/hyzyn--dsh-plugin-kit--packages-profile/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1428034710-root"></a>

## [@sueleven/dsh-auto-update](../../plugins/1708994293-hue--dsh-auto-update/INSIGHT.md)

[![最新发布 2026-10-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@sueleven/dsh-auto-update)

> **用途**：多npm插件桌面用户集中发现更新；合格交付须是同意版本被安装并通过重启功能核查。

> **亮点**：整合启动延迟检查和官方安装通道，减少逐包手工发现，默认确认前不安装。参见[Q01](../../plugins/1708994293-hue--dsh-auto-update/INSIGHT.md#research-q01)。

> **思考**：runApply未把提示targets传给脚本，实际重新查latest/候选；可能安装用户未看到的版本，且apply处理器未见局部确认围栏。参见[Q02](../../plugins/1708994293-hue--dsh-auto-update/INSIGHT.md#research-q02)、[Q03](../../plugins/1708994293-hue--dsh-auto-update/INSIGHT.md#research-q03)。

> **建议**：未验证假设是版本/候选/profile摘要绑定的确认计划，漂移后重新确认而非自动换集合；故障对照核计划外安装。参见[Q04](../../plugins/1708994293-hue--dsh-auto-update/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/1708994293-hue--dsh-auto-update/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342869266-root"></a>

## [Agent Guard for DSH](../../plugins/mokuyoaxis--agent-guard/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mokuyoaxis/agent-guard) [![npm 30d 2,711](https://img.shields.io/static/v1?label=npm+30d&message=2%2C711&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mokuyoaxis/agent-guard) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mokuyoaxis/agent-guard)

> **用途**：[Q01](../../plugins/mokuyoaxis--agent-guard/INSIGHT.md#research-q01) 受权工作区需要审查和恢复破坏性操作。

> **亮点**：[Q01](../../plugins/mokuyoaxis--agent-guard/INSIGHT.md#research-q01) 补可回查的策略结论和隔离恢复。

> **思考**：[Q02](../../plugins/mokuyoaxis--agent-guard/INSIGHT.md#research-q02) 缺守卫时宿主是否仍能执行？

> **建议**：[Q03](../../plugins/mokuyoaxis--agent-guard/INSIGHT.md#research-q03) 受覆盖操作可减少人工恢复时间。

[查看完整分析](../../plugins/mokuyoaxis--agent-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1129378320-root"></a>

## [AI Infrastructure Agent Skills](../../plugins/yzlnew--infra-skills/INSIGHT.md)

[![GitHub ★ 157](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=157&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yzlnew/infra-skills)

> **用途**：已有GPU/训练或技术表达经验的工程师，可按任务选Skill资源；本集合不提供统一DSH运行时或自动生产验收。

> **亮点**：[Q01](../../plugins/yzlnew--infra-skills/INSIGHT.md#research-q01) 将领域知识、示例、调试和具体产物路线组织成任务入口；[Q02](../../plugins/yzlnew--infra-skills/INSIGHT.md#research-q02) 存在输入校验与数值对照代码，不是纯文档列表，底层框架和公式归上游。

> **思考**：[Q02](../../plugins/yzlnew--infra-skills/INSIGHT.md#research-q02) 估算不等训练峰值，测试可能跳过且只覆盖样例；--json前仍打印加载文字会影响直接解析。 [Q03](../../plugins/yzlnew--infra-skills/INSIGHT.md#research-q03) 环境与版本负担、作者未严格校对警告，使集合不宜整包作生产默认。

> **建议**：[Q04](../../plugins/yzlnew--infra-skills/INSIGHT.md#research-q04) 提出每示例附输入、框架/硬件、执行状态与对照结果的最小复核记录，检验是否减少错误推广；现有测试不自动等于目标环境通过。

[查看完整分析](../../plugins/yzlnew--infra-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336031182-root"></a>

## [Almost Full Access](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Alnita-M/dsh-Almost_Full_Access) [![npm 30d 989](https://img.shields.io/static/v1?label=npm+30d&message=989&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-almost-full-access) [![最新发布 2026-10-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-almost-full-access)

> **用途**：希望减少工作区外可逆操作审批、仍确认危险命令的用户；作为安全权限用途，必须验证全部真实执行入口。它是原生DSH插件，但底层仍是完全访问预设。见[Q01](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md#research-q01)。

> **亮点**：确定性风险优先、无工具审查与可见审批/错误构成低中断的权限交互原型；但只对已覆盖路径成立，不能替代宿主统一授权。已有增量与归因见[Q01](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md#research-q01)、[Q02](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md#research-q02)。

> **思考**：完全访问前提下，缺会话/预设、未命名工具等条件可绕过门控；短哈希复用未绑定会话/cwd/脚本版本，审批端点也不独立绑定操作者。局部超时拒绝与随机ID不足以证明整体安全，见[Q02](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md#research-q02)、[Q03](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md#research-q03)。

> **建议**：先将真实执行边界、缺身份默认值与精确授权复用做成可否定的安全验收，再评是否需要跨组件上下文描述；账户、历史范围与凭据目的地必须分别约束。方案未实现/未执行，最小验证见[Q05](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md#research-q05)、[Q07](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/alnita-m--dsh-almost_full_access/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1195873793-root"></a>

## [ANOLISA](../../plugins/agentic-os-org--anolisa/INSIGHT.md)

[![GitHub ★ 650](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=650&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/agentic-os-org/ANOLISA)

> **用途**：维护 Agent 运行环境的开发者可保留原宿主，并按任务接入系统能力；本次具体检查 DSH 大工具输出的选择性压缩。

> **亮点**：[Q01](../../plugins/agentic-os-org--anolisa/INSIGHT.md#research-q01) 与 [Q02](../../plugins/agentic-os-org--anolisa/INSIGHT.md#research-q02) 支持将工具生命周期、来源分类和可恢复压缩接合的贡献；根项目负责系统能力组合，压缩器和宿主原能力归属分别保留。

> **思考**：[Q02](../../plugins/agentic-os-org--anolisa/INSIGHT.md#research-q02) 的格式与节省仲裁不能证明任务敏感信息保持，取回还依赖CLI与状态存续；[Q03](../../plugins/agentic-os-org--anolisa/INSIGHT.md#research-q03) 因而不能从压缩率推净费用，更不能从status推全栈安全或轨迹已工作。

> **建议**：[Q04](../../plugins/agentic-os-org--anolisa/INSIGHT.md#research-q04) 的任务字段与实际恢复探针回执是待验证增量；与已有仲裁对照，只有同时改善合格任务质量且总负担可接受才成立。

[查看完整分析](../../plugins/agentic-os-org--anolisa/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1269979871-dsh-plugins-ark-managed-agents"></a>

## [Ark Managed Agents](../../plugins/volcengine--ark-cli--dsh-plugins-ark-managed-agents/INSIGHT.md)

[![GitHub ★ 157](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=157&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/ark-cli) [![npm 30d 1,060](https://img.shields.io/static/v1?label=npm+30d&message=1%2C060&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@volcengine/ark-managed-agents) [![最新发布 2026-08-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@volcengine/ark-managed-agents)

> **用途**：团队希望从 DSH 委派需要方舟 AgentKit 的任务并取回产物。

> **亮点**：固定补丁将方舟包和 MCP 客户端并入 DSH profile。[Q01](../../plugins/volcengine--ark-cli--dsh-plugins-ark-managed-agents/INSIGHT.md#research-q01)

> **思考**：固定树缺运行实现；云任务重试、超时后状态和文件处理待核。[Q02](../../plugins/volcengine--ark-cli--dsh-plugins-ark-managed-agents/INSIGHT.md#research-q02) [Q03](../../plugins/volcengine--ark-cli--dsh-plugins-ark-managed-agents/INSIGHT.md#research-q03)

> **建议**：确认产物和任务 ID 可复查后，再验证减少手工往返的幅度。[Q04](../../plugins/volcengine--ark-cli--dsh-plugins-ark-managed-agents/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/volcengine--ark-cli--dsh-plugins-ark-managed-agents/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1269979871-dsh-plugins-ark-plan-api"></a>

## [Ark Plan API](../../plugins/volcengine--ark-cli--dsh-plugins-ark-plan-api/INSIGHT.md)

[![GitHub ★ 148](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=148&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/ark-cli) [![npm 30d 1,752](https://img.shields.io/static/v1?label=npm+30d&message=1%2C752&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@volcengine/ark-plan-api) [![最新发布 2026-08-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@volcengine/ark-plan-api)

> **用途**：已有方舟对应账号并要在 DSH 选择模型的开发者。

> **亮点**：[Q01](../../plugins/volcengine--ark-cli--dsh-plugins-ark-plan-api/INSIGHT.md#research-q01) 把不同方舟服务预置为独立路由。

> **思考**：[Q02](../../plugins/volcengine--ark-cli--dsh-plugins-ark-plan-api/INSIGHT.md#research-q02) 固定 checkout 缺载体，不能确认最终组合。

> **建议**：[Q04](../../plugins/volcengine--ark-cli--dsh-plugins-ark-plan-api/INSIGHT.md#research-q04) 在选择前展示地区和计费类别。

[查看完整分析](../../plugins/volcengine--ark-cli--dsh-plugins-ark-plan-api/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333144072-root"></a>

## [Awesome DSH Plugins](../../plugins/bruc3van--awesome-dsh-plugin/INSIGHT.md)

[![GitHub ★ 486](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=486&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bruc3van/awesome-dsh-plugin)

> **用途**：DSH用户需要从仓库线索找到一个任务相关候选安装目标。

> **亮点**：[Q01](../../plugins/bruc3van--awesome-dsh-plugin/INSIGHT.md#research-q01)、[Q02](../../plugins/bruc3van--awesome-dsh-plugin/INSIGHT.md#research-q02) 将候选身份/产物依据与宿主可读索引连接，减少目标解析与发布不一致。

> **思考**：[Q03](../../plugins/bruc3van--awesome-dsh-plugin/INSIGHT.md#research-q03) 入选编辑优先/Star混合，metadata核实非安全/实机/收益背书；顶限和缺mapping不等不适用。

> **建议**：[Q04](../../plugins/bruc3van--awesome-dsh-plugin/INSIGHT.md#research-q04) 决策处展示核验层级和入选原因，若不降误信或增加负担即否定。

[查看完整分析](../../plugins/bruc3van--awesome-dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333490005-root"></a>

## [Awesome DSH Plugins](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md)

[![GitHub ★ 73](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=73&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kejixiaoliang/awesome-dsh-plugins)

> **用途**：想发现DSH生态候选的读者需要分类入口。

> **亮点**：[Q01](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q01) [Q01](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q01) 集中分类、描述、安装文本和检索入口。

> **思考**：[Q03](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q03) [Q03](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q03) 仅格式/重复/链接检查，无目标版本或质量认证。

> **建议**：[Q05](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q05) [Q05](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md#research-q05) 检索便利是否减少时间需相同候选集验证。

[查看完整分析](../../plugins/kejixiaoliang--awesome-dsh-plugins/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1314587317-root"></a>

## [Axern](../../plugins/cofy-x--axern/INSIGHT.md)

[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cofy-x/axern)

> **用途**：Axern根组件是独立Agent执行基础设施，提供CLI、多语言SDK、控制服务、节点和gVisor运行时，没有DSH bundle/工具接线。根package是private的工作区管理入口，不能因为被插件列表收录就写成可直接安装的DSH插件。DSH接入需要另写适配器、映射会话/任务及权限，本版未见该原生入口。

> **亮点**：[Q01](../../plugins/cofy-x--axern/INSIGHT.md#research-q01)、[Q02](../../plugins/cofy-x--axern/INSIGHT.md#research-q02) 支持的设计增量是一条Environment/Run/Allocation控制链：准入同事务落资源与收敛意图，gateway精确Allocation访问，node独立有限租约fail-stop，清理屏障后释放。隔离继承gVisor，未声称新的内核防护或已获生产效果。

> **思考**：[Q03](../../plugins/cofy-x--axern/INSIGHT.md#research-q03) 持久控制元数据不能保住node丢盘后的workspace/输出，封存字节需期限内上层导出。超时/取消不证明工作负载已停，SDK close失败后本地ID已清，create响应丢失也无显式请求幂等key；跨租户、恢复与效果必须真实验收。

> **建议**：[Q05](../../plugins/cofy-x--axern/INSIGHT.md#research-q05) 给Agent适配器增加持久创建唯一键及分阶段取消/输出回执，以恢复未知提交并确认最终释放；相对labels/listRuns新增跨客户端重试唯一性。以提交丢响应、并发和重启故障验证，不建立第二套执行状态；未实现未验证。

[查看完整分析](../../plugins/cofy-x--axern/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333322877-root"></a>

## [billion-context-dsh](../../plugins/tyan66666--billion-context-dsh/INSIGHT.md)

[![GitHub ★ 168](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=168&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tyan66666/billion-context-dsh) [![npm 30d 7,845](https://img.shields.io/static/v1?label=npm+30d&message=7%2C845&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context-dsh) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context-dsh)

> **用途**：需要理解历史 DSH 长会话压缩行为的维护者。

> **亮点**：[Q01](../../plugins/tyan66666--billion-context-dsh/INSIGHT.md#research-q01) 将上游主动压缩移植到 DSH，并保留预设区别。

> **思考**：[Q02](../../plugins/tyan66666--billion-context-dsh/INSIGHT.md#research-q02) 持久进展才重试，但结果质量仍未知。[Q03](../../plugins/tyan66666--billion-context-dsh/INSIGHT.md#research-q03) 固定项目已停止维护。

> **建议**：[Q04](../../plugins/tyan66666--billion-context-dsh/INSIGHT.md#research-q04) 在同一任务衡量保真与净 token。

[查看完整分析](../../plugins/tyan66666--billion-context-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338641236-packages-bundle-blue"></a>

## [Blue 终端组合](../../plugins/dsh-blue--blue--packages-bundle-blue/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-blue/blue) [![npm 30d 965](https://img.shields.io/static/v1?label=npm+30d&message=965&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-blue/blue) [![最新发布 2026-08-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-blue/blue)

> **用途**：适合研究可扩展 DSH 终端或复盘如何接回同一原生会话的开发者。

> **亮点**：将终端显示与会话控制组合在普通 Cordis 服务图上，第三方可以复用与正式终端组件相同的面板接口。[Q01](../../plugins/dsh-blue--blue--packages-bundle-blue/INSIGHT.md#research-q01) [Q02](../../plugins/dsh-blue--blue--packages-bundle-blue/INSIGHT.md#research-q02)

> **思考**：终端请求依赖固定宿主和启动器，普通 Cordis 扩展并未增加独立的安全隔离。归档版本的发布和兼容也需重新审查。[Q02](../../plugins/dsh-blue--blue--packages-bundle-blue/INSIGHT.md#research-q02) [Q03](../../plugins/dsh-blue--blue--packages-bundle-blue/INSIGHT.md#research-q03)

> **建议**：为可见构建、注入、会话选择和退出分别出具可运行的兼容结果，可能帮助维护者缩小升级失败范围。[Q03](../../plugins/dsh-blue--blue--packages-bundle-blue/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/dsh-blue--blue--packages-bundle-blue/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-124882400-root"></a>

## [Browser4](../../plugins/platonai--browser4/INSIGHT.md)

[![GitHub ★ 1,171](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C171&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/platonai/Browser4)

> **用途**：面向需要多页面交互和结构提取的自动化开发者。

> **亮点**：[Q02](../../plugins/platonai--browser4/INSIGHT.md#research-q02) 组合 CLI、后端工具和不同会话所有权；不把底层浏览器或 CDP 视为原创。

> **思考**：[Q03](../../plugins/platonai--browser4/INSIGHT.md#research-q03) 本地会话状态不能证明网站操作未发生或自动幂等；[Q04](../../plugins/platonai--browser4/INSIGHT.md#research-q04) 远端和数据范围未测。

> **建议**：[Q05](../../plugins/platonai--browser4/INSIGHT.md#research-q05) 提议持久操作意图并在恢复前核对站点，需对照现有 stale 和 URL 检查。

[查看完整分析](../../plugins/platonai--browser4/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334862230-root"></a>

## [chicheng-gate](../../plugins/534119219--chicheng-gate/INSIGHT.md)

[![GitHub ★ 5](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/534119219/chicheng-gate)

> **用途**：目标是手机或公网远程访问完整 DSH；仅需局域网或单个只读页面时 SSH/VPN/官方远程方案暴露面更小。 详见[Q01](../../plugins/534119219--chicheng-gate/INSIGHT.md#research-q01)。

> **亮点**：把门禁、反代和隧道生命周期整合，降低远程接入步骤；同时也把宿主高权限能力置于新的网络边界。 详见[Q03](../../plugins/534119219--chicheng-gate/INSIGHT.md#research-q03)。

> **思考**：远端认证成功后近似完整控制；源码补丁随宿主升级易漂移，下载运行 frpc 又增加二进制供应链与公网攻击面。 详见[Q04](../../plugins/534119219--chicheng-gate/INSIGHT.md#research-q04)。

> **建议**：若改为 VPN 内访问、默认只读 RPC、设备绑定和可撤销短期令牌，可把风险从“完整公网暴露”降到可控远程入口。 详见[Q08](../../plugins/534119219--chicheng-gate/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/534119219--chicheng-gate/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1156882085-root"></a>

## [ClawMetry](../../plugins/vivekchand--clawmetry/INSIGHT.md)

[![GitHub ★ 436](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=436&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vivekchand/clawmetry)

> **用途**：ClawMetry是独立Python/Web观测基础设施，读取编码Agent既有会话文件/日志，在统一看板回放会话、工具与运行时暴露的token/cost，帮助开发者或多Agent操作者分辨长运行与疑似卡住。它不是安装进DSH的原生插件，不提供DSH推理loop。合格结果应是找到准确原始事件、标明缺字段并减少诊断误判；活动量、重复调用或看板亮起都不证明任务有业务进展。

> **亮点**：[Q01](../../plugins/vivekchand--clawmetry/INSIGHT.md#research-q01)、[Q02](../../plugins/vivekchand--clawmetry/INSIGHT.md#research-q02)支持统一adapter/capability和可定位轨迹视图，公开样例有文件到API实现；不能由32目录或开源协议推出DSH读取器已审/可用，暂无独立诊断收益。

> **思考**：[Q01](../../plugins/vivekchand--clawmetry/INSIGHT.md#research-q01)至[Q04](../../plugins/vivekchand--clawmetry/INSIGHT.md#research-q04)最影响DSH采用的是reader在闭源companion、核心解析/控制不可核；观测不等事前阻断，估算零不总能证明免费，本地无sync也有条件外发。不能把所有保证从共享看板泛化。

> **建议**：[Q05](../../plugins/vivekchand--clawmetry/INSIGHT.md#research-q05)提出未验证的结论级覆盖/反证卡，将源缺失、跳过、成本性质和控制边界绑定结论；同轨迹测误判/诊断耗时，无收益则放弃，不计已有贡献。

[查看完整分析](../../plugins/vivekchand--clawmetry/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333646693-root"></a>

## [Codex Connect](../../plugins/franksong2702--dsh-codex-connect/INSIGHT.md)

[![GitHub ★ 179](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=179&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/franksong2702/dsh-codex-connect) [![npm 30d 7,739](https://img.shields.io/static/v1?label=npm+30d&message=7%2C739&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-connect) [![最新发布 2026-10-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-connect)

> **用途**：需要在 DSH 会话中使用 Codex 模型并保留宿主工具流程的开发者。

> **亮点**：[Q01](../../plugins/franksong2702--dsh-codex-connect/INSIGHT.md#research-q01) 将 OAuth 模型纳入既有宿主模型选择和 Agent 流程。[Q02](../../plugins/franksong2702--dsh-codex-connect/INSIGHT.md#research-q02) 任务守卫单独限制指定宿主的自动化。

> **思考**：[Q02](../../plugins/franksong2702--dsh-codex-connect/INSIGHT.md#research-q02) 精确宿主矩阵、旧任务恢复和真实账号权限是三个验收范围。

> **建议**：[Q04](../../plugins/franksong2702--dsh-codex-connect/INSIGHT.md#research-q04) 将目录、包兼容与账户权限分开显示并验证是否减少误判。

[查看完整分析](../../plugins/franksong2702--dsh-codex-connect/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334118559-root"></a>

## [Command Code Provider](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md)

[![GitHub ★ 504](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=504&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Mars-Sea/dsh-commandcode-provider) [![npm 30d 14,069](https://img.shields.io/static/v1?label=npm+30d&message=14%2C069&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider)

> **用途**：有合法使用权且想从 DSH 选择 Command Code 模型的人。

> **亮点**：[Q01](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md#research-q01) 的稳定 ID 和新版显示消歧以及 [Q02](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md#research-q02) 的推理块异常检测提供具体入口收益。

> **思考**：[Q02](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md#research-q02) 和 [Q03](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md#research-q03) 的前置拒绝及协议兼容不能证明服务授权、实际地址、收费及重试上限。

> **建议**：[Q04](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md#research-q04) 假设用并列失败回执减少目录和输出错误归因。

[查看完整分析](../../plugins/mars-sea--dsh-commandcode-provider/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335001737-root"></a>

## [Cordis Rust](../../plugins/dshbox--cordis-rs/INSIGHT.md)

[![GitHub ★ 68](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=68&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dshbox/cordis-rs)

> **用途**：面向需要动态插件、依赖变化与确定性清理的 Rust 应用开发者，提供运行时基础设施；它不是现有 DSH 可直接加载的插件。

> **亮点**：相对手工异步装配，它把配置准备、生命周期准入、精确服务放置及资源清理绑定到有类型的运行时契约，并明确交付与终态屏障。概念继承Cordis体系，已有增量是Rust环境中的语义组织，不是新的Agent能力或已验证性能优势，见 [Q01](../../plugins/dshbox--cordis-rs/INSIGHT.md#research-q01)、[Q02](../../plugins/dshbox--cordis-rs/INSIGHT.md#research-q02)。

> **思考**：显式清理不等于自动关闭应用。丢弃Handle不会dispose，创建future仍存活但不poll会停住，真正drop才交接未交付创建的清理；已登记cleanup失败也不证明外部资源关闭。realm与Scope更不是恶意插件或租户安全边界，见 [Q03](../../plugins/dshbox--cordis-rs/INSIGHT.md#research-q03)。

> **建议**：应用层可尝试关联创建、交付及终态unlink轨迹，并以实际资源探针核验退出。用不poll、不同阶段drop、cleanup失败和依赖撤回样本比较错误终态解释与定位耗时；任何把Pending当Active或错误证明资源已关闭的轨迹都削弱假设。该方向未验证，见 [Q05](../../plugins/dshbox--cordis-rs/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/dshbox--cordis-rs/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1244140731-dsh-cue-omni-reader-guard"></a>

## [Cue Omni Reader Guard](../../plugins/sensedeal--cue-skills--dsh-cue-omni-reader-guard/INSIGHT.md)

[![GitHub ★ 6](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sensedeal/cue-skills) [![npm 30d 107](https://img.shields.io/static/v1?label=npm+30d&message=107&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cueai/dsh-omni-reader-guard) [![最新发布 2026-09-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cueai/dsh-omni-reader-guard)

> **用途**：维护 Omni Reader 的 DSH 管理员希望对模型解析调用实施可配置入口策略。

> **亮点**：[Q01](../../plugins/sensedeal--cue-skills--dsh-cue-omni-reader-guard/INSIGHT.md#research-q01) 把 URL 和本地源策略移入模型工具调用前，提供可配置的默认拒绝。

> **思考**：[Q02](../../plugins/sensedeal--cue-skills--dsh-cue-omni-reader-guard/INSIGHT.md#research-q02) 仅检查主机字符串和词法路径，另有 IPv6、通配域及根目录语义缺口。

> **建议**：[Q03](../../plugins/sensedeal--cue-skills--dsh-cue-omni-reader-guard/INSIGHT.md#research-q03) 对照 Guard 和下游目的地复核，测越界和误拒绝，效果不改善即退出。

[查看完整分析](../../plugins/sensedeal--cue-skills--dsh-cue-omni-reader-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333065091-root"></a>

## [DeepSeek Harness](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md)

[![GitHub ★ 273,708](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=273%2C708&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)

> **用途**：需要组装模型/工具/交互面的开发者，用一个脱敏只读任务核接线与故障，而非将宿主当第三方插件安装，见 [Q01](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md#research-q01)。

> **亮点**：将profile准入、作用域工具执行、审批/取消结果与会话耐久检查点组织为可扩展接缝，缺执行器/无审批渠道/flush失败都有真实拒绝路径，见 [Q02](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md#research-q02)至 [Q05](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md#research-q05)。

> **思考**：版本准入不是运行契约或权限验证；默认policy allow不等每动作人批，ABORTED不撤副作用，内存事件/工具结果不是外部效果与持久共同事务，见 [Q03](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md#research-q03)至 [Q05](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md#research-q05)。

> **建议**：升级时增加scope卸载/ask无渠道/已执行取消/落盘失败四接缝样本，与仅semver比较真实检出和维护负担；无净收益就放弃，见 [Q07](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/deepseek-ai--deepseek-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334726163-root"></a>

## [DeepSeek Harness Auth](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/taichuy/deepseek-harness-auth) [![npm 30d 1,236](https://img.shields.io/static/v1?label=npm+30d&message=1%2C236&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-harness-auth) [![最新发布 2026-10-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-harness-auth)

> **用途**：[Q01](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md#research-q01) 的自管管理员需要让授权操作者经同一登录入口使用已有实例。

> **亮点**：[Q01](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md#research-q01) 将本地账号代理接到宿主 Web，[Q02](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md#research-q02) 追到拒绝、会话及提供方修订。

> **思考**：[Q03](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md#research-q03) 的会话撤销在新请求上生效，不能用退出界面断言原有长连接回收。 [Q02](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md#research-q02) 的白名单放行也可管理白名单，需把网络范围视为安全设置权限。

> **建议**：[Q04](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md#research-q04) 提出部署前呈现监听和回收状态，若排查时间未减少或增加维护负担即退出。

[查看完整分析](../../plugins/taichuy--deepseek-harness-auth/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1290565606-apps-bcs-crates-plugins-deepseek-harness-channel-bcn"></a>

## [DeepSeek Harness Channel BCN](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md)

[![GitHub ★ 598](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=598&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/inclusionAI/Avernet) [![npm 30d 1,557](https://img.shields.io/static/v1?label=npm+30d&message=1%2C557&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@avernet-plugin/deepseek-harness-channel-bcn) [![最新发布 2026-10-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@avernet-plugin/deepseek-harness-channel-bcn)

> **用途**：DSH Agent 需要在授权 BCN 会话中接收消息与返回结果。

> **亮点**：[Q01](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md#research-q01) 集中 DSH 与 BCN 会话接线，[Q02](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md#research-q02) 将网络请求派发给 Agent 并发送事件。

> **思考**：[Q03](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md#research-q03) 内存缓冲有限，不能保证重启或断线无丢失；[Q04](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md#research-q04) 凭据和对端须独立管理。

> **建议**：[Q05](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md#research-q05) 假设双方确认的脱敏对账视图能减少断线误判；尚未验证。

[查看完整分析](../../plugins/inclusionai--avernet--apps-bcs-crates-plugins-deepseek-harness-channel-bcn/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1341972254-root"></a>

## [DeepSeek Harness Desktop](../../plugins/baihejiangnan--deepseek-harness-desktop/INSIGHT.md)

[![GitHub ★ 91](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=91&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/baihejiangnan/deepseek-harness-desktop)

> **用途**：需要分别维护实验与演示配置的DSH用户。

> **亮点**：[Q01](../../plugins/baihejiangnan--deepseek-harness-desktop/INSIGHT.md#research-q01) 将多实例数据目录和启动步骤接到桌面。

> **思考**：[Q02](../../plugins/baihejiangnan--deepseek-harness-desktop/INSIGHT.md#research-q02) 本机RPC与取消成功不能证明身份隔离或命令静止。

> **建议**：[Q04](../../plugins/baihejiangnan--deepseek-harness-desktop/INSIGHT.md#research-q04) 取消终结读回可能降低状态误判。

[查看完整分析](../../plugins/baihejiangnan--deepseek-harness-desktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333252932-root"></a>

## [DeepSeek Harness for fnOS](../../plugins/techysy--deepseek-harness-fnos/INSIGHT.md)

[![GitHub ★ 85](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=85&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/techysy/deepseek-harness-fnos)

> **用途**：自行维护NAS并希望常驻DSH的运维人员。

> **亮点**：[Q01](../../plugins/techysy--deepseek-harness-fnos/INSIGHT.md#research-q01) 集中fnOS部署与服务入口，Agent能力继承所用DSH。

> **思考**：[Q02](../../plugins/techysy--deepseek-harness-fnos/INSIGHT.md#research-q02) Host围栏不构成用户认证，直接端口与网关信任不同。[Q03](../../plugins/techysy--deepseek-harness-fnos/INSIGHT.md#research-q03)停止和卸载需独立读回。

> **建议**：[Q04](../../plugins/techysy--deepseek-harness-fnos/INSIGHT.md#research-q04) 敏感API验证真实身份与限制直接端口可作为待测方向。

[查看完整分析](../../plugins/techysy--deepseek-harness-fnos/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334747723-root"></a>

## [DeepSeek Harness Studio](../../plugins/fufankeji--deepseek-harness-studio/INSIGHT.md)

[![GitHub ★ 695](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=695&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fufankeji/deepseek-harness-studio)

> **用途**：DeepSeek Harness Studio是独立Electron客户端/宿主分发，不是可直接安装进原DSH的一项插件。它面向想从需求发现候选、看权限兼容、确认安装到生命周期维护都在图形界面完成的人。相对手工搜npm/GitHub、装包和排查profile，它把发现、确定版本检查、安装及恢复串起来；LLM、子Agent、Skill和多数核心工作流继承Harness，不能把整仓内置能力都算Studio原创。合格结果不是候选多或安装按钮变绿，而是用户选到匹配任务的包、准确版本被激活、出错能回到可解释的原状态且实际任务可完成。固定桌面包0.1.0-rc.19与上游版本分开，README的真实Electron验收属于作者报告，本轮未复现。

> **亮点**：[Q02](../../plugins/fufankeji--deepseek-harness-studio/INSIGHT.md#research-q02)、[Q03](../../plugins/fufankeji--deepseek-harness-studio/INSIGHT.md#research-q03)把自然语言候选、可信版本预检查、真实包验证和host重启后清单对照接成产品链；贡献在流程与证据交接，原代理能力继承Harness。

> **思考**：[Q03](../../plugins/fufankeji--deepseek-harness-studio/INSIGHT.md#research-q03)元数据可信、哈希一致、loader active都不证明业务功能或插件最小权限；恢复profile也不撤销外部写入。[Q02](../../plugins/fufankeji--deepseek-harness-studio/INSIGHT.md#research-q02)新会话和单一key检查仍有交接负担。

> **建议**：未验证方向是在已有候选检索和安装事务之后，增加用户任务的最小可撤销验收配方：说明输入样例、预期输出、必要权限和停止条件，安装成功后只在用户确认的隔离profile执行并回传可核对证据。推导来自推荐元数据与runtime激活不等于业务有效的缺口；它相对当前链新增的是需求到验证的交接，不是再次做目录、评分或安装按钮。配方会带来隔离环境、版本绑定和失败清理成本，不能自动执行陌生插件任意样例。先找五个真正需要选插件的用户，以目录推荐和有配方推荐比较选错率、首次合格任务时间与愿意继续比例；若配方只转移人工、测试不能代表任务或现有手工方案已足够，则否定独立机会。当前未实现且无付费意愿证据。 [Q05](../../plugins/fufankeji--deepseek-harness-studio/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/fufankeji--deepseek-harness-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333310793-root"></a>

## [DeepSeek Harness 桌面版](../../plugins/wess09--deepseekharnessdesktop/INSIGHT.md)

[![GitHub ★ 130](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=130&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wess09/DeepSeekHarnessDesktop)

> **用途**：希望从桌面启动 DSH Web 的开发者。

> **亮点**：[Q01](../../plugins/wess09--deepseekharnessdesktop/INSIGHT.md#research-q01) 整合运行时、服务启动和桌面窗口。

> **思考**：[Q02](../../plugins/wess09--deepseekharnessdesktop/INSIGHT.md#research-q02) 关闭和实际停止不同，探测也未验证服务归属。

> **建议**：[Q04](../../plugins/wess09--deepseekharnessdesktop/INSIGHT.md#research-q04) 让进程归属和退出动作可见。

[查看完整分析](../../plugins/wess09--deepseekharnessdesktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333277183-root"></a>

## [deepseek-harness-docker](../../plugins/runzhliu--deepseek-harness-docker/INSIGHT.md)

[![GitHub ★ 146](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=146&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/runzhliu/deepseek-harness-docker)

> **用途**：部署者要为 DSH 建立可启动、可备份的独立实例。

> **亮点**：[Q01](../../plugins/runzhliu--deepseek-harness-docker/INSIGHT.md#research-q01) 将发行物、浏览器和默认运行配置组装为可部署单元。

> **思考**：[Q02](../../plugins/runzhliu--deepseek-harness-docker/INSIGHT.md#research-q02) 健康探针不覆盖实际模型和会话，浏览器禁用自身沙箱，容器硬化不能证明租户隔离。

> **建议**：[Q03](../../plugins/runzhliu--deepseek-harness-docker/INSIGHT.md#research-q03) 增加鉴权后写读和恢复验收，对照探针误通过率。

[查看完整分析](../../plugins/runzhliu--deepseek-harness-docker/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342235893-root"></a>

## [distill-kura](../../plugins/lna-lab--distill-kura/INSIGHT.md)

[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lna-lab/distill-kura)

> **用途**：长期Agent日志维护者要跨会话找回有依据的事实/决定；先用脱敏副本核错记与召回，见 [Q01](../../plugins/lna-lab--distill-kura/INSIGHT.md#research-q01)。

> **亮点**：将来源分类和确定性表面检查接到草稿签名、规范写入恢复，再用整索引语义选择及明确不可达回退找记忆；根不是单独原生插件，见 [Q01](../../plugins/lna-lab--distill-kura/INSIGHT.md#research-q01)至 [Q04](../../plugins/lna-lab--distill-kura/INSIGHT.md#research-q04)。

> **思考**：引文出现不等于结论真实，store路由不等保密隔离；默认直接写、适配只读与服务策略分层，超时不撤销服务写，见 [Q02](../../plugins/lna-lab--distill-kura/INSIGHT.md#research-q02)、[Q03](../../plugins/lna-lab--distill-kura/INSIGHT.md#research-q03)、[Q05](../../plugins/lna-lab--distill-kura/INSIGHT.md#research-q05)。

> **建议**：未验证方向是绑定请求/store/manifest/revision的阶段收据，用三故障样本测误重试及判读负担，现有结果足够则放弃，见 [Q07](../../plugins/lna-lab--distill-kura/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/lna-lab--distill-kura/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338615988-root"></a>

## [DSH Agent Plugins Market](../../plugins/sivan757--dsh-agent-plugins-market/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Sivan757/dsh-agent-plugins-market) [![npm 30d 8,523](https://img.shields.io/static/v1?label=npm+30d&message=8%2C523&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-plugins-market) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-plugins-market)

> **用途**：授权维护者评估已有多类扩展能否作为套件在 DSH 管理

> **亮点**：根包导入 market-bundle。目录路由可调用安装、卸载或启用。宿主资源层还挂 provider，把所选套件资源接入 DSH，而不是只有页面链接。 见 [Q01](../../plugins/sivan757--dsh-agent-plugins-market/INSIGHT.md#research-q01)。

> **思考**：全局 provider 供应默认资源，另有 agent 级输出样式和角色挂接。MCP 健康检查被设计为进程层，服务重名由已知工具名称协作判断。不同运行域需要分别核查。 见 [Q02](../../plugins/sivan757--dsh-agent-plugins-market/INSIGHT.md#research-q02)。

> **建议**：按一次选择、来源证明和能否撤销对照 见 [Q04](../../plugins/sivan757--dsh-agent-plugins-market/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/sivan757--dsh-agent-plugins-market/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338409555-root"></a>

## [DSH Antigravity](../../plugins/lizhennet--dsh-antigravity/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LiZhenNet/dsh-antigravity) [![npm 30d 1,213](https://img.shields.io/static/v1?label=npm+30d&message=1%2C213&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-antigravity) [![最新发布 2026-09-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-antigravity)

> **用途**：已获有关服务授权的 DSH Web 用户，可以评估是否将模型选择和调用保留在 DSH 会话中。

> **亮点**：插件在 DSH 的请求链上加入登录、模型选择与 SSE 适配，让已授权环境的用户有机会在原会话中使用另一模型服务。[Q01](../../plugins/lizhennet--dsh-antigravity/INSIGHT.md#research-q01)

> **思考**：注册成功不保证实际账户可用。OAuth 接入为非官方，使用权限、回调范围、凭据管理与运行时模型回退都影响采用。[Q02](../../plugins/lizhennet--dsh-antigravity/INSIGHT.md#research-q02) [Q03](../../plugins/lizhennet--dsh-antigravity/INSIGHT.md#research-q03)

> **建议**：可给每轮请求保留去凭据的模型落点和回退原因，用模拟配额耗尽与 404 测试能否缩短诊断。[Q04](../../plugins/lizhennet--dsh-antigravity/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lizhennet--dsh-antigravity/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334373890-root"></a>

## [DSH Approve for Me](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/timeance/dsh-approve-for-me) [![npm 30d 1,104](https://img.shields.io/static/v1?label=npm+30d&message=1%2C104&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-approve-for-me) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-approve-for-me)

> **用途**：频繁处理 DSH 沙箱审批的开发者关心重复操作的判断成本，并需要把敏感或外部副作用留给人确认。[Q01](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md#research-q01)

> **亮点**：将一次权限申请与当前工具执行联系，条件不足时继续走原生审批。设置与复核执行分开管理。[Q02](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md#research-q02) [Q03](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md#research-q03)

> **思考**：命令匹配和显式许可均不能覆盖未知副作用。运行中设置、复核模型和旧宿主需要实际证据，不能从源码等级升级为安全验收。[Q02](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md#research-q02) [Q03](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md#research-q03)

> **建议**：待验证的审阅记录可显示适用范围和回落原因，比较能否减少用户误解审批状态及查证时间。[Q04](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/timeance--dsh-approve-for-me/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1413052822-root"></a>

## [DSH Armory](../../plugins/2026heshao--dsh-armory/INSIGHT.md)

[![GitHub ★ 149](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=149&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2026heshao/dsh-armory) [![npm 30d 9,452](https://img.shields.io/static/v1?label=npm+30d&message=9%2C452&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-armory) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-armory)

> **用途**：[Q01](../../plugins/2026heshao--dsh-armory/INSIGHT.md#research-q01) 多个项目复用已授权工具而不混用作用域。

> **亮点**：[Q01](../../plugins/2026heshao--dsh-armory/INSIGHT.md#research-q01) 在同一面板核配置和作用域连接。

> **思考**：[Q02](../../plugins/2026heshao--dsh-armory/INSIGHT.md#research-q02) 配置成功、真实工具出现及账目能否分别核对？

> **建议**：[Q03](../../plugins/2026heshao--dsh-armory/INSIGHT.md#research-q03) 关闭闲置工具可降低实际开销，但需保持任务成功。

[查看完整分析](../../plugins/2026heshao--dsh-armory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1439298434-root"></a>

## [DSH Auth Cookie Guard](../../plugins/jitianjiyan--dsh-auth-cookie-guard/INSIGHT.md)

[![GitHub ★ 47](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=47&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jitianjiyan/dsh-auth-cookie-guard) [![npm 30d 4,333](https://img.shields.io/static/v1?label=npm+30d&message=4%2C333&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-cookie-guard) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-cookie-guard)

> **用途**：仍在维护旧版 DSH 桌面 profile 的管理员，需要恢复或保持欢迎页登录，同时保留原有配置。

> **亮点**：在原 Profile 的本机监听器加了临时恢复与渐进清理入口，当前访问对应的启动 Cookie 保留。[Q01](../../plugins/jitianjiyan--dsh-auth-cookie-guard/INSIGHT.md#research-q01)[Q02](../../plugins/jitianjiyan--dsh-auth-cookie-guard/INSIGHT.md#research-q02)

> **思考**：依赖浏览器的旧启动 Cookie 顺序和命名；同站点较早窗口可能要重新登录，装载时还须已有监听器。[Q02](../../plugins/jitianjiyan--dsh-auth-cookie-guard/INSIGHT.md#research-q02)[Q03](../../plugins/jitianjiyan--dsh-auth-cookie-guard/INSIGHT.md#research-q03)

> **建议**：固定宿主版本核对与只读兼容检测可用于决定何时退出这个恢复层。[Q04](../../plugins/jitianjiyan--dsh-auth-cookie-guard/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/jitianjiyan--dsh-auth-cookie-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334007069-root"></a>

## [DSH Auth Gate](../../plugins/tecfancy--dsh-auth-gate/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TecFancy/dsh-auth-gate) [![npm 30d 6,055](https://img.shields.io/static/v1?label=npm+30d&message=6%2C055&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gate) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gate)

> **用途**：需要加强 DSH Web 访问授权的部署管理员

> **亮点**：为受管 DSH Web 部署挂载认证守卫和会话状态。 [Q01](../../plugins/tecfancy--dsh-auth-gate/INSIGHT.md#research-q01)

> **思考**：已经建立的连接状态需要另查。[Q02](../../plugins/tecfancy--dsh-auth-gate/INSIGHT.md#research-q02)

> **建议**：对照启停前的部署入口和审计记录。[Q03](../../plugins/tecfancy--dsh-auth-gate/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/tecfancy--dsh-auth-gate/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334058681-root"></a>

## [DSH Auto Approve](../../plugins/jiao-xxx--dsh-auto-approve/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jiao-XXX/dsh-auto-approve) [![npm 30d 1,775](https://img.shields.io/static/v1?label=npm+30d&message=1%2C775&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-approve) [![最新发布 2026-10-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-approve)

> **用途**：[Q01](../../plugins/jiao-xxx--dsh-auto-approve/INSIGHT.md#research-q01) 重复操作审批的治理边界

> **亮点**：[Q01](../../plugins/jiao-xxx--dsh-auto-approve/INSIGHT.md#research-q01) 部分操作由分类或会话记录代为一次判断

> **思考**：[Q02](../../plugins/jiao-xxx--dsh-auto-approve/INSIGHT.md#research-q02) 人工确认的职责与分类数据边界

> **建议**：[Q03](../../plugins/jiao-xxx--dsh-auto-approve/INSIGHT.md#research-q03) 重复确认可能减少，同时引入可归责的审计负担

[查看完整分析](../../plugins/jiao-xxx--dsh-auto-approve/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333963585-root"></a>

## [DSH Backup](../../plugins/xiaoyuyu6420--dsh-backup/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaoyuyu6420/dsh-backup) [![npm 30d 5,142](https://img.shields.io/static/v1?label=npm+30d&message=5%2C142&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiaoyuyu6420/dsh-backup) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiaoyuyu6420/dsh-backup)

> **用途**：迁移或升级前需要可核对的 DSH 数据副本，并验证恢复后的会话。

> **亮点**：[Q01](../../plugins/xiaoyuyu6420--dsh-backup/INSIGHT.md#research-q01) 和 [Q02](../../plugins/xiaoyuyu6420--dsh-backup/INSIGHT.md#research-q02) 将归档校验、预览和原目录保留组织成可核对的流程。

> **思考**：[Q03](../../plugins/xiaoyuyu6420--dsh-backup/INSIGHT.md#research-q03) 自动回滚覆盖解压失败路径；凭据恢复发生在之后，错误需先读回当前目录。

> **建议**：[Q05](../../plugins/xiaoyuyu6420--dsh-backup/INSIGHT.md#research-q05) 分阶段回执可能缩短中断后定位原件与决定恢复的时间。

[查看完整分析](../../plugins/xiaoyuyu6420--dsh-backup/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334193467-root"></a>

## [DSH Balance](../../plugins/crazywoola--dsh-balance/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/crazywoola/dsh-balance) [![npm 30d 2,731](https://img.shields.io/static/v1?label=npm+30d&message=2%2C731&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pinkbanana/dsh-balance) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pinkbanana/dsh-balance)

> **用途**：面向频繁多模型调用的 DSH 用户，查看余额与每个会话的参考用量。

> **亮点**：将认证的账户信息和本地会话摘要放进可回查界面，保留来源、币种和未计价原因，见 [Q01](../../plugins/crazywoola--dsh-balance/INSIGHT.md#research-q01)、[Q02](../../plugins/crazywoola--dsh-balance/INSIGHT.md#research-q02)。

> **思考**：缓存、历史读取和费率覆盖影响金额。按近期分桶样本模拟的下轮费用有额外假设，见 [Q02](../../plugins/crazywoola--dsh-balance/INSIGHT.md#research-q02)、[Q03](../../plugins/crazywoola--dsh-balance/INSIGHT.md#research-q03)。

> **建议**：把未计价原因和费率生效信息加入可追溯核对流程，验证可否减少把参考金额错当结算金额，见 [Q04](../../plugins/crazywoola--dsh-balance/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/crazywoola--dsh-balance/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337930857-root"></a>

## [DSH Bridge](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md)

[![GitHub ★ 258](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=258&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wenbin-wb/dsh-bridge) [![npm 30d 12,564](https://img.shields.io/static/v1?label=npm+30d&message=12%2C564&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenbin_wb/dsh-bridge) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenbin_wb/dsh-bridge)

> **用途**：已经在本机运行 DSH、离开电脑后仍需查看任务和批准的用户，可以从移动网页或 IM 接入。见 [Q01](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md#research-q01)。

> **亮点**：把手机入口接到实际 DSH 会话，在代理中处理两类本机签名 cookie，并在 IM 起轮时绑定发起人，普通网页审批仍留给宿主。见 [Q02](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md#research-q02)、[Q03](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md#research-q03)。

> **思考**：外部入口能访问不代表拓扑认证正确。会话取消、登出、IM 发送者和宿主任务结果都需要分别回读。见 [Q02](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md#research-q02)、[Q03](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md#research-q03)。

> **建议**：可保存实际入口、授权判定、批准归属和撤销回读的联合记录。若比人工日志更难定位问题，或无法更早发现漏验，则保留手工核验。见 [Q05](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/wenbin-wb--dsh-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339185691-root"></a>

## [DSH Capability Menu](../../plugins/pkufudawei--dsh-capability-menu/INSIGHT.md)

[![GitHub ★ 95](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=95&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PKUfudawei/dsh-capability-menu) [![npm 30d 2,976](https://img.shields.io/static/v1?label=npm+30d&message=2%2C976&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@daweifu/capability-menu) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@daweifu/capability-menu)

> **用途**：用户装有大量工具与技能。

> **亮点**：[Q01](../../plugins/pkufudawei--dsh-capability-menu/INSIGHT.md#research-q01) 在保留调用者上下文时按需呈现能力。

> **思考**：[Q03](../../plugins/pkufudawei--dsh-capability-menu/INSIGHT.md#research-q03) 需覆盖其他调用路径及检索额外成本。

> **建议**：[Q05](../../plugins/pkufudawei--dsh-capability-menu/INSIGHT.md#research-q05) 可降低提示负担而保持任务成功率。

[查看完整分析](../../plugins/pkufudawei--dsh-capability-menu/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334025844-root"></a>

## [DSH ChatGPT Subscription](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md)

[![GitHub ★ 114](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=114&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aa728848/dsh-chatgpt-subscription) [![npm 30d 31,777](https://img.shields.io/static/v1?label=npm+30d&message=31%2C777&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eddyskywalker/dsh-chatgpt-subscription) [![最新发布 2026-12-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eddyskywalker/dsh-chatgpt-subscription)

> **用途**：已有受支持服务账号的 DSH 用户可在一个设置页登记线路，在模型选择器切换模型，并检查账号和连接状态。

> **亮点**：两种 ChatGPT 线路各自维护账号、模型目录与失败处理，可以由同一界面切换。Codex 按已知套餐、未知用量和已有余额分层选路；API 线路在已产生流输出时停止自动换 Key。[Q01](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md#research-q01) [Q02](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md#research-q02)

> **思考**：界面上的启用、认证成功或剩余额度快照都不足以确认实际用量。已有余额可能用于后续请求，尤其需核对费用和上游服务的授权；账号退出仅处理对应本地对象。[Q02](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md#research-q02) [Q03](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md#research-q03) [Q04](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md#research-q04)

> **建议**：把实际线路、账户费用分层及读数时效一起展示，可能降低订阅与 API 的误选。用同一低额度任务比较选错率和实际账单，若仍误选或显示与账单长期不一致，则不能用这种提示推断费用风险降低。[Q07](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md#research-q07)

[查看完整分析](../../plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1374007757-plugins-dsh-codex-auth-plugin"></a>

## [DSH Codex Auth](../../plugins/fnosp--fnos-dsh--plugins-dsh-codex-auth-plugin/INSIGHT.md)

[![GitHub ★ 127](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=127&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 14,891](https://img.shields.io/static/v1?label=npm+30d&message=14%2C891&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-codex-auth) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-codex-auth)

> **用途**：[Q01](../../plugins/fnosp--fnos-dsh--plugins-dsh-codex-auth-plugin/INSIGHT.md#research-q01) 使用 DSH 模型页连接已获授权的 Codex 账号。

> **亮点**：[Q01](../../plugins/fnosp--fnos-dsh--plugins-dsh-codex-auth-plugin/INSIGHT.md#research-q01) 界面登录、状态同步及新增本地化。

> **思考**：[Q02](../../plugins/fnosp--fnos-dsh--plugins-dsh-codex-auth-plugin/INSIGHT.md#research-q02) 登出是否覆盖所有本地状态及服务侧授权？

> **建议**：[Q03](../../plugins/fnosp--fnos-dsh--plugins-dsh-codex-auth-plugin/INSIGHT.md#research-q03) 设置内管理可能减少手工配置切换。

[查看完整分析](../../plugins/fnosp--fnos-dsh--plugins-dsh-codex-auth-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333748978-root"></a>

## [DSH Codex Desktop](../../plugins/michengai--dsh-codex-desktop/INSIGHT.md)

[![GitHub ★ 127](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=127&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-codex-desktop)

> **用途**：希望在桌面工作台使用 DSH 会话与插件的开发者。

> **亮点**：[Q01](../../plugins/michengai--dsh-codex-desktop/INSIGHT.md#research-q01) 将本地宿主、桌面视图和首启插件准备接到同一入口。

> **思考**：[Q02](../../plugins/michengai--dsh-codex-desktop/INSIGHT.md#research-q02) 渲染层设置与插件运行权限需分别验证，重启条件也需要按实际包状态检查。

> **建议**：[Q04](../../plugins/michengai--dsh-codex-desktop/INSIGHT.md#research-q04) 迁移结果与复原入口可改善部分失败后的辨识。

[查看完整分析](../../plugins/michengai--dsh-codex-desktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333528857-root"></a>

## [DSH Codex 订阅适配器](../../plugins/wsl043--dsh-codex-subscription/INSIGHT.md)

[![GitHub ★ 582](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=582&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WSL043/dsh-codex-subscription) [![npm 30d 44,730](https://img.shields.io/static/v1?label=npm+30d&message=44%2C730&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-subscription) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-subscription)

> **用途**：已拥有符合使用条件的订阅者在 DSH 想从同一会话调用模型，并核对模型、配额与会话边界。

> **亮点**：[Q01](../../plugins/wsl043--dsh-codex-subscription/INSIGHT.md#research-q01) 在 DSH 宿主内维护订阅模型目录、路由与服务边界。

> **思考**：[Q02](../../plugins/wsl043--dsh-codex-subscription/INSIGHT.md#research-q02) 账户变更、配额错误和网页路由恢复涉及外部服务，当前记录不足以确认连续性。

> **建议**：[Q04](../../plugins/wsl043--dsh-codex-subscription/INSIGHT.md#research-q04) 保留单一界面的订阅查看可能减少人工判断次数，需在授权账户对照错误确认、取消和费用。

[查看完整分析](../../plugins/wsl043--dsh-codex-subscription/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1453189612-root"></a>

## [DSH Compaction Weave](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md)

[![GitHub ★ 115](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=115&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NightFrost42/dsh-compaction-weave) [![npm 30d 6,154](https://img.shields.io/static/v1?label=npm+30d&message=6%2C154&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-compaction-weave) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-compaction-weave)

> **用途**：工具输出和修改记录反复挤占 DSH 上下文的用户需要在接续时能核对原要求和结果。

> **亮点**：[Q01](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md#research-q01) 先折叠可回查的大输出以控制是否调用摘要，[Q02](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md#research-q02) 的检查点身份和 [Q03](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md#research-q03) 的持久提交留下可核对的状态。

> **思考**：[Q02](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md#research-q02) 的确定性约束检查不能保证所有细化意图均保留。[Q03](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md#research-q03) 的宿主事务兼容和失败恢复需验证选用环境。

> **建议**：[Q05](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md#research-q05) 提出一项待验证假设。先压输出再校验检查点，有机会减少长任务重找要求的时间，代价是归档与额外调试。

[查看完整分析](../../plugins/nightfrost42--dsh-compaction-weave/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1413949479-root"></a>

## [DSH Connect Qoder](../../plugins/dingminhua--dsh-connect-qoder/INSIGHT.md)

[![GitHub ★ 111](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=111&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-qoder) [![npm 30d 14,422](https://img.shields.io/static/v1?label=npm+30d&message=14%2C422&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dmh2002/dsh-connect-qoder) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dmh2002/dsh-connect-qoder)

> **用途**：[Q01](../../plugins/dingminhua--dsh-connect-qoder/INSIGHT.md#research-q01) 常用 DSH 并需按授权区域管理模型。

> **亮点**：[Q01](../../plugins/dingminhua--dsh-connect-qoder/INSIGHT.md#research-q01) 通过 DSH 查看区域目录及管理授权状态。

> **思考**：[Q02](../../plugins/dingminhua--dsh-connect-qoder/INSIGHT.md#research-q02) 导出、后台任务和退出涉及哪些状态？

> **建议**：[Q03](../../plugins/dingminhua--dsh-connect-qoder/INSIGHT.md#research-q03) 统一目录可减少跨区配置重复。

[查看完整分析](../../plugins/dingminhua--dsh-connect-qoder/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1349641014-root"></a>

## [DSH Connect WorkBuddy](../../plugins/dingminhua--dsh-connect-workbuddy/INSIGHT.md)

[![GitHub ★ 2,851](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C851&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-workbuddy) [![npm 30d 188,497](https://img.shields.io/static/v1?label=npm+30d&message=188%2C497&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy)

> **用途**：审核既有对话费用时，需要区分单轮读数和账户总额。[Q01](../../plugins/dingminhua--dsh-connect-workbuddy/INSIGHT.md#research-q01)

> **亮点**：会话内保留上报的积分，方便把部分费用变化对应到具体轮次。[Q01](../../plugins/dingminhua--dsh-connect-workbuddy/INSIGHT.md#research-q01)

> **思考**：辅助调用不在此列，零值提示还可能先于部分缺报说明显示。[Q02](../../plugins/dingminhua--dsh-connect-workbuddy/INSIGHT.md#research-q02)

> **建议**：可把未覆盖类型与缺报数并列，检验读者是否更少误判。[Q04](../../plugins/dingminhua--dsh-connect-workbuddy/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/dingminhua--dsh-connect-workbuddy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333235870-root"></a>

## [DSH Cost Meter](../../plugins/han-1413141--dsh-cost-meter/INSIGHT.md)

[![GitHub ★ 800](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=800&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Han-1413141/dsh-cost-meter) [![npm 30d 164,683](https://img.shields.io/static/v1?label=npm+30d&message=164%2C683&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cost-meter) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cost-meter)

> **用途**：使用多个模型和订阅渠道的开发者在周度复查时要解释日总账和会话明细的差额。

> **亮点**：对同一会话合成一次普通和一次嵌套的用量，外层负责归账，内层透传并告知已处理。[Q01](../../plugins/han-1413141--dsh-cost-meter/INSIGHT.md#research-q01)

> **思考**：本地补账按日期、模型和原会话日志筛选，已入账数据需吻合日志前缀；独立代理或搜索日志要求先另行同步。[Q02](../../plugins/han-1413141--dsh-cost-meter/INSIGHT.md#research-q02)

> **建议**：未验证假设：保留调用归因和缺失提示可减少解释差额的时间。[Q04](../../plugins/han-1413141--dsh-cost-meter/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/han-1413141--dsh-cost-meter/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336068061-root"></a>

## [DSH Crew](../../plugins/zseven-w--dsh-crew/INSIGHT.md)

[![GitHub ★ 192](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=192&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/dsh-crew) [![npm 30d 2,150](https://img.shields.io/static/v1?label=npm+30d&message=2%2C150&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-crew) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-crew)

> **用途**：这是原生DSH plugin，同时提供独立stdio MCP服务和外部编排器的角色/提示安装。任务是让已有Claude Code/Codex等编排器把自包含子任务交给DSH Agent并取回job结果，保留进度/令牌观测。参照是手工启动DSH会话、复制结果，或外部编排器原生子代理；本轮未比较任务质量、费用或吞吐。DSH提供模型、工具、preset和Session持久化，Crew新增跨入口分派、tier策略、job状态与安装桥，不能把DSH工具/模型能力算新发明。

> **亮点**：[Q01](../../plugins/zseven-w--dsh-crew/INSIGHT.md#research-q01)MCP与Hub桥把已有DSH Agent接入外部编排器，并增加tier策略和job观测，不把模型/工具继承能力归Crew。

> **思考**：[Q02](../../plugins/zseven-w--dsh-crew/INSIGHT.md#research-q02)Hub未消费origin/全局cwd锁，取消状态也可能被迟到完成覆盖，不能将局部守卫宣传为每次分派的安全保障。

> **建议**：[Q04](../../plugins/zseven-w--dsh-crew/INSIGHT.md#research-q04)Hub权威侧的执行归属与确认取消或能减少未知状态下重派，尚未实现和验证。

[查看完整分析](../../plugins/zseven-w--dsh-crew/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1364181676-root"></a>

## [DSH DeepSeek Web 模型适配](../../plugins/cv-superding--dsh-deepseek-web-login/INSIGHT.md)

[![GitHub ★ 384](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=384&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cv-superding/dsh-deepseek-web-login) [![npm 30d 9,088](https://img.shields.io/static/v1?label=npm+30d&message=9%2C088&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-web-login) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-web-login)

> **用途**：需要在 DSH 使用已授权模型的维护者

> **亮点**：将网页模型适配入口挂到 DSH。 [Q01](../../plugins/cv-superding--dsh-deepseek-web-login/INSIGHT.md#research-q01)

> **思考**：账务和部分输出不能由错误分类推断。[Q02](../../plugins/cv-superding--dsh-deepseek-web-login/INSIGHT.md#research-q02)

> **建议**：用模拟资源观测停止，按官方账务与留存核对。[Q03](../../plugins/cv-superding--dsh-deepseek-web-login/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/cv-superding--dsh-deepseek-web-login/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331608070-root"></a>

## [DSH Desktop](../../plugins/bruc3van--dsh-desktop/INSIGHT.md)

[![GitHub ★ 97](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=97&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bruc3van/dsh-desktop)

> **用途**：想统一管理桌面连接和运行时的 DSH 用户。

> **亮点**：[Q01](../../plugins/bruc3van--dsh-desktop/INSIGHT.md#research-q01) 希望用桌面窗口访问 DSH 的用户可在智能模式选择现有或内置运行时，也能指定自行部署的 Web 地址。manager 在同一代存在时返回其 ready，在 spawn 前建立运行时锁，再启动 child。相比终端手工启动，客户端统一发现和窗口入口。

> **思考**：[Q02](../../plugins/bruc3van--dsh-desktop/INSIGHT.md#research-q02) Electron 窗口启用 contextIsolation、sandbox 并关闭 Node。模型与工具执行仍依赖实际 DSH 部署，远端自定义地址认证需用户配置。默认共享和独立 home 有不同数据路径，切换不复制数据；运行时锁的进程存活与跨进程互斥仍需故障验证。

> **建议**：[Q04](../../plugins/bruc3van--dsh-desktop/INSIGHT.md#research-q04) 同时启动两个测试客户端，在锁写入、子进程落盘和退出阶段注入故障。以真正运行的 child 数量与 home 写入代为准，对照是否出现双写；若仅 UI 阻止而进程仍双开则改进锁协议。

[查看完整分析](../../plugins/bruc3van--dsh-desktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334496914-root"></a>

## [DSH Desktop](../../plugins/web-casa--deepseek-harness-desktop/INSIGHT.md)

[![GitHub ★ 128](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=128&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/web-casa/DeepSeek-Harness-Desktop)

> **用途**：希望用独立桌面应用管理 DSH 启动和插件的用户。

> **亮点**：[Q01](../../plugins/web-casa--deepseek-harness-desktop/INSIGHT.md#research-q01) 将固定运行时及其就绪状态接到桌面界面。

> **思考**：[Q02](../../plugins/web-casa--deepseek-harness-desktop/INSIGHT.md#research-q02) IPC 限制和宿主插件权限分开，卸载也有中间态。

> **建议**：[Q04](../../plugins/web-casa--deepseek-harness-desktop/INSIGHT.md#research-q04) 将包操作的中间状态明确展示。

[查看完整分析](../../plugins/web-casa--deepseek-harness-desktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335654115-root"></a>

## [DSH Desktop Hub](../../plugins/flashingchen--dsh-desktop-hub/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FlashingChen/dsh-desktop-hub)

> **用途**：本地DSH用户可在固定web profile下集中管理扩展，确认后操作并核对配置与实际运行状态。[Q01](../../plugins/flashingchen--dsh-desktop-hub/INSIGHT.md#research-q01)

> **亮点**：把扩展类型识别、配置转换、进度和确定终态放同一桌面流程，单文件备份与类型边界提供可查恢复入口；不是第三方代码安全背书。[Q01](../../plugins/flashingchen--dsh-desktop-hub/INSIGHT.md#research-q01)

> **思考**：patch原子替换不等于CLI、HMR和进程启动整体事务，取消请求也不等于进程已停；启动还会修复profile行，用户须核对副作用。[Q03](../../plugins/flashingchen--dsh-desktop-hub/INSIGHT.md#research-q03)

> **建议**：把配置提交、运行就绪和失败备份分别展示，可能减少把落盘当可用的误判；同加载失败轨迹比较误判与恢复时间，尚未验证。[Q04](../../plugins/flashingchen--dsh-desktop-hub/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/flashingchen--dsh-desktop-hub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1449986921-root"></a>

## [DSH Download Server](../../plugins/jestions-dev--dsh-download-server/INSIGHT.md)

[![GitHub ★ 342](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=342&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jestions-dev/dsh-download-server) [![npm 30d 2,641](https://img.shields.io/static/v1?label=npm+30d&message=2%2C641&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dl-server) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dl-server)

> **用途**：给需要反复获取较大资料且希望在 DSH 继续处理文件的操作者提供后台下载任务。

> **亮点**：让 DSH 能按任务号查一个持续运行的下载，不必将下载循环绑在当前回复；保存的状态也可在宿主重启时复核。[Q01](../../plugins/jestions-dev--dsh-download-server/INSIGHT.md#research-q01)

> **思考**：来源校验器缺失、单流回退、目标目录权限与真实文件完整性仍有边界。不要把队列状态当作结果可信。[Q02](../../plugins/jestions-dev--dsh-download-server/INSIGHT.md#research-q02)

> **建议**：把版本身份、传输完成和可信摘要验证各自呈现，可能减少错误使用已落盘而未核验的文件。[Q03](../../plugins/jestions-dev--dsh-download-server/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/jestions-dev--dsh-download-server/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336850842-root"></a>

## [DSH Ecosystem Spec](../../plugins/t-auto--dsh-ecosystem-spec/INSIGHT.md)

[![GitHub ★ 89](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=89&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/T-Auto/dsh-ecosystem-spec)

> **用途**：需要统一来源和兼容声明格式的插件及发行版维护者。

> **亮点**：[Q01](../../plugins/t-auto--dsh-ecosystem-spec/INSIGHT.md#research-q01) 为规范和实现提供结构化发现与检查。

> **思考**：[Q02](../../plugins/t-auto--dsh-ecosystem-spec/INSIGHT.md#research-q02) 结构检查与摘要内容验证、运行兼容各是独立证据。

> **建议**：[Q03](../../plugins/t-auto--dsh-ecosystem-spec/INSIGHT.md#research-q03) 真实摘要比对可能减少错误固定引用，收益未测。

[查看完整分析](../../plugins/t-auto--dsh-ecosystem-spec/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1438350341-root"></a>

## [DSH Enhance](../../plugins/wufeng0105--dsh-enhance/INSIGHT.md)

[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wufeng0105/dsh-enhance) [![npm 30d 557](https://img.shields.io/static/v1?label=npm+30d&message=557&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wufeng0105/dsh-enhance) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wufeng0105/dsh-enhance)

> **用途**：本人管理 DSH 工作区，想保持不同会话中的项目称呼和输出格式，同时确认原生审批仍有效。

> **亮点**：配置界面把本地提示、加载状态与已有宿主结合在同一处，便于检查文字生效。[Q01](../../plugins/wufeng0105--dsh-enhance/INSIGHT.md#research-q01)

> **思考**：提示和审批为独立作用域；停用界面无法证明已经写入的 Profile 变更会消失。[Q02](../../plugins/wufeng0105--dsh-enhance/INSIGHT.md#research-q02)[Q03](../../plugins/wufeng0105--dsh-enhance/INSIGHT.md#research-q03)

> **建议**：分别报告提示来源、宿主审批和重启待办，可能让维护者更准确理解自检结果。[Q04](../../plugins/wufeng0105--dsh-enhance/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/wufeng0105--dsh-enhance/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334709708-root"></a>

## [DSH Full Remote](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md)

[![GitHub ★ 51](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=51&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JUANWANG-BUAA/dsh-full-remote) [![npm 30d 1,064](https://img.shields.io/static/v1?label=npm+30d&message=1%2C064&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-full-remote) [![最新发布 2026-08-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-full-remote)

> **用途**：dsh-full-remote0.5.0是原生DSH反向代理/客户端插件，给手机或远程浏览器继续操作同一宿主Web，包括原先远程Host/Origin被拒的设置、凭据、目录等特权API，并提供跨会话审批/问答/计划评审控制台。目标是人在异地仍能辨认任务、正确答复并继续工作，不是新远端Agent执行引擎；任务执行/权限API仍由DSH承担。

> **亮点**：[Q01](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q01)解决远程特权403；[Q03](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q03)邀请/设备/撤销与持久失败门禁；[Q04](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q04)远程跨会话待答和不自动重放。

> **思考**：[Q02](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q02)设备即完整宿主信任而非租户分权；[Q03](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q03)默认不审批/邀请同IP重试和持久撤销需治理；[Q04](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q04)断线/停止不撤宿主已接副作用，基准非手机收益。

> **建议**：[Q05](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md#research-q05)任务级短期能力票据/越界拒绝/回执，故障和授权对照验净收益，未实现不加分。

[查看完整分析](../../plugins/juanwang-buaa--dsh-full-remote/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343028017-root"></a>

## [DSH Harbor](../../plugins/zseven-w--dsh-harbor/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/dsh-harbor) [![npm 30d 823](https://img.shields.io/static/v1?label=npm+30d&message=823&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-harbor) [![最新发布 2026-10-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-harbor)

> **用途**：维护多个 DSH profile、在升级前想解释安装声明与运行态差异的操作者。

> **亮点**：[Q01](../../plugins/zseven-w--dsh-harbor/INSIGHT.md#research-q01) 在同一报告结合清单、源码及当前运行态。[Q02](../../plugins/zseven-w--dsh-harbor/INSIGHT.md#research-q02) 保留未归属与同名冲突，作为人工复核线索。

> **思考**：[Q02](../../plugins/zseven-w--dsh-harbor/INSIGHT.md#research-q02) 声明键相合不足以证明实际定义者。[Q03](../../plugins/zseven-w--dsh-harbor/INSIGHT.md#research-q03) 升级预检与本地扫描有不同网络和执行边界。

> **建议**：[Q04](../../plugins/zseven-w--dsh-harbor/INSIGHT.md#research-q04) 匹配静态路径与独立注册来源，比较是否减少同名或动态注册造成的误判。

[查看完整分析](../../plugins/zseven-w--dsh-harbor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1355618827-packages-dshb"></a>

## [DSH HoneyBee / DSHB](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md)

[![npm 30d 1,500](https://img.shields.io/static/v1?label=npm+30d&message=1%2C500&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@artenx/dshb) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@artenx/dshb)

> **用途**：[Q01](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md#research-q01) 已有多节点开发环境的维护者希望统一操作入口，合格结果须明确目标并能解释中断后的远端状态。

> **亮点**：[Q01](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md#research-q01)、[Q02](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md#research-q02) 将工作区绑定统一用于文件/命令/终端，配合摘要和事件前缀校验的会话导入，属于可核查的组合设计，不证明远端隔离与恢复完成。

> **思考**：[Q01](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md#research-q01) 绑定读取异常变空并可回本机；[Q02](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md#research-q02) 普通SSH kill无终止动作、执行连接未接hostVerifier，上游认证被替代，透明便利必须先满足目标与中断可信。

> **建议**：[Q03](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md#research-q03) 未验证的显式执行凭据记录节点、绑定版本、路径与取消能力，将损坏绑定变拒绝态；用两端哨兵与中断矩阵对照，错误目标未减少或负担过高即否定。

[查看完整分析](../../plugins/artenx--dsh-honeybee--packages-dshb/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333084899-root"></a>

## [DSH Interconnect](../../plugins/chinesezjc--dsh-interconnect/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Chinesezjc/dsh-interconnect) [![npm 30d 1,396](https://img.shields.io/static/v1?label=npm+30d&message=1%2C396&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-interconnect) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-interconnect)

> **用途**：操作者需要在两个可信 DSH 实例之间传递任务说明并核对目标会话。

> **亮点**：[Q01](../../plugins/chinesezjc--dsh-interconnect/INSIGHT.md#research-q01) 与 [Q02](../../plugins/chinesezjc--dsh-interconnect/INSIGHT.md#research-q02) 将跨实例寻址、会话投递和结果回执组织到同一工具流。

> **思考**：[Q03](../../plugins/chinesezjc--dsh-interconnect/INSIGHT.md#research-q03) unreachable 可能是应答未到，不能证明接收端未处理。

> **建议**：[Q05](../../plugins/chinesezjc--dsh-interconnect/INSIGHT.md#research-q05) 持久任务回执可测试断线后能否区分已处理、未知和可重试。

[查看完整分析](../../plugins/chinesezjc--dsh-interconnect/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1345093340-root"></a>

## [DSH Kiro](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dat-lequoc/dsh-kiro)

> **用途**：已获服务许可、希望在原生 DSH 工作流中管理 Kiro 模型和账号的用户。

> **亮点**：[Q01](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md#research-q01) 将模型发现和账号配置放进宿主工作流，[Q02](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md#research-q02) 区分自管和独立凭据范围。

> **思考**：[Q02](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md#research-q02) 退出插件自管账号仍可能回落到独立缓存，[Q03](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md#research-q03) 的 Token 显示可能是近似估算。

> **建议**：[Q04](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md#research-q04) 建议将来源、能力及计量可靠性明确显示，测试是否减少误用和排查。

[查看完整分析](../../plugins/dat-lequoc--dsh-kiro/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1326942966-root"></a>

## [DSH LLM Fallbacks](../../plugins/omdsh-dev--dsh-llm-fallbacks/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-llm-fallbacks) [![npm 30d 11,102](https://img.shields.io/static/v1?label=npm+30d&message=11%2C102&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-fallbacks) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-fallbacks)

> **用途**：反复依赖外接模型执行只读任务，已为至少两个兼容模型明确输入权限。

> **亮点**：以命名虚拟路由表达可复用的备用策略，将是否已输出和可替代目标当成状态，见 [Q01](../../plugins/omdsh-dev--dsh-llm-fallbacks/INSIGHT.md#research-q01)、[Q02](../../plugins/omdsh-dev--dsh-llm-fallbacks/INSIGHT.md#research-q02)。

> **思考**：已有输出不能在当前调用内拼接另一个模型；备用调用还改变数据及账单的目的地边界，见 [Q02](../../plugins/omdsh-dev--dsh-llm-fallbacks/INSIGHT.md#research-q02)、[Q03](../../plugins/omdsh-dev--dsh-llm-fallbacks/INSIGHT.md#research-q03)。

> **建议**：给同一用户场景绑定数据级别与候选准入，比较成功完成、额外等待及误发送，见 [Q04](../../plugins/omdsh-dev--dsh-llm-fallbacks/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/omdsh-dev--dsh-llm-fallbacks/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333306299-root"></a>

## [DSH MCP Manager](../../plugins/hyqhyq3--dsh-mcp-manager/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyqhyq3/dsh-mcp-manager) [![npm 30d 1,105](https://img.shields.io/static/v1?label=npm+30d&message=1%2C105&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-manager) [![最新发布 2026-08-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-manager)

> **用途**：维护多套 MCP 服务的 DSH 用户可通过设置接入工具，按需控制工作区来源和模型看到的定义。

> **亮点**：在一个 Web 设置中维护 MCP 服务、OAuth 与工作区可见集，并在部分 native 路径延后工具 schema。[Q01](../../plugins/hyqhyq3--dsh-mcp-manager/INSIGHT.md#research-q01) [Q03](../../plugins/hyqhyq3--dsh-mcp-manager/INSIGHT.md#research-q03)

> **思考**：Agent scope 不约束底层 stdio 进程的 OS 权限。工具定义压缩还有 native/代码和模型路由条件，无法作为统一安全或成本保证。[Q02](../../plugins/hyqhyq3--dsh-mcp-manager/INSIGHT.md#research-q02) [Q03](../../plugins/hyqhyq3--dsh-mcp-manager/INSIGHT.md#research-q03)

> **建议**：大量工具的 native 场景中，按需查看完整定义可能减少有效调用的 schema 开销。用真实发送载荷、准确率和发现往返对照才能确认。[Q04](../../plugins/hyqhyq3--dsh-mcp-manager/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/hyqhyq3--dsh-mcp-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338080210-root"></a>

## [DSH MCP Manager](../../plugins/xxxyz--deepseekharness-mcp-manager/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager) [![npm 30d 2,516](https://img.shields.io/static/v1?label=npm+30d&message=2%2C516&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xxxyz/dsh-mcp-manager) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xxxyz/dsh-mcp-manager)

> **用途**：宿主维护者排查已获准的 MCP 服务配置和状态

> **亮点**：工具列出当前 profile 和只读配置层，把来源、启用状态、loader 及工具数量收在同一读数。异步运行状态和静态配置是两类信息。 见 [Q01](../../plugins/xxxyz--deepseekharness-mcp-manager/INSIGHT.md#research-q01)。

> **思考**：修改前再次检查归属，其他层或只读条目会返回错误。重启有单独操作，返回文本可附带警告。持久配置和服务健康需要分别回查。 见 [Q02](../../plugins/xxxyz--deepseekharness-mcp-manager/INSIGHT.md#research-q02)。

> **建议**：记录一项授权条目在两侧的来源和健康状态 见 [Q04](../../plugins/xxxyz--deepseekharness-mcp-manager/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/xxxyz--deepseekharness-mcp-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340387345-root"></a>

## [DSH MemOS Bridge](../../plugins/swd146296--dsh-memos-bridge/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Swd146296/dsh-memos-bridge)

> **用途**：[Q01](../../plugins/swd146296--dsh-memos-bridge/INSIGHT.md#research-q01) 从 DSH 复用已有 MemOS 记忆库

> **亮点**：[Q01](../../plugins/swd146296--dsh-memos-bridge/INSIGHT.md#research-q01) DSH 可以将记忆动作交给同一 MemOS 服务

> **思考**：[Q02](../../plugins/swd146296--dsh-memos-bridge/INSIGHT.md#research-q02) 连接、存储与模型网关各有独立失败和数据边界

> **建议**：[Q03](../../plugins/swd146296--dsh-memos-bridge/INSIGHT.md#research-q03) 已有后端的维护者可能减少切换界面

[查看完整分析](../../plugins/swd146296--dsh-memos-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334044795-root"></a>

## [DSH Net Proxy](../../plugins/mafeis--dsh-net-proxy/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mafeis/dsh-net-proxy) [![npm 30d 2,531](https://img.shields.io/static/v1?label=npm+30d&message=2%2C531&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-net-proxy) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-net-proxy)

> **用途**：[Q01](../../plugins/mafeis--dsh-net-proxy/INSIGHT.md#research-q01) 对已有正式代理的 DSH 网络做日常诊断

> **亮点**：[Q01](../../plugins/mafeis--dsh-net-proxy/INSIGHT.md#research-q01) 从同一入口看到宿主政策和流量反馈

> **思考**：[Q02](../../plugins/mafeis--dsh-net-proxy/INSIGHT.md#research-q02) 日志正文和卸载后的网络恢复

> **建议**：[Q03](../../plugins/mafeis--dsh-net-proxy/INSIGHT.md#research-q03) 故障诊断时间有可能缩短，前提是范围和权限可以核对

[查看完整分析](../../plugins/mafeis--dsh-net-proxy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336147683-root"></a>

## [DSH Observe](../../plugins/perrylink--dsh-observe/INSIGHT.md)

[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-observe) [![npm 30d 3,654](https://img.shields.io/static/v1?label=npm+30d&message=3%2C654&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-observe) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-observe)

> **用途**：需要在观测平台对 DSH 回合耗时、模型用量和工具错误进行关联定位的开发者。

> **亮点**：[Q01](../../plugins/perrylink--dsh-observe/INSIGHT.md#research-q01) 将宿主事件投影映射到现成观测端点。[Q03](../../plugins/perrylink--dsh-observe/INSIGHT.md#research-q03) 用后台批处理把导出故障与会话落盘解耦。

> **思考**：[Q02](../../plugins/perrylink--dsh-observe/INSIGHT.md#research-q02) 启用默认正文会包含模型上下文，脱敏存在范围；[Q03](../../plugins/perrylink--dsh-observe/INSIGHT.md#research-q03) 停采新记录不清空旧批次。

> **建议**：[Q04](../../plugins/perrylink--dsh-observe/INSIGHT.md#research-q04) 设想提供独立停止采集、停止出流及队列回执，测试能否改善状态判断。

[查看完整分析](../../plugins/perrylink--dsh-observe/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340244547-root"></a>

## [DSH Plugin Hub](../../plugins/dshplugin--dsh-plugin-hub/INSIGHT.md)

[![GitHub ★ 589](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=589&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dshplugin/dsh-plugin-hub) [![npm 30d 39,673](https://img.shields.io/static/v1?label=npm+30d&message=39%2C673&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin)

> **用途**：使用 DSH Web 设置的 Profile 维护者需要在同一处浏览候选、管理单个组件，并核对实际变更和宿主加载。

> **亮点**：设置界面组合目录、安装和失败追踪，可让维护者对已核实组件减少与命令行之间的切换。实际安装及加载能力来自宿主 CLI 和 loader。[Q01](../../plugins/dshplugin--dsh-plugin-hub/INSIGHT.md#research-q01)

> **思考**：目录映射和显式版本选择都可能落空后仍继续。后台还可能更改构建许可并重试。操作者应将来源核对、授权管理、取消请求和实际状态复核视作独立责任。[Q02](../../plugins/dshplugin--dsh-plugin-hub/INSIGHT.md#research-q02) [Q03](../../plugins/dshplugin--dsh-plugin-hub/INSIGHT.md#research-q03)

> **建议**：在变更前展示来源与许可差异，结束后保留实际版本和授权回执，可能减少事后手工排查。应从同一组受控变更的误判率与工时验证。[Q04](../../plugins/dshplugin--dsh-plugin-hub/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/dshplugin--dsh-plugin-hub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-packages-dsh-plugin-manager"></a>

## [DSH Plugin Manager](../../plugins/zhu1090093659--dsh-web--packages-dsh-plugin-manager/INSIGHT.md)

[![GitHub ★ 10,876](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C876&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 44,791](https://img.shields.io/static/v1?label=npm+30d&message=44%2C791&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager)

> **用途**：管理多份配置时，需要查清哪些依赖有版本差异。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-plugin-manager/INSIGHT.md#research-q01)

> **亮点**：将配置内版本与注册表清单集中比较，减少逐个切换页面的操作。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-plugin-manager/INSIGHT.md#research-q01)

> **思考**：查不到清单与版本相同都可能不出现在结果里，空列表不能证明全量一致。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-plugin-manager/INSIGHT.md#research-q01)

> **建议**：可把缺失与排除分开计数，检验是否减少漏判。[Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-plugin-manager/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/zhu1090093659--dsh-web--packages-dsh-plugin-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1323404274-root"></a>

## [DSH Plugin Radar](../../plugins/adamplatin123--dsh-plugin-radar/INSIGHT.md)

[![GitHub ★ 1,488](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C488&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AdamPlatin123/dsh-plugin-radar)

> **用途**：插件使用者需要发现候选，市场或社区维护者需要可处理的目录与状态。

> **亮点**：[Q01](../../plugins/adamplatin123--dsh-plugin-radar/INSIGHT.md#research-q01) 与 [Q02](../../plugins/adamplatin123--dsh-plugin-radar/INSIGHT.md#research-q02) 把历史快照和登记候选合并为统一目录，便于发现和接入；这不证明逐条状态当前正确。

> **思考**：[Q03](../../plugins/adamplatin123--dsh-plugin-radar/INSIGHT.md#research-q03) 公开状态缺逐条 commit、宿主环境和日志，私有测试生产者不可审计；历史 ok 不能当当前兼容或安全证明。

> **建议**：[Q05](../../plugins/adamplatin123--dsh-plugin-radar/INSIGHT.md#research-q05) 假设生产者提供逐条版本、环境与可核验日志元组可减少误分类；依赖私有生产者配合，尚未实现或验证。

[查看完整分析](../../plugins/adamplatin123--dsh-plugin-radar/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1345710688-packages-dsh-plugin-shop"></a>

## [DSH Plugin Shop](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md)

[![GitHub ★ 664](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=664&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LivXue/dsh-plugin-shop) [![npm 30d 5,635](https://img.shields.io/static/v1?label=npm+30d&message=5%2C635&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-shop) [![最新发布 2026-11-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-shop)

> **用途**：需要在同一 DSH profile 比较插件来源和安装状态的维护者，可以先在隔离环境用 Shop 浏览并核对候选。

> **亮点**：[Q01](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md#research-q01) 和 [Q02](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md#research-q02) 将目录与现有 profile 状态放进同一页面，宿主依据同名身份和版本构造安装 spec。

> **思考**：[Q02](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md#research-q02) 发现 Release 资产预检与包管理器下载之间可能出现差异。[Q03](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md#research-q03) 的安装回执也需要核查实际挂载。

> **建议**：[Q04](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md#research-q04) 建议让安装使用同一份校验后的不可变制品，验证能否减少错装并控制缓存与恢复成本。

[查看完整分析](../../plugins/livxue--dsh-plugin-shop--packages-dsh-plugin-shop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333295863-root"></a>

## [DSH Plugins Marketplace](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md)

[![GitHub ★ 197](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=197&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bradeGithub/DSH-Plugins-Marketplace) [![npm 30d 11,597](https://img.shields.io/static/v1?label=npm+30d&message=11%2C597&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace)

> **用途**：已有DSH用户在GUI发现和管理第三方能力；原GitHub手搜+官方安装器基线。合格结果需预期来源与权限、可局部卸载及加载效果，不是收录/安装记录。

> **亮点**：[Q01](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md#research-q01)与[Q02](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md#research-q02)把静态发现、异构安装材料/风险选择和profile管理集中GUI，减少手工识别分发形态。官方bundle拒绝不绕过与缓存来源核查是可追踪取舍，但第三方执行能力来自OS/宿主。

> **思考**：[Q02](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md#research-q02)multi-skill记录共享skillsDir而卸载递归删location，缺少逐Skill归属，可波及其他Skill；[Q03](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md#research-q03)仅本机/LAN控制非用户认证，确认不隔离代码，断线不取消。该缺陷限制正式安装/卸载推荐，不以安全扫描或数量抵消。

> **建议**：[Q04](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md#research-q04)逐文件/目录ownership与来源commit、hash/共享引用复核可能防旁删。可丢弃profile对照多包冲突/用户修改后卸载，旁删不降或误阻断过高则否定，未实现不计贡献。

[查看完整分析](../../plugins/bradegithub--dsh-plugins-marketplace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333579278-root"></a>

## [DSH Plugins Store](../../plugins/zasenjc--dsh-plugins-store/INSIGHT.md)

[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZASENJC/dsh-plugins-store)

> **用途**：用户需区分插件候选和有限环境验证。

> **亮点**：[Q01](../../plugins/zasenjc--dsh-plugins-store/INSIGHT.md#research-q01) 把可定位验证记录加入发现流程。

> **思考**：[Q03](../../plugins/zasenjc--dsh-plugins-store/INSIGHT.md#research-q03) 标签有版本与环境边界，loader只测apply初始化；[Q02](../../plugins/zasenjc--dsh-plugins-store/INSIGHT.md#research-q02) 清理失败不撤销verified。

> **建议**：[Q05](../../plugins/zasenjc--dsh-plugins-store/INSIGHT.md#research-q05) 完整报告可能降低筛选误判，尚需对照。

[查看完整分析](../../plugins/zasenjc--dsh-plugins-store/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1419341910-root"></a>

## [DSH Providers Hub](../../plugins/ijetli--dsh-providers-hub/INSIGHT.md)

[![GitHub ★ 206](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=206&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iJetLi/dsh-providers-hub) [![npm 30d 14,154](https://img.shields.io/static/v1?label=npm+30d&message=14%2C154&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-providers-hub) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-providers-hub)

> **用途**：已获供应商授权并需在同一 DSH 宿主查看多个模型的团队

> **亮点**：目录集中并按需要预热，输出状态独立处理。[Q01](../../plugins/ijetli--dsh-providers-hub/INSIGHT.md#research-q01) [Q02](../../plugins/ijetli--dsh-providers-hub/INSIGHT.md#research-q02)

> **思考**：目录、网关接受与提供方授权或用量不能互证。[Q03](../../plugins/ijetli--dsh-providers-hub/INSIGHT.md#research-q03)

> **建议**：按请求记录已见状态与用量可降低排障成本。[Q04](../../plugins/ijetli--dsh-providers-hub/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/ijetli--dsh-providers-hub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1446391705-root"></a>

## [DSH Purge Lite](../../plugins/nero0427--dsh-purge-lite/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nero0427/dsh-purge-lite) [![npm 30d 53,723](https://img.shields.io/static/v1?label=npm+30d&message=53%2C723&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-purge) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-purge)

> **用途**：管理员盘点已有环境并判断能否恢复。[Q01](../../plugins/nero0427--dsh-purge-lite/INSIGHT.md#research-q01)

> **亮点**：分列状态可帮助管理员确定待核实范围。[Q01](../../plugins/nero0427--dsh-purge-lite/INSIGHT.md#research-q01)

> **思考**：主恢复失败会提前返回，其他阶段错误可能仅记录后继续。[Q02](../../plugins/nero0427--dsh-purge-lite/INSIGHT.md#research-q02)

> **建议**：分阶段清单或能减少把停用误判成恢复的情况。[Q03](../../plugins/nero0427--dsh-purge-lite/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/nero0427--dsh-purge-lite/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1376861123-root"></a>

## [DSH Qoder Connect](../../plugins/masknull--dsh-qoder-connect/INSIGHT.md)

[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/masknull/dsh-qoder-connect) [![npm 30d 4,737](https://img.shields.io/static/v1?label=npm+30d&message=4%2C737&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qoder-connect) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qoder-connect)

> **用途**：面向已有自有Qoder账号、希望在DSH保留原生Agent循环的个人用户，提供双区域模型供应商接入与账号目录管理。

> **亮点**：它把双区域的凭证、模型目录和调用转换整合成DSH provider，并用账号/generation约束目录与探测结果落地；这比只填API地址更明确地组织身份和降级来源。该贡献不等于实时接口可用、模型能力增强或订阅收益保证，见 [Q01](../../plugins/masknull--dsh-qoder-connect/INSIGHT.md#research-q01)、[Q02](../../plugins/masknull--dsh-qoder-connect/INSIGHT.md#research-q02)。

> **思考**：当前账号卡片与正在执行请求可能不同步，清文件还可能重新启用env凭证。普通迭代错误已有错误帧，但shim在部分body I/O报错后补DONE的分支仍需完整性验证；正常封包、零成本元数据或本地abort都不能替代真实结果与额度核对，见 [Q03](../../plugins/masknull--dsh-qoder-connect/INSIGHT.md#research-q03)。

> **建议**：未来可为请求保留不含PAT的区域/账号指纹及配置代数，关联排队、接受、终态和用量未知，在切账号时显式标出旧身份请求。用慢目录、切卡、自愈、取消和部分流故障比较错归属与重复生成；泄露凭证或把abort当未扣费即否定相应保证。该方向未验证，见 [Q05](../../plugins/masknull--dsh-qoder-connect/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/masknull--dsh-qoder-connect/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334902330-packages-plugin"></a>

## [DSH Remote Plugin](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md)

[![GitHub ★ 73](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=73&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Blank-not-black/dsh-Remote) [![npm 30d 5,796](https://img.shields.io/static/v1?label=npm+30d&message=5%2C796&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote-plugin) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote-plugin)

> **用途**：DSH用户希望从手机继续会话并管理连接网关。

> **亮点**：[Q01](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q01) [Q01](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q01) 管理宿主接线和启动，不承担全部移动客户端能力。

> **思考**：[Q03](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q03) [Q03](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q03) 插件直连管理路由缺局部鉴权且state返回master token，外层保护需证实。

> **建议**：[Q05](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q05) [Q05](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md#research-q05) 若门禁和停机先通过，可再对照配置成本。

[查看完整分析](../../plugins/blank-not-black--dsh-remote--packages-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-packages-dsh-remote-web-ui"></a>

## [DSH Remote Web UI](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md)

[![GitHub ★ 10,524](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C524&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 96,751](https://img.shields.io/static/v1?label=npm+30d&message=96%2C751&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-remote-web-ui) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-remote-web-ui)

> **用途**：仍维护独立旧部署的管理员可在受控第二设备核对同一宿主会话及退出，合格结果包括凭据回收，不只是页面能打开。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q01) 限定退役与分发未知。

> **亮点**：[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q01) 与 [Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q04) 识别的增量是复用宿主Web界面，把第二设备配对、设备身份和独立代理接到一个侧栏工作流。该代理在设备校验后附内层凭据，贡献同时意味着完整控制授权责任。

> **思考**：[Q02](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q02) 的发码token可重复兑换，单设备撤销不能作废链接；[Q06](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q06) 不能确认存活连接立即退出。匿名路由只改变宿主外层要求，仍需逐类自有围栏，不能等同公开业务数据。

> **建议**：[Q07](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md#research-q07) 推导可核查的退出回执：分别列出token、设备、新握手和存活通道结果，比较能否减少临时授权回收的人工负担。若无法取得真实连接状态或核查成本不降，就否定推广。

[查看完整分析](../../plugins/zhu1090093659--dsh-web--packages-dsh-remote-web-ui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1387227102-root"></a>

## [DSH RotaKit](../../plugins/2861292267--dsh-official-workbuddy-credit-proxy/INSIGHT.md)

[![GitHub ★ 17](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=17&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2861292267/DSH-Official-WorkBuddy-Credit-Proxy) [![npm 30d 577](https://img.shields.io/static/v1?label=npm+30d&message=577&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rotakit) [![最新发布 2026-10-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rotakit)

> **用途**：供已登录本人账号的用户在兼容客户端复用调度与故障转移；合格结果须验证完整模型/工具任务。详见[Q01](../../plugins/2861292267--dsh-official-workbuddy-credit-proxy/INSIGHT.md#research-q01)。

> **亮点**：作者署名说明账号池、凭据解密与部分加固来自 MIT 上游；本项目可辨识增量是多协议同调度链、工具/流兼容投影和管理界面组合，仍需实际任务与上游差异对照。详见[Q01](../../plugins/2861292267--dsh-official-workbuddy-credit-proxy/INSIGHT.md#research-q01)。

> **思考**：input_image 被转成文本占位，数组工具输出只抽文本，工具声明只保留 function；HTTP 200 可伴随语义丢失。粘性键也由相同开头文本构成，TTL/容量与“永不失效”表述不一致。详见[Q03](../../plugins/2861292267--dsh-official-workbuddy-credit-proxy/INSIGHT.md#research-q03)。

> **建议**：未验证方向是能力协商并对不能保真的请求显式拒绝/标注降级，另为图像与自由格式工具补受测通路；用协议契约夹具测失真、误拒绝和延迟。详见[Q05](../../plugins/2861292267--dsh-official-workbuddy-credit-proxy/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/2861292267--dsh-official-workbuddy-credit-proxy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1347955066-root"></a>

## [DSH Save Token](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md)

[![GitHub ★ 68](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=68&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vibe-any/dsh-plugin-save-token) [![npm 30d 15,588](https://img.shields.io/static/v1?label=npm+30d&message=15%2C588&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-save-token) [![最新发布 2026-09-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-save-token)

> **用途**：面向冗长工具输出直接进入上下文的DSH任务，替换部分大文本并保留原件定位。[Q01](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md#research-q01) 说明read与嵌套工具绕过，写文件再精读未必受益。合格结果应是任务质量、全部调用成本和恢复负担共同可接受，不能只看单段字节。

> **亮点**：[Q01](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md#research-q01) 支持将结构化压缩、保存成功才替换、展开及真实usage观察组合进DSH工具流程；[Q02](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md#research-q02) 的原件路径仍为失败恢复提供依据。这是可解释的集成贡献。所谓无损和完整恢复有具体边界，[Q04](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md#research-q04) 的作者小样本全量r2总token反而增加，不能把局部字节减少升级为已兑现费用节省。

> **思考**：[Q02](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md#research-q02) 显示标量类型可丢、超长expand会截短且内存索引不跨重启；[Q03](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md#research-q03) 显示门控未覆盖追加notice后的最终文本，摘要相同也不等于全文相同。核心质疑是节省计数能否对应完整、正确且总成本较低的任务结果；当前代码与作者全量数据均不足以支持普遍“不损智能且省钱”。

> **建议**：[Q06](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md#research-q06) 提出未验证的最终消息恢复契约：对完整替换做真实token/字节门控、类型往返验证、原件可达检查及去重全文核对，并明确展开是否完整。以长locator、类型冲突、长原文、淘汰/重启和假摘要命中为最小反例集；仍需全任务账单和质量配对实验，任一不变量或总任务结果变差都削弱充分性。

[查看完整分析](../../plugins/vibe-any--dsh-plugin-save-token/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333954044-root"></a>

## [DSH Server Deployment](../../plugins/ankocd--dsh-server-deployment/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AnkoCD/dsh-server-deployment)

> **用途**：Linux 管理员需要让多个用户各自访问 DSH Web，并统一处理登录和文件交付。

> **亮点**：[Q01](../../plugins/ankocd--dsh-server-deployment/INSIGHT.md#research-q01) 和 [Q02](../../plugins/ankocd--dsh-server-deployment/INSIGHT.md#research-q02) 将多实例身份、代理和 OS 账号下的文件操作编排到一个门户。

> **思考**：[Q03](../../plugins/ankocd--dsh-server-deployment/INSIGHT.md#research-q03) 防火墙的自检只看链与挂钩，需要独立核对规则覆盖和真实访问。

> **建议**：[Q05](../../plugins/ankocd--dsh-server-deployment/INSIGHT.md#research-q05) 在发布前对账配置、监听和实际规则，可测试能否及早发现隔离漂移。

[查看完整分析](../../plugins/ankocd--dsh-server-deployment/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335631829-root"></a>

## [DSH Session Cost](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lzh3070/dsh-session-cost) [![npm 30d 1,564](https://img.shields.io/static/v1?label=npm+30d&message=1%2C564&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@phynez_1103/dsh-session-cost) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@phynez_1103/dsh-session-cost)

> **用途**：在 DSH Web 重复运行 DeepSeek 工程会话的开发者希望就地看一轮调用的大致消耗，再决定是否需要对账。[Q01](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md#research-q01)

> **亮点**：把历史会话用量按事件时间及型号套入分段价格，对当前会话保留缓存命中、未命中输入和输出口径。[Q01](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md#research-q01) [Q02](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md#research-q02)

> **思考**：缺日志和没有支出可能都显示为零，价格表未匹配时会回退通配档；账户余额来自配置账号而非已经核实的当前会话结算归属。[Q02](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md#research-q02) [Q03](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md#research-q03)

> **建议**：可验证的改进是显式展示价格版本、通配命中和跳过的日志数，看看能否减少把缺失或估价误报成账单的情况。[Q04](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lzh3070--dsh-session-cost/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333469830-root"></a>

## [DSH Skill Pack Security](../../plugins/perrylink--dsh-skill-pack-security/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-skill-pack-security)

> **用途**：[Q01](../../plugins/perrylink--dsh-skill-pack-security/INSIGHT.md#research-q01) 频繁人工审查即将采用的第三方扩展。

> **亮点**：[Q01](../../plugins/perrylink--dsh-skill-pack-security/INSIGHT.md#research-q01) 统一报告并给可跟进的技能线索。

> **思考**：[Q02](../../plugins/perrylink--dsh-skill-pack-security/INSIGHT.md#research-q02) 报告与宿主确实阻断安装之间还有何条件？

> **建议**：[Q03](../../plugins/perrylink--dsh-skill-pack-security/INSIGHT.md#research-q03) 报告或能减少机械整理时间。

[查看完整分析](../../plugins/perrylink--dsh-skill-pack-security/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334231497-root"></a>

## [DSH Skills MCP Manager](../../plugins/zebbkira--dsh-skills-mcp-manager/INSIGHT.md)

[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zebbkira/dsh-skills-mcp-manager) [![npm 30d 968](https://img.shields.io/static/v1?label=npm+30d&message=968&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zebbkira/dsh-skills-mcp-manager) [![最新发布 2026-08-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zebbkira/dsh-skills-mcp-manager)

> **用途**：[Q01](../../plugins/zebbkira--dsh-skills-mcp-manager/INSIGHT.md#research-q01) 本机维护多项已审查技能与 MCP。

> **亮点**：[Q01](../../plugins/zebbkira--dsh-skills-mcp-manager/INSIGHT.md#research-q01) 设置可观察连接，并释放停用服务。

> **思考**：[Q02](../../plugins/zebbkira--dsh-skills-mcp-manager/INSIGHT.md#research-q02) 管理路由、文件和持久配置怎样治理？

> **建议**：[Q03](../../plugins/zebbkira--dsh-skills-mcp-manager/INSIGHT.md#research-q03) 同一设置可缩短配置后核对。

[查看完整分析](../../plugins/zebbkira--dsh-skills-mcp-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-packages-dsh-ssh"></a>

## [DSH SSH](../../plugins/zhu1090093659--dsh-web--packages-dsh-ssh/INSIGHT.md)

[![GitHub ★ 10,876](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C876&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 54,361](https://img.shields.io/static/v1?label=npm+30d&message=54%2C361&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh)

> **用途**：交接多个项目时，维护者需要区分当前状态与缓存记录。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-ssh/INSIGHT.md#research-q01)

> **亮点**：项目与连接状态可在同一面板核对，读取失败仍保留上次项目线索。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-ssh/INSIGHT.md#research-q01)

> **思考**：旧项目仍可显示，不能据此认定远端可用。关掉提示也不会自动撤销全部服务。[Q02](../../plugins/zhu1090093659--dsh-web--packages-dsh-ssh/INSIGHT.md#research-q02) [Q03](../../plugins/zhu1090093659--dsh-web--packages-dsh-ssh/INSIGHT.md#research-q03)

> **建议**：可用脱敏样例验证同时显示最近成功时间和本次状态能否减少误判。[Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-ssh/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/zhu1090093659--dsh-web--packages-dsh-ssh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335161359-root"></a>

## [DSH SSH Ops](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md)

[![GitHub ★ 52](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=52&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/caoyiwei850/dsh-ssh-ops) [![npm 30d 5,005](https://img.shields.io/static/v1?label=npm+30d&message=5%2C005&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ssh-ops) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ssh-ops)

> **用途**：原生DSH Web双端插件dsh-ssh-ops0.4.4，让主对话驱动远端，同时人可在右侧真实终端接管，并含SFTP、隧道和数据库工具。目标是具体服务器上的诊断/变更及人可核结果，不是终端能打开。基线是SSH客户端+DB客户端与对话来回搬运，SSH加密、驱动和PTY是已有ssh2/DB能力，不是本插件发明。

> **亮点**：[Q01](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q01)人机共享运维上下文；[Q03](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q03)一次性连接+命令授权；[Q04](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q04)回收站与表隔离保护组合。

> **思考**：[Q03](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q03)共享活动目标/黑名单非幂等或沙箱，普通命令可重试；[Q04](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q04)“保护”仍能覆文件/改表名，取消/close不回滚；[Q05](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q05)本地核心工具不迁远端。

> **建议**：[Q06](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md#research-q06)目标/变更/结果不明与核验恢复回执，故障对照验证错主机/重复/恢复人工，不当当前能力。

[查看完整分析](../../plugins/caoyiwei850--dsh-ssh-ops/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336081431-root"></a>

## [DSH Standard](../../plugins/t-auto--dsh-std/INSIGHT.md)

[![GitHub ★ 160](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=160&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/T-Auto/dsh-std)

> **用途**：维护跨宿主扩展的开发者可评估声明协商。

> **亮点**：[Q01](../../plugins/t-auto--dsh-std/INSIGHT.md#research-q01) 把版本和能力要求变成可检查报告。

> **思考**：[Q03](../../plugins/t-auto--dsh-std/INSIGHT.md#research-q03) 兼容报告基于声明，不能代替真实运行。

> **建议**：[Q05](../../plugins/t-auto--dsh-std/INSIGHT.md#research-q05) 比较结构化报告的排障收益。

[查看完整分析](../../plugins/t-auto--dsh-std/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335651249-root"></a>

## [DSH UI Usage Billing](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md)

[![GitHub ★ 110](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=110&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenz1117/dsh-ui-usage-billing) [![npm 30d 15,568](https://img.shields.io/static/v1?label=npm+30d&message=15%2C568&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing)

> **用途**：定期按模型和日期对账的人可从日志聚合结果抽查用量，并按来源寻找不一致。见 [Q01](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md#research-q01)。

> **亮点**：相对单独查日志和价表，插件集中展示模型用量及估算成本。新版队列增加来源会话续跑与新建会话的降级条件。见 [Q01](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md#research-q01) 与 [Q02](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md#research-q02)。

> **思考**：估算与实际收款之间存在口径差。队列对到期、租约中断以及已提交任务保持可核对状态；人工重提仍需先确认原会话。见 [Q01](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md#research-q01) 与 [Q03](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md#research-q03)。

> **建议**：可为队列提交回执增加独立的用户操作号与宿主回执对照，比较中断后的人工核对正确率。若同一操作仍可形成多个任务，或阻止有意提交两项相同任务，则否证。见 [Q04](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/kenz1117--dsh-ui-usage-billing/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-packages-dsh-web-all"></a>

## [DSH Web All](../../plugins/zhu1090093659--dsh-web--packages-dsh-web-all/INSIGHT.md)

[![GitHub ★ 10,876](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C876&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 50,436](https://img.shields.io/static/v1?label=npm+30d&message=50%2C436&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all)

> **用途**：维护多套看板环境时，可集中核对主插件和扩展顺序。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-web-all/INSIGHT.md#research-q01)

> **亮点**：看板与提供方按顺序列入同一补丁，默认关闭的成员也能事先查到。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-web-all/INSIGHT.md#research-q01)

> **思考**：健康接口能正常返回并列出故障，空列表仍不能证明直挂成员的操作成功。[Q02](../../plugins/zhu1090093659--dsh-web--packages-dsh-web-all/INSIGHT.md#research-q02)

> **建议**：可对照带版本和任务读回的清单，检验能否减少故障误判。[Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-web-all/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/zhu1090093659--dsh-web--packages-dsh-web-all/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334309081-packages-dsh-web-ui-all"></a>

## [DSH Web UI All](../../plugins/captain1275--dsh-ui-web--packages-dsh-web-ui-all/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/CAPTAIN1275/dsh-ui-web) [![npm 30d 595](https://img.shields.io/static/v1?label=npm+30d&message=595&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@captain1275/dsh-web-ui-all) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@captain1275/dsh-web-ui-all)

> **用途**：需要批量部署一组网页组件的维护者。[Q01](../../plugins/captain1275--dsh-ui-web--packages-dsh-web-ui-all/INSIGHT.md#research-q01)

> **亮点**：同一清单区分依赖和直接挂载，便于核查整包范围。[Q01](../../plugins/captain1275--dsh-ui-web--packages-dsh-web-ui-all/INSIGHT.md#research-q01)

> **思考**：只改类名可能没有触发重标，退出也需检查页面残留。[Q02](../../plugins/captain1275--dsh-ui-web--packages-dsh-web-ui-all/INSIGHT.md#research-q02)

> **建议**：把布局和成员操作分开验收或能缩短排查时间。[Q03](../../plugins/captain1275--dsh-ui-web--packages-dsh-web-ui-all/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/captain1275--dsh-ui-web--packages-dsh-web-ui-all/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335248751-packages-dsh-web-ui-settings"></a>

## [DSH Web UI 设置（DamonKoy 分叉）](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DamonKoy/dsh-web-ui)

> **用途**：装有多个 Web UI 系列插件的 DSH Web 维护者，可以在设置页集中找到同系列配置和社区入口。

> **亮点**：[Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md#research-q01) 把其他插件贡献的设置表单放到同一位置。[Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md#research-q02) 优先选择可用的官方设置路径，需要时切换到宿主兼容桥并回读。

> **思考**：[Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md#research-q03) 的空或不可解析名单会回退到家族名单，空列表不能表示全关。[Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md#research-q02) 的密钥清除和复合值回执应独立确认。

> **建议**：[Q04](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md#research-q04) 提出区分缺省和空名单，显示生效命名空间及当前设置来源。对照是否减少误判和核对时间，决定是否增加这层界面。

[查看完整分析](../../plugins/damonkoy--dsh-web-ui--packages-dsh-web-ui-settings/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-root"></a>

## [DSH Web 根聚合载具](../../plugins/zhu1090093659--dsh-web/INSIGHT.md)

[![GitHub ★ 10,868](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C868&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web)

> **用途**：为同一 DSH Web profile 配置常用业务入口的维护人员。

> **亮点**：[Q01](../../plugins/zhu1090093659--dsh-web/INSIGHT.md#research-q01) 可从一个 Git 清单审阅兼容层与各业务插件实际挂载。

> **思考**：[Q02](../../plugins/zhu1090093659--dsh-web/INSIGHT.md#research-q02) 固定清单不锁定真实依赖解析；[Q03](../../plugins/zhu1090093659--dsh-web/INSIGHT.md#research-q03) 壳的状态范围有限。

> **建议**：[Q05](../../plugins/zhu1090093659--dsh-web/INSIGHT.md#research-q05) 验证并列显示实际加载行、解析版本和业务回执能否减少错误归因。

[查看完整分析](../../plugins/zhu1090093659--dsh-web/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334521013-root"></a>

## [DSH Web 登录网关](../../plugins/xbzbing--dsh-auth-gateway/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xbzbing/dsh-auth-gateway) [![npm 30d 2,327](https://img.shields.io/static/v1?label=npm+30d&message=2%2C327&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gateway) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gateway)

> **用途**：负责 DSH Web 部署的管理员

> **亮点**：组件为 DSH Web 增加登录和部署端的认证入口。 [Q01](../../plugins/xbzbing--dsh-auth-gateway/INSIGHT.md#research-q01)

> **思考**：撤权对活动访问与重启后的影响未知。[Q02](../../plugins/xbzbing--dsh-auth-gateway/INSIGHT.md#research-q02)

> **建议**：比正式部署基线，检查端口、认证与审计状态。[Q03](../../plugins/xbzbing--dsh-auth-gateway/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/xbzbing--dsh-auth-gateway/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333447648-root"></a>

## [DSH WebUI Market](../../plugins/sanqi-normal--dsh-webui-market-plugin/INSIGHT.md)

[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Sanqi-normal/dsh-webui-market-plugin) [![npm 30d 1,137](https://img.shields.io/static/v1?label=npm+30d&message=1%2C137&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@sanqi-normal/dsh-webui-market-plugin) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@sanqi-normal/dsh-webui-market-plugin)

> **用途**：用户希望从界面发现并安装插件。

> **亮点**：[Q01](../../plugins/sanqi-normal--dsh-webui-market-plugin/INSIGHT.md#research-q01) 将发现、进度及 profile 操作合并。

> **思考**：[Q03](../../plugins/sanqi-normal--dsh-webui-market-plugin/INSIGHT.md#research-q03) 试装执行代码且可能修改包管理规则。

> **建议**：[Q05](../../plugins/sanqi-normal--dsh-webui-market-plugin/INSIGHT.md#research-q05) 可减少命令切换并暴露部分安装故障。

[查看完整分析](../../plugins/sanqi-normal--dsh-webui-market-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1356951582-root"></a>

## [DSH XD Pool](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md)

[![GitHub ★ 690](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=690&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XDTrees/dsh-xdpool) [![npm 30d 20,139](https://img.shields.io/static/v1?label=npm+30d&message=20%2C139&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xdpool) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xdpool)

> **用途**：已有获准使用的模型账号的 DSH 操作者，可在当前设置页查看渠道、选路并核对用量状态。

> **亮点**：宿主模型与设置实际连通，并分开保留积分、Token、请求和自定义单位。切换 Magpie 前有配对与健康状态检查。[Q01](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md#research-q01) [Q02](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md#research-q02) [Q03](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md#research-q03)

> **思考**：模式切换返回值不能证明异步模型目录就绪。源账号与实际费用仍须核对，活动账号记录与密码备份是不同保护边界。[Q02](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md#research-q02) [Q04](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md#research-q04)

> **建议**：把单位、更新时间、账号归属和就绪状态同时可见，可能减少使用者将不同渠道余额误认成实际可花金额。就同一授权任务核对误判和真实账单。[Q05](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/xdtrees--dsh-xdpool/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366979533-root"></a>

## [DSH 插件工具管理](../../plugins/ouli-1242--dsh-plugin-tool-management/INSIGHT.md)

[![GitHub ★ 63](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=63&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ouli-1242/dsh-plugin-tool-management) [![npm 30d 8,153](https://img.shields.io/static/v1?label=npm+30d&message=8%2C153&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-tool-management) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-tool-management)

> **用途**：授权维护者比较两个无业务负载会话中的工具配置。

> **亮点**：把已注册条目与自主记忆派生项分开展示，便于辨别计数和配置来源，见 [Q01](../../plugins/ouli-1242--dsh-plugin-tool-management/INSIGHT.md#research-q01)。

> **思考**：手工表只修改已注册可编辑项，作用域和宿主权限仍分别核对，见 [Q02](../../plugins/ouli-1242--dsh-plugin-tool-management/INSIGHT.md#research-q02)、[Q03](../../plugins/ouli-1242--dsh-plugin-tool-management/INSIGHT.md#research-q03)。

> **建议**：若能分别证明视图、实际派发和恢复状态一致，才考虑替代现有人工检查，见 [Q05](../../plugins/ouli-1242--dsh-plugin-tool-management/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/ouli-1242--dsh-plugin-tool-management/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333807290-root"></a>

## [DSH 插件市场](../../plugins/dsh-market--dsh-market/INSIGHT.md)

[![GitHub ★ 15,225](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15%2C225&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-market/dsh-market) [![npm 30d 1,128,364](https://img.shields.io/static/v1?label=npm+30d&message=1%2C128%2C364&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket) [![最新发布 2026-12-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)

> **用途**：维护多个社区插件的 DSH 管理者，需要在包变更前后核对候选来源、目标 profile 及激活结果。[Q01](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q01)

> **亮点**：[Q03](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q03) 所示的 Desktop 子包处理能保留选择的分支及组件路径，并在宿主称已装时回查真正的依赖身份。[Q04](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q04) 核对了回执、配置组合和恢复信号的不同含义，便于管理者定位写入停在哪一步。 对聊天中的安装提议，市场还能重新查目录再提交安装，省去手工复制地址的步骤。[Q02](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q02)

> **思考**：[Q02](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q02) 的卡片只确认目录命中，运行效果仍要另验。Desktop 移除后重装可能中断，等待截止时写入也可能仍在进行。[Q03](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q03) [Q04](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q04) 备份恢复会合并依赖并保留组织指定版本，无法保证还原原环境。[Q05](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q05)

> **建议**：[Q04](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q04) 的回执与激活分层提示一个待验证方向。把目标来源、宿主写入回执和重启后的功能核验保存在同一记录，或能减少无回执时的误重试。按 [Q06](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q06) 用同一制品比较正常和无回执路径，若状态仍难区分或核验增加耗时则放弃该假设。

[查看完整分析](../../plugins/dsh-market--dsh-market/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333964468-root"></a>

## [DSH 插件订阅服务](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md)

[![GitHub ★ 668](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=668&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/V1ki/dsh-plugin-subscriptions) [![npm 30d 20,211](https://img.shields.io/static/v1?label=npm+30d&message=20%2C211&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subscriptions) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subscriptions)

> **用途**：已有供应商授权的 DSH 用户可在同一设置里核对一个线路的账户、模型和用量覆盖。

> **亮点**：宿主提供统一账号与模型入口，新 Google AI Ultra 走独立适配器；图文请求与历史用量保持不同处理边界。[Q01](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md#research-q01) [Q02](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md#research-q02) [Q03](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md#research-q03)

> **思考**：未出流不能证明服务端未运行。新 Google 线路未进入用量看板，本地统计只适合查看已跟踪范围。[Q02](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md#research-q02) [Q03](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md#research-q03)

> **建议**：在确认请求前并列展示资料接收对象和统计范围，可能减少同名模型造成的错选；以实际账单、账户识别与核对人工做对照。[Q05](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/v1ki--dsh-plugin-subscriptions/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334268109-root"></a>

## [DSH 用量与消耗](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/feiyang-dev/dsh-usage-plugin) [![npm 30d 1,927](https://img.shields.io/static/v1?label=npm+30d&message=1%2C927&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@feiyang666/dsh-usage-plugin) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@feiyang666/dsh-usage-plugin)

> **用途**：面向反复在 DSH 调用模型、需要按会话核对 token 与费用估算的用户。见 [Q01](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md#research-q01)。

> **亮点**：把宿主用量事件、计价时点和冻结单价保存在同一记录，并提供可导出的本机历史。见 [Q01](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md#research-q01)、[Q02](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md#research-q02)、[Q04](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md#research-q04)。

> **思考**：缺少映射的调用会显示零金额，旧记录也可能采用当前规则。余额与用量估算需分别核对，正式结算仍看账单。见 [Q02](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md#research-q02)、[Q03](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md#research-q03)。

> **建议**：可在费用旁增加映射、采集范围和价格版本提示。对照未降低误判时，回到按账单逐项确认。见 [Q05](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/feiyang-dev--dsh-usage-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1445321770-root"></a>

## [DSH 计费统计](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md)

[![GitHub ★ 101](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=101&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SuLiuCanYing/dsh-billing-statistics) [![npm 30d 1,442](https://img.shields.io/static/v1?label=npm+30d&message=1%2C442&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-billing-statistics) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-billing-statistics)

> **用途**：希望按平台和模型排查 DSH 本机使用量与费用波动的人，可利用小时和月汇总定位差距，再回到实际平台账单。

> **亮点**：[Q01](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md#research-q01) 和 [Q02](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md#research-q02) 支持的贡献是组合 DSH 流级用量、实际模型和价格来源，提供可按同一日及平台复核的变化线索。

> **思考**：[Q01](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md#research-q01) 和 [Q03](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md#research-q03) 显示缺失 usage 会归零、多实例合并可少计，而历史费用还会按可用规则重算。对齐时要先限定调用范围和费率口径。

> **建议**：[Q05](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md#research-q05) 提出让缺失 usage 与未定价的计量覆盖随账本和报表一起出现，用四类回执验证能否减少零额误读。

[查看完整分析](../../plugins/suliucanying--dsh-billing-statistics/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334109809-root"></a>

## [dsh-agy](../../plugins/chaos-03x--dsh-agy/INSIGHT.md)

[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chaos-03x/dsh-agy) [![npm 30d 1,799](https://img.shields.io/static/v1?label=npm+30d&message=1%2C799&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy) [![最新发布 2026-10-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy)

> **用途**：面向已有可访问Antigravity账号的DSH技术用户，把模型请求、OAuth账号与额度状态接入同一宿主界面，另可用CLI管理账号。[Q01](../../plugins/chaos-03x--dsh-agy/INSIGHT.md#research-q01)

> **亮点**：可核查的贡献是将OAuth账号池、模型请求适配、流式交付边界和宿主错误语义接到DSH，并以同一runtime连接管理面与调用面。成熟OAuth/加密和外部模型能力不应算作插件原创；自动轮换指后续账号选择，不等于所有请求内部无缝恢复。[Q01](../../plugins/chaos-03x--dsh-agy/INSIGHT.md#research-q01) [Q03](../../plugins/chaos-03x--dsh-agy/INSIGHT.md#research-q03)

> **思考**：最关键的限制是本地可见调用不等于远端执行事实。端点fallback与内部重采样使一个DSH调用可能包含多次请求，取消或未交付文本不证明服务端未处理；配额缓存和有限缓冲账本也不提供实时账单。账号凭据、接口兼容和恢复判断仍由用户承担，当前不能承诺稳定、省额度或安全重试。[Q02](../../plugins/chaos-03x--dsh-agy/INSIGHT.md#research-q02) [Q03](../../plugins/chaos-03x--dsh-agy/INSIGHT.md#research-q03) [Q04](../../plugins/chaos-03x--dsh-agy/INSIGHT.md#research-q04)

> **建议**：可研究无凭据/正文的分层尝试记录，关联逻辑调用、sendAttempt、各端点尝试及已交付/结果未知状态。以端点拒绝、发出后断连、工具语法失败和首次文本后断流对照操作判断与错误重发；若仍把未知写成未执行或记录负担抵消改善，则否定该方向。它不是已有能力，也不能提供远端幂等保证。[Q05](../../plugins/chaos-03x--dsh-agy/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/chaos-03x--dsh-agy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366089972-workspace-plugins-dsh-anatomy-panel"></a>

## [dsh-anatomy-panel](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-anatomy-panel/INSIGHT.md)

[![GitHub ★ 17](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=17&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1420079678-ctrl/agent-body)

> **用途**：供已安装 dsh-organism 的本地开发者观察体征与调用，需对照原始事件和来源状态。详见[Q01](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-anatomy-panel/INSIGHT.md#research-q01)。

> **亮点**：把 dsh-organism 的分散文件映射成同源可视化页面，使开发期观察更直观；体征生成与事件采集不是本组件贡献。详见[Q01](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-anatomy-panel/INSIGHT.md#research-q01)。

> **思考**：脉冲和器官等运行时字段进入 innerHTML 未转义；部分文件损坏仍返回 200 且面板可显示零/空。真实风险取决于上游字段可控性和宿主访问控制。详见[Q02](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-anatomy-panel/INSIGHT.md#research-q02)、[Q03](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-anatomy-panel/INSIGHT.md#research-q03)。

> **建议**：未验证方向是逐源 freshness/解析状态、文本安全渲染及明确路由认证边界，用恶意字段、丢源和多标签页夹具核结果与性能。详见[Q05](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-anatomy-panel/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-anatomy-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1346196699-root"></a>

## [dsh-api-dashboard](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md)

[![GitHub ★ 17](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=17&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/133563825as-ai/dsh-api-dashboard) [![npm 30d 4,117](https://img.shields.io/static/v1?label=npm+30d&message=4%2C117&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-api-dashboard) [![最新发布 2026-10-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-api-dashboard)

> **用途**：多API平台用户希望在DSH工作流内看到余额线索和会话成本量级。详见[Q01](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md#research-q01)。

> **亮点**：把多平台余额、usage/子代理成本与GUI提示联结，减少控制台切换和人工汇算。详见[Q01](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md#research-q01)。

> **思考**：部分价格未核官方、未知模型走默认价；自定义端点携Key、状态明文存Key与删拷自更新扩大信任和恢复面。详见[Q03](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md#research-q03)。

> **建议**：可研究绑定价格版本/档位/usage来源的估算收据与明确缺价，让余额/配额/成本单位分离并按账单对照。当前未验证。详见[Q06](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333918421-root"></a>

## [dsh-approval-gate](../../plugins/moon09300731--dsh-approval-gate/INSIGHT.md)

[![GitHub ★ 110](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=110&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/moon09300731/dsh-approval-gate) [![npm 30d 3,936](https://img.shields.io/static/v1?label=npm+30d&message=3%2C936&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-approval-gate) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-approval-gate)

> **用途**：经常处理沙箱越界审批的用户希望减少重复确认。

> **亮点**：[Q01](../../plugins/moon09300731--dsh-approval-gate/INSIGHT.md#research-q01) 对专用预设加入规则和模型分流。

> **思考**：[Q02](../../plugins/moon09300731--dsh-approval-gate/INSIGHT.md#research-q02) SAFE 子串可放行 UNSAFE，且撤销仅投递指令。

> **建议**：[Q03](../../plugins/moon09300731--dsh-approval-gate/INSIGHT.md#research-q03) 比较严格协议和当前解析的误放行与等待。

[查看完整分析](../../plugins/moon09300731--dsh-approval-gate/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333722443-root"></a>

## [dsh-AuthInOne](../../plugins/stormycry-cryp--dsh-authinone/INSIGHT.md)

[![GitHub ★ 102](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=102&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Stormycry-cryp/dsh-AuthInOne)

> **用途**：用户管理多种模型账号与 API Provider，需要集中查看。

> **亮点**：[Q01](../../plugins/stormycry-cryp--dsh-authinone/INSIGHT.md#research-q01) 把账号状态与模型使用放进同一界面。

> **思考**：[Q02](../../plugins/stormycry-cryp--dsh-authinone/INSIGHT.md#research-q02) 精确 Host 依赖和提供商确认边界限制真实可用性。

> **建议**：[Q03](../../plugins/stormycry-cryp--dsh-authinone/INSIGHT.md#research-q03) 单 Provider 对照配置和核账工时。

[查看完整分析](../../plugins/stormycry-cryp--dsh-authinone/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333939283-root"></a>

## [dsh-auto-mode](../../plugins/nanmicoder--dsh-auto-mode/INSIGHT.md)

[![GitHub ★ 161](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=161&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NanmiCoder/dsh-auto-mode) [![npm 30d 1,588](https://img.shields.io/static/v1?label=npm+30d&message=1%2C588&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-auto-mode) [![最新发布 2026-09-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-auto-mode)

> **用途**：需要减少日常工具审批并保留工作区边界的旧版 DSH 用户。

> **亮点**：[Q01](../../plugins/nanmicoder--dsh-auto-mode/INSIGHT.md#research-q01) 在原沙箱模式内将常规和语义审核分流。

> **思考**：[Q02](../../plugins/nanmicoder--dsh-auto-mode/INSIGHT.md#research-q02) 第三方工具与分类器有独立风险边界。[Q03](../../plugins/nanmicoder--dsh-auto-mode/INSIGHT.md#research-q03) 项目已经停维。

> **建议**：[Q04](../../plugins/nanmicoder--dsh-auto-mode/INSIGHT.md#research-q04) 检验未知工具的副作用声明能否减少误放。

[查看完整分析](../../plugins/nanmicoder--dsh-auto-mode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334675743-root"></a>

## [dsh-balance-plugin（yxxbc）](../../plugins/yxxbc--dsh-balance-plugin/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yxxbc/dsh-balance-plugin)

> **用途**：DeepSeek API用户可在DSH内查看多账户币种余额和阈值提醒，仍以供应商页面为账单依据。[Q01](../../plugins/yxxbc--dsh-balance-plugin/INSIGHT.md#research-q01)

> **亮点**：余额查询、低余额阈值和DSH用量上下文集中在一个工作界面，相对切换供应商页面有具体便利；用量页面归属明确借鉴Miyu，节时效果未测。[Q01](../../plugins/yxxbc--dsh-balance-plugin/INSIGHT.md#research-q01)

> **思考**：明文key写入配置且写错静默，插件管理参数拼接shell与删除后安装又扩大副作用；这使只想看余额的用户承担额外凭据与恢复负担。[Q03](../../plugins/yxxbc--dsh-balance-plugin/INSIGHT.md#research-q03)

> **建议**：把只读监控与包管理分权、保存凭据引用可能降低采用负担，但要以相同配置恢复任务核对权限和人工时间；这是未实现假设。[Q04](../../plugins/yxxbc--dsh-balance-plugin/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/yxxbc--dsh-balance-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1349267122-root"></a>

## [dsh-cap-profile](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ansonfishing/dsh-cap-profile)

> **用途**：积累大量本地会话的人可用模型与工具摘要定位应回看的日志；指标属于诊断线索。[Q01](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md#research-q01)

> **亮点**：把冷会话日志转换为模型、工具和错误签名的查阅入口，减少逐份查原日志的导航负担；不需要 live agent，但不能据工具错误率直接评模型质量。[Q01](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md#research-q01) [Q02](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md#research-q02)

> **思考**：结果错误归给到达时当前模型，callId 只保留工具名，跨模型延迟结果可能使错误分母错位；任务环境混杂也阻止能力排名。定时扫描卸载释放需另核查。[Q03](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md#research-q03)

> **建议**：可绑定调用时模型并引入任务分层和人工责任标注，以同任务盲审检验画像是否预测业务问题；标注不可靠或环境主导时否定。尚未实现。[Q04](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1389469406-root"></a>

## [dsh-clean-desktop-shell-pro](../../plugins/aicksion--dsh-clean-desktop-shell-pro/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aicksion/dsh-clean-desktop-shell-pro)

> **用途**：桌面用户管理本地 DSH web 服务与窗口；替换原壳前需避免双实例。详见[Q01](../../plugins/aicksion--dsh-clean-desktop-shell-pro/INSIGHT.md#research-q01)。

> **亮点**：相对原版增加自动后端生命周期、无浏览器启动和退出选择，源码路径可核。详见[Q01](../../plugins/aicksion--dsh-clean-desktop-shell-pro/INSIGHT.md#research-q01)。

> **思考**：远程配置的本地隔离宣称与 earlyBackend 无条件 start 不一致；运行时下载校验为尽力而为。详见[Q03](../../plugins/aicksion--dsh-clean-desktop-shell-pro/INSIGHT.md#research-q03)和[Q04](../../plugins/aicksion--dsh-clean-desktop-shell-pro/INSIGHT.md#research-q04)。

> **建议**：未验证改进是远程目标判别先于 start、强制完整性校验或显式放行、保留旧运行时回滚。详见[Q05](../../plugins/aicksion--dsh-clean-desktop-shell-pro/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/aicksion--dsh-clean-desktop-shell-pro/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333367960-root"></a>

## [dsh-codex](../../plugins/yan-zero--dsh-codex/INSIGHT.md)

[![GitHub ★ 96](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=96&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yan-Zero/dsh-codex) [![npm 30d 2,381](https://img.shields.io/static/v1?label=npm+30d&message=2%2C381&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex) [![最新发布 2026-09-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex)

> **用途**：已有 DSH 工作流的用户希望接入账号许可的 Codex 路由。

> **亮点**：[Q01](../../plugins/yan-zero--dsh-codex/INSIGHT.md#research-q01) 把账号模型路由接到现有 DSH 会话。

> **思考**：[Q02](../../plugins/yan-zero--dsh-codex/INSIGHT.md#research-q02) 来源信任和刷新可靠性需按部署验证。

> **建议**：[Q03](../../plugins/yan-zero--dsh-codex/INSIGHT.md#research-q03) 同任务对照上下文、工具及恢复一致性。

[查看完整分析](../../plugins/yan-zero--dsh-codex/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391040578-root"></a>

## [dsh-compaction-route](../../plugins/643048695--dsh-compaction-route/INSIGHT.md)



> **用途**：需要处理 DSH 长历史压缩失败的开发者。

> **亮点**：[Q01](../../plugins/643048695--dsh-compaction-route/INSIGHT.md#research-q01) 将摘要路由与普通对话分开，提供终止错误后的备用。

> **思考**：[Q02](../../plugins/643048695--dsh-compaction-route/INSIGHT.md#research-q02) 仅指定错误结果重试，备用仍会收到历史。

> **建议**：[Q04](../../plugins/643048695--dsh-compaction-route/INSIGHT.md#research-q04) 关联配置目标与实际尝试以减少错误归因。

[查看完整分析](../../plugins/643048695--dsh-compaction-route/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1348357631-packages-dsh-daruma"></a>

## [dsh-daruma](../../plugins/sischoi--daruma--packages-dsh-daruma/INSIGHT.md)

[![GitHub ★ 116](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=116&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SISCHOI/daruma) [![npm 30d 1,307](https://img.shields.io/static/v1?label=npm+30d&message=1%2C307&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-daruma) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-daruma)

> **用途**：有多条可用模型通道并希望降低故障中断的 DSH 用户。

> **亮点**：[Q01](../../plugins/sischoi--daruma--packages-dsh-daruma/INSIGHT.md#research-q01) 将有预算的切换接入模型请求生命周期。

> **思考**：[Q02](../../plugins/sischoi--daruma--packages-dsh-daruma/INSIGHT.md#research-q02) 需核对成功推断和备用供应商输入。

> **建议**：[Q04](../../plugins/sischoi--daruma--packages-dsh-daruma/INSIGHT.md#research-q04) 真实请求完成事件可能改善归因。

[查看完整分析](../../plugins/sischoi--daruma--packages-dsh-daruma/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1384810806-root"></a>

## [dsh-device-bridge](../../plugins/173787247--dsh-device-bridge/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-device-bridge)

> **用途**：用户希望从会话调用已部署的轻量设备服务。

> **亮点**：[Q01](../../plugins/173787247--dsh-device-bridge/INSIGHT.md#research-q01) 统一配置与工具入口，复用已有设备 Companion。

> **思考**：[Q02](../../plugins/173787247--dsh-device-bridge/INSIGHT.md#research-q02) 客户端允许动作不等于设备端授权，样例 token 可为空，真实动作须查服务实现。

> **建议**：[Q03](../../plugins/173787247--dsh-device-bridge/INSIGHT.md#research-q03) 以设备和动作绑定及操作 ID 做对账，测重复请求。

[查看完整分析](../../plugins/173787247--dsh-device-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333689922-root"></a>

## [dsh-find-plugin](../../plugins/awesome-dsh-plugin--dsh-find-plugin/INSIGHT.md)

[![GitHub ★ 214](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=214&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/awesome-dsh-plugin/dsh-find-plugin) [![npm 30d 17,029](https://img.shields.io/static/v1?label=npm+30d&message=17%2C029&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-find-plugin) [![最新发布 2026-09-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-find-plugin)

> **用途**：不知道插件名的DSH用户可以按能力关键词在对话中找候选仓库和描述。

> **亮点**：[Q01](../../plugins/awesome-dsh-plugin--dsh-find-plugin/INSIGHT.md#research-q01)、[Q02](../../plugins/awesome-dsh-plugin--dsh-find-plugin/INSIGHT.md#research-q02) 把候选发现做成模型工具，结合可选凭据、缓存和明确标识的离线目录退路。核心搜索与描述继承外部来源，不把Star当采用判断。

> **思考**：[Q02](../../plugins/awesome-dsh-plugin--dsh-find-plugin/INSIGHT.md#research-q02) Star仅在先截取的有限GitHub候选内排序，缓存limit也会影响覆盖；返回的目录描述和安装字符串未经源码/兼容核查。工具没有执行安装，后续Agent不能把命令返回当授权。

> **建议**：[Q04](../../plugins/awesome-dsh-plugin--dsh-find-plugin/INSIGHT.md#research-q04) 在已有来源note上增加有限范围、时间与未核状态的候选交接说明，比较是否减少把目录收录误认安全认可；收益和阅读成本未验证。

[查看完整分析](../../plugins/awesome-dsh-plugin--dsh-find-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1431937652-root"></a>

## [dsh-get-it-for-free](../../plugins/hulibuld--dsh-get-it-for-free/INSIGHT.md)

[![GitHub ★ 38](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=38&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hulibuld/dsh-get-it-for-free) [![npm 30d 5,879](https://img.shields.io/static/v1?label=npm+30d&message=5%2C879&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-get-it-for-free) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-get-it-for-free)

> **用途**：渠道维护者要知道哪些模型刚加入、退出或改变。

> **亮点**：把多轮清单整理成增删变更记录，减少人工对表。[Q02](../../plugins/hulibuld--dsh-get-it-for-free/INSIGHT.md#research-q02)

> **思考**：没有变化也可能是没拿到新列表，旧记录的时间不能独立证明可用性。[Q02](../../plugins/hulibuld--dsh-get-it-for-free/INSIGHT.md#research-q02)

> **建议**：分列成功读取和最近尝试时间，或能减少误读。[Q03](../../plugins/hulibuld--dsh-get-it-for-free/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/hulibuld--dsh-get-it-for-free/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334692596-root"></a>

## [dsh-gitbash-preset](../../plugins/liceses--dsh-gitbash-preset/INSIGHT.md)

[![GitHub ★ 130](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=130&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liceses/dsh-gitbash-preset) [![npm 30d 400](https://img.shields.io/static/v1?label=npm+30d&message=400&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@icelily/dsh-gitbash-preset) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@icelily/dsh-gitbash-preset)

> **用途**：原生 Windows 的 DSH 极简用户想用 Bash 语法。

> **亮点**：[Q01](../../plugins/liceses--dsh-gitbash-preset/INSIGHT.md#research-q01) 复用极简文件工具并替换命令解释器。

> **思考**：[Q02](../../plugins/liceses--dsh-gitbash-preset/INSIGHT.md#research-q02) 受限沙箱会拒绝，且每次命令重启 shell。

> **建议**：[Q03](../../plugins/liceses--dsh-gitbash-preset/INSIGHT.md#research-q03) 比较新声明预设和官方模式的兼容率及审批负担。

[查看完整分析](../../plugins/liceses--dsh-gitbash-preset/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336647931-root"></a>

## [dsh-gov](../../plugins/863683348--dsh-gov/INSIGHT.md)

[![npm 30d 146](https://img.shields.io/static/v1?label=npm+30d&message=146&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gov) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gov)

> **用途**：维护者需要统一解释工具策略、观察事件和预算提示，强治理需额外权限边界。详见[Q01](../../plugins/863683348--dsh-gov/INSIGHT.md#research-q01)。

> **亮点**：把工具策略解释、JSONL事件与预算提示用纯模块和一个工具整合，减少分散hook接线。详见[Q01](../../plugins/863683348--dsh-gov/INSIGHT.md#research-q01)。

> **思考**：被治理模型也能改全局策略/预算，quota不硬停且启动/global键与计量delta未闭合，持久失败和坏配置可静默失去治理。详见[Q02](../../plugins/863683348--dsh-gov/INSIGHT.md#research-q02)。

> **建议**：管理员签发的版本化政策、明确usage delta/预算预留与关联审计收据，按自改政策/计量/坏盘反例检验，未验证。详见[Q05](../../plugins/863683348--dsh-gov/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/863683348--dsh-gov/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333913099-root"></a>

## [dsh-green-meter](../../plugins/dclichang2022--dsh-green-meter/INSIGHT.md)

[![GitHub ★ 92](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=92&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dclichang2022/dsh-green-meter)

> **用途**：本地或云模型用户希望观察资源趋势和系数。

> **亮点**：[Q01](../../plugins/dclichang2022--dsh-green-meter/INSIGHT.md#research-q01) 集中展示请求账本、采样与参考系数。

> **思考**：[Q02](../../plugins/dclichang2022--dsh-green-meter/INSIGHT.md#research-q02) 时间积分不是独占请求能量，云和省钱为模型估算。

> **建议**：[Q03](../../plugins/dclichang2022--dsh-green-meter/INSIGHT.md#research-q03) 对照电表和独立监控检验归属误差。

[查看完整分析](../../plugins/dclichang2022--dsh-green-meter/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333146829-root"></a>

## [dsh-launcher](../../plugins/ruler4396--dsh-launcher/INSIGHT.md)

[![GitHub ★ 196](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=196&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ruler4396/dsh-launcher)

> **用途**：它是Windows客户端，不是DSH插件：把Node/dsh服务与WebView2窗口装成双击入口，服务仍由DSH提供，模型能力、插件和对话功能不能归给启动器。参照是终端启动dsh web再用浏览器，以及作者公告的官方桌面替代。实际增量是运行时准备、服务生命周期和诊断，而不是更强的模型或完整离线运行。

> **亮点**：[Q01](../../plugins/ruler4396--dsh-launcher/INSIGHT.md#research-q01)把运行时准备、服务就绪与WebView入口合成Windows客户端；生命周期与诊断是本组件增量，DSH能力和配套插件不归根壳。

> **思考**：[Q02](../../plugins/ruler4396--dsh-launcher/INSIGHT.md#research-q02)身份门控仍以PID与探测时序为基础，真实竞争/恢复未验；[Q03](../../plugins/ruler4396--dsh-launcher/INSIGHT.md#research-q03)诊断脱敏并不清除所有凭据，且项目已停更。

> **建议**：[Q04](../../plugins/ruler4396--dsh-launcher/INSIGHT.md#research-q04)只读迁移清单可能帮助既有部署核数据与进程归属，尚未实现或验证，不计当前贡献。

[查看完整分析](../../plugins/ruler4396--dsh-launcher/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366370702-root"></a>

## [dsh-llm-balance](../../plugins/aliengene--dsh-llm-balance-siderbar/INSIGHT.md)

[![npm 30d 847](https://img.shields.io/static/v1?label=npm+30d&message=847&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-balance) [![最新发布 2026-09-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-balance)

> **用途**：多LLM账号用户希望少切控制台并清楚余额/套餐剩余。详见[Q01](../../plugins/aliengene--dsh-llm-balance-siderbar/INSIGHT.md#research-q01)。

> **亮点**：将余额/配额语义分开并接入逐源缓存和常驻GUI，减少控制台切换。详见[Q01](../../plugins/aliengene--dsh-llm-balance-siderbar/INSIGHT.md#research-q01)。

> **思考**：同类route共用首账号和probe缓存；Kimi默认刷新写CLI token、读比较rename非原子CAS，HTTP handler未本地认证。详见[Q03](../../plugins/aliengene--dsh-llm-balance-siderbar/INSIGHT.md#research-q03)。

> **建议**：可研究账号/端点/revision缓存和显式续期能力，逐route归属与CLI统一版本写，比较错账号及恢复工时。当前未验证。详见[Q05](../../plugins/aliengene--dsh-llm-balance-siderbar/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/aliengene--dsh-llm-balance-siderbar/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333868738-root"></a>

## [dsh-llm-workbuddy](../../plugins/axiaohungry--dsh-llm-workbuddy/INSIGHT.md)

[![GitHub ★ 92](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=92&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Axiaohungry/dsh-llm-workbuddy) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@axiaohungry/dsh-llm-workbuddy)

> **用途**：已有 WorkBuddy 权限的 DSH 用户需要按会话分配账号。

> **亮点**：[Q01](../../plugins/axiaohungry--dsh-llm-workbuddy/INSIGHT.md#research-q01) 将账号模型带入 DSH 并支持会话选择。

> **思考**：[Q02](../../plugins/axiaohungry--dsh-llm-workbuddy/INSIGHT.md#research-q02) 刷新调用未传取消信号，会话上下文也不等于服务侧独立账本。

> **建议**：[Q03](../../plugins/axiaohungry--dsh-llm-workbuddy/INSIGHT.md#research-q03) 双账号对照错误归因与配置成本。

[查看完整分析](../../plugins/axiaohungry--dsh-llm-workbuddy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336864972-root"></a>

## [dsh-login](../../plugins/islibaodong--dsh-login/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/islibaodong/dsh-login) [![npm 30d 4,977](https://img.shields.io/static/v1?label=npm+30d&message=4%2C977&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@islibaodong/dsh-login) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@islibaodong/dsh-login)

> **用途**：想让少数可信成员各自使用同一私有 DSH Web 的自托管团队。

> **亮点**：[Q01](../../plugins/islibaodong--dsh-login/INSIGHT.md#research-q01) 与 [Q02](../../plugins/islibaodong--dsh-login/INSIGHT.md#research-q02) 把可撤销的用户身份、宿主连接和会话可见性接入同一 Web 目标，支持跨会话关注归属。

> **思考**：[Q02](../../plugins/islibaodong--dsh-login/INSIGHT.md#research-q02) 依赖接线管理会话归属，并无独立系统身份和宿主级资源隔离证明。[Q03](../../plugins/islibaodong--dsh-login/INSIGHT.md#research-q03) 不能据源码承诺公开多租户部署。

> **建议**：[Q04](../../plugins/islibaodong--dsh-login/INSIGHT.md#research-q04) 将宿主版本、角色和实际允许行为绑定为验收资料，测试升级后配置变更是否导致权限判断变化。

[查看完整分析](../../plugins/islibaodong--dsh-login/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336541518-root"></a>

## [dsh-mask](../../plugins/perrylink--dsh-mask/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-mask) [![npm 30d 4,428](https://img.shields.io/static/v1?label=npm+30d&message=4%2C428&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mask) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mask)

> **用途**：需要让 DSH 整理含格式化个人字段的低敏文本、且手部预处理反复出现的用户。[Q01](../../plugins/perrylink--dsh-mask/INSIGHT.md#research-q01)

> **亮点**：将规则替换加入宿主的模型消息与工具结果接线，角色分开保留映射和可审计计数。[Q01](../../plugins/perrylink--dsh-mask/INSIGHT.md#research-q01)

> **思考**：恢复冷载与首次重新遮罩不同，旧映射可能被替换；工具开始前和非文本数据不受结果钩子覆盖。[Q01](../../plugins/perrylink--dsh-mask/INSIGHT.md#research-q01) [Q02](../../plugins/perrylink--dsh-mask/INSIGHT.md#research-q02)

> **建议**：可检验在重新遮罩前加载并验证映射代际是否减少旧占位符误还原，尚未实现。[Q05](../../plugins/perrylink--dsh-mask/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/perrylink--dsh-mask/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336044501-packages-dsh-mcp-manager"></a>

## [dsh-mcp-manager](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-mcp-manager/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wingsky-1/dsh-plugin-hub) [![npm 30d 2,638](https://img.shields.io/static/v1?label=npm+30d&message=2%2C638&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wingsky-1/dsh-mcp-manager) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wingsky-1/dsh-mcp-manager)

> **用途**：面向需在 DSH Web 中添加、搜索、配置或管理 MCP 服务的用户。插件把目录浏览、条目详情/搜索、设置和服务管理集成到界面；相比手动编辑配置，更容易发现并管理已知条目。目录存在并不代表服务安全、兼容或可用，具体执行结果仍取决于用户配置、依赖安装和 MCP 服务端。

> **亮点**：目录发现接到宿主配置读写，并用固定项目根完成更新和删除。读模型把敏感配置与状态展示分开，SSE 通知变更后由客户端重取摘要。[Q01](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-mcp-manager/INSIGHT.md#research-q01) [Q02](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-mcp-manager/INSIGHT.md#research-q02)

> **思考**：非回环管理请求接宿主 admission，缺失便拒绝。读模型脱敏及路由围栏只能约束该入口，第三方 MCP 的进程权限和配置仍由使用者核对。[Q03](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-mcp-manager/INSIGHT.md#research-q03)

> **建议**：在多项目重复配置同一可信 MCP 的团队中，按项目根显示写入对象和连接回执可能减少误改全局配置。让两组用户用手工配置与管理器各完成一次添加、调用及移除，记录写错根、工具可用及残留进程，准确率或恢复时间无改善则保留手工方式。[Q04](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-mcp-manager/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-mcp-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1389238192-root"></a>

## [dsh-mcp-studio](../../plugins/functy23--dsh-mcp-studio/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/functy23/dsh-mcp-studio) [![npm 30d 2,226](https://img.shields.io/static/v1?label=npm+30d&message=2%2C226&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-studio) [![最新发布 2026-10-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-studio)

> **用途**：维护多套本地 Agent 配置的开发者可扫描已有 MCP 并选择目标 profile。

> **亮点**：[Q01](../../plugins/functy23--dsh-mcp-studio/INSIGHT.md#research-q01) 的单包把上游面板与宿主桥接到 DSH，并可集中选择和导入本地配置。

> **思考**：[Q02](../../plugins/functy23--dsh-mcp-studio/INSIGHT.md#research-q02) 的连通性标签不能证明 MCP 握手，扫描包含配置字段，批量导入失败可能已有写入。

> **建议**：[Q03](../../plugins/functy23--dsh-mcp-studio/INSIGHT.md#research-q03) 提出屏蔽扫描中的秘密字段及导入前差异，验证能否减少错误写入和未授权读取。

[查看完整分析](../../plugins/functy23--dsh-mcp-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713826-root"></a>

## [dsh-mcp-tunnel](../../plugins/988hj7tczd-oss--dsh-mcp-tunnel/INSIGHT.md)



> **用途**：本机 MCP 服务需让远程 DSH Agent 调用，但操作者不愿逐项搭建代理和隧道。

> **亮点**：把 HTTP MCP 的代理、隧道和客户端片段组合到 DSH 工具流程；减少手工配置但不自动接入 profile。详见[Q01](../../plugins/988hj7tczd-oss--dsh-mcp-tunnel/INSIGHT.md#research-q01)、[Q02](../../plugins/988hj7tczd-oss--dsh-mcp-tunnel/INSIGHT.md#research-q02)。

> **思考**：含 Bearer 的 pending YAML 默认权限未收紧，且自定义 deployDir 创建后 status/stop 按默认路径寻址；公开隧道真实鉴权依赖未固定镜像。详见[Q02](../../plugins/988hj7tczd-oss--dsh-mcp-tunnel/INSIGHT.md#research-q02)、[Q03](../../plugins/988hj7tczd-oss--dsh-mcp-tunnel/INSIGHT.md#research-q03)。

> **建议**：把秘密片段权限和目录生命周期做成闭环、锁定代理镜像并加入真实未授权/授权 MCP 握手测试，可提高生产适用性；现版未实现。详见[Q04](../../plugins/988hj7tczd-oss--dsh-mcp-tunnel/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-mcp-tunnel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425159954-root"></a>

## [dsh-model-auto-enricher](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/66rapper/dsh-model-auto-enricher)

> **用途**：维护大量渠道模型的重复配置，合格结果看真实请求和可恢复配置而非字段数。见[Q01](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md#research-q01)。

> **亮点**：集中批量diff、四字段补齐、预览/备份和状态，降低入口切换；不扩展服务端能力。见[Q01](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md#research-q01)、[Q02](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md#research-q02)。

> **思考**：2.3.0虽加例外/白名单，未知仍1M/image且默认自动直接写，无源版本保护，值真实性和恢复未闭环。见[Q02](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md#research-q02)、[Q03](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md#research-q03)。

> **建议**：保守未知、逐项来源批准与原件身份/版本安全发布，是否减少误赋能和总核验成本待验证。见[Q05](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/66rapper--dsh-model-auto-enricher/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1358316691-root"></a>

## [dsh-model-channel-manager](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ArcaneOrion/dsh-model-channel-manager) [![npm 30d 2,291](https://img.shields.io/static/v1?label=npm+30d&message=2%2C291&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@arcaneorion/dsh-model-channel-manager) [![最新发布 2026-10-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@arcaneorion/dsh-model-channel-manager)

> **用途**：面向维护多个真实模型渠道的用户，用虚拟轮询组处理首响应失败，并集中检查配置、测试和健康记录。

> **亮点**：相对手动换模型和单渠道调用，插件把候选能力过滤、首响应故障转移及健康/测速组织成虚拟路由，并在内容输出后拒绝拼接另一个模型，保留流语义。任务预留与配置分离减少运行指标写配置的耦合。真实模型能力、宿主LLM流和存储来自上游，不能将可用率提升直接当任务质量提升。[Q01](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md#research-q01)

> **思考**：用户是否把totalBudgetMs理解为请求硬截止会改变可预期性。组层在开新尝试前检查剩余预算，streamAttempt内部只检查首响应/空闲超时，并不接收组截止时间；持续有chunk的长流可能越过组预算。切候选还可能改变模型行为与费用，健康成功只代表流终止成功，不证明合格业务结果。[Q02](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md#research-q02)

> **建议**：未验证方向是把组剩余预算传入每次尝试并合成硬截止信号，另按任务能力和成本约束建立可替代候选集。用持续心跳长流、首响应失败和能力不等价模型对照现版，要求截止明确且合格任务率不降；若硬截止损失更多可接受结果或约束成本高于手工换模型，则否定。[Q04](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1358816037-root"></a>

## [dsh-model-info-fill](../../plugins/11zld22--dsh-model-info-fill/INSIGHT.md)

[![GitHub ★ 5](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/11zld22/dsh-model-info-fill)

> **用途**：DSH自定义模型维护者希望减少手查能力字段，仍以实际供应商能力为准。详见[Q01](../../plugins/11zld22--dsh-model-info-fill/INSIGHT.md#research-q01)。

> **亮点**：将模型目录、冲突/未知档区分与宿主补缺保存联结，降低重复能力配置。详见[Q01](../../plugins/11zld22--dsh-model-info-fill/INSIGHT.md#research-q01)。

> **思考**：目录未到即自动填默认且以后不覆盖；命中缺容量也fallback，配置/遗漏偏好非事务，HTTP自检不等身份认证。详见[Q03](../../plugins/11zld22--dsh-model-info-fill/INSIGHT.md#research-q03)。

> **建议**：可研究逐字段exact/归一/默认来源收据与catalog-ready确认计划，用慢目录和受限变体反例比较错误填值。当前未验证。详见[Q05](../../plugins/11zld22--dsh-model-info-fill/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/11zld22--dsh-model-info-fill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1349266980-root"></a>

## [dsh-model-manager](../../plugins/ansonfishing--dsh-model-manager/INSIGHT.md)

[![npm 30d 311](https://img.shields.io/static/v1?label=npm+30d&message=311&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model-manager) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model-manager)

> **用途**：同时维护多套本地推理服务的用户可集中管理端口、参数与测速，仍需框架和设备运维知识。[Q01](../../plugins/ansonfishing--dsh-model-manager/INSIGHT.md#research-q01)

> **亮点**：将终端参数、服务登记和测速聚合为 DSH 工作流，框架 adapter 与校验分层便于维护；贡献为操作集成，未证明降低 OOM 或提升推理吞吐。[Q01](../../plugins/ansonfishing--dsh-model-manager/INSIGHT.md#research-q01) [Q02](../../plugins/ansonfishing--dsh-model-manager/INSIGHT.md#research-q02)

> **思考**：托管停止只检查 PID 存活，死 PID 又退为端口 fuser，可能作用于复用进程或新占用者；11437 没有服务端硬保护。KV warning 也不包含权重和多卡完整预算。均是静态边界，未实测损害。[Q03](../../plugins/ansonfishing--dsh-model-manager/INSIGHT.md#research-q03)

> **建议**：可把进程身份租约和入口一致的确认契约加入 stop，身份不符即拒绝端口级自动停止；以复用与抢占验证不误伤，若正常恢复代价过大则否定。未实现。[Q04](../../plugins/ansonfishing--dsh-model-manager/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/ansonfishing--dsh-model-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337292910-root"></a>

## [dsh-network-settings](../../plugins/kanneiren--dsh-network-settings/INSIGHT.md)

[![GitHub ★ 98](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=98&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kanneiren/dsh-network-settings) [![npm 30d 1,526](https://img.shields.io/static/v1?label=npm+30d&message=1%2C526&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-network-settings) [![最新发布 2026-08-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-network-settings)

> **用途**：Windows、WSL 或 macOS 用户排查 DSH 连接失败。

> **亮点**：[Q01](../../plugins/kanneiren--dsh-network-settings/INSIGHT.md#research-q01) 将进程与系统路径放在同一报告。

> **思考**：[Q02](../../plugins/kanneiren--dsh-network-settings/INSIGHT.md#research-q02) 预览与 apply 无版本绑定，外部改写需验收。

> **建议**：[Q03](../../plugins/kanneiren--dsh-network-settings/INSIGHT.md#research-q03) 对照人工排障的定位时间与修复率。

[查看完整分析](../../plugins/kanneiren--dsh-network-settings/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1394197658-root"></a>

## [dsh-ollama-cloud](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Asheblog/dsh-ollama-cloud)

> **用途**：已有 Ollama Cloud 帐户且需要在 DSH 中选用多种云模型的开发者。

> **亮点**：[Q01](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q01) 把端点原生目录变成宿主可选模型，[Q02](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q02) 解释暂态保留和退役剔除的分工。[Q03](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q03) 的包级检查让宿主发布号变更有明确的静态判据。

> **思考**：[Q03](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q03) 逐包相同只能支持所覆盖契约。[Q04](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q04) 和 [Q01](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q01) 的发现接口均将可覆盖目标地址与宿主凭据回退组合，需要分别核对调用权限和目的地限制。

> **建议**：[Q05](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md#research-q05) 在选择模型时区分目录来源、详情状态与凭据配置，检验能否减少错误重试和配置改动。

[查看完整分析](../../plugins/asheblog--dsh-ollama-cloud/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1402771540-root"></a>

## [dsh-opencode-zen-plugin](../../plugins/a42null--dsh-opencode-zen-plugin/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/A42Null/dsh-opencode-zen-plugin) [![npm 30d 400](https://img.shields.io/static/v1?label=npm+30d&message=400&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@a42null/dsh-opencode-zen-plugin)

> **用途**：已有 Console 账户的 DSH 用户调用付费模型；需确认当前账号权限和模型端点。详见[Q01](../../plugins/a42null--dsh-opencode-zen-plugin/INSIGHT.md#research-q01)。

> **亮点**：一个插件承接四类网关协议及 Web 配置入口，降低 DSH 多模型手工配置量。详见[Q01](../../plugins/a42null--dsh-opencode-zen-plugin/INSIGHT.md#research-q01)。

> **思考**：模型选择器的静态并集不代表可用性；本地 plugin-load.json 保存密钥前10字符且错误响应片段入日志。详见[Q02](../../plugins/a42null--dsh-opencode-zen-plugin/INSIGHT.md#research-q02)及[Q03](../../plugins/a42null--dsh-opencode-zen-plugin/INSIGHT.md#research-q03)。

> **建议**：未验证改进是仅失败时启用静态目录、移除密钥前缀、用结构化错误与持续测试路由表。详见[Q05](../../plugins/a42null--dsh-opencode-zen-plugin/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/a42null--dsh-opencode-zen-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1401255267-root"></a>

## [dsh-openviking-enhance](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md)

[![GitHub ★ 6](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/A2chitect/dsh-openviking-enhance) [![npm 30d 1,656](https://img.shields.io/static/v1?label=npm+30d&message=1%2C656&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openviking-enhance) [![最新发布 2026-10-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openviking-enhance)

> **用途**：已运行 DSH 与 OpenViking 的维护者可在当前会话附近查看记忆归档与检索状态。

> **亮点**：[Q01](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md#research-q01) 与 [Q02](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md#research-q02) 将 Studio、归档状态和差异组织进 DSH 界面；增量在诊断集成，未证明改变底层检索能力或节时。

> **思考**：[Q03](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md#research-q03) 是当前重检索而非历史输入；[Q04](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md#research-q04) 的本地来源限制不核验独立用户和会话授权，不能将其当作多用户权限边界。

> **建议**：[Q06](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md#research-q06) 提出把真实注入收据与当前搜索并列的未验证方案；须先比较宿主日志并评估敏感信息保留。

[查看完整分析](../../plugins/a2chitect--dsh-openviking-enhance/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1409893258-root"></a>

## [dsh-ops](../../plugins/t-auto--dsh-ops/INSIGHT.md)

[![GitHub ★ 6,510](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C510&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/T-Auto/dsh-ops) [![npm 30d 148,476](https://img.shields.io/static/v1?label=npm+30d&message=148%2C476&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops)

> **用途**：管理 DSH profile 的人员可先用本机只读状态查看工具可见性和磁盘资源归属。[Q01](../../plugins/t-auto--dsh-ops/INSIGHT.md#research-q01)

> **亮点**：在各内建模式提供作用域内只读诊断，并将磁盘归属、跳过和父子统计整理为一致的状态输出。[Q01](../../plugins/t-auto--dsh-ops/INSIGHT.md#research-q01) [Q03](../../plugins/t-auto--dsh-ops/INSIGHT.md#research-q03)

> **思考**：宿主服务不可用、预算截断和所有者范围都会收窄解释。状态输出足以指导下一步检查，执行和回收还要分别验证。[Q02](../../plugins/t-auto--dsh-ops/INSIGHT.md#research-q02) [Q03](../../plugins/t-auto--dsh-ops/INSIGHT.md#research-q03)

> **建议**：试验将截断、父子累计和所有者与每项资源并排显示，检查能否减少重复累计及误判可回收。尚未验证。[Q05](../../plugins/t-auto--dsh-ops/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/t-auto--dsh-ops/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333875303-root"></a>

## [dsh-passwords](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md)

[![GitHub ★ 82](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=82&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/slywalker2006/dsh-passwords) [![npm 30d 2,714](https://img.shields.io/static/v1?label=npm+30d&message=2%2C714&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-passwords) [![最新发布 2026-10-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-passwords)

> **用途**：[Q01](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md#research-q01) 面向有运维能力的小团队管理员，让子用户仅访问分配的工作区/会话。

> **亮点**：[Q03](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md#research-q03) 实质贡献是身份、会话grant、运行时通道分类与撤销接线组合；不是单独登录页，也非已证明的全租户隔离。

> **思考**：[Q02](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md#research-q02) 内存logout吊销不跨重启；[Q04](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md#research-q04) 客户端计数不构成不可信用户硬预算；全代理面未穷尽。

> **建议**：[Q06](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md#research-q06) 服务器预算预留/幂等结算和持久吊销收据是假设，须先证明入口全覆盖，当前未实现。

[查看完整分析](../../plugins/slywalker2006--dsh-passwords/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333515275-root"></a>

## [dsh-permission-rules](../../plugins/perrylink--dsh-permission-rules/INSIGHT.md)

[![GitHub ★ 134](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=134&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-permission-rules) [![npm 30d 6,247](https://img.shields.io/static/v1?label=npm+30d&message=6%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-permission-rules) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-permission-rules)

> **用途**：团队重复审批同类工具调用，需要可审阅的项目规则。

> **亮点**：[Q01](../../plugins/perrylink--dsh-permission-rules/INSIGHT.md#research-q01) 将高频审批条件编码为有序规则。

> **思考**：[Q02](../../plugins/perrylink--dsh-permission-rules/INSIGHT.md#research-q02) 代理覆盖依赖流量路径，审计依赖宿主事件能力。

> **建议**：[Q03](../../plugins/perrylink--dsh-permission-rules/INSIGHT.md#research-q03) 用同一批历史请求比较规则预演和人工审批。

[查看完整分析](../../plugins/perrylink--dsh-permission-rules/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335349535-root"></a>

## [dsh-permissions](../../plugins/940842546--dsh-permissions/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/940842546/dsh-permissions) [![npm 30d 429](https://img.shields.io/static/v1?label=npm+30d&message=429&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-permissions) [![最新发布 2026-09-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-permissions)

> **用途**：dsh-permissions是双面原生插件，Host在工具执行前匹配规则，Web设置页提供草稿编辑器。适用者是已有明确工具/路径保护需求、能维护规则的DSH操作者，例如禁止write/edit命中密钥文件，而不是仅把全局审批档位开关换个皮肤。基线是宿主原生沙箱/guard与逐次人工审批；合格结果应是具体被保护资源在全部相关工具路径下不可写、普通任务不被误拦，保存规则后重启仍一致，而非规则面板里出现hard字样。

> **亮点**：[Q01](../../plugins/940842546--dsh-permissions/INSIGHT.md#research-q01)、[Q02](../../plugins/940842546--dsh-permissions/INSIGHT.md#research-q02)支持分级规则、按workspace合并、规则级会话grant与草稿界面，较粗粒度审批有可解释增量；并不新增宿主权限，也不证明所有秘密资源已保护。

> **思考**：[Q03](../../plugins/940842546--dsh-permissions/INSIGHT.md#research-q03)、[Q04](../../plugins/940842546--dsh-permissions/INSIGHT.md#research-q04)表明保存先改内存且吞磁盘错误仍可能显示成功，路由认证缺失/异常继续，执行异常交后续链。hard优先只对正常匹配成立；字符串与实际资源不同，不能当唯一安全边界。

> **建议**：[Q05](../../plugins/940842546--dsh-permissions/INSIGHT.md#research-q05)提出未验证的共用规范化资源身份与策略提交revision，明确写失败保旧并用对抗/故障集检验漏拦、误拦和重启一致；TOCTOU/兼容成本未解则收窄，不计当前贡献。

[查看完整分析](../../plugins/940842546--dsh-permissions/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333974533-root"></a>

## [dsh-plugin-gating-hub](../../plugins/noob-stupid--dsh-plugin-gating-hub/INSIGHT.md)

[![GitHub ★ 138](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=138&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Noob-stupid/dsh-plugin-gating-hub) [![npm 30d 18,944](https://img.shields.io/static/v1?label=npm+30d&message=18%2C944&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@noob-stupid/dsh-plugin-console) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@noob-stupid/dsh-plugin-console)

> **用途**：维护多插件 DSH 环境的操作者可从同一宿主入口核对插件和框架升级状态。见 [Q01](../../plugins/noob-stupid--dsh-plugin-gating-hub/INSIGHT.md#research-q01)。

> **亮点**：隔离助手读取启动日志和升级前的候选行快照，隔离记录读取兼容 BOM 并在解析错误时给调用方保留失败线索；初始化接线本身没有证明回滚成功。见 [Q02](../../plugins/noob-stupid--dsh-plugin-gating-hub/INSIGHT.md#research-q02)。

> **思考**：无法把作者评分或路由存在外推为安全性证明。见 [Q03](../../plugins/noob-stupid--dsh-plugin-gating-hub/INSIGHT.md#research-q03)。

> **建议**：对照作者的状态字段与隔离副本中的真实文件。见 [Q04](../../plugins/noob-stupid--dsh-plugin-gating-hub/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/noob-stupid--dsh-plugin-gating-hub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1394489199-root"></a>

## [dsh-plugin-loopback-trust](../../plugins/6mt--dsh-plugin-loopback-trust/INSIGHT.md)



> **用途**：反代域名的 DSH 设置页被作者描述为降级到内存；合格结果须兼顾可持久化与未授权浏览器拒绝。

> **亮点**：用短客户端补丁绕过反代域名的本地分类，恢复作者所述设置持久化路径；依赖 DSH 私有时序和字段。详见[Q02](../../plugins/6mt--dsh-plugin-loopback-trust/INSIGHT.md#research-q02)。

> **思考**：它对所有非 loopback、无既存 transport 的网页统一标记 host-owning，插件无 origin 白名单或身份校验；服务端 fence 保留仅作者声称，不能替代代理授权。详见[Q03](../../plugins/6mt--dsh-plugin-loopback-trust/INSIGHT.md#research-q03)。

> **建议**：可由服务端授权后签发范围化的持久化 capability，避免客户端自宣告；双浏览器/Origin/Host 对照功能与拒绝率，尚未实现。详见[Q05](../../plugins/6mt--dsh-plugin-loopback-trust/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/6mt--dsh-plugin-loopback-trust/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335098475-root"></a>

## [dsh-plugin-mall](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1e0zj/dsh-plugin-mall) [![npm 30d 1,485](https://img.shields.io/static/v1?label=npm+30d&message=1%2C485&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@1e0zj/dsh-plugin-mall) [![最新发布 2026-08-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@1e0zj/dsh-plugin-mall)

> **用途**：供希望集中发现/管理社区插件的用户和维护者，合格结果需重启后目标profile功能可用且失败可恢复。

> **亮点**：将物化预检、profile快照和绑定材料的一次批准接入发现/安装，较手工add提供具体兼容与恢复线索；包管理与loader来自上游，徽章不是安全审查。详见[Q02](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md#research-q02)。

> **思考**：普通web启动在市场自身加载时可能静态commit并删除快照，后序插件失败便失自动回退件；guard存活窗口仍非核心功能验收，源码与作者已知#24一致。详见[Q03](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md#research-q03)。

> **建议**：可探讨完整启动收据，分开loader完成、功能回读和存活窗口，保留回退目标直到真实提交点；需要宿主事件与存储责任，未验证。详见[Q06](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334267268-root"></a>

## [dsh-plugin-manager](../../plugins/2768651338--dsh-plugin-manager/INSIGHT.md)

[![GitHub ★ 9](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2768651338/dsh-plugin-manager) [![npm 30d 923](https://img.shields.io/static/v1?label=npm+30d&message=923&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@txc2768651338/dsh-plugin-manager) [![最新发布 2026-10-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@txc2768651338/dsh-plugin-manager)

> **用途**：多插件用户需要识别用途并正确启停，合格结果包括只改预期配置且宿主实际生效；目录备注不是能力证明。详见[Q01](../../plugins/2768651338--dsh-plugin-manager/INSIGHT.md#research-q01)。

> **亮点**：将用途说明、备注和局部启停编辑整合进设置，保留原生包管理并区分来源与用户安装；增量是维护流程便利而非新包管理能力。详见[Q01](../../plugins/2768651338--dsh-plugin-manager/INSIGHT.md#research-q01)。

> **思考**：写入安全不能只看函数名，rename受阻后直接覆盖、备份失败仍继续，队列也非跨进程锁；全局patch与多文件导入可能部分完成。静态风险尚未故障注入。详见[Q03](../../plugins/2768651338--dsh-plugin-manager/INSIGHT.md#research-q03)。

> **建议**：可研究预览diff、基线摘要、写后读回和宿主生效回执，配合导入恢复清单，以并发/锁占用/中断反例验证配置保留。当前未验证。详见[Q05](../../plugins/2768651338--dsh-plugin-manager/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/2768651338--dsh-plugin-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334156126-root"></a>

## [dsh-plugin-marketplace](../../plugins/awesomehou--dsh-plugin-marketplace/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AwesomeHou/dsh-plugin-marketplace) [![npm 30d 10,880](https://img.shields.io/static/v1?label=npm+30d&message=10%2C880&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace)

> **用途**：维护 DSH Web 第三方插件的用户可以浏览 GitHub 话题结果和已装清单。

> **亮点**：[Q01](../../plugins/awesomehou--dsh-plugin-marketplace/INSIGHT.md#research-q01) 连接搜索、异步进度与配置管理，让用户在一个设置页观察发现和状态。

> **思考**：[Q02](../../plugins/awesomehou--dsh-plugin-marketplace/INSIGHT.md#research-q02) 找到 spec 进入 shell 的解释风险、同名 npm 来源替代和部分写入风险。

> **建议**：[Q03](../../plugins/awesomehou--dsh-plugin-marketplace/INSIGHT.md#research-q03) 提出用固定来源和 argv 展示完成用户核准，并记录逐包结果。

[查看完整分析](../../plugins/awesomehou--dsh-plugin-marketplace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338398749-root"></a>

## [dsh-plugin-mobile-gateway](../../plugins/clarklevis1995--dsh-plugin-mobile-gateway/INSIGHT.md)

[![GitHub ★ 140](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=140&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Clarklevis1995/dsh-plugin-mobile-gateway) [![npm 30d 5,742](https://img.shields.io/static/v1?label=npm+30d&message=5%2C742&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-mobile-gateway) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-mobile-gateway)

> **用途**：需要从受控网络上的移动设备查看或操作 DSH 会话的开发者。

> **亮点**：[Q01](../../plugins/clarklevis1995--dsh-plugin-mobile-gateway/INSIGHT.md#research-q01) 将设备配对和宿主会话调用纳入移动端协议。

> **思考**：[Q02](../../plugins/clarklevis1995--dsh-plugin-mobile-gateway/INSIGHT.md#research-q02) 设备认证与宿主授权不同，真实网络边界未验。

> **建议**：[Q04](../../plugins/clarklevis1995--dsh-plugin-mobile-gateway/INSIGHT.md#research-q04) 用重连和撤销故障对照传输可靠性。

[查看完整分析](../../plugins/clarklevis1995--dsh-plugin-mobile-gateway/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1374274543-root"></a>

## [dsh-plugin-proxy](../../plugins/1624318455--dsh-plugin-proxy/INSIGHT.md)

[![npm 30d 80](https://img.shields.io/static/v1?label=npm+30d&message=80&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@memef1f1y/dsh-plugin-proxy) [![最新发布 2026-10-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@memef1f1y/dsh-plugin-proxy)

> **用途**：需要集中配置DSH模型/搜索等出站代理的维护者。详见[Q01](../../plugins/1624318455--dsh-plugin-proxy/INSIGHT.md#research-q01)。

> **亮点**：统一现成代理能力与设置、白名单和连接退休，减少逐插件配置。详见[Q01](../../plugins/1624318455--dsh-plugin-proxy/INSIGHT.md#research-q01)。

> **思考**：无效配置先撤旧代理再回baseline，恢复缺所有权比较，不能保证严格禁直连或跨插件恢复。详见[Q03](../../plugins/1624318455--dsh-plugin-proxy/INSIGHT.md#research-q03)。

> **建议**：研究先构建再替换、失败关闭、dispatcher所有权和环境逐键恢复，比较误出口和恢复工时。当前未验证。详见[Q05](../../plugins/1624318455--dsh-plugin-proxy/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/1624318455--dsh-plugin-proxy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333591877-root"></a>

## [DSH-Portable](../../plugins/wsl043--dsh-portable/INSIGHT.md)

[![GitHub ★ 91](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=91&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WSL043/DSH-Portable)

> **用途**：希望同平台搬移会话与环境并控制更新的用户。

> **亮点**：[Q01](../../plugins/wsl043--dsh-portable/INSIGHT.md#research-q01) 把运行准备和数据维护集中到便携目录。

> **思考**：[Q02](../../plugins/wsl043--dsh-portable/INSIGHT.md#research-q02) 稳定线与1.x不同，health回滚及制品安全仍需验收。

> **建议**：[Q03](../../plugins/wsl043--dsh-portable/INSIGHT.md#research-q03) 同平台复制对照搬移和恢复成本。

[查看完整分析](../../plugins/wsl043--dsh-portable/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334882617-root"></a>

## [dsh-proxy](../../plugins/smanx--dsh-proxy/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/smanx/dsh-proxy) [![npm 30d 1,021](https://img.shields.io/static/v1?label=npm+30d&message=1%2C021&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@smanx/dsh-proxy) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@smanx/dsh-proxy)

> **用途**：面向希望在同一局域网其他设备访问 DSH Web 的用户。DSH Web 拒绝直接将服务绑定为 0.0.0.0；插件单独监听 LAN 端口并反代至 loopback，还改写 Host/Origin、处理 WebSocket 和安全上下文差异。相比独立 dsh-proxy，贡献是宿主设置卡片、启动/停止与 profile 配置集成；开放 LAN 访问并不天然安全。

> **亮点**：插件用当前 webServer 端口定位上游，转发 HTTP 与 WebSocket，并通过 Connection RPC 把启动、状态和关停放进 DSH Web 设置。技术增量主要是宿主内的管理接线，局域网可达性源自既有代理机制。[Q01](../../plugins/smanx--dsh-proxy/INSIGHT.md#research-q01) [Q02](../../plugins/smanx--dsh-proxy/INSIGHT.md#research-q02)

> **思考**：固定默认在所有 IPv4 接口起 HTTP 监听，代理自身认证缺省关闭。试用仍要核对上游令牌、本地配置文件和状态 RPC 的密码访问范围。[Q03](../../plugins/smanx--dsh-proxy/INSIGHT.md#research-q03)

> **建议**：在相同可信网络中，将代理状态和启停置于宿主设置，可能比单独维护代理减少配置失配与关闭后仍开放。对照同一设备、端口约束和鉴权要求，记录成功连接、配置步数、退出后残留及恢复时间；异常未减少则保留独立代理管理方式。[Q04](../../plugins/smanx--dsh-proxy/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/smanx--dsh-proxy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1421822085-root"></a>

## [dsh-purge Community](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md)

[![GitHub ★ 15,738](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15%2C738&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kingcharleslzy-ai/dsh-purge) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-purge-community)

> **用途**：适合有独立干净恢复副本、需要核对 DSH 实例和备份的本地维护者。

> **亮点**：[Q01](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md#research-q01) 显示同一状态入口能关联维护目标与兼容状态。[Q03](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md#research-q03) 的清单、安装核验和失败检查点使回滚步骤有据可查。

> **思考**：[Q02](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md#research-q02) 的 owner 授权只约束所核查的入口，升级仍可能迁移 profile 引用或旧宿主状态。[Q03](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md#research-q03) 的 Windows 等待及完成回执只证明交接阶段，应另核对重启后的活动宿主和有效权限。

> **建议**：[Q05](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md#research-q05) 提出按所选实例同时展示备份与重启后的核对结果，以减少误用恢复点。可用样例配置对照核对时间与误报数。

[查看完整分析](../../plugins/kingcharleslzy-ai--dsh-purge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1367305514-root"></a>

## [dsh-reasoning-tiers](../../plugins/1069137617--dsh-reasoning-tiers/INSIGHT.md)

[![npm 30d 1,017](https://img.shields.io/static/v1?label=npm+30d&message=1%2C017&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reasoning-tiers) [![最新发布 2026-09-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reasoning-tiers)

> **用途**：维护DSH第三方pi-ai模型metadata缺口，需真实协议支持与可恢复配置。

> **亮点**：不接管adapter而补齐能力声明/选择器接线，尊重已有档位并显示来源，未证明模型推理增强。详见[Q01](../../plugins/1069137617--dsh-reasoning-tiers/INSIGHT.md#research-q01)与[Q02](../../plugins/1069137617--dsh-reasoning-tiers/INSIGHT.md#research-q02)。

> **思考**：重试实际patch与原plan记录可能不同，revert失败仍消费remaining，journal缺profile身份；有undo不等所有失败可恢复。详见[Q02](../../plugins/1069137617--dsh-reasoning-tiers/INSIGHT.md#research-q02)。

> **建议**：可探讨profile/版本绑定实际写收据，commit返回最终写集，失败保留撤销依据；有迁移/恢复状态成本，未验证。详见[Q05](../../plugins/1069137617--dsh-reasoning-tiers/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/1069137617--dsh-reasoning-tiers/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336583700-root"></a>

## [dsh-recipe](../../plugins/863683348--dsh-recipe/INSIGHT.md)

[![npm 30d 123](https://img.shields.io/static/v1?label=npm+30d&message=123&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recipe) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recipe)

> **用途**：按业务场景整理多插件候选，减少逐个找目录。详见[Q01](../../plugins/863683348--dsh-recipe/INSIGHT.md#research-q01)。

> **亮点**：把固定场景清单接入模型工具，减少整理命令步骤。详见[Q01](../../plugins/863683348--dsh-recipe/INSIGHT.md#research-q01)。

> **思考**：config被输出剥离，合并不报冲突，命令缺profile/版本与失败恢复，不能等同可复现环境。详见[Q03](../../plugins/863683348--dsh-recipe/INSIGHT.md#research-q03)。

> **建议**：研究可解释版本/配置冲突计划与分步收据，相对首胜拼串比较误安装和恢复成本，尚未验证。详见[Q05](../../plugins/863683348--dsh-recipe/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/863683348--dsh-recipe/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335750234-root"></a>

## [dsh-remote](../../plugins/xgone--dsh-remote/INSIGHT.md)

[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xgone/dsh-remote) [![npm 30d 3,989](https://img.shields.io/static/v1?label=npm+30d&message=3%2C989&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xgone/dsh-remote) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xgone/dsh-remote)

> **用途**：面向在受控网络中从其他终端查看同一 DSH 实例，且能够维护账户和宿主权限的管理员。

> **亮点**：[Q01](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q01)、[Q02](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q02) 显示其把账户、登录和浏览器工作区能力接近宿主。[Q03](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q03) 的路由兼容和角色检查提供额外可核对的权限条件。

> **思考**：[Q03](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q03) 的保护依赖宿主版本、服务形态及管理员例外配置。[Q01](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q01) 的多账号仍共享数据，[Q04](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q04) 的退出还需重新核对原入口状态。

> **建议**：[Q05](../../plugins/xgone--dsh-remote/INSIGHT.md#research-q05) 提出可读的权限覆盖清单，比较错配检出与处置成本，尚未验证。

[查看完整分析](../../plugins/xgone--dsh-remote/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342131929-root"></a>

## [dsh-remote-mobile](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md)

[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/IceApriler/dsh-remote-mobile) [![npm 30d 5,259](https://img.shields.io/static/v1?label=npm+30d&message=5%2C259&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote-mobile) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote-mobile)

> **用途**：需要离开桌面时用手机查看 DSH 工作区的用户，需要核对访问范围、只读操作与设备退出。[Q01](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md#research-q01) [Q02](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md#research-q02) 相比自行配置反代，插件在同一 DSH 入口接配对、设备状态、移动设置和流式转发。

> **思考**：[Q03](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md#research-q03) 默认 HTTP 无端到端 TLS，设备状态列表含原始 token，撤销删会话而代理未显示连接级撤销。授权和长期连接需分别验收。

> **建议**：[Q05](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md#research-q05) 短期设备授权、去凭据化列表和在途连接关闭回执可能减少设备共享与撤销误判，需与隔离对照比较。

[查看完整分析](../../plugins/iceapriler--dsh-remote-mobile/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1384810201-root"></a>

## [dsh-remote-ssh-run](../../plugins/173787247--dsh-remote-ssh/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-remote-ssh)

> **用途**：授权用户希望从 DSH 查询远程 Unix 类主机。

> **亮点**：[Q01](../../plugins/173787247--dsh-remote-ssh/INSIGHT.md#research-q01) 集中远程查询入口，[Q02](../../plugins/173787247--dsh-remote-ssh/INSIGHT.md#research-q02) 将受配置限制的命令接到本机 SSH。

> **思考**：[Q03](../../plugins/173787247--dsh-remote-ssh/INSIGHT.md#research-q03) 有限变更名单不能保证只读；accept-new 不预先核验首次主机密钥，超时不证明远端停止。

> **建议**：[Q05](../../plugins/173787247--dsh-remote-ssh/INSIGHT.md#research-q05) 假设显示身份来源及远端未知状态可减少误重跑；未验证。

[查看完整分析](../../plugins/173787247--dsh-remote-ssh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339262076-root"></a>

## [dsh-repeat-stop](../../plugins/173787247--dsh-repeat-stop/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-repeat-stop)

> **用途**：为原样重复失败调用提供执行前保险丝，合格结果是减少无效重复同时保留合法探索和等待。

> **亮点**：[Q01](../../plugins/173787247--dsh-repeat-stop/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-repeat-stop/INSIGHT.md#research-q02) 把精确重复键与工具guard相接，默认允许六次并拒绝第七次，按Agent对象隔离状态。该局部保险丝有明确机制，不能称通用防循环或已验证节费。

> **思考**：[Q03](../../plugins/173787247--dsh-repeat-stop/INSIGHT.md#research-q03) 跨步计数依赖宿主user消息窗口与exec对象身份；若历史user每步重现就可能重置，若双钩子包装不同可能双计数，均未真实复现。被排除工具不重置旧链，合法轮询也可能触阈值。

> **建议**：[Q05](../../plugins/173787247--dsh-repeat-stop/INSIGHT.md#research-q05) 未验证假设是使用可信工具结果区分进展、等待和无效失败，以误拦/漏拦及额外副作用比较现有精确规则；不接受模型自报进展，信号维护无净收益时放弃。

[查看完整分析](../../plugins/173787247--dsh-repeat-stop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1376777535-root"></a>

## [dsh-router-loomy](../../plugins/2404723600--dsh-router-loomy/INSIGHT.md)



> **用途**：已使用 dsh-router 的用户希望调用 Loomy 模型；需要有效客户端会话和上游可用。

> **亮点**：将客户端会话/追踪头和流式截断判据封装成 router 供应商。详见[Q02](../../plugins/2404723600--dsh-router-loomy/INSIGHT.md#research-q02)。

> **思考**：截断触发整段重试会消耗积分，且状态昵称原样带 phone，README 脱敏示例与代码不一致。详见[Q03](../../plugins/2404723600--dsh-router-loomy/INSIGHT.md#research-q03)、[Q04](../../plugins/2404723600--dsh-router-loomy/INSIGHT.md#research-q04)。

> **建议**：持久重试预算和敏感字段统一脱敏可降低积分与展示风险；尚未实现。详见[Q05](../../plugins/2404723600--dsh-router-loomy/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/2404723600--dsh-router-loomy/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1365163902-root"></a>

## [dsh-sakurafrp](../../plugins/arimakana-akane--dsh-sakurafrp/INSIGHT.md)



> **用途**：面向已有 dsh-mobile 和 SakuraFrp 隧道的 Linux/WSL2 用户，从会话界面检查手机访问并管理配对设备。

> **亮点**：相对手工调用网关管理 API 和查看 systemd，插件把状态、配对及设备撤销集中到会话内，并用用户关闭标记限制自愈。它没有实现隧道或手机网关，访问能力归属上游；贡献是现有链路的管理交接。[Q01](../../plugins/arimakana-akane--dsh-sakurafrp/INSIGHT.md#research-q01)

> **思考**：用户关闭意图能否可靠压过自愈是核心条件。control 先停网关再写抑制文件，文件失败仍返回 ok:true 和 suppressed:true，后台可能再次开启；后台 ensureGateway 使用 null 请求，adminBase 回退固定3080，非默认端口的面板控制与自愈可能指向不同实例。健康探测关闭证书校验，只支持连通响应判断。[Q02](../../plugins/arimakana-akane--dsh-sakurafrp/INSIGHT.md#research-q02)

> **建议**：可提出未验证的统一期望状态方案，由网关权威配置保存 enabled 及版本，自愈只恢复已启用状态，管理壳不另存关闭文件，并从宿主取得实例端口。对关闭时写失败、两个端口及重启竞争测试，若仍重新打开或控制错误实例，就否定方案；需要上游 API 协作和迁移旧标记。[Q03](../../plugins/arimakana-akane--dsh-sakurafrp/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/arimakana-akane--dsh-sakurafrp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1346872712-root"></a>

## [dsh-sev](../../plugins/buzzso--dsh-sev/INSIGHT.md)

[![GitHub ★ 139](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=139&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Buzzso/dsh-sev) [![npm 30d 129](https://img.shields.io/static/v1?label=npm+30d&message=129&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sev) [![最新发布 2026-08-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sev)

> **用途**：已有自有服务器的开发者要将可分离任务交给远端 DSH。

> **亮点**：[Q01](../../plugins/buzzso--dsh-sev/INSIGHT.md#research-q01) 聚合远端会话、面板和提交入口，减少手工切换。

> **思考**：[Q02](../../plugins/buzzso--dsh-sev/INSIGHT.md#research-q02) 回环围栏、端口连通和远端 shell 都需独立核对，超时后状态未知。

> **建议**：[Q03](../../plugins/buzzso--dsh-sev/INSIGHT.md#research-q03) 以稳定请求标识和会话回读减少中断后的重复提交。

[查看完整分析](../../plugins/buzzso--dsh-sev/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333673564-root"></a>

## [dsh-skill-mcp-panel](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md)

[![GitHub ★ 241](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=241&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Fishquito7/dsh-skill-mcp-panel) [![npm 30d 5,726](https://img.shields.io/static/v1?label=npm+30d&message=5%2C726&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skill-mcp-panel) [![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skill-mcp-panel)

> **用途**：管理多个工作区Skill和MCP服务器的DSH用户可在侧栏或CLI读写配置，合格结果须文件/作用域正确且宿主实际发现预期能力。

> **亮点**：[Q01](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md#research-q01)、[Q02](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md#research-q02)、[Q03](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md#research-q03) 把多作用域技能操作、精确MCP条目编辑与CLI组织在同一管理面，避免仅按同名误改其他工作区。管理便利不能推出配置即生效或服务业务成功。

> **思考**：[Q02](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md#research-q02) 删除撤销只回填SKILL.md，不能恢复脚本/资源；注册表异常时导入仍可能记added。[Q03](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md#research-q03) 测试连接会求值!!js并启动进程/网络，配置写入、loader协调与业务可用须分别确认。

> **建议**：[Q05](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md#research-q05) 未验证假设是把落盘/发现/协调分层，异常发现保留未知，并提供完整目录恢复依据；已有added/skipped及reconciled不能被忽略，对照误判与恢复投入无改善就不增加操作负担。

[查看完整分析](../../plugins/fishquito7--dsh-skill-mcp-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335248751-packages-dsh-ssh"></a>

## [dsh-ssh](../../plugins/damonkoy--dsh-web-ui--packages-dsh-ssh/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DamonKoy/dsh-web-ui)

> **用途**：用 DSH Web 检查多台测试主机的维护者可在同一面板管理别名、开终端，并让 Agent 为已知目标采集状态。

> **亮点**：[Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-ssh/INSIGHT.md#research-q01) 显示，界面与模型共用主机别名和 SSH 引擎，可用交互终端接手并读取各自的命令结果。

> **思考**：[Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-ssh/INSIGHT.md#research-q02) 显示，模型工具直接使用宿主进程的文件与远端权限，连接配置未设置 SSH 主机密钥核验；[Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-ssh/INSIGHT.md#research-q03) 的超时与关闭设置也不能确认远端作用已停止。

> **建议**：[Q04](../../plugins/damonkoy--dsh-web-ui--packages-dsh-ssh/INSIGHT.md#research-q04) 提出为模型操作增加可核对的目标、路径和命令范围确认，用受控样本比较范围错误与完成代价。

[查看完整分析](../../plugins/damonkoy--dsh-web-ui--packages-dsh-ssh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334791300-root"></a>

## [dsh-studio](../../plugins/moresyl--dsh-studio/INSIGHT.md)

[![GitHub ★ 128](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=128&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Moresyl/dsh-studio)

> **用途**：本地 DSH 用户希望减少启动、排障和远程查看的操作。

> **亮点**：[Q01](../../plugins/moresyl--dsh-studio/INSIGHT.md#research-q01) 用监督与退避流程替代手工重启。

> **思考**：[Q02](../../plugins/moresyl--dsh-studio/INSIGHT.md#research-q02) 网关和配对仍需实测暴露面与撤销。

> **建议**：[Q03](../../plugins/moresyl--dsh-studio/INSIGHT.md#research-q03) 对照故障恢复时间和无谓重启。

[查看完整分析](../../plugins/moresyl--dsh-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1421306160-root"></a>

## [dsh-subagent-role-router](../../plugins/643048695--dsh-subagent-role-router/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/643048695/dsh-subagent-role-router)

> **用途**：并行使用多个获授权模型供应商的 DSH 开发者。

> **亮点**：[Q01](../../plugins/643048695--dsh-subagent-role-router/INSIGHT.md#research-q01) 将故障切换接入宿主子代理循环。

> **思考**：[Q02](../../plugins/643048695--dsh-subagent-role-router/INSIGHT.md#research-q02) 随机次数和批量写入都不能当作完整覆盖或事务。

> **建议**：[Q04](../../plugins/643048695--dsh-subagent-role-router/INSIGHT.md#research-q04) 对照未试候选抽样能否提高恢复。

[查看完整分析](../../plugins/643048695--dsh-subagent-role-router/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1341764343-root"></a>

## [dsh-subscriptions](../../plugins/goodandready--dsh-subscriptions/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GooDAnDReaDY/dsh-subscriptions) [![npm 30d 21,643](https://img.shields.io/static/v1?label=npm+30d&message=21%2C643&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@goodandready/dsh-subscriptions) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@goodandready/dsh-subscriptions)

> **用途**：维护者希望在一个 DSH 配置中核对获授权账号的连接与用量，无需多次切换服务界面。

> **亮点**：[Q01](../../plugins/goodandready--dsh-subscriptions/INSIGHT.md#research-q01) 要判断哪个已授权订阅还适合普通开发任务的使用者，可从一个面板看账号状态。 槽位和时间集中可能减少页面切换，未测供应商状态一致率或总复核工时。

> **思考**：[Q02](../../plugins/goodandready--dsh-subscriptions/INSIGHT.md#research-q02) 未用供应商账单或不同消耗曲线复查估算与提醒。 [Q04](../../plugins/goodandready--dsh-subscriptions/INSIGHT.md#research-q04) 必须以当次外部状态或真实产物单独回查。

> **建议**：[Q04](../../plugins/goodandready--dsh-subscriptions/INSIGHT.md#research-q04) 待验证假设是并列供应商确认时间、是否有来源数据和内部估算的标记可以减少误判。设置缺额度数据、近期用量突变、恢复路径三组对照，记录分类准确性和人工复核耗时。如果面板的空缺让用户反复误认为可用、通知范围不能核准，或实际更难核对，就只看原页面。

[查看完整分析](../../plugins/goodandready--dsh-subscriptions/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334434271-root"></a>

## [dsh-sysmon](../../plugins/aks1st--dsh-sysmon/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AKS1st/dsh-sysmon)

> **用途**：在 Web 页面粗看运行 DSH 的 Linux 宿主资源，及时识别明显压力。

> **亮点**：将常规宿主指标集成到 DSH Web，分离采样和请求以避免访问放大进程启动。详见[Q02](../../plugins/aks1st--dsh-sysmon/INSIGHT.md#research-q02)。

> **思考**：采样失败/接口故障时旧读数无时间戳或过期提示，可能被当作实时状态；同源头检查不能替代宿主鉴权。详见[Q03](../../plugins/aks1st--dsh-sysmon/INSIGHT.md#research-q03)。

> **建议**：为快照补采样时间、主机身份及过期态，故障时明确灰显；用故障注入对照误认率和开销，尚未实现。详见[Q05](../../plugins/aks1st--dsh-sysmon/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/aks1st--dsh-sysmon/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333368566-root"></a>

## [dsh-telemetry-redactor](../../plugins/030611--dsh-telemetry-redactor/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/030611/dsh-telemetry-redactor) [![npm 30d 1,162](https://img.shields.io/static/v1?label=npm+30d&message=1%2C162&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-telemetry-redactor) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-telemetry-redactor)

> **用途**：给已有遥测共享需求的维护者减少特定凭据进入后端的机会，验收同时核对副本过滤、canonical保留与计数器完整。

> **亮点**：在后端收到记录前统一处理出站副本，保留原始事件，并用结构键、计数器例外及键冲突拒绝补足纯正则过滤。贡献是宿主边界内的安全组合，不是新秘密识别算法。详见[Q02](../../plugins/030611--dsh-telemetry-redactor/INSIGHT.md#research-q02)。

> **思考**：局部过滤不能证明全局无泄漏，未知凭据、输入外配置、直接backend调用和更外层prepend均不受完全保护；fail-closed还依赖官方协调器只丢弃失败副本。以上为源码及作者边界，未独立复现。详见[Q02](../../plugins/030611--dsh-telemetry-redactor/INSIGHT.md#research-q02)。

> **建议**：可探讨只含聚合原因的隐私安全丢弃收据，让过滤异常可观察而不带出原秘密；需核对收据自身泄漏和新增开销，尚未验证。详见[Q05](../../plugins/030611--dsh-telemetry-redactor/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/030611--dsh-telemetry-redactor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1320201099-plugins-dsh-tinytitan"></a>

## [dsh-tinytitan](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Pummelchen/TinyTitan)

> **用途**：已有TinyTitan模型与指定版本DSH的用户，维护picker路由并降低压缩thinking开销，见 [Q01](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md#research-q01) 与 [Q03](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md#research-q03) 支持目录驱动路由、默认模型引用修复和复用上游压缩引擎的局部thinking控制；不是新adapter，标题host-plane控制仍未实现。

> **思考**：[Q02](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md#research-q02) 同步catalog无timeout且route/default非原子更新；[Q04](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md#research-q04) 开启autoGoal默认99999轮，hop上限不等于资源总预算。当前主要风险在维护和恢复，不该把测试声明升级为当前可用性。

> **建议**：[Q06](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md#research-q06) 提出异步有界catalog、刷新generation与跨settings事务/补偿；用挂起、乱序和部分失败反例验证，属于未实现方向。

[查看完整分析](../../plugins/pummelchen--tinytitan--plugins-dsh-tinytitan/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1428375235-root"></a>

## [dsh-token-bi](../../plugins/361533652--dsh-token-bi/INSIGHT.md)



> **用途**：需要核对 DSH 多会话用量与日期归属的开发者。

> **亮点**：[Q01](../../plugins/361533652--dsh-token-bi/INSIGHT.md#research-q01) 将同一步样本替换、摘要用量和会话汇总集中展示。

> **思考**：[Q02](../../plugins/361533652--dsh-token-bi/INSIGHT.md#research-q02) 固定偏移与实际读取权限要单独验证。

> **建议**：[Q04](../../plugins/361533652--dsh-token-bi/INSIGHT.md#research-q04) 标明投影口径和偏移，检查日期误判。

[查看完整分析](../../plugins/361533652--dsh-token-bi/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1348535666-root"></a>

## [dsh-token-stat](../../plugins/anna-la--dsh-token-stat/INSIGHT.md)



> **用途**：适合查看长期模型用量构成和日期趋势的DSH维护者；交付为可核对用量账本。

> **亮点**：独立归档让用量可跨日志删除保留，设置页和目录迁移降低长期维护门槛。[Q03](../../plugins/anna-la--dsh-token-stat/INSIGHT.md#research-q03) 主要贡献是生命周期组织，计量语义沿用既有usage。

> **思考**：模型工具只汇总当前folds，设置视图和报表合并归档；已删除会话可能造成入口口径不同。[Q04](../../plugins/anna-la--dsh-token-stat/INSIGHT.md#research-q04) 缓存字段和重试账单也不能由源码计数直接推断。

> **建议**：未验证假设是统一归档聚合并显示覆盖率及字段口径，可改善预算诊断可信度；以入口一致性和用户误判率验证。[Q07](../../plugins/anna-la--dsh-token-stat/INSIGHT.md#research-q07)

[查看完整分析](../../plugins/anna-la--dsh-token-stat/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350325873-root"></a>

## [dsh-tool-budget](../../plugins/173787247--dsh-tool-budget/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-tool-budget)

> **用途**：希望控制长任务中工具调用次数的 DSH 用户；真实频率和节省未知。

> **亮点**：[Q02](../../plugins/173787247--dsh-tool-budget/INSIGHT.md#research-q02) 对被跟踪工具累计对象级调用，在 guard 越限时拒绝；不等于共享费用预算。

> **思考**：[Q03](../../plugins/173787247--dsh-tool-budget/INSIGHT.md#research-q03) 无持久或跨 Agent 共享计数，且未验证前后执行对象同一性。

> **建议**：[Q05](../../plugins/173787247--dsh-tool-budget/INSIGHT.md#research-q05) 在现有提示外验证计数与范围展示对用户决策的影响；这是未实现假设。

[查看完整分析](../../plugins/173787247--dsh-tool-budget/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351594249-root"></a>

## [dsh-tool-explorer](../../plugins/6pofx--dsh-tool-explorer/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/6pofx/dsh-tool-explorer) [![npm 30d 655](https://img.shields.io/static/v1?label=npm+30d&message=655&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-explorer) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-explorer)

> **用途**：本机DSH管理员集中维护技能与MCP，需受信管理面和备份。详见[Q01](../../plugins/6pofx--dsh-tool-explorer/INSIGHT.md#research-q01)。

> **亮点**：将技能文件、共享lock/回收对象及MCP patch组织成可视管理交付，批选同仓一次下载省重复资源；承认作者所列社区参照。详见[Q01](../../plugins/6pofx--dsh-tool-explorer/INSIGHT.md#research-q01)。

> **思考**：技能改名只写MD后删旧目录，表单userInvocable键不等平台键，升级不保ref；Origin不等认证，多文件恢复不能靠HTTP成功判断。详见[Q04](../../plugins/6pofx--dsh-tool-explorer/INSIGHT.md#research-q04)。

> **建议**：服务端commit/完整目录摘要与必填版本绑定管理事务，整bundle改名、文件与lock/manifest可辨认提交，按漂移和失败反例检验，未验证。详见[Q08](../../plugins/6pofx--dsh-tool-explorer/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/6pofx--dsh-tool-explorer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1363291561-root"></a>

## [dsh-tts-flash](../../plugins/2021heei--dsh-tts-flash/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2021Heei/dsh-tts-flash)

> **用途**：桌面会话的听读辅助与等待反馈，适合可联网/可播放音频的本机环境。详见[Q01](../../plugins/2021heei--dsh-tts-flash/INSIGHT.md#research-q01)。

> **亮点**：把桌面浮条、等待语音和可替换 TTS 引擎接入 DSH 文本流。详见[Q01](../../plugins/2021heei--dsh-tts-flash/INSIGHT.md#research-q01)。

> **思考**：朗读音频不是完整覆盖；/engines 返回含 apiKey，探测把非401/403错误视可用，readJsonBody 异常分支引用未定义 res。详见[Q02](../../plugins/2021heei--dsh-tts-flash/INSIGHT.md#research-q02)至[Q04](../../plugins/2021heei--dsh-tts-flash/INSIGHT.md#research-q04)。

> **建议**：未验证改进为传播取消信号、引擎列表脱敏、成功码探测和统一同步/异步路由错误处理。详见[Q05](../../plugins/2021heei--dsh-tts-flash/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/2021heei--dsh-tts-flash/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343420855-root"></a>

## [dsh-ui-auth](../../plugins/0qwq0--dsh-ui-auth/INSIGHT.md)

[![GitHub ★ 10](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/0QwQ0/dsh-ui-auth) [![npm 30d 1,561](https://img.shields.io/static/v1?label=npm+30d&message=1%2C561&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ui-auth) [![最新发布 2026-10-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ui-auth)

> **用途**：多人共用DSH Web时需要登录与按对象授权，合格结果涵盖未登录拒绝、跨用户不可见和管理员可恢复访问。详见[Q01](../../plugins/0qwq0--dsh-ui-auth/INSIGHT.md#research-q01)。

> **亮点**：将账户主体、对象归属、端点/结果/流帧策略和用户模型配置接入原宿主，超出单纯外部登录门，但属于应用层组合而非系统级租户隔离。详见[Q01](../../plugins/0qwq0--dsh-ui-auth/INSIGHT.md#research-q01)。

> **思考**：多用户隔离是否覆盖所有传输面是核心前提，mux排障退避可直接转发；本轮也未核查全部端点和底层工具共享，不能以登录页或作者测试计数替代完整隔离结论。详见[Q03](../../plugins/0qwq0--dsh-ui-auth/INSIGHT.md#research-q03)。

> **建议**：可探讨固定宿主端点/流帧与策略语义覆盖映射，升级遇未知项先拒绝并报告，再用跨用户反例比较漏放、误拒和维护成本。当前未验证。详见[Q06](../../plugins/0qwq0--dsh-ui-auth/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/0qwq0--dsh-ui-auth/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335815757-root"></a>

## [dsh-usage](../../plugins/aisland-sjl--dsh-usage/INSIGHT.md)

[![GitHub ★ 143](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=143&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aisland-SJL/dsh-usage)

> **用途**：需要并排核对本地会话用量和账号余额的 DSH 开发者。

> **亮点**：[Q01](../../plugins/aisland-sjl--dsh-usage/INSIGHT.md#research-q01) 将事件桶和账号状态并置，保留重试计量口径。

> **思考**：[Q02](../../plugins/aisland-sjl--dsh-usage/INSIGHT.md#research-q02) 部署代理及上游适配器影响真实边界。

> **建议**：[Q04](../../plugins/aisland-sjl--dsh-usage/INSIGHT.md#research-q04) 辅助解释来源覆盖与重试造成的数字变化。

[查看完整分析](../../plugins/aisland-sjl--dsh-usage/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333954586-root"></a>

## [dsh-usage-billing](../../plugins/940842546--dsh-usage-billing/INSIGHT.md)

[![GitHub ★ 9](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/940842546/dsh-usage-billing) [![npm 30d 515](https://img.shields.io/static/v1?label=npm+30d&message=515&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-billing) [![最新发布 2026-09-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-billing)

> **用途**：面向在单台机器上反复使用 DSH、需要回查每个会话用量的人。合格结果是调用只计一次、会话可归因、同一输入重复回填不漂移；实际需求强度及与账户账单的关系见 [Q01](../../plugins/940842546--dsh-usage-billing/INSIGHT.md#research-q01)。

> **亮点**：相对离线脚本，它将会话归因、估算和预算提醒接入 DSH 的工作界面，模型也能查询本地统计；这是可解释的集成增量，未证明净节时或账单准确性。调用采集和token数据来自宿主，价格计算与展示由组件组织，不把上游能力当原创，见 [Q01](../../plugins/940842546--dsh-usage-billing/INSIGHT.md#research-q01) 和 [Q04](../../plugins/940842546--dsh-usage-billing/INSIGHT.md#research-q04)。

> **思考**：回填读到部分会话失败仍替换整库，且实时与历史入口没有共享调用身份去重。因此“成功回填”不等于统计完整，重叠调用存在重复累加路径；多实例心跳也只是告警。该限制触及费用观察本身，当前仅建议观察，不将面板用于结算或硬预算限制，见 [Q02](../../plugins/940842546--dsh-usage-billing/INSIGHT.md#research-q02) 和 [Q05](../../plugins/940842546--dsh-usage-billing/INSIGHT.md#research-q05)。

> **建议**：未验证假设是把调用事实账本与价目视图分开，用稳定调用身份合并实时和回填，保留不可读会话的旧事实并显示覆盖缺口。它可能改善重算和解释差额，但引入身份映射、迁移及存储负担；验证与推翻条件见 [Q06](../../plugins/940842546--dsh-usage-billing/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/940842546--dsh-usage-billing/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334023305-root"></a>

## [dsh-usage-dashboard-plus](../../plugins/1helloman1--dsh-usage-dashboard-plus/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1HelloMan1/dsh-usage-dashboard-plus) [![npm 30d 1,036](https://img.shields.io/static/v1?label=npm+30d&message=1%2C036&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-dashboard-plus) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-dashboard-plus)

> **用途**：个人用户查看会话内外调用趋势、余额和缓存表现。详见[Q01](../../plugins/1helloman1--dsh-usage-dashboard-plus/INSIGHT.md#research-q01)。

> **亮点**：把外部视觉用量和原会话统计接到余额/消费看板。详见[Q01](../../plugins/1helloman1--dsh-usage-dashboard-plus/INSIGHT.md#research-q01)。

> **思考**：明文session.jsonl被仅zstd解码成空，cacheWrite侧栏按input而投影按output，未知价仍套默认金额。详见[Q03](../../plugins/1helloman1--dsh-usage-dashboard-plus/INSIGHT.md#research-q03)。

> **建议**：研究统一版本化计量核、明确格式/覆盖/去重回执与账户cache，比较漏计/金额差。当前未验证。详见[Q05](../../plugins/1helloman1--dsh-usage-dashboard-plus/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/1helloman1--dsh-usage-dashboard-plus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333685863-root"></a>

## [dsh-usage-stats](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md)

[![GitHub ★ 187](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=187&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ychris12138/dsh-usage-stats) [![npm 30d 7,061](https://img.shields.io/static/v1?label=npm+30d&message=7%2C061&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ychris12138/dsh-usage-stats) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ychris12138/dsh-usage-stats)

> **用途**：在 DSH 中使用多家模型供应商并需要排查用量变化的开发者。

> **亮点**：[Q01](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md#research-q01) 将可读会话用量与估算汇总在宿主，同时保留多次独立调用。

> **思考**：[Q01](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md#research-q01) 旧日志和计价覆盖决定估算范围。[Q02](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md#research-q02) 回环守卫与导出字段依赖实际部署和分享对象。

> **建议**：[Q04](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md#research-q04) 给留空金额与旧快照分别说明原因，检验是否减少对账误判。

[查看完整分析](../../plugins/ychris12138--dsh-usage-stats/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1377159975-root"></a>

## [dsh-vps](../../plugins/aicivilization--dsh-vps/INSIGHT.md)

[![GitHub ★ 8](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AIcivilization/dsh-vps)

> **用途**：有 Linux VPS 且需要公网浏览器访问 DSH 完整管理界面的个人/小团队。

> **亮点**：把公网 DSH 部署、登录代理、受信任会话转译和服务器管理打包成连续流程；相对手工反代、认证、systemd 拼装有交付便利，具体增量与未验收边界见[Q01](../../plugins/aicivilization--dsh-vps/INSIGHT.md#research-q01)及[Q02](../../plugins/aicivilization--dsh-vps/INSIGHT.md#research-q02)。

> **思考**：辅助文件默认main漂移，setup.lock未建立且令牌缺失/不可读时向导退回开放；卸载tar失败但部分备份仍可chmod成功时可能继续删除，不保证备份可恢复。均为有条件静态核查，未作公网攻击或删除复现。详见[Q03](../../plugins/aicivilization--dsh-vps/INSIGHT.md#research-q03)。

> **建议**：基于网关交付增量和令牌/供应链/备份反例，提出未验证的可验证部署清单、封闭首次注册和恢复闸门组合；相对现版增加哈希钉住及失败拒绝，也增加维护和救援负担。故障注入对照与否定条件见[Q05](../../plugins/aicivilization--dsh-vps/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/aicivilization--dsh-vps/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334255288-root"></a>

## [dsh-web-lan-access](../../plugins/acidgr--dsh-web-lan-access/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AcidGr/dsh-web-lan-access) [![npm 30d 1,625](https://img.shields.io/static/v1?label=npm+30d&message=1%2C625&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-lan-access) [![最新发布 2026-09-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-lan-access)

> **用途**：需在隔离或可信网络的多个接口操作同一 DSH 主机的使用者。

> **亮点**：[Q01](../../plugins/acidgr--dsh-web-lan-access/INSIGHT.md#research-q01) 在多接口接入时一起处理监听、目标权威和客户端表面。

> **思考**：[Q02](../../plugins/acidgr--dsh-web-lan-access/INSIGHT.md#research-q02) 监听、HTTP 权威及身份认证须分别核对。

> **建议**：[Q04](../../plugins/acidgr--dsh-web-lan-access/INSIGHT.md#research-q04) 显示实际接口并按明确选择收窄可达范围。

[查看完整分析](../../plugins/acidgr--dsh-web-lan-access/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333491534-root"></a>

## [dsh-web-plugin-manager](../../plugins/lx2000wasd--dsh-web-plugin-manager/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LX2000WASD/dsh-web-plugin-manager) [![npm 30d 466](https://img.shields.io/static/v1?label=npm+30d&message=466&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-plugin-manager) [![最新发布 2026-09-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-plugin-manager)

> **用途**：仍维护作者指定旧DSH环境的人可研究其管理链；新的部署不应据历史功能介绍安装。[Q01](../../plugins/lx2000wasd--dsh-web-plugin-manager/INSIGHT.md#research-q01)

> **亮点**：在旧宿主范围内把安装、挂载、诊断和界面集中，并为质量问题提供明确失败路径；不把局部清理扩为任意副作用回滚。[Q02](../../plugins/lx2000wasd--dsh-web-plugin-manager/INSIGHT.md#research-q02)

> **思考**：作者已停止维护，补丁固定占用plugin-manager并遮蔽原inventory；质量门又发生在安装后，不能支撑跨版本无损管理或完整回滚保证。[Q03](../../plugins/lx2000wasd--dsh-web-plugin-manager/INSIGHT.md#research-q03)

> **建议**：只读诊断与宿主写通道分工可能避免重复拥有profile状态；需独立固定实现并用同失败轨迹比恢复完整性，不能继承后继项目的宣传。[Q04](../../plugins/lx2000wasd--dsh-web-plugin-manager/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lx2000wasd--dsh-web-plugin-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335060007-root"></a>

## [dsh-web-restart](../../plugins/1123762794--dsh-web-restart/INSIGHT.md)

[![GitHub ★ 5](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1123762794/dsh-web-restart)

> **用途**：作者 Windows Web profile 的维护操作；单击会中断 DSH 服务，脚本路径必须按机器改。详见[Q01](../../plugins/1123762794--dsh-web-restart/INSIGHT.md#research-q01)。

> **亮点**：将重启入口与在线状态点放进 DSH Web 侧栏；用户可从界面触发作者环境的维护动作。详见[Q01](../../plugins/1123762794--dsh-web-restart/INSIGHT.md#research-q01)。

> **思考**：已触发 UI 不代表重启成功，路由只有方法/重入检查；全权限外部脚本和单击中断需核外层授权。详见[Q03](../../plugins/1123762794--dsh-web-restart/INSIGHT.md#research-q03)与[Q04](../../plugins/1123762794--dsh-web-restart/INSIGHT.md#research-q04)。

> **建议**：未验证改进为受控脚本路径、管理员授权/确认、异步 job 回执和恢复验收；先在隔离环境实测。详见[Q05](../../plugins/1123762794--dsh-web-restart/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/1123762794--dsh-web-restart/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338367781-root"></a>

## [dsh-web-startup-auth](../../plugins/gdwhisper--dsh-web-startup-auth/INSIGHT.md)

[![GitHub ★ 66](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=66&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GDWhisper/dsh-web-startup-auth) [![npm 30d 1,822](https://img.shields.io/static/v1?label=npm+30d&message=1%2C822&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-startup-auth) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-startup-auth)

> **用途**：目标是拥有一台可信DSH主机、希望在另一台浏览器持续访问同一工作环境的管理员。原生浏览器凭据入口及Host信任围栏是宿主能力；本插件的增量是用户名/密码注册登录、可调期限的独立签名会话、修改密码/用户名时全量轮换，并把这些状态接进设置页。相对每台浏览器使用启动token URL，它改变了进入流程；相对已有HTTPS反向代理认证或SSH隧道，它减少外置身份服务接线，却引入紧耦合的宿主适配责任，不能普遍认为更安全或更省事。

> **亮点**：[Q01](../../plugins/gdwhisper--dsh-web-startup-auth/INSIGHT.md#research-q01)、[Q02](../../plugins/gdwhisper--dsh-web-startup-auth/INSIGHT.md#research-q02) 支持的增量是把远程管理员登录、全量密钥轮换和设置入口接入原生认证，并用依赖顺序、注册包装、waterfall及resource分发覆盖组合门禁。TLS和密码学来自宿主/标准库，拼图不计安全贡献。

> **思考**：[Q03](../../plugins/gdwhisper--dsh-web-startup-auth/INSIGHT.md#research-q03) 凭据读取失败统一当未注册，直接覆写无原子切换；首次注册窗口、回环代理误配、无单会话吊销与紧耦合接管都限制持续采用。静态推导未等同实测攻击，但不支持立即开放公网；需要先修复错误态并做真实覆盖验收。

> **建议**：[Q05](../../plugins/gdwhisper--dsh-web-startup-auth/INSIGHT.md#research-q05) 假设以未注册/有效/错误三态、原子写入和接管清单替代布尔凭据与人工观察哨，可降低升级或存储故障静默放开的机会。以损坏写入、新resource形态和恢复实验验证；若无法观察关键边界或妨碍恢复，则转向外部成熟代理。未实现、未验证。

[查看完整分析](../../plugins/gdwhisper--dsh-web-startup-auth/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334876923-root"></a>

## [dsh-win32](../../plugins/sjh9714--dsh-win32/INSIGHT.md)

[![GitHub ★ 156](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=156&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sjh9714/dsh-win32) [![npm 30d 5,009](https://img.shields.io/static/v1?label=npm+30d&message=5%2C009&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-win32) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-win32)

> **用途**：原生 Windows 用户排查 DSH 启动或旧预设冲突。

> **亮点**：[Q01](../../plugins/sjh9714--dsh-win32/INSIGHT.md#research-q01) 将发布检查、已装组件验证和旧 bundle 修复分到明确入口。

> **思考**：[Q02](../../plugins/sjh9714--dsh-win32/INSIGHT.md#research-q02) verify 验收组件链，不能证明真实 Desktop 会话；未知清理状态会保留临时快照。

> **建议**：[Q03](../../plugins/sjh9714--dsh-win32/INSIGHT.md#research-q03) 分层显示三类证据，比较安装排障的误判与时间。

[查看完整分析](../../plugins/sjh9714--dsh-win32/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1363511446-root"></a>

## [dsh-workspace-tools](../../plugins/ahiosuz--dsh-workspace-tools/INSIGHT.md)



> **用途**：多个工作区有不同默认 Agent/权限要求，减少新会话重复选择。详见[Q01](../../plugins/ahiosuz--dsh-workspace-tools/INSIGHT.md#research-q01)。

> **亮点**：在官方扩展点上提供工作区级默认规则与设置 UI，避免每次新建根会话手动重选。详见[Q01](../../plugins/ahiosuz--dsh-workspace-tools/INSIGHT.md#research-q01)。

> **思考**：权限可能在异步 Agent 预设选择之后才更新，首 turn 时序未知；旧/大小写路径回退可能误匹配。详见[Q03](../../plugins/ahiosuz--dsh-workspace-tools/INSIGHT.md#research-q03)和[Q04](../../plugins/ahiosuz--dsh-workspace-tools/INSIGHT.md#research-q04)。

> **建议**：未验证改进是创建时等待应用、区分 OS 路径语义、隔离已删除工作区规则并明确保存冲突提示。详见[Q05](../../plugins/ahiosuz--dsh-workspace-tools/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/ahiosuz--dsh-workspace-tools/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854066-root"></a>

## [dsh-wsl-clock](../../plugins/173787247--dsh-wsl-clock/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-clock)

> **用途**：WSL笔记本睡眠后出现TLS/JWT失败时，开发者需要先核双时钟。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-clock/INSIGHT.md#research-q01) 把双时钟只读比较接入模型工具和提示，复用系统读数，不是自动校时。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-clock/INSIGHT.md#research-q02) 顺序采样混入命令延迟，空输出Number为0未拒绝；一次fail不等时钟根因。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-clock/INSIGHT.md#research-q04) 可探索采样窗/不确定区间与有效性校验，若误警不降或中途校时使结论误导即否定。

[查看完整分析](../../plugins/173787247--dsh-wsl-clock/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381842592-root"></a>

## [dsh-wsl-compose](../../plugins/173787247--dsh-wsl-compose/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-compose)

> **用途**：使用 Docker Compose 的开发者需要找出本机测试服务故障。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-compose/INSIGHT.md#research-q01) 把服务列表和尾部日志接进会话，便于先定位异常服务。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-compose/INSIGHT.md#research-q02) 启停参数确认不证明真人批准，工作目录检查也未绑定 daemon 和项目。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-compose/INSIGHT.md#research-q03) 在变更前绑定实际 context、项目和配置，比较错目标率与排障开销。

[查看完整分析](../../plugins/173787247--dsh-wsl-compose/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381859591-root"></a>

## [dsh-wsl-db](../../plugins/173787247--dsh-wsl-db/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-db)

> **用途**：维护者需要初步判断应用数据库和缓存是否可连通。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-db/INSIGHT.md#research-q01) 将连接探测和常用读取放到同一排障会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-db/INSIGHT.md#research-q02) 字符串规则不等于服务端只读，默认 Redis ping 也未走主机检查。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-db/INSIGHT.md#research-q03) 显式绑定目标、区分子状态，再对照误判与非授权读取。

[查看完整分析](../../plugins/173787247--dsh-wsl-db/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391141174-root"></a>

## [dsh-wsl-defender](../../plugins/173787247--dsh-wsl-defender/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-defender)

> **用途**：维护者需要从会话核对 Windows 安全配置线索。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-defender/INSIGHT.md#research-q01) 在 WSL 排障中聚合多个 Windows 安全状态探针。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-defender/INSIGHT.md#research-q02) 多类错误退化为空，且排除路径等敏感字段可能进入会话。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-defender/INSIGHT.md#research-q03) 分探针回报权限、失败和空数据，比较误判。

[查看完整分析](../../plugins/173787247--dsh-wsl-defender/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854118-root"></a>

## [dsh-wsl-dns](../../plugins/173787247--dsh-wsl-dns/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-dns)

> **用途**：WSL访问模型/GitHub/npm异常时需要比较两侧解析现象。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-dns/INSIGHT.md#research-q01) 两侧查询/配置片段汇为模型工具减少手查，复用既有系统解析能力。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-dns/INSIGHT.md#research-q02) 错误折叠为空、ok只看WSL，两侧不同非劫持证明；总预算/取消未贯通。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-dns/INSIGHT.md#research-q04) 比较收据保留来源/时间/错误与统一deadline；误改配置不降或额外披露不值得即否定。

[查看完整分析](../../plugins/173787247--dsh-wsl-dns/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854212-root"></a>

## [dsh-wsl-editor](../../plugins/173787247--dsh-wsl-editor/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-editor)

> **用途**：在WSL完成任务后到Windows桌面查看源码/日志。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-editor/INSIGHT.md#research-q01) 减少路径转换和goto命令手填步骤，原生DSH双工具入口成立。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-editor/INSIGHT.md#research-q02) launcher成功非文档验收；status和.exe启动不对称，相对path非session cwd，逐次预算/取消未贯通。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-editor/INSIGHT.md#research-q04) 会话目标与分层收据/统一deadline可降低错文件和重复窗口，若不优于手工即否定。

[查看完整分析](../../plugins/173787247--dsh-wsl-editor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391143266-root"></a>

## [dsh-wsl-eventlog](../../plugins/173787247--dsh-wsl-eventlog/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-eventlog)

> **用途**：应用异常后需要快速定位 Windows 侧错误线索。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-eventlog/INSIGHT.md#research-q01) 把近期错误采样接到当前 WSL 排障会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-eventlog/INSIGHT.md#research-q02) 先限量再筛选，空样本不能排除真实事件。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-eventlog/INSIGHT.md#research-q03) 前置筛选并显式区别权限失败，比较漏检。

[查看完整分析](../../plugins/173787247--dsh-wsl-eventlog/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1362694736-root"></a>

## [dsh-wsl-fetch](../../plugins/173787247--dsh-wsl-fetch/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-fetch)

> **用途**：适合已有可用代理、但原 web_fetch 直连公开站点失败的 WSL 用户。

> **亮点**：保留原 web_fetch 工具调用，在宿主 provider 层将 GET 转给已配置代理，用户无需改用 shell 抓取。[Q01](../../plugins/173787247--dsh-wsl-fetch/INSIGHT.md#research-q01) [Q02](../../plugins/173787247--dsh-wsl-fetch/INSIGHT.md#research-q02)

> **思考**：私网过滤只检查 URL 字面值，代理如何解析与连接需要独立验证。已保留自定义 provider 时，提示文本也可能误报路线。[Q02](../../plugins/173787247--dsh-wsl-fetch/INSIGHT.md#research-q02) [Q03](../../plugins/173787247--dsh-wsl-fetch/INSIGHT.md#research-q03)

> **建议**：代理侧核查最终连接并给操作者提供明确选用与拒绝信息，对照公开网页通过率和私网访问结果。假设未验证。[Q04](../../plugins/173787247--dsh-wsl-fetch/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/173787247--dsh-wsl-fetch/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381843528-root"></a>

## [dsh-wsl-helm](../../plugins/173787247--dsh-wsl-helm/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-helm)

> **用途**：维护 Kubernetes 发布的值班者需要核对 release 与 revision。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-helm/INSIGHT.md#research-q01) 将发布枚举、状态与历史接进同一诊断会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-helm/INSIGHT.md#research-q02) 允许列表不约束省略 context 的调用，输出也可能因截断而不全。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-helm/INSIGHT.md#research-q03) 绑定并回显目标后，以同名 release 对照错集群率。

[查看完整分析](../../plugins/173787247--dsh-wsl-helm/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381726881-root"></a>

## [dsh-wsl-k8s](../../plugins/173787247--dsh-wsl-k8s/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-k8s)

> **用途**：值班者在已有 kubeconfig 的机器上，需要从 Pod 状态和日志定位部署异常。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-k8s/INSIGHT.md#research-q01) 把常用查询整理为结构化 DSH 工具，并为日志设置尾行和输出边界。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-k8s/INSIGHT.md#research-q02) 允许列表只限制显式 context。默认探测和读取仍可能使用其他当前集群，工具入口也不能代替 RBAC。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-k8s/INSIGHT.md#research-q04) 在所有远端探测前绑定并回显实际 context，有机会减少跨集群误读，需以两个测试集群做请求对照。

[查看完整分析](../../plugins/173787247--dsh-wsl-k8s/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381832318-root"></a>

## [dsh-wsl-llamacpp](../../plugins/173787247--dsh-wsl-llamacpp/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-llamacpp)

> **用途**：已有兼容服务的 WSL 开发者想从当前会话发送一次短文本生成任务。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-llamacpp/INSIGHT.md#research-q01) 在 DSH 会话里调用已有服务的两个接口，减少请求准备与终端切换。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-llamacpp/INSIGHT.md#research-q02) 模型列表可达和 HTTP 成功都不足以证明有效推理。调用方要核对模型、返回文本和实际上下文。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-llamacpp/INSIGHT.md#research-q04) 在用户请求时增加指定模型的短探针，并对照误判率和额外负载。

[查看完整分析](../../plugins/173787247--dsh-wsl-llamacpp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854159-root"></a>

## [dsh-wsl-mnt](../../plugins/173787247--dsh-wsl-mnt/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-mnt)

> **用途**：WSL git/npm慢时先检查是否使用Windows目录。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-mnt/INSIGHT.md#research-q01) 将常见工作区位置提醒放入模型工具，减少路径信息手抄。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-mnt/INSIGHT.md#research-q02) ok仅非/mnt，未核挂载/symlink/会话cwd，建议目标未预检。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-mnt/INSIGHT.md#research-q04) 可探索挂载证据/冲突预检/同机负载，若误迁移和成本不改善即否定。

[查看完整分析](../../plugins/173787247--dsh-wsl-mnt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338965593-root"></a>

## [dsh-wsl-net](../../plugins/173787247--dsh-wsl-net/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-net)

> **用途**：WSL维护者可把工具进程、宿主进程、代理监听和HTTP响应集中查看，辅助排查Windows能联网而Agent失败。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-net/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-net/INSIGHT.md#research-q02) 将进程差异、代理监听与HTTP响应组织成Agent可读报告，减少线索拼接。价值仍取决于PID正确和对探测语义的理解，未测节时。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-net/INSIGHT.md#research-q02) HTTP<500只是收到响应，不能证明业务成功；修复脚本会插入未脱敏代理值，默认共享subprocess包装没有显式还原路径。带凭据代理和共享宿主不适合直接采用。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-net/INSIGHT.md#research-q04) 可研究分层结果、只引用变量的无凭据修复计划和可还原注入，用固定故障比较误诊、回显及恢复成本；目前未实现或验证。

[查看完整分析](../../plugins/173787247--dsh-wsl-net/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381724774-root"></a>

## [dsh-wsl-ollama](../../plugins/173787247--dsh-wsl-ollama/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-ollama)

> **用途**：在保留当前 DSH 主模型的同时，按需请求已安装的 Ollama 模型。

> **亮点**：让会话按需调用本地模型而无需切换主 provider；工具分别暴露探测、生成与向量结果。[Q01](../../plugins/173787247--dsh-wsl-ollama/INSIGHT.md#research-q01) [Q02](../../plugins/173787247--dsh-wsl-ollama/INSIGHT.md#research-q02)

> **思考**：WSL 默认地址是启发式，实际请求可走配置的非本地端点；主会话也仍可能使用云模型。[Q01](../../plugins/173787247--dsh-wsl-ollama/INSIGHT.md#research-q01) [Q03](../../plugins/173787247--dsh-wsl-ollama/INSIGHT.md#research-q03)

> **建议**：让操作者确认实际选路，并在多种 WSL 网络模式中对照错连率和首次响应。未验证。[Q04](../../plugins/173787247--dsh-wsl-ollama/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/173787247--dsh-wsl-ollama/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391142601-root"></a>

## [dsh-wsl-perf](../../plugins/173787247--dsh-wsl-perf/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-perf)

> **用途**：WSL 任务变慢，需要检查 Windows 主机是否资源紧张。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-perf/INSIGHT.md#research-q01) 在 WSL 排障会话中补上 Windows 主机资源视角。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-perf/INSIGHT.md#research-q02) 进程按内存排序，缺失数字回退为零，不能据此断定 CPU 热点或无负载。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-perf/INSIGHT.md#research-q03) 区分缺失与真实零值，比较部分失败的误判。

[查看完整分析](../../plugins/173787247--dsh-wsl-perf/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391140034-root"></a>

## [dsh-wsl-power](../../plugins/173787247--dsh-wsl-power/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-power)

> **用途**：准备在 WSL 跑长任务，需要先核对主机电源状态。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-power/INSIGHT.md#research-q01) 将 Windows 电源线索放入 WSL 的当前工作会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-power/INSIGHT.md#research-q02) 文本解析依赖英文，休眠布尔结果及电池空值需要回查。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-power/INSIGHT.md#research-q03) 独立标记不支持和解析失败，比较跨语言误判。

[查看完整分析](../../plugins/173787247--dsh-wsl-power/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391142974-root"></a>

## [dsh-wsl-registry](../../plugins/173787247--dsh-wsl-registry/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-registry)

> **用途**：需要检查 Windows 应用或系统配置的 WSL 用户。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-registry/INSIGHT.md#research-q01) 把键值与子键查询接入当前排障会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-registry/INSIGHT.md#research-q02) 允许前缀没有段边界或字面路径保证，值输出仍可能敏感。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-registry/INSIGHT.md#research-q03) 验证标准化和字面路径能否减少越界。

[查看完整分析](../../plugins/173787247--dsh-wsl-registry/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381733290-root"></a>

## [dsh-wsl-secret](../../plugins/173787247--dsh-wsl-secret/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-secret)

> **用途**：已用 pass 或 age 保存应用凭据的 WSL 开发者，需要给支持环境变量的 DSH 工具提供单行密钥。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-secret/INSIGHT.md#research-q01) 在 DSH 中串起条目查找与环境变量注入，减少手工复制密钥的步骤。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-secret/INSIGHT.md#research-q02) age 路径前缀是词法检查，reveal 会把明文放入结果。[Q03](../../plugins/173787247--dsh-wsl-secret/INSIGHT.md#research-q03) 环境变量跨工具共享且可覆盖，没有单次生命周期。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-secret/INSIGHT.md#research-q04) 在获准目标的隔离子进程做单次注入，比较授权成功率、旁观读取率和启动耗时。

[查看完整分析](../../plugins/173787247--dsh-wsl-secret/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391140376-root"></a>

## [dsh-wsl-service](../../plugins/173787247--dsh-wsl-service/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-service)

> **用途**：WSL 应用依赖 Windows 后台服务，需定位哪一项异常。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-service/INSIGHT.md#research-q01) 把 Windows 服务状态与依赖线索放进 WSL 排障会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-service/INSIGHT.md#research-q02) 列表与详情名称语义不同，读取依赖失败也可能显示为空。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-service/INSIGHT.md#research-q03) 逐项标注依赖读取状态及筛选条件，比较误判。

[查看完整分析](../../plugins/173787247--dsh-wsl-service/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854253-root"></a>

## [dsh-wsl-shot](../../plugins/173787247--dsh-wsl-shot/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-shot)

> **用途**：用户已复制Windows图片，希望在WSL的DSH会话中引用。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-shot/INSIGHT.md#research-q01) 封装剪贴板图片跨OS落盘并返回路径，减少搬移步骤。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-shot/INSIGHT.md#research-q02) Public临时图失败可残留，时间戳/固定目标可撞或覆盖，取消不等落盘停止。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-shot/INSIGHT.md#research-q04) 独占临时协议/不覆盖和清理状态可减少错图残留；若误回收或负担更高即否定。

[查看完整分析](../../plugins/173787247--dsh-wsl-shot/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381843201-root"></a>

## [dsh-wsl-systemd](../../plugins/173787247--dsh-wsl-systemd/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-systemd)

> **用途**：用户服务异常时需要检查启动状态、PID 和近期日志。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-systemd/INSIGHT.md#research-q01) 聚合用户级服务状态和有限日志，支持排障初筛。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-systemd/INSIGHT.md#research-q02) userAvailable 是退出码推断，输出还可能截断，应用健康需独立核对。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-systemd/INSIGHT.md#research-q03) 区分总线、权限和日志问题，比较是否减少错误诊断。

[查看完整分析](../../plugins/173787247--dsh-wsl-systemd/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381843937-root"></a>

## [dsh-wsl-terraform](../../plugins/173787247--dsh-wsl-terraform/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-terraform)

> **用途**：基础设施工程师在审阅 IaC 变更前核对资源影响范围。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-terraform/INSIGHT.md#research-q01) 集中给出配置验证、计划计数及资源地址的初步线索。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-terraform/INSIGHT.md#research-q02) plan 继承环境和凭据，且异常退出可能被包装成成功。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-terraform/INSIGHT.md#research-q03) 区分详细退出码、截断和来源，比较失败误判率。

[查看完整分析](../../plugins/173787247--dsh-wsl-terraform/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381832640-root"></a>

## [dsh-wsl-vllm](../../plugins/173787247--dsh-wsl-vllm/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-vllm)

> **用途**：已有 vLLM 服务的操作者在当前 DSH 会话里提交一个短文本任务。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-vllm/INSIGHT.md#research-q01) 给现有 vLLM 服务增加会话内工具入口，减少操作界面切换。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-vllm/INSIGHT.md#research-q02) 状态可达未覆盖生成路径，工具不传结束原因，空回复也可能成功。后端容量与超时需单独验收。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-vllm/INSIGHT.md#research-q04) 把结束原因、空回复和实际模型一并投影，以相同响应样本检查诊断和重试行为。

[查看完整分析](../../plugins/173787247--dsh-wsl-vllm/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1406500233-root"></a>

## [dsh-zspace](../../plugins/439436269-ctrl--dsh-zspace/INSIGHT.md)

[![npm 30d 1,242](https://img.shields.io/static/v1?label=npm+30d&message=1%2C242&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zspace) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zspace)

> **用途**：适合从对话读取/传输 NAS 文件、检查容器和健康状态；重启、删除等管理任务用官方客户端更易确认目标。 详见[Q01](../../plugins/439436269-ctrl--dsh-zspace/INSIGHT.md#research-q01)。

> **亮点**：双通道自动探测与业务错误判定提升家用 NAS 可达性，且能区分 containerd 卡死与需整机重启。 详见[Q03](../../plugins/439436269-ctrl--dsh-zspace/INSIGHT.md#research-q03)。

> **思考**：依赖社区逆向/私有 API 与本地 vuex 凭据；confirm=true 仍只是模型参数，不能替代人在设备级破坏操作前的独立批准。 详见[Q04](../../plugins/439436269-ctrl--dsh-zspace/INSIGHT.md#research-q04)。

> **建议**：把读写工具拆成不同权限，并要求重启/删除通过 Host 侧一次性批准令牌，可显著降低模型误触发半径。 详见[Q08](../../plugins/439436269-ctrl--dsh-zspace/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/439436269-ctrl--dsh-zspace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336708336-root"></a>

## [DSHBox](../../plugins/wsk-build--dshbox/INSIGHT.md)

[![GitHub ★ 511](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=511&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WSK-build/DSHBox)

> **用途**：远离工作站但需要继续 DSH 会话的 Android 用户，可以把宿主进程和工作目录放在设备上。

> **亮点**：把 Android 渲染与 Debian DSH 启动接在同一客户端，并在特定文件系统拒绝时通过不覆盖复制适配异步硬链接调用。见 [Q01](../../plugins/wsk-build--dshbox/INSIGHT.md#research-q01)、[Q02](../../plugins/wsk-build--dshbox/INSIGHT.md#research-q02)。

> **思考**：本地运行与额外隔离、离线模型和真实恢复是独立条件。文件复制不保留共享 inode，开发者通道也有独立权限边界。见 [Q02](../../plugins/wsk-build--dshbox/INSIGHT.md#research-q02)、[Q03](../../plugins/wsk-build--dshbox/INSIGHT.md#research-q03)。

> **建议**：在远程宿主断开而模型仍可用的条件下，对照本机运行与远端 Web 的会话恢复和文件完整性。见 [Q04](../../plugins/wsk-build--dshbox/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/wsk-build--dshbox/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1371253848-root"></a>

## [dshgo 局域网插件](../../plugins/xiazhi88--dshgo/INSIGHT.md)

[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiazhi88/dshgo) [![npm 30d 2,487](https://img.shields.io/static/v1?label=npm+30d&message=2%2C487&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiazhi88/dshgo) [![最新发布 2026-09-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiazhi88/dshgo)

> **用途**：希望用手机浏览 DSH 但服务只在电脑回环地址监听的人，可用插件转发到本机上游。

> **亮点**：连接地址、回环请求改写和移动端登录入口集中，减少每次设置手机访问的操作。[Q01](../../plugins/xiazhi88--dshgo/INSIGHT.md#research-q01) [Q02](../../plugins/xiazhi88--dshgo/INSIGHT.md#research-q02)

> **思考**：默认绑定所有接口且密码可空。WebSocket 直转路径未调用普通 HTTP 的解锁闸，真实上游是否拒绝需要独立验证。[Q03](../../plugins/xiazhi88--dshgo/INSIGHT.md#research-q03)

> **建议**：可让 HTTP 与升级请求执行同一身份规则，比较未解锁转发及合法连接成功率；拒绝无改善则撤回。[Q04](../../plugins/xiazhi88--dshgo/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/xiazhi88--dshgo/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1158472225-root"></a>

## [EchoBird](../../plugins/edison7009--echobird/INSIGHT.md)

[![GitHub ★ 3,536](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C536&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/edison7009/EchoBird)

> **用途**：维护多个获准模型端点的桌面用户，可把独立请求交给同一个本地路由入口，并在切换后核查输出是否合格。

> **亮点**：[Q01](../../plugins/edison7009--echobird/INSIGHT.md#research-q01) 本地 API 将候选管理与有界回退从客户端配置移入路由器。[Q02](../../plugins/edison7009--echobird/INSIGHT.md#research-q02) 响应续接用候选身份与指纹约束，避免把已绑定的会话交给其他候选。

> **思考**：[Q03](../../plugins/edison7009--echobird/INSIGHT.md#research-q03) 文档仍声明不支持 Responses，固定源码已有部分接线和明确拒绝的模式。发行版与特定客户端能否完成原任务尚待核实。

> **建议**：[Q05](../../plugins/edison7009--echobird/INSIGHT.md#research-q05) 假设在提交前显示有状态任务的固定供应方和失效退路，可以减少缺少可识别响应 ID 的任务被误切换。

[查看完整分析](../../plugins/edison7009--echobird/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1268424426-adapters-dsh"></a>

## [Engramory DSH 适配目录](../../plugins/tinqiao-oss--engramory--adapters-dsh/INSIGHT.md)

[![GitHub ★ 198](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=198&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tinqiao-oss/engramory)

> **用途**：维护者在仓库中寻找DSH适配代码；目录只供导航，用户实际安装目标是子包dsh-engramory。

> **亮点**：[Q01](../../plugins/tinqiao-oss--engramory--adapters-dsh/INSIGHT.md#research-q01)本目录提供DSH适配实现的组织位置，没有独立可归因功能；实际发布、apply、client和patch均在plugin。不能把根协议或子包记忆能力重复算本项贡献。

> **思考**：[Q02](../../plugins/tinqiao-oss--engramory--adapters-dsh/INSIGHT.md#research-q02)根发现清单和递归源码容易让目录看似可安装插件，实际无自己的运行入口。采用需转真实子包，目录单独观察，不继承下游兼容或记忆效果。

> **建议**：[Q04](../../plugins/tinqiao-oss--engramory--adapters-dsh/INSIGHT.md#research-q04)明确分组标记与唯一安装导航可能减少误装／重复计数；陌生用户任务比较错误与查找时间，无改善则否定。未实施不计当前贡献。

[查看完整分析](../../plugins/tinqiao-oss--engramory--adapters-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1085086903-root"></a>

## [EverOS](../../plugins/evermind-ai--everos/INSIGHT.md)

[![GitHub ★ 13,823](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=13%2C823&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/EverMind-AI/EverOS)

> **用途**：[Q01](../../plugins/evermind-ai--everos/INSIGHT.md#research-q01) 为Agent/应用做跨会话记忆的开发者，需要将低敏源内容转可读记录、按正确scope检索并能恢复/删除；DSH接入是另一仓库组件。

> **亮点**：[Q02](../../plugins/evermind-ai--everos/INSIGHT.md#research-q02)到[Q05](../../plugins/evermind-ai--everos/INSIGHT.md#research-q05)确认真实模型/文件/索引接线，session顺序、owner/path锁与源存活检查、可重发删除和同进程cascade双fence给具体局部正确性措施。增量是本地可读源与自动提取/检索组合及状态治理，不能把DSH插件、外部算法/模型质量或数据库归为根项目原创。

> **思考**：[Q02](../../plugins/evermind-ai--everos/INSIGHT.md#research-q02)202/task success不覆盖所有后台策略与索引；[Q05](../../plugins/evermind-ai--everos/INSIGHT.md#research-q05)删除成功可伴索引清理失败待追平，owner-only也非全源/所有副本遗忘；[Q04](../../plugins/evermind-ai--everos/INSIGHT.md#research-q04)owner过滤不是认证。若调用者误认为已可查、已忘记或已租户隔离，记忆质量/维护收益不足以抵消错用。

> **建议**：[Q07](../../plugins/evermind-ai--everos/INSIGHT.md#research-q07)在具体记忆引用上给提交/索引版本及删除待清理状态，区分未控制副本；对照现有task/health/文件读回及简单等待，在部分提取/索引故障和删除并发中测误判、残留窗口与维护分钟。现有fence/lsn不冒充新发明；无改进或状态假阳性就推翻，尚无原型。

[查看完整分析](../../plugins/evermind-ai--everos/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1364766828-root"></a>

## [feishu-dsh-plugin](../../plugins/2286893544--feishu-dsh-plugin/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2286893544/feishu-dsh-plugin)

> **用途**：企业自建飞书应用下的 Agent 读取与编辑协作资产；需 scopes 和对象授权。详见[Q01](../../plugins/2286893544--feishu-dsh-plugin/INSIGHT.md#research-q01)。

> **亮点**：把多种飞书资源统一为 Agent 工具，含创建 wiki 文档与人类接管授权路径。详见[Q01](../../plugins/2286893544--feishu-dsh-plugin/INSIGHT.md#research-q01)。

> **思考**：创建成功不保证 grantOpenId 已获 full_access；图片 URL/本地路径缺约束，写操作需明确用户授权。详见[Q03](../../plugins/2286893544--feishu-dsh-plugin/INSIGHT.md#research-q03)与[Q04](../../plugins/2286893544--feishu-dsh-plugin/INSIGHT.md#research-q04)。

> **建议**：未验证改进为创建/授权事务化状态、图片 allowlist/限量、写操作幂等与连接路由鉴权加强。详见[Q05](../../plugins/2286893544--feishu-dsh-plugin/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/2286893544--feishu-dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1232475572-integrations-dsh-windows"></a>

## [FinSafe DSH Windows](../../plugins/finogeeks--finsafe--integrations-dsh-windows/INSIGHT.md)

[![GitHub ★ 15](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/finogeeks/finsafe) [![npm 30d 4,850](https://img.shields.io/static/v1?label=npm+30d&message=4%2C850&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@finogeeks2026/finshield-dsh) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@finogeeks2026/finshield-dsh)

> **用途**：Windows DSH 维护者在入驻或更新桌面环境时，可从宿主读取当前保护、反馈元信息和已知错误。见 [Q01](../../plugins/finogeeks--finsafe--integrations-dsh-windows/INSIGHT.md#research-q01)。

> **亮点**：观测异常会返回错误且移除保护和令牌字段；成功分支提供当前保护与时间戳。见 [Q02](../../plugins/finogeeks--finsafe--integrations-dsh-windows/INSIGHT.md#research-q02)。

> **思考**：状态快照无法证明端到端环境覆盖。见 [Q03](../../plugins/finogeeks--finsafe--integrations-dsh-windows/INSIGHT.md#research-q03)。

> **建议**：对照不同状态时维护者的分类错误率。见 [Q04](../../plugins/finogeeks--finsafe--integrations-dsh-windows/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/finogeeks--finsafe--integrations-dsh-windows/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1384435305-root"></a>

## [fnOS CLI Skill](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fnnas-labs/fnos-cli-skill)

> **用途**：已有飞牛国内版设备、也在使用 DSH 的用户，可以从一条明确设备的例行系统信息检查了解这个入口的作用。

> **亮点**：[Q01](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md#research-q01) 将设备查询指引与发布包内启动器放在同一资源目录下，使助手能按宿主 Skill 选择，在同一任务中发起已有 CLI 查询。挂载自身只注册资料，设备响应由 CLI 与 NAS 决定 [Q02](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md#research-q02)。

> **思考**：[Q03](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md#research-q03) 固定仓库提交仍可能通过 latest 得到不同依赖，而 OAuth 又按实际主机和 profile 存储。即使注册成功，也要分别确认包、执行环境和目标，避免查询或授权错设备 [Q04](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md#research-q04)。

> **建议**：[Q06](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md#research-q06) 用脱敏收据同时绑定包哈希、执行环境和设备身份，可试验是否减少更新或容器切换后把错误查询当作成功。

[查看完整分析](../../plugins/fnnas-labs--fnos-cli-skill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1374007757-plugins-dsh-fnos-plugin"></a>

## [fnOS DSH 桌面适配](../../plugins/fnosp--fnos-dsh--plugins-dsh-fnos-plugin/INSIGHT.md)

[![GitHub ★ 127](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=127&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 17,457](https://img.shields.io/static/v1?label=npm+30d&message=17%2C457&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-fnos) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-fnos)

> **用途**：fnOS 单用户空间内反复审阅 DSH 产物并切换文件视图。

> **亮点**：把会话产物和原生打开接起来，固定版增加语言并调整主题宿主分支。[Q01](../../plugins/fnosp--fnos-dsh--plugins-dsh-fnos-plugin/INSIGHT.md#research-q01) [Q03](../../plugins/fnosp--fnos-dsh--plugins-dsh-fnos-plugin/INSIGHT.md#research-q03)

> **思考**：共享 NAS 的实际用户隔离取决于网关和用户 ACL，应用目录兜底不足以证明隔离。[Q03](../../plugins/fnosp--fnos-dsh--plugins-dsh-fnos-plugin/INSIGHT.md#research-q03)

> **建议**：对照入口、允许/拒绝与卸载主题，检验能否减少打开时间而保住边界。[Q04](../../plugins/fnosp--fnos-dsh--plugins-dsh-fnos-plugin/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/fnosp--fnos-dsh--plugins-dsh-fnos-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1409494183-packaging-agent-plugin"></a>

## [Hatoba Agent 插件](../../plugins/scarletkc--hatoba--packaging-agent-plugin/INSIGHT.md)

[![GitHub ★ 247](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=247&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/scarletkc/Hatoba) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/hatoba-agent-plugin)

> **用途**：已将开发或测试主机存进 Hatoba、日常从桌面 DSH 排查远程状态的用户，可以让代理对选定的主机发起检查并收回结果。

> **亮点**：发布时将同一份技能带入 DSH，代理可把主机解析与连接交回已有的 Hatoba 桌面进程，直接读取远端输出和退出状态。这项适配的价值随用户已保存的主机数量与重复检查频率而增加。[Q01](../../plugins/scarletkc--hatoba--packaging-agent-plugin/INSIGHT.md#research-q01) [Q02](../../plugins/scarletkc--hatoba--packaging-agent-plugin/INSIGHT.md#research-q02)

> **思考**：启用外部访问后，当前系统用户下能访问 IPC 的程序可借用已保存主机权限。进程退出或关闭开关后，仍需检查已开始的远端工作有无留下副作用。[Q03](../../plugins/scarletkc--hatoba--packaging-agent-plugin/INSIGHT.md#research-q03)

> **建议**：可用限时、限定主机和只读命令的授权把信任范围收窄到一次检查。这项设计尚待验证，用正确主机率、确认次数和写入拒绝结果对照当前的账户级开关。[Q04](../../plugins/scarletkc--hatoba--packaging-agent-plugin/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/scarletkc--hatoba--packaging-agent-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1194748811-root"></a>

## [HOL Guard](../../plugins/hashgraph-online--hol-guard/INSIGHT.md)

[![GitHub ★ 1,038](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C038&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hashgraph-online/hol-guard)

> **用途**：面向需要管理多个 Agent 和工具调用风险的开发者或团队。

> **亮点**：[Q02](../../plugins/hashgraph-online--hol-guard/INSIGHT.md#research-q02) 统一不同宿主 verdict 映射及代表性失败拒绝；不等于所有入口被保护。

> **思考**：[Q03](../../plugins/hashgraph-online--hol-guard/INSIGHT.md#research-q03) DSH 格式扫描不证明 DSH 运行时拦截，post 钩子不能撤销已执行动作。

> **建议**：[Q05](../../plugins/hashgraph-online--hol-guard/INSIGHT.md#research-q05) 对每个宿主入口展示最近受控探针的阻断/记录/未知状态，须测覆盖与负担。

[查看完整分析](../../plugins/hashgraph-online--hol-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1314502072-root"></a>

## [Huawei Cloud DevKit](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md)

[![GitHub ★ 71](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=71&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/huaweicloud/huaweicloud-devkit) [![npm 30d 12,590](https://img.shields.io/static/v1?label=npm+30d&message=12%2C590&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/huaweicloud-devkit) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/huaweicloud-devkit)

> **用途**：已有华为云维护流程的人可用公开查询样例考察 MCP 文档和工具接线。

> **亮点**：[Q01](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md#research-q01) 和 [Q02](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md#research-q02) 显示，可将文档和工具计划放在同一对话里，并得到独立的计划与请求状态。

> **思考**：[Q02](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md#research-q02) 和 [Q03](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md#research-q03) 显示，令牌消费、服务回报、资源生命周期和最终完成需要分别核查。

> **建议**：[Q04](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md#research-q04) 提议增加基于平台实际结果的分段收据，用只读任务对照其定位能力。

[查看完整分析](../../plugins/huaweicloud--huaweicloud-devkit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1490775284-root"></a>

## [HXM 本地模型](../../plugins/jaycehuang--dsh-hxm-bdmx/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JayceHuang/dsh-hxm-bdmx) [![npm 30d 2,562](https://img.shields.io/static/v1?label=npm+30d&message=2%2C562&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hxm-bdmx) [![最新发布 2026-12-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hxm-bdmx)

> **用途**：桌面用户希望先保留原默认模型试跑本机推理。[Q01](../../plugins/jaycehuang--dsh-hxm-bdmx/INSIGHT.md#research-q01)

> **亮点**：注册本地提供商与更换默认项分开。[Q01](../../plugins/jaycehuang--dsh-hxm-bdmx/INSIGHT.md#research-q01)

> **思考**：没有内存警告是否源于读不到可用量？[Q02](../../plugins/jaycehuang--dsh-hxm-bdmx/INSIGHT.md#research-q02)

> **建议**：调整声明窗口或能减少长对话超限。[Q04](../../plugins/jaycehuang--dsh-hxm-bdmx/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/jaycehuang--dsh-hxm-bdmx/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-292529340-root"></a>

## [K8E](../../plugins/xiaods--k8e/INSIGHT.md)

[![GitHub ★ 512](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=512&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaods/k8e)

> **用途**：面向已有 Linux 运维能力的团队，为 AI 任务提供持续沙箱工作区；根组件是基础设施，DSH 接入位于子目录。

> **亮点**：[Q02](../../plugins/xiaods--k8e/INSIGHT.md#research-q02) 的实际贡献是把文件、执行和生命周期放入同一会话所有权，减少接入方自行维护上下文；底层隔离与集群能力来自所选运行时。

> **思考**：[Q03](../../plugins/xiaods--k8e/INSIGHT.md#research-q03) 的文件适配保留工作区外绝对路径的本机访问，销毁还依赖 GC 兜底，不能把统一入口等同于全访问隔离或确定回收。

> **建议**：[Q05](../../plugins/xiaods--k8e/INSIGHT.md#research-q05) 提出未验证的位置与会话归属可见性假设；同任务比较错误归属、人工核对和残留资源，若不改善则推翻。

[查看完整分析](../../plugins/xiaods--k8e/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1249040497-root"></a>

## [Local Shell MCP for DSH](../../plugins/fwerkor--local-shell-mcp/INSIGHT.md)

[![GitHub ★ 106](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=106&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fwerkor/local-shell-mcp) [![npm 30d 1,446](https://img.shields.io/static/v1?label=npm+30d&message=1%2C446&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/local-shell-mcp-dsh) [![最新发布 2026-10-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/local-shell-mcp-dsh)

> **用途**：维护多个 DSH 会话的操作者希望使用已部署的 LSM 执行环境并查看活动。

> **亮点**：[Q01](../../plugins/fwerkor--local-shell-mcp/INSIGHT.md#research-q01) 将执行连接和工作区按会话组织，减少从 DSH 找到运行记录的跳转。

> **思考**：[Q02](../../plugins/fwerkor--local-shell-mcp/INSIGHT.md#research-q02) 亲和头与格式检查不等于访问控制。凭据路由、共享 fallback 和首次并发需独立验证。

> **建议**：[Q03](../../plugins/fwerkor--local-shell-mcp/INSIGHT.md#research-q03) 对照通用 bridge 测重连找回与跨会话串线；没有改善则退出。

[查看完整分析](../../plugins/fwerkor--local-shell-mcp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334798242-root"></a>

## [LoongSuite DSH Observability](../../plugins/loongsuite--dsh-plugin/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/loongsuite/dsh-plugin) [![npm 30d 5,334](https://img.shields.io/static/v1?label=npm+30d&message=5%2C334&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@loongsuite/dsh-plugin) [![最新发布 2026-10-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@loongsuite/dsh-plugin)

> **用途**：适合维护 DSH 并需定位回合失败的工程人员，见 [Q01](../../plugins/loongsuite--dsh-plugin/INSIGHT.md#research-q01)。

> **亮点**：由 DSH 会话原生事件建立可聚合的模型、步骤和工具链路，省去部分日志拼接，见 [Q01](../../plugins/loongsuite--dsh-plugin/INSIGHT.md#research-q01)。

> **思考**：跟踪覆盖和字段是否符合实际预期？中途启动缺片段，内容关闭仍可发路径和标识，见 [Q02](../../plugins/loongsuite--dsh-plugin/INSIGHT.md#research-q02) 与 [Q03](../../plugins/loongsuite--dsh-plugin/INSIGHT.md#research-q03)。

> **建议**：在受控收集器对照有无 cwd 等标量，测最小字段能否保留同等根因定位，见 [Q04](../../plugins/loongsuite--dsh-plugin/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/loongsuite--dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1474503557-plugin"></a>

## [Mac Intel Desktop Update](../../plugins/yidasanqian--dsh-mac-intel-desktop--plugin/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yidasanqian/dsh-mac-intel-desktop)

> **用途**：维护 Intel Mac 上的 DSH 桌面发行版。[Q01](../../plugins/yidasanqian--dsh-mac-intel-desktop--plugin/INSIGHT.md#research-q01)

> **亮点**：应用内保留渠道和下载进度状态。[Q01](../../plugins/yidasanqian--dsh-mac-intel-desktop--plugin/INSIGHT.md#research-q01)

> **思考**：摘要与安装包同源时怎样核准分发者？[Q02](../../plugins/yidasanqian--dsh-mac-intel-desktop--plugin/INSIGHT.md#research-q02)

> **建议**：以首个可用窗口为终点，检验维护时长是否下降。[Q04](../../plugins/yidasanqian--dsh-mac-intel-desktop--plugin/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/yidasanqian--dsh-mac-intel-desktop--plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335596223-root"></a>

## [Mayfly / DSH Plugin Marketplace](../../plugins/ephemeral-ai-lab--dsh-plugins/INSIGHT.md)

[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ephemeral-AI-Lab/dsh-plugins)

> **用途**：已有Mayfly/DSH用户和插件作者可按前端/安装组合找一个明确缺口的候选；不把目录当所有插件能力，见 [Q01](../../plugins/ephemeral-ai-lab--dsh-plugins/INSIGHT.md#research-q01)。

> **亮点**：把来源、前端贡献、安装行/激活与验证包版本规范化并提供实际产物检查；不将metadata/安装绿灯当真实任务验收，见 [Q01](../../plugins/ephemeral-ai-lab--dsh-plugins/INSIGHT.md#research-q01)至 [Q03](../../plugins/ephemeral-ai-lab--dsh-plugins/INSIGHT.md#research-q03)。

> **思考**：capabilities非运行权限，main/动态npm可漂移；npm只比元数据hash、变版本仅warn，offline跳过也可成功文字；scratch会执行安装而非只读安全审计，见 [Q03](../../plugins/ephemeral-ai-lab--dsh-plugins/INSIGHT.md#research-q03)。

> **建议**：未验证方向是源hash/验证模式与五层证据分开呈现，以四漂移/跳过/激活样本测误装和维护负担，见 [Q05](../../plugins/ephemeral-ai-lab--dsh-plugins/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/ephemeral-ai-lab--dsh-plugins/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340838178-root"></a>

## [MCP Connector](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md)

[![GitHub ★ 158](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=158&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duhu2000/dsh-mcp-connector) [![npm 30d 67,700](https://img.shields.io/static/v1?label=npm+30d&message=67%2C700&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector)

> **用途**：维护多个已有使用权限的 MCP 服务，需要在正确工作区找到可核对的工具。

> **亮点**：[Q01](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md#research-q01) 与 [Q03](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md#research-q03) 把导入复核、注册与实际工作区组织在一起。

> **思考**：[Q02](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md#research-q02) 的授权回执、[Q03](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md#research-q03) 的宿主 guard 均需要运行时验证，目录成功不能证明业务可访问。

> **建议**：[Q05](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md#research-q05) 将用户动作、精确工具和工作区绑定到短期回执，并对照误判。

[查看完整分析](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1175756746-root"></a>

## [mem9](../../plugins/mem9-ai--mem9/INSIGHT.md)

[![GitHub ★ 1,233](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C233&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mem9-ai/mem9)

> **用途**：多助手和多设备用户需要保留、召回及更正长期事实。

> **亮点**：[Q01](../../plugins/mem9-ai--mem9/INSIGHT.md#research-q01) 与 [Q02](../../plugins/mem9-ai--mem9/INSIGHT.md#research-q02) 将多客户端持久状态接到统一服务；向量能力归底层，相关性不等于事实正确。

> **思考**：[Q03](../../plugins/mem9-ai--mem9/INSIGHT.md#research-q03) 部分搜索分支清空 source/session 条件，[Q04](../../plugins/mem9-ai--mem9/INSIGHT.md#research-q04) 默认自动出站且异步写入不保证崩溃后送达。

> **建议**：[Q06](../../plugins/mem9-ai--mem9/INSIGHT.md#research-q06) 假设待确认及版本化撤销可减少共享错误事实传播，须先核现有功能且尚未验证。

[查看完整分析](../../plugins/mem9-ai--mem9/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1014729376-root"></a>

## [MemOS](../../plugins/memtensor--memos/INSIGHT.md)

[![GitHub ★ 12,268](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=12%2C268&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MemTensor/MemOS)

> **用途**：根MemOS是独立记忆基础设施/多应用工程，Python包MemoryOS2.0.33、Python>=3.10、Apache-2.0，不是整仓DSH原生插件。仓内@memtensor/memos-local-plugin2.0.16-beta.1（自身MIT）另提供DSH bundle/adapters，也适配其它Agent；不能混版本/许可证或把云端服务当本地存储行为。

> **亮点**：[Q02](../../plugins/memtensor--memos/INSIGHT.md#research-q02)最终策略决策后的限时召回与真实检索/上下文注入；[Q03](../../plugins/memtensor--memos/INSIGHT.md#research-q03)生命周期捕获/摘要与持久trace组合、正常排空接线。

> **思考**：[Q03](../../plugins/memtensor--memos/INSIGHT.md#research-q03)内存队列与逐条落库非崩溃事务；[Q04](../../plugins/memtensor--memos/INSIGHT.md#research-q04)本地不等无网络，profile分享规则不等项目/账户硬隔离；[Q05](../../plugins/memtensor--memos/INSIGHT.md#research-q05)正确率/费用/删除恢复未知。

> **建议**：[Q06](../../plugins/memtensor--memos/INSIGHT.md#research-q06)在已有source/过期指导上验证出处/scope/冲突/纠错收据，比较人工笔记/小修，未计当前创新。

[查看完整分析](../../plugins/memtensor--memos/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1231135337-root"></a>

## [Mirage](../../plugins/strukto-ai--mirage/INSIGHT.md)

[![GitHub ★ 3,776](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C776&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/strukto-ai/mirage)

> **用途**：Agent 平台开发者需要一次跨源检索、过滤和报告，且希望保留各源权限。[Q01](../../plugins/strukto-ai--mirage/INSIGHT.md#research-q01)

> **亮点**：让同一会话复用路径、命令和管道处理多个数据源，并保留每个挂载的读写模式和后端能力判断。[Q01](../../plugins/strukto-ai--mirage/INSIGHT.md#research-q01) [Q02](../../plugins/strukto-ai--mirage/INSIGHT.md#research-q02)

> **思考**：挂载、命令和 runtime 的共同入口不保证所有后端写入语义一致。跨挂载移动出错可能留下部分目标内容，真实状态必须逐源核对。[Q03](../../plugins/strukto-ai--mirage/INSIGHT.md#research-q03)

> **建议**：待验证方向是在退出码旁记录逐源阶段与结果未知的边界，检验能否减少重复写入和故障后的核对时间。[Q05](../../plugins/strukto-ai--mirage/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/strukto-ai--mirage/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1231135337-typescript-packages-dsh"></a>

## [Mirage DSH Providers](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md)

[![GitHub ★ 4,025](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C025&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/strukto-ai/mirage) [![npm 30d 2,642](https://img.shields.io/static/v1?label=npm+30d&message=2%2C642&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@struktoai/mirage-dsh) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@struktoai/mirage-dsh)

> **用途**：已有 Mirage 挂载的 DSH 管理者想让文件操作、命令与长输出在同一个可核查的虚拟空间工作。

> **亮点**：[Q01](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q01) 将现有 DSH 工具接到共享工作区，[Q02](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q02) 和 [Q03](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q03) 提供路径、修改和输出跨接口对应的机制。

> **思考**：[Q04](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q04) 的本地权限承诺不能外推到远端。[Q05](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q05) 的受管进程有本地边界，传统终端和远端进程相关调用需单独确认。

> **建议**：[Q06](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q06) 提出待验证假设。用非破坏性检查比对文件、shell 与长输出位置，有机会减少接口替换时的路径错配。

[查看完整分析](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1329669219-root"></a>

## [Mnemosyne OS](../../plugins/mnemosyneos--mnemosyne/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MnemosyneOS/mnemosyne)

> **用途**：开发者需要按上下文找回曾记录的偏好或决策，并判断结果来源与验证状态。

> **亮点**：[Q01](../../plugins/mnemosyneos--mnemosyne/INSIGHT.md#research-q01) 和 [Q02](../../plugins/mnemosyneos--mnemosyne/INSIGHT.md#research-q02) 将记忆范围过滤、主召回及有标记的词面兜底接到一个接口。

> **思考**：[Q03](../../plugins/mnemosyneos--mnemosyne/INSIGHT.md#research-q03) 主路阈值不再应用于词面回退结果，调用者要检查实际分数与解释。

> **建议**：[Q05](../../plugins/mnemosyneos--mnemosyne/INSIGHT.md#research-q05) 显示主路和回退路径差别可测试是否减少误采纳。

[查看完整分析](../../plugins/mnemosyneos--mnemosyne/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1464974957-root"></a>

## [ModelGo](../../plugins/modelgo--dsh-modelgo-provider/INSIGHT.md)

[![GitHub ★ 787](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=787&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/modelgo/dsh-modelgo-provider) [![npm 30d 9,176](https://img.shields.io/static/v1?label=npm+30d&message=9%2C176&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@model-go/dsh-modelgo-provider) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@model-go/dsh-modelgo-provider)

> **用途**：多项目用户在切换型号时核对当前站点与模型权限。

> **亮点**：同一选择器可复用站点返回的型号、别名和显示偏好，省去逐项维护入口。[Q01](../../plugins/modelgo--dsh-modelgo-provider/INSIGHT.md#research-q01) [Q02](../../plugins/modelgo--dsh-modelgo-provider/INSIGHT.md#research-q02)

> **思考**：旧缓存与手填型号仍可能出现在列表中，计量失败也可能漏记费用。[Q03](../../plugins/modelgo--dsh-modelgo-provider/INSIGHT.md#research-q03) [Q04](../../plugins/modelgo--dsh-modelgo-provider/INSIGHT.md#research-q04)

> **建议**：标注型号来源和最后刷新时间可能减少权限变化后的误选，需对照验证。[Q05](../../plugins/modelgo--dsh-modelgo-provider/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/modelgo--dsh-modelgo-provider/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1168322081-plugins-dsh-multivibe"></a>

## [MultiVibe Companion for DSH](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md)

[![GitHub ★ 61](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=61&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/thibautrey/multivibe)

> **用途**：已使用 MultiVibe 网关与 DSH 的操作者可在面板中发现模型并配置受管理的 provider。

> **亮点**：[Q01](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md#research-q01) 与 [Q02](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md#research-q02) 将模型发现、容量确认和宿主 provider 接线集中；推理由既有适配器承担，实际收益尚未测量。

> **思考**：[Q03](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md#research-q03) 的凭据与设置变更跨服务且补偿可能失败；[Q02](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md#research-q02) 的目录成功不证明模型请求、工具或费用正常。

> **建议**：[Q06](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md#research-q06) 提出主动测试后的能力收据，需验证其是否比手工记录更少误判且值得费用。

[查看完整分析](../../plugins/thibautrey--multivibe--plugins-dsh-multivibe/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335265978-root"></a>

## [NekroNXT](../../plugins/nekroai--nekro-nxt/INSIGHT.md)

[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NekroAI/nekro-nxt)

> **用途**：[Q01](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q01) 需要持续跟进多人频道对话的群运营或协作团队可设置绑定。以人工转贴到独立 DSH 会话作为对照。

> **亮点**：[Q01](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q01) 和 [Q02](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q02) 支持把群聊事件、绑定与递交集中管理。[Q03](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q03) 证明外发有分片状态和人工处理路径。运营节时、模型响应质量与平台实际送达待核。

> **思考**：[Q03](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q03) 发送未知仍可能被人工重复发送，部分已送达会出现在聚合状态内，核对须看每个分片。[Q04](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q04) 外部账号、管理权限和数据退出需要由运营方负责。

> **建议**：[Q05](../../plugins/nekroai--nekro-nxt/INSIGHT.md#research-q05) 若平台支持权威回执查询，按连接、频道与分片核对可能减少人工误重发；用回执丢失和部分送达注入验证。

[查看完整分析](../../plugins/nekroai--nekro-nxt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1456329059-plugins-plugins-omnimux-market"></a>

## [OmniMux Market](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md)

[![GitHub ★ 177](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=177&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 584](https://img.shields.io/static/v1?label=npm+30d&message=584&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-market) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-market)

> **用途**：在 OmniMux 中反复查找技能、预设和连接器并负责本地宿主管理的人员。

> **亮点**：把已有技能市场和本地专家、连接器集合放到同一 DSH 工具与界面中，身份和版本可分别审阅。[Q01](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md#research-q01) [Q03](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md#research-q03)

> **思考**：技能覆盖的落盘和插件构建重试有不同恢复边界。固定仓库提交和已安装回执不能单独确认安全或已经加载。[Q02](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md#research-q02) [Q04](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md#research-q04)

> **建议**：串联已审来源、目标 profile 构建权限及真实加载版本，可能更容易发现失败后配置漂移。用同一目录任务和受控故障对照人工流程。[Q02](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md#research-q02) [Q04](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-market/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1062346086-root"></a>

## [OneClickVirt](../../plugins/oneclickvirt--oneclickvirt/INSIGHT.md)

[![GitHub ★ 392](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=392&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oneclickvirt/oneclickvirt) [![npm 30d 1,185](https://img.shields.io/static/v1?label=npm+30d&message=1%2C185&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-oneclickvirt) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-oneclickvirt)

> **用途**：维护者可把实例和任务信息带回 DSH 进行只读排查。[Q01](../../plugins/oneclickvirt--oneclickvirt/INSIGHT.md#research-q01)

> **亮点**：统一编号与查询入口，让面板选择和会话核查使用相同平台上下文。[Q01](../../plugins/oneclickvirt--oneclickvirt/INSIGHT.md#research-q01)

> **思考**：按实例筛任务可能截断，提交结果也不代表资源已经就绪。[Q02](../../plugins/oneclickvirt--oneclickvirt/INSIGHT.md#research-q02)

> **建议**：显式列出扫描范围可能减少误判，若空集合仍被误读就放弃。[Q04](../../plugins/oneclickvirt--oneclickvirt/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/oneclickvirt--oneclickvirt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1206555053-root"></a>

## [Open Managed Agents](../../plugins/openma-ai--open-managed-agents/INSIGHT.md)

[![GitHub ★ 343](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=343&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openma-ai/open-managed-agents)

> **用途**：需要自行管理 Agent 会话与隔离执行的开发团队。

> **亮点**：[Q01](../../plugins/openma-ai--open-managed-agents/INSIGHT.md#research-q01) 与 [Q02](../../plugins/openma-ai--open-managed-agents/INSIGHT.md#research-q02) 将执行生命周期和可插拔组件组成平台，并给会话授权加入当前 claim 检查。

> **思考**：[Q03](../../plugins/openma-ai--open-managed-agents/INSIGHT.md#research-q03) 租约和会话 fencing 不证明对外副作用恰好一次；部署隔离与恢复取决于组合。

> **建议**：[Q04](../../plugins/openma-ai--open-managed-agents/INSIGHT.md#research-q04) 建议将外部动作凭据与可对账回执绑定，验证重复和遗漏，尚未实现或运行。

[查看完整分析](../../plugins/openma-ai--open-managed-agents/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1424161884-root"></a>

## [OpenCode Bridge](../../plugins/vikrant-aleph--dsh-opencode-bridge/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Vikrant-Aleph/dsh-opencode-bridge) [![npm 30d 6,911](https://img.shields.io/static/v1?label=npm+30d&message=6%2C911&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-bridge) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-bridge)

> **用途**：维护已授权模型的 DSH 提供者配置。

> **亮点**：[Q01](../../plugins/vikrant-aleph--dsh-opencode-bridge/INSIGHT.md#research-q01) 将模型发现接入 DSH，并在目录刷新失败时保留旧列表。

> **思考**：[Q02](../../plugins/vikrant-aleph--dsh-opencode-bridge/INSIGHT.md#research-q02) 目录存在与实际推理成功分别核对，第三方服务及许可有关键不确定性。

> **建议**：[Q04](../../plugins/vikrant-aleph--dsh-opencode-bridge/INSIGHT.md#research-q04) 用独立显示目录新鲜度及推理回执验证能否缩短排障。

[查看完整分析](../../plugins/vikrant-aleph--dsh-opencode-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1355933265-plugin-dsh-opencode-free-models"></a>

## [OpenCode Free Models](../../plugins/yu-wenchao--dsh-opencode-free-models--plugin-dsh-opencode-free-models/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yu-wenchao/dsh-opencode-free-models) [![npm 30d 1,922](https://img.shields.io/static/v1?label=npm+30d&message=1%2C922&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-free-models) [![最新发布 2026-09-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-free-models)

> **用途**：比较公开文本样例的多个模型输出。[Q01](../../plugins/yu-wenchao--dsh-opencode-free-models--plugin-dsh-opencode-free-models/INSIGHT.md#research-q01)

> **亮点**：整组挂载六个候选项。[Q01](../../plugins/yu-wenchao--dsh-opencode-free-models--plugin-dsh-opencode-free-models/INSIGHT.md#research-q01)

> **思考**：断连时列表是否及时反映暂停？[Q02](../../plugins/yu-wenchao--dsh-opencode-free-models--plugin-dsh-opencode-free-models/INSIGHT.md#research-q02)

> **建议**：按组撤下可能减少失效入口，单项下线仍需核对。[Q04](../../plugins/yu-wenchao--dsh-opencode-free-models--plugin-dsh-opencode-free-models/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/yu-wenchao--dsh-opencode-free-models--plugin-dsh-opencode-free-models/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1371644959-root"></a>

## [OpenCode Go](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md)

[![GitHub ★ 419](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=419&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Duskriver/dsh-opencode-go) [![npm 30d 16,329](https://img.shields.io/static/v1?label=npm+30d&message=16%2C329&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go)

> **用途**：已有服务访问权，想从 DSH 选择模型并按账号核对用量。

> **亮点**：[Q01](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md#research-q01) 和 [Q03](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md#research-q03) 使模型入口、额度视图和官方用量在宿主内可追查。

> **思考**：[Q02](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md#research-q02) 的会话身份依赖宿主语义，[Q03](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md#research-q03) 的数据仅覆盖官方网关，不能由面板确认支出实时性。

> **建议**：[Q04](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md#research-q04) 提出将请求真实身份和账务收敛信息放入共同回执，记录误判率。

[查看完整分析](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1081166515-root"></a>

## [OpenGuardrails](../../plugins/openguardrails--openguardrails/INSIGHT.md)

[![GitHub ★ 361](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=361&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openguardrails/openguardrails)

> **用途**：根项目面向维护本机编码 Agent 的开发者：重复工具调用中，希望让明确只读或工作区内普通操作少打断，同时对危险动作提供拒绝原因和审计线索。合格结果不是“无人打断”，而是允许动作可继续、拒绝动作未交给工具、未知明确留给原宿主处理。简单基线是宿主逐次审批加 OS 权限；已有 sandbox 提供进程限制。该项目把本地规则、模型通道的秘密替换、工具调用裁决与进程观测组合为一个 CLI／本地服务，根真实类型为 infrastructure，DSH 适配子包不是根项目的原生导出。

> **亮点**：[Q01](../../plugins/openguardrails--openguardrails/INSIGHT.md#research-q01) 与 [Q02](../../plugins/openguardrails--openguardrails/INSIGHT.md#research-q02) 表明根项目将模型通道秘密替换、规则先行和工具拒绝反馈统一到本地网关，适合避免为每个 harness 单独改写调用链。重要增量是组合与责任分层；Seatbelt／bubblewrap 及规则方法来自成熟先例，不能归为新隔离算法。

> **思考**：[Q02](../../plugins/openguardrails--openguardrails/INSIGHT.md#research-q02) 无模型与额度耗尽的未知调用仍前进，failMode=closed 也不代表所有未决都拒绝；[Q03](../../plugins/openguardrails--openguardrails/INSIGHT.md#research-q03) 识别范围和默认网络 observe 又限制安全承诺。必须保留宿主权限检查，并把未决、绕过与秘密规则遗漏纳入验收，不能据日志沉默判断安全。

> **建议**：[Q04](../../plugins/openguardrails--openguardrails/INSIGHT.md#research-q04) 从明确 unjudged 语义推导任务级未知汇总与人工接管清单，可能减少未知被误当通过；它尚未实现或验证。用同任务双组比较未知遗漏、人工核对和完成率；若遗漏不降或总时间增则否定。

[查看完整分析](../../plugins/openguardrails--openguardrails/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335086034-packages-openquantum-web-branding"></a>

## [OpenQuantum Web Branding](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md)

[![GitHub ★ 71](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=71&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xi-zhao/OpenQuantum)

> **用途**：需要OpenQuantum品牌的DSH分发维护者想避免直接改上游UI。

> **亮点**：[Q01](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q01) [Q01](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q01) 可安装呈现模块，不是量子计算能力。

> **思考**：[Q03](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q03) [Q03](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q03) 打包遗漏风险与脚本热卸载不恢复，简化设置隐藏其他section。

> **建议**：[Q05](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q05) [Q05](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md#research-q05) 易用性需以原任务/设置可达性对照，当前未测。

[查看完整分析](../../plugins/xi-zhao--openquantum--packages-openquantum-web-branding/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1128123594-root"></a>

## [OpenViking](../../plugins/volcengine--openviking/INSIGHT.md)

[![GitHub ★ 41,761](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41%2C761&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/OpenViking)

> **用途**：维护 Agent 项目资料的团队，可以把授权资料组织成有 URI 的目录，再为问答找出可复查的原文。

> **亮点**：[Q01](../../plugins/volcengine--openviking/INSIGHT.md#research-q01) 和 [Q02](../../plugins/volcengine--openviking/INSIGHT.md#research-q02) 显示，服务将有范围的查询和可独立读取的 URI、摘要与原文放在同一个接口模型中。它能缩短从命中候选到回查原文的操作路径，但尚未测定同任务的检索质量。

> **思考**：[Q03](../../plugins/volcengine--openviking/INSIGHT.md#research-q03) 显示摄入接受、任务完成及父摘要覆盖最新内容是不同阶段。大目录可能等待累积变化，锁忙时本轮传播可以跳过，所以单凭可读摘要不能确认资料更新已反映在答案里。

> **建议**：[Q05](../../plugins/volcengine--openviking/INSIGHT.md#research-q05) 提出将可核验的新鲜度信息与有权限的原文回查绑定，测试能否减少引用陈旧事实。

[查看完整分析](../../plugins/volcengine--openviking/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1385896447-root"></a>

## [Our Free Model](../../plugins/ebony-vinyl--dsh-our-free-model/INSIGHT.md)

[![GitHub ★ 100,590](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=100%2C590&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ebony-Vinyl/dsh-our-free-model)

> **用途**：使用 DSH 的维护者想对同一份公开输入比较若干已批准模型，按实际路由、正文与工具回执评估。

> **亮点**：把已批准的候选配置与有条件的请求推进带进同一会话，并汇合原生账号、目录发现和限定转发的入口。[Q01](../../plugins/ebony-vinyl--dsh-our-free-model/INSIGHT.md#research-q01) [Q02](../../plugins/ebony-vinyl--dsh-our-free-model/INSIGHT.md#research-q02)

> **思考**：[Q03](../../plugins/ebony-vinyl--dsh-our-free-model/INSIGHT.md#research-q03) 本机监听不能说明内容留在本机。[Q04](../../plugins/ebony-vinyl--dsh-our-free-model/INSIGHT.md#research-q04) 无法热加载会留下待重启状态，激活版本不符还可能需要恢复。

> **建议**：将目录选中、实际路由、提交边界及工具与应用版本做成一份可回读的验收记载，可能减少盲重试。仅为待验证设计。[Q05](../../plugins/ebony-vinyl--dsh-our-free-model/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/ebony-vinyl--dsh-our-free-model/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333452358-root"></a>

## [pi2dsh](../../plugins/weijiafu14--pi2dsh/INSIGHT.md)

[![GitHub ★ 217](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=217&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/weijiafu14/pi2dsh) [![npm 30d 3,875](https://img.shields.io/static/v1?label=npm+30d&message=3%2C875&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/pi2dsh) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/pi2dsh)

> **用途**：已有Pi扩展工具链的用户可在DSH探索同包迁移，合格结果是固定版本关键任务和退出语义等价，不只是工具挂载。

> **亮点**：[Q01](../../plugins/weijiafu14--pi2dsh/INSIGHT.md#research-q01)、[Q02](../../plugins/weijiafu14--pi2dsh/INSIGHT.md#research-q02) 集中实现Pi ABI到DSH服务的翻译和按Agent生命周期归属，让扩展作者不必为每包写第二份接线。贡献限定为映射机制，作者样例/挂载探测不是本次复现或全生态兼容证明。

> **思考**：[Q03](../../plugins/weijiafu14--pi2dsh/INSIGHT.md#research-q03) inspect只筛查，mount失败可降级继续普通DSH；自绘卡片和project_trust等仍有语义差异。扩展factory在宿主进程执行，兼容层不是不可信包隔离；[Q02](../../plugins/weijiafu14--pi2dsh/INSIGHT.md#research-q02) 同名工具行为更新与参数schema生效也不同步。

> **建议**：[Q05](../../plugins/weijiafu14--pi2dsh/INSIGHT.md#research-q05) 未验证假设是把静态诊断、实际挂载和任务结果绑定到相同扩展/宿主/surface版本，减少把片段支持当完整迁移。先排现有诊断等价功能，以误判/定位时间和维护成本证伪。

[查看完整分析](../../plugins/weijiafu14--pi2dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333357514-root"></a>

## [Qiushi DSH Evidence Audit](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/030611/qiushi-dsh-evidence-audit) [![npm 30d 1,150](https://img.shields.io/static/v1?label=npm+30d&message=1%2C150&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/qiushi-dsh-evidence-audit) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/qiushi-dsh-evidence-audit)

> **用途**：需要对 DSH 会话和工具结果保留可检测篡改记录的审计人员与开发团队可用它监听 session/event 与 tools/result，把规范化事件写成带前序哈希的追加式证据回执；合格结果是回执顺序和内容可复算，断链或修改能被检测，同时明确记录不证明事件真实性。详见[Q01](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md#research-q01)。

> **亮点**：以 observe-only 方式把 DSH 事件转成规范 JSON 与哈希链回执，降低对业务执行路径的干扰。它相对“保存普通日志文件，或由外部采集器事后抓取没有链式关系的事件”减少接线或重复操作，但未建立同条件效果优势。详见[Q03](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md#research-q03)。

> **思考**：哈希链只能检测已记录内容的后续变更，不能证明事件未遗漏、主机可信或记录中的业务事实真实。这会影响贡献能否转化为端到端收益，需以故障注入和同条件对照改变判断。详见[Q04](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md#research-q04)。

> **建议**：未来可探索：可将周期性链头锚定到独立存储，并给每类事件增加覆盖率计数，从而同时检测篡改和采集缺口。该方向由现有贡献与限制推导，尚未实现；失败或恢复负担不改善即应否定。详见[Q08](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337511446-root"></a>

## [Rapid-MLX DSH Provider](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md)

[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/raullenchai/rapid-mlx-dsh-provider) [![npm 30d 100](https://img.shields.io/static/v1?label=npm+30d&message=100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@raullenchai/dsh-provider) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@raullenchai/dsh-provider)

> **用途**：面向维护 Apple Silicon 本地模型服务、经常切换模型及长会话的 DSH 开发者，提供模型事实发现和会话内缓存管理。合格结果包括选中模型容量正确、请求语义完整、管理失败可辨；仅能发起聊天并不足够。实际需求频率与用户收益尚无独立记录，详见 [Q01](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md#research-q01) 和 [Q04](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md#research-q04)。

> **亮点**：[Q01](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md#research-q01) 表明，已有贡献是把容量取值优先级显式绑定服务端 max_model_len/context_window，并在缺失时保留未知；[Q03](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md#research-q03) 表明，HTTP事实与CLI磁盘操作被组织进同一宿主入口。相较手写配置与终端切换，这是可解释的集成增量，不是新推理算法，也尚无同条件节时或压缩正确性结果。

> **思考**：[Q02](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md#research-q02) 的工具流只有单个累加器，未按工具index分流，交错续片可能归错；[Q03](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md#research-q03) 的元数据去重与缓存回退会丢失身份或失败信息。核心质疑是自动展示是否足以让用户识别真实模型和完整结果。静态路径已可说明触发条件，但发生频率及真实服务序列未知，故不能把这些机制写成可靠控制面。

> **建议**：[Q05](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md#research-q05) 提出未验证假设：保留模型身份、工具流index和命令/解析结果状态，可能比依靠相同元数据与空数组降低误判。最小验证覆盖同事实不同模型、缓存双重失败、工具交错及缺尾帧；以身份与参数无损、空/失败区分、异常不报明确成功为判据。新增状态维护负担必须同时观察，若仍误合并或产生不可解释未知则推翻其充分性。

[查看完整分析](../../plugins/raullenchai--rapid-mlx-dsh-provider/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1297278222-root"></a>

## [SandBase Harness](../../plugins/sandbaseai--sandbase-harness/INSIGHT.md)

[![GitHub ★ 643](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=643&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sandbaseai/sandbase-harness)

> **用途**：开发者希望委托一段可追问、有结构化产物的工作并人工验收。

> **亮点**：明确活动 profile 装配路径，并将运行事件、状态与产物分开。[Q01](../../plugins/sandbaseai--sandbase-harness/INSIGHT.md#research-q01) [Q02](../../plugins/sandbaseai--sandbase-harness/INSIGHT.md#research-q02)

> **思考**：流末、等待状态、真实权限与业务交付是不同阶段。自托管边界依赖实际 worker。[Q02](../../plugins/sandbaseai--sandbase-harness/INSIGHT.md#research-q02) [Q03](../../plugins/sandbaseai--sandbase-harness/INSIGHT.md#research-q03)

> **建议**：同一持久会话可能降低需要追问的报告交付成本，须对照脚本与验收。[Q04](../../plugins/sandbaseai--sandbase-harness/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/sandbaseai--sandbase-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1451042733-root"></a>

## [SCNet Connect](../../plugins/phoeky--dsh-scnet-connect/INSIGHT.md)

[![GitHub ★ 38](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=38&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Phoeky/dsh-scnet-connect) [![npm 30d 4,061](https://img.shields.io/static/v1?label=npm+30d&message=4%2C061&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-scnet-connect) [![最新发布 2026-12-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-scnet-connect)

> **用途**：已有平台授权的用户在 DSH 挑选试用模型。[Q01](../../plugins/phoeky--dsh-scnet-connect/INSIGHT.md#research-q01)

> **亮点**：集中维护候选及优先项。[Q01](../../plugins/phoeky--dsh-scnet-connect/INSIGHT.md#research-q01)

> **思考**：空目录仍有内置项，谁来确认当前权益？[Q02](../../plugins/phoeky--dsh-scnet-connect/INSIGHT.md#research-q02)

> **建议**：并列显示来源和权益可能减少误选。[Q04](../../plugins/phoeky--dsh-scnet-connect/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/phoeky--dsh-scnet-connect/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1150374613-root"></a>

## [Sealos Skills](../../plugins/labring--sealos-skills/INSIGHT.md)

[![GitHub ★ 83](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=83&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/labring/sealos-skills)

> **用途**：该包为在 Sealos Cloud 部署或运维应用的 DSH 用户提供 use-sealos 技能。package.json 声明 bundle patch，index.js 注入 skills 服务并注册 provider；list 返回单个候选，get 按名称返回技能定义，资源基目录指向技能文件夹。随后实际部署由模型读取技能、调用其 Python 脚本和 kubectl 完成，而不是 provider 自动执行。相比用户手动查阅部署文档并拼接命令，增量是按平台资源模型、模板路径和失败诊断组织的一份可加载操作知识。Kubernetes、Template API、数据库控制器和模型决策能力不属于本包原创；没有用户任务实测来证明15分钟路径或成功率。

> **亮点**：[Q01](../../plugins/labring--sealos-skills/INSIGHT.md#research-q01) 将平台特定资源知识和部署验证路径接入DSH技能服务，属于知识编排与接口适配增量。

> **思考**：[Q02](../../plugins/labring--sealos-skills/INSIGHT.md#research-q02) 发布白名单没有包含托管分支引用的同级技能；脚本ready也不保证页面合格，必须限定本地路径并继续检查真实页面。

> **建议**：[Q04](../../plugins/labring--sealos-skills/INSIGHT.md#research-q04) 对发布资源闭包和页面语义建立联合验收契约，可能减少错误报完；尚未实现或验证。

[查看完整分析](../../plugins/labring--sealos-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334096871-root"></a>

## [SeekTTY](../../plugins/hilbert-beinghappy--seektty/INSIGHT.md)

[![GitHub ★ 194](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=194&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Hilbert-beinghappy/seektty) [![npm 30d 1,248](https://img.shields.io/static/v1?label=npm+30d&message=1%2C248&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/seektty) [![最新发布 2026-10-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/seektty)

> **用途**：SeekTTY面向在终端项目目录内使用DSH的开发者，把Session、审批、设置和会话投影放在同一终端表面。基线是官方终端入口或Web界面配合终端切换；成功应是同一Host会话的状态和交互可被正确展示/响应，不是另造一套Agent。根包有deepseek命令和Cordis patch，是以Bundle安装的终端客户端，真实类别取client。

> **亮点**：[Q01](../../plugins/hilbert-beinghappy--seektty/INSIGHT.md#research-q01)终端surface与启动/生命周期桥复用Host状态，避免另立会话权威；可选Bundle不归其贡献。

> **思考**：[Q02](../../plugins/hilbert-beinghappy--seektty/INSIGHT.md#research-q02)同进程与有界退出不等权限隔离或任务取消，PTY恢复/跨版本契约仍需最低验收。

> **建议**：[Q04](../../plugins/hilbert-beinghappy--seektty/INSIGHT.md#research-q04)版本化关键交互清单可能约束表面与Host状态漂移，尚未实施和比较。

[查看完整分析](../../plugins/hilbert-beinghappy--seektty/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1330431542-root"></a>

## [SkillCorpus](../../plugins/evermind-ai--skillcorpus/INSIGHT.md)

[![GitHub ★ 694](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=694&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/EverMind-AI/SkillCorpus)

> **用途**：维护大量技能的 Agent 团队可以按任务搜索可用操作指引，减少先知道技能名的要求。

> **亮点**：[Q01](../../plugins/evermind-ai--skillcorpus/INSIGHT.md#research-q01)、[Q02](../../plugins/evermind-ai--skillcorpus/INSIGHT.md#research-q02) 把按任务检索、环境线索和正文/文件送达接到宿主入口，并保留技能ID，用户无需先知道名字。尚无本轮证据证明DSH任务办结率更高。

> **思考**：[Q03](../../plugins/evermind-ai--skillcorpus/INSIGHT.md#research-q03) gate失败会退回排名前K，没有模型配置时不构建gate；它不是远端内容安全阻断。文件准备失败仍可送正文，第三方指令可读不等于所需文件可执行。

> **建议**：[Q04](../../plugins/evermind-ai--skillcorpus/INSIGHT.md#research-q04) 联合记录门控/送达状态与独立合格任务结果，比较本地目录、按需和自动检索的全部成本。已有诊断与技能ID可复用，此方法增量及收益尚未验证。

[查看完整分析](../../plugins/evermind-ai--skillcorpus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351967092-root"></a>

## [Skills Management](../../plugins/weibaohui--skills-management/INSIGHT.md)

[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/weibaohui/skills-management) [![npm 30d 11,111](https://img.shields.io/static/v1?label=npm+30d&message=11%2C111&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@weibaohui/skills-management) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@weibaohui/skills-management)

> **用途**：有多个本机 coding agent 的 DSH 维护者，需要从熟悉的目录引入一个技能并核对模型可见性。

> **亮点**：[Q01](../../plugins/weibaohui--skills-management/INSIGHT.md#research-q01) 与 [Q02](../../plugins/weibaohui--skills-management/INSIGHT.md#research-q02) 显示统一来源、复制与注册入口可集中管理多执行器。市场候选和已安装模型目录分开。

> **思考**：[Q03](../../plugins/weibaohui--skills-management/INSIGHT.md#research-q03) DSH 覆盖直接删旧版，复制会跟随链接，模型开关成功回包也可能与实际文件不同。[Q04](../../plugins/weibaohui--skills-management/INSIGHT.md#research-q04) 需要独立副本和直接复查。

> **建议**：[Q05](../../plugins/weibaohui--skills-management/INSIGHT.md#research-q05) 用链接、复制失败和畸形前置字段的成对样本，可验证界面显示与实际文件、模型候选是否一致。

[查看完整分析](../../plugins/weibaohui--skills-management/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1273149259-root"></a>

## [sofagent（根治理基础设施）](../../plugins/kongfangxun--sofagent/INSIGHT.md)

[![GitHub ★ 55](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=55&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KongFangXun/sofagent)

> **用途**：已有编码Agent的集成者，希望为项目保留本地规则与治理记录。见 [Q01](../../plugins/kongfangxun--sofagent/INSIGHT.md#research-q01)。

> **亮点**：统一治理资产与审计/反馈/恢复接线；模型、LangGraph、Git和CI能力继承已有技术。见 [Q01](../../plugins/kongfangxun--sofagent/INSIGHT.md#research-q01)、[Q03](../../plugins/kongfangxun--sofagent/INSIGHT.md#research-q03)。

> **思考**：低可信FAIL可继续、自动确认只读reviewer文本，checkpoint重跑非副作用恰一次；签名链不抵御同身份改写，DSH工厂Promise调用另有降级缺口。见 [Q02](../../plugins/kongfangxun--sofagent/INSIGHT.md#research-q02)。

> **建议**：以统一能力/信任/副作用回执减少completed误判，不重造引擎；六类故障与原CI对照，无收益即退回简单组合。见 [Q04](../../plugins/kongfangxun--sofagent/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/kongfangxun--sofagent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1100971867-root"></a>

## [Tingly Box](../../plugins/tingly-dev--tingly-box/INSIGHT.md)

[![GitHub ★ 379](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=379&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tingly-dev/tingly-box)

> **用途**：需要管理多个模型、客户端或团队入口的个人和管理员，集中配置规则与凭据。

> **亮点**：[Q01](../../plugins/tingly-dev--tingly-box/INSIGHT.md#research-q01) 和 [Q02](../../plugins/tingly-dev--tingly-box/INSIGHT.md#research-q02) 将协议入口、规则和服务选择集中；具体兼容与收益未测。

> **思考**：[Q03](../../plugins/tingly-dev--tingly-box/INSIGHT.md#research-q03) 首块后不再重试且所有候选不健康时仍可能请求；[Q04](../../plugins/tingly-dev--tingly-box/INSIGHT.md#research-q04) 两份 DSH 配置分别写入。

> **建议**：[Q06](../../plugins/tingly-dev--tingly-box/INSIGHT.md#research-q06) 假设将规则版本和语义核对关联现有 trace 有助定位错路，需对照证伪。

[查看完整分析](../../plugins/tingly-dev--tingly-box/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1233571420-root"></a>

## [Token Bank](../../plugins/wink-run--tokenbank/INSIGHT.md)

[![GitHub ★ 111](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=111&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wink-run/tokenbank)

> **用途**：使用多个模型来源的开发者可以通过一个网关管理 DSH 接入与候选切换。

> **亮点**：把源级冷却与候选切换集中于独立网关，让上游拒绝可在链内处理。见 [Q01](../../plugins/wink-run--tokenbank/INSIGHT.md#research-q01)、[Q02](../../plugins/wink-run--tokenbank/INSIGHT.md#research-q02)。

> **思考**：接管会重写 YAML。解析异常退空和流式开始后难重试是实际边界。见 [Q02](../../plugins/wink-run--tokenbank/INSIGHT.md#research-q02)、[Q03](../../plugins/wink-run--tokenbank/INSIGHT.md#research-q03)。

> **建议**：将首字节前后故障分开，对照网关和直连的完成率、流语义和回退。见 [Q04](../../plugins/wink-run--tokenbank/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/wink-run--tokenbank/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333969047-root"></a>

## [TokenLedger](../../plugins/zh667--tokenledger/INSIGHT.md)

[![GitHub ★ 202](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=202&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zh667/TokenLedger) [![npm 30d 1,709](https://img.shields.io/static/v1?label=npm+30d&message=1%2C709&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tokenledger) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tokenledger)

> **用途**：多模型/中转路由的DSH用户可以按会话、日期和项目解释宿主报告用量，减少手工拼表。

> **亮点**：[Q01](../../plugins/zh667--tokenledger/INSIGHT.md#research-q01)、[Q02](../../plugins/zh667--tokenledger/INSIGHT.md#research-q02) fork前缀去重、同样本替换和rollup/checkpoint事务让重建账本更可解释，缺价格保持未知而非零。并未证明财务对账准确或真实费用降低。

> **思考**：[Q02](../../plugins/zh667--tokenledger/INSIGHT.md#research-q02) 区间费用先按模型合并，再用一个day选价且未传时刻，不能保证跨生效日/峰谷正确分段；宿主未报usage和当前路由重建也影响结果。金额不得直接作结算凭据。

> **建议**：[Q04](../../plugins/zh667--tokenledger/INSIGHT.md#research-q04) 用已有day粒度逐段选价，显式分开估算/上游金额/不可解释差额，以固定日志与人工oracle比较误差和资源成本；历史时刻缺失不能补造，尚未实现验证。

[查看完整分析](../../plugins/zh667--tokenledger/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1363429979-plugin-usage-billing"></a>

## [Usage Billing](../../plugins/0x7a7a6572--dsh-forge-studio--plugin-usage-billing/INSIGHT.md)

[![GitHub ★ 10](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/0x7A7A6572/dsh-forge-studio) [![npm 30d 1,937](https://img.shields.io/static/v1?label=npm+30d&message=1%2C937&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zzerx/dsh-plugin-usage-billing) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zzerx/dsh-plugin-usage-billing)

> **用途**：维护者可看会话/项目/模型的日志用量与费用估算，合格结果需可解释计量和价差，见 [Q01](../../plugins/0x7a7a6572--dsh-forge-studio--plugin-usage-billing/INSIGHT.md#research-q01)。

> **亮点**：usage、snapshot、backfilled与priced分开并以稳定ID分片，方便解释历史估算和unknown，见 [Q01](../../plugins/0x7a7a6572--dsh-forge-studio--plugin-usage-billing/INSIGHT.md#research-q01)。

> **思考**：全局峰谷/跨provider同名兜底可能错价，当前alias重折可覆盖旧ID费用，写时快照不等历史不可变，见 [Q02](../../plugins/0x7a7a6572--dsh-forge-studio--plugin-usage-billing/INSIGHT.md#research-q02)。

> **建议**：提供商计量/合同/FX的不可变行收据，普通重折保旧、重估显式修订，以新夹具和授权对账证伪，见 [Q03](../../plugins/0x7a7a6572--dsh-forge-studio--plugin-usage-billing/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/0x7a7a6572--dsh-forge-studio--plugin-usage-billing/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425349796-root"></a>

## [UUMit remote access for DSH](../../plugins/uumit-ai--dsh-uumit-remote/INSIGHT.md)

[![GitHub ★ 488](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=488&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/uumit-ai/dsh-uumit-remote) [![npm 30d 544](https://img.shields.io/static/v1?label=npm+30d&message=544&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@uumit-ai/dsh-uumit-remote) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@uumit-ai/dsh-uumit-remote)

> **用途**：已有dsh web和UUMit账号的用户，可从手机或另一台电脑操作原实例。

> **亮点**：它将平台配对、进程内通道、内部Cookie代理与本机管理组合，使远端访问同一网页实例且不直接拿到DSH Cookie。[Q01](../../plugins/uumit-ai--dsh-uumit-remote/INSIGHT.md#research-q01)、[Q02](../../plugins/uumit-ai--dsh-uumit-remote/INSIGHT.md#research-q02)

> **思考**：授权实时性依赖UUMit网关，本地沿用旧配置且WebSocket只握手准入；成员撤销不能仅凭源码说成现有连接立即终止。[Q03](../../plugins/uumit-ai--dsh-uumit-remote/INSIGHT.md#research-q03)

> **建议**：可探索明确授权快照时效与活动连接清退状态，区分新请求拒绝和已有连接终止，以撤销及平台故障对照验证；未实现。[Q05](../../plugins/uumit-ai--dsh-uumit-remote/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/uumit-ai--dsh-uumit-remote/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1323129961-root"></a>

## [vlln's DSH plugins](../../plugins/vlln--plugin-registry/INSIGHT.md)

[![GitHub ★ 60](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=60&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vlln/plugin-registry)

> **用途**：面向常找该维护者插件的 DSH 用户，集中展示目标与安装版本，便于回原仓库核对；已经知道 spec 时可直接使用原入口，见 [Q01](../../plugins/vlln--plugin-registry/INSIGHT.md#research-q01)。

> **亮点**：贡献是把小范围插件展示事实与真实版本探测分开，给现有宿主发现页提供集中版本入口；已绑定Git提交不等于被收录插件运行通过，见 [Q01](../../plugins/vlln--plugin-registry/INSIGHT.md#research-q01)与 [Q02](../../plugins/vlln--plugin-registry/INSIGHT.md#research-q02)。

> **思考**：npm顺序按字符串而非语义版本，兼容仅取engines.dsh，单源失败会阻止整批刷新；用户需核实际版本与快照，不能把索引当验收，见 [Q03](../../plugins/vlln--plugin-registry/INSIGHT.md#research-q03)。

> **建议**：未验证方向是核清宿主已有排序后，再用语义版本/稳定标签与逐源探测状态减少选版误判；须比较收益和格式维护负担，见 [Q05](../../plugins/vlln--plugin-registry/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/vlln--plugin-registry/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1433923128-root"></a>

## [VRAM Switcher](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md)

[![GitHub ★ 76](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=76&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaoxiao150/vram-switcher)

> **用途**：显存受限，LLM、语音与图像工作负载不能一起驻留，需要按任务调度且保留独立控制端。

> **亮点**：[Q01](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md#research-q01) 与 [Q02](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md#research-q02) 支持的增量是把停止、启用和恢复封装到 DSH 可观察的协调流程。

> **思考**：[Q02](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md#research-q02) 的自定义租期与 watchdog 时间不一致，[Q03](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md#research-q03) 的端口探测不能证明显存释放或模型可工作。

> **建议**：[Q05](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md#research-q05) 提出按租约 ID 和模式约束释放，并用两个控制方做误释放和结果健康试验。

[查看完整分析](../../plugins/xiaoxiao150--vram-switcher/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1404193210-dsh-plugin"></a>

## [WorkBuddy to DSH](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md)

[![GitHub ★ 63](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=63&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ianzhyh/workbuddy-to-dsh)

> **用途**：供已有WorkBuddy账号的Windows DSH用户在同一会话中使用模型与查看账号资源，具体输入到结果链路见 [Q01](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md#research-q01)。

> **亮点**：把独立桥、动态模型目录、账号资源和工具接到DSH原生Provider与面板，减少分散手配和跨界面交接；构建/账号探测与取消链路有具体实现。模型、配额和网络稳定性仍来自上游，净收益未实测。见 [Q01](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md#research-q01)、[Q03](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md#research-q03)。

> **思考**：自动管理不等于无副作用。启动可迁移旧路由并自动接入搜索，媒体工具会直接提交任务；传输失败重试可能遇上游已受理而再次计费，账号接管也须核钱包。当前真实请求和账本未验证，先保留观察。见 [Q02](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md#research-q02)、[Q03](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md#research-q03)。

> **建议**：可研究将逻辑请求、每次尝试、账号和上游任务状态联结的对账记录，在结果未知时先核对再决定重试。它相对盲目再发多一层受理判断，但需上游可查询身份或幂等协议。用响应丢失场景测重复任务、扣费、恢复等待与人工成本；无法关联上游状态或成本更高会削弱假设。尚未实现验证。见 [Q04](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/ianzhyh--workbuddy-to-dsh--dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1363739656-packages-enterprise-connection"></a>

## [WorkDSH 企业连接](../../plugins/techflag--workdsh--packages-enterprise-connection/INSIGHT.md)

[![GitHub ★ 302](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=302&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/techflag/workdsh)

> **用途**：管理员向已有 WorkDSH Desktop 的组织成员分发一个企业归档，成员通过个人空间安装后从设置连接企业账号。

> **亮点**：[Q01](../../plugins/techflag--workdsh--packages-enterprise-connection/INSIGHT.md#research-q01) 把两个固定依赖和身份客户端装入单个管理员交付物，保留可比对的工件清单。账号认证和协作业务分别由依赖及 Desktop 与后台完成。

> **思考**：[Q02](../../plugins/techflag--workdsh--packages-enterprise-connection/INSIGHT.md#research-q02) 固定版本下的精确 peer 和 Desktop 导出要求可能在部署中阻止企业激活；安装不能当成授权，也不能据此宣称企业数据和个人数据已实证隔离。

> **建议**：[Q03](../../plugins/techflag--workdsh--packages-enterprise-connection/INSIGHT.md#research-q03) 可试验在企业接入流程独立显示归档核验、成员核验和退出撤销状态。若误判和二次核对均未减少，放弃扩展；目前只有源码推导。

[查看完整分析](../../plugins/techflag--workdsh--packages-enterprise-connection/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-403559729-root"></a>

## [Yao Agents](../../plugins/yaoapp--yao/INSIGHT.md)

[![GitHub ★ 8,280](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8%2C280&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YaoApp/yao)

> **用途**：需要协调多台机器工作区的开发团队，可以把任务登记、节点选择和 DSH 会话接在一起。

> **亮点**：[Q01](../../plugins/yaoapp--yao/INSIGHT.md#research-q01) 和 [Q02](../../plugins/yaoapp--yao/INSIGHT.md#research-q02) 显示，Yao 把多机的工作区选择、任务配额与 DSH 进程启动放在同一服务中，减少人工搬运任务与节点信息的环节。

> **思考**：[Q03](../../plugins/yaoapp--yao/INSIGHT.md#research-q03) 显示，缺少协议完成事件但干净退出的分支也可以在上层返回正常 stop。结合 [Q02](../../plugins/yaoapp--yao/INSIGHT.md#research-q02) 的节点回退，流结束与正确节点上的业务交付需要分别核对。

> **建议**：[Q05](../../plugins/yaoapp--yao/INSIGHT.md#research-q05) 提议用可验证的节点、工作区与产物收据记录任务是否真正办结，测试掉线和不完整退出时能否减少误判。

[查看完整分析](../../plugins/yaoapp--yao/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1416699252-root"></a>

## [ybkkasi](../../plugins/01men--ybkkasi/INSIGHT.md)

[![GitHub ★ 81](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=81&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/01men/ybkkasi)

> **用途**：运营者需要把可执行任务、所属组织和使用量联系起来。

> **亮点**：[Q01](../../plugins/01men--ybkkasi/INSIGHT.md#research-q01) 把组织治理与 Agent 任务入口接到同一控制面。

> **思考**：[Q02](../../plugins/01men--ybkkasi/INSIGHT.md#research-q02) 权限点、组织范围、任务锁和审计各有边界，不能用部分路径推断全域隔离。

> **建议**：[Q03](../../plugins/01men--ybkkasi/INSIGHT.md#research-q03) 将稳定操作 ID 绑定组织并回读运行状态，测试重复唤醒。

[查看完整分析](../../plugins/01men--ybkkasi/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334073773-root"></a>

## [鲸鱼记事本 DeepTrace](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SenmuuuuW/dsh-whale-report) [![npm 30d 970](https://img.shields.io/static/v1?label=npm+30d&message=970&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-report) [![最新发布 2026-09-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-report)

> **用途**：适合想定位一周用量或工具失败的 DSH 使用者，先用一个已保存周期核对原始会话，见 [Q01](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md#research-q01)。

> **亮点**：把用量、失败和可回查周期接进 DSH 报告。独立设置提案把单参数变更和观察窗口记录下来，见 [Q01](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md#research-q01) 和 [Q03](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md#research-q03)。

> **思考**：报告的估计能否对上真实费用，局部超时变低是否来自设置？部署权限、索引覆盖和变化后的任务分布都会改变判断，见 [Q02](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md#research-q02) 至 [Q04](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md#research-q04)。

> **建议**：把观察改为同类命令的配对回放，可检验单参数调整对合格任务是否有益。比较正确完成、尾部耗时和重复，见 [Q04](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/senmuuuuw--dsh-whale-report/INSIGHT.md) · [返回表格](#category-index)

[全部分类](INDEX.md) · [返回首页](../../../README.md)

## 更新时间

2026-12-23
