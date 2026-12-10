# EasyEDA Agent

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[87bc690](https://github.com/zhoushoujianwork/easyeda-agent/tree/87bc690563209ef0f53366357198d89409ce2d79)

<!-- BEGIN META -->
[![GitHub ★ 1,467](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C467&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhoushoujianwork/easyeda-agent)
<!-- END META -->

> **功能**：为 DeepSeek Harness 接入嘉立创 EDA 专业版，提供 MCP 工具和配套 Skill，支持原理图、PCB 与工程检查。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，配置包把类型化动作、目标约束和领域操作手册接到同一 DSH profile。新版局部读取进一步给独立 CLI 调用方提供阶段索引和正文散列，便于选定本次任务所需的规则，[Q04](#research-q04)。

> **主要限制**：[Q03](#research-q03) 显示普通弃等动作仍可能晚到，整份文档恢复和 roundtrip 则保留有序队列至真实处理结束。当前写前检查点只覆盖合适的原理图且失败可继续写入，必须以目标身份和实际保存重开后的结果验收。

**本文目录**

- [1 插件分析](#detail-section-1)
  - [1.1 用途与适用场景](#detail-section-2)
  - [1.2 能力、流程与成本](#detail-section-3)
  - [1.3 工程亮点](#detail-section-4)
  - [1.4 主要限制](#detail-section-5)
  - [1.5 使用建议](#detail-section-6)
  - [1.6 核查说明与分析版本](#detail-section-7)
- [2 未来设计假设（未验证）](#detail-section-8)
- [3 辅助信息](#detail-section-9)
- [4 研究问题与完整回答](#detail-section-10)
  - [Q01 · 对已使用 DSH 的电子工程师，组合包能增加哪些重复作业能力？](#detail-section-11)
  - [Q02 · 一次 Agent 动作如何锁定目标并进入 EasyEDA，哪个失败会阻止动作？](#detail-section-12)
  - [Q03 · 文档保存重载、弃等和恢复分别能证明什么？](#detail-section-13)
  - [Q04 · 分阶段 Skill 读取改变了什么，能否当作人工验收材料？](#detail-section-14)
  - [Q05 · 哪类用户值得承担安装、排障和失败恢复成本？](#detail-section-15)
  - [Q06 · 能否在现有重载和审计机制上增加保守的写入恢复回执？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经在 DSH 中协作的电子工程师可把已有工程的局部检查或修订交给 Agent，再按项目、页和对象身份独立验收连接、几何与保存结果。

原生 EasyEDA 可以手工完成设计与复核。直接 CLI 和独立 MCP 也使用同一套底层 EDA 逻辑。DSH 入口把工具和操作手册放在同一 profile，适合反复进行局部修订的现有 DSH 用户。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 检查窗口健康 | 查看本地 daemon 与 EasyEDA 窗口连接 | 入口启动需 CLI 可解析 |
| 检索类型化动作 | 查动作、领域、参数和变更标记 | 动作目录依赖当前安装的 CLI |
| 领域调用 | 在明确窗口及页面触发标明的编辑或检查 | 常规变更需提供工程和页；成功响应需独立验收 |
| 原生项目转移 | 按窗口和 UUID 打开或导出 | 打开需保存与显式确认丢弃风险，导出要求预期工程活动 |
| 电路块查询 | 搜索或检视内置复用电路块 | 查询结果仍需要与实际元器件和板规核对 |
| 流程状态 | 检查与推进已保存的设计流程 | 由 CLI 状态和域规则约束，需要复核现场 |
| 领域 Skill | 在 DSH 提供与本域相符的操作指引 | Skill provider 读包内目录，阅读本身不构成执行证据 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH profile 与内置 MCP、Skill provider | DSH 接入必需 | 加载补丁并挂载工具与手册 | 检查 profile 配置和宿主模块解析 |
| Node 20.17 及以上、MCP SDK | MCP 必需 | 执行路径求值和 stdio server | 插件无法按该服务方式启动 |
| 可找到的 easyeda CLI、本地 daemon | CLI 目录与现场操作分别必需 | 提供动作列表、把操作发给连接器 | 动作目录失败即退出，daemon 不通则现场操作无法成立 |
| EasyEDA Pro、可用连接器、明确工程与页 | 现场操作必需 | 执行、核对对象身份和保存 | 到 health 与只读身份定位为止 |
| 项目副本与能复核原理图及板规的人 | 写入试用所需 | 控制回退成本并判断制造条件 | 保留只读或手工流程 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认加载 | 使用者在专用 profile 接入 bundle，确认 CLI 可从该进程解析 | 具备 MCP 工具目录与 Skill；目录报错先核对 CLI |
| 锁定目标 | 使用者打开副本，Agent 查 health 并只读定位页 | 窗口、工程和页身份可重复确认 |
| 小范围修改 | Agent 仅在已给定范围调用领域动作 | 回读对象和上下文，弃等或 partial 时保留未知并检查现场 |
| 验收与退出 | 工程师检查连接与 DRC，显式保存并重开副本 | 最终回读与合格条件一致；不一致可从原副本重新开始 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 模型、编辑器与独立环境资源成本未测 | CLI、profile、宿主连接器和备份配置 | 所需时间取决于用户已有环境 |
| 持续使用 | 模型调用和本地 EDA 计算取决任务 | 核对对象、连接、板规和持久化 | 无合格任务总量或可比较单次费用 |
| 失败恢复 | 副本、审计资料和潜在返工 | 等待现场、重新读取、与已知副本对账 | 在未知写期间不能假定可安全重放 |
| 退出 | 保存工程副本和已有证据 | 移除 DSH profile 入口并以手工流程完成任务 | 退出不能撤销已写入的工程变化 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 明确目标的自动化动作 | 源码建立动态工具目录、参数约束与独立进程调用 | 当前版本与实际 DSH、连接器组合的运行结果 |
| 保存和恢复诊断 | 源码记录重载、活动页恢复检查和部分失败阶段 | 悬挂或超时后的实际恢复时长与成功率 |
| 减少规则正文输入 | CLI 实现索引与选段，摘要可定位所读内容 | 是否减少端到端时间或导致遗漏 |
| 有效的工程交付 | 支持展开检查和读回的流程，作者有旧版定向用例 | 制造签核、可靠性与总成本收益 |

> **思考**：[Q03](#research-q03) 显示普通弃等动作仍可能晚到，整份文档恢复和 roundtrip 则保留有序队列至真实处理结束。当前写前检查点只覆盖合适的原理图且失败可继续写入，必须以目标身份和实际保存重开后的结果验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，配置包把类型化动作、目标约束和领域操作手册接到同一 DSH profile。新版局部读取进一步给独立 CLI 调用方提供阶段索引和正文散列，便于选定本次任务所需的规则，[Q04](#research-q04)。

[Q03](#research-q03) 的连接器将响应截止与任务停止分开，特别处理整文档晚到写入。可借鉴的是把弃等、顺序与可读性分别记录，移植时仍需按宿主 API 明确哪些 handler 可取消、哪些操作会阻塞。对于规则供给，[Q04](#research-q04) 的内容摘要可以定位实际返回的知识材料，验收还要读取应用现场的证据。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 显示普通弃等动作仍可能晚到，整份文档恢复和 roundtrip 则保留有序队列至真实处理结束。当前写前检查点只覆盖合适的原理图且失败可继续写入，必须以目标身份和实际保存重开后的结果验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 适合用副本先查工具目录、health 和目标页面，再选一个人工可核对的局部任务。保存重开后若无法确认身份、连接或几何，改用 EasyEDA 手工作业并从原副本继续。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持配置挂载、动作约束、按阶段读取及文档恢复设计的存在。当前宿主行为和收益仍待验证，跨调用回执是未来设计假设。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、index.js、cordis.patch.yml、mcp/src/server.mjs、mcp/src/core.mjs、extension/src/action-queue.ts、extension/src/transport.ts、internal/app/doc_reload_receipt.go、internal/app/cmd_doc_ready.go、internal/app/checkpoint_auto.go、internal/app/cmd_doc_source.go、internal/app/cmd_skill_read.go、docs/dsh-integration.md、docs/releases/evidence/v1.25.0/test-report.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码抽查覆盖配置、MCP 路由、动作弃等与恢复、安装说明和章节读取。此次未在 DSH 或 EasyEDA 运行，未复现作者所报用例，底层 PCB 算法与 EdaDesk Desktop 内部实现未完整审计。作者历史结果只在所述版本、环境及用例范围内有效。
- 下一步：在同一项目副本用固定 CLI、宿主和连接器，先通过只读流程，再核对一次局部修改的连接、原生 DRC、保存重载和新回读。比较代表性任务中新增回执、现有审计和人工对账的误判与返工成本。

**分析版本**

- **仓库**：[zhoushoujianwork/easyeda-agent](https://github.com/zhoushoujianwork/easyeda-agent)
- **版本号**：1.25.2（[固定提交 87bc690](https://github.com/zhoushoujianwork/easyeda-agent/tree/87bc690563209ef0f53366357198d89409ce2d79)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q06](#research-q06) 推导了一个待验证设计。将弃等动作、原目标和后续独立保存回读组织成可审阅回执，尝试减少未知写被误判为已取消或已恢复。先核对现有审计记录能否直接提供相同证据。

在同一项目副本用固定 CLI、宿主和连接器，先通过只读流程，再核对一次局部修改的连接、原生 DRC、保存重载和新回读。比较代表性任务中新增回执、现有审计和人工对账的误判与返工成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 230 | 29374 | — | — | 575036 |
| .md | example | 15 | 1902 | — | — | 32119 |
| .js | source | 5 | 292 | 241 | 49 | — |
| .ts | source | 45 | 25607 | 19883 | 4535 | — |
| .mjs | source | 5 | 591 | 507 | 47 | — |
| .ts | test | 65 | 16240 | 14528 | 595 | — |
| .mjs | test | 5 | 427 | 368 | 36 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/zhoushoujianwork/easyeda-agent/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=29&color=737b86&logo=github)](https://github.com/zhoushoujianwork/easyeda-agent/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 28](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=28&color=737b86&logo=github)](https://github.com/zhoushoujianwork/easyeda-agent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：验证 EasyEDA Agent 在 DSH 内做局部工程修改与回读的可控范围，确认依赖、弃等和恢复的证据边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对已使用 DSH 的电子工程师，组合包能增加哪些重复作业能力？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适用的是已经用 DSH、需要反复修改和复核 EasyEDA Pro 工程的人。以已有板卡修订为例，工程师可要求 Agent 在明确项目和页内检查器件、修改约定范围、回读身份与连接，再汇集原生检查和保存结果。合格交付至少包括确认过的修改对象、检查结果和重新打开后的工程，DRC 无报错仍需要与实际板规和制造条件核对。

手工操作同样能完成这些动作，直接调用 easyeda CLI 或在别的客户端配置 stdio MCP 也能复用同一个底层执行链。DSH 包的实质增量是同一 profile 内获得已命名的动作入口和专用 Skill 指引，减少两套配置与任务交接摩擦。根包的 apply 为空，因为补丁已分别注册内置 MCP client 和独立 Skill filesystem。README 描述的自动布线、建库和电路块并非由这层 DSH 挂载新创，复杂板的能力也要按底层约束判断。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:59-70](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/README.md#L59-L70)

作者列举适用任务及配套检查、回读和交付。

<details>
<summary>查看原文（12行）</summary>

```text
## 它能做什么

| 使用场景 | 能力 |
|---|---|
| **拿 PDF / 尺寸图建库** | 读取型号、引脚和封装证据，创建 Symbol、Footprint、Device 和可选 3D Model；校验来源、焊盘依据和 pin↔pad 映射。[实战：AS07 私有库与框外丝印](docs/examples/as07-m1101d-sma/README.md) |
| **从需求做到一块板** | 从自然语言需求完成选型、原理图、分区布局、PCB、板框、叠层、布线、铺铜、丝印、DRC 和制造检查 |
| **原理图器件标准化** | 用 LCSC C 号或准确型号替换非标准器件，保留位号、位置和 PCB 同步身份；报告引脚差异并指导重新接线 |
| **原理图整理与修复** | 读取完整连接图，检查悬空、短路、跨页网名、NC、位号和模块归属，重新排版并回读验证 |
| **PCB 布局与布线** | 模块感知自动布局、板框贴合、规则感知短线布线、过孔、铺铜、4 层电源平面、天线 keepout |
| **丝印调整** | 自动避开焊盘、器件体、禁区、板框和其他标签；添加板注、接口名、LED 极性及 SVG Logo |
| **复用成熟电路** | 从内置电路块库复用 CH340、ESP32 自动下载、按键、USB Hub、降压等拓扑，放件、连线并对账 |
| **检查与交付** | 原理图连接与几何检查、PCB DRC/DFM、BOM、网表、制造文件、截图、审计日志和显式保存 |
```

</details>

**依据 2 · 源码核查**：[package.json:37-47](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/package.json#L37-L47)

声明 DSH patch 和 MCP SDK。

<details>
<summary>查看原文（11行）</summary>

```text
  "engines": {
    "node": ">=20.17.0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "1.30.0"
  }
```

</details>

**依据 3 · 源码核查**：[index.js:3-7](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/index.js#L3-L7)

入口是供安装解析的空 apply。

```text
// DSH installers resolve the package entry even for a configuration-only bundle.
// MCP and Skill registration belongs to cordis.patch.yml; loading this entry
// must not start another server or register duplicate providers.
exports.name = 'easyeda-agent-dsh';
exports.apply = function apply() {};
```

**依据 4 · 源码核查**：[cordis.patch.yml:20-38](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/cordis.patch.yml#L20-L38)

同一补丁绑定两条独立挂载。

<details>
<summary>查看原文（19行）</summary>

```text
- insert:
    - id: easyeda-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: easyeda
        transport: stdio
        command: node
        args:
          - !!js "process.getBuiltinModule('node:url').fileURLToPath(new URL('node_modules/easyeda-agent-dsh/mcp/src/server.mjs', baseUrl))"
        env:
          EASYEDA_BIN: !!js "process.env.EASYEDA_BIN || 'easyeda'"

    - id: easyeda-skill-fs
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: easyeda
        includeDefaultRoots: false
        customSkillDirs:
          - !!js "process.getBuiltinModule('node:url').fileURLToPath(new URL('node_modules/easyeda-agent-dsh/.agents/skills/easyeda-agent', baseUrl))"
```

</details>

**依据 5 · 作者声明**：[README.md:269-274](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/README.md#L269-L274)

披露外部布线、无程序化 undo、阻抗和建库证据限制。

```text
## 能力边界

- 稠密板的完整迷宫自动布线需要外部 Freerouting；内置路由器适合短线和清晰局部连接。
- EasyEDA 扩展 API 不提供编程式 undo，项目通过源数据、写前守卫、回读和失败回滚降低风险。
- 受控阻抗所需的介质厚度、Er 和铜厚无法从当前 `eda.*` API 完整读取，不能自动声称阻抗合格。
- PDF 自动建库仍以具体型号和原厂证据为准；扫描模糊、封装后缀不明或缺少焊盘依据时会暂停询问。
```

#### 缺口

- 缺少 DSH 与直接 CLI 或手工操作的同任务对照。
  **影响**：尚无法量化任务耗时和返工率。
  **进一步探讨**：用一个已复制工程对照同样的修改和验收标准。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 一次 Agent 动作如何锁定目标并进入 EasyEDA，哪个失败会阻止动作？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

启动时 MCP server 先向 easyeda CLI 取动作目录。调用失败或返回值不是列表时进程输出错误并退出，注册工具依赖这一环。工具调用检查 action 与领域是否一致，普通变更须提供 project 和 doc，创建项目例外需要明确的 window，项目导入导出另用明确窗口和 UUID。通过参数构造后以 execFile 启动 CLI，参数不经 shell 拼接。工具返回的 CLI 状态也未覆盖连接器是否在预期页上完成保存。

连接器运行在 EasyEDA Pro 内，由本地 daemon 对接。工具目录和 health 是不同探针，前者可帮助确认 CLI 识别，后者才返回 daemon 和已连接窗口。DSH profile 中设置 EASYEDA_BIN 只解决定位 CLI，不能替代 EasyEDA 进程、连接器版本、目标页和权限检查。离线 Skill reader 是独立 CLI 命令，DSH 的 filesystem provider 直接读包内目录；列出的 MCP 工具及通用领域调用提供动作目录内的 EDA 动作，不能由此推断 Skill reader 已新增专用 MCP 路由。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/src/server.mjs:20-38](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/mcp/src/server.mjs#L20-L38)

启动依赖 CLI 目录和列表形态。

<details>
<summary>查看原文（19行）</summary>

```text
const catalogExecution = await runEasyeda(['actions'], 30_000);
if (!catalogExecution.ok || !Array.isArray(catalogExecution.result)) {
  process.stderr.write(`easyeda-agent-mcp: cannot load action catalog: ${JSON.stringify(catalogExecution)}\n`);
  process.exit(1);
}
const actions = catalogExecution.result.filter((action) => DOMAIN_NAMES.includes(action.domain));
const byName = new Map(actions.map((action) => [action.name, action]));

const server = new Server(
  { name: 'easyeda-agent-mcp', version: '0.18.3' },
  {
    capabilities: { tools: {} },
    instructions: [
      'Control EasyEDA Pro through easyeda-agent.',
      'For project.create, provide an explicit window and payload.friendlyName, without project/doc routing. For other mutations, provide project and doc.',
      'Inspect before editing and run schematic/PCB checks plus native DRC after editing.',
      'Do not bypass workflow gates or use force-unsafe in real projects.',
    ].join(' '),
  },
```

</details>

**依据 2 · 源码核查**：[mcp/src/server.mjs:173-210](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/mcp/src/server.mjs#L173-L210)

区分 health、目录、workflow 与领域路由。

<details>
<summary>查看原文（38行）</summary>

```text
server.setRequestHandler(ListToolsRequestSchema, async () => ({ tools }));

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: input = {} } = request.params;
  try {
    if (name === 'easyeda_project_transfer') {
      return toMcpResult(await runEasyeda(buildProjectTransferArgs(input), 90_000));
    }
    if (name === 'easyeda_health') {
      return toMcpResult(await runEasyeda(['daemon', 'health'], 30_000));
    }
    if (name === 'easyeda_actions') {
      const filtered = filterActions(actions, input);
      return toMcpResult({ ok: true, result: { count: filtered.length, actions: filtered } });
    }
    if (name === 'easyeda_blocks') {
      return toMcpResult(await runEasyeda(buildBlocksArgs(input), 30_000));
    }
    if (name === 'easyeda_workflow') {
      return toMcpResult(await runEasyeda(buildWorkflowArgs(input)));
    }
    if (name.startsWith('easyeda_')) {
      const domain = name.slice('easyeda_'.length);
      if (!DOMAIN_NAMES.includes(domain)) throw new Error(`unknown EasyEDA domain tool: ${name}`);
      const action = byName.get(input.action);
      if (!action || action.domain !== domain) {
        throw new Error(`action ${input.action || '(missing)'} does not belong to domain ${domain}`);
      }
      return toMcpResult(await runEasyeda(buildActionCallArgs(action, input)));
    }
    throw new Error(`unknown tool: ${name}`);
  }
  catch (error) {
    return toMcpResult({ ok: false, error: { message: error.message } });
  }
});

await server.connect(new StdioServerTransport());
```

</details>

**依据 3 · 源码核查**：[mcp/src/core.mjs:70-107](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/mcp/src/core.mjs#L70-L107)

显示三类目标参数要求和 CLI argv 组装。

<details>
<summary>查看原文（38行）</summary>

```text
// Project creation targets a connector window, not a document that does not exist yet.
// Project transfer uses explicit window/UUID guards; other mutations retain document pinning.
export function buildActionCallArgs(action, input = {}) {
  if (action.name === 'project.create') {
    if (typeof input.window !== 'string' || !input.window.trim()) {
      throw new Error('project.create requires an explicit window from easyeda_health');
    }
    if (input.project || input.doc) {
      throw new Error('project.create does not accept project or doc routing; use payload.friendlyName for the new project');
    }
  }
  else if (action.name === 'project.open' || action.name === 'project.export') {
    if (typeof input.window !== 'string' || !input.window.trim() || input.project || input.doc) {
      throw new Error('Project transfer requires an explicit window and payload.projectUuid; omit project/doc routing');
    }
    if (typeof input.payload?.projectUuid !== 'string' || !input.payload.projectUuid.trim()) {
      throw new Error('payload.projectUuid is required');
    }
    if (action.name === 'project.open' && input.payload.allowDiscardUnsaved !== true) {
      throw new Error('Save documents first; payload.allowDiscardUnsaved must be true');
    }
  }
  else if (action.mutates && (!input.project || !input.doc)) {
    throw new Error(`mutating action ${action.name} requires both project and doc`);
  }
  return buildCallArgs(action.name, input);
}

export function buildCallArgs(action, input = {}) {
  const args = [];
  if (input.project) args.push('--project', input.project);
  if (input.doc) args.push('--doc', input.doc);
  args.push('call', action);
  if (input.payload && Object.keys(input.payload).length > 0) {
    args.push('--payload', JSON.stringify(input.payload));
  }
  if (input.window) args.push('--window', input.window);
  return args;
```

</details>

**依据 4 · 源码核查**：[mcp/src/core.mjs:16-41](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/mcp/src/core.mjs#L16-L41)

调用独立进程，保留错误及输出边界。

<details>
<summary>查看原文（26行）</summary>

```text
export function easyedaBinary() {
  return process.env.EASYEDA_BIN || 'easyeda';
}

export async function runEasyeda(args, timeoutMs = 300_000) {
  try {
    const { stdout, stderr } = await execFileAsync(easyedaBinary(), args, {
      encoding: 'utf8',
      maxBuffer: 32 * 1024 * 1024,
      timeout: timeoutMs,
    });
    return {
      ok: true,
      result: parseOutput(stdout),
      stderr: stderr.trim() || undefined,
    };
  }
  catch (error) {
    return {
      ok: false,
      error: {
        message: error.message,
        code: error.code ?? null,
        stdout: parseOutput(error.stdout || ''),
        stderr: String(error.stderr || '').trim() || undefined,
      },
```

</details>

**依据 5 · 作者声明**：[README.md:254-267](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/README.md#L254-L267)

作者描述 daemon 到宿主连接器的总体结构。

<details>
<summary>查看原文（14行）</summary>

````text
```text
AI Agent / Skill
       │
       ▼
easyeda CLI + local daemon
       │ typed actions / audit / artifacts
       ▼
EDA Agent Connector (.eext)
       │ official eda.* API
       ▼
EasyEDA Pro project
```

架构与协议细节见 [架构说明](docs/architecture.md) 和 [协议说明](docs/protocol.md)。
````

</details>

#### 缺口

- 固定包与目标 DSH profile、CLI、连接器组合未运行。
  **影响**：不能承诺所有组合能完成领域调用。
  **进一步探讨**：在复制工程先依次验证工具列表、health 和明确页的只读查询。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 文档保存重载、弃等和恢复分别能证明什么？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

当前连接器的 Promise race 超预算可回 abandoned，计数变化使受影响窗口的顺序证据失效，普通动作可能继续运行。整份源码 roundtrip 和 restore 均被实际 transport 接到保留 FIFO 的路径，诊断先返回、队尾等 handler 结束，降低后续有序动作与晚到 setter 交叠的可能。代价是卡住的 handler 可以继续阻塞有序操作，已返回的 timeout 仍不能作为已取消证明。

CLI 的 doc reload 将各步和观察写入回执，保存或关闭之后失败会报告 partial；返回原活动页需验证其文档、工程与标签身份。readiness 的连续器件样本只能证明目标文档可稳定读取。原理图写前检查点失败仅告警并继续，PCB 不覆盖；源码 restore 回执初始 persistenceVerified 为 false，失败处理引导检查现场页。即使可读、恢复或保存回执存在，也应在副本中另以重载后的目标身份与内容核对持久结果，PCB 更需保留项目或板卡副本。

#### 证据与依据

**依据 1 · 源码核查**：[extension/src/action-queue.ts:223-245](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/extension/src/action-queue.ts#L223-L245)

弃等可能有晚到工作；特别分支保留队尾。

<details>
<summary>查看原文（23行）</summary>

```text
		const outcome = await Promise.race([running, abandonSignal]);
		handle?.cancel();
		setActiveDeadline(undefined);

		if (outcome.kind === 'abandoned') {
			// 我们不再等它,但它**还在跑**:效果可能稍后才落地。这就是
			// seqAbandoned 的全部意义 —— 它一变,那段时间的顺序证据就作废。
			// 绝不给它补 seq:一个被放弃的动作没有可定位的完成时刻。
			this.abandoned += 1;
			this.abandonedIds.push(task.id);
			while (this.abandonedIds.length > ABANDONED_ID_RING) {
				this.abandonedIds.shift();
			}
			resolve({ status: 'abandoned', waitedMs: Date.now() - startedAt, stamp: this.stamp(false) });
			if (task.holdAfterAbandon) {
				// The diagnostic response has settled, but the FIFO tail has not.
				// No later ordered read/write can race an uncancellable late setter.
				await running;
			} else {
				running.then(() => undefined, () => undefined); // 防未处理拒绝
			}
			return;
		}
```

</details>

**依据 2 · 源码核查**：[extension/src/action-queue.ts:302-309](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/extension/src/action-queue.ts#L302-L309)

以具体动作名区分整文档写入。

```text
export function isBypassAction(action: string): boolean {
	return BYPASS_ACTIONS.has(action);
}

/** Whole-document writes retain FIFO even after their response budget expires. */
export function mustHoldAfterAbandon(action: string): boolean {
	return action === 'document.source.roundtrip' || action === 'document.source.restore';
}
```

**依据 3 · 源码核查**：[extension/src/transport.ts:1106-1113](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/extension/src/transport.ts#L1106-L1113)

超时持有标记来源于请求 action，实际接入队列。

```text
	const outcome = await actionQueue.submit({
		id: request.id,
		timeoutMs: request.timeoutMs,
		bypass: isBypassAction(request.action),
		holdAfterAbandon: mustHoldAfterAbandon(request.action),
		run: () => runAction(request.action, request.payload),
	});

```

**依据 4 · 源码核查**：[internal/app/doc_reload_receipt.go:83-125](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/doc_reload_receipt.go#L83-L125)

形成 partial、failedStage、原页恢复身份检查。

<details>
<summary>查看原文（43行）</summary>

```text
func reloadDocumentWithReceipt(cfg *appConfig, win, target, restore string) (r *documentReloadReceipt, err error) {
	r = &documentReloadReceipt{SchemaVersion: 1, Status: "failed", WindowID: win, Target: target,
		StartedAt: reloadNow(), TimeSource: "cli-host-observation", Steps: []documentReloadStep{}}
	defer func() {
		r.CompletedAt = reloadNow()
		if err != nil {
			r.Error = err.Error()
			if r.Saved || r.Closed {
				r.Status = "partial"
			}
			if len(r.Steps) > 0 {
				s := &r.Steps[len(r.Steps)-1]
				r.FailedStage = s.Stage
				s.OK = false
				s.Error = err.Error()
			}
		} else {
			r.Status = "passed"
		}
	}()
	// Never allow an inherited --doc selector to introduce unrecorded navigation.
	local := *cfg
	local.doc = ""
	r.DocumentType, err = reloadDocumentObserved(&local, win, target, r)
	if err != nil {
		return r, err
	}
	if restore == "" || restore == target {
		r.ActiveRestored = target
		return r, nil
	}
	if _, err = r.request(&local, "restore", "document.open", win, map[string]any{"uuid": restore}, defaultActionTimeout); err != nil {
		return r, err
	}
	var cur *actionResult
	cur, err = r.request(&local, "restore-verify", "document.current", win, nil, defaultActionTimeout)
	if err != nil {
		return r, err
	}
	if cur.Context == nil || cur.Context.DocumentUUID != restore || cur.Context.ProjectUUID != r.TargetContext.ProjectUUID || cur.Context.TabID == "" {
		return r, fmt.Errorf("reload succeeded but restoring previous active document was not verified")
	}
	r.ActiveRestored, r.FinalContext = restore, cur.Context
```

</details>

**依据 5 · 源码核查**：[internal/app/cmd_doc_ready.go:208-230](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_doc_ready.go#L208-L230)

连续一致器件样本才形成 ready 观测。

<details>
<summary>查看原文（23行）</summary>

```text
		if err != nil {
			return nil, err
		}
		if !readyContextEqual(identity, after) {
			return nil, fmt.Errorf("document readiness context changed while reading components")
		}
		samples++
		if hash == previousHash {
			stable++
		} else {
			previousHash, stable = hash, 1
		}
		required := 2
		if count == 0 {
			required = 3
		}
		if stable >= required {
			return &documentReadyObservation{Ready: true, Scope: "component-inventory-readiness", Active: after,
				ComponentCount: count, ComponentSHA256: hash, Samples: samples, StableSamples: stable,
				RequestIDs: requestIDs, ObservedAt: time.Now().UTC().Format(time.RFC3339Nano)}, nil
		}
		remaining := time.Until(deadline)
		if remaining <= 0 {
```

</details>

**依据 6 · 源码核查**：[internal/app/checkpoint_auto.go:57-70](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/checkpoint_auto.go#L57-L70)

失败告警后继续，PCB 没有原理图检查点。

<details>
<summary>查看原文（14行）</summary>

```text
	entry, err := captureCheckpoint(cfg, action, window)
	if err != nil {
		fmt.Fprintf(os.Stderr, "⚠ no checkpoint before %s: %v (the write continues; this step cannot be rolled back)\n", action, err)
		return
	}
	if entry != nil {
		fmt.Fprintf(os.Stderr, "checkpoint %s (%s, %d bytes stored)\n", entry.ID, entry.Kind, entry.Stored)
	}
}

// captureCheckpoint returns nil without error when there is nothing to record:
// the active document is not a schematic page, or this process already
// recorded it.
func captureCheckpoint(cfg *appConfig, action, window string) (*checkpointEntry, error) {
```

</details>

**依据 7 · 源码核查**：[internal/app/cmd_doc_source.go:537-575](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_doc_source.go#L537-L575)

restore 调用与回执明确保留持久化边界。

<details>
<summary>查看原文（39行）</summary>

```text
			hashes := map[string]any{"snapshotSha256": snapshot.SourceSHA256, "expectedSha256": expected.SourceSHA256, "persistenceVerified": false}
			// One dispatch, no retries at any layer: a late setter must not run twice.
			res, callErr := requestActionOnce(cfg, "document.source.restore", *window, payload, 60*time.Second)
			if callErr != nil {
				hashes["error"], hashes["response"] = callErr.Error(), res
				_ = writeSourceEvidence(f, hashes)
				return callErr
			}
			report := res.Result
			failures := sourceRestoreErrors(report, snapshot, expected, dryRun)
			if report == nil {
				report = map[string]any{}
			}
			for key, value := range hashes {
				report[key] = value
			}
			if len(failures) > 0 {
				report["validationErrors"], report["verified"], report["incomplete"] = failures, false, true
			}
			if err = writeSourceEvidence(f, report); err != nil {
				return err
			}
			absolute, err := filepath.Abs(out)
			if err != nil {
				return err
			}
			summary := map[string]any{"path": absolute, "persistenceVerified": false, "snapshotSha256": snapshot.SourceSHA256, "expectedSha256": expected.SourceSHA256}
			for _, key := range []string{"target", "dryRun", "alreadyAtSnapshot", "writeAttempted", "written", "verified", "partial", "incomplete", "beforeSourceSha256", "afterSourceSha256", "validationErrors"} {
				if value, exists := report[key]; exists {
					summary[key] = value
				}
			}
			if err = encodeResultEnvelope(res, summary, stdout); err != nil {
				return err
			}
			if report["verified"] != true || report["partial"] == true || report["incomplete"] == true {
				return fmt.Errorf("document source restore was not verified; the pre-restore page is beforeSource in %s — inspect the page before any further write", absolute)
			}
			return nil
```

</details>

#### 缺口

- 未运行挂起、晚到及 restore 的真实宿主故障注入。
  **影响**：无法确定在不同宿主版本何时应重新建连或切换副本。
  **进一步探讨**：在单独副本诱发超时，记录原请求、目标页、重新连接及重载内容。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 分阶段 Skill 读取改变了什么，能否当作人工验收材料？

**研究主题**：贡献与相对优势、工程质量与复用、缺陷与关键质疑

#### 完整回答

新增的可用增量是给 CLI 调用方提供按阶段索引和局部返回。命令先从已安装或显式目录读取完整阶段，按预定义章节路由和正文散列形成阶段摘要。索引保留入口及章节标题和长度，调用者可按路径和标题或编号追加读取，跨章节引用只从同一 Skill 根读取。路径不符、标题找不到、目标逃出根目录、内容超限或非 UTF-8 都会报错。局部返回仍预读阶段正文，收益主要是传给 Agent 的文本量，不能据此宣称本地 I/O 或推理时间下降。

稳定摘要可在运行记录中标注明确读过的规则版本，无法证明用户照章完成操作。阶段索引与 DSH 的包内 Skill provider 是两条接口，环境中如果只有 DSH 工具，本次源码未发现专用 Skill 阅读的 MCP 工具。用文本发送量衡量该功能时，应同时检查引用遗漏，特别是布线、制造检查和交付章节之间的交叉约束。

#### 证据与依据

**依据 1 · 源码核查**：[internal/app/cmd_skill_read.go:18-35](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_skill_read.go#L18-L35)

阶段路由和输出中的章节路径及散列。

<details>
<summary>查看原文（18行）</summary>

```text
// These are chapter routes, not a second copy of the engineering rules.
var skillStageChapters = map[string][]string{
	"requirements": {"references/design-flow.md", "references/design-decisions.md", "references/part-selection.md"},
	"schematic":    {"references/schematic-data.md", "references/auto-layout-sop.md", "references/schematic-placement.md", "references/schematic-wiring.md"},
	"pcb-init":     {"references/pcb-config.md", "references/pcb-layout.md", "references/pcb-design-rules.md"},
	"pcb-layout":   {"references/pcb-layout.md", "references/pcb-design-rules.md"},
	"pcb-routing":  {"references/pcb-routing.md", "references/pcb-design-rules.md"},
	"check":        {"references/pcb.md", "references/pcb-design-rules.md", "references/design-drawings.md"},
	"enclosure":    {"references/pcb.md", "references/pcb-layout.md"},
	"delivery":     {"references/design-drawings.md", "references/pcb-design-rules.md"},
}

type skillChapterRead struct {
	Path    string `json:"path"`
	Section string `json:"section,omitempty"`
	SHA256  string `json:"sha256"`
	Content string `json:"content"`
}
```

</details>

**依据 2 · 源码核查**：[internal/app/cmd_skill_read.go:71-108](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_skill_read.go#L71-L108)

先读完整阶段，再生成索引或选段。

<details>
<summary>查看原文（38行）</summary>

```text
func newSkillReadCmd(stdout io.Writer) *cobra.Command {
	var stage, root string
	var index bool
	var sections []string
	c := &cobra.Command{Use: "read", Short: "Read actual stage Skill chapters offline with source hashes (no EDA calls)",
		Long: "Without --index or --section the entry and every chapter of the stage are returned in full.\n" +
			"--index returns the entry in full plus a heading index (n, level, heading, chars) of each stage chapter; then\n" +
			"--section <path>#<n|heading> (repeatable) or --section <path> returns only those sections or chapters.",
		Args: cobra.NoArgs,
		RunE: func(cmd *cobra.Command, args []string) error {
			if _, ok := skillStageChapters[stage]; !ok {
				return fmt.Errorf("unknown Skill stage %q; use requirements|schematic|pcb-init|pcb-layout|pcb-routing|check|enclosure|delivery", stage)
			}
			if index && len(sections) > 0 {
				return fmt.Errorf("use either --index or --section")
			}
			if root == "" {
				entry, err := (skillAsset{name: "SKILL.md", rels: []string{"easyeda-agent/SKILL.md"}, flagHint: "--skill-root"}).resolve("")
				if err != nil {
					return err
				}
				root = filepath.Dir(entry)
			}
			result, err := readSkillStage(root, stage)
			if err == nil && index {
				result = skillStageIndex(result)
			} else if err == nil && len(sections) > 0 {
				result, err = skillStageSections(root, result, sections)
			}
			if err != nil {
				return err
			}
			return writeJSON(stdout, result)
		}}
	c.Flags().StringVar(&stage, "stage", "", "required design stage; PCB uses pcb-init, pcb-layout and pcb-routing separately")
	c.Flags().StringVar(&root, "skill-root", "", "explicit local Skill directory; otherwise use the installed Skill resolver")
	c.Flags().BoolVar(&index, "index", false, "return the entry in full and a heading index of the stage chapters instead of their text")
	c.Flags().StringArrayVar(&sections, "section", nil, "references/<name>.md or references/<name>.md#<n|heading> from the index; repeatable")
```

</details>

**依据 3 · 源码核查**：[internal/app/cmd_skill_read.go:205-218](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_skill_read.go#L205-L218)

索引只保留入口全文，其他章返回标题与长度。

<details>
<summary>查看原文（14行）</summary>

```text
	out := *full
	out.Mode, out.StageSHA256, out.Usage = "index", full.SHA256, skillIndexUsage
	out.Chapters = full.Chapters[:1]
	out.Index = nil
	manifest := sha256.New()
	fmt.Fprintf(manifest, "index\x00%s\x00", full.SHA256)
	for _, chapter := range full.Chapters[1:] {
		entry := skillChapterIndex{Path: chapter.Path, SHA256: chapter.SHA256, Chars: utf8.RuneCountInString(chapter.Content)}
		for _, section := range splitSkillSections(chapter.Content) {
			entry.Sections = append(entry.Sections, section.index)
		}
		out.Index = append(out.Index, entry)
	}
	out.SHA256 = hex.EncodeToString(manifest.Sum(nil))
```

</details>

**依据 4 · 源码核查**：[internal/app/cmd_skill_read.go:237-276](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_skill_read.go#L237-L276)

匹配、去重和段落摘要形成局部输出。

<details>
<summary>查看原文（40行）</summary>

```text
	for _, selector := range selectors {
		path, want, _ := strings.Cut(strings.TrimSpace(selector), "#")
		if !skillSectionPath.MatchString(path) {
			return nil, fmt.Errorf("--section %q: use references/<name>.md or references/<name>.md#<n|heading> from --index", selector)
		}
		content, ok := loaded[path]
		if !ok {
			chapter, err := readSkillChapter(root, path)
			if err != nil {
				return nil, err
			}
			content, loaded[path] = chapter.Content, chapter.Content
		}
		var picked []skillChapterRead
		if want == "" {
			picked = []skillChapterRead{{Path: path, Content: content}}
		} else {
			for _, section := range splitSkillSections(content) {
				if want == fmt.Sprint(section.index.N) || strings.EqualFold(want, section.index.Heading) {
					picked = append(picked, skillChapterRead{Path: path, Section: fmt.Sprintf("%d %s", section.index.N, section.index.Heading), Content: section.content})
					break
				}
			}
			if len(picked) == 0 {
				return nil, fmt.Errorf("--section %q: no such section; run skill read --stage %s --index", selector, full.Stage)
			}
		}
		for _, item := range picked {
			key := item.Path + "#" + item.Section
			if seen[key] {
				continue
			}
			seen[key] = true
			hash := sha256.Sum256([]byte(item.Content))
			item.SHA256 = hex.EncodeToString(hash[:])
			fmt.Fprintf(manifest, "%s\x00%s\x00%s\x00", item.Path, item.Section, item.SHA256)
			out.Chapters = append(out.Chapters, item)
		}
	}
	out.SHA256 = hex.EncodeToString(manifest.Sum(nil))
```

</details>

**依据 5 · 源码核查**：[internal/app/cmd_skill_read.go:280-303](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_skill_read.go#L280-L303)

解析真实路径并限制正文格式和大小。

<details>
<summary>查看原文（24行）</summary>

```text
// readSkillChapter reads one chapter below an already resolved root, refusing escapes and bad text.
func readSkillChapter(root, path string) (skillChapterRead, error) {
	real, err := filepath.EvalSymlinks(filepath.Join(root, filepath.FromSlash(path)))
	if err != nil {
		return skillChapterRead{}, fmt.Errorf("required Skill chapter %s: %w", path, err)
	}
	rel, err := filepath.Rel(root, real)
	if err != nil || rel == ".." || strings.HasPrefix(rel, ".."+string(filepath.Separator)) || filepath.IsAbs(rel) {
		return skillChapterRead{}, fmt.Errorf("Skill chapter %s escapes the selected root", path)
	}
	f, err := os.Open(real)
	if err != nil {
		return skillChapterRead{}, err
	}
	data, err := io.ReadAll(io.LimitReader(f, 1024*1024+1))
	f.Close()
	if err != nil {
		return skillChapterRead{}, err
	}
	if len(data) > 1024*1024 || len(strings.TrimSpace(string(data))) == 0 || !utf8.Valid(data) {
		return skillChapterRead{}, fmt.Errorf("Skill chapter %s is empty, oversized or invalid UTF-8", path)
	}
	hash := sha256.Sum256(data)
	return skillChapterRead{Path: path, SHA256: hex.EncodeToString(hash[:]), Content: string(data)}, nil
```

</details>

**依据 6 · 源码核查**：[cordis.patch.yml:32-38](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/cordis.patch.yml#L32-L38)

DSH 直接发现包内 Skill，与 CLI 按需读取独立。

```text
    - id: easyeda-skill-fs
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: easyeda
        includeDefaultRoots: false
        customSkillDirs:
          - !!js "process.getBuiltinModule('node:url').fileURLToPath(new URL('node_modules/easyeda-agent-dsh/.agents/skills/easyeda-agent', baseUrl))"
```

#### 缺口

- 缺少全文与局部读取对工具调用和规则漏读的实际比较。
  **影响**：无法确认减少文本是否仍保持任务质量。
  **进一步探讨**：对同一复制工程以固定任务比较输入文本量、依赖章节是否遗漏和验收结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪类用户值得承担安装、排障和失败恢复成本？

**研究主题**：效果与总成本、采用判断

#### 完整回答

已安装 EasyEDA Pro 且可在副本工作、懂得复核连接和板规的工程师有可控试用路径。先只读定位具体页，再挑一个可手工核对的局部任务，保存、重开并按原验收规则独立回读。若 CLI 目录、宿主连接或目标身份有一环核不清，应停止写入，转回 EasyEDA 手工路径。可先卸下 DSH 入口而仍使用 EasyEDA 和 CLI。已发生的工程变化要从副本、适用版本的检查点或人工方式恢复，移除插件不撤销写入。

首次成本在版本匹配、独立 CLI 与连接器、配置以及建立副本，持续成本包括人工复核、修正板规和重测升级；失败恢复主要是查 handler 结果、找回正确文档和对账。作者文档记有较早 Git ref 的 DSH 只读装载，另外 v1.25.0 定向记录报告封装回退、原理图建页/重载等样例，候选提交与本轮不同，原始日志不在仓库，且作者明确 E2E 未运行。读者可把它们用作复测方向，关键采用依据仍是本版固定源码和个人副本验证。生产签核或复杂全板自动设计目前缺少与采用要求相称的直接结果。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:184-189](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/README.md#L184-L189)

作者拆分 CLI、宿主扩展和 Skill 等安装责任。

```text
本节面向 CLI / Skill / MCP 用户；桌面工作台用户可先按 [Desktop 官网](https://eda.daboluo.cc/#desktop) 的说明安装。

easyeda-agent 由三部分组成：`easyeda` CLI/daemon、运行在 EasyEDA 内的
**EDA Agent Connector**，以及安装在 AI 客户端中的 `easyeda-agent` Skill。

### 1. 安装 CLI 和 Skill
```

**依据 2 · 作者声明**：[docs/dsh-integration.md:15-27](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/docs/dsh-integration.md#L15-L27)

作者指示独立 CLI、profile 重启、退出入口与分发。

<details>
<summary>查看原文（13行）</summary>

````text
先按[安装说明](quick-start.md)安装独立的 `easyeda` CLI，再安装包含修复的 Git 分发包：

```sh
dsh plugin --profile web add git+https://github.com/zhoushoujianwork/easyeda-agent.git
# 重启 dsh web 生效；升级/卸载走 Settings → Plugins
```

含 `easyeda-agent-dsh.tgz` 资产的版本起，也可以装预构建 tarball（不拉整仓，约 650 KB）：

```sh
dsh plugin --profile web add https://github.com/zhoushoujianwork/easyeda-agent/releases/download/vX.Y.Z/easyeda-agent-dsh.tgz
```

````

</details>

**依据 3 · 作者声明**：[docs/dsh-integration.md:59-66](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/docs/dsh-integration.md#L59-L66)

早期 DSH 作者验证的版本及排除范围。

```text
**当前验证范围**：2026-10-11 在 macOS arm64 的独立 `DSH_HOME` 和全新 `web`
profile，验证 main 的 `a3f2b7e` Git 安装、Plugin Hub v1.4.8 原版装后入口检查，以及
官方 DSH profile 启动链中的 Web HTTP 200、12 个 MCP 工具、真实 CLI 的只读目录调用和
Skill provider `easyeda` 正文读取。CLI 为 0.1.5-rc.1，npm 版本范围将 MCP/Skill 模块解析为
0.1.5-rc.3，loader 为 1.0.3。Windows 原报障环境、Hub 网页完整安装和装前预检未计为通过；
详细结果与复测反馈见 [#274](https://github.com/zhoushoujianwork/easyeda-agent/issues/274#issuecomment-6104813413)。

Windows 安装器不自动修改 PATH；启动 DSH 的同一 PowerShell 中应检查 CLI 路径：
```

**依据 4 · 作者声明**：[docs/releases/evidence/v1.25.0/test-report.md:3-6](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/docs/releases/evidence/v1.25.0/test-report.md#L3-L6)

作者定向观测的候选版本和原始日志口径。

```text
源码候选 `813822144cd6447e0639ba96e4cd99b1080c98ce`；现场宿主 EdaDesk DEV（`127.0.0.1:60833`）、EasyEDA Pro 4.1.126。
范围与起点见 [baseline.md](baseline.md)，用例见 [test-cases.md](test-cases.md)。原始记录在本地忽略的 `artifacts/v1.25.0-logs/`，SHA256 见“可追溯证据”。
现场时间均为 2026-12-06（UTC）。

```

**依据 5 · 作者声明**：[docs/releases/evidence/v1.25.0/test-report.md:20-20](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/docs/releases/evidence/v1.25.0/test-report.md#L20-L20)

作者将完整设计验收标为未运行。

```text
| E2E | not-run | 本版用户在被告知范围后回复“按这个范围发”；完整设计及其 DRC、保存重载、新回读延期至 follow-up，未执行，不能用本版定向用例补签通过。 |
```

**依据 6 · 源码核查**：[internal/app/checkpoint_auto.go:57-70](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/checkpoint_auto.go#L57-L70)

落实失败恢复操作负担及 PCB 边界。

<details>
<summary>查看原文（14行）</summary>

```text
	entry, err := captureCheckpoint(cfg, action, window)
	if err != nil {
		fmt.Fprintf(os.Stderr, "⚠ no checkpoint before %s: %v (the write continues; this step cannot be rolled back)\n", action, err)
		return
	}
	if entry != nil {
		fmt.Fprintf(os.Stderr, "checkpoint %s (%s, %d bytes stored)\n", entry.ID, entry.Kind, entry.Stored)
	}
}

// captureCheckpoint returns nil without error when there is nothing to record:
// the active document is not a schematic page, or this process already
// recorded it.
func captureCheckpoint(cfg *appConfig, action, window string) (*checkpointEntry, error) {
```

</details>

#### 缺口

- 没有同任务的安装耗时、人工复核工时、模型费用和失败恢复对照。
  **影响**：只能识别负担构成，无法承诺成本或收益。
  **进一步探讨**：记录对照试用的实际时间、模型费用、回读失败和人工返工。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 能否在现有重载和审计机制上增加保守的写入恢复回执？

**研究主题**：新假设与验证

#### 完整回答

一个待验证的增量是把弃等请求的动作、目标身份、后续有序回读与最终保存核验绑定到同一条可审阅记录，并允许结论保持未决。现有 abandoned id、队列序号、重载及阶段读取已经给了局部材料，记录只聚合跨调用证据，不重做现有重载步骤。应用上应先核对 CLI 审计原件是否已经足以提供同样的关联，再决定是否增加结构。

在复制页选普通命令晚到和整页写挂起两例，比较现有人工串联与关联回执在错误重发、误判已恢复、核对耗时上的差异。回执应能表明目标变化未知、仅可读、保存重开后证实三个有区别的状态，且不能从超时自动转换成未写入。如果现有审计能完整重建链，或回执让操作者更早误以为已恢复，假设失去价值。

#### 证据与依据

**依据 1 · 源码核查**：[extension/src/action-queue.ts:227-245](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/extension/src/action-queue.ts#L227-L245)

产生弃等标记，且区分保留队列的路径。

<details>
<summary>查看原文（19行）</summary>

```text
		if (outcome.kind === 'abandoned') {
			// 我们不再等它,但它**还在跑**:效果可能稍后才落地。这就是
			// seqAbandoned 的全部意义 —— 它一变,那段时间的顺序证据就作废。
			// 绝不给它补 seq:一个被放弃的动作没有可定位的完成时刻。
			this.abandoned += 1;
			this.abandonedIds.push(task.id);
			while (this.abandonedIds.length > ABANDONED_ID_RING) {
				this.abandonedIds.shift();
			}
			resolve({ status: 'abandoned', waitedMs: Date.now() - startedAt, stamp: this.stamp(false) });
			if (task.holdAfterAbandon) {
				// The diagnostic response has settled, but the FIFO tail has not.
				// No later ordered read/write can race an uncancellable late setter.
				await running;
			} else {
				running.then(() => undefined, () => undefined); // 防未处理拒绝
			}
			return;
		}
```

</details>

**依据 2 · 源码核查**：[internal/app/doc_reload_receipt.go:68-100](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/doc_reload_receipt.go#L68-L100)

重载有局部观察轨迹和 partial 状态，可作对照。

<details>
<summary>查看原文（33行）</summary>

```text
func (r *documentReloadReceipt) observeReady(cfg *appConfig, win, target string) (*documentReadyObservation, error) {
	step := documentReloadStep{Stage: "ready", StartedAt: reloadNow()}
	ready, err := verifyDocumentReady(cfg, win, target, documentReadyBudget)
	step.CompletedAt, step.OK = reloadNow(), err == nil
	if err != nil {
		step.Error = err.Error()
		step.Reads = documentReadyReads(err)
	}
	if ready != nil {
		r.Readiness, step.Context, step.Reads = ready, ready.Active, ready.Reads
	}
	r.Steps = append(r.Steps, step)
	return ready, err
}

func reloadDocumentWithReceipt(cfg *appConfig, win, target, restore string) (r *documentReloadReceipt, err error) {
	r = &documentReloadReceipt{SchemaVersion: 1, Status: "failed", WindowID: win, Target: target,
		StartedAt: reloadNow(), TimeSource: "cli-host-observation", Steps: []documentReloadStep{}}
	defer func() {
		r.CompletedAt = reloadNow()
		if err != nil {
			r.Error = err.Error()
			if r.Saved || r.Closed {
				r.Status = "partial"
			}
			if len(r.Steps) > 0 {
				s := &r.Steps[len(r.Steps)-1]
				r.FailedStage = s.Stage
				s.OK = false
				s.Error = err.Error()
			}
		} else {
			r.Status = "passed"
```

</details>

**依据 3 · 源码核查**：[internal/app/cmd_doc_source.go:563-575](https://github.com/zhoushoujianwork/easyeda-agent/blob/87bc690563209ef0f53366357198d89409ce2d79/internal/app/cmd_doc_source.go#L563-L575)

恢复回执保留持久化未知和继续写入前的核对条件。

<details>
<summary>查看原文（13行）</summary>

```text
			summary := map[string]any{"path": absolute, "persistenceVerified": false, "snapshotSha256": snapshot.SourceSHA256, "expectedSha256": expected.SourceSHA256}
			for _, key := range []string{"target", "dryRun", "alreadyAtSnapshot", "writeAttempted", "written", "verified", "partial", "incomplete", "beforeSourceSha256", "afterSourceSha256", "validationErrors"} {
				if value, exists := report[key]; exists {
					summary[key] = value
				}
			}
			if err = encodeResultEnvelope(res, summary, stdout); err != nil {
				return err
			}
			if report["verified"] != true || report["partial"] == true || report["incomplete"] == true {
				return fmt.Errorf("document source restore was not verified; the pre-restore page is beforeSource in %s — inspect the page before any further write", absolute)
			}
			return nil
```

</details>

#### 缺口

- 未确认现有审计能否关联全部阶段，也未测新增回执的效果。
  **影响**：该设计是待验证假设。
  **进一步探讨**：先只读检查原记录，再进行复制工程对照并记录误判和核对耗时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
