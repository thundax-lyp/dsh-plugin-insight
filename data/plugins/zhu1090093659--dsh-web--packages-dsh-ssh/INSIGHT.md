# DSH SSH

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh)

<!-- BEGIN META -->
[![GitHub ★ 10,695](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C695&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 90,276](https://img.shields.io/static/v1?label=npm+30d&message=90%2C276&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh)
<!-- END META -->

> **功能**：在 DSH Web 管理配置的 SSH 主机，并接入终端、远程命令和文件传输。

> **亮点**：[Q01](#research-q01) 统一授权测试机的观察入口。[Q02](#research-q02) 明确区分连接故障与主动停止。

> **主要限制**：[Q02](#research-q02) 缺退出码的操作仍可能生效。[Q03](#research-q03) 本地准入不当作远端身份。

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
  - [Q01 · 如何在 DSH 访问一个负责维护的受控测试机？](#detail-section-11)
  - [Q02 · 断连、无退出码和主动停止如何处理？](#detail-section-12)
  - [Q03 · Host 准入与凭据保存分别保护什么？](#detail-section-13)
  - [Q04 · 怎样衡量集成收益且不重跑结果未知的动作？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要从 DSH 与原终端核对同一授权测试机的维护者。

原 SSH 终端和手工把结果带入 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 连接复用 | 访问授权目标 | 核对实际主机身份 |
| 终端与命令 | 会话中检查 | 无退出码视为未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Web | 必要 | 挂载工具和面板 | 使用原终端 |
| 授权测试机 | 试用所需 | 建立只读检查 | 不建立连接 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 独立核对目标 | 身份明确 |
| 回查 | 核对退出码与目标状态 | 未知停止重跑 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 低权限目标及宿主 | 确认权限 | 工时未测 |
| 持续 | 连接与资源 | 核对状态 | 费用未知 |
| 恢复 | 返回原终端 | 独立回查 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 接入 | 源码支持工具与面板 | 实测收益 |
| 故障恢复 | 池分类与连接关闭 | 是否重复执行 |

> **思考**：[Q02](#research-q02) 缺退出码的操作仍可能生效。[Q03](#research-q03) 本地准入不当作远端身份。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 统一授权测试机的观察入口。[Q02](#research-q02) 明确区分连接故障与主动停止。

终端路由退出后释放会话，池按连接健康分类。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 缺退出码的操作仍可能生效。[Q03](#research-q03) 本地准入不当作远端身份。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅用已核对的隔离目标试读，不用实际凭据演示或重跑结果未知的操作。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持宿主接线、连接管理和配置保护。未运行 SSH。

- 已检查：作者 README、包清单、源码路径 packages/dsh-ssh/cordis.patch.yml、packages/dsh-ssh/src/index.ts、packages/dsh-ssh/src/client/index.ts、packages/dsh-ssh/src/engine/connection-pool.ts、packages/dsh-ssh/src/connection-trust.ts、packages/dsh-ssh/src/routes.ts、packages/dsh-ssh/src/store.ts、packages/dsh-ssh/package.json 及固定范围 inventory；组件：packages/dsh-ssh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包的防护和正常用途核查。
- 下一步：未执行目标插件、建立连接或运行命令。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.22（[固定提交 5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 让未知回执明确要求验证实际状态，可减少重复操作。

未执行目标插件、建立连接或运行命令。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 343 | — | — | 7684 |
| .ts | source | 31 | 7783 | 5524 | 1873 | — |
| .tsx | source | 9 | 2273 | 1853 | 311 | — |
| .ts | test | 25 | 6703 | 5122 | 917 | — |
| .tsx | test | 8 | 2299 | 1745 | 291 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 105](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=105&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 107](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=107&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查在 DSH 中访问受控测试机时的宿主挂载、连接重试和凭据边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何在 DSH 访问一个负责维护的受控测试机？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

运维开发者可在用户授权后的 Web panel 和模型工具复用已配置连接。子包补丁注册独立挂载，Host 一起注册 HTTP、升级连接和工具；关闭路由同时释放它承载的终端。与在外部终端复制状态相比，增加了同一宿主查看和切换入口，但仍需要确认目标身份、用户授权和退出回执。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/cordis.patch.yml:10-12](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/cordis.patch.yml#L10-L12)

独立子包加载。

```text
- insert:
    - id: ssh
      name: '@linxin666/dsh-ssh'
```

**依据 2 · 源码核查**：[packages/dsh-ssh/src/index.ts:286-309](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/index.ts#L286-L309)

路由工具及终端清理。

<details>
<summary>查看原文（24行）</summary>

```text
    if (disposeRoutes === undefined) {
      disposeRoutes = ctx.effect(
        () => {
          const disposers = routes.map(route => ctx.webServer.register(route))
          const upgradeDisposer = ctx.webServer.registerUpgrade(upgrade)
          return () => {
            for (const dispose of disposers) dispose()
            upgradeDisposer()
            // Dropping the routes also ends the terminal sessions they served:
            // a live shell must not outlive the surface that can reach it.
            terminalSessions.dispose()
          }
        },
        'dsh-ssh: routes',
      )
    }
    if (disposeTools === undefined) {
      disposeTools = ctx.effect(
        () => {
          const disposers = tools.map(tool => ctx.tools.register(tool))
          return () => { for (const dispose of disposers) dispose() }
        },
        'dsh-ssh: tools',
      )
```

</details>

**依据 3 · 源码核查**：[packages/dsh-ssh/src/client/index.ts:119-124](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/client/index.ts#L119-L124)

客户端面板登记。

```text
  ctx.effect(() => () => { settings.dispose() }, 'dsh-ssh: settings binding')
  const disposers: Array<() => void> = []
  try {
    disposers.push(registerSshPanel(ctx, controller, api, terminalFont))
    // The layout's panel selection is reconciled back into the controller, so
    // the panel follows the user clicking another panel row.
```

#### 缺口

- 本次未建立实际连接
  **影响**：不能确认宿主版本、清退或目标状态一致
  **进一步探讨**：用授权的一次性环境验证只读任务

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 断连、无退出码和主动停止如何处理？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

池会在损坏连接时重连，健康连接报错则抛出；调用者取消不重放。对没有退出状态且非超时的通道，拒绝结果可进入重连路径。没有退出码的动作可能已在目标执行，源码设计有重复副作用的风险，不能用本地异常代替真实目标状态。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/src/engine/connection-pool.ts:618-644](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/engine/connection-pool.ts#L618-L644)

区分健康、损坏和取消。

<details>
<summary>查看原文（27行）</summary>

```text
    let record = engine.pool.get(alias)
    if (record === undefined || record.broken) {
      if (record !== undefined) disposeRecord(engine, alias, record)
      record = await waitWithSignal(acquire(engine, alias), signal)
    }
    record.idleAt = Date.now()
    record.inFlight += 1
    try {
      const result = await fn(record.client)
      record.idleAt = Date.now()
      return result
    } catch (error) {
      lastError = error
      // A cancelled call is never replayed: the caller asked for it to stop,
      // and a retry would re-run a command that may not be idempotent.
      if (isAborted(signal)) throw error
      // Retry only when the connection actually broke mid-flight: drop the
      // corpse and let the next attempt reconnect (a reconnect may replay a
      // non-idempotent command — the documented trade-off). A failure on a
      // healthy connection is a logic error and is rethrown, not replayed.
      if (!record.broken) throw error
      disposeRecord(engine, alias, record)
    } finally {
      record.inFlight -= 1
    }
  }
  throw lastError instanceof Error ? lastError : new Error(String(lastError))
```

</details>

**依据 2 · 源码核查**：[packages/dsh-ssh/src/engine/connection-pool.ts:758-787](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/engine/connection-pool.ts#L758-L787)

回执、无退出码和取消。

<details>
<summary>查看原文（30行）</summary>

```text
          stream.on('data', (chunk: Buffer) => appendOutput(stdout, chunk, engine.opts.maxOutputBytes, stdoutDecoder))
          stream.stderr.on('data', (chunk: Buffer) => appendOutput(stderr, chunk, engine.opts.maxOutputBytes, stderrDecoder))
          stream.on('close', (code: number | null) => {
            if (settled) return
            settled = true
            if (timer !== undefined) clearTimeout(timer)
            signal?.removeEventListener('abort', onAbort)
            flushDecoders()
            // A caller cancellation settles as cancelled, never as a broken
            // connection: the latter would send withClient into a retry that
            // re-runs a command the caller asked to stop.
            if (aborted) {
              resolve(cancelledResult())
              return
            }
            if (typeof code !== 'number' && !timedOut) {
              // The channel closed without an exit status: the connection
              // dropped mid-flight. Reject so withClient can reconnect and
              // retry within the attempt budget.
              reject(new Error('ssh: connection lost mid-flight (channel closed without an exit status)'))
              return
            }
            resolve({
              success: code === 0,
              exitCode: code,
              timedOut,
              stdout: stdout.text,
              stderr: stderr.text,
              durationMs: Date.now() - started,
            })
```

</details>

#### 缺口

- 未测重复调用或部分执行
  **影响**：无法给出恰好一次保证
  **进一步探讨**：只用无副作用模拟回执核对失败分类

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · Host 准入与凭据保存分别保护什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

Host trust helper 委托宿主连接服务并要求有效 peer；API 另有请求门槛。它保护进入 Web 操作的路径，不能证明远端主机身份或账号权限。配置写入以仅属主模式的临时文件重命名，权限不等于凭据加密，也不替代外部身份核对。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/src/connection-trust.ts:32-40](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/connection-trust.ts#L32-L40)

宿主准入和异常拒绝。

```text
/** Whether the Host's own authenticated/trusted-host decision admits a request. */
export function connectionAdmits(connection: HostConnectionService | undefined, request: IncomingMessage): boolean {
  if (connection === undefined || typeof connection.admit !== 'function') return false
  try {
    const admission = connection.admit(request)
    return admission.rejection === undefined && 'peer' in admission && admission.peer !== undefined
  } catch {
    return false
  }
```

**依据 2 · 源码核查**：[packages/dsh-ssh/src/routes.ts:85-96](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/routes.ts#L85-L96)

路由请求门槛。

<details>
<summary>查看原文（12行）</summary>

```text
  /** Guard helper: Host connection trust or loopback fence + method check. */
  const guard = (req: IncomingMessage, res: ServerResponse, method: string): boolean => {
    if (!allowed(req)) {
      writeJson(res, 403, { error: 'forbidden: loopback-only' })
      return false
    }
    if (req.method !== method) {
      writeJson(res, 405, { error: `method not allowed: ${req.method}` })
      return false
    }
    return true
  }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-ssh/src/store.ts:585-596](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/store.ts#L585-L596)

凭据文件权限及写入路径。

<details>
<summary>查看原文（12行）</summary>

```text
  private save(file: StoreFile): void {
    const dir = dirname(this.path)
    if (!existsSync(dir)) mkdirSync(dir, { recursive: true, mode: 0o700 })
    const tmp = `${this.path}.tmp-${process.pid}-${randomBytes(4).toString('hex')}`
    // Secrets live in this file: keep it readable by the owner only. The
    // tmp file carries the 0600 mode through the rename.
    try {
      writeFileSync(tmp, JSON.stringify(file, null, 2) + '\n', { encoding: 'utf8', mode: 0o600 })
      renameSync(tmp, this.path)
    } catch (error) {
      try { unlinkSync(tmp) } catch { /* best effort */ }
      throw error
```

</details>

#### 缺口

- 没有远端身份验证的运行证据
  **影响**：需要独立确认目标身份与授权
  **进一步探讨**：仅在已核对测试机和受信宿主上复核正常操作

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量集成收益且不重跑结果未知的动作？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

用同一临时 SSH 目标及只读任务比较插件与原终端，记录连接耗时、退出码、响应正确归属和核查工时。待验证假设是给无退出码明确标未知并提醒独立回查，可以减少意外重跑。用于真实环境前先确认宿主和远端身份、权限与退出；状态不明时只回查，不扩大操作。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/package.json:27-40](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/package.json#L27-L40)

要求较新宿主并声明客户端。

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.2.3-alpha.3"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-layout"
      ],
```

</details>

**依据 2 · 源码核查**：[packages/dsh-ssh/src/engine/connection-pool.ts:766-786](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-ssh/src/engine/connection-pool.ts#L766-L786)

本地可见状态与未知缺口。

<details>
<summary>查看原文（21行）</summary>

```text
            // A caller cancellation settles as cancelled, never as a broken
            // connection: the latter would send withClient into a retry that
            // re-runs a command the caller asked to stop.
            if (aborted) {
              resolve(cancelledResult())
              return
            }
            if (typeof code !== 'number' && !timedOut) {
              // The channel closed without an exit status: the connection
              // dropped mid-flight. Reject so withClient can reconnect and
              // retry within the attempt budget.
              reject(new Error('ssh: connection lost mid-flight (channel closed without an exit status)'))
              return
            }
            resolve({
              success: code === 0,
              exitCode: code,
              timedOut,
              stdout: stdout.text,
              stderr: stderr.text,
              durationMs: Date.now() - started,
```

</details>

#### 缺口

- 无本次耗时和真实故障结果
  **影响**：不能估算节时或可靠性
  **进一步探讨**：按测试目标核对命令结果和人工成本

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
