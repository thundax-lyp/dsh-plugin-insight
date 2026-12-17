# MindMemOS for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[29c92af](https://github.com/mindscale-noah/MindMemOS/tree/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin)

<!-- BEGIN META -->
[![GitHub ★ 910](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=910&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mindscale-noah/MindMemOS) [![npm 30d 128](https://img.shields.io/static/v1?label=npm+30d&message=128&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mindmemos/deepseek-harness-plugin) [![最新发布 2026-08-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mindmemos/deepseek-harness-plugin)
<!-- END META -->

> **功能**：通过 mindmemos 命令行工具为 DSH 召回历史记录并写入会话内容。

> **亮点**：查询结果可以带时间和编号直接进入模型输入，少一次从终端到聊天框的复制。[Q01](#research-q01)

> **主要限制**：写入成功日志只确认子进程正常退出，工具结果和技能内容也可能进入提交材料。[Q02](#research-q02)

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
  - [Q01 · 检索失败会怎样影响会话？](#detail-section-11)
  - [Q02 · 轮次记录包含哪些内容，成功日志可以证明什么？](#detail-section-12)
  - [Q03 · 如何限定试用和核对成本？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 MindMemOS 项目的开发者可评估新对话是否能沿用上次约定。[Q03](#research-q03)

人工查找旧规则需要选择并粘贴，但可以先删去无关工具输出。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆召回 | 把历史记录带入新步骤 | 需 CLI 返回可解析结果 |
| 轮次写入 | 提交完成对话 | 正常退出不保证已可检索 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 显式配置与构建产物 | 必需 | 加载入口 | 模板路径不可直接用 |
| 已配置 CLI | 必需 | 查询和写入 | 进程失败时缺记忆 |
| 项目边界 | 采用需要 | 限制资料范围 | 范围未知则不接入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员检查示例与实际路径 | 使用独立样例环境 |
| 加载 | 观察插件日志 | 仅证明已启动 |
| 检查 | 对比已完成轮次和查询结果 | 核实工具文本范围 |
| 退出 | 移除配置层 | 另核远端内容 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | CLI 与服务资源 | 配置项目和范围 | 费用未知 |
| 持续使用 | 子进程和模型上下文 | 检查误命中 | 延迟未测 |
| 失败恢复 | 补查请求 | 核对留存与原文 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 检索 | 可追加快照 | 命中质量 |
| 写回 | 会提交消息 | 最终可查时间 |

> **思考**：写入成功日志只确认子进程正常退出，工具结果和技能内容也可能进入提交材料。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：查询结果可以带时间和编号直接进入模型输入，少一次从终端到聊天框的复制。[Q01](#research-q01)

检索解析输出而写入只看退出码，监控应分别标注进程、服务和读回状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

写入成功日志只确认子进程正常退出，工具结果和技能内容也可能进入提交材料。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先审核样例中工具结果与技能内容，未确认资料范围前不接真实项目。[Q02](#research-q02)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对 CLI 调用和日志语义，远端提炼与检索效果未测。

- 已检查：作者 README、包清单、源码路径 plugins/deepseek-harness-plugin/cordis.patch.example.yml、plugins/deepseek-harness-plugin/src/index.ts、plugins/deepseek-harness-plugin/src/mindmemos-cli.ts 及固定范围 inventory；组件：plugins/deepseek-harness-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核查 DSH 子包和配置示例，未安装 CLI 或调用远端服务。
- 下一步：用相反规则对照不同项目的命中范围与首次可查时间。

**分析版本**

- **仓库**：[mindscale-noah/MindMemOS](https://github.com/mindscale-noah/MindMemOS)
- **版本号**：0.1.3（[固定提交 29c92af](https://github.com/mindscale-noah/MindMemOS/tree/29c92af18c5ad0b670aca01e241db2db9533494c)）
- **版本日期**：2026-11-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可区分进程结束与检索确认，验证读者是否更少误判交接成功。[Q03](#research-q03)

用相反规则对照不同项目的命中范围与首次可查时间。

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

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mindscale-noah/MindMemOS/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/mindscale-noah/MindMemOS/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mindscale-noah/MindMemOS/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 MindMemOS 项目能否在 DSH 中可靠续接先前约定？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 检索失败会怎样影响会话？

**研究主题**：功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

该包需要显式配置层，示例指向本地构建文件，实际环境需替换路径并确保宿主可以启动已配置的 CLI。步骤监听先等下游决定，只有第一步且未被拒绝或中止才继续。它从人工消息提取查询，默认最短长度 2，取前 5 条。命中可带记录编号、时间和图片链接，再作为插件快照追加。相较手工搜索后复制，常规查询和插入都在步骤内发生。

查询进程退出异常或输出不能解析时，捕获错误并沿用原决定。因而对话正常继续也可能没用到记忆。等待查询期间仍需承担进程启动和服务响应时间，不能把异常回退理解为立即返回。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness-plugin/cordis.patch.example.yml:17-25](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/cordis.patch.example.yml#L17-L25)

示例指向构建产物。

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

**依据 2 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:98-110](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L98-L110)

默认配置。

<details>
<summary>查看原文（13行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:117-139](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L117-L139)

步骤检查及查询。

<details>
<summary>查看原文（23行）</summary>

```text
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
```

</details>

**依据 4 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:144-162](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L144-L162)

追加与异常回退。

<details>
<summary>查看原文（19行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:263-269](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L263-L269)

用户来源过滤。

```text
function extractQuery(messages: readonly UserMessage[]): string {
  return messages
    .filter((message) => message.source.kind === "user")
    .map((message) => textFromContent(message.content))
    .filter(Boolean)
    .join("\n")
    .trim();
```

**依据 6 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:195-209](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L195-L209)

CLI 查询参数。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 7 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:232-248](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L232-L248)

记录格式化。

<details>
<summary>查看原文（17行）</summary>

```text
function formatMemoryContext(memories: MemoryHit[], userId: string | undefined): string {
  let hasImage = false;
  const lines = memories
    .map((hit, index) => {
      const text = typeof hit.memory === "string" ? hit.memory.trim() : "";
      const imageUrl =
        typeof hit.metadata?.image_url === "string" && hit.metadata.image_url
          ? hit.metadata.image_url
          : undefined;
      if (!text && !imageUrl) {
        return null;
      }
      hasImage = hasImage || Boolean(imageUrl);
      const label = hit.id ? `${index + 1}. [${hit.id}]` : `${index + 1}.`;
      const when = hit.last_update_at ?? hit.event_time ?? hit.source_timestamp;
      const body = [text || "[image memory]", imageUrl ? `<image: ${imageUrl}>` : ""].filter(Boolean).join(" ");
      return when ? `${label} ${body} (${when})` : `${label} ${body}`;
```

</details>

**依据 8 · 源码核查**：[plugins/deepseek-harness-plugin/src/mindmemos-cli.ts:8-16](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/mindmemos-cli.ts#L8-L16)

查询解析。

```text
export async function spawnFileJson<T>(command: string, args: string[]): Promise<T> {
  const result = await spawnFile(command, args);
  try {
    return JSON.parse(result.stdout) as T;
  } catch (error) {
    const firstLine = result.stdout.trim().split("\n")[0] ?? "";
    const message = error instanceof Error ? error.message : String(error);
    throw new Error(`failed to parse mindmemos JSON output: ${message}; stdout=${firstLine}`);
  }
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 轮次记录包含哪些内容，成功日志可以证明什么？

**研究主题**：缺陷与关键质疑、工程质量与复用、功能与机制

#### 完整回答

完成事件触发后台写入，插件从日志尾向前寻找相应开始事件，默认只留末尾 80 条。工具结果也可进入消息，去掉结构化调用字段并不会删除正文。另一个检测分支会把技能文件内容作为附加上下文传入。读取会检查工具成功结果，写入和编辑分支则可直接使用调用参数。这些材料不能视作已核实的最终文件，真实项目采用前需要确认哪些内容允许交给服务。

配置默认同步，示例却选择异步。两种模式下宿主监听都没有等待整个写入完成，而是注册后续日志。写入包装只看子进程是否正常退出，没有像搜索那样解析输出并读回。若服务仍在处理或提炼时漏掉规则，成功日志也无法排除。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:171-189](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L171-L189)

完成轮次后台触发。

<details>
<summary>查看原文（19行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:273-286](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L273-L286)

倒序收集并截取尾部。

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:312-324](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L312-L324)

工具文本进入消息。

<details>
<summary>查看原文（13行）</summary>

```text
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
```

</details>

**依据 4 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:212-229](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L212-L229)

写入参数及附加上下文。

<details>
<summary>查看原文（18行）</summary>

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
```

</details>

**依据 5 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:398-413](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L398-L413)

读取结果和写入参数的不同来源。

<details>
<summary>查看原文（16行）</summary>

```text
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
      }
```

</details>

**依据 6 · 源码核查**：[plugins/deepseek-harness-plugin/src/mindmemos-cli.ts:19-21](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/mindmemos-cli.ts#L19-L21)

写入忽略输出对象。

```text
export async function spawnFileOk(command: string, args: string[], stdin?: string): Promise<void> {
  await spawnFile(command, args, stdin);
}
```

**依据 7 · 源码核查**：[plugins/deepseek-harness-plugin/src/mindmemos-cli.ts:52-59](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/mindmemos-cli.ts#L52-L59)

退出码判定。

```text
    child.on("error", reject);
    child.on("close", (code) => {
      if (code === 0) {
        resolve({ stdout, stderr });
        return;
      }
      reject(new Error(`mindmemos exited with code ${code}: ${stderr || stdout}`.trim()));
    });
```

**依据 8 · 源码核查**：[plugins/deepseek-harness-plugin/cordis.patch.example.yml:23-25](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/cordis.patch.example.yml#L23-L25)

示例异步配置。

```text
      config:
        topK: 5
        addMode: async
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何限定试用和核对成本？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

已有隔离测试项目的开发者可以评估是否值得把常用交接约定放进自动检索。应用和会话参数参与查询与写入，用户参数可选，配置还允许覆盖会话标识。标识相同或缺少用户限制时不能凭本地窗口认定服务端一定隔离。建议先观察，尤其不要用真实工具输出测试外发边界。退出时撤销示例挂载并单独核查已存材料。

可用两组相反的合成约定，在写入返回后分别记录首次查到原句的时间和跨项目误命中。试验将“进程完成”和“检索确认”分列，相比只显示完成日志，统计错误交接、查询费和人工复核时间。若误判没有下降或额外查询明显增加等待，就改用人工维护的规则文档。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:205-209](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L205-L209)

查询的用户条件可选。

```text
  args.push("--app-id", config.appId, "--session-id", sessionId);
  if (config.userId) {
    args.push("--user-id", config.userId);
  }
  return spawnFileJson<MemorySearchResult>(config.cli, args);
```

**依据 2 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:213-220](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L213-L220)

写入范围参数。

```text
  const args = ["memory", "add", "--messages-json-file", "-", "--json"];
  args.push("--app-id", config.appId, "--session-id", sessionId);
  if (config.addMode === "async") {
    args.push("--async");
  }
  if (config.userId) {
    args.push("--user-id", config.userId);
  }
```

**依据 3 · 源码核查**：[plugins/deepseek-harness-plugin/src/index.ts:359-368](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/index.ts#L359-L368)

会话标识可覆盖。

<details>
<summary>查看原文（10行）</summary>

```text
/** Apply the config override or sanitize the harness session id for use as a CLI argument. */
function resolveSessionId(config: Config, id: string): string {
  return sanitizeSessionId(config.sessionId ?? id);
}

/** Strip control characters (notably NUL) so the value is safe as a CLI argument. */
function sanitizeSessionId(value: string): string {
  // eslint-disable-next-line no-control-regex
  const cleaned = value.replace(/[\u0000-\u001f\u007f]/g, "");
  return cleaned || "deepseek-harness:default";
```

</details>

**依据 4 · 源码核查**：[plugins/deepseek-harness-plugin/src/mindmemos-cli.ts:23-33](https://github.com/mindscale-noah/MindMemOS/blob/29c92af18c5ad0b670aca01e241db2db9533494c/plugins/deepseek-harness-plugin/src/mindmemos-cli.ts#L23-L33)

CLI 子进程与管道。

<details>
<summary>查看原文（11行）</summary>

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
```

</details>

#### 缺口

- CLI 和远端项目的隔离与可检索时间未验证。
  **影响**：不能确认跨会话交接的可靠性。
  **进一步探讨**：在批准的独立测试项目做有明确归属的读回对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
