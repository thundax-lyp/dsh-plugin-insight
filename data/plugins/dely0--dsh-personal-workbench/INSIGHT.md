# DSH 个人工作台

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2a549f2](https://github.com/Dely0/dsh-personal-workbench/tree/2a549f2f94bbc0c8403e9d7714e2d315890b3a73)

<!-- BEGIN META -->
[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Dely0/dsh-personal-workbench) [![npm 30d 2,449](https://img.shields.io/static/v1?label=npm+30d&message=2%2C449&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dely0/dsh-personal-workbench) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dely0/dsh-personal-workbench)
<!-- END META -->

> **功能**：在 DSH 中整理日历和层级任务，支持自然语言录入及 AI 拆解。

> **亮点**：草稿把录入和正式创建分开，并用会话关联提醒可能重复的任务。[Q01](#research-q01)

> **主要限制**：确认返回的数量可能包含复用结果，部分子项也可能未建成。只看总数容易误判。[Q02](#research-q02)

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
  - [Q01 · 草稿和建单有什么差别？](#detail-section-11)
  - [Q02 · 复用和重放是同一件事吗？](#detail-section-12)
  - [Q03 · 部署退出代价如何？](#detail-section-13)
  - [Q04 · 如何改善验收？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：把讨论转为个人任务清单时，用户需要检查哪些条目已经建成。[Q01](#research-q01)

手工清单便于小规模录入，跨会话要另行核对来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 任务录入 | 从会话保存草稿 | 正式创建另需确认 |
| 重复提醒 | 标记同名项 | 不强制合并 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^22.19.0 或 ≥24 与 DSH 工具服务 | 必需 | 注册任务工具 | 无法调用 |
| 可写数据目录 | 必需 | SQLite 迁移 | 初始化可能失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户隔离数据目录 | 确认原库未被引用 |
| 录入 | 提交测试父子任务 | 草稿可复核 |
| 确认 | 核对任务编号与问题列表 | 缺项时人工修订 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 数据库空间 | 配置与备份 | 时间未知 |
| 持续使用 | 模型与存储 | 逐项核对 | 费率未知 |
| 失败恢复 | 副本空间 | 检查重复与归档 | 工作量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 录入 | 草稿和确认分开 | 实际节时 |
| 重放 | 可读取缓存编号 | 归档后一致性 |

> **思考**：确认返回的数量可能包含复用结果，部分子项也可能未建成。只看总数容易误判。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：草稿把录入和正式创建分开，并用会话关联提醒可能重复的任务。[Q01](#research-q01)

事务绑定确认结果和草稿状态，合法子集仍可提交，需额外核对问题列表。

<a id="detail-section-5"></a>

### 1.4 主要限制

确认返回的数量可能包含复用结果，部分子项也可能未建成。只看总数容易误判。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立库用同名任务测试确认，发现编号不符时停用并回手工清单。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已追踪任务确认和数据库写入，未验证实际界面体验。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/index.ts、src/tools.ts、src/api/routes/drafts.ts、src/db/repo/drafts.ts、src/db/repo/shared.ts、src/client/hooks/useWorkbenchDrafts.ts、src/db/database.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未调用模型、迁移真实数据库或验收界面。
- 下一步：比较明细与总数反馈下的重复和漏项。

**分析版本**

- **仓库**：[Dely0/dsh-personal-workbench](https://github.com/Dely0/dsh-personal-workbench)
- **版本号**：1.17.3（[固定提交 2a549f2](https://github.com/Dely0/dsh-personal-workbench/tree/2a549f2f94bbc0c8403e9d7714e2d315890b3a73)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可按任务编号区分新增、沿用与遗漏，检验是否降低复核错误。[Q04](#research-q04)

比较明细与总数反馈下的重复和漏项。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 135 | 27778 | — | — | 494766 |
| .js | source | 1 | 316 | 275 | 25 | — |
| .mjs | source | 82 | 20019 | 14839 | 4044 | — |
| .ts | source | 153 | 46602 | 31107 | 12763 | — |
| .tsx | source | 39 | 10574 | 7257 | 3037 | — |
| .mjs | test | 96 | 33857 | 25882 | 5044 | — |
| .mjs | example | 2 | 217 | 109 | 95 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Dely0/dsh-personal-workbench/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/Dely0/dsh-personal-workbench/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Dely0/dsh-personal-workbench/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断从会话整理任务时能否避免同名重复和漏建子任务。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 草稿和建单有什么差别？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

个人计划经常需要把长对话拆成父任务与子任务。相比把回答复制进清单，工作台先由工具保存待处理草稿，关联当前会话，并按标题查找已有任务。遇到同名时会给出提示，关联会话相同还会提示回原任务。用户确认后服务才按意图处理，默认可建立另一条同名项，满足周期性任务需求。检查时要看正式任务编号、父子关系和未创建项，不能凭模型说已记录就当成建单成功。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:5-6](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/README.md#L5-L6)

作者定位。

```text

**DSH（DeepSeek Harness）个人工作台插件**：把 DSH 变成「日历 + 层级任务 + AI 助手」的工作台。
```

**依据 2 · 源码核查**：[package.json:41-46](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/package.json#L41-L46)

补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
```

**依据 3 · 源码核查**：[cordis.patch.yml:3-4](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/cordis.patch.yml#L3-L4)

宿主挂载。

```text
    - id: personal-workbench
      name: '@dely0/dsh-personal-workbench'
```

**依据 4 · 源码核查**：[src/index.ts:540-542](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/index.ts#L540-L542)

工具集合。

```text
      const disposers = [
        submitTaskTool(db), proposeSubtasksTool(db), proposeDailyPlanTool(db), submitReportTool(db), submitKnowledgeTool(db),
        proposeIdeaClustersTool(db), submitIdeaTasksTool(db), updateTaskTool(db), updateProgressTool(db), requestCompletionTool(db), submitReviewTool(db), saveTaskMemoryTool(db),
```

**依据 5 · 源码核查**：[src/index.ts:562-564](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/index.ts#L562-L564)

登记与释放。

```text
        ...expertInvocationTools(experts),
      ].map((tool) => ctx.tools.register(tool))
      return () => { for (const dispose of disposers) dispose() }
```

**依据 6 · 源码核查**：[src/tools.ts:260-268](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/tools.ts#L260-L268)

保存草稿。

```text
      const draftId = str(args.draft_id)
      const existing = draftId === undefined ? undefined : getDraft(db, draftId)
      if (draftId !== undefined && existing === undefined) return `错误：草稿 ${draftId} 不存在`
      if (existing !== undefined && existing.statusCode !== 'pending') return `错误：草稿 ${draftId} 状态为 ${existing.statusCode}，不能更新`

      const sessionId = exec.agent?.session?.id ?? null
      const draft = draftId !== undefined && existing !== undefined
        ? updateDraft(db, draftId, payload)
        : createDraft(db, { kindCode: 'task', sessionId, payload })
```

**依据 7 · 源码核查**：[src/tools.ts:293-311](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/tools.ts#L293-L311)

同名提示。

<details>
<summary>查看原文（19行）</summary>

```text
      const sessionIdForHint = exec.agent?.session?.id
      const sameTitle = listTasks(db, { includeArchived: true }).filter((item) => item.title.trim() === title.trim())
      let duplicateHint = ''
      if (sameTitle.length > 0) {
        const mine = sessionIdForHint === undefined
          ? undefined
          : sameTitle.find((item) => listTaskSessions(db, item.id).some((link) => link.session_id === sessionIdForHint))
        if (mine !== undefined) {
          duplicateHint = `\n⚠️ 这条任务**已经存在**（id=${mine.id}，状态 ${mine.statusCode}），而当前会话正是它的关联会话 —— `
            + '这几乎肯定是重复录入：请不要再建同名任务，回到那条任务上继续工作（需要收尾就用 workbench_request_completion）。'
        } else {
          duplicateHint = `\n⚠️ 库里已经有 ${sameTitle.length} 条同名任务（如 ${sameTitle[0].id.slice(0, 8)}，状态 ${sameTitle[0].statusCode}）。`
            + '如果这不是用户明确要求新建的第二条，请提醒用户避免确认出重复任务；确实是两条不同的工作则照常。'
        }
      }
      return `草稿已保存（id=${draft?.id}），等待用户在界面确认。请用一句话告知用户可以检查草稿；不要声称任务已创建。`
        + `\n（本次落库的字段：${echo}）`
        + `\n（合法枚举备查：type = ${enumHint(db, 'type')}；priority = ${enumHint(db, 'priority')}）`
        + duplicateHint
```

</details>

**依据 8 · 源码核查**：[src/api/routes/drafts.ts:108-111](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/api/routes/drafts.ts#L108-L111)

确认路由。

```text
            if (draft.kindCode === 'task') {
              // `intent=dedupe`：用户在看到「已有同名任务」告警后，选择"就复用那一条"。
              const intent = body?.intent === 'dedupe' ? 'dedupe' : 'create'
              const result = confirmTaskDraft(db, id, 'user', new Date().toISOString(), intent)
```

**依据 9 · 源码核查**：[src/db/repo/drafts.ts:226-236](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/db/repo/drafts.ts#L226-L236)

复用或新建。

<details>
<summary>查看原文（11行）</summary>

```text
    const sibling = findSiblingByTitle(db, parentId, title)
    if (intent === 'dedupe' && sibling !== undefined) {
      return { task: sibling, problems, childCount: listTasks(db, { parentId: sibling.id, includeArchived: true }).length, reused: true }
    }
    const task = createTask(db, {
      /**
       * 复用澄清阶段**预分配**的任务 id（v1.15.1）。
       *
       * 客户端在拉起澄清会话前先 `crypto.randomUUID()` 生成 id、用它建任务资料夹，
       * 并把 id 写进提示词（要求 AI 调 `workbench_submit_task(task_id=…)`）。
       * 确认时用同一个 id 落库 —— 于是"资料夹名"与"任务 id"天然一致，
```

</details>

#### 缺口

- 用户遇到重复任务的频率未知。
  **影响**：无法估算节约的整理时间。
  **进一步探讨**：比较同一周清单从聊天转录到确认的返工记录。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 复用和重放是同一件事吗？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

同一草稿若有缓存产出，会先按已存编号回放，不再执行新的复用选择。没有缓存时，显式复用且同父同名才会返回已有任务。普通创建过程中，非法子项会进入问题列表，其他项还可写入。事务能保护确认产出和状态一起提交，却不要求所有计划项全部建成。接口把子项数加一作为 created，并另给回放或复用标志，因此这个数不能直接当成本次新增数。前端还会单独归档多建的任务，归档失败需用户处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/db/repo/shared.ts:131-139](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/db/repo/shared.ts#L131-L139)

缓存优先。

```text
  const at = options.at ?? nowIso()
  const draft = getDraft(db, draftId)
  if (draft === undefined || draft.kindCode !== kindCode) return options.emptyValue
  const cached = getDraftConfirmResult(draft)
  if (cached !== undefined && options.replay !== undefined) {
    const replayed = options.replay(cached, draft)
    if (draft.statusCode === 'pending') setDraftStatus(db, draftId, 'confirmed', at)
    return replayed
  }
```

**依据 2 · 源码核查**：[src/db/repo/shared.ts:147-155](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/db/repo/shared.ts#L147-L155)

事务写入。

```text
  db.exec('BEGIN')
  try {
    const result = build(draft)
    // 先回写产出、再标记 confirmed：反过来 `updateDraft` 会因为状态不是 pending 而拒绝。
    const withResult = { ...draft.payload, confirmResult: result }
    db.prepare('UPDATE task_drafts SET payload_json = ?, updated_at = ? WHERE id = ?').run(JSON.stringify(withResult), at, draftId)
    setDraftStatus(db, draftId, 'confirmed', at)
    db.exec('COMMIT')
    return result
```

**依据 3 · 源码核查**：[src/db/repo/drafts.ts:325-334](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/db/repo/drafts.ts#L325-L334)

按旧任务回读。

<details>
<summary>查看原文（10行）</summary>

```text
    replay: (cached): ConfirmTaskDraftResult => {
      const record = typeof cached === 'object' && cached !== null ? cached as { task?: { id?: unknown }; childCount?: unknown } : {}
      const taskId = typeof record.task?.id === 'string' ? record.task.id : undefined
      const existing = taskId === undefined ? undefined : getTask(db, taskId)
      if (existing === undefined) {
        throw new Error('这条任务草稿此前已经确认过（对应任务已不存在，或为旧版本留下的半截数据），不能重复确认；请选择「放弃」，或重新提交一份新草稿')
      }
      return {
        task: existing,
        problems: [],
```

</details>

**依据 4 · 源码核查**：[src/db/repo/drafts.ts:280-284](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/db/repo/drafts.ts#L280-L284)

跳过不合法子项。

```text
        // 非法 code 不再 continue 了事：收进 problems 回传，界面能看见"哪一条没建、为什么"。
        const problem = validateDraftTaskItem(db, normalized)
        if (problem !== undefined) { problems.push(problem); continue }
        const child = createTask(db, { ...normalized.input, parentId: parentId2 }, actor, at)
        childCount += 1
```

**依据 5 · 源码核查**：[src/api/routes/drafts.ts:125-133](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/api/routes/drafts.ts#L125-L133)

计数和标志并存。

```text
              return writeJson(res, 200, {
                ok: true,
                task: publicTask(result.task),
                created: result.childCount + 1,
                problems: result.problems,
                ...(result.replayed === true ? { replayed: true } : {}),
                ...(result.reused === true ? { reused: true } : {}),
                ...(result.duplicateOf === undefined ? {} : {
                  duplicateOf: {
```

**依据 6 · 源码核查**：[src/client/hooks/useWorkbenchDrafts.ts:293-301](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/client/hooks/useWorkbenchDrafts.ts#L293-L301)

归档失败提示。

```text
    const created = prompt.newTaskId
    if (created !== '') {
      try {
        await api(`/api/workbench/tasks/${created}/archive`, { method: 'POST' })
        setNotice('已收口到已有任务，本次多建的那条已归档（可在列表页「查看归档」恢复）。')
      } catch (e) {
        setNotice(`已收口到已有任务；本次多建的那条自动归档失败（${e instanceof Error ? e.message : String(e)}），请在任务列表里手动归档。`)
      }
    } else {
```

#### 缺口

- 缓存回放后再归档时界面与原任务关联是否一致尚未验证。
  **影响**：不能仅按复用提示结束核对。
  **进一步探讨**：用两份同名草稿记录首次产出、回放编号与归档后可见任务。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 部署退出代价如何？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

已有 DSH 的用户可用独立数据目录演练，不要接入真实项目。数据库在启动时创建目录、启用 WAL 并迁移，退出关闭句柄不代表删除数据。新增任务的确认步骤不能推广到所有修改，另一更新工具可直接写任务。说明中的本地存储也不足以证明模型请求从不离开设备。按一组父子任务全部正确落地计，分别记录模型费用、数据库空间和人工对账时间。若任务较少或不愿承担状态核对，普通清单更适合。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:80-83](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/package.json#L80-L83)

运行要求。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "pnpm": ">=11.7.0 <12"
  },
```

**依据 2 · 源码核查**：[src/index.ts:301-305](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/index.ts#L301-L305)

启动打开数据库。

```text
export function apply(ctx: Context, config: Config = {}): void {
  let db: DatabaseSync
  try {
    db = openWorkbenchDb(workbenchDbConfigFor(config))
    seedDictionaries(db)
```

**依据 3 · 源码核查**：[src/db/database.ts:71-79](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/db/database.ts#L71-L79)

目录与迁移。

```text
export function openWorkbenchDb(config: WorkbenchDbConfig = {}): DatabaseSync {
  const dbPath = config.dbPath ?? join(config.dataDir ?? dirname(defaultDbPath()), 'workbench.db')
  mkdirSync(dirname(dbPath), { recursive: true })
  const db = new DatabaseSync(dbPath)
  try {
    db.exec('PRAGMA journal_mode = WAL')
    db.exec('PRAGMA foreign_keys = ON')
    migrate(db)
  } catch (error) {
```

**依据 4 · 源码核查**：[src/index.ts:701-701](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/index.ts#L701-L701)

关闭句柄。

```text
  ctx.effect(() => () => { db.close() }, 'dsh-personal-workbench: db')
```

**依据 5 · 源码核查**：[src/tools.ts:810-819](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/tools.ts#L810-L819)

直接修改路径。

<details>
<summary>查看原文（10行）</summary>

```text
      if (args.parent_id !== undefined || args.parent_title !== undefined) {
        const resolved = resolveParentRef(db, args)
        if ('error' in resolved) return resolved.error
        patch.parentId = resolved.parentId
        reparentNote = `，父任务改为「${resolved.parentId === null ? '顶层' : getTask(db, resolved.parentId)?.title ?? resolved.parentId}」`
      }
      if (Object.keys(patch).length === 0) return '错误：至少提供一个要更新的字段'
      try {
        updateTask(db, taskId, patch, 'ai', new Date().toISOString())
      } catch (error) {
```

</details>

#### 缺口

- 迁移后恢复与实际模型数据路径未核验。
  **影响**：不能承诺完整退出和本地处理。
  **进一步探讨**：在副本记录调用边界和恢复后的任务数。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何改善验收？

**研究主题**：新假设与验证

#### 完整回答

可把确认结果拆成新增编号、沿用编号、未建子项和待归档项，与原计数对照。这样能让用户看清已有记录与新产出的差别，但完整编号可能增加简单任务的阅读负担。

#### 证据与依据

**依据 1 · 源码核查**：[src/api/routes/drafts.ts:125-133](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/api/routes/drafts.ts#L125-L133)

计数与状态可并存。

```text
              return writeJson(res, 200, {
                ok: true,
                task: publicTask(result.task),
                created: result.childCount + 1,
                problems: result.problems,
                ...(result.replayed === true ? { replayed: true } : {}),
                ...(result.reused === true ? { reused: true } : {}),
                ...(result.duplicateOf === undefined ? {} : {
                  duplicateOf: {
```

**依据 2 · 源码核查**：[src/client/hooks/useWorkbenchDrafts.ts:293-301](https://github.com/Dely0/dsh-personal-workbench/blob/2a549f2f94bbc0c8403e9d7714e2d315890b3a73/src/client/hooks/useWorkbenchDrafts.ts#L293-L301)

归档结果独立。

```text
    const created = prompt.newTaskId
    if (created !== '') {
      try {
        await api(`/api/workbench/tasks/${created}/archive`, { method: 'POST' })
        setNotice('已收口到已有任务，本次多建的那条已归档（可在列表页「查看归档」恢复）。')
      } catch (e) {
        setNotice(`已收口到已有任务；本次多建的那条自动归档失败（${e instanceof Error ? e.message : String(e)}），请在任务列表里手动归档。`)
      }
    } else {
```

#### 缺口

- 拆分反馈是否减少误判未知。
  **影响**：仅作候选设计。
  **进一步探讨**：混合同名、重复确认与非法子项，盲评漏项率和核对时间，无改善则弃用。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
