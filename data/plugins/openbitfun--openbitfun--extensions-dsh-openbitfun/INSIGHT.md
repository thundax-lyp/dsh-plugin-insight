# DSH OpenBitFun

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[4f0ba93](https://github.com/openBitFun/OpenBitFun/tree/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun)

<!-- BEGIN META -->
[![GitHub ★ 4,811](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C811&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)
<!-- END META -->

> **功能**：将 OpenBitFun SDK Host 接成 DSH 会话工具。

> **亮点**：工具预留会话复用和过期重建，目的是减少手工跟踪编号；固定两端尚不能兑现这一点。[Q01](#research-q01)

> **主要限制**：客户端协议 1 与宿主 6 不符，握手和取消还缺必填字段。[Q02](#research-q02)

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
  - [Q01 · 交接增量是什么？](#detail-section-11)
  - [Q02 · 两端能否初始化和取消？](#detail-section-12)
  - [Q03 · 是否值得部署？](#detail-section-13)
  - [Q04 · 怎样验证兼容恢复？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同机使用两个助手时，需要把请求和回复对应到同一会话。[Q01](#research-q01)

人工摘录无需额外协议配对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工具注册 | 提供交接入口 | 当前协议不兼容 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具和提示服务 | 必需 | 注册 | 无入口 |
| 匹配的 SDK Host | 必需 | 下游问答 | 固定组合不匹配 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 管理员比对双方版本 | 发现失配停止 |
| 交接 | 保留人工摘录 | 核对回答来源 |
| 退出 | 检查独立程序状态 | 不假定取消成功 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 程序空间 | 核对版本 | 耗时未知 |
| 持续使用 | 模型调用 | 检查正文 | 计费未知 |
| 失败恢复 | 重试资源 | 人工交接 | 返工未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 注册 | 工具已定义 | 实发版本状态 |
| 问答 | 同仓握手失配 | 其他配对可用性 |

> **思考**：客户端协议 1 与宿主 6 不符，握手和取消还缺必填字段。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：工具预留会话复用和过期重建，目的是减少手工跟踪编号；固定两端尚不能兑现这一点。[Q01](#research-q01)

客户端把工具和进程分离，但取消仅尽力发送。

<a id="detail-section-5"></a>

### 1.4 主要限制

客户端协议 1 与宿主 6 不符，握手和取消还缺必填字段。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

不采用当前组合，保留人工交接并等待双端验证。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码直接显示同仓配对存在矛盾。

- 已检查：作者 README、包清单、源码路径 extensions/dsh-openbitfun/cordis.patch.yml、extensions/dsh-openbitfun/lib/index.js、src/crates/interfaces/sdk-host/src/protocol.rs、src/crates/interfaces/sdk-host/src/host.rs、extensions/dsh-openbitfun/README.md 及固定范围 inventory；组件：extensions/dsh-openbitfun。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只对固定同仓版本作判断。
- 下一步：用配对样例检查握手、正文和取消结果。

**分析版本**

- **仓库**：[openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun)
- **版本号**：0.1.0（[固定提交 4f0ba93](https://github.com/openBitFun/OpenBitFun/tree/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把双端协议样例纳入发布审核，检验能否及早发现失配。[Q04](#research-q04)

用配对样例检查握手、正文和取消结果。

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

Issue 活跃度数据暂未获取（查询日期：2026-12-17），可前往 [GitHub Issues](https://github.com/openBitFun/OpenBitFun/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断固定桥接包与同仓 SDK Host 能否完成一次可核实的会话交接。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 交接增量是什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同机使用两个助手的人员若想把一次问答交给另一端，手工复制需要自己记住会话。子包注册工具，设计上可创建并保存下游会话编号，遇到旧映射失效时清理并重建一次，返回状态、文本和关联编号。重建不能保证原有上下文仍在。该流程依赖外部程序先完成握手；固定版本两端契约不匹配，因此这里只能确认实现意图，不能当作已有可用增益。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/cordis.patch.yml:11-12](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/cordis.patch.yml#L11-L12)

补丁挂载。

```text
    - id: openbitfun
      name: 'dsh-openbitfun'
```

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:643-643](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L643-L643)

注册工具。

```text
  ctx.tools.register(openbitfunRunTool);
```

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:575-599](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L575-L599)

映射与重试。

<details>
<summary>查看原文（25行）</summary>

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

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-626](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L616-L626)

返回结构。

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

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 两端能否初始化和取消？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

客户端发送协议 1，只声明服务器通知。同仓宿主声明 6，初始化还要求模型配置和权限响应能力，先反序列化再检查版本。缺字段本身足以阻断同版本配对，单改版本号也不够。取消请求只给查询编号，服务端还需要会话、轮次和操作编号，客户端又吞掉异常。正文依赖增量片段，而终态协议另有输出对象，不能把有终态等同于正文完整。把模型工具注册和外部协议确认分开验收尤其重要。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:26-26](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L26-L26)

客户端版本。

```text
const PROTOCOL_VERSION = 1;
```

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:205-212](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L205-L212)

握手内容。

```text
        this.#requestRaw(
          'initialize',
          {
            protocolVersion: PROTOCOL_VERSION,
            clientInfo: { name: 'dsh-openbitfun', version: VERSION },
            capabilities: { serverNotifications: true },
          },
          BOOT_REQUEST_TIMEOUT_MS,
```

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:9-9](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L9-L9)

服务版本。

```text
pub const PROTOCOL_VERSION: u32 = 6;
```

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:189-195](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L189-L195)

初始化要求。

```text
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct InitializeParams {
    pub protocol_version: u32,
    pub client_info: ClientInfo,
    pub capabilities: ClientCapabilities,
    pub model: TemporaryModelConfig,
}
```

**依据 5 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:229-233](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L229-L233)

能力结构。

```text
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct ClientCapabilities {
    pub server_notifications: bool,
    pub permission_responses: bool,
}
```

**依据 6 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1007-1024](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/host.rs#L1007-L1024)

解析和版本检查。

<details>
<summary>查看原文（18行）</summary>

```text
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
```

</details>

**依据 7 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:371-377](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L371-L377)

尽力取消。

```text
  async cancelQuery(queryId) {
    try {
      await this.request('query/cancel', { queryId });
    } catch {
      // best effort; the query/result notification settles the turn either way
    }
  }
```

**依据 8 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:642-648](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L642-L648)

取消字段。

```text
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct QueryCancelParams {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
}
```

**依据 9 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1955-1961](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/host.rs#L1955-L1961)

解析取消。

```text
    async fn handle_query_cancel(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<QueryCancelParams>(&request, ErrorStage::Query)
            .await
        else {
            return;
        };
```

**依据 10 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:343-358](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L343-L358)

增量组装。

<details>
<summary>查看原文（16行）</summary>

```text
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
```

</details>

**依据 11 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:809-815](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L809-L815)

