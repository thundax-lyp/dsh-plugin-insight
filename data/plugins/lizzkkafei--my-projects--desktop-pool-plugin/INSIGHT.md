# zhizhen-pool

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e03447d](https://github.com/lizzkkafei/my-projects/tree/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lizzkkafei/my-projects) [![npm 30d 448](https://img.shields.io/static/v1?label=npm+30d&message=448&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-pool) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-pool)
<!-- END META -->

> **功能**：从 DeepSeek Harness 会话内打开三维八球台球桌，可瞄准、击球并与本地程序对手对局。

> **亮点**：将会话内入口、局部物理模拟与台球规则交给客户端，无需为对手配置模型 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：碰撞与合法获胜的源码机制可检查，完整 WPA 规则和宿主内实际帧率仍无实测 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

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
  - [Q01 · 何时值得用会话里的台球？](#detail-section-11)
  - [Q02 · 一杆后状态如何改变，关闭怎样释放资源？](#detail-section-12)
  - [Q03 · 首次使用和退出有哪些实质负担？](#detail-section-13)
  - [Q04 · 能否用资源回执改善开关桌后的诊断？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在当前 DSH 会话短休的个人可以打开八球桌，完成一次可判定回合 见 [Q01](#research-q01)。

基线是另开普通网页或桌面台球游戏。对于游戏时间更长的用户，独立应用更方便隔离资源和快捷键。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 宿主入口 | 在当前 DSH 会话打开小游戏 | 依赖 Web UI 和真实槽位 |
| 本地游玩 | 打开三维八球覆盖层、按本地规则判分并返回会话 | 关闭后需回读会话和浏览器状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 客户端及槽位 | 是 | 挂载游戏入口 | 使用独立网页 |
| 支持图形与声音的浏览器 | 是 | 交互和渲染 | 效果或性能未知 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离 | 使用测试会话 | 生产会话保持原入口 |
| 短休 | 只做一次代表性操作 | 检查结果和返回会话 |
| 退出 | 关界面后核对原会话 | 卡顿或拦键时停止使用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 现有浏览器与 Web 宿主 | 核对实际入口 | 用时未知 |
| 持续使用 | 图形和声音资源 | 小游戏时间与注意力 | 开销需实测 |
| 失败恢复 | 可丢弃的临时游戏状态 | 关闭或停用 | 真实恢复用时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主内启动 | 通过真实 DSH UI 槽位挂载 | 实际机器表现 |
| 游戏操作 | 打开三维八球覆盖层、按本地规则判分并返回会话 | 真实玩法手感 |
| 会话返回 | 关闭并尝试释放客户端资源 | 无限次重开稳定性 |

> **思考**：碰撞与合法获胜的源码机制可检查，完整 WPA 规则和宿主内实际帧率仍无实测 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将会话内入口、局部物理模拟与台球规则交给客户端，无需为对手配置模型 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

浏览器挂载和规则实现分开，关闭时回收客户端资源。关注 [Q02](#research-q02) 的具体释放路径和对应限制。

<a id="detail-section-5"></a>

### 1.4 主要限制

碰撞与合法获胜的源码机制可检查，完整 WPA 规则和宿主内实际帧率仍无实测 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

只在隔离 DSH Web 会话试一个短回合；关闭后核对会话恢复、输入及资源释放。不能及时退出或宿主输入被干扰时停用。见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持界面挂载、代表性本地操作和关闭路径；未执行浏览器或真实宿主验收。

- 已检查：作者 README、包清单、源码路径 desktop-pool-plugin/package.json、desktop-pool-plugin/README.md、desktop-pool-plugin/client.js、desktop-pool-plugin/src/entry.js、desktop-pool-plugin/game/src/rules.js、desktop-pool-plugin/game/src/ai.js 及固定范围 inventory；组件：desktop-pool-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究此实际子包的浏览器游戏入口与源码。未核实市场部署、真实性能及整组规则。
- 下一步：在隔离浏览器分别记录进入、一次代表性判分和关闭，再与独立页面对照是否恢复会话输入。

**分析版本**

- **仓库**：[lizzkkafei/my-projects](https://github.com/lizzkkafei/my-projects)
- **版本号**：1.0.0（[固定提交 e03447d](https://github.com/lizzkkafei/my-projects/tree/e03447dd93892aefdf31b60f4025525ebeac129c)）
- **版本日期**：2026-11-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可以比较退出时展示释放状态能否降低反复开桌后的宿主干扰 见 [Q04](#research-q04)。

在隔离浏览器分别记录进入、一次代表性判分和关闭，再与独立页面对照是否恢复会话输入。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 14 | 12733 | 11229 | 950 | — |
| .md | source | 3 | 249 | — | — | 2671 |
| .mjs | source | 7 | 988 | 754 | 146 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lizzkkafei/my-projects/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 会话打开八球桌、完成一次判分并返回时，游戏与宿主资源如何交接？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 何时值得用会话里的台球？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合本来会在 DSH 间歇玩一杆并立即返回的使用者。原办法要另打开一个台球页再切回；本组件只给宿主添加入口，不能由娱乐功能推出开发效率。合格样例是可从输入附近进桌、完成至少一杆、返回原会话继续正常输入。

#### 证据与依据

**依据 1 · 源码核查**：[desktop-pool-plugin/README.md:3-14](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/README.md#L3-L14)

作者交代全屏、返回、打法与局面。

<details>
<summary>查看原文（12行）</summary>

```text
一个以 **DSH Web UI 插件** 形式发行的三维美式 8 球台球桌：从任意会话的输入框左侧点「台球」进入全屏球台；点右上角「返回会话」或按 `⌥P` 回到对话。

![球台（本地 harness 截图）](preview.jpg)

## 玩法

- **9ft 比赛台**：2.54 × 1.27 m 标准台面、Ø57.15 mm 用球、六袋口按真实尺寸建模
- **真实杆法**：低杆回拉、高杆跟进、左右塞吃库变线——都是三段式摩擦模型算出来的，不是预先写死的动画
- **WPA 规则**：开球、分组（全色 1-7 / 花色 9-15）、犯规判定、手中球、8 号球胜负
- **AI 对手**：枚举「目标球 × 袋口」的可行击球并评分，带难度误差，会做走位
- **全程序化音效**：撞球、吃库、落袋、皮头、犯规、胜负全部用 Web Audio 实时合成，没有任何音频文件
- **胜利礼花**：打进 8 号时满屏礼花与奖杯
```

</details>

**依据 2 · 源码核查**：[desktop-pool-plugin/client.js:4078-4102](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/client.js#L4078-L4102)

固定构建产物向宿主注册入口。

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.effect(() => ctx.locale.register(LOCALE_NS, { zh, en }), 'pool: dictionaries');
  translate = ctx.locale.bind(LOCALE_NS);
  ctx.effect(installStyles, 'pool: chrome styles');

  ctx.slots.inject('conversation.input.left', () =>
    ctx.slots.register(
      { name: 'conversation.input.left', id: PACKAGE_ID, order: 22, locale: LOCALE_NS },
      EntryButton,
    ),
  );

  ctx.effect(() => {
    const onKeyDown = (event) => {
      if (!event.altKey || event.metaKey || event.ctrlKey) return;
      if (String(event.key).toLowerCase() !== SHORTCUT_KEY && event.code !== 'KeyP') return;
      const target = event.target;
      const tag = target && target.tagName;
      if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT' || (target && target.isContentEditable)) {
        return;
      }
      event.preventDefault();
      event.stopPropagation();
      if (overlay) closeTable(); else openTable();
    };
    window.addEventListener('keydown', onKeyDown, true);
```

</details>

#### 缺口

- 真实会话的交互用时未知
  **影响**：只能说明少跨应用入口
  **进一步探讨**：对比独立网页的进出操作和输入恢复

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 一杆后状态如何改变，关闭怎样释放资源？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

覆盖层把球台挂在 Shadow DOM，开桌只允许一个覆盖层，按退出键拆除元素。游戏一杆结束后基于物理事件算犯规和轮换，非法先打进黑八时对手获胜，正常犯规则把手中球交给对手。程序对手按当前目标球、位置和遮挡选候选；这是本地规则规划，并非在线模型。关闭会尝试清理观察器、帧回调、监听和音频。代码可以确认释放路径，但初始化实际失败后的图形和媒体清单仍需运行核对。

#### 证据与依据

**依据 1 · 源码核查**：[desktop-pool-plugin/src/entry.js:95-114](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/src/entry.js#L95-L114)

Shadow DOM 与需管理的页面资源。

<details>
<summary>查看原文（20行）</summary>

```text
/**
 * Mount the bundled game into `host`'s shadow root.
 * Returns a dispose function that removes the DOM, every window listener the
 * boot added, every scheduled animation frame, and every audio context.
 */
function mountPool(host) {
  // A shadow root can only be attached once, so reuse it across re-opens.
  const shadow = host.shadowRoot || host.attachShadow({ mode: 'open' });

  const style = document.createElement('style');
  style.textContent = GAME_CSS;
  const surface = document.createElement('div');
  surface.className = 'zp-surface';
  surface.innerHTML = GAME_HTML;
  shadow.replaceChildren(style, surface);

  const restores = [];
  const frames = new Set();
  const audioContexts = [];
  const bootListeners = [];
```

</details>

**依据 2 · 源码核查**：[desktop-pool-plugin/game/src/rules.js:187-220](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/game/src/rules.js#L187-L220)

黑八胜负和手中球来自规则状态。

<details>
<summary>查看原文（34行）</summary>

```text
    // ---------------------------------------------------------- 8 号球
    if (eightPotted) {
      const own = this.current.group;
      // 本组是否已全部清空（8 号球不在本组内）
      const ownCleared = own !== GROUP.NONE && this.ballsOf(own).length === 0;
      // 合法获胜：没有犯规 + 已分花色 + 本组清空
      const legalWin = !result.foul && ownCleared;
      if (legalWin) {
        this.winner = this.turn;
        result.gameOver = true;
        result.message = '打进 8 号球，胜利！';
        this.phase = PHASE.GAME_OVER;
        this.applyScore(result);
        result.winner = this.winner;
      return result;
      }
      // 非法打进 8 号 → 输
      this.winner = 1 - this.turn;
      result.gameOver = true;
      result.foul = true;
      result.reason = result.foul ? `${reason} 且打进 8 号球` : '提前打进 8 号球';
      result.message = `8 号球非法入袋，${this.opponent.name}获胜`;
      this.phase = PHASE.GAME_OVER;
      result.winner = this.winner;
      return result;
    }

    // ---------------------------------------------------------- 犯规
    if (result.foul) {
      result.ballInHand = true;
      result.turnChanged = true;
      result.message = `犯规：${reason} · 对手手中球`;
      this.passTurn(result);
      result.winner = this.winner;
```

</details>

**依据 3 · 源码核查**：[desktop-pool-plugin/game/src/ai.js:37-75](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/game/src/ai.js#L37-L75)

路径遮挡及目标球候选。

<details>
<summary>查看原文（39行）</summary>

```text
  /** 线段是否被其他球挡住 */
  _clearPath(x1, y1, x2, y2, ignore) {
    const dx = x2 - x1, dy = y2 - y1;
    const len = Math.hypot(dx, dy);
    if (len < 1e-6) return true;
    const ux = dx / len, uy = dy / len;
    for (const b of this.world.balls) {
      if (b.potted || b === ignore || b.num === 0) continue;
      const px = b.x - x1, py = b.y - y1;
      const proj = px * ux + py * uy;
      // 只在"线段中段"做遮挡判断；两端附近的球（就是起点球和终点球）跳过
      if (proj < R * 2.2 || proj > len - R * 2.2) continue;
      const perp = Math.abs(px * uy - py * ux);
      if (perp < R * 1.90) return false;
    }
    return true;
  }

  /** 找所有可行击球 */
  candidates() {
    const cue = this.world.cue;
    const g = this.rules.current.group;
    const target = this.rules.targetGroup();
    const T = this.world.table;
    const out = [];

    let pool;
    if (target === 8) {
      pool = [this.world.balls[8]];
    } else if (g === GROUP.NONE) {
      pool = this.world.balls.filter(b => b.num !== 0 && b.num !== 8 && !b.potted);
    } else {
      pool = this.rules.ballsOf(g);
    }
    if (pool.length === 0) pool = [this.world.balls[8]];

    for (const ball of pool) {
      if (!ball || ball.potted) continue;
      for (const p of T.pockets) {
```

</details>

**依据 4 · 源码核查**：[desktop-pool-plugin/src/entry.js:237-251](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/src/entry.js#L237-L251)

尝试停止帧、监听与声音。

<details>
<summary>查看原文（15行）</summary>

```text
  return function dispose() {
    alive = false;
    if (resizeObserver) resizeObserver.disconnect();
    for (const handle of frames) {
      try { nativeCAF(handle); } catch { /* already gone */ }
    }
    frames.clear();
    for (const [type, listener, options] of bootListeners) {
      try { nativeRemove(type, listener, options); } catch { /* already gone */ }
    }
    bootListeners.length = 0;
    for (const context of audioContexts) {
      try { context.close(); } catch { /* already closed */ }
    }
    audioContexts.length = 0;
```

</details>

**依据 5 · 源码核查**：[desktop-pool-plugin/src/entry.js:304-318](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/src/entry.js#L304-L318)

关闭并去除当前覆盖层。

<details>
<summary>查看原文（15行）</summary>

```text
function closeTable() {
  if (!overlay) return;
  const current = overlay;
  overlay = null;
  try { current.dispose(); } catch { /* already disposed */ }
  current.root.remove();
  document.removeEventListener('keydown', onEscape, true);
  setOpen(false);
}

function onEscape(event) {
  if (event.key !== 'Escape') return;
  event.preventDefault();
  event.stopPropagation();
  closeTable();
```

</details>

#### 缺口

- 未验证渲染资源是否在所有异常退出释放
  **影响**：无法证明多次重开都稳定
  **进一步探讨**：受控记录反复开关的事件、帧率和声音状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 首次使用和退出有哪些实质负担？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

需要相应 DSH Web 槽位及浏览器图形、输入和声音环境。安装后先用隔离会话试一杆和关闭，持续成本主要是页面计算、快捷键干扰和注意力。若覆盖层留在会话上、声音未关、键盘被拦，停用插件并返回原 DSH；不继续生产会话。在未运行前，无法给出 CPU、帧率和用时数据。

#### 证据与依据

**依据 1 · 源码核查**：[desktop-pool-plugin/README.md:35-50](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/README.md#L35-L50)

作者提供插件安装、操作路径及释放目标。

<details>
<summary>查看原文（16行）</summary>

````text
## 安装

市场收录后可在 **设置 → 插件 → 插件市场** 搜索 `zhizhen-pool` 一键安装；也可以从源码装：

```sh
dsh plugin --profile <profile> add github:lizzkkafei/my-projects#path:/desktop-pool-plugin
```

装完刷新 DSH 页面（⌘R）即可在会话输入框左侧看到「台球」按钮。

## 实现

- 单文件 Client bundle（`client.js`，由 `scripts/build.mjs` 生成），通过
  `conversation.input.left` 注册入口、`shell.overlay` 注册全屏球台
- 游戏本体跑在 **shadow root** 里：样式和元素 id 不会污染 DSH 界面
- 关闭覆盖层时会回收：所有 `requestAnimationFrame`、窗口监听器、`AudioContext`
````

</details>

**依据 2 · 源码核查**：[desktop-pool-plugin/src/entry.js:304-318](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/src/entry.js#L304-L318)

正常退出关闭并恢复自身状态。

<details>
<summary>查看原文（15行）</summary>

```text
function closeTable() {
  if (!overlay) return;
  const current = overlay;
  overlay = null;
  try { current.dispose(); } catch { /* already disposed */ }
  current.root.remove();
  document.removeEventListener('keydown', onEscape, true);
  setOpen(false);
}

function onEscape(event) {
  if (event.key !== 'Escape') return;
  event.preventDefault();
  event.stopPropagation();
  closeTable();
```

</details>

#### 缺口

- 未实测低性能设备与快捷键冲突
  **影响**：采用只能限定短样例
  **进一步探讨**：用普通会话和低性能设备分别核对 ESC 后输入与音效

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 能否用资源回执改善开关桌后的诊断？

**研究主题**：新假设与验证

#### 完整回答

可把帧、声音和快捷键释放结果压缩成只在关闭异常时出现的提示，以帮助判断原会话卡顿是否与游戏有关。基线是现有关闭和日志。受控对照重复进出、制造一次帧或音频清理异常，比较误判和定位时间；若提示无法可靠识别异常，或每次退出都打扰用户，不采用。

#### 证据与依据

**依据 1 · 源码核查**：[desktop-pool-plugin/src/entry.js:237-253](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/desktop-pool-plugin/src/entry.js#L237-L253)

释放操作独立执行，可作为待验证回执输入。

<details>
<summary>查看原文（17行）</summary>

```text
  return function dispose() {
    alive = false;
    if (resizeObserver) resizeObserver.disconnect();
    for (const handle of frames) {
      try { nativeCAF(handle); } catch { /* already gone */ }
    }
    frames.clear();
    for (const [type, listener, options] of bootListeners) {
      try { nativeRemove(type, listener, options); } catch { /* already gone */ }
    }
    bootListeners.length = 0;
    for (const context of audioContexts) {
      try { context.close(); } catch { /* already closed */ }
    }
    audioContexts.length = 0;
    for (const restore of restores) {
      try { restore(); } catch { /* already restored */ }
```

</details>

#### 缺口

- 异常回执未实现
  **影响**：不计入插件现有贡献
  **进一步探讨**：对比真实浏览器的资源观察与提示一致性

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
