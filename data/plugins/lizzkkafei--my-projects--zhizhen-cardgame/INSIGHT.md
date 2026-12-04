# Jester's Table 小丑之桌

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e03447d](https://github.com/lizzkkafei/my-projects/tree/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lizzkkafei/my-projects) [![npm 30d 473](https://img.shields.io/static/v1?label=npm+30d&message=473&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-cardgame) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-cardgame)
<!-- END META -->

> **功能**：从 DeepSeek Harness 会话打开三维牌桌，按本地扑克牌型、筹码、倍率和关卡规则进行单人游戏。

> **亮点**：提供可朗读的计分步骤与各自独立的覆盖层生命周期，不需要模型服务来判牌 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：关闭覆盖层后重新打开是新牌桌，计分日志、视觉和实时资源未做本轮独立实测 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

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
  - [Q01 · 人在什么时候使用会话牌桌？](#detail-section-11)
  - [Q02 · 选牌后如何计分，关闭时如何清理？](#detail-section-12)
  - [Q03 · 在哪些边界适合试用？](#detail-section-13)
  - [Q04 · 结算回执能否帮助识别动画与分数偏差？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望从 DSH 会话短暂玩一个单人卡牌关卡的人，可以在当前窗口打开牌桌 见 [Q01](#research-q01)。

基线是独立浏览器的同类单人卡牌，边算分边看动画，独立页面可避免宿主快捷键相互影响。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 宿主入口 | 在当前 DSH 会话打开小游戏 | 依赖 Web UI 和真实槽位 |
| 本地游玩 | 打开本地牌桌、选择牌组并播放分步结算 | 关闭后需回读会话和浏览器状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 客户端及槽位 | 是 | 挂载游戏入口 | 使用独立网页 |
| 支持图形和 Web Audio 的浏览器 | 是 | 交互和渲染 | 效果或性能未知 |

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
| 游戏操作 | 打开本地牌桌、选择牌组并播放分步结算 | 真实玩法手感 |
| 会话返回 | 关闭并尝试释放客户端资源 | 无限次重开稳定性 |

> **思考**：关闭覆盖层后重新打开是新牌桌，计分日志、视觉和实时资源未做本轮独立实测 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：提供可朗读的计分步骤与各自独立的覆盖层生命周期，不需要模型服务来判牌 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

浏览器挂载和规则实现分开，关闭时回收客户端资源。关注 [Q02](#research-q02) 的具体释放路径和对应限制。

<a id="detail-section-5"></a>

### 1.4 主要限制

关闭覆盖层后重新打开是新牌桌，计分日志、视觉和实时资源未做本轮独立实测 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

只在隔离 DSH Web 会话试一个短回合；关闭后核对会话恢复、输入及资源释放。不能及时退出或宿主输入被干扰时停用。见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持界面挂载、代表性本地操作和关闭路径；未执行浏览器或真实宿主验收。

- 已检查：作者 README、包清单、源码路径 zhizhen-cardgame/package.json、zhizhen-cardgame/README.md、zhizhen-cardgame/src/entry.js、zhizhen-cardgame/js/rules.js、zhizhen-cardgame/js/main.js 及固定范围 inventory；组件：zhizhen-cardgame。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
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

可用简明计分账和关卡退出状态核对动画与实际分数偏差 见 [Q04](#research-q04)。

在隔离浏览器分别记录进入、一次代表性判分和关闭，再与独立页面对照是否恢复会话输入。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 9 | 85789 | 37235 | 24685 | — |
| .md | source | 1 | 63 | — | — | 809 |
| .mjs | source | 2 | 353 | 249 | 62 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/lizzkkafei/my-projects/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 牌桌怎样完成选牌、计分和返回会话，适合什么范围的短休？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 人在什么时候使用会话牌桌？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

个体想在不另开应用的短休里进行一次限手数的单人卡牌结算，原办法是在独立浏览器页进行。合格操作是选牌、确认获得预计分数，返回 DSH 后输入正常。已有独立版本的情况下主要收益为少一次界面切换，并不证明更有趣或更快完成开发工作。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cardgame/README.md:3-14](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/README.md#L3-L14)

实际牌桌入口、玩法和关卡目标。

<details>
<summary>查看原文（12行）</summary>

```text
一个以 **DSH Web UI 插件** 形式发行的三维扑克 Roguelike：从任意会话输入框左侧点「游戏」进入全屏牌桌；点右上角「返回会话」或按 `⌥G` 回到对话（牌桌上的 `Esc` 用于取消选牌）。

![牌桌（本地 harness 截图）](preview.jpg)

## 玩法

- 每关从 8 张手牌里选 1–5 张打出，按牌型结算 **筹码 × 倍率**
- 12 种牌型：高牌、一对、两对、三条、顺子、同花、葫芦、四条、同花顺、五条、同花葫芦、同花五条
- 每关 4 次出牌、4 次弃牌，目标分数随底注升高（200 → 500 → 1200 → 2800 → 6000 → 12000）
- 小 / 大 / BOSS 三种盲注；BOSS 盲注附带 6 种干扰之一（钩子、高墙、针、死水、头颅、嘴）
- 20 种小丑牌，结算时从左到右逐个生效；商店可买、卖、换一批，关后进入下一层
- 金钱每 $5 生 $1 利息（上限 $5），攒钱也是一种策略
```

</details>

**依据 2 · 源码核查**：[zhizhen-cardgame/src/entry.js:251-278](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/src/entry.js#L251-L278)

会话按钮与覆盖层选择性启动。

<details>
<summary>查看原文（28行）</summary>

```text
function EntryButton() {
  return h(
    'button',
    {
      type: 'button',
      className: 'cg-entry',
      onClick: () => setOpen(true),
      title: translate('entry.title'),
      'aria-label': translate('entry.label'),
    },
    h('span', { className: 'cg-entry-icon' }, h(EntryIcon)),
    h('span', null, translate('entry.label')),
  );
}

function GameOverlay() {
  const isOpen = useOpen();
  const hostRef = React.useRef(null);

  React.useEffect(() => {
    if (!isOpen) return undefined;
    const host = hostRef.current;
    if (!host) return undefined;
    try {
      return mountCardgame(host);
    } catch (error) {
      showGameError(host.shadowRoot ?? host, error);
      return undefined;
```

</details>

#### 缺口

- 缺独立用户观察
  **影响**：不能判断界面内短休是否减低中断
  **进一步探讨**：隔离宿主与独立页各做一次选牌、结算、返回

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 选牌后如何计分，关闭时如何清理？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

评分函数先按牌型基数和逐张计分牌累加，再按当前小丑顺序处理效果，个别效果抛错会跳过并告警。返回步骤数组和最终分数，供界面逐条播放。执行层随后把已打牌放弃、扣出牌次数、累计关卡结果，达到目标获胜，耗尽则失败。挂载时覆盖层把样式放入 Shadow DOM，卸载回收记录的动画、事件和 Web Audio；样式隔离不等同 JS 和内存完全隔离。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cardgame/js/rules.js:88-117](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/js/rules.js#L88-L117)

分数基值、计分牌和单效果错误。

<details>
<summary>查看原文（30行）</summary>

```text
export function scoreSteps({ hand, cards, remaining, jokers, state }) {
  const steps = [];
  let chips = hand.chips;
  let mult = hand.mult;

  steps.push({ kind: 'hand', label: hand.name, chips, mult });

  // 每张计分牌
  for (const c of hand.scored) {
    if (c.debuffed) {
      steps.push({ kind: 'card', card: c, chips: 0, debuffed: true });
      continue;
    }
    steps.push({ kind: 'card', card: c, chips: c.chips });
    chips += c.chips;
  }

  // 小丑
  const scoredSet = hand.scored;
  for (const j of jokers) {
    if (!j.effect) continue;
    let r = null;
    try {
      r = j.effect({
        chips, mult, scored: scoredSet, all: cards, remaining,
        handType: hand.key, state, self: j
      });
    } catch (e) {
      console.warn('joker effect error', j.id, e);
      continue;
```

</details>

**依据 2 · 源码核查**：[zhizhen-cardgame/js/rules.js:119-139](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/js/rules.js#L119-L139)

小丑顺序影响累计值，返回供 UI 读取的步骤与分数。

<details>
<summary>查看原文（21行）</summary>

```text
    if (!r) continue;
    const addChips = r.chips || 0;
    const addMult = r.mult || 0;
    const xm = r.xmult || 1;
    if (!addChips && !addMult && xm === 1) continue;

    chips += addChips;
    mult += addMult;
    mult *= xm;

    steps.push({
      kind: 'joker', joker: j, chips: addChips, mult: addMult, xmult: xm,
      chipsAfter: chips, multAfter: mult
    });
  }

  return {
    steps,
    chips: Math.round(chips * 100) / 100,
    mult: Math.round(mult * 100) / 100,
    total: Math.max(0, Math.floor(chips * mult))
```

</details>

**依据 3 · 源码核查**：[zhizhen-cardgame/js/main.js:465-501](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/js/main.js#L465-L501)

真实出牌消耗和胜负判断。

<details>
<summary>查看原文（37行）</summary>

```text
  for (const c of played) {
    const v = stage.cardView(c);
    stage.hideCard(v);
    v.snapTo(stage.deckPose());
    c.inHand = false;
    G.discardPile.push(c);
  }

  G.handsLeft--;
  G.handsPlayed++;
  G.roundEarn += total;

  // Boss：钩子
  if (G.boss && G.boss.id === 'hook' && G.hand.length > 0) {
    const kill = [];
    const pool = G.hand.slice();
    for (let i = 0; i < 2 && pool.length; i++) {
      const k = Math.floor(Math.random() * pool.length);
      kill.push(pool.splice(k, 1)[0]);
    }
    for (const c of kill) {
      G.hand = G.hand.filter(x => x !== c);
      const v = stage.cardView(c);
      stage.sparkAt(v, { count: 14, color: 0xff7a86, speed: 1.8, life: 0.5, size: 4.5, gravity: -3 });
      v.setTarget(stage.offscreenPose(1));
      setTimeout(() => { stage.hideCard(v); v.snapTo(stage.deckPose()); }, 360);
      G.discardPile.push(c);
    }
    toast('钩子：随机弃掉 2 张');
    await sleep(300);
  }

  updateHUD();
  layout();

  if (G.score >= G.target) { await sleep(200); roundWin(); return; }
  if (G.handsLeft <= 0) { await sleep(200); roundLose(); return; }
```

</details>

**依据 4 · 源码核查**：[zhizhen-cardgame/src/entry.js:109-130](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/src/entry.js#L109-L130)

覆盖层的挂载和宿主 DOM 查询接触。

<details>
<summary>查看原文（22行）</summary>

```text
function mountCardgame(host) {
  // Reuse the shadow root across re-opens; a shadow root cannot be attached twice.
  const shadow = host.shadowRoot || host.attachShadow({ mode: 'open' });

  const style = document.createElement('style');
  style.textContent = GAME_CSS;
  const surface = document.createElement('div');
  surface.className = 'cg-surface';
  surface.innerHTML = GAME_HTML;
  shadow.replaceChildren(style, surface);

  const restores = [];
  const frames = new Set();
  const audioContexts = [];
  const bootListeners = [];
  let alive = true;

  // The game looks up its HUD by document.getElementById; resolve inside the
  // shadow root first, then fall back to the host document.
  const nativeGetElementById = document.getElementById;
  document.getElementById = function (id) {
    return (shadow.getElementById ? shadow.getElementById(id) : null) || nativeGetElementById.call(document, id);
```

</details>

**依据 5 · 源码核查**：[zhizhen-cardgame/src/entry.js:192-212](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/src/entry.js#L192-L212)

关闭回收启用的回调和音频。

<details>
<summary>查看原文（21行）</summary>

```text
  return function dispose() {
    alive = false;
    for (const handle of frames) {
      try {
        nativeCAF(handle);
      } catch {
        /* frame already gone */
      }
    }
    frames.clear();
    for (const [type, listener, options] of bootListeners) {
      try {
        nativeRemoveEventListener(type, listener, options);
      } catch {
        /* listener already gone */
      }
    }
    bootListeners.length = 0;
    for (const context of audioContexts) {
      try {
        context.close();
```

</details>

#### 缺口

- 没有运行重复挂载与错误处理
  **影响**：不能确认记分的 UI 或游戏状态在所有异常下保持一致
  **进一步探讨**：用固定牌组比较一次手算、界面计分和关闭重开

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 在哪些边界适合试用？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

DSH Web 槽位、浏览器图形和声音能力必须满足。首次观察一手牌开始与退出即可，暂不把一局进度视为可恢复数据，作者明确重新打开新开局。其日常负担是 GPU、RAM、音频以及打断会话的注意力。若 ESC 的选牌语义与退出键冲突或输入恢复失效，选择原生返回入口和停用，在独立页面另试。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cardgame/README.md:16-26](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/README.md#L16-L26)

宿主返回按钮与牌桌 ESC 行为区别。

<details>
<summary>查看原文（11行）</summary>

```text
## 操作

| 操作 | 说明 |
| --- | --- |
| 点击牌面 | 选牌 / 取消选牌（1–5 张） |
| `Space` / 出牌 | 打出已选牌 |
| `D` / 弃牌 | 弃掉已选牌 |
| `Esc` | 取消当前选择 / 关闭弹窗 |
| `M` | 静音 |
| `⌥G` | 在会话里随时打开 / 收起牌桌 |
| 右上角「返回会话」 | 退出牌桌 |
```

</details>

**依据 2 · 源码核查**：[zhizhen-cardgame/README.md:38-53](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/README.md#L38-L53)

作者说明资源释放、新牌桌及独立版本。

<details>
<summary>查看原文（16行）</summary>

````text
## 实现

- 单文件 Client bundle（`client.js`，由 `scripts/build.mjs` 生成），通过 `conversation.input.left` 注册入口、`shell.overlay` 注册全屏牌桌。
- 牌桌挂载在 **Shadow DOM** 里：游戏自带的样式、字体与 `#stage` 等元素 id 都被隔离，不会污染 DSH 界面；关闭时把窗口事件、`requestAnimationFrame` 渲染循环和 `AudioContext` 一并清理，重新打开是干净的新牌桌。
- 构建脚本把游戏源码（`js/*.js`）、Three.js 与 6 个 addon 重写成小型 CommonJS 式模块表，字体以 `data:` URL 内联；运行期不联网、不读外部文件。
- 牌型判定与计分是纯逻辑（`js/rules.js`），与 Three.js 渲染分离；20 种小丑牌定义在 `js/jokers.js`。

## 开发

```sh
node scripts/build.mjs     # 从 js/、css/、index.html 生成 client.js
```

> 直接双击本目录的 `index.html` 不能运行（用了 ES module + importmap）；想脱离 DSH 单独玩，双击 `启动游戏.command`，它会起本地静态服务并打开浏览器。

本目录同时保留可直接在浏览器里跑的独立版本（`index.html` + `css/` + `js/` + `vendor/`），插件构建只是把它们打包进 `client.js`。
````

</details>

**依据 3 · 源码核查**：[zhizhen-cardgame/src/entry.js:266-280](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/src/entry.js#L266-L280)

仅打开覆盖层时执行挂载。

<details>
<summary>查看原文（15行）</summary>

```text
function GameOverlay() {
  const isOpen = useOpen();
  const hostRef = React.useRef(null);

  React.useEffect(() => {
    if (!isOpen) return undefined;
    const host = hostRef.current;
    if (!host) return undefined;
    try {
      return mountCardgame(host);
    } catch (error) {
      showGameError(host.shadowRoot ?? host, error);
      return undefined;
    }
  }, [isOpen]);
```

</details>

#### 缺口

- 未实测掉帧、声音和按键冲突
  **影响**：无法承诺日常使用体验
  **进一步探讨**：记录测试宿主的帧率和关闭后输入焦点

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 结算回执能否帮助识别动画与分数偏差？

**研究主题**：新假设与验证

#### 完整回答

现有算法已经提供有序得分步骤，可比较保留一手简明账与仅播放动画两种界面；控制选择相同手牌和小丑顺序，判断能否更快发现界面动画或阶段分数的差异。若不能减少误判或新增的持久状态反而造成误以为可恢复，不保留。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cardgame/js/rules.js:125-139](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cardgame/js/rules.js#L125-L139)

有序事件和最终值可作为待验证比对输入。

<details>
<summary>查看原文（15行）</summary>

```text
    chips += addChips;
    mult += addMult;
    mult *= xm;

    steps.push({
      kind: 'joker', joker: j, chips: addChips, mult: addMult, xmult: xm,
      chipsAfter: chips, multAfter: mult
    });
  }

  return {
    steps,
    chips: Math.round(chips * 100) / 100,
    mult: Math.round(mult * 100) / 100,
    total: Math.max(0, Math.floor(chips * mult))
```

</details>

#### 缺口

- 回执展示未实现或核验
  **影响**：不能算作现有功能
  **进一步探讨**：对照固定样例的人为核算与任务耗时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
