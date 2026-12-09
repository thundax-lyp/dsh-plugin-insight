# DSH Plugin Insight [![已研究 1707](https://img.shields.io/static/v1?label=%E5%B7%B2%E7%A0%94%E7%A9%B6&message=1707&color=766494&style=flat&labelColor=555555&logoColor=white)](data/views/categories/INDEX.md)

按 DSH 使用场景查找插件与相关工具，了解用途、使用条件和核查结果。

[推荐尝试](data/views/columns/RECOMMENDED.md) · [最近发布](data/views/columns/LATEST.md) · [下载热门](data/views/columns/HOT.md) · [按场景查找](data/views/categories/INDEX.md)

<img src="assets/dsh-plugin-insight-banner.svg" alt="DSH Plugin Insight：从源码与证据中识别贡献、限制与创新方向" width="960">

## [推荐尝试](data/views/columns/RECOMMENDED.md)

> 展示最近 15 天有仓库推送或已核实 npm 发版的推荐，详情列出试用或安装条件。

- **[CC Safety Net](data/plugins/kenryu42--cc-safety-net/INSIGHT.md)** ｜ 在 DSH 的工具调用前应用本地安全规则，报告拒绝原因、配置降级和部分未声明工具。

    **推荐理由**：维护 DSH 工作区的开发者可以在保留原审批的临时 profile 中，只用无副作用的模拟工具验证一条拒绝规则。相比逐条手工辨认，他们可以按同一规则在进入工具之前收到判定并检查报告。若调用计数与预期不符、活动规则无法查明或宿主未提供前置入口，应回到原审批和系统权限管理。

    **试用条件**：先在保留原审批的临时 profile 里用无副作用的模拟工具核对执行计数与策略原因。事实不符时停用临时插件，维持原审批和系统权限。[Q03](data/plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q03)

    [查看完整分析](data/plugins/kenryu42--cc-safety-net/INSIGHT.md)

- **[ModLens](data/plugins/liustack--modlens/INSIGHT.md)** ｜ 为 DSH 文本模型补充贴图和图像读取能力，将截图转换成可追问的结构化文字证据。

    **推荐理由**：经常在 DSH 文本会话里核对非敏感截图的用户，可以借 ModLens 保留图像引用并追问某个字段。相比重新找原图后手工回填，插件可从会话里按已知附件及关注点发起结构化读取。若说不清截图会被发给哪个服务、字段核对失败或停用后仍能调用旧路由，就停止试用并回到手工摘录。

    **试用条件**：[Q05](data/plugins/liustack--modlens/INSIGHT.md#research-q05) 先查批准的引擎、数据去向和预算，再以两张可区别的合成图分别测试初读、重复追问和关停。若关停前已经开始粘贴，确认收到的路径后再主动补贴遗漏图片。原图错配、关键字段误读、端点不明或禁用后旧路由仍留存时，回到人工摘录或已验收的原生视觉。

    [查看完整分析](data/plugins/liustack--modlens/INSIGHT.md)

- **[Mirage DSH Providers](data/plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md)** ｜ 为 DeepSeek Harness 提供 Mirage 工作区的文件、命令、受管进程及长输出存储接口。

    **推荐理由**：已有 Mirage 挂载、要让 DSH 同时查同一份文件并生成短结果的人员，可以先在独立配置里试合成数据。相比先把资料下载到原生命令目录，插件可让受支持的文件、Bash 和溢出输出接口使用同一虚拟路径。若文件位置、权限回执或完整输出无法相互核对，就保留测试记录并回到原生配置。

    **试用条件**：[Q06](data/plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q06) 用独立 profile 核对 cwd、权限拒绝和输出恢复，任何不明就先回到原生 provider。

    [查看完整分析](data/plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md)

## [最近发布](data/views/columns/LATEST.md)

> 查看最近发布的版本，了解用途和使用条件。

- [DSH Fish Memory](data/plugins/yuuyuko-uu--dsh-fish-memory/INSIGHT.md) · 为 DeepSeek Harness 会话保存和召回长期记忆，在设置页管理记忆、检索策略和诊断记录。 · [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-memory)
- [dsh-deep-ptc-mode](data/plugins/lishize20040802-rgb--dsh-deep-ptc-mode/INSIGHT.md) · 通过 DSH 预设和会话投影串联任务简报、互动卡片及宿主测试的许可。 · [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deep-ptc-mode)
- [DSH Memory 灵枢](data/plugins/furongjun-1999--dsh-memory/INSIGHT.md) · 将 DSH 会话接入认知图，支持记忆写入、主动检索与自动召回。 · [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory)

## [下载热门](data/views/columns/HOT.md)

> 从近期下载较多的插件中，寻找适合自己任务的工具。

- [DSH 移动端插件](data/plugins/wnluo--dsh-mobile-plugin/INSIGHT.md) · 为 DSH 桌面宿主提供移动 API 和传输入口，供配对手机接续会话、查看进度及操作工作区。 · [![npm 30d 11,057,053](https://img.shields.io/static/v1?label=npm+30d&message=11%2C057%2C053&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin)
- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩、按需回读，并为 DSH 提供代理接线和状态界面。 · [![npm 30d 3,845,894](https://img.shields.io/static/v1?label=npm+30d&message=3%2C845%2C894&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [REA](data/plugins/morluto--rea/INSIGHT.md) · 通过终端或 MCP 调查原生二进制、JavaScript、Electron、.NET 与网站，输出分析证据及限制。 · [![npm 30d 1,944,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C944%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents)

## 按场景查找

| 分类 | 用途 | 数量 |
| --- | --- | ---: |
| [个人效率](data/views/categories/PERSONAL-PRODUCTIVITY.md) | 输入、会话、快捷操作与个人工作体验 | 495 |
| [办公与运营](data/views/categories/OFFICE-OPERATIONS.md) | 工作记录、日程、团队用量与日常运营 | 76 |
| [研究与知识](data/views/categories/RESEARCH-KNOWLEDGE.md) | 信息检索、网页读取、笔记与长期知识 | 202 |
| [软件交付](data/views/categories/SOFTWARE-DELIVERY.md) | 代码开发、任务编排、调试与交付流程 | 563 |
| [内容生产](data/views/categories/CONTENT-CREATION.md) | 写作、语音、图片与视频内容生产 | 109 |
| [客户服务](data/views/categories/CUSTOMER-SERVICE.md) | 客户沟通、服务响应与支持流程 | 1 |
| [基础设施](data/views/categories/INFRASTRUCTURE.md) | 模型接入、认证、运行环境与系统支撑 | 256 |
| [其他](data/views/categories/OTHER.md) | 其他尚未归入上述场景的插件 | 5 |

[浏览全部分类](data/views/categories/INDEX.md)

## 研究出处

- [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
- [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness)

## LICENSE

[CC0-1.0](LICENSE)

## 更新时间

2026-12-09
