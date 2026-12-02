# DSH Prompt Enhance 草稿辅助

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a43a916](https://github.com/rongxingda/dsh-prompt-enhance/tree/a43a916d83499f5b31440424fbe3b5f09f5475a1)

<!-- BEGIN META -->
[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/rongxingda/dsh-prompt-enhance) [![npm 30d 7,973](https://img.shields.io/static/v1?label=npm+30d&message=7%2C973&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prompt-enhance) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prompt-enhance)
<!-- END META -->

> **功能**：在原输入框预览、写回或撤销模型重写。

> **亮点**：支持命令标记的语义写回与撤销。[Q01](#research-q01)

> **主要限制**：会话上下文可附给选定模型，模型实际输出需复核。[Q02](#research-q02)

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
  - [Q01 · 增强与撤销怎样保护当前草稿和命令标记？](#detail-section-11)
  - [Q02 · 增强请求会带哪些内容？](#detail-section-12)
  - [Q03 · 浏览器和命令入口错误是否一致？](#detail-section-13)
  - [Q04 · 何时试用和退回原稿？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常在 DSH 整理带约束的草稿或命令正文的用户

手工整理草稿或复制到另一会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 草稿 | 在当前输入器使用预览 | 用户确认应用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 和已允许模型 | 必需 | 预览与写回 | 手工编辑 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试用 | 普通及命令草稿 | 核命令和原约束 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 模型请求 | 审阅与撤回 | 实账未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 编辑 | 可预览与撤销 | 长期使用未测 |

> **思考**：会话上下文可附给选定模型，模型实际输出需复核。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：支持命令标记的语义写回与撤销。[Q01](#research-q01)

浏览器维护草稿和撤销，Host 接命令及模型请求。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话上下文可附给选定模型，模型实际输出需复核。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

反复整理 DSH 草稿的用户可用无敏感文本试一次。相比复制到另个会话，插件在原输入框预览并保留应用前草稿及命令标记。若约束、命令或撤销含义不符，就保留原稿手改。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/client/EnhanceButton.tsx、src/client/draft-write.ts、src/client/UndoBar.tsx、src/client/undo-stack.ts、src/orchestrate.ts、src/enhance-routes.ts、src/enhance-command.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用一条无敏感且带明确约束的草稿测试打开预览、边输入边等待、填回和撤销。另用宿主支持的普通命令标记核语义写回。比较直接手改的约束完整率与人工审阅时间。出现旧回复覆盖当前草稿、命令丢失或模型补写事实，就放弃填回并回手工。

**分析版本**

- **仓库**：[rongxingda/dsh-prompt-enhance](https://github.com/rongxingda/dsh-prompt-enhance)
- **版本号**：0.3.5（[固定提交 a43a916](https://github.com/rongxingda/dsh-prompt-enhance/tree/a43a916d83499f5b31440424fbe3b5f09f5475a1)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同输入比较人工、预览和约束核对的总时间。[Q04](#research-q04)

用一条无敏感且带明确约束的草稿测试打开预览、边输入边等待、填回和撤销。另用宿主支持的普通命令标记核语义写回。比较直接手改的约束完整率与人工审阅时间。出现旧回复覆盖当前草稿、命令丢失或模型补写事实，就放弃填回并回手工。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 16 | 1563 | — | — | 30207 |
| .js | source | 2 | 2654 | 2551 | 109 | — |
| .mjs | source | 1 | 71 | 45 | 21 | — |
| .ts | source | 26 | 4150 | 2365 | 1551 | — |
| .tsx | source | 4 | 790 | 502 | 244 | — |
| .ts | test | 22 | 3115 | 2402 | 419 | — |
| .tsx | test | 2 | 554 | 394 | 97 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/rongxingda/dsh-prompt-enhance/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/rongxingda/dsh-prompt-enhance/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)

暂未获取：近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在原输入框预览、写回或撤销模型重写。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 增强与撤销怎样保护当前草稿和命令标记？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

DSH 输入框有预览，不会自动发出模型结果。新版遇带命令标记的草稿先分开命令和正文，仅改正文；应用时按语义文档写回，恢复命令标记。撤销保存点击应用前的当前草稿与 token，继续编辑后旧撤销条目失效。撤销是短时功能，堆栈按会话及全局限量。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/EnhanceButton.tsx:143-179](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/client/EnhanceButton.tsx#L143-L179)

命令正文与预览输入。

<details>
<summary>查看原文（37行）</summary>

```text
    // What actually gets rewritten: the draft minus a leading command token.
    // The token is a command, not prose — sending it to the model would have
    // the rewrite consume it, and filling the result back would leave a
    // half-rewritten command line behind.
    let prefix = ''
    let body = draft
    if (phase === 'claimed') {
      const spelling = (claimToken ?? leadingCommandOf(draft))?.trimEnd()
      if (spelling === undefined || spelling === '' || !draft.startsWith(spelling)) {
        // The split cannot be proven, so refuse instead of rewriting blindly.
        const unsupported = t('error.commandUnsupported')
        ui.openError(uiKey, draft, { code: 'rejected', localized: unsupported })
        return
      }
      prefix = spelling
      body = draft.slice(spelling.length).replace(/^\s+/, '')
      if (body.trim() === '') {
        const commandEmpty = t('error.commandEmpty')
        ui.openError(uiKey, draft, { code: 'rejected', localized: commandEmpty })
        return
      }
    }
    const check = checkInputText(body, settings.maxInputChars)
    if (!check.ok) {
      const message = check.code === 'empty'
        ? t('error.empty')
        : t('error.tooLong', { count: check.count, max: check.max })
      ui.openError(uiKey, draft, { code: 'rejected', localized: message })
      return
    }
    if (occurrenceCount > 0) {
      const occurrences = t('error.occurrences')
      ui.openError(uiKey, draft, { code: 'rejected', localized: occurrences })
      return
    }
    const controller = new AbortController()
    ui.openLoading({ sessionId: uiKey, original: draft, ...(prefix === '' ? {} : { prefix }), abort: () => controller.abort() })
```

</details>

**依据 2 · 源码核查**：[src/client/EnhanceButton.tsx:224-245](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/client/EnhanceButton.tsx#L224-L245)

应用前保存实时草稿和 token。

<details>
<summary>查看原文（22行）</summary>

```text
  /** Apply the enhanced result: remember the CURRENT draft (pre-apply, so
   * undo restores exactly this state even if the user typed during the
   * request), then fill the enhanced text back. A leading command token is
   * kept in front of the result — only the body was rewritten, so the command
   * must keep working after the fill-back. */
  const apply = useCallback((): void => {
    if (panel === undefined || panel.phase !== 'result' || panel.result === undefined) return
    const next = panel.prefix === undefined || panel.prefix === ''
      ? panel.result.text
      : `${panel.prefix} ${panel.result.text}`
    // The chip must be rebuilt after the fill-back, so a claimed draft goes
    // through the semantic-document write; a draft with no published claim
    // keeps the plain string (there is nothing to restore).
    const token = panel.prefix !== undefined && panel.prefix !== '' && claimToken !== undefined
      ? panel.prefix
      : undefined
    // The undo entry carries the token too, so undoing a command draft
    // restores the chip instead of leaving the spelling as literal text.
    ui.pushUndo(uiKey, { original: draft, applied: next, ...(token === undefined ? {} : { prefix: token }) })
    writeDraft(inputActions, next, token)
    ui.closePanel()
  }, [claimToken, draft, inputActions, panel, uiKey])
```

</details>

**依据 3 · 源码核查**：[src/client/draft-write.ts:36-48](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/client/draft-write.ts#L36-L48)

语义写回。

<details>
<summary>查看原文（13行）</summary>

```text
 * @param text - the complete draft to write, token included.
 * @param commandToken - the leading chip token, or undefined for an ordinary draft.
 */
export function writeDraft(actions: DraftActions, text: string, commandToken?: string): void {
  if (commandToken === undefined || commandToken === '') {
    actions.setDraft(text)
    return
  }
  const writeDocument = actions.setDraft as unknown as (draft: CommandDraft) => void
  try {
    writeDocument({ text, references: [], command: { token: commandToken } })
  } catch {
    actions.setDraft(text)
```

</details>

**依据 4 · 源码核查**：[src/client/UndoBar.tsx:36-49](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/client/UndoBar.tsx#L36-L49)

草稿变化后失效。

<details>
<summary>查看原文（14行）</summary>

```text
  // The draft moved on (user edited after applying): drop the stale entry.
  useEffect(() => {
    if (entry !== undefined && entry.applied !== draft) ui.popUndo(uiKey)
  }, [draft, entry, uiKey])

  if (entry === undefined || entry.applied !== draft) return null

  const undo = (): void => {
    writeDraft(inputActions, entry.original, entry.prefix)
    ui.popUndo(uiKey)
  }
  const dismiss = (): void => {
    ui.popUndo(uiKey)
  }
```

</details>

**依据 5 · 源码核查**：[src/client/undo-stack.ts:53-67](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/client/undo-stack.ts#L53-L67)

短时内存上限。

<details>
<summary>查看原文（15行）</summary>

```text
  const stacks = new Map<string, UndoEntry[]>()
  return {
    push(sessionId, entry) {
      const stack = stacks.get(sessionId) ?? []
      stack.push(entry)
      while (stack.length > maxDepth) stack.shift()
      // Refresh this session's recency: Map iteration order is insertion
      // order, and eviction below keys on it (least-recently written first).
      stacks.delete(sessionId)
      stacks.set(sessionId, stack)
      while (totalOf(stacks) > maxTotalEntries) {
        const oldest = stacks.keys().next().value
        if (oldest === undefined) break
        stacks.delete(oldest)
      }
```

</details>

#### 缺口

- 新旧宿主的实际命令标记恢复未实测
  **影响**：旧版本可能显示或派发不同
  **进一步探讨**：用普通草稿和带命令的草稿核应用、保留编辑及撤销

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 增强请求会带哪些内容？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

模型可按显式配置、会话模型或宿主默认解路由。启用上下文时向所选模型附选中的近期原文，关闭时仅发送草稿；不能从日志是否留正文推断模型实收内容。返回结果仍应核原约束有无遗漏或引入不相关历史。

#### 证据与依据

**依据 1 · 源码核查**：[src/orchestrate.ts:183-202](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/orchestrate.ts#L183-L202)

会话上下文选择。

<details>
<summary>查看原文（20行）</summary>

```text
export function conversationContextOf(ctx: Context, sessionId: string | undefined, config: Config, draft: string): string | undefined {
  if (!config.contextAware) return undefined
  if (sessionId === undefined || sessionId === '') return undefined
  const session = serviceEntry(ctx, 'sessions', sessionId) as ReturnType<SessionsFace['get']> | undefined
  if (session === undefined) return undefined
  let messages: readonly unknown[]
  try {
    const derived = session.deriveMessages?.()
    if (derived === undefined || !Array.isArray(derived)) return undefined
    messages = derived
  } catch {
    // A session-layer hiccup must not turn one enhance request into a 502.
    return undefined
  }
  return buildConversationContext(
    messages,
    { maxMessages: config.contextMaxMessages, maxChars: config.contextMaxChars },
    draft,
  )
}
```

</details>

**依据 2 · 源码核查**：[src/orchestrate.ts:227-262](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/orchestrate.ts#L227-L262)

实际模型配置及上下文入参。

<details>
<summary>查看原文（36行）</summary>

```text
export async function runEnhance(ctx: Context, config: Config, options: RunEnhanceOptions): Promise<EnhanceResult> {
  // Structured, single-line observability: request id and sizes only — never
  // the prompt text, the model output, or the provider/model names (those can
  // carry internal gateway or project identifiers). Sizes use the same
  // code-point gauge the input check reports to the user, so the two never
  // disagree.
  const requestId = randomUUID().slice(0, 8)
  const started = Date.now()
  try {
    const route = resolveRoute(config, options.sessionRoute, defaultRouteOf(ctx))
    if (route === undefined) {
      // No detail line: the fix instructions are the localized primary copy.
      throw new EnhanceFailure({ code: 'unconfigured' })
    }
    const llm = ctx.get('llm')
    if (llm === undefined) {
      throw new EnhanceFailure({ code: 'internal' })
    }
    const context = options.context !== undefined
      ? options.context
      : conversationContextOf(ctx, options.sessionId, config, options.text)
    const result = await enhanceText(llm, {
      route,
      // The context rules ride along ONLY when there is context to reason
      // about, so a context-free call keeps byte-identical instructions.
      system: effectiveSystemPrompt(config, context === undefined ? DEFAULT_SYSTEM_PROMPT : withContextRules(DEFAULT_SYSTEM_PROMPT)),
      text: options.text,
      temperature: config.temperature,
      reasoningEffort: config.reasoningEffort,
      maxTokens: config.maxOutputTokens,
      timeoutMs: config.timeoutMs,
      signal: options.signal,
      ...(context !== undefined ? { context } : {}),
      ...(options.onDelta !== undefined ? { onDelta: options.onDelta } : {}),
      ...(options.sessionId !== undefined ? { sessionId: options.sessionId } : {}),
    })
```

</details>

#### 缺口

- 约束保真及所选服务处理未测
  **影响**：历史可能引入私有或过时内容
  **进一步探讨**：无敏感同草稿核有历史、无历史的模型输入

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 浏览器和命令入口错误是否一致？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

HTTP 可用流式进度并明确完成或错误，连接断开会触发取消路径。命令入口直接走共享模型编排，传播宿主调用信号，但不走 HTTP 入口的独立保护。此轮关键改动在客户端，固定 HTTP 和命令源码保持。取消回执和供应商计费各自核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/enhance-routes.ts:235-261](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/enhance-routes.ts#L235-L261)

完成帧与取消后处理。

<details>
<summary>查看原文（27行）</summary>

```text
          await sse.write(`event: delta\ndata: ${JSON.stringify({ type: 'delta', text: tail })}\n\n`)
        }
        await sse.write(`event: done\ndata: ${JSON.stringify({ type: 'done', value })}\n\n`)
        // Terminate the response. Without this the chunked body never receives
        // its closing `0\r\n\r\n`, so the connection stays half-open: a browser
        // client survives only because it returns on the `done` frame and
        // cancels the reader, but any whole-body reader (`response.text()`, a
        // curl, a proxy) waits forever, and the socket can never be reused.
        endResponse(res)
      } finally {
        // Always release the transport listener, success or failure.
        sse.dispose()
      }
    } else {
      const value = await runEnhance(ctx, config, runOptions)
      writeJson(res, 200, { ok: true, value })
    }
    // Count only on success: failed calls must not consume the sliding window
    // (see the gate note above). `Date.now()` at completion, not admission,
    // keeps the window honest — a slow success still counts as one call.
    stamps.push(Date.now())
    gate.failures = 0
  } catch (error) {
    // A caller that walked away is not a failing route: aborting mid-flight
    // must never move the breaker toward its cool-down.
    if (!callerAbort.signal.aborted) {
      gate.failures += 1
```

</details>

**依据 2 · 源码核查**：[src/enhance-command.ts:47-67](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/enhance-command.ts#L47-L67)

命令直接传信号与错误。

<details>
<summary>查看原文（21行）</summary>

```text
        const config = readConfig()
        if (!config.enabled) {
          return { kind: 'error', text: '提示词增强已在插件设置中关闭。' }
        }
        const check = checkInputText(raw, config.maxInputChars)
        if (!check.ok) {
          return { kind: 'error', text: formatInputCheckZh(check) }
        }
        const value = await runEnhance(ctx, config, {
          text: raw,
          sessionRoute: sessionRouteOf(ctx, invocation.agent.session.id),
          signal: invocation.signal,
          sessionId: invocation.agent.session.id,
        })
        return { kind: 'success', text: value.text }
      } catch (error) {
        return { kind: 'error', text: formatEnhanceError(toEnhanceError(error)) }
      }
    },
  }
  ctx.effect(() => commands.register(definition))
```

</details>

#### 缺口

- 不同入口的模型实际中断未知
  **影响**：重复试用仍可能占模型预算
  **进一步探讨**：用模型替身比较断连和命令取消后请求计数

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时试用和退回原稿？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

用一条无敏感且带明确约束的草稿测试打开预览、边输入边等待、填回和撤销。另用宿主支持的普通命令标记核语义写回。比较直接手改的约束完整率与人工审阅时间。出现旧回复覆盖当前草稿、命令丢失或模型补写事实，就放弃填回并回手工。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/EnhanceButton.tsx:214-245](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/client/EnhanceButton.tsx#L214-L245)

过时检测与保存应用前草稿。

<details>
<summary>查看原文（32行）</summary>

```text

  // Draft changed after the request started → flag (or clear) the result
  // panel's stale marker so the user knows the result is based on the
  // pre-enhance text.
  useEffect(() => {
    if (panel !== undefined && panel.sessionId === uiKey && panel.phase === 'result') {
      ui.setStale(uiKey, draft !== panel.original)
    }
  }, [draft, panel, uiKey])

  /** Apply the enhanced result: remember the CURRENT draft (pre-apply, so
   * undo restores exactly this state even if the user typed during the
   * request), then fill the enhanced text back. A leading command token is
   * kept in front of the result — only the body was rewritten, so the command
   * must keep working after the fill-back. */
  const apply = useCallback((): void => {
    if (panel === undefined || panel.phase !== 'result' || panel.result === undefined) return
    const next = panel.prefix === undefined || panel.prefix === ''
      ? panel.result.text
      : `${panel.prefix} ${panel.result.text}`
    // The chip must be rebuilt after the fill-back, so a claimed draft goes
    // through the semantic-document write; a draft with no published claim
    // keeps the plain string (there is nothing to restore).
    const token = panel.prefix !== undefined && panel.prefix !== '' && claimToken !== undefined
      ? panel.prefix
      : undefined
    // The undo entry carries the token too, so undoing a command draft
    // restores the chip instead of leaving the spelling as literal text.
    ui.pushUndo(uiKey, { original: draft, applied: next, ...(token === undefined ? {} : { prefix: token }) })
    writeDraft(inputActions, next, token)
    ui.closePanel()
  }, [claimToken, draft, inputActions, panel, uiKey])
```

</details>

**依据 2 · 源码核查**：[src/client/UndoBar.tsx:36-49](https://github.com/rongxingda/dsh-prompt-enhance/blob/a43a916d83499f5b31440424fbe3b5f09f5475a1/src/client/UndoBar.tsx#L36-L49)

用户撤回和失效。

<details>
<summary>查看原文（14行）</summary>

```text
  // The draft moved on (user edited after applying): drop the stale entry.
  useEffect(() => {
    if (entry !== undefined && entry.applied !== draft) ui.popUndo(uiKey)
  }, [draft, entry, uiKey])

  if (entry === undefined || entry.applied !== draft) return null

  const undo = (): void => {
    writeDraft(inputActions, entry.original, entry.prefix)
    ui.popUndo(uiKey)
  }
  const dismiss = (): void => {
    ui.popUndo(uiKey)
  }
```

</details>

#### 缺口

- 实际用户节时及费用未测
  **影响**：短草稿可能手改更便宜
  **进一步探讨**：比较手改、预览及预览加约束核对

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
