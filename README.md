# DSH Plugin Insight [![已研究 1608](https://img.shields.io/static/v1?label=%E5%B7%B2%E7%A0%94%E7%A9%B6&message=1608&color=766494&style=flat&labelColor=555555&logoColor=white)](data/views/categories/INDEX.md)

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

- **[OpenViking DSH Memory](data/plugins/volcengine--openviking--examples-dsh-memory-plugin/INSIGHT.md)** ｜ 在 DeepSeek Harness 会话中接入 OpenViking 召回、消息捕获、Skill 和 MCP。

    **推荐理由**：在独立服务用公开项目例子进行交接的 DSH 维护者，可试用自动召回加按需历史查询。与人工重找笔记相比，它能在恢复和压缩后的会话中提供项目线索。若身份、模型出口或已排队记录无法核对，就暂停并留用项目笔记和手工检索。

    **试用条件**：先验证测试服务的唯一标记和实际 provider。复核退出时的历史记录，不在真实项目上首次试验。若读不到出处或难以解释数据去向，回到手工项目笔记。[Q05](data/plugins/volcengine--openviking--examples-dsh-memory-plugin/INSIGHT.md#research-q05)

    [查看完整分析](data/plugins/volcengine--openviking--examples-dsh-memory-plugin/INSIGHT.md)

## [最近发布](data/views/columns/LATEST.md)

> 查看最近发布的版本，了解用途和使用条件。

- [@240xu/dsh-websearch](data/plugins/240xu--dsh-websearch/INSIGHT.md) · 为 DeepSeek Harness 提供多后端聚合搜索和独立网页抓取，支持自定义 MCP 搜索及文档抽取来源。 · [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-websearch)
- [DSH ChatGPT Subscription](data/plugins/aa728848--dsh-chatgpt-subscription/INSIGHT.md) · 在 DeepSeek Harness 中接入多种模型服务，集中管理账号、模型和配额，并提供进展与工作流扩展。 · [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eddyskywalker/dsh-chatgpt-subscription)
- [FinSafe DSH Windows](data/plugins/finogeeks--finsafe--integrations-dsh-windows/INSIGHT.md) · Windows 桌面插件将 FinSafe 保护状态以及启动、更新、卸载入口接入 DSH。 · [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@finogeeks2026/finshield-dsh)

## [下载热门](data/views/columns/HOT.md)

> 从近期下载较多的插件中，寻找适合自己任务的工具。

- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩与按需回读，并在 DSH 中接入压缩代理、工具和状态界面。 · [![npm 30d 3,554,772](https://img.shields.io/static/v1?label=npm+30d&message=3%2C554%2C772&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [REA](data/plugins/morluto--rea/INSIGHT.md) · 通过终端或 MCP 调查原生二进制、JavaScript、Electron、.NET 与网站，输出分析证据及限制。 · [![npm 30d 1,944,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C944%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents)
- [DSH 插件市场](data/plugins/dsh-market--dsh-market/INSIGHT.md) · 在 DeepSeek Harness 中查找插件、比较兼容版本、安装和更新包，并管理配置备份和更新提醒。 · [![npm 30d 1,215,840](https://img.shields.io/static/v1?label=npm+30d&message=1%2C215%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)

## 按场景查找

| 分类 | 用途 | 数量 |
| --- | --- | ---: |
| [个人效率](data/views/categories/PERSONAL-PRODUCTIVITY.md) | 输入、会话、快捷操作与个人工作体验 | 477 |
| [办公与运营](data/views/categories/OFFICE-OPERATIONS.md) | 工作记录、日程、团队用量与日常运营 | 66 |
| [研究与知识](data/views/categories/RESEARCH-KNOWLEDGE.md) | 信息检索、网页读取、笔记与长期知识 | 187 |
| [软件交付](data/views/categories/SOFTWARE-DELIVERY.md) | 代码开发、任务编排、调试与交付流程 | 523 |
| [内容生产](data/views/categories/CONTENT-CREATION.md) | 写作、语音、图片与视频内容生产 | 98 |
| [客户服务](data/views/categories/CUSTOMER-SERVICE.md) | 客户沟通、服务响应与支持流程 | 1 |
| [基础设施](data/views/categories/INFRASTRUCTURE.md) | 模型接入、认证、运行环境与系统支撑 | 251 |
| [其他](data/views/categories/OTHER.md) | 其他尚未归入上述场景的插件 | 5 |

[浏览全部分类](data/views/categories/INDEX.md)

## 研究出处

- [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
- [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness)

## LICENSE

[CC0-1.0](LICENSE)

## 更新时间

2026-12-04
