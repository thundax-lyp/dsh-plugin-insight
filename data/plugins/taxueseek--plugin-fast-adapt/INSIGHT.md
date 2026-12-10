# Plugin Fast Adapt

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a57b8ef](https://github.com/taxueseek/plugin-fast-adapt/tree/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9)

<!-- BEGIN META -->
[![GitHub ★ 50](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=50&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/taxueseek/plugin-fast-adapt) [![npm 30d 4,185](https://img.shields.io/static/v1?label=npm+30d&message=4%2C185&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/plugin-fast-adapt) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/plugin-fast-adapt)
<!-- END META -->

> **功能**：为 DSH 插件维护提供版本兼容扫描、宿主环境诊断、冒烟和脚手架，含 CLI 与宿主工具。

> **亮点**：[Q01](#research-q01) 保留指南命中出处，形成可回查的静态线索。[Q03](#research-q03) 运行分阶段记录和判定。

> **主要限制**：[Q02](#research-q02) 模拟上下文仍会执行插件，覆盖度不同于实际宿主。[Q03](#research-q03) 退出码不能代替覆盖检查。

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
  - [Q01 · 遇到 DSH 宿主升级时，插件维护者能得到哪些可复核证据？](#detail-section-11)
  - [Q02 · 工具标作快速冒烟时，它实际执行了什么？](#detail-section-12)
  - [Q03 · 不同入口的门槛与记录为什么不能混用？](#detail-section-13)
  - [Q04 · 怎样试它而不把节省秒数误作升级已完成？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：插件维护者需要验证宿主接口或插件升级是否影响现有功能。

人工逐版检查指南并启动真实宿主跑插件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 体检 | 发现兼容或生命周期线索 | 人工核对指南 |
| 模拟冒烟 | 验证注册和入口 | 执行可信插件 |
| CLI 编排 | 完整兼容检查收集凭据 | 真正运行另有条件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node 和目标源码 | 是 | 读取路径和入口 | 人工检查 |
| 官方指南和目标版本 | 对应扫描需要 | 提供判据 | 标注覆盖未知 |
| 目标实际 DSH 环境 | 真启动需要 | 验证业务 | 只能保留静态或模拟结果 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 输入 | 选择有授权的固定插件和指南 | 确认版本与源码根 |
| 比较 | 查看命中、覆盖和证据 | 人工核对误报 |
| 验证 | 按需进入真实宿主 | 保存实际业务结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机 Node | 取得指南、认定版本 | 时间未测 |
| 持续 | 扫描和运行资源 | 记录误报与覆盖 | 真实效果未知 |
| 恢复 | 可能重跑环境 | 回原指南和宿主 | 完整退出未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 快速定位 | 命中行和指南出处 | 漏报与误报率 |
| 入口验证 | 模拟加载与真实启动可分开 | 目标任务兼容性 |

> **思考**：[Q02](#research-q02) 模拟上下文仍会执行插件，覆盖度不同于实际宿主。[Q03](#research-q03) 退出码不能代替覆盖检查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留指南命中出处，形成可回查的静态线索。[Q03](#research-q03) 运行分阶段记录和判定。

[Q02](#research-q02) 冒烟执行目标代码。[Q03](#research-q03) 运行日志以形态区分报告范围。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 模拟上下文仍会执行插件，覆盖度不同于实际宿主。[Q03](#research-q03) 退出码不能代替覆盖检查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用静态对照，保留已知真实宿主验收。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认宿主、CLI、静态扫描和模拟冒烟，未运行。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、scripts/code-scan.mjs、README.zh-CN.md、scripts/quick-smoke.mjs、scripts/run.mjs、scripts/write-gate.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：根包 DSH 入口、CLI 扫描与运行编排。未运行目标及工具。
- 下一步：[Q04](#research-q04) 比较已知宿主断点、误报与同等真实验收。

**分析版本**

- **仓库**：[taxueseek/plugin-fast-adapt](https://github.com/taxueseek/plugin-fast-adapt)
- **版本号**：0.6.2（[固定提交 a57b8ef](https://github.com/taxueseek/plugin-fast-adapt/tree/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 保持相同真宿主验收，比较加静态工具后定位时间和误报。

[Q04](#research-q04) 比较已知宿主断点、误报与同等真实验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 2599 | — | — | 56977 |
| .js | example | 16 | 175 | 96 | 61 | — |
| .mjs | example | 1 | 3 | 3 | 0 | — |
| .ts | example | 1 | 11 | 10 | 0 | — |
| .js | source | 1 | 307 | 268 | 28 | — |
| .mjs | source | 48 | 17068 | 13254 | 2502 | — |
| .mjs | test | 22 | 5535 | 4665 | 386 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/taxueseek/plugin-fast-adapt/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/taxueseek/plugin-fast-adapt/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/taxueseek/plugin-fast-adapt/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 插件维护者怎样在宿主升级前区分静态命中、冒烟、真启动和发布证据？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 遇到 DSH 宿主升级时，插件维护者能得到哪些可复核证据？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护者从当前固定版本迁移已有插件，需要定位不兼容接口、分清入口失败和实际功能回归。原做法逐条读升级指南、手动搜代码，再自己启动临时 profile。合格产出应带实际命中文件、官方出处、验证范围和阻断点。

根包既有独立 CLI，又有真实 DSH 插件。实际 Host 工具提供架构体检、环境诊断和快速冒烟，命令服务缺失时可只保留工具。完整的版本走廊、官方指南扫描、构建和运行日志由 CLI 编排。源码扫描按本地及目标版本确定指南范围并在命中处保留出处，缩短线索搜索；解决具体兼容问题仍须读调用方和实际产物。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:14-38](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/package.json#L14-L38)

根包的宿主和 CLI 双入口。

<details>
<summary>查看原文（25行）</summary>

```text
  "type": "module",
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./package.json": "./package.json"
  },
  "bin": {
    "plugin-fast-adapt": "scripts/cli.mjs"
  },
  "files": [
    "SKILL.md",
    "README.md",
    "README.zh-CN.md",
    "README.ja.md",
    "LICENSE",
    "cordis.patch.yml",
    "lib/**/*.js",
    "sub-skills/**/*.md",
    "scripts/**/*.mjs",
    "references/**/*.md"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/cordis.patch.yml#L1-L5)

真实根包挂载。

```text
# plugin-fast-adapt 挂载层（bundle patch）
# 支持作为原生 DSH 插件直接挂载进 profile (web/desktop)
- insert:
    - id: plugin-fast-adapt
      name: 'plugin-fast-adapt'
```

**依据 3 · 源码核查**：[lib/index.js:90-125](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/lib/index.js#L90-L125)

Host 体检的实际调用和返回。

<details>
<summary>查看原文（36行）</summary>

```text
  // 2. 注册 DSH Agent 工具（满足真宿主 output: { schema, render } 契约）
  if (ctx.tools?.register) {
    ctx.tools.register({
      name: 'dsh_fast_adapt_audit',
      description: '审查指定 DSH 插件的防御性架构、生命周期泄漏与宿主兼容性，输出 P0/P1 阻断项与紧凑报告',
      parameters: {
        type: 'object',
        properties: {
          pluginDir: { type: 'string', description: '插件绝对路径，缺省为当前工作区' },
          targetVersion: { type: 'string', description: '目标宿主版本' },
        },
      },
      output: {
        schema: {
          type: 'object',
          properties: {
            plugin: { type: 'string' },
            overallScore: { type: 'number' },
            scores: { type: 'object' },
            priorityCounts: { type: 'object' },
            blockers: { type: 'array' },
          },
        },
        render: (res) => `[Fast-Adapt] 插件: ${res.plugin} | 得分: ${res.overallScore}/100 (P0阻断: ${res.priorityCounts?.P0 ?? 0}, P1风险: ${res.priorityCounts?.P1 ?? 0})`,
      },
      execute: async ({ pluginDir, targetVersion } = {}) => {
        const target = pluginDir || process.cwd()
        const report = auditPlugin(target, { targetVersion })
        recordInHostRun(target, { audit: report })
        return {
          plugin: report.plugin,
          overallScore: report.overallScore,
          scores: report.scores,
          priorityCounts: report.priorityCounts,
          blockers: report.findings.filter((f) => f.priority === 'P0' || f.priority === 'P1'),
        }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:129-165](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/lib/index.js#L129-L165)

环境诊断和范围。

<details>
<summary>查看原文（37行）</summary>

```text
    ctx.tools.register({
      name: 'dsh_fast_adapt_doctor',
      description: '探测本机 DSH 宿主版本、桌面 APP 错配、覆盖层异常与目标插件激活就绪度（只读）',
      parameters: {
        type: 'object',
        properties: {
          pluginDir: { type: 'string', description: '目标插件绝对路径，缺省只查宿主环境' },
        },
      },
      output: {
        schema: {
          type: 'object',
          properties: {
            hostVersion: { type: 'string' },
            nodeRuntime: { type: 'string' },
            desktopHostVersion: { type: 'string' },
            overlayFindings: { type: 'number' },
            ghostHostVerdict: { type: 'string' },
            activation: { type: 'string' },
            prBaseline: { type: 'string' },
          },
        },
        render: (res) => `[Fast-Adapt Doctor] 宿主: ${res.hostVersion || '未知'} | Node: ${res.nodeRuntime || 'unknown'} | 桌面APP: ${res.desktopHostVersion || '无'} | 覆盖层问题: ${res.overlayFindings ?? 0} | 幽灵宿主: ${res.ghostHostVerdict || 'unknown'} | 激活: ${res.activation || 'N/A'}${res.prBaseline ? ` | PR基线: ${res.prBaseline}` : ''}`,
      },
      execute: async ({ pluginDir } = {}) => {
        const env = probeEnvironment(pluginDir || null)
        recordInHostRun(pluginDir || null, { doctor: env })
        const pr = pluginDir ? checkPrBaseline(pluginDir, { offline: true, checkNpm: false }) : null
        return {
          hostVersion: env.globalDsh?.version || null,
          nodeRuntime: env.nodeRuntime?.verdict || 'unknown',
          desktopHostVersion: env.desktopApp?.hostVersion || null,
          overlayFindings: env.overlayFindings?.length ?? 0,
          ghostHostVerdict: env.ghostHost?.verdict || 'unknown',
          activation: env.activation?.verdict || 'N/A',
          prBaseline: pr?.status || null,
        }
```

</details>

**依据 5 · 源码核查**：[scripts/code-scan.mjs:177-190](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/code-scan.mjs#L177-L190)

固定版本窗口。

<details>
<summary>查看原文（14行）</summary>

```text
export function scanPlugin(pluginDir, guides, { localVersion = null, targetVersion = null, hostInfo = undefined, verifyHost = true } = {}) {
  const roots = pickScanRoots(pluginDir)
  const files = roots.flatMap((r) => findSourceFiles(r))

  // 只保留「本机版本 → 目标版本」区间内的 guide；没有版本信息就全用
  const relevant = guides.filter((g) => {
    if (!localVersion || !targetVersion) return true
    if (compareVersions(g.version, localVersion) <= 0) return false
    if (compareVersions(g.version, targetVersion) > 0) return false
    return true
  })

  // 收集真实指南已覆盖的锚点：当某版本由 GitHub Release 派生出虚拟指南（virtual: true）
  // 且同一扫描走廊内已有官方真实 guide.md 覆盖相同锚点时，虚拟指南不重复报同一符号。
```

</details>

**依据 6 · 源码核查**：[scripts/code-scan.mjs:266-278](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/code-scan.mjs#L266-L278)

命中的指南出处。

<details>
<summary>查看原文（13行）</summary>

```text
            findings.push({
              file: relFile,
              line: imp.line,
              symbol: imp.source,
              kind: 'package',
              severity: SEVERITY_BY_KIND.package,
              evidence: evidenceOf(imp.line),
              guide: `${guide.version}/${guide.topic}`,
              guideFile: guide.guideFile ?? null,
              guideLine: guide.titleLine ?? null,
              title: guide.title,
              migration: pickMigrationSteps(guide, pkg),
              // 来源分账：官方指南命中是「文档记了的」，合成指南（types-diff）命中
```

</details>

**依据 7 · 作者声明**：[README.zh-CN.md:252-265](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/README.zh-CN.md#L252-L265)

作者列出完整 CLI 入口。

<details>
<summary>查看原文（14行）</summary>

```text
| `scripts/cli.mjs` | npm CLI 入口（`npx plugin-fast-adapt doctor\|fleet\|check\|new`），兼容 `<插件目录>` 转发到 run.mjs |
| `scripts/run.mjs` | 一键编排全流程（环境→定版→指南→扫描→体检→冒烟→typecheck），出统一报告并写本地运行日志；支持 `dshReleases` 兼容窗口推导、`--profile <web\|desktop>` 宿主锚定、纯 JS 插件 `check`/`typecheck` 与 `--run-tests` 单测、`--strict` 与 `--real-smoke` 真冷启动档 |
| `scripts/run-log.mjs` | 运行日志查看（list/show）、交叉核对（doctor：运行日志×宿主启动日志）与脱敏导出（sanitize）；`list` 也列出单独跑的体检/环境探测/巡检记录（带标签，不参与账本直通与 doctor） |
| `scripts/seams.mjs` | 接缝查询：一个包名/API 符号在官方指南锚点表与本机宿主里的双源结论；无显式指南根时优先默认分支受管快照 |
| `scripts/scaffold.mjs` | 从零造插件：一条命令生成五形态可运行插件（package.json 不变量＋完整形态入口＋挂载层＋命名投影），生成即验证 |
| `scripts/write-gate.mjs` | 造完即验：编排冒烟＋启用就绪＋四维体检＋官方指南核查出「出生证」；硬门禁仅三条自动判，软指标只透传不拍板 |
| `scripts/env-doctor.mjs` | 探测本机 DSH 环境（版本、覆盖层、插件、进程、启用就绪度、幽灵宿主、tsconfig 假绿） |
| `scripts/env-heal.mjs` | 覆盖层旧包自愈（默认 dry-run） |
| `scripts/guide-sync.mjs` | 定目标版本 + 取官方升级指南（默认分支受管快照 1 小时 TTL，tag 仅离线兜底并标 frozen） |
| `scripts/release-check.mjs` | 发布前预检：版本一致、tag、npm 发布状态、`npm pack` 内容、自检与工作区；只读，不自动打 tag 或发布 |
| `scripts/code-scan.mjs` | 扫描插件代码，匹配官方变更锚点 |
| `scripts/quick-smoke.mjs` | 修完秒验（内存级 Cordis 冒烟，含 Mock 兜底披露） |
| `scripts/plugin-audit.mjs` | 四维性能架构体检，可叠加官方指南交叉；`--peer-patch` 打印已验证的 peer 修补建议 |
| `scripts/standards-scan.mjs` | 上游常设规则检出（9 条机械可判项，带 defensive-patterns 出处）；`--rules` 出规则表 |
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具标作快速冒烟时，它实际执行了什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

快速检查会解析入口并在当前 Node 进程 import 目标模块，然后用模拟上下文走 apply 或导出的插件函数。它记录工具注册和 mock 兜底。这个阶段能发现加载或注册不匹配，也真正执行目标模块及顶层逻辑；模拟 ctx 并没有进程或文件隔离。目标代码要经过人工或组织的授权和审查。环境或模块解析缺口可能走临时宿主邻居回退，再 import，不能把兜底结果当成实际宿主运行。

完整 CLI 有可选真实冷启动路径，单独运行该档才能观察实际 Host 接线；干净 profile 帮助隔离配置，而系统权限仍属于运行者。CLI 控制一种 exitFail 条件，其他阶段报告需要逐项看。就算静态命中为零，浏览器、数据迁移和业务验收仍另需验证。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/quick-smoke.mjs:205-238](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/quick-smoke.mjs#L205-L238)

入口、模拟对象和实际 import。

<details>
<summary>查看原文（34行）</summary>

```text
export async function runQuickSmoke(pluginRoot) {
  const root = path.resolve(pluginRoot)
  const pkgPath = path.join(root, 'package.json')
  if (!fs.existsSync(pkgPath)) {
    throw new Error(`找不到 package.json: ${pkgPath}`)
  }

  const pkg = readPackageJsonStrict(pkgPath)
  // 入口按 Node 语义解析（exports['.'] 优先），与 env-doctor 的产物判定共用一份实现。
  // 旧实现只看 pkg.main，exports-only 的包会被误报「入口不存在」。
  const entryFile = pickExistingEntry(root, pkg, resolveEntryFile(pkg))
  const entryPath = path.join(root, entryFile)

  if (!fs.existsSync(entryPath)) {
    return {
      success: false,
      stage: 'entry_resolution',
      error: `入口文件不存在: ${entryFile}。请先构建 (pnpm run build)`,
    }
  }

  const ctx = new MockContext()
  const startTime = Date.now()
  let tmpHostFallbackDir = null

  try {
    // cache-busting：同一进程内多次冒烟不读 ESM 缓存。
    // 入口 URL 走 pathToFileURL：手拼 `file://${path}` 在 Windows 盘符路径
    // （C:\...）下是非法 URL，动态 import 直接抛错。
    const makeUrl = (p) => `${pathToFileURL(p).href}?t=${Date.now()}-${Math.random().toString(36).slice(2)}`
    let mod
    try {
      mod = await import(makeUrl(entryPath))
    } catch (importErr) {
```

</details>

**依据 2 · 源码核查**：[scripts/quick-smoke.mjs:252-272](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/quick-smoke.mjs#L252-L272)

回退和 inject 处理。

<details>
<summary>查看原文（21行）</summary>

```text
            const d = path.join(dest, ent.name)
            if (ent.isDirectory()) copyTree(s, d)
            else if (!ent.isSymbolicLink()) fs.copyFileSync(s, d)
          }
        }
        copyTree(root, tmpHostFallbackDir)
        const linkType = process.platform === 'win32' ? 'junction' : 'dir'
        fs.symlinkSync(hostNm, path.join(tmpHostFallbackDir, 'node_modules'), linkType)
        mod = await import(makeUrl(path.join(tmpHostFallbackDir, entryFile)))
      } else {
        throw importErr
      }
    }
    const pluginTarget = mod.default || mod

    if (pluginTarget.inject) {
      ctx.injectedList = Array.isArray(pluginTarget.inject) ? pluginTarget.inject : Object.keys(pluginTarget.inject)
    }

    // 与真实 Cordis 宿主及 host-modules.mjs 对齐：若插件导出了 Schemastery Config 构造器，
    // 先以 Config({}) 解析出默认值再传入 apply(ctx, config)，避免插件守卫因空对象 {} 误炸。
```

</details>

**依据 3 · 源码核查**：[scripts/quick-smoke.mjs:289-325](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/quick-smoke.mjs#L289-L325)

执行目标入口及记录 mock 缺口。

<details>
<summary>查看原文（37行）</summary>

```text
        }
        try {
          const res = ConfigFn['~standard'].validate({})
          if (res && res.value && typeof res.value === 'object') resolvedConfig = res.value
        } catch {}
      }
    }

    if (typeof pluginTarget.apply === 'function') {
      await pluginTarget.apply(ctx, resolvedConfig)
    } else if (typeof pluginTarget === 'function') {
      await pluginTarget(ctx, resolvedConfig)
    } else {
      return {
        success: false,
        stage: 'activation',
        error: `入口模块既未导出 apply 函数，也非函数式插件。导出类型: ${typeof pluginTarget}`,
        pkgName: pkg.name,
        version: pkg.version,
        entry: entryFile,
      }
    }

    // ctx.tools 在 provide() 后是服务对象不是 Map；真身是闭包里的 Map，经 list() 读
    const registered = ctx.services.get('tools')?.list() || []
    return {
      success: true,
      durationMs: Date.now() - startTime,
      pkgName: pkg.name,
      version: pkg.version,
      entry: entryFile,
      injectedServices: ctx.injectedList,
      registeredToolsCount: registered.length,
      registeredTools: registered.map((t) => t.name).filter(Boolean),
      // 兜底属性越多，Mock 与真实宿主的差距越大，结果越只能当「不崩」证据
      mockFallbacks: Array.from(ctx.fallbackProps).sort(),
      // 未声明 inject 的宿主面访问：与真 Cordis 同形的契约错（为空即无此类问题）
```

</details>

**依据 4 · 源码核查**：[scripts/run.mjs:844-862](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/run.mjs#L844-L862)

真冷启动和失败口径。

<details>
<summary>查看原文（19行）</summary>

```text
if (realSmoke) {
  if (realSmoke.skipped) verdictLines.push(`真冷启动跳过——${realSmoke.reason}`)
  else if (realSmoke.status === REAL_SMOKE_STATUS.OK) verdictLines.push(`真冷启动通过（${realSmoke.durationMs}ms，verify-runtime 四类归因全绿）`)
  else if (realSmoke.status === REAL_SMOKE_STATUS.FAIL) verdictLines.push('⚠ 真冷启动失败——看 realSmoke.tail 的归因')
  else if (realSmoke.status === REAL_SMOKE_STATUS.INCONCLUSIVE) verdictLines.push('真冷启动不定论——看 realSmoke.tail')
}

// 8. 日志（--no-log 跳过）
if (!flag('no-log')) {
  const logged = writeRunLog(report, { toolDir: TOOL_DIR })
  if (logged) verdictLines.push(`日志: ${logged.file}`)
}

// 失败即指路：退出码 2 的原因各给一句「下一步」，排障路径从读文档变成读输出
// --strict 额外把「扫描没跑 / 指南没覆盖到目标版本」当失败；默认不加，
// 保持既有退出码语义（0 干净、2 命中或构建/真冷启动/插件单测失败）。
const scanUnknown = Boolean(report.scan?.skipped) || report.scan?.coverage?.complete === false
const strictFail = flag('strict') && scanUnknown
const exitFail = criticalOrHigh > 0 || report.typecheck?.status === TYPECHECK_STATUS.FAIL || report.tests?.status === TYPECHECK_STATUS.FAIL || realSmoke?.status === REAL_SMOKE_STATUS.FAIL || strictFail
```

</details>

**依据 5 · 作者声明**：[README.zh-CN.md:286-292](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/README.zh-CN.md#L286-L292)

作者明确执行边界。

```text

## 安全姿态

- **执行与权限边界**：`quick-smoke` 与 `write-gate` 在**当前 Node 进程内 import 插件入口模块**真跑（没有 `node:vm`、没有 worker 线程、没有子进程），插件权限与运行命令的用户一致。请只对自己写的或审过的代码运行，不要扫描来路不明的目录；需要真隔离验证请使用 `--real-smoke`（在干净 profile 里真装真启）
- `env-doctor`、`code-scan`、`plugin-audit`、`log-doctor`、`seams` 完全只读；`run-log` 默认只读，只有 `sanitize --out <文件>` 会写脱敏结果到指定路径
- `env-heal` 默认 dry-run，真动手也是移动不删除（进 `~/.dsh/.trash/<日期>/`）
- `sync-skill` 显式写下游技能目录，只复制固定技能面（`SKILL.md`/`README*`/`references`/`scripts`/`sub-skills`），`--check`/`--dry-run` 供先确认
```

#### 缺口

- 本轮未运行工具或任何目标插件。
  **影响**：模拟 pass 不能推出实际插件安全隔离或宿主兼容。
  **进一步探讨**：先读源码和静态报告，再对自有受审项目检查加载与核心路径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 不同入口的门槛与记录为什么不能混用？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主只跑实际选择的体检、冒烟或环境诊断，并写相应类型记录；源码说明这些不带完整兼容扫描，不能用作完整验证复用输入。命令服务可晚到、替换或消失，代码重绑定并清理旧命令。完整 CLI 允许缓存健康结果，默认未覆盖版本与没扫描不一定让退出码变红；严格模式才额外判这类未知失败。快速写入后门槛与全面命令的 high 命中、类型检查、真实启动等判据不同。报告用到的指南和安装产物存在性也需要检查。若插件要通过组织发布流程，应保留原来的真实验收与审批；静态分数主要作排序。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:56-87](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/lib/index.js#L56-L87)

宿主运行日志的类型与失败处理。

<details>
<summary>查看原文（32行）</summary>

```text
  // 宿主内工具的结论留痕。种类按「实际做了什么」定：体检→audit、冒烟→smoke、
  // 环境探测→doctor。三者都不含完整代码扫描，run.mjs 的账本直通与 run-log doctor
  // 不认它们（见 scripts/lib/runlog.mjs 的 RUN_KIND）。「不写日志」的开关
  // （DSH_PFA_NO_LOG）在 writeRunLog 里统一判，这里不再各判一遍。
  // 目录没有 package.json 时不伪造插件名（旧实现拿目录名顶替，非插件目录会被
  // 统计成一个「插件」），plugin 记 null、文件名用 dir。
  const recordInHostRun = (pluginDir, { audit = null, smoke = null, doctor = null } = {}) => {
    try {
      const dir = pluginDir ? path.resolve(pluginDir) : null
      const pkg = dir ? readPackageJson(dir) : null
      writeRunLog({
        kind: doctor ? RUN_KIND.DOCTOR : audit ? RUN_KIND.AUDIT : RUN_KIND.SMOKE,
        time: new Date().toISOString(),
        source: 'in-host-plugin',
        ...toolStamp(),
        plugin: pkg?.name ? { name: pkg.name, version: pkg.version ?? null, dir } : null,
        subject: pkg?.name ? null : 'dir',
        host: { version: doctor ? (doctor.globalDsh?.version ?? doctor.desktopApp?.hostVersion ?? null) : null },
        audit: audit ? { overallScore: audit.overallScore, priorityCounts: audit.priorityCounts } : null,
        smoke: smoke ? { success: smoke.success, registeredToolsCount: smoke.registeredToolsCount ?? smoke.registeredTools?.length ?? 0 } : null,
        doctor: doctor
          ? {
              ghostHost: doctor.ghostHost?.verdict ?? null,
              overlayFindings: doctor.overlayFindings?.length ?? 0,
              falseGreen: doctor.falseGreen?.count ?? 0,
              activation: doctor.activation?.verdict ?? null,
            }
          : null,
      })
    } catch {
      // 宿主内日志写入失败不阻断工具返回
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:293-306](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/lib/index.js#L293-L306)

命令动态绑定与清理。

<details>
<summary>查看原文（14行）</summary>

```text
    else clearCommands()
  }
  const currentCommands = typeof ctx.get === 'function' ? ctx.get('commands') : ctx.commands
  syncCommands(currentCommands)
  if (typeof ctx.on === 'function') {
    ctx.on('internal/service', (name, commands) => {
      if (name === 'commands') syncCommands(commands)
    })
  }
  if (typeof ctx.effect === 'function') {
    ctx.effect(() => clearCommands, 'plugin-fast-adapt commands')
  } else {
    return clearCommands
  }
```

</details>

**依据 3 · 源码核查**：[scripts/run.mjs:854-862](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/run.mjs#L854-L862)

严格模式与实际退出。

```text
  if (logged) verdictLines.push(`日志: ${logged.file}`)
}

// 失败即指路：退出码 2 的原因各给一句「下一步」，排障路径从读文档变成读输出
// --strict 额外把「扫描没跑 / 指南没覆盖到目标版本」当失败；默认不加，
// 保持既有退出码语义（0 干净、2 命中或构建/真冷启动/插件单测失败）。
const scanUnknown = Boolean(report.scan?.skipped) || report.scan?.coverage?.complete === false
const strictFail = flag('strict') && scanUnknown
const exitFail = criticalOrHigh > 0 || report.typecheck?.status === TYPECHECK_STATUS.FAIL || report.tests?.status === TYPECHECK_STATUS.FAIL || realSmoke?.status === REAL_SMOKE_STATUS.FAIL || strictFail
```

**依据 4 · 源码核查**：[scripts/write-gate.mjs:75-97](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/scripts/write-gate.mjs#L75-L97)

针对写入后的独立门槛。

<details>
<summary>查看原文（23行）</summary>

```text
  // 第三步：官方指南核查（critical 是硬门禁，high/medium 透传；指南找不到就诚实跳过）
  let scanResult = null
  let resolvedGuide = guideRoot
  let scanPair = { localVersion, targetVersion }
  if (!resolvedGuide && harnessVersion) {
    const synced = syncGuides(harnessVersion, { localClone: null })
    if (synced.root) {
      resolvedGuide = synced.root
      // 新插件的核查面是全部历史走廊（localVersion=null → 窗口过滤放行全部）：
      // 新代码不该 import 任何已被移除的包，不管它是哪个版本移除的。
      // 升级场景的 (local, target] 窄窗口语义属于 code-scan 六步，不在这里。
      scanPair = { localVersion: null, targetVersion: harnessVersion }
    }
  }
  if (resolvedGuide) {
    scanResult = scanPluginFromGuideRoot(root, resolvedGuide, scanPair)
    const sev = Object.fromEntries(scanResult.bySeverity.map(([k, v]) => [k, v]))
    hardGates.push({
      gate: 'code-scan-critical',
      pass: (sev.critical || 0) === 0,
      detail: `指南 ${scanResult.guidesConsidered} 条，命中 critical ${sev.critical || 0} / high ${sev.high || 0} / medium ${sev.medium || 0}`,
    })
    if ((sev.high || 0) + (sev.medium || 0) > 0) {
```

</details>

**依据 5 · 作者声明**：[README.zh-CN.md:222-228](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/README.zh-CN.md#L222-L228)

作者说明写入门槛与人工裁量。

````text
验证分两层，缺一层就报一层：tool/hook 走零依赖内存冒烟；五形态都走真基类装载——本机装了宿主时用真实 `@deepseek-ai/*` 基类 import 入口，验基类 API 用对没对（Service 继承与 `super(ctx, name)`、Schema 真校验、LlmAdapter 继承与路由注册）。本机没装宿主时如实跳过，不伪造通过。写完能力后一条命令过体检门：

```sh
node scripts/write-gate.mjs <插件目录>   # 出生证：硬门禁自动判，软指标透传待裁量
```

硬门禁仅三条（入口产物存在、冒烟通过、对官方指南 critical 零命中），fail 即退出码 1；audit 分数、high/medium 命中、mockFallbacks、未挂载 profile 全部进 discretion 区标「人工裁量」，不替用户说「合格」。指南自动发现走 guide-sync 缓存（零网络），新插件核查面是全部历史走廊；刚 scaffold 完加 `--skip-smoke` 免重复冒烟。
````

#### 缺口

- 未用一个真实升级检验指南命中或缓存复用。
  **影响**：默认退出成功不足以确认完整覆盖。
  **进一步探讨**：核对报告的指南范围、实际命中根和真宿主任务。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试它而不把节省秒数误作升级已完成？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

有已知不兼容目标版本的维护者，可先对自有插件跑静态路线，并对照已知断点。首次要满足 Node 版本、准备可信指南和宿主路径；运行配合人为复核，缓存有本地数据。作者把内存冒烟约 4 毫秒与真宿主较长冷启作比较，两者覆盖不同，无法换算成一次交付的时间收益。

同一已知失败插件，原流程和工具流程各找一条真实断点，记录定位用时、假阳性、复核说明和最后一次实际宿主业务成功。若省时只来自跳过真启动，或静态误报导致返工，停止自动门槛并回人工定位。只建议从静态条件试用。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:40-50](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/package.json#L40-L50)

Node 与 CLI 验证入口。

<details>
<summary>查看原文（11行）</summary>

```text
  "scripts": {
    "test": "node scripts/self-test.mjs",
    "docs:sync": "node scripts/sync-doc-count.mjs",
    "run": "node scripts/run.mjs",
    "log": "node scripts/run-log.mjs",
    "release-check": "node scripts/release-check.mjs"
  },
  "engines": {
    "node": ">=20.11"
  },
  "license": "MIT",
```

</details>

**依据 2 · 作者声明**：[README.zh-CN.md:63-74](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/README.zh-CN.md#L63-L74)

作者比较冒烟和宿主测试。

<details>
<summary>查看原文（12行）</summary>

````text
```

## 为什么用 plugin-fast-adapt

**不维护过时的升级卡片，只维护直取官方知识的方法。** 破坏性变更的权威描述在 DeepSeek 官方仓库的 `docs/upgrade-guide/<版本>/<主题>/guide.md` 与 Release Notes，版本状态在 npm `dist-tags`。上游发新版的那一刻，这个工具就自动跟上。

| 高频痛点 | 传统做法 | `plugin-fast-adapt` |
| --- | --- | --- |
| 上游发新版 | 手写升级卡片滞后、有走廊缺口（弱模型带全量卡片答题 -3.07 pp） | 直连官方 `docs/upgrade-guide/` 与 Release Notes，发版即生效 |
| 改完验证一次 | 真宿主冷启动，实测最长 3600 秒超时 | 内存级 Cordis 冒烟 4ms 出结果；需要真宿主证据再加 `--real-smoke` |
| 代码扫描误报 | 朴素正则 12 处命中全是误报 | 四层降噪 + 词边界与包名语义门：**12 → 0 误报**，每条直指 `guideFile:line` |
| 升级后隐性故障 | 肉眼翻日志、手删残留包 | `doctor` 自动取证 `ghostHost`（旧进程）与 `falseGreen`（tsconfig 假绿），`env-heal` 安全移入 `.trash/` |
````

</details>

**依据 3 · 作者声明**：[README.zh-CN.md:282-292](https://github.com/taxueseek/plugin-fast-adapt/blob/a57b8ef55b7442d4ad3afe5cefd7b9bccd7c0cf9/README.zh-CN.md#L282-L292)

作者核对运行和数据边界。

<details>
<summary>查看原文（11行）</summary>

```text
| `references/legacy-migration-sop.md` | 老插件迁移 SOP（官方指南覆盖不到时的对照手册） |
| `references/heuristics.md` | 扫描降噪规则与实测依据 |
| `references/incident-ledger.md` | 事故账本：真实误报/漏报一句话索引，每条指向 `fixtures/` 下的最小复现切片 |
| `references/ci-snippet.md` | 插件仓 CI 门禁模板（冒烟/typecheck 硬门＋体检软门） |

## 安全姿态

- **执行与权限边界**：`quick-smoke` 与 `write-gate` 在**当前 Node 进程内 import 插件入口模块**真跑（没有 `node:vm`、没有 worker 线程、没有子进程），插件权限与运行命令的用户一致。请只对自己写的或审过的代码运行，不要扫描来路不明的目录；需要真隔离验证请使用 `--real-smoke`（在干净 profile 里真装真启）
- `env-doctor`、`code-scan`、`plugin-audit`、`log-doctor`、`seams` 完全只读；`run-log` 默认只读，只有 `sanitize --out <文件>` 会写脱敏结果到指定路径
- `env-heal` 默认 dry-run，真动手也是移动不删除（进 `~/.dsh/.trash/<日期>/`）
- `sync-skill` 显式写下游技能目录，只复制固定技能面（`SKILL.md`/`README*`/`references`/`scripts`/`sub-skills`），`--check`/`--dry-run` 供先确认
```

</details>

#### 缺口

- 未对固定版的误报、端到端时间和采用负担做对照。
  **影响**：不能按作者时间预估实现或真实冷启动。
  **进一步探讨**：用历史已知失败和成功的固定样例验证判据。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
