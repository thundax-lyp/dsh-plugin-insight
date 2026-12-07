# OpenBitFun DSH 扩展

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun)

<!-- BEGIN META -->
[![GitHub ★ 4,710](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C710&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)
<!-- END META -->

> **功能**：在 DSH 注册本机 SDK Host 调用工具，设计上返回 OpenBitFun 会话和查询结果。

> **亮点**：宿主工具将调用和会话回执集中到一个入口，增量依赖成功握手。[Q01](#research-q01)

> **主要限制**：固定 Host 在初始化校验处缺少 model，取消也缺必要关联字段。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 固定子包把哪部分工作交给哪个进程？](#detail-section-11)
  - [Q02 · 启动拒绝如何传回并清理进程？](#detail-section-12)
  - [Q03 · 会话复用与停止回执可信到哪一步？](#detail-section-13)
  - [Q04 · 什么时候可重新考虑替代独立客户端？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时用两套本机工具的人可设想从 DSH 取得另一工具的只读处理结果。[Q01](#research-q01)

使用已有独立 OpenBitFun 客户端，手动回填文本和任务身份。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 工具桥 | 请求本机代理 | 同版握手受阻 |
| 会话路由 | 恢复已有会话 | 工作区要回查 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH | 是 | 工具注册 | 不启用 |
| 兼容 SDK Host | 是 | 调用执行 | 固定版握手不成立 |

| 阶段 | 动作 | 成功判据 |
| --- | --- | --- |
| 对版 | 确认 Host 制品 | 初始化成功 |
| 验证 | 查看工作区和停止 | 实际身份及终态 |
| 回退 | 用独立客户端 | 保留原操作 |

**效果与成本**

| 阶段 | 资源 | 人工 | 限制 |
| --- | --- | --- | --- |
| 接入 | 外部制品 | 核对契约 | 固定版受阻 |
| 持续 | 双进程 | 核对工作区 | 费用未知 |
| 退出 | 原入口 | 核对已停 | 实际未验 |

| 效果 | 现有证据 | 尚待确定 |
| --- | --- | --- |
| 挂载 | 工具存在 | 握手可用 |
| 停止 | 发送请求 | 实际终态 |

> **思考**：固定 Host 在初始化校验处缺少 model，取消也缺必要关联字段。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：宿主工具将调用和会话回执集中到一个入口，增量依赖成功握手。[Q01](#research-q01)

将 JS 子进程、宿主参数解析、会话和查询终止分别验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

固定 Host 在初始化校验处缺少 model，取消也缺必要关联字段。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

使用独立客户端，待成对制品与停止路径有证据后复评。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认挂载及协议缺陷，未构建或执行 Host。

- 已检查：作者 README、包清单、源码路径 extensions/dsh-openbitfun/lib/index.js、extensions/dsh-openbitfun/package.json、src/crates/interfaces/sdk-host/src/host.rs、src/crates/interfaces/sdk-host/src/protocol.rs 及固定范围 inventory；组件：extensions/dsh-openbitfun。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 子包与同提交 SDK Host 对照。
- 下一步：固定源码静态核对，未执行宿主。

**分析版本**

- **仓库**：[openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun)
- **版本号**：0.1.0（[固定提交 ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

匹配的制品若能同时核实工作区和真实终止，才有望减少切换时间。[Q04](#research-q04)

固定源码静态核对，未执行宿主。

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

[![Issue 未关闭 114](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=114&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 80](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=80&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=54&color=737b86&logo=github)](https://github.com/openBitFun/OpenBitFun/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同版 Host 的启动、会话和取消错误分别何时会被 DSH 正确感知？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 固定子包把哪部分工作交给哪个进程？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

同时使用 DSH 和 OpenBitFun 的开发者可从对话调用插件预期的本机工具，调用方交入提问并接收 status、文本和会话身份。真实装配是子目录声明的包，独立 SDK Host 才承担实际代理运行。这个桥可省切换软件，前提是能进入实际返回路径。本轮继续确认同版两端不匹配。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/package.json:2-21](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/package.json#L2-L21)

入口及 bundle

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

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-627](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L616-L627)

工具返回状态和标识

<details>
<summary>查看原文（12行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:643-657](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L643-L657)

实际工具登记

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

- 是否存在公司自用的另一兼容制品和证明。
  **影响**：无法把任意外部 Host 算作同版验证。
  **进一步探讨**：先核对准确的二进制构建信息。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动拒绝如何传回并清理进程？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

客户端 initialize 只送协议版本、客户端信息及通知声明。然而固定 Rust 类型要求无默认值的 model，固定宿主先调用 InitializeParams 解析，失败直接退出 handler，再之后才比较版本。该不匹配不能靠换协议版本值解决。JS 启动 catch 会尝试关闭刚启动的进程并重新抛出，预期一次初始化不能带到正常 session/create。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:203-225](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L203-L225)

实际启动字段及异常清理

<details>
<summary>查看原文（23行）</summary>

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
      try {
        child.kill();
      } catch {
        // process already gone
      }
      throw error;
```

</details>

**依据 2 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:181-191](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L181-L191)

宿主要求的初始化字段

<details>
<summary>查看原文（11行）</summary>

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

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
```

</details>

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:892-905](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L892-L905)

实际解析先于版本检查

<details>
<summary>查看原文（14行）</summary>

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
```

</details>

#### 缺口

- 没有运行进程日志和实际资源关闭确认。
  **影响**：静态拒绝成立，清理成效仍要验。
  **进一步探讨**：成对制品支持后，单独验证正常启动及失败后的进程退出。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话复用与停止回执可信到哪一步？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

已有映射时适配器取回 sessionId，只有新建请求携带 cwd 等参数；旧会话是否改变工作区不能由新的工具参数推断。中止只通知本地 cancelQuery，该方法发送 queryId 并吞异常。固定协议还要求对应 sessionID、turnID、operationID。因而即便另一宿主能启动，同版取消契约仍不能由本地停止推断成功，恢复以真实查询终止与会话身份为准。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:569-605](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L569-L605)

复用、显式新建和中止触发

<details>
<summary>查看原文（37行）</summary>

```text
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
      }

      const signal = exec?.signal;
      const onAbort = () => {
        void client.cancelQuery(started.queryId);
      };
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:371-377](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L371-L377)

取消只送 queryId，异常不抛

```text
  async cancelQuery(queryId) {
    try {
      await this.request('query/cancel', { queryId });
    } catch {
      // best effort; the query/result notification settles the turn either way
    }
  }
```

**依据 3 · 源码核查**：[src/crates/interfaces/sdk-host/src/protocol.rs:502-510](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/protocol.rs#L502-L510)

宿主取消要求完整身份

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

**依据 4 · 源码核查**：[src/crates/interfaces/sdk-host/src/host.rs:1716-1723](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/src/crates/interfaces/sdk-host/src/host.rs#L1716-L1723)

真实解析取消请求

```text
    async fn handle_query_cancel(&self, request: JsonRpcRequest) {
        let Some(params) = self
            .parse_params::<QueryCancelParams>(&request, ErrorStage::Query)
            .await
        else {
            return;
        };
        let lease = self
```

#### 缺口

- 已启动的其他版本 Host 的中止是否可靠。
  **影响**：误把本地中止当成实际任务停止，可遗留工作。
  **进一步探讨**：在受控无写入环境验证真实 Host 结束状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候可重新考虑替代独立客户端？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

使用者已有原 OpenBitFun 客户端时，先保留其正常入口。修复兼容之后，再用同一只读任务核对初始化通过、工作区归属和停止执行。假设统一调用可减少交换上下文的人工时间；若对同一制品不能回读启动、工作区或实际终止，优先人工切换。切换版本、调试宿主和重复会话也计入总成本。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:203-225](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L203-L225)

失败决定采用前提

<details>
<summary>查看原文（23行）</summary>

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
      try {
        child.kill();
      } catch {
        // process already gone
      }
      throw error;
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:569-605](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L569-L605)

会话与停止核对入口

<details>
<summary>查看原文（37行）</summary>

```text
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
      }

      const signal = exec?.signal;
      const onAbort = () => {
        void client.cancelQuery(started.queryId);
      };
```

</details>

#### 缺口

- 缺兼容制品的同题成本比较。
  **影响**：不能给当前固定组合试用推荐。
  **进一步探讨**：仅在明确兼容的另版两端准备好后执行小对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
