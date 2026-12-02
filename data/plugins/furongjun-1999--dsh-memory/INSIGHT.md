# DSH Memory

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8608cc3](https://github.com/FuRongJun-1999/dsh-memory/tree/8608cc39243c47ba1c3387f7d99a398ebe3661fd)

<!-- BEGIN META -->
[![GitHub ★ 765](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=765&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FuRongJun-1999/dsh-memory) [![npm 30d 32,166](https://img.shields.io/static/v1?label=npm+30d&message=32%2C166&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory)
<!-- END META -->

> **功能**：以认知图连接 DSH 会话的记忆写入、主动检索与自动召回。

> **亮点**：[Q01](#research-q01) 按会话来源关联后可把命中内容送回当前上下文

> **主要限制**：[Q02](#research-q02) 历史文字仍可能失真，自动写入前需确认实际身份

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
  - [Q01 · 长期记忆相对笔记多做什么，会话来源怎样关联？](#detail-section-11)
  - [Q02 · 宿主、控制台和回注有哪些治理边界？](#detail-section-12)
  - [Q03 · 谁适合试用、怎样判断只读和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 在多个会话复用经确认的项目事实

手工整理项目笔记，再按需粘贴

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 认知图检索与已授权操作 | 只确认授权语义和固定源码，真实模型效果待测 |
| 事件监听 | 会话写入和回注 | 只确认授权语义和固定源码，真实模型效果待测 |
| 界面 | 控制台 | 只确认授权语义和固定源码，真实模型效果待测 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与认知图后端 | 是 | 登记、查询和记录 | 手工笔记 |
| 兼容 Web Host | 控制台需要 | 查看与管理 | 只保留获权的工具界面 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用两组虚构项目事实查来源与过时事实是否被误用 | 与旧路径结果一致 |
| 退出 | 用临时目录和虚构事实核对只读、备份、退出 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 临时数据根与一组虚构事实 | 环境核对和对照 | 实际投入未测 |
| 退出 | 停止自动化，分别核对数据、状态和宿主清理 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 按会话来源关联后可把命中内容送回当前上下文 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 历史文字仍可能失真，自动写入前需确认实际身份

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 按会话来源关联后可把命中内容送回当前上下文

认知图工具登记、事件记忆和有边界的召回

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 历史文字仍可能失真，自动写入前需确认实际身份

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 用临时目录和虚构事实核对只读、备份、退出

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/hooks.ts、src/index.ts、src/lib/console_mount.ts、src/lib/datapath.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory)
- **版本号**：0.11.3（[固定提交 8608cc3](https://github.com/FuRongJun-1999/dsh-memory/tree/8608cc39243c47ba1c3387f7d99a398ebe3661fd)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 合成任务中稳定找回事实，才可能降低重贴时间

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1800 | 219287 | — | — | 4008966 |
| .mjs | source | 4 | 433 | 367 | 61 | — |
| .ts | source | 18 | 7692 | 4687 | 2710 | — |
| .ts | test | 80 | 11306 | 8507 | 1879 | — |
| .md | test | 1 | 73 | — | — | 1065 |
| .js | source | 4 | 606 | 542 | 66 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/FuRongJun-1999/dsh-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 73](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=73&color=737b86&logo=github)](https://github.com/FuRongJun-1999/dsh-memory/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 84](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=84&color=737b86&logo=github)](https://github.com/FuRongJun-1999/dsh-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照旧成功稿 a3b47e5ca30800798fa394011739c7599b1ff1ee Q01–Q04 与本版 8608cc39243c47ba1c3387f7d99a398ebe3661fd。hooks 和新 session5 更改会话标识与近程回注，Q01 查保留的笔记替代边界并核固定入口；独立控制台挂载及不可信回注在 Q02；旧写授权、迁移、采用与回退在 Q03。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 长期记忆相对笔记多做什么，会话来源怎样关联？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

模型可调用认知图工具，自动召回另有宿主上下文入口。当期为跨端共同识别会话补充确定性标识计算，并在现有回注链中将命中的内容作为不可信历史来源提供给模型。相对手工笔记，减少寻找并重贴历史；原文中错误事实仍可能被复用。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks.ts:803-820](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/hooks.ts#L803-L820)

为会话生成可共同识别的身份键

<details>
<summary>查看原文（18行）</summary>

```text
  const on = process.env.MDCG_SESSION5 === '1'
  if (!on) return ''
  const cached = HOST_TO_S5.get(hostSid)
  if (cached) return cached
  try {
    const made = makeSession5(
      'dsh',
      unitFor(hostSid),
      process.cwd(),
      Math.floor(Date.now() / 1000),
      firstMessage || hostSid,
    )
    HOST_TO_S5.set(hostSid, made)
    return made
  } catch {
    return ''
  }
}
```

</details>

**依据 2 · 源码核查**：[src/hooks.ts:1315-1330](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/hooks.ts#L1315-L1330)

回注副本先包入不可信边界

<details>
<summary>查看原文（16行）</summary>

```text
            // 覆盖渲染文本本身即纯凭据（无前缀）的形态。
            const recallBody = desensitize(truncateSafe(text, RECALL_MAX_CHARS))   // issue #762
            // issue #739：同一批记忆每轮原样重贴会诱发整段复述 => 块级去重/增量。
            const _rb = deltaBlock(prevInjected(sid, 'auto-recall'), recallBody || '', '【灵枢最近记忆】')
            if (_rb.mode !== 'stub') noteInjected(sid, 'auto-recall', recallBody || '')
            const recallOut = _rb.text
            if (recallOut) {
              assembly.contexts.push({
                name: 'lingshu:auto-recall',
                text: escapePromptBraces(renderUntrustedMemoryBlock(recallOut)),
              })
            }
          }
          if (identityOn) {
            try {
              // issue #715：用**独立取数**的 payload（不带会话过滤），不再复用已滤会话的那份。
```

</details>

**依据 3 · 源码核查**：[src/index.ts:459-473](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/index.ts#L459-L473)

实际注册记忆工具

<details>
<summary>查看原文（15行）</summary>

```text
    const tryRegister = async () => {
      if (toolsRegistered || !bridge?.isReady()) return
      try {
        const dispose = await registerLingshuTools(ctx, bridge, {
          selection: config.tools,
          // 工具名口径（2026-10-19 设计者裁定 A）：**不加任何前缀**——全端与 MCP 服务同名为
      // `cg` / `stg` / `mdcg_*`。此前按 `${config.serverName}_` 拼成 `cg`，造成「同一个
      // MCP 服务、不同端看到不同工具名」的初次识别错误。serverName 仍用于内部 provider/日志标识。
      toolPrefix: '',
      // issue #634：默认补注册 lingshu_* 兼容别名（旧会话/旧脚本硬编码旧名时不至于 unknown tool）。
      // 需要「只要裸名」的部署可设 tools.legacyAliases=false。
      legacyAliases: config.toolAliases !== false,
        })
        disposers.push(dispose)
        toolsRegistered = true
```

</details>

#### 缺口

- 跨版本身份一致性、短文本回忆正确率
  **影响**：影响能否可靠关联同一会话
  **进一步探讨**：用两组虚构项目事实查来源与过时事实是否被误用

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主、控制台和回注有哪些治理边界？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

已就绪宿主登记记忆工具。新版另按 Web 宿主环境挂控制台；服务、浏览器可用和工具可用需分别判断。自动回注的固定路径先按不可信来源渲染，处理的是内容边界，模型仍要验证历史事实；工具返回和自动注入是不同路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks.ts:1315-1330](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/hooks.ts#L1315-L1330)

回注副本先包入不可信边界

<details>
<summary>查看原文（16行）</summary>

```text
            // 覆盖渲染文本本身即纯凭据（无前缀）的形态。
            const recallBody = desensitize(truncateSafe(text, RECALL_MAX_CHARS))   // issue #762
            // issue #739：同一批记忆每轮原样重贴会诱发整段复述 => 块级去重/增量。
            const _rb = deltaBlock(prevInjected(sid, 'auto-recall'), recallBody || '', '【灵枢最近记忆】')
            if (_rb.mode !== 'stub') noteInjected(sid, 'auto-recall', recallBody || '')
            const recallOut = _rb.text
            if (recallOut) {
              assembly.contexts.push({
                name: 'lingshu:auto-recall',
                text: escapePromptBraces(renderUntrustedMemoryBlock(recallOut)),
              })
            }
          }
          if (identityOn) {
            try {
              // issue #715：用**独立取数**的 payload（不带会话过滤），不再复用已滤会话的那份。
```

</details>

**依据 2 · 源码核查**：[src/index.ts:459-473](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/index.ts#L459-L473)

实际注册记忆工具

<details>
<summary>查看原文（15行）</summary>

```text
    const tryRegister = async () => {
      if (toolsRegistered || !bridge?.isReady()) return
      try {
        const dispose = await registerLingshuTools(ctx, bridge, {
          selection: config.tools,
          // 工具名口径（2026-10-19 设计者裁定 A）：**不加任何前缀**——全端与 MCP 服务同名为
      // `cg` / `stg` / `mdcg_*`。此前按 `${config.serverName}_` 拼成 `cg`，造成「同一个
      // MCP 服务、不同端看到不同工具名」的初次识别错误。serverName 仍用于内部 provider/日志标识。
      toolPrefix: '',
      // issue #634：默认补注册 lingshu_* 兼容别名（旧会话/旧脚本硬编码旧名时不至于 unknown tool）。
      // 需要「只要裸名」的部署可设 tools.legacyAliases=false。
      legacyAliases: config.toolAliases !== false,
        })
        disposers.push(dispose)
        toolsRegistered = true
```

</details>

**依据 3 · 源码核查**：[src/lib/console_mount.ts:36-59](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/lib/console_mount.ts#L36-L59)

可用宿主 Web 环境才挂控制台

<details>
<summary>查看原文（24行）</summary>

```text
export function mountConsoleWeb(
  ctx: Context,
  config: unknown,
  disposers: Disposer[],
  mdcg: unknown,
  install: typeof installConsoleWeb = installConsoleWeb,
): void {
  ctx.inject(['webServer'], (webCtx: Context) => {
    let authCtx: Context | undefined
    webCtx.inject(['connection.authentication'], (innerCtx: Context) => {
      authCtx = innerCtx
      innerCtx.effect(() => () => { if (authCtx === innerCtx) authCtx = undefined }, 'dsh-memory: console auth context')
    })
    // installConsoleWeb 只用到 ctx.get(...) 与 ctx.logger：给它一个窄门面，把 get('connection')
    // 改道到 resolver；其余读取（get('webServer') / get('connection', false) 探针）照旧走 webCtx。
    const resolve = connectionResolver(webCtx, () => authCtx)
    const routed = {
      get: (name: string, strict?: boolean) => (
        name === 'connection' && strict !== false ? resolve() : webCtx.get(name as never, strict)
      ),
      get logger() { return webCtx.logger },
    }
    install(routed, config, disposers, mdcg)
  })
```

</details>

#### 缺口

- 多种 DSH Web 宿主下的可用性和防御有效度
  **影响**：影响是否适合自动记录
  **进一步探讨**：用无真实对话的测试资料检查控制台、检索和回注可独立工作

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁适合试用、怎样判断只读和退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议反复跨会话查找项目事实的用户先观察。相较项目笔记，插件可按来源把召回内容送回会话，但未填显式授权不说明有效身份必然只读；只有无可用写授权时才进入 guest。若写能力或回注准确性不可核，停止自动写回并回到手工笔记；迁移和卸载时单独核对数据及辅助状态目录。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:379-387](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/index.ts#L379-L387)

写授权无可用来源时按只读 guest 处理

```text
    // 写入凭据检查（fail-closed）：凭据来源已由 token_store 解析（见上）。
    // ① 显式配置 / 密钥环 / 首启自动签发 → 可写；② 都不行 → 只读 guest，必须告警。
    // 告警仍是硬要求：guest 下读 / 召回 / 时间线照常，但自动记忆、转录、
    // 角色落图**不落盘**——不吭声就是「看起来在记忆、其实没落盘」。
    const authEnv: Record<string, string | undefined> = { ...process.env, ...config.env }
    if (!cred.token && !authEnv.MDCG_LEGACY_ENV_AUTH) {
      ctx.logger.warn(
        'dsh-memory: 认知图写入凭据不可用，以只读 guest 运行——'
        + '读 / 召回 / 时间线可用，但自动记忆、转录、角色落图不会落盘。'
```

**依据 2 · 源码核查**：[src/lib/datapath.ts:260-290](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/lib/datapath.ts#L260-L290)

旧数据的迁移保留源

<details>
<summary>查看原文（31行）</summary>

```text
export function migrateLegacyData(): LegacyMigration {
  const from = legacyDataRoot()
  const to = defaultDataRoot()
  const out: LegacyMigration = { ran: false, reason: '', from, to, copied: 0, failed: [] }
  if (!samePath(dataRoot(), to)) {
    out.reason = '数据根为显式配置（env/paths.json），不迁移'
    return out
  }
  if (!existsSync(from)) {
    out.reason = '旧位置不存在（多为更新时已随包目录被替换）'
    return out
  }
  let entries: string[]
  try {
    entries = readdirSync(from)
  } catch {
    out.reason = '旧位置不可读'
    return out
  }
  const names = entries.filter((n) => n !== 'paths.json')
  if (!names.length) {
    out.reason = '旧位置无数据'
    return out
  }
  for (const name of names) {
    const src = join(from, name)
    const dst = join(to, name)
    // 新位置已有实质内容 → 跳过（宁可少搬，不可覆盖）
    if (existsSync(dst) && !isEmptyDir(dst)) continue
    try {
      mkdirSync(to, { recursive: true })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:608-618](https://github.com/FuRongJun-1999/dsh-memory/blob/8608cc39243c47ba1c3387f7d99a398ebe3661fd/src/index.ts#L608-L618)

卸载释放挂载

<details>
<summary>查看原文（11行）</summary>

```text
  }

  ctx.effect(() => {
    return () => {
      for (const dispose of disposers) dispose()
      mdcg?.dispose()
      capability?.dispose()
      ctx.logger.info('dsh-memory: 已卸载（工具已注销，md_cg 大脑 / 可选身体后端进程已退出）')
    }
  }, 'dsh-memory')
}
```

</details>

#### 缺口

- 测试环境的写拒绝、迁移与残留
  **影响**：影响备份和采用成本
  **进一步探讨**：用临时目录和虚构事实核对只读、备份、退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
