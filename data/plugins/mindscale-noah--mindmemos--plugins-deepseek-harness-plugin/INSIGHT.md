# MindMemOS 记忆插件

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[29c92af](https://github.com/mindscale-noah/MindMemOS/tree/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin)

<!-- BEGIN META -->
[![GitHub ★ 906](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=906&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mindscale-noah/MindMemOS) [![npm 30d 146](https://img.shields.io/static/v1?label=npm+30d&message=146&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mindmemos/deepseek-harness-plugin) [![最新发布 2026-08-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mindmemos/deepseek-harness-plugin)
<!-- END META -->

> **功能**：通过 mindmemos 命令行在 DSH 回合开始时检索记忆，并写入已完成回合。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 把手动查阅与摘录放进两处会话事件，还会跳过插件注入的用户消息，减少直接重复写入。

> **主要限制**：[Q02](#research-q02) 的工具结果和技能内容可能一并提交。完成回合时后台写入可能还未结束，进程成功也不能证明下一轮能查到。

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
  - [Q01 · 什么条件下模型能读到历史记忆？](#detail-section-11)
  - [Q02 · 完成的回合如何进入记忆，什么内容会同行？](#detail-section-12)
  - [Q03 · 怎样判断自动交接值得保留？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在连续任务中反复引用项目约定的开发者，可让首步查询历史并在结束后留存过程。[Q01](#research-q01)

人工方式可以只摘录结论。此处的检索、抽取与保存能力仍由外部服务提供。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 历史召回 | 为首步附加相关记忆 | 依赖 CLI 登录与查询长度 |
| 回合留存 | 提交对话及技能上下文 | 仅完成回合，写入另行确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 agents | 必需 | 提供步骤与会话事件 | 不能触发检索 |
| 已认证的 mindmemos | 必需 | 访问记忆服务 | 调用失败并记警告 |
| 服务端队列 | 异步模式需要 | 接收异步写入 | 可能拒绝写入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者检查 CLI 身份与测试 profile | 确认可独立检索 |
| 挂载 | 维护者指定编译入口 | 检查加载日志和首步查询 |
| 回读 | 用户提交假数据后再查询 | 不符时停用并核查外部存储 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装包与服务账号 | 准备隔离身份 | 费率未知 |
| 持续使用 | 查询、抽取和额外上下文 | 检查正确项目 | 等待时间未知 |
| 失败恢复 | 重查外部服务 | 核实已存内容再决定补写 | 清除成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 重复输入 | 首步自动附加命中 | 引用正确率 |
| 交接 | 已完成消息提交 CLI | 下轮是否可见 |

> **思考**：[Q02](#research-q02) 的工具结果和技能内容可能一并提交。完成回合时后台写入可能还未结束，进程成功也不能证明下一轮能查到。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 把手动查阅与摘录放进两处会话事件，还会跳过插件注入的用户消息，减少直接重复写入。

使用调用标识配对读取结果，避免把同时执行的文件操作混为一项。移植需要同等事件结构。CLI 将消息数据与进程参数分开，但检索等待没有显式上限。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的工具结果和技能内容可能一并提交。完成回合时后台写入可能还未结束，进程成功也不能证明下一轮能查到。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先用隔离身份和虚构约定做两轮回读，不允许提交工具内容时保留人工摘录。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持首步查询及完成回合提交。检索质量、外部留存与时延未经实测。

- 已检查：作者 README、包清单、源码路径 plugins/deepseek-harness-plugin/README.md、plugins/deepseek-harness-plugin/cordis.patch.example.yml、plugins/deepseek-harness-plugin/package.json、plugins/deepseek-harness-plugin/src/index.ts、plugins/deepseek-harness-plugin/src/mindmemos-cli.ts、plugins/deepseek-harness-plugin/tsconfig.json 及固定范围 inventory；组件：plugins/deepseek-harness-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码支持首步查询及完成回合提交。检索质量、外部留存与时延未经实测。
- 下一步：比较人工、原插件及带回读提示的试验版，若误引未减或耗时超过手工则停止。

**分析版本**

- **仓库**：[mindscale-noah/MindMemOS](https://github.com/mindscale-noah/MindMemOS)
- **版本号**：0.1.3（[固定提交 29c92af](https://github.com/mindscale-noah/MindMemOS/tree/29c92af18c5ad0b670aca01e241db2db9533494c)）
- **版本日期**：2026-11-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 提出将命令退出和首次查到新记录分开显示，检验能否减少过早引用旧约定。

比较人工、原插件及带回读提示的试验版，若误引未减或耗时超过手工则停止。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 177 | — | — | 1004 |
| .ts | source | 2 | 610 | 476 | 80 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mindscale-noah/MindMemOS/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/mindscale-noah/MindMemOS/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mindscale-noah/MindMemOS/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护跨回合项目上下文时，谁可以把检索与留存交给 MindMemOS？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么条件下模型能读到历史记忆？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

需要反复把项目约定带入新回合的 DSH 用户，先要让宿主能执行已认证的 mindmemos。包清单只发布 dist 和说明，示例要求将编译入口写进 profile，不能假定装包即启用。插件要求 agents 服务。它先等后续处理器返回，只有第一步、未被拒绝或取消且真人文本满足长度要求时才查询。搜索会带应用、会话及可选用户标识，默认取五项，格式化后把命中追加成带插件来源的用户消息。空结果或搜索异常会沿用原决定。相比自行复制旧约定省去每轮检索操作，但是否命中正确项目仍取决于外部检索。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/deepseek-harness-plugin/README.md:3-16](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/README.md#L3-L16)

项目自述与 CLI 前置条件

<details>
<summary>查看原文（14行）</summary>

```text
A [DeepSeek Harness](https://deepseek-harness.github.io/deepseek-harness/) (dsh)
plugin that wires [MindMemOS](https://github.com/mindscale-noah/MindMemOS) long-term
memory into the harness. It:

- **recalls** memories before each turn by running `mindmemos memory search` and
  injecting the hits as model context, and
- **stores** each completed turn by running `mindmemos memory add`.

It is a thin shell-out layer over the `mindmemos` CLI — the same integration the
[OpenClaw plugin](../openclaw-plugin) provides for a different host.

**Prerequisite:** the `mindmemos` CLI must be installed and authenticated
first. Installing this plugin alone does nothing — it spawns the CLI for every
operation.
```

</details>

**依据 2 · 源码核查**：[plugins/deepseek-harness-plugin/package.json:15-35](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/package.json#L15-L35)

发布范围与宿主同伴依赖

<details>
<summary>查看原文（21行）</summary>

```text
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "publishConfig": {
    "access": "public"
  },
  "files": [
    "dist",
    "README.md"
  ],
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "prepublishOnly": "npm run build"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh-agent": "^0.1.0-rc.6",
    "@deepseek-ai/dsh-llm": "^0.1.0-rc.6",
    "@deepseek-ai/dsh-session": "^0.1.0-rc.6",
    "@deepseek-ai/schemastery": "^3.18.1"
  },
```

</details>

**依据 3 · 源码核查**：[plugins/deepseek-harness-plugin/tsconfig.json:8-10](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/tsconfig.json#L8-L10)

源码与产物映射

```text
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src",
```

**依据 4 · 源码核查**：[plugins/deepseek-harness-plugin/cordis.patch.example.yml:17-25](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/cordis.patch.example.yml#L17-L25)

手工加载路径

```text
- insert:
    - id: mindmemos-memory
      # Absolute path to the compiled plugin entry. `npm run build` first.
      # On Windows this MUST be a file:// URL — a bare `C:/…` path is read as
      # a `c:` URL scheme by Node's ESM loader (ERR_UNSUPPORTED_ESM_URL_SCHEME).
      name: 'file:///C:/…/plugins/deepseek-harness-plugin/dist/index.js'
      config:
        topK: 5
        addMode: async
```

**依据 5 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:67-70](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L67-L70)

agents 依赖

```text
export const name = "mindmemos-memory";

/** The agent registry owns pre-step processing; depend on it so recall runs after agents exist. */
export const inject = ["agents"];
```

**依据 6 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:97-111](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L97-L111)

检索与写入默认值

<details>
<summary>查看原文（15行）</summary>

```text
export const Config: z<Config> = z.object({
  cli: z.string().default("mindmemos"),
  topK: z.natural().min(1).default(5),
  multimodal: z.boolean().default(true),
  tokenBudget: z.natural().min(1),
  // sync by default: async needs kafka.enabled=true on the server — without Kafka the
  // add is rejected with a clean 400 (add.async_unavailable) rather than stored;
  // sync works on every deployment.
  addMode: z.union([z.const("sync"), z.const("async")]).default("sync"),
  userId: z.string(),
  appId: z.string().default("deepseek-harness"),
  sessionId: z.string(),
  minQueryLength: z.natural().min(1).default(2),
  maxConversationMessages: z.natural().min(1).default(80),
});
```

</details>

**依据 7 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:113-164](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L113-L164)

首步筛选、注入和回退

<details>
<summary>查看原文（52行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  // Recall: search and inject memories before the first step of each turn.
  // `agent/pre-step` is a waterfall; prepending lets our injection land ahead of
  // later listeners while preserving whatever messages `next()` already claimed.
  ctx.on(
    "agent/pre-step",
    async ({ agent, messages, step, signal }, next) => {
      const decision = await next();
      if (step !== 1) {
        return decision;
      }
      if (decision.kind === "reject" || signal.aborted) {
        return decision;
      }

      const query = extractQuery(messages);
      if (query.length < config.minQueryLength) {
        return decision;
      }

      try {
        const sessionId = resolveSessionId(config, agentSessionId(agent));
        const result = await searchMemories(config, query, sessionId);
        const context = formatMemoryContext(result.memories ?? [], config.userId);
        if (!context) {
          return decision;
        }

        ctx.logger(name).info(
          `recall hit ${result.memories?.length ?? 0} memories, injected ${context.length} chars`,
        );
        return {
          kind: "enter",
          messages: [
            ...decision.messages,
            createUserMessage({
              content: [{ type: "text", text: context }],
              source: {
                kind: "plugin",
                plugin: name,
                form: "snapshot",
                sections: [{ name, text: context }],
              },
            }),
          ],
        };
      } catch (error) {
        ctx.logger(name).warn(`memory search failed: ${errorMessage(error)}`);
        return decision;
      }
    },
    { prepend: true },
```

</details>

**依据 8 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:195-210](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L195-L210)

检索参数

<details>
<summary>查看原文（16行）</summary>

```text
async function searchMemories(config: Config, query: string, sessionId: string): Promise<MemorySearchResult> {
  const args = ["memory", "search", query, "--top-k", String(config.topK), "--json"];
  if (config.multimodal) {
    // Image hits carry metadata.blob_id + a short-lived image_url the agent can GET directly;
    // the server silently ignores this flag while the project's multimodal mode is off.
    args.push("--multimodal");
  }
  if (config.tokenBudget) {
    args.push("--token-budget", String(config.tokenBudget));
  }
  args.push("--app-id", config.appId, "--session-id", sessionId);
  if (config.userId) {
    args.push("--user-id", config.userId);
  }
  return spawnFileJson<MemorySearchResult>(config.cli, args);
}
```

</details>

**依据 9 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:262-270](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L262-L270)

只用真人输入

```text
/** The recall query: the real human prompt(s) entering step 1, not injected context. */
function extractQuery(messages: readonly UserMessage[]): string {
  return messages
    .filter((message) => message.source.kind === "user")
    .map((message) => textFromContent(message.content))
    .filter(Boolean)
    .join("\n")
    .trim();
}
```

**依据 10 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:360-362](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L360-L362)

可按配置覆盖会话标识

```text
function resolveSessionId(config: Config, id: string): string {
  return sanitizeSessionId(config.sessionId ?? id);
}
```

#### 缺口

- 服务端如何解释不同会话的检索范围尚未验证。
  **影响**：不能据参数推断跨项目隔离。
  **进一步探讨**：用两个虚构项目分开写入标记并交换查询。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 完成的回合如何进入记忆，什么内容会同行？

**研究主题**：贡献与相对优势、工程质量与复用、缺陷与关键质疑

#### 完整回答

只在 completed 结束事件出现时回溯至本轮起点，默认保留末尾最多 80 条。插件来源的用户消息被排除，可减少把检索结果原样重复入库的机会，但助手复述及工具结果文本仍可进入载荷。识别到技能文件的读取或修改还可能附加路径与内容。普通消息通过标准输入传递，技能上下文另用命令参数。相对人工只摘取项目决策，保留过程更自动，也扩大了外发范围。默认同步模式描述 CLI 请求，监听器本身并不等待写入。返回码为零即可进入成功日志，未解析写入结果或确认后续可检索。异步模式还需核实服务端队列。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:171-190](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L171-L190)

只处理完成回合且不等待写入

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.on("session/event", (session, event) => {
    if (event.type !== "turn/end" || event.data.reason.kind !== "completed") {
      return;
    }
    const messages = collectTurnMessages(session, event.data.turn, config.maxConversationMessages);
    if (messages.length === 0) {
      return;
    }

    const sessionId = resolveSessionId(config, String(session.id));
    void addConversation(config, messages, sessionId)
      .then(() => {
        ctx.logger(name).info(
          `stored ${messages.length} message(s) from turn ${event.data.turn} (session_id=${sessionId})`,
        );
      })
      .catch((error: unknown) => {
        ctx.logger(name).warn(`memory add failed: ${errorMessage(error)}`);
      });
  });
```

</details>

**依据 2 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:272-327](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L272-L327)

逆向收集、裁剪和角色筛选

<details>
<summary>查看原文（56行）</summary>

```text
/** Collect the surface messages of one completed turn, walking the log back to its `turn/start`. */
function collectTurnMessages(session: Session, turn: number, maxMessages: number): MemoryMessage[] {
  const events = session.events;
  const collected: MemoryMessage[] = [];
  for (let i = events.length - 1; i >= 0; i -= 1) {
    const event = events[i];
    if (event.type === "turn/start" && event.data.turn === turn) {
      break;
    }
    const message = messageFromEvent(event);
    if (message !== null) {
      collected.unshift(message);
    }
  }
  return collected.length <= maxMessages ? collected : collected.slice(collected.length - maxMessages);
}

function messageFromEvent(event: SessionEvent): MemoryMessage | null {
  switch (event.type) {
    case "user/message": {
      // Only real human input is stored; plugin-injected context (our own recall,
      // other plugins' snapshots) is excluded to avoid a feedback loop.
      if (event.data.source.kind !== "user") {
        return null;
      }
      const content = textFromContent(event.data.content);
      return content ? { role: "user", content, timestamp: event.time } : null;
    }
    case "assistant/message": {
      const content = textFromContent(event.data.message.content);
      if (!content) {
        return null;
      }
      return {
        role: "assistant",
        content,
        timestamp: event.time,
        toolCalls: toolCallsFromContent(event.data.message.content),
      };
    }
    case "tool/result": {
      const content = textFromContent(event.data.message.content);
      if (!content) {
        return null;
      }
      const resultBlock = event.data.message.content[0];
      return {
        role: "tool",
        content,
        timestamp: event.time,
        toolCallId: String(event.data.message.source.callId),
        isError: resultBlock?.isError === true || event.data.error !== undefined,
      };
    }
    default:
      return null;
```

</details>

**依据 3 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:385-412](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L385-L412)

按调用标识关联技能文件及结果

<details>
<summary>查看原文（28行）</summary>

```text
function detectSkillContext(messages: MemoryMessage[]): SkillContext[] {
  const candidates = new Map<string, { path: string; content: string; usage: "injected" | "modified" }>();
  const results = toolResultsByCallId(messages);
  for (const message of messages) {
    if (message.role !== "assistant") {
      continue;
    }
    for (const call of message.toolCalls ?? []) {
      const path = toolArgPath(call.args);
      if (!path || !isSkillMdPath(path)) {
        continue;
      }
      const key = skillDirKey(path);
      if (call.tool === "read") {
        const result = call.callId ? results.get(call.callId) : undefined;
        if (result && !result.isError && result.content) {
          candidates.set(key, { path, content: result.content, usage: strongestUsage(candidates.get(key)?.usage, "injected") });
        }
      } else if (call.tool === "write") {
        const content = toolArgText(call.args, "content");
        if (content) {
          candidates.set(key, { path, content, usage: "modified" });
        }
      } else if (call.tool === "edit") {
        const content = editedContent(candidates.get(key)?.content, call.args);
        if (content) {
          candidates.set(key, { path, content, usage: "modified" });
        }
```

</details>

**依据 4 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:212-230](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L212-L230)

消息流与技能参数分离

<details>
<summary>查看原文（19行）</summary>

```text
async function addConversation(config: Config, messages: MemoryMessage[], sessionId: string): Promise<void> {
  const args = ["memory", "add", "--messages-json-file", "-", "--json"];
  args.push("--app-id", config.appId, "--session-id", sessionId);
  if (config.addMode === "async") {
    args.push("--async");
  }
  if (config.userId) {
    args.push("--user-id", config.userId);
  }
  const skillContext = detectSkillContext(messages);
  if (skillContext.length > 0) {
    args.push("--skill-context-json", JSON.stringify(skillContext));
  }
  args.push("--metadata-json", JSON.stringify({ source: "deepseek-harness-plugin" }));
  // The structured tool-call fields are detection-only; strip them so the CLI
  // sees the same message shape it always has.
  const payload = messages.map(({ role, content, timestamp }) => ({ role, content, timestamp }));
  await spawnFileOk(config.cli, args, `${JSON.stringify(payload)}\n`);
}
```

</details>

**依据 5 · 源码核查**：[plugins/deepseek-harness-plugin/src/mindmemos-cli.ts:19-27](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/mindmemos-cli.ts#L19-L27)

写入只等进程退出

```text
export async function spawnFileOk(command: string, args: string[], stdin?: string): Promise<void> {
  await spawnFile(command, args, stdin);
}

function spawnFile(command: string, args: string[], stdin?: string): Promise<SpawnResult> {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, {
      stdio: ["pipe", "pipe", "pipe"],
      // The MindMemOS CLI is Python. On Windows, Python encodes its standard
```

**依据 6 · 源码核查**：[plugins/deepseek-harness-plugin/src/mindmemos-cli.ts:50-65](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/mindmemos-cli.ts#L50-L65)

以退出码判断结果

<details>
<summary>查看原文（16行）</summary>

```text
    });

    child.on("error", reject);
    child.on("close", (code) => {
      if (code === 0) {
        resolve({ stdout, stderr });
        return;
      }
      reject(new Error(`mindmemos exited with code ${code}: ${stderr || stdout}`.trim()));
    });

    if (stdin !== undefined) {
      child.stdin.end(stdin);
    } else {
      child.stdin.end();
    }
```

</details>

#### 缺口

- 未观察后台完成与下一次查询间隔。
  **影响**：紧接的下一轮可能读不到此前决定。
  **进一步探讨**：记录退出、首次可检索和下一次请求时间，并单独核对技能字段。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断自动交接值得保留？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

仅建议能使用虚构数据且已有专用 CLI 身份的维护者试用。安装和认证由操作者承担，每次有效查询启动进程并等待，子进程封装中未见超时，命中还会占模型上下文。写入失败只记警告，服务费和人工复查时间未知。若希望下一轮立即引用约定，可试验在上一轮显示写入已退出和已回读两个状态。与手工摘录及原插件对照，用相同约定发起紧邻两轮任务，统计命中、误引和等待。若回读提示不能减少漏引或耗时超过手工，就放弃这一改动。发现跨项目命中时停用挂载，核对远端已存内容，恢复人工摘要。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness-plugin/src/mindmemos-cli.ts:23-67](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/mindmemos-cli.ts#L23-L67)

子进程等待关闭，读取标准流，无显式截止参数

<details>
<summary>查看原文（45行）</summary>

```text
function spawnFile(command: string, args: string[], stdin?: string): Promise<SpawnResult> {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, {
      stdio: ["pipe", "pipe", "pipe"],
      // The MindMemOS CLI is Python. On Windows, Python encodes its standard
      // streams with the ANSI code page (e.g. GBK/cp936) when they are not a
      // TTY, so piping here would corrupt non-ASCII output — and read our UTF-8
      // stdin (for `--messages-json-file -`) back as that same code page.
      // Force UTF-8 on all three streams so the `utf-8` decoding below and the
      // UTF-8 stdin round-trip correctly regardless of locale.
      env: {
        ...process.env,
        PYTHONIOENCODING: "utf-8",
        PYTHONUTF8: "1",
      },
    });

    let stdout = "";
    let stderr = "";

    child.stdout.setEncoding("utf-8");
    child.stderr.setEncoding("utf-8");
    child.stdout.on("data", (chunk: string) => {
      stdout += chunk;
    });
    child.stderr.on("data", (chunk: string) => {
      stderr += chunk;
    });

    child.on("error", reject);
    child.on("close", (code) => {
      if (code === 0) {
        resolve({ stdout, stderr });
        return;
      }
      reject(new Error(`mindmemos exited with code ${code}: ${stderr || stdout}`.trim()));
    });

    if (stdin !== undefined) {
      child.stdin.end(stdin);
    } else {
      child.stdin.end();
    }
  });
}
```

</details>

**依据 2 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:133-151](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L133-L151)

同步等待搜索并增加消息

<details>
<summary>查看原文（19行）</summary>

```text
      try {
        const sessionId = resolveSessionId(config, agentSessionId(agent));
        const result = await searchMemories(config, query, sessionId);
        const context = formatMemoryContext(result.memories ?? [], config.userId);
        if (!context) {
          return decision;
        }

        ctx.logger(name).info(
          `recall hit ${result.memories?.length ?? 0} memories, injected ${context.length} chars`,
        );
        return {
          kind: "enter",
          messages: [
            ...decision.messages,
            createUserMessage({
              content: [{ type: "text", text: context }],
              source: {
                kind: "plugin",
```

</details>

**依据 3 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:180-189](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L180-L189)

写入回执仅记日志

<details>
<summary>查看原文（10行）</summary>

```text
    const sessionId = resolveSessionId(config, String(session.id));
    void addConversation(config, messages, sessionId)
      .then(() => {
        ctx.logger(name).info(
          `stored ${messages.length} message(s) from turn ${event.data.turn} (session_id=${sessionId})`,
        );
      })
      .catch((error: unknown) => {
        ctx.logger(name).warn(`memory add failed: ${errorMessage(error)}`);
      });
```

</details>

#### 缺口

- 缺少同一任务的成本和准确性对照。
  **影响**：无法证明持续启用更省时。
  **进一步探讨**：用固定约定和两个隔离身份比较手工与自动流程。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
