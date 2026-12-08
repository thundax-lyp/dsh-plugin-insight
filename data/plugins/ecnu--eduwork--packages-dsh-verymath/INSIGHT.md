# EduWork VeryMath

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[112117d](https://github.com/ECNU/EduWork/tree/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath)

<!-- BEGIN META -->
[![GitHub ★ 485](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=485&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 555](https://img.shields.io/static/v1?label=npm+30d&message=555&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-verymath) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-verymath)
<!-- END META -->

> **功能**：为 DSH 集成数学研究技能、术语库、论文依赖图与外部工具环境检查。

> **亮点**：面板和对话工具共享术语更新，图形端对论文批次做合并和拓扑检查，使原本分散的资料可在同一工作区回看。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：术语文件保存与日志不构成同一提交。图检查结构，既不确认源文抽取正确，也不验证证明。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 术语工作流中面板和 Agent 是否操作同一份项目资料？](#detail-section-11)
  - [Q02 · 论文图核对了什么，何时不能用来确认数学推导？](#detail-section-12)
  - [Q03 · 哪一步值得优先试用，怎样检验共享资料是否确实节约复核？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向需要共享双语术语和组织论文阅读步骤的数学学习者与研究团队。

使用独立术语表、Flask 页或文件查询，另用画图工具手工组织论文依赖。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 术语查询及编辑 | 共用双语术语表 | 需已选工作区和备份 |
| 批次依赖图 | 定位论文结构及依赖 | 不能验证数学陈述 |
| 技能及环境面板 | 选择并查看依赖状况 | 外部工具需另行准备 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 连接及项目注册 | 是 | 面板工作区选定 | 阻止浏览或修改 |
| Python/Lean/Sage 等 | 对应技能时 | 外部计算与验证 | 面板探测不自动安装 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选有备份的工作区 | 确认目标文件 |
| 修改与比对 | 面板保存，Agent 查询 | 核对 JSON 及日志警告 |
| 图审阅 | 选择结构批次 | 重新对照论文原文 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和外部工具依赖 | 设置测试目录 | 时间未知 |
| 持续 | 本地 JSON、图和模型用量 | 复核术语与依赖 | 费用未核实 |
| 失败 | 备份及日志 | 修复后核对 | 日志和文档并非同次提交 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 术语维护 | 共享写锁和缓存失效 | 有无运行环境竞争 |
| 论文图 | 批次校验和拓扑 | 语义与证明正确性 |

> **思考**：术语文件保存与日志不构成同一提交。图检查结构，既不确认源文抽取正确，也不验证证明。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：面板和对话工具共享术语更新，图形端对论文批次做合并和拓扑检查，使原本分散的资料可在同一工作区回看。[Q01](#research-q01) [Q02](#research-q02)

工作区无模糊回退，合并后再做依赖校验。数据与日志独立，用户应据警告检查实际保存。

<a id="detail-section-5"></a>

### 1.4 主要限制

术语文件保存与日志不构成同一提交。图检查结构，既不确认源文抽取正确，也不验证证明。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用有备份的非生产术语表试用，并对照修改日志。论文图仅供复核关系，始终回到原文。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持面板、术语写入与结构拓扑。数学正确性和外部环境未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-verymath/package.json、packages/dsh-verymath/cordis.patch.yml、packages/dsh-verymath/scripts/build-client.mjs、packages/dsh-verymath/src/index.ts、packages/dsh-verymath/src/tool/index.ts、packages/dsh-verymath/src/http.ts 及固定范围 inventory；组件：packages/dsh-verymath。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对核心挂载、面板工作区、术语和论文图；未运行数学工具，未枚举所有收录技能。
- 下一步：在备份工作区测试一次术语修改与即时查询，再用带已知缺边的结构批次核对提示。

**分析版本**

- **仓库**：[ECNU/EduWork](https://github.com/ECNU/EduWork)
- **版本号**：0.1.0（[固定提交 112117d](https://github.com/ECNU/EduWork/tree/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为依赖边保留原文位置与人工复核状态，可能减少回查错误关系的时间。[Q03](#research-q03)

在备份工作区测试一次术语修改与即时查询，再用带已知缺边的结构批次核对提示。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 422 | 61983 | — | — | 426734 |
| .js | source | 1 | 770 | 673 | 40 | — |
| .md | example | 38 | 10657 | — | — | 142185 |
| .mjs | source | 3 | 423 | 337 | 55 | — |
| .md | test | 2 | 90 | — | — | 1065 |
| .ts | source | 14 | 4933 | 3824 | 853 | — |
| .ts | test | 16 | 2830 | 2381 | 157 | — |
| .tsx | test | 1 | 412 | 341 | 27 | — |

</details>

**活跃度**

[![Issue 未关闭 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=29&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 31](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=31&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=23&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在数学团队反复查术语并读论文时，VeryMath 提供哪些可验证的宿主增量？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 术语工作流中面板和 Agent 是否操作同一份项目资料？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

数学团队可用术语表反复核对同一组名词的双语写法。以独立 Flask/表格与聊天里手动提供信息为基线，插件让面板和 Agent 共用工作区内的术语文件。面板只接受已登记工作区，若多工作区未选则停止；路由写入前核对路径，进入共享写锁，再原子写 JSON，最后追加修改记录并失效缓存。面板和工具的协调能减少同一宿主内用旧数据回答的机会。但术语 JSON 与日志不能视为一个提交，面板的警告应由人复查，Excel 也需要按作者路径单独导出。合格结果是目标术语和变更被正确保存，后续读取同一版本。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-verymath/README.md:30-37](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/README.md#L30-L37)

作者说明面板、术语日志和 Excel 边界。

```text
## 原生面板

- **环境**：探测工具链，提供缺失项说明和修复指引，不自动安装或执行修复命令。
- **术语库**：查询、新增、编辑和删除；保留多条例句，支持清空可选字段。修改后写入同目录 `修改记录.md`；JSON 已保存但记录失败时会单独提示。与官方 Flask 页面不同，面板不自动覆盖 Excel，需要时运行随包官方 `glossary_export.py`。官方 Flask 工具本身仍完整保留。
- **论文图**：选择同一篇论文的一个或多个结构批次，合并校验后显示可交互依赖图、节点详情、外部引用和复现顺序。
- **技能**：按需选择官方工作流程；这个选择控制技能注册，不单独卸载插件的辅助工具。

面板显式选择已打开的工作区；多工作区时不会猜测目标目录。对话工具继续使用会话的工作区与宿主文件权限。
```

**依据 2 · 源码核查**：[packages/dsh-verymath/src/index.ts:56-67](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/src/index.ts#L56-L67)

注册工作区与选择策略。

<details>
<summary>查看原文（12行）</summary>

```text
export function registeredWorkspaces(ctx: Context): Array<{ id: string; path: string }> {
  const entities = optionalService<WorkspaceRegistryLike>(ctx, 'workspaceRegistry')?.entities
  if (!(entities instanceof Map)) return []
  return [...entities].flatMap(([id, entity]) => typeof entity.path === 'string' && entity.path ? [{ id, path: entity.path }] : [])
}

export function resolveWorkspace(ctx: Context, request: Request): string {
  const rows = registeredWorkspaces(ctx)
  const id = new URL(request.url).searchParams.get('workspace')
  const selected = id ? rows.find(row => row.id === id) : rows.length === 1 ? rows[0] : undefined
  if (!selected) throw new Error('请先选择已打开的工作区；VeryMath 不会默认读写其他目录。')
  return selected.path
```

</details>

**依据 3 · 源码核查**：[packages/dsh-verymath/src/index.ts:91-109](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/src/index.ts#L91-L109)

面板同核心服务共享锁和缓存失效接口。

<details>
<summary>查看原文（19行）</summary>

```text
export const apply = (ctx: Context): void => {
  ctx.inject(['connection', 'verymath'], (inner) => {
    const connection = optionalService<ConnectionLike>(inner, 'connection')
    // The routes must share the service's write lock and cache instead of keeping
    // their own: two independent lock chains let a panel write and a tool write drop
    // each other's update, and an un-invalidated cache leaves the agent answering
    // from the pre-write snapshot.
    const service = optionalService<VeryMathServiceLike>(inner, 'verymath')
    registerHttp({
      ...(service?.skillSelection ? { skillSelection: service.skillSelection.bind(service) } : {}),
      ...(service?.selectSkill ? { selectSkill: service.selectSkill.bind(service) } : {}),
      workspace: request => resolveWorkspace(inner, request),
      workspaces: () => registeredWorkspaces(inner),
      log: (message: string) => inner.logger?.warn?.(message),
      ...(service?.withGlossaryWrite !== undefined
        ? { withWrite: service.withGlossaryWrite.bind(service) }
        : {}),
      ...(service?.invalidateAllGlossaries !== undefined
        ? { invalidateGlossaryCache: service.invalidateAllGlossaries.bind(service) }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-verymath/src/http.ts:794-826](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/src/http.ts#L794-L826)

写入前检查、原子 JSON、日志警告和缓存失效。

<details>
<summary>查看原文（33行）</summary>

```text
      const body = await readBody(request)
      if ('error' in body) return json({ error: body.error }, 400)
      const ws = requireWorkspace(request)
      if ('error' in ws) return ws.error
      const relative = typeof body.body.path === 'string' ? body.body.path : ''
      const absolute = await withinWorkspace(ws.workspace, relative)
      if (absolute === undefined) return json({ error: 'path escapes the workspace' }, 400)
      const requests = Array.isArray(body.body.terms) ? body.body.terms : []
      if (requests.length === 0) return json({ error: 'terms must be a non-empty array' }, 400)

      return await writeLock(absolute, async () => {
        const loaded = await loadForWrite(absolute)
        if ('error' in loaded) return json({ error: loaded.error }, 400)
        let result
        try {
          result = upsertTerms(loaded.terms, requests as TermUpsert[])
        } catch (error) {
          // Ambiguous matches, unknown term_id, duplicate pairs — all are the
          // caller's input, so they are 400 with the core's own message.
          return json({ error: error instanceof Error ? error.message : String(error) }, 400)
        }
        await writeJsonAtomic(absolute, result.document)
        const warnings = await recordGlossaryChanges(absolute, loaded.terms, result.document, journalIo(ws.workspace))
        // The chat tool reads through this cache; leaving it means the panel edit is
        // invisible to the agent until something else touches the file.
        ctx.invalidateGlossaryCache?.()
        return json({
          warnings,
          added: [...result.added],
          updated: [...result.updated],
          stats: glossaryStats(result.document),
          document: result.document,
        })
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 论文图核对了什么，何时不能用来确认数学推导？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

面板从选定工作区读取结构 JSON，最多接收 50 个路径并去重。先允许分批解析的外部引用，再合并同论文批次并统一核验依赖。返回拓扑、循环、孤立项和焦点闭包。不完整或结构不合格会被拒绝，不应在视觉输出出现后认为定义、引理和依赖关系真实；遗漏和语义错连仍需回到论文原文。Skills 及环境探测属于另一路，Python、Lean 等各有外部前提，显示一个工具入口不足以证明本机程序可执行。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-verymath/src/http.ts:696-721](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/src/http.ts#L696-L721)

校验选定文件、批次标题与合并后的依赖。

<details>
<summary>查看原文（26行）</summary>

```text
    path: '/api/verymath/paper',
    methods: ['GET'],
    requestBody: 'buffered',
    fetch: guard(async (request) => {
      const url = safeUrl(request)
      if (url === undefined) return json({ error: 'invalid request url' }, 400)
      const ws = requireWorkspace(request)
      if ('error' in ws) return ws.error
      const paths = url.searchParams.getAll('path')
      const focus = (url.searchParams.get('focus') ?? '').trim()
      if (paths.length === 0 || paths.length > 50) return json({ error: 'select 1–50 structure batches from the same paper' }, 400)
      let structure
      try {
        const batches = []
        for (const path of [...new Set(paths)]) {
          const absolute = await withinWorkspace(ws.workspace, path)
          if (absolute === undefined) return json({ error: 'path escapes the workspace' }, 400)
          batches.push(parsePaperStructure(JSON.parse(await readFile(absolute, 'utf8')), { deferDependencyCheck: true }))
        }
        if (new Set(batches.map(batch => batch.paper.title.trim())).size > 1) return json({ error: 'selected batches belong to different papers' }, 400)
        structure = mergeStructures(parsePaperBatch(batches))
        // A partial batch may refer to a not-yet-selected batch. Do not silently drop its edges.
        structure = parsePaperStructure(structure)
      } catch (error) {
        return json({ error: `not a valid structure artifact: ${error instanceof Error ? error.message : String(error)}` }, 400)
      }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-verymath/src/http.ts:723-744](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/src/http.ts#L723-L744)

输出结构拓扑和焦点，而非数学证明。

<details>
<summary>查看原文（22行）</summary>

```text
      const { entities, report } = mergeBatches(structure)
      const topology = computeTopology(structure)
      const layout = graphLayout(structure)
      return json({
        title: structure.paper.title,
        entities: entities.length,
        sharedNodes: [...report.sharedNodes],
        cycles: topology.cycles.map(cycle => [...cycle.labels]),
        isolated: [...topology.isolated],
        longestChain: [...topology.longestChain],
        topDownOrder: [...topology.topDownOrder],
        bottomUpLevels: topology.bottomUpLevels.map(level => [...level]),
        metrics: entities.map(entity => ({
          label: entity.label,
          type: entity.type,
          inDegree: topology.metrics.find(metric => metric.label === entity.label)?.inDegree ?? 0,
          outDegree: topology.metrics.find(metric => metric.label === entity.label)?.outDegree ?? 0,
          sharedNode: entity.shared_node === true,
          supportsMainTheorem: topology.metrics.find(metric => metric.label === entity.label)?.supportsMainTheorem ?? false,
        })),
        ...(focus.length > 0 ? { focus: focusClosure(structure, focus) } : {}),
        graph: layout,
```

</details>

**依据 3 · 作者声明**：[packages/dsh-verymath/README.md:51-57](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/README.md#L51-L57)

作者区分环境依赖、结构校验与数学正确性。

```text
## 能力与来源边界

Python、SageMath、TeX Live、Lean/elan、MATLAB 和 Co-Math CLI 不随包安装。Python 按插件配置、`DSH_OFFICE_PYTHON`、PATH 与常见环境目录解析；面板和工具共用解析结果。Sage 参考资料随技能保留，执行 Sage 仍需要用户准备环境。MATLAB 需要自备许可及对应 MCP 服务。

论文图只校验结构和依赖，不判断数学证明是否正确。Lean 补丁检查会报告已删除或改名的声明，但词法检查不能代替 Lean 编译或数学审查。

官方文件按 [UPSTREAM.json](UPSTREAM.json) 中的固定提交收录，逐文件记录哈希；唯一正文外补丁是已标明的 Lean 声明删除检查。许可证按组件保留，包含 MIT、GPL-3.0 及 Sage 文档的 CC BY-SA 3.0，不统一改成木兰许可。详见[许可说明](LICENSING.md)与[来源声明](NOTICE.md)。
```

#### 缺口

- 未用独立真论文验证提取是否准确，外部工具没有实际运行。
  **影响**：不能声称工作流可自动校验数学结果。
  **进一步探讨**：对照专家标注图，分别统计缺节点和错连边，并逐一核对宿主环境。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪一步值得优先试用，怎样检验共享资料是否确实节约复核？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先在有备份的专项工作区取一个术语 JSON 和一张有人工标注的样例图。与手工查表、独立图工具比较，分别衡量聊天中查询是否读到更新、JSON 日志能否匹配，以及文献链接是否可回查。术语双端共享对反复修改有潜在收益，但仅看论文图不会替代复核原文。后续可以试验在图边上挂原文位置和复核状态；对同论文比对错误依赖发现时间，如果标记仍不能追到证据，放弃此扩展。任何写入无法核对备份或图结构与原文冲突时停止采用并继续人工记录。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-verymath/src/http.ts:815-825](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/src/http.ts#L815-L825)

JSON 落盘、日志和缓存是可分别验收的输出。

<details>
<summary>查看原文（11行）</summary>

```text
        await writeJsonAtomic(absolute, result.document)
        const warnings = await recordGlossaryChanges(absolute, loaded.terms, result.document, journalIo(ws.workspace))
        // The chat tool reads through this cache; leaving it means the panel edit is
        // invisible to the agent until something else touches the file.
        ctx.invalidateGlossaryCache?.()
        return json({
          warnings,
          added: [...result.added],
          updated: [...result.updated],
          stats: glossaryStats(result.document),
          document: result.document,
```

</details>

**依据 2 · 源码核查**：[packages/dsh-verymath/src/http.ts:723-744](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-verymath/src/http.ts#L723-L744)

拓扑用于定位原文核对目标。

<details>
<summary>查看原文（22行）</summary>

```text
      const { entities, report } = mergeBatches(structure)
      const topology = computeTopology(structure)
      const layout = graphLayout(structure)
      return json({
        title: structure.paper.title,
        entities: entities.length,
        sharedNodes: [...report.sharedNodes],
        cycles: topology.cycles.map(cycle => [...cycle.labels]),
        isolated: [...topology.isolated],
        longestChain: [...topology.longestChain],
        topDownOrder: [...topology.topDownOrder],
        bottomUpLevels: topology.bottomUpLevels.map(level => [...level]),
        metrics: entities.map(entity => ({
          label: entity.label,
          type: entity.type,
          inDegree: topology.metrics.find(metric => metric.label === entity.label)?.inDegree ?? 0,
          outDegree: topology.metrics.find(metric => metric.label === entity.label)?.outDegree ?? 0,
          sharedNode: entity.shared_node === true,
          supportsMainTheorem: topology.metrics.find(metric => metric.label === entity.label)?.supportsMainTheorem ?? false,
        })),
        ...(focus.length > 0 ? { focus: focusClosure(structure, focus) } : {}),
        graph: layout,
```

</details>

#### 缺口

- 未测人工核验、日志恢复和环境准备的时间。
  **影响**：不以工具数量或结构生成推断单位合格研究成本。
  **进一步探讨**：给固定术语和论文批次核对资料、时间及备份恢复。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
