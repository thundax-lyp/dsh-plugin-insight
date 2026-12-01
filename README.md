# DSH Plugin Insight [![已研究 1463](https://img.shields.io/static/v1?label=%E5%B7%B2%E7%A0%94%E7%A9%B6&message=1463&color=766494&style=flat&labelColor=555555&logoColor=white)](data/views/categories/INDEX.md)

按 DSH 使用场景查找插件与相关工具，了解用途、使用条件和核查结果。

[推荐尝试](data/views/columns/RECOMMENDED.md) · [最近发布](data/views/columns/LATEST.md) · [下载热门](data/views/columns/HOT.md) · [按场景查找](data/views/categories/INDEX.md)

<img src="assets/dsh-plugin-insight-banner.svg" alt="DSH Plugin Insight：从源码与证据中识别贡献、限制与创新方向" width="960">

## [推荐尝试](data/views/columns/RECOMMENDED.md)

> 展示最近 15 天有仓库推送或已核实 npm 发版的推荐，详情列出试用或安装条件。

- **[dsh-cost-meter](data/plugins/han-1413141--dsh-cost-meter/INSIGHT.md)** ｜ 在 DeepSeek Harness 查看会话与每日模型费用、历史用量和峰谷计价，并可查询订阅额度或供应商余额。

    **推荐理由**：需要把 DSH 任务费用归到具体会话的开发者，可以先固定一个模型与价表试少量调用。相较只查供应商汇总，这里能查看任务侧的用量、渠道和本地估价。若出现缺量、重启后数据不一致或结算不符，暂停用它做金额决策并回查供应商账单。

    **试用条件**：[Q05](data/plugins/han-1413141--dsh-cost-meter/INSIGHT.md#research-q05) 先固定价表和渠道，用少量任务核对本地与支付端。[Q03](data/plugins/han-1413141--dsh-cost-meter/INSIGHT.md#research-q03) 任何旧账修复先看预览并备份；额外授权与代理在需求已确认后另行核对。

    [查看完整分析](data/plugins/han-1413141--dsh-cost-meter/INSIGHT.md)

- **[dsh-context](data/plugins/bowenliang123--dsh-context/INSIGHT.md)** ｜ 用于 DeepSeek Harness 的上下文洞察插件，提供跨会话总览、会话组成和时间线、Agent 编队视图以及 /context 命令。

    **推荐理由**：经常排查长工具返回的 DSH 开发者可以用非敏感会话定位一次上下文突增。比逐条翻日志多了组成、近期请求和源事件之间的跳转路径。若图表与源事件无法对齐或权限边界不清，回到原始日志并停用插件。

    **试用条件**：[Q05](data/plugins/bowenliang123--dsh-context/INSIGHT.md#research-q05) 用个人非敏感日志试查一次已知上下文突增，先保持提示词留空。把图表定位与原日志对齐；出现错位、缺失或权限无法说明时回到原日志。

    [查看完整分析](data/plugins/bowenliang123--dsh-context/INSIGHT.md)

- **[DSH Skills Manager](data/plugins/michengai--dsh-skills-manager/INSIGHT.md)** ｜ 在 DeepSeek Harness 设置中查看并管理本机 Agent 技能、配置来源与作用范围，预览仓库技能的安装、更新和回退。

    **推荐理由**：要维护多个项目技能的 DSH 开发者可以在一个临时预设更新一份已审阅的技能。相比手工复制，插件会保留来源、差异预览与回退线索，同时可在目标 Agent 查候选。若来源与磁盘或 Agent 读取不一致，就停下批量变更，回到备份和手工管理。

    **试用条件**：[Q04](data/plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q04) 先更新临时预设的一份已审阅技能，核对内容和 Agent 可见状态。[Q03](data/plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q03) 出现冲突时保留备份，停止批量写入。

    [查看完整分析](data/plugins/michengai--dsh-skills-manager/INSIGHT.md)

## [最近发布](data/views/columns/LATEST.md)

> 查看最近发布的版本，了解用途和使用条件。

- [dsh-remote](data/plugins/flymysql--dsh-remote/INSIGHT.md) · 在 DeepSeek Harness 中管理 SSH 远程工作区、浏览编辑文件和查看 Git 差异，让 Agent 在绑定的远端目录执行开发任务。 · [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote)
- [dsh-novel-writer](data/plugins/siweina--dsh-novel-writer/INSIGHT.md) · 在 DeepSeek Harness 中整理小说设定与章节资料、追加草稿，并用风格量化和跨章检查辅助改稿。 · [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-writer)
- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩与按需回读，并在 DSH 中接入压缩代理、工具和状态界面。 · [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)

## [下载热门](data/views/columns/HOT.md)

> 从近期下载较多的插件中，寻找适合自己任务的工具。

- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩与按需回读，并在 DSH 中接入压缩代理、工具和状态界面。 · [![npm 30d 3,554,772](https://img.shields.io/static/v1?label=npm+30d&message=3%2C554%2C772&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [REA](data/plugins/morluto--rea/INSIGHT.md) · 通过终端或 MCP 调查原生二进制、JavaScript、Electron、.NET 与网站，输出分析证据及限制。 · [![npm 30d 1,944,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C944%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents)
- [DSH 插件市场](data/plugins/dsh-market--dsh-market/INSIGHT.md) · 在 DeepSeek Harness 中查找插件、比较兼容版本、安装和更新包，并管理配置备份和更新提醒。 · [![npm 30d 1,215,840](https://img.shields.io/static/v1?label=npm+30d&message=1%2C215%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)

## 按场景查找

| 分类 | 用途 | 数量 |
| --- | --- | ---: |
| [个人效率](data/views/categories/PERSONAL-PRODUCTIVITY.md) | 输入、会话、快捷操作与个人工作体验 | 429 |
| [办公与运营](data/views/categories/OFFICE-OPERATIONS.md) | 工作记录、日程、团队用量与日常运营 | 61 |
| [研究与知识](data/views/categories/RESEARCH-KNOWLEDGE.md) | 信息检索、网页读取、笔记与长期知识 | 180 |
| [软件交付](data/views/categories/SOFTWARE-DELIVERY.md) | 代码开发、任务编排、调试与交付流程 | 471 |
| [内容生产](data/views/categories/CONTENT-CREATION.md) | 写作、语音、图片与视频内容生产 | 87 |
| [客户服务](data/views/categories/CUSTOMER-SERVICE.md) | 客户沟通、服务响应与支持流程 | 1 |
| [基础设施](data/views/categories/INFRASTRUCTURE.md) | 模型接入、认证、运行环境与系统支撑 | 229 |
| [其他](data/views/categories/OTHER.md) | 其他尚未归入上述场景的插件 | 5 |

[浏览全部分类](data/views/categories/INDEX.md)

## 研究出处

- [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
- [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness)

## LICENSE

[CC0-1.0](LICENSE)

## 更新时间

2026-12-01
