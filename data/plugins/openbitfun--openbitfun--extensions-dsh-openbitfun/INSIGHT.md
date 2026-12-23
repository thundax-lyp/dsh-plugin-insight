# DSH OpenBitFun

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4f0ba93](https://github.com/openBitFun/OpenBitFun/tree/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun)

<!-- BEGIN META -->
[![GitHub ★ 4,977](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C977&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)
<!-- END META -->

> **功能**：通过工具将 DSH 请求转交本机 OpenBitFun SDK Host。

> **亮点**：[Q01](#research-q01) 缓存编号和过期重建可以减少手抄步骤，但只存在于设计路径，同仓配对无法进入正常问答。

> **主要限制**：[Q02](#research-q02) 宿主先解析参数再比对版本。初始化缺少模型和权限响应字段，取消也缺少三个标识。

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
  - [Q01 · 如何复用下游会话并返回正文？](#detail-section-11)
  - [Q02 · 双端初始化和取消协议是否相容？](#detail-section-12)
  - [Q03 · 发布前如何排除无法履约的组合？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同机双助手用户需要追踪请求、回复与后续问题的对应关系。

人工转贴问题和回复并保留原会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|会话工具|转交问题并关联编号|同仓初始化受阻|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|DSH 工具和提示服务|是|注册入口|无法挂载|
|本地 SDK Host|是|处理请求|找不到程序报错|
|匹配协议|是|初始化|同提交不兼容|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|维护者记录双端版本|确认程序路径|
|加载|检查工具注册|不能据此派发|
|验收|先比对初始化和取消字段|当前组合应停止|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|程序空间未知|核对版本与字段|当前不兼容|
|持续使用|模型费用未知|核对回复编号|无成功配对依据|
|失败恢复|重试支出未知|核实下游状态|取消无保证|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|注册|工具定义存在|实际安装状态|
|会话交接|存在映射逻辑|同仓初始化受阻|

> **思考**：[Q02](#research-q02) 宿主先解析参数再比对版本。初始化缺少模型和权限响应字段，取消也缺少三个标识。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 缓存编号和过期重建可以减少手抄步骤，但只存在于设计路径，同仓配对无法进入正常问答。

区分手工指定与自动缓存，避免擅自替换用户明确指定的会话，但不能解决协议失配。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 宿主先解析参数再比对版本。初始化缺少模型和权限响应字段，取消也缺少三个标识。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 保留人工交接，先取得初始化成功和取消终态证据再考虑接入。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

同提交报文存在静态冲突，配对测试方案未执行。

- 已检查：作者 README、包清单、源码路径 extensions/dsh-openbitfun/package.json、extensions/dsh-openbitfun/cordis.patch.yml、extensions/dsh-openbitfun/lib/index.js、src/crates/interfaces/sdk-host/src/protocol.rs、src/crates/interfaces/sdk-host/src/host.rs 及固定范围 inventory；组件：extensions/dsh-openbitfun。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅比较该提交两端，目录成员状态未知，未确认其他可执行版本。
- 下一步：把客户端样例交给相同发布批次的服务端解析，分别保留字段缺失与版本冲突结果。

**分析版本**

- **仓库**：[openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun)
- **版本号**：0.1.0（[固定提交 4f0ba93](https://github.com/openBitFun/OpenBitFun/tree/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 建议发布前让双端解析同一组初始化与取消样例，检查仅核对版本号会放过哪些错误。

把客户端样例交给相同发布批次的服务端解析，分别保留字段缺失与版本冲突结果。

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

[![Issue 未关闭 121](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=121&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=54&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 42](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=42&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：此提交的 DSH 工具与同仓 SDK Host 能否完成可续问且可取消的交接？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何复用下游会话并返回正文？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

设计面向同机两个助手反复交接。补丁加载模块后注册工具，显式指定下游会话时优先沿用，否则查本地映射。自动映射过期才重建一次，重建会得到新编号，不能当作原上下文仍在。工具从文本增量拼出正文并把状态和编号交回，理论上比手工复制便于续问，但前提是双端先完成初始化。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/package.json:6-20](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/package.json#L6-L20)

导出和补丁声明。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/cordis.patch.yml:11-12](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/cordis.patch.yml#L11-L12)

加载工具包。

```text
    - id: openbitfun
      name: 'dsh-openbitfun'
```

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:643-643](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L643-L643)

注册工具。

```text
  ctx.tools.register(openbitfunRunTool);
```

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:562-584](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L562-L584)

会话映射。

<details>
<summary>查看原文（23行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:590-600](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L590-L600)

仅自动映射可重试。

<details>
<summary>查看原文（11行）</summary>

```text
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
```

</details>

**依据 6 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:346-362](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L346-L362)

正文拼接。

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

**依据 7 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-626](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L616-L626)

状态和编号。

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

### Q02 · 双端初始化和取消协议是否相容？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

同提交两端无法按现有报文完成初始化。客户端发送版本 1，只声明服务器通知；Rust 端还要求 model 与 permissionResponses。宿主先解析参数，再检查协议 6，因此缺字段可能早于版本错误暴露，单改版本无效。即使修好初始化，取消只带查询号，宿主还要会话、回合和操作编号。取消失败被客户端忽略，停止等待无法证明远端已停。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:22-27](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L22-L27)

服务依赖与客户端版本。

```text
export const name = 'openbitfun';
export const inject = ['tools', 'systemPrompt'];

const VERSION = '0.1.0';
const PROTOCOL_VERSION = 1;
const HOST_BINARY_NAME = 'openbitfun-sdk-host';
```

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:204-212](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L204-L212)

初始化报文。

```text
      const result = await Promise.race([
        this.#requestRaw(
          'initialize',
          {
            protocolVersion: PROTOCOL_VERSION,
            clientInfo: { name: 'dsh-openbitfun', version: VERSION },
            capabilities: { serverNotifications: true },
          },
          BOOT_REQUEST_TIMEOUT_MS,
```

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:189-195](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L189-L195)

必填模型。

```text
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct InitializeParams {
    pub protocol_version: u32,
    pub client_info: ClientInfo,
    pub capabilities: ClientCapabilities,
    pub model: TemporaryModelConfig,
}
```

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:229-233](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L229-L233)

权限响应字段。

```text
#[serde(deny_unknown_fields, rename_all = "camelCase")]
pub struct ClientCapabilities {
    pub server_notifications: bool,
    pub permission_responses: bool,
}
```

**依据 5 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:9-9](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L9-L9)

协议号。

```text
pub const PROTOCOL_VERSION: u32 = 6;
```

**依据 6 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1007-1024](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/host.rs#L1007-L1024)

解析顺序。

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

**依据 7 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:371-376](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L371-L376)

