# DSH 交互式终端入口

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bae321d](https://github.com/tomowang/dsh-tui/tree/bae321d94ff6012b7dcefca5615e105f175f0609)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tomowang/dsh-tui) [![npm 30d 3,027](https://img.shields.io/static/v1?label=npm+30d&message=3%2C027&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tomowang/dsh-tui) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tomowang/dsh-tui)
<!-- END META -->

> **功能**：TUI 直接接已有 Agent 和会话服务，可查看并恢复运行记录。

> **亮点**：TUI 直接接已有 Agent 和会话服务，可查看并恢复运行记录。 [Q01](#research-q01)

> **主要限制**：终端信号和持久化未试。[Q02](#research-q02)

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
  - [Q01 · 终端如何复用 DSH 会话？](#detail-section-11)
  - [Q02 · 运行及退出怎样清理终端状态？](#detail-section-12)
  - [Q03 · 如何验证实际终端价值？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已在终端维护项目、希望复用 DSH 会话的开发者

使用 DSH Web 或原有终端会话工具。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 交互终端 | 运行和恢复 DSH 会话 | 依赖 TTY 和宿主核心 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| TTY 和 DSH 核心服务 | 必需 | 接入能力 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 恢复一条已有临时会话 | 核实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 宿主已有资源 | 配置、运行和复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用途 | 源码有对应链路 | 实际收益未测 |

> **思考**：终端信号和持久化未试。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：TUI 直接接已有 Agent 和会话服务，可查看并恢复运行记录。 [Q01](#research-q01)

入口要求 stdin 与 stdout 都是 TTY。切换和清空走同一个卸下流程，先标记会话正在关闭，取消 Agent 活动，等待空闲，再 flush 会话持久化、释放 Agent 和监听，最后卸下终端界面。切换时保留备用屏幕供下一实例接管。该路径减少旧实例仍输出或未落盘的风险，flush 或 Agent 停止在不同宿主上的表现需另测。

<a id="detail-section-5"></a>

### 1.4 主要限制

终端信号和持久化未试。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

若终端输入、审批、停用或恢复行为不符，就回熟悉的入口。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：同一任务对照 Web 和 TUI，记录交互、审批、退出和重开后的会话是否一致。若多行输入、审批可见性或回退异常，保留原入口。

**分析版本**

- **仓库**：[tomowang/dsh-tui](https://github.com/tomowang/dsh-tui)
- **版本号**：0.10.4（[固定提交 bae321d](https://github.com/tomowang/dsh-tui/tree/bae321d94ff6012b7dcefca5615e105f175f0609)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较窄屏和日常会话的恢复耗时。[Q03](#research-q03)

同一任务对照 Web 和 TUI，记录交互、审批、退出和重开后的会话是否一致。若多行输入、审批可见性或回退异常，保留原入口。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1112 | — | — | 15324 |
| .js | source | 1 | 38 | 28 | 10 | — |
| .mjs | source | 1 | 51 | 24 | 20 | — |
| .ts | source | 52 | 7831 | 5359 | 1860 | — |
| .ts | test | 22 | 3955 | 3322 | 88 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/tomowang/dsh-tui/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tomowang/dsh-tui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH 交互式终端入口的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 终端如何复用 DSH 会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

TUI 在原终端创建或恢复 DSH Agent 会话，显示历史和后续事件，输入回到现有运行核心。交互式续接会先卸下原会话，再按所选 ID 附接。无法附接时会新开空白会话并显示失败原因，因此看到可输入界面仍须核对会话身份。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:287-307](https://github.com/tomowang/dsh-tui/blob/bae321d94ff6012b7dcefca5615e105f175f0609/src/index.ts#L287-L307)

会话驱动及宿主服务。

<details>
<summary>查看原文（21行）</summary>

```text
 * Drive one interactive session: create or resume the Agent, replay its log,
 * follow live session events, and mount the Ink front end for input.
 * @param ctx - plugin context carrying the Agent, default model, and Session services.
 * @param config - validated startup config.
 * @param io - process-facing effects.
 * @param mounted - written once the TUI mounts, so a later rejection can unmount before reporting.
 */
async function run(ctx: Context, config: Config, io: TuiIo, mounted: { instance?: TuiHandle }): Promise<void> {
  // Loader siblings mount concurrently. Await the complete application before
  // creating an Agent so its scoped tools and adapters are not half-composed.
  await ctx.get('loader')?.await()
  const agentsMaybe = ctx.get('agents')
  const defaultModelMaybe = ctx.get('agentDefaultModel')
  const sessionsMaybe = ctx.get('sessions')
  // Early process shutdown can dispose the tree while settlement is pending.
  if (agentsMaybe === undefined || defaultModelMaybe === undefined || sessionsMaybe === undefined) return
  // Rebound so nested closures (attachSession, defined below) see the
  // narrowed non-undefined type — TS doesn't carry flow narrowing into them.
  const agents = agentsMaybe
  const defaultModel = defaultModelMaybe
  const sessions = sessionsMaybe
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1686-1699](https://github.com/tomowang/dsh-tui/blob/bae321d94ff6012b7dcefca5615e105f175f0609/src/index.ts#L1686-L1699)

恢复使用同一挂载生命周期。

<details>
<summary>查看原文（14行）</summary>

```text
  async function resumeSession(sessionId: string): Promise<void> {
    if (current.closing) return
    await detachSession(current)
    try {
      current = await attachSession(sessionId)
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error)
      current = await attachSession(undefined)
      current.store.setNotice(`resume failed: ${message}; started a new session instead`)
    }
  }

  // The TUI instance is the effect: plugin disposal must always release stdin.
  ctx.effect(() => () => current.instance.unmount())
```

</details>

#### 缺口

- 不同版本的持久会话兼容未测
  **影响**：恢复失败可能被误当作原会话已打开
  **进一步探讨**：对照有效 ID 和无效 ID，检查前者保留旧消息、后者明确提示并新开空白会话

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 运行及退出怎样清理终端状态？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

入口要求 stdin 与 stdout 都是 TTY。切换和清空走同一个卸下流程，先标记会话正在关闭，取消 Agent 活动，等待空闲，再 flush 会话持久化、释放 Agent 和监听，最后卸下终端界面。切换时保留备用屏幕供下一实例接管。该路径减少旧实例仍输出或未落盘的风险，flush 或 Agent 停止在不同宿主上的表现需另测。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1650-1662](https://github.com/tomowang/dsh-tui/blob/bae321d94ff6012b7dcefca5615e105f175f0609/src/index.ts#L1650-L1662)

旧监听与 UI 清理。

<details>
<summary>查看原文（13行）</summary>

```text
  async function detachSession(old: CurrentSession): Promise<void> {
    old.closing = true
    old.agent.cancel({ kind: 'user' })
    await old.agent.whenIdle()
    await sessions.flush(old.agent.session)
    await old.disposeAgent()
    old.agentDetailUnsubscribe?.()
    for (const off of old.unsubscribers) off()
    // `preserveScreen: true`: a fresh `TuiAltScreen` immediately re-enters
    // the alternate screen over the same terminal, so the old instance skips
    // flattening its content into scrollback (that's for a real exit, below).
    old.instance.unmount({ preserveScreen: true })
    await old.instance.waitUntilExit()
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1709-1724](https://github.com/tomowang/dsh-tui/blob/bae321d94ff6012b7dcefca5615e105f175f0609/src/index.ts#L1709-L1724)

入口 TTY 判断。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  // Read through the global service store, not the property proxy: appExit is
  // an optional host value, never an injected dependency. Resolved first
  // because every other failure path below (including the TTY check) reports
  // through `io`, which needs `exit` to exist — this one case can't, so it
  // stays a raw throw.
  const exit = ctx.get('appExit')
  if (exit === undefined) {
    throw new Error('dsh-tui: the launcher must provide ctx.appExit before the tree mounts')
  }
  const io: TuiIo = { write: chunk => internals.stdout.write(chunk), exit }
  if (!process.stdin.isTTY || !process.stdout.isTTY) {
    io.write('dsh-tui: stdin and stdout must both be TTYs; use `dsh --profile headless` for pipes\n')
    io.exit(1)
    return
  }
```

</details>

#### 缺口

- 终端信号和持久化未试
  **影响**：退出时可能丢临时状态
  **进一步探讨**：分别观察正常退出、取消及读回

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验证实际终端价值？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

同一任务对照 Web 和 TUI，记录交互、审批、退出和重开后的会话是否一致。若多行输入、审批可见性或回退异常，保留原入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1581-1591](https://github.com/tomowang/dsh-tui/blob/bae321d94ff6012b7dcefca5615e105f175f0609/src/index.ts#L1581-L1591)

用户交互分支。

<details>
<summary>查看原文（11行）</summary>

```text
        if (activeInteraction?.kind !== 'approval') return
        activeInteraction.settle(outcome)
      },
      answerQuestion(answer) {
        if (activeInteraction?.kind !== 'question') return
        activeInteraction.settle(answer)
      },
    }

    // No manual clear-before-mount write here: `TuiAltScreen` clears the
    // alternate screen itself on entry, so the banner already opens on a
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1686-1699](https://github.com/tomowang/dsh-tui/blob/bae321d94ff6012b7dcefca5615e105f175f0609/src/index.ts#L1686-L1699)

恢复及前端生命周期。

<details>
<summary>查看原文（14行）</summary>

```text
  async function resumeSession(sessionId: string): Promise<void> {
    if (current.closing) return
    await detachSession(current)
    try {
      current = await attachSession(sessionId)
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error)
      current = await attachSession(undefined)
      current.store.setNotice(`resume failed: ${message}; started a new session instead`)
    }
  }

  // The TUI instance is the effect: plugin disposal must always release stdin.
  ctx.effect(() => () => current.instance.unmount())
```

</details>

#### 缺口

- 终端缩放和可访问性未知
  **影响**：长期使用可能增加核验
  **进一步探讨**：比较窄屏和日常会话的恢复耗时

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
