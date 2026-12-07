# 全局 MCP & Skill

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3d225f3](https://github.com/YunzhouLi-hub/dsh-overall-mcp/tree/3d225f333049ca4191f1c472c325149431bfcaf1)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YunzhouLi-hub/dsh-overall-mcp)
<!-- END META -->

> **功能**：Cordis Host 托管集中的注册表和工具，Web 侧栏面板显示状态与配置。

> **亮点**：维护人员可一次查看登记条目、来源及工具连接状态。[Q01](#research-q01)

> **主要限制**：缺必需字段与缺可选字段分别统计，界面回显遮蔽密钥；不等于仓库来源可信或实际工具范围合规。[Q02](#research-q02)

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
  - [Q01 · 集中登记如何减少多份配置的重复核对？](#detail-section-11)
  - [Q02 · 未完成配置和卸载后各有什么证据？](#detail-section-12)
  - [Q03 · 维护视图是否比手管两个文件省时？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多 profile 的人员反复核对 MCP 配置、查找缺项及来源，当前靠逐份手查配置。

用原始 profile 配置及其工具列表分别复核来源、发现与连接。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 查看已注册状态与来源 | 兼容 Host |
| 模型工具 | 管理 MCP 注册项 | 隔离范围与授权 |
| Host 路由 | 管理接口与错误回执 | connection |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis Host 托管集中的注册表和工具，Web 侧栏面板显示状态与配置。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 用原始 profile 配置及其工具列表分别复核来源、发现与连接。 | 确认原状态 |
| 检查代表路径 | 维护多份 MCP 配置的人员可对照离线合成服务的状态。 | 扫描保存、连接、报告。 |
| 对照和恢复 | 以两种离线协议替身复核来源和同名条目，再对比人工所需时间。 | 不能据源码承诺多 profile 的净维护收益。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 无外网 Host 与合成 MCP | 核取配置来源 | 无耗时 |
| 持续 | 连接状态与配置变动 | 核对重名与缺项 | 维护未测 |
| 恢复 | 保留原 profile | 退出后逐项对照 | 恢复用时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 维护人员可一次查看登记条目、来源及工具连接状态。 | 不能据源码承诺多 profile 的净维护收益。 |
| 假设目标 | 未验证假设：集中查看注册表、合并与工具实际连接可减少跨 profile 排查。 | 未知挂载耗时、误合并频率及回滚完整性。 |

> **思考**：缺必需字段与缺可选字段分别统计，界面回显遮蔽密钥；不等于仓库来源可信或实际工具范围合规。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：维护人员可一次查看登记条目、来源及工具连接状态。[Q01](#research-q01)

字段缺口与遮蔽回显。 缺必需字段与缺可选字段分别统计，界面回显遮蔽密钥；不等于仓库来源可信或实际工具范围合规。

<a id="detail-section-5"></a>

### 1.4 主要限制

缺必需字段与缺可选字段分别统计，界面回显遮蔽密钥；不等于仓库来源可信或实际工具范围合规。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

维护多份 MCP 配置的人员可对照离线合成服务的状态。比原先逐份查配置，它把来源与实际挂载集中显示。来源不明或退出状态异常时停止并回原 profile。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、client/client.js、lib/server-config.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定本地源码；只分析合成服务与维护诊断，未连接、安装或发布任何供应方。
- 下一步：以两种离线协议替身复核来源和同名条目，再对比人工所需时间。

**分析版本**

- **仓库**：[YunzhouLi-hub/dsh-overall-mcp](https://github.com/YunzhouLi-hub/dsh-overall-mcp)
- **版本号**：1.0.11（[固定提交 3d225f3](https://github.com/YunzhouLi-hub/dsh-overall-mcp/tree/3d225f333049ca4191f1c472c325149431bfcaf1)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：集中查看注册表、合并与工具实际连接可减少跨 profile 排查。[Q03](#research-q03)

以两种离线协议替身复核来源和同名条目，再对比人工所需时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 1242 | — | — | 34305 |
| .js | source | 29 | 31388 | 24842 | 5963 | — |
| .mjs | test | 8 | 2382 | 2033 | 213 | — |
| .mjs | source | 3 | 2889 | 2286 | 493 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/YunzhouLi-hub/dsh-overall-mcp/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多来源 MCP 管理员能否看到哪些条目实际上被挂载，并隔离不应执行的来源？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 集中登记如何减少多份配置的重复核对？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护人员可一次查看登记条目、来源及工具连接状态。对有两个已批准离线测试端点的配置，核对登记来源、重复合并和工具实际出现，原先逐个 profile 翻文件。注意扫描函数先改注册表后尝试连接有效条目，不能将正常扫描当作无副作用查看。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/cordis.patch.yml#L1-L5)

DSH 插入全局工具目录 Host。

```text
# Host composition patch for dsh-overall-mcp.
# Inserts the overall-mcp plugin into the web profile for every session.
- insert:
    - id: overall-mcp
      name: dsh-overall-mcp
```

**依据 2 · 源码核查**：[index.js:11454-11471](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/index.js#L11454-L11471)

注册模型工具及通过 connection 注入管理接口。

<details>
<summary>查看原文（18行）</summary>

```text
  const defs = rawDefs.map(withJsonSafeOutput);
  const disposers = defs.map((d) => ctx.tools.register(d));
  ctx.inject(["connection"], (connCtx) => {
    const json = (value, status = 200) => new Response(JSON.stringify(value), {
      status,
      headers: { "content-type": "application/json", "cache-control": "no-store" }
    });
    const guard = (fn) => async (request) => {
      try {
        return await fn(request);
      } catch (err) {
        const status = httpStatusFor(err);
        const message = redactSecrets(err?.message ?? err);
        if (status >= 500) {
          log?.warn?.(`overall-mcp: ${request?.method ?? "GET"} ${request?.url ?? ""} -> ${status}: ${message}`);
        }
        return json({ error: message, status }, status);
      }
```

</details>

**依据 3 · 源码核查**：[client/client.js:7653-7673](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/client/client.js#L7653-L7673)

侧栏和主面板实际插槽。

<details>
<summary>查看原文（21行）</summary>

```text
			ctx.slots.inject("sidebar.panellist", () => {
				const off = ctx.slots.register({
					name: "sidebar.panellist",
					id: PANEL_ID,
					// The plugin page is 0 and the task manager is 10, so 5 puts
					// this entry directly below 插件 — which is where a plugin's
					// own page belongs — instead of at the end of the rail.
					order: 5,
					// A plain string on purpose: this bundle ships no locale
					// namespace, and a label resolved through a namespace we do
					// not own would render as its key.
					// The same name as the page head — the rail used to say only "全局 MCP",
					// so the entry and the page it opens disagreed.
					label: "全局 MCP & Skill",
				}, PanelGlyph);
				return typeof off === "function" ? off : () => {};
			});
			ctx.slots.inject("main", () => {
				const off = ctx.slots.register({ name: "main", key: PANEL_ID }, Container);
				return typeof off === "function" ? off : () => {};
			});
```

</details>

**依据 4 · 源码核查**：[index.js:9892-9923](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/index.js#L9892-L9923)

扫描保存、连接、报告。

<details>
<summary>查看原文（32行）</summary>

```text
  async function doScanImpl() {
    const { found, report } = await scanHost({});
    const merged = mergeIntoRegistry(registry, found);
    registry = merged.registry;
    recordScan(report);
    await save();
    await writeJson(reportFile, { scannedAt: (/* @__PURE__ */ new Date()).toISOString(), report });
    const changed = new Set(merged.updated);
    const wanted = [.../* @__PURE__ */ new Set([...merged.added, ...merged.updated])];
    const connected = await mapLimited(wanted, CONNECT_CONCURRENCY, async (name2) => {
      const entry = registry.servers.find((row) => row.name === name2 && row.enabled !== false && row.serverName) ?? registry.servers.find((row) => row.name === name2 && row.enabled !== false);
      if (changed.has(name2)) await disconnect(name2);
      return { name: name2, ...entry ? await connect(entry) : { ok: true, deferred: true } };
    });
    emit({
      kind: "scan",
      files: report.length,
      added: merged.added.length,
      updated: merged.updated.length,
      skipped: merged.skipped.length,
      collapsed: merged.collapsed?.length ?? 0,
      connected: connected.length,
      orphans: orphanEntries().length
    });
    return {
      added: merged.added,
      skipped: merged.skipped,
      collapsed: merged.collapsed ?? [],
      connected,
      scannedFiles: report.length,
      orphans: orphanEntries().map((s) => s.name)
    };
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 未完成配置和卸载后各有什么证据？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

缺必需字段与缺可选字段分别统计，界面回显遮蔽密钥；不等于仓库来源可信或实际工具范围合规。扫描会尝试连接，注册表初始启用项也启动连接，因此验证必须使用不含真实来源的合成环境。卸载会停止计时、释放工具及 fiber。

#### 证据与依据

**依据 1 · 源码核查**：[lib/server-config.js:627-651](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/lib/server-config.js#L627-L651)

字段缺口与遮蔽回显。

<details>
<summary>查看原文（25行）</summary>

```text
export function fieldGaps(spec, entry) {
  const missing = [];
  const pending = [];
  const conflicts = [];
  for (const field of spec?.fields ?? []) {
    const { value, issue } = storedField(entry, field);
    if (issue) { conflicts.push({ key: field.key, kind: field.kind, reason: issue }); missing.push(field.key); continue; }
    if (value.trim() !== '') continue;
    if (field.required) missing.push(field.key);
    else pending.push(field.key);
  }
  return { missing, pending, ...(conflicts.length ? { conflicts } : {}) };
}

/**
 * The only projection of an entry's configuration that may leave the host.
 *
 * `value` is the masked echo: `••••` for a secret that has a value, `''` when it
 * does not, and the (capped) real value for a non-secret — a URL is not a secret
 * and echoing it back is what lets a reader see which environment this entry
 * points at.
 *
 * @param spec - `{ fields, origin }`.
 * @param entry - the registry entry.
 * @returns `{ fields: [...], missing, pending, origin }`; `null` when the entry
```

</details>

**依据 2 · 源码核查**：[index.js:9892-9905](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/index.js#L9892-L9905)

扫描可能启用连接。

<details>
<summary>查看原文（14行）</summary>

```text
  async function doScanImpl() {
    const { found, report } = await scanHost({});
    const merged = mergeIntoRegistry(registry, found);
    registry = merged.registry;
    recordScan(report);
    await save();
    await writeJson(reportFile, { scannedAt: (/* @__PURE__ */ new Date()).toISOString(), report });
    const changed = new Set(merged.updated);
    const wanted = [.../* @__PURE__ */ new Set([...merged.added, ...merged.updated])];
    const connected = await mapLimited(wanted, CONNECT_CONCURRENCY, async (name2) => {
      const entry = registry.servers.find((row) => row.name === name2 && row.enabled !== false && row.serverName) ?? registry.servers.find((row) => row.name === name2 && row.enabled !== false);
      if (changed.has(name2)) await disconnect(name2);
      return { name: name2, ...entry ? await connect(entry) : { ok: true, deferred: true } };
    });
```

</details>

**依据 3 · 源码核查**：[index.js:12088-12104](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/index.js#L12088-L12104)

释放工具、连接和计时。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.effect(() => async () => {
    if (disposed) return;
    disposed = true;
    stopCensus("dispose");
    stopEvidence("dispose");
    stopSkillWalk("dispose");
    for (const timer of mountRetryTimers) clearTimeout(timer);
    mountRetryTimers.clear();
    mountAttempts.clear();
    for (const dispose of disposers) dispose();
    for (const fiber of fibers.values()) {
      Promise.resolve(fiber.dispose()).catch(() => {
      });
    }
    fibers.clear();
    starting.clear();
    setEventSink(null);
```

</details>

#### 缺口

- 来源质量、下载内容与服务权限不从状态中直接得知。
  **影响**：仅凭连接图标无法确认配置符合组织授权范围。
  **进一步探讨**：以离线 MCP 替身检查缺字段的状态与退出回执。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 维护视图是否比手管两个文件省时？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：集中查看注册表、合并与工具实际连接可减少跨 profile 排查。首次准备无外网临时目录与两种本地合成服务，持续核配置和挂载状态，失败退回原配置逐项核查。记录准备时间、更新后状态误差、退出恢复耗时；没有真实安装或 marketplace 试运行。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:9892-9923](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/index.js#L9892-L9923)

合并与连接真实回执。

<details>
<summary>查看原文（32行）</summary>

```text
  async function doScanImpl() {
    const { found, report } = await scanHost({});
    const merged = mergeIntoRegistry(registry, found);
    registry = merged.registry;
    recordScan(report);
    await save();
    await writeJson(reportFile, { scannedAt: (/* @__PURE__ */ new Date()).toISOString(), report });
    const changed = new Set(merged.updated);
    const wanted = [.../* @__PURE__ */ new Set([...merged.added, ...merged.updated])];
    const connected = await mapLimited(wanted, CONNECT_CONCURRENCY, async (name2) => {
      const entry = registry.servers.find((row) => row.name === name2 && row.enabled !== false && row.serverName) ?? registry.servers.find((row) => row.name === name2 && row.enabled !== false);
      if (changed.has(name2)) await disconnect(name2);
      return { name: name2, ...entry ? await connect(entry) : { ok: true, deferred: true } };
    });
    emit({
      kind: "scan",
      files: report.length,
      added: merged.added.length,
      updated: merged.updated.length,
      skipped: merged.skipped.length,
      collapsed: merged.collapsed?.length ?? 0,
      connected: connected.length,
      orphans: orphanEntries().length
    });
    return {
      added: merged.added,
      skipped: merged.skipped,
      collapsed: merged.collapsed ?? [],
      connected,
      scannedFiles: report.length,
      orphans: orphanEntries().map((s) => s.name)
    };
```

</details>

**依据 2 · 源码核查**：[index.js:12088-12104](https://github.com/YunzhouLi-hub/dsh-overall-mcp/blob/3d225f333049ca4191f1c472c325149431bfcaf1/index.js#L12088-L12104)

退出资源释放。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.effect(() => async () => {
    if (disposed) return;
    disposed = true;
    stopCensus("dispose");
    stopEvidence("dispose");
    stopSkillWalk("dispose");
    for (const timer of mountRetryTimers) clearTimeout(timer);
    mountRetryTimers.clear();
    mountAttempts.clear();
    for (const dispose of disposers) dispose();
    for (const fiber of fibers.values()) {
      Promise.resolve(fiber.dispose()).catch(() => {
      });
    }
    fibers.clear();
    starting.clear();
    setEventSink(null);
```

</details>

#### 缺口

- 未知挂载耗时、误合并频率及回滚完整性。
  **影响**：不能据源码承诺多 profile 的净维护收益。
  **进一步探讨**：以两种离线协议替身复核来源和同名条目，再对比人工所需时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
