# Horon Harness

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[88c5ceb](https://github.com/Dataojitori/horon/tree/88c5ceb09394f8ab21fe8081d648b9641d530aba)

<!-- BEGIN META -->
[![GitHub ★ 247](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=247&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Dataojitori/horon) [![npm 30d 1,484](https://img.shields.io/static/v1?label=npm+30d&message=1%2C484&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/horon-harness) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/horon-harness)
<!-- END META -->

> **功能**：给 DSH 提供 Horon 记忆命令和会话挂钩，可读取既有笔记并根据上下文显示提醒。

> **亮点**：将跨会话的本机记忆工具与提醒接到 DSH 会话，保持不同事件的独立入口。[Q01](#research-q01)[Q02](#research-q02)

> **主要限制**：网关失效会继续原宿主流程，挂钩能接触较广的会话和工具输入，不能用作默认隔离保护。[Q02](#research-q02)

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
  - [Q01 · 手工查项目笔记和 Horon 工具的差异是什么？](#detail-section-11)
  - [Q02 · 自动挂钩会看见什么输入，怎样改变结果？](#detail-section-12)
  - [Q03 · 初次加载与停用涉及哪些成本和动作？](#detail-section-13)
  - [Q04 · 明确区分用户笔记与自动送入的上下文会改善使用吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：跨多个 DSH 会话反复引用本人控制的公开项目笔记，希望快速带回约定并能查到来源。

在仓库保留版本化笔记，通过人工或原有工具将需要的片段附给新会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 显式记忆查询 | 从对话对照本人笔记 | 本机运行与资料源须确认 |
| 规则上下文 | 根据会话事件提供提示 | 处理范围广，故障会沿原生路径 |
| 设置 | 检查工具和运行条件 | 关闭自动钩子不等于停用工具和提醒 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Python、固定 Horon 文件和依赖 | 必需 | 运行 CLI 和网关 | 未就绪或根检查失败 |
| 独立数据目录与权限 | 试用必需 | 隔离记忆资料 | 混入真实项目时难以核对退出 |
| DSH 工具和会话服务 | 必需 | 挂载固定工具和通知 | 缺注入则相应能力不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选公开例子与隔离配置 | 确认进程、来源和数据目的地 |
| 观察 | 比较手工与显式查询 | 可回读引用，规则变化可解释 |
| 退出 | 关闭试验配置并回原笔记 | 确认本地数据保留，未确认远程条件即停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Python、依赖及本地数据 | 检查安装与数据位置 | 初始化耗时未测 |
| 持续 | 网关启动和可能联网的服务 | 维护规则与核对来源 | 模型和传输费用未知 |
| 退出 | 项目笔记与隔离数据库 | 检查数据与宿主状态 | 远程生命周期待查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 本地查找 | 调用 CLI 并回传内容 | 真实召回与引用准确率 |
| 规则反馈 | 可拒绝或补充上下文 | 误拦截、效益和跨版本兼容 |

> **思考**：网关失效会继续原宿主流程，挂钩能接触较广的会话和工具输入，不能用作默认隔离保护。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将跨会话的本机记忆工具与提醒接到 DSH 会话，保持不同事件的独立入口。[Q01](#research-q01)[Q02](#research-q02)

按会话串行避免并发工具钩子相互覆盖，结果缺失时退回宿主执行，适用于提示而非强制隔离。

<a id="detail-section-5"></a>

### 1.4 主要限制

网关失效会继续原宿主流程，挂钩能接触较广的会话和工具输入，不能用作默认隔离保护。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

当前保留原笔记流程，只在隔离配置观察显式查询。不依赖自动规则作安全控制。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认固定接线、直接工具和规则触发。全量数据保留、远端配置、真实宿主及采用效果未验收。

- 已检查：作者 README、包清单、源码路径 package.json、backend/harness/dsh-plugin/cordis.patch.yml、backend/harness/dsh-plugin/index.js、README.en.md、backend/hook_gateway.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host、Python 网关接线、运行时和数据发现。未执行插件、未使用凭据或真实项目数据，远程模式未审完。
- 下一步：同一公开项目比较手工笔记、显式查询和规则上下文，观察可解释性及正常退出。

**分析版本**

- **仓库**：[Dataojitori/horon](https://github.com/Dataojitori/horon)
- **版本号**：0.1.5（[固定提交 88c5ceb](https://github.com/Dataojitori/horon/tree/88c5ceb09394f8ab21fe8081d648b9641d530aba)）
- **版本日期**：2026-12-11（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给记忆和规则反馈标注来源与触发模式，可能减少把自动上下文误认为用户已确认事实。[Q04](#research-q04)

同一公开项目比较手工笔记、显式查询和规则上下文，观察可解释性及正常退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 1074 | — | — | 21403 |
| .js | source | 8 | 3336 | 2931 | 327 | — |
| .ts | source | 5 | 710 | 549 | 115 | — |
| .cjs | source | 3 | 540 | 493 | 32 | — |
| .tsx | source | 10 | 3971 | 3423 | 268 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Dataojitori/horon/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/Dataojitori/horon/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Dataojitori/horon/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用公开示例在两个 DSH 会话间复用自己的项目笔记时，Horon 的直接检索与自动挂钩有什么区别，是否能安全退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手工查项目笔记和 Horon 工具的差异是什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护公开示例项目的人常在新会话重复说明约定；原办法是阅读版本化笔记并附上所需片段。固定 DSH 包通过补丁把 Horon 作为模型工具装入，参数数组直接交给本机 Python CLI，返回文本并用所属会话作 CLI 的审计上下文。找不到根文件时工具明确报错，Python 未准备时可返回未就绪；仓库内部的 Python 是执行者。

宿主首步及遇压缩时还可能注入读取记忆的提醒，该提醒引导模型调用，不能证明必然读到正确条目。CLI 接线使查找在会话里可见，与手工附加相比能少一次切换，跨会话命中没有验证。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:26-39](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/package.json#L26-L39)

根包导出 Host、客户端并发布补丁。

<details>
<summary>查看原文（14行）</summary>

```text
  "type": "module",
  "exports": {
    ".": "./backend/harness/dsh-plugin/index.js",
    "./client": "./backend/harness/dsh-plugin/client.js",
    "./locale/*.json": "./backend/harness/dsh-plugin/locale/*.json",
    "./icon": "./backend/harness/dsh-plugin/icon.svg",
    "./package.json": "./package.json"
  },
  "files": [
    "backend/harness/dsh-plugin/index.js",
    "backend/harness/dsh-plugin/client.js",
    "backend/harness/dsh-plugin/cordis.patch.yml",
    "backend/harness/dsh-plugin/locale/*.json",
    "backend/harness/dsh-plugin/icon.svg",
```

</details>

**依据 2 · 源码核查**：[backend/harness/dsh-plugin/cordis.patch.yml:11-14](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/cordis.patch.yml#L11-L14)

Profile 组合真实装入包。

```text
- insert:
    - id: horon
      name: horon-harness
      config: {}
```

**依据 3 · 源码核查**：[backend/harness/dsh-plugin/index.js:469-507](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L469-L507)

模型工具真实调用 Python CLI 并回传状态。

<details>
<summary>查看原文（39行）</summary>

```text
function registerTool(ctx, config) {
  const skill = path.join(settings(config).root, '.agents', 'skills', 'horon-cli', 'SKILL.md')
  ctx.tools.register({
    name: 'horon',
    description:
      `Run the Horon CLI: python frontend/cli.py <args>, from the Horon repository root. ` +
      `Pass each CLI argument as one array item; no shell quoting is applied. ` +
      `Read the manual before first use: ${skill}`,
    parameters: {
      type: 'object',
      properties: {
        args: {
          type: 'array',
          items: { type: 'string' },
          description: 'CLI arguments, e.g. ["read_concept", "42"].',
        },
      },
      required: ['args'],
      additionalProperties: false,
    },
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    async execute(args, exec) {
      const problem = rootProblem(config)
      if (problem) throw new Error(problem)
      // The CLI records reads and audit entries under the dsh session the call came from.
      const sessionId = exec?.agent?.id
      const { code, out, err, notReady } = await runPython(ctx, config, CLI, args.args, {
        env: sessionId ? { HORON_DSH_SESSION_ID: String(sessionId) } : {},
        signal: exec?.signal,
      })
      if (notReady) return notReady
      const text = out + err
      if (code !== 0) throw new Error(`horon exited with code ${code}\n${text}`)
      return text
    },
  })
```

</details>

**依据 4 · 源码核查**：[backend/harness/dsh-plugin/index.js:717-734](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L717-L734)

首步或压缩后有提醒和跳过条件。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent }, next) => {
    const decision = await next()
    const sid = sidOf(agent)
    if (!sid || muted.has(sid) || decision?.kind !== 'enter') return decision
    const due = !started.has(sid) || compacted.has(sid)
    if (!due) return decision
    started.add(sid)
    compacted.delete(sid)
    const isNew = fresh.delete(sid)
    if (vol(config, 'startupReminder') === false) return decision
    if (!isNew && loginInContext(agent)) return decision
    const skill = path.join(settings(config).root, '.agents', 'skills', 'horon-cli', 'SKILL.md')
    const text =
      '【Horon】这是新会话，或你的上下文里已经没有完整的 Horon 登录结果（比如刚被压缩）。回复用户之前，必须先做两步，哪怕用户的问题很简单：' +
      '① 调用 horon 工具，args: ["login"]，读完输出；② 完整读一遍说明书：' +
      `${skill}。` +
      '之后读写记忆一律用 horon 工具：说明书里的 `python frontend/cli.py <命令>`，就是 horon 工具的 args = <命令> 后面那串，一项一个；' +
      '绝不要在终端里运行 python。'
```

</details>

**依据 5 · 作者声明**：[README.en.md:44-54](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/README.en.md#L44-L54)

作者提出笔记复用及行为提醒。

<details>
<summary>查看原文（11行）</summary>

```text
- **Catch bad habits in the act**: your AI says "Noted" without writing to memory, and Horon pops up a reminder right away so it writes it down.
- **Run long workflows across conversations**: your AI wires screening, outreach and follow-ups into a circuit; days later in a new chat, your AI checks the progress and picks up right where it left off.
- **A hard brake**: if a public post your AI is about to send includes your real name or email, Horon locks the send tool until you approve in that chat.
- **Rules for a category of work (Tag plugins)**: once your AI turns "every report must include raw data" into a Tag plugin, Horon rejects any report in that category that skips the step.

---

## Switch chats without starting over

- **Memory across conversations**: your AI files project progress, client habits and past mistakes by concept and tag, and looks them up on its own without you pasting context into new chats.
- **Adaptive memory**: does your AI often look up B right after reading A? Next time your AI opens A, Horon hands over B automatically.
```

</details>

#### 缺口

- 没有跨会话召回和人工笔记的真实任务对照。
  **影响**：无法判断哪种方式遗漏更少或费时更短。
  **进一步探讨**：对同一公开术语与规则逐项核对引用命中。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动挂钩会看见什么输入，怎样改变结果？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

挂钩与直接调用记忆工具独立。用户文字、工具调用参数、输出的可见文本和上一条助手消息分别通过 stdin 交给 Python 网关，按会话串行处理。Python 入口选择适当的数据库再把事件交给分发器，输出由 JS 解码成规则结果。前置调用可拒绝工具，后置把新上下文加入主 Agent；停止钩子可发出继续处理的理由，这会改变原生会话的停止时机。

网关不可用时返回空结果，前置钩子继续原来的工具链，所以不能当成失败即拒绝的安全边界。它同时与宿主权限机制并存。需要对会话文本、工具输入和数据权限独立授权；只启用本地例子也不能从 JS 钩子假定所有后续版本或远端运行的数据策略。

#### 证据与依据

**依据 1 · 源码核查**：[backend/harness/dsh-plugin/index.js:510-544](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L510-L544)

异步调用、取消及按会话排队。

<details>
<summary>查看原文（35行）</summary>

```text
function registerHooks(ctx, config, muted) {
  const log = (message) => ctx.logger?.warn?.(`horon: ${message}`)

  // `signal` is the hook's cancellation: stopping the turn kills the gateway child instead of waiting it out.
  const callGateway = async (event, payload, signal) => {
    if (signal?.aborted) return null
    try {
      const { code, out, err, notReady } = await runPython(ctx, config, 'run_gateway.py', [event, '--adapter', 'dsh'], {
        stdin: JSON.stringify(payload),
        timeoutMs: GATEWAY_TIMEOUT_MS,
        signal,
      })
      if (notReady || signal?.aborted) return null // Python not prepared yet: hooks skip
      if (code !== 0) log(`${event} exited ${code}: ${err.trim().slice(0, 500)}`)
      const text = out.trim()
      if (!text) return null
      return JSON.parse(text)
    } catch (e) {
      if (!signal?.aborted) log(`${event} failed: ${e}`)
      return null
    }
  }

  const compacted = new Set() // sessions whose context was compacted or cleared, awaiting reset + banner
  const continuing = new Set() // sessions whose current step runs on our Stop steering
  const lastText = new Map() // sessionId -> text of the latest assistant message
  const queues = new Map() // sessionId -> tail of that session's gateway calls

  // Parallel tool calls of one step run their pre/post-execute concurrently; gateway calls of one
  // session run one at a time, in arrival order, so sensing and draining do not interleave.
  const inOrder = (sid, fn) => {
    const run = (queues.get(sid) ?? Promise.resolve()).then(fn)
    queues.set(sid, run.catch(() => {}))
    return run
  }
```

</details>

**依据 2 · 源码核查**：[backend/harness/dsh-plugin/index.js:575-609](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L575-L609)

将用户与工具输入送到网关，缺有效结果沿原链继续。

<details>
<summary>查看原文（35行）</summary>

```text
    const sid = sidOf(agent)
    if (!sid || muted.has(sid) || decision?.kind !== 'enter') return decision
    const typed = (decision.messages ?? messages ?? []).filter((m) => m?.source?.kind === 'user')
    let res = null
    if (typed.length > 0) {
      // A message she typed starts a new user turn; our Stop continuation no longer applies.
      continuing.delete(sid)
      const prompt = typed.map((m) => contentText(m.content)).filter(Boolean).join('\n')
      const reset = compacted.delete(sid)
      res = await inOrder(sid, () =>
        callGateway('UserPromptSubmit', { session_id: sid, prompt, ...(reset ? { reset: true } : {}) }, signal),
      )
    } else if (compacted.delete(sid)) {
      res = await inOrder(sid, () => callGateway('SessionStart', { session_id: sid, source: 'compact' }, signal))
    }
    if (!res?.context) return decision
    return { ...decision, messages: [...(decision.messages ?? []), bannerMessage(res.context, 'Horon Harness')] }
  })

  ctx.on('tools/pre-execute', async (exec, next) => {
    const sid = sidOf(exec?.agent)
    if (sid && !muted.has(sid)) {
      const reset = compacted.delete(sid)
      const res = await inOrder(sid, () =>
        callGateway('PreToolUse', {
          session_id: sid,
          tool_name: exec.name,
          tool_input: exec.arguments ?? {},
          ...(reset ? { reset: true } : {}),
        }, exec.signal),
      )
      if (res?.decision === 'deny') return { kind: 'deny', reason: res.reason || 'Blocked by Horon guard policy.' }
    }
    return next()
  }, { prepend: true }) // ahead of permission presets, which may answer without calling next()
```

</details>

**依据 3 · 源码核查**：[backend/harness/dsh-plugin/index.js:611-648](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L611-L648)

后置上下文和停止事件可能继续当前步骤。

<details>
<summary>查看原文（38行）</summary>

```text
  ctx.on('tools/post-execute', async (exec, result, next) => {
    const downstream = await next()
    const sid = sidOf(exec?.agent)
    if (!sid || muted.has(sid)) return downstream
    // A downstream block replaces the content the model sees with its feedback.
    const shown = downstream?.kind === 'block' ? downstream.feedback : (downstream?.content ?? result?.content)
    const res = await inOrder(sid, () =>
      callGateway('PostToolUse', { session_id: sid, tool_name: exec.name, tool_output: contentText(shown) }, exec.signal),
    )
    if (!res?.context) return downstream
    return {
      ...downstream,
      additionalContexts: [bannerMessage(res.context, `Horon Harness · ${exec.name}`), ...(downstream.additionalContexts ?? [])],
    }
  })

  ctx.on('agent/turn-stopping', async ({ agent, signal }) => {
    const sid = sidOf(agent)
    if (!sid || muted.has(sid) || signal?.aborted) return
    const wasContinuing = continuing.delete(sid)
    const last = lastText.get(sid) ?? ''
    lastText.delete(sid)
    const res = await inOrder(sid, () =>
      callGateway('Stop', {
        session_id: sid,
        last_assistant_message: last,
        stop_hook_active: wasContinuing || isChild(agent),
      }, signal),
    )
    if (res?.decision !== 'block' || !res.reason || signal?.aborted) return
    continuing.add(sid)
    try {
      agent.steer(bannerMessage(res.reason, 'Horon Harness · Stop'))
    } catch (e) {
      continuing.delete(sid)
      log(`Stop continuation failed: ${e}`)
      await inOrder(sid, () => callGateway('Requeue', { session_id: sid, context: res.reason }))
    }
```

</details>

**依据 4 · 源码核查**：[backend/hook_gateway.py:168-201](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/hook_gateway.py#L168-L201)

实际 Python 数据库选择及事件分发。

<details>
<summary>查看原文（34行）</summary>

```text
    payload = _read_stdin_payload()
    event_name = args.event
    if not event_name and "event" in payload:
        event_name = payload["event"]
    elif not event_name and "hook_event_name" in payload:
        event_name = payload["hook_event_name"]

    if not event_name:
        print(json.dumps({}))
        return

    adapter_type = detect_adapter_type(payload, args.adapter)
    load_dotenv(_PROJECT_ROOT / ".env")
    remote = remote_settings()
    if remote:  # 远程模式：钩子读本地规则库，不走网络
        db_path = ensure_rules_db(remote)
    else:
        db_path = _PROJECT_ROOT / os.environ["HORON_DB"]
        if not database_exists(db_path):  # 刚装好 Horon、还没跑过 CLI 时，第一次 hook 建库
            create_database(db_path)
    db = HoronDB(db_path=db_path, session_id=payload_session_id(payload, adapter_type))
    try:
        exit_code, stdout_data, stderr_data = dispatch_hook(event_name, payload, db, adapter_type)
    finally:
        db.close()

    if stderr_data:
        sys.stderr.write(stderr_data)

    if stdout_data is not None:
        if isinstance(stdout_data, str):
            print(stdout_data)
        else:
            print(json.dumps(stdout_data, ensure_ascii=False))
```

</details>

#### 缺口

- 未审计全量 Python 规则、配置和远程模式的生命周期。
  **影响**：不能声称所有输入都不出本机或具备可靠审计。
  **进一步探讨**：从无真实密钥与外部服务的只读项目开始，逐项核对选定模式的文件及等待状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 初次加载与停用涉及哪些成本和动作？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

根文件、可用 Python 及依赖是实际运行条件。已有 Python 可继续使用；否则插件可能后台准备 uv 和隔离 Python 环境并同步依赖，安装成功与初始化就绪是两种状态。生成命令继承部分进程环境并可从 DSH 凭据服务取配置的凭据，数据库路径由独立数据目录、环境或本地配置决定。

适合先观察公开例子及临时数据库，避免运行自动规则和提供私有信息。配置可以关闭会话挂钩，但 apply 仍注册工具、子代理限制和首步提醒，不能把关闭 hooks 当成完全停用。活动会话中出现无法说明的拦截或自动续步，应退出测试 profile，保留仅手工笔记路径；数据与运行目录由使用者独立管理。

#### 证据与依据

**依据 1 · 源码核查**：[backend/harness/dsh-plugin/index.js:257-279](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L257-L279)

实际后台运行时准备及依赖同步。

<details>
<summary>查看原文（23行）</summary>

```text
  setStep(1, '准备 uv')
  const release = await acquireLock()
  try {
    if (runtimeReady(root)) return // another process finished while we waited
    const rt = runtimeDir()
    const uvEnv = {
      UV_PYTHON_INSTALL_DIR: path.join(rt, 'python'),
      UV_CACHE_DIR: path.join(rt, 'uv-cache'),
      UV_NO_CONFIG: '1',
    }
    let uv = findUv()
    if (!uv) {
      setStep(1, `下载 uv ${UV_VERSION}`)
      uv = await downloadUv()
    }
    const py = venvPython()
    if (!existsSync(py)) {
      setStep(2, `下载 Python ${PYTHON_VERSION} 并创建环境`)
      await runTool(uv, ['venv', venvDir(), '--python', PYTHON_VERSION, '--managed-python', '--clear'], { env: uvEnv })
    }
    setStep(3, '安装依赖')
    await runTool(uv, ['pip', 'sync', lockPath, '--python', py], { env: uvEnv })
    await writeFile(path.join(venvDir(), HASH_FILE), lockHash(root))
```

</details>

**依据 2 · 源码核查**：[backend/harness/dsh-plugin/index.js:321-356](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L321-L356)

数据库、环境及凭据传递条件。

<details>
<summary>查看原文（36行）</summary>

```text
// Environment for one spawn: the database, the two keys, the pycache location.
async function spawnEnv(ctx, config, root, managed) {
  const env = {}
  if (managed) env.PYTHONPYCACHEPREFIX = path.join(runtimeDir(), 'pycache')
  // Not a git checkout (an npm install): keep the cloud rule cache and its unsent audit rows out
  // of the package folder, which every plugin update replaces.
  if (!existsSync(path.join(root, '.git'))) env.HORON_LOCAL_DIR = path.join(horonHome(), 'local')
  const dataDir = String(vol(config, 'dataDir') ?? '').trim()
  if (dataDir) {
    // `~` is the home directory; a relative path is under HORON_HOME, never under root, which for
    // an npm install is the package folder that the next plugin update replaces.
    const expanded = dataDir === '~' || /^~[\\/]/.test(dataDir) ? path.join(os.homedir(), dataDir.slice(1)) : dataDir
    const dir = path.resolve(horonHome(), expanded)
    mkdirSync(dir, { recursive: true })
    env.HORON_DB = path.join(dir, 'horon.db')
  } else if (process.env.HORON_DB) {
    // inherited as is
  } else if (existsSync(path.join(root, '.env'))) {
    // Python reads HORON_DB from .env
  } else {
    mkdirSync(horonHome(), { recursive: true })
    env.HORON_DB = path.join(horonHome(), 'horon.db')
  }
  const credentials = ctx?.get?.('credentials')
  if (credentials) {
    for (const [field, fallback, target] of [
      ['openrouterKeyEnv', 'HORON_OPENROUTER_API_KEY', 'OPENROUTER_API_KEY'],
      ['remoteKeyEnv', 'HORON_REMOTE_KEY', 'HORON_REMOTE_KEY'],
    ]) {
      const ref = vol(config, field) || fallback
      try {
        const value = (await credentials.resolve(ref))?.value
        if (value) env[target] = value
      } catch {}
    }
  }
```

</details>

**依据 3 · 源码核查**：[backend/harness/dsh-plugin/index.js:373-400](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L373-L400)

子进程环境和调用生命周期。

<details>
<summary>查看原文（28行）</summary>

```text
async function runPython(ctx, config, script, args, { stdin, env, signal, timeoutMs } = {}) {
  const { root } = settings(config)
  const target = pythonFor(config)
  if (target.notReady) return { notReady: target.notReady }
  const { python, managed } = target
  const spawnExtra = await spawnEnv(ctx, config, root, managed)
  return new Promise((resolve, reject) => {
    const child = spawn(python, [path.join(root, script), ...args], {
      cwd: root,
      env: { ...process.env, ...UTF8_ENV, ...spawnExtra, ...env },
      shell: false,
      windowsHide: true,
      signal,
    })
    const out = []
    const err = []
    const timer = timeoutMs ? setTimeout(() => child.kill(), timeoutMs) : undefined
    child.stdout.on('data', (chunk) => out.push(chunk))
    child.stderr.on('data', (chunk) => err.push(chunk))
    child.on('error', (e) => {
      clearTimeout(timer)
      reject(e)
    })
    child.on('close', (code) => {
      clearTimeout(timer)
      resolve({ code, out: Buffer.concat(out).toString('utf8'), err: Buffer.concat(err).toString('utf8') })
    })
    child.stdin.on('error', () => {})
```

</details>

**依据 4 · 源码核查**：[backend/harness/dsh-plugin/index.js:739-758](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L739-L758)

直接工具、提醒和钩子的配置边界。

<details>
<summary>查看原文（20行）</summary>

```text
export function apply(ctx, config = {}) {
  // The row ships its own settings page (client.js), so Settings need not generate one.
  ctx.inject(['settings'], (c) => {
    c.effect(() => c.settings.configure({ auto: false }, ctx.fiber))
  })
  const muted = new Set() // subagent sessions that get no reminder, hooks or horon tool
  registerTool(ctx, config)
  registerSubagentGate(ctx, config, muted)
  registerReminder(ctx, config, muted)
  // Prepare the managed Python in the background; apply returns at once.
  if (!settings(config).python) void ensureRuntime(config, (m) => ctx.logger?.warn?.(m))
  // Without a checkout the tool still registers and explains the problem when called;
  // the hooks would only fail on every event, so they stay off until root is fixed.
  const problem = rootProblem(config)
  if (problem) {
    ctx.logger?.warn?.(`horon: hooks disabled. ${problem}`)
    return
  }
  const off = config.hooks === false || /^(0|off|false|no)$/i.test(process.env.HORON_HOOKS ?? '')
  if (!off) registerHooks(ctx, config, muted)
```

</details>

**依据 5 · 源码核查**：[backend/harness/dsh-plugin/index.js:434-466](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L434-L466)

子会话限制及解除。

<details>
<summary>查看原文（33行）</summary>

```text
function registerSubagentGate(ctx, config, muted) {
  const restrictions = new Map() // sessionId -> disposer of the effect that hides the horon tool
  ctx.on('agent/created', ({ agent }) => {
    if (!isSubagent(agent) || vol(config, 'subagents') === true) return
    const sid = agent.id == null ? null : String(agent.id)
    if (!sid) return
    muted.add(sid)
    try {
      restrictions.set(sid, agent.ctx.effect(() => agent.ctx.tools.restrict({ deny: ['horon'] })))
    } catch (e) {
      ctx.logger?.warn?.(`horon: could not hide the horon tool from subagent ${sid}: ${e}`)
    }
  })
  ctx.on('agent/disposed', ({ agent }) => {
    const sid = agent?.id == null ? null : String(agent.id)
    if (!sid) return
    muted.delete(sid)
    const off = restrictions.get(sid)
    restrictions.delete(sid)
    try {
      off?.()
    } catch {}
  })
  // Unloading the plugin lifts every restriction it still holds.
  ctx.effect(() => () => {
    for (const off of restrictions.values()) {
      try {
        off()
      } catch {}
    }
    restrictions.clear()
    muted.clear()
  })
```

</details>

#### 缺口

- 首次安装所需资源和一次事件的等待时长未测。
  **影响**：无法对频繁 hook 的工时与时延成本定量。
  **进一步探讨**：在测试 profile 观察一次准备、重复查询和停用过程。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 明确区分用户笔记与自动送入的上下文会改善使用吗？

**研究主题**：新假设与验证

#### 完整回答

同一资料可以通过手工笔记、直接记忆查询或挂钩带入，现有接线返回的文字可改变会话行为。可以验证增加可核对的来源和触发模式说明，让用户知道某条内容来自自己选出的笔记、规则响应或被停用。这是改进假设，现有横幅不表示用户能看到完整来源、失效原因和外发情况。

用两轮同一份公开资料任务比较人工笔记、工具检索和规则开启的情形，观察引用准确性、误拦截、关联旧信息能力和恢复耗时。若加入提示仍无法降低错误引用和来源误判，就保留显式笔记。

#### 证据与依据

**依据 1 · 源码核查**：[backend/harness/dsh-plugin/index.js:405-423](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L405-L423)

自动文字以具有来源标记的消息形态传回。

<details>
<summary>查看原文（19行）</summary>

```text
// One user-role message carrying a Horon banner, shaped like dsh's own createUserMessage.
function bannerMessage(text, summary) {
  return Object.freeze({
    id: randomUUID(),
    role: 'user',
    content: [{ type: 'text', text }],
    source: { kind: SOURCE_KIND, form: 'notice', summary },
  })
}

// Text blocks of a message content or a tool result content, joined.
function contentText(content) {
  if (typeof content === 'string') return content
  if (!Array.isArray(content)) return content == null ? '' : JSON.stringify(content)
  return content
    .map((block) => (block?.type === 'text' && typeof block.text === 'string' ? block.text : ''))
    .filter(Boolean)
    .join('\n')
}
```

</details>

**依据 2 · 源码核查**：[backend/harness/dsh-plugin/index.js:585-592](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L585-L592)

规则上下文进入当前决策。

```text
        callGateway('UserPromptSubmit', { session_id: sid, prompt, ...(reset ? { reset: true } : {}) }, signal),
      )
    } else if (compacted.delete(sid)) {
      res = await inOrder(sid, () => callGateway('SessionStart', { session_id: sid, source: 'compact' }, signal))
    }
    if (!res?.context) return decision
    return { ...decision, messages: [...(decision.messages ?? []), bannerMessage(res.context, 'Horon Harness')] }
  })
```

**依据 3 · 源码核查**：[backend/harness/dsh-plugin/index.js:611-624](https://github.com/Dataojitori/horon/blob/88c5ceb09394f8ab21fe8081d648b9641d530aba/backend/harness/dsh-plugin/index.js#L611-L624)

可见工具文本可生成额外上下文。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.on('tools/post-execute', async (exec, result, next) => {
    const downstream = await next()
    const sid = sidOf(exec?.agent)
    if (!sid || muted.has(sid)) return downstream
    // A downstream block replaces the content the model sees with its feedback.
    const shown = downstream?.kind === 'block' ? downstream.feedback : (downstream?.content ?? result?.content)
    const res = await inOrder(sid, () =>
      callGateway('PostToolUse', { session_id: sid, tool_name: exec.name, tool_output: contentText(shown) }, exec.signal),
    )
    if (!res?.context) return downstream
    return {
      ...downstream,
      additionalContexts: [bannerMessage(res.context, `Horon Harness · ${exec.name}`), ...(downstream.additionalContexts ?? [])],
    }
```

</details>

#### 缺口

- 缺少用户对上下文来源和冲突的真实判断记录。
  **影响**：不能预测新增提示是否值得。
  **进一步探讨**：保持任务与工具一致，记录引用及用户理解。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
