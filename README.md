# DSH Plugin Insight [![已研究 1644](https://img.shields.io/static/v1?label=%E5%B7%B2%E7%A0%94%E7%A9%B6&message=1644&color=766494&style=flat&labelColor=555555&logoColor=white)](data/views/categories/INDEX.md)

按 DSH 使用场景查找插件与相关工具，了解用途、使用条件和核查结果。

[推荐尝试](data/views/columns/RECOMMENDED.md) · [最近发布](data/views/columns/LATEST.md) · [下载热门](data/views/columns/HOT.md) · [按场景查找](data/views/categories/INDEX.md)

<img src="assets/dsh-plugin-insight-banner.svg" alt="DSH Plugin Insight：从源码与证据中识别贡献、限制与创新方向" width="960">

## [推荐尝试](data/views/columns/RECOMMENDED.md)

> 展示最近 15 天有仓库推送或已核实 npm 发版的推荐，详情列出试用或安装条件。

- **[WeKnora DSH](data/plugins/tencent--weknora--packages-dsh-weknora/INSIGHT.md)** ｜ 为 DeepSeek Harness 提供 WeKnora 知识库检索、文档补读和问答工具。

    **推荐理由**：已有 WeKnora 和专用最小权限凭据的团队可用它在 DSH 核对一份合成制度。比打开网页复制片段多了同一会话内的查找、补读和分页状态。若返回内容无法定位原文或超出预期库范围，便停用工具并退回门户核查。

    **试用条件**：先按 [Q05](data/plugins/tencent--weknora--packages-dsh-weknora/INSIGHT.md#research-q05) 做一次原文查证。仍无法给出段落落点时，应退出自动检索并使用现有资料门户。

    [查看完整分析](data/plugins/tencent--weknora--packages-dsh-weknora/INSIGHT.md)

- **[Hindsight Coding Agents](data/plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md)** ｜ 把 Hindsight 项目记忆接入 DeepSeek Harness，按工作区召回工程决策，并可自动写回会话。

    **推荐理由**：已获授权的项目维护者可在隔离工作区试用 Hindsight 帮助 DSH 的交接。与手动检索项目记录相比，它可以在有新用户问题时按工作区提供旧决定线索。若有效 bank、回忆出处或停用后写入状态无法核对，转回 Git 和人工交接。

    **试用条件**：用一个隔离工作区和公开样例对照查出处，确认工作区与存储服务预期一致后再评估持续使用。发现旧写回范围不清时先暂停并采用原有交接资料。[Q05](data/plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md#research-q05)

    [查看完整分析](data/plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md)

- **[CC Safety Net](data/plugins/kenryu42--cc-safety-net/INSIGHT.md)** ｜ 在 DSH 的工具调用前应用本地安全规则，报告拒绝原因、配置降级和部分未声明工具。

    **推荐理由**：维护 DSH 工作区的开发者可以在保留原审批的临时 profile 中，只用无副作用的模拟工具验证一条拒绝规则。相比逐条手工辨认，他们可以按同一规则在进入工具之前收到判定并检查报告。若调用计数与预期不符、活动规则无法查明或宿主未提供前置入口，应回到原审批和系统权限管理。

    **试用条件**：先在保留原审批的临时 profile 里用无副作用的模拟工具核对执行计数与策略原因。事实不符时停用临时插件，维持原审批和系统权限。[Q03](data/plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q03)

    [查看完整分析](data/plugins/kenryu42--cc-safety-net/INSIGHT.md)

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
| [个人效率](data/views/categories/PERSONAL-PRODUCTIVITY.md) | 输入、会话、快捷操作与个人工作体验 | 478 |
| [办公与运营](data/views/categories/OFFICE-OPERATIONS.md) | 工作记录、日程、团队用量与日常运营 | 72 |
| [研究与知识](data/views/categories/RESEARCH-KNOWLEDGE.md) | 信息检索、网页读取、笔记与长期知识 | 192 |
| [软件交付](data/views/categories/SOFTWARE-DELIVERY.md) | 代码开发、任务编排、调试与交付流程 | 541 |
| [内容生产](data/views/categories/CONTENT-CREATION.md) | 写作、语音、图片与视频内容生产 | 101 |
| [客户服务](data/views/categories/CUSTOMER-SERVICE.md) | 客户沟通、服务响应与支持流程 | 1 |
| [基础设施](data/views/categories/INFRASTRUCTURE.md) | 模型接入、认证、运行环境与系统支撑 | 254 |
| [其他](data/views/categories/OTHER.md) | 其他尚未归入上述场景的插件 | 5 |

[浏览全部分类](data/views/categories/INDEX.md)

## 研究出处

- [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
- [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness)

## LICENSE

[CC0-1.0](LICENSE)

## 更新时间

2026-12-07
