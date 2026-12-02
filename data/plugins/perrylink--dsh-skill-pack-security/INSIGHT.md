# DSH Skill Pack Security

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[6c52664](https://github.com/PerryLink/dsh-skill-pack-security/tree/6c5266460a667032a86defb5e1e0ac0486891205)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-skill-pack-security)
<!-- END META -->

> **功能**：在 DSH 提供安全审查技能与安装前风险报告，留待操作者核对来源和授权。

> **亮点**：[Q01](#research-q01) 统一报告并给可跟进的技能线索。

> **主要限制**：[Q02](#research-q02) 报告与宿主确实阻断安装之间还有何条件？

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
  - [Q01 · 安装前采购或审查插件时能用该包做什么？](#detail-section-11)
  - [Q02 · 报告可否自动阻挡安装，结果如何解释？](#detail-section-12)
  - [Q03 · 什么情况下值得并入现有人工审查？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 频繁人工审查即将采用的第三方扩展。

使用人工清单及原有依赖审查工具。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能 | 审查流程 | 依赖宿主技能服务 |
| 风险报告 | 辅助来源安全审核 | 预算及安装阻断需另核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的 DSH Provider | 是 | 挂载技能与工具 | 继续手工审查 |
| 可读、固定目标 | 是 | 提供可回查材料 | 保留缺口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核版本 | 审查者比对固定材料和已解析产物 | 版本和范围可确认 |
| 辅助审查 | 人工复查风险报告 | 不依据报告单独批准 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 检查 | 本地或网络与依赖工具 | 人工验证命中结果 | 预算有上限 |
| 退出 | 原审查流程 | 撤掉插件并恢复签审 | 真实负担未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 审查记录 | 结构化与建议技能 | 命中率 |
| 策略 | 报告有阻断字段 | 强制执行效果 |

> **思考**：[Q02](#research-q02) 报告与宿主确实阻断安装之间还有何条件？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 统一报告并给可跟进的技能线索。

绑定来源、工具报告、安全审批需独立核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 报告与宿主确实阻断安装之间还有何条件？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 限辅助防御性审查。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码审查，根依赖产物与拦截未验。

- 已检查：作者 README、包清单、源码路径 package.json、provider/cordis.patch.yml、provider/package.json、provider/src/index.ts、provider/src/vet/config.ts、provider/src/vet/engine.ts、provider/src/vet/tool.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：根 profile 装配及同树 Provider；已发行依赖产物未验。
- 下一步：固定源码静读。

**分析版本**

- **仓库**：[PerryLink/dsh-skill-pack-security](https://github.com/PerryLink/dsh-skill-pack-security)
- **版本号**：2.2.25（[固定提交 6c52664](https://github.com/PerryLink/dsh-skill-pack-security/tree/6c5266460a667032a86defb5e1e0ac0486891205)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 报告或能减少机械整理时间。

固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 62 | 6949 | — | — | 80090 |
| .mjs | source | 7 | 766 | 565 | 122 | — |
| .mjs | test | 1 | 89 | 79 | 2 | — |
| .ts | source | 17 | 3534 | 2804 | 517 | — |
| .md | example | 3 | 16 | — | — | 100 |
| .ts | example | 2 | 19 | 5 | 11 | — |
| .js | example | 1 | 13 | 4 | 8 | — |
| .mts | source | 1 | 791 | 598 | 138 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/PerryLink/dsh-skill-pack-security/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初研固定 6c5266460a667032a86defb5e1e0ac0486891205 的授权安装治理、报告界限和版本采用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装前采购或审查插件时能用该包做什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

管理者可给被许可审查的插件产生结构化安装前风险报告并追技能章节。根清单载入依赖 Provider；同树 Provider 源码按语言发布技能、可选登记确定性工具。固定根依赖版本为 2.2.16，而同树 Provider 清单为 2.2.25，因此本报告源码机制对应同树版本，不能作为已发布旧依赖能力的验收。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:34-49](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/package.json#L34-L49)

根 bundle 依赖并装配独立 Provider

<details>
<summary>查看原文（16行）</summary>

```text
  "dependencies": {
    "@perrylink/dsh-skill-pack-security-provider": "2.2.16"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-skill-filesystem": ">=0.1.2-rc.1 <0.2.0 || >=0.1.5-alpha.1 <0.2.0 || >=0.1.6-0 <0.2.0 || >=0.1.7-0 <0.2.0 || >=0.2.0-0 <0.3.0 || >=0.2.1-0 <0.3.0 || >=0.2.2-0 <0.3.0"
  },
  "devDependencies": {
    "@deepseek-ai/dsh-skill-filesystem": "0.2.2-rc.4",
    "@types/node": "^24.0.0",
    "typescript": "^5.9.3"
  },
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./provider/cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[provider/cordis.patch.yml:6-10](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/cordis.patch.yml#L6-L10)

实挂技能与工具 Provider

```text
- insert:
    - id: skill-pack-security
      name: '@perrylink/dsh-skill-pack-security-provider'
      config:
        language: zh
```

**依据 3 · 源码核查**：[provider/package.json:2-10](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/package.json#L2-L10)

同树 Provider 的版本和入口

```text
  "name": "@perrylink/dsh-skill-pack-security-provider",
  "version": "2.2.25",
  "description": "Provider plugin for dsh-skill-pack-security: registers the pack's skills/ (zh) or skills-en/ (en) edition on ctx.skills AND the plugin_vet supply-chain gate tool on ctx.tools (license/SBOM/commit-lock/malware scans + five-dimension risk card). Ships both skill editions embedded in pack/.",
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.1.2-rc.1 <0.2.0 || >=0.1.5-alpha.1 <0.2.0 || >=0.1.6-0 <0.2.0 || >=0.1.7-0 <0.2.0 || >=0.2.0-0 <0.3.0-0 || >=0.2.1-0 <0.3.0-0"
```

**依据 4 · 源码核查**：[provider/src/index.ts:129-146](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/index.ts#L129-L146)

真实注册技能和可选工具

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  const skillsRoot = resolveSkillsRoot(config.skillsDir, config.language ?? 'zh')
  ctx.effect(function* () {
    yield ctx.skills.registerProvider(control => new FileSystemSkillProvider(ctx, control, {
      providerName: 'skill-pack-security',
      includeDefaultRoots: false,
      customSkillDirs: [skillsRoot],
      watch: config.watch ?? false,
    }))
  })

  const vet = resolveVetConfig(config.vet)
  if (vet.enable) {
    ctx.effect(function* () {
      yield ctx.tools.register(buildVetTool(vet, config.language ?? 'zh'))
    })
  }
}
```

</details>

**依据 5 · 源码核查**：[provider/src/vet/tool.ts:171-192](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/tool.ts#L171-L192)

工具返回结构化结果和展示卡片

<details>
<summary>查看原文（22行）</summary>

```text
    output: {
      schema: REPORT_SCHEMA,
      render: (_args, value: unknown) => [textBlock(renderReport(value as VetReport, lang))],
    },
    timeoutMs: Math.max(config.timeoutMs * 4 + 5000, 30000),
    async execute(args, exec) {
      return await runVet(
        { target: args.target, ref: args.ref, checks: args.checks, policy: args.policy },
        config,
        lang,
        exec.signal,
      )
    },
    presentCall(args) {
      return { card: 'generic', kind: 'search', title: `plugin_vet ${args.target}`, rawInput: { target: args.target } }
    },
    presentResult(args, result) {
      const content = result.content as ContentBlock[]
      const firstText = content.find(block => block.type === 'text') as { text?: string } | undefined
      const verdict = /Verdict:\s*(\w+)/.exec(firstText?.text ?? '')?.[1]?.toUpperCase() ?? 'done'
      return { card: 'generic', title: `plugin_vet ${args.target}: ${verdict}`, content }
    },
```

</details>

#### 缺口

- 未安装固定根及其实际依赖
  **影响**：无法宣称源码版本与实际依赖产物同一行为
  **进一步探讨**：先复核解析的产物版本，再做安全的已授权样本

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 报告可否自动阻挡安装，结果如何解释？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

固定同树 Provider 默认给警示，deny 和 FAIL 产生带 blocked 的报告字段。当前证据能确认工具生成声明，尚不能证明注册了宿主安装入口拦截器。远程目标使用内置树分析，本地才可视配置和工具可用性尝试外部依赖扫描。下载失败、资源预算及缺失输入限制覆盖；PASS 或跳过都不能代替人工批准。

#### 证据与依据

**依据 1 · 源码核查**：[provider/src/index.ts:129-146](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/index.ts#L129-L146)

真实注册技能和可选工具

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  const skillsRoot = resolveSkillsRoot(config.skillsDir, config.language ?? 'zh')
  ctx.effect(function* () {
    yield ctx.skills.registerProvider(control => new FileSystemSkillProvider(ctx, control, {
      providerName: 'skill-pack-security',
      includeDefaultRoots: false,
      customSkillDirs: [skillsRoot],
      watch: config.watch ?? false,
    }))
  })

  const vet = resolveVetConfig(config.vet)
  if (vet.enable) {
    ctx.effect(function* () {
      yield ctx.tools.register(buildVetTool(vet, config.language ?? 'zh'))
    })
  }
}
```

</details>

**依据 2 · 源码核查**：[provider/src/vet/tool.ts:171-192](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/tool.ts#L171-L192)

工具返回结构化结果和展示卡片

<details>
<summary>查看原文（22行）</summary>

```text
    output: {
      schema: REPORT_SCHEMA,
      render: (_args, value: unknown) => [textBlock(renderReport(value as VetReport, lang))],
    },
    timeoutMs: Math.max(config.timeoutMs * 4 + 5000, 30000),
    async execute(args, exec) {
      return await runVet(
        { target: args.target, ref: args.ref, checks: args.checks, policy: args.policy },
        config,
        lang,
        exec.signal,
      )
    },
    presentCall(args) {
      return { card: 'generic', kind: 'search', title: `plugin_vet ${args.target}`, rawInput: { target: args.target } }
    },
    presentResult(args, result) {
      const content = result.content as ContentBlock[]
      const firstText = content.find(block => block.type === 'text') as { text?: string } | undefined
      const verdict = /Verdict:\s*(\w+)/.exec(firstText?.text ?? '')?.[1]?.toUpperCase() ?? 'done'
      return { card: 'generic', title: `plugin_vet ${args.target}: ${verdict}`, content }
    },
```

</details>

**依据 3 · 源码核查**：[provider/src/vet/engine.ts:188-199](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/engine.ts#L188-L199)

本地目标可调用外部扫描器，远程内置分析

<details>
<summary>查看原文（12行）</summary>

```text
  const lock = parseLockfile(resolved.files)
  const localHead = resolved.kind === 'local-path' ? await readLocalHead(resolved.resolved) : ''

  // External scanners (osv-scanner/npm audit) need a real on-disk project, so
  // they are orchestrated only for local targets; remote targets degrade to
  // the built-in tree scan with an explicit `builtin` source annotation.
  let scanner: ScannerResult | undefined
  if (config.externalScanners && resolved.kind === 'local-path') {
    scanner = await probeDependencyScanner(resolved.resolved, config.timeoutMs, signal)
  }

  const results = runChecks(
```

</details>

**依据 4 · 源码核查**：[provider/src/vet/engine.ts:220-233](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/engine.ts#L220-L233)

等级与 policy 的阻断字段

<details>
<summary>查看原文（14行）</summary>

```text
  let verdict: Verdict = 'pass'
  if (checks.some(check => check.verdict === 'fail')) verdict = 'fail'
  else if (scores.overall < 60) verdict = 'warn'

  const gateApplied = verdict === 'fail'
  const blocked = gateApplied && policy === 'deny'

  const followupSkills = new Set<string>(['security-audit'])
  for (const check of checks) {
    for (const finding of check.findings) {
      if (finding.level !== 'fail' && finding.level !== 'warn') continue
      const skillName = finding.skill.split(' ')[0]
      if (skillName !== '') followupSkills.add(skillName)
    }
```

</details>

**依据 5 · 源码核查**：[provider/src/vet/config.ts:47-55](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/config.ts#L47-L55)

默认预算、扫描器和警示政策

```text
  maxFiles: 800,
  maxFileBytes: 256 * 1024,
  maxExtractBytes: 64 * 1024 * 1024,
  maxDepNodes: 600,
  maxFindingsPerCheck: 12,
  userAgent: 'dsh-skill-pack-security/2.2.25 (+https://github.com/PerryLink/dsh-skill-pack-security)',
  dataResponsibility: true,
  externalScanners: true,
  gate: { policy: 'warn' },
```

**依据 6 · 源码核查**：[provider/src/vet/engine.ts:154-176](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/engine.ts#L154-L176)

取证不足时返回跳过

<details>
<summary>查看原文（23行）</summary>

```text
    if (error instanceof VetFetchError) {
      // Offline/timeout: every check skips with the concrete reason.
      const skipReason = `${T[lang].offline}: ${error.message}`
      const checks: VetCheck[] = ALL_CHECK_IDS.map(id => ({
        id,
        name: CHECK_NAME[lang][id],
        verdict: 'skip',
        skipReason,
        score: 60,
        findings: [],
        truncatedFindings: false,
        skill: SKILL_REF[id],
      }))
      return jsonClean({
        kind: 'vet-report',
        target: { raw: args.target, kind: 'github-repo', resolved: args.target, ref: '' },
        fetchedAt,
        checks,
        scores: scoreDimensions(checks),
        verdict: 'skip',
        gate: { policy, applied: false, blocked: false },
        sbom: { lockfile: null, directDependencies: 0, directDevDependencies: 0, packages: [], truncated: false, totalPackages: 0, unpinned: [], source: 'builtin', vulnerabilities: [] },
        budget: { filesScanned: 0, filesSkipped: 0, bytesScanned: 0, truncated: false, truncatedReason: skipReason },
```

</details>

#### 缺口

- 无安装阻断和误报漏报验收
  **影响**：不能把报告直接当强制门禁
  **进一步探讨**：以可公开的安全样本核结果与现有审批

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么情况下值得并入现有人工审查？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

常审第三方扩展的操作者可将工具报告作为人工签审前的补充。相较手工逐条检查，插件返回来源、依赖及后续技能的统一记录。若发现实际依赖不符、证据大量跳过或行为报告误导安装授权，停用并沿原人工审核。检查本地目标可能调外部依赖工具，需确认服务、网络与预算。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:34-49](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/package.json#L34-L49)

根 bundle 依赖并装配独立 Provider

<details>
<summary>查看原文（16行）</summary>

```text
  "dependencies": {
    "@perrylink/dsh-skill-pack-security-provider": "2.2.16"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-skill-filesystem": ">=0.1.2-rc.1 <0.2.0 || >=0.1.5-alpha.1 <0.2.0 || >=0.1.6-0 <0.2.0 || >=0.1.7-0 <0.2.0 || >=0.2.0-0 <0.3.0 || >=0.2.1-0 <0.3.0 || >=0.2.2-0 <0.3.0"
  },
  "devDependencies": {
    "@deepseek-ai/dsh-skill-filesystem": "0.2.2-rc.4",
    "@types/node": "^24.0.0",
    "typescript": "^5.9.3"
  },
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./provider/cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[provider/package.json:2-10](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/package.json#L2-L10)

同树 Provider 的版本和入口

```text
  "name": "@perrylink/dsh-skill-pack-security-provider",
  "version": "2.2.25",
  "description": "Provider plugin for dsh-skill-pack-security: registers the pack's skills/ (zh) or skills-en/ (en) edition on ctx.skills AND the plugin_vet supply-chain gate tool on ctx.tools (license/SBOM/commit-lock/malware scans + five-dimension risk card). Ships both skill editions embedded in pack/.",
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.1.2-rc.1 <0.2.0 || >=0.1.5-alpha.1 <0.2.0 || >=0.1.6-0 <0.2.0 || >=0.1.7-0 <0.2.0 || >=0.2.0-0 <0.3.0-0 || >=0.2.1-0 <0.3.0-0"
```

**依据 3 · 源码核查**：[provider/src/vet/tool.ts:171-192](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/tool.ts#L171-L192)

工具返回结构化结果和展示卡片

<details>
<summary>查看原文（22行）</summary>

```text
    output: {
      schema: REPORT_SCHEMA,
      render: (_args, value: unknown) => [textBlock(renderReport(value as VetReport, lang))],
    },
    timeoutMs: Math.max(config.timeoutMs * 4 + 5000, 30000),
    async execute(args, exec) {
      return await runVet(
        { target: args.target, ref: args.ref, checks: args.checks, policy: args.policy },
        config,
        lang,
        exec.signal,
      )
    },
    presentCall(args) {
      return { card: 'generic', kind: 'search', title: `plugin_vet ${args.target}`, rawInput: { target: args.target } }
    },
    presentResult(args, result) {
      const content = result.content as ContentBlock[]
      const firstText = content.find(block => block.type === 'text') as { text?: string } | undefined
      const verdict = /Verdict:\s*(\w+)/.exec(firstText?.text ?? '')?.[1]?.toUpperCase() ?? 'done'
      return { card: 'generic', title: `plugin_vet ${args.target}: ${verdict}`, content }
    },
```

</details>

**依据 4 · 源码核查**：[provider/src/vet/engine.ts:188-199](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/engine.ts#L188-L199)

本地目标可调用外部扫描器，远程内置分析

<details>
<summary>查看原文（12行）</summary>

```text
  const lock = parseLockfile(resolved.files)
  const localHead = resolved.kind === 'local-path' ? await readLocalHead(resolved.resolved) : ''

  // External scanners (osv-scanner/npm audit) need a real on-disk project, so
  // they are orchestrated only for local targets; remote targets degrade to
  // the built-in tree scan with an explicit `builtin` source annotation.
  let scanner: ScannerResult | undefined
  if (config.externalScanners && resolved.kind === 'local-path') {
    scanner = await probeDependencyScanner(resolved.resolved, config.timeoutMs, signal)
  }

  const results = runChecks(
```

</details>

**依据 5 · 源码核查**：[provider/src/vet/engine.ts:154-176](https://github.com/PerryLink/dsh-skill-pack-security/blob/6c5266460a667032a86defb5e1e0ac0486891205/provider/src/vet/engine.ts#L154-L176)

取证不足时返回跳过

<details>
<summary>查看原文（23行）</summary>

```text
    if (error instanceof VetFetchError) {
      // Offline/timeout: every check skips with the concrete reason.
      const skipReason = `${T[lang].offline}: ${error.message}`
      const checks: VetCheck[] = ALL_CHECK_IDS.map(id => ({
        id,
        name: CHECK_NAME[lang][id],
        verdict: 'skip',
        skipReason,
        score: 60,
        findings: [],
        truncatedFindings: false,
        skill: SKILL_REF[id],
      }))
      return jsonClean({
        kind: 'vet-report',
        target: { raw: args.target, kind: 'github-repo', resolved: args.target, ref: '' },
        fetchedAt,
        checks,
        scores: scoreDimensions(checks),
        verdict: 'skip',
        gate: { policy, applied: false, blocked: false },
        sbom: { lockfile: null, directDependencies: 0, directDevDependencies: 0, packages: [], truncated: false, totalPackages: 0, unpinned: [], source: 'builtin', vulnerabilities: [] },
        budget: { filesScanned: 0, filesSkipped: 0, bytesScanned: 0, truncated: false, truncatedReason: skipReason },
```

</details>

#### 缺口

- 无实际遗漏率、安装门禁或费用数据
  **影响**：不足以替代团队控制
  **进一步探讨**：固定公开样本比较覆盖与人工核对时间

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