取消请求。

```text
  async cancelQuery(queryId) {
    try {
      await this.request('query/cancel', { queryId });
    } catch {
      // best effort; the query/result notification settles the turn either way
    }
```

**依据 8 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:642-648](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L642-L648)

必需标识。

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

实际解析取消参数。

```text
    async fn handle_query_cancel(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<QueryCancelParams>(&request, ErrorStage::Query)
            .await
        else {
            return;
        };
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 发布前如何排除无法履约的组合？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

不建议采用这对版本。安装时还须定位单独的可执行文件，协议未通就没有可验收的问答。可在发布检查中加入成对样例，覆盖初始化、正文、取消和终态；比较仅查版本号与实际解析样例的拦截结果。若缺字段样例仍放行或合法组合被拒，就需要修订检查。按一次收到并核对的回复记录部署、模型调用和人工交接时间，取消不明先查下游，不重复派发。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:500-508](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L500-L508)

缺少外部程序会报错。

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
```

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:602-610](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/extensions/dsh-openbitfun/lib/index.js#L602-L610)

取消调用不等待确认。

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
```

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:809-815](https://github.com/openBitFun/OpenBitFun/blob/4f0ba93813ac26a6132c5fa3f55d08efd29eb11b/src/crates/interfaces/sdk-host/src/protocol.rs#L809-L815)

终态含多个身份字段。

```text
pub struct QueryResultParams {
    pub query_id: String,
    pub session_id: String,
    pub turn_id: String,
    pub operation_id: String,
    pub status: QueryTerminalStatus,
    pub output: QueryOutput,
```

#### 缺口

- 用户另行安装的程序版本未知。
  **影响**：不能外推到其他配对。
  **进一步探讨**：记录实际二进制版本后做成对验证。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
