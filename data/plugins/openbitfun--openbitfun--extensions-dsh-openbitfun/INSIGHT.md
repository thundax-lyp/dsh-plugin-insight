# OpenBitFun DSH 扩展

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun)

<!-- BEGIN META -->
[![GitHub ★ 4,710](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C710&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)
<!-- END META -->

> **功能**：在 DeepSeek Harness 注册调用本地 OpenBitFun SDK Host 的工具，设计上返回结果和会话标识。

> **亮点**：实际 DSH 工具将任务转入本机 SDK Host，并设计可回读的查询、轮次和会话身份。[Q01](#research-q01) [Q03](#research-q03) 这条接线的工作前提仍是两端协议匹配。

> **主要限制**：同提交实现需要的初始化 model 与取消会话及操作标识没有来自客户端请求。依赖已匹配的 Host 之前，启动和停止不能由工具本地状态推断。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 真正被挂载的子包与产品根承担什么？](#detail-section-11)
  - [Q02 · 同提交 Host 是否能接受插件握手？](#detail-section-12)
  - [Q03 · 复用按哪个工作区与会话进行？](#detail-section-13)
  - [Q04 · 取消、拒权和清理能保证什么？](#detail-section-14)
  - [Q05 · 何时有低代价、可证伪的采用路径？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时使用两套本地开发工具的人，可见 DSH 中一个调用 OpenBitFun 任务设计入口。[Q01](#research-q01)

独立切换到 OpenBitFun 可观察其运行环境和项目。该子包把提示与会话输入收进宿主工具，但存在协议差异前不能替代独立切换。[Q01](#research-q01) [Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地代理工具 | 从 DSH 提交任务 | 需要与指定 SDK Host 握手成功 |
| 会话映射 | 继续临时 OpenBitFun 会话 | 工作区和实例仍要回读 |
| 查询终止请求 | 请求外部 Host 停止 | 固定 Host 的消息字段未匹配 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具注册能力 | 需要 | 让子包工具加载 | 不提供本地桥工具 |
| 兼容的 OpenBitFun SDK Host 制品 | 需要 | 通过本地 JSON-RPC 握手 | 同提交协议启动有已知差异 |
| 可弃的已授权工作区 | 测试需要 | 约束可读与可观察范围 | 不应验证远端执行 |
| Host 实际停止回执 | 中断时需要 | 核对取消生效 | 必须另查真实 Host |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核实固定两端 | 维护者比较实际协议形状 | 同提交配置失败边界明确 |
| 检查会话 | 待协议可用后做本地只读测试 | 工作区和身份可以独立回读 |
| 确认停止 | 核对远端已经终止 | 不能仅看本地中止 |
| 退出 | 恢复原独立客户端 | 工作区产物仍可独立查阅 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 额外 SDK Host 及模型费用未知 | 检查两端协议与制品版本 | 有静态握手不匹配 |
| 持续使用 | 双运行时与模型费用未知 | 核对工作区和是否复用 | 内存映射可能失效 |
| 失败恢复 | 可能启动新的会话和进程 | 核对已停止和产生的文件 | 旧任务不一定回退 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| DSH 挂载 | 补丁和运行工具明确 | 实际 Host 握手 |
| 会话映射 | 内存键和重建路径可见 | 正常同版进展 |
| 取消 | 客户端尝试发请求 | 宿主实际停止 |

> **思考**：同提交实现需要的初始化 model 与取消会话及操作标识没有来自客户端请求。依赖已匹配的 Host 之前，启动和停止不能由工具本地状态推断。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：实际 DSH 工具将任务转入本机 SDK Host，并设计可回读的查询、轮次和会话身份。[Q01](#research-q01) [Q03](#research-q03) 这条接线的工作前提仍是两端协议匹配。

客户端映射限定容量，并对宿主进程退出、重建和超时分开报告。协议应以实际构建的 Host 要求验收，避免仅依赖工具存在。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

同提交实现需要的初始化 model 与取消会话及操作标识没有来自客户端请求。依赖已匹配的 Host 之前，启动和停止不能由工具本地状态推断。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

同提交组合先保持独立 OpenBitFun 客户端。只有核实两端握手、工作区身份和停止回执后，才在隔离工作区重新评估这条桥。[Q02](#research-q02) [Q04](#research-q04) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

准入由固定宿主工具接线支持；同提交两端协议存在可定位的源码不匹配，未执行运行测试。

- 已检查：作者 README、包清单、源码路径 extensions/dsh-openbitfun/README.md、extensions/dsh-openbitfun/package.json、extensions/dsh-openbitfun/cordis.patch.yml、extensions/dsh-openbitfun/lib/index.js、src/crates/interfaces/sdk-host/src/protocol.rs、src/crates/interfaces/sdk-host/src/host.rs、extensions/dsh-openbitfun/test/smoke.mjs 及固定范围 inventory；组件：extensions/dsh-openbitfun。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查子包和同提交 SDK Host 的接口声明及执行分支。未构建、未运行宿主、未联机。
- 下一步：对目标 Host 制品独立测试握手和请求收敛，再回读工作区与结束状态。

**分析版本**

- **仓库**：[openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun)
- **版本号**：0.1.0（[固定提交 ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证在兼容的本地 Host 中把会话实际工作区、实例代数和停止结果汇入一次回执，能否降低重建后的误归属。[Q05](#research-q05)

对目标 Host 制品独立测试握手和请求收敛，再回读工作区与结束状态。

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

[![Issue 未关闭 113](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=113&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 82](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=82&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=54&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 的子包能否连接同提交构建的 OpenBitFun SDK Host，创建或复用有明确工作区的会话，并得到可信的取消及结束回执？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 真正被挂载的子包与产品根承担什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已有 DSH 和 OpenBitFun 本地环境的开发者，可设想从当前 DSH 步骤把一个只读分析交给 OpenBitFun，在同一对话取回文本和会话身份。实际组件是扩展目录的 DSH 子包；补丁装配服务端并注册 openbitfun_run，没有独立 DSH 图形客户端。相对手动切换程序并复制提示，源码增加调用与回执的统一入口，Agent 执行仍由外部 SDK Host 承担。合格结果必须能对照本地固定 Host、工作区和完整结果。本次固定 Host 协议存在明确差异，接线不能推出调用能跑通。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/package.json:2-21](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/package.json#L2-L21)

子包版本、导出和 DSH 补丁

<details>
<summary>查看原文（20行）</summary>

```text
  "name": "dsh-openbitfun",
  "version": "0.1.0",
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
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/cordis.patch.yml:10-12](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/cordis.patch.yml#L10-L12)

真实挂载组件

```text
- insert:
    - id: openbitfun
      name: 'dsh-openbitfun'
```

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-626](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L616-L626)

成功进入返回段后包含文本及三种身份

<details>
<summary>查看原文（11行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:643-657](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L643-L657)

执行工具及宿主提示

<details>
<summary>查看原文（15行）</summary>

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

  ctx.on('dispose', () => {
    for (const client of clients.values()) void client.dispose();
```

</details>

#### 缺口

- 未看到与固定提交 Host 兼容的实际 DSH 调用回执。
  **影响**：只能判断调用设计和可见的契约，不可宣称功能可用。
  **进一步探讨**：先对版核对初始化契约，再用一条非敏感只读任务检查完整回执。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同提交 Host 是否能接受插件握手？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

插件启动选中的二进制并以换行 JSON-RPC 连接，初始化发送协议版本、客户端信息与通知能力。该同一提交内的 Rust SDK Host 对 InitializeParams 直接进行类型解析，固定结构要求 model，且该字段没有默认值；插件请求未携带 model。因而按源码，同提交直接构建的 Host 应在握手参数解析处拒绝该请求，不应假设自动继承应用内模型配置。子包中 smoke 脚本也发出相同形状的初始化请求，所以脚本存在或作者说明不能独立提供桥与当前 SDK Host 匹配的证据。环境选择的其他 Host 二进制可能来自另一构建，其可用性需要单独确认。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:161-177](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L161-L177)

子进程与 stdio 接线

<details>
<summary>查看原文（17行）</summary>

```text
  async #boot() {
    const child = spawn(this.spawnSpec, [], {
      stdio: ['pipe', 'pipe', 'pipe'],
      windowsHide: true,
    });
    this.child = child;
    this.buffer = '';
    this.stderrTail = '';
    child.stdout.setEncoding('utf8');
    child.stderr.setEncoding('utf8');
    child.stdout.on('data', (chunk) => {
      this.buffer += chunk;
      this.#drain();
    });
    child.stderr.on('data', (chunk) => {
      this.stderrTail = (this.stderrTail + chunk).slice(-MAX_STDERR_TAIL);
    });
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:203-219](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L203-L219)

初始化实际发出的请求字段

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:181-189](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L181-L189)

Host 初始化 model 字段必需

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

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:886-911](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L886-L911)

初始化走固定类型的参数解析

<details>
<summary>查看原文（26行）</summary>

```text
                })
                .await
                .map(|_| true),
        }
    }

    async fn handle_initialize(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<InitializeParams>(&request, ErrorStage::Initialize)
            .await
        else {
            return;
        };
        if params.protocol_version != PROTOCOL_VERSION {
            self.send_error(
                request.id.clone(),
                ErrorCode::VersionMismatch,
                ErrorStage::Initialize,
                false,
                Some(RecoveryAction::UpdateSdk),
                "SDK Host protocol version is incompatible",
            )
            .await;
            return;
        }
        if !params.capabilities.server_notifications {
```

</details>

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/test/smoke.mjs:130-141](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/test/smoke.mjs#L130-L141)

冒烟脚本仍沿用同样的初始化形状

<details>
<summary>查看原文（12行）</summary>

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

  const started = await request('query/start', { prompt: 'Reply with exactly the word OK.', sessionId: created.sessionId });
```

</details>

#### 缺口

- 未构建或运行同提交 Host，也未知是否另有兼容制品。
  **影响**：有直接静态不匹配，当前无法支持试装推荐。
  **进一步探讨**：对照拟使用二进制的协议版本和实际初始化契约，先证明单次可连接。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 复用按哪个工作区与会话进行？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

插件从当前请求或宿主会话取得绝对 cwd，以 DSH session ID 作复用键，拿不到身份才用目录。新建 SDK 会话时传 cwd，已有 SDK session ID 时向 Host 只传该会话和提示，工作区仍来自先前 SDK 会话。也就是说同一 DSH 会话里的后续调用虽然可输入新的 cwd，也不能推断自动把已复用的会话迁过去。固定 Host 后端会校验并使用现有会话租约。内部映射为内存，达到容量时关闭较老项目，显式传会话号不存在时不使用隐式映射的重建回退。失效的隐式映射可重新建一次，即便成功也应告知用户已失去旧上下文。验收时核对返回的实际会话和工作区。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:517-536](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L517-L536)

复用键及有界映射的退出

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

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:553-599](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L553-L599)

区分 cwd、创建、复用和明确失效回退

<details>
<summary>查看原文（47行）</summary>

```text
    async execute(args, exec) {
      if (!isNonEmptyString(args.prompt)) throw new Error('prompt must be a non-empty string');
      const prompt = args.prompt.trim();
      const sessionCwd = exec?.agent?.session?.header?.cwd;
      let cwd = isNonEmptyString(args.cwd) ? args.cwd : sessionCwd;
      if (!isNonEmptyString(cwd)) cwd = process.cwd();
      if (!path.isAbsolute(cwd)) throw new Error(`cwd must be an absolute path, got "${cwd}"`);

      const client = ensureClient(cwd);
      const key = sessionKeyFor(exec, cwd);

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

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1209-1234](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L1209-L1234)

明确已有 Session 必须查到对应运行时租约

<details>
<summary>查看原文（26行）</summary>

```text
        let (session_id, agent_type, created_session) = match params.session_id.clone() {
            Some(session_id) => {
                let lease = match self.ensure_session_lease(&session_id).await {
                    Ok(lease) => lease,
                    Err(error) => {
                        self.send_runtime_error(request.id.clone(), ErrorStage::Session, error)
                            .await;
                        return;
                    }
                };
                let agent_type = match self
                    .inner
                    .runtime
                    .resolve_session_agent_type(&session_id)
                    .await
                {
                    Ok(Some(agent_type)) => agent_type,
                    Ok(None) => DEFAULT_AGENT.to_string(),
                    Err(error) => {
                        drop(lease);
                        self.send_runtime_error(request.id.clone(), ErrorStage::Session, error)
                            .await;
                        return;
                    }
                };
                (session_id, agent_type, false)
```

</details>

#### 缺口

- 同一 DSH 会话切换工作区及进程重启后的实际材料未验。
  **影响**：不能靠工具传入 cwd 或新返回 ID 假定仍是先前上下文。
  **进一步探讨**：在已解决握手的匹配环境核对创建、继续与宿主重建三次实际工作区和会话。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 取消、拒权和清理能保证什么？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

DSH 中止时客户端尝试只带 queryId 发取消，而且捕捉错误后不阻塞本地取消。固定 Rust SDK Host 的取消结构还强制要求 sessionId、turnId、operationId，并检查它们与已接受查询的标识一致。该固定组合在源码上没有完整取消请求证据；即使某个兼容 Host 接受请求，也不能据此推断运行已停或工作区已回退。SDK Host 自身对没有声明交互权限响应能力的连接会拒绝该权限并结束请求。这是授权口径，不能替代环境限制。卸载会先发关停请求、等待一段限定时间后终止进程，且清空内存映射，已经产生的工作区结果仍需回读。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:371-376](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L371-L376)

当前插件取消实际请求及吞错位置

```text
  async cancelQuery(queryId) {
    try {
      await this.request('query/cancel', { queryId });
    } catch {
      // best effort; the query/result notification settles the turn either way
    }
```

**依据 2 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:489-510](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L489-L510)

开始结果返回标识而取消结构强制要求四个 ID

<details>
<summary>查看原文（22行）</summary>

```text
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[cfg_attr(feature = "ts", derive(ts_rs::TS), ts(export))]
#[serde(rename_all = "camelCase")]
pub struct QueryStartResult {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
    pub accepted: bool,
    pub created_session: bool,
    pub session_lifetime: SessionLifetime,
}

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

</details>

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1716-1755](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L1716-L1755)

取消入口类型解析及执行身份校验

<details>
<summary>查看原文（40行）</summary>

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
            .await;
            return;
```

</details>

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:2906-2915](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L2906-L2915)

权限响应能力缺席会拒绝

<details>
<summary>查看原文（10行）</summary>

```text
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

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:387-401](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L387-L401)

释放过程的尽力关停，不能证明回退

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

- 未实际执行取消、停止或 Host 退出。
  **影响**：无法保证本地工具显示中止与已启动执行一致。
  **进一步探讨**：待协议匹配后，以授权的无副作用任务记录宿主接受、实际停止、最终状态和退出。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时有低代价、可证伪的采用路径？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

当前对同提交配套构建的组合建议暂不采用。握手与取消均有明确的协议不匹配，无法用已有 DSH 插件接线验证最小任务。如果能确认另一个兼容制品，则仍应在可弃工作区评估，并将手工切到第二引擎当作对照。首次成本来自宿主制品及配置、双引擎身份确认，持续还要核对生成费用、实际 cwd 和结果。待验证假设是把两侧会话、Host 实例变更与实际终止放进同一回执，可以减少错误恢复；如不能标识新上下文或不能确认停止，仍使用独立手工入口。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:500-513](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L500-L513)

外部 Host 二进制是具体依赖

<details>
<summary>查看原文（14行）</summary>

```text
  function ensureClient(cwd) {
    const resolved = resolveHostPath(options, cwd);
    if (resolved === null) {
      throw new Error(
        'cannot locate the OpenBitFun SDK Host binary ("openbitfun-sdk-host"). ' +
          'Build it with `cargo build -p openbitfun-sdk-host-app`, set the OPENBITFUN_SDK_HOST environment variable, ' +
          'or configure the hostPath option of the dsh-openbitfun plugin row.',
      );
    }
    let client = clients.get(resolved.spawnSpec);
    if (client === undefined) {
      client = new SdkHostClient(resolved.spawnSpec, { requestTimeoutMs: options.requestTimeoutMs });
      clients.set(resolved.spawnSpec, client);
    }
```

</details>

**依据 2 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:181-189](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L181-L189)

固定版本上存在启动契约条件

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

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-626](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L616-L626)

现有回执具有身份但依赖查询实际开始

<details>
<summary>查看原文（11行）</summary>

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
```

</details>

**依据 4 · 作者声明**：[extensions/dsh-openbitfun/README.md:78-91](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/README.md#L78-L91)

作者列举临时会话、权限和候选协议范围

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

- 未核对可替换的兼容 Host 制品或真实任务成本。
  **影响**：该组合的代码缺口需要先解决，收益暂不能计算。
  **进一步探讨**：先在两个固定制品之间核对握手和停止回执，再比较人工跨客户端与本地委派的工作量。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
