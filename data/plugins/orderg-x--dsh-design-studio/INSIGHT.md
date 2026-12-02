# DSH Design Studio

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[49e1bcf](https://github.com/OrderG-X/dsh-design-studio/tree/49e1bcfbb23f4ab03fc74b649b9109966429de43)

<!-- BEGIN META -->
[![GitHub ★ 198](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=198&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/OrderG-X/dsh-design-studio) [![npm 30d 18,452](https://img.shields.io/static/v1?label=npm+30d&message=18%2C452&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-studio) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-studio)
<!-- END META -->

> **功能**：在 DSH 会话侧栏预览设计、回传反馈，并记录局部编辑供核查和撤销。

> **亮点**：[Q01](#research-q01) 会话中的预览反馈和编辑记录。

> **主要限制**：[Q03](#research-q03) owner 准入、文件与分享边界如何核对？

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
  - [Q01 · 工作台怎样缩短页面变更和会话反馈？](#detail-section-11)
  - [Q02 · 本地预览和工作台编辑如何保护文件边界？](#detail-section-12)
  - [Q03 · 宿主管理、预览和外部能力的边界是什么？](#detail-section-13)
  - [Q04 · 哪些人适合试用，如何核算错页、重做和退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 模型修改本地页面后，使用者定位目标并核对修改。

独立浏览器与上一次正式研究。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地预览 | 在会话中看页面 | 依赖 Web 侧栏与选定根 |
| 编辑事务 | 核查及撤回工作台改动 | 关注外部编辑冲突 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与侧栏服务 | 是 | 注册设计工作台 | 用独立浏览器 |
| 当前选定的可信根 | 是 | 约束本地文件预览 | 关闭预览 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 在默认浏览器和工作台定位同一处改动 | 确认同一会话和页面 |
| 退出 | 关闭预览，核对文件或还原样本 | 无意外监听或改动 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本地 DSH 与预览资源 | 样本验证与撤回 | 无实测时间 |
| 维护 | 可选额度和网络资源 | 更新依赖和兼容检查 | 外部服务未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 反馈 | 会话右栏绑定 | 实际准确率 |
| 撤回 | 事务散列与回滚 | 真实退出效果 |

> **思考**：[Q03](#research-q03) owner 准入、文件与分享边界如何核对？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 会话中的预览反馈和编辑记录。

宿主 owner 判定、回环预览以及写事务分别核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) owner 准入、文件与分享边界如何核对？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在本地可信预览观察会话反馈。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实预览与回退未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/client.js、lib/design-transactions.js、lib/embedded-trust.js、lib/index.js、lib/phone.js、lib/serve.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定根插件及其挂载；本地正常授权用法。
- 下一步：未运行目标包，静读固定源。

**分析版本**

- **仓库**：[OrderG-X/dsh-design-studio](https://github.com/OrderG-X/dsh-design-studio)
- **版本号**：2.2.1（[固定提交 49e1bcf](https://github.com/OrderG-X/dsh-design-studio/tree/49e1bcfbb23f4ab03fc74b649b9109966429de43)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 会话邻接可能减少错页与反馈遗漏。

未运行目标包，静读固定源。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 9 | 8303 | 7795 | 473 | — |
| .md | source | 28 | 2375 | — | — | 63328 |
| .js | source | 66 | 55854 | 48586 | 6470 | — |
| .mjs | example | 1 | 45 | 40 | 7 | — |
| .mjs | test | 43 | 18072 | 15761 | 2135 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/OrderG-X/dsh-design-studio/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 30](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=30&color=737b86&logo=github)](https://github.com/OrderG-X/dsh-design-studio/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 30](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=30&color=737b86&logo=github)](https://github.com/OrderG-X/dsh-design-studio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以正式旧稿 09cc3325a8ccaf935c88293566bfb9eb0c8ac13c 的 Q01–Q04 对照固定 49e1bcfbb23f4ab03fc74b649b9109966429de43，核实预览、写事务和入口边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 工作台怎样缩短页面变更和会话反馈？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

DSH 客户端在会话右侧栏展示设计工作台，维持旧版已定位的会话内预览。当前新增一条使其中编辑形成可回查文件、属性和编辑序号的机制。与独立浏览器比较，实际增量是把预览和反馈放在会话附近并记下工作台内编辑；发布后的真实行为仍可归独立浏览器复核。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:22-44](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/package.json#L22-L44)

根 Host、客户端和可选能力实际导出

<details>
<summary>查看原文（23行）</summary>

```text
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./auto": "./lib/auto.js",
    "./auto/locale/*.json": "./locale/auto/*.json",
    "./auto/icon": "./icon.svg",
    "./offline": "./lib/offline.js",
    "./offline/locale/*.json": "./locale/offline/*.json",
    "./offline/icon": "./icon.svg",
    "./annotations": "./lib/annotations-row.js",
    "./annotations/locale/*.json": "./locale/annotations/*.json",
    "./annotations/icon": "./icon.svg",
    "./tool": "./lib/tool.js",
    "./tool/locale/*.json": "./locale/tool/*.json",
    "./tool/icon": "./icon.svg",
    "./skill": "./lib/skill.js",
    "./skill/locale/*.json": "./locale/skill/*.json",
    "./skill/icon": "./icon.svg",
    "./preset": "./lib/preset.js",
    "./preset/locale/*.json": "./locale/preset/*.json",
    "./preset/icon": "./icon.svg",
    "./gallery": "./lib/gallery/index.js",
    "./package.json": "./package.json",
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:3-28](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/cordis.patch.yml#L3-L28)

装配本体、自动预览和可选行

<details>
<summary>查看原文（26行）</summary>

```text
- insert:
    # 设计工作台本体：右侧栏、接口、预览服务器
    - id: dsh-design-studio
      name: dsh-design-studio
    # 自动打开预览（模型写了设计用的 HTML、开发服务器起来时）
    - id: dsh-design-studio-auto
      name: dsh-design-studio/auto
    # 设计库不联网（默认关）：打开后「市场」不访问任何网址，只看下载过的。
    # 反着来是故意的：老版本升级上来没有这一行时，市场照常联网
    - id: dsh-design-studio-offline
      name: dsh-design-studio/offline
      disabled: true
    # 业务标注（试验，默认关）：打开后模型随设计写 annotations.json，右侧栏多一个按钮
    - id: dsh-design-studio-annotations
      name: dsh-design-studio/annotations
      disabled: true
    # 其他模式（标准、创造 …）也能用预览工具、设计技能；设计模式里自带一份，不受这两行影响
    - id: dsh-design-studio-tool
      name: dsh-design-studio/tool
    - id: dsh-design-studio-skill
      name: dsh-design-studio/skill
    # 设计模式：照抄 DSH 标准模式（web-app 的 presets/standard.patch.yml）的全套插件，
    # 人设换成做设计的，再挂上预览工具和设计技能。DSH 标准模式有变动时跟着改；
    # 只写 0.2.1 和 0.2.2 都有的插件——清单里有一个装不上，整个设计模式就不出来
    - id: preset-design
      name: dsh-design-studio/preset
```

</details>

**依据 3 · 源码核查**：[lib/client.js:21038-21050](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/client.js#L21038-L21050)

客户端在宿主注册设计侧栏

<details>
<summary>查看原文（13行）</summary>

```text
      ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
        name: 'sidebar.right.pane.tab',
        key: TAB_ID,
        locale: NS,
        inject: (sessionId) => ({ sid: sessionId, t }),
      }, PreviewTab)), 'dsh-design-studio: tab body')

      // 点选标签（DSH 0.2.1 起有这些服务；没有就不注册，点选照旧插字）
      if (typeof ctx.inject === 'function') ctx.inject(['sessions', 'inputTriggers'], (scope) => {
        if (scope.sessions) scope.effect(() => { sessApi = scope.sessions; return () => { sessApi = null } }, 'dsh-design-studio: stop button')
        if (!scope.inputTriggers || typeof scope.inputTriggers.registerSource !== 'function') return
        // 每种图标一个来源（输入框里的标签只带来源名，图标靠它分）；@ 菜单里不出东西
        for (const i of Object.keys(CHIP_ICON)) {
```

</details>

**依据 4 · 源码核查**：[lib/design-transactions.js:141-169](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/design-transactions.js#L141-L169)

用内容散列、文件及属性记录编辑版本

<details>
<summary>查看原文（29行）</summary>

```text
      const wrapped = value && typeof value === 'object' && !Buffer.isBuffer(value)
      const data = asBytes(wrapped ? value.data : value)
      const hash = data === null ? null : fingerprint(data)
      if (hash === before.hash) continue
      if ((data?.length || 0) > MAX_FILE || (total += (data?.length || 0) + (before.data?.length || 0)) > MAX_TOTAL) throw studioError('backup', '事务超过备份大小')
      items.push({ key, settings: settingsFiles.includes(key), before: put(id, before), after: put(id, { data, hash, mode: (wrapped ? value.mode : 0) || before.mode || 0o644 }) })
    }
    const attributes = Object.entries(metadata).map(([key, after]) => {
      const before = key === 'screenOrder' && beforeOrder && !db.screenOrder?.length ? beforeOrder : db[key]
      return { key, before: before ?? null, after: after ?? null }
    }).filter(({ before, after }) => JSON.stringify(before) !== JSON.stringify(after))
    if (!items.length && !attributes.length) return { ok: true, ...response }
    const commitId = randomUUID()
    const change = { id: replayOf || commitId, designId: id, kind, label, pages, beforeRev: rev, afterRev: rev + 1 }
    if (kind === 'text' && detail.after) change.text = detail.after
    if ((kind === 'style' || kind === 'rule') && detail.css) change.css = detail.css
    const record = { change, items, attributes, focus, next: 'undo' }
    if (replayOf) db.records[replayOf].next = direction === 'undo' ? 'redo' : 'undo'
    else db.records[commitId] = record
    for (const { key, after } of attributes) db[key] = after
    if (attributes.some(a => a.key === 'positions')) db.layoutRev++
    if (items.length || attributes.some(a => a.key === 'settings' || a.key === 'display')) {
      db.edits.push({
        ...detail, seq: db.nextSeq++, kind: replayOf ? 'replay' : (detail.kind || kind), label, pageKeys: pages,
        files: items.map(i => i.key), expectedHashes: Object.fromEntries(items.map(i => [i.key, i.after.hash])),
        settings: kind === 'settings' || attributes.some(a => a.key === 'settings' || a.key === 'display') || items.some(i => i.settings),
        settingsFiles: items.filter(i => i.settings).map(i => i.key),
        scope: target.scope, root: target.root, at: now(), ...(direction ? { direction } : {}),
      })
```

</details>

#### 缺口

- 未实际修改页面或回传选择
  **影响**：未知是否减少误页和遗漏
  **进一步探讨**：用同一页面比较侧栏与浏览器反馈路径

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地预览和工作台编辑如何保护文件边界？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

文件预览在选定根中检查真实路径，分别复用自己的回环预览端口。选定根是本次暴露边界，采用时要确保根选择符合工作区任务。新增编辑事务记录前后内容散列，在写入前重检，部分写入失败时恢复已应用项并清理日志。外部编辑冲突和崩溃恢复要分别验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/serve.js:289-309](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/serve.js#L289-L309)

文件路径限定在选定根

<details>
<summary>查看原文（21行）</summary>

```text
  const realRoot = fs.realpathSync(root)
  return real === realRoot || real.startsWith(realRoot + path.sep)
}

/** URL 路径 → 根目录下的真实文件；跳出根目录（含软链接）返回 null */
export function resolveInRoot(root, pathname) {
  let rel
  try { rel = decodeURIComponent(pathname) } catch { return null }
  if (rel.includes('\0')) return null
  if (path.sep === '\\') rel = rel.replace(/\\/g, '/') // Windows：反斜杠也是分隔符，先换成 / 再去掉 ..（不然 ..\ 绕得出去）
  const abs = path.resolve(root, '.' + path.posix.normalize('/' + rel))
  const base = path.resolve(root)
  if (abs !== base && !abs.startsWith(base + path.sep)) return null // 文件还不存在（正在写的草稿）也不许出根目录
  let real
  try { real = fs.realpathSync(abs) } catch { return { abs, real: null } }
  if (!inRoot(root, real)) return null
  return { abs, real }
}

/** 文件在设计目录里的相对路径（报错用；真实路径对不上就给文件名） */
function relOf(root, file) {
```

</details>

**依据 2 · 源码核查**：[lib/serve.js:1018-1032](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/serve.js#L1018-L1032)

预览以独立端口监听回环

<details>
<summary>查看原文（15行）</summary>

```text
    entry.server = server
    servers.set(key, entry)
    const listen = (p) => new Promise((resolve, reject) => {
      server.once('error', reject)
      server.listen(p, '127.0.0.1', () => {
        server.off('error', reject)
        resolve()
      })
    })
    const wanted = Number.isInteger(Number(want)) && want > 0 && want < 65536 ? Number(want) : 0
    entry.ready = (wanted ? listen(wanted).catch(() => listen(0)) : listen(0)).then(() => {
      entry.listenPort = server.address().port
      entry.origin = `http://127.0.0.1:${entry.listenPort}`
    })
    try {
```

</details>

**依据 3 · 源码核查**：[lib/design-transactions.js:141-169](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/design-transactions.js#L141-L169)

用内容散列、文件及属性记录编辑版本

<details>
<summary>查看原文（29行）</summary>

```text
      const wrapped = value && typeof value === 'object' && !Buffer.isBuffer(value)
      const data = asBytes(wrapped ? value.data : value)
      const hash = data === null ? null : fingerprint(data)
      if (hash === before.hash) continue
      if ((data?.length || 0) > MAX_FILE || (total += (data?.length || 0) + (before.data?.length || 0)) > MAX_TOTAL) throw studioError('backup', '事务超过备份大小')
      items.push({ key, settings: settingsFiles.includes(key), before: put(id, before), after: put(id, { data, hash, mode: (wrapped ? value.mode : 0) || before.mode || 0o644 }) })
    }
    const attributes = Object.entries(metadata).map(([key, after]) => {
      const before = key === 'screenOrder' && beforeOrder && !db.screenOrder?.length ? beforeOrder : db[key]
      return { key, before: before ?? null, after: after ?? null }
    }).filter(({ before, after }) => JSON.stringify(before) !== JSON.stringify(after))
    if (!items.length && !attributes.length) return { ok: true, ...response }
    const commitId = randomUUID()
    const change = { id: replayOf || commitId, designId: id, kind, label, pages, beforeRev: rev, afterRev: rev + 1 }
    if (kind === 'text' && detail.after) change.text = detail.after
    if ((kind === 'style' || kind === 'rule') && detail.css) change.css = detail.css
    const record = { change, items, attributes, focus, next: 'undo' }
    if (replayOf) db.records[replayOf].next = direction === 'undo' ? 'redo' : 'undo'
    else db.records[commitId] = record
    for (const { key, after } of attributes) db[key] = after
    if (attributes.some(a => a.key === 'positions')) db.layoutRev++
    if (items.length || attributes.some(a => a.key === 'settings' || a.key === 'display')) {
      db.edits.push({
        ...detail, seq: db.nextSeq++, kind: replayOf ? 'replay' : (detail.kind || kind), label, pageKeys: pages,
        files: items.map(i => i.key), expectedHashes: Object.fromEntries(items.map(i => [i.key, i.after.hash])),
        settings: kind === 'settings' || attributes.some(a => a.key === 'settings' || a.key === 'display') || items.some(i => i.settings),
        settingsFiles: items.filter(i => i.settings).map(i => i.key),
        scope: target.scope, root: target.root, at: now(), ...(direction ? { direction } : {}),
      })
```

</details>

**依据 4 · 源码核查**：[lib/design-transactions.js:171-193](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/design-transactions.js#L171-L193)

临时日志、重检散列、异常回滚

<details>
<summary>查看原文（23行）</summary>

```text
    const result = { ok: true, ...response, change, layoutRev: db.layoutRev, ...(focus ? { focus: { from: focus.before, to: focus.after } } : {}) }
    if (request) db.requests[request] = result
    db.lastCommit = commitId
    if (base && items.length) atomicWrite(journal(id), JSON.stringify({ id: commitId, root: fs.realpathSync(target.root), items }))
    const applied = []
    let rollbackEffect
    try {
      for (const item of items) if (readItem(target.root, item.key).hash !== item.before.hash) throw studioError('changed', item.key + ' 已更新')
      rollbackEffect = beforeWrite?.()
      for (const item of items) {
        if (readItem(target.root, item.key).hash !== item.before.hash) throw studioError('changed', item.key + ' 已更新')
        replace(id, target.root, item.key, item.after, write)
        applied.push(item)
      }
      save(id, db)
    } catch (e) {
      rollback(id, target.root, applied)
      rollbackEffect?.()
      if (base) fs.rmSync(journal(id), { force: true })
      throw e
    }
    if (base) try { fs.rmSync(journal(id), { force: true }) } catch (e) { log(e) }
    return result
```

</details>

#### 缺口

- 未验文件冲突、崩溃和改动恢复
  **影响**：不能将静态记录视为工作区完全无损
  **进一步探讨**：在临时受信任工作区对照撤销和拒绝冲突

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 宿主管理、预览和外部能力的边界是什么？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

当前管理入口在收到宿主认证的身份时要求 owner，兼容旧宿主时依宿主连接服务或本机围栏判定。页面预览和手机分享是分开的监听，严格页面与常规 iframe 处理有差别。嵌入工程渲染有面板确认，绑定当前工程快照。离线市场及标注行默认关闭的旧结论保留，市场的离线模式需显式打开。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1472-1493](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/index.js#L1472-L1493)

宿主 owner 准入与兼容分支

<details>
<summary>查看原文（22行）</summary>

```text
  function admit(req, res) {
    const peer = req[ADMITTED]
    if (peer) {
      // DSH 的 WebServer 准入已经验过登录与来源（见 ADMITTED 的说明）；设计台只给「主人」用：别的身份（以后 DSH 加的访客之类）一律不让进
      if (peer.principal && peer.principal.kind === 'owner') return true
      json(res, 403, { error: 'forbidden' })
      return false
    }
    const conn = connectionOf(ctx)
    if (conn) {
      const rejected = conn.requestRejection(req)
      if (rejected) {
        json(res, rejected, { error: rejected === 401 ? 'unauthorized' : 'forbidden' })
        return false
      }
      return true
    }
    if (!LOOPBACK.has(req.socket.remoteAddress) || !fenceOk(req, ownHost(ctx))) {
      json(res, 403, { error: 'forbidden' })
      return false
    }
    return true
```

</details>

**依据 2 · 源码核查**：[lib/serve.js:1018-1032](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/serve.js#L1018-L1032)

预览以独立端口监听回环

<details>
<summary>查看原文（15行）</summary>

```text
    entry.server = server
    servers.set(key, entry)
    const listen = (p) => new Promise((resolve, reject) => {
      server.once('error', reject)
      server.listen(p, '127.0.0.1', () => {
        server.off('error', reject)
        resolve()
      })
    })
    const wanted = Number.isInteger(Number(want)) && want > 0 && want < 65536 ? Number(want) : 0
    entry.ready = (wanted ? listen(wanted).catch(() => listen(0)) : listen(0)).then(() => {
      entry.listenPort = server.address().port
      entry.origin = `http://127.0.0.1:${entry.listenPort}`
    })
    try {
```

</details>

**依据 3 · 源码核查**：[lib/phone.js:137-152](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/phone.js#L137-L152)

手机预览另开地址监听

<details>
<summary>查看原文（16行）</summary>

```text
    server.on('upgrade', (req, socket, head) => {
      try { upgrade(s, req, socket, head) } catch (e) { log(e); socket.destroy() }
    })
    server.on('connection', (c) => { s.sockets.add(c); c.on('close', () => s.sockets.delete(c)) })
    server.on('clientError', (_e, c) => c.destroy())
    s.server = server
    shares.set(session, s)
    try {
      await new Promise((resolve, reject) => {
        server.once('error', reject)
        server.listen(0, ip, () => resolve())
      })
    } catch (e) {
      shares.delete(session)
      log(e)
      return { on: false, error: 'listen', message: e.message }
```

</details>

**依据 4 · 源码核查**：[lib/embedded-trust.js:60-76](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/embedded-trust.js#L60-L76)

嵌入渲染允许确认绑定当前快照

<details>
<summary>查看原文（17行）</summary>

```text

// Only the panel can return a challenge, bound to the session, design, screen
// and exact copy. The model tool never takes an approval field.
export function createRenderConsent() {
  const secret = randomBytes(32)
  const grants = new Map()
  return (project, scope, reply) => {
    const { dir, fingerprint } = project
    if (grants.get(dir) === fingerprint) return { allowed: true }
    const ticket = createHmac('sha256', secret).update(JSON.stringify([scope, dir, fingerprint])).digest('hex')
    if (ticket === reply) {
      grants.set(dir, fingerprint)
      return { allowed: true }
    }
    return { allowed: false, ticket }
  }
}
```

</details>

**依据 5 · 源码核查**：[lib/client.js:9978-9982](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/client.js#L9978-L9982)

普通和严格预览 iframe 行为不同

```text
            className: 'ddp-frame' + (f.id === cur ? ' cur' + (f.dir ? (f.dir > 0 ? ' fin-r' : ' fin-l') : '') + (f.id === held ? ' held' : '') : f.id < cur ? ' old' + (f.id === held && frames.find(x => x.id === cur)?.dir ? ' fin-out' : '') : ''),
            ...(typeof f.doc === 'string' ? { srcDoc: f.doc, sandbox: strict ? 'allow-scripts' : 'allow-scripts allow-forms', referrerPolicy: 'no-referrer' }
              : strict ? { src: f.src, sandbox: 'allow-scripts allow-same-origin', referrerPolicy: 'no-referrer' } : { src: f.src }),
            title: props.label || '',
            tabIndex: f.id === cur && f.id !== held ? 0 : -1,
```

**依据 6 · 源码核查**：[cordis.patch.yml:3-28](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/cordis.patch.yml#L3-L28)

装配本体、自动预览和可选行

<details>
<summary>查看原文（26行）</summary>

```text
- insert:
    # 设计工作台本体：右侧栏、接口、预览服务器
    - id: dsh-design-studio
      name: dsh-design-studio
    # 自动打开预览（模型写了设计用的 HTML、开发服务器起来时）
    - id: dsh-design-studio-auto
      name: dsh-design-studio/auto
    # 设计库不联网（默认关）：打开后「市场」不访问任何网址，只看下载过的。
    # 反着来是故意的：老版本升级上来没有这一行时，市场照常联网
    - id: dsh-design-studio-offline
      name: dsh-design-studio/offline
      disabled: true
    # 业务标注（试验，默认关）：打开后模型随设计写 annotations.json，右侧栏多一个按钮
    - id: dsh-design-studio-annotations
      name: dsh-design-studio/annotations
      disabled: true
    # 其他模式（标准、创造 …）也能用预览工具、设计技能；设计模式里自带一份，不受这两行影响
    - id: dsh-design-studio-tool
      name: dsh-design-studio/tool
    - id: dsh-design-studio-skill
      name: dsh-design-studio/skill
    # 设计模式：照抄 DSH 标准模式（web-app 的 presets/standard.patch.yml）的全套插件，
    # 人设换成做设计的，再挂上预览工具和设计技能。DSH 标准模式有变动时跟着改；
    # 只写 0.2.1 和 0.2.2 都有的插件——清单里有一个装不上，整个设计模式就不出来
    - id: preset-design
      name: dsh-design-studio/preset
```

</details>

#### 缺口

- 未验宿主版本或手机网络实际准入
  **影响**：不能外推所有预览模式共用隔离等级
  **进一步探讨**：以默认本地可信预览先验，其他入口另审

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些人适合试用，如何核算错页、重做和退出？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

经常让模型改本地 UI 的使用者可观察只开的本地预览。以同一页面比较默认浏览器和宿主侧栏完成定位、反馈、复核及撤回的全过程。改动误入其他文件、预览连错会话或多出预期外监听，关闭预览与分享、恢复样本并回独立浏览器。兼容性、所需时间和长期素材成本仍待验。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:21038-21050](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/client.js#L21038-L21050)

客户端在宿主注册设计侧栏

<details>
<summary>查看原文（13行）</summary>

```text
      ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
        name: 'sidebar.right.pane.tab',
        key: TAB_ID,
        locale: NS,
        inject: (sessionId) => ({ sid: sessionId, t }),
      }, PreviewTab)), 'dsh-design-studio: tab body')

      // 点选标签（DSH 0.2.1 起有这些服务；没有就不注册，点选照旧插字）
      if (typeof ctx.inject === 'function') ctx.inject(['sessions', 'inputTriggers'], (scope) => {
        if (scope.sessions) scope.effect(() => { sessApi = scope.sessions; return () => { sessApi = null } }, 'dsh-design-studio: stop button')
        if (!scope.inputTriggers || typeof scope.inputTriggers.registerSource !== 'function') return
        // 每种图标一个来源（输入框里的标签只带来源名，图标靠它分）；@ 菜单里不出东西
        for (const i of Object.keys(CHIP_ICON)) {
```

</details>

**依据 2 · 源码核查**：[lib/design-transactions.js:171-193](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/design-transactions.js#L171-L193)

临时日志、重检散列、异常回滚

<details>
<summary>查看原文（23行）</summary>

```text
    const result = { ok: true, ...response, change, layoutRev: db.layoutRev, ...(focus ? { focus: { from: focus.before, to: focus.after } } : {}) }
    if (request) db.requests[request] = result
    db.lastCommit = commitId
    if (base && items.length) atomicWrite(journal(id), JSON.stringify({ id: commitId, root: fs.realpathSync(target.root), items }))
    const applied = []
    let rollbackEffect
    try {
      for (const item of items) if (readItem(target.root, item.key).hash !== item.before.hash) throw studioError('changed', item.key + ' 已更新')
      rollbackEffect = beforeWrite?.()
      for (const item of items) {
        if (readItem(target.root, item.key).hash !== item.before.hash) throw studioError('changed', item.key + ' 已更新')
        replace(id, target.root, item.key, item.after, write)
        applied.push(item)
      }
      save(id, db)
    } catch (e) {
      rollback(id, target.root, applied)
      rollbackEffect?.()
      if (base) fs.rmSync(journal(id), { force: true })
      throw e
    }
    if (base) try { fs.rmSync(journal(id), { force: true }) } catch (e) { log(e) }
    return result
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1472-1493](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/index.js#L1472-L1493)

宿主 owner 准入与兼容分支

<details>
<summary>查看原文（22行）</summary>

```text
  function admit(req, res) {
    const peer = req[ADMITTED]
    if (peer) {
      // DSH 的 WebServer 准入已经验过登录与来源（见 ADMITTED 的说明）；设计台只给「主人」用：别的身份（以后 DSH 加的访客之类）一律不让进
      if (peer.principal && peer.principal.kind === 'owner') return true
      json(res, 403, { error: 'forbidden' })
      return false
    }
    const conn = connectionOf(ctx)
    if (conn) {
      const rejected = conn.requestRejection(req)
      if (rejected) {
        json(res, rejected, { error: rejected === 401 ? 'unauthorized' : 'forbidden' })
        return false
      }
      return true
    }
    if (!LOOPBACK.has(req.socket.remoteAddress) || !fenceOk(req, ownHost(ctx))) {
      json(res, 403, { error: 'forbidden' })
      return false
    }
    return true
```

</details>

**依据 4 · 源码核查**：[lib/serve.js:1018-1032](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/serve.js#L1018-L1032)

预览以独立端口监听回环

<details>
<summary>查看原文（15行）</summary>

```text
    entry.server = server
    servers.set(key, entry)
    const listen = (p) => new Promise((resolve, reject) => {
      server.once('error', reject)
      server.listen(p, '127.0.0.1', () => {
        server.off('error', reject)
        resolve()
      })
    })
    const wanted = Number.isInteger(Number(want)) && want > 0 && want < 65536 ? Number(want) : 0
    entry.ready = (wanted ? listen(wanted).catch(() => listen(0)) : listen(0)).then(() => {
      entry.listenPort = server.address().port
      entry.origin = `http://127.0.0.1:${entry.listenPort}`
    })
    try {
```

</details>

**依据 5 · 源码核查**：[lib/phone.js:137-152](https://github.com/OrderG-X/dsh-design-studio/blob/49e1bcfbb23f4ab03fc74b649b9109966429de43/lib/phone.js#L137-L152)

手机预览另开地址监听

<details>
<summary>查看原文（16行）</summary>

```text
    server.on('upgrade', (req, socket, head) => {
      try { upgrade(s, req, socket, head) } catch (e) { log(e); socket.destroy() }
    })
    server.on('connection', (c) => { s.sockets.add(c); c.on('close', () => s.sockets.delete(c)) })
    server.on('clientError', (_e, c) => c.destroy())
    s.server = server
    shares.set(session, s)
    try {
      await new Promise((resolve, reject) => {
        server.once('error', reject)
        server.listen(0, ip, () => resolve())
      })
    } catch (e) {
      shares.delete(session)
      log(e)
      return { on: false, error: 'listen', message: e.message }
```

</details>

#### 缺口

- 未获得真 UI 耗时或退出实测
  **影响**：无法量化迁移成本和回报
  **进一步探讨**：用可丢弃的本地样本记录准确率、恢复时间和退出状态

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
