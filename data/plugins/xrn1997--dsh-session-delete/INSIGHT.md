# DSH Session Delete

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[4fc9eae](https://github.com/xrn1997/dsh-session-delete/tree/4fc9eaee336270215594575b3ad46123d0675149)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xrn1997/dsh-session-delete) [![npm 30d 22,426](https://img.shields.io/static/v1?label=npm+30d&message=22%2C426&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xrn1997/dsh-session-delete) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xrn1997/dsh-session-delete)
<!-- END META -->

> **功能**：在 DSH 中将会话移入回收站，支持恢复及永久清理。

> **亮点**：把目录搬移与清册登记分步记录，组内失败时可尝试退回。 [Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：即使目录回到原处，工作区已消失时会话仍可能未分组。 [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 谁能在 DSH 中发起移入？](#detail-section-11)
  - [Q02 · 目录和清册何时一致？](#detail-section-12)
  - [Q03 · 整组恢复能否保留归属？](#detail-section-13)
  - [Q04 · 怎样检验可恢复性？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者希望清走旧任务并保留找回能力。

归档可减少列表干扰，手搬目录还要自己维护归属。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 管理会话清理入口 | 需要网页端激活成功 |
| Host 路由 | 受理会话管理请求 | 需要连接服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ≥24 与 DSH ≥0.2.2-rc.2 且 <0.4.0-0 | 必需 | 挂载服务 | 先核实实际宿主 |
| 原项目目录 | 恢复需要 | 放回原记录 | 缺失时暂停 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者备份副本及归属 | 核对父子编号 |
| 恢复 | 维护者在副本恢复一组 | 重开并核实分组 |
| 退出 | 停止批量操作 | 保留副本与失败清单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 额外副本空间 | 记录归属 | 容量未测 |
| 持续 | 回收站占盘 | 清点遗漏成员 | 每组耗时未知 |
| 故障 | 备份存储费用未知 | 比对清册与目录 | 补偿可能失败 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 归档整理 | 能移入并登记 | 释放空间大小 |
| 恢复 | 检查目录并挂接 | 重开正确率 |

> **思考**：即使目录回到原处，工作区已消失时会话仍可能未分组。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把目录搬移与清册登记分步记录，组内失败时可尝试退回。 [Q01](#research-q01) [Q02](#research-q02)

补偿日志保留失败信息，移植需对应宿主目录和身份模型。

<a id="detail-section-5"></a>

### 1.4 主要限制

即使目录回到原处，工作区已消失时会话仍可能未分组。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在隔离副本比对目录与工作区，回退有误立刻停止。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查移入、分组与恢复分支。恢复核对单的效果待验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、tsdown.config.ts、src/server/index.ts、src/client/index.tsx、src/server/services/verbs/batch-delete.ts、src/server/services/verbs/delete-session.ts、src/server/services/verbs/member-move.ts、src/server/services/verbs/restore-session.ts、src/server/services/verbs/removal-execute.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：聚焦移入和恢复，未验证永久清理完整性或断电恢复。
- 下一步：比较附核对单前后的误判率及每组耗时。

**分析版本**

- **仓库**：[xrn1997/dsh-session-delete](https://github.com/xrn1997/dsh-session-delete)
- **版本号**：0.23.0（[固定提交 4fc9eae](https://github.com/xrn1997/dsh-session-delete/tree/4fc9eaee336270215594575b3ad46123d0675149)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把归属核对结果列在恢复回执旁，可能减少误认。 [Q04](#research-q04)

比较附核对单前后的误判率及每组耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 90 | 4828 | — | — | 126523 |
| .ts | source | 209 | 32820 | 24738 | 5868 | — |
| .tsx | source | 56 | 11977 | 10234 | 1257 | — |
| .ts | test | 131 | 29739 | 25487 | 1946 | — |
| .tsx | test | 43 | 13627 | 11780 | 762 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/xrn1997/dsh-session-delete/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/xrn1997/dsh-session-delete/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/xrn1997/dsh-session-delete/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：会话移出后还能否连同原工作区一起找回？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁能在 DSH 中发起移入？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

积累了多组父子会话的维护者可从网页端整理旧任务。补丁加载发布包，构建分别生成宿主和客户端入口。宿主要求工作区、存储和连接服务，连接缺席会抛错。客户端激活失败会警告。工具通过可选注入另行注册，因此菜单可见也不证明 Agent 能执行清理。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:39-42](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/package.json#L39-L42)

宿主范围

```text
  "engines": {
    "node": ">=24",
    "dsh": ">=0.2.2-rc.2 <0.4.0-0"
  },
```

**依据 2 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/cordis.patch.yml#L1-L3)

插入包

```text
- insert:
    - id: xrn1997-session-delete
      name: '@xrn1997/dsh-session-delete'
```

**依据 3 · 源码核查**：[tsdown.config.ts:162-162](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/tsdown.config.ts#L162-L162)

服务入口

```text
    entry: { index: 'src/server/index.ts' },
```

**依据 4 · 源码核查**：[tsdown.config.ts:203-203](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/tsdown.config.ts#L203-L203)

客户端入口

```text
    entry: { client: 'src/client/index.tsx' },
```

**依据 5 · 源码核查**：[src/server/index.ts:36-44](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/index.ts#L36-L44)

服务依赖

```text
export const inject = ['workspaceRegistry', 'storageDomain', 'connection']

/* ------------------------------------------------------------------ *
 * 装配
 * ------------------------------------------------------------------ */

/** 装配顺序：配置归一 → 清单 → 端口 → 在场能力 → 动词依赖 → 分发器 → exact Fetch 路由。
 *  路由用 `ctx.effect` 挂、disposer 归 fiber；重复 `(path, method)` 由宿主的 register 直接抛。 */
export function apply(ctx: Context, rawConfig?: unknown): void {
```

**依据 6 · 源码核查**：[src/server/index.ts:81-112](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/index.ts#L81-L112)

路由与工具

<details>
<summary>查看原文（32行）</summary>

```text
  const connection = ctx.get('connection') as ConnectionFetchServiceLike | undefined
  // `inject` 已保证就绪；再判一次把「服务被摘走」变成响亮错误，而不是静默注册零条路由。
  if (connection === undefined) throw new Error('session-delete: connection 服务缺席')
  // 只让工具子作用域等待可选服务，宿主没有 tools 时 UI 仍可用。
  let registration: ReturnType<typeof registerAgentTools> | undefined
  const dispatch = createDispatcher(deps, {
    purgeSelectionAvailable: () => registration?.hasPurge() ?? false,
  })
  ctx.effect(() => {
    const dispose = registerConnectionRoutes(connection, dispatch)
    return () => dispose()
  }, 'session-delete: /api exact Fetch routes')

  // 可调项与 Agent 权限自绘在主面板「维护」档；不让宿主按 volatile 字段再自动生成一页（ADR-0099 / 0127）。
  ctx.inject(['settings'], (child) => {
    const service = child.get('settings') as
      | { configure?: (presentation: { auto?: boolean }, owner?: unknown) => () => void }
      | undefined
    if (service === undefined || typeof service.configure !== 'function') return
    const configure = service.configure.bind(service)
    child.effect(() => configure({ auto: false }, ctx.fiber), 'session-delete: suppress auto settings page')
  })

  // Loader 只向拥有 Config 的 fiber 派发变更。可选 tools 子作用域负责注册和卸载。
  const events = ctx as unknown as { on?(event: 'loader/volatile-update', listener: () => void): unknown }
  events.on?.('loader/volatile-update', () => registration?.sync())
  ctx.inject(['tools'], (child) => {
    const registry = child.get('tools') as ToolRegistry | undefined
    if (typeof registry?.register !== 'function') return
    child.effect(() => {
      const installed = registerAgentTools(
        registry,
```

</details>

**依据 7 · 源码核查**：[src/client/index.tsx:307-329](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/client/index.tsx#L307-L329)

注册和激活异常

<details>
<summary>查看原文（23行）</summary>

```text
  registerContributions(client, deps, t, scene)
  // 仅交接服务。进入可调项或权限页时才取表单，缺席时保留文件配置指引。
  scene.settings.reset()
  client.inject?.(['configForms'], (child) => {
    const forms = child.get?.('configForms') as ConfigForms | undefined
    if (typeof forms?.get !== 'function' || typeof forms.describe !== 'function') return
    scene.settings.set(forms)
    child.effect?.(
      () => () => scene.settings.update((current) => (current === forms ? null : current)),
      'session-delete: settings',
    )
  })
  installSearchShortcut(client, scene, t)
}

/** 入口：**同步返回、绝不抛**。注册挂在探测的续拍上：前端启动自检只看 entry 声明的 `inject` 服务齐不齐，
 *  且槽位注册是注册表的一次 mutation、渲染层按微任务批量订阅，晚一拍注册照常上屏。 */
export function apply(ctx: unknown): void {
  const client = ctx as ClientContextLike
  void activate(client).catch((error: unknown) => {
    console.warn('[dsh-session-delete] 入口未注册（取数通道不可用）:', error)
  })
}
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目录和清册何时一致？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

移入时先搬会话目录，再写清册，单条直接登记，批量可以缓冲。若登记失败，反向动作先尝试把目录搬回，再处理清册。组内先处理根再处理跟随成员，出错时按日志补偿。补偿也可能失败，所以看见错误后要把目录和清册逐项对照。批量预读完成后才创建的子会话可能留在原处。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/services/verbs/batch-delete.ts:129-141](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/batch-delete.ts#L129-L141)

批次成员

<details>
<summary>查看原文（13行）</summary>

```text
  const run = deleteSession(deps)
  const slots = new Map<number, EntrySlot>()
  const rollbacks = new Map<number, CommitRollback>()
  const settle = async (index: number, id: string) => {
    try {
      // 单条语义照旧：先过同批已带走集——被更早的载体带走 ⇒ 幂等 null，不许变报错。
      if (carried.claim(id).verdict === 'carried') {
        slots.set(index, { kind: 'carried' })
        return
      }
      // 批级语料读的 kids 是批内成员枚举的权威（ADR-0083）：单条也直接交预取，动词只在预取缺席时自己读；
      // 批读之后新出现的子会话不在本次搬迁范围，留给 `GET /orphans`。
      const kids = scan.kidsByParent?.get(id)
```

</details>

**依据 2 · 源码核查**：[src/server/services/verbs/delete-session.ts:267-315](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/delete-session.ts#L267-L315)

目录及清册次序

<details>
<summary>查看原文（49行）</summary>

```text
    {
      // 目录与清册行合成一步：**行必须在目录搬进回收站之后写**（否则中间那段"行在、目录还在 sessions/"会被对账
      // 当幽灵行摘掉，之后目录搬进来就成了点不开的孤儿目录）。反向动作两件且有先后：**先搬回目录、再摘行**——
      // 搬不回去就留着行，元数据还在；目录一次都没搬动过时没有可退的（那时清册行也还没写）。
      key: 'dir',
      label: '移动会话目录失败',
      undoOnFailure: true,
      run: async () => {
        writeProgress.step('moving')
        await (ensureTrashRoot === undefined ? deps.fs.ensureDir(trashRootOf(deps.home)) : ensureTrashRoot())
        await moveDirectoryWithRetry(deps.fs.rename, sessionDir, trashDir)
        moved = true
        try {
          // 同一步里两格是两个动作点：搬完目录后写清册行前回到 ledger。
          writeProgress.step('ledger')
          // 批内走缓冲：一次 `/apply` 的清册写收成一段一次原子写；单条仍走整条 add。
          if (manifestBatch === undefined) await deps.ledger.add(entry)
          else await manifestBatch.add(entry, batch.onFailure)
        } catch (error) {
          // 这一句的措辞承重（既有上屏原文），所以在这里就地给动词码，不走 journal 的默认折法
          throw ledgerFailure(error)
        }
      },
      undo: async () => {
        if (!moved) return { restored: true, failures: [] }
        const directory = await stepUndo('目录搬回失败', () =>
          moveDirectoryWithRetry(deps.fs.rename, trashDir, sessionDir),
        )
        const failures: string[] = [...directory.failures]
        if (directory.restored) {
          moved = false
          // 批尾提交失败：全部分块都已结算，把真正搬回的 id 交还批量层合并摘行。
          if (batch.restored !== undefined) {
            batch.restored.push(entry.id)
            return directory
          }
          // 缓冲里还没落盘的行丢掉就等于没写过；落过盘的（或单条）才是一次真实摘除。
          failures.push(
            ...(await attempt('清册行摘除失败', () =>
              manifestBatch === undefined ? deps.ledger.remove(entry.id) : manifestBatch.discard(entry.id),
            )),
          )
        } else {
          // 目录仍在回收站，尽力以单条行保存原归属，避免下次对账只凭日志重建。
          // 组内提前回滚时本行可能还在缓冲。批尾去重会先删旧行，不能让它重写补记。
          await manifestBatch?.discard(entry.id, 'pending-only')
          failures.push(...(await attempt('清册行补记失败', () => deps.ledger.add(entry))))
        }
        // 键是 `dir`：目录回来就算归位；清册行是附属写，失败只进 failures（客户端仍要收到 added）。
```

</details>

**依据 3 · 源码核查**：[src/server/services/verbs/member-move.ts:69-84](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/member-move.ts#L69-L84)

成员串行及回退

<details>
<summary>查看原文（16行）</summary>

```text
export async function moveGroup<M, R>({ root, followers, move, journals = [] }: GroupMove<M, R>): Promise<R> {
  const run = async (member: M, rootResult: R | undefined): Promise<R> => {
    const prepared = await move(member, rootResult)
    await prepared.journal.run()
    journals.push(prepared.journal)
    return prepared.result
  }
  try {
    const rootResult = await run(root, undefined)
    for (const follower of followers) await run(follower, rootResult)
    return rootResult
  } catch (error) {
    // `rollbackJournals` 永远抛出（原错误或带 `rollbackFailures` 的它）；`return` 只是让控制流收口。
    return await rollbackJournals(journals, error)
  }
}
```

</details>

**依据 4 · 源码核查**：[src/server/services/verbs/member-move.ts:142-151](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/member-move.ts#L142-L151)

汇总补偿错误

<details>
<summary>查看原文（10行）</summary>

```text
  return {
    async run(): Promise<void> {
      for (const step of steps) {
        try {
          await step.run()
        } catch (error) {
          const undo = await undoAll(step.undoOnFailure === true ? step : undefined)
          const base = journalFailure(step, error)
          throw undo.failures.length > 0 ? withRollbackFailures(base, undo.failures) : base
        }
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 整组恢复能否保留归属？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

先逐个检查回收站目录与原项目目录。任一缺失都可能在整组开始搬动前报错。恢复时将目录移回，再尝试挂回工作区。若挂接报工作区不存在且复查确已消失，可以保留未分组状态。原项目目录和工作区登记是两个条件，所以会话可见仍需复核归属。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/services/verbs/batch-delete.ts:215-225](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/batch-delete.ts#L215-L225)

恢复批次

<details>
<summary>查看原文（11行）</summary>

```text
  // 整批一次清册读（"最初的样子"）+ 一份会收缩的同批已带走集；通告攒到批尾，一次发整组 id。
  const carried = createEntryCarried(await deps.ledger.list())
  const table = carried.claimAll(wanted)
  // 批内清册缓冲（同 applyDelete）：多条恢复把逐条一次原子写收成一段一次写，避免反复重写同一 chunk。
  const manifestBatch = wanted.length > 1 ? deps.ledger.beginBatch() : undefined
  const run = restoreSession(deps, manifestBatch)
  const slots = new Map<number, EntrySlot>()
  const flushBatch = async (): Promise<void> => {
    if (manifestBatch === undefined) return
    await manifestBatch.flush()
    // 删行通知已在 flush 的落盘收口发出；这里取走回报名单清空积压。
```

</details>

**依据 2 · 源码核查**：[src/server/services/verbs/restore-session.ts:26-63](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/restore-session.ts#L26-L63)

逐项预检

<details>
<summary>查看原文（38行）</summary>

```text
    const [root, ...followers] = group
    const target = group.find((e) => e.id === entryId)
    if (root === undefined || target === undefined) {
      throw trashEmpty(entryId)
    }

    for (const entry of group) {
      const trashDir = trashDirOf(entry.id, deps.home)
      if (!(await deps.fs.exists(trashDir))) {
        throw verbErrorText(
          'trash-empty',
          failureText('trash-dir-missing', { path: trashDir }),
          `回收站条目已不在磁盘上：${trashDir}`,
        )
      }
      const projectRoot = sessionDirOf(entry.projectDir, '', deps.home).replace(/\/$/, '')
      if (!(await deps.fs.exists(`${deps.home}/sessions`)) || !(await deps.fs.exists(projectRoot))) {
        throw verbErrorText(
          'project-missing',
          failureText('project-missing', { path: projectRoot }),
          `原项目目录已不存在：${projectRoot}`,
        )
      }
    }

    // 相反顺序退回去；某一步退不干净时**不能**让原错误独走——客户端只看 code 会以为已经回到回收站，
    // 实际那个成员半在 `sessions/` 半在回收站里，通告还会骗它把那一行删掉。`root` 只是**操作顺序上的根**
    // （ghost / 降级组里可能仍记着 `parentEntryId`）；组语义仍归 `trash/groups.ts`。
    await moveGroup<TrashEntry, undefined>({
      root,
      followers,
      move: async (entry) => {
        const move = await memberRestore(deps, presence, entry, manifestBatch)
        // 恢复不产出结果：根与跟随者都交回 `undefined`，没有按位置约定的占位结果。
        return { journal: move.journal, result: undefined }
      },
    })
    return target
```

</details>

**依据 3 · 源码核查**：[src/server/services/verbs/restore-session.ts:90-105](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/restore-session.ts#L90-L105)

挂接错误分类

<details>
<summary>查看原文（16行）</summary>

```text
async function attachWorkspaceIfAvailable(
  host: Pick<HostIdentityPort, 'workspaceExists' | 'attach'>,
  sessionId: string,
  workspaceId: string,
  when?: 'if-unassigned',
): Promise<boolean> {
  try {
    if (when === undefined) await host.attach(sessionId, workspaceId)
    else await host.attach(sessionId, workspaceId, when)
    return true
  } catch (error) {
    // 账本在这次恢复的同时被删掉了：按未分组收，与正常恢复同口径。
    if (!isWorkspaceMissingError(error) || (await host.workspaceExists(workspaceId))) throw error
    return false
  }
}
```

</details>

**依据 4 · 源码核查**：[src/server/services/verbs/restore-session.ts:138-165](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/restore-session.ts#L138-L165)

回迁步骤

<details>
<summary>查看原文（28行）</summary>

```text
    // ① 文件先回来
    {
      key: 'dir',
      label: '放回会话目录失败',
      run: async () => {
        // 步骤 tick（只加观测，下同）：搬回目录。
        writeProgress.step('moving')
        await moveDirectoryWithRetry(deps.fs.rename, trashDir, sessionDir)
      },
      undo: () => stepUndo('目录退回回收站失败', () => moveDirectoryWithRetry(deps.fs.rename, sessionDir, trashDir)),
    },
    // ② 再挂账本（`workspaceId` 缺席 = 没有账本可挂）
    ...(workspaceId === undefined
      ? []
      : [
          {
            key: 'workspace' as const,
            label: '挂回账本失败',
            run: async () => {
              // 挂账本 / 取消归档 / 摘清册行都是「元数据写」，同归 ledger（码不给既有事实造第二个名字）。
              writeProgress.step('ledger')
              attached = await attachWorkspaceIfAvailable(deps.host, entry.sessionId, workspaceId)
            },
            undo: async () => {
              if (!attached) return { restored: true, failures: [] }
              return stepUndo('摘账本失败', () => deps.host.detach(entry.sessionId, workspaceId))
            },
          },
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检验可恢复性？

**研究主题**：贡献与相对优势、效果与总成本、采用判断、新假设与验证

#### 完整回答

相比手工移目录，插件把清册和成员次序纳入同一套操作。已有归档能满足整理目的时，额外的搬移与回滚负担未必值得。永久删除失败收尾会处理已删除成员，不能假设失败即全部还在。只在隔离副本比较普通列表和附带目录、归属核对单的列表，按能重开且归属正确的一组记录复核分钟数和错误判断次数。误判不降就继续归档。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/services/verbs/removal-execute.ts:149-164](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/removal-execute.ts#L149-L164)

失败时收尾

<details>
<summary>查看原文（16行）</summary>

```text
  /** 失败出口的收尾：目录已删的会话补离场通告与投影缓存清理（只补没补过的；自身失败只留 warning）。 */
  const finalizeFailedDeletes = async (sessionIds: readonly string[]): Promise<void> => {
    for (const sessionId of sessionIds) {
      if (evicted.has(sessionId)) continue
      try {
        await evictGone(sessionId)
        evicted.add(sessionId)
      } catch (evictError) {
        console.warn(`[dsh-session-delete] 清理会话在场失败（${sessionId} 已删除）`, evictError)
      }
    }
    const pendingCache = sessionIds.filter((sessionId) => !cacheDropped.has(sessionId))
    if (pendingCache.length > 0) await dropCacheOnce(pendingCache)
  }
  /** 已经尝试过清置顶的 id：避免正常收尾后再因后续行失败在 catch 里重复调宿主 unpin。 */
  const unpinned = new Set<string>()
```

</details>

**依据 2 · 源码核查**：[src/server/services/verbs/member-move.ts:179-189](https://github.com/xrn1997/dsh-session-delete/blob/4fc9eaee336270215594575b3ad46123d0675149/src/server/services/verbs/member-move.ts#L179-L189)

逐项撤销

<details>
<summary>查看原文（11行）</summary>

```text
 * `details.rollbackFailures`，绝不让原错误独走。移入回收站与恢复两个按组走的动词共用这一处。
 */
export async function rollbackJournals(journals: readonly Journal[], error: unknown): Promise<never> {
  const failures: string[] = []
  for (const journal of [...journals].reverse()) {
    const undo = await journal.undo()
    failures.push(...undo.failures)
  }
  if (failures.length > 0) throw withRollbackFailures(error, failures)
  throw error
}
```

</details>

#### 缺口

- 未实测清册写入中断。
  **影响**：不知道整组恢复成功比例。
  **进一步探讨**：在可丢弃副本验证目录、清册和父子会话重开。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
