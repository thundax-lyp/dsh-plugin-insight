# OpenBitFun for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun)

<!-- BEGIN META -->
[![GitHub ★ 4,756](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C756&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)
<!-- END META -->

> **功能**：在 DSH 中注册连接本机 OpenBitFun SDK Host 的委派工具，返回文本及会话标识。

> **亮点**：固定包把第二执行器接成 DSH 的模型工具，将任务输入和回执形状留在同一对话；真正执行任务的能力来自 OpenBitFun。[Q01](#research-q01)

> **主要限制**：同提交握手缺少模型与权限响应声明，取消关联字段及终态正文也未完整接入。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 同一对话的委派入口实际接到了哪里？](#detail-section-11)
  - [Q02 · 固定 Host 能否完成初始化并建立会话？](#detail-section-12)
  - [Q03 · 继续、终止和退出各有什么可核查的状态？](#detail-section-13)
  - [Q04 · 完成状态能否保证回执文本与拒绝原因完整？](#detail-section-14)
  - [Q05 · 什么证据足以从人工交接切换为桥接？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同机使用 OpenBitFun 与 DSH 的人，希望把一项有明确工作目录的短任务交给另一个执行器，再把回执留在当前对话。

继续使用已正常工作的 OpenBitFun 客户端，人工把任务和可查回执往返带到 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 调用 OpenBitFun | 在 DSH 发出一轮委派 | 本机 Host、模型和对齐协议；固定配对启动失败 |
| 保留会话和查询标识 | 延续对话并核对回执来源 | 同连接会话；未补齐终态正文与取消身份 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具和提示服务 | 必需 | 注册调用与提示 | 对话中无桥接入口 |
| 匹配协议的本机 SDK Host 及模型配置 | 必需 | 初始化和执行任务 | 固定配对初始化失败 |
| 可核对的本机工作目录 | 执行前必需 | 确认操作范围 | 路径无效则抛错，远端行为未核实 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 挂载 | 管理员检查组合是否装入工具 | 模型可发现工具 |
| 配对 | 管理员核对双方版本并确认初始化 | 握手拒绝即停止 |
| 结果 | 操作者核对状态、正文与任务身份 | 正文不一致或停止未确认就退回客户端 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机 SDK Host 和可用模型环境 | 配对版本并确认握手 | 首次配置与编译耗时未知 |
| 持续 | 进程与模型调用资源 | 跟踪接口版本和结果身份 | 模型计费与成功任务用量未知 |
| 失败与退出 | 可能保留执行占用 | 核对子进程、停止回执与工作目录 | 实际回收和工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 委派入口 | 工具与提示实际挂入 | 匹配配对的实际使用效果 |
| 结果传递 | 固定字段映射与流式累计 | 完整正文返回及丢失频率 |
| 主动终止 | 实现发送请求的分支 | 真正终止与残留进程状态 |

> **思考**：同提交握手缺少模型与权限响应声明，取消关联字段及终态正文也未完整接入。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：固定包把第二执行器接成 DSH 的模型工具，将任务输入和回执形状留在同一对话；真正执行任务的能力来自 OpenBitFun。[Q01](#research-q01)

工具把协议客户端与能力注册分开，便于单独定位问题。跨进程生命期、终态正文和任务身份应由明确契约联验。

<a id="detail-section-5"></a>

### 1.4 主要限制

同提交握手缺少模型与权限响应声明，取消关联字段及终态正文也未完整接入。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先保留现有的人工交接；等到配对版本能核验初始化、正文和终止，在无持久写入的工作目录做同题对照。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认挂载成立，以及同提交协议在会话建立前存在结构性冲突。配对发布的可用性与实际退出状态待验证。

- 已检查：作者 README、包清单、源码路径 extensions/dsh-openbitfun/package.json、extensions/dsh-openbitfun/cordis.patch.yml、extensions/dsh-openbitfun/lib/index.js、src/crates/interfaces/sdk-host/src/protocol.rs、src/crates/interfaces/sdk-host/src/host.rs、extensions/dsh-openbitfun/test/smoke.mjs、extensions/dsh-openbitfun/README.md 及固定范围 inventory；组件：extensions/dsh-openbitfun。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包、同仓 Rust SDK Host 的必要接口路径和未执行的冒烟脚本。目标环境、模型效果和真实停止未核验。
- 下一步：对同一短任务比对双端状态和原标识，使用空工作目录核查停止回执与进程退出，对照人工交接。

**分析版本**

- **仓库**：[openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun)
- **版本号**：0.1.0（[固定提交 ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

两端共享的验收夹具可望在交付前发现握手、正文和退出字段漂移，其价值要与人工交接比较。[Q05](#research-q05)

对同一短任务比对双端状态和原标识，使用空工作目录核查停止回执与进程退出，对照人工交接。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 661 | 569 | 48 | — |
| .md | source | 1 | 91 | — | — | 508 |
| .mjs | test | 1 | 173 | 151 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 116](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=116&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 71](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=71&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 52](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=52&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定的 DSH 桥接与同提交 SDK Host 能否让同机使用者完成可回读、可停止的委派任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一对话的委派入口实际接到了哪里？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经清单和补丁挂入 Profile 后，JS 的 apply 使用注入的 tools 和 systemPrompt 服务将 openbitfun_run 加入当前对话。使用者是已经在同一台机器使用两个客户端的人，其任务是把一个受限工作目录内的短子任务交给第二执行器，再把目标、结果和会话标识留在同一段对话。直接打开独立客户端也能做这个任务，代价在于手动带过去任务说明并复制回来回执。

桥接会解析工作目录，取得按二进制区分的长寿命客户端，再发送会话创建或查询请求。它给 DSH 返回状态、文本、session_id、query_id 和 turn_id，工具负责协议转译；实际模型选择和任务执行发生在 OpenBitFun 进程内。该可追踪入口属于已实现的接线，结果的可用性受 Q02 的握手和 Q04 的正文接收条件约束。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/package.json:4-22](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/package.json#L4-L22)

包导出和实际补丁均纳入分发。

<details>
<summary>查看原文（19行）</summary>

```text
  "description": "DeepSeek Harness plugin bundle exposing the OpenBitFun Agent SDK Host as dsh tools",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "files": [
    "lib/index.js",
    "cordis.patch.yml",
    "README.md"
  ],
  "license": "MIT",
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/cordis.patch.yml:10-12](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/cordis.patch.yml#L10-L12)

Profile 装入组件导出。

```text
- insert:
    - id: openbitfun
      name: 'dsh-openbitfun'
```

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:539-563](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L539-L563)

工具接收任务和路径并走真实执行器。

<details>
<summary>查看原文（25行）</summary>

```text
  const openbitfunRunTool = {
    name: 'openbitfun_run',
    description:
      'Delegate a task to the OpenBitFun agent runtime: OpenBitFun executes the prompt in a workspace with its own ' +
      'agent loop and tools, then returns its final text answer. The result includes a session_id; pass it in a ' +
      'later call to continue the same OpenBitFun conversation. OpenBitFun interactive permission prompts are auto-rejected ' +
      'by the SDK host, so use this for tasks that do not require interactive approval.',
    parameters: RUN_TOOL_PARAMETERS,
    output: {
      schema: RUN_TOOL_OUTPUT_SCHEMA,
      render: renderRunOutput,
    },
    timeoutMs: options.queryTimeoutMs,
    isConcurrencySafe: () => false,
    async execute(args, exec) {
      if (!isNonEmptyString(args.prompt)) throw new Error('prompt must be a non-empty string');
      const prompt = args.prompt.trim();
      const sessionCwd = exec?.agent?.session?.header?.cwd;
      let cwd = isNonEmptyString(args.cwd) ? args.cwd : sessionCwd;
      if (!isNonEmptyString(cwd)) cwd = process.cwd();
      if (!path.isAbsolute(cwd)) throw new Error(`cwd must be an absolute path, got "${cwd}"`);

      const client = ensureClient(cwd);
      const key = sessionKeyFor(exec, cwd);

```

</details>

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-625](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L616-L625)

给调用者映射固定结果字段。

<details>
<summary>查看原文（10行）</summary>

```text
      try {
        const outcome = await started.result;
        if (signal instanceof AbortSignal && signal.aborted) throw abortError();
        return {
          status: outcome.status,
          text: outcome.text,
          session_id: started.sessionId,
          query_id: started.queryId,
          turn_id: started.turnId,
          ...(outcome.error !== undefined ? { error: outcome.error } : {}),
```

</details>

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:643-654](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L643-L654)

工具与提示实际注册。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.tools.register(openbitfunRunTool);

  ctx.systemPrompt.section({
    name: 'tool:openbitfun',
    order: 200,
    text:
      'Use the openbitfun_run tool to delegate a task to the OpenBitFun agent runtime when the user asks to use OpenBitFun, ' +
      'or when handing a whole subtask to OpenBitFun is appropriate. OpenBitFun runs the prompt autonomously in the ' +
      'workspace and returns its final text answer; pass the returned session_id back to continue that OpenBitFun ' +
      'conversation across calls. Do not use it for tasks that need interactive permission approval, because the ' +
      'SDK host auto-rejects OpenBitFun permission prompts.',
  });
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 固定 Host 能否完成初始化并建立会话？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

这对同提交接口在会话建立之前就不兼容。JS 发出 initialize，只带协议版本、客户端身份和 serverNotifications。Rust 的 InitializeParams 需要顶层 model；ClientCapabilities 还必需 permissionResponses。Host 在 handle_initialize 开头按有约束的类型反序列化，失败就返回。读取该请求路径可排除仅靠找到可执行文件、协议号相同或已有本机模型配置就能完成握手的说法。

工具的 args.model 写入后续 session/create，不能补时序更早的初始化。Rust 侧创建会话从已初始化状态读取配置中的模型身份。JS 捕获握手异常时执行 kill 并将异常交给调用者，该分支没有等待进程退出的确认。附带冒烟脚本的请求也缺所需字段，其存在只能证明作者有验收意图，不能证明运行通过。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:201-225](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L201-L225)

实际初始化字段及失败回收。

<details>
<summary>查看原文（25行）</summary>

```text
    });

    try {
      const result = await Promise.race([
        this.#requestRaw(
          'initialize',
          {
            protocolVersion: PROTOCOL_VERSION,
            clientInfo: { name: 'dsh-openbitfun', version: VERSION },
            capabilities: { serverNotifications: true },
          },
          BOOT_REQUEST_TIMEOUT_MS,
        ),
        exitDeferred.promise,
        spawnErrorDeferred.promise,
      ]);
      booted = true;
      return result;
    } catch (error) {
      try {
        child.kill();
      } catch {
        // process already gone
      }
      throw error;
```

</details>

**依据 2 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:181-189](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L181-L189)

Host 初始化顶层 model 为必需。

```text
#[derive(Clone, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "ts", derive(ts_rs::TS), ts(export))]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct InitializeParams {
    pub protocol_version: u32,
    pub client_info: ClientInfo,
    pub capabilities: ClientCapabilities,
    pub model: TemporaryModelConfig,
}
```

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:221-227](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L221-L227)

通知和权限响应标志都为必需。

```text
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "ts", derive(ts_rs::TS), ts(export))]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct ClientCapabilities {
    pub server_notifications: bool,
    pub permission_responses: bool,
}
```

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:892-898](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L892-L898)

初始化先解析，请求不匹配则退出处理。

```text
    async fn handle_initialize(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<InitializeParams>(&request, ErrorStage::Initialize)
            .await
        else {
            return;
        };
```

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:575-584](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L575-L584)

工具的模型参数走后续会话创建。

<details>
<summary>查看原文（10行）</summary>

```text
      const createSession = async () => {
        const createParams = { cwd };
        if (isNonEmptyString(args.agent)) createParams.agent = args.agent;
        if (isNonEmptyString(args.model)) createParams.model = args.model;
        const created = await client.request('session/create', createParams);
        if (typeof created?.sessionId !== 'string' || created.sessionId === '') {
          throw new HostError('OpenBitFun SDK Host returned an invalid session/create response', 'PROTOCOL');
        }
        sessions.set(key, { sessionId: created.sessionId, client, lastUsed: Date.now() });
        evictSessions();
```

</details>

**依据 6 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1038-1059](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L1038-L1059)

会话从已初始化状态取模型身份。

<details>
<summary>查看原文（22行）</summary>

```text
        let workspace_path = params.cwd.unwrap_or_else(|| self.inner.default_cwd.clone());
        let model_id = self.inner.state.lock().await.model_id.clone();
        let result = self
            .create_leased_session(
                AgentSessionCreateRequest {
                    session_name: params
                        .session_name
                        .unwrap_or_else(|| DEFAULT_SESSION_NAME.to_string()),
                    agent_type: params.agent.unwrap_or_else(|| DEFAULT_AGENT.to_string()),
                    agent_route_key: None,
                    workspace_path: Some(workspace_path.clone()),
                    project_workspace_path: None,
                    execution_target: None,
                    workspace_id: None,
                    remote_connection_id: None,
                    remote_ssh_host: None,
                    model_id,
                    metadata: serde_json::Map::new(),
                },
                workspace_path,
                session_budget,
                SessionLifetime::Durable,
```

</details>

**依据 7 · 源码核查**：[extensions/dsh-openbitfun/test/smoke.mjs:130-140](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/test/smoke.mjs#L130-L140)

冒烟文件同样缺相应字段，未执行。

<details>
<summary>查看原文（11行）</summary>

```text
try {
  const init = await request('initialize', {
    protocolVersion: 1,
    clientInfo: { name: 'dsh-openbitfun-smoke', version: '0.1.0' },
    capabilities: { serverNotifications: true },
  });
  console.log(`initialized: protocol ${init.protocolVersion}, runtime ${init.runtimeVersion}`);

  const created = await request('session/create', { sessionName: 'dsh-openbitfun smoke', cwd: PACKAGE_ROOT });
  console.log(`session created: ${created.sessionId} (${created.agent})`);

```

</details>

#### 缺口

- 未核查是否另有已经对齐的发布配对。
  **影响**：可能改变未来试用判断，当前固定配对仍有明确结构冲突。
  **进一步探讨**：用带完整版本标识的发行对，在隔离空目录观察初始化响应和首次结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 继续、终止和退出各有什么可核查的状态？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

桥接优先以 DSH 会话头的 ID 管理隐式会话，没有 ID 才按 cwd 归并。会话表淘汰最久未使用记录并尽力关闭对应进程内会话。隐式映射收到指定的会话失效错误才新建并重试一次，用户显式传入旧 session_id 不走这条重建分支。这个恢复动作恢复再次请求的机会，不恢复已丢失的历史上下文。

中止监听在 query/start 已返回后才接入。中止处理只把 queryId 交给 Host，忽略调用错误；固定 Host 的参数类型还要求 session、turn 和 operation 三类标识，随后核对所有租约身份。前端工具返回 AbortError 或页面离开均不能当成查询终止回执。卸载会向当前子进程请求 shutdown，等待有限时间后发出 kill，但此处看不到确认所有执行状态终结或撤销工作目录已发生修改的步骤。管理者若要核验彻底退出，需要拿到与原任务身份匹配的终态，并单独检查子进程和工作区状态。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:517-536](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L517-L536)

隐式会话键和按时间淘汰。

<details>
<summary>查看原文（20行）</summary>

```text
  function sessionKeyFor(exec, cwd) {
    const id = exec?.agent?.session?.header?.id;
    return typeof id === 'string' && id !== '' ? id : `cwd:${cwd}`;
  }

  function evictSessions() {
    while (sessions.size > options.maxSessions) {
      let oldestKey;
      let oldestAt = Infinity;
      for (const [key, entry] of sessions) {
        if (entry.lastUsed < oldestAt) {
          oldestAt = entry.lastUsed;
          oldestKey = key;
        }
      }
      if (oldestKey === undefined) break;
      const entry = sessions.get(oldestKey);
      sessions.delete(oldestKey);
      if (entry !== undefined) void entry.client.closeSession(entry.sessionId);
    }
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:564-599](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L564-L599)

显式会话不走隐式过期重试。

<details>
<summary>查看原文（36行）</summary>

```text
      let sessionId = isNonEmptyString(args.session_id) ? args.session_id : undefined;
      let mapped = false;
      if (sessionId === undefined) {
        const existing = sessions.get(key);
        if (existing !== undefined) {
          sessionId = existing.sessionId;
          existing.lastUsed = Date.now();
          mapped = true;
        }
      }

      const createSession = async () => {
        const createParams = { cwd };
        if (isNonEmptyString(args.agent)) createParams.agent = args.agent;
        if (isNonEmptyString(args.model)) createParams.model = args.model;
        const created = await client.request('session/create', createParams);
        if (typeof created?.sessionId !== 'string' || created.sessionId === '') {
          throw new HostError('OpenBitFun SDK Host returned an invalid session/create response', 'PROTOCOL');
        }
        sessions.set(key, { sessionId: created.sessionId, client, lastUsed: Date.now() });
        evictSessions();
        return created.sessionId;
      };

      if (sessionId === undefined) sessionId = await createSession();

      let started;
      try {
        started = await client.startQuery({ prompt, sessionId });
      } catch (error) {
        if (!mapped || !isStaleSessionError(error)) throw error;
        // The host connection restarted (or evicted this session); drop the
        // stale mapping and retry once with a fresh OpenBitFun session.
        sessions.delete(key);
        sessionId = await createSession();
        started = await client.startQuery({ prompt, sessionId });
```

</details>

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:602-629](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L602-L629)

中止监听发生在查询启动后。

<details>
<summary>查看原文（28行）</summary>

```text
      const signal = exec?.signal;
      const onAbort = () => {
        void client.cancelQuery(started.queryId);
      };
      let removeAbort = () => {};
      if (signal instanceof AbortSignal) {
        if (signal.aborted) {
          onAbort();
          throw abortError();
        }
        signal.addEventListener('abort', onAbort, { once: true });
        removeAbort = () => signal.removeEventListener('abort', onAbort);
      }

      try {
        const outcome = await started.result;
        if (signal instanceof AbortSignal && signal.aborted) throw abortError();
        return {
          status: outcome.status,
          text: outcome.text,
          session_id: started.sessionId,
          query_id: started.queryId,
          turn_id: started.turnId,
          ...(outcome.error !== undefined ? { error: outcome.error } : {}),
        };
      } finally {
        removeAbort();
      }
```

</details>

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:371-376](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L371-L376)

仅发送 queryId 并吞掉取消请求错误。

```text
  async cancelQuery(queryId) {
    try {
      await this.request('query/cancel', { queryId });
    } catch {
      // best effort; the query/result notification settles the turn either way
    }
```

**依据 5 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:502-520](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L502-L520)

Host 要求四类身份，取消返回 requested 标志。

<details>
<summary>查看原文（19行）</summary>

```text
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "ts", derive(ts_rs::TS), ts(export))]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct QueryCancelParams {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "ts", derive(ts_rs::TS), ts(export))]
#[serde(rename_all = "camelCase")]
pub struct QueryCancelResult {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
    pub requested: bool,
```

</details>

**依据 6 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1716-1753](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L1716-L1753)

Host 反序列化之后校验租约。

<details>
<summary>查看原文（38行）</summary>

```text
    async fn handle_query_cancel(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<QueryCancelParams>(&request, ErrorStage::Query)
            .await
        else {
            return;
        };
        let lease = self
            .inner
            .state
            .lock()
            .await
            .queries
            .get(&params.query_id)
            .cloned();
        let Some(lease) = lease else {
            self.send_success(
                request.id.clone(),
                QueryCancelResult {
                    query_id: params.query_id,
                    session_id: params.session_id,
                    turn_id: params.turn_id,
                    operation_id: params.operation_id,
                    requested: false,
                },
            )
            .await;
            return;
        };
        if lease.session_id != params.session_id
            || lease.turn_id != params.turn_id
            || lease.operation_id != params.operation_id
        {
            self.send_invalid_params(
                request.id.clone(),
                ErrorStage::Query,
                "Query cancellation identity does not match the accepted Query",
            )
```

</details>

**依据 7 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:387-401](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L387-L401)

卸载关停为有界等待加终止信号。

<details>
<summary>查看原文（15行）</summary>

```text
  async dispose() {
    this.disposed = true;
    const child = this.child;
    if (child === null || child.exitCode !== null) return;
    try {
      await Promise.race([this.#requestRaw('shutdown', {}).catch(() => undefined), sleep(SHUTDOWN_GRACE_MS)]);
    } catch {
      // fall through to kill
    }
    try {
      child.kill();
    } catch {
      // process already gone
    }
  }
```

</details>

#### 缺口

- 宿主停止工具后独立任务和子进程的实测退出状态未知。
  **影响**：会影响是否允许持续任务或需要确认的工作区操作。
  **进一步探讨**：对齐版本后做一次带拒绝与停止的无副作用短任务，分别核对终态和进程。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 完成状态能否保证回执文本与拒绝原因完整？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

即使另一个兼容配对进入 query/result，各方对结果的处理也不能保证 DSH 有完整正文。Host 的终态携带 output.text、structured、usage 和错误。JS 的通知只以 queryId 分流，把终态的 status、error 交给监听者。工具输出的 text 来自单独累计的 assistant_text_delta，通知传入了 sequence，监听者未用其发现缺失。流式消息少发或未被对应监听捕获时，终态正文不能补回遗漏。

权限行为同样依赖初始化合同。Rust 的权限转发遇到 permission_responses 为假会拒绝并结束查询，返回 ActionRequired。桥接文档把用途收窄到无交互任务，也没有提供给用户继续审批的流程。对使用者而言，应比较 Host 终态正文与工具显示文本，并检查权限不满足时的结束原因；状态已完成本身不表示结果完整。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:305-316](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L305-L316)

JS 终态派发只交接状态与错误。

<details>
<summary>查看原文（12行）</summary>

```text
  #dispatchNotification(message) {
    const params = typeof message.params === 'object' && message.params !== null ? message.params : {};
    if (message.method === 'query/event') {
      const query = this.queries.get(params.queryId);
      if (query !== undefined) query.onEvent(params.event, params.sequence);
    } else if (message.method === 'query/result') {
      const query = this.queries.get(params.queryId);
      if (query !== undefined) {
        this.queries.delete(params.queryId);
        query.onTerminal(params.status, params.error);
      }
    }
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:329-366](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L329-L366)

结果文本来自增量累计，序号未用于完整性核查。

<details>
<summary>查看原文（38行）</summary>

```text
  async startQuery(params) {
    const started = await this.request('query/start', params);
    if (typeof started?.queryId !== 'string' || typeof started?.sessionId !== 'string') {
      throw new HostError('OpenBitFun SDK Host returned an invalid query/start response', 'PROTOCOL');
    }
    const terminal = deferred();
    let settled = false;
    let text = '';
    const settle = (outcome) => {
      if (settled) return;
      settled = true;
      this.queries.delete(started.queryId);
      terminal.resolve(outcome);
    };
    this.queries.set(started.queryId, {
      onEvent: (event) => {
        if (
          event !== null &&
          typeof event === 'object' &&
          event.type === 'assistant_text_delta' &&
          typeof event.text === 'string'
        ) {
          text += event.text;
        }
      },
      onTerminal: (status, error) => {
        settle({
          status: typeof status === 'string' ? status : 'failed',
          text,
          error:
            error !== null && typeof error === 'object' && typeof error.message === 'string'
              ? error.message
              : undefined,
        });
      },
      onLost: (hostError) => {
        settle({ status: 'failed', text, error: hostError.message });
      },
```

</details>

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:2772-2786](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L2772-L2786)

Host 终态含正文、结构化值与用量。

<details>
<summary>查看原文（15行）</summary>

```text
        self.send_notification(
            NOTIFICATION_QUERY_RESULT,
            QueryResultParams {
                query_id: lease.query_id.clone(),
                session_id: lease.session_id.clone(),
                turn_id: lease.turn_id.clone(),
                operation_id: lease.operation_id.clone(),
                status,
                output: QueryOutput {
                    text: output_text,
                    structured,
                },
                usage,
                error,
            },
```

</details>

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:2892-2915](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L2892-L2915)

无权限回调时结束任务并形成 ActionRequired。

<details>
<summary>查看原文（24行）</summary>

```text
        self.cancel_and_finish(
            lease,
            QueryResultError::new(
                ErrorCode::ActionRequired,
                false,
                None,
                &lease.query_id,
                "Permission approval is required but permission callbacks are unavailable",
            ),
            true,
        )
        .await;
    }

    async fn forward_permission_request(
        &self,
        lease: &Arc<QueryLease>,
        request: &PermissionRequest,
        sequence: &mut u64,
    ) -> bool {
        if !self.inner.state.lock().await.permission_responses {
            self.reject_permission_and_finish(lease, request).await;
            return false;
        }
```

</details>

**依据 5 · 作者声明**：[extensions/dsh-openbitfun/README.md:78-91](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/README.md#L78-L91)

作者说明适用边界及协议候选状态。

<details>
<summary>查看原文（14行）</summary>

```text
## Current limitations (v1)

- **Local scenario only.** The OpenBitFun session workspace is the dsh session cwd
  on the same machine; remote-workspace and peer-device paths are not exercised.
- **Interactive permissions are auto-rejected** by the current SDK Host
  candidate (`AutoApproveAsk = false`), so a OpenBitFun turn that needs an approval
  fails; use `openbitfun_run` for non-interactive subtasks.
- **Transient sessions.** OpenBitFun sessions live only as long as the host
  connection; a dsh restart starts fresh OpenBitFun conversations. Session cleanup
  removes runtime stores, snapshots, and terminal bindings only — it never
  deletes the workspace directory.
- The SDK Host protocol is OpenBitFun's internal candidate (`stability:
  not_delivered`), so this bridge tracks the local OpenBitFun build rather than a
  frozen external API.
```

</details>

#### 缺口

- 没有匹配二进制的短任务输出对照。
  **影响**：无法测得正文缺失或显示异常从而影响验收的频度。
  **进一步探讨**：比对流式增量组装、Host 终态和工具回显。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么证据足以从人工交接切换为桥接？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

同机用户当前可以继续在现有 OpenBitFun 客户端完成一个边界清楚的本机任务，再把可查回执贴回 DSH。桥接区分配置的 SDK Host、环境、当前目录祖先和 PATH 等定位方式，仍要维持一套可以协商的 SDK Host 和宿主版本。当前已查到初始化字段冲突、取消身份不齐及终态正文未接入，足以判定在这对固定版本上使用桥接不会兑现省去复制的收益。安装准备会消耗工程工时和运行资源，持续使用需要模型调用和兼容跟踪，退出需检查进程、回执和可能发生的工作区修改，当前无法定量。

可检验的假设是把双方初始化、查询结果和取消的身份结构固化为共同验收夹具，配对发布或启动时自检，由此提前暴露兼容漂移。现有桥接没有提供这套跨端验收。对齐版本后，在无私密数据且没有持久写入的目录执行同一短任务，比较独立客户端加人工交接与桥接两种方式；比较完整文本、同一标识、主动中止后的 Host 终态、无残留执行和维护工时。任一关失败或同样的合格结果无法减少人工与失败返工，就保留手工方式。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:85-124](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L85-L124)

定位本地可执行文件的实际优先级。

<details>
<summary>查看原文（40行）</summary>

```text
function resolveHostPath(config, cwd) {
  const candidates = [];
  const configured = isNonEmptyString(config?.hostPath) ? config.hostPath : undefined;
  const fromEnv = isNonEmptyString(process.env.OPENBITFUN_SDK_HOST) ? process.env.OPENBITFUN_SDK_HOST : undefined;
  for (const candidate of [configured, fromEnv]) {
    if (candidate === undefined) continue;
    if (isPathLike(candidate)) {
      candidates.push(candidate);
    } else {
      const found = findOnPath(candidate);
      if (found !== null) candidates.push(found);
      candidates.push(candidate); // keep as a last-resort spawn spec
    }
  }
  let dir = path.resolve(cwd);
  for (;;) {
    candidates.push(path.join(dir, 'target', 'debug', HOST_BINARY_BASE));
    candidates.push(path.join(dir, 'target', 'release', HOST_BINARY_BASE));
    const parent = path.dirname(dir);
    if (parent === dir) break;
    dir = parent;
  }
  candidates.push(HOST_BINARY_BASE);

  const tried = new Set();
  for (const candidate of candidates) {
    if (tried.has(candidate)) continue;
    tried.add(candidate);
    if (isPathLike(candidate)) {
      try {
        if (existsSync(candidate) && statSync(candidate).isFile()) return { spawnSpec: candidate };
      } catch {
        // fall through
      }
      continue;
    }
    const found = findOnPath(candidate);
    if (found !== null) return { spawnSpec: found };
  }
  return null;
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:201-225](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L201-L225)

新版配对必须通过并可观察的第一关。

<details>
<summary>查看原文（25行）</summary>

```text
    });

    try {
      const result = await Promise.race([
        this.#requestRaw(
          'initialize',
          {
            protocolVersion: PROTOCOL_VERSION,
            clientInfo: { name: 'dsh-openbitfun', version: VERSION },
            capabilities: { serverNotifications: true },
          },
          BOOT_REQUEST_TIMEOUT_MS,
        ),
        exitDeferred.promise,
        spawnErrorDeferred.promise,
      ]);
      booted = true;
      return result;
    } catch (error) {
      try {
        child.kill();
      } catch {
        // process already gone
      }
      throw error;
```

</details>

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:502-520](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L502-L520)

停止验收需要完整身份和 requested 状态。

<details>
<summary>查看原文（19行）</summary>

```text
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "ts", derive(ts_rs::TS), ts(export))]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct QueryCancelParams {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "ts", derive(ts_rs::TS), ts(export))]
#[serde(rename_all = "camelCase")]
pub struct QueryCancelResult {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
    pub requested: bool,
```

</details>

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:2772-2786](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L2772-L2786)

可用 Host 终态输出作为正文对照。

<details>
<summary>查看原文（15行）</summary>

```text
        self.send_notification(
            NOTIFICATION_QUERY_RESULT,
            QueryResultParams {
                query_id: lease.query_id.clone(),
                session_id: lease.session_id.clone(),
                turn_id: lease.turn_id.clone(),
                operation_id: lease.operation_id.clone(),
                status,
                output: QueryOutput {
                    text: output_text,
                    structured,
                },
                usage,
                error,
            },
```

</details>

**依据 5 · 作者声明**：[extensions/dsh-openbitfun/README.md:37-55](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/README.md#L37-L55)

作者说明构建与安装前置。

<details>
<summary>查看原文（19行）</summary>

````text
```bash
cargo build -p openbitfun-sdk-host-app
# binary: target/debug/openbitfun-sdk-host[.exe]
```

The SDK Host reuses the OpenBitFun user config (provider/model) of the local
machine, so a configured OpenBitFun installation makes `openbitfun_run` work out of the
box.

## Install into a dsh profile

```bash
dsh plugin --profile web add /absolute/path/to/extensions/dsh-openbitfun
dsh plugin --profile headless add /absolute/path/to/extensions/dsh-openbitfun
```

`dsh plugin` installs the package into the profile and, because this package
declares `dsh.bundle.patch`, appends `dsh-openbitfun` to the profile's bundle stack.
Restart the profile for the change to take effect.
````

</details>

#### 缺口

- 缺少同任务对照工时、模型成本和恢复工时。
  **影响**：无法估算能否在版本兼容后的重复任务中回本。
  **进一步探讨**：测量同一任务的配置、成功交付、取消、恢复和退出分别用了多少时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
