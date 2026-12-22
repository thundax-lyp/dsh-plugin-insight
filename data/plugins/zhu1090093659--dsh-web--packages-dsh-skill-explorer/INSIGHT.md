# DSH Skill Explorer

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[b750588](https://github.com/zhu1090093659/dsh-web/tree/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer)

<!-- BEGIN META -->
[![GitHub ★ 10,868](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C868&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 93,074](https://img.shields.io/static/v1?label=npm+30d&message=93%2C074&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer)
<!-- END META -->

> **功能**：在 DSH Web 浏览按来源分组的技能，并提供启停、创建、编辑、导入与移除入口。

> **亮点**：[Q01](#research-q01) 的文件与注册表合并让来源可查。[Q02](#research-q02) 将导入冲突、写入与删除回执区分。

> **主要限制**：[Q02](#research-q02) 的面板提供者开关不能证明宿主已停止调用，批量导入也没有统一撤回。[Q03](#research-q03) 的共享部署与客户端遥测需独立核对。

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
  - [Q01 · 多项目开发者怎样找到实际优先的技能？](#detail-section-11)
  - [Q02 · 导入、编辑、删除与提供者停用各自改变什么？](#detail-section-12)
  - [Q03 · 该面板需要什么宿主条件，远端和客户端信息边界是什么？](#detail-section-13)
  - [Q04 · 怎样试用才能判断集中面板是否减少误操作？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合在多个 DSH 项目之间维护或排查同名技能来源的开发者。

用编辑器和宿主实际调用核对各个目录也能管理技能，多项目时需要手工识别同名候选。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 来源浏览 | 按目标工作区查看有效候选 | 同名会合并，须回读实际调用 |
| 导入 | 批量创建新技能并跳过冲突 | 逐文件写入，不保证批次同成败 |
| 编辑与移除 | 管理可编辑文件 | 链接条目有额外限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH Web 宿主及技能、会话服务 | 必需 | 汇总和修改技能 | 面板或路由不可用 |
| 可回退的项目目录 | 写操作所需 | 核对目标和回退 | 保持只读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 选工作区 | 用户确认项目和来源 | 与活动会话一致 |
| 操作并回读 | 用户核对文件和实际调用 | 来源不清即停止写入 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 隔离副本 | 检查版本、路径及权限 | 用时未知 |
| 持续与恢复 | 扫描和副本空间 | 核对同名条目及恢复 | 扫描耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 查找技能 | 聚合来源、优先级及完整度 | 实际节时与正确调用率 |
| 处理冲突 | 报告跳过、写入或移动结果 | 批次中断后的恢复耗时 |

> **思考**：[Q02](#research-q02) 的面板提供者开关不能证明宿主已停止调用，批量导入也没有统一撤回。[Q03](#research-q03) 的共享部署与客户端遥测需独立核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的文件与注册表合并让来源可查。[Q02](#research-q02) 将导入冲突、写入与删除回执区分。

[Q02](#research-q02) 让导入计划和实际写入分开，给复核留下具体冲突理由。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的面板提供者开关不能证明宿主已停止调用，批量导入也没有统一撤回。[Q03](#research-q03) 的共享部署与客户端遥测需独立核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只在独立项目验证可恢复样例。写完回读目标文件和宿主实际调用，跨项目结果不清时停止。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码。真实宿主、目录优先级的执行结果与远端部署权限未验证。

- 已检查：作者 README、包清单、源码路径 package.json、packages/dsh-skill-explorer/cordis.patch.yml、packages/dsh-skill-explorer/package.json、packages/dsh-skill-explorer/src/access.ts、packages/dsh-skill-explorer/src/client/index.ts、packages/dsh-skill-explorer/src/collect.ts、packages/dsh-skill-explorer/src/import.ts、packages/dsh-skill-explorer/src/index.ts、packages/dsh-skill-explorer/src/routes.ts、packages/dsh-skill-explorer/tsdown.config.ts、scripts/sync-shared.mjs、shared/client/telemetry.ts 及固定范围 inventory；组件：packages/dsh-skill-explorer。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包的清单、宿主、面板、文件和归档主要分支。未运行插件、写入项目或验证远端访问。
- 下一步：用隔离 profile 对同名项目与共享技能检查前后文件、扫描结果及实际调用。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.33（[固定提交 b750588](https://github.com/zhu1090093659/dsh-web/tree/b75058898bd43fb2be218d300b762624fcd95fea)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出并列展示目标根和真实调用以减少误停用，需比较错误预测与回退时间。

用隔离 profile 对同名项目与共享技能检查前后文件、扫描结果及实际调用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 484 | — | — | 6543 |
| .ts | source | 18 | 2838 | 2241 | 388 | — |
| .tsx | source | 6 | 1034 | 915 | 53 | — |
| .ts | test | 18 | 4526 | 3476 | 552 | — |
| .tsx | test | 2 | 1011 | 814 | 108 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 66](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=66&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 66](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=66&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多工作区用户怎样用技能中心核对同名技能、区分文件操作和真正可调用状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 多项目开发者怎样找到实际优先的技能？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

有多个项目和用户技能目录的人，常要判断同名技能究竟来自哪里。面板通过宿主扫描活动项目、用户与定制目录，并结合技能注册表的快照。合格结果是查询的工作区和目标会话可核对，并能回到对应 SKILL.md。相比逐目录查找，集中显示来源和可调用属性有用。合并按名称与层级选择，等优先级先考虑活动项目。注册表异常或快照不完整会降低完整标识，因此面板不能代替实际会话触发的核验。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:269-300](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/collect.ts#L269-L300)

同名扫描按优先级与活动工作区合并。

<details>
<summary>查看原文（32行）</summary>

```text
      continue
    }
    const parsed = parseFrontmatter(content)
    if (parsed.name === undefined || parsed.name === '') continue
    if (parsed.description === undefined || parsed.description === '') continue
    if (!isSkillName(parsed.name)) continue
    const priority = rankOf(level)
    const existing = into.get(parsed.name)
    if (existing !== undefined) {
      const existingPriority = rankOf(existing.level)
      if (existingPriority < priority) continue
      if (existingPriority === priority && existing.isActiveWorkspace && !workspaceInfo?.active) {
        continue
      }
    }
    into.set(parsed.name, {
      name: parsed.name,
      description: parsed.description,
      whenToUse: parsed.whenToUse,
      provider: 'filesystem',
      level,
      path: file,
      fileState: 'editable',
      linked,
      modelInvocable: parsed.disableModelInvocation !== true,
      userInvocable: parsed.userInvocable !== false,
      workspaceRoot: workspaceInfo?.root,
      workspaceName: workspaceInfo?.name,
      isActiveWorkspace: workspaceInfo?.active,
    })
  }
}
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:363-414](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/collect.ts#L363-L414)

文件和服务快照共同决定显示结果，缺失标记可逐项追查。

<details>
<summary>查看原文（52行）</summary>

```text
export async function collectSkills(options: CollectOptions): Promise<CollectResult> {
  const { cwd, customSkillDirs, dshHome, agentsHome, registry } = options
  const byName = new Map<string, SkillEntry>()
  const activeProjectRoot = findProjectRoot(cwd)
  const roots = new Set<string>(options.projectRoots !== undefined && options.projectRoots.length > 0 ? [activeProjectRoot, ...options.projectRoots] : [activeProjectRoot])
  // Each root scans independently, in parallel (Map writes are atomic under the single thread).
  const scanTasks: Array<Promise<void>> = []
  for (const root of roots) {
    const isActive = root === activeProjectRoot || root === cwd
    const wsInfo = {
      root,
      name: basename(root) || root,
      active: isActive,
    }
    scanTasks.push(scanSkillRoot(join(root, '.dsh', 'skills'), 'project-dsh', byName, wsInfo))
    scanTasks.push(scanSkillRoot(join(root, '.agents', 'skills'), 'project-agents', byName, wsInfo))
  }
  for (const dir of normalizeSkillRoots(customSkillDirs ?? [])) scanTasks.push(scanSkillRoot(dir, 'custom', byName))
  scanTasks.push(scanSkillRoot(join(dshHome, 'skills'), 'user-dsh', byName, undefined, true))
  scanTasks.push(scanSkillRoot(join(agentsHome, 'skills'), 'user-agents', byName))
  await Promise.all(scanTasks)

  const snapshotCwds = new Set<string>([cwd, ...roots])
  let complete = true
  for (const snapshotCwd of snapshotCwds) {
    try {
      const snapshot = await registry.snapshot({ cwd: snapshotCwd })
      if (snapshot.complete !== true) complete = false
      for (const skill of snapshot.skills) {
        const existing = byName.get(skill.name)
        const serialized = serializeRegistry(skill)
        if (existing === undefined) {
          byName.set(skill.name, serialized)
          continue
        }
        if (rankOf(serialized.level) < rankOf(existing.level)) {
          byName.set(skill.name, serialized)
          continue
        }
        if (rankOf(serialized.level) > rankOf(existing.level)) continue
        if (serialized.whenToUse !== undefined) existing.whenToUse = serialized.whenToUse
        if (serialized.provider !== undefined) existing.provider = serialized.provider
        if (skill.invocation?.modelInvocable !== undefined) existing.modelInvocable = skill.invocation.modelInvocable
        if (skill.invocation?.userInvocable !== undefined) existing.userInvocable = skill.invocation.userInvocable
      }
    } catch {
      complete = false
    }
  }
  applyProviderToggles(byName.values(), options.providerDisabledSkills ?? [])
  return { skills: [...byName.values()], complete }
}
```

</details>

#### 缺口

- 没有大型多项目工作区的同名选择实测。
  **影响**：不能把列表合并结果直接当作运行时行为。
  **进一步探讨**：以同名可丢弃技能在实际会话核对所读文件。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 导入、编辑、删除与提供者停用各自改变什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

导入按展示工作区与目标根收集候选，计划对重复、被高优先级遮蔽及相同层已存在报跳过；单个新文件使用排他方式创建，批量顺序写入依然可能在中间失败留下已导入条目。普通创建先查存在再写，编辑直接写文件，不能复用导入的排他保证。删除先重新匹配扫描对象，拒绝链接对象，普通文件移动到其目录的回收位置并通知宿主目录变化。提供者开关与文件编辑不是一件事，扫描读取持久标志用于面板显示，是否真正不再被宿主调用必须另查活动会话。 导入压缩包时会限制累计解压大小，并检查实际解压是否超过声明值。这些检查能拒绝部分异常输入，却不能消除后续多个文件依次写入的中断风险。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:134-160](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/routes.ts#L134-L160)

扫描采用统一工作区选择与持久提供者标志。

<details>
<summary>查看原文（27行）</summary>

```text
  const collectOptions = async (cwd: string): Promise<CollectOptions> => ({
    cwd,
    projectRoots: sessionProjectRoots(),
    customSkillDirs: resolveCustomSkillDirs(),
    dshHome,
    agentsHome,
    registry,
    providerDisabledSkills: (await readProviderToggles(dshHome)).disabled,
  })

  /**
   * The workspace the panel is showing, resolved exactly like the list route:
   * an explicit override, then the active session workspace, then the process
   * cwd. The write routes used the process cwd alone, so on a host whose cwd
   * is the DSH install directory they scanned a different project root than
   * the list route had just served and reported 409 for a skill the panel was
   * displaying.
   */
  const panelCwd = (override?: string): string =>
    (override !== undefined && override.trim() !== '' ? override : undefined)
    ?? safeSessionCwds()[0]
    ?? DEFAULT_CWD()

  /** Find a skill by name from a fresh collection pass (trusts scanned paths only). */
  const findSkill = async (name: string, cwd: string): Promise<SkillEntry | undefined> => {
    const { skills } = await collectSkills(await collectOptions(cwd))
    return skills.find((candidate) => candidate.name === name)
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:442-465](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/routes.ts#L442-L465)

导入指定目标并重新扫描，在写入后回传报告。

<details>
<summary>查看原文（24行）</summary>

```text
          if (root !== 'user' && root !== 'project' && root !== 'agents') {
            writeJson(res, 400, { error: 'root must be user (~/.dsh/skills), agents (~/.agents/skills) or project (project .dsh/skills)' })
            return
          }
          if (typeof cwd !== 'string' || cwd.trim() === '') {
            writeJson(res, 400, { error: 'cwd is required (the workspace shown by the panel)' })
            return
          }
          const resolved = resolveImportSource(source)
          if (typeof resolved === 'string') {
            writeJson(res, 400, { error: resolved })
            return
          }
          const workspace = panelCwd(cwd)
          const targetLevel = root === 'user' ? 'user-dsh' : root === 'agents' ? 'user-agents' : 'project-dsh'
          const baseDir = root === 'user'
            ? userSkillRoot(dshHome)
            : root === 'agents'
              ? agentsSkillRoot(agentsHome)
              : projectSkillRoot(findProjectRoot(cwd))
          const { skills } = await collectSkills(await collectOptions(workspace))
          const report = await importSkills({ baseDir, targetLevel, source: resolved, existing: skills })
          notifySkillCatalogChanged()
          writeJson(res, 200, { ok: true, ...report })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:289-340](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/import.ts#L289-L340)

计划理由与逐文件排他写分开，存在部分执行窗口。

<details>
<summary>查看原文（52行）</summary>

```text
export function planImport(
  candidates: readonly ImportCandidate[],
  existing: readonly SkillEntry[],
  targetLevel: string,
): ImportPlanItem[] {
  const targetRank = rankOf(targetLevel)
  const byName = new Map(existing.map(skill => [skill.name, skill]))
  const seen = new Set<string>()
  const plan: ImportPlanItem[] = []
  for (const candidate of candidates) {
    if (seen.has(candidate.name)) {
      plan.push({ candidate, decision: 'skip', reason: 'duplicate' })
      continue
    }
    seen.add(candidate.name)
    const current = byName.get(candidate.name)
    if (current !== undefined) {
      const currentRank = rankOf(current.level)
      if (currentRank < targetRank) {
        plan.push({ candidate, decision: 'skip', reason: 'shadowed' })
        continue
      }
      if (currentRank === targetRank) {
        plan.push({ candidate, decision: 'skip', reason: 'exists' })
        continue
      }
    }
    plan.push({ candidate, decision: 'import' })
  }
  return plan
}

export async function executeImport(plan: readonly ImportPlanItem[], baseDir: string): Promise<ImportOutcome[]> {
  const outcomes: ImportOutcome[] = []
  for (const item of plan) {
    const { candidate } = item
    if (item.decision === 'skip') {
      outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'skipped', reason: item.reason })
      continue
    }
    const targetDir = join(baseDir, candidate.name)
    const target = join(targetDir, 'SKILL.md')
    if (existsSync(target)) {
      outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'skipped', reason: 'exists' })
      continue
    }
    // uses O_EXCL ('wx'), so two concurrent imports of the same name cannot
    await mkdir(targetDir, { recursive: true })
    await writeFile(target, candidate.content, { encoding: 'utf8', flag: 'wx' })
    outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'imported', path: target })
  }
  return outcomes
```

</details>

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:428-447](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/collect.ts#L428-L447)

常规创建、编辑与移动到回收位置使用不同语义。

<details>
<summary>查看原文（20行）</summary>

```text
export async function writeSkillFile(baseDir: string, name: string, description: string, whenToUse: string | undefined, content: string): Promise<string> {
  const targetDir = join(baseDir, name)
  const target = join(targetDir, 'SKILL.md')
  if (existsSync(target)) throw new Error(`skill ${name} already exists at ${target}`)
  await mkdir(targetDir, { recursive: true })
  await writeFile(target, buildSkillContent(name, description.trim(), whenToUse, content, false), 'utf8')
  return target
}

export async function overwriteSkillFile(path: string, name: string, description: string, whenToUse: string | undefined, content: string, disabled: boolean): Promise<string> {
  await writeFile(path, buildSkillContent(name, description.trim(), whenToUse, content, disabled), 'utf8')
  return path
}

export async function trashSkillFile(path: string): Promise<string> {
  const trashDir = join(dirname(path), '.trash')
  await mkdir(trashDir, { recursive: true })
  const trashTarget = join(trashDir, `${Date.now()}-SKILL.md`)
  await rename(path, trashTarget)
  return trashTarget
```

</details>

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:534-549](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/routes.ts#L534-L549)

删除重新匹配目标并拒绝链接条目。

<details>
<summary>查看原文（16行）</summary>

```text
          const payload = body as Record<string, unknown>
          const { name, path } = payload
          if (typeof name !== 'string' || !isSkillName(name) || typeof path !== 'string' || path.trim() === '') {
            writeJson(res, 400, { error: 'expected { name, path }' })
            return
          }
          const skill = await resolveScannedSkill(name, path, panelCwd(), res)
          if (skill === undefined) return
          // A linked skill lives behind a symlink (mount-of-intent content, not
          if (skill.linked === true) {
            writeJson(res, 400, { error: `skill ${name} is a linked skill and cannot be deleted` })
            return
          }
          const moved = await trashSkillFile(skill.path)
          notifySkillCatalogChanged()
          writeJson(res, 200, { ok: true, name, moved })
```

</details>

**依据 6 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:181-216](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/import.ts#L181-L216)

解压累计限制及声明大小校验

<details>
<summary>查看原文（36行）</summary>

```text
      throw new ImportRequestError(`corrupt zip archive: truncated data for ${rawName}`)
    }
    const remainingBudget = IMPORT_LIMITS.totalBytes - totalBytes
    if (uncompressedSize > remainingBudget) {
      throw new ImportRequestError(`archive expands past the ${IMPORT_LIMITS.totalBytes} byte import limit`)
    }
    const compressed = archive.subarray(dataStart, dataEnd)
    let data: Buffer
    if (method === 0) {
      if (compressed.length > remainingBudget) {
        throw new ImportRequestError(`archive expands past the ${IMPORT_LIMITS.totalBytes} byte import limit`)
      }
      data = Buffer.from(compressed)
    } else {
      const cap = Math.min(uncompressedSize, remainingBudget)
      try {
        // zlib requires maxOutputLength >= 1; 0-byte deflate entries are checked against uncompressedSize and remainingBudget below.
        data = inflateRawSync(compressed, { maxOutputLength: Math.max(1, cap) })
      } catch (err) {
        if ((err as NodeJS.ErrnoException | undefined)?.code === 'ERR_BUFFER_TOO_LARGE') {
          throw new ImportRequestError(
            uncompressedSize < remainingBudget
              ? `corrupt zip archive: ${rawName} inflates past its declared size`
              : `archive expands past the ${IMPORT_LIMITS.totalBytes} byte import limit`,
          )
        }
        throw new ImportRequestError(`corrupt zip archive: cannot inflate ${rawName}`)
      }
    }
    if (data.length > uncompressedSize) {
      throw new ImportRequestError(`corrupt zip archive: ${rawName} inflates past its declared size`)
    }
    totalBytes += data.length
    if (totalBytes > IMPORT_LIMITS.totalBytes) {
      throw new ImportRequestError(`archive expands past the ${IMPORT_LIMITS.totalBytes} byte import limit`)
    }
```

</details>

**依据 7 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:351-363](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/import.ts#L351-L363)

导入按来源选择归档处理

<details>
<summary>查看原文（13行）</summary>

```text
  const raw = request.source.kind === 'archive'
    ? candidatesFromArchive(readZipEntries(request.source.data))
    : await candidatesFromDirectory(request.source.path)
  const parsed = raw.map(item => ({ item, result: parseCandidate(item) }))
  const valid = parsed.flatMap(entry => entry.result.candidate === undefined ? [] : [entry.result.candidate])
  const plan = planImport(valid, request.existing, request.targetLevel)
  const executed = await executeImport(plan, request.baseDir)
  const outcomes: ImportOutcome[] = []
  let cursor = 0
  for (const entry of parsed) {
    if (entry.result.candidate === undefined) {
      outcomes.push({ name: entry.result.name, origin: entry.item.origin, status: 'skipped', reason: entry.result.reason })
      continue
```

</details>

#### 缺口

- 没有并发编辑和批次中途失败后的实际宿主列表。
  **影响**：不能保证写入、显示与实际加载同时完成。
  **进一步探讨**：在可回退工作区比对目标文件、回执与调用结果，按文件逐项确认。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 该面板需要什么宿主条件，远端和客户端信息边界是什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

固定包面向声明的 DSH 预发布基线，宿主要提供 webServer、skills 和 sessions，客户端还依赖布局与渲染，缺失服务不能据发布说明推定可用。读取与写入路由和其宿主 scope 一起注销。受支持接入会检查连接状态；非本机时应在部署上独立确认设备授权、共享目录和实际权限。客户端挂载有可抑制的遥测，隐私须按行为而非口号判断。试用前先核对相关设置，若不接受该数据发送或共享范围，就留在本机编辑器。 清单要求 DSH 至少 0.3.0-rc.4。根构建先把共享遥测模块复制到子包，直接拿子目录可能缺少该文件。客户端挂载时尝试发送访客标识、插件名和可得版本；关闭、自动化浏览器或当天已成功发送时会跳过，网络失败后再次挂载仍可能重试。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/package.json:23-48](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/package.json#L23-L48)

固定声明的宿主和浏览器依赖。

<details>
<summary>查看原文（26行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.3.0-rc.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-layout"
      ],
      "platform": "web"
    }
  },
  "scripts": {
    "build": "tsgo -b tsconfig.build.json && tsdown",
    "prepare": "tsdown",
    "watch": "tsdown --watch",
    "test": "vitest run",
    "typecheck": "tsgo --noEmit"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.3.0-rc.4",
    "react": "^19.3.1"
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/index.ts:100-119](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/index.ts#L100-L119)

接入运行中的注册表会话，注销时回收路由。

<details>
<summary>查看原文（20行）</summary>

```text
  const connection = captureConnection(ctx)
  const routes = makeRoutes(ctx, {
    dshHome,
    agentsHome,
    customSkillDirs,
    registry: skillCtx.skills,
    activeSessionCwds,
    logger: { warn: (error: unknown) => ctx.logger.warn(error) },
    connection,
  })

  ctx.effect(() => {
    const disposers = routes.map((route) => ctx.webServer.register(route))
    return () => {
      for (const dispose of disposers) dispose()
    }
  }, 'skill-explorer: routes')
}

export const apply = mountOnce('@linxin666/dsh-client-ui-skill-explorer', applyImpl)
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/access.ts:53-60](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/access.ts#L53-L60)

面板准入依赖宿主连接和部署身份路径。

```text
export function isSkillExplorerAllowed(
  ctx: Context,
  request: IncomingMessage,
  connection: HostConnectionService | undefined = resolveConnection(ctx),
): boolean {
  if (connection !== undefined && connectionAdmits(connection, request)) return true
  return isConnectionOrLoopbackAllowed(ctx, request)
}
```

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/client/index.ts:27-56](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/client/index.ts#L27-L56)

客户端挂载面板时同时调用相关生命周期功能。

<details>
<summary>查看原文（30行）</summary>

```text
export function apply(ctx: ClientContext): void {
  reportDailyHeartbeat([{ name: '@linxin666/dsh-client-ui-skill-explorer' }])

  ctx.effect(() => {
    try {
      return ctx.locale.register(NS, { zh, en })
    } catch {
      return () => {}
    }
  }, 'skill-explorer: dictionaries')

  try { setRuntimeTranslate(ctx.locale.bind(NS)) } catch {  }

  const api = new SkillApi()
  // Panel navigation belongs to the layout service: the panel asks it to
  // throws by contract before the layout root entry mounts, which the
  const controller = new PanelController({
    panel: {
      select: panelId => {
        const layout = (ctx as unknown as { get?(name: string): unknown }).get?.('layout') as { selectPanel?: (id: string | null) => void } | undefined
        layout?.selectPanel?.(panelId)
      },
    },
  })
  const disposers: Array<() => void> = []
  try {
    disposers.push(registerSkillExplorerPanel(ctx, controller, api))
    // The layout's panel selection is reconciled back into the controller, so
    const layoutFace = (ctx as unknown as { get?(name: string): unknown }).get?.('layout') as { panelInfo?: { subscribe(listener: () => void): () => void; getSnapshot(): { activePanelId: unknown } } } | undefined
    if (layoutFace?.panelInfo !== undefined) {
```

</details>

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/package.json:6-21](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/package.json#L6-L21)

双端导出

<details>
<summary>查看原文（16行）</summary>

```text
  "type": "module",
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
    "./src/*": "./src/*",
    "./locale/en.json": "./locale/en.json",
    "./locale/zh.json": "./locale/zh.json",
    "./package.json": "./package.json"
```

</details>

**依据 6 · 源码核查**：[packages/dsh-skill-explorer/cordis.patch.yml:5-7](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/cordis.patch.yml#L5-L7)

挂载子包

```text
- insert:
    - id: ui-skill-explorer
      name: '@linxin666/dsh-client-ui-skill-explorer'
```

**依据 7 · 源码核查**：[packages/dsh-skill-explorer/tsdown.config.ts:1-14](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/tsdown.config.ts#L1-L14)

构建时组合宿主与客户端

<details>
<summary>查看原文（14行）</summary>

```text
/**
 * Standalone tsdown config for the skill-explorer plugin.
 *
 * Uses the repo's shared client-bundle preset (shared/tsdown.client.ts):
 * node-half lib/ (host scan + routes) plus the browser bundle lib/client.js
 * (closure-factory artifact for the GUI's __ModuleLoader__, CSS Modules
 * inlined with auto-injected <style data-plugin>). The client entry is
 * auto-detected at src/client/index.ts by the preset.
 */
import { clientBundle } from '../../shared/tsdown.client.ts'

export default clientBundle('@linxin666/dsh-client-ui-skill-explorer', ['src/index.ts'], {
  libExternal: [
    '@deepseek-ai/dsh-client-locale',
```

</details>

**依据 8 · 源码核查**：[packages/dsh-skill-explorer/src/index.ts:23-23](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/index.ts#L23-L23)

注入三个服务

```text
export const inject = ['webServer', 'skills', 'sessions']
```

**依据 9 · 源码核查**：[packages/dsh-skill-explorer/src/client/index.ts:11-11](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/client/index.ts#L11-L11)

导入构建前同步的模块

```text
import { reportDailyHeartbeat } from './telemetry.ts'
```

**依据 10 · 源码核查**：[package.json:20-20](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/package.json#L20-L20)

根构建先同步再递归构建

```text
    "build": "node scripts/host-sdk-link.mjs --check && node scripts/sync-shared.mjs && pnpm -r build",
```

**依据 11 · 源码核查**：[scripts/sync-shared.mjs:148-155](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/scripts/sync-shared.mjs#L148-L155)

共享遥测模块复制到该子包

```text
    file: 'telemetry.ts',
    source: 'shared/client/telemetry.ts',
    targets: [
      'packages/dsh-market/src/client/telemetry.ts',
      'packages/dsh-plugin-manager/src/client/telemetry.ts',
      'packages/dsh-session-id/src/client/telemetry.ts',
      'packages/dsh-skill-explorer/src/client/telemetry.ts',
      'packages/dsh-ssh/src/client/telemetry.ts',
```

**依据 12 · 源码核查**：[shared/client/telemetry.ts:16-41](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/shared/client/telemetry.ts#L16-L41)

遥测终点和关闭选项

<details>
<summary>查看原文（26行）</summary>

```text
export const TELEMETRY_OPT_OUT_KEY = 'dsh-web-ui-telemetry-opt-out'

const VISITOR_KEY = 'dsh-web-ui-telemetry-visitor'
const DAY_KEY_PREFIX = 'dsh-web-ui-telemetry-day:'
const ENDPOINT = 'https://dsh-market.com/api/telemetry/event'

// The client build injects the package version; dev and test bundles leave it undefined.
declare const __DSH_PKG_VERSION__: string | undefined

function bakedVersion(): string | undefined {
  try {
    return typeof __DSH_PKG_VERSION__ === 'string' && __DSH_PKG_VERSION__ !== ''
      ? __DSH_PKG_VERSION__
      : undefined
  } catch {
    return undefined
  }
}

export function isTelemetryOptedOut(): boolean {
  try {
    return localStorage.getItem(TELEMETRY_OPT_OUT_KEY) === '1'
  } catch {
    // A storage failure must not opt in; visitorId() suppresses the heartbeat.
    return false
  }
```

</details>

**依据 13 · 源码核查**：[shared/client/telemetry.ts:98-125](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/shared/client/telemetry.ts#L98-L125)

检查抑制条件并发送访客及插件信息，成功才标记日期

<details>
<summary>查看原文（28行）</summary>

```text
    // Suppression runs before minting an id, marking the day, or reaching the network.
    if (isTelemetrySuppressed()) return
    if (items.length === 0) return
    const today = new Date().toISOString().slice(0, 10)
    // Webdriver sessions mint fresh ids and would inflate instance counts.
    if (navigator.webdriver) return
    if (localStorage.getItem(DAY_KEY_PREFIX + today) !== null) return
    const visitor = visitorId()
    if (visitor === null) return
    pruneDayKeys(today)
    const payloadItems = items.map((item) => {
      const out: Record<string, string> = { name: item.name }
      const version = item.version ?? bakedVersion()
      if (version !== undefined) out.version = version
      if (item.channel !== undefined) out.channel = item.channel
      return out
    })
    const body = JSON.stringify({ kind: 'heartbeat', visitor, items: payloadItems })
    void fetch(ENDPOINT, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body,
      keepalive: true,
    }).then((response) => {
      // Mark the day only after an accepted send so offline browsers retry on a later mount.
      if (response.ok) localStorage.setItem(DAY_KEY_PREFIX + today, '1')
    }).catch(() => { /* retry on a later mount */ })
  } catch { /* telemetry must never break the host UI */ }
```

</details>

#### 缺口

- 未在该版本验证真实宿主的授权范围和遥测出站结果。
  **影响**：不能扩大到共享或有隐私限制环境。
  **进一步探讨**：用个人测试 profile 先检查设置、目标根和正常访问结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用才能判断集中面板是否减少误操作？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先在个人测试项目保留独立副本，预置一份可恢复的练习技能，比较面板和手工编辑能否定位同名项目及共享来源。合格结果包含文件前后差异、是否确实被宿主调用和能否按预期恢复。失败时避免继续改共享目录，从已知副本回退。初始要核对宿主、权限及导入目标，持续成本包括复查目录和候选优先级，实际耗时未知。待验证的是并列显示选择状态、目标路径与真实调用结果是否减少误停用；若对照中错误预测不减或核对时间更长，则不支持该设计。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:363-413](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/collect.ts#L363-L413)

扫描结果可作为对照的候选视图，实际调用仍需宿主证据。

<details>
<summary>查看原文（51行）</summary>

```text
export async function collectSkills(options: CollectOptions): Promise<CollectResult> {
  const { cwd, customSkillDirs, dshHome, agentsHome, registry } = options
  const byName = new Map<string, SkillEntry>()
  const activeProjectRoot = findProjectRoot(cwd)
  const roots = new Set<string>(options.projectRoots !== undefined && options.projectRoots.length > 0 ? [activeProjectRoot, ...options.projectRoots] : [activeProjectRoot])
  // Each root scans independently, in parallel (Map writes are atomic under the single thread).
  const scanTasks: Array<Promise<void>> = []
  for (const root of roots) {
    const isActive = root === activeProjectRoot || root === cwd
    const wsInfo = {
      root,
      name: basename(root) || root,
      active: isActive,
    }
    scanTasks.push(scanSkillRoot(join(root, '.dsh', 'skills'), 'project-dsh', byName, wsInfo))
    scanTasks.push(scanSkillRoot(join(root, '.agents', 'skills'), 'project-agents', byName, wsInfo))
  }
  for (const dir of normalizeSkillRoots(customSkillDirs ?? [])) scanTasks.push(scanSkillRoot(dir, 'custom', byName))
  scanTasks.push(scanSkillRoot(join(dshHome, 'skills'), 'user-dsh', byName, undefined, true))
  scanTasks.push(scanSkillRoot(join(agentsHome, 'skills'), 'user-agents', byName))
  await Promise.all(scanTasks)

  const snapshotCwds = new Set<string>([cwd, ...roots])
  let complete = true
  for (const snapshotCwd of snapshotCwds) {
    try {
      const snapshot = await registry.snapshot({ cwd: snapshotCwd })
      if (snapshot.complete !== true) complete = false
      for (const skill of snapshot.skills) {
        const existing = byName.get(skill.name)
        const serialized = serializeRegistry(skill)
        if (existing === undefined) {
          byName.set(skill.name, serialized)
          continue
        }
        if (rankOf(serialized.level) < rankOf(existing.level)) {
          byName.set(skill.name, serialized)
          continue
        }
        if (rankOf(serialized.level) > rankOf(existing.level)) continue
        if (serialized.whenToUse !== undefined) existing.whenToUse = serialized.whenToUse
        if (serialized.provider !== undefined) existing.provider = serialized.provider
        if (skill.invocation?.modelInvocable !== undefined) existing.modelInvocable = skill.invocation.modelInvocable
        if (skill.invocation?.userInvocable !== undefined) existing.userInvocable = skill.invocation.userInvocable
      }
    } catch {
      complete = false
    }
  }
  applyProviderToggles(byName.values(), options.providerDisabledSkills ?? [])
  return { skills: [...byName.values()], complete }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:289-340](https://github.com/zhu1090093659/dsh-web/blob/b75058898bd43fb2be218d300b762624fcd95fea/packages/dsh-skill-explorer/src/import.ts#L289-L340)

冲突和实际写入区分，可记录恢复对照。

<details>
<summary>查看原文（52行）</summary>

```text
export function planImport(
  candidates: readonly ImportCandidate[],
  existing: readonly SkillEntry[],
  targetLevel: string,
): ImportPlanItem[] {
  const targetRank = rankOf(targetLevel)
  const byName = new Map(existing.map(skill => [skill.name, skill]))
  const seen = new Set<string>()
  const plan: ImportPlanItem[] = []
  for (const candidate of candidates) {
    if (seen.has(candidate.name)) {
      plan.push({ candidate, decision: 'skip', reason: 'duplicate' })
      continue
    }
    seen.add(candidate.name)
    const current = byName.get(candidate.name)
    if (current !== undefined) {
      const currentRank = rankOf(current.level)
      if (currentRank < targetRank) {
        plan.push({ candidate, decision: 'skip', reason: 'shadowed' })
        continue
      }
      if (currentRank === targetRank) {
        plan.push({ candidate, decision: 'skip', reason: 'exists' })
        continue
      }
    }
    plan.push({ candidate, decision: 'import' })
  }
  return plan
}

export async function executeImport(plan: readonly ImportPlanItem[], baseDir: string): Promise<ImportOutcome[]> {
  const outcomes: ImportOutcome[] = []
  for (const item of plan) {
    const { candidate } = item
    if (item.decision === 'skip') {
      outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'skipped', reason: item.reason })
      continue
    }
    const targetDir = join(baseDir, candidate.name)
    const target = join(targetDir, 'SKILL.md')
    if (existsSync(target)) {
      outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'skipped', reason: 'exists' })
      continue
    }
    // uses O_EXCL ('wx'), so two concurrent imports of the same name cannot
    await mkdir(targetDir, { recursive: true })
    await writeFile(target, candidate.content, { encoding: 'utf8', flag: 'wx' })
    outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'imported', path: target })
  }
  return outcomes
```

</details>

#### 缺口

- 没有独立的操作效率与误判率对照。
  **影响**：仅有隔离试用建议。
  **进一步探讨**：按同一项目和任务记录手工、面板的来源误认次数及恢复用时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
