# 会话导航器

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[488817a](https://github.com/Anlerway/dsh-session-navigator/tree/488817a191bcff6741e0daa464ca6f4ab2f31d65)

<!-- BEGIN META -->
[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Anlerway/dsh-session-navigator) [![npm 30d 3,450](https://img.shields.io/static/v1?label=npm+30d&message=3%2C450&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-navigator) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-navigator)
<!-- END META -->

> **功能**：Cordis 插入会话导航 Host API，Web 侧栏动作打开使用原生会话索引和插件旁路文档的管理面板。

> **亮点**：面板为多个会话提供独立的浏览入口和设置，其列表与 DSH 的原生会话事实对照。[Q01](#research-q01)

> **主要限制**：会话事件同步之外，Host 监听部分未发事件的原生存储操作并使读取缓存失效。[Q02](#research-q02)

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
  - [Q01 · 面板怎样在多个工作区找到所需会话？](#detail-section-11)
  - [Q02 · 原生归档和移入回收站的数据变化如何判断？](#detail-section-12)
  - [Q03 · 管理面板为多工作区整理带来的收益怎样验证？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长期维护多个工作区的用户需要查找、浏览和归类 DSH 历史会话。

原生侧栏人工定位，遇同题或状态变化再按工作区及会话身份复查。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 多工作区会话浏览 | DSH Web |
| Host 路由 | 连接原生会话与插件数据 | 依赖宿主 webServer |
| 事件监听 | 状态刷新 | 部分变更利用存储检测 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis 插入会话导航 Host API，Web 侧栏动作打开使用原生会话索引和插件旁路文档的管理面板。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | DSH 原生侧栏处理即时操作，原生目录及原始会话提供最终核对。 | 确认原状态 |
| 检查代表路径 | 先以多工作区临时会话验证只读定位。 | 插件摘要与注解旁路；Host 事件同步连接到阅读器。 |
| 对照和恢复 | 准备同名独立临时会话，记录两条路径的定位耗时与误选。 | 样本不足以支持改用面板批量管理真实会话。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 临时 profile 和同名会话 | 校验原生与插件状态 | 初始化用时未测 |
| 持续 | 本地检查索引与旁路数据 | 重复定位、归档核对 | 准确率与延迟未知 |
| 恢复 | 可丢弃样本 | 查原路径、索引与恢复结果 | 活跃及跨卷回收未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 面板为多个会话提供独立的浏览入口和设置，其列表与 DSH 的原生会话事实对照。 | 样本不足以支持改用面板批量管理真实会话。 |
| 假设目标 | 未验证假设：独立检索和变化同步可缩短会话复用前的定位时间。 | 未测同名误选、刷新延迟和人工恢复耗时。 |

> **思考**：会话事件同步之外，Host 监听部分未发事件的原生存储操作并使读取缓存失效。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：面板为多个会话提供独立的浏览入口和设置，其列表与 DSH 的原生会话事实对照。[Q01](#research-q01)

存储检测补充原生归档、置顶和删除的事件覆盖。 会话事件同步之外，Host 监听部分未发事件的原生存储操作并使读取缓存失效。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话事件同步之外，Host 监听部分未发事件的原生存储操作并使读取缓存失效。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先以多工作区临时会话验证只读定位。对比原生侧栏和面板的刷新结果。需要回收验证时只用可重建的样本。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.js、src/client/24-entry-point.js、src/host/trash.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定代码；未验证真实会话、后台摘要、跨卷回收或本机 Electron 组件。
- 下一步：准备同名独立临时会话，记录两条路径的定位耗时与误选。

**分析版本**

- **仓库**：[Anlerway/dsh-session-navigator](https://github.com/Anlerway/dsh-session-navigator)
- **版本号**：1.2.4（[固定提交 488817a](https://github.com/Anlerway/dsh-session-navigator/tree/488817a191bcff6741e0daa464ca6f4ab2f31d65)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：独立检索和变化同步可缩短会话复用前的定位时间。[Q03](#research-q03)

准备同名独立临时会话，记录两条路径的定位耗时与误选。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 126 | 63792 | 37873 | 23050 | — |
| .md | source | 24 | 4103 | — | — | 70746 |
| .mjs | source | 8 | 2058 | 1417 | 490 | — |
| .cjs | source | 2 | 537 | 290 | 222 | — |
| .mjs | test | 103 | 26424 | 20008 | 4109 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Anlerway/dsh-session-navigator/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Anlerway/dsh-session-navigator/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Anlerway/dsh-session-navigator/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：历史会话多时，怎样在新面板找到正确会话并在原生导航或恢复路径上核对结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 面板怎样在多个工作区找到所需会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

历史会话较多的多工作区维护者每天重复定位同题会话及检查归档，原先在原生侧栏人工翻找并按工作区交叉核对。面板增加多入口浏览和插件旁路文档，依然从 DSH 原生状态取得会话事实。可验结果是同名临时会话按原会话身份准确选中，原生归档后面板能重新显示其归属。Q02 单列回收，避免把定位结果当作写入和恢复证明。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:10-13](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/cordis.patch.yml#L10-L13)

添加 navigator Host 行。

```text
- insert:
    - id: session-navigator
      name: 'dsh-session-navigator'
      config: {}
```

**依据 2 · 源码核查**：[src/index.js:432-439](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/index.js#L432-L439)

Host 注册会话管理 API 并绑定清理。

```text
  const dispose = webServer.register({
    kind: "prefix",
    path: "/session-navigator/api",
    handler: (req, res) => handle(api, req, res),
  });

  if (typeof dispose === "function") {
    ctx.effect?.(() => dispose, "session-navigator: api routes");
```

**依据 3 · 源码核查**：[src/client/24-entry-point.js:378-390](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/client/24-entry-point.js#L378-L390)

Web 侧栏入口有效注册。

<details>
<summary>查看原文（13行）</summary>

```text
      ctx.effect?.(() => ctx.locale.register(NS, LOCALE_TABLES), "session-navigator: dictionaries");

      // The panel entry lives in the sidebar footer.
      ctx.slots.inject("sidebar.footer.action", () =>
        ctx.slots.register({
          name: "sidebar.footer.action",
          id: "session-navigator-footer",
          order: 40,
          locale: NS,
        }, FooterAction),
      );

      // The settings page lives in the settings window's own nav. `label` is a
```

</details>

**依据 4 · 源码核查**：[src/index.js:321-349](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/index.js#L321-L349)

插件摘要与注解旁路；Host 事件同步连接到阅读器。

<details>
<summary>查看原文（29行）</summary>

```text
    // Both closures read `documents`, which is reassigned by a data directory
    // migration: a captured sidecar would keep writing to the old file.
    summaries: {
      read: () => documents.summaries.read(),
      mutate: (mutator, revision) => documents.summaries.mutate(mutator, revision),
    },
    settings: async () => normalizeSettings(await documents.settings.read()),
    // The words this user already files sessions under: shown to the model so it
    // reuses an existing tag instead of inventing a synonym.
    existingTags: async () => tagVocabulary(await documents.annotations.read()).map((row) => row.tag),
    session: (id) => sessionForSummary(api, id),
    log: (level, message) => log(ctx, level === "warn" ? "warn" : "info", message),
  });

  /**
   * Keep the panel in step with DSH.
   *
   * DSH creates, retitles, archives and runs sessions on its own; the panel is
   * only a view of that state, so without this it kept yesterday's list, kept
   * 进行中 on a finished turn, and needed a reopen to show a new title. Built
   * after `api` because a structural event invalidates `api.reader`.
   */
  const sync = createSessionSync({
    ctx,
    bridge,
    reader: api.reader,
    runningIds: () => runningSessionIds(ctx),
    log: (level, message) => log(ctx, level === "warn" ? "warn" : "info", message),
  });
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 原生归档和移入回收站的数据变化如何判断？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

会话事件同步之外，Host 监听部分未发事件的原生存储操作并使读取缓存失效。导航器移入回收站是另外的实质数据移动，写 pending 记录后移动目录，已检查的启动补偿区分有无载荷。两种动作不能当成同一种撤销承诺；跨卷和活跃会话要进一步验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:352-371](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/index.js#L352-L371)

存储检测补充原生归档、置顶和删除的事件覆盖。

<details>
<summary>查看原文（20行）</summary>

```text
  // Two writes announce nothing, so this is the only way to hear them: 归档 /
  // 置顶 rewrites `storages/workspace.json` without publishing (a session
  // archived in DSH's own sidebar stayed in the panel's 未归档 group), and
  // deleting a conversation in DSH's sidebar removes its directory without a
  // `session/disposed` (that event belongs to the kernel; a session nobody runs
  // never reaches it, so the panel kept a deleted row). One stat of the registry
  // and one `readdir` of `sessions/` every few seconds cover both holes without
  // walking the session tree.
  const storageWatch = createStorageWatch({
    dshHome: () => dshHome(),
    bridge,
    runningIds: () => runningSessionIds(ctx),
    // The reader walks the same tree this watcher just found changed. Dropping
    // its cache here — rather than waiting for the 1.5 s TTL — is what makes the
    // reload this event triggers read the new layout, so a session deleted in
    // DSH's sidebar disappears on the first push instead of the second.
    invalidate: () => api.reader.invalidate(),
    log: (level, message) => log(ctx, level === "warn" ? "warn" : "info", message),
  });
  ctx.effect?.(() => () => storageWatch.dispose(), "session-navigator: storage watch");
```

</details>

**依据 2 · 源码核查**：[src/host/trash.js:50-70](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/host/trash.js#L50-L70)

同卷与跨卷移动分开。

<details>
<summary>查看原文（21行）</summary>

```text
 * Move a directory. Same volume is one rename; across volumes it is a copy
 * followed by a delete, which is the only thing the filesystem allows.
 *
 * @param {string} from
 * @param {string} to
 */
async function moveDir(from, to) {
  await mkdir(dirname(to), { recursive: true });
  try {
    await rename(from, to);
    return;
  } catch (err) {
    const code = /** @type {any} */ (err)?.code;
    // Only a cross-volume move needs the copy fallback. Retrying an EPERM/EACCES
    // as a copy would either fail the same way or merge into an existing
    // directory — and `force: true` would silently overwrite a payload that is
    // already there, which is data loss disguised as a move.
    if (code !== "EXDEV") throw err;
  }
  await cp(from, to, { recursive: true, force: false, errorOnExist: true });
  try {
```

</details>

**依据 3 · 源码核查**：[src/host/trash.js:282-294](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/host/trash.js#L282-L294)

记录 pending 再处理。

<details>
<summary>查看原文（13行）</summary>

```text
      // that no entry points at, so it can never be restored or emptied. Whoever
      // finds the entry already taken leaves it alone.
      /** @type {any} */
      let claimed = null;
      await api.documents.trash.mutate((draft) => {
        draft.entries ??= {};
        if (draft.entries[id]) return;
        draft.entries[id] = { ...entry, pending: true };
        claimed = entry;
      });
      if (!claimed) {
        skipped.push(id);
        continue;
```

</details>

**依据 4 · 源码核查**：[src/host/trash.js:641-670](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/host/trash.js#L641-L670)

启动协调 pending 与磁盘状态。

<details>
<summary>查看原文（30行）</summary>

```text
 * A pending entry whose payload arrived is promoted to ready; a pending entry
 * whose payload never left is dropped. Ready entries are left alone — their
 * payload is the whole point of the bin.
 *
 * @param {any} api
 * @returns {Promise<{ promoted: string[], dropped: string[] }>}
 */
export async function reconcileTrash(api) {
  const index = await api.documents.trash.read();
  const entries = index.entries ?? {};
  /** @type {string[]} */
  const promoted = [];
  /** @type {string[]} */
  const dropped = [];

  for (const entry of Object.values(entries)) {
    if (!entry || entry.pending !== true) continue;
    const payload = payloadOf(api.paths, entry.trashId);
    if (payload && (await exists(payload))) promoted.push(entry.sessionId);
    else dropped.push(entry.sessionId);
  }
  if (promoted.length > 0 || dropped.length > 0) {
    await api.documents.trash.mutate((draft) => {
      for (const id of promoted) {
        const stored = draft.entries?.[id];
        if (stored) delete stored.pending;
      }
      for (const id of dropped) delete draft.entries?.[id];
    });
  }
```

</details>

#### 缺口

- 跨卷、活跃会话和进程异常均未运行复核。
  **影响**：恢复、观察延迟和外部原生删除的实际表现未知。
  **进一步探讨**：在独立临时 profile 按阶段比对原生与插件列表，先使用只读动作。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 管理面板为多工作区整理带来的收益怎样验证？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：独立浏览入口、事件同步和存储检测减少旧会话定位时间。首次准备临时 profile、同名样本和归档基线；持续有人工确认重复会话、索引刷新和旁路数据维护；失败时对照原生会话或停用面板，恢复成本只使用可重建样本验证。记录误选数、定位时间、刷新延迟和回收恢复时间。本轮没有实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/24-entry-point.js:378-403](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/client/24-entry-point.js#L378-L403)

侧栏和设置生命周期。

<details>
<summary>查看原文（26行）</summary>

```text
      ctx.effect?.(() => ctx.locale.register(NS, LOCALE_TABLES), "session-navigator: dictionaries");

      // The panel entry lives in the sidebar footer.
      ctx.slots.inject("sidebar.footer.action", () =>
        ctx.slots.register({
          name: "sidebar.footer.action",
          id: "session-navigator-footer",
          order: 40,
          locale: NS,
        }, FooterAction),
      );

      // The settings page lives in the settings window's own nav. `label` is a
      // thunk so the entry follows a language switch without re-registering the
      // slot, exactly as DSH's own sections do. `order: 510` puts it after the
      // built-in sections.
      ctx.slots.inject("settings.section", () =>
        ctx.slots.register({
          name: "settings.section",
          id: "session-navigator",
          order: 510,
          label: () => ctx.locale.bind(NS)("navLabel"),
          locale: NS,
        }, SettingsSection),
      );

```

</details>

**依据 2 · 源码核查**：[src/index.js:343-371](https://github.com/Anlerway/dsh-session-navigator/blob/488817a191bcff6741e0daa464ca6f4ab2f31d65/src/index.js#L343-L371)

会话状态来源和缓存失效。

<details>
<summary>查看原文（29行）</summary>

```text
  const sync = createSessionSync({
    ctx,
    bridge,
    reader: api.reader,
    runningIds: () => runningSessionIds(ctx),
    log: (level, message) => log(ctx, level === "warn" ? "warn" : "info", message),
  });
  ctx.effect?.(() => () => sync.dispose(), "session-navigator: session sync");

  // Two writes announce nothing, so this is the only way to hear them: 归档 /
  // 置顶 rewrites `storages/workspace.json` without publishing (a session
  // archived in DSH's own sidebar stayed in the panel's 未归档 group), and
  // deleting a conversation in DSH's sidebar removes its directory without a
  // `session/disposed` (that event belongs to the kernel; a session nobody runs
  // never reaches it, so the panel kept a deleted row). One stat of the registry
  // and one `readdir` of `sessions/` every few seconds cover both holes without
  // walking the session tree.
  const storageWatch = createStorageWatch({
    dshHome: () => dshHome(),
    bridge,
    runningIds: () => runningSessionIds(ctx),
    // The reader walks the same tree this watcher just found changed. Dropping
    // its cache here — rather than waiting for the 1.5 s TTL — is what makes the
    // reload this event triggers read the new layout, so a session deleted in
    // DSH's sidebar disappears on the first push instead of the second.
    invalidate: () => api.reader.invalidate(),
    log: (level, message) => log(ctx, level === "warn" ? "warn" : "info", message),
  });
  ctx.effect?.(() => () => storageWatch.dispose(), "session-navigator: storage watch");
```

</details>

#### 缺口

- 未测同名误选、刷新延迟和人工恢复耗时。
  **影响**：样本不足以支持改用面板批量管理真实会话。
  **进一步探讨**：准备同名独立临时会话，记录两条路径的定位耗时与误选。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
