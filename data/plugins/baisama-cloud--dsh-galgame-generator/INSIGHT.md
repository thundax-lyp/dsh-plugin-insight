# DSH Galgame 生成器

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[276974e](https://github.com/baisama-cloud/dsh-galgame-generator/tree/276974e36a89dbaf07d9a7d4208d980088741160)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/baisama-cloud/dsh-galgame-generator)
<!-- END META -->

> **功能**：从工作区剧本和立绘、背景、音乐等素材生成可预览和导出的分支视觉小说。

> **亮点**：由同一剧本和素材生成主机预览与独立 HTML，把多个条件线和主要视觉状态折进可试玩原型。[Q01](#research-q01)

> **主要限制**：宿主构建成功时独立文件仍可能写入失败；作品预览、素材与存档要在目标环境单独核对。[Q02](#research-q02)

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
  - [Q01 · Markdown 剧本如何变成带剧情与存档的两种播放器？](#detail-section-11)
  - [Q02 · 生成成功如何区分宿主预览与真实可移交的文件？](#detail-section-12)
  - [Q03 · 怎样核对试玩合格，哪种预检可能减少打包返工？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合已有原创短剧本、素材和分支意见，需要交付可打开的低保真试玩的 DSH 用户。

手工制作 HTML 页面与状态，或在视觉小说编辑器重录剧本和素材。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 扫描和构建 | 生成分支试玩文件 | 本地脚本与素材，检查实际保存回执 |
| 宿主预览 | 在侧栏游玩 | 依赖工作域和宿主状态 |
| 浏览器存档 | 恢复进度与变量 | 受本地浏览器设置及作品 ID 约束 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH tools、fs 与 webServer | 必需 | 注册工具和预览 | 插件不激活或无预览 |
| 已准备的本地素材和目标浏览器 | 依任务 | 离线产物和存档 | 逐项读回缺失和存档限制 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 作者整理原创稿和素材 | 明确两条路径 |
| 2 | 生成并读返回 | 核独立文件与警告 |
| 3 | 在目标工具试玩 | 分支与存档均按预期 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地资源与浏览器 | 整理角色与剧本 | 投入未测 |
| 持续 | 内联大资产和文件 | 回归试玩多支线 | 大小与性能待测 |
| 恢复 | 原件与重生成 | 检查缺素材与存档 | 跨客户端未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分支试玩 | 条件节点进最终运行 | 真实可玩性和兼容 |
| 可分享成品 | 单独尝试保存 HTML | 多端离线和素材完整性 |

> **思考**：宿主构建成功时独立文件仍可能写入失败；作品预览、素材与存档要在目标环境单独核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：由同一剧本和素材生成主机预览与独立 HTML，把多个条件线和主要视觉状态折进可试玩原型。[Q01](#research-q01)

在相同解析与资产链上分别返回内存预览和可移交文件，前端放在宿主侧栏独立挂载。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主构建成功时独立文件仍可能写入失败；作品预览、素材与存档要在目标环境单独核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

确认独立文件真实可打开，再按原创短稿回放每个结局、读档与素材。仅有预览时保留原稿继续修整。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核对了固定源码的导出、宿主入口、分支和浏览器存档。未执行生成与试玩。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/client.js、lib/galgame-preset.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只静态检查剧本、宿主预览与离线导出路径，没有运行游戏或目标插件。
- 下一步：用含独立结局与缺媒体的原创样例对照文件和回执，并在目标浏览器读档。[Q03](#research-q03)

**分析版本**

- **仓库**：[baisama-cloud/dsh-galgame-generator](https://github.com/baisama-cloud/dsh-galgame-generator)
- **版本号**：0.4.1（[固定提交 276974e](https://github.com/baisama-cloud/dsh-galgame-generator/tree/276974e36a89dbaf07d9a7d4208d980088741160)）
- **版本日期**：2026-09-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在结果中分别核对分支、资源和独立文件，可能减少下载后才发现分支或图像不全。[Q03](#research-q03)

用含独立结局与缺媒体的原创样例对照文件和回执，并在目标浏览器读档。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 453 | — | — | 5014 |
| .md | example | 1 | 64 | — | — | 472 |
| .js | source | 3 | 1947 | 1760 | 104 | — |
| .mjs | source | 1 | 65 | 50 | 8 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/baisama-cloud/dsh-galgame-generator/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：有原创 Markdown 剧本与本地素材时，如何确认 DSH 产出可独立分享的分支试玩，而非只有宿主内存预览？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Markdown 剧本如何变成带剧情与存档的两种播放器？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

有原创文本和配套素材的作者可按文档编写剧本节点，交给宿主的专用创建工具，生成可预览的支线试玩。编译器按指令记录变量、if/else 和选项，运行时沿节点推进并按变量选择跳转；跳转失去有效目标会显示剧情中断。背景、立绘、位置、BGM 与 CG 在同一运行路径进状态。玩家存档写浏览器 localStorage 的作品 ID 命名空间，恢复进度索引、变量与资源状态；是同个环境内的持久字段，不能得到跨浏览器分享存档的保证。相对人工搭建 HTML 状态机，它把固定格式的脚本、资源、条件和存档串为一种交付方法，而非支持任意剧本语言。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:196-218](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L196-L218)

变量和条件实际解析。

<details>
<summary>查看原文（23行）</summary>

```text
        if (v) push({ type: 'var', name: v.name, op: v.op, val: v.val, line: lineNo })
        else result.warnings.push('第' + lineNo + '行：变量指令格式应为「[变量 名字 = 值] / [变量 名字 + 1]」，已忽略')
        continue
      }
      if (verb === 'if' || verb === '如果' || verb === '条件') {
        const c = parseCond(arg)
        if (!c) { result.warnings.push('第' + lineNo + '行：if 条件格式应为「[if 变量 >= 2]」，已忽略'); continue }
        const ci = push({ type: 'jumpIf', var: c.var, op: c.op, val: c.val, target: null, line: lineNo })
        ifStack.push({ condIdx: ci, elseJumpIdx: null, line: lineNo })
        continue
      }
      if (verb === 'else' || verb === '否则') {
        if (!ifStack.length) { result.warnings.push('第' + lineNo + '行：[else] 没有对应的 [if]，已忽略'); continue }
        const top = ifStack[ifStack.length - 1]
        if (top.elseJumpIdx !== null) { result.warnings.push('第' + lineNo + '行：重复的 [else]，已忽略'); continue }
        const jIdx = push({ type: 'jump', target: null, line: lineNo })
        result.nodes[top.condIdx].target = jIdx + 1
        top.elseJumpIdx = jIdx
        continue
      }
      if (verb === 'endif' || verb === '结束if' || verb === 'fi') {
        if (!ifStack.length) { result.warnings.push('第' + lineNo + '行：[endif] 没有对应的 [if]，已忽略'); continue }
        const top = ifStack.pop()
```

</details>

**依据 2 · 源码核查**：[lib/index.js:642-675](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L642-L675)

媒体状态、跳转与条件在运行循环发挥作用。

<details>
<summary>查看原文（34行）</summary>

```text
      if (n.type === 'bg') { var b = GAME.backgrounds[n.bg]; S.bg = (b && b.url) || (GAME.assetUrls[n.bg] || null); i++; continue; }
      if (n.type === 'sprite') {
        if (n.action === 'hide') { delete S.locked[n.char]; if (S.sprites[n.char]) S.sprites[n.char].visible = false; }
        else if (n.action === 'leave') { delete S.locked[n.char]; S.hidden[n.char] = true; if (S.sprites[n.char]) S.sprites[n.char].visible = false; }
        else { S.locked[n.char] = true; S.hidden[n.char] = false; var c2 = variantOf(n.char); S.sprites[n.char] = { url: (c2 && c2.url) || null, pos: n.pos || S.positions[n.char] || (c2 && c2.pos) || 'center', visible: true, name: n.char }; }
        i++; continue;
      }
      if (n.type === 'pos') {
        S.positions[n.char] = n.pos;
        var curp = S.sprites[n.char];
        if (curp) curp.pos = n.pos;
        i++; continue;
      }
      if (n.type === 'face') {
        S.faces[n.char] = n.variant || '';
        var cur = S.sprites[n.char];
        if (cur) { var c3 = variantOf(n.char); cur.url = (c3 && c3.url) || null; }
        i++; continue;
      }
      if (n.type === 'bgm') { S.bgm = n.file ? (GAME.assetUrls[n.file] || null) : null; if (n.vol != null) S.bgmVol = n.vol; i++; continue; }
      if (n.type === 'op' || n.type === 'cg' || n.type === 'ed') {
        S.idx = i;
        S.cgState = { type: n.type, url: n.file ? (GAME.assetUrls[n.file] || null) : null };
        render(); return;
      }
      if (n.type === 'jump') {
        if (n.target === null || n.target === undefined) { S.bgm = null; S.ending = '（剧情中断）'; S.phase = 'end'; render(); return; }
        i = n.target; continue;
      }
      if (n.type === 'jumpIf') {
        var v = S.vars[n.var], pass = false;
        if (n.op === 'truthy') pass = !!v;
        else if (n.op === '=') pass = v == n.val;
        else if (n.op === '!=') pass = v != n.val;
```

</details>

**依据 3 · 源码核查**：[lib/index.js:570-594](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L570-L594)

作品存档及回放状态从本地恢复。

<details>
<summary>查看原文（25行）</summary>

```text
(function () {
  'use strict';
  var app = document.getElementById('gg');
  var S = { phase: 'title', idx: 0, vars: {}, bg: null, sprites: {}, locked: {}, hidden: {}, faces: {}, positions: {}, bgm: null, bgmVol: 1, backlog: [], line: null, typed: '', done: true, choices: null, ending: '', cgState: null, auto: false, fast: false, muted: false };
  var audioEl = null, typeTimer = null, autoTimer = null, flashTimer = null, flashMsg = '', showLog = false, slotMode = null, saves = {};
  var SAVE_KEY = 'galgame.saves.' + (GAME.id || 'game');
  function esc(s) { return String(s == null ? '' : s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;'); }
  function num(v) { return typeof v === 'number' ? v : 0; }
  function flash(m) { flashMsg = m; render(); clearTimeout(flashTimer); flashTimer = setTimeout(function () { flashMsg = ''; render(); }, 1300); }
  function readSaves() { try { var r = localStorage.getItem(SAVE_KEY); return r ? JSON.parse(r) : {}; } catch (e) { return {}; } }
  function saveToSlot(n) {
    try {
      var sv = readSaves();
      sv[String(n)] = { idx: S.idx, bg: S.bg, sprites: S.sprites, locked: S.locked, hidden: S.hidden, faces: S.faces, positions: S.positions, bgm: S.bgm, bgmVol: S.bgmVol, backlog: S.backlog, vars: S.vars, time: Date.now(), label: (S.line && S.line.text ? S.line.text.slice(0, 12) : '') };
      localStorage.setItem(SAVE_KEY, JSON.stringify(sv));
      saves = sv; slotMode = null; flash('已存入槽位 ' + n);
    } catch (e) { flash('存档失败（浏览器限制）'); }
  }
  function loadFromSlot(n) {
    var sv = readSaves();
    var save = sv[String(n)];
    if (!save) return;
    S.bg = save.bg || null; S.sprites = save.sprites || {}; S.locked = save.locked || {}; S.hidden = save.hidden || {}; S.faces = save.faces || {}; S.positions = save.positions || {}; S.bgm = save.bgm || null; S.bgmVol = save.bgmVol || 1;
    S.backlog = Array.isArray(save.backlog) ? save.backlog : []; S.vars = save.vars || {};
    slotMode = null; S.phase = 'play'; S.auto = false; runFrom(save.idx);
```

</details>

**依据 4 · 源码核查**：[lib/client.js:642-659](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/client.js#L642-L659)

宿主内预览的侧栏和 overlay 实际接线。

<details>
<summary>查看原文（18行）</summary>

```text
      function register(name, id, order, component, extra) {
        ctx.slots.inject(name, function () {
          var opts = { name: name, id: id, order: order };
          if (extra) for (var k in extra) opts[k] = extra[k];
          return ctx.slots.register(opts, component);
        });
      }

      register('sidebar.footer.action', 'galgame-open', 5, function (props) {
        return React.createElement(SidebarAction, { wide: Boolean(props && props.wide) });
      }, { label: function () { return 'Galgame'; } });

      register('shell.overlay', 'galgame-player', 20, function () {
        return React.createElement(PlayerOverlay);
      });
    }

    exports.apply = apply;
```

</details>

#### 缺口

- 没有实际运行包含互斥分支和存档的成品
  **影响**：无法判断回读点和多浏览器兼容
  **进一步探讨**：用原创合成短剧本逐个进入两个结局并在对话和选择界面试改存档

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 生成成功如何区分宿主预览与真实可移交的文件？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

宿主需要 fs 和 Web server 才激活。构建获得脚本和素材后，把程序集数据提供给宿主播放器并分别尝试写 JSON 和独立 HTML，保存失败返回相应空路径，仍可能返回 ok:true。所以要读 htmlSaved、standalone、warnings 和 errors，不应把内存预览报成离线作品。媒体按本地读取上限处理并转换到独立 HTML；文件读取失败影响实际离线可用性，浏览版本的预览有自己的路由和最新项目选择。请求 EXE 的源码仅发提示并仍保存 HTML。宿主播放器读取进程范围最新游戏，未见该入口在本地实现按登录会话绑定，宿主实际权限策略也未验。资源越多，内存与导出体积可能增长，本轮没有基准。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1094-1110](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L1094-L1110)

必要宿主服务及预设装入失败范围。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx) {
  const fs = ctx.get('fs')
  const webServer = ctx.get('webServer')
  if (!fs || !webServer) {
    // Should not happen: both services are declared in `inject`, so cordis only
    // calls apply() once they are available. Surface it loudly rather than
    // silently registering nothing (which looks exactly like "not installed").
    const missing = [!fs && 'fs', !webServer && 'webServer'].filter(Boolean).join(', ')
    ctx.logger?.warn?.('galgame: required service(s) unavailable (%s); plugin did not activate', missing)
    return
  }

  // Make the "Galgame 生成模式" agent preset available (best-effort; never fails load).
  installPreset().then((res) => {
    if (res && res.error) ctx.logger?.warn?.('galgame preset install failed: %s', res.error)
    else if (res && res.installed) ctx.logger?.info?.('galgame 生成模式 installed at %s', res.dir)
  }).catch(() => {})
```

</details>

**依据 2 · 源码核查**：[lib/index.js:903-921](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L903-L921)

读资源字节并生成内联地址。

<details>
<summary>查看原文（19行）</summary>

```text
async function buildStandaloneHtml(fs, game, scan, signal) {
  const g2 = JSON.parse(JSON.stringify(game))
  const dataUrls = {}
  for (const relId of scan.assets.keys()) {
    const a = scan.assets.get(relId)
    try {
      const target = await fs.resolve(a.absPath, { signal })
      const bytes = await fs.readBytes(target, signal, MAX_ASSET_BYTES)
      dataUrls[relId] = 'data:' + a.mime + ';base64,' + bytesToBase64(bytes)
    } catch { dataUrls[relId] = null }
  }
  for (const name of Object.keys(g2.characters)) {
    const c = g2.characters[name]
    const relId = resolveRef(c.file, scan)
    c.url = relId && dataUrls[relId] ? dataUrls[relId] : null
    // 变体立绘同样内嵌，保证独立网页离线可显示
    for (const v of Object.keys(c.variants || {})) {
      const vv = c.variants[v]
      const r2 = resolveRef(vv.file, scan)
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1158-1199](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L1158-L1199)

JSON 与 HTML 分别落盘的错误和结果。

<details>
<summary>查看原文（42行）</summary>

```text
      const scriptPath = String((args && args.scriptPath) || '').trim()
      if (!scriptPath) return { ok: false, error: '缺少 scriptPath 参数' }
      try {
        const { game, parsed, standaloneHtml } = await buildGame(fs, scriptPath, exec.signal)
        const writePolicy = { mode: 'workspace-write', workspaceRoot: dirOf(scriptPath) }
        let saved = null
        try {
          const outPath = joinPath(dirOf(scriptPath), (game.title || 'galgame') + '.galgame.json')
          const target = await fs.resolve(outPath, { signal: exec.signal })
          await fs.writeText(target, JSON.stringify({ title: game.title, intro: game.intro, titleUI: game.titleUI, characters: game.characters, backgrounds: game.backgrounds, nodes: game.nodes }, null, 2), undefined, exec.signal, writePolicy)
          saved = outPath
        } catch { saved = null }
        let htmlSaved = null
        try {
          const outPath2 = joinPath(dirOf(scriptPath), (game.title || 'galgame') + '.galgame.html')
          const target2 = await fs.resolve(outPath2, { signal: exec.signal })
          await fs.writeText(target2, standaloneHtml, undefined, exec.signal, writePolicy)
          htmlSaved = outPath2
        } catch { htmlSaved = null }
        if (game.output === 'exe') {
          parsed.warnings.push('[输出 exe] 暂未支持，已按 html 输出')
        }
        return {
          ok: true,
          gameId: game.id,
          title: game.title,
          scriptPath,
          saved,
          htmlSaved,
          standalone: !!htmlSaved,
          output: game.output,
          saveSlots: game.saveSlots,
          stats: game.stats,
          characters: Object.keys(game.characters).map((k) => ({ name: game.characters[k].name, file: game.characters[k].file || (game.characters[k].variants[''] && game.characters[k].variants[''].file) || '', variants: Object.keys(game.characters[k].variants).filter(Boolean), found: !!game.characters[k].url })),
          backgrounds: Object.keys(game.backgrounds).map((k) => ({ name: game.backgrounds[k].name, file: game.backgrounds[k].file, found: game.backgrounds[k].found })),
          assetCount: Object.keys(game.assetUrls).length,
          warnings: parsed.warnings.slice(0, 20),
          errors: parsed.errors.slice(0, 20),
          next: htmlSaved ? '双击打开导出的 ' + (game.title || 'galgame') + '.galgame.html 即可在浏览器游玩；或在侧边栏底部点「🎮 Galgame」在界面内游玩' : '侧边栏底部点击「🎮 Galgame」打开播放器即可游玩',
        }
      } catch (e) {
        return { ok: false, error: '生成失败：' + String((e && e.message) || e) }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1206-1225](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L1206-L1225)

进程 latest read 及未生成时 404。

<details>
<summary>查看原文（20行）</summary>

```text
  const disposeLoad = webServer.register({
    kind: 'exact',
    path: '/galgame/api/load',
    handler: async (req, res) => {
      try {
        const entry = latestGameId ? games.get(latestGameId) : undefined
        if (!entry) {
          res.writeHead(404, { 'content-type': 'application/json; charset=utf-8' })
          res.end(JSON.stringify({ ok: false, error: 'no game built yet' }))
          return
        }
        res.writeHead(200, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' })
        res.end(JSON.stringify({ ok: true, game: entry.game }))
      } catch (e) {
        res.writeHead(500, { 'content-type': 'application/json; charset=utf-8' })
        res.end(JSON.stringify({ ok: false, error: String((e && e.message) || e) }))
      }
    },
  })
  ctx.effect(() => disposeLoad)
```

</details>

#### 缺口

- 缺大素材、权限和并发预览运行证据
  **影响**：不知道团队部署能否隔离作品与耗时
  **进一步探讨**：用两个会话和独立目录测各自落盘与最新项目，逐一检验资源缺失

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样核对试玩合格，哪种预检可能减少打包返工？

**研究主题**：采用判断、新假设与验证

#### 完整回答

适合快速原型而且原有素材能公开给预览者的作者。先用自己写的两个选择、两个结局和几个测试素材完成最短流程，核对生成回执、独立 HTML 双击后的媒体和分支，最后才在实际交付的同格式环境检查存档。若未落盘、找不到部分素材、分支中断或共享范围不清，就保留剧本和素材，在人工编辑器继续，别发只能在当前宿主预览的对象。可把现有生成回执改为列出能达到的结局、失败的边、被内联素材和实际文件四部分，试验预检能否减少表面成功却断支线的返工；若只多份报告却不减少遗漏，应保留简化工作流。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1180-1196](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L1180-L1196)

现有返回已含素材存在性和有限诊断。

<details>
<summary>查看原文（17行）</summary>

```text
        return {
          ok: true,
          gameId: game.id,
          title: game.title,
          scriptPath,
          saved,
          htmlSaved,
          standalone: !!htmlSaved,
          output: game.output,
          saveSlots: game.saveSlots,
          stats: game.stats,
          characters: Object.keys(game.characters).map((k) => ({ name: game.characters[k].name, file: game.characters[k].file || (game.characters[k].variants[''] && game.characters[k].variants[''].file) || '', variants: Object.keys(game.characters[k].variants).filter(Boolean), found: !!game.characters[k].url })),
          backgrounds: Object.keys(game.backgrounds).map((k) => ({ name: game.backgrounds[k].name, file: game.backgrounds[k].file, found: game.backgrounds[k].found })),
          assetCount: Object.keys(game.assetUrls).length,
          warnings: parsed.warnings.slice(0, 20),
          errors: parsed.errors.slice(0, 20),
          next: htmlSaved ? '双击打开导出的 ' + (game.title || 'galgame') + '.galgame.html 即可在浏览器游玩；或在侧边栏底部点「🎮 Galgame」在界面内游玩' : '侧边栏底部点击「🎮 Galgame」打开播放器即可游玩',
```

</details>

**依据 2 · 源码核查**：[lib/index.js:667-675](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L667-L675)

运行时无目标会明确剧情中断。

```text
      if (n.type === 'jump') {
        if (n.target === null || n.target === undefined) { S.bgm = null; S.ending = '（剧情中断）'; S.phase = 'end'; render(); return; }
        i = n.target; continue;
      }
      if (n.type === 'jumpIf') {
        var v = S.vars[n.var], pass = false;
        if (n.op === 'truthy') pass = !!v;
        else if (n.op === '=') pass = v == n.val;
        else if (n.op === '!=') pass = v != n.val;
```

**依据 3 · 源码核查**：[lib/index.js:579-594](https://github.com/baisama-cloud/dsh-galgame-generator/blob/276974e36a89dbaf07d9a7d4208d980088741160/lib/index.js#L579-L594)

保存和读取具有浏览器状态依赖。

<details>
<summary>查看原文（16行）</summary>

```text
  function readSaves() { try { var r = localStorage.getItem(SAVE_KEY); return r ? JSON.parse(r) : {}; } catch (e) { return {}; } }
  function saveToSlot(n) {
    try {
      var sv = readSaves();
      sv[String(n)] = { idx: S.idx, bg: S.bg, sprites: S.sprites, locked: S.locked, hidden: S.hidden, faces: S.faces, positions: S.positions, bgm: S.bgm, bgmVol: S.bgmVol, backlog: S.backlog, vars: S.vars, time: Date.now(), label: (S.line && S.line.text ? S.line.text.slice(0, 12) : '') };
      localStorage.setItem(SAVE_KEY, JSON.stringify(sv));
      saves = sv; slotMode = null; flash('已存入槽位 ' + n);
    } catch (e) { flash('存档失败（浏览器限制）'); }
  }
  function loadFromSlot(n) {
    var sv = readSaves();
    var save = sv[String(n)];
    if (!save) return;
    S.bg = save.bg || null; S.sprites = save.sprites || {}; S.locked = save.locked || {}; S.hidden = save.hidden || {}; S.faces = save.faces || {}; S.positions = save.positions || {}; S.bgm = save.bgm || null; S.bgmVol = save.bgmVol || 1;
    S.backlog = Array.isArray(save.backlog) ? save.backlog : []; S.vars = save.vars || {};
    slotMode = null; S.phase = 'play'; S.auto = false; runFrom(save.idx);
```

</details>

#### 缺口

- 分支预检的收益未知
  **影响**：不构成现有保障
  **进一步探讨**：让作者对同个合成脚本核断支线和缺媒体，比较遗漏与时间

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
