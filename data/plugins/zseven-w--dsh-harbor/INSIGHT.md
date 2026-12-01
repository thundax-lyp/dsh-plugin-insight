# DSH Harbor

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[04a0783](https://github.com/ZSeven-W/dsh-harbor/tree/04a078307986fe828f4da60c4bc2c4d615b7af45)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/dsh-harbor) [![npm 30d 823](https://img.shields.io/static/v1?label=npm+30d&message=823&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-harbor) [![最新发布 2026-10-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-harbor)
<!-- END META -->

> **功能**：在 DeepSeek Harness 查看插件能力声明、源码线索、运行时注册信息与冲突，并可执行升级前兼容预检。

> **亮点**：[Q01](#research-q01) 在同一报告结合清单、源码及当前运行态。[Q02](#research-q02) 保留未归属与同名冲突，作为人工复核线索。

> **主要限制**：[Q02](#research-q02) 声明键相合不足以证明实际定义者。[Q03](#research-q03) 升级预检与本地扫描有不同网络和执行边界。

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
  - [Q01 · 管理多个 DSH profile 时，如何在一个入口看到安装声明与当前注册结果？](#detail-section-11)
  - [Q02 · 报告里的同名冲突和未知需要怎样判读？](#detail-section-12)
  - [Q03 · 日常扫描和升级预检的代价有什么区别？](#detail-section-13)
  - [Q04 · 给归属增加独立证据后，是否能减少升级排查误判？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多个 DSH profile、在升级前想解释安装声明与运行态差异的操作者。

直接查看 manifest、宿主日志及逐一比较目标版本仍可发现问题；插件将差异和归属候选集中，但不会替代 staging 任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 清单与运行态报告 | 梳理安装和注册差异 | 匹配不是归因证明 |
| 冲突线索 | 选择需查的同名或顺序 | 不等于实际覆盖 |
| 兼容预检 | 对目标宿主做代表检查 | 另有网络和执行条件 |

**流程与依赖**

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH Web server、设置槽位 | 面板需要 | 报告接线 | 保留手查 |
| 已知 profile、可读插件源码 | 扫描需要 | 发现声明和线索 | 材料不全，标未知 |
| 目标宿主缓存、可访问注册表和隔离环境 | 预检按需 | 获取目标及模拟 | 无法确认升级适配 |

| 步骤 | 操作者动作 | 成功判据 |
| --- | --- | --- |
| 定范围 | 核对当前 profile | 发现范围明确 |
| 查报告 | 对照一条声明与宿主结果 | 归属和未知可区分 |
| 独立复核 | 如需升级再用隔离环境预检 | 上线仍靠真实任务 |

| 阶段 | 现金和资源成本 | 人工投入 | 已知与未知 |
| --- | --- | --- | --- |
| 首次 | 本地扫描成本未知 | 核对发现范围 | 部分结果可能未知 |
| 持续 | 缓存与可选探针成本未知 | 按证据复查 | 未测节时 |
| 恢复 | 隔离宿主和日志开销未知 | 验证旧配置仍可用 | 无实际回滚数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 归属候选 | 静态与运行时匹配 | 归因准确率 |
| 冲突和预检 | 复核线索与代表加载结果 | 升级后的真实功能 |

> **思考**：[Q02](#research-q02) 声明键相合不足以证明实际定义者。[Q03](#research-q03) 升级预检与本地扫描有不同网络和执行边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在同一报告结合清单、源码及当前运行态。[Q02](#research-q02) 保留未归属与同名冲突，作为人工复核线索。

静态扫描与即时运行采集分开，失败保留旧报告；预检使用单任务状态和单独进程。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 声明键相合不足以证明实际定义者。[Q03](#research-q03) 升级预检与本地扫描有不同网络和执行边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先用本地报告核一项声明。见 [Q02](#research-q02)，同名和静态证据失配时继续手查，预检留在隔离环境。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持扫描、运行时匹配、冲突和按需预检。真实宿主归属及升级后的任务结果尚未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/client/index.tsx、src/scan/index.mjs、src/hub/index.mjs、src/scan/runtime.mjs、src/scan/conflicts.mjs、src/hub/preflight-job.mjs、src/preflight/index.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对代表性本地扫描、归属、冲突和预检接线，未运行目标或访问网络。
- 下一步：在一个已知 profile 对照安装项、宿主注册和判定，再用隔离配置检查预检的失败及退路。

**分析版本**

- **仓库**：[ZSeven-W/dsh-harbor](https://github.com/ZSeven-W/dsh-harbor)
- **版本号**：0.1.0-rc.4（[固定提交 04a0783](https://github.com/ZSeven-W/dsh-harbor/tree/04a078307986fe828f4da60c4bc2c4d615b7af45)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 匹配静态路径与独立注册来源，比较是否减少同名或动态注册造成的误判。

在一个已知 profile 对照安装项、宿主注册和判定，再用隔离配置检查预检的失败及退路。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 41 | 4314 | — | — | 36977 |
| .js | source | 1 | 2191 | 2158 | 217 | — |
| .mjs | source | 33 | 5648 | 4029 | 1231 | — |
| .tsx | source | 1 | 1149 | 1029 | 68 | — |
| .mjs | test | 18 | 3379 | 2940 | 137 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ZSeven-W/dsh-harbor/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/ZSeven-W/dsh-harbor/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ZSeven-W/dsh-harbor/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 管理者能否用 Harbor 找到插件声明与运行现状的差异，在真实升级之前定位需复核问题。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理多个 DSH profile 时，如何在一个入口看到安装声明与当前注册结果？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

升级或换插件时，维护者需要区分安装项、能力声明与实际运行态。根包在宿主 Web server 挂报告路由，设置页提供入口。扫描遍历可查的安装实例，读取源码和清单，合并声明与探测，并按可选配置对前一份快照做差分。报告端即使复用静态缓存也重取运行表，再限制在当前 profile 内尝试按声明键匹配。相比手查多个 package.json 与宿主日志，可同时拿到候选线索和未归属项。合格结果是选定插件的一项能力可回到声明、源码或宿主注册证据，无法对应时保留未知。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:1136-1148](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/client/index.tsx#L1136-L1148)

注册实际 Web 设置入口。

<details>
<summary>查看原文（13行）</summary>

```text
export function apply(ctx: any): void {
  ctx.slots.inject('settings.section', () => {
    const dispose = ctx.slots.register(
      {
        name: 'settings.section',
        id: 'dsh-harbor',
        order: 66,
        label: () => COPY[ctx.locale.getLocale().active === 'zh' ? 'zh' : 'en'].label,
      },
      () => <HarborPanel ctx={ctx} />,
    );
    return dispose;
  });
```

</details>

**依据 2 · 源码核查**：[src/scan/index.mjs:22-45](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/scan/index.mjs#L22-L45)

聚合宣称与检测、差异及快照。

<details>
<summary>查看原文（24行）</summary>

```text
export async function scan(options = {}) {
  const installs = discoverInstalls(options);
  const plugins = installs.map((install) => {
    const report = inspectPlugin(install);
    report.reconciliation = reconcile(report);
    return report;
  });

  const conflicts = findConflicts(plugins);
  // Local and free, so it is always on. The upstream check is not: it leaves
  // the machine, and scan() is the offline half of harbor.
  const versionDrift = crossProfileDrift(plugins);
  const { firstRun, changes, previousScanAt, warning } = options.snapshot === false
    ? { firstRun: false, changes: [], previousScanAt: null }
    : diffAndStore(plugins, options.stateDir ? { dir: options.stateDir } : {});

  return {
    scannedAt: new Date().toISOString(),
    profilesDir: options.root ?? profilesDir(),
    plugins,
    conflicts,
    versionDrift,
    snapshot: { firstRun, changes, previousScanAt, warning },
  };
```

</details>

**依据 3 · 源码核查**：[src/hub/index.mjs:279-300](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/hub/index.mjs#L279-L300)

静态缓存与实时采集分开。

<details>
<summary>查看原文（22行）</summary>

```text
  register({
    kind: 'exact', path: ROUTE_BASE + '/report',
    handler: guard(async (req, res) => {
      const url = new URL(req?.url ?? '/', 'http://localhost');
      const force = url.searchParams.get('refresh') === '1';
      try {
        let base;
        if (!force && scanCache && now() - scanCache.at < REPORT_CACHE_TTL_MS) {
          base = scanCache.base;
        } else {
          base = await scanFn();
          scanCache = { at: now(), base };
        }

        // Runtime is deliberately collected for every request, even when the
        // expensive static scan is cached. Fiber lifecycle changes must show
        // up immediately rather than looking alive for another minute.
        const runtime = await collectRuntimeFn(ctx);
        const attribution = attributeFn(runtime, base.plugins, { profile: activeProfile });
        const report = { ...base, runtime, attribution };
        lastReport = report;
        return sendJson(res, 200, { ok: true, report, freshness: await currentFreshness() });
```

</details>

**依据 4 · 源码核查**：[src/scan/runtime.mjs:442-487](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/scan/runtime.mjs#L442-L487)

按 profile 限制候选并返回匹配及未知。

<details>
<summary>查看原文（46行）</summary>

```text
export function attributeSurface(runtimeSurface, reports, options = {}) {
  const matched = [];
  const unattributed = [];
  const runtime = runtimeSurface ?? {};
  const plugins = Array.isArray(reports) ? reports : (reports?.plugins ?? []);
  const scoped = Object.prototype.hasOwnProperty.call(options, 'profile');
  const profile = typeof options.profile === 'string' && options.profile.trim()
    ? options.profile.trim()
    : null;

  const claimers = plugins
    .filter((p) => p !== null && typeof p === 'object' && reportInstalledInProfile(p, profile, scoped))
    .map((p) => ({ plugin: p.name ?? p.dir ?? '(unknown)', claims: p.claims ?? {} }));

  const kinds = [
    { kind: 'tool', keys: runtime.tools ?? [], field: 'toolNames' },
    { kind: 'provider', keys: runtime.providers ?? [], field: 'providerIds' },
    { kind: 'route', keys: runtime.routes ?? [], field: 'routeBases' },
  ];
  const seen = new Set();

  for (const { kind, keys, field } of kinds) {
    for (const key of new Set(Array.isArray(keys) ? keys : [])) {
      if (typeof key !== 'string') continue;
      let claimed = false;
      for (const { plugin, claims } of claimers) {
        if (!claimMatches(kind, key, claims, field)) continue;
        const id = `${kind}\u0000${key}\u0000${plugin}`;
        if (!seen.has(id)) {
          seen.add(id);
          matched.push({ kind, key, plugin });
        }
        claimed = true;
      }
      if (!claimed) unattributed.push({ kind, key });
    }
  }

  return {
    scope: {
      profile,
      filtered: scoped,
      pluginsConsidered: claimers.length,
    },
    matched,
    unattributed,
```

</details>

#### 缺口

- 未实测各宿主版本可枚举的运行态范围。
  **影响**：看不到记录不代表没有注册。
  **进一步探讨**：在已知小 profile 对照宿主记录、清单和报告。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 报告里的同名冲突和未知需要怎样判读？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

扫描的冲突来自能力键重叠，并另列可能受顺序影响的事件。运行时归属把同键结果与候选声明匹配，循环允许同一运行键有多个声明主体，故名字重叠只提示复核，不能证明哪一方实际上覆盖。运行态提取可能受暴露 API 限制。报告出错时会返回最后一次成功报告同时给错误，须分辨旧状态与本次结果。与直接把字符串作审计结论相比，这套分层证据便于定位补查，但不能自动作为安装关卡或权限证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/scan/conflicts.mjs:117-139](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/scan/conflicts.mjs#L117-L139)

把键重叠和顺序敏感现象分开。

<details>
<summary>查看原文（23行）</summary>

```text
export function findConflicts(reports) {
  const clashes = Object.entries(CLAIM_FIELDS).flatMap(([kind, field]) =>
    sharedKeys(reports, {
      kind,
      keysOf: (r) => r.claims?.[field] ?? [],
      severity: 'clash',
      note: NOTES[kind],
    })
  );
  const orderSensitive = sharedKeys(reports, {
    kind: 'order-sensitive',
    // isOrderSensitive guards even though the extractor already filters:
    // every plugin touches theme/locale events, so one slip would collide all.
    keysOf: (r) => (r.hooks ?? []).filter(isOrderSensitive),
    severity: 'info',
    note: NOTES['order-sensitive'],
  });
  return [...clashes, ...orderSensitive].sort(
    (a, b) =>
      SEVERITY_RANK[a.severity] - SEVERITY_RANK[b.severity] ||
      KIND_RANK[a.kind] - KIND_RANK[b.kind] ||
      (a.key < b.key ? -1 : a.key > b.key ? 1 : 0)
  );
```

</details>

**依据 2 · 源码核查**：[src/scan/runtime.mjs:463-487](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/scan/runtime.mjs#L463-L487)

允许多个匹配及未归属。

<details>
<summary>查看原文（25行）</summary>

```text
  for (const { kind, keys, field } of kinds) {
    for (const key of new Set(Array.isArray(keys) ? keys : [])) {
      if (typeof key !== 'string') continue;
      let claimed = false;
      for (const { plugin, claims } of claimers) {
        if (!claimMatches(kind, key, claims, field)) continue;
        const id = `${kind}\u0000${key}\u0000${plugin}`;
        if (!seen.has(id)) {
          seen.add(id);
          matched.push({ kind, key, plugin });
        }
        claimed = true;
      }
      if (!claimed) unattributed.push({ kind, key });
    }
  }

  return {
    scope: {
      profile,
      filtered: scoped,
      pluginsConsidered: claimers.length,
    },
    matched,
    unattributed,
```

</details>

**依据 3 · 源码核查**：[src/hub/index.mjs:293-313](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/hub/index.mjs#L293-L313)

出错保留最后成功报告同时返回错误。

<details>
<summary>查看原文（21行）</summary>

```text
        // Runtime is deliberately collected for every request, even when the
        // expensive static scan is cached. Fiber lifecycle changes must show
        // up immediately rather than looking alive for another minute.
        const runtime = await collectRuntimeFn(ctx);
        const attribution = attributeFn(runtime, base.plugins, { profile: activeProfile });
        const report = { ...base, runtime, attribution };
        lastReport = report;
        return sendJson(res, 200, { ok: true, report, freshness: await currentFreshness() });
      } catch (error) {
        let freshness = null;
        try { freshness = await currentFreshness(); } catch { /* keep error response JSON */ }
        return sendJson(res, 500, {
          ok: false,
          error: errorMessage(error),
          // A client can keep showing the last valid report while surfacing
          // the error; on first load this is explicitly null, never omitted.
          report: lastReport,
          freshness,
        });
      }
    }, { sameOrigin: true }),
```

</details>

#### 缺口

- 没有测静态误报、动态漏检与结果复现率。
  **影响**：不能用冲突计数判定真实错误。
  **进一步探讨**：用两份已授权同名组件与一份动态注册组件逐条复核证据。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 日常扫描和升级预检的代价有什么区别？

**研究主题**：效果与总成本、依赖、兼容与流程、采用判断

#### 完整回答

日常扫描走本地文件与宿主注册，记录快照时仍会维护本地状态。安装宿主插件需要 Web 服务；设置台路由限制回环，报告与预检使用另外请求条件。显式升级预检创建一个后台子进程，限制同时只运行一个任务，具有超时和任务快照；遇到未缓存宿主或包时可能访问注册表并使用独立前缀。导入探针仅覆盖可加载性等代表条件，不是实际业务任务。先用已知 profile 查本地报告；只有了解第三方包执行边界的维护者才考虑在隔离测试环境使用升级预检。资源、网络耗费、维护时间未测。

#### 证据与依据

**依据 1 · 源码核查**：[src/hub/index.mjs:201-209](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/hub/index.mjs#L201-L209)

没有 Web 注册服务时不挂路由。

```text
  let webServer;
  try { webServer = ctx?.webServer; } catch { /* absent */ }
  if (!webServer && typeof ctx?.get === 'function') {
    try { webServer = ctx.get('webServer'); } catch { /* absent */ }
  }
  if (!webServer || typeof webServer.register !== 'function') {
    warn('dsh-harbor: webServer unavailable — hub routes not mounted');
    return () => {};
  }
```

**依据 2 · 源码核查**：[src/hub/index.mjs:230-245](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/hub/index.mjs#L230-L245)

分别检查回环、方法和来源。

<details>
<summary>查看原文（16行）</summary>

```text
  const guard = (handler, { sameOrigin = false, methods = ['GET'] } = {}) => async (req, res) => {
    if (!isLoopbackRequest(req)) {
      return sendJson(res, 403, { ok: false, error: 'loopback only' });
    }
    if (!methods.includes(req.method)) {
      const allow = methods.join(', ');
      return sendJson(res, 405, { ok: false, error: `${allow} only` }, { allow });
    }
    if (sameOrigin && !isSameOriginBrowserRequest(req)) {
      return sendJson(res, 403, { ok: false, error: 'same-origin browser request required' });
    }
    try {
      return await handler(req, res);
    } catch (error) {
      return sendJson(res, 500, { ok: false, error: errorMessage(error) });
    }
```

</details>

**依据 3 · 源码核查**：[src/hub/preflight-job.mjs:47-81](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/hub/preflight-job.mjs#L47-L81)

预检任务单任务限制和超时。

<details>
<summary>查看原文（35行）</summary>

```text
  function start(target) {
    if (!validTarget(target)) throw Object.assign(new Error('invalid target'), { code: 'BAD_TARGET' });
    if (current.status === 'running') throw Object.assign(new Error('a preflight is already running'), { code: 'BUSY' });
    seq += 1;
    current = { ...idle(), id: `pf-${seq}`, status: 'running', target, startedAt: new Date(now()).toISOString() };
    const job = current;
    const stdout = [];

    let child;
    try {
      const args = [CLI, 'preflight', '--dsh', target, '--json'];
      const spawnOptions = { env, stdio: ['ignore', 'pipe', 'pipe'], windowsHide: true };
      child = spawnImpl ? spawnImpl(nodeBin, args, spawnOptions) : spawnProcess(nodeBin, args, spawnOptions);
    } catch (error) {
      finish(job, { error: String(error?.message ?? error) });
      return snapshot();
    }
    const timer = setTimeout(() => {
      try { child.kill(); } catch { /* gone */ }
      finish(job, { error: `preflight timed out after ${Math.round(timeoutMs / 1000)}s` });
    }, timeoutMs);
    child.stdout?.on('data', (chunk) => stdout.push(String(chunk)));
    child.stderr?.on('data', (chunk) => {
      for (const line of String(chunk).split(/\r?\n/)) if (line.trim()) pushLog(line.replace(/^\s*·\s*/, ''));
    });
    child.on('error', (error) => { clearTimeout(timer); finish(job, { error: String(error?.message ?? error) }); });
    child.on('close', (code) => {
      clearTimeout(timer);
      const text = stdout.join('').trim();
      let report = null;
      if (text) {
        try { report = JSON.parse(text); } catch { /* reported below */ }
      }
      if (report) finish(job, { report });
      else finish(job, { error: `preflight exited with code ${code} without a JSON report${job.log.length ? `: ${job.log.slice(-3).join(' | ')}` : ''}` });
```

</details>

**依据 4 · 源码核查**：[src/preflight/index.mjs:101-113](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/preflight/index.mjs#L101-L113)

必要时解析标签和获取目标宿主。

<details>
<summary>查看原文（13行）</summary>

```text
  const startedAt = new Date().toISOString();
  let listing = providedListing;
  let version = String(target ?? 'latest').trim();
  if (!parseVersion(version)) {
    onLog(`resolving dist-tag "${version}" from the registry`);
    listing = listing ?? await listHostVersions({ fetchImpl });
    version = resolveHostVersion(version, listing);
  }

  const host = await ensureHostImpl(version, { root: hostsRootDir, onLog, env });
  onLog(host.cached ? `host ${version} cached at ${host.prefix}` : `host ${version} installed at ${host.prefix}`);
  const inventory = readHostInventory(host.treeDir);
  const presetIds = hostPresetIds(host.treeDir);
```

</details>

**依据 5 · 源码核查**：[src/preflight/index.mjs:118-141](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/preflight/index.mjs#L118-L141)

可选显式包准备与失败记录。

<details>
<summary>查看原文（24行）</summary>

```text
  if (explicit) {
    installs = [];
    for (const dir of explicitPlugins ?? []) {
      const manifest = readJson(join(dir, 'package.json'));
      if (!manifest) throw new Error(`no package.json in ${dir}`);
      installs.push({ name: manifest.name ?? dir, dir: resolvePath(dir), identity: `${manifest.name ?? dir}@dir:${resolvePath(dir)}`, resolvedVersion: manifest.version ?? null, installs: [] });
    }
    for (const spec of packs ?? []) {
      try {
        const packed = await packImpl(spec, { root: packRoot ?? join(host.prefix, '..', 'packs'), env, onLog });
        installs.push({ name: packed.manifest.name ?? spec, dir: packed.dir, identity: `${packed.manifest.name ?? spec}@pack:${packed.version ?? '?'}`, resolvedVersion: packed.version, installs: [], spec });
      } catch (error) {
        installs.push({ name: spec, dir: null, identity: `${spec}@pack:failed`, resolvedVersion: null, installs: [], spec, packError: String(error?.message ?? error) });
      }
    }
  } else {
    installs = discover({ root });
  }
  const plugins = [];
  for (const plugin of installs) {
    if (plugin.dir === null) {
      plugins.push({ name: plugin.name, version: null, identity: plugin.identity, dir: null, profiles: [], spec: plugin.spec,
        import: { status: 'fail', code: 'PACK_FAILED', message: plugin.packError, entry: null, resolved: [] },
        inject: { declared: false, platform: null, ids: [] }, peers: [], verdict: 'unresolvable', advisories: [] });
```

</details>

#### 缺口

- 未执行预检或比较真实升级之后状态。
  **影响**：不能把预检结果直接用作上线。
  **进一步探讨**：先对比缓存版本与实际 staging profile，再量化两类成本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 给归属增加独立证据后，是否能减少升级排查误判？

**研究主题**：新假设与验证

#### 完整回答

可提出按同 profile 绑定静态路径、真实注册来源及可见性快照，要求每条风险说明证据来自匹配、观察还是未知。使用同名和动态注册作为负对照，并保留一次真实回滚结果比较误判与人工排查时长。若宿主无法给出注册来源，就显示未确认，而不是进一步提高匹配分数。

#### 证据与依据

**依据 1 · 源码核查**：[src/scan/runtime.mjs:442-487](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/scan/runtime.mjs#L442-L487)

同名归属是待改进的对照。

<details>
<summary>查看原文（46行）</summary>

```text
export function attributeSurface(runtimeSurface, reports, options = {}) {
  const matched = [];
  const unattributed = [];
  const runtime = runtimeSurface ?? {};
  const plugins = Array.isArray(reports) ? reports : (reports?.plugins ?? []);
  const scoped = Object.prototype.hasOwnProperty.call(options, 'profile');
  const profile = typeof options.profile === 'string' && options.profile.trim()
    ? options.profile.trim()
    : null;

  const claimers = plugins
    .filter((p) => p !== null && typeof p === 'object' && reportInstalledInProfile(p, profile, scoped))
    .map((p) => ({ plugin: p.name ?? p.dir ?? '(unknown)', claims: p.claims ?? {} }));

  const kinds = [
    { kind: 'tool', keys: runtime.tools ?? [], field: 'toolNames' },
    { kind: 'provider', keys: runtime.providers ?? [], field: 'providerIds' },
    { kind: 'route', keys: runtime.routes ?? [], field: 'routeBases' },
  ];
  const seen = new Set();

  for (const { kind, keys, field } of kinds) {
    for (const key of new Set(Array.isArray(keys) ? keys : [])) {
      if (typeof key !== 'string') continue;
      let claimed = false;
      for (const { plugin, claims } of claimers) {
        if (!claimMatches(kind, key, claims, field)) continue;
        const id = `${kind}\u0000${key}\u0000${plugin}`;
        if (!seen.has(id)) {
          seen.add(id);
          matched.push({ kind, key, plugin });
        }
        claimed = true;
      }
      if (!claimed) unattributed.push({ kind, key });
    }
  }

  return {
    scope: {
      profile,
      filtered: scoped,
      pluginsConsidered: claimers.length,
    },
    matched,
    unattributed,
```

</details>

**依据 2 · 源码核查**：[src/scan/index.mjs:24-44](https://github.com/ZSeven-W/dsh-harbor/blob/04a078307986fe828f4da60c4bc2c4d615b7af45/src/scan/index.mjs#L24-L44)

已有声明、冲突与快照作为输入。

<details>
<summary>查看原文（21行）</summary>

```text
  const plugins = installs.map((install) => {
    const report = inspectPlugin(install);
    report.reconciliation = reconcile(report);
    return report;
  });

  const conflicts = findConflicts(plugins);
  // Local and free, so it is always on. The upstream check is not: it leaves
  // the machine, and scan() is the offline half of harbor.
  const versionDrift = crossProfileDrift(plugins);
  const { firstRun, changes, previousScanAt, warning } = options.snapshot === false
    ? { firstRun: false, changes: [], previousScanAt: null }
    : diffAndStore(plugins, options.stateDir ? { dir: options.stateDir } : {});

  return {
    scannedAt: new Date().toISOString(),
    profilesDir: options.root ?? profilesDir(),
    plugins,
    conflicts,
    versionDrift,
    snapshot: { firstRun, changes, previousScanAt, warning },
```

</details>

#### 缺口

- 缺少新机制和对照。
  **影响**：实际节时与错误下降未知。
  **进一步探讨**：以固定授权样本重复比较现有报告与绑定证据的原型。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
