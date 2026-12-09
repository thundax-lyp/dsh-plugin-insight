# OmniMux Market

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[291573a](https://github.com/omnimux-ai/omnimux-client/tree/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market)

<!-- BEGIN META -->
[![GitHub ★ 177](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=177&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 584](https://img.shields.io/static/v1?label=npm+30d&message=584&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-market) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-market)
<!-- END META -->

> **功能**：在 DSH 中浏览技能、插件、专家和连接器，并管理对应的安装入口。

> **亮点**：把已有技能市场和本地专家、连接器集合放到同一 DSH 工具与界面中，身份和版本可分别审阅。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：技能覆盖的落盘和插件构建重试有不同恢复边界。固定仓库提交和已安装回执不能单独确认安全或已经加载。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 目录、界面和宿主工具如何组合？](#detail-section-11)
  - [Q02 · 技能与插件安装如何限制范围及避免错误落盘？](#detail-section-12)
  - [Q03 · 专家、连接器和 Workshop 是否走同一授权与写入路径？](#detail-section-13)
  - [Q04 · 什么证据足以建议试用或只观察？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 OmniMux 中反复查找技能、预设和连接器并负责本地宿主管理的人员。

从已知目录手工找对应项目，核对来源和版本，再按对象安装。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录查询 | 在同一处查找不同类型对象 | 来源各有更新和权限边界 |
| 技能管理 | 下载和安装目录内容 | 覆盖前需可恢复副本 |
| 插件计划 | 校验来源后调用宿主安装 | 固定计划不能证明依赖安全 |
| 专家与连接器 | 提供技能手势或写入托管配置 | 召唤与连接器启动有独立流程 |
| Workshop 能力 | 检查授权和范围描述 | 默认未开放可写能力 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 及 Web 客户端 | 界面需要 | 目录与市场交互 | 可仅核对配置或工具 |
| 目录来源与有效授权 | 远程目录与安装需要 | 选身份和计划 | 查询受限或拒绝 |
| 受控 profile 与安装工具 | 写入需要 | 落盘、配置与加载验证 | 观察目录后回人工审核 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 查阅 | 管理员查询名称与来源 | 可指认同一对象 |
| 验证 | 在隔离 profile 对照权限与安装状态 | 配置信息和实际载入一致 |
| 恢复 | 核对写入结果和原配置 | 无法说明变化时停止写入 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地 DSH 与目录服务 | 确认来源、认证和 profile | 未测金额与时间 |
| 持续 | 下载、存储与启动服务 | 核对版本和第三方变化 | 真实负担未知 |
| 恢复 | 备份及原 profile | 复核待加载或半完成状态 | 无实际恢复数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查阅 | 有聚合目录、工具和侧栏 | 目录实际可用性 |
| 版本追溯 | 安装计划绑定来源 | 实际装入代码和依赖状态 |
| 退出与核对 | 配置分区和重新加载提示 | 故障完整恢复 |

> **思考**：技能覆盖的落盘和插件构建重试有不同恢复边界。固定仓库提交和已安装回执不能单独确认安全或已经加载。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把已有技能市场和本地专家、连接器集合放到同一 DSH 工具与界面中，身份和版本可分别审阅。[Q01](#research-q01) [Q03](#research-q03)

不同对象有独立写路径，Workshop 仅报告能力而保留写入关闭。技能覆盖和构建权限修改仍需独立回退验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

技能覆盖的落盘和插件构建重试有不同恢复边界。固定仓库提交和已安装回执不能单独确认安全或已经加载。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察目录浏览。若要评估安装，使用可抛弃 profile，核对来源、实际构建权限和恢复；安装或加载状态不明时，回手工审核。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认目录工具、计划校验、宿主安装和不同管理能力边界。真实宿主与恢复结果待验证。

- 已检查：作者 README、包清单、源码路径 plugins/plugins/omnimux-market/package.json、plugins/plugins/omnimux-market/cordis.patch.yml、plugins/plugins/omnimux-market/README.md、plugins/plugins/omnimux-market/src/host.ts、plugins/plugins/omnimux-market/src/client/apply.js、plugins/plugins/omnimux-market/src/install.ts、plugins/plugins/omnimux-market/src/plugin-market.ts、plugins/plugins/omnimux-market/src/dsh-cli.ts、plugins/plugins/omnimux-market/lib/expert/summon.js、plugins/plugins/omnimux-market/lib/expert/install.js、plugins/plugins/omnimux-market/lib/host.js 及固定范围 inventory；组件：plugins/plugins/omnimux-market。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Market 同仓子包的宿主接线、目录、代表性安装路径与授权边界。
- 下一步：只读目录先查身份，写入仅在隔离 profile 核对实际加载、权限差异和恢复。

**分析版本**

- **仓库**：[omnimux-ai/omnimux-client](https://github.com/omnimux-ai/omnimux-client)
- **版本号**：0.2.13-omni.2（[固定提交 291573a](https://github.com/omnimux-ai/omnimux-client/tree/291573a172873940e699ef81eb0438446f51d154)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

串联已审来源、目标 profile 构建权限及真实加载版本，可能更容易发现失败后配置漂移。用同一目录任务和受控故障对照人工流程。[Q02](#research-q02) [Q04](#research-q04)

只读目录先查身份，写入仅在隔离 profile 核对实际加载、权限差异和恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 178 | 17181 | — | — | 177378 |
| .md | example | 3 | 389 | — | — | 4214 |
| .ts | example | 1 | 62 | 60 | 1 | — |
| .js | source | 88 | 26231 | 23681 | 1998 | — |
| .mjs | source | 2 | 105 | 82 | 13 | — |
| .ts | source | 47 | 12638 | 11117 | 683 | — |
| .js | test | 77 | 13109 | 11509 | 535 | — |
| .jsx | source | 6 | 1674 | 1497 | 44 | — |
| .ts | test | 46 | 9585 | 8714 | 356 | — |
| .mjs | test | 1 | 88 | 73 | 11 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 292](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=292&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 289](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=289&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：统一市场如何连接发现、安装与宿主加载，哪些边界需要使用者独立验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 目录、界面和宿主工具如何组合？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

OmniMux 用户查找适合当前任务的技能、插件和连接器时，原来可以打开相应目录，再到宿主单独配置。Market 作为独立 Cordis 包挂载，把四类目录入口接到侧栏面板、可点击书签卡及工具。宿主工具允许按关键词等查找技能，也在 settings 服务可用时登记配置。作者说明它继承 SkillHub 的目录与部分安装能力，另外将本地专家、技能和连接器目录组合到统一入口。聚合和接入是此包增量，目录内容来自不同上游。

用户可先查身份和资料，再针对对象决定是否安装。工具出现或卡片返回不证明包已落盘，也不证明目标 Host 已加载；查询、安装和重启后验收须分别观察。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/plugins/omnimux-market/README.md:1-19](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/README.md#L1-L19)

作者说明上游关系与四类目录。

<details>
<summary>查看原文（19行）</summary>

```text
# omnimux-market · 插件市场

OmniMux 的 DeepSeek Harness 插件市场：一个插件、四个 tab——**技能 / 插件 / 专家 / 连接器**。基于开源的 [@cocofhu/skillhub](https://github.com/cocofhu/skillhub) v0.2.13（MIT）二次开发，fork 改名而来。

- **取代** 第三方插件 [`@cocofhu/skillhub`](https://www.npmjs.com/package/@cocofhu/skillhub)（原版请自行禁用，功能已全部包含在本插件）
- **取代** `omnimux-gallery`（已标记 DEPRECATED 待下线，其「专家 / 技能 / 连接器」能力已迁移到本插件的对应 tab）

## 功能

侧栏底部的 **插件市场** 按钮在聊天区打开独立面板，四个 tab 可切换：

| Tab | 数据来源 | 能做什么 |
| --- | --- | --- |
| 技能 | [SkillHub](https://skillhub.cn) 公开 API | 关键词 / 分类搜索，卡片点开详情（概述、版本历史、TRACE 评测），zip 安装、指定版本、卸载 |
| 插件 | SkillHub 的 DSH 插件目录（GitHub MIT 开源插件） | 分类浏览、仓库详情，install-plan 校验 pinned commit 后在宿主进程执行安装，进度条 + 一键重启 |
| 专家 | 本地静态目录 `catalog/`（105 条：专家 + 专家团） | 分类 / 关键词过滤；点卡片即 **召唤**：未安装先装进 skills 目录，把 `/技能名` 手势写进当前输入框；空白会话自动切换专家模式预设 |
| 连接器 | 本地静态目录 `catalog/`（18 条） | 点卡片切换 **安装 / 卸载**；MCP 连接器写入 profile 的 `cordis.patch.yml` 托管段（见下） |

对话流内同样可用技能搜索卡片与详情抽屉；界面跟随 Harness 中英文。
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-market/src/host.ts:155-168](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/host.ts#L155-L168)

初始化与技能搜索工具登记。

<details>
<summary>查看原文（14行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  const cfg = withDefaults(config)
  assignConfig(cfg, readOverlay())
  configureHttpJsonCache({ ttlMs: Math.max(15, cfg.plazaCacheTtlSec) * 1000 })

  ctx.tools.register(defineTool({
    name: 'skillhub_search',
    description:
      'Search skills across OmniMux custom catalog, WorkBuddy local market, and SkillHub remote; show clickable cards. ALWAYS call this instead of web_search, skill-catalog, load_skill, or bash when the user wants to find/recommend/browse skills. Call EXACTLY ONCE per user message. You extract the search topic: pass a real keyword (PDF, 周报, face-warp), not the user\'s whole sentence. Omit query to browse popular skills. For 还有吗, reuse the previous query with offset = cards already shown. After cards appear, reply with AT MOST one short sentence only when the user asked solely to find/browse skills; when the same message also asks for another task, show the cards and then continue that task normally.',
    parameters: {
      query: { type: 'string', description: 'Main keyword, e.g. PDF or 周报. Optional when category is set.' },
      queries: {
        type: 'array',
        items: { type: 'string' },
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-market/src/host.ts:405-414](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/host.ts#L405-L414)

设置服务不具备时只省略设置登记。

<details>
<summary>查看原文（10行）</summary>

```text
  // 插件配置页按 Host settings 命名空间分发 settings.plugin.item。
  // 不登记 omnimux-market 的话，客户端卡片永远不会被 dispatch。
  // settings 服务仅在组合了 profileContext 时存在（官方 settings 行在无上下文时 disabled），
  // 桌面宿主没有它：改为按需取用，缺席时不注册命名空间，不阻塞激活。
  const settingsService = typeof ctx.get === 'function'
    ? (ctx.get('settings') as { register?: (ns: string, schema: typeof Config, options?: { base?: Config }) => void } | undefined)
    : undefined
  if (settingsService && typeof settingsService.register === 'function') {
    settingsService.register('omnimux-market', Config, { base: config })
  }
```

</details>

**依据 4 · 源码核查**：[plugins/plugins/omnimux-market/src/client/apply.js:178-197](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/client/apply.js#L178-L197)

侧栏市场界面实际登记。

<details>
<summary>查看原文（20行）</summary>

```text
      if (typeof ctx.inject === "function") {
        ctx.inject(["betterSidebar"], (inner) => {
          const sidebar = inner.betterSidebar ?? inner.get?.("betterSidebar");
          if (!sidebar || typeof sidebar.registerTab !== "function") return;
          try {
            window.__omnimuxWorkbench?.bind?.({ betterSidebar: sidebar });
          } catch {}
          const registerPlazaTab = () => sidebar.registerTab({
            id: PLAZA_TAB_ID,
            title: () => lookup("plaza.title") || "Skills & Experts",
            icon: renderPlazaIcon,
            order: 25,
            hidden: false,
            single: true,
            component: (props) => h(PlazaView, { ...props }),
          });
          if (typeof ctx.effect === "function") {
            ctx.effect(() => registerPlazaTab(), "omnimux-market: plaza tab");
          } else {
            registerPlazaTab();
```

</details>

#### 缺口

- 目录服务完全可用性和真实用户任务未验收
  **影响**：无法确认发现能力和跨来源覆盖率
  **进一步探讨**：在隔离工作区比对目录项身份、工具结果及授权范围

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 技能与插件安装如何限制范围及避免错误落盘？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

技能先匹配本地目录或内置来源，否则下载选定版本的包，要求存在 SKILL.md，经路径整理写进暂存目录。安装覆盖会先移除原目录再重命名暂存目录，若中间步骤失败，随后清理暂存并抛错，代码没有在该分支自动还原旧目录。技能更新需要事先具备可恢复副本。

插件安装按选定仓库取得服务计划，要求固定 Git 引用并校验仓库和计划声明的提交是否一致，排除强制安装且只走已定 profile。Host 从计划提取来源后调用宿主安装，不直接执行计划字符串。固定来源能追溯，插件本身及依赖的安全仍需检查。安装器在构建过程受阻时存在扩大构建脚本许可的兼容分支，并重试；该变动影响 profile，当前入口未展示自动还原行为。管理员应避免在生产 profile 用市场代替安装审阅，尤其在构建许可改变时核对和恢复配置。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-market/src/install.ts:43-82](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/install.ts#L43-L82)

本地与远程技能路线及暂存覆盖失败分支。

<details>
<summary>查看原文（40行）</summary>

```text
export async function installSkill(slug: string, cfg: PluginConfig, deps: InstallDeps = defaultDeps, signal?: AbortSignal, version?: string, catalogId?: string): Promise<InstallResult> {
  const raw = String(slug || '')
  let lookup = raw
  try {
    lookup = parseSlug(raw)
  }
  catch {
    lookup = raw.trim().toLowerCase()
  }
  const catalogItem = findCatalogSkill(lookup, catalogId)
  if (catalogItem) return installFromCatalog(catalogItem, cfg, signal)
  const localBundledDir = resolveLocalBundledSkillDir(lookup, packageRoot())
  if (localBundledDir) return installFromLocalDir(lookup, localBundledDir, cfg)
  const id = parseSlug(slug)
  const requested = parseVersion(version)
  const files = await downloadSkillFiles(id, cfg, deps, signal, requested)
  if (!files['SKILL.md']) throw new Error(`技能 ${id} 缺少 SKILL.md`)
  const target = skillDir(cfg.skillsDir, id)
  await mkdir(cfg.skillsDir, { recursive: true })
  const staging = await mkdtemp(join(cfg.skillsDir, `.tmp-${id}-`))
  try {
    for (const [path, body] of Object.entries(files)) {
      const rel = safeRelPath(path)
      const dest = join(staging, rel)
      await mkdir(dirname(dest), { recursive: true })
      await writeFile(dest, body)
    }
    await rm(target, { recursive: true, force: true })
    await rename(staging, target)
  } catch (err) {
    await rm(staging, { recursive: true, force: true }).catch(() => undefined)
    throw err
  }
  const meta = parseFrontmatter(files['SKILL.md'].toString('utf8'))
  return {
    slug: id,
    name: meta.name || id,
    version: meta.version || requested,
    path: target,
    files: Object.keys(files).length,
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-market/src/install.ts:189-209](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/install.ts#L189-L209)

归一压缩内容并检查相对路径。

<details>
<summary>查看原文（21行）</summary>

```text
async function downloadSkillFiles(slug: string, cfg: PluginConfig, deps: InstallDeps = defaultDeps, signal?: AbortSignal, version?: string): Promise<Record<string, Buffer>> {
  const id = parseSlug(slug)
  const ver = parseVersion(version)
  const zipUrl = `${cfg.apiBase.replace(/\/$/, '')}/api/v1/download?slug=${encodeURIComponent(id)}${ver ? `&version=${encodeURIComponent(ver)}` : ''}&source=dsh`
  const { body, contentType } = await deps.fetchBytes(zipUrl, fetchOpts(cfg), signal)
  if (!/zip|octet-stream/i.test(contentType) && body.subarray(0, 2).toString() !== 'PK') {
    throw new Error(`SkillHub download 不是 zip: ${id}`)
  }
  return normalizeZipFiles(unzipToFiles(body))
}

export function normalizeZipFiles(files: Record<string, Buffer>): Record<string, Buffer> {
  const keys = Object.keys(files)
  const prefix = commonTopDir(keys)
  const out: Record<string, Buffer> = {}
  for (const [path, body] of Object.entries(files)) {
    const rel = prefix && path.startsWith(prefix) ? path.slice(prefix.length) : path
    if (!rel || rel.endsWith('/')) continue
    out[safeRelPath(rel)] = body
  }
  return out
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-market/src/plugin-market.ts:271-307](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/plugin-market.ts#L271-L307)

对所选身份和固定提交做计划校验。

<details>
<summary>查看原文（37行）</summary>

```text
export function resolveInstallSource(
  raw: unknown,
  expected: { owner: string; name: string; fullName: string },
): string {
  if (!raw || typeof raw !== 'object') throw new Error('安装计划无效')
  const plan = raw as Record<string, unknown>
  const command = String(plan.command || '')
  if (/(?:^|\s)--force(?:\s|$)/.test(command) || /(?:^|\s)-f(?:\s|$)/.test(command)) {
    throw new Error('拒绝带 --force 的安装计划')
  }
  const profile = String(plan.profile || 'web').trim() || 'web'
  if (profile !== 'web') throw new Error('仅支持 web profile')
  let source = String(plan.source || '').trim()
  if (!source) {
    const matched = /^dsh plugin --profile web add (\S+)$/.exec(command.trim())
    if (!matched) throw new Error('安装计划没有可用的 source')
    source = matched[1]
  }
  const pin = GITHUB_PIN.exec(source)
  if (!pin) throw new Error('安装计划 source 不是 pinned github 规格')
  const repo = pin[1]
  const sha = pin[2]
  const expectedRepo = `${expected.owner}/${expected.name}`
  if (repo.toLowerCase() !== expectedRepo.toLowerCase()) {
    throw new Error('安装计划仓库与所选插件不一致')
  }
  const plugin = plan.plugin && typeof plan.plugin === 'object' ? plan.plugin as Record<string, unknown> : {}
  const fullName = String(plugin.fullName || '').trim()
  if (fullName && fullName.toLowerCase() !== expectedRepo.toLowerCase() && fullName.toLowerCase() !== expected.fullName.toLowerCase()) {
    throw new Error('安装计划 fullName 与所选插件不一致')
  }
  const headSha = String(plugin.headSha || '').trim()
  if (headSha && headSha.toLowerCase() !== sha.toLowerCase()) {
    const a = headSha.toLowerCase()
    const b = sha.toLowerCase()
    if (!a.startsWith(b) && !b.startsWith(a)) throw new Error('安装计划 commit 与 source 不一致')
  }
```

</details>

**依据 4 · 源码核查**：[plugins/plugins/omnimux-market/src/plugin-market.ts:329-344](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/plugin-market.ts#L329-L344)

把来源交给宿主安装并单独提示重启。

<details>
<summary>查看原文（16行）</summary>

```text
export async function installMarketPlugin(
  plugin: { owner: unknown; name: unknown; fullName?: unknown },
  cfg: PluginConfig,
  deps: Partial<PluginInstallDeps> = {},
): Promise<PluginInstallResult> {
  const fetchImpl = deps.fetchJson ?? fetchJson
  const ref = parsePluginRef(plugin.owner, plugin.name)
  const plan = await fetchInstallPlan(cfg, ref.owner, ref.name, fetchImpl)
  const source = resolveInstallSource(plan, ref)
  const log = await addDshPlugin(source, deps.runDshPlugin ? { runDshPlugin: deps.runDshPlugin } : {})
  return {
    fullName: ref.fullName,
    source,
    restartedHint: true,
    log: log.slice(-4000),
  }
```

</details>

**依据 5 · 源码核查**：[plugins/plugins/omnimux-market/src/dsh-cli.ts:270-296](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/dsh-cli.ts#L270-L296)

安装重试可能改变 profile 的构建许可；此范围未见恢复。

<details>
<summary>查看原文（27行）</summary>

```text
): Promise<string> {
  const run = deps.runDshPlugin ?? runDshPlugin
  const allowAllBuilds = deps.allowAllBuilds ?? writeDangerouslyAllowAllBuilds
  const retryAfterPrepare = async (err: unknown): Promise<string> => {
    const text = err instanceof Error ? err.message : String(err)
    if (!isPrepareBlocked(text)) throw rewritePnpmError(err)
    allowAllBuilds(deps.profileDir ?? webProfileDir())
    try {
      return await run(WEB_PROFILE, ['add', source])
    } catch (retryErr) {
      throw rewritePnpmError(retryErr)
    }
  }
  try {
    return await run(WEB_PROFILE, ['add', source])
  } catch (err) {
    const text = err instanceof Error ? err.message : String(err)
    if (text.includes('ERR_PNPM_PUBLIC_HOIST_PATTERN_DIFF')) {
      await run(WEB_PROFILE, ['install', '--no-frozen-lockfile'])
      try {
        return await run(WEB_PROFILE, ['add', source])
      } catch (retryErr) {
        return await retryAfterPrepare(retryErr)
      }
    }
    return await retryAfterPrepare(err)
  }
```

</details>

#### 缺口

- 未执行任何安装也没有目标 pnpm 环境记录
  **影响**：无法确认哪些正常安装任务真的改变构建权限或可可靠恢复
  **进一步探讨**：用可抛弃测试 profile 评审安装前后配置差异与回退证据

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 专家、连接器和 Workshop 是否走同一授权与写入路径？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

专家召唤读目录身份，缺安装时先装相应项，再返回技能手势，空会话且预设存在时附预设。连接器则写入 profile 的 MCP 托管段，使用精确身份判断重复；卸载只尝试移除托管条目。写 patch 后仍需下次 Host 重启才能验证是否生效。专家卡出现、MCP 记录存在和 Host 具有实际可用服务分别核对。

常规市场路由请求宿主认证，额外兼容旧认证入口；旧服务不可用或裁决拒绝时保护处理。独立 Workshop 的能力结果明确 writable=false，默认挂载只授权能力检查且还需精确来源。有常规市场写路径不能推断 Workshop 可安装或自动建立完整库存。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-market/lib/expert/summon.js:16-32](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/lib/expert/summon.js#L16-L32)

专家召唤、按需安装、手势和空会话预设。

<details>
<summary>查看原文（17行）</summary>

```text
export function summonItem(opts) {
  const item = findItem(opts.catalog, opts.id)
  if (!item) throw new Error(`unknown item ${opts.id}`)
  if (item.kind === 'connector') throw new Error('connectors are installed, not summoned')
  const roots = { home: opts.home, profileDir: opts.profileDir, packageRoot: opts.packageRoot }
  if (!isInstalled(item, roots)) installItem({ ...opts, id: item.id })
  if (!item.skill) throw new Error(`item ${item.id} missing skill`)
  const gesture = `/${item.skill}`
  const hasExpertMode = existsSync(expertModePresent(opts.home))
  const stagePreset = opts.sessionState === 'blank' && hasExpertMode ? 'expert-mode' : null
  return {
    id: item.id,
    skill: item.skill,
    gesture,
    stagePreset,
    sessionState: opts.sessionState,
  }
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-market/lib/expert/install.js:578-587](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/lib/expert/install.js#L578-L587)

将连接器写到 profile 的托管段。

<details>
<summary>查看原文（10行）</summary>

```text
export function writeMcpRow(profileDir, item) {
  if (item.source.type !== 'mcp') throw new Error(`item ${item.id} is not an mcp source`)
  const patchPath = join(profileDir, 'cordis.patch.yml')
  mkdirSync(dirname(patchPath), { recursive: true })
  const existing = existsSync(patchPath) ? readFileSync(patchPath, 'utf8') : '[]\n'
  const row = formatMcpRow(item)
  const next = spliceManaged(existing, row)
  writeFileSync(patchPath, next)
  invalidateCatalogMemos()
}
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-market/lib/expert/install.js:619-634](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/lib/expert/install.js#L619-L634)

已有段的整行匹配及边界。

<details>
<summary>查看原文（16行）</summary>

```text
export function spliceManaged(text, row) {
  const begin = MCP_BEGIN
  const end = MCP_END
  const start = text.indexOf(begin)
  const stop = text.indexOf(end)
  if (start >= 0 && stop > start) {
    const before = text.slice(0, start)
    const block = text.slice(start, stop + end.length)
    const after = text.slice(stop + end.length)
    // 幂等判断用整行精确匹配：行首 `    - id: esc-mcp-cn-tencent-docs` 是
    // `    - id: esc-mcp-cn-tencent-docs-oa` 的前缀，子串匹配会误判"已写入"
    const header = row.split('\n')[0]
    const rowId = header.trim().slice('- id: '.length)
    if (mcpRowPattern(rowId).test(block)) return text
    const inserted = block.replace(end, `${row}\n${end}`)
    return before + inserted + after
```

</details>

**依据 4 · 源码核查**：[plugins/plugins/omnimux-market/lib/expert/install.js:650-658](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/lib/expert/install.js#L650-L658)

卸载只处理托管行。

```text
export function removeMcpRow(profileDir, item) {
  const patchPath = join(profileDir, 'cordis.patch.yml')
  if (!existsSync(patchPath)) return
  const text = readFileSync(patchPath, 'utf8')
  const next = dropManagedRow(text, mcpRowId(item.id))
  if (next === text) return
  writeFileSync(patchPath, next)
  invalidateCatalogMemos()
}
```

**依据 5 · 源码核查**：[plugins/plugins/omnimux-market/src/host.ts:341-371](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/host.ts#L341-L371)

市场路由与旧 Host 的认证拒绝。

<details>
<summary>查看原文（31行）</summary>

```text
  ctx.inject(['webServer'], (c) => {
    const server = (c as unknown as { webServer: { register: (route: { kind: string; path: string; auth?: 'anonymous' | 'required' | 'deny'; handler: (req: IncomingMessage, res: ServerResponse, peer?: unknown) => void | Promise<void> }) => void } }).webServer
    const hostRequestRejection = (req: IncomingMessage, peer?: unknown): number | undefined => {
      if (peer !== undefined && peer !== null && typeof peer === 'object') return undefined
      try {
        const service = (c as unknown as { get(name: string): unknown }).get('connection') as {
          requestRejection?: (r: IncomingMessage) => number | { status: number } | undefined
        } | undefined
        if (typeof service?.requestRejection !== 'function') return 503
        const raw = service.requestRejection(req)
        if (raw === undefined) return undefined
        const status = typeof raw === 'number' ? raw : raw?.status
        return typeof status === 'number' && Number.isInteger(status) && status >= 400 && status <= 599 ? status : 403
      } catch {
        return 503
      }
    }
    const guardRoute = (handler: (req: IncomingMessage, res: ServerResponse) => void | Promise<void>) =>
      async (req: IncomingMessage, res: ServerResponse, peer?: unknown) => {
        const rejection = hostRequestRejection(req, peer)
        if (rejection !== undefined) {
          res.statusCode = rejection
          res.setHeader('content-type', 'application/json; charset=utf-8')
          res.setHeader('cache-control', 'no-store')
          res.end(JSON.stringify({ ok: false, error: 'request-denied' }))
          return
        }
        await handler(req, res)
      }
    server.register({ kind: 'exact', path: '/omnimux-market', auth: 'required', handler: guardRoute((req, res) => handleApi(req, res, cfg)) })
    server.register({ kind: 'exact', path: '/omnimux-market/icon', auth: 'required', handler: guardRoute((req, res) => handleIcon(req, res, cfg)) })
```

</details>

**依据 6 · 源码核查**：[plugins/plugins/omnimux-market/src/host.ts:395-402](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/host.ts#L395-L402)

默认 Workshop 只授权能力检查。

```text
    // cfg.skillsDir alone does not prove all effective provider roots or read authorization.
    const authorization: WorkshopReadAuthorization = { connection, trustedOrigin: config.workshopOrigin,
      authorizeRead: (_req, method) => method === 'workshopCapabilities' }
    const workshop = createWorkshopReadHost(cfg, authorization)
    for (const method of WORKSHOP_READ_METHODS) {
      server.register({ kind: 'exact', path: `/omnimux-market/workshop/${method}`, auth: 'required',
        handler: (req, res, peer) => handleWorkshopApi(req, res, method, workshop, authorization, peer) })
    }
```

**依据 7 · 源码核查**：[plugins/plugins/omnimux-market/lib/host.js:54-65](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/lib/host.js#L54-L65)

独立 Workshop 范围与只读能力明确。

<details>
<summary>查看原文（12行）</summary>

```text
    const authorize = (req, method, peer) => guard.authorizeHeaders(req, method, peer);
    return {
        async workshopCapabilities(req, peer) {
            await authorize(req, 'workshopCapabilities', peer);
            return { scopeKey: scope?.scopeKey || null, scopeLabel: scope?.label || '未核实', scopeVerified: scope?.complete === true,
                connectionAuth: !!options.connection, exactOrigin: canonicalWorkshopOrigin(options.trustedOrigin) !== null,
                operationAuth: false, registryVerify: false, unifiedPolicy: false, commitBarrier: false, writable: false,
                reasons: [...(scope?.reasons || ['SCOPE_UNVERIFIED']), 'OPERATION_AUTH_UNVERIFIED', 'REGISTRY_VERIFY_UNAVAILABLE', 'COMMIT_BARRIER_UNAVAILABLE'] };
        },
        async workshopInventory(req, peer) {
            await authorize(req, 'workshopInventory', peer);
            return inventory.reconcile();
```

</details>

#### 缺口

- 未重启 Host 验证具体连接器和 Workshop 配置
  **影响**：无法确认运行服务与 profile 的实际对应关系
  **进一步探讨**：验证可抛弃 profile 前后的配置及显式拒绝，核对安装与运行状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么证据足以建议试用或只观察？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有 OmniMux、常重复找技能和预设的人可以先评估只读目录体验。四个入口合在同一面有查找价值，但可编辑内容落盘、第三方依赖安装和 MCP 启动都需要单独维护。首次要核对 profile、来源及权限；持续涉及目录可用性、第三方更新与重启；失败恢复还要重新读盘、对照原配置并核对是否有半安装。没有实际用时和资源记录。

一个值得验证的方向是将已审安装计划、构建许可和实际 Host 加载记录串在一起，再比较人工审核与市场流程的返工。当前证据只能支持继续观察目录聚合；如果准备采用写路径，须先证明已有备份、构建权限不被持续扩大、退出能回到原配置。遇仓库/载入版本无法核对时，维持手工审核。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-market/src/install.ts:58-74](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/install.ts#L58-L74)

技能落盘及错误处理需要规划回退。

<details>
<summary>查看原文（17行）</summary>

```text
  const files = await downloadSkillFiles(id, cfg, deps, signal, requested)
  if (!files['SKILL.md']) throw new Error(`技能 ${id} 缺少 SKILL.md`)
  const target = skillDir(cfg.skillsDir, id)
  await mkdir(cfg.skillsDir, { recursive: true })
  const staging = await mkdtemp(join(cfg.skillsDir, `.tmp-${id}-`))
  try {
    for (const [path, body] of Object.entries(files)) {
      const rel = safeRelPath(path)
      const dest = join(staging, rel)
      await mkdir(dirname(dest), { recursive: true })
      await writeFile(dest, body)
    }
    await rm(target, { recursive: true, force: true })
    await rename(staging, target)
  } catch (err) {
    await rm(staging, { recursive: true, force: true }).catch(() => undefined)
    throw err
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-market/src/dsh-cli.ts:270-296](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/dsh-cli.ts#L270-L296)

安装失败兼容分支影响维护成本。

<details>
<summary>查看原文（27行）</summary>

```text
): Promise<string> {
  const run = deps.runDshPlugin ?? runDshPlugin
  const allowAllBuilds = deps.allowAllBuilds ?? writeDangerouslyAllowAllBuilds
  const retryAfterPrepare = async (err: unknown): Promise<string> => {
    const text = err instanceof Error ? err.message : String(err)
    if (!isPrepareBlocked(text)) throw rewritePnpmError(err)
    allowAllBuilds(deps.profileDir ?? webProfileDir())
    try {
      return await run(WEB_PROFILE, ['add', source])
    } catch (retryErr) {
      throw rewritePnpmError(retryErr)
    }
  }
  try {
    return await run(WEB_PROFILE, ['add', source])
  } catch (err) {
    const text = err instanceof Error ? err.message : String(err)
    if (text.includes('ERR_PNPM_PUBLIC_HOIST_PATTERN_DIFF')) {
      await run(WEB_PROFILE, ['install', '--no-frozen-lockfile'])
      try {
        return await run(WEB_PROFILE, ['add', source])
      } catch (retryErr) {
        return await retryAfterPrepare(retryErr)
      }
    }
    return await retryAfterPrepare(err)
  }
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-market/src/plugin-market.ts:329-344](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-market/src/plugin-market.ts#L329-L344)

安装结果与重启提示分开。

<details>
<summary>查看原文（16行）</summary>

```text
export async function installMarketPlugin(
  plugin: { owner: unknown; name: unknown; fullName?: unknown },
  cfg: PluginConfig,
  deps: Partial<PluginInstallDeps> = {},
): Promise<PluginInstallResult> {
  const fetchImpl = deps.fetchJson ?? fetchJson
  const ref = parsePluginRef(plugin.owner, plugin.name)
  const plan = await fetchInstallPlan(cfg, ref.owner, ref.name, fetchImpl)
  const source = resolveInstallSource(plan, ref)
  const log = await addDshPlugin(source, deps.runDshPlugin ? { runDshPlugin: deps.runDshPlugin } : {})
  return {
    fullName: ref.fullName,
    source,
    restartedHint: true,
    log: log.slice(-4000),
  }
```

</details>

#### 缺口

- 无相同目录任务及失败恢复实测
  **影响**：不能判断净省时或是否增加维护成本
  **进一步探讨**：比较同一低风险目录的人工审阅、安装状态与恢复后检查

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
