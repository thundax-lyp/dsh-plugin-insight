# DSH Web 根聚合载具

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18)

<!-- BEGIN META -->
[![GitHub ★ 10,748](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C748&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web)
<!-- END META -->

> **功能**：通过 Git 根清单为 DeepSeek Harness 装配 Web 界面组件和兼容层。

> **亮点**：[Q01](#research-q01) 可从一个 Git 清单审阅兼容层与各业务插件实际挂载。

> **主要限制**：[Q02](#research-q02) 固定清单不锁定真实依赖解析；[Q03](#research-q03) 壳的状态范围有限。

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
  - [Q01 · 根 Git 清单如何装配实际插件？](#detail-section-11)
  - [Q02 · 为什么固定 Git 提交还需核对安装解析？](#detail-section-12)
  - [Q03 · 旧壳故障账本能覆盖直挂行吗？](#detail-section-13)
  - [Q04 · 部署时选择哪些业务动作验证真实能力？](#detail-section-14)
  - [Q05 · 怎样预检部分装配并保证可以退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：为同一 DSH Web profile 配置常用业务入口的维护人员。

按需分别配置各插件并为每一个维护锁和启停。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 聚合装配 | 集中审阅加载行 | 依赖真实解析 |
| 旧壳诊断 | 核对嵌套异常 | 不覆盖所有直挂行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与依赖解析 | 必要 | 装载组件行 | 转到已知独立包 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 预检 | 维护者检查包、解析与行 | 逐项能回查 |
| 回读 | 用户做两项动作 | 失败保留原配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 隔离配置和依赖 | 人工验收并准备回退 | 实际用时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 装配 | 固定根载具和业务行 | 部署稳定性 |

> **思考**：[Q02](#research-q02) 固定清单不锁定真实依赖解析；[Q03](#research-q03) 壳的状态范围有限。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 可从一个 Git 清单审阅兼容层与各业务插件实际挂载。

[Q03](#research-q03) 兼容壳记录自己的嵌套失败，直挂行另查宿主。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 固定清单不锁定真实依赖解析；[Q03](#research-q03) 壳的状态范围有限。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 从两条用户动作验收，原 profile 保留作退路。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持根清单、直挂业务行、旧壳诊断和新版开发依赖；真实安装与用户操作未执行。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx、packages/dsh-task-board/src/client/board/NewTaskModal.tsx、packages/dsh-task-board/src/client/user-message-action.tsx、packages/dsh-task-board/src/core/controller.ts、packages/dsh-web-all/cordis.patch.yml、packages/dsh-web-all/package.json、packages/dsh-web-all/src/shell.ts、packages/dsh-web-all/tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根安装载具与直接依赖，同源子包用于论证装配能力，不重复归因。
- 下一步：比对锁版本、实际 loader 行及界面动作的用户回执。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.23（[固定提交 3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 验证并列显示实际加载行、解析版本和业务回执能否减少错误归因。

比对锁版本、实际 loader 行及界面动作的用户回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1427 | 82549 | — | — | 1914597 |
| .mjs | source | 74 | 17233 | 13563 | 2460 | — |
| .tsx | source | 140 | 31928 | 28394 | 1475 | — |
| .ts | source | 753 | 137638 | 109941 | 14987 | — |
| .js | source | 39 | 23194 | 20107 | 3080 | — |
| .ts | test | 471 | 116121 | 91076 | 13376 | — |
| .tsx | test | 93 | 22853 | 17621 | 2303 | — |
| .md | example | 1 | 48 | — | — | 297 |
| .ts | example | 4 | 34 | 22 | 9 | — |
| .mjs | test | 46 | 11609 | 9224 | 1613 | — |
| .cjs | source | 3 | 436 | 315 | 119 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 84](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=84&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 84](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=84&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定 Git 根版本后，怎样验收由同一 DSH profile 装配的 Web 菜单以及底层实际版本，并在某行失效时缩小回退范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 根 Git 清单如何装配实际插件？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要同一 DSH profile 中设置、市场和看板的维护者可由 Git 根清单选取整组加载行。清单让加载器读取子目录内的生成补丁，补丁以独立包名挂载多个实际模块，各模块可携自己的浏览器端，和分别逐个装不同插件相比能统一审阅选择与装配顺序。根本身声明私有并依赖实际发布的聚合包，二者的分发身份和入口不同。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/package.json#L2-L18)

根清单的补丁、文件与聚合依赖。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-web",
  "version": "0.4.23",
  "private": true,
  "description": "DeepSeek Harness Web GUI 插件全家桶。皮肤、宠物与社区插件索引已拆分为独立仓库（dsh-skins / dsh-pet / dsh-community-plugins），本仓通过 npm 包内置它们。",
  "dsh": {
    "bundle": {
      "patch": "./packages/dsh-web-all/cordis.patch.yml"
    }
  },
  "files": [
    "package.json",
    "packages/dsh-web-all/cordis.patch.yml",
    "locale"
  ],
  "dependencies": {
    "@linxin666/dsh-web-all": "^0.4.23"
  },
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:8-31](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L8-L31)

各业务行直挂真实包。

<details>
<summary>查看原文（24行）</summary>

```text
# from self
- insert:
    - id: web-ui-compat
      name: '@linxin666/dsh-web-all'

# from ../dsh-web-settings
- insert:
    - id: web-ui-settings
      name: '@linxin666/dsh-client-ui-web-ui-settings'

# from ../dsh-plugin-manager
- insert:
    - id: web-ui-plugin-manager
      name: '@linxin666/dsh-client-ui-plugin-manager'

# from ../dsh-market
- insert:
    - id: web-ui-market
      name: '@linxin666/dsh-client-ui-market'

# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/package.json:2-15](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/package.json#L2-L15)

聚合模块自己的宿主/客户端出口。

<details>
<summary>查看原文（14行）</summary>

```text
  "name": "@linxin666/dsh-web-all",
  "description": "DSH Web UI 全家桶聚合插件：一键安装全部功能插件（task-board / pet / web-ui-settings / skin-center / community-plugins / compat shim）。compat 桥接层已并入本包（src/client），无需独立 compat npm 包。",
  "version": "0.4.23",
  "icon": "icon.svg",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./shell": "./lib/shell.js",
    "./degraded": "./lib/degraded.js",
    "./locale/en.json": "./locale/en.json",
    "./locale/zh.json": "./locale/zh.json",
    "./package.json": "./package.json",
```

</details>

#### 缺口

- 未观察实际装载根 Git 载具。
  **影响**：不能确定目标发行宿主对依赖解析完全兼容。
  **进一步探讨**：独立 profile 核对各加载行和实际模块。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么固定 Git 提交还需核对安装解析？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

根固定源码把聚合 npm 依赖写为允许范围，依赖可能随 lock 与解析环境变化。根包为 0.4.23，声明开发 SDK 为 DSH 0.2.3-alpha.4 与 Cordis 4.2.0-alpha.3。开发侧声明不能替代对真实部署版本、包位置及平台功能的检查。作者提到依赖隔离可能导致顶层找不到组件。控制代价的方式是核对锁和原 profile，首测两条必要功能，再选是否扩大全部模块。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:52-74](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/package.json#L52-L74)

根开发 SDK 与 Cordis 版本。

<details>
<summary>查看原文（23行）</summary>

```text
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.2.0-alpha.3",
    "@deepseek-ai/dsh-agent": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-api-session-controller": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-brand": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-error": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-launch-environment": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-llm": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-plugin-market-index": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-sandbox": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-scope": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-session": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-settings": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-subagent": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-timeout": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-tools": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-typert-protocol": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-util-crypto": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-util-time": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-util-values": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-web-frontend": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-workspace": "^0.2.3-alpha.4",
    "@deepseek-ai/schemastery": "~3.20.0-alpha.3",
```

</details>

**依据 2 · 源码核查**：[package.json:11-18](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/package.json#L11-L18)

实际发布依赖使用范围。

```text
  "files": [
    "package.json",
    "packages/dsh-web-all/cordis.patch.yml",
    "locale"
  ],
  "dependencies": {
    "@linxin666/dsh-web-all": "^0.4.23"
  },
```

**依据 3 · 作者声明**：[README.md:345-352](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/README.md#L345-L352)

作者说明依赖布局及构建脚本影响。

```text
<details>
<summary><strong>展开查看常见安装与构建排障方案</strong></summary>

<br>

> **pnpm 严格依赖隔离导致模块找不到**：pnpm 的 isolated 模式默认仅将聚合包放置在顶层，部分子包可能被嵌套收敛，导致 `dsh web` 启动时报错 `Cannot find package '@linxin666/dsh-...'`。若遇到此情况，可在 profile 目录的 `pnpm-workspace.yaml` 中添加配置 `nodeLinker: hoisted`（或 `public-hoist-pattern: ['@linxin666/*']`）后重新安装。

> **构建脚本被拦截 (ERR_PNPM_IGNORED_BUILDS)**：这三项审批必须在首次 add 之前就位。正确顺序是重置 profile（官方 `--from-default-profile web`）或换新 profile，在 `<profile>/pnpm-workspace.yaml` 里把三项写成映射，再执行 add：
```

#### 缺口

- 没有固定版本装配、实际解析、用时与退出测量。
  **影响**：维护负担和兼容不能从目录自动推出。
  **进一步探讨**：在不含真实工作数据的配置核对失败恢复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 旧壳故障账本能覆盖直挂行吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

不会由同一机制自动覆盖。生成补丁以真实包名直挂任务看板等插件；历史壳会监听自己嵌套的模块并把延迟失败写进账本，和每一条 loader 行实际启停分工。退役子路径仍可能出现在聚合包导出，不能当成有功能入口。公开发布产物是否与这套构建、动态装载和故障记录相符，仍需对照目标宿主中解析到的制品。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:23-31](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L23-L31)

当前核心业务真实直挂。

```text
# from ../dsh-market
- insert:
    - id: web-ui-market
      name: '@linxin666/dsh-client-ui-market'

# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/shell.ts:185-216](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/src/shell.ts#L185-L216)

嵌套 fiber 的迟发异常检测。

<details>
<summary>查看原文（32行）</summary>

```text
function isNestedFiber(watched: NestedFiber, fiber: unknown): boolean {
  return watched === fiber || Object.getPrototypeOf(watched as object) === fiber
}

/**
 * The fiber, when it can be watched for a start failure that lands LATE.
 *
 * Awaiting the fiber covers the failures that settle while the mount is still
 * in flight. It does NOT cover the shape every real family plugin has: a plugin
 * that declares injected services is created PENDING, so `ctx.plugin()` returns
 * while the plugin body has not run at all — and the promise it returns resolves
 * then. When the injected service finally appears, cordis runs the body, the
 * body throws (the task board's ledger lock: issue #1730/#1850), the fiber goes
 * FAILED — and the shell, having already watched a promise that resolved, hears
 * nothing. The row then keeps its UI entry while `/api/dsh-web-all/degraded`
 * answers an empty ledger, which is exactly the report this covers.
 *
 * So the fiber itself is watched: `fiber.await()` resolves once the fiber
 * settles and rethrows its startup error, whenever that happens. It is only
 * ever consulted on a lifecycle transition, so it adds no polling, and it
 * resolves (rather than throws) for a fiber still waiting for its services, so
 * a healthy row is never recorded as degraded.
 * @param fiber - the nested plugin fiber as `ctx.plugin()` returned it.
 * @returns the watchable face of that fiber, or undefined for a test double.
 */
function watchable(fiber: unknown): NestedFiber | undefined {
  const candidate = fiber as { await?: unknown } | undefined
  return candidate !== null && typeof candidate?.await === 'function' ? candidate as NestedFiber : undefined
}

function recordDeferredStartFailure(spec: string, fiber: NestedFiber): void {
  void fiber.await().catch(error => recordDegraded(spec, 'start', error))
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/package.json:15-32](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/package.json#L15-L32)

多个历史子路径指向兼容壳。

<details>
<summary>查看原文（18行）</summary>

```text
    "./package.json": "./package.json",
    "./community-plugins": "./lib/shells/shell.js",
    "./git-graph": "./lib/shells/shell.js",
    "./plugin-manager": "./lib/shells/shell.js",
    "./skill-explorer": "./lib/shells/shell.js",
    "./preset-center": "./lib/shells/shell.js",
    "./liangshen": "./lib/shells/shell.js",
    "./market": "./lib/shells/shell.js",
    "./pet": "./lib/shells/shell.js",
    "./session-archive": "./lib/shells/shell.js",
    "./settings": "./lib/shells/shell.js",
    "./ssh": "./lib/shells/shell.js",
    "./task-board": "./lib/shells/shell.js",
    "./usage": "./lib/shells/shell.js",
    "./skin-center": "./lib/shells/shell.js",
    "./update": "./lib/shells/shell.js",
    "./task-board-github": "./lib/shells/shell.js",
    "./win-bash": "./lib/shells/shell.js",
```

</details>

**依据 4 · 源码核查**：[packages/dsh-web-all/tsdown.config.ts:6-20](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/tsdown.config.ts#L6-L20)

壳与预期发布产物映射。

<details>
<summary>查看原文（15行）</summary>

```text
      name: '@linxin666/dsh-web-all/shell',
      // Object entries pin the output paths: the shells re-export must land
      // exactly at lib/shells/shell.js (the exports map and the scanner
      // marker both depend on that location).
      entry: { shell: 'src/shell.ts', degraded: 'src/degraded.ts', 'shells/shell': 'src/shells/shell.ts' },
      outDir: 'lib',
      format: ['esm'],
      platform: 'node',
      target: 'es2024',
      fixedExtension: false,
      dts: false,
      clean: false,
      sourcemap: true,
      external: ['@deepseek-ai/cordis'],
      copy: [{ from: 'src/shells/package.json', to: 'lib/shells' }],
```

</details>

#### 缺口

- 没有故意失败和制品对照。
  **影响**：空账本不能证明全部行可用。
  **进一步探讨**：查宿主启动日志并核对具体直挂模块。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 部署时选择哪些业务动作验证真实能力？

**研究主题**：工程质量与复用、功能与机制

#### 完整回答

看板和技能面板分别是一条真实模块动作和人与文件交接。可从会话消息进入新建任务草稿，确认预填内容、项目目录和用户确认；只有草稿时不得认定任务已创建或执行。技能列表的删除确认要用可恢复的示例验证，检查取消不会触发后台删除并在提交后独立核对文件及界面缓存。浏览器连接重试和配额展示的验收仍属于各自模块，不因根补丁直挂便证实业务成功。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:28-31](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L28-L31)

固定根装配选择真实看板。

```text
# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:73-76](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L73-L76)

根装配选择实际 Skill Explorer 包。

```text
# from ../dsh-skill-explorer
- insert:
    - id: web-ui-skill-explorer
      name: '@linxin666/dsh-client-ui-skill-explorer'
```

**依据 3 · 源码核查**：[packages/dsh-task-board/src/client/user-message-action.tsx:157-171](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/user-message-action.tsx#L157-L171)

当前消息的文字和工作区用于发起草稿。

<details>
<summary>查看原文（15行）</summary>

```text
    if (text === '') return null
    const label = t('chat.turnIntoTask')
    return createElement(
      'button',
      {
        type: 'button',
        className: css.chatUserAction,
        'aria-label': label,
        title: label,
        'data-dsh-taskboard-action': 'turn-into-task',
        onClick: () => {
          const workspaceId = resolveSessionWorkspaceId(resolveWorkspaceId, sessionId)
          controller.openNewTaskWithDraft(draftFromUserMessage(text, workspaceId))
        },
      },
```

</details>

**依据 4 · 源码核查**：[packages/dsh-task-board/src/core/controller.ts:267-280](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/core/controller.ts#L267-L280)

暂存草稿和一次性取用，不代表已经建卡。

<details>
<summary>查看原文（14行）</summary>

```text
  openNewTaskWithDraft(draft: ComposeTaskDraft): void {
    this.pendingComposeDraft = draft
    if (!this.boardOpen) {
      this.openBoard()
      return
    }
    this.notify()
  }

  consumeComposeDraft(): ComposeTaskDraft | undefined {
    const draft = this.pendingComposeDraft
    this.pendingComposeDraft = undefined
    return draft
  }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-task-board/src/client/board/NewTaskModal.tsx:46-64](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/NewTaskModal.tsx#L46-L64)

预填标题、提示与工作区。

<details>
<summary>查看原文（19行）</summary>

```text
export function NewTaskModal({ controller, onClose, initialTask, initialDraft, defaultWorkspaceId, onDuplicateSuccess, parentTask, phase }: NewTaskModalProps) {
  const isDuplicate = initialTask !== undefined
  const [title, setTitle] = useState(initialTask?.title ?? initialDraft?.title ?? '')
  const [description, setDescription] = useState(initialTask?.description ?? initialDraft?.description ?? '')
  const [prompt, setPrompt] = useState(initialTask?.prompt ?? initialDraft?.prompt ?? '')
  const [seed] = useState(() => {
    const source: CardTargetSource | undefined = parentTask !== undefined
      ? { kind: 'parent', task: parentTask }
      : initialTask !== undefined ? { kind: 'duplicate', task: initialTask } : undefined
    return resolveCardTargets(controller.getSnapshot().host?.cardDefaults, source)
  })
  // A subtask starts from its parent's execution contract (issue: subtask
  // inheritance); each picker below still overrides it for this card. The
  // permission stays UNSET unless a default supplies one: leaving it empty is
  // what makes the Host inherit the parent's binding together with its human
  // confirmation, while picking a value pins this card's own binding and
  // re-arms the gate. A parent's permission never travels here at all.
  const [workspaceId, setWorkspaceId] = useState(initialTask?.workspaceId ?? parentTask?.workspaceId ?? initialDraft?.workspaceId ?? defaultWorkspaceId ?? '')
  const [mode, setMode] = useState(seed.mode)
```

</details>

**依据 6 · 源码核查**：[packages/dsh-task-board/src/client/board/NewTaskModal.tsx:258-269](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/NewTaskModal.tsx#L258-L269)

提交后发实际建卡请求。

<details>
<summary>查看原文（12行）</summary>

```text
    const task = await controller.createTaskConfirmed({
      title,
      description,
      prompt,
      ...(parentTask === undefined ? {} : { parentId: parentTask.id }),
      freeze,
      handover,
      ...(workspaceId === '' ? {} : { workspaceId }),
      ...(mode === '' ? {} : { mode }),
      ...(permission === '' ? {} : { permission: permission as TaskPermission }),
      ...(model === '' ? {} : { model }),
      ...(reasoningEffort === '' ? {} : { reasoningEffort }),
```

</details>

**依据 7 · 源码核查**：[packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx:149-174](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx#L149-L174)

取消只修改界面状态，确认后才调用删除。

<details>
<summary>查看原文（26行）</summary>

```text
    setError(undefined)
    setConfirmingDelete(true)
  }

  const cancelDelete = (): void => {
    if (busyRef.current) return
    setConfirmingDelete(false)
  }

  const remove = async (): Promise<void> => {
    const path = skill.path
    if (path === undefined) return
    if (busyRef.current) return
    busyRef.current = true
    setBusy(true)
    setError(undefined)
    try {
      await api.remove(skill.name, path)
      setConfirmingDelete(false)
      onChanged()
    } catch (err) {
      setError(tt('list.deleteFailed', { error: err instanceof Error ? err.message : String(err) }))
    } finally {
      busyRef.current = false
      setBusy(false)
    }
```

</details>

**依据 8 · 源码核查**：[packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx:255-271](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx#L255-L271)

实际确认和取消按钮。

<details>
<summary>查看原文（17行）</summary>

```text
        {canDelete && !confirmingDelete && (
          <button type="button" className={`${css.linkButton} ${css.deleteButton}`} data-danger="" disabled={busy} onClick={requestDelete}>
            {tt('list.delete')}
          </button>
        )}
      </header>
      {canDelete && confirmingDelete && (
        <div className={css.deleteConfirm} role="alert">
          <span className={css.deleteConfirmText}>{tt('list.deleteConfirm', { name: skill.name })}</span>
          <span className={css.deleteConfirmActions}>
            <button ref={cancelDeleteRef} type="button" className={css.linkButton} disabled={busy} onClick={cancelDelete}>
              {tt('list.deleteCancel')}
            </button>
            <button type="button" className={css.linkButton} data-danger="" disabled={busy} onClick={() => { void remove() }}>
              {tt('list.deleteConfirmAction')}
            </button>
          </span>
```

</details>

#### 缺口

- 本题确认根选择范围，未执行子包的业务动作。
  **影响**：不能证明看板预填和技能删除可在目标 profile 运作。
  **进一步探讨**：同步读取实际包、界面和信号后再对照执行结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样预检部分装配并保证可以退出？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先让维护者保留原配置；在新 profile 记录根 Git SHA、锁解析版本与以实际包名指向的 loader 行。选择两项必要操作，比如独立检查设置和新建草稿，分别记录界面、调用和产物。若只需单项或者组合无法清楚定位失败，从独立插件安装或原 profile 恢复。待验证改进是把当前 loader 行、实际 resolved version、退役/兼容壳及一次有效业务回执并列，检验能否减少故障误归因。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:8-31](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L8-L31)

可从配置行建立核对清单。

<details>
<summary>查看原文（24行）</summary>

```text
# from self
- insert:
    - id: web-ui-compat
      name: '@linxin666/dsh-web-all'

# from ../dsh-web-settings
- insert:
    - id: web-ui-settings
      name: '@linxin666/dsh-client-ui-web-ui-settings'

# from ../dsh-plugin-manager
- insert:
    - id: web-ui-plugin-manager
      name: '@linxin666/dsh-client-ui-plugin-manager'

# from ../dsh-market
- insert:
    - id: web-ui-market
      name: '@linxin666/dsh-client-ui-market'

# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

</details>

**依据 2 · 作者声明**：[README.md:254-268](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/README.md#L254-L268)

作者区分本地 link 与线上依赖回退。

<details>
<summary>查看原文（15行）</summary>

````text
cd dsh-web

# 2. 安装项目依赖（自动对齐宿主 @deepseek-ai SDK 软链）并构建全包
pnpm run deps:install
pnpm build

# 3. 将本地包软链挂载至 web profile（建议先链接所有子包再注册聚合包）
node scripts/link-profile.mjs
dsh plugin --profile web add link:$(pwd)/packages/dsh-web-all

# 4. 重新启动 dsh web 服务
dsh web
```

> 提示：profile 目录未配置为 pnpm workspace，聚合包内部的 `workspace:*` 依赖在解析时会尝试回退拉取 npm 线上版本。若线上包存在版本差异，请先运行 `node scripts/link-profile.mjs` 确保全部子包均指向本地构建产物。
````

</details>

#### 缺口

- 没有预检或回退实测。
  **影响**：不能声称能减少排障时间。
  **进一步探讨**：与纯日志排障做同项操作对照。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
