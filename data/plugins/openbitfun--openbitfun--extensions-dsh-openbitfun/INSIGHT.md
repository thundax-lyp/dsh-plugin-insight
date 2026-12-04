# dsh-openbitfun

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun)

<!-- BEGIN META -->
[![GitHub ★ 4,686](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C686&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)
<!-- END META -->

> **功能**：从 DeepSeek Harness 调用本地 OpenBitFun Agent SDK Host，并返回任务结果和可供继续的会话标识。

> **亮点**：给现有 DSH 流程增加一条本地调用 OpenBitFun 的入口，将结果和会话标识一起返回。见 [Q01](#research-q01) 和 [Q02](#research-q02)。

> **主要限制**：会话映射随进程消失，自动重建意味着上下文可能不同，取消也不证明工作区已经回退。见 [Q02](#research-q02) 和 [Q03](#research-q03)。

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
  - [Q01 · 谁需要从 DSH 委派本地 OpenBitFun 的一次任务？](#detail-section-11)
  - [Q02 · 调用怎样跨进程并复用会话？](#detail-section-12)
  - [Q03 · 取消、超时及审批限制怎样影响跨引擎委派？](#detail-section-13)
  - [Q04 · 在什么前提下才值得试用？](#detail-section-14)
  - [Q05 · 区分被接收、已取消和宿主重建能否改善回读？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH 和 OpenBitFun 的开发者，可在 DSH 对公开工作区发起一次受控只读任务。见 [Q01](#research-q01)。

原办法是在两个本地应用之间手工切换并携带提示、结果与会话标识；根仓库关于跨设备控制 DSH 的能力属于另一条链。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地委派 | 返回文本、状态和短期标识 | 限已核准二进制与本地工作区 |
| 会话继续 | 在宿主仍有上下文时续问 | 会话过期不等于已找到等价上下文 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 固定 SDK Host 二进制 | 是 | 接收本地任务 | 定位失败直接报错 |
| DSH 工具服务及 OpenBitFun 本地配置 | 是 | 运行两端及选择模型 | 无法发起或完成请求 |
| 可丢弃公开工作区 | 试用必需 | 限制数据和执行范围 | 无法隔离时只观察源码 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认来源 | 核对独立二进制及配置 | 可确认版本和边界 |
| 短任务 | 仅只读公开工作区并看返回 | 核对会话号、查询号与文本 |
| 退出 | 停用桥接并读工作区 | 不要将未知当已恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 第二套运行时和配置 | 核对构建及机器路径 | 构建工时未知 |
| 持续使用 | 另一模型和进程资源 | 复核两侧上下文 | 账单与延迟未知 |
| 失败恢复 | 可能需要重新建立会话 | 检查进程及实际目录 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 一次任务委派 | 本地工具可连接 SDK 宿主 | 真实任务正确性 |
| 继续上下文 | 短期映射和会话 ID | 重启后原上下文 |
| 取消反馈 | 发送取消并处理宿主回执 | 最终副作用及完整回滚 |

> **思考**：会话映射随进程消失，自动重建意味着上下文可能不同，取消也不证明工作区已经回退。见 [Q02](#research-q02) 和 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：给现有 DSH 流程增加一条本地调用 OpenBitFun 的入口，将结果和会话标识一起返回。见 [Q01](#research-q01) 和 [Q02](#research-q02)。

RPC 管道的生命周期、短期映射和卸载是独立边界，详见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话映射随进程消失，自动重建意味着上下文可能不同，取消也不证明工作区已经回退。见 [Q02](#research-q02) 和 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先核准宿主二进制并隔离公开目录，仅跑不需交互权限的只读任务。遇到状态不明时回到原工具，不重复发操作。见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定子包的宿主注册、RPC、会话映射和恢复限制；未启动 OpenBitFun 或 DSH。

- 已检查：作者 README、包清单、源码路径 extensions/dsh-openbitfun/package.json、extensions/dsh-openbitfun/README.md、extensions/dsh-openbitfun/lib/index.js 及固定范围 inventory；组件：extensions/dsh-openbitfun。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究纠正后的本地 DSH 子包；未核验远程工作区、桌面连接、底层引擎工具或宿主运行。
- 下一步：在两个受控本地进程用一个公开样件比较新会话、继续、主动退出和宿主断开后的回读。

**分析版本**

- **仓库**：[openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun)
- **版本号**：0.1.0（[固定提交 ab64b21](https://github.com/openBitFun/OpenBitFun/tree/ab64b210da30f8ae1154ab77b0627089583031a6)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把宿主实例变化和旧会话不可继续明确标出，检验是否缩短回读。见 [Q05](#research-q05)。

在两个受控本地进程用一个公开样件比较新会话、继续、主动退出和宿主断开后的回读。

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

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/openBitFun/OpenBitFun/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在同一机器，DSH 如何调用 OpenBitFun 的本地运行时完成可回读的只读任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁需要从 DSH 委派本地 OpenBitFun 的一次任务？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

同时维护两个本地 Agent 环境的开发者，可从 DSH 发起受控的公开工作区只读检查，并在同一会话看到另一个引擎的文本结果。原办法是切换至 OpenBitFun，输入相同提示，再手工复制结果与会话标识。子包真实注册 openbitfun_run，传提示、工作区和可选模型及会话标识；返回状态、文本和查询标识。它让调用方少做一些上下文传递，却没有替代任一引擎。旧根稿研究 OpenBitFun 界面启动／控制 DSH 及跨设备会话，本子包为反方向的本地调用，不能套用根稿的远程或审批结论。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/README.md:3-13](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/README.md#L3-L13)

作者界定方向是 DSH 使用 OpenBitFun 本地运行时。

<details>
<summary>查看原文（11行）</summary>

```text
A [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (dsh)
plugin bundle that lets a dsh agent **use OpenBitFun**: it bridges dsh tools to the
OpenBitFun Agent SDK Host (`openbitfun-sdk-host`), the standalone local JSON-RPC-over-stdio
entry point of the OpenBitFun Agent Runtime
([protocol](../../src/crates/interfaces/sdk-host/), [app](../../src/apps/sdk-host/)).

The plugin registers one dsh tool:

| Tool | What it does |
|---|---|
| `openbitfun_run` | Runs one OpenBitFun agent turn against a workspace and returns OpenBitFun's final text answer. The result carries a `session_id`; passing it back continues the same OpenBitFun conversation (multi-turn). |
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:539-559](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L539-L559)

实际工具描述、参数及任务工作区解析。

<details>
<summary>查看原文（21行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-625](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L616-L625)

产出结构化状态和标识以及文本。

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

#### 缺口

- 无重复使用或计时数据
  **影响**：切换节省和结果质量未知
  **进一步探讨**：同一公开仓库上比较手工调用与桥接文本结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 调用怎样跨进程并复用会话？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

每次从 DSH 执行上下文确定工作区，通过运行配置、环境和候选二进制定位本地宿主。首次对某个已解析二进制启动子进程，以标准输入输出发送换行分隔 JSON-RPC。会话优先采用显式会话号；否则按 DSH 会话标识查内存映射，缺标识时退至目录键。创建成功后将新会话记入映射，用最近访问时间驱逐老会话，关闭只是尽力执行。拿到已有映射后若宿主以明确类型判定会话已失效，删除映射并创建一次新会话后再尝试。显式会话号不走这条兜底，正常结果也未保存宿主的完整状态。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:85-124](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L85-L124)

宿主候选解析顺序及找不到的边界。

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

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:151-174](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L151-L174)

按需启动并读写本地子进程管道。

<details>
<summary>查看原文（24行）</summary>

```text
  async ensureReady() {
    if (this.disposed) throw new Error('the OpenBitFun SDK Host bridge is disposed');
    if (this.readyPromise !== null) return this.readyPromise;
    this.readyPromise = this.#boot().catch((error) => {
      this.readyPromise = null;
      throw error;
    });
    return this.readyPromise;
  }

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
```

</details>

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:229-262](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L229-L262)

请求按 ID 关联并有独立超时。

<details>
<summary>查看原文（34行）</summary>

```text
  #requestRaw(method, params, timeoutMs = this.requestTimeoutMs) {
    const id = this.nextId++;
    const pending = deferred();
    const timer = setTimeout(() => {
      this.pending.delete(id);
      pending.reject(new HostError(`OpenBitFun SDK Host request timed out: ${method} after ${timeoutMs}ms`, 'TIMEOUT'));
    }, timeoutMs);
    this.pending.set(id, {
      resolve: (value) => {
        clearTimeout(timer);
        pending.resolve(value);
      },
      reject: (error) => {
        clearTimeout(timer);
        pending.reject(error);
      },
    });
    const child = this.child;
    if (child === null || child.stdin.destroyed) {
      this.pending.delete(id);
      clearTimeout(timer);
      pending.reject(new HostError('the OpenBitFun SDK Host is not running', 'NOT_RUNNING'));
      return pending.promise;
    }
    child.stdin.write(`${JSON.stringify({ jsonrpc: '2.0', id, method, params: params ?? {} })}\n`, (error) => {
      if (error === null || error === undefined) return;
      if (this.pending.delete(id)) {
        clearTimeout(timer);
        pending.reject(
          new HostError(`cannot write to OpenBitFun SDK Host stdin: ${error.message}`, 'WRITE_FAILED', error),
        );
      }
    });
    return pending.promise;
```

</details>

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:517-535](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L517-L535)

映射键及旧映射逐出。

<details>
<summary>查看原文（19行）</summary>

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
```

</details>

**依据 5 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:564-600](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L564-L600)

显式继续、隐式映射及只针对已映射失效的一次重建。

<details>
<summary>查看原文（37行）</summary>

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
      }
```

</details>

#### 缺口

- 未实测两个宿主版本和会话并发
  **影响**：无法确认各主机的一致性及旧进程重启后的上下文结果
  **进一步探讨**：授权后对固定虚拟工作区核对会话首次映射和断开恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 取消、超时及审批限制怎样影响跨引擎委派？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

开始查询后 DSH 中止会发取消，真正结果由宿主结果通知解决。取消是尽力操作，没有给跨进程操作回滚保证；如果进程退出，后续可重新启动，但前次未确认的工作不能视为没做。卸载清除本地映射并先尝试通知宿主关停，短暂等待后终止。该版本作者明确称交互审批缺口走自动拒绝，工具描述也按此约束，因此试用只选公开资料、无需交互权限的任务，不将拒绝解读为沙箱保证。还须保证被启动的二进制是经审核的实际构建，当前发现逻辑不校验发布签名或内容摘要。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:182-188](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L182-L188)

子进程退出时记录失败并丢弃启动句柄。

```text
    child.once('exit', (code, signal) => {
      this.child = null;
      this.readyPromise = null;
      const message =
        `OpenBitFun SDK Host process exited unexpectedly (code ${code ?? 'null'}, signal ${signal ?? 'null'})` +
        this.stderrSuffix();
      const error = new HostError(message, 'PROCESS_LOST');
```

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:375-400](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L375-L400)

取消及退出为尽力路径，卸载允许强制结束。

<details>
<summary>查看原文（26行）</summary>

```text
      // best effort; the query/result notification settles the turn either way
    }
  }

  async closeSession(sessionId) {
    try {
      await this.request('session/close', { sessionId });
    } catch {
      // best effort
    }
  }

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
```

</details>

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:602-628](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L602-L628)

收到中止时发取消，返回仍等待运行结果。

<details>
<summary>查看原文（27行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/README.md:78-91](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/README.md#L78-L91)

作者限定本地、审批拒绝、暂态会话与协议成熟度。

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

- 没有权限拒绝、取消和宿主崩溃的实际复测
  **影响**：不能承诺工具结果或文件状态已回滚
  **进一步探讨**：用只读公开样件记录准备、取消请求、宿主回执与恢复后状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 在什么前提下才值得试用？

**研究主题**：效果与总成本、采用判断

#### 完整回答

只建议已维护两套工具的开发者，在可丢弃的公开工作区配置固定宿主二进制及相应 OpenBitFun 提供者，审阅启动来源，检查一次短请求和一次继续的文本与 ID。部署需要 SDK 宿主本地构建或已确认制品，而不是安装 DSH 包就得到整套运行时。额外费用取决于第二个引擎的模型和运行环境，失败恢复需要核对两个进程、会话及实际工作区。若无法校验宿主、遇到审批要求、返回状态未知或出现超出期望边界的动作，停止桥接，回到相同工作区由原工具只读核对。已知限制不宜推广到远程或常态自动化。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/README.md:27-55](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/README.md#L27-L55)

真实启动依赖与安装来源说明。

<details>
<summary>查看原文（29行）</summary>

````text
The host binary is located per call in this order:

1. the `hostPath` patch-config option of the `openbitfun` row,
2. the `OPENBITFUN_SDK_HOST` environment variable,
3. `target/debug` / `target/release` walking up from the dsh session cwd
   (a OpenBitFun checkout-local build),
4. `openbitfun-sdk-host` on `PATH`.

## Build the SDK Host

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

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:500-514](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L500-L514)

二进制找不到时硬失败。

<details>
<summary>查看原文（15行）</summary>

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
    return client;
```

</details>

**依据 3 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:616-625](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L616-L625)

可回读的状态和会话标识。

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

**依据 4 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:656-660](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L656-L660)

卸载后释放映射和客户端。

```text
  ctx.on('dispose', () => {
    for (const client of clients.values()) void client.dispose();
    clients.clear();
    sessions.clear();
  });
```

#### 缺口

- 没有构建、模型费用或失败恢复耗时实测
  **影响**：不能判断重复流程的总体回报
  **进一步探讨**：记录实际授权环境中两边的一次建立、继续和退出耗时

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 区分被接收、已取消和宿主重建能否改善回读？

**研究主题**：新假设与验证

#### 完整回答

可设计带两侧会话、宿主实例和终端状态的最小回读记录，以减少宿主重建后用户把新会话当旧会话继续。现版本返回若干标识，但只在内存维持隐式映射，启动失败或中止时信息分散。比较当前结果卡与把宿主实例变化单列的返回，测量识别重建、判断未知状态和人工核对耗时。若记录不能辅助识别，或者需要暴露完整提示和工作区私密信息，则没有推广依据。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:588-625](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L588-L625)

隐式会话重建和返回状态可形成比较输入。

<details>
<summary>查看原文（38行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-openbitfun/lib/index.js:656-660](https://github.com/openBitFun/OpenBitFun/blob/ab64b210da30f8ae1154ab77b0627089583031a6/extensions/dsh-openbitfun/lib/index.js#L656-L660)

卸载丢掉全部内存映射。

```text
  ctx.on('dispose', () => {
    for (const client of clients.values()) void client.dispose();
    clients.clear();
    sessions.clear();
  });
```

#### 缺口

- 最小回读记录未实现或测试
  **影响**：不计入当前已交付能力
  **进一步探讨**：用公开样件比较模拟断连后的会话判读正确率和时间

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
