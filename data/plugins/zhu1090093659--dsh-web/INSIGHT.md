# DSH Web 根聚合载具

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[b750588](https://github.com/zhu1090093659/dsh-web/tree/b75058898bd43fb2be218d300b762624fcd95fea)

<!-- BEGIN META -->
[![GitHub ★ 10,868](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C868&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web)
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

- 已检查：作者 README、包清单、源码路径 package.json、packages/dsh-web-all/cordis.patch.yml、packages/dsh-web-all/package.json、README.md、packages/dsh-web-all/src/shell.ts、packages/dsh-web-all/tsdown.config.ts、packages/dsh-task-board/src/client/user-message-action.tsx、packages/dsh-task-board/src/core/controller.ts、packages/dsh-task-board/src/client/board/NewTaskModal.tsx、packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx、packages/dsh-task-board/package.json、packages/dsh-task-board/tsdown.config.ts、packages/dsh-task-board/src/index.ts、packages/dsh-task-board/src/client/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根安装载具与直接依赖，同源子包用于论证装配能力，不重复归因。
- 下一步：比对锁版本、实际 loader 行及界面动作的用户回执。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.33（[固定提交 b750588](https://github.com/zhu1090093659/dsh-web/tree/b75058898bd43fb2be218d300b762624fcd95fea)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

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
| .md | source | 429 | 34728 | — | — | 794625 |
| .mjs | source | 77 | 19359 | 15712 | 2344 | — |
| .tsx | source | 137 | 35624 | 32292 | 1087 | — |
| .ts | source | 726 | 160601 | 133144 | 13802 | — |
| .js | source | 21 | 6510 | 5470 | 746 | — |
| .ts | test | 604 | 166433 | 135113 | 16612 | — |
| .tsx | test | 109 | 32438 | 25880 | 2988 | — |
| .md | example | 1 | 48 | — | — | 297 |
| .ts | example | 4 | 34 | 22 | 9 | — |
| .mjs | test | 48 | 11974 | 9580 | 1600 | — |
| .cjs | source | 3 | 444 | 322 | 119 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 66](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=66&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 66](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=66&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定 Git 根版本后，怎样验收由同一 DSH profile 装配的 Web 菜单以及底层实际版本，并在某行失效时缩小回退范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 根 Git 清单如何装配实际插件？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要同一 DSH profile 中设置、市场和看板的维护者可由 Git 根清单选取整组加载行。清单让加载器读取子目录内的生成补丁，补丁以独立包名挂载多个实际模块，各模块可携自己的浏览器端，和分别逐个装不同插件相比能统一审阅选择与装配顺序。根本身声明私有并依赖实际发布的聚合包，二者的分发身份和入口不同。 Claude Code、Codex、Kimi Code 和 Antigravity 各有独立行。更换一套 profile 时仍须逐项确认依赖，统一清单不能代替相应外部客户端。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/package.json#L2-L18)

根清单的补丁、文件与聚合依赖。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-web",
  "version": "0.4.33",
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
    "@linxin666/dsh-web-all": "^0.4.33"
  },
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:8-31](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/cordis.patch.yml#L8-L31)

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

**依据 3 · 源码核查**：[packages/dsh-web-all/package.json:2-15](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/package.json#L2-L15)

聚合模块自己的宿主/客户端出口。

<details>
<summary>查看原文（14行）</summary>

```text
  "name": "@linxin666/dsh-web-all",
  "description": "DSH Web UI 全家桶聚合插件：一键安装全部功能插件（task-board / pet / web-ui-settings / skin-center / community-plugins / compat shim）。compat 桥接层已并入本包（src/client），无需独立 compat npm 包。",
  "version": "0.4.33",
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

**依据 4 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:48-66](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/cordis.patch.yml#L48-L66)

分别挂载四种 Agent 适配包。

<details>
<summary>查看原文（19行）</summary>

```text
# from ../dsh-agents-claude-code
- insert:
    - id: web-ui-dsh-agents-claude-code
      name: '@linxin666/dsh-agents-claude-code'

# from ../dsh-agents-codex
- insert:
    - id: web-ui-dsh-agents-codex
      name: '@linxin666/dsh-agents-codex'

# from ../dsh-agents-kimi-code
- insert:
    - id: web-ui-dsh-agents-kimi-code
      name: '@linxin666/dsh-agents-kimi-code'

# from ../dsh-agents-antigravity
- insert:
    - id: web-ui-dsh-agents-antigravity
      name: '@linxin666/dsh-agents-antigravity'
```

</details>

**依据 5 · 源码核查**：[packages/dsh-web-all/package.json:166-179](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/package.json#L166-L179)

工作区依赖按独立包列出。

<details>
<summary>查看原文（14行）</summary>

```text
    "@linxin666/dsh-client-ui-task-board-github": "workspace:*",
    "@linxin666/dsh-client-ui-task-board-team": "workspace:*",
    "@linxin666/dsh-agents": "workspace:*",
    "@linxin666/dsh-agents-claude-code": "workspace:*",
    "@linxin666/dsh-agents-codex": "workspace:*",
    "@linxin666/dsh-agents-kimi-code": "workspace:*",
    "@linxin666/dsh-agents-antigravity": "workspace:*",
    "@linxin666/dsh-remote-bridge": "workspace:*",
    "@linxin666/dsh-task-board-remote": "workspace:*",
    "@linxin666/dsh-ssh": "workspace:*",
    "@linxin666/dsh-client-ui-task-board-ssh": "workspace:*",
    "@linxin666/dsh-liangshen": "workspace:*",
    "@linxin666/dsh-client-ui-skill-explorer": "workspace:*",
    "@linxin666/dsh-usage": "workspace:*",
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

根包 0.4.33 依赖 ^0.4.33 的聚合包，锁文件和安装时解析结果才决定实际版本。聚合模块的 DSH 要求从 0.3.0-rc.4 起，根开发依赖中 Cordis 为 ~4.2.1。工作区源码中使用内部依赖别名，不能把源码固定等同于 npm 各部件版本已经确认。应分别记录加载行、实际解析的包和目标宿主版本，仅选择必要模块做动作验收。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/package.json#L2-L18)

声明允许范围。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-web",
  "version": "0.4.33",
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
    "@linxin666/dsh-web-all": "^0.4.33"
  },
```

</details>

**依据 2 · 源码核查**：[package.json:55-60](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/package.json#L55-L60)

根开发依赖。

```text
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.2.1",
    "@deepseek-ai/dsh-agent": "^0.3.0-rc.4",
    "@deepseek-ai/dsh-api-session-controller": "^0.3.0-rc.4",
    "@deepseek-ai/dsh-brand": "^0.3.0-rc.4",
```

**依据 3 · 源码核查**：[packages/dsh-web-all/package.json:107-115](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/package.json#L107-L115)

聚合包引擎要求。

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.3.0-rc.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
```

**依据 4 · 作者声明**：[README.md:60-60](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/README.md#L60-L60)

作者说明独立包须单独核对。

```text
聚合包 `@linxin666/dsh-web-all` 可一次装齐主要能力，所有模块也支持独立安装。聚合包要求 DSH `>= 0.3.0-rc.4`，各独立包的宿主范围以其 `package.json` 中的 `dsh.engines.dsh` 为准。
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

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:23-31](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/cordis.patch.yml#L23-L31)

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

**依据 2 · 源码核查**：[packages/dsh-web-all/src/shell.ts:185-216](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/src/shell.ts#L185-L216)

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

**依据 3 · 源码核查**：[packages/dsh-web-all/package.json:15-32](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/package.json#L15-L32)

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

**依据 4 · 源码核查**：[packages/dsh-web-all/tsdown.config.ts:6-20](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/tsdown.config.ts#L6-L20)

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

看板和技能面板分别是一条真实模块动作和人与文件交接。可从会话消息进入新建任务草稿，确认预填内容、项目目录和用户确认；只有草稿时不得认定任务已创建或执行。技能列表的删除确认要用可恢复的示例验证，检查取消不会触发后台删除并在提交后独立核对文件及界面缓存。浏览器连接重试和配额展示的验收仍属于各自模块，不因根补丁直挂便证实业务成功。 看板服务只有在开关允许且工具注册表存在时才发布 Agent 工具。因此浏览器能打开面板，仍不足以说明会话内工具已可调用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:28-31](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/cordis.patch.yml#L28-L31)

固定根装配选择真实看板。

```text
# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:93-96](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/cordis.patch.yml#L93-L96)

技能面板所在行。

```text
# from ../dsh-skill-explorer
- insert:
    - id: web-ui-skill-explorer
      name: '@linxin666/dsh-client-ui-skill-explorer'
```

**依据 3 · 源码核查**：[packages/dsh-task-board/src/client/user-message-action.tsx:157-171](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/src/client/user-message-action.tsx#L157-L171)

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

**依据 4 · 源码核查**：[packages/dsh-task-board/src/core/controller.ts:267-280](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/src/core/controller.ts#L267-L280)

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

**依据 5 · 源码核查**：[packages/dsh-task-board/src/client/board/NewTaskModal.tsx:46-64](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/src/client/board/NewTaskModal.tsx#L46-L64)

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

**依据 6 · 源码核查**：[packages/dsh-task-board/src/client/board/NewTaskModal.tsx:258-269](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/src/client/board/NewTaskModal.tsx#L258-L269)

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

**依据 7 · 源码核查**：[packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx:149-174](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx#L149-L174)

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

**依据 8 · 源码核查**：[packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx:255-271](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx#L255-L271)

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

**依据 9 · 源码核查**：[packages/dsh-task-board/package.json:7-17](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/package.json#L7-L17)

看板双端入口。

<details>
<summary>查看原文（11行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
```

</details>

**依据 10 · 源码核查**：[packages/dsh-task-board/tsdown.config.ts:2-14](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/tsdown.config.ts#L2-L14)

共享构建。

<details>
<summary>查看原文（13行）</summary>

```text
 * Standalone build config for the task-board client plugin.
 *
 * Uses the repository's shared client-bundle preset: node-half lib/ plus the browser bundle
 * lib/client.js (closure-factory artifact for the GUI's __ModuleLoader__,
 * CSS Modules inlined with auto-injected <style data-plugin>).
 *
 * Node-half entries point at src (tsdown compiles TS directly), so the build
 * needs no separate tsc emit for runtime artifacts.
 */
import { clientBundle } from '../../shared/tsdown.client.ts'

export default clientBundle('@linxin666/dsh-client-ui-task-board', ['src/index.ts',], {
  libExternal: [
```

</details>

**依据 11 · 源码核查**：[packages/dsh-task-board/src/index.ts:36-36](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/src/index.ts#L36-L36)

宿主依赖。

```text
export const inject = ['systemPrompt', 'typertGateway', 'workspaceRegistry', 'webServer', 'agents', 'commands']
```

**依据 12 · 源码核查**：[packages/dsh-task-board/src/index.ts:352-373](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/src/index.ts#L352-L373)

工具注册取决于开关和注册表。

<details>
<summary>查看原文（22行）</summary>

```text
  // Agent tools: the same Host ledger the browser drives, so any session can
  // list, create, link, run and settle board work. Registration follows the
  // master switch (a disabled board answers no tool call), and the mount
  // effect below owns the disposers. Provider tools register through the
  // extension registry, which follows the same gate and rebinds when the tool
  // registry appears late.
  let disposeTools: (() => void) | undefined
  const setToolsEnabled = (active: boolean): void => {
    if (!active) {
      disposeTools?.()
      disposeTools = undefined
      return
    }
    host.extensions.setToolRegistry(() => resolveToolRegistry(ctx))
    if (disposeTools !== undefined) return
    const registry = resolveToolRegistry(ctx)
    if (registry === undefined) return
    const disposers = buildTaskBoardTools(host).map(tool => registry.register(tool))
    disposeTools = () => {
      for (const dispose of disposers.splice(0)) dispose()
    }
  }
```

</details>

**依据 13 · 源码核查**：[packages/dsh-task-board/src/client/index.ts:299-310](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-task-board/src/client/index.ts#L299-L310)

注册面板和消息动作。

<details>
<summary>查看原文（12行）</summary>

```text
    try {
      disposers.push(registerTaskBoardPanel(ctx, controller))
      disposers.push(registerTaskBoardSessionActivity(ctx, controller))
      disposers.push(registerUserMessageTaskAction(ctx, controller, (sessionId) => {
        const cwd = sessions.list.getSnapshot().byId[sessionId as never]?.cwd
        if (cwd === undefined || cwd === '') return undefined
        return workspaces.list.getSnapshot().items.find(item => item.path === cwd)?.workspaceId
      }))
      const layoutFace = ctx.get('layout') as { panelInfo?: { subscribe(listener: () => void): () => void; getSnapshot(): { activePanelId: unknown } } } | undefined
      if (layoutFace?.panelInfo !== undefined) {
        const sync = (): void => {
          const active = layoutFace.panelInfo!.getSnapshot().activePanelId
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

先让维护者保留原配置；在新 profile 记录根 Git SHA、锁解析版本与以实际包名指向的 loader 行。选择两项必要操作，比如独立检查设置和新建草稿，分别记录界面、调用和产物。若只需单项或者组合无法清楚定位失败，从独立插件安装或原 profile 恢复。待验证改进是把当前 loader 行、实际 resolved version、退役/兼容壳及一次有效业务回执并列，检验能否减少故障误归因。 首次核对安装与锁，持续投入是逐包跟进升级，恢复时须确认原配置不再加载新行。每次按通过两项验收所需的维护时间和安装空间计量，外部模型费用另计。以同一组故障比较单看日志和并列展示的误归因率与恢复工时，若错误不降或工时更长则放弃。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:8-31](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-web-all/cordis.patch.yml#L8-L31)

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

**依据 2 · 作者声明**：[README.md:60-60](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/README.md#L60-L60)

单包是独立安装退路。

```text
聚合包 `@linxin666/dsh-web-all` 可一次装齐主要能力，所有模块也支持独立安装。聚合包要求 DSH `>= 0.3.0-rc.4`，各独立包的宿主范围以其 `package.json` 中的 `dsh.engines.dsh` 为准。
```

#### 缺口

- 没有预检或回退实测。
  **影响**：不能声称能减少排障时间。
  **进一步探讨**：与纯日志排障做同项操作对照。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
