# DSH Plugin Insight [![已研究 1670](https://img.shields.io/static/v1?label=%E5%B7%B2%E7%A0%94%E7%A9%B6&message=1670&color=766494&style=flat&labelColor=555555&logoColor=white)](data/views/categories/INDEX.md)

按 DSH 使用场景查找插件与相关工具，了解用途、使用条件和核查结果。

[推荐尝试](data/views/columns/RECOMMENDED.md) · [最近发布](data/views/columns/LATEST.md) · [下载热门](data/views/columns/HOT.md) · [按场景查找](data/views/categories/INDEX.md)

<img src="assets/dsh-plugin-insight-banner.svg" alt="DSH Plugin Insight：从源码与证据中识别贡献、限制与创新方向" width="960">

## [推荐尝试](data/views/columns/RECOMMENDED.md)

> 展示最近 15 天有仓库推送或已核实 npm 发版的推荐，详情列出试用或安装条件。

- **[CC Safety Net](data/plugins/kenryu42--cc-safety-net/INSIGHT.md)** ｜ 在 DSH 的工具调用前应用本地安全规则，报告拒绝原因、配置降级和部分未声明工具。

    **推荐理由**：维护 DSH 工作区的开发者可以在保留原审批的临时 profile 中，只用无副作用的模拟工具验证一条拒绝规则。相比逐条手工辨认，他们可以按同一规则在进入工具之前收到判定并检查报告。若调用计数与预期不符、活动规则无法查明或宿主未提供前置入口，应回到原审批和系统权限管理。

    **试用条件**：先在保留原审批的临时 profile 里用无副作用的模拟工具核对执行计数与策略原因。事实不符时停用临时插件，维持原审批和系统权限。[Q03](data/plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q03)

    [查看完整分析](data/plugins/kenryu42--cc-safety-net/INSIGHT.md)

- **[DSH Better Sidebar](data/plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md)** ｜ 为 DeepSeek Harness 提供会话侧栏和底部工作台，集中查看文件、Git 变更、任务与侧聊，并支持插件扩展标签与预览。

    **推荐理由**：已经使用匹配 DSH alpha 版本的开发者，可以在独立低权限配置里试着只读定位两份不同工作树的同名文件。相比到外部编辑器逐个切目录，他们可以从会话旁直接查看解析到的文件和改动。若出现双挂载、文件来源不明或授权无法确认，开发者应停止在侧栏编辑并回到原生 DSH 和编辑器。

    **试用条件**：先在隔离的低权限 DSH profile 中做两个同名文件的只读定位，再检查侧聊草稿和关闭增强时间线后的回退；任何路径或授权无法确认时从原生 DSH 或编辑器继续。[Q05](data/plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q05)

    [查看完整分析](data/plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md)

- **[DSH 插件市场](data/plugins/dsh-market--dsh-market/INSIGHT.md)** ｜ 在 DeepSeek Harness 内浏览并检索社区插件、安装和更新包，管理 profile 配置备份与更新提醒。

    **推荐理由**：经常维护多个社区插件的 DSH 管理者可在独立 Web profile 试用一个非关键包。市场把目录候选与宿主管理回执集中起来，可和手工安装逐步核对来源、落盘及激活。来源无法确认或写入迟迟未收敛时暂停变更并切回原 profile。

    **试用条件**：在独立的 Web profile 选一个已能手工安装的非关键插件。分别检查目录来源、依赖写入和重启后的核心功能。使用 Desktop 时先确认宿主的包管理服务和实际目录。出现回执不明确时暂停追加变更，待证据收敛再退出测试 profile。[Q03](data/plugins/dsh-market--dsh-market/INSIGHT.md#research-q03) [Q04](data/plugins/dsh-market--dsh-market/INSIGHT.md#research-q04) [Q06](data/plugins/dsh-market--dsh-market/INSIGHT.md#research-q06)

    [查看完整分析](data/plugins/dsh-market--dsh-market/INSIGHT.md)

## [最近发布](data/views/columns/LATEST.md)

> 查看最近发布的版本，了解用途和使用条件。

- [DSH 控制台](data/plugins/chenjun25--dsh-console-hm/INSIGHT.md) · 在 DSH 电脑端提供鸿蒙客户端连接和宿主状态面板，可分别观察手机活动及 DSH 会话服务健康。 · [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-console-hm)
- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩、按需回读，并为 DSH 提供代理接线和状态界面。 · [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [DSH Skill Explorer](data/plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md) · 在 DSH Web 浏览按来源分组的技能，并提供启停、创建、编辑、导入与移除入口。 · [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer)

## [下载热门](data/views/columns/HOT.md)

> 从近期下载较多的插件中，寻找适合自己任务的工具。

- [DSH 移动端插件](data/plugins/wnluo--dsh-mobile-plugin/INSIGHT.md) · 为 DSH 桌面宿主提供移动 API 和传输入口，供配对手机接续会话、查看进度及操作工作区。 · [![npm 30d 11,057,053](https://img.shields.io/static/v1?label=npm+30d&message=11%2C057%2C053&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin)
- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩、按需回读，并为 DSH 提供代理接线和状态界面。 · [![npm 30d 3,845,894](https://img.shields.io/static/v1?label=npm+30d&message=3%2C845%2C894&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [REA](data/plugins/morluto--rea/INSIGHT.md) · 通过终端或 MCP 调查原生二进制、JavaScript、Electron、.NET 与网站，输出分析证据及限制。 · [![npm 30d 1,944,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C944%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents)

## 按场景查找

| 分类 | 用途 | 数量 |
| --- | --- | ---: |
| [个人效率](data/views/categories/PERSONAL-PRODUCTIVITY.md) | 输入、会话、快捷操作与个人工作体验 | 488 |
| [办公与运营](data/views/categories/OFFICE-OPERATIONS.md) | 工作记录、日程、团队用量与日常运营 | 76 |
| [研究与知识](data/views/categories/RESEARCH-KNOWLEDGE.md) | 信息检索、网页读取、笔记与长期知识 | 197 |
| [软件交付](data/views/categories/SOFTWARE-DELIVERY.md) | 代码开发、任务编排、调试与交付流程 | 547 |
| [内容生产](data/views/categories/CONTENT-CREATION.md) | 写作、语音、图片与视频内容生产 | 103 |
| [客户服务](data/views/categories/CUSTOMER-SERVICE.md) | 客户沟通、服务响应与支持流程 | 1 |
| [基础设施](data/views/categories/INFRASTRUCTURE.md) | 模型接入、认证、运行环境与系统支撑 | 253 |
| [其他](data/views/categories/OTHER.md) | 其他尚未归入上述场景的插件 | 5 |

[浏览全部分类](data/views/categories/INDEX.md)

## 研究出处

- [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
- [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness)

## LICENSE

[CC0-1.0](LICENSE)

## 更新时间

2026-12-07
