# DSH Memory

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[91451c7](https://github.com/RestRegular/dsh-memory/tree/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/RestRegular/dsh-memory) [![npm 30d 13,093](https://img.shields.io/static/v1?label=npm+30d&message=13%2C093&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@restregular/dsh-memory) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@restregular/dsh-memory)
<!-- END META -->

> **功能**：为 DSH 提供持久记忆、范围查询、上下文注入和 Web 面板。

> **亮点**：把持久内容、授权范围和系统提示接在一起，可在多个会话重复访问。[Q01](#research-q01)

> **主要限制**：目录可见不等于正文可见，实际注入、授权和底层共享都需要验证。[Q02](#research-q02)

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
  - [Q01 · 单一发布包如何连接记忆？](#detail-section-11)
  - [Q02 · 可见目录与正文读取有什么区别？](#detail-section-12)
  - [Q03 · 如何证明复用规则而不会串项目？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常重开任务的人可让 DSH 在相同项目重新使用约定和记忆。[Q01](#research-q01)

保存本地项目文档并在新会话手工读取。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 持久 provider | 保存查找项目事实 | 配置 scope |
| 提示注入 | 重用规则与过程 | 支持的宿主服务 |
| 管理面板 | 查看当前状态 | 目录和正文不同 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 与配置 | 是 | 提供宿主服务 | 不挂载 |
| tools 和 memory | 工具需要 | 模型读写 | 仅剩其他半边 |

| 阶段 | 动作 | 判据 |
| --- | --- | --- |
| 准备 | 两个合成项目 | 范围清晰 |
| 回读 | 对照提示、工具和索引 | 内容不外溢 |
| 退出 | 切回项目文档 | 本地记录可核查 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 开始 | 本地盘 | 核对范围 | 耗时未知 |
| 持续 | 存储与模型输入 | 检查来源 | 费用未知 |
| 退出 | 原项目文档 | 核对旧状态 | 未实测 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 复用 | 真实提示装配 | 实际节省 |
| 范围 | 条件与 grant | 各入口一致性 |
| 恢复 | JSONL 原子写 | 故障恢复 |

> **思考**：目录可见不等于正文可见，实际注入、授权和底层共享都需要验证。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把持久内容、授权范围和系统提示接在一起，可在多个会话重复访问。[Q01](#research-q01)

分别校验存储、工具与系统提示边界。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

目录可见不等于正文可见，实际注入、授权和底层共享都需要验证。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

以自己可控制的合成项目验证真实提示与隔离，保留原项目文档。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认定版的根装配、注入和授权条件，未运行。

- 已检查：作者 README、包清单、源码路径 packages/dsh-memory/cordis.patch.yml、packages/dsh-memory/lib/index.js、packages/dsh-memory/lib/inject/apply.js、packages/dsh-memory/lib/provider/authorize.js、packages/dsh-memory/lib/provider/index.js、packages/dsh-memory/lib/provider/store.js 及固定范围 inventory；组件：packages/dsh-memory。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 packages/dsh-memory 发布子包中的实际可加载模块。
- 下一步：固定源码核查，未运行宿主和向量终端。

**分析版本**

- **仓库**：[RestRegular/dsh-memory](https://github.com/RestRegular/dsh-memory)
- **版本号**：0.57.0（[固定提交 91451c7](https://github.com/RestRegular/dsh-memory/tree/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

若相同项目能减少重复输入且不回传另一项目内容，可节省交接时间；出错时保留手工文档。[Q03](#research-q03)

固定源码核查，未运行宿主和向量终端。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 2400 | — | — | 73223 |
| .js | source | 50 | 117278 | 60981 | 30748 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/RestRegular/dsh-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/RestRegular/dsh-memory/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/RestRegular/dsh-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：项目规则与记忆正文如何进入模型上下文，哪些宿主作用域可以限制它们？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 单一发布包如何连接记忆？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

频繁重开同项目的人可把需要重复引用的规则与事实保留在 DSH。固定 bundle 装配 provider、注入、面板。模型工具通过同时需要 tools 和 memory 的依赖回调装配；缺可选技能或 Web 只影响对应入口。系统提示区分 policy、rules、procedures，其中 rules 按当前 agent 的范围渲染并在适宜时复用当前步计算。相对每轮粘贴项目说明，增加可查的持久来源与按范围注入。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-memory/lib/index.js:52-79](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/index.js#L52-L79)

实际组合和依赖降级

<details>
<summary>查看原文（28行）</summary>

```text
export function apply(ctx         , config                     = {})       {
  // 1) provider:注册 ctx.memory(JSONL 存储 + 双通道检索 + 向量后端生命周期)。
  //    它是其余半边的前置:注册不成本插件时,工具会拿到 undefined 并明确报错,
  //    面板会显示「memory provider 未加载」,注入则静默跳过。
  part(ctx, 'provider', () => providerApply(ctx, config))

  // 2) 召回注入:自身惰性取 memory(ctx.get),所以不需要等待任何服务即可挂上。
  part(ctx, 'inject', () => injectApply(ctx, config.inject ?? {}))

  // 3) 面板服务端路由:内部 ctx.inject(['webServer']),没有 webServer 就只是没有 UI。
  part(ctx, 'panel', () => panelApply(ctx, config.panel ?? {}))

  // 4) 随包技能:记忆钩子的脚本 API 文档必须和代码同版本(0.35.0)。
  //    skills 服务由宿主核心提供,可能在本插件 apply 之后才提供 —— 用 ctx.inject
  //    等它就绪再挂,不能在 apply 里 `ctx.get('skills')` 一次性取样(取到 undefined
  //    就永久丢失,表现为「插件启用着但技能目录里没有」,重启或 toggle 才恢复)。
  //    和 tools 一样放在独立 inject 回调里:技能是增强,缺它绝不能把整条 entry
  //    拖成 PENDING(那会连 provider / 工具 / 面板一起起不来)。
  ctx.inject(['skills'], (c         ) => {
    part(c, 'skills', () => mountBundledSkills(c                                                       ))
  })

  // 5) 模型工具:同时需要工具注册表与本插件提供的 memory 服务。
  //    用 ctx.inject 而不是模块级 inject —— 缺服务时只是这四个工具不出现,
  //    而不是让整条 entry 挂在 PENDING 上(那会连 provider 一起拖住)。
  ctx.inject(['tools', 'memory'], (c         ) => {
    part(c, 'tools', () => toolsApply(c, config.tools ?? {}))
  })
```

</details>

**依据 2 · 源码核查**：[packages/dsh-memory/lib/inject/apply.js:898-927](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/inject/apply.js#L898-L927)

规则与提示装配和范围

<details>
<summary>查看原文（30行）</summary>

```text
  // 系统提示:记忆使用策略(常驻) + 硬性规则(kind='rule')。
  // 两者都用函数形式,面板开关/规则改动下一步就生效;文本稳定时可随前缀缓存。
  ctx.inject(['systemPrompt'], (scoped         ) => {
    const systemPrompt = (scoped                                                             ).systemPrompt
    if (!systemPrompt?.section) return
    try {
      systemPrompt.section({
        name: 'memory:policy',
        order: 650,
        text: () => (enabled && settingsOf().policy.enabled ? policyText() : ''),
      })
      systemPrompt.section({
        name: 'memory:rules',
        order: 660,
        text: (context                     ) => {
          if (!enabled || !settingsOf().rules.enabled) return ''
          const memory = ctx.get('memory')                                
          if (!memory?.listSync) return ''
          const scopes = promptScopesFor(memory, context?.agent)
          const sessionId = sessionIdOf(context?.agent)
          const started = sessionId === undefined ? undefined : rulesStepStart.get(sessionId)
          const cached = sessionId === undefined ? undefined : rulesCache.get(sessionId)
          // pre-step 已经算过同一份渲染时直接复用：审计与系统提示必须是同一份文本。
          if (cached !== undefined && started !== undefined && cached.at >= started && sameScopes(cached.scopes, scopes)) {
            return cached.render.text
          }
          const rendered = renderRulesFor(memory, scopes, settingsOf().rules, context?.agent)
          if (!rendered.ok) return ''
          if (sessionId !== undefined) rulesCache.set(sessionId, { at: Date.now(), scopes, render: rendered.render })
          return rendered.render.text
```

</details>

**依据 3 · 源码核查**：[packages/dsh-memory/cordis.patch.yml:6-8](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/cordis.patch.yml#L6-L8)

发布子包的 Host 入口

```text
- insert:
    - id: dsh-memory
      name: '@restregular/dsh-memory'
```

#### 缺口

- 真实宿主 prompt 构建、词元和可用 RPC。
  **影响**：不能由注册流程推断每类记忆均出现。
  **进一步探讨**：用虚构项目规则核对下一次宿主请求。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 可见目录与正文读取有什么区别？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

固定 provider 从 agent 派生上下文并把请求交给统一规则。归档范围仍可 discover，正文被拒；限制等级 none 可允许正文，normal 允许会话明确 grant，absolute 没有该例外。类型、读写禁用和审批不能被面板存在代替。源码说明某次授权条件，无法直接证明所有请求类型均经过同一规则或底层目录没有额外共享，应先在隔离项目验收。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-memory/lib/provider/index.js:2593-2625](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/provider/index.js#L2593-L2625)

provider 的实际授权调用与 read/write 判断

<details>
<summary>查看原文（33行）</summary>

```text
  authorize(agent         , request               )                 {
    return authorizeAccess(
      { ...request, scope: this.canonicalScope(request.scope) },
      this.accessContext(agent),
    )
  }

  /**
   * 一次解析、多次判定的版本：检索会逐条判定命中，不能每条都重新解析可见域
   * （那会重复读会话文件、重复走 parentSession 链）。
   */
  accessEvaluator(agent         )                                             {
    const context = this.accessContext(agent)
    return (request) => authorizeAccess(
      { ...request, scope: this.canonicalScope(request.scope) },
      context,
    )
  }

  /** 一条记录(scope + kind)是否可读。 */
  isRecordVisible(agent         , scope        , kind        )          {
    return this.authorize(agent, { scope, action: 'read', kind }).allowed
  }

  /** 某个作用域是否可读(0.23.0:read 开关);等级 none 时恒为 true。 */
  isScopeReadable(agent         , scope        )          {
    return this.authorize(agent, { scope, action: 'read' }).allowed
  }

  /** 某个作用域是否可写(0.23.0:write 开关);等级 none 时恒为 true。 */
  isScopeWritable(agent         , scope        )          {
    return this.authorize(agent, { scope, action: 'write' }).allowed
  }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-memory/lib/provider/authorize.js:82-123](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/provider/authorize.js#L82-L123)

归档和限制级别，以及分别读写守卫

<details>
<summary>查看原文（42行）</summary>

```text
export function authorize(request               , context               )                 {
  if (!context.enabled[context.originOf(request.scope)]) {
    return { allowed: false, reason: 'SCOPE_DISABLED', requestable: false }
  }
  // 归档是宿主生命周期事实，不是可见域策略：没有审批放行路径，也**不允许**申请。
  // discover 仍然允许（目录/面板要能看出「这个作用域已归档」），正文一律不可读。
  if (context.archivedScopes?.has(request.scope) === true) {
    if (request.action === 'discover') return { allowed: true, source: 'directory' }
    return { allowed: false, reason: 'SCOPE_ARCHIVED', requestable: false }
  }
  if (request.action === 'discover') {
    return { allowed: true, source: 'directory' }
  }
  if (context.level === 'none') {
    return { allowed: true, source: 'unrestricted' }
  }
  const rule = context.scopes.find((item) => item.scope === request.scope)
  /** 范围外时先看会话 grant；**只在 normal 下**，absolute 没有任何例外。 */
  const granted = (permission                  )          =>
    context.level === 'normal' && context.grants?.some((grant) =>
      grant.scope === request.scope && grant.permissions.includes(permission)) === true
  if (request.action === 'read') {
    if (rule === undefined) {
      return granted('read')
        ? { allowed: true, source: 'grant' }
        : outsideDecision(context.level)
    }
    if (rule.read === false) return { allowed: false, reason: 'READ_DISABLED', requestable: false, rule }
    if (rule.kinds !== undefined && rule.kinds.length > 0
      && (request.kind === undefined || !rule.kinds.includes(request.kind))) {
      return { allowed: false, reason: 'KIND_NOT_ALLOWED', requestable: false, rule }
    }
    return { allowed: true, source: 'in-range', rule }
  }
  // write / delete：0.24 起删除仍归在 write；独立 delete 权限留给后续版本。
  if (rule === undefined) {
    return granted('write')
      ? { allowed: true, source: 'grant' }
      : outsideDecision(context.level)
  }
  if (rule.write === false) return { allowed: false, reason: 'WRITE_DISABLED', requestable: false, rule }
  return { allowed: true, source: 'in-range', rule }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-memory/lib/inject/apply.js:909-927](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/inject/apply.js#L909-L927)

rules 实际读取范围

<details>
<summary>查看原文（19行）</summary>

```text
      systemPrompt.section({
        name: 'memory:rules',
        order: 660,
        text: (context                     ) => {
          if (!enabled || !settingsOf().rules.enabled) return ''
          const memory = ctx.get('memory')                                
          if (!memory?.listSync) return ''
          const scopes = promptScopesFor(memory, context?.agent)
          const sessionId = sessionIdOf(context?.agent)
          const started = sessionId === undefined ? undefined : rulesStepStart.get(sessionId)
          const cached = sessionId === undefined ? undefined : rulesCache.get(sessionId)
          // pre-step 已经算过同一份渲染时直接复用：审计与系统提示必须是同一份文本。
          if (cached !== undefined && started !== undefined && cached.at >= started && sameScopes(cached.scopes, scopes)) {
            return cached.render.text
          }
          const rendered = renderRulesFor(memory, scopes, settingsOf().rules, context?.agent)
          if (!rendered.ok) return ''
          if (sessionId !== undefined) rulesCache.set(sessionId, { at: Date.now(), scopes, render: rendered.render })
          return rendered.render.text
```

</details>

#### 缺口

- 不同配置下搜索、面板、子代理和历史是否一致。
  **影响**：归档与可见目录可能被误读。
  **进一步探讨**：只用合成的项目 A/B 和知道范围的测试会话检查读取，再选实际规则。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何证明复用规则而不会串项目？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

在两个临时项目里各放不同的合成设计原则，对照人工读取本地项目文档与自动注入，分别检查首轮、重复请求、可能的越范围提示和归档状态。原子 JSONL 写入降低部分损坏窗口，仍要验证回退、词元开销及既有磁盘资料。假设自动引用减少重复问答，若不相关项目的正文进入上下文或恢复失败则保留人工笔记。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-memory/lib/provider/store.js:233-240](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/provider/store.js#L233-L240)

持锁原子写已保存记忆

```text
/** 原子写整个 JSONL(tmp + rename)。调用方必须持有该 scope 的锁。 */
function writeJsonlAtomic(file        , records                           )       {
  mkdirSync(dirname(file), { recursive: true })
  const tmp = tmpPathFor(file)
  const lines = [...records.values()].map((r) => JSON.stringify(r))
  writeFileSync(tmp, lines.length ? `${lines.join('\n')}\n` : '', 'utf8')
  renameSync(tmp, file)
}
```

**依据 2 · 源码核查**：[packages/dsh-memory/lib/provider/authorize.js:86-112](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/provider/authorize.js#L86-L112)

合成项目的授权验收点

<details>
<summary>查看原文（27行）</summary>

```text
  // 归档是宿主生命周期事实，不是可见域策略：没有审批放行路径，也**不允许**申请。
  // discover 仍然允许（目录/面板要能看出「这个作用域已归档」），正文一律不可读。
  if (context.archivedScopes?.has(request.scope) === true) {
    if (request.action === 'discover') return { allowed: true, source: 'directory' }
    return { allowed: false, reason: 'SCOPE_ARCHIVED', requestable: false }
  }
  if (request.action === 'discover') {
    return { allowed: true, source: 'directory' }
  }
  if (context.level === 'none') {
    return { allowed: true, source: 'unrestricted' }
  }
  const rule = context.scopes.find((item) => item.scope === request.scope)
  /** 范围外时先看会话 grant；**只在 normal 下**，absolute 没有任何例外。 */
  const granted = (permission                  )          =>
    context.level === 'normal' && context.grants?.some((grant) =>
      grant.scope === request.scope && grant.permissions.includes(permission)) === true
  if (request.action === 'read') {
    if (rule === undefined) {
      return granted('read')
        ? { allowed: true, source: 'grant' }
        : outsideDecision(context.level)
    }
    if (rule.read === false) return { allowed: false, reason: 'READ_DISABLED', requestable: false, rule }
    if (rule.kinds !== undefined && rule.kinds.length > 0
      && (request.kind === undefined || !rule.kinds.includes(request.kind))) {
      return { allowed: false, reason: 'KIND_NOT_ALLOWED', requestable: false, rule }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-memory/lib/inject/apply.js:909-927](https://github.com/RestRegular/dsh-memory/blob/91451c7ce1a2cdf920fe7cd6502a89254fd78cd9/packages/dsh-memory/lib/inject/apply.js#L909-L927)

可回读实际提示词

<details>
<summary>查看原文（19行）</summary>

```text
      systemPrompt.section({
        name: 'memory:rules',
        order: 660,
        text: (context                     ) => {
          if (!enabled || !settingsOf().rules.enabled) return ''
          const memory = ctx.get('memory')                                
          if (!memory?.listSync) return ''
          const scopes = promptScopesFor(memory, context?.agent)
          const sessionId = sessionIdOf(context?.agent)
          const started = sessionId === undefined ? undefined : rulesStepStart.get(sessionId)
          const cached = sessionId === undefined ? undefined : rulesCache.get(sessionId)
          // pre-step 已经算过同一份渲染时直接复用：审计与系统提示必须是同一份文本。
          if (cached !== undefined && started !== undefined && cached.at >= started && sameScopes(cached.scopes, scopes)) {
            return cached.render.text
          }
          const rendered = renderRulesFor(memory, scopes, settingsOf().rules, context?.agent)
          if (!rendered.ok) return ''
          if (sessionId !== undefined) rulesCache.set(sessionId, { at: Date.now(), scopes, render: rendered.render })
          return rendered.render.text
```

</details>

#### 缺口

- 同版本词元、准确率、恢复和共享确认均未实跑。
  **影响**：仅建议限定项目试用。
  **进一步探讨**：比较两项目的引用来源与退出效果。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
