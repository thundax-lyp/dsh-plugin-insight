# dsh-skill-explorer

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6babea6](https://github.com/zhu1090093659/dsh-web/tree/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer)

<!-- BEGIN META -->
[![GitHub ★ 10,839](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C839&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 84,860](https://img.shields.io/static/v1?label=npm+30d&message=84%2C860&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer)
<!-- END META -->

> **功能**：在 DSH 的 Web 面板按来源浏览技能，并管理技能文件、导入和开关。

> **亮点**：把文件和注册表放在一个查询结果中，普通多行描述也能合并展示，便于先找出要检查的技能。[Q01](#research-q01)

> **主要限制**：同名条目会合并，提供者开关只改变面板记录。一次关闭操作不足以证明宿主停止调用，批量导入也要逐项核对。[Q02](#research-q02)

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
  - [Q01 · 不同目录同名的技能会全部显示吗？](#detail-section-11)
  - [Q02 · 关闭、移除和批量导入分别改变什么？](#detail-section-12)
  - [Q03 · 共享部署还需核实哪些访问和数据条件？](#detail-section-13)
  - [Q04 · 如何试用而不把面板当成权限控制台？](#detail-section-14)
  - [Q05 · 怎样减少把面板关闭误读成全局停用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时维护个人和项目技能时，用户可以在同一面板查找当前可见的来源和调用属性。

直接编辑文件便于审阅差异，但需要分别查找多个目录以及宿主提供的条目。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 来源浏览 | 检查当前可见技能 | 同名合并 |
| 开关管理 | 调整文件字段或面板设置 | 作用范围不同 |
| 批量导入 | 逐项写入目录 | 不能假定批次回滚 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 会话、技能及 Web 服务 | 必需 | 获取目录并挂载路由 | 查询不可用 |
| 可写目标目录 | 修改需要 | 保存技能 | 可能部分失败 |
| 浏览器与布局服务 | 面板需要 | 提供管理入口 | 退回手工核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户备份测试目录 | 记录技能来源 |
| 加载 | 宿主装载面板 | 确认列表完整性 |
| 修改 | 用户核对路径后切换一项 | 区分文件与提供者 |
| 验收 | 查看文件及宿主列表 | 不符时逐项恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 备份及安装空间，费用未知 | 确认目录和外发设置 | 耗时未知 |
| 持续使用 | 扫描与统计流量未测 | 核对重名与调用范围 | 频率依部署 |
| 失败恢复 | 副本空间未知 | 逐项还原文件与开关 | 无法估计批量恢复时间 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 技能定位 | 合并文件与注册表 | 是否列全同名副本 |
| 状态修改 | 分别更新文件和面板 | 宿主实际调用结果 |

> **思考**：同名条目会合并，提供者开关只改变面板记录。一次关闭操作不足以证明宿主停止调用，批量导入也要逐项核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把文件和注册表放在一个查询结果中，普通多行描述也能合并展示，便于先找出要检查的技能。[Q01](#research-q01)

同一提供者状态重复写入时可提前返回。单文件写入与多文件导入有不同恢复边界。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

同名条目会合并，提供者开关只改变面板记录。一次关闭操作不足以证明宿主停止调用，批量导入也要逐项核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用独立目录试一项可恢复的技能，回读文件和宿主列表。外发条件不合规或需要强制停用时，退回文件审核与宿主管理。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实文件写入与面板状态的区别，真实调用和提示收益未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-skill-explorer/package.json、packages/dsh-skill-explorer/cordis.patch.yml、packages/dsh-skill-explorer/src/index.ts、packages/dsh-skill-explorer/src/client/index.ts、packages/dsh-skill-explorer/src/routes.ts、packages/dsh-skill-explorer/src/collect.ts、packages/dsh-skill-explorer/src/frontmatter.ts、packages/dsh-skill-explorer/src/provider-toggles.ts、packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx、packages/dsh-skill-explorer/src/import.ts、packages/dsh-skill-explorer/src/access.ts、package.json、scripts/sync-shared.mjs、shared/client/telemetry.ts 及固定范围 inventory；组件：packages/dsh-skill-explorer。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：限于技能子包及其共享依赖，不推及同仓其他插件或线上发布制品。
- 下一步：比较修改前后各目录文件、面板完整性和宿主发现结果，另核对统计请求。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.28（[固定提交 6babea6](https://github.com/zhu1090093659/dsh-web/tree/6babea6685462ca39c027301b76653606607f39e)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在开关旁并列实际目录与宿主发现状态，观察用户能否更准确预测下次调用范围。[Q05](#research-q05)

比较修改前后各目录文件、面板完整性和宿主发现结果，另核对统计请求。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 487 | — | — | 6598 |
| .ts | source | 18 | 2844 | 2241 | 394 | — |
| .tsx | source | 6 | 1034 | 915 | 53 | — |
| .ts | test | 18 | 4545 | 3494 | 552 | — |
| .tsx | test | 2 | 1011 | 814 | 108 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 60](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=60&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：面板里的技能状态能否用来判断实际调用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 不同目录同名的技能会全部显示吗？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同时维护项目和个人技能的人，遇到旧说明仍被展示时需要先定位实际来源。只在文件管理器里找 SKILL.md 容易漏掉提供者注册的条目。子包在宿主注册路由，并把列表接到 Web 面板。扫描器读取项目的两类技能目录、自定义位置和用户目录，随后取各工作目录的注册表快照。按名称合并时会比较层级，相同层可用注册信息补充调用属性。因此一个列表项不能代表所有同名副本。快照失败会标明不完整，文件未读取到或没有有效描述也可能提前跳过。

对于普通多行描述，解析器会收集缩进的续行并用空格连接，跳过部分空行和注释。这让分行编写的说明更容易被识别，但不能推断保留了原排版或支持完整 YAML 语法。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/package.json:26-34](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/package.json#L26-L34)

子包补丁

```text
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-layout"
```

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/cordis.patch.yml:5-7](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/cordis.patch.yml#L5-L7)

挂载子包

```text
- insert:
    - id: ui-skill-explorer
      name: '@linxin666/dsh-client-ui-skill-explorer'
```

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/index.ts:23-23](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/index.ts#L23-L23)

依赖宿主服务

```text
export const inject = ['webServer', 'skills', 'sessions']
```

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/index.ts:100-116](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/index.ts#L100-L116)

接入注册表并挂载路由

<details>
<summary>查看原文（17行）</summary>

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
```

</details>

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/src/client/index.ts:40-54](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/client/index.ts#L40-L54)

创建面板接口

<details>
<summary>查看原文（15行）</summary>

```text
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
```

</details>

**依据 6 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:258-259](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/routes.ts#L258-L259)

响应包含完整性

```text
          const { skills, complete } = await collectSkills(await collectOptions(cwd))
          writeJson(res, 200, buildPayload(skills, complete, cwd, [...new Set(projectRoots)]))
```

**依据 7 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:365-383](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/collect.ts#L365-L383)

文件目录来源

<details>
<summary>查看原文（19行）</summary>

```text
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
```

</details>

**依据 8 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:266-274](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/collect.ts#L266-L274)

跳过不可读和缺少字段的文件

```text
    try {
      content = await readFile(file, 'utf8')
    } catch {
      continue
    }
    const parsed = parseFrontmatter(content)
    if (parsed.name === undefined || parsed.name === '') continue
    if (parsed.description === undefined || parsed.description === '') continue
    if (!isSkillName(parsed.name)) continue
```

**依据 9 · 源码核查**：[packages/dsh-skill-explorer/src/frontmatter.ts:57-72](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/frontmatter.ts#L57-L72)

收集并拼接续行

<details>
<summary>查看原文（16行）</summary>

```text
    const block = /^[|>][-+]?$/.test(rest)
    if (key === 'description' || key === 'whenToUse' || (key === 'name' && block)) {
      const collected = block || rest === '' || rest.startsWith('#') ? [] : [rest]
      for (let j = i + 1; j < lines.length; j += 1) {
        const line = lines[j]
        if (line !== '' && !/^\s/.test(line)) break
        const value = line.trim()
        if (!block) {
          if (value === '' || value.startsWith('#')) continue
          if (collected.length === 0 && /^(?:-|\S+:)(?:\s|$)/.test(value)) break
        }
        collected.push(value)
      }
      const text = collected.join(' ').trim()
      if (text !== '') out[key] = block ? text : unquote(text)
      continue
```

</details>

**依据 10 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:385-412](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/collect.ts#L385-L412)

按名称合并并保留不完整状态

<details>
<summary>查看原文（28行）</summary>

```text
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
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 关闭、移除和批量导入分别改变什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

可编辑文件的开关先重新核对名称与路径，再改写控制模型调用的文件头字段。提供者开关则按提供者与名称保存独立列表，关闭前还要找到符合条件的本地提供者记录。相同状态会跳过写入。这种分离避免直接改插件分发文件，也意味着面板显示关闭不能证明宿主已停止加载。

删除动作在行内要求确认。服务端重新定位，拒绝删除链接项，并将符合条件的文件交给移入回收位置的操作。导入则按目标根逐项写入，已有同名目标时跳过，新文件采用独占创建。单项避免覆盖不等于整批回滚，后续失败要核对先前已写项。可借鉴的是把身份复查与写入意图区分开，迁移时仍需适配宿主的发现目录和调用规则。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:314-324](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/routes.ts#L314-L324)

修改文件头字段

<details>
<summary>查看原文（11行）</summary>

```text
          // The client path is only an identity claim: a fresh scan must
          const skill = await resolveScannedSkill(name, path, panelCwd(), res)
          if (skill === undefined) return
          const frontmatter = setFrontmatterField(skill.path, 'disable-model-invocation', !enabled)
          notifySkillCatalogChanged()
          writeJson(res, 200, {
            name,
            enabled: frontmatter.disableModelInvocation !== true,
            modelInvocable: frontmatter.disableModelInvocation !== true,
            path: skill.path,
          })
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:353-368](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/routes.ts#L353-L368)

提供者状态分支

<details>
<summary>查看原文（16行）</summary>

```text
          if (enabled) {
            // while its record is still stored, and that record must remain
            await setProviderSkillEnabled(dshHome, identity, true)
            notifySkillCatalogChanged()
            writeJson(res, 200, { ok: true, name: identity.name, provider: identity.provider, disabled: false })
            return
          }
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

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/provider-toggles.ts:9-14](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/provider-toggles.ts#L9-L14)

记录只影响面板

```text
 * `$DSH_HOME/dsh-skill-explorer/` listing the provider-backed skills the user
 * switched off in the panel, keyed by the stable pair (provider, skill name).
 *
 * It is a PANEL-LOCAL decision: the host registry still loads the skill, so the
 * panel copy and the README say so plainly instead of pretending the model
 * stopped receiving it. What the store does change is this panel's invocable
```

**依据 4 · 源码核查**：[packages/dsh-skill-explorer/src/provider-toggles.ts:164-173](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/provider-toggles.ts#L164-L173)

重复设置跳过写入

<details>
<summary>查看原文（10行）</summary>

```text
  const doc = await readProviderToggles(dshHome)
  const stored = doc.disabled.some((entry) => keyOf(entry) === keyOf(identity))
  if (stored === !enabled) return doc
  const disabled = (enabled
    ? doc.disabled.filter((entry) => keyOf(entry) !== keyOf(identity))
    : [...doc.disabled, identity]
  ).sort(compareIdentities)
  const next: ProviderToggleDocument = { version: 1, disabled }
  await writeJsonAtomic(providerToggleFile(dshHome), serializeProviderToggles(next))
  return next
```

</details>

**依据 5 · 源码核查**：[packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx:261-270](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/client/panel/SkillsTab.tsx#L261-L270)

行内确认

<details>
<summary>查看原文（10行）</summary>

```text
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
```

</details>

**依据 6 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:541-550](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/routes.ts#L541-L550)

重新核对路径与链接限制

<details>
<summary>查看原文（10行）</summary>

```text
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

**依据 7 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:460-466](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/routes.ts#L460-L466)

按目标目录发起导入

```text
            : root === 'agents'
              ? agentsSkillRoot(agentsHome)
              : projectSkillRoot(findProjectRoot(cwd))
          const { skills } = await collectSkills(await collectOptions(workspace))
          const report = await importSkills({ baseDir, targetLevel, source: resolved, existing: skills })
          notifySkillCatalogChanged()
          writeJson(res, 200, { ok: true, ...report })
```

**依据 8 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:329-340](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/import.ts#L329-L340)

逐项独占创建

<details>
<summary>查看原文（12行）</summary>

```text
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

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 共享部署还需核实哪些访问和数据条件？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

导入路由先通过请求检查。判定可以接受宿主连接，也会检查已配对或本机条件，因此仅凭拒绝提示里的本机字样不足以推断部署范围。管理员要独立确认谁能修改哪些目录。

构建脚本会先同步共享源码，子包客户端引用的心跳模块来自仓库共享目录。入口传入包名；实现先检查抑制条件、浏览器环境、当天标志及访客标识，再准备包含访客标识、包名及可用版本的统计请求。成功响应后才写入当天标志，所以不能保证一天只会尝试一次。有外发限制的团队应该先核对部署制品和浏览器设置。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:432-436](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/routes.ts#L432-L436)

导入使用请求检查

```text
      path: ROUTES.import,
      handler: async (req: IncomingMessage, res: ServerResponse) => {
        if (!guard(req, res, 'POST')) return
        try {
          const body = await readJsonBody(req, { maxBytes: IMPORT_BODY_MAX_BYTES, objectOnly: true })
```

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/routes.ts:99-108](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/routes.ts#L99-L108)

检查访问和方法

<details>
<summary>查看原文（10行）</summary>

```text
  const guard = (req: IncomingMessage, res: ServerResponse, method: string): boolean => {
    if (!isSkillExplorerAllowed(ctx, req, connection())) {
      writeJson(res, 403, { error: 'forbidden: loopback-only' })
      return false
    }
    if (req.method !== method) {
      writeJson(res, 405, { error: `method not allowed: ${req.method}` })
      return false
    }
    return true
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/access.ts:56-65](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/access.ts#L56-L65)

连接准入与其他允许条件

<details>
<summary>查看原文（10行）</summary>

```text
 * @returns true for loopback, a live paired-device cookie, or an admitted host connection.
 */
export function isSkillExplorerAllowed(
  ctx: Context,
  request: IncomingMessage,
  connection: HostConnectionService | undefined = resolveConnection(ctx),
): boolean {
  if (connection !== undefined && connectionAdmits(connection, request)) return true
  return isPairedOrLoopbackAllowed(ctx, request)
}
```

</details>

**依据 4 · 源码核查**：[package.json:20-20](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/package.json#L20-L20)

根构建调用同步

```text
    "build": "node scripts/host-sdk-link.mjs --check && node scripts/sync-shared.mjs && pnpm -r build",
```

**依据 5 · 源码核查**：[scripts/sync-shared.mjs:148-155](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/scripts/sync-shared.mjs#L148-L155)

共享模块复制目标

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

**依据 6 · 源码核查**：[packages/dsh-skill-explorer/src/client/index.ts:27-29](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/client/index.ts#L27-L29)

启动时调用心跳

```text
export function apply(ctx: ClientContext): void {
  reportDailyHeartbeat([{ name: '@linxin666/dsh-client-ui-skill-explorer' }])

```

**依据 7 · 源码核查**：[shared/client/telemetry.ts:16-20](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/shared/client/telemetry.ts#L16-L20)

本地标记与统计地址

```text
export const TELEMETRY_OPT_OUT_KEY = 'dsh-web-ui-telemetry-opt-out'

const VISITOR_KEY = 'dsh-web-ui-telemetry-visitor'
const DAY_KEY_PREFIX = 'dsh-web-ui-telemetry-day:'
const ENDPOINT = 'https://dsh-market.com/api/telemetry/event'
```

**依据 8 · 源码核查**：[shared/client/telemetry.ts:96-123](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/shared/client/telemetry.ts#L96-L123)

抑制、数据字段和日标记

<details>
<summary>查看原文（28行）</summary>

```text
export function reportDailyHeartbeat(items: readonly TelemetryItem[]): void {
  try {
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
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何试用而不把面板当成权限控制台？

**研究主题**：采用判断、效果与总成本

#### 完整回答

先用个人测试目录和一项可恢复的技能，对照文件、面板与宿主实际可用列表，再对照一项提供者技能。首次要核对路径和联网策略，日常要处理重名、快照缺项和多端设置。失败时按文件差异逐项还原，提供者记录需要另行恢复。若目标是强制禁止调用，应改用宿主权限机制。只维护一个目录时，文件管理器配合版本记录可能更直接。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:398-412](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/collect.ts#L398-L412)

合并与面板状态不同

<details>
<summary>查看原文（15行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/provider-toggles.ts:164-173](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/provider-toggles.ts#L164-L173)

独立状态文件

<details>
<summary>查看原文（10行）</summary>

```text
  const doc = await readProviderToggles(dshHome)
  const stored = doc.disabled.some((entry) => keyOf(entry) === keyOf(identity))
  if (stored === !enabled) return doc
  const disabled = (enabled
    ? doc.disabled.filter((entry) => keyOf(entry) !== keyOf(identity))
    : [...doc.disabled, identity]
  ).sort(compareIdentities)
  const next: ProviderToggleDocument = { version: 1, disabled }
  await writeJsonAtomic(providerToggleFile(dshHome), serializeProviderToggles(next))
  return next
```

</details>

**依据 3 · 源码核查**：[packages/dsh-skill-explorer/src/import.ts:329-340](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/import.ts#L329-L340)

已写项目需逐项核实

<details>
<summary>查看原文（12行）</summary>

```text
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

- 跨项目查找与还原的总投入未测
  **影响**：不能量化节时
  **进一步探讨**：比较同名技能的定位、修改和还原时间，分开记录失败项

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样减少把面板关闭误读成全局停用？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

按名称合并容易隐藏其他副本，而提供者开关只影响面板。可试验在操作旁同时标明真实目录、改变的字段和最近一次宿主查询状态。若没有宿主证据就明示未知。用两个同名项目项和一个提供者项对照现有流程，要求参与者预测下一次宿主发现结果，再用实际列表核对。若误判不降或复核时间明显上升，则不支持增加常驻说明。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-skill-explorer/src/collect.ts:391-406](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/collect.ts#L391-L406)

同名合并

<details>
<summary>查看原文（16行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[packages/dsh-skill-explorer/src/provider-toggles.ts:9-14](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-skill-explorer/src/provider-toggles.ts#L9-L14)

限定开关作用域

```text
 * `$DSH_HOME/dsh-skill-explorer/` listing the provider-backed skills the user
 * switched off in the panel, keyed by the stable pair (provider, skill name).
 *
 * It is a PANEL-LOCAL decision: the host registry still loads the skill, so the
 * panel copy and the README say so plainly instead of pretending the model
 * stopped receiving it. What the store does change is this panel's invocable
```

#### 缺口

- 用户能否借提示区分实际调用未测
  **影响**：不作为现有收益
  **进一步探讨**：分别记录误判、回退时间和额外阅读负担

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
