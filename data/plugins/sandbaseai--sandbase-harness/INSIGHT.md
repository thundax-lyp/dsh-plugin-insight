# SandBase Harness

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[58d4800](https://github.com/sandbaseai/sandbase-harness/tree/58d48004631a432ef98278f6ec688afc3b58ca36)

<!-- BEGIN META -->
[![GitHub ★ 643](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=643&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sandbaseai/sandbase-harness)
<!-- END META -->

> **功能**：从 DSH 通过 stdio MCP 调用独立的持久 Agent 会话、工作状态与产物。

> **亮点**：明确活动 profile 装配路径，并将运行事件、状态与产物分开。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：流末、等待状态、真实权限与业务交付是不同阶段。自托管边界依赖实际 worker。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · DSH 调用的哪一层真的改变了？](#detail-section-11)
  - [Q02 · 怎样知道会话有交付或仍在等待？](#detail-section-12)
  - [Q03 · 新 worker 接线是否意味着取消审批或隔离？](#detail-section-13)
  - [Q04 · 谁有理由测试，怎样接受或撤回？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者希望委托一段可追问、有结构化产物的工作并人工验收。

单次脚本执行任务，以人工文件及版本记录处理后续。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话操作 | 创建、追问、查看或停止 | 独立服务可达，停止语义限当前回合 |
| 产物列表 | 核对结果引用 | 还需实际业务验收 |
| worker 转接 | 处理满足守卫的待结果调用 | 作用于实际配置与基础设施 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 可用 DSH 与 MCP 客户端 | 接入必需 | 创建子进程 | 继续脚本 |
| 运行时与模型 | 执行必需 | 维持会话、产出结果 | 保留人工记录 |
| 按实际校验的 worker | 自托管需用 | 处理工作项 | 先隔离有限测试 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者开隔离运行时和 profile | 完成握手 |
| 验证 | 跑良性样例并核对产物 | 结果可信而可验收 |
| 退出 | 核对会话停止及环境 | 不确定则用原脚本 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和独立服务 | 安装及策略确认 | 耗时未知 |
| 持续 | 模型及执行资源 | 核对产物 | 实际净收益未测 |
| 恢复 | 维持原脚本和文件 | 检查待处理与停止 | 未测试真实恢复 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话 | 可创建、查看和停止 | 部署可靠性 |
| 产物 | 可查询列表 | 可用性和完整度 |
| 执行转接 | worker 待结果和回执检查 | 隔离强度及重试 |

> **思考**：流末、等待状态、真实权限与业务交付是不同阶段。自托管边界依赖实际 worker。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：明确活动 profile 装配路径，并将运行事件、状态与产物分开。[Q01](#research-q01) [Q02](#research-q02)

MCP 生命周期、持久会话、worker 回执和实际权限按各层解释。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

流末、等待状态、真实权限与业务交付是不同阶段。自托管边界依赖实际 worker。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用公开文档报告比较原脚本和隔离环境中的持久会话。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码验证 DSH 装配、会话工具与 worker 边界，旧完整工作树不在缓存，未跑宿主。

- 已检查：作者 README、包清单、源码路径 package.json、examples/deepseek-harness/cordis.yml、tsdown.config.ts、src/mcp/index.ts、examples/deepseek-harness/README.md、src/mcp/server.ts、src/core/session/parked-calls.ts、src/strategy/default-strategy.ts、src/core/session/tool-result-admission.ts、src/sandbox/self-hosted-provider.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 DSH 接线及当前 worker 代表路径；旧版用最后正式报告作对照，未运行。不将权限枚举写作实际配置。
- 下一步：在无真实凭证的独立环境检查握手、运行、产物、停止及设置。

**分析版本**

- **仓库**：[sandbaseai/sandbase-harness](https://github.com/sandbaseai/sandbase-harness)
- **版本号**：0.3.8（[固定提交 58d4800](https://github.com/sandbaseai/sandbase-harness/tree/58d48004631a432ef98278f6ec688afc3b58ca36)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同一持久会话可能降低需要追问的报告交付成本，须对照脚本与验收。[Q04](#research-q04)

在无真实凭证的独立环境检查握手、运行、产物、停止及设置。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 125 | 54847 | — | — | 448414 |
| .ts | source | 308 | 77943 | 53140 | 19568 | — |
| .tsx | source | 68 | 15278 | 13976 | 593 | — |
| .md | test | 11 | 3413 | — | — | 18609 |
| .md | example | 5 | 561 | — | — | 3495 |
| .mjs | example | 6 | 524 | 368 | 117 | — |
| .mjs | source | 4 | 444 | 368 | 45 | — |
| .ts | test | 423 | 88651 | 68774 | 10657 | — |
| .ts | example | 1 | 23 | 21 | 1 | — |
| .tsx | test | 27 | 5683 | 4784 | 334 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/sandbaseai/sandbase-harness/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/sandbaseai/sandbase-harness/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sandbaseai/sandbase-harness/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对 DSH 装配、持久会话和执行权限边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 调用的哪一层真的改变了？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

与旧报告相同，DSH 从 profile 内装配 stdio MCP，再由独立 SandBase 运行时持有代理及会话。新版补丁直接从活动 profile 取包入口，需要宿主提供 profileContext；构建从独立 MCP 源生成。与脚本一次执行相比，同一运行时有会话、独立状态和产物入口。根清单仍写 0.3.8 且 private，不能从相同版本号推断原 npm 包具备固定源码的现有能力。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-31](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/package.json#L1-L31)

当前包版本、私有属性及 DSH 声明。

<details>
<summary>查看原文（31行）</summary>

```text
{
  "name": "managed-agents",
  "version": "0.3.8",
  "private": true,
  "description": "Local-first, self-hosted AI agent runtime with Claude Managed Agents-style APIs, sandboxed sessions, memory, tools, audit, replay, and a local Console.",
  "type": "module",
  "homepage": "https://github.com/sandbaseai/sandbase-harness#readme",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/sandbaseai/sandbase-harness.git"
  },
  "publishConfig": {
    "access": "public",
    "registry": "https://registry.npmjs.org/"
  },
  "dsh": {
    "bundle": {
      "patch": "./examples/deepseek-harness/cordis.yml"
    }
  },
  "bugs": {
    "url": "https://github.com/sandbaseai/sandbase-harness/issues"
  },
  "engines": {
    "node": ">=22"
  },
  "bin": {
    "managed-agents": "dist/index.js",
    "managed-agents-mcp": "dist/mcp/index.js"
  },
  "main": "./dist/index.js",
```

</details>

**依据 2 · 源码核查**：[examples/deepseek-harness/cordis.yml:1-13](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/examples/deepseek-harness/cordis.yml#L1-L13)

宿主装配和实际产物路径。

<details>
<summary>查看原文（13行）</summary>

```text
- insert:
    - id: mcp-sandbase-harness
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: sandbase
        transport: stdio
        command: node
        args:
          - !!js profileContext.dir + '/node_modules/managed-agents/dist/mcp/index.js'
        env:
          MANAGED_AGENTS_URL: !!js process.env.MANAGED_AGENTS_URL ?? 'http://127.0.0.1:3000'
          MANAGED_AGENTS_API_KEY: !!js process.env.MANAGED_AGENTS_API_KEY ?? ''
        failOnStartupError: true
```

</details>

**依据 3 · 源码核查**：[tsdown.config.ts:4-15](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/tsdown.config.ts#L4-L15)

构建目标对应源码。

<details>
<summary>查看原文（12行）</summary>

```text
export default defineConfig([
  {
    entry: { index: 'src/index.ts', 'mcp/index': 'src/mcp/index.ts' },
    format: ['esm'],
    dts: true,
    sourcemap: true,
    clean: true,
    platform: 'node',
    target: 'node22',
    outExtensions: () => ({ js: '.js', dts: '.d.ts' }),
    banner: { js: '#!/usr/bin/env node' },
  },
```

</details>

**依据 4 · 源码核查**：[src/mcp/index.ts:1-13](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/mcp/index.ts#L1-L13)

标准输入输出入口。

<details>
<summary>查看原文（13行）</summary>

```text
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { createManagedAgentsMcpServer } from './server.js';

async function main(): Promise<void> {
  const server = createManagedAgentsMcpServer();
  await server.connect(new StdioServerTransport());
  process.stderr.write('sandbase-harness MCP server connected over stdio\n');
}

main().catch((error) => {
  process.stderr.write(`sandbase-harness MCP server failed: ${String(error)}\n`);
  process.exitCode = 1;
});
```

</details>

**依据 5 · 作者声明**：[examples/deepseek-harness/README.md:84-94](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/examples/deepseek-harness/README.md#L84-L94)

作者区分旧固定版与当前 profile 装载。

<details>
<summary>查看原文（11行）</summary>

```text
For Desktop or a custom profile, build the current source from `main` instead
of `v0.3.8`, then add that checkout to the intended profile. The source bundle
resolves its MCP entry from DSH's active `profileContext.dir`, so each profile
uses its own installed package. A clean profile needs neither a global
`npm link` nor a custom `PATH` entry. Use the same profile for installation and
launch; for Desktop, initialize its profile in the app and quit it before
running `dsh plugin --profile desktop add -w ../sandbase-harness`.
This profile-aware bundle requires a DSH launcher that provides
`profileContext` (verified against `0.2.0-rc.2`).

DSH receives these tools under its stable MCP namespace:
```

</details>

#### 缺口

- 未从旧工作树逐文件比较，也没有实装新版。
  **影响**：升级后宿主、构建和运行时容易混淆。
  **进一步探讨**：验证同一独立 profile 构建、握手和工具状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 怎样知道会话有交付或仍在等待？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

runSession 收集服务端事件和文字，返回流末事件类型和计数；它不验收业务输出。另有 getSession、listArtifacts 和 stopSession，每项由 SDK 转发。停止一个回合与销毁运行时或沙箱分开，idle 也不证明产物满足交付要求。新 worker 可以令运行停在等待结果；MCP 的基本包装没有因此成为工作队列或验收 UI。

#### 证据与依据

**依据 1 · 源码核查**：[src/mcp/server.ts:28-73](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/mcp/server.ts#L28-L73)

流消费、状态、产物和停止分别调用 SDK。

<details>
<summary>查看原文（46行）</summary>

```text
export function createManagedAgentsMcpHandlers(client: ManagedAgentsMcpClient) {
  return {
    async listAgents() {
      return (await client.agents.list()).data;
    },
    async createSession(input: { agent: string; environmentId?: string; title?: string }) {
      return client.sessions.create({
        agent: input.agent,
        ...(input.environmentId ? { environment_id: input.environmentId } : {}),
        ...(input.title ? { title: input.title } : {}),
      });
    },
    async runSession(input: { sessionId: string; message: string }) {
      const events: StreamedEvent[] = [];
      let text = '';
      for await (const event of client.sessions.chat(input.sessionId, input.message)) {
        events.push(event);
        if (typeof event.delta === 'string') text += event.delta;
      }
      return {
        session_id: input.sessionId,
        text,
        terminal_event: events.at(-1)?.type ?? null,
        event_count: events.length,
      };
    },
    async getSession(sessionId: string) {
      return client.sessions.get(sessionId);
    },
    async listArtifacts(sessionId: string) {
      return (await client.sessions.artifacts(sessionId)).data;
    },
    async stopSession(sessionId: string) {
      return client.sessions.stop(sessionId);
    },
  };
}

export function createManagedAgentsMcpServer(options: {
  client?: ManagedAgentsMcpClient;
  baseUrl?: string;
  apiKey?: string;
} = {}): McpServer {
  const client = options.client ?? new ManagedAgentsClient({
    baseUrl: options.baseUrl ?? process.env.MANAGED_AGENTS_URL ?? 'http://127.0.0.1:3000',
    apiKey: options.apiKey ?? process.env.MANAGED_AGENTS_API_KEY,
```

</details>

**依据 2 · 源码核查**：[src/mcp/server.ts:95-119](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/mcp/server.ts#L95-L119)

MCP 实际参数和工具说明。

<details>
<summary>查看原文（25行）</summary>

```text
  server.registerTool('run_session', {
    description: 'Send a message to a session and wait until its streamed turn becomes idle.',
    inputSchema: {
      session_id: z.string().describe('Session id'),
      message: z.string().min(1).describe('User message to run'),
    },
  }, async ({ session_id, message }) => result(await handlers.runSession({
    sessionId: session_id,
    message,
  })));

  server.registerTool('get_session', {
    description: 'Get the current state and usage of a managed-agents session.',
    inputSchema: { session_id: z.string().describe('Session id') },
  }, async ({ session_id }) => result(await handlers.getSession(session_id)));

  server.registerTool('list_artifacts', {
    description: 'List artifacts produced by a managed-agents session.',
    inputSchema: { session_id: z.string().describe('Session id') },
  }, async ({ session_id }) => result(await handlers.listArtifacts(session_id)));

  server.registerTool('stop_session', {
    description: 'Interrupt the current turn, retain the sandbox for another message, and return the session. An idle session is unchanged; an already terminal session is refused.',
    inputSchema: { session_id: z.string().describe('Session id') },
  }, async ({ session_id }) => result(await handlers.stopSession(session_id)));
```

</details>

**依据 3 · 源码核查**：[src/core/session/parked-calls.ts:84-98](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/core/session/parked-calls.ts#L84-L98)

运行时保存等待状态。

<details>
<summary>查看原文（15行）</summary>

```text
        | undefined;
      if (block) parked.push({ eventId: event.id, blockId: block.id, parkedAt: event.createdAt });
      continue;
    }
    if (event.type !== 'agent.tool_use' && event.type !== 'agent.mcp_tool_use') continue;
    const block = event.content?.find((item) => item.type === 'tool_use') as
      | { type: 'tool_use'; id: string; requires_confirmation?: boolean }
      | undefined;
    if (block && (block.requires_confirmation || event.metadata?.awaiting_tool_result === true)) {
      parked.push({ eventId: event.id, blockId: block.id, parkedAt: event.createdAt });
    }
  }

  return parked.filter((call) => !resolved.has(call.blockId));
}
```

</details>

#### 缺口

- 未用独立宿主验证等待、产物和停止。
  **影响**：流末事件可能被误读为交付成功。
  **进一步探讨**：比较终止事件、服务状态、可读产物与验收。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新 worker 接线是否意味着取消审批或隔离？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

当前自托管 worker 的部分工具调用在匹配守卫决定后写成待结果事件，再尝试提交队列；队列失败时仍保留等待记录。工具结果仅匹配实际已停放调用，审批型工具与其结果通道不同。自托管网络声明是 best effort，执行隔离取决于 worker 所在基础设施。上一轮出现无审批主张，类型枚举无法证明实际启用策略，因此评估只描述当前实际检查和注册，任何实际审批配置需按宿主和任务单查。

#### 证据与依据

**依据 1 · 源码核查**：[src/strategy/default-strategy.ts:905-945](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/strategy/default-strategy.ts#L905-L945)

守卫决定、待结果与排队顺序。

<details>
<summary>查看原文（41行）</summary>

```text
      for (const pendingCall of pendingWorkerToolCalls) {
        const matches = guarded.decisions.filter(
          (decision) => decision.toolCallId === pendingCall.toolCallId && decision.name === pendingCall.toolName,
        );
        if (matches.length !== 1) continue;

        const authority = guard.takeDecision(matches[0].internalId);
        if (!authority || !authority.value || typeof authority.value !== 'object' || Array.isArray(authority.value)) continue;

        workerToolCallIds.add(pendingCall.toolCallId);
        const toolUseEvent = eventLog.append(session.id, {
          type: 'agent.tool_use',
          content: [{
            type: 'tool_use',
            id: pendingCall.toolCallId,
            name: pendingCall.toolName,
            input: authority.value as Record<string, unknown>,
          }] as ContentBlock[],
          tokensIn: pendingCall.tokensIn,
          tokensOut: pendingCall.tokensOut,
          modelUsed,
          stopReason: pendingCall.stopReason,
          // The parked-call marker `parkedCalls` and `validateToolResult` read:
          // this call waits on a worker's `user.tool_result`, not on a
          // confirmation. `requires_confirmation` is deliberately absent — the
          // answer channel is the tool-result, not `user.tool_confirmation`.
          metadata: { awaiting_tool_result: true },
        });
        broadcast(toolUseEvent);
        // The sandbox instance owns the queue and the event must already be on
        // the log so the worker's `user.tool_result` resolves the parked call
        // by its tool_use block id — the same ordering the custom path keeps.
        try {
          toolCallSubmitter?.({
            name: pendingCall.toolName,
            toolUseId: pendingCall.toolCallId,
            input: authority.value,
          });
        } catch {
          // Enqueueing is best-effort; the parked event is the record.
        }
```

</details>

**依据 2 · 源码核查**：[src/core/session/tool-result-admission.ts:94-118](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/core/session/tool-result-admission.ts#L94-L118)

已停放调用与其他答复通道分开。

<details>
<summary>查看原文（25行）</summary>

```text
 * Resolve a `user.tool_result`'s `tool_use_id` to a parked worker-executed call.
 *
 * Only a builtin `agent.tool_use` carrying the `awaiting_tool_result` marker
 * qualifies: that is the one call shape this runtime hands to a worker and the
 * only one a `user.tool_result` may answer. An approval-gated call, an MCP
 * call, a custom call, and a call the runtime executed all resolve to
 * nothing — each has its own answer channel and none of them is this one. The
 * event id is matched before the block id, matching the two-spelling rule the
 * confirmation and custom-result resolvers already follow.
 */
function resolveWorkerToolUse(
  reference: string,
  events: SessionEvent[],
): ToolResultAdmissionTarget | undefined {
  for (const loggedEvent of events) {
    if (loggedEvent.type !== 'agent.tool_use') continue;
    if (loggedEvent.metadata?.awaiting_tool_result !== true) continue;
    const block = loggedEvent.content?.find((item) => item.type === 'tool_use') as
      | { type: 'tool_use'; id: string }
      | undefined;
    if (!block) continue;
    if (loggedEvent.id !== reference && block.id !== reference) continue;
    return { blockId: block.id };
  }
  return undefined;
```

</details>

**依据 3 · 源码核查**：[src/sandbox/self-hosted-provider.ts:1120-1141](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/sandbox/self-hosted-provider.ts#L1120-L1141)

worker 权限基础和网络约束。

<details>
<summary>查看原文（22行）</summary>

```text
export class SelfHostedSandboxProvider implements SandboxProvider {
  readonly type = 'self_hosted';

  readonly capabilities = sandboxCapabilities({
    // Execution happens on infrastructure the user runs; the runtime host is
    // not the execution host. Whatever isolation the worker applies is outside
    // this process's knowledge, so from the runtime's perspective the work is
    // off-host rather than kernel-confined here.
    isolatedExecution: true,
    // Files live wherever the worker put them; the queue protocol exposes no
    // host path back to the runtime.
    hostFilesystem: false,
    // The work-item protocol carries no resource-limit fields today.
    resourceLimits: false,
    // A `limited` policy installs the same per-session `EgressProxy` the local
    // provider uses, bound to loopback, and injects its variables into every
    // work item's `env`. Enforcement is advisory — a worker that ignores proxy
    // variables egresses freely on its own network — so the provider reports
    // `best_effort`, never `enforced`: the boundary is what the environment
    // reaches through, not a wall the worker is confined behind.
    networkPolicyEnforcement: 'best_effort',
  });
```

</details>

#### 缺口

- 未演练 worker 真实权限、重试和网络阻断。
  **影响**：源码类型不能代替部署授权与隔离。
  **进一步探讨**：在干净 worker 上用无副作用任务检查实际设置。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 谁有理由测试，怎样接受或撤回？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

需要多次追问并保留结构化产物的开发者可测试一份公开文档摘要，与单次脚本比较。将文字、会话 ID、产物、需求匹配和人工验收耗时逐项记录。另计服务部署、模型、worker 和退出核对成本。若无法核对真实权限、产物或停止，应继续用单次脚本和人工版本记录。

#### 证据与依据

**依据 1 · 源码核查**：[examples/deepseek-harness/cordis.yml:4-13](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/examples/deepseek-harness/cordis.yml#L4-L13)

宿主与独立运行时的边界。

<details>
<summary>查看原文（10行）</summary>

```text
      config:
        serverName: sandbase
        transport: stdio
        command: node
        args:
          - !!js profileContext.dir + '/node_modules/managed-agents/dist/mcp/index.js'
        env:
          MANAGED_AGENTS_URL: !!js process.env.MANAGED_AGENTS_URL ?? 'http://127.0.0.1:3000'
          MANAGED_AGENTS_API_KEY: !!js process.env.MANAGED_AGENTS_API_KEY ?? ''
        failOnStartupError: true
```

</details>

**依据 2 · 源码核查**：[src/mcp/server.ts:40-63](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/mcp/server.ts#L40-L63)

可对照的状态和交付入口。

<details>
<summary>查看原文（24行）</summary>

```text
    async runSession(input: { sessionId: string; message: string }) {
      const events: StreamedEvent[] = [];
      let text = '';
      for await (const event of client.sessions.chat(input.sessionId, input.message)) {
        events.push(event);
        if (typeof event.delta === 'string') text += event.delta;
      }
      return {
        session_id: input.sessionId,
        text,
        terminal_event: events.at(-1)?.type ?? null,
        event_count: events.length,
      };
    },
    async getSession(sessionId: string) {
      return client.sessions.get(sessionId);
    },
    async listArtifacts(sessionId: string) {
      return (await client.sessions.artifacts(sessionId)).data;
    },
    async stopSession(sessionId: string) {
      return client.sessions.stop(sessionId);
    },
  };
```

</details>

**依据 3 · 源码核查**：[src/sandbox/self-hosted-provider.ts:1123-1141](https://github.com/sandbaseai/sandbase-harness/blob/58d48004631a432ef98278f6ec688afc3b58ca36/src/sandbox/self-hosted-provider.ts#L1123-L1141)

运行基础设施由用户另行承担。

<details>
<summary>查看原文（19行）</summary>

```text
  readonly capabilities = sandboxCapabilities({
    // Execution happens on infrastructure the user runs; the runtime host is
    // not the execution host. Whatever isolation the worker applies is outside
    // this process's knowledge, so from the runtime's perspective the work is
    // off-host rather than kernel-confined here.
    isolatedExecution: true,
    // Files live wherever the worker put them; the queue protocol exposes no
    // host path back to the runtime.
    hostFilesystem: false,
    // The work-item protocol carries no resource-limit fields today.
    resourceLimits: false,
    // A `limited` policy installs the same per-session `EgressProxy` the local
    // provider uses, bound to loopback, and injects its variables into every
    // work item's `env`. Enforcement is advisory — a worker that ignores proxy
    // variables egresses freely on its own network — so the provider reports
    // `best_effort`, never `enforced`: the boundary is what the environment
    // reaches through, not a wall the worker is confined behind.
    networkPolicyEnforcement: 'best_effort',
  });
```

</details>

#### 缺口

- 未验证跨环境成本和业务接受率。
  **影响**：新增部署可能抵消追问节时。
  **进一步探讨**：与同一公开样本的脚本及人工审阅实测。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
