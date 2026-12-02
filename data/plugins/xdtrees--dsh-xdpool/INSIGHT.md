# DSH XD Pool

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[81cb4e0](https://github.com/XDTrees/dsh-xdpool/tree/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae)

<!-- BEGIN META -->
[![GitHub ★ 650](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=650&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XDTrees/dsh-xdpool) [![npm 30d 20,139](https://img.shields.io/static/v1?label=npm+30d&message=20%2C139&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xdpool) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xdpool)
<!-- END META -->

> **功能**：把已获授权的模型来源与用户组合纳入 DSH，提供本地状态管理和独立备份。

> **亮点**：[Q01](#research-q01) 统一发现和组合入口，有限流前容错。

> **主要限制**：[Q02](#research-q02) 活跃凭据、备份与系统访问范围如何区分？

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
  - [Q01 · 账号池更新改变了什么模型使用流程？](#detail-section-11)
  - [Q02 · 活跃账号、备份及两个可选功能会带来哪些治理成本？](#detail-section-12)
  - [Q03 · 哪些用户适合观察，如何判断恢复价值？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 多个已有授权的来源反复切换。

宿主直接 provider 与人工列表切换。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聚合目录 | 展示模型 | 需上游授权 |
| 备份 | 保留状态副本 | 活跃数据另需保护 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与界面 | 是 | 登记和展示模型 | 无原生选模 |
| 用户授权上游 | 是 | 调用模型 | 使用原有方式 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 比较同一已授权模型任务 | 核查任务结果和费用 |
| 退出 | 复核本地状态 | 恢复原 provider |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 调用 | 按授权上游计费 | 比较和维护 | 价格未核实 |
| 管理 | 本地状态和备份 | 验证权限与恢复 | 跨平台未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录 | 宿主发现 | 真实可用率 |
| 恢复 | 有限流前处理 | 任务收益 |

> **思考**：[Q02](#research-q02) 活跃凭据、备份与系统访问范围如何区分？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 统一发现和组合入口，有限流前容错。

模型目录、拒绝分类与持久安全分开核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 活跃凭据、备份与系统访问范围如何区分？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 多来源操作者可观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码静读，跨平台与调用未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/account-store.ts、src/adapter.ts、src/aggregate.ts、src/backup-store.ts、src/file-perms.ts、src/index.ts、src/relay.ts、src/scheduler.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定插件中已有授权的普通用法及本地防护。
- 下一步：只读固定源码。

**分析版本**

- **仓库**：[XDTrees/dsh-xdpool](https://github.com/XDTrees/dsh-xdpool)
- **版本号**：3.0.7（[固定提交 81cb4e0](https://github.com/XDTrees/dsh-xdpool/tree/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 聚合可减少多来源管理时间。

只读固定源码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | test | 166 | 28368 | 19670 | 6489 | — |
| .tsx | source | 35 | 23771 | 17186 | 6211 | — |
| .ts | source | 164 | 67798 | 40347 | 25239 | — |
| .mjs | source | 75 | 8819 | 5970 | 2549 | — |
| .md | source | 5 | 3142 | — | — | 70809 |
| .js | source | 3 | 74423 | 59563 | 15851 | — |

</details>

**活跃度**

[![近30天关闭 87](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=87&color=737b86&logo=github)](https://github.com/XDTrees/dsh-xdpool/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以正式旧稿 74a80b6 的 Q01–Q03 对照 81cb4e0，核查固定目录、有限拒绝及敏感数据分层。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 账号池更新改变了什么模型使用流程？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

把已有账号池、聚合厂商与用户配置的组合接到 DSH 模型发现，分别发布有厂商来源的模型和组合条目。聚合适配对响应建立之前特定拒绝作有限重试。旧 WorkBuddy 池的有限容错未证明流中断后透明复原；在新聚合路径也未见能支持此结论的证据。调用受上游授权、接口和费用约束。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2731-2764](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/index.ts#L2731-L2764)

宿主注册模型发现

<details>
<summary>查看原文（34行）</summary>

```text
        // The model picker asks the host for a provider's catalog; answering
        // here (rather than only from the adapter's static snapshot) is what
        // makes a saved selection visible without a restart. Each region answers
        // from its own catalog — the two gateways do not advertise the same
        // roster, so one shared list would serve the wrong models to one of them.
        ctx.llm.registerModelDiscovery(XDPOOL_SETTINGS_NS, async (request: { provider?: string }) => {
          // The free lane's mapper: the picker asks for a flat shape and the
          // roster already carries the fields it wants. Narrowed rather than cast
          // so a new field on the row has to be accounted for.
          if (request.provider === XDPOOL_FREE_PROVIDER) {
            return freeCatalog.current().map(row => ({
              id: row.modelId,
              name: row.name,
              contextWindow: row.contextWindow,
              maxTokens: row.maxOutput,
              inputModalities: row.vision ? ['text', 'image'] : ['text'],
            }))
          }
          if (request.provider === XDPOOL_AGGREGATE_PROVIDER) {
            // Both row kinds answer here: a chain is a route the user can pick
            // directly, so hiding it from the picker would make it reachable only
            // by typing its id. The shared fields are read off a union rather than
            // cast, so a new field on either kind has to be accounted for.
            return aggregateCatalog.current().map(row => ({
              id: row.id,
              name: row.name,
              contextWindow: row.contextWindow,
              maxTokens: row.maxOutputTokens,
              inputModalities: row.supportsImages ? ['text', 'image'] : ['text'],
            }))
          }
          if (request.provider !== XDPOOL_PROVIDER
            && request.provider !== XDPOOL_GLOBAL_PROVIDER) return []
          const region = request.provider === XDPOOL_GLOBAL_PROVIDER ? 'global' : 'cn'
```

</details>

**依据 2 · 源码核查**：[src/adapter.ts:359-389](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/adapter.ts#L359-L389)

单厂商和组合映射到 DSH

<details>
<summary>查看原文（31行）</summary>

```text
 * different kind of record, not a differently-populated pool row.
 */
export function createWorkBuddyAdapter(options: WorkBuddyAdapterOptions): WorkBuddyAdapter {
  const { shim, catalog } = options
  const providerId = options.providerId ?? XDPOOL_PROVIDER
  const displayName = options.displayName ?? 'XD Pool'
  const aggregateCatalog = isAggregateCatalog(catalog)
  const extraRows = options.extraRows
  const buildModels = (): Model<Api>[] => {
    /**
     * No account, no catalogue — issue #204. Answered before anything else so a
     * machine that never signed in shows no group at all rather than a list of
     * models that cannot answer.
     */
    if (options.hasAccounts?.() === false) return []
    const baseUrl = `${shim.baseUrl()}/v1`
    if (extraRows !== undefined) {
      return (extraRows() ?? []).map(row => toExtraLaneModel(row, baseUrl, providerId))
    }
    if (aggregateCatalog) {
      // Narrowed per set on purpose: a third-party row and a chain row are
      // different records with different fields, and pushing both through one
      // mapper is what would let a chain row claim a provider it has none of.
      return [
        ...catalog.providerRows().map(row => toAggregateModel(row, baseUrl, providerId)),
        ...catalog.comboRows().map(row => toComboModel(row, baseUrl, providerId)),
      ]
    }
    /**
     * The models this provider LISTS — the user's tick boxes, nothing else.
     *
```

</details>

**依据 3 · 源码核查**：[src/aggregate.ts:860-900](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/aggregate.ts#L860-L900)

可重试类别只覆盖建立响应前的特定拒绝

<details>
<summary>查看原文（41行）</summary>

```text
     * Only the request-credential classes retry — `soft_rate` (429) and
     * `session_dead` (401). A `client` (400), `not_found` (404), `hard_credit`
     * (402) or `server` (5xx) failure is about the request or the account balance
     * and would fail identically on every key, so retrying would only multiply the
     * wait. Keys are tried in order and each at most once, so the attempt count is
     * bounded by how many the user pasted.
     */
    const keys = resolved.apiKeys.length === 0 ? [''] : resolved.apiKeys
    let response!: Response
    let usedKey = resolved.apiKey
    for (const [index, key] of keys.entries()) {
      usedKey = key
      // The provider's own headers, with THIS key swapped in. `defaultHeaders`
      // produced the map for key 0, so the credential entry is replaced rather
      // than the whole map rebuilt (which would drop a `user-agent` or an
      // `anthropic-beta` the provider declared).
      const headers: Record<string, string> = { ...resolved.headers, accept: 'text/event-stream' }
      if (resolved.apiKey !== '') {
        for (const [name, value] of Object.entries(headers)) {
          if (value === resolved.apiKey) headers[name] = key
        }
      }
      response = await fetch(resolved.chatUrl, {
        method: 'POST',
        headers,
        body: bodyText,
        redirect: 'error',
        signal: controller.signal,
      })
      if (response.ok) break
      const retryAfter = retryAfterMs(response)
      const refusal = await response.text().catch(() => '')
      const failure = classifyUpstream(response.status, refusal, retryAfter, key)
      const rotatable = failure.kind === 'soft_rate' || failure.kind === 'session_dead'
      if (!rotatable || index === keys.length - 1) throw failure
    }
    if (response.body === null) throw new AggregateError('server', 'the provider returned no body', response.status)
    const head = await readSseHead(response.body, controller.signal, timeoutMs)
    if (head.shape === 'empty') throw new AggregateError('server', 'the provider returned no body', response.status)
    if (head.shape === 'sse') {
      // Raw payloads, straight through: the wire's own decoder reads them, so
```

</details>

#### 缺口

- 无真实授权调用记录
  **影响**：目录覆盖和容错收益不明
  **进一步探讨**：同模型、同任务对照宿主与聚合目录

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 活跃账号、备份及两个可选功能会带来哪些治理成本？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

活跃账号仍写明文 JSON，经临时文件原子替换。现版设置类 Unix 所有者权限，已存在路径的 chmod 仅尽力，Windows 依赖环境 ACL。独立备份保存通过密文封套检查的对象并有保留轮换；这保护范围与活跃账号不同。旧文件、备份副本和有效权限都需核实。

可选局域网网关与自动化仍在。网关无保存设置时关闭并选回环地址。只有显式开启且监听配置有效时才建监听；单独校验网关访问凭据和请求范围。网关自身以 HTTP 监听，密钥保护不能替代传输保密或网络隔离。停用关闭额外监听及连接。积分自动化计时器随宿主启动、默认关闭，定时循环在未启用时直接退出，卸载停止计时。启用涉及使用已授权账号写远端状态，停止计时不撤回已发生的写入。主池观察仍限本地小样，网关与自动化是否采用须另确认，并核对上游规则和实际副作用。

#### 证据与依据

**依据 1 · 源码核查**：[src/account-store.ts:108-124](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/account-store.ts#L108-L124)

活跃账号 JSON 和原子替换

<details>
<summary>查看原文（17行）</summary>

```text
export async function saveStoredAccounts(path: string, accounts: readonly WorkBuddyAccount[]): Promise<void> {
  const stored: StoredAccount[] = accounts.map(account => ({
    id: account.id,
    label: account.label,
    credential: account.credential,
    savedAtMs: Date.now(),
  }))
  const document = JSON.stringify({ version: 1, accounts: stored }, null, 2) + '\n'
  // Owner-only: this file carries `accessToken` / `refreshToken` verbatim, and a
  // plain writeFile leaves it at the process umask (typically 0644, readable by
  // every other user on the host). The mode is applied when the TEMP file is
  // created, so the rename carries it to the destination — no window where the
  // real path exists with the old permissions.
  await ensureSecretDir(join(path, '..'))
  const tmp = `${path}.tmp`
  await writeSecretFile(tmp, document)
  await rename(tmp, path)
```

</details>

**依据 2 · 源码核查**：[src/file-perms.ts:36-91](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/file-perms.ts#L36-L91)

POSIX 权限及尽力收紧

<details>
<summary>查看原文（56行）</summary>

```text

/** Owner-only, for a file that holds a secret. */
const SECRET_FILE_MODE = 0o600
/** Owner-only, for the directory that holds them. */
const SECRET_DIR_MODE = 0o700

/**
 * True on a platform where POSIX modes are meaningful.
 *
 * Computed through a `typeof process` guard rather than read straight off the
 * global: this module is host-only in intent, but `store.ts` imports it and the
 * browser bundle imports `store.ts` for its row types, so the module body DOES
 * get bundled for the browser. A bare `process.platform` there throws
 * `ReferenceError: process is not defined` at first render — and it is the kind
 * of failure that only shows up in the packaged app.
 */
const POSIX = typeof process === 'undefined' ? false : process.platform !== 'win32'

/**
 * Create the directory a secret lives in, owner-only.
 *
 * `recursive` so a fresh install works, and the mode applies to every directory
 * this call creates. An existing directory keeps its mode — `mkdir` does not
 * change what is already there — so `chmod` runs too, best-effort: tightening a
 * directory that a previous version created permissively is exactly the case
 * worth fixing, and a failure is not worth aborting a save over.
 */
export async function ensureSecretDir(dir: string): Promise<void> {
  await mkdir(dir, { recursive: true, ...POSIX ? { mode: SECRET_DIR_MODE } : {} })
  if (!POSIX) return
  try {
    await chmod(dir, SECRET_DIR_MODE)
  } catch {
    // A directory we do not own, or a filesystem without modes. The file mode
    // below is the protection that matters; a directory that cannot be tightened
    // must not fail the write.
  }
}

/**
 * Write `contents` to `path` with owner-only permissions.
 *
 * Not atomic on its own — callers that need the crash-safe temp+rename dance keep
 * doing it and just route the temp write through here, which is why the mode is
 * applied at creation: the rename then carries it to the final file.
 */
export async function writeSecretFile(path: string, contents: string): Promise<void> {
  await writeFile(path, contents, POSIX ? { encoding: 'utf8', mode: SECRET_FILE_MODE } : 'utf8')
  if (!POSIX) return
  try {
    // Covers a destination that already existed with looser permissions, and a
    // filesystem that ignored the creation mode.
    await chmod(path, SECRET_FILE_MODE)
  } catch {
    // Best effort, as above.
  }
```

</details>

**依据 3 · 源码核查**：[src/backup-store.ts:137-157](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/backup-store.ts#L137-L157)

只写通过密文信封检查的备份对象并轮换

<details>
<summary>查看原文（21行）</summary>

```text
export async function saveBackup(
  envelope: unknown,
  accounts: number,
  dir: string = backupsDir(),
): Promise<StoredBackup> {
  if (!isEnvelope(envelope)) throw new Error('not an encrypted backup envelope')
  const count = Number.isFinite(accounts) && accounts >= 0 ? Math.min(Math.trunc(accounts), 999_999) : 0
  const ms = Date.now()
  const id = `${String(ms)}-${randomBytes(3).toString('hex')}`
  const text = JSON.stringify(envelope, null, 2)
  await ensureSecretDir(dir)
  const target = join(dir, `${id}.a${String(count)}.json`)
  const temp = `${target}.tmp`
  await writeSecretFile(temp, text)
  await rename(temp, target)
  // 超出上限就删最旧的。
  const all = await listBackups(dir)
  for (const extra of all.slice(MAX_BACKUPS)) {
    await deleteBackup(extra.id, dir).catch(() => false)
  }
  return { id, createdAt: new Date(ms).toISOString(), size: Buffer.byteLength(text), accounts: count }
```

</details>

**依据 4 · 源码核查**：[src/index.ts:139-148](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/index.ts#L139-L148)

可选网关默认关闭及回环

<details>
<summary>查看原文（10行）</summary>

```text
function relaySettingsOf(store: AggregateStore): RelaySettings {
  const saved = store.relay ?? {}
  const host = RELAY_HOSTS.includes(saved.host ?? '') ? saved.host ?? RELAY_HOSTS[0] ?? '127.0.0.1' : RELAY_HOSTS[0] ?? '127.0.0.1'
  return {
    enabled: saved.enabled === true,
    host,
    port: saved.port ?? RELAY_DEFAULT_PORT,
    key: saved.key ?? '',
  }
}
```

</details>

**依据 5 · 源码核查**：[src/relay.ts:301-311](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/relay.ts#L301-L311)

网关以 HTTP 创建监听

<details>
<summary>查看原文（11行）</summary>

```text
  const start = (host: string, port: number): Promise<void> =>
    new Promise<void>(resolve => {
      const next = createServer(handle)
      const fail = (error: unknown): void => {
        const raw = error instanceof Error ? error.message : String(error)
        bindError = explainBindFailure(raw, host, port)
        logger?.warn(`xdpool relay: cannot bind ${host}:${port} — ${raw}`)
        next.close(() => resolve())
      }
      next.once('error', fail)
      next.listen(port, host, () => {
```

</details>

**依据 6 · 源码核查**：[src/relay.ts:340-356](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/relay.ts#L340-L356)

关闭与鉴权及请求范围

<details>
<summary>查看原文（17行）</summary>

```text
    // Switch before key: a disabled relay holds no listener, so this only fires
    // for a request already in flight when the user turned it off — and there,
    // 503 says "off" where a 401 would tell the client its key is stale and
    // prompt for one that would not help.
    if (!settings.enabled) {
      writeJson(res, 503, 'relay_disabled', 'the XD Pool LAN relay is switched off')
      return
    }
    if (!keyMatches(bearerOf(req), settings.key)) {
      writeJson(res, 401, 'relay_unauthorized', 'a valid XD Pool relay key is required')
      return
    }
    const path = (req.url ?? '').split('?')[0] ?? ''
    if (!RELAY_FORWARDED_PATHS.has(path)) {
      writeJson(res, 404, 'relay_no_route', `${path} is not a path this relay forwards`)
      return
    }
```

</details>

**依据 7 · 源码核查**：[src/relay.ts:411-425](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/relay.ts#L411-L425)

按启用状态创建或关闭监听

<details>
<summary>查看原文（15行）</summary>

```text
  const sync = async (): Promise<void> => {
    const settings = settingsOf()
    const target = bindTarget(settings)
    if (!settings.enabled || target === undefined) {
      await stop()
      bindError =
        settings.enabled && target === undefined
          ? `port ${settings.port} is not a port this relay can bind`
          : ''
      return
    }
    if (satisfied(target.host, target.port)) return
    await stop()
    await start(target.host, target.port)
  }
```

</details>

**依据 8 · 源码核查**：[src/index.ts:663-672](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/index.ts#L663-L672)

积分自动化默认开关与远端活动范围

<details>
<summary>查看原文（10行）</summary>

```text
const automationSchema = z.object({
  enabled: z.boolean().default(false).description('Run the daily points automation'),
  checkinHours: z.array(z.number().step(1).min(0).max(23)).description('Local hours for the daily check-in'),
  reportHours: z.array(z.number().step(1).min(0).max(23)).description('Local hours for the activity report (runs before tasks)'),
  taskHours: z.array(z.number().step(1).min(0).max(23)).description('Local hours for task enrolment and claiming'),
  streakHours: z.array(z.number().step(1).min(0).max(23)).description('Local hours for streak redemption'),
  travelHours: z.array(z.number().step(1).min(0).max(23)).description('Local hours for the buddy travel loop'),
  compensationHours: z.array(z.number().step(1).min(0).max(23)).description('Local hours for the outage-compensation claim'),
  exhaustCooldownMs: z.number().step(1).min(1000).description('How long a spent account rests, in milliseconds'),
})
```

</details>

**依据 9 · 源码核查**：[src/index.ts:1575-1587](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/index.ts#L1575-L1587)

卸载关闭监听与调度器

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.effect(() => () => {
    stopped = true
    // Before the shim it points at: a relay must not outlive the listener it
    // forwards to, or it keeps accepting requests it can only answer with 502.
    void relay.close()
    void shims.cn.close()
    void shims.global.close()
    // The scheduler holds a timer; stop it before the shims so a tick in flight
    // cannot reach an upstream client whose base has already gone.
    core.scheduler.stop()
    // Same reason: the Doubao automation holds a timer, and a pass filing a claim after the
    // plugin is gone would report into nothing.
    doubaoAutomation.stop()
```

</details>

**依据 10 · 源码核查**：[src/index.ts:2264-2267](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/index.ts#L2264-L2267)

宿主启动计时器，与已启用不同

```text
  // Start the automation last, once every runtime object exists: a tick firing
  // immediately must not find a half-applied core. The scheduler no-ops while
  // `enabled` is false, so this is safe on an install that never opened the card.
  core.scheduler.start()
```

**依据 11 · 源码核查**：[src/scheduler.ts:959-972](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/scheduler.ts#L959-L972)

定时任务的关闭与忙碌保护

<details>
<summary>查看原文（14行）</summary>

```text
  private async tick(): Promise<void> {
    if (!this.enabled || this.stopped || this.busy) return
    this.busy = true
    try {
      const now = this.now()
      const slot = slotKey(now)
      const today = dayKey(now)
      for (const kind of JOB_KINDS) {
        if (this.stopped) return
        // Throttle only: never start the same job twice inside one clock hour.
        // This is NOT the schedule ledger — that is `firedSlots`, checked by
        // `dueSlot` below. Tying the throttle to the ledger is what let a
        // catch-up run consume a slot it had not actually been scheduled for.
        if (this.states[kind].lastFiredHour === slot) continue
```

</details>

#### 缺口

- 未验真实权限与恢复
  **影响**：旧副本和跨平台隔离效果未知
  **进一步探讨**：以专用测试配置核验权限、备份和恢复
- 未验网关实际网络隔离、兼容环境与自动化副作用
  **影响**：访问范围、预计费用及上游许可仍需确认
  **进一步探讨**：在隔离环境核对正常授权的访问边界与停用清理

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些用户适合观察，如何判断恢复价值？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

已有多个已获授权来源且能管理本地敏感数据的操作者可比较原 provider 与聚合目录下同任务结果。须核调用成本、厂商授权、备份和清理；宿主释放 provider 后仍需核对本地账号状态。只需单一稳定来源时原 provider 维护负担较轻。

#### 证据与依据

**依据 1 · 源码核查**：[src/aggregate.ts:860-900](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/aggregate.ts#L860-L900)

可重试类别只覆盖建立响应前的特定拒绝

<details>
<summary>查看原文（41行）</summary>

```text
     * Only the request-credential classes retry — `soft_rate` (429) and
     * `session_dead` (401). A `client` (400), `not_found` (404), `hard_credit`
     * (402) or `server` (5xx) failure is about the request or the account balance
     * and would fail identically on every key, so retrying would only multiply the
     * wait. Keys are tried in order and each at most once, so the attempt count is
     * bounded by how many the user pasted.
     */
    const keys = resolved.apiKeys.length === 0 ? [''] : resolved.apiKeys
    let response!: Response
    let usedKey = resolved.apiKey
    for (const [index, key] of keys.entries()) {
      usedKey = key
      // The provider's own headers, with THIS key swapped in. `defaultHeaders`
      // produced the map for key 0, so the credential entry is replaced rather
      // than the whole map rebuilt (which would drop a `user-agent` or an
      // `anthropic-beta` the provider declared).
      const headers: Record<string, string> = { ...resolved.headers, accept: 'text/event-stream' }
      if (resolved.apiKey !== '') {
        for (const [name, value] of Object.entries(headers)) {
          if (value === resolved.apiKey) headers[name] = key
        }
      }
      response = await fetch(resolved.chatUrl, {
        method: 'POST',
        headers,
        body: bodyText,
        redirect: 'error',
        signal: controller.signal,
      })
      if (response.ok) break
      const retryAfter = retryAfterMs(response)
      const refusal = await response.text().catch(() => '')
      const failure = classifyUpstream(response.status, refusal, retryAfter, key)
      const rotatable = failure.kind === 'soft_rate' || failure.kind === 'session_dead'
      if (!rotatable || index === keys.length - 1) throw failure
    }
    if (response.body === null) throw new AggregateError('server', 'the provider returned no body', response.status)
    const head = await readSseHead(response.body, controller.signal, timeoutMs)
    if (head.shape === 'empty') throw new AggregateError('server', 'the provider returned no body', response.status)
    if (head.shape === 'sse') {
      // Raw payloads, straight through: the wire's own decoder reads them, so
```

</details>

**依据 2 · 源码核查**：[src/account-store.ts:108-124](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/account-store.ts#L108-L124)

活跃账号 JSON 和原子替换

<details>
<summary>查看原文（17行）</summary>

```text
export async function saveStoredAccounts(path: string, accounts: readonly WorkBuddyAccount[]): Promise<void> {
  const stored: StoredAccount[] = accounts.map(account => ({
    id: account.id,
    label: account.label,
    credential: account.credential,
    savedAtMs: Date.now(),
  }))
  const document = JSON.stringify({ version: 1, accounts: stored }, null, 2) + '\n'
  // Owner-only: this file carries `accessToken` / `refreshToken` verbatim, and a
  // plain writeFile leaves it at the process umask (typically 0644, readable by
  // every other user on the host). The mode is applied when the TEMP file is
  // created, so the rename carries it to the destination — no window where the
  // real path exists with the old permissions.
  await ensureSecretDir(join(path, '..'))
  const tmp = `${path}.tmp`
  await writeSecretFile(tmp, document)
  await rename(tmp, path)
```

</details>

**依据 3 · 源码核查**：[src/backup-store.ts:137-157](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/backup-store.ts#L137-L157)

只写通过密文信封检查的备份对象并轮换

<details>
<summary>查看原文（21行）</summary>

```text
export async function saveBackup(
  envelope: unknown,
  accounts: number,
  dir: string = backupsDir(),
): Promise<StoredBackup> {
  if (!isEnvelope(envelope)) throw new Error('not an encrypted backup envelope')
  const count = Number.isFinite(accounts) && accounts >= 0 ? Math.min(Math.trunc(accounts), 999_999) : 0
  const ms = Date.now()
  const id = `${String(ms)}-${randomBytes(3).toString('hex')}`
  const text = JSON.stringify(envelope, null, 2)
  await ensureSecretDir(dir)
  const target = join(dir, `${id}.a${String(count)}.json`)
  const temp = `${target}.tmp`
  await writeSecretFile(temp, text)
  await rename(temp, target)
  // 超出上限就删最旧的。
  const all = await listBackups(dir)
  for (const extra of all.slice(MAX_BACKUPS)) {
    await deleteBackup(extra.id, dir).catch(() => false)
  }
  return { id, createdAt: new Date(ms).toISOString(), size: Buffer.byteLength(text), accounts: count }
```

</details>

**依据 4 · 源码核查**：[src/index.ts:2714-2739](https://github.com/XDTrees/dsh-xdpool/blob/81cb4e0fa08d4ee46eac9d9308c09a13844cf7ae/src/index.ts#L2714-L2739)

注册资源有释放路径

<details>
<summary>查看原文（26行）</summary>

```text
        /** Release everything the providers registered, once. */
        const releaseProviders = (): void => {
          releaseAdapterCn?.()
          releaseAdapterGlobal?.()
          releaseAdapterAggregate?.()
          releaseAdapterFree?.()
          releaseAdapterDoubao?.()
          releaseAdapterMarvis?.()
          releaseAdapterAstudio?.()
          releaseDirectory?.()
        }
        try {
          ctx.effect(() => releaseProviders)
        } catch {
          // The plugin was disposed while registering; release immediately.
          releaseProviders()
        }
        // The model picker asks the host for a provider's catalog; answering
        // here (rather than only from the adapter's static snapshot) is what
        // makes a saved selection visible without a restart. Each region answers
        // from its own catalog — the two gateways do not advertise the same
        // roster, so one shared list would serve the wrong models to one of them.
        ctx.llm.registerModelDiscovery(XDPOOL_SETTINGS_NS, async (request: { provider?: string }) => {
          // The free lane's mapper: the picker asks for a flat shape and the
          // roster already carries the fields it wants. Narrowed rather than cast
          // so a new field on the row has to be accounted for.
```

</details>

#### 缺口

- 没有任务完成率和跨平台恢复数据
  **影响**：无法判断长期迁移收益
  **进一步探讨**：固定测试配置比较同任务、成本及撤回

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
