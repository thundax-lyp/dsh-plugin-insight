# DSH Web 根聚合载具

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[650a47c](https://github.com/zhu1090093659/dsh-web/tree/650a47c33279ffd2aeacca6541ea4bd549ad4e2c)

<!-- BEGIN META -->
[![GitHub ★ 10,702](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C702&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web)
<!-- END META -->

> **功能**：通过 Git 根清单为 DeepSeek Harness 装配 Web 界面组件和兼容层。

> **亮点**：[Q01](#research-q01) 体现一个 Git 清单可以审阅兼容层和各业务插件的装配，而子包保有各自浏览器入口。[Q02](#research-q02) 的平台与服务依赖仍可具体检查。

> **主要限制**：[Q02](#research-q02) 的固定源码与可变依赖解析会产生不同结果。[Q03](#research-q03) 的兼容壳诊断也不覆盖新版所有直挂项。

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
  - [Q01 · 根 Git 和 npm 聚合包各提供什么？](#detail-section-11)
  - [Q02 · 固定根清单后为什么还要核对解析和启停？](#detail-section-12)
  - [Q03 · 退役行、直接挂载和兼容壳诊断该怎么看？](#detail-section-13)
  - [Q04 · 如何带着上一轮三个子包结论验收当前装配？](#detail-section-14)
  - [Q05 · 小范围装配预检要怎样验证部分挂载和退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的对象是需要同一 DSH Web profile 提供设置、市场和任务看板入口的维护人员。

直接安装 npm 聚合包可取得同一类组合；独立装组件的改动范围更小，但多项能力需逐个选包与管理。本对象的增量是可审阅的根装配入口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聚合装配 | 在一个配置选择多组件 | 固定补丁和锁版本分别核对 |
| 兼容层 | 提供部分插件需要的 DOM 标记 | 依赖 Web 外壳，子包界面独立 |
| 兼容诊断 | 核对旧壳负责编排的失败 | 依赖本机诊断，不覆盖所有独立组件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 和 Loader | 必需 | 解析根装配及客户端 | 行或客户端不生效 |
| npm 依赖布局 | 必需 | 解析各真实子包 | 可能部分挂载 |
| Task Board 及 SSH 服务 | 仅 SSH 提供方 | 登记远端看板扩展 | 扩展等待服务 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者保留原配置并选单一入口 | 固定根与解析版本 |
| 加载 | 宿主读取装配与实际组件 | 逐项核对开关和有效行 |
| 核对 | 用户操作独立设置和看板 | 出现差异则恢复旧 profile |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 包下载和依赖缓存 | 核对审批、包和宿主 | 时间无实测 |
| 持续 | 组件各自依赖和资源 | 复核版本、开关和退役 | 独立运营成本未知 |
| 失败恢复 | 额外重装空间不明 | 核对部分挂载并恢复配置 | 持久数据回退时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 装配 | 兼容层和多条直挂真实包 | 真实 profile 的结果等价 |
| 维护 | 旧壳对它管理的故障记录降级 | 全部直挂组件的故障覆盖 |
| 预检 | 可从静态补丁核对版本和开关 | 能否减少运维时间 |

> **思考**：[Q02](#research-q02) 的固定源码与可变依赖解析会产生不同结果。[Q03](#research-q03) 的兼容壳诊断也不覆盖新版所有直挂项。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 体现一个 Git 清单可以审阅兼容层和各业务插件的装配，而子包保有各自浏览器入口。[Q02](#research-q02) 的平台与服务依赖仍可具体检查。

[Q02](#research-q02) 将成组声明与服务接线分开，[Q03](#research-q03) 提供旧壳边界，[Q04](#research-q04) 标明代表子包独立的失败和状态语义。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的固定源码与可变依赖解析会产生不同结果。[Q03](#research-q03) 的兼容壳诊断也不覆盖新版所有直挂项。

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离 profile 按 [Q05](#research-q05) 核对两项真实操作及退出。若单独对子包就能完成任务，应从其部署和证据开始。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码已确认根装配、子包与旧壳边界；可用性、真实故障和预检收益未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、packages/dsh-browser-view/src/host/service.ts、packages/dsh-skill-explorer/src/routes.ts、packages/dsh-task-board-ssh/src/index.ts、packages/dsh-usage/src/core/adapters.ts、packages/dsh-web-all/aggregate.yml、packages/dsh-web-all/cordis.patch.yml、packages/dsh-web-all/package.json、packages/dsh-web-all/src/client/index.ts、packages/dsh-web-all/src/retired-plugins.generated.ts、packages/dsh-web-all/src/shell.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：研究根 Git 装配与代表性真实子包入口，未继承这些子包的正式结论或运行热度。
- 下一步：检查真实解析版本、Loader 行和用户动作后才可判断组合试用。退役、宿主授权及退出在隔离 profile 核对。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.22（[固定提交 650a47c](https://github.com/zhu1090093659/dsh-web/tree/650a47c33279ffd2aeacca6541ea4bd549ad4e2c)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出安装前对照目标 profile 的加载行、锁中版本和退役映射；若仍漏半挂载或未减少排障链路则否定效果。

检查真实解析版本、Loader 行和用户动作后才可判断组合试用。退役、宿主授权及退出在隔离 profile 核对。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1420 | 82168 | — | — | 1904490 |
| .mjs | source | 74 | 19542 | 13491 | 4845 | — |
| .tsx | source | 136 | 36629 | 27483 | 7359 | — |
| .ts | source | 749 | 173149 | 106443 | 55862 | — |
| .js | source | 36 | 22067 | 18005 | 4028 | — |
| .ts | test | 466 | 124489 | 89683 | 23622 | — |
| .tsx | test | 91 | 24202 | 17302 | 4195 | — |
| .md | example | 1 | 48 | — | — | 297 |
| .ts | example | 4 | 52 | 22 | 27 | — |
| .mjs | test | 46 | 11826 | 9225 | 1829 | — |
| .cjs | source | 3 | 436 | 315 | 119 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 102](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=102&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 101](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=101&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 DSH Web 的维护者能否用固定根清单获得可核对的一组界面组件，新版本的组合、诊断和退出条件是什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 根 Git 和 npm 聚合包各提供什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

旧 root 0.4.18 至当前 0.4.22 的实质是更新组合，根私有字段并不消除显式 DSH 装配。它只提供清单、补丁与语言资源；根补丁把兼容层、设置、市场、看板等行交给 Loader。设置与看板有独立包入口，兼容半侧只适配宿主 DOM，家族插件各自提供浏览器入口。对于需要同一 profile 中多项界面能力的维护者，采用根 bundle 将手工枚举改为一次拿到可审阅的组合；若只用任务看板，单包能缩小差异和故障面。文档声称 Git 和 npm 等效并提醒择一，是否真的等效仍要核对解析版本、实际挂载行和一项操作。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/package.json#L2-L18)

根为私有 Git 装配入口，显式声明聚合补丁并依赖发布包。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-web",
  "version": "0.4.22",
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
    "@linxin666/dsh-web-all": "^0.4.22"
  },
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:8-31](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/cordis.patch.yml#L8-L31)

兼容垫片挂载发布的聚合包，其他命名空间行挂真实包。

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

**依据 3 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:560-585](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/src/client/index.ts#L560-L585)

聚合包客户端只装兼容层，不内联各组件。

<details>
<summary>查看原文（26行）</summary>

```text
export function apply(ctx: Context): void {
  // This half is the compat layer only. Every family plugin mounts through its
  // own loader row and brings its own browser half, so nothing is imported or
  // mounted here: the bundle used to carry an inlined copy of all 13 family
  // clients, which made the page download and evaluate 2.9 MB before any
  // family surface could render (issue #1901).
  ctx.effect(() => {
    const responsiveStyle = ensureResponsiveStyle()
    const bootShield = installBootShield()
    applyShims()
    let removeMobileDismiss = (): void => {}
    let dismissFrame: HTMLElement | null = null
    let resolvedFrame: HTMLElement | null = null
    const ensureMobileDismiss = (): void => {
      // The frame element is stable for the page lifetime; re-query only when
      // the cached one is gone. A document.querySelector per mutation batch
      // was paid for every streaming commit even though the answer never
      // changed.
      if (resolvedFrame !== null && !resolvedFrame.isConnected) resolvedFrame = null
      const frame = resolvedFrame ?? document.querySelector<HTMLElement>('[data-dsh-frame]')
      resolvedFrame = frame
      if (frame === null) return
      bootShield.dismiss()
      if (frame === dismissFrame) return
      removeMobileDismiss()
      removeMobileDismiss = installMobileSidebarDismiss(frame)
```

</details>

**依据 4 · 作者声明**：[README.md:236-245](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/README.md#L236-L245)

作者声明 Git 装配方式和重复安装的冲突条件。

<details>
<summary>查看原文（10行）</summary>

````text
### 从 GitHub 仓库直接安装

仓库根目录声明了标准 `dsh.bundle` 装配清单，支持直接通过仓库地址安装，无需手动克隆代码与构建：

```sh
dsh plugin --profile web add github:zhu1090093659/dsh-web
# 或使用完整 git 地址：dsh plugin --profile web add git+https://github.com/zhu1090093659/dsh-web.git
```

该方式与直接从 npm 安装聚合包效果等价，二者择其一即可。请勿同时通过两种方式安装，以免出现 entry id 冲突。
````

</details>

#### 缺口

- 同一宿主两种入口未实装对照
  **影响**：不能由作者陈述断言安装行为一致
  **进一步探讨**：以同一版本和隔离 profile 分别核对实际组件解析及操作结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 固定根清单后为什么还要核对解析和启停？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

固定 Git 提交固定根补丁字节，不固定根声明的 ^0.4.22 npm 解析。发布聚合包还包含工作区依赖和多个外部版本范围，固定源码的开发依赖与实际宿主不是一个层次。当前聚合 peer 声明 dsh 至少 0.2.3-alpha.3；作者指出 pnpm 的隔离依赖和构建批准会影响模块挂载。补丁继续按操作系统配置 Win Bash，SSH 及 Skill Explorer 默认关闭。本轮新增 Task Board SSH 提供方行和依赖，接线等待 taskBoard 与 dshSsh 两个服务，因此新增行不保证在默认 profile 自动可用。两个都能解析时由扩展向看板登记提供方，并随 effect 清理。部署必须同时核查依赖、启用设置和后续功能结果。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/package.json#L2-L18)

根为私有 Git 装配入口，显式声明聚合补丁并依赖发布包。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-web",
  "version": "0.4.22",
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
    "@linxin666/dsh-web-all": "^0.4.22"
  },
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/package.json:126-128](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/package.json#L126-L128)

发布聚合包声明宿主下限。

```text
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.3-alpha.3"
  },
```

**依据 3 · 源码核查**：[packages/dsh-web-all/package.json:162-185](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/package.json#L162-L185)

发布子包组合包含工作区依赖与外部版本范围。

<details>
<summary>查看原文（24行）</summary>

```text
  "dependencies": {
    "@linxin666/dsh-client-ui-plugin-manager": "workspace:*",
    "@linxin666/dsh-client-ui-market": "workspace:*",
    "@linxin666/dsh-client-ui-task-board": "workspace:*",
    "@linxin666/dsh-client-ui-task-board-github": "workspace:*",
    "@linxin666/dsh-client-ui-task-board-team": "workspace:*",
    "@linxin666/dsh-agents": "workspace:*",
    "@linxin666/dsh-remote-bridge": "workspace:*",
    "@linxin666/dsh-task-board-remote": "workspace:*",
    "@linxin666/dsh-ssh": "workspace:*",
    "@linxin666/dsh-client-ui-task-board-ssh": "workspace:*",
    "@linxin666/dsh-liangshen": "workspace:*",
    "@linxin666/dsh-client-ui-skill-explorer": "workspace:*",
    "@linxin666/dsh-usage": "workspace:*",
    "@linxin666/dsh-session-archive": "workspace:*",
    "@linxin666/dsh-win-bash": "workspace:*",
    "@linxin666/dsh-client-ui-web-ui-settings": "workspace:*",
    "@linxin666/dsh-i18n": "workspace:*",
    "@linxin666/dsh-client-ui-diagrams": "workspace:*",
    "@linxin666/dsh-client-ui-browser-view": "workspace:*",
    "@linxin666/dsh-client-ui-community-plugins": "^0.4.22",
    "@linxin666/dsh-client-ui-preset-center": "^0.4.22",
    "@linxin666/dsh-client-ui-skin-center": "^0.4.22",
    "@linxin666/dsh-pet": "^0.4.22"
```

</details>

**依据 4 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:58-66](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/cordis.patch.yml#L58-L66)

实际新增 Task Board SSH 挂载行。

```text
# from ../dsh-ssh
- insert:
    - id: web-ui-ssh
      name: '@linxin666/dsh-ssh'

# from ../dsh-task-board-ssh
- insert:
    - id: web-ui-task-board-ssh
      name: '@linxin666/dsh-client-ui-task-board-ssh'
```

**依据 5 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:88-92](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/cordis.patch.yml#L88-L92)

Win Bash 行由操作系统控制。

```text
# from ../dsh-win-bash
- insert:
    - id: web-ui-win-bash
      name: '@linxin666/dsh-win-bash'
      disabled: !!js process.platform !== 'win32'
```

**依据 6 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:109-114](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/cordis.patch.yml#L109-L114)

SSH 和 Skill Explorer 默认禁用。

```text
# inactive by default (opt-in rows): these ship disabled; each is enabled per row in the
# plugin manager, whose enable writes a user-layer "disabled: false" override that wins.
- id: web-ui-ssh
  disabled: true
- id: web-ui-skill-explorer
  disabled: true
```

**依据 7 · 源码核查**：[packages/dsh-task-board-ssh/src/index.ts:170-203](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-task-board-ssh/src/index.ts#L170-L203)

等到看板和 SSH 服务共同可用后才登记扩展。

<details>
<summary>查看原文（34行）</summary>

```text
  const mountProvider = (): void => {
    if (disposed || injection !== undefined) return
    injection = ctx.inject(['taskBoard', 'dshSsh'], (scope: Context) => {
      scope.effect(() => {
        const board = resolveTaskBoardHostFace(scope)
        const ssh = resolveDshSshService(scope)
        if (board === undefined || ssh === undefined) return () => {}
        // The placement strategies are assembled behind one entry
        // (`src/host/workspace/index.ts`), which is the only thing this file knows
        // about them: the engine holds the frozen `SshWorkspaceStrategy` from
        // `src/core/workspace.ts` and never a strategy implementation.
        const workspaces: SshWorkspaceStrategyResolver = target => createSshWorkspaceStrategy(target)
        // A git run whose repository is the local workspace needs that
        // repository's directory, and the deployment's workspace registry is the
        // only thing that knows it. The same service the board resolves for its
        // own runs, read optionally: a deployment without it keeps mounting, and
        // a run pinned to a local workspace then fails with the strategy's own
        // "was not resolved".
        const localRepository = (workspaceId: string): string | undefined =>
          readWorkspaceDirectory(resolveWorkspaceRegistry(scope), workspaceId)
        const dispose = board.registerExtension(createSshExtension({
          ssh,
          settings,
          settingsWriter,
          timers: processTimers,
          // The applier belongs to the board service, not to the read face this
          // package restates, so it is resolved off the same service by name.
          seat: () => resolveBoardActionSeat(scope),
          workspaces,
          localRepository,
          onSettingsHook: hook => { notifySettings = hook },
        }))
        return () => { dispose() }
      }, 'task-board-ssh: provider registration')
```

</details>

**依据 8 · 作者声明**：[README.md:349-363](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/README.md#L349-L363)

作者报告真实部署中的依赖解析与构建审批问题。

<details>
<summary>查看原文（15行）</summary>

````text

> **pnpm 严格依赖隔离导致模块找不到**：pnpm 的 isolated 模式默认仅将聚合包放置在顶层，部分子包可能被嵌套收敛，导致 `dsh web` 启动时报错 `Cannot find package '@linxin666/dsh-...'`。若遇到此情况，可在 profile 目录的 `pnpm-workspace.yaml` 中添加配置 `nodeLinker: hoisted`（或 `public-hoist-pattern: ['@linxin666/*']`）后重新安装。

> **构建脚本被拦截 (ERR_PNPM_IGNORED_BUILDS)**：这三项审批必须在首次 add 之前就位。正确顺序是重置 profile（官方 `--from-default-profile web`）或换新 profile，在 `<profile>/pnpm-workspace.yaml` 里把三项写成映射，再执行 add：
>
> ```yaml
> allowBuilds:
>   cloudflared: true
>   cpu-features: true
>   ssh2: true
> ```
>
> 必须写成上面的映射形式：列表形式会被 pnpm 改写成 `'0': cloudflared` 之类的占位条目，重跑时还会回退已解析的包（`Packages: -10`）。装失败后补审批重跑会 exit 0，但 `dsh.profile.bundles` 仍无该行：静默半挂载，重跑修不回来，需要先 remove 再 add。已带审批的存量 profile 升级不受影响。

> **pnpm 11 发布时间门禁问题**：在包版本发布后的短时间内，pnpm 11 的默认安全策略（`minimumReleaseAge`）可能会尝试回退拉取旧版本。建议在 profile 目录的 `pnpm-workspace.yaml` 中排除相关命名空间以确保获取最新版本：
````

</details>

#### 缺口

- 发布包转换后的锁和实际宿主 API 未验证
  **影响**：看见新行不能推断任务看板已接好所需服务
  **进一步探讨**：在隔离 profile 对照两个服务均有和其中一个缺失的扩展注册状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 退役行、直接挂载和兼容壳诊断该怎么看？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

旧配置中命中生成退役表的兼容壳行继续空载，Git Graph 保留为这类兼容，清单未将它恢复为日常功能。当前聚合删除 Message Edit 行和此前对官方设置插件行的禁用覆盖；Message Edit 没有旧壳退役占位，不能将 Git Graph 兼容规则推广到它。兼容壳管理的旧行会在导入、入口不对或启动出错时记录降级，直挂真实包的新版行应以 Loader 状态为准。诊断端点仍由直接 socket 地址限定回环，外层匿名声明与网络暴露须分开检查；部署经过代理时需验证实际边界。客户端为各组件提供兼容标记，检测到已有移动导航时仍会让出侧栏处理。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/aggregate.yml:63-71](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/aggregate.yml#L63-L71)

作者生成清单注明已移除 Message Edit 及未保留的壳占位。

```text
  - ../dsh-liangshen
  - ../dsh-skill-explorer
  - ../dsh-usage
  - ../dsh-session-archive
  # dsh-message-edit 已彻底移除（包目录删除，消息编辑并重发不再提供）：聚合不再挂载它
  # 的行、也不再依赖它；它没有 tombstones 子路径与 shell-metadata 展示资源，因此不留
  # 退役空壳，老 profile 里残留的行名在 import 阶段硬报错。
  # dsh-win-bash 是 host-only 包（无 src/client/）：win_bash 的可用性只跟随平台与随包
  # 载荷，与是否启用梁神预设无关，注册在 apply 内同步完成。
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/retired-plugins.generated.ts:12-19](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/src/retired-plugins.generated.ts#L12-L19)

Git Graph 在生成的退役映射中。

```text
 */

/** Retired family subpath -> real package name of the plugin that used to mount there. */
export const RETIRED_FAMILIES: Readonly<Record<string, string>> = {
  'git-graph': '@linxin666/dsh-client-ui-git-graph',
  'remote-web-ui': '@linxin666/dsh-remote-web-ui',
  'update': '@linxin666/dsh-update',
}
```

**依据 3 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:13-26](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/cordis.patch.yml#L13-L26)

当前设置、管理、市场行不再包含旧安装中的官方设置禁用覆盖。

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

**依据 4 · 源码核查**：[packages/dsh-web-all/src/shell.ts:406-445](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/src/shell.ts#L406-L445)

壳跳过已知退役项，捕获它实际 import/apply 的错误。

<details>
<summary>查看原文（40行）</summary>

```text
    if (RETIRED_PLUGINS.has(spec)) {
      // Stale row from an older profile whose plugin has been retired. Mount empty quietly.
      return
    }
    const family = familyConfigOf(row)
    if (mounted !== undefined && mounted.spec === spec && sameFamilyConfig(mounted.config, family)) return
    if (mounted !== undefined) {
      const previous = mounted
      mounted = undefined
      try {
        await previous.dispose?.()
      } catch (error) {
        // A failed unmount must never keep the new config from mounting.
        console.warn('[dsh-web-all] unmounting the previous family plugin failed:', error)
      }
    }
    let mod: unknown
    try {
      mod = await import(/* @vite-ignore */ spec)
    } catch (error) {
      recordDegraded(spec, 'import', error)
      return
    }
    const plugin = (mod as { default?: unknown; apply?: unknown })?.default ?? mod
    if (typeof plugin !== 'function' && !(typeof plugin === 'object' && plugin !== null && typeof (plugin as { apply?: unknown }).apply === 'function')) {
      recordDegraded(spec, 'shape', new Error(`module has no usable plugin shape (expected a function or { apply })`))
      return
    }
    try {
      // Sync application errors (invalid config, throwing apply) escape the
      // ctx.plugin() call itself; async ones settle on the returned fiber.
      // Both paths are captured here so the shell fiber never fails.
      const fiber = ctx.plugin(plugin as Parameters<Context['plugin']>[0], family)
      mounted = { spec, config: family, dispose: fiber.dispose, fiber: watchable(fiber) }
      void Promise.resolve(fiber).then(
        () => {},
        error => recordDegraded(spec, 'start', error),
      )
    } catch (error) {
      recordDegraded(spec, 'start', error)
```

</details>

**依据 5 · 源码核查**：[packages/dsh-web-all/src/shell.ts:129-146](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/src/shell.ts#L129-L146)

诊断路由外层匿名，仍要求后端 socket 地址为回环。

<details>
<summary>查看原文（18行）</summary>

```text
function makeDegradedRoute(): WebRoute {
  return {
    kind: 'exact',
    path: '/api/dsh-web-all/degraded',
    // Self-fenced strictly by loopback socket address (127.0.0.1 / ::1); keep
    // reachable on hosts whose webServer defaults unspecified routes to auth: 'required'.
    auth: 'anonymous',
    handler: async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
      let remote = req.socket.remoteAddress ?? ''
      if (remote.startsWith('::ffff:')) remote = remote.slice(7)
      if (remote !== '127.0.0.1' && remote !== '::1') {
        res.writeHead(403, { 'content-type': 'application/json' })
        res.end(JSON.stringify({ ok: false, error: 'forbidden: loopback-only' }))
        return
      }
      res.writeHead(200, { 'content-type': 'application/json', 'cache-control': 'no-store' })
      res.end(JSON.stringify({ ok: true, degraded: listDegraded() }))
    },
```

</details>

**依据 6 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:435-447](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/src/client/index.ts#L435-L447)

移动侧栏已由标记接管时不继续兼容侧栏处理。

<details>
<summary>查看原文（13行）</summary>

```text
    if (!(target instanceof Element)) return
    // Mirror the official drawer eligibility (ui-layout AppFrame: viewport < 768
    // && !windowsTitlebar). The Windows desktop shell keeps the three-column
    // layout at every width, so the compat drawer must never fold it (#2054).
    if (document.documentElement.hasAttribute('data-windows-titlebar')) return
    if (typeof window.matchMedia !== 'function' || !window.matchMedia('(max-width: 767.98px)').matches) return
    const sidebar = frame.querySelector<HTMLElement>('[data-pane="sidebar"]')
    if (sidebar !== null && sidebar.closest('[data-mobile-nav]') !== null) return
    const toggle = frame.querySelector<HTMLElement>('[data-dsh-responsive-part="sidebar-toggle"]')
    if (!frame.hasAttribute('data-sidebar-collapsed') && sidebar !== null && !sidebar.contains(target)) {
      event.preventDefault()
      event.stopPropagation()
      toggle?.click()
```

</details>

#### 缺口

- 老 profile 实际保留哪些行及部署代理规则未知
  **影响**：健康账本不足以确认每项独立插件可用或限制正确
  **进一步探讨**：对照旧 profile 用料、Loader 行状态和内部连接下的诊断可见范围

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何带着上一轮三个子包结论验收当前装配？

**研究主题**：工程质量与复用、功能与机制

#### 完整回答

Browser View 仍在底层传输关闭且未处置时尝试重建会话并再调用一次，重试动作与结果必须分开，第一次操作可能已有用户可见效果。Skill Explorer 写入前需重新解析技能身份，文件修改后的缓存和通知尽力刷新，成功回执不等于 UI 已重载。用量模块 MiniMax 周窗口受状态和字段约束，返回百分比是由服务端余量换算，不能把显示当计费金额。这三条是当前源码可核实的子包行为。根补丁能说明它选择了相关包，但依赖范围可变，验收部署时应把子包版本和实际行为分别对应。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-browser-view/src/host/service.ts:1099-1115](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-browser-view/src/host/service.ts#L1099-L1115)

传输已关闭且服务正常时有限恢复并重试。

<details>
<summary>查看原文（17行）</summary>

```text
  /**
   * Run one operation against a live session; if a reused transport closes
   * mid-command, recycle the dead session and replay once so transient socket
   * drops self-heal in-flight (#2051).
   */
  private async runWithSession<T>(operation: () => Promise<T>): Promise<T> {
    const session = await this.requireSession()
    try {
      return await operation()
    } catch (error) {
      if (!session.transport.closed || this.disposed) throw error
      await this.requireSession()
      return await operation()
    }
  }

  /**
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:233-250](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-skill-explorer/src/routes.ts#L233-L250)

缓存及管理端事件是尽力刷新动作。

<details>
<summary>查看原文（18行）</summary>

```text
    } catch {
      // Preset-scoped cache discovery stays best-effort.
    }
    for (const target of skillTargets) {
      try {
        ;(target as { invalidateCache?(): void }).invalidateCache?.()
      } catch {
        // Cache invalidation stays best-effort after the skill file mutation succeeded.
      }
    }
    try {
      ;(ctx as unknown as {
        emit?(event: string, payload: { reason: 'plugin' }): void
      }).emit?.('plugin-manager/changed', { reason: 'plugin' })
    } catch {
      // Client refresh signals must never turn a committed write into a 500.
    }
  }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:354-374](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-skill-explorer/src/routes.ts#L354-L374)

技能重新解析后写入 frontmatter，返回文件结果。

<details>
<summary>查看原文（21行）</summary>

```text
          }
          const payload = body as Record<string, unknown>
          const { name, path, enabled } = payload
          if (typeof name !== 'string' || !isSkillName(name) || typeof path !== 'string' || path.trim() === '' || typeof enabled !== 'boolean') {
            writeJson(res, 400, { error: 'expected { name, path, enabled }' })
            return
          }
          // The client path is only an identity claim: a fresh scan must
          // resolve the same effective skill before any file is touched.
          const skill = await resolveScannedSkill(name, path, panelCwd(), res)
          if (skill === undefined) return
          // Disabled = disable-model-invocation: true; enabled = false.
          const frontmatter = setFrontmatterField(skill.path, 'disable-model-invocation', !enabled)
          notifySkillCatalogChanged()
          writeJson(res, 200, {
            name,
            enabled: frontmatter.disableModelInvocation !== true,
            modelInvocable: frontmatter.disableModelInvocation !== true,
            path: skill.path,
          })
        } catch (error) {
```

</details>

**依据 4 · 源码核查**：[packages/dsh-usage/src/core/adapters.ts:345-372](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-usage/src/core/adapters.ts#L345-L372)

状态和有效百分比决定是否返回周额度窗口。

<details>
<summary>查看原文（28行）</summary>

```text
function minimaxPlan(host: string, ids: readonly string[]): ProviderAdapter {
  return {
    ids,
    displayName: 'MiniMax Coding Plan',
    plan: {
      build: ({ apiKey }) => ({ url: `https://${host}/v1/api/openplatform/coding_plan/remains`, headers: bearer(apiKey) }),
      parse: (status, body) => {
        if (status !== 200 || typeof body !== 'object' || body === null) return undefined
        const remains = (body as Record<string, unknown>).model_remains
        if (!Array.isArray(remains)) return undefined
        const general = remains.find((entry) => typeof entry === 'object' && entry !== null
          && (entry as Record<string, unknown>).model_name === 'general')
        if (typeof general !== 'object' || general === null) return undefined
        const row = general as Record<string, unknown>
        const windows: PlanWindowView[] = []
        const intervalRemaining = toNum(row.current_interval_remaining_percent)
        if (intervalRemaining !== undefined) {
          windows.push({ key: '5h', percent: Math.max(0, Math.min(100, 100 - intervalRemaining)), resetsAt: toIso(row.end_time) })
        }
        if (row.current_weekly_status === 1) {
          const weeklyRemaining = toNum(row.current_weekly_remaining_percent)
          if (weeklyRemaining !== undefined) {
            windows.push({ key: 'week', percent: Math.max(0, Math.min(100, 100 - weeklyRemaining)), resetsAt: toIso(row.weekly_end_time) })
          }
        }
        if (windows.length === 0) return undefined
        return { windows }
      },
```

</details>

#### 缺口

- npm 解析物与当前根仓子包源码对应关系未知
  **影响**：根装配的成功不能替代三条行为的实际复核
  **进一步探讨**：只在隔离部署分别验证同步、恢复和字段边界，再对照解析版本

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 小范围装配预检要怎样验证部分挂载和退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有 DSH Web 维护者先观察：固定入口只用一种，保存原 profile，列出安装后应出现的设置页和看板各一项。首次要核对宿主范围、依赖布局和脚本审批；持续要追踪外部包版本及能力开关；失败时要区分包能解析、Loader 行已挂载和真实用户操作。遇到重复行或半挂载应停用并回原 profile，单独核对组件资料和持久设置。未验证假设是装配前比较渲染补丁、锁内包版本、停用与退役映射，可减少部分挂载的排查。如果预检没能识别缺依赖、老行或无法帮助管理员减少对照动作，就保留原流程。需要安装一个子包时更适合直接验证该子包。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/package.json#L2-L18)

根为私有 Git 装配入口，显式声明聚合补丁并依赖发布包。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-web",
  "version": "0.4.22",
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
    "@linxin666/dsh-web-all": "^0.4.22"
  },
```

</details>

**依据 2 · 作者声明**：[README.md:225-245](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/README.md#L225-L245)

作者明示依赖准备、重启、两种入口及冲突。

<details>
<summary>查看原文（21行）</summary>

````text
- **DSH Web CLI（现有浏览器服务）**：
  1. 先完成三项构建脚本审批（见“安装排障”），再安装聚合包：`dsh plugin --profile web add @linxin666/dsh-web-all@latest`
  2. 重启 `dsh web` 服务，侧边栏将自动呈现各插件入口
  3. 打开“设置 > 插件配置”按需开关插件，或在皮肤面板选用主题
- **官方桌面客户端（DeepSeek Harness Desktop）**：
  1. 打开官方桌面客户端，进入“设置 → 插件”页面
  2. 在插件安装框中输入 `@linxin666/dsh-web-all` 并确认安装
  3. 重启客户端，即可在侧边栏与“设置”中使用各插件功能

> 若仅需要皮肤功能，可单独安装 `@linxin666/dsh-client-ui-skin-center`。若因包管理器门禁安装到旧版本，请参阅后文“安装排障”。

### 从 GitHub 仓库直接安装

仓库根目录声明了标准 `dsh.bundle` 装配清单，支持直接通过仓库地址安装，无需手动克隆代码与构建：

```sh
dsh plugin --profile web add github:zhu1090093659/dsh-web
# 或使用完整 git 地址：dsh plugin --profile web add git+https://github.com/zhu1090093659/dsh-web.git
```

该方式与直接从 npm 安装聚合包效果等价，二者择其一即可。请勿同时通过两种方式安装，以免出现 entry id 冲突。
````

</details>

**依据 3 · 作者声明**：[README.md:350-361](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/README.md#L350-L361)

作者记录了依赖隔离、审批、看似成功但未挂载的安装边界。

<details>
<summary>查看原文（12行）</summary>

````text
> **pnpm 严格依赖隔离导致模块找不到**：pnpm 的 isolated 模式默认仅将聚合包放置在顶层，部分子包可能被嵌套收敛，导致 `dsh web` 启动时报错 `Cannot find package '@linxin666/dsh-...'`。若遇到此情况，可在 profile 目录的 `pnpm-workspace.yaml` 中添加配置 `nodeLinker: hoisted`（或 `public-hoist-pattern: ['@linxin666/*']`）后重新安装。

> **构建脚本被拦截 (ERR_PNPM_IGNORED_BUILDS)**：这三项审批必须在首次 add 之前就位。正确顺序是重置 profile（官方 `--from-default-profile web`）或换新 profile，在 `<profile>/pnpm-workspace.yaml` 里把三项写成映射，再执行 add：
>
> ```yaml
> allowBuilds:
>   cloudflared: true
>   cpu-features: true
>   ssh2: true
> ```
>
> 必须写成上面的映射形式：列表形式会被 pnpm 改写成 `'0': cloudflared` 之类的占位条目，重跑时还会回退已解析的包（`Packages: -10`）。装失败后补审批重跑会 exit 0，但 `dsh.profile.bundles` 仍无该行：静默半挂载，重跑修不回来，需要先 remove 再 add。已带审批的存量 profile 升级不受影响。
````

</details>

**依据 4 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:109-114](https://github.com/zhu1090093659/dsh-web/blob/650a47c33279ffd2aeacca6541ea4bd549ad4e2c/packages/dsh-web-all/cordis.patch.yml#L109-L114)

默认停用是结果预期的一部分。

```text
# inactive by default (opt-in rows): these ship disabled; each is enabled per row in the
# plugin manager, whose enable writes a user-layer "disabled: false" override that wins.
- id: web-ui-ssh
  disabled: true
- id: web-ui-skill-explorer
  disabled: true
```

#### 缺口

- 首次与升级耗时、退出后残留状态和同任务收益未测
  **影响**：无法证明预检值得上线或组合更省维护
  **进一步探讨**：使用两个可恢复 profile 比较手工和组合流程的正确挂载、修复及退出时间

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
