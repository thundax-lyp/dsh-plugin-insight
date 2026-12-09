# 推荐尝试

[返回首页](../../../README.md)

> 看看插件能解决什么问题，以及试用前需要确认什么。

<a id="column-index"></a>

**快速比较**

> 点击插件名查看详细说明。

| 插件 | 主要用途 | 推荐理由 |
| --- | --- | --- |
| [dsh-plugin-veriscope](#plugin-1422943787-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 重放VeriScope归档或对已有逐条评分做三态阈值门禁，保存输入/策略绑定回执并重查当前有效性。 | 已有可信逐条分数与显式策略可试用，先用builtin和独立状态备份；PASS限输入范围，replay需固定环境且发布另负责。 |
| [dsh-markdown-live](#plugin-1426477683-root)<br>[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md) | 在 DSH 输入框实时着色/成形 Markdown，并让已发送用户文本复用宿主 Markdown 渲染器。 | Markdown重度用户可在固定样本上试用其显示层增强，前提是先验证发送字节、IME和撤销不变。 |
| [CC Safety Net](#plugin-1122873619-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DSH 的工具调用前应用本地安全规则，报告拒绝原因、配置降级和部分未声明工具。 | 维护 DSH 工作区的开发者可以在保留原审批的临时 profile 中，只用无副作用的模拟工具验证一条拒绝规则。 |
| [Paper-Agent-Skills](#plugin-1141061224-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 为 DSH 注册论文修订、审稿回复和演示故事板技能，并捆绑 Python 材料与编辑校验工具。 | 已有实验记录和单稿件的研究者可以在副本上试用 Paper-Agent 的论文修订流程。 |
| [OpenBitFun Agent 工作区](#plugin-1147866277-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 独立 Agent 工作区，支持跨设备控制、远程工作区与可选 DSH 会话。 | 有常开开发主机的开发者可以用测试账号从手机观察隔离仓库里的一次长任务并处理低风险审批。 |
| [DSH Preset Studio](#plugin-1159838840-packages-studio)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在侧栏编辑本地预设文件、注入、文档、技能和工具接线，并管理预设安装。 | 经常维护本地 DSH 预设且能回查文件变更的使用者，可在可信且无符号链接的备份目录试用工作室。 |
| [ModLens](#plugin-1163808211-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 为 DSH 文本模型补充贴图和图像读取能力，将截图转换成可追问的结构化文字证据。 | 经常在 DSH 文本会话里核对非敏感截图的用户，可以借 ModLens 保留图像引用并追问某个字段。 |
| [Tokdash](#plugin-1166078953-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 本地 AI 编码工具用量与费用看板，汇总会话、模型、缓存用量及使用报告。 | 保存 DSH 会话日志并愿意核对计数的个人开发者可试用本地 Tokdash 回顾用量。 |
| [OpenWrite](#plugin-1171186947-root)<br>[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md) | 为 DeepSeek Harness 提供长篇小说写作预设、创作工作台与 Core 桥接。 | 有独立备份的长篇作者可在空白副本试一次单章修订。 |
| [Mirage DSH Providers](#plugin-1231135337-typescript-packages-dsh)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 为 DeepSeek Harness 提供 Mirage 工作区的文件、命令、受管进程及长输出存储接口。 | 已有 Mirage 挂载、要让 DSH 同时查同一份文件并生成短结果的人员，可以先在独立配置里试合成数据。 |
| [RainSkills](#plugin-1237266636-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在多种 Agent 中提供 Rainbond 部署、排障与交付验证流程，DSH 包注册引导 Skill。 | 已有测试 Rainbond 的多组件项目维护者，可以在非生产应用试一次部署和访问核验。 |
| [新诉讼可视化](#plugin-1294942686-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 把案件材料整理成有出处、可编辑和可打印的图表 | 可用虚构卷宗检验时间轴和出处核对流程。 |
| [dsh-deja](#plugin-1300173275-extensions-dsh)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 为 DSH 提供本机历史正文搜索、跨编码助手会话检索和可选自动回忆。 | 有本机 DSH 历史且经常按错误文字找旧会话的开发者可以先在独立测试配置中使用侧栏正文搜索。 |
| [Codex Taskboard](#plugin-1311108439-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 提供可在浏览器或 Codex 中使用的本地优先任务看板，并让界面和 taskctl 共用 HTTP API。 | 已经用 Codex 处理软件任务、经常需要人工复核的人，可以在本机试一次版本化的 issue 交接。 |
| [Axern](#plugin-1314587317-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 面向 Agent 评估、训练与数据合成的隔离沙箱执行平台 | 有 Linux 运维能力的 Agent 评估团队可在隔离环境对一次性非敏感任务试用 Axern。 |
| [DSH Ego Browser](#plugin-1326394141-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DSH 会话中操作本机浏览器，查看页面结构、实时画面并进行人工接管。 | 在自有应用上反复核对交互的 DSH 开发者，可以用专用测试浏览器检查一次页面变化。 |
| [DSH Better Sidebar](#plugin-1326893710-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 为 DeepSeek Harness 提供会话侧栏和底部工作台，集中查看文件、Git 变更、任务与侧聊，并支持插件扩展标签与预览。 | 已经使用匹配 DSH alpha 版本的开发者，可以在独立低权限配置里试着只读定位两份不同工作树的同名文件。 |
| [dsh-stock-market](#plugin-1331846104-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 在DSH侧栏显示行情，并提供沪深A股快照、走势、排行、资金流、基本面、事件、研报和资讯工具。 | 适合个人DSH用户受控试用公开资料查询，核对源、行情时间、口径和关闭策略；不作为交易依据或稳定数据服务保证。 |
| [DSH Turn Rewind](#plugin-1333100390-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 为DSH消息提供文件检查点、变更预览、选择恢复及会话重新开始。 | 反复让Agent修改同一工作目录的开发者可在副本试用消息锚定文件恢复。 |
| [dsh-visualize](#plugin-1333132287-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 在 DSH 对话中生成、更新交互式 HTML 卡片与独立页面，支持图片嵌入和本机交互状态保存。 | 已使用 DSH Web 的个人用户可用它试做可核对答案的算法讲解或参数探索卡片。 |
| [dsh-automation](#plugin-1333150357-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 按日程创建新的 DSH 根 Agent 执行完整任务，保存权限快照与运行历史。 | 有固定只读工作区任务的用户可先建一个测试日程。 |
| [dsh-meme](#plugin-1333232606-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在 DSH 输入框选择并发送表情，支持图库筛选、多库检索、学习图片与 ZIP 图库管理。 | 经常在 DSH Web 复用自有表情的用户可以用本地选择器给当前会话草稿配图。 |
| [Qiushi DSH Evidence Audit](#plugin-1333357514-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 监听会话与工具结果，写入规范化、哈希串联的只观察证据回执。 | 需要本地防篡改线索者可在非关键环境试用，但必须把它视为检测记录而非事件真实性或完整性的证明。 |
| [DSH Memento](#plugin-1333471394-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 提供带审批策略与审计的跨会话记忆 | 可在隔离 profile 验证稳定约束复用。 |
| [DSH Taskboard](#plugin-1333732838-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 为 DSH 提供本地 SQLite 项目看板、Agent 任务工具、原生会话执行与自动化。 | 已有本地 DSH 项目且愿意人工验收的操作者可以在独立测试库中试用 Taskboard 管理多会话任务。 |
| [DSH 插件市场](#plugin-1333807290-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 在 DeepSeek Harness 内浏览并检索社区插件、安装和更新包，管理 profile 配置备份与更新提醒。 | 经常维护多个社区插件的 DSH 管理者可在独立 Web profile 试用一个非关键包。 |
| [DSH 文件挂载与去重](#plugin-1333856567-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 插件记录已读范围，变更时重映射会话上下文。 | 经常在长会话复读同一组源码的 DSH 维护者可以在临时会话对照。 |
| [dsh-claude-compat](#plugin-1333891395-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DeepSeek Harness 复用 Claude Code 的技能、规则、插件和部分运行时配置，并支持接续历史会话。 | 已有受信任 Claude Code 项目且使用兼容 DSH 版本的开发者，可以在隔离 profile 启动前关闭 enableHooks 和 enableMcp，确认后再试只读技能及无敏感信息的历史。 |
| [sage-mem](#plugin-1333928224-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 为 DeepSeek Harness 提供本地 Markdown 记忆、按问题召回和记忆管理，并提供可选外部访问与增量拉取。 | 反复在 DSH 新会话引用项目约定的用户，可以在隔离配置关闭自动整理和外部镜像、不设置远端，使用虚构资料试验召回。 |
| [dsh_kline](#plugin-1333960520-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 在 DSH 会话中查看 K 线、分析历史形态并把绘图应用到当前图。 | 需要在 DSH 复盘历史走势的用户，可以用可丢弃 profile 和固定日线样本核对一张图的标注。 |
| [dsh-context](#plugin-1333961389-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 展示 DSH 会话上下文的组成、演变和请求指标，并提供上下文仪表盘、历史查看及会话命令。 | 需要排查 DSH 长会话上下文变化的开发者，可以在测试 profile 选一段已知工具结果对照。 |
| [oh-my-dsh](#plugin-1334023333-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 为 DeepSeek Harness 提供精选插件组合、Web 与非交互 profile，以及安装、更新和回滚启动器。 | 反复配置 DSH 研发工具的开发者，可以先为每个发行渠道建立并核对独立 DSH_HOME，再安装、修复或启动，并且只在项目副本里做只读任务。 |
| [dsh-harmony](#plugin-1334136067-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 为 DeepSeek Harness 提供运行时插件补丁协调、排序、配置和诊断，并可记录会话所绑定的补丁配置。 | 维护自有 DSH 扩展且能建立测试 Profile 的开发者，可以选一个无副作用的界面补丁来试验启停。 |
| [DSH Memory 灵枢](#plugin-1334211162-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 将 DSH 会话接入认知图，支持记忆写入、主动检索与自动召回。 | 反复跨 DSH 会话交接同一项目的开发者，可以先用虚构项目事实验证自动回忆和来源。 |
| [dsh-qqbot](#plugin-1334237364-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 在 QQ 私聊和群聊中使用 DeepSeek Harness，支持会话续聊、轮次处理、问题交互及机器人绑定设置。 | 有自家 QQ 机器人和独立 DSH 配置的维护者可以用两条无敏感内容的私聊检验同一会话续问。 |
| [DSH Pi TUI](#plugin-1334315996-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在终端使用 DeepSeek Harness 会话，区分直接运行与独立客户端退出。 | 已经使用 DSH 的终端开发者可在独立测试工作区试着继续上一条主会话。 |
| [dsh-wechat](#plugin-1334381750-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 将个人微信接入同一 DeepSeek Harness 会话，可收发消息、处理审批和问答并接收结果文件。 | 已有 DSH 和个人微信的操作者，可以用公开文本试着离桌接续同一个会话。 |
| [@awiki/dsh-plugin](#plugin-1334428397-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 将AWiki身份、私信、群聊与邮件接入DSH，提供Web界面和通信工具。 | 已有AWiki需求者可在关闭入站监听的前提下试用收发工具，先固定身份、审批和失败重放边界。 |
| [dsh-im](#plugin-1334561781-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 将飞书、微信、Telegram 等消息渠道接入 DSH 工作区，提供机器人管理、会话绑定与回复投递。 | 已经有受权 DSH 工作区和单机器人测试聊天的操作者，可以提交一条无敏感查询并核对最终回执。 |
| [dsh-mermaid](#plugin-1334569498-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在DSH Web会话中把Mermaid代码围栏显示为SVG图，支持主题跟随、放大和错误查看。 | 经常在DSH阅读流程图的用户可保持严格模式和大小限制试用小型Mermaid就地渲染。 |
| [DSH Mobile](#plugin-1334817483-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 为 DeepSeek Harness 提供局域网与远程访问、设备配对和移动界面。 | 需要换设备查看同一 DSH 会话的人可以在可信局域网试读一份无敏对话。 |
| [DSH Skills Manager](#plugin-1334830521-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DeepSeek Harness 中管理用户、项目和预设技能，支持仓库来源、标签、更新与回收。 | 能区分实际技能根和 Agent 预设的 DSH 管理员，可在一次性 Profile 对一个自有技能试做预览、更新和恢复。 |
| [dsh-mcp](#plugin-1334869464-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DSH 设置中配置和启停 MCP 服务，并按需让模型发现和调用工具。 | 经常切换多个 MCP 服务的 DSH 用户，可以在隔离 profile 接两台只读服务，对比按需和全量的工具列表。 |
| [DSH 文件上传](#plugin-1334921369-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 在 DSH Web 会话上传文件、插入路径引用，并按需把文档转换为可分页读取的 Markdown。 | 在本机 DSH Web 查看非敏感工作文档的使用者可以试用上传和分页。 |
| [dsh-read-url](#plugin-1335047324-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 读取网页、JSON和RSS等内容，提取正文并输出紧凑文本或Markdown，支持批量读取与站点爬取。 | 经常读取公开网页资料且能核对原文的DSH用户，可在网络权限明确的profile中试用批次正文提取。 |
| [dsh-artifact](#plugin-1335079681-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 在 DSH 对话中渲染交互式 ECharts 图表、Mermaid 图和自定义 HTML 卡片，并可下载部分画布。 | 经常在 DSH Web 会话核对公开数据的用户，可以试做一个二维图和一张流程图。 |
| [DeepSeek Design](#plugin-1335095892-packages-deepseek-design)<br>[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md) | 把 HTML 设计与演示编辑器接入 DeepSeek Harness 原生面板，支持修改文本、管理版本和标注会话。 | 已在 DSH 用固定 HTML 模板制作汇报的团队，可以先用副本替换一组短文并校样。 |
| [dsh-plugin-mall](#plugin-1335098475-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 在DSH中搜索GitHub插件、查看兼容预检，并通过后台任务安装、更新或移除profile插件。 | 开放发现和预检有明确价值，能备份并使用guard路径的维护者可在可丢弃profile试用；早commit与运行验收缺口不支持持续安装结论。 |
| [DSH Agent Conductor](#plugin-1335177841-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 在 DSH 房间分派成员任务，回收独立结果与失败原因，供人汇总。 | 要并行收集公开稿阅读意见的人可先试两个成员。 |
| [DSH Web Tools](#plugin-1335219884-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 为 DeepSeek Harness 提供多来源网页搜索与抓取，支持可配置后备链及 X、小红书原生访问。 | 经常在 DSH Web 查找网页证据且能管理两组凭据的使用者，可以在隔离 Profile 试用两个独立搜索来源。 |
| [DSH Univer Office](#plugin-1335241492-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 在 DSH 中预览与编辑 Office 文档，借助 Univer 工作副本审阅助手改动并导出文件。 | 经常复核助手修改公式的 DSH 用户可在隔离环境用合成工作簿副本试用草稿审阅。 |
| [dsh-md-annotator](#plugin-1335286261-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 在 Better Sidebar 中预览和编辑 Markdown，添加块/选区批注并整理到所属会话草稿。 | 适合已有Better Sidebar且文稿有备份的用户试用；保存源码、导出批注并核对报告所属会话，刷新前防丢稿。 |
| [DSH Archived Chats](#plugin-1335515059-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在 DSH 设置内搜索和整理会话，支持标签备注、项目批量归档、ZIP 转存、恢复及谱系查看。 | 有大量本地 DSH 会话且愿意先做脱敏副本的用户，可以试用查找、标签、批量归档及导出后在副本恢复。 |
| [DSH Archive Manager](#plugin-1335569052-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在 DSH 中管理会话归档、恢复与收藏，查找正文并诊断会话投影和日志。 | 经常找中文会话片段的 DSH 用户可用几条合成记录试侧栏正文补查。 |
| [DSH Memory Palace](#plugin-1335700197-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DeepSeek Harness 中维护跨会话的用户和工作区 Markdown 记忆，并整理每日会话日志。 | 常在两次 DSH 会话间交接项目规则的人可在无敏感数据的项目试用。 |
| [DSH Tavern 桌面启动器](#plugin-1335944000-tavern-plugin-packages-dsh-tavern)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在官方 DeepSeek Harness 桌面和 DSH NEXT 中安装、切换及管理 Tavern Profile。 | 在官方 DSH 桌面反复往返原版和 Tavern Profile 的维护者，可以先用有备份的测试配置练习一轮切换。 |
| [Minecraft Dev](#plugin-1336062434-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | Minecraft 开发技能与工具集，用契约、清单审计和错误归属辅助多分片集成。 | 维护多个 Minecraft 模块且要协调共享注册的开发者，可在虚拟两片项目试用 freeze、brief、dryRun 合并与合成日志路由。 |
| [dsh-rewind](#plugin-1336677036-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在当前 DSH 会话中预览并回退到指定消息，可恢复受跟踪的本地工作区文件。 | 需要重写已发需求的 DSH Web 开发者可以先在可丢弃会话中试用纯对话回退。 |
| [DSHBox](#plugin-1336708336-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 在 Android 设备上运行 DeepSeek Harness，集成 Debian 环境、双渲染变体、终端和移动工具。 | 离开工作站仍需要继续 DSH 会话的 Android 用户，可以在兼容测试机上用非敏感工作区试一次本地会话和重启恢复。 |
| [dsh-plugin-console](#plugin-1336720864-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在DSH web核对社区插件、管理活动profile并通过确认计划执行安装、更新、暂停和Harness升级。 | 维护闭环清楚且确认/恢复有实际源码，但真实代码执行、环境继承和全局升级需限可信本地范围。 |
| [dsh-message-copy-enhance](#plugin-1337978261-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 将助手消息选区复制为 Markdown，恢复链接、LaTeX 源码和代码围栏。 | 经常将技术回答片段摘入Markdown的Web用户可在常用编辑器先试单条消息内的链接、公式和代码，并核对源文；不用于逐字原稿归档或跨消息选区。 |
| [DSH Sidenote](#plugin-1339293057-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DSH Web 划选批注、打开侧边会话并把选定问答带回主线。 | 用 DSH 评审长方案的人，可以先在独立会话用侧聊追问一段脱敏原文。 |
| [DSH VSCode Mode](#plugin-1340266494-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DSH Web 对话旁提供 Monaco 编辑器、变更审查、SVN 侧栏和 HTML 计划及材料采集。 | 经常用 DSH Web 修改受版本管理的文本的开发者，可以先在临时项目里逐块核对一次会话改动。 |
| [@240xu/dsh-websearch](#plugin-1340340493-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 为 DeepSeek Harness 提供多后端聚合搜索和独立网页抓取，支持自定义 MCP 搜索及文档抽取来源。 | 经常在 DSH 查公开技术资料的开发者可在隔离配置中试做一次候选搜集和原文核对。 |
| [dsh-sessions-manager](#plugin-1340431396-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 管理 DSH 会话归档、恢复、工作区移动与回收站。 | 需要整理多个 DSH 工作区会话的人，可以在备份副本试一次归档和恢复。 |
| [dsh-mcp-connector](#plugin-1340838178-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 在 DeepSeek Harness 中管理 MCP 连接、授权和工具发现，支持 OAuth、API Key 与 HTTP／stdio。 | 需要维护多套 MCP 服务的 DSH 操作者可以选一条已授权的只读连接试用。 |
| [KRouter](#plugin-1341648244-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 让多个编程Agent共享Markdown记忆，通过DSH七个查询工具提供canonical路由、分层全文召回、弱匹配拒答和来源收据。 | lookup-only的共享笔记、拒答和来源收据值得非敏感单用户试用；审核当前状态与ranked旧页，nightly/导入/CLI另评，不能把canonical当事实认证。 |
| [dsh-thumb](#plugin-1341694685-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 将DSH窄屏侧栏改为覆盖式抽屉，切换会话后关闭，并调整设置布局和对话密度。 | 适合愿意自行维护的个人窄屏DSH用户受控试用，先核对列定位、设置与轨迹交互并保留关闭重载路径；不把免hash当免维护。 |
| [dsh-voice-mode](#plugin-1342970553-plugin-dsh-voice-mode)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 为 DSH 会话提供流式语音输入、可编辑转写、回复朗读和字幕，并支持按住说话及发声打断。 | 已有 DSH 和麦克风的用户，可在测试会话用持续聆听模式口述公开信息并关掉自动发送，核对草稿后点发送按钮。 |
| [PaperMachine](#plugin-1345235144-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 本地运行 Python/R 并以版本化产物和来源记录支持审阅的科研桌面客户端 | 能审阅Python/R分析的研究者可在macOS用去敏小数据试用PaperMachine。 |
| [DSH Short Video Studio](#plugin-1345883186-root)<br>[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md) | 在 DSH 会话中连接 ComfyUI，生成、整理和后处理短视频素材。 | 已有可用 ComfyUI 工作流的创作者，可以先在独立项目试一条短镜头。 |
| [dsh-api-dashboard](#plugin-1346196699-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 在DSH界面汇聚多平台余额/额度、会话及子代理用量估算，支持刷新告警、自定义端点与手动确认更新。 | 使用多平台API的单用户可在审阅密钥接收方后试用余额与会话估算看板。 |
| [dsh-cap-profile](#plugin-1349267122-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 扫描 DSH 本地会话历史，按模型展示工具调用、错误签名和时间范围对比。 | 适合将其作为本地日志排查索引试用，先核对真实数据和模型归因，不据错误率直接做能力排名。 |
| [DSH Prompt Enhance 草稿辅助](#plugin-1350342847-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在原输入框预览、写回或撤销模型重写。 | 反复整理 DSH 草稿的用户可用无敏感文本试一次。 |
| [OrcaReplay](#plugin-1350419329-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 外置 CLI 调试工具，记录 Agent 请求、工具和文件变化，支持模型响应回放、检查点分叉与模型比较。 | 能隔离工具副作用的 Agent 开发者，可用无真实秘密的复制项目试用故障录制与严格模型响应回放。 |
| [dsh-capmap-viz](#plugin-1356896576-dsh-capmap-viz)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 解析 CapMap 文档并在 DSH 侧栏展示能力图、状态、前沿和校验门。 | 对已有 CapMap 文档的团队有清晰只读导航价值，但必须把图视为声明并回查原文。 |
| [dsh-usage-analytics](#plugin-1356960582-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在DSH设置中展示本机1、7、30天Token图表、模型分布和技能调用状态，并支持重建派生缓存。 | 适合本机个人用户对小样本受控试用并核对用量字段和索引状态；不作账单、技能成果成功率或多人权限保证。 |
| [dsh-model-channel-manager](#plugin-1358316691-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 管理 DSH 模型渠道和轮询组，提供故障转移、模型测试、测速及健康统计界面。 | 已维护多个可替代文本渠道的用户，可在人工可核查任务中试用首内容输出前的自动切换。 |
| [DSH BTW](#plugin-1358856799-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 通过 DSH 的旁问命令基于当前会话上下文获得独立回答，可配置模型与受限工具。 | 需要在长任务途中澄清细节的用户可用合成任务试问。 |
| [DSH Blender Plugin](#plugin-1368569221-root)<br>[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md) | 在 DSH 中驱动 Blender，管理会话、操作、观察、渲染作业与场景检查。 | 反复核查 Blender 场景的 DSH 用户可以先用副本提交一次短预览。 |
| [EduWork 编辑消息](#plugin-1369398336-packages-dsh-message-edit)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在 DSH 中编辑并重发已发送消息，通过原生会话分叉接续，并把旧会话移入归档。 | 常在 DSH 中修改已发任务的用户可先用没有外部副作用的测试会话核对改写和分叉。 |
| [EduWork VeryMath](#plugin-1369398336-packages-dsh-verymath)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 为 DSH 集成数学研究技能、术语库、论文依赖图与外部工具环境检查。 | 重复核对双语术语的 DSH 团队可在备份工作区试用同一术语表的面板编辑和对话查询。 |
| [OpenCode Go DSH 模型接入](#plugin-1371644959-root)<br>[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md) | 将 Go 和明确启用的 Free 模型注册给 DSH，并显示可取得的控制台历史。 | 已有合法 OpenCode 使用条件的 DSH 用户可试一次普通会话。 |
| [dsh-eteams](#plugin-1372993989-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 为DSH提供领队主导的多会话团队、任务执行链、成员对话与SQLite持久状态。 | 可在备份和明确人工验收的任务中试用真实多会话协作；先修正个人状态路径、限定Web管理面并处理近期重启对账缺口。 |
| [DSH 论文伴读与译文版本](#plugin-1373309426-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 在 DSH 读论文、回看页证据并管理译文。 | 经常在 DSH 查阅长论文的研究者，可先用公开小 PDF 验证页码。 |
| [Midscene Bridge](#plugin-1374007757-plugins-dsh-midscene-plugin)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 让 Midscene 的受控界面测试通过本地桥复用 DSH 模型，支持职责选模与图像请求。 | 已有 DSH 模型服务、有独立测试 profile 及自有合成测试页面时先验证一组回归断言和模型归因。 |
| [3chat-customer-growth](#plugin-1374055714-root)<br>[![分类：客户服务](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%AE%A2%E6%88%B7%E6%9C%8D%E5%8A%A1&color=b45309)](../categories/CUSTOMER-SERVICE.md) | 连接3Chat组织的客户、会话和群数据，在DSH中拟稿并经确认上传/发送消息，查询批次结果，国内外连接器按语言分流。 | 适合已有3Chat组织团队用测试组织先只读再极小授权发送；动态契约、单次防重放和unknown收据具体，仍须核完整确认/权限和跨调用幂等。 |
| [@240xu/dsh-session-lazy-view](#plugin-1377185339-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 以独立网页只读查看本地会话尾帧，提供时间线、搜索、统计及Markdown导出。 | 本机只读尾部排查有明确可控试用路径，全文资源与投影完整性限制必须保留。 |
| [dsh-plugin-preflight](#plugin-1378350155-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 以 CLI 和模型工具预检 DSH 插件清单、patch、客户端包和预发布 peer 范围。 | 供反复发布或提交 DSH 插件的作者／维护者作为额外只读预检试用；先选择匹配宿主的目录，对已知正确和已知错误样本核对CLI报告及strict策略，确认工具存在或使用CLI。 |
| [dsh-browser-cdp](#plugin-1382064515-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 在 DeepSeek Harness 中连接浏览器后端，提供结构化网页操作工具和可查看、接手 Agent 页面操作的观察窗口。 | 使用 DSH 的测试人员可以在临时浏览实例里观察一个已授权的测试页面，核对 Agent 的行为后尝试人工接手。 |
| [dsh-cache-bricks](#plugin-1386463441-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 用缓存棋盘展示 DSH 模型请求活动，并提供请求详情、对比、对话定位和历史回看。 | 适合本地单用户维护者试用缓存诊断；先核对usage口径、隐私访问和记录淘汰，不把颜色当优化效果。 |
| [dock-spreadsheet](#plugin-1400109121-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在DSH dock-files中只读预览XLSX、XLS、ODS、CSV与TSV，支持切表、搜索筛选、坐标检查和显式链接导航。 | 同屏五格式与坐标/文本细节实用，可信私有Host普通文件可试；先核授权/资源和缓存/排序边界。 |
| [dsh-redstone-music](#plugin-1401037852-root)<br>[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md) | 把 MIDI 与 SoundFont 渲染结果编排成 Minecraft 红石音乐数据包。 | 本地工件可控，但远程前必须证明听感和回滚。 |
| [Answer me with HTML](#plugin-1401476500-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 将 Markdown 草稿生成包含图示、分步讲解和图片的单页 HTML，供本地浏览与复核。 | 经常讲解软件流程的开发者可以用一段无敏感内容的调用链试做一页 HTML。 |
| [DSH Office](#plugin-1404250132-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 在 Windows 的原生 Word、Excel 与 PowerPoint 中读取、编辑、渲染和保存当前文档。 | 使用 Windows 和 Word 的文档编辑者适合拿一份副本试编脚注。 |
| [AI 残渣清运](#plugin-1406611614-root)<br>[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md) | 按规则把代理副产物移入可恢复回收站，并支持项目结项归档。 | 规则稳定且有版本控制的项目可先 dry-run 后试用；正式产物零误收和可恢复是硬门槛。 |
| [dsh-fullscreen-input](#plugin-1407166868-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 为DSH增加可移动缩放的全屏草稿编辑面板，共用引用与附件，Enter换行、Ctrl/Cmd+Enter发送。 | 仅建议在固定宿主、单会话、无敏感且另有副本的纯文本长草稿范围试用：先核主框同步，关闭面板后在宿主主框核对并发送；初期不在面板内新增附件或编辑引用，不以关闭面板当发送回执。 |
| [DSH Zotero](#plugin-1409970706-root)<br>[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md) | 在 DSH 浏览 Zotero 文献与 PDF，检索并引用摘录、笔记、标注和出处到会话。 | 有两篇公开论文要对照的研究者可试用只读路径。 |
| [DSH Preset Workshop](#plugin-1410158572-root)<br>[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md) | 在 DSH 创建、预览和迁移 Agent 预设，并为导入项匹配目标环境中的可用工具。 | 需要复用审稿预设的维护者可以先迁移一个小样。 |
| [DeepSeek Harness Intelligent UI](#plugin-1412721907-root)<br>[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md) | 在 DSH 会话内生成可交互组件、更新视图和运行隔离小部件。 | 要在 DSH 比较小型结构化数据的用户，可以先用一张非敏感的交互表检验筛选。 |

<a id="plugin-1422943787-root"></a>

## [dsh-plugin-veriscope](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![npm 30d 956](https://img.shields.io/static/v1?label=npm+30d&message=956&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-veriscope) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-veriscope)

**主要用途**：重放VeriScope归档或对已有逐条评分做三态阈值门禁，保存输入/策略绑定回执并重查当前有效性。

**建议**：试用

**推荐理由**：已有可信逐条分数与显式策略可试用，先用builtin和独立状态备份；PASS限输入范围，replay需固定环境且发布另负责。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：可信逐条分数可试用builtin，原replay固定环境，PASS不直接授权发布。详见[Q06](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1426477683-root"></a>

## [dsh-markdown-live](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md)

[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/9426Haruka/dsh-markdown-live)

**主要用途**：在 DSH 输入框实时着色/成形 Markdown，并让已发送用户文本复用宿主 Markdown 渲染器。

**建议**：试用

**推荐理由**：Markdown重度用户可在固定样本上试用其显示层增强，前提是先验证发送字节、IME和撤销不变。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：经常写 Markdown 且能接受表格/图片限制的 DSH Desktop 用户可在非关键草稿试用；先复制带中英混排、列表、链接和代码围栏的固定样本，校验发送前后字节与撤销。依赖无障碍输入、超长文档或宿主版本频繁升级的人应先观察。 详见[Q09](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md#research-q09)。

[查看完整分析 →](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1122873619-root"></a>

## [CC Safety Net](../../plugins/kenryu42--cc-safety-net/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 2,185](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C185&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenryu42/cc-safety-net) [![npm 30d 205,484](https://img.shields.io/static/v1?label=npm+30d&message=205%2C484&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net)

**主要用途**：在 DSH 的工具调用前应用本地安全规则，报告拒绝原因、配置降级和部分未声明工具。

**建议**：试用

**推荐理由**：维护 DSH 工作区的开发者可以在保留原审批的临时 profile 中，只用无副作用的模拟工具验证一条拒绝规则。相比逐条手工辨认，他们可以按同一规则在进入工具之前收到判定并检查报告。若调用计数与预期不符、活动规则无法查明或宿主未提供前置入口，应回到原审批和系统权限管理。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在保留原审批的临时 profile 里用无副作用的模拟工具核对执行计数与策略原因。事实不符时停用临时插件，维持原审批和系统权限。[Q03](../../plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q03)

[查看完整分析 →](../../plugins/kenryu42--cc-safety-net/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1141061224-root"></a>

## [Paper-Agent-Skills](../../plugins/scodive--paper-agent-skills/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Scodive/Paper-Agent-Skills)

**主要用途**：为 DSH 注册论文修订、审稿回复和演示故事板技能，并捆绑 Python 材料与编辑校验工具。

**建议**：试用

**推荐理由**：已有实验记录和单稿件的研究者可以在副本上试用 Paper-Agent 的论文修订流程。它比直接让 Agent 改稿增加材料绑定、精确编辑和未解决项记录，但不能证明科学主张正确。若数字对应的方法或单位不符，或为了通过检查必须伪造证据，用户应停止应用并回到人工逐条修订。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/scodive--paper-agent-skills/INSIGHT.md#research-q04) 先选一份有已知错误的稿件副本，核对diff和未解决项；科学证据不一致时停止应用，返回人工逐条修订。

[查看完整分析 →](../../plugins/scodive--paper-agent-skills/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1147866277-root"></a>

## [OpenBitFun Agent 工作区](../../plugins/gcwing--openbitfun/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 3,986](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C986&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)

**主要用途**：独立 Agent 工作区，支持跨设备控制、远程工作区与可选 DSH 会话。

**建议**：试用

**推荐理由**：有常开开发主机的开发者可以用测试账号从手机观察隔离仓库里的一次长任务并处理低风险审批。相比登录 SSH 再找对应终端，会话投影与审批入口能让操作者在同一界面确认任务进度。若无法确认目标主机、工作目录或一次写入是否已经生效，操作者应暂停后续操作并回主机核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：用测试账号和可回滚仓库先跑一次短任务，再从第二设备核对任务 ID 与审批。断开后回主机确认文件结果，状态未知时暂停后续写入。见 [Q04](../../plugins/gcwing--openbitfun/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/gcwing--openbitfun/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1159838840-packages-studio"></a>

## [DSH Preset Studio](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HYcally/dsh-preset-studio) [![npm 30d 262](https://img.shields.io/static/v1?label=npm+30d&message=262&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-studio) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-studio)

**主要用途**：在侧栏编辑本地预设文件、注入、文档、技能和工具接线，并管理预设安装。

**建议**：试用

**推荐理由**：经常维护本地 DSH 预设且能回查文件变更的使用者，可在可信且无符号链接的备份目录试用工作室。相比手改 YAML，它把条目需要的消费者和接线步骤显示在同一界面，源码支持这一操作增量。若新会话能力与界面状态不一致或安装状态不清，应停止写入并回到宿主管理器和编辑器恢复备份。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先用可信、无符号链接的单一预设备份目录，核对接线、磁盘内容、新会话行为和卸载状态；任一不一致就停止写入并用宿主管理器与编辑器恢复。优先作者声明实测平台，其他平台先检查模板目录分隔符。依据见 [Q06](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1163808211-root"></a>

## [ModLens](../../plugins/liustack--modlens/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 5,159](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C159&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liustack/modlens) [![npm 30d 228,993](https://img.shields.io/static/v1?label=npm+30d&message=228%2C993&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modlens) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modlens)

**主要用途**：为 DSH 文本模型补充贴图和图像读取能力，将截图转换成可追问的结构化文字证据。

**建议**：试用

**推荐理由**：经常在 DSH 文本会话里核对非敏感截图的用户，可以借 ModLens 保留图像引用并追问某个字段。相比重新找原图后手工回填，插件可从会话里按已知附件及关注点发起结构化读取。若说不清截图会被发给哪个服务、字段核对失败或停用后仍能调用旧路由，就停止试用并回到手工摘录。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q05](../../plugins/liustack--modlens/INSIGHT.md#research-q05) 先查批准的引擎、数据去向和预算，再以两张可区别的合成图分别测试初读、重复追问和关停。若关停前已经开始粘贴，确认收到的路径后再主动补贴遗漏图片。原图错配、关键字段误读、端点不明或禁用后旧路由仍留存时，回到人工摘录或已验收的原生视觉。

[查看完整分析 →](../../plugins/liustack--modlens/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1166078953-root"></a>

## [Tokdash](../../plugins/jingbiaomei--tokdash/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 92](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=92&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JingbiaoMei/Tokdash)

**主要用途**：本地 AI 编码工具用量与费用看板，汇总会话、模型、缓存用量及使用报告。

**建议**：试用

**推荐理由**：保存 DSH 会话日志并愿意核对计数的个人开发者可试用本地 Tokdash 回顾用量。相比人工翻日志，它按会话与模型汇总，并显式处理重试和重复文件，但金额仍是本地价格估算。日志格式被跳过、模型价格缺失或样本不一致时，应暂停费用判断并回到原始日志和供应商账单。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/jingbiaomei--tokdash/INSIGHT.md#research-q04) 限定个人本地使用回顾，先人工核对一个会话；价格或日志缺口出现即暂停金额判断。

[查看完整分析 →](../../plugins/jingbiaomei--tokdash/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1171186947-root"></a>

## [OpenWrite](../../plugins/lipu-jpg--openwrite/INSIGHT.md)

[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md)

[![GitHub ★ 948](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=948&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LiPu-jpg/Openwrite) [![npm 30d 9,011](https://img.shields.io/static/v1?label=npm+30d&message=9%2C011&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openwrite) [![最新发布 2026-11-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openwrite)

**主要用途**：为 DeepSeek Harness 提供长篇小说写作预设、创作工作台与 Core 桥接。

**建议**：试用

**推荐理由**：有独立备份的长篇作者可在空白副本试一次单章修订。相比手工在写作工具和 DSH 间搬运，工作台可用宿主作品范围连接稿件和任务。若正文版本、模型目的地或恢复回执不清楚，就停止提交并回副本手工编辑。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q03](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q03) 有备份才试单章，先验证工作区与模型目的地，异常以原任务和文件对账。

[查看完整分析 →](../../plugins/lipu-jpg--openwrite/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1231135337-typescript-packages-dsh"></a>

## [Mirage DSH Providers](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 4,025](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C025&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/strukto-ai/mirage) [![npm 30d 2,642](https://img.shields.io/static/v1?label=npm+30d&message=2%2C642&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@struktoai/mirage-dsh) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@struktoai/mirage-dsh)

**主要用途**：为 DeepSeek Harness 提供 Mirage 工作区的文件、命令、受管进程及长输出存储接口。

**建议**：试用

**推荐理由**：已有 Mirage 挂载、要让 DSH 同时查同一份文件并生成短结果的人员，可以先在独立配置里试合成数据。相比先把资料下载到原生命令目录，插件可让受支持的文件、Bash 和溢出输出接口使用同一虚拟路径。若文件位置、权限回执或完整输出无法相互核对，就保留测试记录并回到原生配置。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q06](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q06) 用独立 profile 核对 cwd、权限拒绝和输出恢复，任何不明就先回到原生 provider。

[查看完整分析 →](../../plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1237266636-root"></a>

## [RainSkills](../../plugins/goodrain--rainskills/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 12](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=12&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/goodrain/rainskills) [![npm 30d 2,378](https://img.shields.io/static/v1?label=npm+30d&message=2%2C378&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rainskills) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rainskills)

**主要用途**：在多种 Agent 中提供 Rainbond 部署、排障与交付验证流程，DSH 包注册引导 Skill。

**建议**：试用

**推荐理由**：已有测试 Rainbond 的多组件项目维护者，可以在非生产应用试一次部署和访问核验。相比只看进程是否启动，流程能分别报告批次状态、HTTP 访问和待人工确认的重定向。若范围或状态无法回读，就停止继续写入并切回平台原生界面。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：仅在测试租户验证一个应用，先回读权限，未知写入先查询，最后检查目标 API。见 [Q03](../../plugins/goodrain--rainskills/INSIGHT.md#research-q03)。

[查看完整分析 →](../../plugins/goodrain--rainskills/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1294942686-root"></a>

## [新诉讼可视化](../../plugins/miaoqichuan--new-litigation-visualization/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 142](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=142&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MiaoQichuan/new-litigation-visualization)

**主要用途**：把案件材料整理成有出处、可编辑和可打印的图表

**建议**：试用

**推荐理由**：可用虚构卷宗检验时间轴和出处核对流程。当前源码支撑结构校验与执行入口。扩大采用取决于独立复核和宿主资料策略。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/miaoqichuan--new-litigation-visualization/INSIGHT.md#research-q04) 先以虚构材料试用时间轴，限制目标格式并保留复核。

[查看完整分析 →](../../plugins/miaoqichuan--new-litigation-visualization/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1300173275-extensions-dsh"></a>

## [dsh-deja](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 1,768](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C768&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vshulcz/deja-vu) [![npm 30d 9,375](https://img.shields.io/static/v1?label=npm+30d&message=9%2C375&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deja) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deja)

**主要用途**：为 DSH 提供本机历史正文搜索、跨编码助手会话检索和可选自动回忆。

**建议**：试用

**推荐理由**：有本机 DSH 历史且经常按错误文字找旧会话的开发者可以先在独立测试配置中使用侧栏正文搜索。相比凭标题打开会话，它会给出命中片段并让用户尝试跳到原始会话。索引包含来历不明的记录、目标会话打不开或权限查不清时，用户应停止试用并用原来的会话列表和日志回查。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q04) 先试本机 DSH 手动搜索，限制为非敏感合成记录，并检查没有已有 CLI 自动接线持续注入。原始会话打不开、命中项目不明或权限不明确就退回原生标题搜索和手工日志。

[查看完整分析 →](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1311108439-root"></a>

## [Codex Taskboard](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 3,475](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C475&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chuspeeism/dashi-taskboard)

**主要用途**：提供可在浏览器或 Codex 中使用的本地优先任务看板，并让界面和 taskctl 共用 HTTP API。

**建议**：试用

**推荐理由**：已经用 Codex 处理软件任务、经常需要人工复核的人，可以在本机试一次版本化的 issue 交接。相比看板里单放会话链接，它允许 UI 与 CLI 看到同一状态和验证记录。若争抢认领出现覆盖或直接请求的授权说不清，就停止共享并回到原看板。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在 loopback 的独立项目试两方交接，用小任务验证只一次认领、可查看评论、显式确认后完结。若出现错项目、覆盖或未经预期的共享访问，停止并使用原看板。[Q04](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1314587317-root"></a>

## [Axern](../../plugins/cofy-x--axern/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cofy-x/axern)

**主要用途**：面向 Agent 评估、训练与数据合成的隔离沙箱执行平台

**建议**：试用

**推荐理由**：有 Linux 运维能力的 Agent 评估团队可在隔离环境对一次性非敏感任务试用 Axern。相对容器脚本，它增加可查询 Run 身份、资源准入和有清理状态的分配链。输出未能持久导出、取消释放不明或访问越界时应停止，退回现有容器或托管沙箱。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：限定一次性非敏感评估任务，保存Run/Allocation ID、显式有限argv和输出，测试匿名/跨分配拒绝及取消/失联/重启后释放。未获真实Linux覆盖和稳定迁移前不当生产DSH多租户后端；失败按权威状态恢复，见 [Q03](../../plugins/cofy-x--axern/INSIGHT.md#research-q03)、[Q04](../../plugins/cofy-x--axern/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/cofy-x--axern/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1326394141-root"></a>

## [DSH Ego Browser](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 618](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=618&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-ego-browser) [![npm 30d 43,429](https://img.shields.io/static/v1?label=npm+30d&message=43%2C429&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser)

**主要用途**：在 DSH 会话中操作本机浏览器，查看页面结构、实时画面并进行人工接管。

**建议**：试用

**推荐理由**：在自有应用上反复核对交互的 DSH 开发者，可以用专用测试浏览器检查一次页面变化。相比手工把截图和文字复制回会话，工具能同时保留结构化观察和页面操作结果。若无法核对当前标签、认证失败或后台停止状态不明，应结束试用并回到手工浏览器。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：使用本机专用测试 profile 和自有页面核对观察窗、标签归属以及结果断言。如果身份不符、权限拒绝或无法确认后台停止，结束试用并回手工浏览。[Q06](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q06)

[查看完整分析 →](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1326893710-root"></a>

## [DSH Better Sidebar](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 5,439](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C439&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/DSH-better-sidebar) [![npm 30d 339,756](https://img.shields.io/static/v1?label=npm+30d&message=339%2C756&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar)

**主要用途**：为 DeepSeek Harness 提供会话侧栏和底部工作台，集中查看文件、Git 变更、任务与侧聊，并支持插件扩展标签与预览。

**建议**：试用

**推荐理由**：已经使用匹配 DSH alpha 版本的开发者，可以在独立低权限配置里试着只读定位两份不同工作树的同名文件。相比到外部编辑器逐个切目录，他们可以从会话旁直接查看解析到的文件和改动。若出现双挂载、文件来源不明或授权无法确认，开发者应停止在侧栏编辑并回到原生 DSH 和编辑器。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在隔离的低权限 DSH profile 中做两个同名文件的只读定位，再检查侧聊草稿和关闭增强时间线后的回退；任何路径或授权无法确认时从原生 DSH 或编辑器继续。[Q05](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q05)

[查看完整分析 →](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1331846104-root"></a>

## [dsh-stock-market](../../plugins/anacondakc--dsh-stock-market/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AnacondaKC/dsh-stock-market)

**主要用途**：在DSH侧栏显示行情，并提供沪深A股快照、走势、排行、资金流、基本面、事件、研报和资讯工具。

**建议**：试用

**推荐理由**：适合个人DSH用户受控试用公开资料查询，核对源、行情时间、口径和关闭策略；不作为交易依据或稳定数据服务保证。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：资料查阅者可先限定小样本受控试用，与原来源核对时间和口径，检查会话关闭；降级无法解释或旧数据误导时停止依赖，不作为交易依据。详见[Q06](../../plugins/anacondakc--dsh-stock-market/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/anacondakc--dsh-stock-market/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333100390-root"></a>

## [DSH Turn Rewind](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 138](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=138&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Anionex/dsh-turn-rewind) [![npm 30d 4,502](https://img.shields.io/static/v1?label=npm+30d&message=4%2C502&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-turn-rewind) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-turn-rewind)

**主要用途**：为DSH消息提供文件检查点、变更预览、选择恢复及会话重新开始。

**建议**：试用

**推荐理由**：反复让Agent修改同一工作目录的开发者可在副本试用消息锚定文件恢复。相比手工对齐Git恢复与新会话，源码支持把预览、救援点及重新开始串联，节时尚未实测。若预览漏掉目标路径、检查点缺失或回滚报错，应停止写回并保留救援材料，退回独立备份或手工Git恢复。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：适合经常需要撤销Agent文件修改且愿意核对路径的开发者，在可丢弃副本中先做一次“文件恢复+消息新建”，对照受管理路径内容与原会话。只有预览范围、救援点和原有Git状态都符合预期才扩大使用；发现缺检查点、范围遗漏或回滚错误时停止写回，保留journal与rescue，以独立备份或手工Git恢复接管。不用于外部数据库或未纳管文件的整体事务回滚。 依据 [Q09](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md#research-q09)。

[查看完整分析 →](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333132287-root"></a>

## [dsh-visualize](../../plugins/nagi-ovo--dsh-visualize/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 335](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=335&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nagi-ovo/dsh-visualize) [![npm 30d 6,080](https://img.shields.io/static/v1?label=npm+30d&message=6%2C080&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nagi-ovo/dsh-visualize) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nagi-ovo/dsh-visualize)

**主要用途**：在 DSH 对话中生成、更新交互式 HTML 卡片与独立页面，支持图片嵌入和本机交互状态保存。

**建议**：试用

**推荐理由**：已使用 DSH Web 的个人用户可用它试做可核对答案的算法讲解或参数探索卡片。相对保存 HTML 再打开的办法，它把展示和精确修订留在对话里，但理解与节时收益尚未实测。若关键图缺失、计算与已知结果冲突或反复修复仍不稳定，应停止扩展并退回静态图或独立可核验文件。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在个人、非敏感会话中用一张已知答案的卡片检查参数变化、刷新和局部修订。重要输入另存为可核验文件，关键图片缺失或计算不符时停止卡片扩展；共享主目录和跨设备业务表单另验权限与存储。见 [Q05](../../plugins/nagi-ovo--dsh-visualize/INSIGHT.md#research-q05)。

[查看完整分析 →](../../plugins/nagi-ovo--dsh-visualize/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333150357-root"></a>

## [dsh-automation](../../plugins/titanwings--dsh-automation/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/titanwings/dsh-automation)

**主要用途**：按日程创建新的 DSH 根 Agent 执行完整任务，保存权限快照与运行历史。

**建议**：试用

**推荐理由**：有固定只读工作区任务的用户可先建一个测试日程。插件会独立运行并保存本次输入与结果。若出现中断或未知副作用，先人工核对再重试。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q03](../../plugins/titanwings--dsh-automation/INSIGHT.md#research-q03) 单个只读周期任务先验收。

[查看完整分析 →](../../plugins/titanwings--dsh-automation/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333232606-root"></a>

## [dsh-meme](../../plugins/yyh-001--dsh-meme/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 620](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=620&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yyh-001/dsh-meme) [![npm 30d 42,202](https://img.shields.io/static/v1?label=npm+30d&message=42%2C202&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-meme) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-meme)

**主要用途**：在 DSH 输入框选择并发送表情，支持图库筛选、多库检索、学习图片与 ZIP 图库管理。

**建议**：试用

**推荐理由**：经常在 DSH Web 复用自有表情的用户可以用本地选择器给当前会话草稿配图。相比打开文件选择器，它能在输入框直接找回近期图片或收藏，并在关闭点选即发后先核对草稿。看不到预期图片、文字被改变或目标会话对不上时，用户应停止选图并改用原生上传。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/yyh-001--dsh-meme/INSIGHT.md#research-q04) 用自有素材和两个空白会话，关闭点击即发与外部嵌入，先核草稿和会话，再确认图片类型。看不到附件或草稿变化不符就回到原生上传。其他渠道需独立核对接收结果。

[查看完整分析 →](../../plugins/yyh-001--dsh-meme/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333357514-root"></a>

## [Qiushi DSH Evidence Audit](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/030611/qiushi-dsh-evidence-audit) [![npm 30d 1,150](https://img.shields.io/static/v1?label=npm+30d&message=1%2C150&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/qiushi-dsh-evidence-audit) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/qiushi-dsh-evidence-audit)

**主要用途**：监听会话与工具结果，写入规范化、哈希串联的只观察证据回执。

**建议**：试用

**推荐理由**：需要本地防篡改线索者可在非关键环境试用，但必须把它视为检测记录而非事件真实性或完整性的证明。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：需要本地防篡改线索者可在非关键环境试用，但必须把它视为检测记录而非事件真实性或完整性的证明。 采用结论是试用，不是安装保证；成功与停止标准见[Q09](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md#research-q09)。

[查看完整分析 →](../../plugins/030611--qiushi-dsh-evidence-audit/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333471394-root"></a>

## [DSH Memento](../../plugins/perrylink--dsh-memento/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 142](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=142&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-memento) [![npm 30d 6,848](https://img.shields.io/static/v1?label=npm+30d&message=6%2C848&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memento) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memento)

**主要用途**：提供带审批策略与审计的跨会话记忆

**建议**：试用

**推荐理由**：可在隔离 profile 验证稳定约束复用。源码可追踪写入和查询路径。扩用取决于审批及数据留存测试。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/perrylink--dsh-memento/INSIGHT.md#research-q04) 隔离 profile 使用虚构条目验证批准、拒绝和删除。

[查看完整分析 →](../../plugins/perrylink--dsh-memento/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333732838-root"></a>

## [DSH Taskboard](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 324](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=324&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shengsheng90/DSH-taskboard) [![npm 30d 1,230](https://img.shields.io/static/v1?label=npm+30d&message=1%2C230&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@shengsheng/dsh-taskboard) [![最新发布 2026-10-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@shengsheng/dsh-taskboard)

**主要用途**：为 DSH 提供本地 SQLite 项目看板、Agent 任务工具、原生会话执行与自动化。

**建议**：试用

**推荐理由**：已有本地 DSH 项目且愿意人工验收的操作者可以在独立测试库中试用 Taskboard 管理多会话任务。它较聊天清单增加事务认领、版本检查和原生会话关联，但没有证明自动任务质量或外部副作用可安全重放。出现重复执行、claim与会话不符或权限预算不明时，用户应暂停规则并保留数据库和附件，回到人工分派与对账。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q03](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md#research-q03) 用独立测试库和可丢弃目录从手动闭环试起，再显式开少量自动规则。出现重复执行、claim与会话不符或权限/预算不明，就暂停规则并对账外部副作用，保留数据库与附件。

[查看完整分析 →](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333807290-root"></a>

## [DSH 插件市场](../../plugins/dsh-market--dsh-market/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 14,262](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=14%2C262&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-market/dsh-market) [![npm 30d 1,215,840](https://img.shields.io/static/v1?label=npm+30d&message=1%2C215%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)

**主要用途**：在 DeepSeek Harness 内浏览并检索社区插件、安装和更新包，管理 profile 配置备份与更新提醒。

**建议**：试用

**推荐理由**：经常维护多个社区插件的 DSH 管理者可在独立 Web profile 试用一个非关键包。市场把目录候选与宿主管理回执集中起来，可和手工安装逐步核对来源、落盘及激活。来源无法确认或写入迟迟未收敛时暂停变更并切回原 profile。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：在独立的 Web profile 选一个已能手工安装的非关键插件。分别检查目录来源、依赖写入和重启后的核心功能。使用 Desktop 时先确认宿主的包管理服务和实际目录。出现回执不明确时暂停追加变更，待证据收敛再退出测试 profile。[Q03](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q03) [Q04](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q04) [Q06](../../plugins/dsh-market--dsh-market/INSIGHT.md#research-q06)

[查看完整分析 →](../../plugins/dsh-market--dsh-market/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333856567-root"></a>

## [DSH 文件挂载与去重](../../plugins/acefun29--dsh-file-mount/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/acefun29/dsh-file-mount)

**主要用途**：插件记录已读范围，变更时重映射会话上下文。

**建议**：试用

**推荐理由**：经常在长会话复读同一组源码的 DSH 维护者可以在临时会话对照。相比每次读回完整结果，插件会按版本映射已挂载行并把未知工具结果透传。若模型所见遗漏新改动或出现错行，就撤挂载并用原 read 读取。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：若看到过时文本或行号错位，就撤挂载并重读原文件。 [Q03](../../plugins/acefun29--dsh-file-mount/INSIGHT.md#research-q03)

[查看完整分析 →](../../plugins/acefun29--dsh-file-mount/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333891395-root"></a>

## [dsh-claude-compat](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/biedongbin/dsh-claude-compat) [![npm 30d 3,720](https://img.shields.io/static/v1?label=npm+30d&message=3%2C720&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-compat) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-compat)

**主要用途**：在 DeepSeek Harness 复用 Claude Code 的技能、规则、插件和部分运行时配置，并支持接续历史会话。

**建议**：试用

**推荐理由**：已有受信任 Claude Code 项目且使用兼容 DSH 版本的开发者，可以在隔离 profile 启动前关闭 enableHooks 和 enableMcp，确认后再试只读技能及无敏感信息的历史。相比人工查找文件和搬运提示，插件能集中列出候选并把源文件引用交给普通 DSH 会话。若无法在启动前关闭两项就只看静态材料，若运行状态或历史读取不符就返回原工具，核对实际 profile、重启并检查运行时状态。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在受信任项目副本的试用 profile 启动前关闭 enableHooks 和 enableMcp，再检查只读技能与无敏感信息的会话交接。无法先关闭两项时只做静态观察。遇到不一致时回到原工具，核对实际 profile、重启并检查运行时状态。见 [Q04](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q04) 和 [Q05](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q05)。

[查看完整分析 →](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333928224-root"></a>

## [sage-mem](../../plugins/gezi-wen--sage-mem/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 35](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=35&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gezi-wen/sage-mem) [![npm 30d 18,213](https://img.shields.io/static/v1?label=npm+30d&message=18%2C213&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/sage-mem) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/sage-mem)

**主要用途**：为 DeepSeek Harness 提供本地 Markdown 记忆、按问题召回和记忆管理，并提供可选外部访问与增量拉取。

**建议**：试用

**推荐理由**：反复在 DSH 新会话引用项目约定的用户，可以在隔离配置关闭自动整理和外部镜像、不设置远端，使用虚构资料试验召回。相比每轮手工贴笔记，它能按任务挑候选并根据会话预算和有效性处理。若旧规则被带入或不能核实当前模型的数据去向，就停用并返回人工项目笔记。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：隔离配置只用虚构记录，关闭自动整理和外部镜像，不配置远端；确认许可模型后试验。遇到旧规则误引或去向不明时退出。见 [Q04](../../plugins/gezi-wen--sage-mem/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/gezi-wen--sage-mem/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333960520-root"></a>

## [dsh_kline](../../plugins/ftshare-lab--dsh_kline/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FTShare-Lab/dsh_kline) [![npm 30d 296](https://img.shields.io/static/v1?label=npm+30d&message=296&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ftshare-lab/dsh-kline) [![最新发布 2026-11-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ftshare-lab/dsh-kline)

**主要用途**：在 DSH 会话中查看 K 线、分析历史形态并把绘图应用到当前图。

**建议**：试用

**推荐理由**：需要在 DSH 复盘历史走势的用户，可以用可丢弃 profile 和固定日线样本核对一张图的标注。相比在独立图表与对话间手工复制标的和日期，工具结果能交接到同一会话的图表。若来源、视图版本或应用状态无法核对，就回到独立图表与原记录。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/ftshare-lab--dsh_kline/INSIGHT.md#research-q04) 先用固定历史样本，在隔离 profile 比较独立图表。遇 [Q02](../../plugins/ftshare-lab--dsh_kline/INSIGHT.md#research-q02) 的版本冲突或 [Q03](../../plugins/ftshare-lab--dsh_kline/INSIGHT.md#research-q03) 的结果未知时先回读再决定。

[查看完整分析 →](../../plugins/ftshare-lab--dsh_kline/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1333961389-root"></a>

## [dsh-context](../../plugins/bowenliang123--dsh-context/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 5,674](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C674&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bowenliang123/dsh-context) [![npm 30d 477,876](https://img.shields.io/static/v1?label=npm+30d&message=477%2C876&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context)

**主要用途**：展示 DSH 会话上下文的组成、演变和请求指标，并提供上下文仪表盘、历史查看及会话命令。

**建议**：试用

**推荐理由**：需要排查 DSH 长会话上下文变化的开发者，可以在测试 profile 选一段已知工具结果对照。插件把最近请求、组成与事件线索集中到会话视图，比手工在日志中来回找更便于定位。若请求序号、权限或账单口径无法核实，就回到源事件和正式用量资料。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/bowenliang123--dsh-context/INSIGHT.md#research-q04) 在独立测试会话保留原始请求序号，对照窗口与完整事件。只做观察时保持主动提示词为空，观察依据不足时回到日志。

[查看完整分析 →](../../plugins/bowenliang123--dsh-context/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334023333-root"></a>

## [oh-my-dsh](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/amplifthq/oh-my-dsh) [![npm 30d 479](https://img.shields.io/static/v1?label=npm+30d&message=479&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh)

**主要用途**：为 DeepSeek Harness 提供精选插件组合、Web 与非交互 profile，以及安装、更新和回滚启动器。

**建议**：试用

**推荐理由**：反复配置 DSH 研发工具的开发者，可以先为每个发行渠道建立并核对独立 DSH_HOME，再安装、修复或启动，并且只在项目副本里做只读任务。相比逐项组装插件，这个包预置了上游版本与能力发现入口，生成、评估、晋升及提案执行留待另行核对。若无法隔离用户状态就只观察源码，若实际权限、模块或退路不符就结束试用并返回原 DSH。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：仅在安装、修复与启动前建立并核对独立 DSH_HOME 的条件下试用。便携与 npm 两渠道应分别使用不同目录；无法隔离时只观察源码。试用只做只读任务，评估、生成、晋升和应用提案另行核对。 暂停时先核对实际目录和当前 profile，再返回原 DSH 环境。见 [Q02](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q02)、[Q03](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q03) 和 [Q04](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334136067-root"></a>

## [dsh-harmony](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/memorax-ai/dsh-harmony) [![npm 30d 2,811](https://img.shields.io/static/v1?label=npm+30d&message=2%2C811&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harmony) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harmony)

**主要用途**：为 DeepSeek Harness 提供运行时插件补丁协调、排序、配置和诊断，并可记录会话所绑定的补丁配置。

**建议**：试用

**推荐理由**：维护自有 DSH 扩展且能建立测试 Profile 的开发者，可以选一个无副作用的界面补丁来试验启停。相比维护整套 fork，插件可以对每项补丁分别追踪变换状态、顺序和受影响的加载路径。若配置变了但界面不匹配，或无法恢复旧 Profile，就停止试用并回到公开扩展点或固定源码分支。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q05](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q05) 用可丢弃的 Profile 和无副作用界面目标先查匹配状态再看实际效果。无法恢复原配置时，回到公开扩展点或固定分支。

[查看完整分析 →](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334211162-root"></a>

## [DSH Memory 灵枢](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 784](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=784&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FuRongJun-1999/dsh-memory) [![npm 30d 28,654](https://img.shields.io/static/v1?label=npm+30d&message=28%2C654&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory)

**主要用途**：将 DSH 会话接入认知图，支持记忆写入、主动检索与自动召回。

**建议**：试用

**推荐理由**：反复跨 DSH 会话交接同一项目的开发者，可以先用虚构项目事实验证自动回忆和来源。手工笔记需要逐次查找并复制，插件可以把命中内容连同来源放回当前任务。若出现事实来源不明、跨会话归属错误或非预期写入，应停用相关路径并回到项目笔记。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在独立数据根使用虚构项目事实，核对只读与写入权限、召回来源、窗口归属和退出。出现共享错位或未经确认的写入时，停用相应路径并回项目笔记。[Q05](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q05)

[查看完整分析 →](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334237364-root"></a>

## [dsh-qqbot](../../plugins/tencent-connect--dsh-qqbot/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 653](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=653&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tencent-connect/dsh-qqbot) [![npm 30d 32,986](https://img.shields.io/static/v1?label=npm+30d&message=32%2C986&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tencent-connect/dsh-qqbot) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tencent-connect/dsh-qqbot)

**主要用途**：在 QQ 私聊和群聊中使用 DeepSeek Harness，支持会话续聊、轮次处理、问题交互及机器人绑定设置。

**建议**：试用

**推荐理由**：有自家 QQ 机器人和独立 DSH 配置的维护者可以用两条无敏感内容的私聊检验同一会话续问。相比在 QQ 和桌面之间复制文字，插件可以根据会话目标直接接收输入及回送回复。遇到未授权用户能进入、回复归属不清或解绑后仍连接时，用户应停止试用并回到原生 DSH 检查配置。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/tencent-connect--dsh-qqbot/INSIGHT.md#research-q04) 先在单一私聊对照两条无敏感内容，不开启工具、附件或新的发送范围。确定身份、回复和账户解绑，异常时回原生 DSH。

[查看完整分析 →](../../plugins/tencent-connect--dsh-qqbot/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334315996-root"></a>

## [DSH Pi TUI](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XMoon/dsh-pi-tui) [![npm 30d 3,641](https://img.shields.io/static/v1?label=npm+30d&message=3%2C641&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmoon76/dsh-pi-tui) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmoon76/dsh-pi-tui)

**主要用途**：在终端使用 DeepSeek Harness 会话，区分直接运行与独立客户端退出。

**建议**：试用

**推荐理由**：已经使用 DSH 的终端开发者可在独立测试工作区试着继续上一条主会话。相对手工从 Web 列表挑选，多了按确认的工作区自动选择并在终端区分离开界面和停止任务。状态不明时从原 DSH 入口核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在独立测试工作区使用现有会话验证继续并按需退出。[Q04](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md#research-q04) 若宿主或任务状态仍不清楚，回原入口核对。

[查看完整分析 →](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334381750-root"></a>

## [dsh-wechat](../../plugins/pan17--dsh-wechat/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/pan17/dsh-wechat) [![npm 30d 17,092](https://img.shields.io/static/v1?label=npm+30d&message=17%2C092&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat)

**主要用途**：将个人微信接入同一 DeepSeek Harness 会话，可收发消息、处理审批和问答并接收结果文件。

**建议**：试用

**推荐理由**：已有 DSH 和个人微信的操作者，可以用公开文本试着离桌接续同一个会话。插件让手机接收现有 Agent 的工作进展，省去单独创建另一会话并复制上下文。若提示切换会话、内容未到或权限卡目标不明，回 GUI 核对后再继续。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/pan17--dsh-wechat/INSIGHT.md#research-q04) 用公开文本在同一会话来回核对，界面或消息不一致时退回 GUI，暂缓手机端处理真实权限。

[查看完整分析 →](../../plugins/pan17--dsh-wechat/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334428397-root"></a>

## [@awiki/dsh-plugin](../../plugins/agentconnect--dsh-awiki/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AgentConnect/dsh-awiki) [![npm 30d 1,529](https://img.shields.io/static/v1?label=npm+30d&message=1%2C529&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@awiki/dsh-plugin) [![最新发布 2026-10-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@awiki/dsh-plugin)

**主要用途**：将AWiki身份、私信、群聊与邮件接入DSH，提供Web界面和通信工具。

**建议**：试用

**推荐理由**：已有AWiki需求者可在关闭入站监听的前提下试用收发工具，先固定身份、审批和失败重放边界。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：已有AWiki需求者可在关闭入站监听的前提下试用收发工具，先固定身份、审批和失败重放边界。 采用结论是试用，不是安装保证；成功与停止标准见[Q09](../../plugins/agentconnect--dsh-awiki/INSIGHT.md#research-q09)。

[查看完整分析 →](../../plugins/agentconnect--dsh-awiki/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334561781-root"></a>

## [dsh-im](../../plugins/xmanrui--dsh-im/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 3,998](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C998&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xmanrui/dsh-im) [![npm 30d 98,665](https://img.shields.io/static/v1?label=npm+30d&message=98%2C665&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im)

**主要用途**：将飞书、微信、Telegram 等消息渠道接入 DSH 工作区，提供机器人管理、会话绑定与回复投递。

**建议**：试用

**推荐理由**：已经有受权 DSH 工作区和单机器人测试聊天的操作者，可以提交一条无敏感查询并核对最终回执。相比切回 DSH 网页，他们可以在预期聊天继续使用已绑定工作区。若目标不明、权限不清或发送结果未知，操作者应暂停并回到平台记录和原会话核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先用已有权限的隔离机器人提交一条无敏感查询，核对绑定、最终应答和接收会话。目标或投递结果无法查清时停止，并回到原生 DSH。[Q04](../../plugins/xmanrui--dsh-im/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/xmanrui--dsh-im/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334569498-root"></a>

## [dsh-mermaid](../../plugins/aks1st--dsh-mermaid/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 9](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AKS1st/dsh-mermaid) [![npm 30d 4,196](https://img.shields.io/static/v1?label=npm+30d&message=4%2C196&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid) [![最新发布 2026-10-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid)

**主要用途**：在DSH Web会话中把Mermaid代码围栏显示为SVG图，支持主题跟随、放大和错误查看。

**建议**：试用

**推荐理由**：经常在DSH阅读流程图的用户可保持严格模式和大小限制试用小型Mermaid就地渲染。相比复制到独立渲染器，源码支持同页展示、放大并保留源码，理解效率未测。出现页面卡顿、源码与图不符或需要AI修复时，应保留草稿并退回复制源码到独立工具，不直接点击自动发送。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：适合经常看Mermaid图的人先用小图试用，保留strict和合理限制，报错先复制后决定是否发AI；卡顿、异常交互或草稿覆盖就停相关路径。详见[Q06](../../plugins/aks1st--dsh-mermaid/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/aks1st--dsh-mermaid/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334817483-root"></a>

## [DSH Mobile](../../plugins/saya-ch--dsh-mobile/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 1,068](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C068&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/saya-ch/dsh-mobile) [![npm 30d 36,887](https://img.shields.io/static/v1?label=npm+30d&message=36%2C887&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile)

**主要用途**：为 DeepSeek Harness 提供局域网与远程访问、设备配对和移动界面。

**建议**：试用

**推荐理由**：需要换设备查看同一 DSH 会话的人可以在可信局域网试读一份无敏对话。相比手工转发，手机能通过配对访问原会话并单独撤销。若设备、版本或会话状态无法对应，应停止接入并回电脑核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/saya-ch--dsh-mobile/INSIGHT.md#research-q04) 仅在可信局域网用无敏会话试读。不要用通知或连接状态代替独立核对上游工作。

[查看完整分析 →](../../plugins/saya-ch--dsh-mobile/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334830521-root"></a>

## [DSH Skills Manager](../../plugins/michengai--dsh-skills-manager/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 650](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=650&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-skills-manager) [![npm 30d 117,369](https://img.shields.io/static/v1?label=npm+30d&message=117%2C369&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager)

**主要用途**：在 DeepSeek Harness 中管理用户、项目和预设技能，支持仓库来源、标签、更新与回收。

**建议**：试用

**推荐理由**：能区分实际技能根和 Agent 预设的 DSH 管理员，可在一次性 Profile 对一个自有技能试做预览、更新和恢复。相较手工 Git 加文件复制，面板将预览签名、仓库来源和上一版备份带进同一个流程。如果实际 Agent 仍看到错误来源，或取消后无法确认文件与仓库状态一致，先保全现有备份，再退回直接维护技能目录。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：只对已获授权的本地技能在隔离 Profile 试一次更新和恢复；实际 Agent 所见和文件记录对不上时先保全备份。[Q05](../../plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q05)

[查看完整分析 →](../../plugins/michengai--dsh-skills-manager/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334869464-root"></a>

## [dsh-mcp](../../plugins/arvinqi--dsh-mcp/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ArvinQi/dsh-mcp) [![npm 30d 3,556](https://img.shields.io/static/v1?label=npm+30d&message=3%2C556&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp)

**主要用途**：在 DSH 设置中配置和启停 MCP 服务，并按需让模型发现和调用工具。

**建议**：试用

**推荐理由**：经常切换多个 MCP 服务的 DSH 用户，可以在隔离 profile 接两台只读服务，对比按需和全量的工具列表。相比手工改 Cordis 声明，插件能集中管理挂载并按每步热度减少工具曝光。若关闭的工具仍可见或搜索轮次抵消上下文收益，就回到少量原生声明。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q04) 在隔离 profile 对照按需与全量，按 [Q03](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q03) 的建议使用只读或空实现服务。发现禁用不生效或需过多搜索时恢复原生声明。

[查看完整分析 →](../../plugins/arvinqi--dsh-mcp/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1334921369-root"></a>

## [DSH 文件上传](../../plugins/hongming-huang--dsh-file-upload/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HongMing-Huang/dsh-file-upload) [![npm 30d 4,376](https://img.shields.io/static/v1?label=npm+30d&message=4%2C376&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-upload) [![最新发布 2026-10-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-upload)

**主要用途**：在 DSH Web 会话上传文件、插入路径引用，并按需把文档转换为可分页读取的 Markdown。

**建议**：试用

**推荐理由**：在本机 DSH Web 查看非敏感工作文档的使用者可以试用上传和分页。相对人工转换粘贴，它可以从会话附件直接取得路径和阅读入口。若识别字段不正确或图片出口无法核对，就保留原件并改用人工摘录。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先用一次性目录和无敏感文档检验字段与页码。敏感图像保留在确认过的本地路径，必要时回到人工校对。[Q04](../../plugins/hongming-huang--dsh-file-upload/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/hongming-huang--dsh-file-upload/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335047324-root"></a>

## [dsh-read-url](../../plugins/2672243194--dsh-read-url/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2672243194/dsh-read-url) [![npm 30d 2,587](https://img.shields.io/static/v1?label=npm+30d&message=2%2C587&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-read-url) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-read-url)

**主要用途**：读取网页、JSON和RSS等内容，提取正文并输出紧凑文本或Markdown，支持批量读取与站点爬取。

**建议**：试用

**推荐理由**：经常读取公开网页资料且能核对原文的DSH用户，可在网络权限明确的profile中试用批次正文提取。相对逐页fetch和手工清理HTML，源码分析支持统一去噪、分片续读与批次异常隔离，但未实测节时或信息完整率。出现关键事实缺失、分页不完整或网络回退不符合预期时停止使用该结果，退回原页面或受控浏览器核查。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：适合用公开网页查资料并愿意核对原来源的人在独立profile试用，先明确提供方缺失时的网络回退权限，默认不加直连例外；缺页、政策误绕过或预算失控时停用。详见[Q09](../../plugins/2672243194--dsh-read-url/INSIGHT.md#research-q09)。

[查看完整分析 →](../../plugins/2672243194--dsh-read-url/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335079681-root"></a>

## [dsh-artifact](../../plugins/sumarilkkxx--dsh-artifact/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sumarilkkxx/dsh-artifact) [![npm 30d 579](https://img.shields.io/static/v1?label=npm+30d&message=579&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-artifact) [![最新发布 2026-10-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-artifact)

**主要用途**：在 DSH 对话中渲染交互式 ECharts 图表、Mermaid 图和自定义 HTML 卡片，并可下载部分画布。

**建议**：试用

**推荐理由**：经常在 DSH Web 会话核对公开数据的用户，可以试做一个二维图和一张流程图。相比复制图源到外部编辑器，插件在同一对话位置呈现可核对的画布，并在就绪后提供文件下载。若画布报错或导出与原数据不符，停止继续生成并改用文本表及独立渲染器。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q05](../../plugins/sumarilkkxx--dsh-artifact/INSIGHT.md#research-q05) 先用独立 Web profile 和公开表格试做纯声明式图，核对真实画布与输出文件；发现出图错误时回退数据表或图源。

[查看完整分析 →](../../plugins/sumarilkkxx--dsh-artifact/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335095892-packages-deepseek-design"></a>

## [DeepSeek Design](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md)

[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md)

[![GitHub ★ 2,215](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C215&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/deepseek-design) [![npm 30d 3,175](https://img.shields.io/static/v1?label=npm+30d&message=3%2C175&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign)

**主要用途**：把 HTML 设计与演示编辑器接入 DeepSeek Harness 原生面板，支持修改文本、管理版本和标注会话。

**建议**：试用

**推荐理由**：已在 DSH 用固定 HTML 模板制作汇报的团队，可以先用副本替换一组短文并校样。相比让模型整页重写再手工查预览，插件能按当前修订替换文字区间，并从同一会话回查文件。若文本溢出、导出不能继续编辑或修订冲突无从恢复，就停用这条编辑路径并回到已确认的副本和原工具。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q06](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q06) 用非敏感模板副本确认替换、冲突、历史及交付，发现错文件、输出失真或无法判断数据去向时退出该路径。

[查看完整分析 →](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335098475-root"></a>

## [dsh-plugin-mall](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1e0zj/dsh-plugin-mall) [![npm 30d 1,485](https://img.shields.io/static/v1?label=npm+30d&message=1%2C485&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@1e0zj/dsh-plugin-mall) [![最新发布 2026-08-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@1e0zj/dsh-plugin-mall)

**主要用途**：在DSH中搜索GitHub插件、查看兼容预检，并通过后台任务安装、更新或移除profile插件。

**建议**：试用

**推荐理由**：开放发现和预检有明确价值，能备份并使用guard路径的维护者可在可丢弃profile试用；早commit与运行验收缺口不支持持续安装结论。详见[Q07](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md#research-q07)。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：能备份profile并理解guard重启的维护者可在可丢弃环境小范围试用，先只读发现再评估已审查候选；报告/脚本不清或快照提前消失就停止后续安装。详见[Q07](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md#research-q07)。

[查看完整分析 →](../../plugins/1e0zj--dsh-plugin-mall/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335177841-root"></a>

## [DSH Agent Conductor](../../plugins/mjorgin--dsh-agent-conductor/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MJorgin/dsh-agent-conductor) [![npm 30d 1,922](https://img.shields.io/static/v1?label=npm+30d&message=1%2C922&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-conductor) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-conductor)

**主要用途**：在 DSH 房间分派成员任务，回收独立结果与失败原因，供人汇总。

**建议**：试用

**推荐理由**：要并行收集公开稿阅读意见的人可先试两个成员。成员状态分开保存，便于核对哪些结果已返回。若意见无法追到原文或群内权限不清，就改用手工转交。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/mjorgin--dsh-agent-conductor/INSIGHT.md#research-q04) 先做两成员公开文稿实验。

[查看完整分析 →](../../plugins/mjorgin--dsh-agent-conductor/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335219884-root"></a>

## [DSH Web Tools](../../plugins/a3boy--dsh-web-tools/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/A3Boy/dsh-web-tools)

**主要用途**：为 DeepSeek Harness 提供多来源网页搜索与抓取，支持可配置后备链及 X、小红书原生访问。

**建议**：试用

**推荐理由**：经常在 DSH Web 查找网页证据且能管理两组凭据的使用者，可以在隔离 Profile 试用两个独立搜索来源。相比遇到限流后手动换服务，后备链可以在同一次工具请求内尝试下一来源。若找不到可追溯原文、成本超过阈值或卸载恢复异常，就退回单一提供者。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：仅在隔离 Profile 测普通双源与单源。先预设来源、费用和时延上限，后回读可引用原文和原工具状态。如果不能恢复或成本超限，回到单源。见 [Q04](../../plugins/a3boy--dsh-web-tools/INSIGHT.md#research-q04)、[Q05](../../plugins/a3boy--dsh-web-tools/INSIGHT.md#research-q05)。

[查看完整分析 →](../../plugins/a3boy--dsh-web-tools/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335241492-root"></a>

## [DSH Univer Office](../../plugins/dream-num--dsh-univer-office/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 789](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=789&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dream-num/dsh-univer-office) [![npm 30d 62,159](https://img.shields.io/static/v1?label=npm+30d&message=62%2C159&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-univer-office) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-univer-office)

**主要用途**：在 DSH 中预览与编辑 Office 文档，借助 Univer 工作副本审阅助手改动并导出文件。

**建议**：试用

**推荐理由**：经常复核助手修改公式的 DSH 用户可在隔离环境用合成工作簿副本试用草稿审阅。相比手工保存两份表，会话可保留目标工作树并展示左右版本差异。若版本对不上或导出公式有误，应回人工副本，并勿在插件内打开旧版原件。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/dream-num--dsh-univer-office/INSIGHT.md#research-q04) 先对照含两张表的合成工作簿，单独记录草稿、合并回读和原应用打开结果。遇版本不一致或公式失真时使用保留的人工副本。只测试自己提供的无害脚本及隔离合成副本，旧版原件即便只读查询也不要用插件打开。

[查看完整分析 →](../../plugins/dream-num--dsh-univer-office/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335286261-root"></a>

## [dsh-md-annotator](../../plugins/3361805598-gif--dsh-md-annotator/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/3361805598-gif/dsh-md-annotator)

**主要用途**：在 Better Sidebar 中预览和编辑 Markdown，添加块/选区批注并整理到所属会话草稿。

**建议**：试用

**推荐理由**：适合已有Better Sidebar且文稿有备份的用户试用；保存源码、导出批注并核对报告所属会话，刷新前防丢稿。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：建议有备份文稿的小范围试用，先验块引用/归属和冲突，结束前保存源码导出批注；复杂语法或导出不可靠时回外部编辑器。详见[Q05](../../plugins/3361805598-gif--dsh-md-annotator/INSIGHT.md#research-q05)。

[查看完整分析 →](../../plugins/3361805598-gif--dsh-md-annotator/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335515059-root"></a>

## [DSH Archived Chats](../../plugins/ultroncn--dsh-archived-chats/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ultroncn/dsh-archived-chats) [![npm 30d 5,252](https://img.shields.io/static/v1?label=npm+30d&message=5%2C252&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-archived-chats) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-archived-chats)

**主要用途**：在 DSH 设置内搜索和整理会话，支持标签备注、项目批量归档、ZIP 转存、恢复及谱系查看。

**建议**：试用

**推荐理由**：有大量本地 DSH 会话且愿意先做脱敏副本的用户，可以试用查找、标签、批量归档及导出后在副本恢复。相比逐条整理和手工拼接备份，它把范围预览、检索和失败待办放进同一工作台，但检索有边界且 ZIP 不保证包含实际附件。恢复内容不齐、范围确认变化或出现持久化警告时，应停止写操作并保留源库，退回宿主单条归档与独立文件备份。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在脱敏副本上用已知对话验证查找、标签与导出/恢复；确认事件、关系及附件后再决定是否扩大。出现范围变化、warning或持久化错误时保留源库并停止写操作。不要把永久删除当普通归档，见 [Q06](../../plugins/ultroncn--dsh-archived-chats/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/ultroncn--dsh-archived-chats/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335569052-root"></a>

## [DSH Archive Manager](../../plugins/michengai--dsh-archive-manager/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 424](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=424&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-archive-manager) [![npm 30d 104,025](https://img.shields.io/static/v1?label=npm+30d&message=104%2C025&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-archive-manager) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-archive-manager)

**主要用途**：在 DSH 中管理会话归档、恢复与收藏，查找正文并诊断会话投影和日志。

**建议**：试用

**推荐理由**：经常找中文会话片段的 DSH 用户可用几条合成记录试侧栏正文补查。比逐条打开会话多了有限范围内的字面命中。若补查超出范围、结果不可确认或 Host 报错，应回官方侧栏并核对原始会话。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/michengai--dsh-archive-manager/INSIGHT.md#research-q04) 先在近期小样本用无敏感的中文关键词对照原始消息。遇结果缺失先检查候选边界，不扩展到永久删除。

[查看完整分析 →](../../plugins/michengai--dsh-archive-manager/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335700197-root"></a>

## [DSH Memory Palace](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lovezi0/dsh-memory-palace) [![npm 30d 5,378](https://img.shields.io/static/v1?label=npm+30d&message=5%2C378&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-palace) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-palace)

**主要用途**：在 DeepSeek Harness 中维护跨会话的用户和工作区 Markdown 记忆，并整理每日会话日志。

**建议**：试用

**推荐理由**：常在两次 DSH 会话间交接项目规则的人可在无敏感数据的项目试用。相比人工反复粘贴说明，它能自动提供文件快照并整理每日记录。若出现旧规则、目标目录或模型地址不明确的情况，停止自动整理，回到仓库文档。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：从无敏感测试项目开始，用独立编辑器对照磁盘和新会话。桥接目录或出站模型拿不准时回到人工维护。[Q04](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1335944000-tavern-plugin-packages-dsh-tavern"></a>

## [DSH Tavern 桌面启动器](../../plugins/flizzywine--dsh-tavern--tavern-plugin-packages-dsh-tavern/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 1,922](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C922&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/flizzywine/dsh-tavern) [![npm 30d 9,302](https://img.shields.io/static/v1?label=npm+30d&message=9%2C302&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern)

**主要用途**：在官方 DeepSeek Harness 桌面和 DSH NEXT 中安装、切换及管理 Tavern Profile。

**建议**：试用

**推荐理由**：在官方 DSH 桌面反复往返原版和 Tavern Profile 的维护者，可以先用有备份的测试配置练习一轮切换。相比手工改入口并重新打开桌面，启动器能提供排队标识、目录操作结果和恢复提示。若回执要求人工恢复、实际入口与选择不一致或需要反复重新启动，就停止后续切换并回到已有备份和原生 Profile。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q05](../../plugins/flizzywine--dsh-tavern--tavern-plugin-packages-dsh-tavern/INSIGHT.md#research-q05) 先备份并用测试 Profile，独立核对排队、两次启动和原入口。任务回执需恢复或目录与状态分歧时保留证据，回到受控原生配置。

[查看完整分析 →](../../plugins/flizzywine--dsh-tavern--tavern-plugin-packages-dsh-tavern/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1336062434-root"></a>

## [Minecraft Dev](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sikadi233-hub/minecraft-dev) [![npm 30d 4,332](https://img.shields.io/static/v1?label=npm+30d&message=4%2C332&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/minecraft-dev) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/minecraft-dev)

**主要用途**：Minecraft 开发技能与工具集，用契约、清单审计和错误归属辅助多分片集成。

**建议**：试用

**推荐理由**：维护多个 Minecraft 模块且要协调共享注册的开发者，可在虚拟两片项目试用 freeze、brief、dryRun 合并与合成日志路由。[Q01](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q01) [Q04](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q04) 相较于逐份手工核查接口和所有权，统一契约与变更计划能预先暴露重叠写入并给出可核的错误归属。[Q02](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q02) 缺清单、旧路由或漏诊断时，回到手工核对差异，真实项目另行编译确认。[Q03](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q03)

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：可试用临时虚拟项目的契约、brief 与 dryRun，只喂合成日志；不开 Codex、不启动 Gradle，不使用真实仓库。[Q01](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q01) [Q04](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1336677036-root"></a>

## [dsh-rewind](../../plugins/sirilee--dsh-rewind/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 327](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=327&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SiriLee/dsh-rewind) [![npm 30d 68,912](https://img.shields.io/static/v1?label=npm+30d&message=68%2C912&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin)

**主要用途**：在当前 DSH 会话中预览并回退到指定消息，可恢复受跟踪的本地工作区文件。

**建议**：试用

**推荐理由**：需要重写已发需求的 DSH Web 开发者可以先在可丢弃会话中试用纯对话回退。相比复制要求另开会话，它能从原会话选中目标并尝试把旧消息放回当前草稿。会话头发生变化、草稿没有出现在目标会话或文件状态无法独立核对时，用户应停止继续发送并回到手工复制与 Git 检查点。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q05](../../plugins/sirilee--dsh-rewind/INSIGHT.md#research-q05) 在可丢弃的 DSH Web 垂直任务先做纯对话回退并核对正确会话的草稿，需要文件模式时单独建立 Git 检查点。只要出现无法复核的回退结果，就先核原会话与工作区再决定下一步。

[查看完整分析 →](../../plugins/sirilee--dsh-rewind/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1336708336-root"></a>

## [DSHBox](../../plugins/wsk-build--dshbox/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 511](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=511&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WSK-build/DSHBox)

**主要用途**：在 Android 设备上运行 DeepSeek Harness，集成 Debian 环境、双渲染变体、终端和移动工具。

**建议**：试用

**推荐理由**：离开工作站仍需要继续 DSH 会话的 Android 用户，可以在兼容测试机上用非敏感工作区试一次本地会话和重启恢复。相比远程打开 PC 上的 DSH Web，应用把宿主进程和工作文件留在手机。若恢复后打不开会话或不能确认文件完整，就导出可读数据并回到远端工作站。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：用测试机和非敏感工作区做一次本地会话及重启恢复，保持开发者通道关闭。若数据恢复不明，回到远端 DSH。见 [Q03](../../plugins/wsk-build--dshbox/INSIGHT.md#research-q03)、[Q04](../../plugins/wsk-build--dshbox/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/wsk-build--dshbox/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1336720864-root"></a>

## [dsh-plugin-console](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AlexYin-Tongji/dsh-plugin-console) [![npm 30d 1,111](https://img.shields.io/static/v1?label=npm+30d&message=1%2C111&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-console) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-console)

**主要用途**：在DSH web核对社区插件、管理活动profile并通过确认计划执行安装、更新、暂停和Harness升级。

**建议**：试用

**推荐理由**：维护闭环清楚且确认/恢复有实际源码，但真实代码执行、环境继承和全局升级需限可信本地范围。详见[Q06](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md#research-q06)。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：本地单人维护者可试用，先核对可信代码、精确宿主和备份；canary仅作为兼容线索，异常先盘点实际状态。详见[Q06](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1337978261-root"></a>

## [dsh-message-copy-enhance](../../plugins/asianfleet--dsh-message-copy-enhance/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Asianfleet/dsh-message-copy-enhance) [![npm 30d 1,109](https://img.shields.io/static/v1?label=npm+30d&message=1%2C109&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-message-copy-enhance) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-message-copy-enhance)

**主要用途**：将助手消息选区复制为 Markdown，恢复链接、LaTeX 源码和代码围栏。

**建议**：试用

**推荐理由**：经常将技术回答片段摘入Markdown的Web用户可在常用编辑器先试单条消息内的链接、公式和代码，并核对源文；不用于逐字原稿归档或跨消息选区。若符号、URL或换行静默丢失，禁用并回原消息复制。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：经常摘录技术回答的人可先试，选取链接、公式和多行代码各一段，粘贴到常用编辑器并逐字核对URL、TeX和换行，再测试禁用后默认复制恢复。首次涉及客户端加载，持续在copy时遍历选区DOM，不调用模型；现金、延迟和人工复核时间没有实测值，不写为零。发布包和Git源码的构建路径不同，源码安装含prepare构建，需确认拿到可加载客户端。失败时可禁用并用原消息或手工复制；若静默丢掉代码符号、公式或链接目标，应停止自动依赖。它不适合要求逐字原始Markdown的归档流程。 [Q04](../../plugins/asianfleet--dsh-message-copy-enhance/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/asianfleet--dsh-message-copy-enhance/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1339293057-root"></a>

## [DSH Sidenote](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/g-yixuan/dsh-sidenote) [![npm 30d 6,840](https://img.shields.io/static/v1?label=npm+30d&message=6%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sidenote) [![最新发布 2026-11-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sidenote)

**主要用途**：在 DSH Web 划选批注、打开侧边会话并把选定问答带回主线。

**建议**：试用

**推荐理由**：用 DSH 评审长方案的人，可以先在独立会话用侧聊追问一段脱敏原文。相比手动复制背景和贴回结论，侧聊把引文与回流编入同一界面。如果支线只继承快照或主线中的引文和草稿不一致，就退回普通消息和手工引用。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：在独立 profile 先做一次脱敏引文的局部评审，检查最后正文及引用后再扩大，见 [Q04](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1340266494-root"></a>

## [DSH VSCode Mode](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lenonss/DSH_VsCodeMode) [![npm 30d 12,817](https://img.shields.io/static/v1?label=npm+30d&message=12%2C817&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-mode) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-mode)

**主要用途**：在 DSH Web 对话旁提供 Monaco 编辑器、变更审查、SVN 侧栏和 HTML 计划及材料采集。

**建议**：试用

**推荐理由**：经常用 DSH Web 修改受版本管理的文本的开发者，可以先在临时项目里逐块核对一次会话改动。相比切到外部编辑器找差异，同屏可从会话来源打开文件并对匹配当前证据的差异作保留或撤回。若原始字节缺失、活动会话关闭或磁盘回读不符，应停止该次撤回并回到外部编辑器和版本控制。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：可在一份临时受版本管理文本上，先对照外部 diff 再分别处理两个差异块。工作区不一致、缺证据、写后核对不符时停用撤回并保留现场，回外部工具处理。[Q05](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md#research-q05)

[查看完整分析 →](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1340340493-root"></a>

## [@240xu/dsh-websearch](../../plugins/240xu--dsh-websearch/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 10](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/240xu/dsh-websearch) [![npm 30d 14,308](https://img.shields.io/static/v1?label=npm+30d&message=14%2C308&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-websearch) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-websearch)

**主要用途**：为 DeepSeek Harness 提供多后端聚合搜索和独立网页抓取，支持自定义 MCP 搜索及文档抽取来源。

**建议**：试用

**推荐理由**：经常在 DSH 查公开技术资料的开发者可在隔离配置中试做一次候选搜集和原文核对。相比用单一搜索后端后手动切换工具，这个入口可以保留部分后端成功结果，并按已授权的来源抽取难以读取的公开文档。若候选和原文对不上、接收方超出许可或无法落实留存要求，就恢复原提供者并用浏览器核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：在隔离配置里用公开小样先验证两类提供者，仅开启允许的接收方。原文不一致时回到浏览器，留存条件不成立时恢复原状态。见 [Q05](../../plugins/240xu--dsh-websearch/INSIGHT.md#research-q05)。

[查看完整分析 →](../../plugins/240xu--dsh-websearch/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1340431396-root"></a>

## [dsh-sessions-manager](../../plugins/tobycai--dsh-sessions-manager/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TOBYCAI/dsh-sessions-manager) [![npm 30d 4,126](https://img.shields.io/static/v1?label=npm+30d&message=4%2C126&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sessions-manager) [![最新发布 2026-10-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sessions-manager)

**主要用途**：管理 DSH 会话归档、恢复、工作区移动与回收站。

**建议**：试用

**推荐理由**：需要整理多个 DSH 工作区会话的人，可以在备份副本试一次归档和恢复。它把原本分开查看的归档、移动与后代状态放到同一个入口。如果实际日志或工作区归属与界面不一致，就停用批处理并恢复原生会话和备份。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q03](../../plugins/tobycai--dsh-sessions-manager/INSIGHT.md#research-q03) 用备份副本先试可逆归档和恢复。移动排队后核真实位置，不在首轮启用批量清空。

[查看完整分析 →](../../plugins/tobycai--dsh-sessions-manager/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1340838178-root"></a>

## [dsh-mcp-connector](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 153](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=153&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duhu2000/dsh-mcp-connector) [![npm 30d 53,283](https://img.shields.io/static/v1?label=npm+30d&message=53%2C283&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector)

**主要用途**：在 DeepSeek Harness 中管理 MCP 连接、授权和工具发现，支持 OAuth、API Key 与 HTTP／stdio。

**建议**：试用

**推荐理由**：需要维护多套 MCP 服务的 DSH 操作者可以选一条已授权的只读连接试用。与手动配置相比，它能在一个入口呈现连接、授权与 Host 发现的核对线索。如果工作区、访问权限或业务回执有歧义，停用连接并退回原生配置。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：在隔离配置中核对一个已有权限的只读查询。实测需要把工具发现输出、宿主条件、供应商回执和停用后状态分开记录。[Q05](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md#research-q05)

[查看完整分析 →](../../plugins/duhu2000--dsh-mcp-connector/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1341648244-root"></a>

## [KRouter](../../plugins/398894496-arch--krouter/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/398894496-arch/KRouter)

**主要用途**：让多个编程Agent共享Markdown记忆，通过DSH七个查询工具提供canonical路由、分层全文召回、弱匹配拒答和来源收据。

**建议**：试用

**推荐理由**：lookup-only的共享笔记、拒答和来源收据值得非敏感单用户试用；审核当前状态与ranked旧页，nightly/导入/CLI另评，不能把canonical当事实认证。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：有条件试用lookup-only。先非敏感个人vault核对来源、旧页与拒答，保持原件；nightly/导入/writer按各lane权限另评，不把接头卸载当timer停止。详见[Q07](../../plugins/398894496-arch--krouter/INSIGHT.md#research-q07)。

[查看完整分析 →](../../plugins/398894496-arch--krouter/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1341694685-root"></a>

## [dsh-thumb](../../plugins/aliceljy--dsh-thumb/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AliceLJY/dsh-thumb)

**主要用途**：将DSH窄屏侧栏改为覆盖式抽屉，切换会话后关闭，并调整设置布局和对话密度。

**建议**：试用

**推荐理由**：适合愿意自行维护的个人窄屏DSH用户受控试用，先核对列定位、设置与轨迹交互并保留关闭重载路径；不把免hash当免维护。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：个人窄屏用户可受控试用，先检查会话切换、设置与轨迹，保留?thumb=0后重载的退出路径；定位或触控出现影响任务的问题就停用。详见[Q06](../../plugins/aliceljy--dsh-thumb/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/aliceljy--dsh-thumb/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1342970553-plugin-dsh-voice-mode"></a>

## [dsh-voice-mode](../../plugins/qishuilalala--dsh-voice-mode--plugin-dsh-voice-mode/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/qishuilalala/dsh-voice-mode) [![npm 30d 13,198](https://img.shields.io/static/v1?label=npm+30d&message=13%2C198&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-voice-mode) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-voice-mode)

**主要用途**：为 DSH 会话提供流式语音输入、可编辑转写、回复朗读和字幕，并支持按住说话及发声打断。

**建议**：试用

**推荐理由**：已有 DSH 和麦克风的用户，可在测试会话用持续聆听模式口述公开信息并关掉自动发送，核对草稿后点发送按钮。插件保留转写草稿并在原会话朗读回复，用户可省去单独打开听写和朗读工具。试用时避开强制发送快捷操作，若出现未经确认的提交、串会话或反复误停，退出语音并恢复手动输入。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q05](../../plugins/qishuilalala--dsh-voice-mode--plugin-dsh-voice-mode/INSIGHT.md#research-q05) 在独立测试会话启用持续聆听模式并关闭自动发送，口述公开文本，核对草稿后只点击发送按钮；避开强制发送快捷操作。看到误发或串会话时退出语音，回到手动输入。

[查看完整分析 →](../../plugins/qishuilalala--dsh-voice-mode--plugin-dsh-voice-mode/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1345235144-root"></a>

## [PaperMachine](../../plugins/superjj007--papermachine/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SuperJJ007/papermachine)

**主要用途**：本地运行 Python/R 并以版本化产物和来源记录支持审阅的科研桌面客户端

**建议**：试用

**推荐理由**：能审阅Python/R分析的研究者可在macOS用去敏小数据试用PaperMachine。相较聊天复制代码和图表，它把执行轨迹、环境和产物版本集中，便于逐步核对。若来源断裂、取消结果未知或基准结果不符，应停止扩展并保留日志回到Notebook。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：建议有限试用，见 [Q05](../../plugins/superjj007--papermachine/INSIGHT.md#research-q05)：macOS上先以去敏且已有正确答案的小CSV验证执行轨迹、版本、人工编辑和备份恢复。来源断裂、变量意外清空、取消未知或基准不符就停止扩展并退回Notebook；不据可视化轨迹采用敏感或正式科研结论。

[查看完整分析 →](../../plugins/superjj007--papermachine/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1345883186-root"></a>

## [DSH Short Video Studio](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md)

[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fengyungithub/dsh-short-video-studio) [![npm 30d 4,437](https://img.shields.io/static/v1?label=npm+30d&message=4%2C437&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-short-video-studio) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-short-video-studio)

**主要用途**：在 DSH 会话中连接 ComfyUI，生成、整理和后处理短视频素材。

**建议**：试用

**推荐理由**：已有可用 ComfyUI 工作流的创作者，可以先在独立项目试一条短镜头。相比手工提交和整理文件，画布能把同一镜头的结果放回会话。若没有可播放输出或远端队列状态不明，就停止派发并回到 ComfyUI 核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在一次性工作区做一镜，核查文件、规格及后端状态。需要重新生成前先看队列，见 [Q04](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1346196699-root"></a>

## [dsh-api-dashboard](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 17](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=17&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/133563825as-ai/dsh-api-dashboard) [![npm 30d 4,117](https://img.shields.io/static/v1?label=npm+30d&message=4%2C117&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-api-dashboard) [![最新发布 2026-10-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-api-dashboard)

**主要用途**：在DSH界面汇聚多平台余额/额度、会话及子代理用量估算，支持刷新告警、自定义端点与手动确认更新。

**建议**：试用

**推荐理由**：使用多平台API的单用户可在审阅密钥接收方后试用余额与会话估算看板。相比切各平台控制台和手算token，源码支持同页汇总及旧数据提示，实际对账精度和节费未测。未知模型套默认价、旧余额被当实时或密钥去向不符时，应停止预算判断并回官方控制台，不用自更新修复账单问题。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：可信单用户本地试用，限定Key接收方和刷新，未知模型先缺价核查，估算与官方账单分开，更新优先宿主管理器。详见[Q06](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/133563825as-ai--dsh-api-dashboard/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1349267122-root"></a>

## [dsh-cap-profile](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ansonfishing/dsh-cap-profile)

**主要用途**：扫描 DSH 本地会话历史，按模型展示工具调用、错误签名和时间范围对比。

**建议**：试用

**推荐理由**：适合将其作为本地日志排查索引试用，先核对真实数据和模型归因，不据错误率直接做能力排名。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先确认面板显示真实数据，再选数份脱敏会话核对调用、模型和错误归属；用它缩小排查范围。需要模型选型结论时补同任务结果对照。[Q03](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md#research-q03)

[查看完整分析 →](../../plugins/ansonfishing--dsh-cap-profile/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1350342847-root"></a>

## [DSH Prompt Enhance 草稿辅助](../../plugins/rongxingda--dsh-prompt-enhance/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/rongxingda/dsh-prompt-enhance) [![npm 30d 7,973](https://img.shields.io/static/v1?label=npm+30d&message=7%2C973&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prompt-enhance) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prompt-enhance)

**主要用途**：在原输入框预览、写回或撤销模型重写。

**建议**：试用

**推荐理由**：反复整理 DSH 草稿的用户可用无敏感文本试一次。相比复制到另个会话，插件在原输入框预览并保留应用前草稿及命令标记。若约束、命令或撤销含义不符，就保留原稿手改。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：反复整理 DSH 草稿的用户可用无敏感文本试一次。相比复制到另个会话，插件在原输入框预览并保留应用前草稿及命令标记。若约束、命令或撤销含义不符，就保留原稿手改。 [Q04](../../plugins/rongxingda--dsh-prompt-enhance/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/rongxingda--dsh-prompt-enhance/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1350419329-root"></a>

## [OrcaReplay](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 287](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=287&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Continuum-AI-Corp/OrcaReplay)

**主要用途**：外置 CLI 调试工具，记录 Agent 请求、工具和文件变化，支持模型响应回放、检查点分叉与模型比较。

**建议**：试用

**推荐理由**：能隔离工具副作用的 Agent 开发者，可用无真实秘密的复制项目试用故障录制与严格模型响应回放。相较只看终端日志，源码支持保存请求、匹配差异和文件检查点，便于区分原录制与新模型调用，但尚未证明质量或总成本改善。遇到未匹配请求、无法确认外部写入或敏感材料残留时，用户应停止回放并退回只读trace检查，生产账号和重要项目暂缓接入。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先用可丢弃、无真实秘密的项目做严格回放，只把匹配视为协议重现；分叉需另看真实任务质量与费用。生产工具或外部写入不明时退回只读trace；分享前检查MCP、文件快照和所有附属原件，见 [Q04](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1356896576-dsh-capmap-viz"></a>

## [dsh-capmap-viz](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1741505640/capmap-skills) [![npm 30d 640](https://img.shields.io/static/v1?label=npm+30d&message=640&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@chenjh12/dsh-capmap-viz) [![最新发布 2026-09-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@chenjh12/dsh-capmap-viz)

**主要用途**：解析 CapMap 文档并在 DSH 侧栏展示能力图、状态、前沿和校验门。

**建议**：试用

**推荐理由**：对已有 CapMap 文档的团队有清晰只读导航价值，但必须把图视为声明并回查原文。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：建议试用。适合已经维护 CapMap 文档的小团队，只把图当导航并要求关键判断回到原文；先在单 workspace、小图验证 parse/watch/read 和错误展示。没有文档纪律的项目不应为了图而先引入整套格式。 参见[Q04](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md#research-q04)、[Q06](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md#research-q06)与[Q09](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md#research-q09)。

[查看完整分析 →](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1356960582-root"></a>

## [dsh-usage-analytics](../../plugins/3361805598-gif--dsh-usage-analytics/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/3361805598-gif/dsh-usage-analytics)

**主要用途**：在DSH设置中展示本机1、7、30天Token图表、模型分布和技能调用状态，并支持重建派生缓存。

**建议**：试用

**推荐理由**：适合本机个人用户对小样本受控试用并核对用量字段和索引状态；不作账单、技能成果成功率或多人权限保证。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：个人本机用户可用少量可人工核对的会话试用；先确认宿主依赖与访问控制，遇到用量无法对账、索引持续失败即停止依赖图表。详见[Q06](../../plugins/3361805598-gif--dsh-usage-analytics/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/3361805598-gif--dsh-usage-analytics/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1358316691-root"></a>

## [dsh-model-channel-manager](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ArcaneOrion/dsh-model-channel-manager) [![npm 30d 2,291](https://img.shields.io/static/v1?label=npm+30d&message=2%2C291&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@arcaneorion/dsh-model-channel-manager) [![最新发布 2026-10-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@arcaneorion/dsh-model-channel-manager)

**主要用途**：管理 DSH 模型渠道和轮询组，提供故障转移、模型测试、测速及健康统计界面。

**建议**：试用

**推荐理由**：已维护多个可替代文本渠道的用户，可在人工可核查任务中试用首内容输出前的自动切换。相对失败后手工换模型，源码分析支持候选过滤和提交后不拼接第二模型，但不保证业务答案合格或硬性总时限。输出中断、候选能力不等价或预算超出预期时停止自动重试，退回固定渠道并核对已有输出和费用。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：在固定RC和受控额度下先用等价候选试用，验收首内容前切换、内容后失败只终止一次、用户取消及重启不重放测试。核对实际上游费用和合格结果；长流不能只依赖totalBudgetMs作硬限额，必要时外加截止。[Q03](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md#research-q03)

[查看完整分析 →](../../plugins/arcaneorion--dsh-model-channel-manager/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1358856799-root"></a>

## [DSH BTW](../../plugins/michengai--dsh-btw/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-btw) [![npm 30d 26,903](https://img.shields.io/static/v1?label=npm+30d&message=26%2C903&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-btw) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-btw)

**主要用途**：通过 DSH 的旁问命令基于当前会话上下文获得独立回答，可配置模型与受限工具。

**建议**：试用

**推荐理由**：需要在长任务途中澄清细节的用户可用合成任务试问。旁问按原会话组织独立任务并留取消入口。若当前步骤、权限或主线输出不易确认，就回到主线处理。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/michengai--dsh-btw/INSIGHT.md#research-q04) 在个人合成对照中复查进行中上下文和主线状态。

[查看完整分析 →](../../plugins/michengai--dsh-btw/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1368569221-root"></a>

## [DSH Blender Plugin](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md)

[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md)

[![GitHub ★ 2,449](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C449&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sixtysevenlf/dsh-blender-plugin) [![npm 30d 15,042](https://img.shields.io/static/v1?label=npm+30d&message=15%2C042&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin)

**主要用途**：在 DSH 中驱动 Blender，管理会话、操作、观察、渲染作业与场景检查。

**建议**：试用

**推荐理由**：反复核查 Blender 场景的 DSH 用户可以先用副本提交一次短预览。比手工记录进度多了能回查的作业状态与质量门覆盖。若状态与实际产物不符，或质量门有未执行检查，应回 Blender 核对并保留原场景。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md#research-q04) 用已知网格的副本试一个短作业，核对停止语义及门覆盖后再考虑交付任务。

[查看完整分析 →](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1369398336-packages-dsh-message-edit"></a>

## [EduWork 编辑消息](../../plugins/ecnu--eduwork--packages-dsh-message-edit/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 485](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=485&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 473](https://img.shields.io/static/v1?label=npm+30d&message=473&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-message-edit) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-message-edit)

**主要用途**：在 DSH 中编辑并重发已发送消息，通过原生会话分叉接续，并把旧会话移入归档。

**建议**：试用

**推荐理由**：常在 DSH 中修改已发任务的用户可先用没有外部副作用的测试会话核对改写和分叉。相比手工另开会话，插件会处理回合切点、保留附件和旧会话归档。若断线或分支出现不明确状态，先检查侧栏和实际回合，再退回手工分叉。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先在无外部副作用的会话试用。原会话工具已修改环境时先手工查看，断线时核对分支实际状态。[Q03](../../plugins/ecnu--eduwork--packages-dsh-message-edit/INSIGHT.md#research-q03)

[查看完整分析 →](../../plugins/ecnu--eduwork--packages-dsh-message-edit/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1369398336-packages-dsh-verymath"></a>

## [EduWork VeryMath](../../plugins/ecnu--eduwork--packages-dsh-verymath/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 485](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=485&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 555](https://img.shields.io/static/v1?label=npm+30d&message=555&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-verymath) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-verymath)

**主要用途**：为 DSH 集成数学研究技能、术语库、论文依赖图与外部工具环境检查。

**建议**：试用

**推荐理由**：重复核对双语术语的 DSH 团队可在备份工作区试用同一术语表的面板编辑和对话查询。相比来回操作独立表格，插件能把改动写到共同的项目 JSON 并提示日志问题。若日志无法与保存结果对应或术语表不能从备份重建，停止编辑并回到人工维护。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先用有备份的非生产术语表试用，并对照修改日志。论文图仅供复核关系，始终回到原文。[Q03](../../plugins/ecnu--eduwork--packages-dsh-verymath/INSIGHT.md#research-q03)

[查看完整分析 →](../../plugins/ecnu--eduwork--packages-dsh-verymath/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1371644959-root"></a>

## [OpenCode Go DSH 模型接入](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md)

[![分类：基础设施](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&color=4338ca)](../categories/INFRASTRUCTURE.md)

[![GitHub ★ 389](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=389&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Duskriver/dsh-opencode-go) [![npm 30d 15,569](https://img.shields.io/static/v1?label=npm+30d&message=15%2C569&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go)

**主要用途**：将 Go 和明确启用的 Free 模型注册给 DSH，并显示可取得的控制台历史。

**建议**：试用

**推荐理由**：已有合法 OpenCode 使用条件的 DSH 用户可试一次普通会话。相对独立提供方入口，能在同一宿主选择模型并核对支持网关的历史。若使用资格、输出完整性或费用归属无法确认，就停用试用路线并回到原入口。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：已有授权时用普通会话验证单一路径，异常先回原上游入口。[Q04](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/duskriver--dsh-opencode-go/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1372993989-root"></a>

## [dsh-eteams](../../plugins/2507483326--dsh-eteams/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2507483326/dsh-eteams) [![npm 30d 1,404](https://img.shields.io/static/v1?label=npm+30d&message=1%2C404&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eteams) [![最新发布 2026-09-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eteams)

**主要用途**：为DSH提供领队主导的多会话团队、任务执行链、成员对话与SQLite持久状态。

**建议**：试用

**推荐理由**：可在备份和明确人工验收的任务中试用真实多会话协作；先修正个人状态路径、限定Web管理面并处理近期重启对账缺口。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：试用，备份/可信管理面/明确人工验收，completed按成员报告解读，不能当全自动业务验收。详见[Q08](../../plugins/2507483326--dsh-eteams/INSIGHT.md#research-q08)。

[查看完整分析 →](../../plugins/2507483326--dsh-eteams/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1373309426-root"></a>

## [DSH 论文伴读与译文版本](../../plugins/ggboya--dsh-paper-reader/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GGboya/dsh-paper-reader) [![npm 30d 14,644](https://img.shields.io/static/v1?label=npm+30d&message=14%2C644&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ggboy123/dsh-paper-reader) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ggboy123/dsh-paper-reader)

**主要用途**：在 DSH 读论文、回看页证据并管理译文。

**建议**：试用

**推荐理由**：经常在 DSH 查阅长论文的研究者，可先用公开小 PDF 验证页码。相比手动复制片段，组件可从原会话检索页证据，并在同一论文管理译文版本。若标题、页码或原文引用不符，就停止自动引用并回原 PDF 查找。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：经常在 DSH 查阅长论文的研究者，可先用公开小 PDF 验证页码。相比手动复制片段，组件可从原会话检索页证据，并在同一论文管理译文版本。若标题、页码或原文引用不符，就停止自动引用并回原 PDF 查找。 [Q04](../../plugins/ggboya--dsh-paper-reader/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/ggboya--dsh-paper-reader/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1374007757-plugins-dsh-midscene-plugin"></a>

## [Midscene Bridge](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 132](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=132&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 3,028](https://img.shields.io/static/v1?label=npm+30d&message=3%2C028&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-midscene) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-midscene)

**主要用途**：让 Midscene 的受控界面测试通过本地桥复用 DSH 模型，支持职责选模与图像请求。

**建议**：试用

**推荐理由**：已有 DSH 模型服务、有独立测试 profile 及自有合成测试页面时先验证一组回归断言和模型归因。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md#research-q04) 给出主机可控和合成页面的本地对照。

[查看完整分析 →](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1374055714-root"></a>

## [3chat-customer-growth](../../plugins/3chatai-nct--3chatai-deepseek-harness-plugin/INSIGHT.md)

[![分类：客户服务](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%AE%A2%E6%88%B7%E6%9C%8D%E5%8A%A1&color=b45309)](../categories/CUSTOMER-SERVICE.md)

[![GitHub ★ 7](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/3ChatAI-NCT/3chatai-deepseek-harness-plugin)

**主要用途**：连接3Chat组织的客户、会话和群数据，在DSH中拟稿并经确认上传/发送消息，查询批次结果，国内外连接器按语言分流。

**建议**：试用

**推荐理由**：适合已有3Chat组织团队用测试组织先只读再极小授权发送；动态契约、单次防重放和unknown收据具体，仍须核完整确认/权限和跨调用幂等。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：有条件试用。已有3Chat组织团队先测试组织只读，再经完整内容/目标确认核极小授权发送、unknown与批次恢复。详见[Q07](../../plugins/3chatai-nct--3chatai-deepseek-harness-plugin/INSIGHT.md#research-q07)。

[查看完整分析 →](../../plugins/3chatai-nct--3chatai-deepseek-harness-plugin/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1377185339-root"></a>

## [@240xu/dsh-session-lazy-view](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![npm 30d 1,359](https://img.shields.io/static/v1?label=npm+30d&message=1%2C359&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-session-lazy-view) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-session-lazy-view)

**主要用途**：以独立网页只读查看本地会话尾帧，提供时间线、搜索、统计及Markdown导出。

**建议**：试用

**推荐理由**：本机只读尾部排查有明确可控试用路径，全文资源与投影完整性限制必须保留。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：适合本机维护者先用只读小范围试用，默认tail或fast统计；搜索未命中和统计异常必须回原件复核。远程共享服务、任意符号链接目录或需完整审计时暂缓。参见[Q06](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1378350155-root"></a>

## [dsh-plugin-preflight](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AphyTOT/dsh-plugin-preflight)

**主要用途**：以 CLI 和模型工具预检 DSH 插件清单、patch、客户端包和预发布 peer 范围。

**建议**：试用

**推荐理由**：供反复发布或提交 DSH 插件的作者／维护者作为额外只读预检试用；先选择匹配宿主的目录，对已知正确和已知错误样本核对CLI报告及strict策略，确认工具存在或使用CLI。无finding只代表可见环境内已实现规则未发现问题，不能替代打包、代码审阅和真实宿主验收；误报漏报、简化semver边界及当前宿主兼容尚未独立验证。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先对已知正确和已知错误的插件各检查一次，核对规则是否符合当前宿主。把它加入提交前流程，保留真实打包和加载检查；本地链接导致工具缺席时确认CLI路径。[Q03](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md#research-q03)

[查看完整分析 →](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1382064515-root"></a>

## [dsh-browser-cdp](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-browser-cdp) [![npm 30d 255,022](https://img.shields.io/static/v1?label=npm+30d&message=255%2C022&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp)

**主要用途**：在 DeepSeek Harness 中连接浏览器后端，提供结构化网页操作工具和可查看、接手 Agent 页面操作的观察窗口。

**建议**：试用

**推荐理由**：使用 DSH 的测试人员可以在临时浏览实例里观察一个已授权的测试页面，核对 Agent 的行为后尝试人工接手。相比在独立浏览器和对话窗口之间切换，他们可以在 DSH 里一起看到浏览画面和操作入口。如果观察窗目标与预期标签不一致、无法确认连接来路或临时实例不能收回，测试人员应停止操作并用普通浏览器完成核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先用临时浏览实例打开一张已获准的本地测试页，核对帮助工具与观察窗，然后做两张不同标题页面的目标核对。对不上目标或退出不了时暂停，把验收交回普通浏览器。[Q05](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q05)

[查看完整分析 →](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1386463441-root"></a>

## [dsh-cache-bricks](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)



**主要用途**：用缓存棋盘展示 DSH 模型请求活动，并提供请求详情、对比、对话定位和历史回看。

**建议**：试用

**推荐理由**：适合本地单用户维护者试用缓存诊断；先核对usage口径、隐私访问和记录淘汰，不把颜色当优化效果。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：建议本地单用户维护者用不敏感会话试用，先核对attempt、usage和访问边界；主链延迟、字段错位、UI干扰或权限不清时停止，回到宿主日志。详见[Q07](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md#research-q07)。

[查看完整分析 →](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1400109121-root"></a>

## [dock-spreadsheet](../../plugins/aks1st--dock-spreadsheet/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![npm 30d 413](https://img.shields.io/static/v1?label=npm+30d&message=413&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-spreadsheet) [![最新发布 2026-10-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-spreadsheet)

**主要用途**：在DSH dock-files中只读预览XLSX、XLS、ODS、CSV与TSV，支持切表、搜索筛选、坐标检查和显式链接导航。

**建议**：试用

**推荐理由**：同屏五格式与坐标/文本细节实用，可信私有Host普通文件可试；先核授权/资源和缓存/排序边界。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：可信私有Host普通文件可条件试用，先核三方加载/路径权限、缓存与字符串排序；公开Host/恶意大书/验算不宜直接依赖。详见[Q06](../../plugins/aks1st--dock-spreadsheet/INSIGHT.md#research-q06)。

[查看完整分析 →](../../plugins/aks1st--dock-spreadsheet/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1401037852-root"></a>

## [dsh-redstone-music](../../plugins/19north--dsh-redstone-music/INSIGHT.md)

[![分类：内容生产](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%86%85%E5%AE%B9%E7%94%9F%E4%BA%A7&color=be185d)](../categories/CONTENT-CREATION.md)



**主要用途**：把 MIDI 与 SoundFont 渲染结果编排成 Minecraft 红石音乐数据包。

**建议**：试用

**推荐理由**：本地工件可控，但远程前必须证明听感和回滚。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：建议试用，但只限本地世界和测试服。先短曲 render、审计划、build、离线试听，备份后再开 RCON；丢音、TPS 异常、凭据暴露或无法恢复旧包即停止。 参见[Q04](../../plugins/19north--dsh-redstone-music/INSIGHT.md#research-q04)、[Q06](../../plugins/19north--dsh-redstone-music/INSIGHT.md#research-q06)与[Q09](../../plugins/19north--dsh-redstone-music/INSIGHT.md#research-q09)。

[查看完整分析 →](../../plugins/19north--dsh-redstone-music/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1401476500-root"></a>

## [Answer me with HTML](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 6,852](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C852&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/QingYunA/answer-me-with-html)

**主要用途**：将 Markdown 草稿生成包含图示、分步讲解和图片的单页 HTML，供本地浏览与复核。

**建议**：试用

**推荐理由**：经常讲解软件流程的开发者可以用一段无敏感内容的调用链试做一页 HTML。相比在文字后另画图，他们可以以同一份 Markdown 草稿生成图与分步说明。如果目标预览器打不开、节点方向不可靠或页面含不宜分享的原稿与图片，应回到纯文本交付。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先从无敏感短流程试一页，核对实际 HTML 的源稿、图文和目标阅读端。任何复制失败应复核手工文本，另存失败保留原 HTML 或用文字继续；确需语音且配置不可核对时用纯字幕。[Q03](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md#research-q03) [Q04](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md#research-q04)

[查看完整分析 →](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1404250132-root"></a>

## [DSH Office](../../plugins/copylee711--dsh-office/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/copylee711/dsh-office) [![npm 30d 7,963](https://img.shields.io/static/v1?label=npm+30d&message=7%2C963&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-office) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-office)

**主要用途**：在 Windows 的原生 Word、Excel 与 PowerPoint 中读取、编辑、渲染和保存当前文档。

**建议**：试用

**推荐理由**：使用 Windows 和 Word 的文档编辑者适合拿一份副本试编脚注。原生文档的结构化读取和目标锚点使结果可核查。存在并行修改或撤销条件不清时，先停止并回到副本对照。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/copylee711--dsh-office/INSIGHT.md#research-q04) 用副本文稿核对连续与每页编号、批次部分失败和保存。

[查看完整分析 →](../../plugins/copylee711--dsh-office/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1406611614-root"></a>

## [AI 残渣清运](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md)

[![分类：软件交付](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E8%BD%AF%E4%BB%B6%E4%BA%A4%E4%BB%98&color=334155)](../categories/SOFTWARE-DELIVERY.md)



**主要用途**：按规则把代理副产物移入可恢复回收站，并支持项目结项归档。

**建议**：试用

**推荐理由**：规则稳定且有版本控制的项目可先 dry-run 后试用；正式产物零误收和可恢复是硬门槛。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：适合副产物命名规律稳定、能先维护 ignore 且使用版本控制的项目试用；高价值数据目录或命名混乱仓库只运行 dry-run。成功标准是目标残渣召回达到门槛、正式文件零误收、结项引用全部可打开且 restore latest 可恢复；出现一次无法恢复的误收或 detached 清理无清单即停止自动模式。 [Q09](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md#research-q09)

[查看完整分析 →](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1407166868-root"></a>

## [dsh-fullscreen-input](../../plugins/al-yichen--dsh-fullscreen-input/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AL-Yichen/dsh-fullscreen-input) [![npm 30d 748](https://img.shields.io/static/v1?label=npm+30d&message=748&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fullscreen-input) [![最新发布 2026-10-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fullscreen-input)

**主要用途**：为DSH增加可移动缩放的全屏草稿编辑面板，共用引用与附件，Enter换行、Ctrl/Cmd+Enter发送。

**建议**：试用

**推荐理由**：仅建议在固定宿主、单会话、无敏感且另有副本的纯文本长草稿范围试用：先核主框同步，关闭面板后在宿主主框核对并发送；初期不在面板内新增附件或编辑引用，不以关闭面板当发送回执。多引用、附件选择和异步提交尚未实测，当前不能支持富文本日常主力编辑或独立草稿保全。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：固定宿主长文编辑可试用，先小草稿检查引用附件。详见[Q05](../../plugins/al-yichen--dsh-fullscreen-input/INSIGHT.md#research-q05)。

[查看完整分析 →](../../plugins/al-yichen--dsh-fullscreen-input/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1409970706-root"></a>

## [DSH Zotero](../../plugins/peijiping--dsh-plugin-zotero/INSIGHT.md)

[![分类：研究与知识](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E7%A0%94%E7%A9%B6%E4%B8%8E%E7%9F%A5%E8%AF%86&color=7c3aed)](../categories/RESEARCH-KNOWLEDGE.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/peijiping/dsh-plugin-zotero) [![npm 30d 12,916](https://img.shields.io/static/v1?label=npm+30d&message=12%2C916&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-zotero) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-zotero)

**主要用途**：在 DSH 浏览 Zotero 文献与 PDF，检索并引用摘录、笔记、标注和出处到会话。

**建议**：试用

**推荐理由**：有两篇公开论文要对照的研究者可试用只读路径。证据链接可直接回读原条目，有助于检查引用位置。引用错位或依赖不通时，保留手工页码和独立参考文献。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/peijiping--dsh-plugin-zotero/INSIGHT.md#research-q04) 用两篇公开论文检查每项出处，保存手工页码退路。

[查看完整分析 →](../../plugins/peijiping--dsh-plugin-zotero/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1410158572-root"></a>

## [DSH Preset Workshop](../../plugins/zai-g--dsh-preset-workshop/INSIGHT.md)

[![分类：个人效率](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E4%B8%AA%E4%BA%BA%E6%95%88%E7%8E%87&color=2563eb)](../categories/PERSONAL-PRODUCTIVITY.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Zai-G/dsh-preset-workshop) [![npm 30d 2,835](https://img.shields.io/static/v1?label=npm+30d&message=2%2C835&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-workshop) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-workshop)

**主要用途**：在 DSH 创建、预览和迁移 Agent 预设，并为导入项匹配目标环境中的可用工具。

**建议**：试用

**推荐理由**：需要复用审稿预设的维护者可以先迁移一个小样。导入计划明确目标机器的工具情况，便于检查来源。若多实现难以匹配或恢复不明，就保留原预设。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：[Q04](../../plugins/zai-g--dsh-preset-workshop/INSIGHT.md#research-q04) 挑一个小预设做双端对照。

[查看完整分析 →](../../plugins/zai-g--dsh-preset-workshop/INSIGHT.md)

[返回表格](#column-index)

<a id="plugin-1412721907-root"></a>

## [DeepSeek Harness Intelligent UI](../../plugins/dreamfarer-space--deepseek-harness-intelligent-ui/INSIGHT.md)

[![分类：办公与运营](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=&message=%E5%8A%9E%E5%85%AC%E4%B8%8E%E8%BF%90%E8%90%A5&color=0f766e)](../categories/OFFICE-OPERATIONS.md)

[![GitHub ★ 38](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=38&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dreamfarer-space/deepseek-harness-intelligent-ui) [![npm 30d 4,273](https://img.shields.io/static/v1?label=npm+30d&message=4%2C273&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-harness-intelligent-ui) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-harness-intelligent-ui)

**主要用途**：在 DSH 会话内生成可交互组件、更新视图和运行隔离小部件。

**建议**：试用

**推荐理由**：要在 DSH 比较小型结构化数据的用户，可以先用一张非敏感的交互表检验筛选。相比反复请模型改写 Markdown 表，浏览器可直接操作已经呈现的数据。如果重载或补丁后结果对不上原表，就退回 Markdown 核对。

**核查情况**：已核查固定版本源码；无同版本宿主验收记录。

**试用条件**：先用固定非敏感小表核对实际筛选和一次补丁，结果不符则恢复原表，见 [Q04](../../plugins/dreamfarer-space--deepseek-harness-intelligent-ui/INSIGHT.md#research-q04)。

[查看完整分析 →](../../plugins/dreamfarer-space--deepseek-harness-intelligent-ui/INSIGHT.md)

[返回表格](#column-index)

[返回首页](../../../README.md)

## 更新时间

2026-12-09
