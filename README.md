# DSH Plugin Insight [![已研究 1429](https://img.shields.io/static/v1?label=%E5%B7%B2%E7%A0%94%E7%A9%B6&message=1429&color=766494&style=flat&labelColor=555555&logoColor=white)](data/views/categories/INDEX.md)

按 DSH 使用场景查找插件与相关工具，了解用途、使用条件和核查结果。

[推荐尝试](data/views/columns/RECOMMENDED.md) · [最近发布](data/views/columns/LATEST.md) · [下载热门](data/views/columns/HOT.md) · [按场景查找](data/views/categories/INDEX.md)

<img src="assets/dsh-plugin-insight-banner.svg" alt="DSH Plugin Insight：从源码与证据中识别贡献、限制与创新方向" width="960">

## [推荐尝试](data/views/columns/RECOMMENDED.md)

> 展示最近 15 天有仓库推送或已核实 npm 发版的推荐，详情列出试用或安装条件。

- **[DSH Better Sidebar](data/plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md)** ｜ 在 DSH 原生右侧和底部工作台查看文件、差异与预览，并提供可扩展的侧栏服务。

    **推荐理由**：经常在 DSH 对话中查看多个工作树的开发者，可以在低权限可丢弃仓库试查一组同名文件。相对从原生对话复制路径到编辑器，双工作台可以沿会话打开目录和预览，并切换查看差异。发现文件实际路径不符、访问越界或导览无法恢复时，开发者应停用插件并回到编辑器。

    **试用条件**：个人可在专用低权限账号与可丢弃项目试查同名文件，先比较只读定位。权限、工作树或插件顺序无法核对时退出视图并回到编辑器。[Q04](data/plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q04)

    [查看完整分析](data/plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md)

- **[DSH Context](data/plugins/bowenliang123--dsh-context/INSIGHT.md)** ｜ 查看 DSH 会话的上下文组成、历史步骤、事件与跨会话用量概况。

    **推荐理由**：需要追查长工具返回或 Agent 注入的个人 DSH 开发者可以用非敏感已知会话试查上下文来源。它比只看压力环多提供历史步骤、事件和组成导航，但正确归因仍要回原日志确认。若步骤内容错位、历史覆盖无法解释或出现非预期会话访问，用户应停用该诊断路径并返回原生界面和原日志。

    **试用条件**：[Q05](data/plugins/bowenliang123--dsh-context/INSIGHT.md#research-q05) 用已知源事件的个人非敏感会话试查，保持主动提示为空；错位、缺历史或访问边界不能解释时停用并回原日志。

    [查看完整分析](data/plugins/bowenliang123--dsh-context/INSIGHT.md)

- **[DSH Archived Chats](data/plugins/ultroncn--dsh-archived-chats/INSIGHT.md)** ｜ 在 DSH 设置内搜索和整理会话，支持标签备注、项目批量归档、ZIP 转存、恢复及谱系查看。

    **推荐理由**：有大量本地 DSH 会话且愿意先做脱敏副本的用户，可以试用查找、标签、批量归档及导出后在副本恢复。相比逐条整理和手工拼接备份，它把范围预览、检索和失败待办放进同一工作台，但检索有边界且 ZIP 不保证包含实际附件。恢复内容不齐、范围确认变化或出现持久化警告时，应停止写操作并保留源库，退回宿主单条归档与独立文件备份。

    **试用条件**：先在脱敏副本上用已知对话验证查找、标签与导出/恢复；确认事件、关系及附件后再决定是否扩大。出现范围变化、warning或持久化错误时保留源库并停止写操作。不要把永久删除当普通归档，见 [Q06](data/plugins/ultroncn--dsh-archived-chats/INSIGHT.md#research-q06)。

    [查看完整分析](data/plugins/ultroncn--dsh-archived-chats/INSIGHT.md)

## [最近发布](data/views/columns/LATEST.md)

> 查看最近发布的版本，了解用途和使用条件。

- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩与按需回读，并在 DSH 中接入压缩代理、工具和状态界面。 · [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [dsh-remote](data/plugins/xgone--dsh-remote/INSIGHT.md) · 为 DSH Web 提供远程登录、多因素认证、账户角色、文件预览和浏览器内目录选择。 · [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xgone/dsh-remote)
- [DSH 插件市场](data/plugins/dsh-market--dsh-market/INSIGHT.md) · 在 DeepSeek Harness 中查找插件、比较兼容版本、安装和更新包，并管理配置备份和更新提醒。 · [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)

## [下载热门](data/views/columns/HOT.md)

> 从近期下载较多的插件中，寻找适合自己任务的工具。

- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩与按需回读，并在 DSH 中接入压缩代理、工具和状态界面。 · [![npm 30d 3,554,772](https://img.shields.io/static/v1?label=npm+30d&message=3%2C554%2C772&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [REA](data/plugins/morluto--rea/INSIGHT.md) · 通过终端或 MCP 调查原生二进制、JavaScript、Electron、.NET 与网站，输出分析证据及限制。 · [![npm 30d 1,944,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C944%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents)
- [DSH 插件市场](data/plugins/dsh-market--dsh-market/INSIGHT.md) · 在 DeepSeek Harness 中查找插件、比较兼容版本、安装和更新包，并管理配置备份和更新提醒。 · [![npm 30d 1,215,840](https://img.shields.io/static/v1?label=npm+30d&message=1%2C215%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)

## 按场景查找

| 分类 | 用途 | 数量 |
| --- | --- | ---: |
| [个人效率](data/views/categories/PERSONAL-PRODUCTIVITY.md) | 输入、会话、快捷操作与个人工作体验 | 429 |
| [办公与运营](data/views/categories/OFFICE-OPERATIONS.md) | 工作记录、日程、团队用量与日常运营 | 58 |
| [研究与知识](data/views/categories/RESEARCH-KNOWLEDGE.md) | 信息检索、网页读取、笔记与长期知识 | 176 |
| [软件交付](data/views/categories/SOFTWARE-DELIVERY.md) | 代码开发、任务编排、调试与交付流程 | 449 |
| [内容生产](data/views/categories/CONTENT-CREATION.md) | 写作、语音、图片与视频内容生产 | 83 |
| [客户服务](data/views/categories/CUSTOMER-SERVICE.md) | 客户沟通、服务响应与支持流程 | 1 |
| [基础设施](data/views/categories/INFRASTRUCTURE.md) | 模型接入、认证、运行环境与系统支撑 | 228 |
| [其他](data/views/categories/OTHER.md) | 其他尚未归入上述场景的插件 | 5 |

[浏览全部分类](data/views/categories/INDEX.md)

## 研究出处

- [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
- [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness)

## LICENSE

[CC0-1.0](LICENSE)

## 更新时间

2026-11-30
