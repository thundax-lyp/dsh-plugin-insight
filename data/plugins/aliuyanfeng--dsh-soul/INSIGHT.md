# DSH Soul 人设和引用

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[62fd593](https://github.com/Aliuyanfeng/dsh-soul/tree/62fd5937f0535e83692c5534900cbfc8508b6a6d)

<!-- BEGIN META -->
[![GitHub ★ 11](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=11&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aliuyanfeng/dsh-soul) [![npm 30d 7,440](https://img.shields.io/static/v1?label=npm+30d&message=7%2C440&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul)
<!-- END META -->

> **功能**：Soul 将人设按工作区或目录为同一会话求值，并在最上层逐字段叠加会话覆盖。

> **亮点**：在 DSH 管理人设、会话引用与变更记录。 [Q01](#research-q01)

> **主要限制**：用户看到的待确认来源和实际变更可能需要额外核对。[Q02](#research-q02)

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
  - [Q01 · 工作区、人设和引用在何处真正生效？](#detail-section-11)
  - [Q02 · 实时更新、工具审批和全局历史回滚各保证什么？](#detail-section-12)
  - [Q03 · 何时适合保留多会话人设？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：不同 DSH 项目经常使用不同提示配置的用户

在项目维护提示词和手工版本备份。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 人设 | 选择配置与审核历史 | 需核宿主模型的实际输入 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 设置和提示服务 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 设置和提示服务 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 管理人设、会话引用与变更记录。 | 实际收益未测 |

> **思考**：用户看到的待确认来源和实际变更可能需要额外核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 管理人设、会话引用与变更记录。 [Q01](#research-q01)

配置提交后重新注册动态段并主动通知现有会话，这两处不会同时完成。历史回滚逐段核当前哈希和历史链，发现漂移则拒绝。保存成功、主动注入和模型实际采用应分别核对，不能从一次配置提交推定所有会话一致。

<a id="detail-section-5"></a>

### 1.4 主要限制

用户看到的待确认来源和实际变更可能需要额外核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

同时维护多套 DSH 人设的用户可以先用两个无敏感会话试点。相比手工提示文件，工作区和会话有统一求值，历史消息也能重找当时绑定的引用。若冷暖提示、引用归属或全局回滚验收失败，就恢复配置副本并回手工提示。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.mjs、lib/history.mjs、client/index.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：在临时 Profile 用两个无敏感会话对照工作区覆盖和会话覆盖中的不同字段，再核首次与下一轮实际提示，分别检查历史引用显示和全局历史回执。试点优先走宿主正常审批，保留配置副本。若冷暖一致性、引用归属或回滚无法验收，就回手工提示文件。

**分析版本**

- **仓库**：[Aliuyanfeng/dsh-soul](https://github.com/Aliuyanfeng/dsh-soul)
- **版本号**：0.16.2（[固定提交 62fd593](https://github.com/Aliuyanfeng/dsh-soul/tree/62fd5937f0535e83692c5534900cbfc8508b6a6d)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照手工提示和插件，记录误选率和回滚人时。[Q03](#research-q03)

在临时 Profile 用两个无敏感会话对照工作区覆盖和会话覆盖中的不同字段，再核首次与下一轮实际提示，分别检查历史引用显示和全局历史回执。试点优先走宿主正常审批，保留配置副本。若冷暖一致性、引用归属或回滚无法验收，就回手工提示文件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 50 | 45556 | 32054 | 10771 | — |
| .md | source | 9 | 4436 | — | — | 108409 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Aliuyanfeng/dsh-soul/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Aliuyanfeng/dsh-soul/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Aliuyanfeng/dsh-soul/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 管理人设、会话引用与变更记录。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 工作区、人设和引用在何处真正生效？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Soul 将人设按工作区或目录为同一会话求值，并在最上层逐字段叠加会话覆盖。实时注入与动态装配共用解析器，只有动态装配能消费同一父会话登记的子代理待用人设。当前模型引用按会话与预算注入；真实用户消息另外写入引用绑定，客户端按消息 ID 取回并显示，侧存储失败不会阻塞会话。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:1160-1170](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L1160-L1170)

主动注入根据会话查询工作区和会话覆盖并调用共同解析器。

<details>
<summary>查看原文（11行）</summary>

```text
    // 索引缺席（诊断装配 / 会话未归属任何工作区）时为 null ⇒ 自然退回目录层，与装配同形。
    const workspaceId = sessionId === null ? null : (sessionWorkspaceIndex.get(sessionId) || null)
    // 与装配侧走**同一个** resolvePromptForAgent（含子代理分岔）。
    const resolved = resolvePromptForAgent(
      config,
      agent,
      workspaceId,
      sessionOverridesOrNull(sessionId)
    )
    const prompt = resolved.prompt

```

</details>

**依据 2 · 源码核查**：[index.mjs:1478-1507](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L1478-L1507)

工作区命中优先，目录后备，会话只覆盖相应字段。

<details>
<summary>查看原文（30行）</summary>

```text
function configForScope(base, cwd, workspaceId, sessionOverride) {
  // ① 工作区层：workspaceId 优先，cwd 回退。
  const scopes = workspaceScopesOf(base)
  const workspaceOverride = workspaceId ? resolveWorkspaceOverride(workspaceId, scopes) : null
  let merged = base
  let source = 'global'
  let binding = null

  if (workspaceOverride) {
    merged = mergeWorkspaceOverride(base, workspaceOverride)
    source = 'workspace'
  } else {
    // ② 目录回退（0.8.1 语义）：索引没命中时，目录仍是可信信息。
    const resolved = resolveBindingForCwd(cwd, base.personas)
    if (resolved) {
      const persona = resolvePersona(resolved.persona, base.personas)
      if (persona) {
        const { patch } = sanitizeConfig(pickPersonaValues(persona))
        merged = { ...base, ...patch }
        source = 'directory'
        binding = resolved
      }
    }
  }

  // ③ 会话层：最贴近用户当下意图，优先级最高。
  //    它盖的是**字段**，不是整份配置 —— 只改 style 的会话覆盖，其余字段仍来自上层。
  if (sessionOverride) {
    merged = mergeSessionOverride(merged, sessionOverride)
    source = 'session'
```

</details>

**依据 3 · 源码核查**：[index.mjs:1600-1626](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L1600-L1626)

子代理规则与装配消费分支。

<details>
<summary>查看原文（27行）</summary>

```text
function resolvePromptForAgent(base, agent, workspaceId, sessionOverride, consumePending) {
  if (isSubagentAgent(agent) && !subagentInheritsPersona(base)) {
    const sid = sessionIdOfAgent(agent)
    let effectiveOverride = sessionOverride
    let queued = null
    // 只有装配侧（section）消费队列；注入侧不碰 —— 注入是「配置变了」的通知，
    // 不该顺手把一个新子代理的人设领走（那会让「谁拿到队首」取决于调用顺序）。
    if (consumePending === true && !effectiveOverride && sid) {
      // 父会话是归属判据：子代理只能领自己父会话登记的卡。
      queued = takePendingSubagentPersona(sid, agent?.session?.header?.parentSession ?? null)
      if (queued) effectiveOverride = queued.override
    }
    const resolved = resolveSubagentConfig(base, effectiveOverride)
    return {
      prompt: compileSubagentPrompt(resolved.config, resolved.personaName),
      scope: resolved.source,
      config: resolved.config,
      // 排队来的名字优先：它是「这次派活指定的角色」，覆盖全局卡的注解
      personaName: queued ? queued.personaName : resolved.personaName,
      personaMissing: resolved.personaMissing,
      queued: queued !== null,
      subagent: true
    }
  }
  const resolved = configForScope(base, cwdOfAgent(agent), workspaceId, sessionOverride)
  return {
    prompt: compilePrompt(resolved.config),
```

</details>

**依据 4 · 源码核查**：[index.mjs:5219-5241](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L5219-L5241)

逐会话读取当前模型引用及预算。

<details>
<summary>查看原文（23行）</summary>

```text
    spCtx.systemPrompt.context({
      name: 'soul:quotes',
      order: 100,
      required: true,
      interpolate: false,
      text: (context) => {
        const sessionId = context && context.agent && context.agent.session
          ? context.agent.session.id
          : undefined
        const quotes = quotesOf(sessionId)
        if (quotes.length === 0) return ''
        let budget = QUOTE_PROMPT_BUDGET
        const parts = []
        for (let i = 0; i < quotes.length; i++) {
          const block = `引用${i + 1}：\n${quotes[i].text}`
          if (block.length > budget) break
          budget -= block.length
          parts.push(block)
        }
        if (parts.length === 0) return ''
        return '## 用户当前引用的原文\n\n用户选中了下列内容并希望你就此回应（这是**引用**，不是用户本次输入）：\n\n' + parts.join('\n\n')
      }
    })
```

</details>

**依据 5 · 源码核查**：[index.mjs:1931-1966](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L1931-L1966)

真实用户消息过滤，消费引用快照或等待补绑，尝试写入。

<details>
<summary>查看原文（36行）</summary>

```text
function registerQuoteBinding(ctx) {
  ctx.on('session/event', (session, event) => {
    // 只认「用户真正发出的消息」。
    //
    // ★ 宿主每轮还会 append 一条 runtime-context 消息（就是我们的引用上下文本体，
    //   source.kind = "runtime-context"），它同样是 user/message + surfaceOp=append
    //   且带 data.id。若不过滤，它会**先于**用户消息触发本回调、把 quoteSnapshot
    //   消费掉，绑到一个不渲染成 input-message 节点的 id 上 —— 客户端按
    //   `input-message<uuid>` 找不到目标，胶囊就不画了（用户实测反馈）。
    //
    // 宿主自己也是靠 source.kind 区分的：createUserMessage({ source: {kind:"user"} })，
    // messageDefinition.start 里对 source.kind !== "user" 走的是另一条渲染路径。
    if (event === null || event === undefined) return
    if (event.type !== 'user/message') return
    if (event.surfaceOp !== 'append') return
    const source = event.data && event.data.source
    if (source === undefined || source === null || source.kind !== 'user') return

    const rawSessionId = session && (session.id !== undefined ? session.id : (session.header && session.header.id))
    const key = quoteKeyOf(rawSessionId)
    const messageId = event && event.data ? event.data.id : undefined
    if (messageId === undefined || messageId === null || String(messageId) === '') return

    const snapshot = quoteSnapshot.get(key)
    if (snapshot === undefined) {
      // 消息先到、引用快照还没到：记下这条消息，等 setQuotes 到达时补绑。
      // 只保留最近一条，避免旧消息长期占位。
      awaitingSnapshot.set(key, { messageId: String(messageId), at: Date.now() })
      return
    }

    // 消费快照：只绑这一次，之后清掉，避免下一轮消息重复绑定同一批引用。
    quoteSnapshot.delete(key)
    awaitingSnapshot.delete(key)
    // 异步落盘，不阻塞事件总线；失败只记不抛（sidecar 是增强，不能拖垮会话）。
    void persistBinding(key, String(messageId), snapshot)
```

</details>

**依据 6 · 源码核查**：[client/index.mjs:8604-8653](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/client/index.mjs#L8604-L8653)

按会话取绑定，并用消息 ID 生成历史展示。

<details>
<summary>查看原文（50行）</summary>

```text
          try {
            const url = new URL('/api/soul/quotes/bound', hostBase())
            url.searchParams.set('sessionId', sessionId)
            const res = await fetch(url.toString())
            if (!res.ok) return
            const data = await res.json()
            if (data && data.ok === true && data.bindings && typeof data.bindings === 'object') {
              bindings = data.bindings
            }
          } catch (err) {
            // 拉取失败保留上一次的绑定表，不清空 —— 宁可少刷新，不要瞬间全消失。
          }
        }

        function paint() {
          // 哪些消息理应有胶囊：只认绑定表里存在、且 DOM 里确实有对应消息的 id。
          const wanted = new Set()
          for (const row of document.querySelectorAll(USER_ROW)) {
            if (typeof row.closest !== 'function') continue
            const holder = row.closest('[data-chat-node-key]')
            if (holder === null) continue
            const id = messageIdOf(holder.getAttribute('data-chat-node-key'))
            if (id !== null && Object.prototype.hasOwnProperty.call(bindings, id)) wanted.add(id)
          }

          // 清理：删掉不属于任何「当前应有」条目的旧胶囊。
          for (const stale of document.querySelectorAll('[' + ATTR + ']')) {
            const forId = stale.getAttribute(FOR_ATTR)
            if (forId === null || !wanted.has(forId)) {
              if (stale.parentElement !== null) stale.parentElement.removeChild(stale)
            }
          }

          for (const row of document.querySelectorAll(USER_ROW)) {
            if (typeof row.closest !== 'function') continue
            const holder = row.closest('[data-chat-node-key]')
            if (holder === null) continue
            const id = messageIdOf(holder.getAttribute('data-chat-node-key'))
            if (id === null) continue
            const entry = bindings[id]
            if (entry === undefined || !Array.isArray(entry.quotes) || entry.quotes.length === 0) continue

            // 这条消息已经画过就跳过（避免重复插入）
            let drawn = false
            for (const b of document.querySelectorAll('[' + FOR_ATTR + ']')) {
              if (b.getAttribute(FOR_ATTR) === id) { drawn = true; break }
            }
            if (drawn) continue

            const badge = document.createElement('div')
```

</details>

#### 缺口

- 运行时消息显示与模型输入未捕获
  **影响**：两者可能在异步或截断场景出现差异
  **进一步探讨**：在两个无敏感会话分别核对当轮模型引用和重新打开后的对应消息

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 实时更新、工具审批和全局历史回滚各保证什么？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

动态与主动共用解析规则，但冷会话缓存本轮仍可回上层，动态重新注册与主动注入独立完成。工具有审批时可拒绝；审批不可用或策略关闭时才进入文本待确认，仍是进程级单槽，确认时清槽后合并全局配置，记录没有会话和版本指纹。全局回滚在写队列内规划，目标缺失或当前指纹漂移会拒绝，空补丁返回 unchanged，动作是否传播取决于实际提示字段变化。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:1245-1256](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L1245-L1256)

动态重注册单独发起，主动注入另行执行。

<details>
<summary>查看原文（12行）</summary>

```text
function refreshPromptAndInject(ctx, config) {
  if (globalUpdatePrompt) {
    globalUpdatePrompt().catch(err => {
      try {
        ctx.logger?.warn?.(`[dsh-soul] 重新注册 system prompt section 失败：${String((err && err.message) || err)}`)
      } catch {
        // 同上
      }
    })
  }
  injectPromptToAllAgents(ctx, config)
}
```

</details>

**依据 2 · 源码核查**：[index.mjs:5280-5294](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L5280-L5294)

冷缓存允许当前轮回退，共用解析。

<details>
<summary>查看原文（15行）</summary>

```text
          const agent = assembly && assembly.agent
          // 快照必须**整体**使用：连同索引一起，本轮只取一次。
          // sessionId 走索引拿 workspaceId；拿不到就让 configForScope 回退到 cwd。
          const sessionId = sessionIdOfAgent(agent)
          const workspaceId = sessionId === null ? null : (sessionWorkspaceIndex.get(sessionId) || null)
          // 会话层覆盖走**内存缓存**（同步），未命中时它会在后台排一次读盘，
          // 本轮按上层配置走 —— 下一轮生效。装配里绝不能 await。
          const sessionOverride = sessionOverridesOrNull(sessionId)
          // 与注入侧共用同一个 resolver：
          //   子代理 + 关闭继承 ⇒ 中性基线链（不碰工作区/目录/全局人格）；
          //   其余情况        ⇒ 原来的 configForScope 三层全链，行为不变。
          // 第 5 参 = 装配侧可以消费「下一个子代理」的排队人设（spawn 前登记）。
          const resolved = resolvePromptForAgent(snap.value, agent, workspaceId, sessionOverride, true)
          const prompt = resolved.prompt
          // 记下「这一轮它实际拿到了什么」：注入侧据此判断「曾经有人设、现在为空」，
```

</details>

**依据 3 · 源码核查**：[index.mjs:5158-5172](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L5158-L5172)

文本确认和拒绝读取同一待确认槽。

<details>
<summary>查看原文（15行）</summary>

```text
          if (first === 'confirm') {
            if (!pendingPersonaProposal) return { kind: 'error', text: t.noPending }
            const proposal = pendingPersonaProposal
            pendingPersonaProposal = null
            const { config: updated, changed, promptChanged } = await commitConfig(c => ({ ...c, ...proposal.patch }), { source: 'command', action: 'confirm' })
            if (promptChanged.length > 0) refreshPromptAndInject(ctx, updated)
            const detail = Object.keys(proposal.patch).map((key) => `${key}=${JSON.stringify(proposal.patch[key])}`).join(', ')
            return { kind: 'success', text: t.confirmDone(detail) }
          }

          if (first === 'reject') {
            if (!pendingPersonaProposal) return { kind: 'error', text: t.noPending }
            pendingPersonaProposal = null
            return { kind: 'success', text: t.rejectDone }
          }
```

</details>

**依据 4 · 源码核查**：[index.mjs:5599-5636](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L5599-L5636)

审批拒绝停止，审批不可用或关闭时保存文本待确认。

<details>
<summary>查看原文（38行）</summary>

```text
              const pendingKeys = Object.keys(patch).filter((key) => snapshot[key] !== patch[key])
              if (pendingKeys.length === 0) {
                return { ok: true, message: T0.toolNoChanges }
              }
              const proposalChanges = Object.fromEntries(pendingKeys.map((key) => [key, patch[key]]))
              const verdict = await requestToolApproval(toolsCtx, exec, proposalChanges)
              if (verdict === 'rejected') {
                return { ok: false, message: T0.toolRejected }
              }
              if (verdict === 'unavailable' || verdict === 'policy-disabled') {
                pendingPersonaProposal = { patch: proposalChanges, proposedAt: new Date().toISOString() }
                const detail = pendingKeys.map((key) => `${key}=${JSON.stringify(patch[key])}`).join(', ')
                // 通道被禁用时补一句准确说明：否则用户会以为是面板出了问题，
                // 或误以为是自己拒绝了（此前的错误措辞正是这么来的）。
                const why = verdict === 'policy-disabled' ? `${T0.toolApprovalDisabled}\n` : ''
                return {
                  ok: true,
                  pending: true,
                  changes: proposalChanges,
                  message: `${T0.toolProposal}\n${detail}\n${why}${T0.toolProposalHint}`
                }
              }
              // verdict === 'allowed' ⇒ 落到下面的写盘路径
            }

            // 写队列内合并，避免与其他写入方（Web UI、/soul 命令）竞态；
            // changed 由队列任务统一 diff 得出
            const { config: updated, changed, promptChanged } = await commitConfig((current) => {
              const next = { ...current }
              for (const key of Object.keys(patch)) {
                next[key] = patch[key]
              }
              return next
            }, { source: 'tool', action: 'setPersona' })

            if (changed.length === 0) {
              return { ok: true, message: promptTextOf(updated).toolNoChanges }
            }
```

</details>

**依据 5 · 源码核查**：[index.mjs:2856-2891](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L2856-L2891)

全局回滚写队列及缺失、冲突、无变化回执。

<details>
<summary>查看原文（36行）</summary>

```text
          let plan = null
          const { config: updated, changed, promptChanged, entry } = await commitConfig(async (current) => {
            // 记录必须在**队列内**读：放到队列外读会与并发写入形成窗口，规划建立在
            // 已被别人改过的配置上，指纹校验随后报出一个看起来像「数据损坏」的
            // diverged，把排查方向带偏。
            const read = await readHistoryFile(historyPath())
            if (read.error) throw httpError(500, read.error)
            plan = planRollback(read.entries, current, id)
            if (!plan.ok) {
              if (plan.reason === 'missing') {
                throw httpError(400, `找不到这条变更记录：${id}。它可能已被清空或压实淘汰。`)
              }
              // diverged：配置与记录不同步（有人手改过配置文件）。不给一个猜出来的结果。
              throw httpError(409, '记录与当前配置对不上，无法撤销。可能有人手工改过配置文件。')
            }
            // 补丁为空是**合法**结果（目标那次改动已被后续改动改回来了），
            // 此时不改任何字段、也不会留下记录，由 unchanged 告诉客户端「已经是最新」。
            if (Object.keys(plan.patch).length === 0) return { ...current }
            return { ...current, ...plan.patch }
          }, { source: 'rollback', action: 'rollback' })

          // 仅影响 Agent 行为的字段变化才刷新提示词注入（与其余写路径同一门控）
          if (promptChanged.length > 0) refreshPromptAndInject(ctx, updated)

          send(res, 200, {
            ok: true,
            config: updated,
            changed,
            skipped: plan ? plan.skipped : [],
            reversed: plan ? plan.reversed : [],
            unchanged: changed.length === 0,
            entry,
            deliveryWarning: deliveryProblemText(updated)
          })
        } catch (err) {
          const status = err && err.httpStatus ? err.httpStatus : 500
```

</details>

**依据 6 · 源码核查**：[lib/history.mjs:551-574](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/lib/history.mjs#L551-L574)

按目标历史与当前哈希核对。

<details>
<summary>查看原文（24行）</summary>

```text
export function planRollback(entries, current, targetId) {
  const list = Array.isArray(entries) ? entries : []
  const index = findEntryIndex(list, targetId)
  if (index < 0) return { ok: false, reason: 'missing', patch: {}, skipped: [], reversed: [] }

  let state = isPlainObject(current) ? current : {}
  const newest = list[list.length - 1]
  if (!newest || hashConfig(state) !== newest.configHash) {
    return { ok: false, reason: 'diverged', patch: {}, skipped: [], reversed: [] }
  }

  const reversed = []
  for (let i = list.length - 1; i >= index; i--) {
    const entry = list[i]
    if (hashConfig(state) !== entry.configHash) {
      return { ok: false, reason: 'diverged', patch: {}, skipped: [], reversed: [] }
    }
    state = { ...state, ...entry.before }
    reversed.push(entry.id)
  }

  const rawPatch = {}
  for (const key of AUDIT_FIELDS) {
    if (state[key] === current[key]) continue
```

</details>

#### 缺口

- 冷加载和文本回退时的可见确认未运行
  **影响**：用户看到的待确认来源和实际变更可能需要额外核对
  **进一步探讨**：分别检查双会话的首次提示、文本待确认来源和回滚回执，记录已确认版本与实际写入

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时适合保留多会话人设？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

在临时 Profile 用两个无敏感会话对照工作区覆盖和会话覆盖中的不同字段，再核首次与下一轮实际提示，分别检查历史引用显示和全局历史回执。试点优先走宿主正常审批，保留配置副本。若冷暖一致性、引用归属或回滚无法验收，就回手工提示文件。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:5280-5294](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L5280-L5294)

首次装配与暖缓存可不同，共用解析提供具体对照点。

<details>
<summary>查看原文（15行）</summary>

```text
          const agent = assembly && assembly.agent
          // 快照必须**整体**使用：连同索引一起，本轮只取一次。
          // sessionId 走索引拿 workspaceId；拿不到就让 configForScope 回退到 cwd。
          const sessionId = sessionIdOfAgent(agent)
          const workspaceId = sessionId === null ? null : (sessionWorkspaceIndex.get(sessionId) || null)
          // 会话层覆盖走**内存缓存**（同步），未命中时它会在后台排一次读盘，
          // 本轮按上层配置走 —— 下一轮生效。装配里绝不能 await。
          const sessionOverride = sessionOverridesOrNull(sessionId)
          // 与注入侧共用同一个 resolver：
          //   子代理 + 关闭继承 ⇒ 中性基线链（不碰工作区/目录/全局人格）；
          //   其余情况        ⇒ 原来的 configForScope 三层全链，行为不变。
          // 第 5 参 = 装配侧可以消费「下一个子代理」的排队人设（spawn 前登记）。
          const resolved = resolvePromptForAgent(snap.value, agent, workspaceId, sessionOverride, true)
          const prompt = resolved.prompt
          // 记下「这一轮它实际拿到了什么」：注入侧据此判断「曾经有人设、现在为空」，
```

</details>

**依据 2 · 源码核查**：[index.mjs:2873-2889](https://github.com/Aliuyanfeng/dsh-soul/blob/62fd5937f0535e83692c5534900cbfc8508b6a6d/index.mjs#L2873-L2889)

回滚无变化、回执与配置传播边界。

<details>
<summary>查看原文（17行）</summary>

```text
            if (Object.keys(plan.patch).length === 0) return { ...current }
            return { ...current, ...plan.patch }
          }, { source: 'rollback', action: 'rollback' })

          // 仅影响 Agent 行为的字段变化才刷新提示词注入（与其余写路径同一门控）
          if (promptChanged.length > 0) refreshPromptAndInject(ctx, updated)

          send(res, 200, {
            ok: true,
            config: updated,
            changed,
            skipped: plan ? plan.skipped : [],
            reversed: plan ? plan.reversed : [],
            unchanged: changed.length === 0,
            entry,
            deliveryWarning: deliveryProblemText(updated)
          })
```

</details>

#### 缺口

- 现场首次提示、引用重开和恢复人时未测
  **影响**：个性化误选增加复盘及恢复成本
  **进一步探讨**：比较两会话冷暖提示、重开历史归属，以及外部配置变化后是否安全保留副本

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
