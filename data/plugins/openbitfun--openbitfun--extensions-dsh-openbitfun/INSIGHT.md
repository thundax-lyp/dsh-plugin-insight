# OpenBitFun for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun)

<!-- BEGIN META -->
[![GitHub ★ 4,716](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C716&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)
<!-- END META -->

> **功能**：在 DSH 中注册连接本机 OpenBitFun SDK Host 的委派工具，设计上返回会话和查询结果。

> **亮点**：工具注册及会话回执能为跨运行时委派提供一致入口。当前证据限于接线，查询与回执还依赖同版协议握手。[Q01](#research-q01)

> **主要限制**：桥接没有在初始化请求提供 Host 必填的模型配置。取消请求还缺关联字段，且客户端忽略取消错误。会话中止需要回读实际终态，不能只看前端的结束提示。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 当前 Profile 能确认哪一段委派链及返回物？](#detail-section-11)
  - [Q02 · 实际固定子进程为什么无法通过首次握手？](#detail-section-12)
  - [Q03 · 会话复用与中止对恢复有什么帮助，什么证据才确认退出？](#detail-section-13)
  - [Q04 · 哪些门槛变化才值得替代直接使用客户端？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 OpenBitFun 本机环境的 DSH 使用者，想从原对话委派一个边界清楚的任务并带回结果。

直接使用已验证可用的 OpenBitFun 客户端，完成后人工把结果带回 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 任务委派入口 | 从 DSH 发起另一个运行时的任务 | 需兼容 SDK Host，当前固定组合握手失败 |
| 会话结果映射 | 关联文本和会话、查询、运行身份 | 依赖真实服务回执 |
| 取消信号传递 | 把宿主中止通知转发给后台 | 存在同版字段不匹配，停止需独立确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具和提示服务 | 必需 | 注册委派工具与使用说明 | 无法在对话发现 |
| 兼容的 SDK Host | 必需 | 启动独立运行时 | 固定协议无法完成初始化 |
| 受控本机工作区 | 试验必需 | 缩小执行与退出后影响 | 结果或停止难以归因 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 挂载 | 管理员检查 Profile 组合 | 工具可见并不说明握手成功 |
| 握手 | 匹配的 SDK Host 调用 | 应看到有效初始化响应，失败时退出 |
| 验收 | 操作者用短任务核查回执及停止 | 需要结果身份、独立取消终态和进程状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机 SDK Host 构建和兼容模型配置 | 确认两端版本，记录握手 | 缺少预算和耗时实测 |
| 持续 | 子进程与模型调用占用 | 跟随运行协议更新 | 模型费用和工作负载未知 |
| 故障及退出 | 失败进程可能需回收 | 确认退出及清理状态，退回独立客户端 | 卸载不撤销已发生的本机操作 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 通过会话派工 | 宿主注册工具与预期结果字段 | 同版 Host 无完整初始化条件 |
| 恢复与停止 | 本地会话映射和主动尝试取消 | 真实终止及残留进程 |
| 人工交接 | 设计可把文本带回同一对话 | 没有相同任务时长和返工基线 |

> **思考**：桥接没有在初始化请求提供 Host 必填的模型配置。取消请求还缺关联字段，且客户端忽略取消错误。会话中止需要回读实际终态，不能只看前端的结束提示。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：工具注册及会话回执能为跨运行时委派提供一致入口。当前证据限于接线，查询与回执还依赖同版协议握手。[Q01](#research-q01)

将工具注册、SDK Host 生命周期和会话管理彼此分开，适合分别回归。固定客户端与 Host 类型漂移表明应把真实合同校验放进联合发布门槛。

<a id="detail-section-5"></a>

### 1.4 主要限制

桥接没有在初始化请求提供 Host 必填的模型配置。取消请求还缺关联字段，且客户端忽略取消错误。会话中止需要回读实际终态，不能只看前端的结束提示。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

继续使用已验证可用的独立客户端。等固定的两端共同通过握手与取消契约，再用临时目录做结果可回读的最小任务确认。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认 Profile 接线和固定两端协议不匹配。共同合同的实测效果与退出行为需要匹配版本的实际验收。

- 已检查：作者 README、包清单、源码路径 extensions/dsh-openbitfun/cordis.patch.yml、extensions/dsh-openbitfun/lib/index.js、extensions/dsh-openbitfun/package.json、extensions/dsh-openbitfun/test/smoke.mjs、src/crates/interfaces/sdk-host/src/host.rs、src/crates/interfaces/sdk-host/src/protocol.rs 及固定范围 inventory；组件：extensions/dsh-openbitfun。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交的子包入口与安装清单、Rust Host 的初始化与停止合同，以及同版冒烟脚本。未执行插件、Rust Host 或测试。
- 下一步：待双方接口合同对齐后验证结局和退出：在临时目录检查首次回执、会话续用、取消终态和实际进程退出。

**分析版本**

- **仓库**：[openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun)
- **版本号**：0.1.0（[固定提交 ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

两端共用协议合同并联验握手、结果与取消回执，可能更早拦截版本漂移。验证采用同一任务和失败注入，比对工时与误判。[Q04](#research-q04)

待双方接口合同对齐后验证结局和退出：在临时目录检查首次回执、会话续用、取消终态和实际进程退出。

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

Issue 活跃度数据暂未获取（查询日期：2026-12-08），可前往 [GitHub Issues](https://github.com/openBitFun/OpenBitFun/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定 OpenBitFun DSH 桥接能否在 DSH 收到可信的委派结果与退出确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 当前 Profile 能确认哪一段委派链及返回物？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在 DSH 写任务说明、另用 OpenBitFun 做本机工作的用户，需要把任务交给第二执行器并带回能验收的文本和会话标识。固定版本的清单把已发布的 JavaScript 接进 Profile，实际用宿主工具服务注册 openbitfun_run，并在提示里说明代办语义。执行时读取任务和工作目录，交给 SDK Host 子进程，预期把文本增量累计到终态并返回会话、查询、运行标识。

相较另开 OpenBitFun 客户端复制请求、等待、复制回执，这样组合能保留同一历史里的工具请求和返回结果。插件的贡献是工具接口、进程连接、结果转译和会话映射。OpenBitFun 的执行器和模型由子进程提供。源码能证明工具接线以及预期回执处理，不能证明当前组合收到回执，实际缺口在握手协议。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/package.json:6-21](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/package.json#L6-L21)

分发入口和补丁声明。

<details>
<summary>查看原文（16行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/cordis.patch.yml:10-12](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/cordis.patch.yml#L10-L12)

安装层把包插入 DSH 组合。

```text
- insert:
    - id: openbitfun
      name: 'dsh-openbitfun'
```

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:539-562](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L539-L562)

将工作区与任务交给客户端。

<details>
<summary>查看原文（24行）</summary>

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

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:329-367](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L329-L367)

订阅查询通知、聚合文本、接收终态。

<details>
<summary>查看原文（39行）</summary>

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
    });
```

</details>

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:643-654](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L643-L654)

工具及系统提示被真实注册。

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

#### 缺口

- 无当前版本成功回执
  **影响**：无法把设计收益写成已交付能力
  **进一步探讨**：待握手对齐后在临时目录验证回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 实际固定子进程为什么无法通过首次握手？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

同版桥接的初始化调用只发协议号、识别客户端以及通知能力。Rust Host 的 InitializeParams 把底层 model 对象定义为必填，无默认提示。Host 的首个初始化处理显式解析该类型，解析失败直接返回。可执行文件存在、能创建进程、协议版本数字一致都无法补上必填字段，因此匹配这份源码的 Host 仍会在创建会话前遭到初始化拒绝。补充工具层可选的 model 参数也作用于后续的 session/create，不会变成启动时的初始化参数。

桥接捕获握手失败后尝试终止子进程并抛出原错误。这个过程提供了主动清理动作，代码未等待和确认所有进程已回收。仓库冒烟脚本同样发不完整的初始化字段，脚本存在无法支撑已通过当前协议的结论。用户须先核对真实二进制来源与接口版本，再查能否完成一轮带回执的请求。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:201-225](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L201-L225)

实际初始化请求和失败后清理路径。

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

模型配置在 Host 初始化参数中为必填。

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

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:892-898](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L892-L898)

Host 的首个业务入口实际解析此类型。

```text
    async fn handle_initialize(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<InitializeParams>(&request, ErrorStage::Initialize)
            .await
        else {
            return;
        };
```

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:575-584](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L575-L584)

可选 model 仅用于后续创建会话。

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

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/test/smoke.mjs:130-140](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/test/smoke.mjs#L130-L140)

冒烟脚本的初始化请求也没有对应字段。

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

- 未运行固定二进制并观测清理后的进程树
  **影响**：只能确认源码不一致和清理尝试
  **进一步探讨**：等发布匹配版后以独立测试目录观察初始化回包及进程退出

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话复用与中止对恢复有什么帮助，什么证据才确认退出？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

桥接可将一次 SDK 会话映射到宿主会话；缺乏会话身份时退化为按工作目录区分。映射失效时创建一次新会话并重试，因此恢复后可能失去对话历史。用户应比较返回的会话身份，而不是预设这个动作一定恢复原上下文。

调用中止监听会发取消，桥接的取消调用仅带查询号，Host 实际解析还要求该查询的会话、轮次和操作身份。桥接会忽略取消 RPC 错误，原工具对话显示中止不能证明子进程已接到并完成取消。卸载调用会尝试 shutdown，再尝试 kill，并清空本地映射；清空缓存不等于任务副作用撤回或进程已退场。退出验收应同时看到同版服务终态与实际进程收尾。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:517-520](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L517-L520)

会话身份缺失时按目录作为本地键。

```text
  function sessionKeyFor(exec, cwd) {
    const id = exec?.agent?.session?.header?.id;
    return typeof id === 'string' && id !== '' ? id : `cwd:${cwd}`;
  }
```

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:588-629](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L588-L629)

失效映射重建和信号中止传递。

<details>
<summary>查看原文（42行）</summary>

```text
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
      }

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

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:371-376](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L371-L376)

取消只带查询身份，错误被忽略。

```text
  async cancelQuery(queryId) {
    try {
      await this.request('query/cancel', { queryId });
    } catch {
      // best effort; the query/result notification settles the turn either way
    }
```

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:502-510](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L502-L510)

固定 Host 还要求会话、轮次与操作号。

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
```

**依据 5 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1716-1722](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L1716-L1722)

Host 的取消处理实际解析参数。

```text
    async fn handle_query_cancel(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<QueryCancelParams>(&request, ErrorStage::Query)
            .await
        else {
            return;
        };
```

**依据 6 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:387-401](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L387-L401)

清理尝试顺序以及缺少确认。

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

- 无同版真实终止与进程退出记录
  **影响**：不能据聊天停止提示判断后台已停
  **进一步探讨**：发布协议对齐后用合成输入验证停止后的回执及进程状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些门槛变化才值得替代直接使用客户端？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

对同一机器上已经有运行正常 OpenBitFun 客户端的人，首选继续用原客户端处理再把可核对结果带回 DSH。当前桥接为首次初始化增加补丁和本机 Host 二进制，固定版本又有协议兼容性断点，单入口的预期价值无法覆盖排障。后续还需处理版本追踪、执行权限、失败回收以及模型费用。资料不足以计算同一合格任务的费用和人时。

值得验证的设计是用双方共享的协议契约，在发布时共同检查握手、最小结果回执与取消终态。在两端版本已对齐后再将一个不含私有数据与持久写入的短任务交给临时目录，测量启动、返回、取消和卸载。若握手或中止回执不足，回退独立客户端，并检查残留进程。若在相同结果标准下人工交接和失败返工无法减少，保留原有分工。当前只确认漏洞之外的兼容阻断和采取该对照的理由，收益尚无实证。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:201-225](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L201-L225)

启动错误会直接影响能否取得业务结果，也需要人工排查。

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

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-629](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L616-L629)

现有结构能反馈结果、运行身份以及错误，是后续回执验收的基础。

<details>
<summary>查看原文（14行）</summary>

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
        };
      } finally {
        removeAbort();
      }
```

</details>

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:502-520](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L502-L520)

取消参数和回包包含可关联的调用信息。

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

#### 缺口

- 无对齐合同后端到端对照
  **影响**：不知人工转交是否减少或故障恢复是否更可预测
  **进一步探讨**：发布匹配版后比对独立客户端与桥接的同一合格任务和取消事件

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
