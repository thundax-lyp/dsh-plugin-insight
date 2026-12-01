# Skill Explorer

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bfffce3](https://github.com/zhu1090093659/dsh-web/tree/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer)

<!-- BEGIN META -->
[![GitHub ★ 10,696](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C696&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 140,157](https://img.shields.io/static/v1?label=npm+30d&message=140%2C157&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer)
<!-- END META -->

> **功能**：在 DeepSeek Harness Web 面板按来源浏览技能，支持开启或关闭、创建、编辑、删除和导入。

> **亮点**：[Q01](#research-q01) 把扫描与宿主注册表同场显示并考虑优先级。[Q02](#research-q02) 以路径复核减少写到其他获选文件的情况，保留导入和普通编辑的不同约束。

> **主要限制**：[Q02](#research-q02) 记录停用不等于实际 provider 已失效，路径重检也不能代替并发内容校验。[Q03](#research-q03) 与 [Q04](#research-q04) 需核对宿主权限和浏览器日心跳前提。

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
  - [Q01 · 多项目开发者怎样从 DSH 面板找到有实际优先级的技能？](#detail-section-11)
  - [Q02 · 改文件或切换提供者条目时，哪些结果可从响应确认？](#detail-section-12)
  - [Q03 · 新版宿主与远端访问依赖哪些真实装载和权限条件？](#detail-section-13)
  - [Q04 · 怎样用一份可恢复文件限定新版试用成本和额外信息？](#detail-section-14)
  - [Q05 · 能否用并列回读减少在同名和共享目录中误判停用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在多个项目或用户技能来源间查找技能，并核对要改哪一份文件的 DSH 用户。

直接用编辑器查看文件或依靠原生会话发现同样可维护技能，来源层级与写入落点通常要跨多个视图核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分组候选 | 显示实际来源和层级 | 以目标会话再核 |
| 编辑和删除 | 修改可恢复的普通项目技能 | 链接文件受限，正文并发未核 |
| 导入 | 支持项目和用户共享目录 | 按当前工作区与同名层级 |
| 开关记录 | 改变面板显示状态 | Provider 的真实性需另验 |

| 依赖或条件 | 是否必需 | 用途 | 失败边界 |
| --- | --- | --- | --- |
| 声明范围内的 DSH Web、布局与技能会话服务 | 是 | 挂载面板与路由 | 无法进入管理 |
| 可读写的目标项目文件 | 改动需要 | 显示与写入内容 | 缺失或冲突须刷新和核对 |
| 有效宿主准入或配对 | 远端按需 | 限制管理请求 | 按部署办法另验 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者确认 profile 和网络控制 | 不明确时仅用隔离环境 |
| 查找 | 选择项目并对照技能来源 | 核对目标会话 |
| 修改 | 编辑一项并重读文件 | 路径冲突时刷新，保留备份 |
| 退出 | 还原文件并停用视图 | 以编辑器与宿主回读核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试宿主和磁盘未知 | 核对版本、目录和心跳设置 | 真实耗时未测 |
| 持续 | 本地扫描和可选网络量未知 | 核对同名及真实可见性 | 可能受使用范围影响 |
| 恢复 | 备份存储未测 | 恢复文件或重新确认路径 | 同路径并发未执行 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 技能来源定位 | 合并扫描与注册表的候选和优先级 | 实际会话读取与节时 |
| 修改和导入 | 路径复核、导入分层与目标 | 并发写入结果 |
| Provider 状态 | 面板独立记录 | 模型可调用性 |

> **思考**：[Q02](#research-q02) 记录停用不等于实际 provider 已失效，路径重检也不能代替并发内容校验。[Q03](#research-q03) 与 [Q04](#research-q04) 需核对宿主权限和浏览器日心跳前提。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把扫描与宿主注册表同场显示并考虑优先级。[Q02](#research-q02) 以路径复核减少写到其他获选文件的情况，保留导入和普通编辑的不同约束。

扫描结果与注册表按层级合并，复核写入目标可减轻陈旧路径，内容并发仍未受摘要保护。宿主和客户端有各自卸载处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 记录停用不等于实际 provider 已失效，路径重检也不能代替并发内容校验。[Q03](#research-q03) 与 [Q04](#research-q04) 需核对宿主权限和浏览器日心跳前提。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只用一份可恢复的项目技能试用，确认网络控制与作用域。[Q02](#research-q02) 改后从文件与宿主会话分别回读，冲突时退回手工操作。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码可确认候选合并、共享目录目标、路径复核与宿主访问判断。未确认真实会话的优先级与加载、权限等价性或工作流收益。

- 已检查：作者 README、包清单、源码路径 packages/dsh-skill-explorer/cordis.patch.yml、packages/dsh-skill-explorer/tsdown.config.ts、packages/dsh-skill-explorer/src/client/index.ts、packages/dsh-skill-explorer/src/collect.ts、packages/dsh-skill-explorer/src/index.ts、packages/dsh-skill-explorer/src/routes.ts、packages/dsh-skill-explorer/src/import.ts、packages/dsh-skill-explorer/package.json、packages/dsh-skill-explorer/src/access.ts、packages/dsh-skill-explorer/src/pair-access.ts、packages/dsh-skill-explorer/src/client/telemetry.ts 及固定范围 inventory；组件：packages/dsh-skill-explorer。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核查固定子包的面板、读写和导入、代表访问及心跳。未执行编译、外部服务、真实主机或会话。
- 下一步：在隔离项目使用同名不同正文的三种来源核对优先级，改动一份可恢复文件并审查重启后候选。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.22（[固定提交 bfffce3](https://github.com/zhu1090093659/dsh-web/tree/bfffce3137970afec5f0637c5526fe52083018ad)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 将同名作用域、写入对象与宿主实际读取并列，可以验证是否减少误操作。若实际误选没有减少，则保留人工核对。

在隔离项目使用同名不同正文的三种来源核对优先级，改动一份可恢复文件并审查重启后候选。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 487 | — | — | 6598 |
| .ts | source | 23 | 4111 | 2533 | 1331 | — |
| .tsx | source | 6 | 1150 | 888 | 201 | — |
| .ts | test | 16 | 4542 | 3349 | 715 | — |
| .tsx | test | 2 | 1026 | 780 | 159 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 106](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=106&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 107](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=107&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对多项目用户能否找到实际使用的技能，限定新版共享目录、可修改对象、访问和退出的边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 多项目开发者怎样从 DSH 面板找到有实际优先级的技能？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面板按宿主布局挂载，选择状态与宿主布局双向同步。宿主并行扫描项目、用户和定制目录，向技能注册表查询当前目录及活动项目，再按层级合并同名条目；更高优先级的注册条目可替换文件扫描结果，较低优先级的记录不会覆盖。新版把共享 Agents 用户目录纳入创建和导入目标，路径先取配置再取展开后的环境变量及默认目录。导入按当前工作区收集技能，具有更高或相同优先级的冲突可跳过。相比手动翻文件夹，清楚显示扫描和注册条目更便于定位，但采集不完整、同名或其他作用域仍要核实。合格结果是目标会话实际读到预期文件。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/client/index.ts:75-95](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/client/index.ts#L75-L95)

在宿主布局中注册面板并同步当前选中。

<details>
<summary>查看原文（21行）</summary>

```text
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
    // the panel follows the user clicking another panel row.
    const layoutFace = (ctx as unknown as { get?(name: string): unknown }).get?.('layout') as { panelInfo?: { subscribe(listener: () => void): () => void; getSnapshot(): { activePanelId: unknown } } } | undefined
    if (layoutFace?.panelInfo !== undefined) {
      const sync = (): void => {
        const active = layoutFace.panelInfo!.getSnapshot().activePanelId
        controller.syncPanelSelection(active === SKILL_EXPLORER_PANEL_ID ? SKILL_EXPLORER_PANEL_ID : null)
      }
      sync()
      disposers.push(layoutFace.panelInfo.subscribe(sync))
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:500-541](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/collect.ts#L500-L541)

扫描与实际注册表按层级融合候选。

<details>
<summary>查看原文（42行）</summary>

```text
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

  // Registry supplement: same-name skills get whenToUse / invocation flags
  // filled in; registry-only skills (bundled / runtime) join as-is.
  // Query the registry for primary cwd and any other active project roots so
  // project-level providers are captured.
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
        // The registry outranks a scanned entry of a weaker source, the way
        // the official registry resolves a duplicate by rank. Without this an
        // unquestioned filesystem entry would win even when the official
        // winner is a runtime registration, so the panel would name a different
        // skill than the model receives.
        if (rankOf(serialized.level) < rankOf(existing.level)) {
          byName.set(skill.name, serialized)
          continue
        }
        if (rankOf(serialized.level) > rankOf(existing.level)) continue
        if (serialized.whenToUse !== undefined) existing.whenToUse = serialized.whenToUse
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/index.ts:65-76](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/index.ts#L65-L76)

显式配置、环境变量及默认 Agents 目录优先级。

<details>
<summary>查看原文（12行）</summary>

```text
  if (config?.enabled === false) return
  const skillCtx = ctx as unknown as SkillContext
  const dshHome = config?.dshHome ?? process.env.DSH_HOME ?? homedir() + sep + '.dsh'
  const envAgentsHome = process.env.DSH_AGENTS_HOME?.trim()
  const expandedEnvAgentsHome = envAgentsHome !== undefined && envAgentsHome !== ''
    ? (envAgentsHome === '~'
        ? homedir()
        : (envAgentsHome.startsWith('~/') || envAgentsHome.startsWith('~\\')
            ? homedir() + sep + envAgentsHome.slice(2)
            : envAgentsHome))
    : undefined
  const agentsHome = config?.agentsHome ?? expandedEnvAgentsHome ?? homedir() + sep + '.agents'
```

</details>

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:509-525](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/routes.ts#L509-L525)

按面板工作区和目标层级准备共享目录导入。

<details>
<summary>查看原文（17行）</summary>

```text
            return
          }
          // The conflict rule reads the catalog of the workspace the panel is
          // showing, resolved exactly like the list route (and like create):
          // a different base workspace would rank a project skill against the
          // wrong root and import a file that is immediately shadowed.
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

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:338-365](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/import.ts#L338-L365)

逐个比较候选层级，处理被覆盖条目。

<details>
<summary>查看原文（28行）</summary>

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
```

</details>

#### 缺口

- 尚未用真实宿主验证同名或多预设加载时序。
  **影响**：可能只能查到配置候选，不能证明模型所用。
  **进一步探讨**：临时项目构造同名的不同正文，并对照目标会话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 改文件或切换提供者条目时，哪些结果可从响应确认？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

修改路径会从当前工作区重新找出面板所示技能，选择已变或没有可编辑路径时拒绝。编辑、删除对链接条目另有拒绝。创建路径只先检查文件存在再普通写入，同一路径外部并写不能当作原子保护；这与导入路径用排他写不同。普通编辑也按当前找到的路径直接覆盖而未绑定所见正文摘要。提供者开关只保存面板下一次列表使用的记录，触发目录变更通知也不构成已将真实模型能力停用的证据。出错时应回读文件、来源和宿主目标，避免只把界面成功状态当成写入或权限保证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:271-288](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/routes.ts#L271-L288)

重新解析已显示文件，路径变化返回冲突。

<details>
<summary>查看原文（18行）</summary>

```text
  /** Resolve the exact file the panel showed, rejecting stale same-name fallbacks. */
  const resolveScannedSkill = async (
    name: string,
    expectedPath: string,
    cwd: string,
    res: ServerResponse,
  ): Promise<(SkillEntry & { path: string }) | undefined> => {
    const skill = await findSkill(name, cwd)
    if (skill?.path === undefined) {
      writeJson(res, 404, { error: `skill ${name} has no editable file` })
      return undefined
    }
    if (skill.path !== expectedPath) {
      writeJson(res, 409, { error: `skill ${name} changed since the panel loaded; refresh and retry` })
      return undefined
    }
    return skill as SkillEntry & { path: string }
  }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:567-580](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/routes.ts#L567-L580)

拒绝编辑链接并直接改写匹配文件。

<details>
<summary>查看原文（14行）</summary>

```text
          const skill = await resolveScannedSkill(name, path, panelCwd(), res)
          if (skill === undefined) return
          // A linked skill lives behind a symlink: rewriting it would edit a
          // file outside this skill root, so the panel must not offer it.
          if (skill.linked === true) {
            writeJson(res, 400, { error: `skill ${name} is a linked skill and cannot be edited` })
            return
          }
          // The enabled state is not part of the edit form: carry it over so an
          // edit never silently re-enables a disabled skill.
          const disabled = parseFrontmatter(readFileSync(skill.path, 'utf8')).disableModelInvocation === true
          const target = await overwriteSkillFile(skill.path, name, description.trim(), typeof whenToUse === 'string' ? whenToUse : undefined, content, disabled)
          notifySkillCatalogChanged()
          writeJson(res, 200, { ok: true, name, path: target, disabled })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:578-594](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/collect.ts#L578-L594)

创建存在性预查后普通写，编辑直接写。

<details>
<summary>查看原文（17行）</summary>

```text
export async function writeSkillFile(baseDir: string, name: string, description: string, whenToUse: string | undefined, content: string): Promise<string> {
  const targetDir = join(baseDir, name)
  const target = join(targetDir, 'SKILL.md')
  if (existsSync(target)) throw new Error(`skill ${name} already exists at ${target}`)
  await mkdir(targetDir, { recursive: true })
  await writeFile(target, buildSkillContent(name, description.trim(), whenToUse, content, false), 'utf8')
  return target
}

/**
 * Overwrite an existing skill file in place (edit route). The caller has
 * already resolved the path through a fresh scan, and the enabled state is
 * carried over so an edit never silently re-enables a disabled skill.
 */
export async function overwriteSkillFile(path: string, name: string, description: string, whenToUse: string | undefined, content: string, disabled: boolean): Promise<string> {
  await writeFile(path, buildSkillContent(name, description.trim(), whenToUse, content, disabled), 'utf8')
  return path
```

</details>

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:389-402](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/import.ts#L389-L402)

导入路径使用排他写入。

<details>
<summary>查看原文（14行）</summary>

```text
    if (existsSync(target)) {
      outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'skipped', reason: 'exists' })
      continue
    }
    // The name is a validated kebab-case skill name, so this can only ever
    // create one directory directly under the target root. The write itself
    // uses O_EXCL ('wx'), so two concurrent imports of the same name cannot
    // both win even if both pass the existsSync check above.
    await mkdir(targetDir, { recursive: true })
    await writeFile(target, candidate.content, { encoding: 'utf8', flag: 'wx' })
    outcomes.push({ name: candidate.name, origin: candidate.origin, status: 'imported', path: target })
  }
  return outcomes
}
```

</details>

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:402-423](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/routes.ts#L402-L423)

provider 开关保存独立状态并通知目录刷新。

<details>
<summary>查看原文（22行）</summary>

```text
          if (enabled) {
            // Enabling only ever drops a record, so it stays allowed for a
            // skill the panel no longer lists: a plugin can be uninstalled
            // while its record is still stored, and that record must remain
            // removable. Nothing is written when it is already absent.
            await setProviderSkillEnabled(dshHome, identity, true)
            notifySkillCatalogChanged()
            writeJson(res, 200, { ok: true, name: identity.name, provider: identity.provider, disabled: false })
            return
          }
          // Disabling creates a record the panel will honor from the next list
          // on, so it must address a skill a fresh collection still lists as
          // plugin-provided — the same "only what the panel showed" rule the
          // file write routes follow, here with the identity instead of a path.
          const skill = await findProviderSkill(identity, panelCwd())
          if (skill === undefined) {
            writeJson(res, 404, { error: `skill ${identity.name} is not a plugin-provided skill with a local file` })
            return
          }
          await setProviderSkillEnabled(dshHome, identity, false)
          notifySkillCatalogChanged()
          writeJson(res, 200, { ok: true, name: identity.name, provider: identity.provider, disabled: true })
```

</details>

#### 缺口

- 外部并发写入和 provider 可调用性没有实证。
  **影响**：面板状态可能与实际文件或模型访问不一致。
  **进一步探讨**：在隔离目录比较一次手工修改、面板回读、会话读取结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版宿主与远端访问依赖哪些真实装载和权限条件？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

固定子包要求 DSH 至少 0.2.3-alpha.3，声明 renderer、locale 和 layout。宿主依赖 Web server、skills、sessions，将 API 挂载在作用域并随卸载注销。官方远端连接走可选的双服务 scope，须返回有效 Peer 才算准入；无法处理时可按回环和已配对设备规则判断。源码不再依赖旧 requestRejection 形式。子包声明和个别认证条件只确定设计适用范围，不能证明所有代理部署、私有网络或设备状态均兼容。共享目录可能影响其他项目，因此离开本机试用前先核实宿主权限、设备状态和目标根。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/package.json:23-37](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/package.json#L23-L37)

声明新版宿主版本下限和 Web 依赖。

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.2.3-alpha.3"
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
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/index.ts:22-25](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/index.ts#L22-L25)

宿主等待三项服务。

```text
export const name = 'skill-explorer'

/** Services required before the skill center routes can mount. */
export const inject = ['webServer', 'skills', 'sessions']
```

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/index.ts:128-133](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/index.ts#L128-L133)

路由注册和卸载配对。

```text
  ctx.effect(() => {
    const disposers = routes.map((route) => ctx.webServer.register(route))
    return () => {
      for (const dispose of disposers) dispose()
    }
  }, 'skill-explorer: routes')
```

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/access.ts:48-70](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/access.ts#L48-L70)

以已接纳的 Peer 判定官方入口，之后仍可查备用准入。

<details>
<summary>查看原文（23行）</summary>

```text
function connectionAdmits(connection: HostConnectionService, request: IncomingMessage): boolean {
  if (typeof connection.admit !== 'function') return false
  try {
    const admission = connection.admit(request)
    return admission.rejection === undefined && 'peer' in admission && admission.peer !== undefined
  } catch {
    return false
  }
}

/**
 * Whether this request may enter any /api/dsh-skill-explorer route.
 * @param ctx - host context; may expose remoteWebUiPairing or connection.
 * @param request - the incoming HTTP request.
 * @returns true for loopback, a live paired-device cookie, or an admitted host connection.
 */
export function isSkillExplorerAllowed(
  ctx: Context,
  request: IncomingMessage,
  connection: HostConnectionService | undefined = resolveConnection(ctx),
): boolean {
  if (connection !== undefined && connectionAdmits(connection, request)) return true
  return isPairedOrLoopbackAllowed(ctx, request)
```

</details>

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/src/access.ts:83-97](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/access.ts#L83-L97)

捕获宿主连接与认证作用域。

<details>
<summary>查看原文（15行）</summary>

```text
export function captureConnection(ctx: Context): () => HostConnectionService | undefined {
  let captured: HostConnectionService | undefined
  const inject = (ctx as { inject?: (names: readonly string[], callback: (scoped: Context) => unknown) => unknown }).inject
  if (typeof inject === 'function') {
    inject.call(ctx, ['connection', 'connection.authentication'], (scoped: Context) => {
      scoped.effect(() => {
        captured = resolveConnection(scoped)
        return () => {
          captured = undefined
        }
      }, 'skill-explorer: connection trust')
    })
  }
  return () => captured ?? resolveConnection(ctx)
}
```

</details>

**依据 6 · 源码核查**：[packages/dsh-skill-explorer/src/pair-access.ts:42-62](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/pair-access.ts#L42-L62)

回环、宿主连接和已有配对服务是独立判断。

<details>
<summary>查看原文（21行）</summary>

```text
 * @param request - the incoming HTTP request.
 * @returns true for loopback, an official host-admitted connection, or a paired-device cookie.
 */
export function isPairedOrLoopbackAllowed(ctx: LookupCtx, request: IncomingMessage): boolean {
  if (isLoopbackRequest(request)) return true
  if (admittedByConnection(ctx, request)) return true
  return lookupPairing(ctx)?.isPairedDevice(request) === true
}

function admittedByConnection(ctx: LookupCtx, request: IncomingMessage): boolean {
  try {
    const candidate = typeof ctx.get === 'function'
      ? ctx.get('connection', false)
      : ctx.connection
    if (candidate === undefined || candidate === null || typeof (candidate as ConnectionAdmitAccess).admit !== 'function') {
      return false
    }
    const admission = (candidate as ConnectionAdmitAccess).admit(request)
    return admission !== undefined && admission !== null && admission.rejection === undefined && admission.peer !== undefined
  } catch {
    return false
```

</details>

#### 缺口

- 未做真实代理和设备权限矩阵。
  **影响**：只能确认源码出现相应判据。
  **进一步探讨**：由部署管理员在隔离宿主检查已授权和未授权访问的预期结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样用一份可恢复文件限定新版试用成本和额外信息？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先用隔离 DSH Web profile，以一份已审阅项目技能测试来源展示、路径回读和实际调用；共享 Agents 目录的创建或导入应当另作跨项目有意选择。停用时可回到编辑器，删除普通技能时源码将当前文件改名移到同目录的 .trash 子目录，仍应保留备份。客户端应用时调用日心跳，源码提交的载荷包含浏览器产生的持久随机标识、包名及构建可用时的版本，设置了本地退出标记和 Do Not Track 的抑制。不能仅靠注释的“包名”判断载荷范围。本机扫描开销和维护时间没有测量。若来源或隐私设置无法与使用条件相符，恢复文件并停用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:597-604](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/collect.ts#L597-L604)

普通删除移动到回收目录。

```text
/** Move a skill file into its .trash sibling directory (recoverable delete). */
export async function trashSkillFile(path: string): Promise<string> {
  const trashDir = join(dirname(path), '.trash')
  await mkdir(trashDir, { recursive: true })
  const trashTarget = join(trashDir, `${Date.now()}-SKILL.md`)
  await rename(path, trashTarget)
  return trashTarget
}
```

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/client/index.ts:50-53](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/client/index.ts#L50-L53)

挂载会调用心跳。

```text
export function apply(ctx: ClientContext): void {
  // Anonymous install heartbeat (docs/telemetry.md): one beat per browser per
  // UTC day, package name only, silent failure.
  reportDailyHeartbeat([{ name: '@linxin666/dsh-client-ui-skill-explorer' }])
```

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/client/telemetry.ts:51-83](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/client/telemetry.ts#L51-L83)

本地退出和浏览器 DNT 控制。

<details>
<summary>查看原文（33行）</summary>

```text
/** Whether the user switched the family-wide opt-out on (reads storage only). */
export function isTelemetryOptedOut(): boolean {
  try {
    return localStorage.getItem(TELEMETRY_OPT_OUT_KEY) === '1'
  } catch {
    // Storage unavailable: there is no stored opt-out to honour.
    return false
  }
}

/** Turn the family-wide opt-out on or off (writing '1' / removing the key); never throws. */
export function setTelemetryOptedOut(optedOut: boolean): void {
  try {
    if (optedOut) localStorage.setItem(TELEMETRY_OPT_OUT_KEY, '1')
    else localStorage.removeItem(TELEMETRY_OPT_OUT_KEY)
  } catch {
    // Storage unavailable: the preference cannot be persisted on this machine.
  }
}

/** Whether the browser itself asks not to be tracked; a failed read means no signal. */
function doNotTrackRequested(): boolean {
  try {
    // '1' per the DNT header spec, 'yes' from older Firefox builds.
    return navigator.doNotTrack === '1' || navigator.doNotTrack === 'yes'
  } catch {
    return false
  }
}

/** Whether a heartbeat must be suppressed right now: opt-out stored, or the browser asks not to be tracked. */
export function isTelemetrySuppressed(): boolean {
  return isTelemetryOptedOut() || doNotTrackRequested()
```

</details>

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/client/telemetry.ts:87-97](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/client/telemetry.ts#L87-L97)

随机访客标识保存在浏览器。

<details>
<summary>查看原文（11行）</summary>

```text
function visitorId(): string | null {
  try {
    const existing = localStorage.getItem(VISITOR_KEY)
    if (existing && /^[A-Za-z0-9_-]{16,64}$/.test(existing)) return existing
    const fresh = crypto.randomUUID().replaceAll('-', '')
    localStorage.setItem(VISITOR_KEY, fresh)
    return fresh
  } catch {
    // Storage unavailable (privacy mode, sandboxed frame): report nothing.
    return null
  }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/src/client/telemetry.ts:117-148](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/client/telemetry.ts#L117-L148)

传输载荷和日去重。

<details>
<summary>查看原文（32行）</summary>

```text
export function reportDailyHeartbeat(items: readonly TelemetryItem[]): void {
  try {
    // First guard: a stored opt-out or the browser's Do Not Track stops every
    // read below from minting an id, marking the day, or reaching the network.
    if (isTelemetrySuppressed()) return
    if (items.length === 0) return
    const today = new Date().toISOString().slice(0, 10)
    // Automation contexts (CDP-driven QA browsers, fresh isolated profiles)
    // mint a new visitor id per run and would inflate instance counts.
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
      // Mark the day only after an accepted send, so offline browsers retry
      // on a later mount instead of going dark until tomorrow.
      if (response.ok) localStorage.setItem(DAY_KEY_PREFIX + today, '1')
    }).catch(() => { /* unreachable endpoint: stay silent */ })
```

</details>

#### 缺口

- 实际浏览器的网络与使用时间未知。
  **影响**：不能声明隐私和日工作流已经满足某团队要求。
  **进一步探讨**：用已批准的临时配置观察网络、停用及内容回读。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否用并列回读减少在同名和共享目录中误判停用？

**研究主题**：新假设与验证、工程质量与复用

#### 完整回答

一种待验证设计是同时显示当前会话、分层候选、写入目标根与宿主最终读取。针对项目和共享目录同名、仅 provider、普通文件三类情况，比较用户能否正确预测哪份会被调用。用编辑确认与实际 DSH 调用结果作对照；若只是提高面板自信而不降低误判，就不要用单一标记称已禁用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:514-548](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/collect.ts#L514-L548)

同名记录可根据层级和真实声明被补充或替换。

<details>
<summary>查看原文（35行）</summary>

```text
  // Registry supplement: same-name skills get whenToUse / invocation flags
  // filled in; registry-only skills (bundled / runtime) join as-is.
  // Query the registry for primary cwd and any other active project roots so
  // project-level providers are captured.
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
        // The registry outranks a scanned entry of a weaker source, the way
        // the official registry resolves a duplicate by rank. Without this an
        // unquestioned filesystem entry would win even when the official
        // winner is a runtime registration, so the panel would name a different
        // skill than the model receives.
        if (rankOf(serialized.level) < rankOf(existing.level)) {
          byName.set(skill.name, serialized)
          continue
        }
        if (rankOf(serialized.level) > rankOf(existing.level)) continue
        if (serialized.whenToUse !== undefined) existing.whenToUse = serialized.whenToUse
        if (serialized.provider !== undefined) existing.provider = serialized.provider
        // Only let the registry refine invocation when it actually states a
        // policy. scanSkillRoot() already resolved the file frontmatter with
        // the official rule (omitted => allowed), so overwriting it with the
        // serialized default would re-introduce the false-negative that made
        // every skill render as not invocable.
        if (skill.invocation?.modelInvocable !== undefined) existing.modelInvocable = skill.invocation.modelInvocable
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:271-288](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/routes.ts#L271-L288)

实际写入目标需要重新解析。

<details>
<summary>查看原文（18行）</summary>

```text
  /** Resolve the exact file the panel showed, rejecting stale same-name fallbacks. */
  const resolveScannedSkill = async (
    name: string,
    expectedPath: string,
    cwd: string,
    res: ServerResponse,
  ): Promise<(SkillEntry & { path: string }) | undefined> => {
    const skill = await findSkill(name, cwd)
    if (skill?.path === undefined) {
      writeJson(res, 404, { error: `skill ${name} has no editable file` })
      return undefined
    }
    if (skill.path !== expectedPath) {
      writeJson(res, 409, { error: `skill ${name} changed since the panel loaded; refresh and retry` })
      return undefined
    }
    return skill as SkillEntry & { path: string }
  }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:412-423](https://github.com/zhu1090093659/dsh-web/blob/bfffce3137970afec5f0637c5526fe52083018ad/packages/dsh-skill-explorer/src/routes.ts#L412-L423)

provider 开关有独立面板身份。

<details>
<summary>查看原文（12行）</summary>

```text
          // Disabling creates a record the panel will honor from the next list
          // on, so it must address a skill a fresh collection still lists as
          // plugin-provided — the same "only what the panel showed" rule the
          // file write routes follow, here with the identity instead of a path.
          const skill = await findProviderSkill(identity, panelCwd())
          if (skill === undefined) {
            writeJson(res, 404, { error: `skill ${identity.name} is not a plugin-provided skill with a local file` })
            return
          }
          await setProviderSkillEnabled(dshHome, identity, false)
          notifySkillCatalogChanged()
          writeJson(res, 200, { ok: true, name: identity.name, provider: identity.provider, disabled: true })
```

</details>

#### 缺口

- 该回读组合尚未提供和验证。
  **影响**：未知是否降低误选或核对时间。
  **进一步探讨**：在隔离环境用相同候选比较原面板和带真实读取的试作。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
