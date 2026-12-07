# 乔木 Home

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a55e2dc](https://github.com/joeseesun/qiaomu-home-dsh/tree/a55e2dc2a72c99c37603857ea007ccf77395e8e8)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/joeseesun/qiaomu-home-dsh)
<!-- END META -->

> **功能**：把最近会话、待办和插件来源放在 DSH 起点页，支持聚合搜索、快捷打开与浏览器保存。

> **亮点**：[Q01](#research-q01) 把原会话与可扩展插件来源接到同一个工作入口，同时保留各自的打开动作。

> **主要限制**：[Q02](#research-q02) 浏览器记录不会跟随会话同步，来源错误和已缓存结果需区分。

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
  - [Q01 · 起点页能把会话与其他插件工作合到一个入口吗？](#detail-section-11)
  - [Q02 · 某个插件来源退出或故障时会留下什么？](#detail-section-12)
  - [Q03 · 哪些记录属于当前浏览器，什么可能联网？](#detail-section-13)
  - [Q04 · 怎样判断起点页能减少每天恢复工作的时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 中每日恢复会话、跟踪个人待办并访问多个插件的用户。

从 DSH 会话页和各插件逐个找回工作，在已有工作记录中维护待办。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 工作入口 | 聚合检索和恢复 | 来源动作依赖原插件 |
| 浏览器记录 | 本地待办和设置 | 刷新与存储错误需验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH Web 槽位 | 必要 | 主区和侧栏 | 使用原入口 |
| 已注册来源插件 | 聚合来源必要 | 返回项目结果 | 仅检索原会话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 搜索 | 用户输入本人会话或已授权源关键词 | 打开正确事项 |
| 回读 | 重新打开浏览器核对待办和来源 | 失败回到原面板 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 已有 DSH 浏览器 | 取少量任务比较 | 依赖宿主版本 |
| 持续 | 按需外围网络 | 整理个人数据和来源 | 同步与耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 恢复工作 | 真实的两类打开逻辑 | 多来源检索质量 |
| 个人配置 | 浏览器持久化与兼容 | 设备间同步未实现于此入口 |

> **思考**：[Q02](#research-q02) 浏览器记录不会跟随会话同步，来源错误和已缓存结果需区分。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把原会话与可扩展插件来源接到同一个工作入口，同时保留各自的打开动作。

[Q02](#research-q02) 来源的代际校验和浏览器持久化属于不同状态机制。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 浏览器记录不会跟随会话同步，来源错误和已缓存结果需区分。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 对本人任务做起点页和原入口的并排对照。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持入口、来源和持久化逻辑。实际宿主操作与跨设备体验未测。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/client/index.jsx、src/client/original-home/sources.ts、src/client/page.jsx、src/client/providers.js、src/client/store.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v0.3.7 的工作台、会话与插件来源检索、浏览器持久化。未安装 DSH 或执行开发测试。
- 下一步：检查正确会话跳转、来源超时和刷新后的待办。

**分析版本**

- **仓库**：[joeseesun/qiaomu-home-dsh](https://github.com/joeseesun/qiaomu-home-dsh)
- **版本号**：0.3.7（[固定提交 a55e2dc](https://github.com/joeseesun/qiaomu-home-dsh/tree/a55e2dc2a72c99c37603857ea007ccf77395e8e8)）
- **版本日期**：2026-11-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证为会话和来源结果标记出处与更新时间能否减少误打开。

检查正确会话跳转、来源超时和刷新后的待办。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 12 | 8316 | 7855 | 774 | — |
| .md | source | 12 | 374 | — | — | 6693 |
| .mjs | source | 3 | 166 | 134 | 27 | — |
| .jsx | source | 10 | 3424 | 3000 | 199 | — |
| .ts | source | 2 | 203 | 134 | 49 | — |
| .mjs | test | 5 | 1016 | 926 | 63 | — |

</details>

**活跃度**

[![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/joeseesun/qiaomu-home-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：每日重新进入 DSH 工作时，怎样从一个起点找回正确原会话与插件项目，并清楚哪些待办只保存在当前浏览器？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 起点页能把会话与其他插件工作合到一个入口吗？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同一查询分别走 DSH 会话搜索和已注册来源，页面汇合结果并限制数量。打开会话时调用宿主工作区，来源结果则交给该来源的打开动作。相比到每个插件或会话页搜索，入口更集中；不同来源的结果排序由合并顺序影响，并不保证所有条目都在同一页找到。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.jsx:68-93](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/index.jsx#L68-L93)

挂载状态、来源注册表和主页。

<details>
<summary>查看原文（26行）</summary>

```text
  const store = createHomeStore();
  ctx.effect(() => () => store.dispose(), 'qiaomu-home: persist before disposal');
  const providers=createProviderRegistry();
  ctx.effect(()=>ctx.provide("qiaomuHome",providers));
  ctx.effect(()=>()=>providers.dispose());

  /** 传给页面的服务面：组件内全部判空调用。 */
  const services = {
    providers,
    sessions: ctx.get?.('sessions') ?? ctx.sessions,
    workspaces: ctx.get?.('workspaces') ?? ctx.workspaces,
    uiWorkspace: ctx.get?.('uiWorkspace') ?? ctx.uiWorkspace,
  };

  ctx.effect(
    () =>
      ctx.slots.inject('main', () =>
        ctx.slots.register(
          {
            name: 'main',
            key: PANEL_ID,
            locale: NS,
            inject: () => ({ store, services }),
          },
          HomePage,
        ),
```

</details>

**依据 2 · 源码核查**：[src/client/page.jsx:174-212](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/page.jsx#L174-L212)

防抖、合并结果，然后按结果类型打开。

<details>
<summary>查看原文（39行）</summary>

```text
function SessionSearch({ t, services }) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState(null); // null=未搜索 | {items} | 'loading' | 'error'
  const [active, setActive] = useState(0);
  const seqRef = useRef(0);

  useEffect(() => {
    const value = query.trim();
    if (!value) {
      setResults(null);
      return;
    }
    const seq = ++seqRef.current;
    setResults('loading');
    setActive(0);
    const controller = new AbortController();
    const timer = setTimeout(() => {
      Promise.all([
        services.sessions?.search?.(value,controller.signal).catch(()=>null)??Promise.resolve(null),
        services.providers?.search?.(value,8,controller.signal)??Promise.resolve([]),
      ]).then(([result,provided])=>{
        if(seqRef.current!==seq||controller.signal.aborted)return;
        const sessions=result?.ok?(result.value?.items??[]).slice(0,8):[];
        setResults(!provided.length && services.sessions?.search && !result?.ok ? 'error' : {items:[...provided,...sessions].slice(0,12)});
      }).catch(()=>{if(seqRef.current===seq&&!controller.signal.aborted)setResults('error');});
    }, 250);
    return () => {
      clearTimeout(timer);
      controller.abort();
    };
  }, [query, services.sessions,services.providers]);

  const items = results && results !== 'loading' && results !== 'error' ? results.items : [];
  const open = (item) => {
    if (!item) return;
    if(item.providerItem)void Promise.resolve().then(item.open).catch(()=>setResults('error'));else services.uiWorkspace?.openSession?.(item.sessionId);
    setQuery('');
    setResults(null);
  };
```

</details>

#### 缺口

- 未操作真实宿主与来源插件。
  **影响**：不能确认特定来源跳转可完成。
  **进一步探讨**：用本人两个样例会话及一个已兼容来源验证。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 某个插件来源退出或故障时会留下什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

注册表用来源 ID 和加载代数排除迟到结果，读取失败会记录来源错误并保留先前成功的卡片数据。来源注销时清理订阅并从当前快照剔除；已有布局仍可保留卡片标识。Promise 形式的慢来源有统一等待上限，查询失败返回空列表。布局留存依赖存储和宿主实现，维护者需要复查页面实际是旧卡片、空数据还是来源缺失。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/providers.js:16-49](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/providers.js#L16-L49)

检查代次、维护卡片与来源注册生命周期。

<details>
<summary>查看原文（34行）</summary>

```text
  const refresh = async id => {
    const entry = providers.get(id);
    if (!entry || closed) return;
    const generation = ++entry.generation;
    const result = await loadSections(entry.provider);
    if (closed || providers.get(id) !== entry || entry.generation !== generation) return;
    entry.error = result.status === 'error';
    if (result.status === 'ready') entry.sections = result.sections.filter(s => PART.test(s.id)).map(section => ({...section, sourceId: id, cardId: `plugin:${id}:${section.id}`, description: entry.label}));
    entry.actions = loadActions(entry.provider).slice(0, 12).map(action => ({...action, sourceId: id}));
    publish();
  };
  return {
    protocol: 'qiaomu-home', version: 1,
    getSnapshot: () => snapshot,
    subscribe(fn) { if (closed) return () => {}; listeners.add(fn); return () => listeners.delete(fn); },
    register(id, provider, {label = id} = {}) {
      if (closed) throw Error('Home provider registry is disposed');
      if (!PART.test(id) || provider?.protocol !== 'qiaomu-home' || provider.version !== 1 || typeof provider.sections !== 'function') throw Error('Invalid Home provider');
      if (providers.has(id)) throw Error('Home provider already registered');
      const entry = {id, label, provider, sections: [], actions: [], generation: 0, error: false, cleanup: null};
      providers.set(id, entry);
      let active = true;
      const unregister = () => {
        if (!active) return;
        active = false;
        try { entry.cleanup?.(); } finally {
          if (providers.get(id) === entry) { providers.delete(id); publish(); }
        }
      };
      entry.unregister = unregister;
      try { entry.cleanup = typeof provider.subscribe === 'function' ? provider.subscribe(() => void refresh(id)) : null; }
      catch (error) { providers.delete(id); throw error; }
      void refresh(id);
      return unregister;
```

</details>

**依据 2 · 源码核查**：[src/client/original-home/sources.ts:3-15](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/original-home/sources.ts#L3-L15)

给 Promise 提供超时。

<details>
<summary>查看原文（13行）</summary>

```text
/** How long Home waits for one provider before showing the page without it. */
export const PROVIDER_TIMEOUT_MS = 1500;

export type SourceResult =
  | { status: "ready"; sections: HomeSection[] }
  | { status: "error" };

function withTimeout<T>(value: T | Promise<T>, ms: number): Promise<T> {
  if (!(value instanceof Promise)) return Promise.resolve(value);
  return new Promise<T>((resolve, reject) => {
    const timer = globalThis.setTimeout(() => reject(new Error("timeout")), ms);
    value.then((result) => { globalThis.clearTimeout(timer); resolve(result); }, (error: unknown) => { globalThis.clearTimeout(timer); reject(error instanceof Error ? error : new Error(String(error))); });
  });
```

</details>

**依据 3 · 源码核查**：[src/client/original-home/sources.ts:58-85](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/original-home/sources.ts#L58-L85)

失败变来源错误或空检索结果。

<details>
<summary>查看原文（28行）</summary>

```text
export async function loadSections(provider: HomeProvider): Promise<SourceResult> {
  try {
    return { status: "ready", sections: cleanSections(await withTimeout(provider.sections(), PROVIDER_TIMEOUT_MS)) };
  } catch (error) {
    console.warn("Qiaomu Home: a provider failed to load", error);
    return { status: "error" };
  }
}

export function loadActions(provider: HomeProvider): HomeAction[] {
  try {
    const actions = provider.actions?.();
    return Array.isArray(actions) ? actions.filter(validAction) : [];
  } catch (error) {
    console.warn("Qiaomu Home: a provider failed to list actions", error);
    return [];
  }
}

export async function searchProvider(provider: HomeProvider, query: string, limit: number): Promise<HomeItem[]> {
  if (typeof provider.search !== "function") return [];
  try {
    const items = await withTimeout(provider.search(query, limit), PROVIDER_TIMEOUT_MS);
    return Array.isArray(items) ? items.map(cleanItem).filter((item): item is HomeItem => item !== null).slice(0, limit) : [];
  } catch (error) {
    console.warn("Qiaomu Home: a provider search failed", error);
    return [];
  }
```

</details>

**依据 4 · 作者声明**：[README.md:159-165](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/README.md#L159-L165)

作者说明卡片断开、重连及单一集成验证。

```text
## 0.3.0：原版 Home 插件联动

通过 Harness 原生 `qiaomuHome` 服务接入原版 v1 provider 数据协议。来源卡片直接沿用原 Home 列表结构、缩略图、进度与操作样式；卡片在组件库中添加，来源暂时离线时保留布局。搜索同时包含来源结果，快捷操作进入原版分体按钮的下拉菜单。

已与 `qiaomu-ui-learn-dsh` 验证最近设计、全局检索和原版详情跳转；其他插件提供相同协议即可接入。独立来源超时或出错不会阻断主页。新增协议和渲染检查后，共 50 项测试通过。

Native integrations register a provider using `ctx.inject(['qiaomuHome'], ctx => ctx.effect(() => ctx.qiaomuHome.register('my-plugin', provider)))`. The provider follows the original `qiaomu-home` v1 sections/actions/search contract. An optional `subscribe(listener)` returns its cleanup function. Registrations and subscriptions are removed with their owning plugin; saved card IDs remain available for reconnection.
```

#### 缺口

- 未在真实宿主触发下线重连。
  **影响**：不能假设卸载后保存位置一定复原。
  **进一步探讨**：在兼容 profile 观察从正常到卸载再恢复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些记录属于当前浏览器，什么可能联网？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

待办、快捷入口和草稿由浏览器存储，重读时校验形状并保留可兼容的旧设置。保存失败仍能继续操作，但不持久；切设备或浏览器配置后不能依赖相同的记录。作者说明天气、壁纸和外站图标可请求外部服务，搜索一笔输入也可能被提供给原生插件来源实现；使用者应按来源核对数据范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/store.js:68-96](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/store.js#L68-L96)

读取及兼容浏览器保存数据。

<details>
<summary>查看原文（29行）</summary>

```text
export function loadState(storage = globalThis.localStorage) {
  const base = defaultState();
  try {
    const raw = storage?.getItem(STORAGE_KEY);
    if (!raw) return base;
    const parsed = JSON.parse(raw);
    if (parsed === null || typeof parsed !== 'object' || Array.isArray(parsed)) return base;
    const tabs = normalizeTabs(parsed.tabs, parsed.hidden);
    return {
      ...base,
      ...parsed,
      tab: tabs.some((entry) => entry.id === parsed.tab) ? parsed.tab : 'home',
      tabs,
      hidden: parsed.hidden && typeof parsed.hidden === 'object' ? parsed.hidden : {},
      todos: Array.isArray(parsed.todos) ? parsed.todos : [],
      shortcuts: [],
      shortcutGroups: normalizeGroups(parsed.shortcutGroups, parsed.shortcuts),
      focus: parsed.focus && typeof parsed.focus === 'object' ? { ...base.focus, ...parsed.focus } : base.focus,
      quickNotes: Array.isArray(parsed.quickNotes) ? parsed.quickNotes : [],
      scratchpad: typeof parsed.scratchpad === 'string' ? parsed.scratchpad : '',
      dailyFocus:
        parsed.dailyFocus && typeof parsed.dailyFocus === 'object'
          ? {
              date: typeof parsed.dailyFocus.date === 'string' ? parsed.dailyFocus.date : '',
              items: Array.isArray(parsed.dailyFocus.items) ? parsed.dailyFocus.items : [],
            }
          : base.dailyFocus,
      habits: Array.isArray(parsed.habits) ? parsed.habits : [],
      habitLog: parsed.habitLog && typeof parsed.habitLog === 'object' && !Array.isArray(parsed.habitLog) ? parsed.habitLog : {},
```

</details>

**依据 2 · 源码核查**：[src/client/store.js:123-148](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/store.js#L123-L148)

节流保存、异常退化及离开页面刷新。

<details>
<summary>查看原文（26行）</summary>

```text
export function createHomeStore(storage = globalThis.localStorage, lifecycle = globalThis) {
  let state = loadState(storage);
  const listeners = new Set();
  let writeTimer = 0;

  const flush = () => {
    writeTimer = 0;
    try {
      storage?.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch {
      /* 存储不可用时静默：页面依然可用，只是不持久。 */
    }
  };

  const persist = () => {
    if (writeTimer) return;
    writeTimer = setTimeout(flush, 300);
  };

  const flushPending = () => {
    if (writeTimer) {
      clearTimeout(writeTimer);
      flush();
    }
  };
  lifecycle.addEventListener?.('pagehide', flushPending);
```

</details>

**依据 3 · 作者声明**：[README.md:96-101](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/README.md#L96-L101)

作者说明本地数据与可选外部服务。

```text
## 数据与联网边界

- 待办、重点、习惯、记录、便签、回答、快捷入口和页面设置保存在当前 DSH 浏览器环境的 `localStorage`，键为 `dsh-qiaomu-home:v1`。包名调整后仍沿用此键，以保留已有数据；这些内容目前不会自动同步到其他设备或工作区。
- 会话搜索使用 DSH 的本地会话服务；本插件不提供账号或遥测。
- 选择壁纸时，图片从 `images.unsplash.com` 加载，并在界面显示摄影师署名。快捷网址的图标来自 `icons.duckduckgo.com`，会向该服务发送站点域名。
- 天气仅在搜索或选择地点后请求 `geocoding-api.open-meteo.com` 与 `api.open-meteo.com`；多站搜索仅在用户提交时打开目标网站。白噪音在本机生成。
```

#### 缺口

- 未在真实浏览器跟踪存储拒绝或外网请求。
  **影响**：不能据文档宣称所有来源只在本地运行。
  **进一步探讨**：用隔离浏览器对照刷新、禁用存储和断开网络。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断起点页能减少每天恢复工作的时间？

**研究主题**：采用判断、新假设与验证

#### 完整回答

同样用本人已存的会话和一个兼容来源项目，用原来入口和起点页分别找到、打开并回到此前工作。记录正确打开、检索漏项、无来源时恢复步骤和待办刷新后是否保存。若发现浏览器记录不可靠，继续用原工作区或受控笔记。可验证标示每条结果的来源和新鲜度能否减少误打开。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/page.jsx:190-209](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/page.jsx#L190-L209)

搜索聚合及来源打开分派。

<details>
<summary>查看原文（20行）</summary>

```text
    const timer = setTimeout(() => {
      Promise.all([
        services.sessions?.search?.(value,controller.signal).catch(()=>null)??Promise.resolve(null),
        services.providers?.search?.(value,8,controller.signal)??Promise.resolve([]),
      ]).then(([result,provided])=>{
        if(seqRef.current!==seq||controller.signal.aborted)return;
        const sessions=result?.ok?(result.value?.items??[]).slice(0,8):[];
        setResults(!provided.length && services.sessions?.search && !result?.ok ? 'error' : {items:[...provided,...sessions].slice(0,12)});
      }).catch(()=>{if(seqRef.current===seq&&!controller.signal.aborted)setResults('error');});
    }, 250);
    return () => {
      clearTimeout(timer);
      controller.abort();
    };
  }, [query, services.sessions,services.providers]);

  const items = results && results !== 'loading' && results !== 'error' ? results.items : [];
  const open = (item) => {
    if (!item) return;
    if(item.providerItem)void Promise.resolve().then(item.open).catch(()=>setResults('error'));else services.uiWorkspace?.openSession?.(item.sessionId);
```

</details>

**依据 2 · 源码核查**：[src/client/store.js:128-148](https://github.com/joeseesun/qiaomu-home-dsh/blob/a55e2dc2a72c99c37603857ea007ccf77395e8e8/src/client/store.js#L128-L148)

浏览器留存可独立验收。

<details>
<summary>查看原文（21行）</summary>

```text
  const flush = () => {
    writeTimer = 0;
    try {
      storage?.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch {
      /* 存储不可用时静默：页面依然可用，只是不持久。 */
    }
  };

  const persist = () => {
    if (writeTimer) return;
    writeTimer = setTimeout(flush, 300);
  };

  const flushPending = () => {
    if (writeTimer) {
      clearTimeout(writeTimer);
      flush();
    }
  };
  lifecycle.addEventListener?.('pagehide', flushPending);
```

</details>

#### 缺口

- 没有进入任务的时间或跳转结果记录。
  **影响**：采用判断仅限小规模对照。
  **进一步探讨**：计搜索到真实入口的次数和失败恢复时间。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
