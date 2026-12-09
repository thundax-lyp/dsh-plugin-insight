# Mirage DSH Providers

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[de96e37](https://github.com/strukto-ai/mirage/tree/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh)

<!-- BEGIN META -->
[![GitHub ★ 4,025](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C025&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/strukto-ai/mirage) [![npm 30d 2,642](https://img.shields.io/static/v1?label=npm+30d&message=2%2C642&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@struktoai/mirage-dsh) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@struktoai/mirage-dsh)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供 Mirage 工作区的文件、命令、受管进程及长输出存储接口。

> **亮点**：[Q01](#research-q01) 将现有 DSH 工具接到共享工作区，[Q02](#research-q02) 和 [Q03](#research-q03) 提供路径、修改和输出跨接口对应的机制。

> **主要限制**：[Q04](#research-q04) 的本地权限承诺不能外推到远端。[Q05](#research-q05) 的受管进程有本地边界，传统终端和远端进程相关调用需单独确认。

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
  - [Q01 · Mirage 提供的共享工作区在本地与远端怎样装配？](#detail-section-11)
  - [Q02 · 工作目录与并发文件变更怎样确认？](#detail-section-12)
  - [Q03 · 命令、长输出与外部取消各如何转接？](#detail-section-13)
  - [Q04 · 权限与人工审批分别由谁担保？](#detail-section-14)
  - [Q05 · Subprocess 提供什么能力和停止范围？](#detail-section-15)
  - [Q06 · 怎样用合成任务判断是否适合迁移？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 Mirage 挂载的 DSH 管理者想让文件操作、命令与长输出在同一个可核查的虚拟空间工作。

对照原生 DSH 文件与 shell、手工把外部资料同步到本地及独立使用 Mirage 工作区。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| Mirage 文件 provider | 在虚拟空间浏览、读取并修改文件 | 必须核对实际挂载及请求权限 |
| Mirage shell provider | 对同一空间执行受管命令 | 本地与远端会话能力不同 |
| 受管 subprocess | 在本地全虚拟世界接管 argv 和退出 | 无 PTY、远端进程表或原生后代跟踪 |
| 同空间溢出文件 | 重新查阅超过内联上限的输出 | 要求保存和阅读两侧都具备合理权限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 匹配 Node 与 DSH 接口 | 装载所需 | 替换文件、命令及相关接口 | 保留原生 profile |
| 已受管的 Mirage 工作区或已批准挂载 | 正常使用所需 | 对所有受支持操作提供同一世界 | 停止数据引入，先核对来源 |
| 人工审批桥或远端所有者授权 | 按模式所需 | 处理待决及服务端权限 | 不从未提示推断许可 |
| 受管本地 VFS runtime | 子进程所需 | 管理真实可追踪句柄 | 远端与 PTY 依赖走兼容宿主方案 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户单独建立试用配置 | 仅使用虚构内容 |
| 比较 | 由同一会话读取文件和重新定位长输出 | 两边路径和权限一致 |
| 验证 | 核对审批以及移动源、目标回执 | 状态不能解释时停止 |
| 退出 | 用原生配置继续任务 | 已留存必要排查依据 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主、挂载和受管服务资源 | 核对路由、权限、版本与原生工具差异 | 实际配置耗时未知 |
| 持续使用 | 数据传输、文件溢出和工作区 | 核对真实后端与结果回查 | 单位任务费用未知 |
| 失败恢复 | 独立配置和合成工作区保留 | 查端点、看权限与回执、恢复原生 | 总退出耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 文件与命令一致 | 依同一 service 选择工作区 | 后端完整兼容 |
| 输出复用 | 保存到共享空间并返回定位 | 各后端是否始终可读 |
| 安全边界 | 有本地只读检查和审批区分 | 远端的独立约束和实际取消 |

> **思考**：[Q04](#research-q04) 的本地权限承诺不能外推到远端。[Q05](#research-q05) 的受管进程有本地边界，传统终端和远端进程相关调用需单独确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将现有 DSH 工具接到共享工作区，[Q02](#research-q02) 和 [Q03](#research-q03) 提供路径、修改和输出跨接口对应的机制。

按工作区所有者拆分配置职责，分阶段保存移动回执，用语义明确的断流和退出区分完成、取消与错误。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q04](#research-q04) 的本地权限承诺不能外推到远端。[Q05](#research-q05) 的受管进程有本地边界，传统终端和远端进程相关调用需单独确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q06](#research-q06) 用独立 profile 核对 cwd、权限拒绝和输出恢复，任何不明就先回到原生 provider。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅固定源码复核。当前工作区、远端授权、真实取消和业务任务效果均待验。

- 已检查：作者 README、包清单、源码路径 typescript/packages/core/src/remote/client.ts、typescript/packages/dsh/cordis.patch.yml、typescript/packages/dsh/package.json、typescript/packages/dsh/src/approval.ts、typescript/packages/dsh/src/fs.ts、typescript/packages/dsh/src/plugin/fs.ts、typescript/packages/dsh/src/remote/service.ts、typescript/packages/dsh/src/service.ts、typescript/packages/dsh/src/shell.ts、typescript/packages/dsh/src/spill-store.ts、typescript/packages/dsh/src/subprocess.ts、typescript/packages/dsh/tsup.config.ts 及固定范围 inventory；组件：typescript/packages/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 子包与直接依赖。旧 Git 对象不可从现有检出取得，更新对照依据前次正式内嵌材料中的源码，不宣称完整提交差异。
- 下一步：先在纯合成空间对照 native 和 Mirage 的读取与退出，再查看经核实的远端环境授权和取消语义。

**分析版本**

- **仓库**：[strukto-ai/mirage](https://github.com/strukto-ai/mirage)
- **版本号**：0.1.1（[固定提交 de96e37](https://github.com/strukto-ai/mirage/tree/de96e37ac5faf0894d46c490a9fb5dee5e652270)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q06](#research-q06) 提出待验证假设。用非破坏性检查比对文件、shell 与长输出位置，有机会减少接口替换时的路径错配。

先在纯合成空间对照 native 和 Mirage 的读取与退出，再查看经核实的远端环境授权和取消语义。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 321 | — | — | 5784 |
| .ts | test | 13 | 4764 | 4046 | 316 | — |
| .ts | source | 21 | 4280 | 2527 | 1519 | — |

</details>

**活跃度**

[![Issue 未关闭 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=20&color=737b86&logo=github)](https://github.com/strukto-ai/mirage/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/strukto-ai/mirage/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/strukto-ai/mirage/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能否在 DSH 以同一可受管的 Mirage 工作区执行文件和命令，以及远端、权限、输出和退出分别存在哪些采用条件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Mirage 提供的共享工作区在本地与远端怎样装配？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

需要在 DSH 中让文件操作与命令看到同一组受管挂载的团队，可用该子包替换对应宿主 provider。Cordis 补丁禁用原生文件、Bash、子进程和部分宿主工具路径，插入 Mirage 服务、文件、shell、溢出和子进程入口。因此一个已有工具依赖这些接口时可接到同一虚拟空间，依赖原生 PowerShell、宿主搜索或特定 IO 的流程仍需独立验收。服务只接受已有工作区、服务自行建挂载、服务端远程工作区三选一。嵌入已有工作区或调用远端时，服务拒收试图在适配层重配原所有者策略的配置。文件 provider 使用本地完成初始化的 VFS dispatcher 或指定远端会话文件客户端。增量是把 Mirage 虚拟路径接入现有 DSH 工具，而实际挂载、远端授权和机器能力仍归相应工作区。普通单一本地目录不一定值得更换原生 provider。

#### 证据与依据

**依据 1 · 源码核查**：[typescript/packages/dsh/package.json:24-61](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/package.json#L24-L61)

发布入口和宿主技术接线。

<details>
<summary>查看原文（38行）</summary>

```text
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./service": {
      "types": "./dist/plugin/service.d.ts",
      "import": "./dist/plugin/service.js"
    },
    "./fs": {
      "types": "./dist/plugin/fs.d.ts",
      "import": "./dist/plugin/fs.js"
    },
    "./shell": {
      "types": "./dist/plugin/shell.d.ts",
      "import": "./dist/plugin/shell.js"
    },
    "./spill-store": {
      "types": "./dist/plugin/spill-store.d.ts",
      "import": "./dist/plugin/spill-store.js"
    },
    "./subprocess": {
      "types": "./dist/plugin/subprocess.d.ts",
      "import": "./dist/plugin/subprocess.js"
    },
    "./remote": {
      "types": "./dist/remote/index.d.ts",
      "import": "./dist/remote/index.js"
    },
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[typescript/packages/dsh/cordis.patch.yml:74-99](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/cordis.patch.yml#L74-L99)

原生路径退出。

<details>
<summary>查看原文（26行）</summary>

```text
# ctx.subprocess shares the workspace's argv admission and process supervisor.
# Termination covers managed Mirage runners. Native OS descendant tracking and
# PTYs are unsupported; this provider refuses worlds with native/remote reach.
- id: subprocess
  disabled: true

# The host filesystem and bash providers step aside; mirage provides the
# same ctx.fs and ctx.shell seams over the workspace.
- id: fs-sandbox
  disabled: true

- id: bash-sandbox
  disabled: true

# PowerShell runs a host subprocess, and the glob and grep tools spawn
# dsh's packaged ripgrep by its host path, which names no program in the
# mirage world; the bash tool's rg, grep and find cover search inside
# the workspace.
- id: pwsh-sandbox
  disabled: true

- id: tool-pwsh
  disabled: true

- id: tool-fs-search
  disabled: true
```

</details>

**依据 3 · 源码核查**：[typescript/packages/dsh/cordis.patch.yml:121-138](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/cordis.patch.yml#L121-L138)

共享 service 及 provider 实际加载。

<details>
<summary>查看原文（18行）</summary>

```text
- insert:
    - id: mirage
      name: '@struktoai/mirage-dsh/service'
      config:
        mounts:
          /tmp: { vfs: ram, mode: exec }

    - id: mirage-fs
      name: '@struktoai/mirage-dsh/fs'

    - id: mirage-subprocess
      name: '@struktoai/mirage-dsh/subprocess'

    - id: mirage-shell
      name: '@struktoai/mirage-dsh/shell'

    - id: mirage-spill
      name: '@struktoai/mirage-dsh/spill-store'
```

</details>

**依据 4 · 源码核查**：[typescript/packages/dsh/src/service.ts:195-237](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/service.ts#L195-L237)

工作区所有者互斥及配置失败。

<details>
<summary>查看原文（43行）</summary>

```text
  constructor(ctx: Context, config: MirageConfig = {}) {
    super(ctx, 'mirage')
    const worlds = [config.workspace, config.mounts, config.remote].filter((w) => w !== undefined)
    if (worlds.length > 1) {
      throw new Error('mirage: pass one of workspace, mounts or remote')
    }
    if (config.remote !== undefined) {
      if (
        config.machines !== undefined ||
        config.workspaceOptions !== undefined ||
        config.profiles !== undefined ||
        config.profile !== undefined
      ) {
        throw new Error(
          'mirage: machines, profiles, profile and workspaceOptions configure a service-owned workspace, not a remote one',
        )
      }
      this.remote = new MirageClient(config.remote)
      this.ready = remoteOnly()
      return
    }
    if (config.workspace !== undefined) {
      // An adopted workspace is already built, so machines and constructor
      // options can no longer reach it. Saying so beats accepting a config
      // whose machines silently never load, which is what the workspace and
      // mounts pair above already refuses to do.
      // `profiles` and `profile` join them for the same reason, and one
      // more: an adopted workspace's roles and its `onAsk` are the
      // embedder's own, so silently re-answering its asks through
      // `ctx.approval` would take over a seam it may already have filled.
      if (
        config.machines !== undefined ||
        config.workspaceOptions !== undefined ||
        config.profiles !== undefined ||
        config.profile !== undefined
      ) {
        throw new Error(
          'mirage: machines, profiles, profile and workspaceOptions configure a service-owned workspace, not an adopted workspace',
        )
      }
      this.built = config.workspace
      this.ready = Promise.resolve(config.workspace)
      return
```

</details>

**依据 5 · 源码核查**：[typescript/packages/dsh/src/fs.ts:315-331](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L315-L331)

本地分发与远端会话视图。

<details>
<summary>查看原文（17行）</summary>

```text
  private async files(signal?: AbortSignal, operation = 'ready'): Promise<FsOps> {
    if (this.fsOps === null) {
      const remote = this.ctx.mirage.remote
      if (remote !== null) {
        this.fsOps = remote.files(this.sessionId)
      } else {
        const host = await this.ctx.mirage.ready
        await host.ensureSessionsLoaded()
        await host.namespace.ensureLoaded()
        const files =
          this.sessionId === undefined ? host.vfs : new Session(host, this.sessionId).vfs
        this.localFiles = files
        this.fsOps = files
      }
    }
    assertNotAborted(signal, operation)
    return this.fsOps
```

</details>

#### 缺口

- 未运行宿主与真实对象存储
  **影响**：不能证明原工具等价性或远端所有者配置正确
  **进一步探讨**：在测试 profile 用合成数据核对文件与 shell 所见

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工作目录与并发文件变更怎样确认？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

此前研究着重于绝对路径在虚拟目录的解析和 cwd 回退。当前文件 provider 还在宿主工作目录访问前判定选中目录，原目录如果不在工作区，会优先选择确有挂载映射的项目位置，否则记为配置的虚拟目录。有效目录不再自动改写。宿主仍是持久 cwd 所有者，Bash 发来的候选工作目录可覆盖本次会话运行位置，不能依靠一次 shell 命令里的 cd 来永久切换宿主目录。文件补丁按目标键在 adapter 内串行，要求文件存在与预期版本，完成补丁后报告新版本；提供方没有可靠版本字段时仍需验证域内的冲突发现能力。移动是先发布目标文件，再确认源版本并删除。发布后源文件改变、状态读失败或删除失败会返回源仍保留，用户应核对两端而非重跑。该序列不是多挂载、跨客户端的原子重命名，尤其不能从单条成功的写响应推断源和目标最终状态一致。

#### 证据与依据

**依据 1 · 源码核查**：[typescript/packages/dsh/src/fs.ts:272-281](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L272-L281)

把不可访问的宿主 cwd 纳入虚拟目录。

<details>
<summary>查看原文（10行）</summary>

```text
  private async placeInWorld(session: WorkingDirectorySession, signal: AbortSignal): Promise<void> {
    const owner = workingDirectoryOf(this.ctx)
    if (owner === null) return
    const recorded = owner.get(session)
    if (await this.isWorldDirectory(recorded, signal)) return
    const twin = this.processPathFromHostPath(session.header.cwd ?? owner.defaultDirectory)
    const place =
      twin !== undefined && (await this.isWorldDirectory(twin, signal)) ? twin : this.cwd
    if (place !== recorded) session.append('working-directory/change', { cwd: place })
  }
```

</details>

**依据 2 · 源码核查**：[typescript/packages/dsh/src/shell.ts:110-129](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/shell.ts#L110-L129)

区分本次运行位置和由宿主拥有的持久工作目录。

<details>
<summary>查看原文（20行）</summary>

```text
   * so nothing persists between calls, which is the one-shot contract of
   * dsh's bash tool. With a session bound, `export` and function
   * definitions persist across calls, the persistent-shell contract. The
   * session is created on first use if the workspace does not have it; an
   * existing session is adopted as is. While one command still runs in the
   * session (one left running in the background), the next runs on a copy
   * of the session beside it rather than waiting for it to end, so its
   * `export` lasts for that command alone.
   *
   * dsh owns the directory: its bash tool sends the Session's working
   * directory (or the call's own `workdir`) with every call, so the bound
   * session moves there before the command runs, and a `cd` lasts until
   * the next call. The `working_directory` tool is how an agent moves for
   * good. A workdir is not a one-call subshell here, as it is for
   * mirage's `ExecuteOptions`: dsh sends one on every call, and reading
   * it that way would fork every command and leave the binding with
   * nothing to persist. A workdir that names nothing in this world (one
   * resolved on the harness's own machine) is dropped. An explicit `env`
   * still runs as a one-call subshell; the managed `DSH_*` snapshot dsh
   * injects on every call is seeded into the session instead.
```

</details>

**依据 3 · 源码核查**：[typescript/packages/dsh/src/fs.ts:778-794](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L778-L794)

补丁前的锁、版本及权限核查。

<details>
<summary>查看原文（17行）</summary>

```text
  async patchText(
    target: FsTarget,
    hunks: readonly PatchHunk[],
    expected?: { version: FsVersion },
    signal?: AbortSignal,
    sandboxPolicy?: SandboxPolicy,
  ): Promise<FsEditOutcome> {
    return this.withLock(target.targetKey, async () => {
      assertNotAborted(signal, 'patch')
      this.assertMutable(sandboxPolicy, target.displayPath)
      await this.requireFile(target, expected, 'patch', signal)
      const raw = await this.readEditable(target, 'patch', signal)
      const original = normalizeLineEndings(raw)
      const after = patched(target, original, hunks)
      await this.store(target, restoreLineEndings(after, detectsCrlf(raw)), 'patch', signal)
      return { version: await this.versionAfterWrite(target), before: original, after }
    })
```

</details>

**依据 4 · 源码核查**：[typescript/packages/dsh/src/fs.ts:851-874](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L851-L874)

移动的目标发布阶段。

<details>
<summary>查看原文（24行）</summary>

```text
    if (await this.sameStored(source, destination, signal)) {
      throw new FsError(`cannot move "${source.displayPath}" to itself`, 'FS_SAME_TARGET')
    }
    return this.withLocks([source.targetKey, destination.targetKey], async () => {
      assertNotAborted(signal, 'move')
      this.assertMutable(sandboxPolicy, source.displayPath)
      const read = await this.requireFile(source, options.expectedSource, 'move', signal)
      const existing = await this.writeTarget(destination, options.expectedDestination, signal)
      const raw = await this.readEditable(source, 'move', signal)
      const original = normalizeLineEndings(raw)
      const after =
        options.hunks === undefined ? original : patched(source, original, options.hunks)
      const content = restoreLineEndings(after, detectsCrlf(raw))
      const replaced =
        existing === undefined || this.overBasis(content) ? null : await this.diffBasis(destination)
      assertNotAborted(signal, 'move')
      await this.store(destination, content, 'move')
      const published: FsWriteOutcome = {
        operation: existing === undefined ? 'create' : 'update',
        version: await this.versionAfterWrite(destination),
        before: replaced === null ? null : normalizeLineEndings(replaced),
        after,
      }
      const sourceBefore = this.overBasis(original) ? null : original
```

</details>

**依据 5 · 源码核查**：[typescript/packages/dsh/src/fs.ts:875-902](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L875-L902)

发布后源未删除时独立反馈。

<details>
<summary>查看原文（28行）</summary>

```text
      const retained = (failure: FsError): FsMoveOutcome => ({
        sourceBefore,
        destination: published,
        sourceDeleted: false,
        sourceFailure: { code: failure.code, message: failure.message },
      })
      let now: FsInfo | undefined
      try {
        now = await this.stat(source)
      } catch (err) {
        return retained(mapMirageError(err, 'stat', source.displayPath))
      }
      if (now?.version !== read.version) {
        return retained(
          new FsError(
            `cannot delete "${source.displayPath}": file changed since it was read`,
            'FS_STALE_VERSION',
          ),
        )
      }
      try {
        await (await this.files()).unlink(String(source.targetKey))
      } catch (err) {
        return retained(mapMirageError(err, 'delete', source.displayPath))
      }
      return { sourceBefore, destination: published, sourceDeleted: true }
    })
  }
```

</details>

#### 缺口

- 没有跨客户端并发及远端移动故障注入
  **影响**：不能承诺两个文件路径的一次性提交
  **进一步探讨**：用合成文件检查源冲突时目标与源各自状态及能否从回执追出原因

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 命令、长输出与外部取消各如何转接？

**研究主题**：功能与机制、依赖、兼容与流程、效果与总成本

#### 完整回答

默认 shell 命令在临时派生环境运行，绑定具名会话时部分环境可持续。当前实现将宿主 cwd 作为每次调用的输入，而在远端相同会话有并行执行或单次环境要求时，可分到派生运行减少相互影响。远端客户端将输出应用到原控制台，处理明确结束、取消和没有结束标记的断流。信号能结束 HTTP 请求，是否停止后台工作需依赖远端正确执行自己的取消契约。文件读取入口仅在适配层检查信号，仍不能假定单次远端文件 IO 可及时中止。过长工具结果的 spill 在当前 Mirage 空间写入，远端直接使用远程文件接口。写失败抛给宿主溢出策略，源码注释要求保留有界正文而不返回死地址。即使写成功，能否被同一工具会话读取还要对照保存文件的权限和生命周期。远端传输、备份和后端费用尚未量化。

#### 证据与依据

**依据 1 · 源码核查**：[typescript/packages/dsh/src/shell.ts:108-129](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/shell.ts#L108-L129)

临时与具名会话的状态协议。

<details>
<summary>查看原文（22行）</summary>

```text
   * Bind every command to this named workspace session. By default each
   * command runs in an ephemeral fork of the workspace's default session,
   * so nothing persists between calls, which is the one-shot contract of
   * dsh's bash tool. With a session bound, `export` and function
   * definitions persist across calls, the persistent-shell contract. The
   * session is created on first use if the workspace does not have it; an
   * existing session is adopted as is. While one command still runs in the
   * session (one left running in the background), the next runs on a copy
   * of the session beside it rather than waiting for it to end, so its
   * `export` lasts for that command alone.
   *
   * dsh owns the directory: its bash tool sends the Session's working
   * directory (or the call's own `workdir`) with every call, so the bound
   * session moves there before the command runs, and a `cd` lasts until
   * the next call. The `working_directory` tool is how an agent moves for
   * good. A workdir is not a one-call subshell here, as it is for
   * mirage's `ExecuteOptions`: dsh sends one on every call, and reading
   * it that way would fork every command and leave the binding with
   * nothing to persist. A workdir that names nothing in this world (one
   * resolved on the harness's own machine) is dropped. An explicit `env`
   * still runs as a one-call subshell; the managed `DSH_*` snapshot dsh
   * injects on every call is seeded into the session instead.
```

</details>

**依据 2 · 源码核查**：[typescript/packages/dsh/src/shell.ts:985-1024](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/shell.ts#L985-L1024)

远端并发及不同环境快照准备。

<details>
<summary>查看原文（40行）</summary>

```text
  private async prepare(spec: ShellExecSpec): Promise<Prepared> {
    const ticket = ++this.issued
    await this.ensureSession()
    const remote = this.ctx.mirage.remote
    const ws = remote !== null ? null : await this.workspace()
    const sessionId = await this.sessionFor(spec)
    const bound = this.sessionId !== undefined
    const workdir = await this.worldWorkdir(spec)
    const managed = spec.dshEnv as Record<string, string> | undefined
    // A newer snapshot seeded first counts as seeded, as it does locally.
    let seeded = true
    if (bound && sessionId !== undefined) {
      const running = this.seeding.get(sessionId) ?? Promise.resolve()
      if (managed === undefined) {
        await running
      } else {
        const seed = running.then(async () => {
          if (ticket < (this.seeded.get(sessionId) ?? 0)) return
          if (remote !== null) {
            // A line of this process still runs in the session, so this call
            // runs on a fork beside it and carries the snapshot itself: an
            // export sent to the session now would queue behind that line.
            // The fork is taken even if that line ends before this one starts,
            // since the session still holds the old snapshot.
            if ((runningIn(remote).get(sessionId) ?? 0) > 0) {
              seeded = false
              return
            }
            await this.applyRemoteManagedEnv(remote, sessionId, managed)
          } else if (ws !== null) await this.applyManagedEnv(ws, sessionId, managed)
          this.seeded.set(sessionId, ticket)
        })
        this.seeding.set(
          sessionId,
          seed.catch(() => undefined),
        )
        await seed
      }
    }
    return { ws, sessionId, bound, workdir, seeded }
```

</details>

**依据 3 · 源码核查**：[typescript/packages/core/src/remote/client.ts:331-357](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/core/src/remote/client.ts#L331-L357)

取消信号、分块输出及明确终止检查。

<details>
<summary>查看原文（27行）</summary>

```text
    if (call.signal !== undefined) init.signal = call.signal
    const response = await this.send(this.url('/shell', call.sessionId, { stream: 'true' }), init)
    if (!response.ok) throw await this.failure(response)
    if (response.body === null)
      throw new MirageRemoteError(response.status, 'empty', 'shell answered no body')
    const stdout: Uint8Array[] = []
    const stderr: Uint8Array[] = []
    for await (const record of ndjson(response.body)) {
      if (typeof record.stream === 'string' && typeof record.data === 'string') {
        const channel = record.stream === 'stderr' ? 'stderr' : 'stdout'
        const data = decodeBase64(record.data)
        if (call.onOutput !== undefined) await call.onOutput(channel, data)
        else (channel === 'stderr' ? stderr : stdout).push(data)
        continue
      }
      if (typeof record.status !== 'string') continue
      if (record.status === 'done' && record.result !== null && typeof record.result === 'object') {
        return resultOf(record.result as WireResult, concat(stdout), concat(stderr))
      }
      if (record.status === 'canceled') {
        throw call.signal?.reason ?? new MirageRemoteError(499, 'canceled', 'the line was canceled')
      }
      const error = typeof record.error === 'string' ? record.error : JSON.stringify(record.error)
      throw new MirageRemoteError(500, 'internal', `the line failed: ${error}`)
    }
    throw new MirageRemoteError(502, 'truncated', 'the shell stream ended without a status record')
  }
```

</details>

**依据 4 · 源码核查**：[typescript/packages/dsh/src/fs.ts:550-566](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L550-L566)

文件读取的适配层信号与单块语义。

<details>
<summary>查看原文（17行）</summary>

```text
  async readText(target: FsTarget, signal?: AbortSignal): Promise<string> {
    assertNotAborted(signal, 'read')
    const key = String(target.targetKey)
    let bytes: Uint8Array
    try {
      bytes = await (await this.files(signal, 'read')).read(key)
    } catch (err) {
      throw mapMirageError(err, 'read', target.displayPath)
    }
    return decodeStrictText(bytes, target.displayPath)
  }

  async streamText(target: FsTarget, signal?: AbortSignal): Promise<AsyncIterable<string>> {
    // mirage reads land as one rendered buffer, so streaming is a single
    // chunk with readText's exact text semantics.
    const text = await this.readText(target, signal)
    return singleChunk(text)
```

</details>

**依据 5 · 源码核查**：[typescript/packages/dsh/src/spill-store.ts:123-156](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/spill-store.ts#L123-L156)

同一空间保存结果并报告写失败。

<details>
<summary>查看原文（34行）</summary>

```text
  async saveText(input: SaveTextSpill): Promise<SpillRef> {
    const remote = this.ctx.mirage.remote
    const files =
      remote !== null
        ? {
            exists: (p: string) => remote.exists(p),
            mkdir: (p: string) => remote.mkdir(p),
            write: (p: string, text: string) => remote.write(p, new TextEncoder().encode(text)),
          }
        : await this.ctx.mirage.ready.then((workspace) => ({
            exists: (p: string) => workspace.vfs.exists(p),
            mkdir: (p: string) => workspace.vfs.mkdir(p),
            write: (p: string, text: string) => workspace.vfs.write(p, text),
          }))
    const dir = posix.join(this.dir, sessionDirName(input.owner.sessionId))
    // Derived from the suggested name, never equal to it: the random
    // prefix is what keeps two results with one suggested name apart.
    const name = `${randomBytes(NAME_PREFIX_BYTES).toString('hex')}-${encodeSegment(input.suggestedName)}`
    const path = posix.join(dir, name)
    try {
      await ensureDirPath(files, dir)
      await files.write(path, input.content)
    } catch (err) {
      // Rejecting is the contract: the spill policy keeps the inline
      // result on a failure, which is a bounded answer, where a locator
      // pointing at a file that was never written is a dead end the
      // model cannot tell from a real one.
      throw new Error(`mirage: cannot write spill artifact to ${path}`, { cause: err })
    }
    return {
      locator: SpillLocator(path),
      bytes: Buffer.byteLength(input.content, 'utf8'),
      retrievalHint: 'Use read with offset/limit, or grep this workspace path to search within it.',
    }
```

</details>

#### 缺口

- 未运行真实远端的长输出、取消及失败恢复
  **影响**：不能承诺底层作业终止与全部输出可回查
  **进一步探讨**：用无网络依赖的短任务核对结束标记，再验证有限响应和文件可重读

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 权限与人工审批分别由谁担保？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

文件写入口检查显式读模式，权限提示只在全虚拟的工作区配置下声称同宿主的可写工作区边界。对于全虚拟 shell，会话在读模式下切到按源会话进一步收窄的派生视图，并保留既有过滤、变量可见性和命令规则等限制。服务端模式下，适配器没有探查远端运行器能力的保证，不声称自己的本地通道收窄能替代远端环境的授权；部署方应单独核验服务端。服务自行拥有本地工作区时才默认装配人工审批桥。审批工具只有本次允许才通过，拒绝、取消或审批服务不可用都会拒；缺少 approver 时保持待决，由嵌入方负责处理，不能从没有对话框推断许可。保持文件、shell、远端服务角色和执行器授权各自独立复核，对采用才有依据。

#### 证据与依据

**依据 1 · 源码核查**：[typescript/packages/dsh/src/fs.ts:365-393](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L365-L393)

对权限事实的声明及文件突变拒绝。

<details>
<summary>查看原文（29行）</summary>

```text
   *
   * The two seams sit over one world, so answering differently here
   * would let dsh fence a bash write and wave an identical `ctx.fs`
   * write straight through.
   */
  override get sandboxMode(): FileSystem['sandboxMode'] {
    return this.ctx.mirage.vfsOnly ? 'workspace-write' : undefined
  }

  /**
   * Refuse a mutation the call's sandbox policy does not allow.
   *
   * `workspaceRoot` is deliberately not consulted: it is a directory on
   * the harness's own machine, so containment against it says nothing
   * about this world. The mounts and their modes are the boundary, and
   * `read-only` is the one mode that narrows them further. Wording and
   * code mirror `dsh-fs-sandbox`, so the tool layer renders one denial
   * marker whichever backend refused.
   *
   * @param policy the per-call policy, absent for an unguarded mutation.
   * @param displayPath the path to name in the refusal.
   */
  private assertMutable(policy: SandboxPolicy, displayPath: string): void {
    if (policy?.mode !== 'read-only') return
    throw new FsError(
      `cannot write "${displayPath}": file access denied under read-only mode`,
      'FS_SANDBOX_DENIED',
    )
  }
```

</details>

**依据 2 · 源码核查**：[typescript/packages/dsh/src/shell.ts:688-720](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/shell.ts#L688-L720)

全虚拟模式对 shell 过滤和实际会话选择的条件。

<details>
<summary>查看原文（33行）</summary>

```text
  override get sandboxMode(): ShellExecutor['sandboxMode'] {
    return this.ctx.mirage.vfsOnly ? 'workspace-write' : undefined
  }

  /**
   * The mode this one call runs under: the policy the caller resolved
   * for it, or this executor's own default when the call carried none.
   * Undefined keeps the "no claim" answer for a world some runtime can
   * act outside of, where no mode would be true.
   *
   * @param spec the resolved spec whose policy is being read.
   * @returns the effective mode, or undefined when nothing is claimed.
   */
  private modeFor(spec: ShellExecSpec): ShellExecutor['sandboxMode'] {
    const declared = this.sandboxMode
    if (declared === undefined) return undefined
    return spec.sandboxPolicy?.mode ?? declared
  }

  /**
   * The session this call runs in: the read-only twin when the policy
   * confines it to reads, else this executor's own binding.
   *
   * `workspace-write` and `danger-full-access` both run in the ordinary
   * session, because the mounts and their modes already are the
   * workspace boundary and mirage has nothing wider to grant.
   *
   * @param spec the resolved spec whose policy selects the session.
   * @returns the session id to execute under, or undefined for the default.
   */
  private async sessionFor(spec: ShellExecSpec): Promise<string | undefined> {
    if (this.modeFor(spec) !== 'read-only') return this.sessionId
    return this.readOnlySession()
```

</details>

**依据 3 · 源码核查**：[typescript/packages/dsh/src/shell.ts:925-944](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/shell.ts#L925-L944)

构造继承原有约束的本地只读视图。

<details>
<summary>查看原文（20行）</summary>

```text
  private async provisionReadOnly(): Promise<string> {
    const ws = await this.workspace()
    const sessionId = `${this.sessionId ?? 'mirage-dsh'}::read-only`
    await ws.ensureSessionsLoaded()
    if (ws.listSessions().some((s) => s.sessionId === sessionId)) return sessionId
    const source = ws.getSession(this.sessionId ?? ws.defaultSessionId)
    const grants: Record<string, string> = {}
    for (const entry of ws.mounts()) {
      grants[entry.prefix] = rstripSlash(entry.prefix) === SINK_PREFIX ? 'exec' : 'read'
    }
    const hidden = source.visibility.paths
    const hide = [...(hidden?.paths ?? []), ...(hidden?.patterns ?? [])]
    const twin = ws.createSession(sessionId, {
      mounts: grants,
      ...(hide.length > 0 ? { permissions: { paths: { hide } } } : {}),
    })
    twin.commands = source.commands
    twin.visibility = { ...twin.visibility, vars: source.visibility.vars }
    setCwd(twin, this.workdir)
    return sessionId
```

</details>

**依据 4 · 源码核查**：[typescript/packages/dsh/src/service.ts:249-267](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/service.ts#L249-L267)

本地自建工作区的默认审批处理。

<details>
<summary>查看原文（19行）</summary>

```text
    if (config.profiles !== undefined) {
      if (options.profiles !== undefined) {
        throw new Error('mirage: pass profiles or workspaceOptions.profiles, not both')
      }
      options.profiles = parseProfiles(config.profiles)
    }
    if (config.profile !== undefined) {
      if (options.profile !== undefined) {
        throw new Error('mirage: pass profile or workspaceOptions.profile, not both')
      }
      options.profile = config.profile
    }
    // How an asked line gets answered. Installed for every service-owned
    // workspace rather than only under a composed `ctx.approval`, because
    // the two are one answer to mirage (an unset `onAsk` and a handler
    // returning null both leave the ask pending) and installing always is
    // what finds an approver composed after this plugin. An explicit
    // `workspaceOptions.onAsk` is the embedder's decision and stands.
    options.onAsk ??= askThroughApproval(ctx)
```

</details>

**依据 5 · 源码核查**：[typescript/packages/dsh/src/approval.ts:160-174](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/approval.ts#L160-L174)

只有本次允许通过，未配置保持待决。

<details>
<summary>查看原文（15行）</summary>

```text
export function askThroughApproval(ctx: Context): AskHandler {
  return async (record: Decision, signal?: AbortSignal): Promise<Decision | null> => {
    const approver = approverOf(ctx)
    if (approver === null) return null
    const outcome = await approver.request({
      agent: undefined,
      toolName: APPROVAL_TOOL_NAME,
      callId: record.id,
      reason: approvalReason(record),
      ...(signal !== undefined ? { signal } : {}),
    })
    const verb = outcome === 'allowed-once' ? Outcome.ALLOW : Outcome.DENY
    return { ...record, outcome: verb, scope: Scope.ONCE }
  }
}
```

</details>

**依据 6 · 源码核查**：[typescript/packages/dsh/src/remote/service.ts:51-67](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/remote/service.ts#L51-L67)

远程专用 service 不具备本地能力声明。

<details>
<summary>查看原文（17行）</summary>

```text
export class RemoteMirageService extends Service implements MirageWorld {
  static readonly provide = 'mirage'

  readonly remote: MirageClient
  readonly ready: Promise<Workspace> = remoteOnly()
  readonly workspaceIfReady: Workspace | null = null
  readonly vfsOnly = false

  constructor(ctx: Context, config: RemoteMirageConfig) {
    super(ctx, 'mirage')
    this.remote = new MirageClient(config.remote)
  }

  get workspace(): Workspace {
    throw new Error(ON_SERVER)
  }

```

</details>

#### 缺口

- 没有独立验证实际远端角色和数据访问
  **影响**：不支持安全隔离强度或替代宿主审批的结论
  **进一步探讨**：始终用合成数据与正常权限操作验收只读、审批拒绝和所有者边界

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · Subprocess 提供什么能力和停止范围？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

补丁会插入 MirageSubprocess provider，而不只替换 Bash。该 provider 负责受管本地工作区内的 argv 运行、输入输出和句柄回收，单独检查命令参数、工作目录和输出配置。释放时停止再接单，发出终止并等待已管理句柄退出。终端能力不可从 posix 环境标签判断，交互终端分配明确拒绝。它也拒绝远端工作区或可跑原生命令而无法追踪系统后代的世界。与 shell 能调用远端服务同时成立的事实是，远端不能将实际进程表借给本地 subprocess API。依赖交互终端、额外控制流或原生进程后代清理的工具仍须保留原宿主路径。与基线里仅承诺文件和 shell 的分析相比，当前范围多了一条明确的受管执行路径和拒绝边界，实际插件生态兼容未测。

#### 证据与依据

**依据 1 · 源码核查**：[typescript/packages/dsh/cordis.patch.yml:128-138](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/cordis.patch.yml#L128-L138)

新增能力路径实际被挂载。

<details>
<summary>查看原文（11行）</summary>

```text
    - id: mirage-fs
      name: '@struktoai/mirage-dsh/fs'

    - id: mirage-subprocess
      name: '@struktoai/mirage-dsh/subprocess'

    - id: mirage-shell
      name: '@struktoai/mirage-dsh/shell'

    - id: mirage-spill
      name: '@struktoai/mirage-dsh/spill-store'
```

</details>

**依据 2 · 源码核查**：[typescript/packages/dsh/src/subprocess.ts:50-79](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/subprocess.ts#L50-L79)

注入及卸载回收。

<details>
<summary>查看原文（30行）</summary>

```text
export class MirageSubprocess extends SubprocessRuntime {
  static readonly inject = ['mirage']
  private readonly handles = new Set<SubprocessHandle>()
  private closed = false
  constructor(
    ctx: Context,
    private readonly config: MirageSubprocessConfig = {},
  ) {
    super(ctx)
    ctx.effect(() => async () => {
      this.closed = true
      const handles = [...this.handles]
      for (const handle of handles) handle.terminate()
      await Promise.all(handles.map((handle) => handle.waitForExit()))
    })
  }

  async resolveExecutable(
    command: string,
    env?: Readonly<Record<string, string>>,
    signal?: AbortSignal,
  ): Promise<string> {
    if (command.includes('/') && !command.startsWith('/'))
      throw new Error('relative executable paths are unsupported')
    signal?.throwIfAborted()
    this.checkWorld()
    const ws = await this.ctx.mirage.ready
    const child = ws.spawn(
      { argv: ['which', command], ...(env === undefined ? {} : { env }) },
      this.config.sessionId,
```

</details>

**依据 3 · 源码核查**：[typescript/packages/dsh/src/subprocess.ts:100-123](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/subprocess.ts#L100-L123)

参数、目录和控制通道拒绝。

<details>
<summary>查看原文（24行）</summary>

```text
  spawn(spec: SubprocessSpawnSpec): SubprocessHandle {
    spec.signal?.throwIfAborted()
    this.checkWorld()
    if (this.closed) throw new Error('subprocess service is closed')
    if (
      spec.argv.length === 0 ||
      !spec.argv[0] ||
      spec.argv.some((arg) => typeof arg !== 'string' || arg.includes('\0'))
    )
      throw new SubprocessError(
        'invalid argv: expected a non-empty program name at argv[0] and no NUL bytes',
        'SUBPROCESS_INVALID_ARGV',
      )
    if (!spec.cwd.startsWith('/') || spec.cwd.includes('\0'))
      throw new Error('cwd must be an absolute workspace path')
    if (!Number.isFinite(spec.graceMs) || spec.graceMs <= 0 || spec.graceMs > 2147483647)
      throw new Error('invalid graceMs')
    validateOutput(spec.stdio.stdout)
    validateOutput(spec.stdio.stderr)
    if (spec.stdio.control !== undefined)
      throw new Error(
        'a control channel is unsupported: a workspace process inherits no descriptors',
      )
    const env: Record<string, string> = {}
```

</details>

**依据 4 · 源码核查**：[typescript/packages/dsh/src/subprocess.ts:173-199](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/subprocess.ts#L173-L199)

数据流与等待的实际接线。

<details>
<summary>查看原文（27行）</summary>

```text
          this.config.sessionId,
        )
        const launched = child
        let finished = false
        void launched.wait().then(() => {
          finished = true
          stdin?.end()
        })
        const feed = async () => {
          try {
            if (stdin !== undefined)
              for await (const chunk of stdin)
                await launched.stdin.write(new Uint8Array(chunk as Buffer))
            else if (typeof spec.stdio.stdin === 'object')
              await launched.stdin.write(new TextEncoder().encode(spec.stdio.stdin.data))
          } catch (error) {
            if (!finished && !cancelled) throw error
          } finally {
            launched.stdin.close()
          }
        }
        const [info] = await Promise.all([
          launched.wait(),
          feed(),
          drain(launched.stdout, stdout, outTail, process.stdout),
          drain(launched.stderr, stderr, errTail, process.stderr),
        ])
```

</details>

**依据 5 · 源码核查**：[typescript/packages/dsh/src/subprocess.ts:244-261](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/subprocess.ts#L244-L261)

PTY、远端与原生后代追踪不支持。

<details>
<summary>查看原文（18行）</summary>

```text
  terminalEnvironment(signal?: AbortSignal): Promise<SubprocessTerminalEnvironment> {
    signal?.throwIfAborted()
    return Promise.resolve({ platform: 'posix' })
  }

  spawnTerminal(_spec: SubprocessTerminalSpawnSpec): Promise<SubprocessTerminalHandle> {
    return Promise.reject(new Error('Mirage has no terminal allocation capability'))
  }
  private checkWorld(): void {
    if (this.ctx.mirage.remote !== null)
      throw new Error(
        'Mirage subprocess supervises a workspace in this process; a remote workspace has no process table here',
      )
    if (!this.ctx.mirage.vfsOnly)
      throw new Error(
        'Mirage subprocess requires workspace runtimes; native descendant tracking is unavailable',
      )
  }
```

</details>

#### 缺口

- 没有通过宿主工具跑子进程或观察真实关停
  **影响**：不能据接口担保任何任务均能安全停止
  **进一步探讨**：在隔离的受管 VFS 世界用无副作用命令验证退出、控制信道拒绝和记录

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 怎样用合成任务判断是否适合迁移？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已有 Mirage 挂载并需要 DSH 文件与命令共享同一受管数据集的人，可以在独立 profile 先读小型合成文件和一段已知的较长输出。与手动下载素材后用原生命令比较文件身份、输出可恢复性和人工操作。额外验证同一工作区的 cwd、缺少挂载、读权限和正确显示审批拒绝；需要移动时对照源及目标。暂停远端转接单独测本地，再检查远端服务版本、角色及结束声明。假设是加载时用非破坏性检查交叉比对文件、shell 和 spill，可减少把自己放错世界的排障，已具备的适配层错误和 cwd 提示也可能足以发现问题。若路径指向无法解释、输出无法重读、工具依赖 PTY 或授权不明确，就停止将真实数据源接入，撤回该测试配置而继续使用原生 provider。成本发生在维护挂载、远端基础设施、状态排查及退出，尚无整体用时或费用测量。

#### 证据与依据

**依据 1 · 源码核查**：[typescript/packages/dsh/src/fs.ts:272-281](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/fs.ts#L272-L281)

可核对的 cwd 记账。

<details>
<summary>查看原文（10行）</summary>

```text
  private async placeInWorld(session: WorkingDirectorySession, signal: AbortSignal): Promise<void> {
    const owner = workingDirectoryOf(this.ctx)
    if (owner === null) return
    const recorded = owner.get(session)
    if (await this.isWorldDirectory(recorded, signal)) return
    const twin = this.processPathFromHostPath(session.header.cwd ?? owner.defaultDirectory)
    const place =
      twin !== undefined && (await this.isWorldDirectory(twin, signal)) ? twin : this.cwd
    if (place !== recorded) session.append('working-directory/change', { cwd: place })
  }
```

</details>

**依据 2 · 源码核查**：[typescript/packages/dsh/src/spill-store.ts:137-156](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/spill-store.ts#L137-L156)

使结果路径可从工具返回重读。

<details>
<summary>查看原文（20行）</summary>

```text
    const dir = posix.join(this.dir, sessionDirName(input.owner.sessionId))
    // Derived from the suggested name, never equal to it: the random
    // prefix is what keeps two results with one suggested name apart.
    const name = `${randomBytes(NAME_PREFIX_BYTES).toString('hex')}-${encodeSegment(input.suggestedName)}`
    const path = posix.join(dir, name)
    try {
      await ensureDirPath(files, dir)
      await files.write(path, input.content)
    } catch (err) {
      // Rejecting is the contract: the spill policy keeps the inline
      // result on a failure, which is a bounded answer, where a locator
      // pointing at a file that was never written is a dead end the
      // model cannot tell from a real one.
      throw new Error(`mirage: cannot write spill artifact to ${path}`, { cause: err })
    }
    return {
      locator: SpillLocator(path),
      bytes: Buffer.byteLength(input.content, 'utf8'),
      retrievalHint: 'Use read with offset/limit, or grep this workspace path to search within it.',
    }
```

</details>

**依据 3 · 源码核查**：[typescript/packages/dsh/src/subprocess.ts:244-261](https://github.com/strukto-ai/mirage/blob/de96e37ac5faf0894d46c490a9fb5dee5e652270/typescript/packages/dsh/src/subprocess.ts#L244-L261)

可提前排除必须 PTY 或远端进程的用法。

<details>
<summary>查看原文（18行）</summary>

```text
  terminalEnvironment(signal?: AbortSignal): Promise<SubprocessTerminalEnvironment> {
    signal?.throwIfAborted()
    return Promise.resolve({ platform: 'posix' })
  }

  spawnTerminal(_spec: SubprocessTerminalSpawnSpec): Promise<SubprocessTerminalHandle> {
    return Promise.reject(new Error('Mirage has no terminal allocation capability'))
  }
  private checkWorld(): void {
    if (this.ctx.mirage.remote !== null)
      throw new Error(
        'Mirage subprocess supervises a workspace in this process; a remote workspace has no process table here',
      )
    if (!this.ctx.mirage.vfsOnly)
      throw new Error(
        'Mirage subprocess requires workspace runtimes; native descendant tracking is unavailable',
      )
  }
```

</details>

#### 缺口

- 没有同任务耗时、维护成本及用户反馈
  **影响**：只能判断有回退路径的小范围试用
  **进一步探讨**：确认同文件二种接口、可重读输出和拒绝情况；比较原生基线的人工步骤

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
