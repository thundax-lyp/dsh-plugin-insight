# DSH Locus Bridge

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[40f6a1d](https://github.com/Kide-Lee/dsh-locus-bridge/tree/40f6a1df76def2fea2c274d19680dfc33ceb8376)

<!-- BEGIN META -->
[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Kide-Lee/dsh-locus-bridge)
<!-- END META -->

> **功能**：从 DSH 连接本机 Unity 编辑器，查询项目和资产并支持受控编辑。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持用宿主工具追查资产及修订。

> **主要限制**：[Q02](#research-q02) 确认固定 Unity 正常结果显式带 applied/persisted，异常另走错误信封。JS 对成功信封内缺失状态字段会报真；Unity 主线程超时也未撤销已排队动作。实际写入必须逐文件重读核对，第 [Q03](#research-q03) 题的编辑器依赖也需独立验收。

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
  - [Q01 · DSH 怎样访问正在运行的 Unity 项目？](#detail-section-11)
  - [Q02 · 资产变更如何携带基线，失败后应看什么？](#detail-section-12)
  - [Q03 · 可用性不足时缺调用、测试还是编辑器本身？](#detail-section-13)
  - [Q04 · 怎样检验桥接是否让 Unity 查资料更轻？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 Unity 与 DSH 间反复查资产、场景或项目状态。

在 Unity 中查看、修改并手工记录属性。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 资产查询 | 读取项目及 revision | 需可用 broker |
| 编辑回执 | 返回应用及持久化标志 | 字段缺失默认真，需逐文件回读 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 与本机 Unity | 注册工具和编辑任务 | 不能查询资产 |
| Locus broker 和项目包 | 与编辑器通信 | 安装成功也可能无可用连接 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 连接 | 打开自有样例工程 | 能识别目标 |
| 读取 | 核对资产路径和 revision | 回读与编辑器一致 |
| 退出 | 移除插件入口并保留项目 | 恢复原 Unity 流程 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 独立宿主与测试数据 | 配置和依赖待验证 |
| 持续 | 模型、服务或本地资源 | 人工验收及异常处理未测 |
| 退出 | 保留原始资料和记录 | 回到原流程前核查结果 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 资产查询 | 读取项目及 revision | 需可用 broker |
| 编辑回执 | 返回应用及持久化标志 | 字段缺失默认真，需逐文件回读 |

> **思考**：[Q02](#research-q02) 确认固定 Unity 正常结果显式带 applied/persisted，异常另走错误信封。JS 对成功信封内缺失状态字段会报真；Unity 主线程超时也未撤销已排队动作。实际写入必须逐文件重读核对，第 [Q03](#research-q03) 题的编辑器依赖也需独立验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持用宿主工具追查资产及修订。

[Q02](#research-q02) 将资产 revision 与编辑会话连接，并核查 Unity 回执字段、异常恢复与主线程超时。当前客户端对缺字段采用乐观默认值。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 确认固定 Unity 正常结果显式带 applied/persisted，异常另走错误信封。JS 对成功信封内缺失状态字段会报真；Unity 主线程超时也未撤销已排队动作。实际写入必须逐文件重读核对，第 [Q03](#research-q03) 题的编辑器依赖也需独立验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先以隔离的小型任务核对行为和退出条件。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查宿主、资产通信及 Unity 正常、恢复失败和超时分支。固定源码的显式字段不能证明所有部署响应都一致，未进行编辑器实跑。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.js、README.en.md、src/asset-api.js、src/client-pool.js、src/execute.js、payload/locus_unity/Editor/LocusBridge.AssetApi.cs、payload/locus_unity/Editor/LocusBridge.PropertyTree.cs、src/locus-client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未运行 Unity、连接 broker、执行代码或写资产。
- 下一步：先用隔离空工程验证只读与重连。更新前后记录各文件 revision 与磁盘字节，并对照显式状态、字段缺失、错误和超时回执。

**分析版本**

- **仓库**：[Kide-Lee/dsh-locus-bridge](https://github.com/Kide-Lee/dsh-locus-bridge)
- **版本号**：1.1.0（[固定提交 40f6a1d](https://github.com/Kide-Lee/dsh-locus-bridge/tree/40f6a1df76def2fea2c274d19680dfc33ceb8376)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 假设绑定实例与修订可减少域重载后的误读。

先用隔离空工程验证只读与重连。更新前后记录各文件 revision 与磁盘字节，并对照显式状态、字段缺失、错误和超时回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 3427 | — | — | 44587 |
| .js | source | 69 | 38626 | 28943 | 7579 | — |
| .mjs | source | 16 | 3055 | 2428 | 414 | — |
| .js | test | 42 | 15165 | 12642 | 1400 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Kide-Lee/dsh-locus-bridge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Kide-Lee/dsh-locus-bridge/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Kide-Lee/dsh-locus-bridge/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查宿主与 Unity broker、素材读写、失败及兼容。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 怎样访问正在运行的 Unity 项目？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合在编辑器内反复检查素材和场景的开发者。Cordis 装配模型工具，工具和本地 broker 通信，Web 另有资产侧栏。相比在 Unity 和 DSH 之间人工复制属性，工具可直接读取资产引用和 revision；Unity 编辑器和 broker 仍是执行目标。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:8-14](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/cordis.patch.yml#L8-L14)

入口和 Web 能力。

```text
# One row is enough: the entry point registers the tools everywhere, and mounts
# the right-Sidebar asset routes through `ctx.inject(['webServer','connection'])`
# — so a CLI/TUI Host (which has neither service) simply gets no routes, while
# `dsh web` gets both the tools and the tab type.
- insert:
    - id: dsh-locus-bridge
      name: dsh-locus-bridge
```

**依据 2 · 源码核查**：[src/index.js:125-155](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/index.js#L125-L155)

实际模型工具注册。

<details>
<summary>查看原文（31行）</summary>

```text
    const features = effectiveFeatures()
    for (const dispose of toolDisposers) {
      try {
        dispose()
      } catch {
        // A registry that already dropped the entry is not an error here.
      }
    }
    toolDisposers = registryDefinitions().map((definition) => ctx.tools.register(definition))
    if (csharpWasEnabled && !features.csharp) {
      shutdownCsharpPool().catch(() => {})
    }
    csharpWasEnabled = features.csharp
    return toolDisposers.length
  }
  syncTools()

  // One listener is enough for both entry points: the settings route calls
  // `saveSettings`, which notifies every subscriber, so the route must NOT also
  // call `syncTools` directly or one save would re-register the whole catalog
  // twice. The route only needs to know whether the notification left the Host
  // in the new state, which it learns by re-reading the effective switches.
  const stopListening = onSettingsChanged(() => {
    try {
      syncTools()
    } catch (error) {
      // A failed re-registration must surface: the page said the switch took
      // effect. `console` is the only channel a plugin has that does not depend
      // on a service this plugin already failed to use.
      console.error(`[dsh-locus-bridge] could not apply the tool switches: ${error?.message ?? error}`)
    }
```

</details>

**依据 3 · 源码核查**：[README.en.md:20-31](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/README.en.md#L20-L31)

本地协议及编辑器角色。

<details>
<summary>查看原文（12行）</summary>

```text
## How it works

Locus is not an ordinary "client / server" structure. **The Unity side is the server**: the `locus_unity_native`
Rust dll is loaded in-process by the editor, exposing a named pipe (Windows) or a Unix domain socket
(Linux/macOS), and because the dll itself stays resident, it survives domain reloads. The Locus desktop app is a
client of that socket, and so is this plugin — it implements the same "one JSON per line" protocol, so the Unity
side needs no code changes.

A request looks like `{"id": "...", "type": "<command>", "message": "<string>"}`, and responses carry `reply_to`,
so one connection can multiplex concurrent calls. Error codes such as `managed_reloading` or
`native_request_timed_out` mean the request was **not executed** and can be retried safely; the client relies on
exactly this distinction to reconnect across a domain reload instead of declaring the call dead.
```

</details>

**依据 4 · 源码核查**：[src/asset-api.js:138-153](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/asset-api.js#L138-L153)

实际读取。

<details>
<summary>查看原文（16行）</summary>

```text
/** `action: read` → validated snapshot JSON. */
export async function readAsset(target, path) {
  const assetPath = String(path ?? '').trim().replaceAll('\\', '/')
  if (!assetPath.startsWith('Assets/')) throw new Error('path must be a project-relative Assets/ path.')
  return withClient(
    target,
    async (client) => {
      const envelope = await client.call('asset_api', JSON.stringify({ action: 'read', path: assetPath }), {
        timeoutMs: 60_000,
      })
      const snapshot = parseJson(envelope.message, 'asset_api read')
      if (!snapshot.revision) throw new Error('asset_api read returned no revision.')
      return snapshot
    },
    { exclusive: true },
  )
```

</details>

#### 缺口

- 未连接编辑器
  **影响**：项目发现与端侧可用性未知
  **进一步探讨**：以自有空工程读取一个文本资产。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 资产变更如何携带基线，失败后应看什么？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

读取要求取得 revision。写入在 owner 编辑会话内走独占调用，提交按文件记录的 expected_revision，回传事务和撤销所需的先前信息，最后尝试释放会话。固定 Unity 实现会先暂存并再次检查磁盘字节，完成保存、重读以及结果构造后，apply_batch 的正常响应明确带顶层 applied:true、persisted:true 及逐文件结果。同一构造函数用于预览时会写 false。编辑阶段失败会尝试 undo 与恢复己方写入的字节；遇到恢复失败、内容无法归属或外部改动，会抛出 recovery_required，不会从这个异常分支生成正常成功对象。主线程包装器将异常和超时转换成错误信封，JS 的 call 会抛出；但超时分支未取消已投递的主线程工作，因此错误回执也不能证明没有写入。

JS 仅以 result.applied !== false 与 result.persisted !== false 生成两个布尔值。两个字段缺失、为 null 或任何其他非 false 值，只要成功信封里的 JSON 能解析为可访问属性的值，就可能被表述为成功。固定 C# 的正常 apply_batch 路径明确带字段；未证明其他已部署版本的 broker、兼容层、错误或部分回执一定遵循同一契约。需要以当前 editor 的逐文件快照、磁盘重读及 revision 核实，而不能只用两字段或可空的 transaction_id 验收。非独占请求的重试也不能外推到独占写入。

#### 证据与依据

**依据 1 · 源码核查**：[src/asset-api.js:27-47](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/asset-api.js#L27-L47)

写请求的 revision 与路径条件。

<details>
<summary>查看原文（21行）</summary>

```text
  if (!Array.isArray(edits) || edits.length === 0) throw new Error('edits must be a non-empty array.')
  const entries = []
  const byPath = new Map()
  for (const [index, edit] of edits.entries()) {
    if (!edit || typeof edit !== 'object') throw new Error(`edits[${index}] must be an object.`)
    const path = String(edit.path ?? snapshot.path ?? '').trim().replaceAll('\\', '/')
    if (!path.startsWith('Assets/')) throw new Error(`edits[${index}].path must be inside Assets/.`)
    const operation = edit.operation && typeof edit.operation === 'object' ? edit.operation : null
    const op = String(operation?.op ?? 'set')
    if (!ATOMIC_OPS.has(op)) throw new Error(`edits[${index}].operation.op '${op}' is not supported.`)
    const objectId = String(operation?.object_id ?? '').trim()
    const propertyPath = String(operation?.property_path ?? '').trim()
    if (!objectId) throw new Error(`edits[${index}].operation.object_id is required.`)
    if (!propertyPath) throw new Error(`edits[${index}].operation.property_path is required.`)
    let entry = byPath.get(path)
    if (!entry) {
      entry = { path, expected_revision: String(edit.expected_revision ?? snapshot.revision), operations: [] }
      byPath.set(path, entry)
      entries.push(entry)
    }
    entry.operations.push(toWireOperation(op, objectId, propertyPath, operation))
```

</details>

**依据 2 · 源码核查**：[src/asset-api.js:156-187](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/asset-api.js#L156-L187)

JS 对回执只排除显式 false，缺字段默认真；调用结束释放编辑会话。

<details>
<summary>查看原文（32行）</summary>

```text
/**
 * Apply edits inside one owner edit session. Returns the Unity result plus an
 * undo token (the previous revision per file) that `undoAssetEdit` can restore.
 */
export async function applyAssetEdits(target, { snapshot, edits, owner, touchBarrier, undoBarrier }) {
  const request = buildApplyRequest({ snapshot, edits })
  return touchBarrier(async () => {
    const session = await openEditSession(target, owner)
    try {
      const envelope = await withClient(
        target,
        (client) =>
          client.call('asset_api', JSON.stringify(request), { timeoutMs: 180_000 }),
        { exclusive: true },
      )
      const result = parseJson(envelope.message, 'asset_api apply_batch')
      const previous = request.entries.map((entry) => ({
        path: entry.path,
        expected_revision: entry.expected_revision,
        operations_count: entry.operations.length,
      }))
      return {
        applied: result.applied !== false,
        persisted: result.persisted !== false,
        transaction_id: result.transaction_id ?? null,
        timings: result.timings ?? null,
        undo: { kind: 'asset', previous, snapshot_revision: snapshot.revision },
      }
    } finally {
      await session.release()
    }
  }).finally(() => undoBarrier?.())
```

</details>

**依据 3 · 源码核查**：[src/client-pool.js:181-198](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/client-pool.js#L181-L198)

独占与可重试条件。

<details>
<summary>查看原文（18行）</summary>

```text
    try {
      return await fn(client)
    } catch (error) {
      if (!(error instanceof LocusError)) throw error
      const transportLoss = error.code === undefined && !client.connected
      // Two different questions, deliberately separate (upstream keeps them
      // apart too): `notExecuted` = "safe to replay", `isReloading` = "the
      // editor is between domains, so try again shortly". A reload boundary is
      // NOT in NOT_EXECUTED (`domain_reload_interrupted` may have reached the
      // executor), which is why keying the retry on notExecuted alone left
      // every tool except recompile failing right after a compile.
      const reloadBoundary = isReloading(error.code)
      const retryable = !exclusive && (error.notExecuted || transportLoss || reloadBoundary)
      if (!retryable || attempt >= TRANSIENT_RETRY_ATTEMPTS) throw decorate(error)
      if (Date.now() >= deadline) throw decorate(error)
      // Wait for the bridge to actually become ready, not a fixed nap: a domain
      // reload lasts as long as it lasts, and retrying into the same window just
      // burns the attempt budget (3 quick retries finished in ~1s and reported
```

</details>

**依据 4 · 源码核查**：[payload/locus_unity/Editor/LocusBridge.AssetApi.cs:82-96](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/payload/locus_unity/Editor/LocusBridge.AssetApi.cs#L82-L96)

资产操作经主线程执行并拒绝忙碌编辑器。

<details>
<summary>查看原文（15行）</summary>

```text
        private static Task<PipeEnvelope> HandleAssetApi(string requestId, string message)
        {
            return RunPropertyTreeOnMainThread(requestId, "asset_api", delegate
            {
                using (LocusAssetApiSaveGuard.Protect())
                    return ExecuteAssetApiRequest(message);
            });
        }

        private static string ExecuteAssetApiRequest(string message)
        {
                AssetApiRequest request = DeserializeJson<AssetApiRequest>(message);
                if (request == null) throw new Exception("invalid_request: empty asset request");
                if (EditorApplication.isPlayingOrWillChangePlaymode || EditorApplication.isCompiling || EditorApplication.isUpdating)
                    throw new Exception("editor_busy: live asset access requires an idle editor in edit mode");
```

</details>

**依据 5 · 源码核查**：[payload/locus_unity/Editor/LocusBridge.AssetApi.cs:122-125](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/payload/locus_unity/Editor/LocusBridge.AssetApi.cs#L122-L125)

apply_batch 进入编辑处理。

```text
                if (request.action == "disk_apply") return ExecuteAssetApiDiskEdits(request);
                if (request.action != "read") return ExecuteAssetApiEdits(request);
                using (AssetApiScope scope = OpenAssetApiScope(request.path))
                {
```

**依据 6 · 源码核查**：[payload/locus_unity/Editor/LocusBridge.AssetApi.cs:498-513](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/payload/locus_unity/Editor/LocusBridge.AssetApi.cs#L498-L513)

预览回执和实际执行前的磁盘重读。

<details>
<summary>查看原文（16行）</summary>

```text
                                ? "unsupported_capability: inherited Prefab fields require an effective-value adapter"
                                : "object_not_found: " + operation.object_id);
                        SerializedProperty property = FindAssetApiProperty(item, operation.property_path);
                        if (property == null) throw new Exception("property_not_found: " + operation.property_path);
                        ApplyAssetApiOperation(scope, item, property, operation);
                        changed.Add(item);
                    }
                    results.Add(AssetApiEditResult(scope, revision, operations.Length, false));
                }
                if (previewOnly) return AssetApiBatchResult(batch, false, results);
                for (int n = 0; n < scopes.Count; n++)
                    if (!File.ReadAllBytes(scopes[n].absolutePath).SequenceEqual(originals[n]))
                        throw new Exception("revision_conflict: asset file changed while staging edits");
                Undo.IncrementCurrentGroup();
                int undoGroup = Undo.GetCurrentGroup();
                Undo.SetCurrentGroupName("Locus Asset API");
```

</details>

**依据 7 · 源码核查**：[payload/locus_unity/Editor/LocusBridge.AssetApi.cs:539-585](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/payload/locus_unity/Editor/LocusBridge.AssetApi.cs#L539-L585)

正常保存回读，失败尝试恢复并按结果抛错。

<details>
<summary>查看原文（47行）</summary>

```text
                                PrefabUtility.RecordPrefabInstancePropertyModifications(item.target);
                            MarkPropertyTreeObjectDirty(item.target);
                        }
                        savingAttempted.Add(scopes[n]);
                        SaveAssetApiScope(scopes[n], changes[n]);
                        persistedBytes[scopes[n]] = File.ReadAllBytes(scopes[n].absolutePath);
                    }
                    results.Clear();
                    for (int n = 0; n < scopes.Count; n++)
                    {
                        foreach (AssetApiObject item in scopes[n].objects) item.serialized.Update();
                        results.Add(AssetApiEditResult(scopes[n], revisions[n], (entries[n].operations ?? new AssetApiOperation[0]).Length, true));
                    }
                    Undo.CollapseUndoOperations(undoGroup);
                    return AssetApiBatchResult(batch, true, results);
                }
                catch (Exception failure)
                {
                    var recoveryErrors = new List<string>();
                    bool undoSucceeded = false;
                    try { Undo.RevertAllDownToGroup(undoGroup); undoSucceeded = true; }
                    catch (Exception undoFailure) { recoveryErrors.Add("undo: " + undoFailure.Message); }
                    try { AssetDatabase.ReleaseCachedFileHandles(); }
                    catch (Exception releaseFailure) { recoveryErrors.Add("file handles: " + releaseFailure.Message); }
                    for (int n = 0; n < scopes.Count; n++)
                    {
                        AssetApiScope scope = scopes[n];
                        try
                        {
                            byte[] current = File.ReadAllBytes(scope.absolutePath);
                            byte[] ownBytes;
                            if (!current.SequenceEqual(originals[n]))
                            {
                                if (persistedBytes.TryGetValue(scope, out ownBytes) && current.SequenceEqual(ownBytes))
                                    AssetApiReplaceFile(scope.absolutePath, originals[n], ownBytes);
                                else recoveryErrors.Add((savingAttempted.Contains(scope) ? "unknown or externally changed persisted bytes: " : "external change preserved: ") + scope.path);
                            }
                        }
                        catch (Exception restoreFailure) { recoveryErrors.Add(scope.path + ": " + restoreFailure.Message); }
                        foreach (AssetApiObject item in changes[n])
                            if (undoSucceeded && undoTargets.Contains(item) && !item.dirty) EditorUtility.ClearDirty(item.target);
                    }
                    if (recoveryErrors.Count != 0) throw new Exception("recovery_required: " + failure.Message + "; " + string.Join("; ", recoveryErrors));
                    throw;
                }
            }
            finally { foreach (AssetApiScope scope in scopes) scope.Dispose(); }
```

</details>

**依据 8 · 源码核查**：[payload/locus_unity/Editor/LocusBridge.AssetApi.cs:588-600](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/payload/locus_unity/Editor/LocusBridge.AssetApi.cs#L588-L600)

正常结果显式写入 applied/persisted。

<details>
<summary>查看原文（13行）</summary>

```text
        private static Dictionary<string, object> AssetApiEditResult(AssetApiScope scope, string revision, int count, bool applied)
        {
            return new Dictionary<string, object> { { "path", scope.path }, { "applied", applied }, { "persisted", applied },
                { "snapshot", ReadAssetApiSnapshot(scope) }, { "previous_revision", revision },
                { "operations_count", count }, { "diagnostics", new object[0] } };
        }

        private static string AssetApiBatchResult(bool batch, bool applied, List<object> results)
        {
            return AssetApiJson(batch ? (object)new Dictionary<string, object> {
                { "applied", applied }, { "persisted", applied }, { "results", results }
            } : results[0]);
        }
```

</details>

**依据 9 · 源码核查**：[payload/locus_unity/Editor/LocusBridge.PropertyTree.cs:304-326](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/payload/locus_unity/Editor/LocusBridge.PropertyTree.cs#L304-L326)

异常与超时为错误信封，超时没有取消已投递动作。

<details>
<summary>查看原文（23行）</summary>

```text
        private static async Task<PipeEnvelope> RunPropertyTreeOnMainThread(
            string requestId,
            string operation,
            Func<string> action)
        {
            var tcs = LocusAsync.CreateTcs<PipeEnvelope>();
            PostToMainThread(delegate
            {
                try
                {
                    tcs.TrySetResult(OkResponse(requestId, action()));
                }
                catch (Exception ex)
                {
                    tcs.TrySetResult(ErrorResponse(requestId, ex.Message));
                }
            });

            Task completed = await Task.WhenAny(tcs.Task, Task.Delay(ExecuteTimeoutMs));
            if (completed != tcs.Task)
                return ErrorResponse(requestId, operation + " timed out");

            return tcs.Task.Result;
```

</details>

**依据 10 · 源码核查**：[src/locus-client.js:146-154](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/locus-client.js#L146-L154)

拒绝失败信封，正常信封的业务字段另处理。

```text
  async call(type, message = '', options) {
    const envelope = await this.request(type, message, options)
    if (!envelope.ok) {
      throw new LocusError(envelope.error || `${type} failed`, {
        code: envelope.error,
        responses: [envelope],
      })
    }
    return envelope
```

#### 缺口

- 未实测已部署 broker 是否都带两个布尔字段，亦未运行写入失败、超时或撤销
  **影响**：缺字段可能被客户端当成功；错误或超时也不足以判定磁盘未变
  **进一步探讨**：在非唯一工程的测试环境核对显式真、显式假、缺字段和超时四类回执，以及每个文件重读后的 revision 和字节。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 可用性不足时缺调用、测试还是编辑器本身？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

宿主装上模型工具仍需要 Unity 项目里的 Locus 包、平台 broker 和启用标记。作者说明测试依赖 Unity Test Framework，部分序列化资产要求 Force Text。动态关闭功能会重登记工具，但宿主注册失败可能仅记录日志，需要实际读回工具目录。代码执行存在编辑器副作用，本轮建议以只读查询验收。

#### 证据与依据

**依据 1 · 源码核查**：[README.en.md:56-82](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/README.en.md#L56-L82)

编辑器依赖与序列化限制。

<details>
<summary>查看原文（27行）</summary>

```text
### Editor prerequisites

1. The `locus_unity` Unity package (`com.farlocus.locus`) is installed in the project.
2. The native broker library for the platform is in place — on Windows it is `locus_unity_native.dll`, on
   Linux/macOS it is `liblocus_unity_native.so`. The bundled payload carries both platforms, so neither needs
   to be built locally.
3. `<project>/Library/Locus/NativeBridge.enabled` exists, or the editor was started with
   `LOCUS_UNITY_NATIVE_BRIDGE=1`. On Linux the first line of that marker is read as an absolute socket path,
   because inside a sandbox the socket cannot live in `/tmp`.

**Two prerequisites that are easy to blame elsewhere, so confirm them first:**

- **Another `Newtonsoft.Json` in the project breaks the whole build.** The bundled `Locus.Json.dll` is an
  ILRepack merge; even though the Newtonsoft types are internalized, a second `Newtonsoft.Json.dll` in the
  project (some GitHub-installed packages ship one) produces a wall of `error CS0433` type-ambiguity errors and
  `Assembly-CSharp` never loads — that takes down every game script, not just this plugin. Remove one of the
  two and retry; a `unity_status` that never gets capabilities is usually this.
- **`unity_test` needs `com.unity.test-framework >= 1.4.0`.** The bundled
  `Editor/Testing/Locus.UnityTesting.Editor.asmdef` uses `versionDefines` with the
  `LOCUS_HAS_UNITY_TEST_FRAMEWORK` constraint, so on an older version the whole assembly is excluded and the
  four `unity_test_*` commands are never registered — calls fail with `unknown message type: unity_test_list`.
  The tool says so when it fails; the test framework itself still works, this plugin just cannot drive it.

**`unity_asset` only supports text serialization.** It goes through Unity's `SerializedObject` text-YAML
channel, so the project needs `Editor Settings → Asset Serialization` set to `Force Text` (the Unity 2022
default). On a binary-serialized project `read` / `apply` answer
`unsupported_capability: asset is not Unity text YAML`; use `unity_scene` or `unity_execute` there.
```

</details>

**依据 2 · 源码核查**：[src/index.js:125-155](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/index.js#L125-L155)

切换开关与注册失败。

<details>
<summary>查看原文（31行）</summary>

```text
    const features = effectiveFeatures()
    for (const dispose of toolDisposers) {
      try {
        dispose()
      } catch {
        // A registry that already dropped the entry is not an error here.
      }
    }
    toolDisposers = registryDefinitions().map((definition) => ctx.tools.register(definition))
    if (csharpWasEnabled && !features.csharp) {
      shutdownCsharpPool().catch(() => {})
    }
    csharpWasEnabled = features.csharp
    return toolDisposers.length
  }
  syncTools()

  // One listener is enough for both entry points: the settings route calls
  // `saveSettings`, which notifies every subscriber, so the route must NOT also
  // call `syncTools` directly or one save would re-register the whole catalog
  // twice. The route only needs to know whether the notification left the Host
  // in the new state, which it learns by re-reading the effective switches.
  const stopListening = onSettingsChanged(() => {
    try {
      syncTools()
    } catch (error) {
      // A failed re-registration must surface: the page said the switch took
      // effect. `console` is the only channel a plugin has that does not depend
      // on a service this plugin already failed to use.
      console.error(`[dsh-locus-bridge] could not apply the tool switches: ${error?.message ?? error}`)
    }
```

</details>

**依据 3 · 源码核查**：[src/execute.js:135-151](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/execute.js#L135-L151)

取消请求与执行有各自回执。

<details>
<summary>查看原文（17行）</summary>

```text
    client.request('cancel_execute_code', executionId, { timeoutMs: 5_000 }).catch(() => {})
    rejectCancelled(new LocusError(UNITY_EXECUTE_CANCELLED, { code: 'cancelled' }))
  }
  signal?.addEventListener?.('abort', onAbort, { once: true })
  if (signal?.aborted) onAbort()

  let deadline = null
  const timedOut = new Promise((_resolve, reject) => {
    deadline = setTimeout(
      () => reject(new LocusError(`execute_code did not finish within its budget plus grace period (${budget + BUDGET_GRACE_MS} ms)`)),
      budget + BUDGET_GRACE_MS,
    )
  })

  const run = client.request('execute_code', payload, { timeoutMs: budget + BUDGET_GRACE_MS })

  // Stalled-before-start watchdog: no response and no progress for 15s means the
```

</details>

#### 缺口

- 未实际运行编译、测试框架或取消
  **影响**：不能保证平台兼容和取消成功
  **进一步探讨**：首先检查 broker、工具目录及只读素材结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检验桥接是否让 Unity 查资料更轻？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先用空项目或非唯一副本，比较人工查资产属性和 DSH 读取，再核目标路径、revision 和工作时间。设想把每次域重载后观测的 editor 实例与 revision 统一加入回执，能避免编辑者继续使用过期结果；以同名工程和重载前后的读取做对照。若不能降低误读，保持在 Unity 内人工校验。

#### 证据与依据

**依据 1 · 源码核查**：[src/asset-api.js:138-153](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/asset-api.js#L138-L153)

读取的稳定基线。

<details>
<summary>查看原文（16行）</summary>

```text
/** `action: read` → validated snapshot JSON. */
export async function readAsset(target, path) {
  const assetPath = String(path ?? '').trim().replaceAll('\\', '/')
  if (!assetPath.startsWith('Assets/')) throw new Error('path must be a project-relative Assets/ path.')
  return withClient(
    target,
    async (client) => {
      const envelope = await client.call('asset_api', JSON.stringify({ action: 'read', path: assetPath }), {
        timeoutMs: 60_000,
      })
      const snapshot = parseJson(envelope.message, 'asset_api read')
      if (!snapshot.revision) throw new Error('asset_api read returned no revision.')
      return snapshot
    },
    { exclusive: true },
  )
```

</details>

**依据 2 · 源码核查**：[src/client-pool.js:181-198](https://github.com/Kide-Lee/dsh-locus-bridge/blob/40f6a1df76def2fea2c274d19680dfc33ceb8376/src/client-pool.js#L181-L198)

连接切换与重试范围。

<details>
<summary>查看原文（18行）</summary>

```text
    try {
      return await fn(client)
    } catch (error) {
      if (!(error instanceof LocusError)) throw error
      const transportLoss = error.code === undefined && !client.connected
      // Two different questions, deliberately separate (upstream keeps them
      // apart too): `notExecuted` = "safe to replay", `isReloading` = "the
      // editor is between domains, so try again shortly". A reload boundary is
      // NOT in NOT_EXECUTED (`domain_reload_interrupted` may have reached the
      // executor), which is why keying the retry on notExecuted alone left
      // every tool except recompile failing right after a compile.
      const reloadBoundary = isReloading(error.code)
      const retryable = !exclusive && (error.notExecuted || transportLoss || reloadBoundary)
      if (!retryable || attempt >= TRANSIENT_RETRY_ATTEMPTS) throw decorate(error)
      if (Date.now() >= deadline) throw decorate(error)
      // Wait for the bridge to actually become ready, not a fixed nap: a domain
      // reload lasts as long as it lasts, and retrying into the same window just
      // burns the attempt budget (3 quick retries finished in ~1s and reported
```

</details>

#### 缺口

- 没有实测资源耗用和延迟
  **影响**：人工节约及退出未知
  **进一步探讨**：离线样本核对初次查询与域重载后读回。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
