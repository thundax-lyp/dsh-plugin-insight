# Devin ACP

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c1dbc68](https://github.com/lili-luo/dsh-plugin-bundle/tree/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp)

<!-- BEGIN META -->
[![GitHub ★ 375](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=375&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lili-luo/dsh-plugin-bundle)
<!-- END META -->

> **功能**：把 Devin 接入 DSH 模型菜单，支持本地 ACP 与代理请求两种引擎。

> **亮点**：具备条件时可复用会话，另一路可将工具调用交回宿主，减少手工交接。[Q02](#research-q02)

> **主要限制**：执行方随引擎和预设而变，系统或消息前缀变化还会重建历史。[Q02](#research-q02)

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
  - [Q01 · 已有 Devin 账号的开发者如何留在 DSH 内问同一项目？](#detail-section-11)
  - [Q02 · 切换引擎后工具由谁执行，历史能直接复用吗？](#detail-section-12)
  - [Q03 · 为什么退出页面后还需检查后台活动？](#detail-section-13)
  - [Q04 · 显示实际引擎和历史重建状态有何价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 Devin 账号的开发者可在 DSH 内继续项目提问。[Q01](#research-q01)

独立客户端避免适配但需人工搬运上下文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型注册 | 从 DSH 选择 Devin | 需可用账号 |
| 原生会话 | 按消息前缀续接 | 要求存活进程 |
| 代理请求 | 回送工具调用 | 需要匹配服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主模型与进程服务 | 必需 | 加载提供者 | 无法接入 |
| Devin 账号 | 必需 | 选择模型 | 无合格账号报错 |
| 本地 CLI | 原生需要 | 运行会话 | 无法建立管道 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者选择隔离目录与账号 | 核实引擎 |
| 观察 | 对照两轮只读问题 | 核对上下文与执行方 |
| 退出 | 卸载并检查进程 | 回独立客户端 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 订阅费用待查 | 配置账号和客户端 | 授权需核对 |
| 持续 | 模型用量未知 | 检查实际模式 | 预设可能分流 |
| 恢复 | 重复请求支出待测 | 核对上轮和进程 | 历史可能重建 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 上下文 | 有前缀复用判断 | 真实保真度 |
| 工具 | 两种分流 | 权限一致性 |

> **思考**：执行方随引擎和预设而变，系统或消息前缀变化还会重建历史。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：具备条件时可复用会话，另一路可将工具调用交回宿主，减少手工交接。[Q02](#research-q02)

按消息键和系统摘要联合检查复用，释放时等待预热，仍需验证外部进程终止。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

执行方随引擎和预设而变，系统或消息前缀变化还会重建历史。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

继续观察。只在隔离目录核对工具执行方与历史，发现不符应停止请求、卸载并回到独立客户端。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查已提交的双端模块、运行时和流适配，未连接账号或运行 CLI。 标明真实引擎和复用结果或可减少误判，若效果不显则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 dsh-llm-devin-acp/package.json、dsh-llm-devin-acp/cordis.patch.yml、dsh-llm-devin-acp/lib/index.js、dsh-llm-devin-acp/lib/client.js、dsh-llm-devin-acp/lib/adapter.js、dsh-llm-devin-acp/lib/runtime.js、dsh-llm-devin-acp/lib/acp-process.js、dsh-llm-devin-acp/lib/acp-turn.js、dsh-llm-devin-acp/README.md、dsh-llm-devin-acp/lib/proxy/stream.js 及固定范围 inventory；组件：dsh-llm-devin-acp。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查已提交的双端模块、运行时和流适配，未连接账号或运行 CLI。
- 下一步：对照两轮文本和真实引擎标识。

**分析版本**

- **仓库**：[lili-luo/dsh-plugin-bundle](https://github.com/lili-luo/dsh-plugin-bundle)
- **版本号**：0.3.2（[固定提交 c1dbc68](https://github.com/lili-luo/dsh-plugin-bundle/tree/c1dbc682119c197376c06dfa3d08a822e7de94ad)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

标明真实引擎和复用结果或可减少误判，若效果不显则放弃。[Q04](#research-q04)

对照两轮文本和真实引擎标识。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 26 | 15946 | 13518 | 2095 | — |
| .md | source | 1 | 130 | — | — | 3350 |
| .mjs | source | 1 | 134 | 105 | 20 | — |
| .ts | source | 23 | 10826 | 7924 | 2183 | — |
| .mjs | test | 10 | 5203 | 4756 | 134 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：复用 Devin 账号时如何核实工具执行方与会话连续性？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有 Devin 账号的开发者如何留在 DSH 内问同一项目？

**研究主题**：场景与需求、功能与机制

#### 完整回答

开发者原本要在独立客户端转述问题、复制项目上下文并带回答案。补丁把提供者挂到 LLM 服务，网页设置注册模型卡片，适配器将流式请求交给运行时。模型不可见会拒绝，原生分支在符合条件的账号中选择，依赖宿主拉起具备双向管道的进程。ACP 接口提交会话提示并将消息片段转换为文字或推理流。合格结果应包含可读回答和明确的实际执行上下文，仅出现卡片还不够。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-devin-acp/package.json:22-39](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/package.json#L22-L39)

导出与网页声明

<details>
<summary>查看原文（18行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "engines": {
    "node": ">=22.19",
    "dsh": ">=0.2.0-rc.1 <0.3.0-0 || >=0.3.0-rc.3 <0.4.0-0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
```

</details>

**依据 2 · 源码核查**：[dsh-llm-devin-acp/cordis.patch.yml:6-8](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/cordis.patch.yml#L6-L8)

提供者挂载

```text
- insert:
    - id: llm-devin-acp
      name: dsh-llm-devin-acp
```

**依据 3 · 源码核查**：[dsh-llm-devin-acp/lib/index.js:109-118](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/index.js#L109-L118)

子进程与管道检查

<details>
<summary>查看原文（10行）</summary>

```text
    const spawnAcp = (argv, cwd, env) => {
        const handle = subprocess.spawn({
            argv,
            cwd,
            stdio: { stdin: 'pipe', stdout: 'pipe', stderr: { maxBytes: 64 * 1024 } },
            graceMs: 5_000,
            env: env ?? childEnv(),
        });
        if (handle.stdin === undefined || handle.stdout === undefined)
            throw new Error('devin-acp: ACP process has no stdio pipes');
```

</details>

**依据 4 · 源码核查**：[dsh-llm-devin-acp/lib/index.js:238-251](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/index.js#L238-L251)

注册配置入口及适配器

<details>
<summary>查看原文（14行）</summary>

```text
        const offConfigurable = ctx.llm.registerConfigurableProviders([
            {
                provider: config.provider,
                displayName: runtime.displayName(),
                settingsNs,
                settingsPath: [],
                nativeAuth: { env: [], oauth: true },
            },
        ]);
        if (typeof offConfigurable === 'function')
            yield offConfigurable;
        const offAdapter = ctx.llm.registerAdapter([config.provider], adapter);
        if (typeof offAdapter === 'function')
            yield offAdapter;
```

</details>

**依据 5 · 源码核查**：[dsh-llm-devin-acp/lib/client.js:3291-3306](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/client.js#L3291-L3306)

设置与会话控件

<details>
<summary>查看原文（16行）</summary>

```text
        ctx.effect(() => ctx.slots.inject('settings.section', () => ctx.slots.register({
          name: 'settings.section',
          id: 'devin-acp',
          order: 44,
          label: () => 'Devin',
          inject: () => ({ client }),
        }, SettingsCard)), 'devin-acp: settings section')
        if (MS) {
          ctx.effect(() => ctx.slots.inject('settings.models.provider-card', () => ctx.slots.register({
            name: 'settings.models.provider-card',
            key: 'llm-devin-acp',
            inject: () => ({ adapter: devinModelAdapter(client) }),
          }, MS.ModelSelectionBlock)), 'devin-acp: model catalog card')
        }
        ctx.inject(['slots', 'modelDirectories'], (scope) => {
          scope.effect(() => scope.slots.inject('conversation.input.right', () => scope.slots.register({
```

</details>

**依据 6 · 源码核查**：[dsh-llm-devin-acp/lib/adapter.js:73-75](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/adapter.js#L73-L75)

流式委托

```text
    stream(options) {
        return this.runtime.stream(options);
    }
```

**依据 7 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2562-2578](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2562-L2578)

模型检查及模式分流

<details>
<summary>查看原文（17行）</summary>

```text
    async *streamLocked(options, key) {
        if (this.preflight === undefined)
            await this.refreshPreflight();
        else if (!this.accountsRefreshed)
            await this.refreshAccounts();
        this.syncAccounts();
        const model = this.resolveModel(options.model);
        if (!this.providerAllows(model))
            throw new LlmError(labeled('UNKNOWN_MODEL', 'Devin model is hidden in Settings'), 'UNKNOWN_MODEL');
        if (this.engineMode() === 'proxy' || this.findFusionPreset(options.model) !== undefined) {
            yield* this.streamProxy(options, model);
            return;
        }
        const purpose = options.purpose ?? 'main';
        const hasSessionId = typeof options.sessionId === 'string' && options.sessionId.length > 0;
        const isOneShot = purpose !== 'main' || !hasSessionId;
        const isSubagent = !isOneShot && this.host.isSubagentSession?.(options.sessionId) === true;
```

</details>

**依据 8 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2591-2597](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2591-L2597)

选择可用账号

```text
        const tried = new Set();
        const failures = [];
        try {
            for (;;) {
                const layout = this.pool.choose(conv.accountId, candidate => !tried.has(candidate.id) && this.eligible(candidate, model), id => this.liveSessionsOf(id));
                if (layout === undefined)
                    throw this.noAccountError(model, failures);
```

**依据 9 · 源码核查**：[dsh-llm-devin-acp/lib/acp-process.js:156-158](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/acp-process.js#L156-L158)

提交提示

```text
    prompt(sessionId, prompt) {
        return this.link().request('session/prompt', { sessionId, prompt });
    }
```

**依据 10 · 源码核查**：[dsh-llm-devin-acp/lib/acp-turn.js:127-133](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/acp-turn.js#L127-L133)

消息片段处理

```text
            case 'agent_message_chunk':
            case 'agent_thought_chunk': {
                const text = update.content?.text ?? '';
                if (text.length === 0)
                    return;
                this.append(update.sessionUpdate === 'agent_message_chunk' ? 'text' : 'reasoning', text);
                return;
```

#### 缺口

- 没有真实账号调用和模型可用性记录。
  **影响**：无法证明服务端能完成请求。
  **进一步探讨**：在独立演练项目比对单轮文字及提供者状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 切换引擎后工具由谁执行，历史能直接复用吗？

**研究主题**：贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

原生路径以宿主的工作目录创建 Devin 会话，挂接权限回调。只有进程存活、系统摘要相符、已有消息键构成严格前缀且存在新增输入时才走增量，否则重新整理历史、创建会话。代理模式或命中自定义 Fusion 预设时走另一条请求路径，将工具调用分块回送宿主。相较只转述一次提示，集成可按上下文复用原生会话并支持不同工具归属。两条路径的授权主体与历史语义不同，不能从统一模型菜单推断工具在同一环境执行。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:1674-1684](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L1674-L1684)

复用前缀检查

<details>
<summary>查看原文（11行）</summary>

```text
    /** Whether the live session already consumed a prefix of the request history. */
    prefixIntact(conv, system, messages) {
        if (conv.sessionId === undefined || conv.proc === undefined || !conv.proc.alive)
            return false;
        if (conv.systemDigest !== digest(system))
            return false;
        const known = conv.knownKeys;
        if (known.length === 0 || known.length >= messages.length)
            return false;
        return known.every((key, index) => messageKey(messages[index]) === key);
    }
```

</details>

**依据 2 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2648-2678](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2648-L2678)

增量输入、权限回调和重新建会话

<details>
<summary>查看原文（31行）</summary>

```text
        // The composer's native permission preset is the single source of truth for
        // autonomy; the request's runtime-context snapshot carries its sandbox and
        // approval knobs. A hand-built request without one keeps the configured mode.
        const policy = extractDshPolicy(messages);
        conv.permissionMode = devinModeForDsh(policy.sandboxMode, policy.approval, this.defaultMode());
        conv.dshControlled = policy.sandboxMode !== undefined;
        const reusable = this.prefixIntact(conv, system, messages);
        await this.evictIfNeeded(conv);
        const freshBlocks = reusable && conv.sessionId !== undefined
            ? await inputBlocks(messages.slice(conv.knownKeys.length), this.safeResolveImage())
            : [];
        let turn;
        let promptBlocks;
        if (reusable && conv.sessionId !== undefined && freshBlocks.length > 0) {
            promptBlocks = freshBlocks;
            turn = new AcpTurn(proc, conv.sessionId);
            proc.attachListener(conv.sessionId, {
                onUpdate: (update) => {
                    this.observeWindow(conv, update);
                    turn.onUpdate(update);
                },
                onPermission: request => this.onPermission(request, conv),
            });
        }
        else {
            const cut = DevinRuntime.trailingInstructionIndex(messages);
            const opened = await openingPrompt(messages.slice(0, cut), messages.slice(cut), this.safeResolveImage());
            promptBlocks = opened.length > 0 ? opened : [{ type: 'text', text: '' }];
            this.resetConversation(conv);
            const result = await proc.newSession({ cwd: this.host.cwd(), mcpServers: [] }, { onUpdate: () => undefined, onPermission: request => this.onPermission(request, conv) }, current(this.config.sessionSetupTimeoutMs));
            conv.proc = proc;
```

</details>

**依据 3 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2571-2574](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2571-L2574)

预设也能触发代理分支

```text
        if (this.engineMode() === 'proxy' || this.findFusionPreset(options.model) !== undefined) {
            yield* this.streamProxy(options, model);
            return;
        }
```

**依据 4 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2230-2242](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2230-L2242)

组合路径传入工具定义

<details>
<summary>查看原文（13行）</summary>

```text
            const sessionSeed = this.conversationKey(options);
            const single = yield* this.streamProxyCall({
                baseOptions: options,
                model: fusionSpec.leadModel,
                effort: fusionSpec.leadEffort ?? options.reasoningEffort,
                eligibilityModel: fusionSpec.custom ? fusionSpec.leadModel : model,
                messages: options.messages,
                system: options.system,
                tools: options.tools,
                sessionSeed,
                streamText: true,
                streamReasoning: true,
                streamToolCalls: true,
```

</details>

**依据 5 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:1847-1856](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L1847-L1856)

工具调用回送

<details>
<summary>查看原文（10行）</summary>

```text
                            case 'tool-call-delta':
                                if (params.streamToolCalls)
                                    yield params.mapper ? params.mapper.remap(chunk) : chunk;
                                return;
                            case 'block-end': {
                                if (chunk.block.type === 'tool-call') {
                                    toolCalls.push(chunk.block);
                                    if (params.streamToolCalls)
                                        yield params.mapper ? params.mapper.remap(chunk) : chunk;
                                }
```

</details>

**依据 6 · 源码核查**：[dsh-llm-devin-acp/README.md:16-17](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/README.md#L16-L17)

作者说明两种工具执行方

```text
| 工具 | `native` 由 Devin agent 在工作目录里执行读取、编辑与命令。`proxy` 把工具调用交回 DSH，权限仍跟随输入框旁的 DSH 预设 |
| 引擎 | 设置里的「引擎」从下一条消息起生效。默认「ACP」（`native`，运行本机 `devin acp` 并由 Devin 执行工具，官方 Fusion 组合也在该引擎直接运行并在设置页提供快捷添加器）。「反代」（`proxy`）不启动 `devin acp`，没有安装 CLI 时仍可使用已保存 API Key 并把全部工具交回 DSH；在反代里选择自定义组合（`custom-fusion-*`）或官方 Fusion 组合时，启用插件内置**双上下文 Proxy Fusion**（Lead 旗舰规划/审校 + Sidekick 独立上下文与粘性缓存执行全部 DSH/MCP 工具）。Adaptive 不是聊天接口能直接调用的模型，需要改选具体模型 |
```

#### 缺口

- 没有跨模式工具权限和历史保真测试。
  **影响**：切换后无法承诺相同执行边界。
  **进一步探讨**：只用合成项目核对实际模式和只读调用记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么退出页面后还需检查后台活动？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

插件依赖模型和进程服务。原生进程启动、账号登录、预热、代理请求与保活各有生命周期，外部用量不能从 DSH 卡片是否显示判断。宿主卸载逻辑等待预热，运行时清除保活、轮询、登录和会话状态。关闭设置页本身没有提供这些动作完成的证据。维护者需单独核对账号、运行进程和服务端用量；失败时先查上一轮状态再重试，避免重复请求。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-devin-acp/lib/index.js:23-24](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/index.js#L23-L24)

依赖声明

```text
export const name = 'llm-devin-acp';
export const inject = ['llm', 'subprocess'];
```

**依据 2 · 源码核查**：[dsh-llm-devin-acp/lib/index.js:228-234](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/index.js#L228-L234)

卸载等待预热

```text
            disposed = true;
            // Settle the warmup first: it can still be starting the ACP process, and
            // disposing before it lands would leave that process without an owner.
            if (warmupTask !== undefined)
                await warmupTask.catch(() => undefined);
            await runtime.dispose();
        };
```

**依据 3 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2972-3000](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2972-L3000)

清理后台和会话状态

<details>
<summary>查看原文（29行）</summary>

```text
    dispose() {
        this.disposing ??= this.disposeOnce();
        return this.disposing;
    }
    async disposeOnce() {
        this.disposed = true;
        this.clearAllKeepalives();
        if (this.sweeper !== undefined) {
            clearInterval(this.sweeper);
            this.sweeper = undefined;
        }
        for (const id of [...this.logins.keys()])
            this.cancelLogin(id);
        if (this.warmingTask !== undefined)
            await this.warmingTask.catch(() => undefined);
        if (this.preflightTask !== undefined)
            await this.preflightTask.catch(() => undefined);
        if (this.metadataTask !== undefined)
            await this.metadataTask.catch(() => undefined);
        if (this.modelConfigsTask !== undefined)
            await this.modelConfigsTask.catch(() => undefined);
        await Promise.allSettled([...this.keepaliveTasks]);
        await Promise.all([...this.slots.values()].map(slot => slot.starting?.catch(() => undefined)));
        for (const conv of this.conversations.values())
            this.resetConversation(conv);
        this.conversations.clear();
        this.proxySessions.clear();
        this.fusionStates.clear();
        await Promise.all([...this.slots.values()].map(async (slot) => {
```

</details>

**依据 4 · 源码核查**：[dsh-llm-devin-acp/lib/proxy/stream.js:87-98](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/proxy/stream.js#L87-L98)

失败和取消分支

<details>
<summary>查看原文（12行）</summary>

```text
        yield { type: 'failure', failure: failureForThrown(error, input.signal) };
        return;
    }
    if (response.status !== 200) {
        yield { type: 'failure', failure: failureForHttp(response.status, response.bytes) };
        return;
    }
    const pending = { bytes: new Uint8Array() };
    try {
        for await (const chunk of response.stream ?? emptyStream()) {
            if (input.signal.aborted) {
                yield { type: 'failure', failure: failureForThrown(new Error('aborted'), input.signal) };
```

</details>

#### 缺口

- 未测登录、计费和实际释放时长。
  **影响**：无法断言卸载后支出立即停止。
  **进一步探讨**：比对卸载前后进程和账户用量。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 显示实际引擎和历史重建状态有何价值？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议观察。选项名称可能掩盖预设分流和历史重建，故可尝试在回答旁显示实际引擎、工具执行方及是否新建会话。用相同只读问题对比独立客户端、当前菜单与新增标记，统计误判执行方的比例、上下文遗漏和每次正确回答成本。若误判不降或重复请求增加则放弃。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2571-2574](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2571-L2574)

模型预设影响分流

```text
        if (this.engineMode() === 'proxy' || this.findFusionPreset(options.model) !== undefined) {
            yield* this.streamProxy(options, model);
            return;
        }
```

**依据 2 · 源码核查**：[dsh-llm-devin-acp/lib/runtime.js:2672-2678](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-devin-acp/lib/runtime.js#L2672-L2678)

重建路径

```text
        else {
            const cut = DevinRuntime.trailingInstructionIndex(messages);
            const opened = await openingPrompt(messages.slice(0, cut), messages.slice(cut), this.safeResolveImage());
            promptBlocks = opened.length > 0 ? opened : [{ type: 'text', text: '' }];
            this.resetConversation(conv);
            const result = await proc.newSession({ cwd: this.host.cwd(), mcpServers: [] }, { onUpdate: () => undefined, onPermission: request => this.onPermission(request, conv) }, current(this.config.sessionSetupTimeoutMs));
            conv.proc = proc;
```

#### 缺口

- 缺少用户决策和成本对照。
  **影响**：不能直接推荐日常接管项目。
  **进一步探讨**：先用不含私人文件的测试目录做只读对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
