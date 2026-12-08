# DSH Blender Plugin

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[029b0c5](https://github.com/sixtysevenlf/dsh-blender-plugin/tree/029b0c598cc50a5b3093905c68c87646d2d27e47)

<!-- BEGIN META -->
[![GitHub ★ 2,449](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C449&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sixtysevenlf/dsh-blender-plugin) [![npm 30d 15,042](https://img.shields.io/static/v1?label=npm+30d&message=15%2C042&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin)
<!-- END META -->

> **功能**：在 DSH 中驱动 Blender，管理会话、操作、观察、渲染作业与场景检查。

> **亮点**：[Q01](#research-q01) 将长作业和其他操作分进可调用的 DSH 入口，通过作业标识回查。[Q02](#research-q02) 的质量门回执能核对跑了哪些检查。

> **主要限制**：[Q02](#research-q02) 中终态、取消和质量门属于独立证据，导出还会挑选或跳过对象。只有一个文件或一个回执不能完成交付验证。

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
  - [Q01 · 六个 DSH 入口如何把预览作业交给 Blender？](#detail-section-11)
  - [Q02 · 等待、取消和验收回执分别证明了什么？](#detail-section-12)
  - [Q03 · MiniMax 适配能说明哪个宿主接口可移植？](#detail-section-13)
  - [Q04 · 怎样与手工 Blender 对照，验证可重放交付是否划算？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复核对 Blender 场景预览和交付工件的维护者，要能追查一次作业及其验收覆盖。

在 Blender 界面手工跑渲染，再记录场景、相机、作业进度和检查单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 作业提交与回查 | 跟踪长渲染或无头任务 | 需要可用 Gateway，提交不等同终态 |
| 会话与观察 | 定位场景、查看输出 | 依赖 Blender 和匹配运行端 |
| 门规则及交付 | 检查覆盖与选择工件 | 核对强制门与导出实际范围 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的 DSH、Node 与宿主服务 | 必需 | 激活工具 | 诊断或返回 Blender |
| 可达本机 Gateway、Blender 与目标场景 | 实际作业必需 | 处理作业、读写场景 | 保持原件，停止重试 |
| 可判定的门规范 | 交付核查所需 | 证实检查覆盖 | 保留跳过理由，先不发布 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 操作者保留场景副本与验收清单 | 核场景与输出路径 |
| 运行 | 提交预览并按作业标识查结果 | 超时独立回查终态 |
| 验收 | 读质量门覆盖并重新打开产物 | 状态、场景或质量不一致时回原工具 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地 Blender 和网关 | 配置宿主、授权和输出目录 | 搭建时间未知 |
| 持续 | 渲染、磁盘及模型 | 看终态、复核覆盖 | 每份合格产物的成本未知 |
| 失败 | 保留副本及部分工件 | 排查进程和状态并恢复 | 实际中断代价未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 作业回查 | 队列角色与终态可读 | 执行成功率 |
| 质量核对 | 按门汇总检查与放行结果 | 场景质量和后续导入是否满足验收 |

> **思考**：[Q02](#research-q02) 中终态、取消和质量门属于独立证据，导出还会挑选或跳过对象。只有一个文件或一个回执不能完成交付验证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将长作业和其他操作分进可调用的 DSH 入口，通过作业标识回查。[Q02](#research-q02) 的质量门回执能核对跑了哪些检查。

宿主入口、队列调用和质量判定解耦，可分别诊断；MiniMax 的适配依赖其他版本与宿主接口，不能借 DSH 注册证明兼容。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 中终态、取消和质量门属于独立证据，导出还会挑选或跳过对象。只有一个文件或一个回执不能完成交付验证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用已知网格的副本试一个短作业，核对停止语义及门覆盖后再考虑交付任务。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认工具注册、队列及质量门，但未验证 Blender 或跨宿主运行。

- 已检查：作者 README、包清单、源码路径 src/plugin.ts、src/tools/index.ts、src/tools/run/execute.ts、runtime/services/jobs/surface.ts、runtime/services/jobs/queue.ts、blender/python/dsh_blender_runtime/core/gate_impl/run.py、blender/python/dsh_blender_runtime/export/deliver_impl/export.py、mcode-adapter/README.md、mcode-adapter/mcp/server.mjs、src/plugin-surfaces.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Host、作业、门和相邻非 DSH 适配的有限源码核查。未穷尽所有 Blender 算子。
- 下一步：未执行目标插件或 Blender。按所列合成样本和人工路径对照验收。

**分析版本**

- **仓库**：[sixtysevenlf/dsh-blender-plugin](https://github.com/sixtysevenlf/dsh-blender-plugin)
- **版本号**：3.1.0-alpha.1（[固定提交 029b0c5](https://github.com/sixtysevenlf/dsh-blender-plugin/tree/029b0c598cc50a5b3093905c68c87646d2d27e47)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议用场景版本及导出对象指纹绑定作业和质量门回执。用可控缺陷场景检查误交付与重跑负担，尚未验证。

未执行目标插件或 Blender。按所列合成样本和人工路径对照验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 194 | 30847 | — | — | 561630 |
| .md | example | 2 | 67 | — | — | 807 |
| .mjs | source | 67 | 16960 | 14238 | 1945 | — |
| .ts | source | 310 | 49536 | 43381 | 3705 | — |
| .js | source | 1 | 3578 | 3254 | 197 | — |
| .md | test | 3 | 576 | — | — | 22309 |
| .ts | test | 226 | 37743 | 33932 | 1100 | — |
| .mjs | test | 16 | 5161 | 4578 | 318 | — |

</details>

**活跃度**

[![Issue 未关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/sixtysevenlf/dsh-blender-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=20&color=737b86&logo=github)](https://github.com/sixtysevenlf/dsh-blender-plugin/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/sixtysevenlf/dsh-blender-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 调度一个 Blender 预览或交付任务时，作业状态、停止回执和质量门分别给出什么可依赖的证据？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 六个 DSH 入口如何把预览作业交给 Blender？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

常在 Blender 中重复换视角、渲染并待产物的人可以把长操作交给 DSH 作业入口，随后用标识回查。根宿主启动时先尝试装配建模 Skill 和本地配置；模式依赖不可用时只保留诊断。正常路径先接 TUI 与后端生命周期，再注册六个工具。运行工具识别作业类型、确认 Gateway 已可用，提交时仅格式化返回的作业；网关把调用身份传入队列。这个递交和查进度的结构相对逐次手记更明确，但无法由一个提交回执判断 Blender 已完成，或模型构造的预览够用。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin.ts:167-184](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/src/plugin.ts#L167-L184)

Skill 注册及缺少 schema 的降级分支。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: HostContext, config: Config): void {
  // v2.2.0：随包 skill 自动注册（可选能力；失败不影响工具面）。
  // 放在 degraded 分支之前 —— 即使 schemastery 解析失败、工具降级，技能内容也仍然可用。
  registerBundledSkill(ctx)
  // 3.2：即使 schemastery 不可用也要把用户设置交给网关子进程。
  applyPluginSettings(config)
  // home 是唯一持久数据根：先在 apply() 里幂等创建。失败时带结构化
  // home_unwritable（doctor 的 config.home.layout 读同一结果），需要写盘的
  // 子系统各自跳过，而不是逐个炸。
  const homeLayout = ensureHostHomeLayout()
  if (!homeLayout.ok) {
    console.warn('[dsh-blender] home_unwritable: ' + JSON.stringify(homeLayout.error))
  }

  // v1.0.1（issue #10）：解析失败 ⇒ 降级但不消失（见 registerSchemaDiagnostic）。
  if (!z) {
    registerSchemaDiagnostic(ctx)
    return
```

</details>

**依据 2 · 源码核查**：[src/plugin.ts:194-205](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/src/plugin.ts#L194-L205)

GUI 许可及实际生命周期与工具装配。

<details>
<summary>查看原文（12行）</summary>

```text
  // 3.1：virtual-gui 默认不允许；面板会话内开关优先，插件重载回到配置默认。
  configureVirtualGuiPermission(cfgIn.allowVirtualGui === true)
  // 3.7：模型目录缺失时放一份中英双语 GPU-DIY 快捷说明；已存在则绝不覆盖。
  // 失败只影响可发现性，不阻断插件激活；home 不可写时跳过写盘。
  if (homeLayout.ok) ensureGpuDiyAsset()
  registerVirtualGuiPermissionRpc(ctx, port)

  // 注册顺序：TUI → 看护/后端 effects → 六个模型工具。
  // Cordis 逆序释放 effects，先注册 TUI/生命周期、后注册工具，卸载时才会先释放工具再杀后端。
  registerTuiSurface(ctx, port, cfgIn)
  registerLifecycle(ctx, port, autoStart)
  registerToolSurface(ctx, port)
```

</details>

**依据 3 · 源码核查**：[src/tools/index.ts:11-18](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/src/tools/index.ts#L11-L18)

模型工具的六个入口。

```text
export function registerTools(ctx: HostContext, port: number): void {
  // 会话 → 算子 → 执行 → 观察 → 作业 → 只读检查
  registerSession(ctx, port)
  registerOp(ctx, port)
  registerPy(ctx, port)
  registerSee(ctx, port)
  registerRun(ctx, port)
  registerInspect(ctx, port)
```

**依据 4 · 源码核查**：[src/tools/run/execute.ts:188-211](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/src/tools/run/execute.ts#L188-L211)

先探测网关，再根据请求提交。

<details>
<summary>查看原文（24行）</summary>

```text
export async function executeRun(port: number, args: Record<string, unknown>): Promise<unknown> {
  const action = text(args.action).trim() || (present(args.kind) ? 'submit' : 'list')
  if (action === 'help') return { text: runHelp() }
  if (!TOOL_ACTION_SETS.blender_run.includes(action))
    return toolError(
      'invalid_params',
      '未知 blender_run action：' + action,
      '可用：' + TOOL_ACTION_SETS.blender_run.join(' | '),
    )
  if (!(await ensureBackend(port)))
    return toolError(
      'gateway_unreachable',
      'Gateway 不可用（127.0.0.1:' + String(port) + '）',
      BACKEND_HINT,
    )
  if (action === 'tune') return tune(port, args)

  if (action === 'submit') {
    const built = submitPayload(args)
    if (typeof built === 'string')
      return toolError('invalid_params', built, 'action=help 查看 render/headless 参数')
    const body = await postQueue(port, built, 60000)
    if (body.ok !== true) return failureOf(body, action)
    return { text: formatSubmit(body.job as Record<string, unknown>) }
```

</details>

**依据 5 · 源码核查**：[runtime/services/jobs/surface.ts:41-55](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/runtime/services/jobs/surface.ts#L41-L55)

作业面显式传调用身份并返回作业记录。

<details>
<summary>查看原文（15行）</summary>

```text
    const op = String(payload.op || 'list')
    const echoed = inputOp || op
    try {
      if (op === 'start') {
        const params = { ...payload }
        delete params.op
        delete params.inputOp
        delete params.surface
        const job = this.queue.submit(caller, params)
        return { ok: true, op: echoed, job }
      }
      if (op === 'status') {
        const job = this.queue.status(caller, String(payload.id || ''))
        return job
          ? { ok: true, op: echoed, job }
```

</details>

#### 缺口

- 固定宿主、Blender addon 与 Gateway 的协同未运行。
  **影响**：不能确认目标机器可加入队列。
  **进一步探讨**：先在单机场景副本确认工具、排队、渲染回执和结果能读取。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 等待、取消和验收回执分别证明了什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

等待循环按作业身份授权，见终态才正常结束，超时仍返回当时快照及标记。取消同样先授权，旧只读记录拒绝，已终止回 alreadyFinished；其他取消路径更新账本，再丢弃运行对象。因此用户要同时看真实终态与文件是否仍在写。质量门也不同于队列状态：它把检查、跳过与降级列表分别列出，缺少门执行时不给通过。具体交付导出支持启用门，也有兼容旧流程的非强制入口和明确理由的强制越过分支；此两个分支给出的文件不可与质量门通过混为同一证据。即使通过，也应核对实际选取对象、求值失败和最终导出内容。

#### 证据与依据

**依据 1 · 源码核查**：[runtime/services/jobs/queue.ts:549-569](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/runtime/services/jobs/queue.ts#L549-L569)

等待超时与终态分离并检查权限。

<details>
<summary>查看原文（21行）</summary>

```text
  async wait(
    caller: CallerIdentity,
    id: string,
    timeoutMs = WAIT_DEFAULT_MS,
  ): Promise<Record<string, unknown>> {
    const budget = Math.max(1000, Math.min(WAIT_MAX_MS, Number(timeoutMs) || WAIT_DEFAULT_MS))
    const t0 = Date.now()
    for (;;) {
      const job = this.store.get(id)
      if (!job)
        throw new QueueError(
          queueFailure(
            'queue_unknown_job',
            'No job has id ' + id,
            'Call op=list and use an existing jobId.',
          ),
        )
      this.authorize(caller, job, 'status')
      if (terminalOf(job.state)) return { job, waitedMs: Date.now() - t0, waitTimedOut: false }
      if (Date.now() - t0 >= budget) return { job, waitedMs: Date.now() - t0, waitTimedOut: true }
      await new Promise<void>((resolve) => setTimeout(resolve, 100))
```

</details>

**依据 2 · 源码核查**：[runtime/services/jobs/queue.ts:595-626](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/runtime/services/jobs/queue.ts#L595-L626)

取消处理中区分旧记录、已结束及新状态。

<details>
<summary>查看原文（32行）</summary>

```text
  async cancel(caller: CallerIdentity, id: string): Promise<CancelResult> {
    const before = this.store.get(id)
    if (!before)
      throw new QueueError(
        queueFailure(
          'queue_unknown_job',
          'No job has id ' + id,
          'Call op=list and use an existing jobId.',
        ),
      )
    this.authorize(caller, before, 'cancel')
    if (before.readOnly)
      throw new QueueError(
        queueFailure(
          'job_read_only',
          'Job ' + id + ' came from the legacy ledger and is read-only.',
          'Use status, collect, or list; legacy rows cannot be canceled.',
        ),
      )
    if (terminalOf(before.state)) return { job: before, canceled: false, alreadyFinished: true }
    this.canceling.add(id)
    try {
      const job = await this.store.cancel(id, caller)
      this.discardRuntime(job)
      return {
        job,
        canceled: job.state === 'canceled',
        alreadyFinished: false,
      }
    } finally {
      this.canceling.delete(id)
    }
```

</details>

**依据 3 · 源码核查**：[blender/python/dsh_blender_runtime/core/gate_impl/run.py:154-177](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/blender/python/dsh_blender_runtime/core/gate_impl/run.py#L154-L177)

分列已执行、跳过、失败与降级。

<details>
<summary>查看原文（24行）</summary>

```text
def _gate_payload(sp, rows, src, md5, ov, t0):
    """三态汇总回执（verdict/coverage/skipped_note/overrides）。"""
    states = [r.get("state") for r in rows]
    verdict = _aggregate(states)
    _checked = [r["id"] for r in rows if r.get("state") in ("pass", "fail", "degraded", "error")]
    _skipped = [r["id"] for r in rows if r.get("state") == "skipped"]
    payload = {"ok": verdict == "pass", "verdict": verdict, "name": sp["name"], "units": sp["units"],
               "tolerance_mm": sp["tolerance_mm"], "spec_source": src, "spec_md5": md5,
               "gates": rows, "ran": len(rows), "total": len(sp["gates"]),
               "failed": [r["id"] for r in rows if r.get("state") in ("fail", "error")],
               "degraded": [r["id"] for r in rows if r.get("state") == "degraded"],
               # v0.9.6+ v3：跳过的门必须看得见，而且**会把顶层压成 degraded**
               # （skipped ≠ 通过；只有每门都真跑过且都过才 pass）
               "skipped": _skipped,
               "coverage": {"gates": len(sp["gates"]), "checked": len(_checked), "skipped": len(_skipped),
                            "all_gates_ran": not _skipped, "checked_ids": _checked, "skipped_ids": _skipped},
               "ms": int((time.time() - t0) * 1000),
               "note": "顶层永远读 verdict（三态）；ok 只在 pass 时为 true —— 任一门 degraded **或 skipped** ⇒"
                       "顶层 degraded（fail 优先）：跳过 ≠ 通过，也没查过的门不许读成绿；"
                       "degrade_if 命中同样判 degraded（证据不可信，见 echo）"}
    if _skipped:
        payload["skipped_note"] = ("skipped ≠ 通过：这些门没有跑（未配置来源 / 不适用）：%s ——"
                                   "v3 起 skipped 会把顶层判成 degraded（不是 pass）；"
                                   "要它们参与判定就补 args 或走 overrides" % _skipped)
```

</details>

**依据 4 · 源码核查**：[blender/python/dsh_blender_runtime/export/deliver_impl/export.py:39-66](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/blender/python/dsh_blender_runtime/export/deliver_impl/export.py#L39-L66)

强制门及失败时的返回条件。

<details>
<summary>查看原文（28行）</summary>

```text
def _dv_export_gate(require_gate, force_gate, gate_reason, gate_spec, gate_preset, gate_overrides, warn):
    """交付强制门（默认 false 兼容旧流程）；返回 (gate_rec, err)。"""
    # 交付强制门（默认 false 兼容旧流程；model_deliver / gate_deliver 会传 true）。
    # 下一个 minor 计划默认开启；现在不通过时回执明确写 gate_warning，不静默。
    if not require_gate:
        warn.append("gate_warning：require_gate=false —— 本次导出前未强制过门；流程化交付请用 gate_deliver 或 require_gate=true")
        return None, None
    gapi = getattr(_core_gate, "API", None)
    if gapi is None:
        return None, {"ok": False, "blocked": True, "error": "require_gate=true 但 core.gate 没有导出 API",
                      "hint": "确认 blender/python/dsh_blender_runtime/core/gate 完整（包根在 sys.path 上）"}
    if force_gate and not str(gate_reason or "").strip():
        return None, {"ok": False, "blocked": True,
                      "error": "force_gate=true 必须给 gate_reason（写进回执）"}
    try:
        gate_rec = gapi("run", {"spec": gate_spec, "preset": gate_preset,
                                "overrides": gate_overrides})
        if isinstance(gate_rec, str):
            gate_rec = json.loads(gate_rec)
    except Exception as e:
        return None, {"ok": False, "blocked": True,
                      "error": "gate_run 失败：%s: %s" % (type(e).__name__, str(e)[:220])}
    _gv = (gate_rec or {}).get("verdict")
    if _gv != "pass" and not force_gate:
        return None, {"ok": False, "blocked": True, "verdict": _gv, "gate": gate_rec,
                      "error": "安全门未通过（verdict=%s）：拒绝导出" % _gv,
                      "hint": "看 gate.failed/degraded/skipped；允许降级交付用 gate_deliver(allow_degraded=true)，强导必须 force_gate=true+gate_reason"}
    return gate_rec, None
```

</details>

**依据 5 · 源码核查**：[blender/python/dsh_blender_runtime/export/deliver_impl/export.py:284-304](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/blender/python/dsh_blender_runtime/export/deliver_impl/export.py#L284-L304)

门后的对象选择及跳过告警。

<details>
<summary>查看原文（21行）</summary>

```text
    gate_rec, gerr = _dv_export_gate(require_gate, force_gate, gate_reason, gate_spec,
                                     gate_preset, gate_overrides, warn)
    if gerr:
        return _dv_j(gerr)
    objs, missing, err, excluded = _dv_pick(objects, scope, include_hidden)
    if err:
        return _dv_j({"ok": False, "error": err, "dir": out_dir, "objects": objects, "scope": scope})
    if missing:
        warn.append("对象不存在（已跳过）：%s" % ", ".join(missing))
    if not objs:
        return _dv_j({"ok": False, "error": "挑到 0 个 mesh：objects/scope 都没给出有效对象，或全部被隐藏过滤（include_hidden=False）",
                      "objects": objects, "scope": scope, "excluded_hidden": excluded, "dir": out_dir})
    dg = bpy.context.evaluated_depsgraph_get()
    parts, failed, empty = _dv_collect_parts(objs, dg, warn)
    if failed:
        warn.append("求值失败（已跳过）：%s" % _dv_j(failed))
    if empty:
        warn.append("无三角面（已跳过）：%s" % ", ".join(empty))
    if not parts:
        return _dv_j({"ok": False, "error": "挑到的对象里 0 个有三角面 —— 空产出不接受（求值失败/空网格）",
                      "objects": [o.name for o in objs], "failed": failed, "empty": empty, "dir": out_dir})
```

</details>

#### 缺口

- 对中断渲染的进程、临时输出、终态一致性未在 Blender 中核验。
  **影响**：不能把账本取消推断为文件已无副作用。
  **进一步探讨**：在隔离目录中中断一份长作业，分别检查终态、进程和工件是否变化。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · MiniMax 适配能说明哪个宿主接口可移植？

**研究主题**：工程质量与复用、依赖、兼容与流程、贡献与相对优势

#### 完整回答

当前固定根是 DSH 运行入口。仓库还带有面向 MiniMax Code 的独立适配目录，入口为 stdio MCP，适配依赖标记 3.0.6。作者说明它借用上游工具程序、用简化宿主上下文接收注册，把参数和回执转成 MCP。当前 DSH 目录的六工具入口直接注册 Host，不能把适配器说明中的旧版 15 个工具算进根功能。此分离说明工具注册及渲染接口是可抽出的切面，真实移植仍需处理不同宿主权限、附件、生命周期和对应版本的上下文语义。

#### 证据与依据

**依据 1 · 作者声明**：[mcode-adapter/README.md:3-11](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/mcode-adapter/README.md#L3-L11)

作者限定旧上游与不同宿主适配。

```text
把 **dsh-blender-plugin v3.0.6**（DSH × Blender 直连插件）适配到 **MiniMax Code** 的插件包源仓库。

上游：<https://github.com/sixtysevenlf/dsh-blender-plugin>（tag `v3.0.6`，commit `59f68b4`）· npm `dsh-blender-plugin@3.0.6`。

发布位置：本适配层位于上游仓库的 `mcode-adapter/` 目录（已并入 `main`），只含适配层，不含上游运行时。

上游插件原本只能在 DeepSeek Harness（DSH）里跑：它的 15 个模型工具通过 Cordis 注册进 DSH 宿主，
工具执行时用 HTTP 打到本机后端进程（`lib/runtime/server.js`，默认 `127.0.0.1:9877`），
后端再去驱动 Blender。本仓库**不重写上游工具**，只补一层宿主适配：
```

**依据 2 · 源码核查**：[mcode-adapter/mcp/server.mjs:20-36](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/mcode-adapter/mcp/server.mjs#L20-L36)

代码把 MCP 适配器身份与上游 3.0.6 明确分开。

<details>
<summary>查看原文（17行）</summary>

```text
import { register } from 'node:module'
import { existsSync } from 'node:fs'
import path from 'node:path'
import process from 'node:process'
import { fileURLToPath, pathToFileURL } from 'node:url'

const HERE = path.dirname(fileURLToPath(import.meta.url))
const PKG_ROOT = path.resolve(HERE, '..')
const PAYLOAD = process.env.MCODE_BLENDER_PAYLOAD
  ? path.resolve(process.env.MCODE_BLENDER_PAYLOAD)
  : path.join(PKG_ROOT, 'vendor', 'dsh-blender-plugin')

const SERVER_NAME = 'mcode-blender-plugin'
const SERVER_VERSION = '0.1.0'
const UPSTREAM_VERSION = '3.0.6'
const MIN_NODE = [24, 9, 0]
const SUPPORTED_PROTOCOLS = ['2025-06-18', '2025-03-26', '2024-11-05']
```

</details>

**依据 3 · 源码核查**：[src/plugin-surfaces.ts:7-18](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/src/plugin-surfaces.ts#L7-L18)

根的工具与 TUI 由 DSH Host 装配。

<details>
<summary>查看原文（12行）</summary>

```text
export function registerTuiSurface(
  ctx: HostContext,
  port: number,
  cfgIn: Record<string, unknown>,
): void {
  // v2.6.1：dsh-TUI 宿主半边（契约 v2.3 增补）。各块按接缝是否存在启用；Web / headless 上什么都不做。
  if (cfgIn.tui !== false) registerTuiHost(ctx, { port: port, holder: HOLDER })
}

export function registerToolSurface(ctx: HostContext, port: number): void {
  // ---------- 工具面：六个模型工具按固定顺序注册（各工具的 ctx.effect 键不变） ----------
  registerTools(ctx, port)
```

</details>

**依据 4 · 源码核查**：[src/tools/index.ts:11-22](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/src/tools/index.ts#L11-L22)

当前六个实际根入口及旧名提示。

<details>
<summary>查看原文（12行）</summary>

```text
export function registerTools(ctx: HostContext, port: number): void {
  // 会话 → 算子 → 执行 → 观察 → 作业 → 只读检查
  registerSession(ctx, port)
  registerOp(ctx, port)
  registerPy(ctx, port)
  registerSee(ctx, port)
  registerRun(ctx, port)
  registerInspect(ctx, port)
  // 旧工具名不再注册；预执行 guard 把 UNKNOWN_TOOL 变成「改用哪个工具」的提示。
  ctx.effect(
    () => ctx.tools.guard((exec) => legacyToolHint(exec.name)),
    'dsh-blender-plugin: legacy-tool-migration-hint',
```

</details>

#### 缺口

- 没有用 MiniMax Code 试装，也未检查其权限等价性。
  **影响**：适配目录只能用于理解边界。
  **进一步探讨**：将同样只读预览任务在两宿主离线对照，核对注册面、回执与退出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样与手工 Blender 对照，验证可重放交付是否划算？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先用包含已知数量网格、已知相机和可预测缺陷的场景副本，做相同的一次预览并记录人工排错时间。合格条件包括查看人能找到准确作业、目标文件和失败原因，并重新打开产物确认一致。失败退回 Blender 手工检查、保留副本并核对仍在运行的进程。可检验的改进是把场景版本与导出对象指纹写入作业及质量门回执；让审阅者只接受同一场景的终态和必跑检查。对照普通队列与门汇报，记误交付次数、门重跑时间和存储；若错配未降或时间显著增加，则不增加这层绑定。

#### 证据与依据

**依据 1 · 源码核查**：[runtime/services/jobs/queue.ts:549-569](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/runtime/services/jobs/queue.ts#L549-L569)

普通作业等待是对照之一。

<details>
<summary>查看原文（21行）</summary>

```text
  async wait(
    caller: CallerIdentity,
    id: string,
    timeoutMs = WAIT_DEFAULT_MS,
  ): Promise<Record<string, unknown>> {
    const budget = Math.max(1000, Math.min(WAIT_MAX_MS, Number(timeoutMs) || WAIT_DEFAULT_MS))
    const t0 = Date.now()
    for (;;) {
      const job = this.store.get(id)
      if (!job)
        throw new QueueError(
          queueFailure(
            'queue_unknown_job',
            'No job has id ' + id,
            'Call op=list and use an existing jobId.',
          ),
        )
      this.authorize(caller, job, 'status')
      if (terminalOf(job.state)) return { job, waitedMs: Date.now() - t0, waitTimedOut: false }
      if (Date.now() - t0 >= budget) return { job, waitedMs: Date.now() - t0, waitTimedOut: true }
      await new Promise<void>((resolve) => setTimeout(resolve, 100))
```

</details>

**依据 2 · 源码核查**：[blender/python/dsh_blender_runtime/core/gate_impl/run.py:154-177](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/blender/python/dsh_blender_runtime/core/gate_impl/run.py#L154-L177)

目前质量报告的覆盖与门指纹可用于对照。

<details>
<summary>查看原文（24行）</summary>

```text
def _gate_payload(sp, rows, src, md5, ov, t0):
    """三态汇总回执（verdict/coverage/skipped_note/overrides）。"""
    states = [r.get("state") for r in rows]
    verdict = _aggregate(states)
    _checked = [r["id"] for r in rows if r.get("state") in ("pass", "fail", "degraded", "error")]
    _skipped = [r["id"] for r in rows if r.get("state") == "skipped"]
    payload = {"ok": verdict == "pass", "verdict": verdict, "name": sp["name"], "units": sp["units"],
               "tolerance_mm": sp["tolerance_mm"], "spec_source": src, "spec_md5": md5,
               "gates": rows, "ran": len(rows), "total": len(sp["gates"]),
               "failed": [r["id"] for r in rows if r.get("state") in ("fail", "error")],
               "degraded": [r["id"] for r in rows if r.get("state") == "degraded"],
               # v0.9.6+ v3：跳过的门必须看得见，而且**会把顶层压成 degraded**
               # （skipped ≠ 通过；只有每门都真跑过且都过才 pass）
               "skipped": _skipped,
               "coverage": {"gates": len(sp["gates"]), "checked": len(_checked), "skipped": len(_skipped),
                            "all_gates_ran": not _skipped, "checked_ids": _checked, "skipped_ids": _skipped},
               "ms": int((time.time() - t0) * 1000),
               "note": "顶层永远读 verdict（三态）；ok 只在 pass 时为 true —— 任一门 degraded **或 skipped** ⇒"
                       "顶层 degraded（fail 优先）：跳过 ≠ 通过，也没查过的门不许读成绿；"
                       "degrade_if 命中同样判 degraded（证据不可信，见 echo）"}
    if _skipped:
        payload["skipped_note"] = ("skipped ≠ 通过：这些门没有跑（未配置来源 / 不适用）：%s ——"
                                   "v3 起 skipped 会把顶层判成 degraded（不是 pass）；"
                                   "要它们参与判定就补 args 或走 overrides" % _skipped)
```

</details>

**依据 3 · 源码核查**：[blender/python/dsh_blender_runtime/export/deliver_impl/export.py:284-304](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/029b0c598cc50a5b3093905c68c87646d2d27e47/blender/python/dsh_blender_runtime/export/deliver_impl/export.py#L284-L304)

导出结果取决于实际对象及求值。

<details>
<summary>查看原文（21行）</summary>

```text
    gate_rec, gerr = _dv_export_gate(require_gate, force_gate, gate_reason, gate_spec,
                                     gate_preset, gate_overrides, warn)
    if gerr:
        return _dv_j(gerr)
    objs, missing, err, excluded = _dv_pick(objects, scope, include_hidden)
    if err:
        return _dv_j({"ok": False, "error": err, "dir": out_dir, "objects": objects, "scope": scope})
    if missing:
        warn.append("对象不存在（已跳过）：%s" % ", ".join(missing))
    if not objs:
        return _dv_j({"ok": False, "error": "挑到 0 个 mesh：objects/scope 都没给出有效对象，或全部被隐藏过滤（include_hidden=False）",
                      "objects": objects, "scope": scope, "excluded_hidden": excluded, "dir": out_dir})
    dg = bpy.context.evaluated_depsgraph_get()
    parts, failed, empty = _dv_collect_parts(objs, dg, warn)
    if failed:
        warn.append("求值失败（已跳过）：%s" % _dv_j(failed))
    if empty:
        warn.append("无三角面（已跳过）：%s" % ", ".join(empty))
    if not parts:
        return _dv_j({"ok": False, "error": "挑到的对象里 0 个有三角面 —— 空产出不接受（求值失败/空网格）",
                      "objects": [o.name for o in objs], "failed": failed, "empty": empty, "dir": out_dir})
```

</details>

#### 缺口

- 没有同等场景下合格率、渲染成本、人工用时数据。
  **影响**：不能判断正式部署收益。
  **进一步探讨**：固定 Blender 版本、样本、输出格式与同一人工检查清单测两种流程。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
