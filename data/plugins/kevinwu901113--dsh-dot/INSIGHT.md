# Dot

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a9221d0](https://github.com/Kevinwu901113/dsh-dot/tree/a9221d09a7ae688dbc8c4c8b655022f29ef81c77)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Kevinwu901113/dsh-dot) [![npm 30d 8,272](https://img.shields.io/static/v1?label=npm+30d&message=8%2C272&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dot-life) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dot-life)
<!-- END META -->

> **功能**：在 DSH 中装配独立角色与记忆，用本地事情簿记录事项和结果。

> **亮点**：[Q01](#research-q01) 用持久账本标示排队、运行、完成和重启失败。

> **主要限制**：[Q02](#research-q02) 重启失败不能推断原动作未完成，需回原产物。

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
  - [Q01 · 事情簿如何从日常角色延续到待办？](#detail-section-11)
  - [Q02 · 重启时未完成事项怎么办？](#detail-section-12)
  - [Q03 · 本地台账和真实执行权限在哪分开核验？](#detail-section-13)
  - [Q04 · 什么时候比普通待办更值得看？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想理解角色任务状态如何持久化的个人维护者。

人工保存待办、结果和确认情况。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 台账 | 解释阶段与失败 | 核对真实结果 |
| 角色 | 单独维护上下文 | 依赖宿主 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH profile 与本地数据 | 必要 | 查看角色台账 | 用普通待办 |
| 已批准模型和设备 | 实际动作条件 | 另行验收 | 仅观察 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 查看 | 维护者给合成资料 | 检查每步记录 |
| 验证 | 重启后核对实际结果 | 不明时人工处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 本地 profile | 检查设置与记录 | 未测 |
| 持续 | 可选模型与设备 | 复核同意及状态 | 未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 定位 | 持久台账 | 真实完成率 |

> **思考**：[Q02](#research-q02) 重启失败不能推断原动作未完成，需回原产物。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用持久账本标示排队、运行、完成和重启失败。

[Q02](#research-q02) 对旧格式、重启和保留义务分别处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 重启失败不能推断原动作未完成，需回原产物。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只用本地合成样例观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持账本、同意记录与恢复分工，未验设备和运行。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/dot/core.js、src/dot/ledger.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 v0.26.6 的角色入口、事情簿、重启及审批分工。未启动设备、联网、执行工具或进行外部自动操作。
- 下一步：人工核对批准和外部结果，保留原待办退出。

**分析版本**

- **仓库**：[Kevinwu901113/dsh-dot](https://github.com/Kevinwu901113/dsh-dot)
- **版本号**：0.26.6（[固定提交 a9221d0](https://github.com/Kevinwu901113/dsh-dot/tree/a9221d09a7ae688dbc8c4c8b655022f29ef81c77)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证并列显示事项状态和最近确认结果，减少重启误判。

人工核对批准和外部结果，保留原待办退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 11 | 1449 | 1242 | 184 | — |
| .md | source | 23 | 5457 | — | — | 165694 |
| .js | source | 84 | 19217 | 13972 | 4970 | — |
| .cjs | source | 1 | 31 | 23 | 6 | — |
| .js | test | 44 | 12575 | 11242 | 946 | — |
| .js | example | 1 | 22 | 20 | 2 | — |
| .ts | source | 5 | 329 | 243 | 64 | — |
| .tsx | source | 3 | 165 | 122 | 27 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Kevinwu901113/dsh-dot/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Kevinwu901113/dsh-dot/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Kevinwu901113/dsh-dot/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：给角色一条只涉及本人数据的日常提醒时，怎样确认事情簿中的排队、完成、重启失败与同意各自代表什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 事情簿如何从日常角色延续到待办？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主加载角色模块时创建独立账本与人类同意记录。打开事项时写入任务和设备字段并标为排队，启动后入运行，最后记录结果与责任来源。相比让模型单独写一段进度，持久状态可供下一次会话查对。但用户仍需独立验证事情真正完成。

#### 证据与依据

**依据 1 · 源码核查**：[src/dot/core.js:346-358](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/core.js#L346-L358)

账本、同意和工具注册。

<details>
<summary>查看原文（13行）</summary>

```text
  turnNote({ name: 'dot:woke', order: 898, text: ({ agent }) => (agent.session.id === sessions.last() ? sleep.wokeNote() : '') });
  ctx.effect(() => hw.disposePhoneHome, 'dsh-dot: phone back to its home screen');
  // The book of things (ledger.js): every thing she gives her hands, and what came of it.
  dot.ledger = createLedger({ store });
  // What he said yes to (consent.js).
  dot.consent = createConsent({ store });
  // Her hands (hands.js, made in hands-wiring.js).
  hw.makeHands();
  // A thing a restart cut off is told to her once, when her conversation can be reached.
  ctx.effect(hw.restartCut, 'dsh-dot: what a restart cut off');
  ctx.inject(['tools'], (scope) => tools.register(scope));
  ctx.inject(['systemPrompt'], (scope) => {
    scope.effect(() => scope.systemPrompt.section({ name: 'dot:hands', order: 59, text: (c) => (dot.hands?.isHands(c.agent?.session?.id, c.agent?.session?.header?.cwd) ? prompt('dot.hands.system') : '') }), 'dsh-dot: hands section');
```

</details>

**依据 2 · 源码核查**：[src/dot/ledger.js:97-121](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/ledger.js#L97-L121)

排队、运行及终态写入。

<details>
<summary>查看原文（25行）</summary>

```text
    /** A new thing, queued. → its id */
    open({ asker = 'her', device = '', task = '', ...more } = {}) {
      const e = { id: `t${++n}`, asker, device, task: String(task), state: 'queued', steps: 0, tokens: { in: 0, cached: 0, out: 0 }, openedAt: now(), ...more };
      list.push(e); save();
      return e.id;
    },
    /** It is being done now. */
    begin(id, more = {}) { const e = find(id); if (!e || e.state === 'ended') return; Object.assign(e, { state: 'running', startedAt: now() }, more); save(); },
    /** Counted as it goes; written down with the next change of state. */
    // `units` and `yuan`: what the call cost (src/price.js charge), added up as it goes.
    count(id, { steps = 0, tokens, units, yuan } = {}) {
      const e = find(id); if (!e) return;
      e.steps += steps;
      if (tokens) for (const k of ['in', 'cached', 'out']) e.tokens[k] += Number(tokens[k] ?? 0) || 0;
      if (units !== undefined) e.units = (e.units ?? 0) + (Number(units) || 0);
      if (yuan !== undefined) e.yuan = addYuan(e.yuan, yuan);
    },
    /** It is over, this way. Once: an ended thing stays as it ended. */
    end(id, { outcome, by = 'code', cause = '', error = '', summary = '', detail = '', name = '', question = '', ask = null } = {}) {
      const e = find(id);
      if (!e || e.state === 'ended') return e;
      const some = (o) => Object.fromEntries(Object.entries(o).filter(([, v]) => v));
      Object.assign(e, { state: 'ended', outcome, by, endedAt: now(), ...some({ cause, error, summary, detail, name, question }), ...(ask ? { ask } : {}) });
      save();
      return e;
```

</details>

#### 缺口

- 未实测角色和日志。
  **影响**：无法判断真实提醒是否被正确接受。
  **进一步探讨**：用合成事件核对逐步状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重启时未完成事项怎么办？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

账本启动把上次非终态记录关闭为 restart 失败，保留近期记录和仍欠着的旧事项。兼容逻辑把旧说明转成几个字段；旧资料和真正需要接续的当前事项不能以一条状态说明混用。重启失败不能说明外部原动作从未发生，复核用户实际结果再看是否另开事项。

#### 证据与依据

**依据 1 · 源码核查**：[src/dot/ledger.js:31-42](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/ledger.js#L31-L42)

旧字段转成原因和结果。

<details>
<summary>查看原文（12行）</summary>

```text
export function factsOf(e) {
  if (!e || !('why' in e || 'result' in e)) return e;
  const { why = '', result = '', ...rest } = e;
  const w = String(why);
  const cause = w === 'restart' || /重启/.test(w) ? 'restart' : /too long/.test(w) ? 'timeout' : /no hands session/.test(w) ? 'no-session' : /^broke off/.test(w) ? 'broke-off' : /no result/.test(w) ? 'no-result' : w === 'interrupted' ? 'interrupted' : e.outcome === 'stopped' ? 'stopped' : w ? 'broke-off' : '';
  return {
    ...rest,
    ...(cause && !rest.cause ? { cause } : {}),
    ...(!rest.by && e.outcome === 'stopped' ? { by: /^他/.test(w) ? 'him' : /^她/.test(w) ? 'her' : 'code' } : {}),
    ...(cause === 'broke-off' && w && !rest.error ? { error: w.replace(/^broke off:?\s*/, '').slice(0, 160) } : {}),
    ...(result && !rest.detail ? { detail: String(result) } : {}),
  };
```

</details>

**依据 2 · 源码核查**：[src/dot/ledger.js:72-94](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/ledger.js#L72-L94)

重启未完事项封为失败，保存新与未结。

<details>
<summary>查看原文（23行）</summary>

```text
export function createLedger({ store, key = 'things', keep = 100, now = () => Date.now() }) {
  const raw = (Array.isArray(store.get(key)) ? store.get(key) : []).filter((e) => e && e.id);
  let list = raw.map(factsOf);
  const folded = list.some((e, i) => e !== raw[i]);
  const cut = [];
  for (const e of list) if (e.state !== 'ended') { Object.assign(e, { state: 'ended', outcome: 'failed', by: 'code', cause: 'restart', endedAt: now() }); cut.push(e); }
  let n = list.reduce((m, e) => Math.max(m, Number(String(e.id).slice(1)) || 0), 0);
  const takenUpOf = () => new Set(list.map((e) => e.after).filter(Boolean));
  // The newest `keep`, and every older one still owed.
  const save = () => {
    const newest = new Set(list.slice(-keep).map((e) => e.id)), takenUp = takenUpOf(), at = now();
    list = list.filter((e) => newest.has(e.id) || openOf(e, { takenUp, at }));
    store.set(key, list);
  };
  // A book from before owed things were kept apart: what ended more than an hour ago was out of sight by then (the
  // old window), and is not brought back as owed now — told or not, it is closed as it stood.
  const since = `${key}OwedSince`;
  let migrated = false;
  if (!store.get(since)) {
    for (const e of list) if (e.state === 'ended' && now() - (e.endedAt ?? 0) > 3600000 && !e.closed && openOf(e, { takenUp: takenUpOf(), at: now() })) { e.closed = { at: now(), why: 'before' }; migrated = true; }
    store.set(since, now());
  }
  if (cut.length || folded || migrated) save();
```

</details>

**依据 3 · 源码核查**：[src/dot/core.js:348-355](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/core.js#L348-L355)

账本与重启切断后的提示。

```text
  // The book of things (ledger.js): every thing she gives her hands, and what came of it.
  dot.ledger = createLedger({ store });
  // What he said yes to (consent.js).
  dot.consent = createConsent({ store });
  // Her hands (hands.js, made in hands-wiring.js).
  hw.makeHands();
  // A thing a restart cut off is told to her once, when her conversation can be reached.
  ctx.effect(hw.restartCut, 'dsh-dot: what a restart cut off');
```

#### 缺口

- 未验证停电和外部动作一部分完成。
  **影响**：不能确认真实情况下可安全重做。
  **进一步探讨**：只对合成事件模拟终态和重启。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地台账和真实执行权限在哪分开核验？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

profile 独立装载角色和记忆，核心读取设置并在停用时退出，同时可取相关设备服务。账本和同意由独立对象建立。日志中有事项不说明允许执行；配置里有同意接口也不证明所有路径贯彻，初试只研究本地事件。可选设备、宿主和模型引入额外维护和审批成本，未经核验不交给外部操作。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:309-325](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/cordis.patch.yml#L309-L325)

角色与可选记忆分开。

<details>
<summary>查看原文（17行）</summary>

```text
    - id: dot
      name: 'dsh-dot-life/dot'
      disabled: !!js "process.env.DSH_DOT_CONTACT === 'off'"
      config:
        # dot's home: her files live here. Her conversation is the one the plugin makes for her, not any session started here.
        home: !!js "process.env.DSH_DOT_HOME ?? ''"
    # 6b. What she remembers (after Hermes and dsh-whale-inurqq): you, her own notes, the people she
    #     meets in her apps, what happened. Her conversation is handed over to a fresh session past
    #     handoffTokens (long before dsh's own compaction at 80% of the window). Files: <home>/memory/.
    - id: dot-memory
      name: 'dsh-dot-life/memory'
      disabled: !!js "process.env.DSH_DOT_MEMORY === 'off'"
      config:
        home: !!js "process.env.DSH_DOT_HOME ?? ''"
        # Next to another memory plugin: auto (people-only when one is found) · full · people-only.
        coexist: !!js "process.env.DSH_DOT_MEMORY_COEXIST ?? 'auto'"
        # handoffTokens: 200000
```

</details>

**依据 2 · 源码核查**：[src/dot/core.js:224-239](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/core.js#L224-L239)

角色退出、服务接口与本地范围。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx, config = {}) {
  const logger = ctx.logger('dsh-dot');
  runPendingReset({ logger }); // a reset scheduled on the dot page: before any state is read (src/reset.js)
  const cfg = { ...defaults, ...setValues(config), ...sectionOf('dot', (m) => logger.warn(m)) };
  if (!validHours(cfg.awakeHours)) { logger.warn(`awakeHours "${cfg.awakeHours}" is not HH:MM-HH:MM; using ${DEFAULT_AWAKE}`); cfg.awakeHours = DEFAULT_AWAKE; }
  if (cfg.enabled === false) { logger.info('off (dsh-dot.json: dot.enabled = false)'); return; }
  const computer = () => ctx.get('dshComputer');
  const phone = () => ctx.get('dshPhone');
  // Every line is kind 'dot' (the activity view sorts by it); a `kind` of the thing recorded is kept as `of`.
  const audit = (event, { kind, ...data } = {}) => (computer()?.audit ?? phone()?.audit)?.({ kind: 'dot', event, ...data, ...(kind !== undefined ? { of: kind } : {}) });
  const home = cfg.home || join(homedir(), 'dot');
  configurePrompts({ home, logger });
  // What a call costs (src/price.js): his own price, when he gave one (interlude.price, the same for every component), and
  // a model without a price said once in the log.
  configurePrice({ price: sectionOf('interlude').price ?? null, warn: (m) => logger.warn(m) });
  // Her state (her conversation, the book of things, his yeses): kept whole on every change, and a file that cannot be
```

</details>

**依据 3 · 源码核查**：[src/dot/core.js:348-355](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/core.js#L348-L355)

同意和账本由不同组件表示。

```text
  // The book of things (ledger.js): every thing she gives her hands, and what came of it.
  dot.ledger = createLedger({ store });
  // What he said yes to (consent.js).
  dot.consent = createConsent({ store });
  // Her hands (hands.js, made in hands-wiring.js).
  hw.makeHands();
  // A thing a restart cut off is told to her once, when her conversation can be reached.
  ctx.effect(hw.restartCut, 'dsh-dot: what a restart cut off');
```

#### 缺口

- 未实测批准、权限和隔离。
  **影响**：不能声称设备调用在所有路径都被完全限制。
  **进一步探讨**：先审阅由授权人员批准的合成账本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候比普通待办更值得看？

**研究主题**：采用判断、新假设与验证

#### 完整回答

用三个本地假用例记录一件完成、一件中断和一件待人确认，比较人工待办看板和事情簿能否解释各自结果。识别不了归属或实际效果时沿用普通待办。将最近已确认结果与事项状态并列，能否减少重启误判仍需对照。

#### 证据与依据

**依据 1 · 源码核查**：[src/dot/ledger.js:114-133](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/ledger.js#L114-L133)

终态、仍欠和记录查看接口。

<details>
<summary>查看原文（20行）</summary>

```text
    /** It is over, this way. Once: an ended thing stays as it ended. */
    end(id, { outcome, by = 'code', cause = '', error = '', summary = '', detail = '', name = '', question = '', ask = null } = {}) {
      const e = find(id);
      if (!e || e.state === 'ended') return e;
      const some = (o) => Object.fromEntries(Object.entries(o).filter(([, v]) => v));
      Object.assign(e, { state: 'ended', outcome, by, endedAt: now(), ...some({ cause, error, summary, detail, name, question }), ...(ask ? { ask } : {}) });
      save();
      return e;
    },
    /** Something learnt about it afterwards (where its last screen was kept, that he was told). */
    note(id, more = {}) { const e = find(id); if (!e) return; Object.assign(e, more); save(); },
    get: (id) => { const e = find(id); return e ? { ...e } : null; },
    /** What is not over: under way first, then what waits, in order. */
    unfinished: () => list.filter((e) => e.state !== 'ended').sort((a, b) => (a.state === 'running' ? 0 : 1) - (b.state === 'running' ? 0 : 1)).map((e) => ({ ...e })),
    /** The newest entries, newest first. */
    recent: (count = 20) => list.slice(-count).reverse().map((e) => ({ ...e })),
    /** Everything still owed (openOf), oldest first, however old: what is under way, what he has not heard, what waits on an answer. */
    owed: () => { const takenUp = takenUpOf(), at = now(); return list.filter((e) => openOf(e, { takenUp, at })).map((e) => ({ ...e })); },
    /** No longer owed, for this reason (a thing she settled otherwise): it stays in the history. */
    close(id, why = '') { const e = find(id); if (!e || e.state !== 'ended') return; e.closed = { at: now(), why: String(why).slice(0, 120) }; save(); },
```

</details>

**依据 2 · 源码核查**：[src/dot/ledger.js:72-84](https://github.com/Kevinwu901113/dsh-dot/blob/a9221d09a7ae688dbc8c4c8b655022f29ef81c77/src/dot/ledger.js#L72-L84)

重启后可核对状态。

<details>
<summary>查看原文（13行）</summary>

```text
export function createLedger({ store, key = 'things', keep = 100, now = () => Date.now() }) {
  const raw = (Array.isArray(store.get(key)) ? store.get(key) : []).filter((e) => e && e.id);
  let list = raw.map(factsOf);
  const folded = list.some((e, i) => e !== raw[i]);
  const cut = [];
  for (const e of list) if (e.state !== 'ended') { Object.assign(e, { state: 'ended', outcome: 'failed', by: 'code', cause: 'restart', endedAt: now() }); cut.push(e); }
  let n = list.reduce((m, e) => Math.max(m, Number(String(e.id).slice(1)) || 0), 0);
  const takenUpOf = () => new Set(list.map((e) => e.after).filter(Boolean));
  // The newest `keep`, and every older one still owed.
  const save = () => {
    const newest = new Set(list.slice(-keep).map((e) => e.id)), takenUp = takenUpOf(), at = now();
    list = list.filter((e) => newest.has(e.id) || openOf(e, { takenUp, at }));
    store.set(key, list);
```

</details>

#### 缺口

- 无真实效率或多设备使用证据。
  **影响**：只建议观察账本机制。
  **进一步探讨**：人工复查合成状态与对应结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
