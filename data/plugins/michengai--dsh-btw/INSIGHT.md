# DSH BTW

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[580afd9](https://github.com/MichengAI/dsh-btw/tree/580afd94f4513f19424992a89cbeb2ace9737603)

<!-- BEGIN META -->
[![GitHub ★ 71](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=71&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-btw) [![npm 30d 26,255](https://img.shields.io/static/v1?label=npm+30d&message=26%2C255&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-btw) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-btw)
<!-- END META -->

> **功能**：在 DeepSeek Harness 对话中通过命令或选区发起旁问，由继承上下文的子代理回答。

> **亮点**：将原有宿主会话临时提供给独立旁问，新版种子可在宿主支持时纳入进行中步骤，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：保留输入与工具定义并未保证绝对隔离，能回送父会话的工具和查询范围均需核查，见 [Q03](#research-q03)、[Q04](#research-q04)。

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
  - [Q01 · 旁问比主线提问增加什么？](#detail-section-11)
  - [Q02 · 进行中的父会话如何进入子代理上下文？](#detail-section-12)
  - [Q03 · 执行期守卫能保证哪些只读边界？](#detail-section-13)
  - [Q04 · 怎样验证关闭、恢复和有限采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：阅读长对话时随手询问一段解释，又希望主任务继续运行。

直接在主对话追加会影响主线，另开会话或手工复制可以更精细地限制输入。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 旁问 | 在不重填大段文本的情况下解释片段 | 依赖可用的宿主子代理模型 | 
 | 上下文重用 | 把相关父会话作为种子 | 活动步仅在增强路径可用 | 
 | 关闭和结果查询 | 控制当前请求与近期回执 | 不是永久存储或外部归零 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主 commands、subagents、tools | 是 | 挂载命令、执行及守卫 | 不可产生旁问 | 
 | 支持上下文 provider | 是 | 继承主会话 | 可能退至已结束轮 | 
 | Web 会话与远程命令 | 界面路径需要 | 选择、结果交互 | 可单独验证宿主命令 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 副本主会话中放无敏感文字 | 明确预期回答 | 
 | 提出旁问 | 选择文字或输入命令 | 观察旁问与主线 | 
 | 关闭 | 结束气泡并查运行状态 | 无法确认时停止试用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容宿主和模型 | 选文本及可验证交互 | 用时未知 | 
 | 持续 | 额外模型调用与缓存 | 复查上下文和答案 | 实际用量未知 | 
 | 失败 | 可能有已发送父回传 | 检查主线和关闭结果 | 不能仅依赖气泡清理 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 旁路解释 | 独立子代理、调用者交付 | 主线绝对不变 | 
 | 活动上下文 | 增强条件及回退明确 | 模型利用率与缓存收益 | 
 | 关闭与查询 | 记退役状态和读取完成结果 | 真实资源释放 |

> **思考**：保留输入与工具定义并未保证绝对隔离，能回送父会话的工具和查询范围均需核查，见 [Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将原有宿主会话临时提供给独立旁问，新版种子可在宿主支持时纳入进行中步骤，见 [Q01](#research-q01)、[Q02](#research-q02)。

将上下文复用和工具执行校验分开。实际识别、缓存与清退要跟目标宿主验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

保留输入与工具定义并未保证绝对隔离，能回送父会话的工具和查询范围均需核查，见 [Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在副本用默认工具配置问一个无敏感解释，检查主线和关闭后的实际状态；有意外回传就停止并改手工解释，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持命令交互、种子增强、工具守卫和暂时可读结果。未验证所有宿主和请求端。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/index.tsx、src/index.ts、src/server/inflight-seed.ts、src/server/jobs.ts、src/server/tool-guard.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核查命令、Web 选择、种子、工具守卫及作业生命周期，未运行宿主或模型。
- 下一步：对照固定活动窗口和已完成轮的问题、并核对出站工具、主线和关闭。

**分析版本**

- **仓库**：[MichengAI/dsh-btw](https://github.com/MichengAI/dsh-btw)
- **版本号**：1.4.4（[固定提交 580afd9](https://github.com/MichengAI/dsh-btw/tree/580afd94f4513f19424992a89cbeb2ace9737603)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照活动步骤种子与完整轮种子，在可答率、主线结果及清理方面判断是否有持续收益，见 [Q04](#research-q04)。

对照固定活动窗口和已完成轮的问题、并核对出站工具、主线和关闭。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 12 | 2567 | — | — | 32194 |
| .js | source | 2 | 17653 | 16000 | 1502 | — |
| .mjs | source | 6 | 253 | 236 | 8 | — |
| .tsx | source | 8 | 1617 | 1377 | 108 | — |
| .ts | source | 26 | 2908 | 2494 | 242 | — |
| .ts | test | 31 | 6260 | 5361 | 300 | — |
| .mjs | test | 3 | 108 | 95 | 2 | — |
| .tsx | test | 1 | 96 | 92 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-btw/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/MichengAI/dsh-btw/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/MichengAI/dsh-btw/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样在主线进行中做一次有上下文的解释，并核对工具、结果和关闭是否影响主会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 旁问比主线提问增加什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面向在长会话阅读背景或等待主任务时，需要解释一段文字的人。与直接在原线程追加问题或人工另开空会话相比，旁问通过子代理引用宿主会话，浏览器使用独立视图呈现，用户可从命令或文字选择触发。正文命令声明不记录输入，结果交调用者。新版把选区触发挂到宿主交互定义，不在已有子会话打开。独立气泡和输入不进命令记录是接口行为，不能保证所有历史或外部模型记录都无变动。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:270-293](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/index.ts#L270-L293)

旁问命令、会话 scope 与不记录输入。

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.effect(() => ctx.commands.register({
    name: 'btw',
    description: translate()('command.description'),
    input: { hint: translate()('command.hint') },
    recordInput: false,
    handler: invocation => {
      const question = invocation.rawInput.trim()
      if (!question) return { kind: 'error', text: translate()('error.empty') }
      if (question.length > MAX_QUESTION_LENGTH) return { kind: 'error', text: translate()('error.length') }
      const sessionId = invocation.agent.session.header.id
      const id = globalThis.crypto.randomUUID()
      const task = jobs.ask(sessionId, id, question, invocation.signal, invocation.agent)
      if (invocation.signal) {
        const onAbort = () => {
          void jobs.close(sessionId, id)
        }
        invocation.signal.addEventListener('abort', onAbort, { once: true })
        void task.finally(() => {
          invocation.signal?.removeEventListener('abort', onAbort)
        })
      }
      return task
    },
  }))
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:316-341](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/client/index.tsx#L316-L341)

选区交互、宿主槽位和子会话限制。

<details>
<summary>查看原文（26行）</summary>

```text
    const uc = uiConversation as { interactions?: { definitions?: Map<string, unknown>; has?: (id: string) => boolean; register?: (item: unknown) => () => void } } | undefined
    if (uc?.interactions) {
      return safeRegisterInteraction(uc.interactions, {
        id: 'michengai-btw',
        onInteraction(request: any) {
          if (request.trigger !== 'selection' || request.readText() === null) return
          if (isSubagent(request.sessionId)) return
          request.open()
        },
      })
    }
    return undefined
  }

  if (typeof ctx.inject === 'function') {
    ctx.inject(['commandUi'], scope => attachOfficialBtw(scope.get('commandUi'), sessionId => claim(sessionId as SessionId), t, isSubagent))
    ctx.inject(['inputTriggers'], scope => {
      const off = registerTriggerSource(scope.get('inputTriggers'))
      if (typeof off === 'function') scope.effect(() => off)
    })
    ctx.inject(['uiConversation'], scope => {
      const offRule = registerUserTextRule(scope.get('uiConversation'))
      const offInteractions = registerInteractions(scope.get('uiConversation'))
      if (typeof offRule === 'function') scope.effect(() => offRule)
      if (typeof offInteractions === 'function') scope.effect(() => offInteractions)
    })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:216-241](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/index.ts#L216-L241)

结果交给调用者。

<details>
<summary>查看原文（26行）</summary>

```text
        activation = await subagents.startActivation(
          isFlatActivation
            ? {
              provider: providerName,
              label,
              childId,
              parent: request.context as Agent,
              // 旁问只需一次性只读回答：收紧继承来的过大输出预算，避免长会话溢出；
              // 同时取 min 避免反向抬高小预算路由。
              agentOptions: { maxTokens },
              prompt: [{ type: 'text', text: promptText }],
              signal: request.signal,
              delivery: 'caller',
            }
            : {
              provider: providerName,
              label,
              childId,
              request: {
                parent: request.context as Agent,
                agentOptions: { maxTokens },
                prompt: [{ type: 'text', text: promptText }],
              },
              signal: request.signal,
              delivery: 'caller',
            },
```

</details>

#### 缺口

- 真实主线占用、答案质量和宿主 UI 未评估
  **影响**：不能承诺完全独立或不消耗主模型资源
  **进一步探讨**：同一长对话对比旁问、手工复制和直接追问

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 进行中的父会话如何进入子代理上下文？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

插件尝试注册上下文增强的 fork provider，失败或不支持时用现有 fork；运行前还要求选中的 provider 声明继承父上下文。增强路径从父会话快照读取；已结束场景切在最后一个 turn/end，存在活动轮次时尝试宿主构造种子或追加合规收尾，失败回落到已完成边界。实际激活预登记子代理 ID 新旧接口兼容分派，输出预算不超过选定上限，结果 delivery caller。能复用正在发生的部分信息是源码能力，具体事件覆盖和缓存命中取决于宿主实际接口。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:48-75](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/index.ts#L48-L75)

可用 provider 与 fallback。

<details>
<summary>查看原文（28行）</summary>

```text
  // 注册上下文完整版 fork provider：让旁问种子包含主会话当前尚未完成的 step。
  // 旧宿主若不支持自定义 provider，或注册失败，则安全回退到官方 `fork`（只含已完成轮次）。
  let sideAskProviderName = 'fork'
  ctx.effect(() => {
    const subagents = ctx.subagents as unknown as {
      registerProvider?: (provider: unknown) => () => void
      getProvider?: (providerName: string) => unknown
    }
    if (typeof subagents.registerProvider !== 'function') return () => {}
    if (typeof subagents.getProvider === 'function' && subagents.getProvider(CONTEXT_INCLUSIVE_FORK_PROVIDER) !== undefined) {
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {}
    }
    try {
      const dispose = subagents.registerProvider(
        createContextInclusiveForkProvider(error => {
          ctx.logger?.warn?.(error)
        }),
      )
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {
        sideAskProviderName = 'fork'
        try { dispose?.() } catch (err) { ctx.logger?.warn?.(err) }
      }
    } catch (error) {
      ctx.logger?.warn?.(error)
      return () => {}
    }
```

</details>

**依据 2 · 源码核查**：[src/server/inflight-seed.ts:80-132](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/server/inflight-seed.ts#L80-L132)

快照种子和已完成边界。

<details>
<summary>查看原文（53行）</summary>

```text
export async function buildSideAskSeed(
  parent: Agent | undefined,
  onFallback?: (error: unknown) => void,
): Promise<readonly unknown[]> {
  const session: any = (parent as any)?.session
  const events: readonly SessionEventLike[] | undefined = session?.snapshotEvents?.()
  if (!Array.isArray(events) || events.length === 0) return []

  if (!hasOpenTurn(events)) {
    const end = lastTurnEndIndex(events)
    return end === -1 ? [] : events.slice(0, end + 1)
  }

  // 架构决策说明：PR #28 原草案包含 guardRecall（针对 @deepseek-ai/dsh-llm 中的 dshGoRecall 会话保护）。
  // 经宿主全矩阵（0.2.2-alpha.2 ~ 0.2.2-rc.5）实测比对：
  // 1. 宿主当前并没有导出 dshGoRecall，也无 dshGoRecallHistory 属性；
  // 2. companion-recall 会话在官方 fork provider 中同样未设此类门控。
  // 故此处无需引入无用的死代码探测，后续若宿主新增 recall 门控契约再做针对性适配。
  try {
    const buildFork = await loadBuildForkSeed()
    if (buildFork !== undefined) {
      const boundary = events.length - 1
      const raw = buildFork(events, boundary)
      const seed = Array.from(raw)
      // buildForkSeed 会在 boundary 之后插入一个 session/end-seed 标记。
      // 在 subagent manager 创建子 session 时，会将 seed 整体作为 constructor seed 传入，
      // 并在 seed.length 处统一追加 session/end-seed。为保持 seed 的连续性和单一标记契约，
      // 移除中间的 end-seed 标记，并将后续收尾事件的 seq 压回连续。
      const markerIndex = boundary + 1
      if (seed[markerIndex]?.type === 'session/end-seed') {
        seed.splice(markerIndex, 1)
        for (let i = markerIndex; i < seed.length; i++) {
          const item = seed[i]
          if (item && item.seq !== i) {
            seed[i] = { ...item, seq: i }
          }
        }
      }
      return seed
    }

    const close = await loadInterruptedTurnClosers()
    if (close !== undefined) {
      return events.concat(close(events))
    }
  } catch (error) {
    // 宿主 fork 逻辑异常或收尾失败时记录日志并安全降级至已完成轮次
    onFallback?.(error)
  }

  // 宿主不提供收尾能力或构造异常时保持官方行为，避免产出非法种子。
  const end = lastTurnEndIndex(events)
  return end === -1 ? [] : events.slice(0, end + 1)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:193-241](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/index.ts#L193-L241)

输出预算、子代理注册与实际分派。

<details>
<summary>查看原文（49行）</summary>

```text
    const maxTokens = typeof parentMaxTokens === 'number' && parentMaxTokens > 0
      ? Math.min(SIDE_MAX_OUTPUT_TOKENS, parentMaxTokens)
      : SIDE_MAX_OUTPUT_TOKENS
    if (typeof subagents.startActivation !== 'function') {
      releaseLabel(label)
      throw new Error(t('error.provider'))
    }

    const childId = SessionId(globalThis.crypto.randomUUID())
    const releaseChildId = protection.ownId(childId)
    let childAgent: object | undefined
    try {
      const stopCreated = ctx.on('agent/created', ({ agent }) => {
        if (agent.id !== childId) return undefined
        childAgent = agent
        // 只挂执行期拦截，不改系统提示、不过滤工具定义：请求前缀与主会话逐字节一致，
        // 才能复用主会话的 prompt cache（与 Claude Code /btw 一致）。
        arm(agent as GuardedAgent)
        return undefined
      })
      let activation
      try {
        // 0.2.2-rc.2+（存在 rootOf）使用扁平 SubagentActivationSpec；0.2.1-rc.1 ~ 0.2.2-rc.1 仍包装在 request 内。
        activation = await subagents.startActivation(
          isFlatActivation
            ? {
              provider: providerName,
              label,
              childId,
              parent: request.context as Agent,
              // 旁问只需一次性只读回答：收紧继承来的过大输出预算，避免长会话溢出；
              // 同时取 min 避免反向抬高小预算路由。
              agentOptions: { maxTokens },
              prompt: [{ type: 'text', text: promptText }],
              signal: request.signal,
              delivery: 'caller',
            }
            : {
              provider: providerName,
              label,
              childId,
              request: {
                parent: request.context as Agent,
                agentOptions: { maxTokens },
                prompt: [{ type: 'text', text: promptText }],
              },
              signal: request.signal,
              delivery: 'caller',
            },
```

</details>

#### 缺口

- 宿主各版本的种子、摘要与上下游缓存未跑
  **影响**：不能承诺所有未结束内容或缓存正确
  **进一步探讨**：固定主线标记比对活动轮、已完成轮及回退

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 执行期守卫能保证哪些只读边界？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

插件不从模型请求删工具定义。识别为本插件子代理后，守卫按预登记 ID、对象或 label 归属判断，拒绝普通工具并允许配置的名称；回传父会话单独校验，不能通过普通白名单替代。无法关联对象的情况这层不要求普通会话被阻断，实际宿主保护和识别覆盖仍需独立验证。提示约束与真正允许回传是不同条件，即使只有默认工具也不能据此保证父会话内容不发生变化。采用保持默认白名单，使用无外部效果任务并检查主记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:201-211](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/index.ts#L201-L211)

预先登记以便执行期识别子代理，保留工具定义。

<details>
<summary>查看原文（11行）</summary>

```text
    const childId = SessionId(globalThis.crypto.randomUUID())
    const releaseChildId = protection.ownId(childId)
    let childAgent: object | undefined
    try {
      const stopCreated = ctx.on('agent/created', ({ agent }) => {
        if (agent.id !== childId) return undefined
        childAgent = agent
        // 只挂执行期拦截，不改系统提示、不过滤工具定义：请求前缀与主会话逐字节一致，
        // 才能复用主会话的 prompt cache（与 Claude Code /btw 一致）。
        arm(agent as GuardedAgent)
        return undefined
```

</details>

**依据 2 · 源码核查**：[src/server/tool-guard.ts:193-221](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/server/tool-guard.ts#L193-L221)

普通名单与 ID 边界。

<details>
<summary>查看原文（29行）</summary>

```text
  const allowedNow = (): string[] => {
    const names = allowedTools()
    if (!Array.isArray(names)) return []
    // 回传工具由 `isReplyToParent` 单独把关（含父会话归属校验），不进白名单：
    // 否则用户把 send_message 写进白名单就能让旁问把答案发给任意 agent。
    return names.filter(name => typeof name === 'string' && name.length > 0 && name !== REPLY_TOOL)
  }

  const owned = new WeakSet<object>()
  const ownedIds = new Set<string>()
  const claim = (value: object | undefined) => {
    if (value && typeof value === 'object') owned.add(value)
  }
  const claimAgent = (agent: object | undefined) => {
    if (!agent) return
    claim(agent)
    if (typeof agent === 'object' && 'session' in agent) {
      claim((agent as { session?: object }).session)
    }
  }
  const isOwnedId = (agent: AgentIdentity): boolean => {
    if (ownedIds.size === 0) return false
    if (typeof agent.id === 'string' && ownedIds.has(agent.id)) return true
    const session = agent.session as { id?: unknown; header?: { id?: unknown } } | undefined
    if (session && typeof session === 'object') {
      if (typeof session.id === 'string' && ownedIds.has(session.id)) return true
      if (typeof session.header?.id === 'string' && ownedIds.has(session.header.id)) return true
    }
    return false
```

</details>

**依据 3 · 源码核查**：[src/server/tool-guard.ts:224-246](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/server/tool-guard.ts#L224-L246)

实际设置许可和身份选择。

<details>
<summary>查看原文（23行）</summary>

```text
  const guard: AnswerOnlyGuard = ({ agent, name, arguments: args }) => {
    if (!agent) return undefined
    // 放行集合：把答案发回自己的父会话，加上用户配置的白名单工具。
    // 其余工具、以及发给其它 agent 的 send_message 一律拒绝。
    // 三条认领路径（预登记 id / 已认领对象 / 投影或快照 label）都必须返回 verdict，
    // 否则 isOwnedId 先短路会让回传通道在生产主路径上失效。
    const allowed = allowedNow()
    // 白名单只覆盖普通工具；回传工具的父会话归属校验由 `isReplyToParent` 独占，
    // 配置无法把「只能交回自己的主会话」放宽成「发给任意 agent」。
    const permitted = isReplyToParent(name, args, agent, parentNameOf)
      || (name !== undefined && allowed.includes(name))
    const verdict = permitted ? undefined : denyFor(allowed)
    if (isOwnedId(agent)) return verdict
    if (owned.has(agent) || (agent.session !== undefined && owned.has(agent.session))) return verdict
    const label = lastDescriptorLabel(agent.session, identityOf)
    if (!label || !labels.has(label)) return undefined
    claimAgent(agent)
    return verdict
  }
  guard.own = agent => { claimAgent(agent) }
  guard.ownId = id => {
    ownedIds.add(id)
    return () => { ownedIds.delete(id) }
```

</details>

#### 缺口

- 实际宿主参数、守卫识别及主线记录变化未跑
  **影响**：不能把产品定位当宿主安全边界
  **进一步探讨**：在许可的模拟环境核对默认空名单、父回传与主线显示

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证关闭、恢复和有限采用？

**研究主题**：采用判断、缺陷与关键质疑、效果与总成本、新假设与验证

#### 完整回答

新版作业以父 session 与请求 ID 为键，对同一作业拒绝重复并限制总并发；完成结果短期可查。关闭先记退役再清缓存并 abort，避免先关闭后请求乱序重开，清理失败返回提示。查询入口有宿主命令和连接扩展，实际授权及生命周期需核对宿主，不能把结果可查理解为持久存档。适合在副本用无敏感文字试一次解释，测正确、主线不变、输出和停止；若出现主线意外写入、外部工具作用或关闭不可靠，即退回手工复制。可对照增强种子与仅完整轮种子，验证进行中上下文有没有实质提升而不增加清理问题。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/jobs.ts:64-97](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/server/jobs.ts#L64-L97)

按会话/请求键、并发和完成查询。

<details>
<summary>查看原文（34行）</summary>

```text
  ask(scope: string, id: string, question: string, signal?: AbortSignal, context?: unknown, locale: BtwLocale = 'zh'): Promise<SideResult> {
    const key = JSON.stringify([scope, id])
    const t = translate(locale)
    this.prune()
    if (signal?.aborted) return Promise.resolve(failure(t('error.cancelled')))
    if (this.disposed) return Promise.resolve(failure(t('error.stopped')))
    if (this.jobs.has(key) || this.retired.has(key)) return Promise.resolve(failure(t('error.duplicate')))
    if (this.jobs.size >= 8) return Promise.resolve(failure(t('error.capacity')))
    const job: Job = { key, controller: new AbortController(), finished: Promise.resolve({ kind: 'success', text: '' }), t }
    this.jobs.set(key, job)
    const timer = this.timeoutMs > 0
      ? setTimeout(() => job.controller.abort(new Error(t('error.timeout'))), this.timeoutMs)
      : undefined
    timer?.unref?.()
    job.finished = this.execute(job, { scope, id, question, signal: job.controller.signal, context, locale })
      .then(result => {
        this.completed.set(key, { result, time: Date.now() })
        return result
      })
      .finally(() => {
        if (timer) clearTimeout(timer)
        this.release(job)
      })
    return signal ? this.interruptible(job.finished, signal).catch(error => failure(error)) : job.finished
  }

  query(scope: string, id: string): SideJobStatus {
    const key = JSON.stringify([scope, id])
    this.prune()
    if (this.jobs.has(key)) return { state: 'running' }
    const cached = this.completed.get(key)
    if (cached) return { state: 'done', result: cached.result }
    return { state: 'not-found' }
  }
```

</details>

**依据 2 · 源码核查**：[src/server/jobs.ts:99-113](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/server/jobs.ts#L99-L113)

关闭清除、短期墓碑和清理失败。

<details>
<summary>查看原文（15行）</summary>

```text
  /** 关闭可先于启动到达；短期墓碑阻止网络乱序重新启动请求。 */
  async close(scope: string, id: string): Promise<SideResult> {
    const key = JSON.stringify([scope, id])
    this.retire(key)
    this.completed.delete(key)
    const job = this.jobs.get(key)
    if (!job) return { kind: 'success', text: '' }
    job.controller.abort(new Error(job.t('error.cancelled')))
    try {
      await this.cleanup(job)
      return { kind: 'success', text: '' }
    } catch (error) {
      this.report(job, error)
      return failure(job.t('error.cleanup', { detail: '' }).trim())
    }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:305-347](https://github.com/MichengAI/dsh-btw/blob/580afd94f4513f19424992a89cbeb2ace9737603/src/index.ts#L305-L347)

宿主关闭、查询和连接入口。

<details>
<summary>查看原文（43行）</summary>

```text
  ctx.effect(() => ctx.commands.register({
    name: CLOSE_COMMAND,
    description: translate()('command.internalClose'),
    recordInput: false,
    handler: invocation => {
      const id = invocation.rawInput.trim()
      if (!/^[a-zA-Z0-9-]{8,80}$/.test(id)) return { kind: 'error', text: translate()('error.id') }
      return jobs.close(invocation.agent.session.header.id, id)
    },
  }))
  ctx.effect(() => ctx.commands.register({
    name: QUERY_COMMAND,
    description: translate()('command.internalQuery'),
    recordInput: false,
    handler: invocation => {
      const id = invocation.rawInput.trim()
      if (!/^[a-zA-Z0-9-]{8,80}$/.test(id)) return { kind: 'error', text: translate()('error.id') }
      const status = jobs.query(invocation.agent.session.header.id, id)
      return { kind: 'success', text: JSON.stringify(status) }
    },
  }))

  const registerConnectionFetch = (connection: unknown, scope: Context) => {
    const conn = connection as { fetch?: { register: (route: unknown) => () => void } } | undefined
    if (conn?.fetch) {
      scope.effect(() => conn.fetch!.register({
        path: JOB_ROUTE_PATH,
        methods: ['GET'],
        requestBody: 'buffered',
        fetch: async (request: Request) => {
          const url = new URL(request.url)
          const session = url.searchParams.get('session')
          const id = url.searchParams.get('id')
          if (!session || !id) return new Response(JSON.stringify({ error: 'missing session or id' }), { status: 400, headers: { 'Content-Type': 'application/json' } })
          const status = jobs.query(session, id)
          return new Response(JSON.stringify(status), { status: 200, headers: { 'Content-Type': 'application/json' } })
        },
      }))
    }
  }

  if (typeof ctx.inject === 'function') {
    ctx.inject(['connection'], scope => registerConnectionFetch(scope.get('connection'), scope))
```

</details>

#### 缺口

- 真实资源占用、长回合成本、页面重载未测
  **影响**：只能依据有限试用决定，不宣称完整恢复
  **进一步探讨**：对照固定上下文题和关闭前后现场，记录主记录与请求资源

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
