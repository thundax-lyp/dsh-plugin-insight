# DSH 插件健康检查

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5bf7beb](https://github.com/omdsh-dev/dsh-plugin-check/tree/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-plugin-check)
<!-- END META -->

> **功能**：模型可从宿主调用按形态分类的只读预检。

> **亮点**：模型可从宿主调用按形态分类的只读预检。 [Q01](#research-q01)

> **主要限制**：实际布局与成功率未验证。[Q02](#research-q02)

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
  - [Q01 · 可以预查哪些仓库？](#detail-section-11)
  - [Q02 · 批量结果可代表整个目录吗？](#detail-section-12)
  - [Q03 · 怎样衡量预检节时和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复审查不同 DSH 插件仓库的维护者

逐一人工查公开协议和补丁。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 静态预检 | 定位清单和补丁问题 | 需要有效目标目录 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH tools | 必需 | 挂载扩展 | 回原发布流程 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 选择混合形态本地样本 | 核对之前和之后的实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 现有宿主资源 | 装配、复核与退出 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 效果 | 固定接线可核 | 独立成效未测 |

> **思考**：实际布局与成功率未验证。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：模型可从宿主调用按形态分类的只读预检。 [Q01](#research-q01)

scan 只看目录中符合前缀和项目标志的直接子目录，有限制且跳过识别出的目录链接。单项 skill 只核指定前置字段，工具不执行目标构建。项目即使静态通过，也可能缺运行依赖。

<a id="detail-section-5"></a>

### 1.4 主要限制

实际布局与成功率未验证。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

若分类误判、未覆盖或真实装配失败，就回正式发布检查。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、cordis.patch.yml 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：用小批已知好坏样本，对比人工清单、预检结果和宿主装配回执。检查警告提升错误后的误报，遇到版本协议漂移就撤工具回人工清单。

**分析版本**

- **仓库**：[omdsh-dev/dsh-plugin-check](https://github.com/omdsh-dev/dsh-plugin-check)
- **版本号**：0.1.0（[固定提交 5bf7beb](https://github.com/omdsh-dev/dsh-plugin-check/tree/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc)）
- **版本日期**：2026-09-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

记录每形态正常与缺字段样本结果。[Q03](#research-q03)

用小批已知好坏样本，对比人工清单、预检结果和宿主装配回执。检查警告提升错误后的误报，遇到版本协议漂移就撤工具回人工清单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 11 | 1514 | 1254 | 280 | — |
| .md | source | 2 | 275 | — | — | 2340 |
| .ts | source | 11 | 1625 | 1242 | 262 | — |
| .ts | test | 9 | 977 | 864 | 16 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/omdsh-dev/dsh-plugin-check/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH 插件健康检查的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 可以预查哪些仓库？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

工具区分 registry、skill、collection、bundle 及 tool bundle。对 bundle 静态检查清单、Patch、构建线索和核心条目，而未知或基础设施类会明确跳过。用于快速发现缺字段等问题，实际可安装性仍需验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:135-171](https://github.com/omdsh-dev/dsh-plugin-check/blob/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc/src/index.ts#L135-L171)

形态路由、具体检查及未覆盖。

<details>
<summary>查看原文（37行）</summary>

```text
  switch (kind) {
    case 'registry': {
      issues.push(...await checkRegistry(dir))
      break
    }
    case 'skill': {
      issues.push(...await checkSkill(dir))
      break
    }
    case 'collection': {
      issues.push(...await checkCollection(dir))
      issues.push(...await checkProfileInstallDocs(dir, kind))
      break
    }
    case 'tool-bundle':
    case 'bundle': {
      const { issues: manifestIssues, pkg } = await checkManifest(dir)
      issues.push(...manifestIssues)
      if (pkg !== null) {
        const patchIssues = await checkPatch(dir, kind, pkg['name'] as string | undefined)
        issues.push(...patchIssues)
        issues.push(...await checkBuildPitfalls(dir, kind, pkg))
        // 生态合规（plan §4.5）：core row id + 安装边界文档
        issues.push(...await checkCoreRowIdsOf(dir))
        const docs = await checkProfileInstallDocs(dir, kind)
        issues.push(...docs)
        const hasPatchDecl = (pkg['dsh'] as { bundle?: { patch?: unknown } } | undefined)?.bundle?.patch !== undefined
        if (!isBundleInstallable(hasPatchDecl, docs)) {
          issues.push({ code: 'manual-install-only', detail: '无法通过标准 Profile Bundle 安装（缺 dsh.bundle.patch 或 README 无 dsh plugin --profile add 示例）——补 patch 并在 README 首位给出标准安装命令' })
        }
      }
      break
    }
    case 'unknown':
    case 'infra': {
      issues.push({ code: 'unsupported-kind', detail: `仓库形态为 ${kind === 'infra' ? 'infra（多包/基础设施，无 bundle 入口）' : 'unknown（无法识别）'}——已跳过详细检查` })
      break
```

</details>

#### 缺口

- 分类准确率未知
  **影响**：错误分类会改变整套检查范围
  **进一步探讨**：用已知不同形态的本地样本对照分类

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 批量结果可代表整个目录吗？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

scan 只看目录中符合前缀和项目标志的直接子目录，有限制且跳过识别出的目录链接。单项 skill 只核指定前置字段，工具不执行目标构建。项目即使静态通过，也可能缺运行依赖。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:185-217](https://github.com/omdsh-dev/dsh-plugin-check/blob/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc/src/index.ts#L185-L217)

批量筛选与数量限制。

<details>
<summary>查看原文（33行）</summary>

```text
export async function scanDir(parent: string, strict: boolean): Promise<{ root: string; scanned: number; reports: RepoReport[] }> {
  const reports: RepoReport[] = []
  let entries: string[] = []
  try {
    entries = await fs.readdir(parent)
  } catch {
    throw new Error(`plugin_check: cannot read directory: ${parent}`)
  }
  const MAX_REPOS = 50
  for (const e of entries) {
    if (reports.length >= MAX_REPOS) break
    if (!e.startsWith('dsh-')) continue
    const full = join(parent, e)
    let st
    try { st = await fs.lstat(full) } catch { continue }
    if (!st.isDirectory() || st.isSymbolicLink()) continue
    // 有 package.json、dsh.plugin.json、SKILL.md、catalog.json，或 skills/*/SKILL.md 才算项目。
    // skill 仓库（例如 dsh-plugin-dev）通常把 SKILL.md 放在 skills/<name>/ 下。
    let marker = false
    for (const m of ['package.json', 'dsh.plugin.json', 'SKILL.md', 'catalog.json']) {
      try { await fs.access(join(full, m)); marker = true; break } catch { /* 继续 */ }
    }
    if (!marker) {
      try {
        const skillEntries = await fs.readdir(join(full, 'skills'), { withFileTypes: true })
        marker = skillEntries.some(entry => entry.isDirectory())
          && (await Promise.all(skillEntries.filter(entry => entry.isDirectory()).map(async entry => {
            try { await fs.access(join(full, 'skills', entry.name, 'SKILL.md')); return true } catch { return false }
          }))).some(Boolean)
      } catch { /* 无 skills 目录 */ }
    }
    if (!marker) continue
    reports.push(await checkRepo(full, strict))
```

</details>

**依据 2 · 源码核查**：[src/index.ts:76-103](https://github.com/omdsh-dev/dsh-plugin-check/blob/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc/src/index.ts#L76-L103)

Skill 前置字段。

<details>
<summary>查看原文（28行）</summary>

```text
/** skill 形态基本校验：校验根 skill 和全部 skills/<name>/SKILL.md。 */
async function checkSkill(dir: string): Promise<CheckIssue[]> {
  const issues: CheckIssue[] = []
  const files = await findSkillFiles(dir)
  if (files.length === 0) {
    issues.push({ code: 'malformed-skill', detail: 'SKILL.md 缺失（根目录或 skills/<name>/SKILL.md）' })
    return issues
  }

  for (const file of files) {
    const label = file.slice(dir.length + 1).replaceAll('\\', '/')
    let text: string
    try {
      text = await fs.readFile(file, 'utf8')
    } catch {
      issues.push({ code: 'malformed-skill', detail: `${label} 不可读` })
      continue
    }
    const m = /^---\r?\n([\s\S]*?)\r?\n---/.exec(text)
    if (!m) {
      issues.push({ code: 'malformed-skill', detail: `${label} 缺 frontmatter（--- 包裹的 YAML）` })
      continue
    }
    const fm = m[1]!
    if (!/^name:\s*\S+/m.test(fm)) issues.push({ code: 'malformed-skill', detail: `${label} frontmatter 缺 name` })
    if (!/^description:\s*\S+/m.test(fm)) issues.push({ code: 'malformed-skill', detail: `${label} frontmatter 缺 description` })
  }
  return issues
```

</details>

**依据 3 · 源码核查**：[src/index.ts:238-246](https://github.com/omdsh-dev/dsh-plugin-check/blob/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc/src/index.ts#L238-L246)

运行入口与只读范围。

```text
export function apply(ctx: Context): void {
  ctx.tools.register(defineTool({
    name: 'plugin_check',
    description:
      'Diagnose a dsh plugin repository by form (registry / skill / collection / bundle / tool-bundle): ' +
      'manifest protocol, dsh.plugin.json contract, cordis.patch.yml format, build pitfalls, hub registration. ' +
      'Actions: check (single repo directory), scan (all dsh-* projects under a parent directory), ' +
      'schema (check items with per-form applicability). Read-only: never modifies or builds the checked ' +
      'repository. path defaults to the current working directory; strict=true promotes warnings to errors.',
```

#### 缺口

- 实际布局与成功率未验证
  **影响**：可能漏扫合规项目
  **进一步探讨**：对照全目录清单与正式宿主装配

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样衡量预检节时和退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用小批已知好坏样本，对比人工清单、预检结果和宿主装配回执。检查警告提升错误后的误报，遇到版本协议漂移就撤工具回人工清单。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:222-246](https://github.com/omdsh-dev/dsh-plugin-check/blob/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc/src/index.ts#L222-L246)

入口支持单项、批量和自描述。

<details>
<summary>查看原文（25行）</summary>

```text
function runAction(args: PluginCheckArgs): Promise<string> {
  const strict = args.strict === true
  const target = typeof args.path === 'string' && args.path !== '' ? args.path : process.cwd()

  switch (args.action) {
    case 'check':
      return checkRepo(target, strict).then(r => JSON.stringify(r))
    case 'scan':
      return scanDir(target, strict).then(r => JSON.stringify(r))
    case 'schema':
      return Promise.resolve(JSON.stringify(CHECK_SCHEMA.map(({ code, severity, description, appliesTo }) => ({ code, severity, description, appliesTo }))))
    default:
      return Promise.reject(new Error(`plugin_check: unknown action "${args.action}"`))
  }
}

export function apply(ctx: Context): void {
  ctx.tools.register(defineTool({
    name: 'plugin_check',
    description:
      'Diagnose a dsh plugin repository by form (registry / skill / collection / bundle / tool-bundle): ' +
      'manifest protocol, dsh.plugin.json contract, cordis.patch.yml format, build pitfalls, hub registration. ' +
      'Actions: check (single repo directory), scan (all dsh-* projects under a parent directory), ' +
      'schema (check items with per-form applicability). Read-only: never modifies or builds the checked ' +
      'repository. path defaults to the current working directory; strict=true promotes warnings to errors.',
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:2-4](https://github.com/omdsh-dev/dsh-plugin-check/blob/5bf7beb29a78d0211e2b3bdccfd1222e6b2bc1cc/cordis.patch.yml#L2-L4)

独立挂载。

```text
- insert:
    - id: tool-plugin-check
      name: '@omdsh-dev/dsh-plugin-check'
```

#### 缺口

- 误报及节时未测
  **影响**：错误放行会增加排障
  **进一步探讨**：记录每形态正常与缺字段样本结果

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
