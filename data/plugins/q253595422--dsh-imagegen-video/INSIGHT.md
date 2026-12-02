# DSH 图像视频工作室

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[88d55f2](https://github.com/q253595422/dsh-imagegen-video/tree/88d55f2f926a76b0920a40073e01f50d285a0a7a)

<!-- BEGIN META -->
[![GitHub ★ 126](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=126&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/q253595422/dsh-imagegen-video) [![npm 30d 11,257](https://img.shields.io/static/v1?label=npm+30d&message=11%2C257&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@q253595422/dsh-imagegen-video) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@q253595422/dsh-imagegen-video)
<!-- END META -->

> **功能**：在 DSH 管理图片、画布提案和镜头状态。

> **亮点**：在 DSH 管理图片、画布提案和镜头状态。 [Q01](#research-q01)

> **主要限制**：本地取消仍可能发生远程使用。[Q02](#research-q02)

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
  - [Q01 · 统一工作室怎样减少素材往返？](#detail-section-11)
  - [Q02 · 提案、异步取消和完成该怎样判定？](#detail-section-12)
  - [Q03 · 如何限定试用与退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复通过 DSH 交付视觉素材的制作人员

原图像工具和单独镜头计划。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工作室 | 画布、图像和视频任务 | 需 DSH 与允许的生成服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与已授权生成服务 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 与已授权生成服务 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 管理图片、画布提案和镜头状态。 | 实际收益未测 |

> **思考**：本地取消仍可能发生远程使用。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 管理图片、画布提案和镜头状态。 [Q01](#research-q01)

接受画布提案先核最新文档。提案失效时清候选并给确定错误，写入冲突保留可重试语义。视频本地取消先置 cancelled，远端取消先 pending，失败为 unconfirmed，网络停止和账务独立。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地取消仍可能发生远程使用。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在 DSH 反复管理素材的设计人员可先用两段公开镜头试用。相比独立生成再手动归档，工作室保留画布提案和镜头取消状态。若远程终态或提案状态无法核实，就回原素材工作流。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/canvas-proposal-store.ts、src/video-task-queue.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用公开素材和小镜头检查任务记录、提案冲突、预览和供应商响应。取消后按供应商实账确认，撤试用后先回原生成或原素材流程；本地执行引擎依赖和超时边界仍需单独测试。

**分析版本**

- **仓库**：[q253595422/dsh-imagegen-video](https://github.com/q253595422/dsh-imagegen-video)
- **版本号**：1.35.1（[固定提交 88d55f2](https://github.com/q253595422/dsh-imagegen-video/tree/88d55f2f926a76b0920a40073e01f50d285a0a7a)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以相同素材核耗时与费用及恢复。[Q03](#research-q03)

用公开素材和小镜头检查任务记录、提案冲突、预览和供应商响应。取消后按供应商实账确认，撤试用后先回原生成或原素材流程；本地执行引擎依赖和超时边界仍需单独测试。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 99 | 12516 | — | — | 219681 |
| .mjs | source | 99 | 51190 | 36902 | 11450 | — |
| .js | source | 2 | 229 | 143 | 72 | — |
| .ts | source | 173 | 61552 | 43335 | 15114 | — |
| .mjs | test | 1 | 100 | 92 | 0 | — |
| .tsx | source | 66 | 34370 | 26719 | 6528 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/q253595422/dsh-imagegen-video/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/q253595422/dsh-imagegen-video/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/q253595422/dsh-imagegen-video/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 管理图片、画布提案和镜头状态。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 统一工作室怎样减少素材往返？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

设计人员可在 DSH 内组合图像、镜头和画布，固定版体现在多个独立 Host 组件和实际 Web 路由上。相比单次生成后复制资产，可在同一工作区审核变化；质量仍需按镜头检验。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-12](https://github.com/q253595422/dsh-imagegen-video/blob/88d55f2f926a76b0920a40073e01f50d285a0a7a/cordis.patch.yml#L1-L12)

各模块独立挂载。

<details>
<summary>查看原文（12行）</summary>

```text
# Shared settings and workspace browser entry, followed by independent host components.
- insert:
    - id: imagegen
      name: '@q253595422/dsh-imagegen-video'
    - id: imagegen-image
      name: '@q253595422/dsh-imagegen-video/image'
    - id: imagegen-video
      name: '@q253595422/dsh-imagegen-video/video'
    - id: imagegen-canvas
      name: '@q253595422/dsh-imagegen-video/canvas'
    - id: imagegen-gallery
      name: '@q253595422/dsh-imagegen-video/gallery'
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1203-1207](https://github.com/q253595422/dsh-imagegen-video/blob/88d55f2f926a76b0920a40073e01f50d285a0a7a/src/index.ts#L1203-L1207)

实际路由注册与关闭。

```text
        const disposeRoutes = sctx.provide(ROUTE_SERVICE, { routes })
        const disposers = routes.filter(route => routeComponent(route.path) === 'core').map(route => sctx.webServer.register(route))
        return () => { disposeRoutes(); for (const dispose of disposers) dispose() }
      }, 'dsh-imagegen: core routes',
    )
```

#### 缺口

- 画布任务效果未验证
  **影响**：用户可能仍在原工具完成最终交付
  **进一步探讨**：用相同两镜头公开素材对照原流程

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 提案、异步取消和完成该怎样判定？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

接受画布提案先核最新文档。提案失效时清候选并给确定错误，写入冲突保留可重试语义。视频本地取消先置 cancelled，远端取消先 pending，失败为 unconfirmed，网络停止和账务独立。

#### 证据与依据

**依据 1 · 源码核查**：[src/canvas-proposal-store.ts:183-224](https://github.com/q253595422/dsh-imagegen-video/blob/88d55f2f926a76b0920a40073e01f50d285a0a7a/src/canvas-proposal-store.ts#L183-L224)

新提案约束和失败。

<details>
<summary>查看原文（42行）</summary>

```text
  async acceptOne(canvasId: string, proposalId: string, store: CanvasStore = canvasStore): Promise<AcceptResult> {
    const pending = await this.list(canvasId)
    const proposal = pending.find(item => item.id === proposalId)
    if (proposal === undefined) return { ok: false, code: 'not-found', message: '该改动已处理或不存在' }

    const current = await store.read(canvasId)
    if (current === undefined) return { ok: false, code: 'not-found', message: '画布不存在' }

    const next = ProposalStore.apply(current, proposal.change)
    // `apply` 只保证「差分能应用」，不保证结果是一份合法文档：老版本的提案
    // 或手工改过的文件可能带着文档校验器挡掉的字段（`title` 不是字符串是最
    // 典型的一个）。不在这里拦住，`store.save` 会抛「malformed canvas
    // document」——那句话对用户没有意义，而且这条提案永远应用不了却一直占着
    // 队首。与下面那条分支同等处理：它已不可能再生效，移除并如实说明。
    if (next === undefined || coerceDocument(next) === undefined) {
      // 这条提案已经不可能再生效：`apply` 是纯函数，只要文档还缺它点名的
      // 节点/连线，以后每一次都会失败。留着它没有意义——它是队列的头，而
      // 界面只让用户点队首那一条，于是后面所有**本来能应用**的提案全被它
      // 挡住，用户只能自己想到去点「丢弃」才能继续。探针实测过：连点三次
      // 「接受」都是同一条 proposal-stale，队列一动不动。
      //
      // 删掉它而不是只报错：这也是「接受失败」与「接受成功」唯一的区别被
      // 保留的地方——错误照旧报给用户（他需要知道这条改动没生效），但这把
      // 卡住队列的钥匙由服务端自己收走。
      await this.remove(proposal.id)
      return {
        ok: false,
        code: 'proposal-stale',
        message: '这条改动引用的节点已经不在画布上了（可能被删掉了），无法应用。它已从待确认列表里移除，后面的改动可以继续。',
      }
    }

    try {
      const saved = await store.save(next, current.revision)
      await this.remove(proposal.id)
      return { ok: true, document: saved }
    } catch (error) {
      // 冲突要单独归类：客户端按这个码提示「画布刚被改过，重试一次」。
      if (error instanceof CanvasConflictError) {
        return { ok: false, code: 'canvas-conflict', message: '画布刚刚被改动过，这条改动没有写入。再试一次。' }
      }
      return { ok: false, code: 'canvas-failed', message: error instanceof Error ? error.message : String(error) }
```

</details>

**依据 2 · 源码核查**：[src/video-task-queue.ts:218-254](https://github.com/q253595422/dsh-imagegen-video/blob/88d55f2f926a76b0920a40073e01f50d285a0a7a/src/video-task-queue.ts#L218-L254)

本地和远程取消状态。

<details>
<summary>查看原文（37行）</summary>

```text
  cancel(id: string): VideoTask | undefined {
    const task = this.tasks.find(item => item.id === id)
    if (task === undefined || task.status === 'completed' || task.status === 'failed' || task.status === 'cancelled') return task
    task.status = 'cancelled'
    task.finishedAt = Date.now()
    task.remoteCancel = 'pending'
    this.controllers.get(id)?.abort()
    this.publish(task)
    this.trimTerminal()
    // The record stays until the remote attempt answered: if this process dies
    // while the provider is still rendering, the next start must find it (and
    // must NOT resume it — a cancelled task is never re-queued).
    void this.settleRemoteCancel(task)
    this.drain()
    return this.snapshot(task)
  }

  /** Ask the provider to stop, then record the honest answer on the task. */
  private async settleRemoteCancel(task: VideoTask): Promise<void> {
    let outcome: VideoCancelState
    try {
      outcome = task.remoteTaskId === undefined ? 'unsupported' : await this.hooks.cancelRemote(this.snapshot(task))
    } catch (error) {
      // A failed cancel must not resurrect the task, but it must not claim success
      // either: "the request never landed" is exactly `unconfirmed`.
      this.hooks.recordFailure({
        taskId: task.id,
        model: task.request.model,
        mode: task.request.mode,
        message: error instanceof Error ? error.message : String(error),
        code: 'video-cancel-failed',
      })
      outcome = 'unconfirmed'
    }
    const live = this.tasks.find(item => item.id === task.id)
    if (live !== undefined) {
      live.remoteCancel = outcome
```

</details>

#### 缺口

- 重启、远端账务和版本冲突未验证
  **影响**：本地取消仍可能发生远程使用
  **进一步探讨**：用模拟端点分离完成、失败和取消回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何限定试用与退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用公开素材和小镜头检查任务记录、提案冲突、预览和供应商响应。取消后按供应商实账确认，撤试用后先回原生成或原素材流程；本地执行引擎依赖和超时边界仍需单独测试。

#### 证据与依据

**依据 1 · 源码核查**：[src/video-task-queue.ts:235-254](https://github.com/q253595422/dsh-imagegen-video/blob/88d55f2f926a76b0920a40073e01f50d285a0a7a/src/video-task-queue.ts#L235-L254)

独立供应商取消终态。

<details>
<summary>查看原文（20行）</summary>

```text
  /** Ask the provider to stop, then record the honest answer on the task. */
  private async settleRemoteCancel(task: VideoTask): Promise<void> {
    let outcome: VideoCancelState
    try {
      outcome = task.remoteTaskId === undefined ? 'unsupported' : await this.hooks.cancelRemote(this.snapshot(task))
    } catch (error) {
      // A failed cancel must not resurrect the task, but it must not claim success
      // either: "the request never landed" is exactly `unconfirmed`.
      this.hooks.recordFailure({
        taskId: task.id,
        model: task.request.model,
        mode: task.request.mode,
        message: error instanceof Error ? error.message : String(error),
        code: 'video-cancel-failed',
      })
      outcome = 'unconfirmed'
    }
    const live = this.tasks.find(item => item.id === task.id)
    if (live !== undefined) {
      live.remoteCancel = outcome
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1203-1207](https://github.com/q253595422/dsh-imagegen-video/blob/88d55f2f926a76b0920a40073e01f50d285a0a7a/src/index.ts#L1203-L1207)

界面路由可独立撤销。

```text
        const disposeRoutes = sctx.provide(ROUTE_SERVICE, { routes })
        const disposers = routes.filter(route => routeComponent(route.path) === 'core').map(route => sctx.webServer.register(route))
        return () => { disposeRoutes(); for (const dispose of disposers) dispose() }
      }, 'dsh-imagegen: core routes',
    )
```

#### 缺口

- 本地渲染超时与最终费用未运行
  **影响**：一次主机成功不保证完整项目
  **进一步探讨**：以相同素材核耗时与费用及恢复

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
