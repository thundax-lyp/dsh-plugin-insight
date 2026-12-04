# dsh-plugin-gating-hub

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[263eba8](https://github.com/Noob-stupid/dsh-plugin-gating-hub/tree/263eba803a359a6d91acf0dea5410a3a3151da65)

<!-- BEGIN META -->
[![GitHub ★ 138](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=138&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Noob-stupid/dsh-plugin-gating-hub) [![npm 30d 18,944](https://img.shields.io/static/v1?label=npm+30d&message=18%2C944&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@noob-stupid/dsh-plugin-console) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@noob-stupid/dsh-plugin-console)
<!-- END META -->

> **功能**：DSH 插件控制台将插件配置、框架升级恢复和工具治理放进同一个宿主入口。

> **亮点**：隔离助手读取启动日志和升级前的候选行快照，隔离记录读取兼容 BOM 并在解析错误时给调用方保留失败线索；初始化接线本身没有证明回滚成功。见 [Q02](#research-q02)。

> **主要限制**：无法把作者评分或路由存在外推为安全性证明。见 [Q03](#research-q03)。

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
  - [Q01 · 哪些重复工作能放进一个控制台？](#detail-section-11)
  - [Q02 · 框架安装失败后可依赖什么恢复位？](#detail-section-12)
  - [Q03 · 治理、兼容会话和插件安装状态能否合并验收？](#detail-section-13)
  - [Q04 · 独立回执能否增加恢复透明度？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多插件 DSH 环境的操作者可从同一宿主入口核对插件和框架升级状态。见 [Q01](#research-q01)。

保留官方升级入口和单独的配置备份。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 集中核对插件与协作组 | DSH Loader 与 WebServer |
| 后台 | 生成升级检查点并读取待适配记录 | DSH Loader 与 WebServer |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Loader 与 WebServer | 是 | 提供固定版本的宿主环境 | 保留原流程 |
| 独立测试 profile 与可离线还原的副本 | 实验必需 | 核对端到端验收 | 仅查静态证据 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核对宿主和隔离域 | 只用获准公开样例 |
| 核对 | 核对 checkpoint 与隔离记录 | 核对退出时的备份、待适配与可恢复状态 |
| 退出 | 保留官方升级入口和单独的配置备份。 | 停用试验配置，核实官方回退路径和备份可读性 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH Loader 与 WebServer | 核对重启、快照及插件适配状态 | 工时无测量 |
| 持续 | 独立测试 profile 与可离线还原的副本 | 跨终端版本和安装通道的结果未测 | 费用和失败率未知 |
| 退出 | 保留原流程 | 停用试验配置，核实官方回退路径和备份可读性 | 恢复耗时无测量 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 界面 | 集中核对插件与协作组 | 跨终端版本和安装通道的结果未测 |
| 后台 | 生成升级检查点并读取待适配记录 | 跨终端版本和安装通道的结果未测 |

> **思考**：无法把作者评分或路由存在外推为安全性证明。见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：隔离助手读取启动日志和升级前的候选行快照，隔离记录读取兼容 BOM 并在解析错误时给调用方保留失败线索；初始化接线本身没有证明回滚成功。见 [Q02](#research-q02)。

升级路由先试做框架全树 checkpoint，失败时降级记录 CLI 备份。无法把作者评分或路由存在外推为安全性证明。见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

无法把作者评分或路由存在外推为安全性证明。见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

维护多插件 DSH profile 且负责框架升级的操作者，可先在可还原副本中核对待适配记录和检查点。相对用官方升级入口后手工比对配置与日志，控制台能在升级前记录候选行，并在重启后归并隔离原因，但完整快照失败时会降级。若检查点缺失、待适配原因与日志不符或回滚状态不清，就退出试验，使用独立备份在隔离环境恢复并回到官方升级入口。 见 [Q03](#research-q03) 与 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接线与所列边界。未执行插件、真实宿主、外部账号或设备。

- 已检查：作者 README、包清单、源码路径 package.json、lib/index.js、CHANGELOG.md、lib/server/routes/index.js、lib/server/routes/framework-upgrade.js、lib/server/domain/quarantine.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交及其组件路径。核对注册、主要调用和退路；发布可用性、实际业务效果未验证。
- 下一步：对照作者的状态字段与隔离副本中的真实文件。

**分析版本**

- **仓库**：[Noob-stupid/dsh-plugin-gating-hub](https://github.com/Noob-stupid/dsh-plugin-gating-hub)
- **版本号**：0.5.122（[固定提交 263eba8](https://github.com/Noob-stupid/dsh-plugin-gating-hub/tree/263eba803a359a6d91acf0dea5410a3a3151da65)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照作者的状态字段与隔离副本中的真实文件。见 [Q04](#research-q04)。

对照作者的状态字段与隔离副本中的真实文件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 42 | 11650 | — | — | 168042 |
| .js | source | 184 | 54391 | 41388 | 11261 | — |
| .mjs | source | 16 | 1932 | 1562 | 267 | — |
| .cjs | source | 3 | 360 | 276 | 62 | — |
| .cjs | test | 1 | 153 | 116 | 26 | — |
| .mjs | test | 173 | 41980 | 33770 | 6155 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Noob-stupid/dsh-plugin-gating-hub/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/Noob-stupid/dsh-plugin-gating-hub/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Noob-stupid/dsh-plugin-gating-hub/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：框架升级可恢复到哪里，哪些治理差异需要按会话和版本分别验证？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些重复工作能放进一个控制台？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

维护多插件 DSH 环境的操作者可从同一宿主入口核对插件和框架升级状态。上轮关注升级恢复与隔离，0.5.122 新增自定义协作组删除与重复合并建议收敛，仍需区分分组变更与插件卸载。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:70-89](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/lib/index.js#L70-L89)

装配 WebServer 与 Loader。

<details>
<summary>查看原文（20行）</summary>

```text
export const name = '@noob-stupid/dsh-plugin-console'
export const inject = ['webServer', 'loader']

/**
 * 后台安装任务注册表：请求立即返回，安装继续在服务端执行；
 * 面板通过 /install-status 轮询进度（stage + status），离开面板不中断。
 */
/** 静态插件索引内存缓存（/market-index 用）。 */

// ============================================================
// AI 赋能：文档驱动的通用组件部署（读文档 → 出计划 → 确认 → 执行 → 组件控制）
// ============================================================

/** 应用插件：注册 /plugin-console 路由。 */
export function apply(ctx) {
  // 恢复 AI 赋能任务（restart 后 running 置失败，plan-ready/结果保留）
  loadAiJobs()
  // 升级脚本的「启动失败隔离」记录并入适配门清单（让用户看到谁被自动关了）
  // v0.3.44：这里的 catch 不再静默 —— 2026-09-11 那次隔离记录（20 行）就是这样凭空消失的：
  // 合并函数在中途抛错、catch 吞掉，界面只剩一个没有解释的【停用】。失败必须留痕。
```

</details>

**依据 2 · 源码核查**：[CHANGELOG.md:5-10](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/CHANGELOG.md#L5-L10)

发布记录描述协作组删除与合并建议。

```text
## 0.5.122 — 2026-12-03

- **修复：反思建议“合并”套娃**（0.5.121 发布时漏带该修复，本版真正包含）：包含/被包含关系不再提议合并、
  已被第三个组覆盖的并集不再提议、同成员集合去重、标签去掉旧“合并：”前缀。
- **新增：删除自定义协作组**。能力组列表里每个自定义组多一个「删除」按钮（只删分组、不卸载插件），
  后端 `POST /tool-governance/group-delete`；新增 UI 用例 ④d 与路由契约。
```

**依据 3 · 源码核查**：[lib/server/routes/index.js:240-242](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/lib/server/routes/index.js#L240-L242)

协作组删除有独立路由。

```text
  { methods: ['POST'], path: `${ROUTE_PREFIX}/tool-governance/group-adopt`, handler: routeToolGovernanceGroupAdopt },
  { methods: ['POST'], path: `${ROUTE_PREFIX}/tool-governance/group-rename`, handler: routeToolGovernanceGroupRename },
  { methods: ['POST'], path: `${ROUTE_PREFIX}/tool-governance/group-delete`, handler: routeToolGovernanceGroupDelete },
```

#### 缺口

- 同一面板是否降低复杂度待测
  **影响**：不能推断日常维护节省
  **进一步探讨**：在空白 profile 比较完成同一只读检查的步骤

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 框架安装失败后可依赖什么恢复位？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

升级路由先试做框架全树 checkpoint，失败时降级记录 CLI 备份。隔离助手读取启动日志和升级前的候选行快照，隔离记录读取兼容 BOM 并在解析错误时给调用方保留失败线索；初始化接线本身没有证明回滚成功。

#### 证据与依据

**依据 1 · 源码核查**：[lib/server/routes/framework-upgrade.js:200-229](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/lib/server/routes/framework-upgrade.js#L200-L229)

建立全树检查点、降级备份，选取第三方候选行。

<details>
<summary>查看原文（30行）</summary>

```text
      let fwCheckpoint = null
      try {
        const cpRoot = backupDir !== null ? backupDir : join(FRAMEWORK_BACKUP_ROOT(), current ?? 'unknown')
        fwCheckpoint = checkpointFrameworkTree(fwRoot, cpRoot)
        steps.push(`框架全树 checkpoint 完成：${fwCheckpoint.dest}（镜像 ${fwCheckpoint.mirrored} 个 @deepseek-ai 版本包${fwCheckpoint.storeSkipped ? '；树里没有 .pnpm store（扁平安装），store 实体镜像已跳过、顶层 scope 与 lock 照常镜像' : ''}；升级失败/拉起失败会自动全树回滚，也可用框架卡片的「回滚到上一版」一键回滚）`)
      } catch (error) {
        steps.push(`框架全树 checkpoint 失败：${error instanceof Error ? error.message : String(error)}（回滚点降级为 CLI 备份）`)
      }
      // 一键回滚记录：框架卡片「回滚到上一版」按钮读取
      try {
        writeFileSync(join(dshHome(), 'plugin-console', 'framework-rollback.json'), JSON.stringify({ from: current, to: target, checkpointDir: fwCheckpoint?.dest ?? null, cliBackupDir: rollbackDir, fwRoot, at: Date.now() }, null, 2), 'utf8')
      } catch {}
      const ps1 = join(tmpdir(), `fw-upgrade-${process.pid}.ps1`)
      const logFile = join(dshHome(), 'plugin-console', 'fw-upgrade.log')
      const stateFile = join(dshHome(), 'plugin-console', 'fw-upgrade-state.txt')
      // 启动失败隔离所需的两个文件（升级脚本在服务起不来时调用）：
      // ① 分析器：直接 import 本插件的 planQuarantine，避免把判断逻辑再写一份到 PowerShell；
      // ② 候选行快照：升级发起时的可开关行（决策器据此把日志里的模块名映射回行 id）。
      const qHelperPath = join(dshHome(), 'plugin-console', 'fw-analyze-boot.mjs')
      const qCandidatesPath = join(dshHome(), 'plugin-console', 'fw-quarantine-candidates.json')
      const qRecordPath = join(dshHome(), 'plugin-console', 'fw-quarantine.json')
      const rvHelperPath = join(dshHome(), 'plugin-console', 'fw-relaunch-verdict.mjs'), rlPath = join(dshHome(), 'plugin-console', 'fw-launch.mjs') // 判定器转发脚本 + node 服务拉起器（逻辑都在 domain/framework-relaunch.js）
      let thirdPartyRows = []
      try {
        thirdPartyRows = listEntries(ctx)
          .filter((e) => e.enabled && e.toggleable && e.rowId !== 'plugin-console'
            && !CORE_PATCH_ROW_IDS.has(e.rowId)
            && typeof e.moduleName === 'string' && !e.moduleName.startsWith('@deepseek-ai/'))
          .map((e) => e.rowId)
      } catch {}
```

</details>

**依据 2 · 源码核查**：[lib/server/domain/quarantine.js:10-36](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/lib/server/domain/quarantine.js#L10-L36)

兼容记录编码、解析错误保留与留痕。

<details>
<summary>查看原文（27行）</summary>

```text
/** 把升级脚本留下的「启动失败隔离」记录并入适配门清单（只处理一次：处理后改名 .applied）。
 *  作用：服务被隔离救回来之后，用户能在面板上看到「谁被自动关了、为什么」，并可逐个解锁。 */
/** 读取升级脚本写下的隔离记录（含 BOM 兼容）。
 *  ★ 2026-09-11 事故根因：升级脚本用 PowerShell `Set-Content -Encoding UTF8` 写这个文件，
 *  PS5.1 会**带 UTF-8 BOM**；而合并逻辑先"复制 + 删除"再判断 JSON.parse 结果 → BOM 让 parse
 *  必失败 → 记录被销毁、却从未并进适配门清单 → 界面上那 20 行只剩一个**没有解释的【停用】**。
 *  这里统一剥 BOM 再解析；解析失败返回 null（调用方会保留文件、留错误日志，绝不销毁证据）。 */
function readQuarantineRecord() {
  const file = join(dshHome(), 'plugin-console', 'fw-quarantine.json')
  if (!existsSync(file)) return null
  let raw = ''
  try { raw = readFileSync(file, 'utf8') } catch { return null }
  if (raw.charCodeAt(0) === 0xFEFF) raw = raw.slice(1)
  try {
    const rec = JSON.parse(raw)
    return rec !== null && typeof rec === 'object' ? rec : null
  } catch { return null }
}

/** 合并隔离记录失败时留痕（v0.3.44）：静默 catch 让 2026-09-11 那次 20 行隔离记录凭空消失，
 *  界面只剩一个没有解释的【停用】，而且事后完全查不到原因。错误落到 fw-merge-error.log。 */
function logQuarantineMergeError(error) {
  try {
    const file = join(dshHome(), 'plugin-console', 'fw-merge-error.log')
    mkdirSync(dirname(file), { recursive: true })
    writeFileSync(file, `${new Date().toISOString()} ${error?.stack ?? String(error)}\n`, { flag: 'a' })
  } catch {}
```

</details>

#### 缺口

- 没有独立还原证据
  **影响**：不能承诺跨安装形态恢复范围
  **进一步探讨**：核对退出时的备份、待适配与可恢复状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 治理、兼容会话和插件安装状态能否合并验收？

**研究主题**：缺陷与关键质疑、采用判断、依赖、兼容与流程

#### 完整回答

它们需要分别验收。发布记录把旧兼容会话归为只观测，把安装成功限定在正式安装位验收，并把作者报告的 A/B 与仍待处理场景并列。本轮仅核对治理路由和恢复代码，未复现 A/B。

#### 证据与依据

**依据 1 · 源码核查**：[CHANGELOG.md:22-39](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/CHANGELOG.md#L22-L39)

正式位验收、兼容会话观测与作者测试范围。

<details>
<summary>查看原文（18行）</summary>

```text
## 0.5.120 — 2026-12-03

- **安装竞速双写防线 + 落地救援**（合作会话 5dfe98ce，commit `ae370fd`）：通道声称“装上了”之后**以正式安装位的事实验收**；
  正式位缺失/半成品、而 `node_modules/.ignored` 有同名同版本副本时，自动移回正式位；复核失败按“本通道没装成”处理，
  继续后续通道或 AI 兜底，绝不在错误位置报成功。
- **新增** `lib/server/domain/install-target.js` + `tests/test-install-target.mjs`（30 条）；install / install-channels /
  install-job / persist / plugin-actions / client 文案同步接入。
- 未改 live profile；已知红 `test-real-source-install` ⑧ 属外部 registry 元数据探测（网络侧）。

## 0.5.119 — 2026-12-03

- **修复：compat 模式误禁 `run_code`**。旧会话现在只观测、不做任何 deny（第三方也放行）；`run_code` 在任何模式下都不允许被治理策略拦掉。新增 `tests/test-compat-tools.mjs` 回归。
- **共享池三态**：`shared / candidate（观察区）/ 回收`；跨 ≥2 项目簇且 ≥5 次调用才晋升，14 天未用回收，manual 永不回收。
- **轨迹协作组**：同一会话反复共现的工具生成 `observed` 组，可与 taxonomy/auto 组重叠（多对多），是共享池主要来源。
- **上限与优先级**：`maxSharedTools`（默认 8），按 manual > 跨组 > 跨领域 > 跨会话截断。
- **实测**：真实模型三臂 A/B（20 任务 ×3 次）：baseline 91.7% / 1.083 轮 / 567 tokens；governed 95% / 1.05 轮 / 279 tokens（−50.8%）；共享池开/关无差异。
- **工具与文档**：`eval-model-ab.mjs`、`eval-replay.mjs`、`trace-stats.mjs`；讨论记录、测试清单、路线评估。
- 已知：聚类纯度 52.9%（合成）；真实轨迹 1 条；核心行对齐仍只读预览。
```

</details>

#### 缺口

- 跨终端版本和安装通道的结果未测
  **影响**：无法把作者评分或路由存在外推为安全性证明
  **进一步探讨**：停用试验配置，核实官方回退路径和备份可读性

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 独立回执能否增加恢复透明度？

**研究主题**：新假设与验证、效果与总成本

#### 完整回答

假设把检查点完整度、落地位置和重启状态列为三个可见结果，可以减少把启动或下载误当成安装成功的情况。用虚构组件、离线环境和只读日志比较，记录状态与实物一致率，再评估维护投入。

#### 证据与依据

**依据 1 · 源码核查**：[lib/server/routes/framework-upgrade.js:200-214](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/lib/server/routes/framework-upgrade.js#L200-L214)

快照与回滚索引各自有状态。

<details>
<summary>查看原文（15行）</summary>

```text
      let fwCheckpoint = null
      try {
        const cpRoot = backupDir !== null ? backupDir : join(FRAMEWORK_BACKUP_ROOT(), current ?? 'unknown')
        fwCheckpoint = checkpointFrameworkTree(fwRoot, cpRoot)
        steps.push(`框架全树 checkpoint 完成：${fwCheckpoint.dest}（镜像 ${fwCheckpoint.mirrored} 个 @deepseek-ai 版本包${fwCheckpoint.storeSkipped ? '；树里没有 .pnpm store（扁平安装），store 实体镜像已跳过、顶层 scope 与 lock 照常镜像' : ''}；升级失败/拉起失败会自动全树回滚，也可用框架卡片的「回滚到上一版」一键回滚）`)
      } catch (error) {
        steps.push(`框架全树 checkpoint 失败：${error instanceof Error ? error.message : String(error)}（回滚点降级为 CLI 备份）`)
      }
      // 一键回滚记录：框架卡片「回滚到上一版」按钮读取
      try {
        writeFileSync(join(dshHome(), 'plugin-console', 'framework-rollback.json'), JSON.stringify({ from: current, to: target, checkpointDir: fwCheckpoint?.dest ?? null, cliBackupDir: rollbackDir, fwRoot, at: Date.now() }, null, 2), 'utf8')
      } catch {}
      const ps1 = join(tmpdir(), `fw-upgrade-${process.pid}.ps1`)
      const logFile = join(dshHome(), 'plugin-console', 'fw-upgrade.log')
      const stateFile = join(dshHome(), 'plugin-console', 'fw-upgrade-state.txt')
```

</details>

**依据 2 · 源码核查**：[CHANGELOG.md:22-29](https://github.com/Noob-stupid/dsh-plugin-gating-hub/blob/263eba803a359a6d91acf0dea5410a3a3151da65/CHANGELOG.md#L22-L29)

作者按正式位验收安装。

```text
## 0.5.120 — 2026-12-03

- **安装竞速双写防线 + 落地救援**（合作会话 5dfe98ce，commit `ae370fd`）：通道声称“装上了”之后**以正式安装位的事实验收**；
  正式位缺失/半成品、而 `node_modules/.ignored` 有同名同版本副本时，自动移回正式位；复核失败按“本通道没装成”处理，
  继续后续通道或 AI 兜底，绝不在错误位置报成功。
- **新增** `lib/server/domain/install-target.js` + `tests/test-install-target.mjs`（30 条）；install / install-channels /
  install-job / persist / plugin-actions / client 文案同步接入。
- 未改 live profile；已知红 `test-real-source-install` ⑧ 属外部 registry 元数据探测（网络侧）。
```

#### 缺口

- 统一回执未验证
  **影响**：无证据显示误判减少
  **进一步探讨**：对照作者的状态字段与隔离副本中的真实文件

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