终态还携带输出。

```text
pub struct QueryResultParams {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
    pub status: QueryTerminalStatus,
    pub output: QueryOutput,
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 是否值得部署？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

不建议部署这组固定版本。独立 SDK Host 的选择与维护由用户承担，找不到程序会先报错，找到也无法解决当前握手矛盾。作者说明内部协议仍在演变。保留人工摘录，只传递审核过的内容，逐项核对回答；不能依据调用方取消判断另一端已停。每次交接需把下游模型费用、外部程序维护和失败重做分开核算。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:501-507](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L501-L507)

缺少宿主的处理。

```text
    const resolved = resolveHostPath(options, cwd);
    if (resolved === null) {
      throw new Error(
        'cannot locate the OpenBitFun SDK Host binary ("openbitfun-sdk-host"). ' +
          'Build it with `cargo build -p openbitfun-sdk-host-app`, set the OPENBITFUN_SDK_HOST environment variable, ' +
          'or configure the hostPath option of the dsh-openbitfun plugin row.',
      );
```

**依据 2 · 作者声明**：[extensions/dsh-openbitfun/README.md:89-91](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/README.md#L89-L91)

作者说明协议稳定性。

```text
- The SDK Host protocol is OpenBitFun's internal candidate (`stability:
  not_delivered`), so this bridge tracks the local OpenBitFun build rather than a
  frozen external API.
```

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:602-614](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L602-L614)

本地终止和远端请求分离。

<details>
<summary>查看原文（13行）</summary>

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
```

</details>

#### 缺口

- 其他独立发行版本是否匹配未知。
  **影响**：不扩大到所有版本。
  **进一步探讨**：向发布方核对经过验收的配对版本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证兼容恢复？

**研究主题**：新假设与验证

#### 完整回答

可以让发布审核同时核对两端的初始化对象、正文和取消确认，避免只测工具是否出现。与单端模拟相比能发现两端各自通过而组合失配的情况，但仍不能证明模型效果。

#### 证据与依据

**依据 1 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1007-1015](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/host.rs#L1007-L1015)

对端实际解析。

```text
    async fn handle_initialize(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<InitializeParams>(&request, ErrorStage::Initialize)
            .await
        else {
            return;
        };
        if params.protocol_version != PROTOCOL_VERSION {
            self.send_error(
```

**依据 2 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:642-648](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L642-L648)

关联字段。

```text
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct QueryCancelParams {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
}
```

#### 缺口

- 额外检查能否提前发现后续变更未知。
  **影响**：不能代替配对验收。
  **进一步探讨**：用旧版与新版协议样例对照单端检查，不能发现已知不一致即否定。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
