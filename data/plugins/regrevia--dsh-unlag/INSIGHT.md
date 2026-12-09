# dsh-unlag

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2ba04a8](https://github.com/regrevia/dsh-unlag/tree/2ba04a86e1ee30735efb92dc38303eee9d6578a7)

<!-- BEGIN META -->
[![GitHub ★ 162](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=162&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/regrevia/dsh-unlag) [![npm 30d 34,182](https://img.shields.io/static/v1?label=npm+30d&message=34%2C182&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-unlag) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-unlag)
<!-- END META -->

> **功能**：为 DSH 桌面和网页提供插件热更新与页面重建入口。

> **亮点**：把宿主插件版本变化和页面重建都放到当前会话可观察的操作中，分别显示更新和留页结果。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：页面是否可刷新与宿主重组是否成功有不同判据。被更新插件的自身任务和草稿需要单独验收。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 一个按钮到底改变什么？](#detail-section-11)
  - [Q02 · 何时留在旧页面？](#detail-section-12)
  - [Q03 · 如何限制自动和 Agent 更新？](#detail-section-13)
  - [Q04 · 控制环境里何时值得试？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复修改本地界面插件，需要观察运行版本并保留当前测试会话的 DSH 开发者。

手工重开 DSH 并回到测试会话检查加载版本。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 宿主重组 | 应用插件源码变化 | 依赖兼容 HMR，插件任务另查 |
| 浏览器页面重建 | 重新加载同一对话界面 | 启动资源及页面保护通过后导航 |
| 状态读回 | 查慢更新和留页原因 | 页面和宿主结果分开 |
| Agent 工具 | 请求宿主更新 | 默认关闭，活跃子任务时拒绝 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 Web 插槽 | 按钮需要 | 显示和执行页内控制 | 不能使用按钮 |
| 宿主 HMR 与资源表 | 换代码需要 | 读取并更换运行插件 | 须核对拒绝或回普通重开 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者用独立 profile 和测试插件 | 可确认当前版本 |
| 核对 | 按配置触发宿主更新或重建 | 核对回执与实际加载 |
| 恢复 | 发现草稿或插件状态异常时停用 | 回到原版本和普通重开 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 与本地测试资源 | 准备 profile 和可抛弃插件 | 未测耗时 |
| 持续 | 队列更新和启动资源读取 | 检查版本和草稿 | 性能幅度未知 |
| 失败恢复 | 保留旧页或普通重开 | 复核任务和会话状态 | 成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 热更新 | 宿主队列重组插件 | 任务持续性及节时 |
| 页面恢复 | 校验和重建动作 | 新页启动与实际性能 |
| 状态回执 | 更新与页面分别回报结果 | 真实不同宿主的失败表现 |

> **思考**：页面是否可刷新与宿主重组是否成功有不同判据。被更新插件的自身任务和草稿需要单独验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把宿主插件版本变化和页面重建都放到当前会话可观察的操作中，分别显示更新和留页结果。[Q01](#research-q01) [Q02](#research-q02)

队列里取得运行基线，可避免用之前的运行状态评估这次操作。导航前对草稿做最后一次复核。资源覆盖检查仍需真实宿主验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

页面是否可刷新与宿主重组是否成功有不同判据。被更新插件的自身任务和草稿需要单独验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用没有长任务或附件的测试 profile 核对加载版本，再把页面刷新作为第二个验收结果。收到未确认提示、旧页留存或插件任务变化时，停止并回普通重开。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认 HMR、操作回执、Web 按钮和导航前保护。当前宿主行为和实际性能收益未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、client.js、EVIDENCE.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定宿主、Web 客户端、HMR、校验和按钮入口。
- 下一步：用可抛弃的插件和草稿核对版本、页面、回执和恢复。

**分析版本**

- **仓库**：[regrevia/dsh-unlag](https://github.com/regrevia/dsh-unlag)
- **版本号**：1.17.16（[固定提交 2ba04a8](https://github.com/regrevia/dsh-unlag/tree/2ba04a86e1ee30735efb92dc38303eee9d6578a7)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分开记录宿主已加载版本与新页面版本，有望减少局部成功的误判。用同一测试更新对照按钮和应用重开。[Q04](#research-q04)

用可抛弃的插件和草稿核对版本、页面、回执和恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 1742 | — | — | 59840 |
| .js | source | 2 | 7479 | 4940 | 2544 | — |
| .mjs | source | 6 | 2089 | 1624 | 340 | — |
| .mjs | test | 74 | 13000 | 10346 | 1752 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/regrevia/dsh-unlag/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/regrevia/dsh-unlag/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/regrevia/dsh-unlag/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：插件开发如何确认一次刷新真实更新了插件，并在草稿、并发或兼容受限时保留可核对状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一个按钮到底改变什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护本地 DSH 界面插件的人，改好后常通过重开应用确认运行版本。dsh-unlag 把两项操作放在一个入口。先请求宿主 HMR 把变更插件重组，再按配置和实际更新结果决定是否重新载入页面。两项都有独立开关，页面刷新和宿主插件版本变更可以分别核对。固定代码登记会话内按钮和没有选中会话时的按钮，其用途覆盖桌面 Web 客户端和浏览器显示的 DSH 页面。

重组调用宿主 HMR 的队列并用运行集合核对结果，插件未提供独立进程重启。收益是少做整应用重开和重复定位，不能归因成终端渲染算法提速；刷新只重建浏览器文档。被替换的插件及其独有运行状态仍可能结束，宿主未重建不能保证插件拥有的任务继续。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:39-51](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/package.json#L39-L51)

DSH 客户端和 bundle 声明。

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.0-rc.1"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-ui-conversation"
      ]
```

</details>

**依据 2 · 源码核查**：[index.js:315-322](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L315-L322)

宿主更新、界面重建与主动入口分别配置。

```text

/** The same rows as plain nodes, which is the shape the settings form projects values through. */
const FIELDS = {
  reloadPlugins: { type: 'boolean', meta: { default: true, description: '按下刷新时换掉插件代码' } },
  reloadInterface: { type: 'boolean', meta: { default: true, description: '按下刷新时重建界面' } },
  autoReload: { type: 'boolean', meta: { default: false, description: '改完文件自动刷新，不必按按钮' } },
  agentRefresh: { type: 'boolean', meta: { default: false, description: '允许在 Agent 里按刷新按钮' } },
}
```

**依据 3 · 源码核查**：[index.js:937-959](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L937-L959)

在 HMR 队列中采样并重组。

<details>
<summary>查看原文（23行）</summary>

```text
    const ask = (service) => {
      const inside = async () => {
        /**
         * The queue is where a stopped press can still be stopped: a cancel that arrives between
         * the first checks and this callback has had whole seconds (another reload may hold the
         * transaction), and asking the app now would apply an update its caller already walked away
         * from. Nothing has been touched at this point, so refusing here leaves the set exactly as
         * the press found it — which is what "cancelled" promises.
         */
        if (stoppedBy(signal)) throw stoppedBeforeStart()
        // Snapshot inside the queue, not before it: what is running at the moment the update starts
        // is what the page needs afterwards. Reading it earlier can name an entry another queued
        // update already replaced, and the update would then be failed for somebody else's change.
        const runningNow = activeEntryIds(ctx).filter((id) => id !== SELF_ENTRY_ID)
        if (stoppedBy(signal)) throw stoppedBeforeStart()
        if (baselineActive === null) baselineActive = runningNow
        attempts += 1
        requiredBefore = runningNow
        return service.reconcileProfile(requiredBefore)
      }
      return context === null
        ? service.runExclusive(inside)
        : context.exit(() => service.runExclusive(inside))
```

</details>

**依据 4 · 源码核查**：[client.js:1974-1983](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L1974-L1983)

仅宿主代码更新时结束页面侧流程。

<details>
<summary>查看原文（10行）</summary>

```text
            replaced = lateDone || status === 'done';
          }
          // The deadline already answered this press: a page rebuilt after that would contradict
          // the sentence the person just read, so the code update is where it stops.
          if (answered) return undefined;
          if (!rebuild) {
            // The plugin half is on and the page half is off: what the press did is worth saying.
            report('replaced');
            return stop(replaced ? 'replaced' : hostSaidOff ? 'off' : 'done');
          }
```

</details>

**依据 5 · 源码核查**：[client.js:2195-2207](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L2195-L2207)

会话和空会话两处入口。

<details>
<summary>查看原文（13行）</summary>

```text
        ctx.slots.inject('conversation.session.header.utilities', () => ctx.slots.register({
          name: 'conversation.session.header.utilities',
          id: 'dsh-unlag', // ui-copy-ignore
          order: 29, // ui-copy-ignore
          label: () => COPY.label, // ui-copy-ignore
        }, ReloadButton));
        // The Session utility above stays exactly where it was. The leading seat is resident
        // before a Session exists; its own snapshot hides this copy as soon as one is selected.
        ctx.slots.inject('conversation.header.leading', () => ctx.slots.register({
          name: 'conversation.header.leading',
          id: 'dsh-unlag:blank-session', // ui-copy-ignore
          label: () => COPY.label, // ui-copy-ignore
        }, BlankSessionReloadButton));
```

</details>

#### 缺口

- 未在真实桌面和 Web 核对一次刷新
  **影响**：不能断言个人宿主实际保留所有任务与终端状态
  **进一步探讨**：用空闲测试 profile 分别验证运行版本、页面地址和会话状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 何时留在旧页面？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主端按启动资源清单检查脚本与代次。验证初始图与检查后图不一致时可以返回阻断；如果第二次取图抛错则记录原因并保留已有验证结果。这种资源检验是重建前的约束，仍无法保证新文档在真实宿主中成功执行。前端先读插件更新结果，迟到时按操作标识重查，失败、需要重启或状态未知时结束。地址明确不可用会保留当前页，检查结果不确定时前端会说明，提示后可以再次人工操作。

真正离开前，前端尝试保存当前输入，检查未发送内容、附件、弹窗及其它插件的就绪标记。草稿在异步保存时变化可触发第二次检查，仍变化则留在原页。导航前同步再查一次，避免检查间隙又出现待发内容。两阶段操作意味着宿主插件可能已更换但页面因保护继续留在原处。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:4218-4259](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L4218-L4259)

读取脚本和代次；二次探测失败与确有换代走不同分支。

<details>
<summary>查看原文（42行）</summary>

```text
export async function verifyStartup(clientModules, rows) {
  let graph = null
  try {
    graph = clientModules.graph()
  } catch (error) {
    return { status: 'blocked', reason: 'list', detail: String(error?.message ?? error) }
  }
  const read = (url) => readStartupScript(clientModules, url)
  /**
   * The bounds this check runs under are read from the list it is about to read. A web profile serves
   * its whole plugin set as one script per boot batch, so a profile with many plugins reaches a size
   * the shipped bound refused — as if it were an attack — and left that page unrebuildable however
   * often the button was pressed. The shipped bound stays the floor for an ordinary list, the list's
   * own width widens it, and the time bound follows the same shape because a body that size costs
   * more than a list of small scripts.
   */
  const limits = startupCheckLimits(rows)
  const budget = verifyBudgetFor(limits.maxScriptBytes > MAX_SCRIPT_BYTES)
  const answer = await verifyStartupRows(graph, read, rows, budget, limits, read)
  /**
   * The update installs a new graph object and never mutates the old one, so a replacement during
   * the read cannot be seen on the object the check started with; it is found by asking the table
   * for its graph again. Bodies read from two different generations would describe a page that
   * never boots, so a swap during the check refuses it instead of approving either side.
   */
  let after = null
  try {
    after = clientModules.graph()
  } catch (error) {
    // The table answered the scripts; only the second look failed. The checked answer stands, and
    // the log keeps the reason a swap could not be ruled out.
    log(`cannot read the plugin table again after a startup check: ${oneLine(error?.message ?? error)}`)
    return answer
  }
  if (answer?.status === 'ok' && (after !== graph || servedRevisionOf(after) !== servedRevisionOf(graph))) {
    return { status: 'blocked', reason: 'generation', detail: 'the plugin set was replaced while its scripts were read' }
  }
  if (answer?.status === 'ok') {
    const proof = await bootGenerationProof(answer)
    if (proof !== null) return proof
  }
  return answer
```

</details>

**依据 2 · 源码核查**：[client.js:1944-1974](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L1944-L1974)

补读慢更新的真实结果。

<details>
<summary>查看原文（31行）</summary>

```text
              if (key === 'applying' || key === 'queued') {
                const settled = verdictOfOperation(await settledOperation(replacedOperation, replacedRequest));
                if (settled === 'failed') {
                  report('plugin-held', 'late-failed');
                  return stop('failed');
                }
                // The update did not finish after all: the page is told it needs a reopen instead
                // of being left on "still applying" forever.
                if (settled === 'restart') {
                  report('plugin-held', 'late-restart');
                  return stop('restart');
                }
                // The update finished but the app could not say the plugins are healthy: the page
                // is left as it is and told why, instead of being rebuilt over an unchecked set.
                if (settled === 'unconfirmed') {
                  report('plugin-held', 'late-unconfirmed');
                  return stop('unconfirmed');
                }
                // The answer ran out before the update did, but the update did finish: the press
                // goes on to the rebuild it was asked for instead of asking for another press.
                if (settled === 'done' || settled === 'off') {
                  report('plugin-held', 'late-done');
                  lateDone = settled === 'done';
                } else {
                  return stop(key);
                }
              } else {
                return stop(key);
              }
            }
            replaced = lateDone || status === 'done';
```

</details>

**依据 3 · 源码核查**：[client.js:1989-2017](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L1989-L2017)

地址判据、不确定提示和页面保护。

<details>
<summary>查看原文（29行）</summary>

```text
          // Before the document is replaced, the address it is replaced with has to answer. A page
          // that cannot come up is not a rebuild; it is a page the person can no longer read.
          const target = inDesktopShell() ? freshAddress() : sameAddress();
          const address = await askAddress(target);
          if (address.refused === true) report('rebuild', `refused:${address.why}`);
          if (!address.safe) {
            const repeat = addressHold !== null && addressHold.target === target && Date.now() - addressHold.at < 60000; // ui-copy-ignore
            if (address.definite || !repeat) {
              if (!address.definite) addressHold = { target, at: Date.now() };
              report('held', replaced ? `applied:document:${address.why}` : `document:${address.why}`);
              return stop(address.definite ? 'cannotLoad' : 'unchecked', replaced);
            }
            addressHold = null;
            report('rebuild', `unchecked:${address.why}`);
          } else {
            addressHold = null;
          }
          if (answered) return undefined;
          const reason = await prepareInterface({ discardAttachments: agreed });
          if (answered) return undefined;
          // The second press on the same files: they are what the press gives up, and that was said
          // before it. Only those files are excused — the save and refusal checks above still ran.
          const discarded = reason === null && agreed !== null ? agreed : null;
          if (discarded !== null) report('rebuild', `attachments:${agreedDetail ?? 'attachments'}`);
          if (reason !== null) {
            if (reason === 'attachments') {
              attachmentsHold = { signature: holdSignature, detail: holdDetail, at: Date.now() };
            }
            // The log keeps the exact check that refused, so a held press can be explained later.
```

</details>

**依据 4 · 源码核查**：[client.js:1467-1508](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L1467-L1508)

弹窗、附件、异步保存与稳定草稿门。

<details>
<summary>查看原文（42行）</summary>

```text
    async function prepareInterface(options = {}) {
      if (!(await startupLooksServable())) return 'blocked';
      /**
       * Everything below reads the page itself: the document, the events it answers, the fields it
       * holds. A page that cannot be read is not a page that can be left running behind a fresh
       * document, and a throw here would end the press as a failure with no reason on screen, so
       * an unreadable page holds the rebuild and says so.
       */
      holdDetail = null;
      holdSignature = null;
      try {
        if (screenHasOpenWindow()) return 'dialog';
        const send = sendHold();
        if (send !== null) {
          holdDetail = send.detail;
          return send.key;
        }
        const attach = attachmentSet();
        if (attach !== null) {
          holdDetail = attach.detail;
          holdSignature = attach.signature;
          if (attach.signature !== options.discardAttachments) return 'attachments';
        }
        /**
         * A save is the save of what the composer held when it ran. Words typed while a plugin was
         * saving are newer than that save, and the app has already written the older text down: a
         * press that leaves now drops them. So the check is made again against what the composer
         * holds after the save, and a composer that moved gets one more save. The count is bounded
         * because a person who keeps typing keeps the page, which is the honest answer.
         */
        for (let round = 0; round < 2; round += 1) {
          const before = draftStamp();
          await commitFocusedField();
          const ready = await otherPluginsAreReady();
          if (!ready || stillHeldBack()) return 'unsaved';
          if (draftStamp() === before) return null;
        }
        return 'unsaved';
      } catch {
        held('screen');
        return 'blocked';
      }
```

</details>

**依据 5 · 源码核查**：[client.js:2028-2055](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L2028-L2055)

导航前最后同步检查。

<details>
<summary>查看原文（28行）</summary>

```text
          /**
           * The address check can take a moment, and a file can be picked or a send started while
           * it waits. Everything read here is synchronous, so the answer describes the document
           * that is about to be replaced — checked with no `await` between it and the navigation.
           */
          const late = finalGate(discarded);
          if (late !== null) {
            if (late.key === 'attachments') {
              attachmentsHold = { signature: late.signature, detail: late.detail, at: Date.now() };
            }
            report('held', replaced ? `applied:${late.key}:${late.detail}` : `${late.key}:${late.detail}`);
            return stop(late.key, replaced);
          }
          // Written only now, when the document really is about to go: a press that was held changed
          // nothing, so the next press must not be turned away as if this one had been answered.
          // The navigation is this press's answer, so the deadline set at its start is spent here.
          answered = true;
          if (pressTimer !== null) clearTimeout(pressTimer);
          pressTimer = null;
          stampWrite();
          rebuiltWrite();
          report('rebuild');
          // One line for the navigation itself: the number of documents that come up after it is
          // the number of loads the person sees, and only the log can count them afterwards.
          report('navigating');
          navigated = true;
          reloadFreshPage(target);
          return undefined;
```

</details>

#### 缺口

- 未在实际宿主测动态脚本与草稿恢复
  **影响**：不能保证该前置验证覆盖所有宿主加载失败
  **进一步探讨**：用虚构草稿与测试插件分别核查留页原因及重建后状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何限制自动和 Agent 更新？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

自动监视与 Agent 刷新默认均关闭。自动监视需要显式打开且宿主服务就绪。人工请求、Agent 请求都进入宿主更新队列，队列真正开始时读取当刻运行的集合；同一请按可关联已结束操作，等待超时不等同于已失败。如果取消发生在实际开始前，队列入口能短路；更新已经开始则不能据此确认撤销。

Agent 入口要求独立授权开关，也要求宿主代码更新开关开启。发现活跃子任务则拒绝，只返回原因。工具执行不负责重新载入页面，人工入口仍需独立核查插件负责的任务与草稿。Web 管理面应留在已授权本地的 DSH 环境；兼容性研究不依赖访问其他实例。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:317-322](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L317-L322)

自动与 Agent 默认关。

```text
const FIELDS = {
  reloadPlugins: { type: 'boolean', meta: { default: true, description: '按下刷新时换掉插件代码' } },
  reloadInterface: { type: 'boolean', meta: { default: true, description: '按下刷新时重建界面' } },
  autoReload: { type: 'boolean', meta: { default: false, description: '改完文件自动刷新，不必按按钮' } },
  agentRefresh: { type: 'boolean', meta: { default: false, description: '允许在 Agent 里按刷新按钮' } },
}
```

**依据 2 · 源码核查**：[index.js:904-908](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L904-L908)

关联的单次请求保留同一操作结果。

```text
    for (const [pressId, row] of joined) {
      if (row?.operationId !== id) continue
      presses.set(pressId, { ...record })
      joined.delete(pressId)
    }
```

**依据 3 · 源码核查**：[index.js:937-970](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L937-L970)

队列内取消判定、运行集合和超时语义。

<details>
<summary>查看原文（34行）</summary>

```text
    const ask = (service) => {
      const inside = async () => {
        /**
         * The queue is where a stopped press can still be stopped: a cancel that arrives between
         * the first checks and this callback has had whole seconds (another reload may hold the
         * transaction), and asking the app now would apply an update its caller already walked away
         * from. Nothing has been touched at this point, so refusing here leaves the set exactly as
         * the press found it — which is what "cancelled" promises.
         */
        if (stoppedBy(signal)) throw stoppedBeforeStart()
        // Snapshot inside the queue, not before it: what is running at the moment the update starts
        // is what the page needs afterwards. Reading it earlier can name an entry another queued
        // update already replaced, and the update would then be failed for somebody else's change.
        const runningNow = activeEntryIds(ctx).filter((id) => id !== SELF_ENTRY_ID)
        if (stoppedBy(signal)) throw stoppedBeforeStart()
        if (baselineActive === null) baselineActive = runningNow
        attempts += 1
        requiredBefore = runningNow
        return service.reconcileProfile(requiredBefore)
      }
      return context === null
        ? service.runExclusive(inside)
        : context.exit(() => service.runExclusive(inside))
    }
    let deadline = null
    const abandoned = () =>
      new Promise((_resolve, reject) => {
        const limit = Number(process.env.DSH_UNLAG_TIMEOUT_MS ?? '') || RELOAD_TIMEOUT_MS
        deadline = setTimeout(() => reject(new Error('the plugin update did not finish in time')), limit)
        deadline.unref?.()
      })
    /**
     * The queue request itself keeps running after this plugin stops waiting for it. It is tracked
     * so a timeout is reported as still applying, never as a failed update that later fires anyway.
```

</details>

**依据 4 · 源码核查**：[index.js:4593-4610](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L4593-L4610)

Agent 专用开关、忙碌子任务拒绝和动作。

<details>
<summary>查看原文（18行）</summary>

```text
      execute: async (args, exec) => { // ui-copy-ignore
        try {
          const switches = switchesFor(config ?? {})
          if (switches.agent !== true) return { status: 'blocked', reason: AGENT_REFRESH_OFF, rebuild: 'unknown' }
          if (switches.plugins !== true) return { status: 'blocked', reason: '刷新按钮里的换插件是关的，先在那里打开', rebuild: 'unknown' }
          const busyChildren = runningSubagents(ctx)
          if (busyChildren.length > 0) {
            log(`agent refresh refused: ${busyChildren.length} subagent(s) still running`)
            return { status: 'blocked', reason: `还有 ${busyChildren.length} 个子任务在跑（${busyChildren.slice(0, 8).join(', ')}），刷新会把它们全部中止；等它们结束再刷新，或请用户手动按刷新键`, rebuild: 'unknown' }
          }
          const requestId = pressIdOf(args?.requestId)
          // A turn that was stopped must not leave a plugin swap behind: the signal is passed into
          // the press, which checks it every time it can still do nothing rather than half a swap.
          const { outcome } = await answerReload(controller, RELOAD_ANSWER_MS, requestId, propOf(exec, 'signal') ?? null)
          return agentAnswer(outcome, requestId)
        } catch (error) {
          log(`the refresh tool could not press: ${error?.message ?? error}`)
          return { status: 'failed', reason: '更新没有完成，当前插件状态需要核对', rebuild: 'unknown' }
```

</details>

**依据 5 · 源码核查**：[index.js:5100-5121](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/index.js#L5100-L5121)

文件监视的服务门槛和异常处理。

<details>
<summary>查看原文（22行）</summary>

```text
    /**
     * Watching needs both the HMR service and an explicit opt-in: the switch defaults off, so no
     * root is installed and no saved file applies anything by itself.
     */
    const syncWatching = () => {
      // Automatic reloading is an extra, and the press is the feature: anything that goes wrong
      // while setting a watch up is said in one line and left off, never turned into a plugin that
      // did not load.
      try {
        if (settingsOf(config ?? {}).autoReload !== true) return
        if (controller.available() === false) {
          closeAll(globalThis[WATCHER_KEY])
          globalThis[WATCHER_KEY] = null
          return
        }
        if (globalThis[WATCHER_KEY] !== null) return
        globalThis[WATCHER_KEY] = controller.startWatching()
        own.watchers = globalThis[WATCHER_KEY]
      } catch (error) {
        closeAll(globalThis[WATCHER_KEY])
        globalThis[WATCHER_KEY] = null
        log(`cannot watch for saved plugin changes: ${error?.message ?? error}; a press still works`)
```

</details>

#### 缺口

- 未用真实宿主观察多按、取消和插件责任任务
  **影响**：未知实际取消窗口和状态一致性
  **进一步探讨**：在无长任务的隔离 profile 验证操作回执与版本对齐

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 控制环境里何时值得试？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

对重复验证本地插件的维护者，可比较整应用重开与按钮路径，以实际加载版本、同一页面和草稿可回读为合格结果。首次需确认 DSH 客户端和 HMR 服务、隔离测试插件并完成一次手工运行。持续需检查宿主版本和兼容性。失败时可能需要回到普通重开，是否节省总时间应将脚本核查、草稿整理及复位都计入。未测耗时、内存变化和插件范围内所有任务能否继续。

建议先在无任务、无附件的测试 profile 按需分别验证代码更新和页面重建。若出现需要重启、目标地址不可用、插件任务中断或草稿不完整，应停止并回普通重开。将宿主更新回执与实际页面版本作为分开的验收记录，可能降低把局部成功误当整体成功的频率。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:1974-2007](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L1974-L2007)

宿主结果与导航分离。

<details>
<summary>查看原文（34行）</summary>

```text
            replaced = lateDone || status === 'done';
          }
          // The deadline already answered this press: a page rebuilt after that would contradict
          // the sentence the person just read, so the code update is where it stops.
          if (answered) return undefined;
          if (!rebuild) {
            // The plugin half is on and the page half is off: what the press did is worth saying.
            report('replaced');
            return stop(replaced ? 'replaced' : hostSaidOff ? 'off' : 'done');
          }
          const agreed = attachmentsHold !== null && Date.now() - attachmentsHold.at < 60000 // ui-copy-ignore
            ? attachmentsHold.signature
            : null;
          const agreedDetail = agreed === null ? null : attachmentsHold.detail;
          attachmentsHold = null;
          // Before the document is replaced, the address it is replaced with has to answer. A page
          // that cannot come up is not a rebuild; it is a page the person can no longer read.
          const target = inDesktopShell() ? freshAddress() : sameAddress();
          const address = await askAddress(target);
          if (address.refused === true) report('rebuild', `refused:${address.why}`);
          if (!address.safe) {
            const repeat = addressHold !== null && addressHold.target === target && Date.now() - addressHold.at < 60000; // ui-copy-ignore
            if (address.definite || !repeat) {
              if (!address.definite) addressHold = { target, at: Date.now() };
              report('held', replaced ? `applied:document:${address.why}` : `document:${address.why}`);
              return stop(address.definite ? 'cannotLoad' : 'unchecked', replaced);
            }
            addressHold = null;
            report('rebuild', `unchecked:${address.why}`);
          } else {
            addressHold = null;
          }
          if (answered) return undefined;
          const reason = await prepareInterface({ discardAttachments: agreed });
```

</details>

**依据 2 · 源码核查**：[client.js:2028-2055](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/client.js#L2028-L2055)

重建动作最后一次核对。

<details>
<summary>查看原文（28行）</summary>

```text
          /**
           * The address check can take a moment, and a file can be picked or a send started while
           * it waits. Everything read here is synchronous, so the answer describes the document
           * that is about to be replaced — checked with no `await` between it and the navigation.
           */
          const late = finalGate(discarded);
          if (late !== null) {
            if (late.key === 'attachments') {
              attachmentsHold = { signature: late.signature, detail: late.detail, at: Date.now() };
            }
            report('held', replaced ? `applied:${late.key}:${late.detail}` : `${late.key}:${late.detail}`);
            return stop(late.key, replaced);
          }
          // Written only now, when the document really is about to go: a press that was held changed
          // nothing, so the next press must not be turned away as if this one had been answered.
          // The navigation is this press's answer, so the deadline set at its start is spent here.
          answered = true;
          if (pressTimer !== null) clearTimeout(pressTimer);
          pressTimer = null;
          stampWrite();
          rebuiltWrite();
          report('rebuild');
          // One line for the navigation itself: the number of documents that come up after it is
          // the number of loads the person sees, and only the log can count them afterwards.
          report('navigating');
          navigated = true;
          reloadFreshPage(target);
          return undefined;
```

</details>

**依据 3 · 作者声明**：[EVIDENCE.md:53-59](https://github.com/regrevia/dsh-unlag/blob/2ba04a86e1ee30735efb92dc38303eee9d6578a7/EVIDENCE.md#L53-L59)

作者记录了特定发布物和加载差异；当前研究未复测。

```text
发布物本身也核对过：从 registry 取回的 `dsh-unlag-1.17.14.tgz`（127,904 字节，sha256 `b890787e…`，shasum `ef71526a…`，与 `npm publish` 打印的一致）里的 `index.js` 与仓库同文件 sha256 相同（`5aa18cb0…`）、`client.js` 相同（`d865ec05…`）、`scripts/live-smoke.mjs` 相同（`bacb2ce2…`），解开后 `node --check` 两个文件都通过，包里没有 `test/`；registry 版本地址 HTTP 200、`dist-tags.latest` 为 `1.17.14`，`gitHead` 为 `da9d606`，`unpackedSize` 423,213 字节、`fileCount` 11。

Release 与「装上的到底是哪一版」分开核：GitHub release `v1.17.14` 已存在，正文与本文件同源。`/dsh-unlag/state` 里的 `version` 读的是**已加载**的那一半，不是磁盘上的 `package.json`：1.17.14 的磁盘文件就位后 `state` 仍报 `1.17.13`，`touch index.js client.js` 等了两秒也没让它重读（1.17.13 那次是有效的，这次不是），最后是按一次 `POST /dsh-unlag/reload` 才把 `state` 推到 `1.17.14`（`code` 跟着换成新值、`operation.status` 为 `done`、`pending` 为 0）。`scripts/live-smoke.mjs` 只报告它读到的版本、不比对包版本，所以 `verdict: true` 可以在跑着旧代码时也成立——「装了」与「加载了」必须分开看。这一版拿实际服务的 bundle 复核过：`/plugins/??dsh-unlag/client.js` HTTP 200、113,189 字节，里面 `restartDetail` 命中 2 次、`RESTART_NAMES_MAX` 命中 3 次，1.17.13 的包里这两个串一个都没有。

1.17.15 的发布物按同一套核过：registry 取回的 `dsh-unlag-1.17.15.tgz`（128,526 字节，sha256 `740cdc8a…`，shasum `faaa37c3…`）解开 11 个文件，`index.js` sha256 `ef4422fb…` 与仓库同文件一致、`client.js` 仍是 `d865ec05…`（这一版没碰页面那一半），两个文件 `node --check` 通过，包里没有 `test/`；`dist-tags.latest` 与版本地址都是 1.17.15。装上的那一半随后真的换过：`POST /dsh-unlag/reload?requestId=release-1.17.15` 之后 `/dsh-unlag/state` 的 `version` 从 `1.17.14` 变成 `1.17.15`、`code` 换成新值、`operation.status` 为 `done`、`rebuild` 为 `safe`、`pending` 为 0，应答里两条 `warnings` 是既定环境里那两个装不起来的插件，与本版无关。

1.17.16 的 registry 包（129.3 kB，shasum `410dc8ff…`，tarball sha256 `7ad5bd73…`，`gitHead=dacc1d6`）已下载解开核对：`client.js` sha256 `b10af913…`、`index.js` sha256 `ef4422fb…`，与仓库逐字节一致，两个入口 `node --check` 通过，包里没有 `test/`。本机 `release-1.17.16-loaded` 后 `/state.version=1.17.16`、`operation.status=done`、`rebuild=safe`；运行中 Client 的 `conversation.header.leading` 已有 `dsh-unlag:blank-session` 且 `active=true`，原 Session 注册保持 `dsh-unlag` / `order=29`。市场说明 PR：awesome-dsh-plugin/awesome-dsh-plugin#21342。
```

#### 缺口

- 未做同 task 重开与按钮对照
  **影响**：无法评估实际节时及成本收益
  **进一步探讨**：记录两个流程的总操作时间、运行版本及失败恢复

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
