# Minta DSH 插件

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[4255d6e](https://github.com/xinchen03/minta/tree/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 12](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=12&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xinchen03/minta) [![npm 30d 788](https://img.shields.io/static/v1?label=npm+30d&message=788&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xxinchen/dsh-plugin) [![最新发布 2026-09-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xxinchen/dsh-plugin)
<!-- END META -->

> **功能**：用 Cordis Skill 与独立引擎为 DSH 提供跨会话记忆工作流。

> **亮点**：[Q01](#research-q01) Cordis Host 注册可由用户或模型调用的记忆治理 Skill，并在会话启动时后台请求引擎状态。仓库文档将 MCP 工具连接单列为另一条 Cordis 配置，记忆服务需单独部署。

> **主要限制**：[Q02](#research-q02) 后台请求缺省指向本机，状态调用带 API Key，近期公开记忆标题被写入 Host 日志，源码没有把它放进模型上下文，也没有配置请求超时。检索和生成收件箱条目依靠 Skill 指引与可用的 MCP 工具，主记忆确认是流程约定。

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
  - [Q01 · 宿主和远端服务分别承担什么？](#detail-section-11)
  - [Q02 · 会话开始是否已经载入记忆及确认写入？](#detail-section-12)
  - [Q03 · 怎样判断值得引入额外的记忆服务？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：跨会话接手项目时，需要找回先前决定并确认更正。

人工决策台账可以作为可审计的基准。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆治理 Skill | 提示检索和收件箱流程 | 依赖模型遵循提示 |
| 启动预热 | 探查服务并写日志 | 未将标题注入模型上下文 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Cordis | 是 | 挂载 Host 与 MCP 客户端 | 宿主无注册入口 |
| Minta 引擎 | 是 | 检索与收件箱 | 工具不可用，启动日志提示 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备虚构项目 | 维护者建立独立测试记录 | 记录可随时丢弃 |
| 核对两次会话 | 试用者查询并更正一条决定 | 对照人工台账确认变更 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 运行 | 独立服务与模型资源 | 维护环境与权限 | 累计消耗待测 |
| 复核 | 存储与日志 | 审阅更正与可见标题 | 确认耗时待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 上下文连续性 | Skill 提供显式检索提示 | 真实检索命中率 |
| 错误更正 | 等待用户确认的流程约定 | 服务各入口的权限执行 |

> **思考**：[Q02](#research-q02) 后台请求缺省指向本机，状态调用带 API Key，近期公开记忆标题被写入 Host 日志，源码没有把它放进模型上下文，也没有配置请求超时。检索和生成收件箱条目依靠 Skill 指引与可用的 MCP 工具，主记忆确认是流程约定。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) Cordis Host 注册可由用户或模型调用的记忆治理 Skill，并在会话启动时后台请求引擎状态。仓库文档将 MCP 工具连接单列为另一条 Cordis 配置，记忆服务需单独部署。

检索与人工确认相结合，可能减少反复说明，又保留更正来源。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 后台请求缺省指向本机，状态调用带 API Key，近期公开记忆标题被写入 Host 日志，源码没有把它放进模型上下文，也没有配置请求超时。检索和生成收件箱条目依靠 Skill 指引与可用的 MCP 工具，主记忆确认是流程约定。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先观察虚构记录的检索、修正及日志范围。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码。使用效果与兼容性尚需独立验证。

- 已检查：作者 README、包清单、源码路径 dsh-plugin/lib/index.js、dsh-plugin/README.md 及固定范围 inventory；组件：dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只评估固定源码中的宿主接入与通用工作流，未启动目标组件。
- 下一步：用两次独立会话的虚构记录对照人工决策台账

**分析版本**

- **仓库**：[xinchen03/minta](https://github.com/xinchen03/minta)
- **版本号**：0.2.2（[固定提交 4255d6e](https://github.com/xinchen03/minta/tree/4255d6eec620361e76a52b5eb24608478a3c6835)）
- **版本日期**：2026-10-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 检索与人工确认相结合，可能减少反复说明，又保留更正来源。

用两次独立会话的虚构记录对照人工决策台账

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 84 | 62 | 16 | — |
| .md | source | 1 | 127 | — | — | 776 |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/xinchen03/minta/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/xinchen03/minta/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xinchen03/minta/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认Minta DSH 插件的宿主行为、数据边界及成熟度。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 宿主和远端服务分别承担什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

Cordis Host 注册可由用户或模型调用的记忆治理 Skill，并在会话启动时后台请求引擎状态。仓库文档将 MCP 工具连接单列为另一条 Cordis 配置，记忆服务需单独部署。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/lib/index.js:66-84](https://github.com/xinchen03/minta/blob/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin/lib/index.js#L66-L84)

Host 注册技能与会话事件。

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(ctx) {
  // Runtime skills: register into the calling context's layer.
  const skills = ctx.get('skills');
  if (skills !== undefined && typeof skills.register === 'function') {
    try {
      skills.register(SKILL_MEMORY_GOVERNANCE);
    } catch (error) {
      ctx.logger?.warn(`minta plugin: skill registration failed: ${String(error)}`);
    }
  }

  // Session-start edge: rehydrate memory awareness before the first answer.
  ctx.on('agent/session-start', ({ agent }) => {
    ctx.logger?.info(`minta plugin: session-start for agent ${agent?.id ?? agent}`);
    void prewarm(ctx);
  });
}

export default { name, apply };
```

</details>

**依据 2 · 作者声明**：[dsh-plugin/README.md:10-20](https://github.com/xinchen03/minta/blob/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin/README.md#L10-L20)

列出官方 MCP 客户端、Host 与独立引擎。

<details>
<summary>查看原文（11行）</summary>

```text

- `mcp-client-minta` — official `@deepseek-ai/dsh-mcp-client` wired to the local
  Minta engine's streamable-HTTP endpoint (its 13 Community `minta_*` tools reach the agent).
- `minta-plugin` — this package as a real Cordis plugin. At mount it registers a
  runtime skill (`minta-memory-governance`, content derived from the Minta
  interaction guide) and a `agent/session-start` hook that prewarms engine
  health + recent memory over the Minta REST API (fail-open: an unreachable
  engine never breaks a session).

The memory engine itself is a separately deployed service (see Prerequisites);
the plugin is a thin DSH-native surface over it. See `docs/dsh-integration.md`
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话开始是否已经载入记忆及确认写入？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

后台请求缺省指向本机，状态调用带 API Key，近期公开记忆标题被写入 Host 日志，源码没有把它放进模型上下文，也没有配置请求超时。检索和生成收件箱条目依靠 Skill 指引与可用的 MCP 工具，主记忆确认是流程约定。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/lib/index.js:43-63](https://github.com/xinchen03/minta/blob/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin/lib/index.js#L43-L63)

两次 REST 请求产生日志和异常提示。

<details>
<summary>查看原文（21行）</summary>

```text
async function prewarm(ctx) {
  // Engine health + recent memory overview. Fail-open: an unreachable engine
  // must never break a session.
  try {
    const statusResponse = await fetch(`${API_BASE}/api/autopilot/status`, {
      headers: { 'x-api-key': process.env.MINTA_API_KEY ?? '' },
    });
    if (!statusResponse.ok) {
      throw new Error(`engine status HTTP ${statusResponse.status}; set MINTA_API_KEY`);
    }
    const status = await statusResponse.json();
    const freshest = await fetch(`${API_BASE}/api/contextObjects/public?limit=5`).then((r) => r.json());
    const titles = Array.isArray(freshest)
      ? freshest.map((o) => o.title ?? o.id ?? '?').join(' | ')
      : '(no recent public memory)';
    ctx.logger?.info(
      `minta plugin: engine ${status.mode} (active=${status.active === true}); recent memory: ${titles}`,
    );
  } catch (error) {
    ctx.logger?.warn(`minta plugin: prewarm skipped (engine unreachable, fail-open): ${error?.message ?? error}`);
  }
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/lib/index.js:20-38](https://github.com/xinchen03/minta/blob/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin/lib/index.js#L20-L38)

描述先检索、写收件箱、由用户确认的约定。

<details>
<summary>查看原文（19行）</summary>

```text
  content: [
    '## Minta memory governance',
    '',
    'Minta is a lifecycle-aware memory layer. If the mcp__minta__* tools are present, follow these conventions instead of keeping knowledge only in the conversation:',
    '',
    '**Before answering about prior work, past decisions, or project history**:',
    '1. Search first: call `minta_search_context` rather than asking the user to restate.',
    '2. For a named slot (e.g. a project or active experiment), call `minta_get_pack` to load the whole pack.',
    '3. If the engine suggests memory exists, call `minta_autopilot_preflight` so the loop read decision is logged.',
    '',
    '**After a substantive turn** (a decision, a new fact, a resolved conflict):',
    '4. Append a short entry with `minta_append_inbox`. Never write into the master memory directly — the user confirms from the inbox.',
    '5. When the user corrects you ("不对", "应该先…", "和上次的不一样"), treat it as a correction signal: this belongs in the inbox for the counter-example pipeline, and future behavior should change once confirmed.',
    '',
    '**Hygiene rules**:',
    '6. Redundancy ("这个和上次说的一样") → suggest a merge via the lifecycle scan rather than storing duplicates.',
    '7. If the engine is unreachable, say memory is unavailable — never fabricate remembered content.',
    '8. You propose, the user decides: the inbox is the only write path.',
  ].join('\n'),
```

</details>

**依据 3 · 作者声明**：[dsh-plugin/README.md:117-127](https://github.com/xinchen03/minta/blob/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin/README.md#L117-L127)

区分当前交付和后置自动行为。

<details>
<summary>查看原文（11行）</summary>

```text
Shipped: MCP wiring, runtime skill registration, session-start prewarm.

Not here yet (and why):
- **Automatic pre/post-flight per turn** — DeepSeek Harness 0.1.1-rc.2 exposes
  no per-step or turn-end agent events, so per-message autopilot stays a
  model-facing tool call (`minta_autopilot_preflight` / `minta_autopilot_postflight`,
  instructed by the registered skill) rather than a hidden automatic hook.
- **Prompt injection of the prewarm result** — the profile-level plugin cannot
  safely shadow the deployment persona (the prompt registry owns that slot);
  prewarm currently logs engine state, and the agent reads memory on demand
  through the MCP tools.
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断值得引入额外的记忆服务？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用虚构项目决策测试跨会话检索与更正，人工检查检索命中和主记录的变更责任。额外成本包括 Minta 服务的运行、日志治理和人工复核。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/lib/index.js:25-37](https://github.com/xinchen03/minta/blob/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin/lib/index.js#L25-L37)

提供检索、纠错和人工确认三个可检查环节。

<details>
<summary>查看原文（13行）</summary>

```text
    '**Before answering about prior work, past decisions, or project history**:',
    '1. Search first: call `minta_search_context` rather than asking the user to restate.',
    '2. For a named slot (e.g. a project or active experiment), call `minta_get_pack` to load the whole pack.',
    '3. If the engine suggests memory exists, call `minta_autopilot_preflight` so the loop read decision is logged.',
    '',
    '**After a substantive turn** (a decision, a new fact, a resolved conflict):',
    '4. Append a short entry with `minta_append_inbox`. Never write into the master memory directly — the user confirms from the inbox.',
    '5. When the user corrects you ("不对", "应该先…", "和上次的不一样"), treat it as a correction signal: this belongs in the inbox for the counter-example pipeline, and future behavior should change once confirmed.',
    '',
    '**Hygiene rules**:',
    '6. Redundancy ("这个和上次说的一样") → suggest a merge via the lifecycle scan rather than storing duplicates.',
    '7. If the engine is unreachable, say memory is unavailable — never fabricate remembered content.',
    '8. You propose, the user decides: the inbox is the only write path.',
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/lib/index.js:43-63](https://github.com/xinchen03/minta/blob/4255d6eec620361e76a52b5eb24608478a3c6835/dsh-plugin/lib/index.js#L43-L63)

记录引擎健康与近期标题。

<details>
<summary>查看原文（21行）</summary>

```text
async function prewarm(ctx) {
  // Engine health + recent memory overview. Fail-open: an unreachable engine
  // must never break a session.
  try {
    const statusResponse = await fetch(`${API_BASE}/api/autopilot/status`, {
      headers: { 'x-api-key': process.env.MINTA_API_KEY ?? '' },
    });
    if (!statusResponse.ok) {
      throw new Error(`engine status HTTP ${statusResponse.status}; set MINTA_API_KEY`);
    }
    const status = await statusResponse.json();
    const freshest = await fetch(`${API_BASE}/api/contextObjects/public?limit=5`).then((r) => r.json());
    const titles = Array.isArray(freshest)
      ? freshest.map((o) => o.title ?? o.id ?? '?').join(' | ')
      : '(no recent public memory)';
    ctx.logger?.info(
      `minta plugin: engine ${status.mode} (active=${status.active === true}); recent memory: ${titles}`,
    );
  } catch (error) {
    ctx.logger?.warn(`minta plugin: prewarm skipped (engine unreachable, fail-open): ${error?.message ?? error}`);
  }
```

</details>

#### 缺口

- 尚无宿主环境和隔离引擎的独立观察
  **影响**：跨会话质量、失败耗时和日志内容仍不确定
  **进一步探讨**：用两次独立会话的虚构记录对照人工决策台账

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
