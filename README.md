# DSH Plugin Insight [![已研究 1833](https://img.shields.io/static/v1?label=%E5%B7%B2%E7%A0%94%E7%A9%B6&message=1833&color=766494&style=flat&labelColor=555555&logoColor=white)](data/views/categories/INDEX.md)

按 DSH 使用场景查找插件与相关工具，了解用途、使用条件和核查结果。

[推荐尝试](data/views/columns/RECOMMENDED.md) · [最近发布](data/views/columns/LATEST.md) · [下载热门](data/views/columns/HOT.md) · [按场景查找](data/views/categories/INDEX.md)

<img src="assets/dsh-plugin-insight-banner.svg" alt="DSH Plugin Insight：从源码与证据中识别贡献、限制与创新方向" width="960">

## [推荐尝试](data/views/columns/RECOMMENDED.md)

> 展示最近 15 天有仓库推送或已核实 npm 发版的推荐，详情列出试用或安装条件。

- **[ModLens](data/plugins/liustack--modlens/INSIGHT.md)** ｜ 为 DSH 文本模型补充贴图和图像读取能力，将截图转换成可追问的结构化文字证据。

    **推荐理由**：经常在 DSH 文本会话里核对非敏感截图的用户，可以借 ModLens 保留图像引用并追问某个字段。相比重新找原图后手工回填，插件可从会话里按已知附件及关注点发起结构化读取。若说不清截图会被发给哪个服务、字段核对失败或停用后仍能调用旧路由，就停止试用并回到手工摘录。

    **试用条件**：[Q05](data/plugins/liustack--modlens/INSIGHT.md#research-q05) 先查批准的引擎、数据去向和预算，再以两张可区别的合成图分别测试初读、重复追问和关停。若关停前已经开始粘贴，确认收到的路径后再主动补贴遗漏图片。原图错配、关键字段误读、端点不明或禁用后旧路由仍留存时，回到人工摘录或已验收的原生视觉。

    [查看完整分析](data/plugins/liustack--modlens/INSIGHT.md)

- **[Mirage DSH Providers](data/plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md)** ｜ 为 DeepSeek Harness 提供 Mirage 工作区的文件、命令、受管进程及长输出存储接口。

    **推荐理由**：已有 Mirage 挂载、要让 DSH 同时查同一份文件并生成短结果的人员，可以先在独立配置里试合成数据。相比先把资料下载到原生命令目录，插件可让受支持的文件、Bash 和溢出输出接口使用同一虚拟路径。若文件位置、权限回执或完整输出无法相互核对，就保留测试记录并回到原生配置。

    **试用条件**：[Q06](data/plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md#research-q06) 用独立 profile 核对 cwd、权限拒绝和输出恢复，任何不明就先回到原生 provider。

    [查看完整分析](data/plugins/strukto-ai--mirage--typescript-packages-dsh/INSIGHT.md)

- **[dsh-deja](data/plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md)** ｜ 为 DSH 提供本机历史正文搜索、跨编码助手会话检索和可选自动回忆。

    **推荐理由**：有本机 DSH 历史且经常按错误文字找旧会话的开发者可以先在独立测试配置中使用侧栏正文搜索。相比凭标题打开会话，它会给出命中片段并让用户尝试跳到原始会话。索引包含来历不明的记录、目标会话打不开或权限查不清时，用户应停止试用并用原来的会话列表和日志回查。

    **试用条件**：[Q04](data/plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q04) 先试本机 DSH 手动搜索，限制为非敏感合成记录，并检查没有已有 CLI 自动接线持续注入。原始会话打不开、命中项目不明或权限不明确就退回原生标题搜索和手工日志。

    [查看完整分析](data/plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md)

## [最近发布](data/views/columns/LATEST.md)

> 查看最近发布的版本，了解用途和使用条件。

- [DSH SkyDive Panel](data/plugins/lzx6133-cloud-all--dsh-skydive-win/INSIGHT.md) · 在 Windows 浮窗使用独立会话、提出问题并回复授权请求。 · [![最新发布 2026-12-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skydive-win)
- [Harness Bus](data/plugins/leavewhite9088--harness-bus--integrations-dsh/INSIGHT.md) · 为 DSH 注册 Harness Bus 技能，提供分派本机编程助手的命令入口。 · [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@leavewhite9088/dsh-plugin-harness-bus)
- [边做边压 Live Compact](data/plugins/tranquillitatis-lab--dsh-live-compact/INSIGHT.md) · 为 DSH 长会话提供本地上下文提取、原文备份和模型摘要。 · [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-live-compact)

## [下载热门](data/views/columns/HOT.md)

> 从近期下载较多的插件中，寻找适合自己任务的工具。

- [DSH 移动端插件](data/plugins/wnluo--dsh-mobile-plugin/INSIGHT.md) · 为 DSH 手机应用提供移动 API、会话查看和中转客户端。 · [![npm 30d 11,830,514](https://img.shields.io/static/v1?label=npm+30d&message=11%2C830%2C514&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin)
- [billion-context](data/plugins/ranxianglei--billion-context/INSIGHT.md) · 为长会话提供分块上下文压缩、按需回读，并为 DSH 提供代理接线和状态界面。 · [![npm 30d 2,826,584](https://img.shields.io/static/v1?label=npm+30d&message=2%2C826%2C584&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
- [REA](data/plugins/morluto--rea/INSIGHT.md) · 通过终端或 MCP 调查原生二进制、JavaScript、Electron、.NET 与网站，输出分析证据及限制。 · [![npm 30d 1,944,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C944%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents)

## 按场景查找

| 分类 | 用途 | 数量 |
| --- | --- | ---: |
| [个人效率](data/views/categories/PERSONAL-PRODUCTIVITY.md) | 输入、会话、快捷操作与个人工作体验 | 538 |
| [办公与运营](data/views/categories/OFFICE-OPERATIONS.md) | 工作记录、日程、团队用量与日常运营 | 82 |
| [研究与知识](data/views/categories/RESEARCH-KNOWLEDGE.md) | 信息检索、网页读取、笔记与长期知识 | 213 |
| [软件交付](data/views/categories/SOFTWARE-DELIVERY.md) | 代码开发、任务编排、调试与交付流程 | 595 |
| [内容生产](data/views/categories/CONTENT-CREATION.md) | 写作、语音、图片与视频内容生产 | 129 |
| [客户服务](data/views/categories/CUSTOMER-SERVICE.md) | 客户沟通、服务响应与支持流程 | 1 |
| [基础设施](data/views/categories/INFRASTRUCTURE.md) | 模型接入、认证、运行环境与系统支撑 | 269 |
| [其他](data/views/categories/OTHER.md) | 其他尚未归入上述场景的插件 | 6 |

[浏览全部分类](data/views/categories/INDEX.md)

## 研究出处

- [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
- [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness)

## LICENSE

[CC0-1.0](LICENSE)

## 更新时间

2026-12-23
