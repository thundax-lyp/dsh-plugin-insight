# DSH Desktop Sidecar

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[73fc5d0](https://github.com/111xjyuan/dsh-desktop-sidecar/tree/73fc5d09ac4416e779bd20da7a85148db09f6ae9)

<!-- BEGIN META -->
[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/111xjyuan/dsh-desktop-sidecar) [![npm 30d 8,819](https://img.shields.io/static/v1?label=npm+30d&message=8%2C819&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-sidecar) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-sidecar)
<!-- END META -->

> **功能**：给 Windows 上的 DSH 提供界面观察、操作预览和用户中止入口。

> **亮点**：能先查看单动作推算目标和批步骤回执，再由操作者核对，见 [Q01](#research-q01)。

> **主要限制**：批预览只验证及描述动作，停止检查发生在动作边界；持久浏览上下文另行处理，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 预览如何帮助核对普通目标？](#detail-section-11)
  - [Q02 · 用户中止或引导能立即停止当前动作吗？](#detail-section-12)
  - [Q03 · 浏览器模式是否会一起退出？](#detail-section-13)
  - [Q04 · 怎样从可见结果判断是否值得使用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在自有测试 Windows 应用中反复观察和完成相同步骤。

人工看窗口、逐个确认及操作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 观察 | 检查已授权桌面状态 | Windows only | 
 | 中止 | 阻止后续动作 | 进行中动作另核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | Windows 和兼容 DSH Tools | 必需 | 桌面会话与工具 | 回人工 | 
 | 隔离的本机应用、备用人工路径 | 验证 | 限制副作用 | 只观察 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 使用无敏空白演示窗口 | 能确认目标 | 
 | 观察 | 对照一项预览与窗口内容 | 不以预览证明执行成功 | 
 | 退出 | 复核原桌面和浏览器 | 确认停止及实际持久设置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 授权 Windows 及测试应用 | 验证权限模式 | 成本未知 | 
 | 持续 | 原桌面和可选浏览器资源 | 监督误操作 | 未知量 | 
 | 退出 | 恢复独立桌面窗口 | 查必要文件、活动和历史 | 不是全局撤销 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 预览 | 返回描述及部分目标检查 | 实际误点率 | 
 | 退出 | 动作边界与独立浏览器状态 | 实际副作用 |

> **思考**：批预览只验证及描述动作，停止检查发生在动作边界；持久浏览上下文另行处理，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：能先查看单动作推算目标和批步骤回执，再由操作者核对，见 [Q01](#research-q01)。

先把预览结果和真实副作用分开，再检查抑制和回退。

<a id="detail-section-5"></a>

### 1.4 主要限制

批预览只验证及描述动作，停止检查发生在动作边界；持久浏览上下文另行处理，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

只观察自有空白环境。[Q04](#research-q04) 不能证明目标、退出或状态时回人工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查固定 Windows 路径和桌面保护；未执行目标操作、应用或浏览。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/sequence.mjs、lib/web.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Windows 组件，限正常操作及安全边界。
- 下一步：用获准测试窗核对目标与退出。

**分析版本**

- **仓库**：[111xjyuan/dsh-desktop-sidecar](https://github.com/111xjyuan/dsh-desktop-sidecar)
- **版本号**：0.13.5（[固定提交 73fc5d0](https://github.com/111xjyuan/dsh-desktop-sidecar/tree/73fc5d09ac4416e779bd20da7a85148db09f6ae9)）
- **版本日期**：2026-11-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较可核对的目标预览与实际误点及停止后的残留，见 [Q04](#research-q04)。

用获准测试窗核对目标与退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 1047 | — | — | 23532 |
| .mjs | source | 28 | 5089 | 4200 | 616 | — |
| .js | source | 2 | 4256 | 3756 | 371 | — |
| .mjs | test | 3 | 927 | 752 | 76 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/111xjyuan/dsh-desktop-sidecar/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Windows 操作者能否核对一个普通操作目标并控制停止？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 预览如何帮助核对普通目标？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

根插件在宿主工具就绪后装载。单动作预览先算目标和位置返回给调用方，不进入后面的操作；批动作预览则仅检查和描述。它适合自有空白窗口，不表明活动窗口在稍后仍相同。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:780-791](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/index.js#L780-L791)

实际宿主入口。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx) {
  // 环境探测放到后台做：第一次工具调用时已经有调参结果，又不拖慢启动。
  setTimeout(() => { try { envProfile(); } catch {} }, 1200);
  mountSteerRoute(ctx, readSteer, writeSteer);
  mountActiveRoute(ctx);
  // 服务必须通过 inject 拿：宿主在服务还没挂载时直接读 ctx.tools 会让整行挂掉。
  // 宿主已经挂好工具时直接注册（最快、行为最稳）；还没挂好就走 inject 等它。
  let ready = null;
  try { if (ctx.tools && typeof ctx.tools.register === 'function') ready = ctx; } catch {}
  if (ready) mountTools(ready);
  else if (typeof ctx.inject === 'function') ctx.inject(['tools', 'attachments'], (scoped) => mountTools(scoped));
  else mountTools(ctx);
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1624-1645](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/index.js#L1624-L1645)

单动作预览和执行前分界。

<details>
<summary>查看原文（22行）</summary>

```text
      // 只看不算：把坐标换算结果原样交回去，不动鼠标。调坐标、写测试、排查“点偏了”都用它。
      if (dryRun === true) {
        const cr0 = (() => { try { return windowClientRect(w); } catch { return null; } })();
        return {
          ok: true, dryRun: true, window: w.hwnd, title: w.title, text: hitText, control: uiaInfo, via,
          at: { x: cx, y: cy },
          clientOriginScreen: cr0 ? { x: cr0.x, y: cr0.y } : null,
          clientSize: cr0 ? { w: cr0.w, h: cr0.h } : null,
          clientRelative: cr0 ? { x: cx - cr0.x, y: cy - cr0.y } : null,
          windowRelative: { x: cx - (rect ? rect.x : 0), y: cy - (rect ? rect.y : 0) },
          ...(hitInfo ? { hit: hitInfo } : {}),
          ...(snapped ? { snapped: true, askedAt: rawPoint } : {}),
          ...(blankPoint ? { blankPoint: true } : {}),
          ...(hitInfo && hitInfo.container ? { containerPoint: true } : {}),
          hint: 'dryRun: nothing was clicked. "at" is the final screen point it would have used' + (snapped ? ' (moved to the control centre that hit test reported).' : '.') + (blankPoint ? ' That point is empty space, not a control.' : ''),
        };
      }

      // 落点被别的程序挡住时先别点（通知、弹窗、别的窗口盖上来最常出这种事）
      if (force !== true) {
        const owner = win32.pointOwner(cx, cy);
        if (owner.root && owner.root !== w.hwnd) {
```

</details>

**依据 3 · 源码核查**：[lib/sequence.mjs:24-57](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/sequence.mjs#L24-L57)

批预览和控制路径。

<details>
<summary>查看原文（34行）</summary>

```text
  for (let i = 0; i < list.length; i++) {
    const step = list[i] || {};
    const action = String(step.action || '').toLowerCase();
    const rec = { i, action, ok: false };
    try {
      // 拼错动作名时，dryRun 以前也会显示“计划成功”，真跑才炸。这里提前说清楚。
      if (!KNOWN_ACTIONS.includes(action)) {
        throw new Error('unknown step action "' + action + '"; use one of: ' + KNOWN_ACTIONS.join(', '));
      }
      // 用户在中途插话：能停就立刻停，把指令原样交回去，让模型据此修正再继续。
      if (primitives.pollSteer && !dryRun) {
        const steer = primitives.pollSteer();
        if (steer) {
          interrupted = true;
          steerHit = steer;
          rec.ok = false; rec.error = 'interrupted by the user';
          log.push(rec);
          break;
        }
      }
      if (primitives.cancelled && primitives.cancelled()) {
        cancelled = true;
        rec.ok = false; rec.error = 'cancelled by Esc';
        log.push(rec);
        break;
      }
      if (dryRun) {
        rec.ok = true; rec.dryRun = true;
        rec.would = describe(action, step);
        log.push(rec);
        continue;
      }
      const t = Date.now();
      const res = await primitives.exec(action, step, { index: i, total: list.length });
```

</details>

#### 缺口

- 实际匹配准确率未知
  **影响**：人工保留控制
  **进一步探讨**：对照一个测试按钮

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 用户中止或引导能立即停止当前动作吗？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

序列在每一步开始前检查用户输入和取消，再 await 执行动作。收到停止信号可避免尚未开始的步骤；已经进行的原语要按其自身行为核对。结果给逐步状态，没有此前操作的回滚。

#### 证据与依据

**依据 1 · 源码核查**：[lib/sequence.mjs:24-57](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/sequence.mjs#L24-L57)

检查点并非包住全程。

<details>
<summary>查看原文（34行）</summary>

```text
  for (let i = 0; i < list.length; i++) {
    const step = list[i] || {};
    const action = String(step.action || '').toLowerCase();
    const rec = { i, action, ok: false };
    try {
      // 拼错动作名时，dryRun 以前也会显示“计划成功”，真跑才炸。这里提前说清楚。
      if (!KNOWN_ACTIONS.includes(action)) {
        throw new Error('unknown step action "' + action + '"; use one of: ' + KNOWN_ACTIONS.join(', '));
      }
      // 用户在中途插话：能停就立刻停，把指令原样交回去，让模型据此修正再继续。
      if (primitives.pollSteer && !dryRun) {
        const steer = primitives.pollSteer();
        if (steer) {
          interrupted = true;
          steerHit = steer;
          rec.ok = false; rec.error = 'interrupted by the user';
          log.push(rec);
          break;
        }
      }
      if (primitives.cancelled && primitives.cancelled()) {
        cancelled = true;
        rec.ok = false; rec.error = 'cancelled by Esc';
        log.push(rec);
        break;
      }
      if (dryRun) {
        rec.ok = true; rec.dryRun = true;
        rec.would = describe(action, step);
        log.push(rec);
        continue;
      }
      const t = Date.now();
      const res = await primitives.exec(action, step, { index: i, total: list.length });
```

</details>

**依据 2 · 源码核查**：[lib/sequence.mjs:65-97](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/sequence.mjs#L65-L97)

失败及结果。

<details>
<summary>查看原文（33行）</summary>

```text
      log.push(rec);
      if (!rec.ok && stopOnError) {
        rec.stopped = true;
        break;
      }
      // settle:true 表示「等这一片的像素稳定下来再走下一步」。
      // 答题页在点击后要 1s 左右才把「下一题」变成可点，固定 sleep 要么太短被吞、要么太慢。
      if (step.settle === true && primitives.waitSettled) {
        try { const st = await primitives.waitSettled(step.settleTimeout); rec.settled = !!(st && st.ok); } catch {}
      }
      if (step.waitAfter) await primitives.sleep(Number(step.waitAfter));
    } catch (e) {
      rec.ok = false;
      rec.error = String((e && e.message) || e);
      log.push(rec);
      if (stopOnError) { rec.stopped = true; break; }
    }
  }

  const failed = log.filter((x) => x.ok === false && !x.dryRun && x.error !== 'interrupted by the user').length;
  return {
    ok: !cancelled && !interrupted && failed === 0,
    executed: log.filter((x) => !x.dryRun).length,
    planned: list.length,
    failed, cancelled, interrupted,
    ...(interrupted && steerHit ? { steer: steerHit } : {}),
    dryRun: !!dryRun,
    ms: Date.now() - t0,
    log,
    hint: cancelled
      ? '用户按了 Esc，已中止。'
      : failed ? '有步骤失败：看 log 里的 error / changed=false，必要时先用 desktop_tree 或 desktop_read 确认目标。' : undefined,
  };
```

</details>

**依据 3 · 源码核查**：[lib/index.js:3000-3015](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/index.js#L3000-L3015)

把停止和引导接进序列。

<details>
<summary>查看原文（16行）</summary>

```text
    async execute({ window, steps, dryRun, stopOnError, maxSteps, watchSteer }) {
      const w = resolveWindowDefault(window);
      if (!w) throw new Error('window not found: ' + window);
      const refused = refusalFor(w, 'desktop_sequence');
      if (refused) return refused;
      const planned = Array.isArray(steps) ? steps.length : 0;
      pulse('准备执行 ' + planned + ' 步', { reset: true });
      const rect0 = windowClientRect(w);
      const keyMap = { enter: 0x0d, esc: 0x1b, tab: 0x09, space: 0x20, backspace: 0x08, delete: 0x2e, up: 0x26, down: 0x28, left: 0x25, right: 0x27, home: 0x24, end: 0x23, pageup: 0x21, pagedown: 0x22 };
      let stepNo = 0;
      const watch = watchSteer !== false;
      const pollSteerCmd = () => { try { return pollSteer({ stableMs: 650 }); } catch { return null; } };
      const primitives = {
        cancelled: () => { const stop = escPending() || win32.escapePressed(); if (stop) consumeEsc(); return stop; },
        // 用户随时可以在 steer.txt 里写一句话指挥我；下一步开始前读一次。
        pollSteer: () => (watch ? pollSteerCmd() : null),
```

</details>

#### 缺口

- 进行中动作无法在静态材料中验证
  **影响**：仍需观察活动桌面
  **进一步探讨**：测试只采用自有窗口

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 浏览器模式是否会一起退出？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

外部屏幕模式使用系统默认浏览器，其进程和历史不由同一插件状态管理。内部浏览器停止会关闭连接，归属插件的进程另清理；临时资料尝试删除，持久资料默认留存。已登入状态、持久储存和已完成动作不是同一个结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:3886-3906](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/index.js#L3886-L3906)

外部窗口启动及区分。

<details>
<summary>查看原文（21行）</summary>

```text
        const mode = args.mode ? String(args.mode).toLowerCase() : '';
        if (!MODES.includes(mode)) {
          let openBrowsers = [];
          try {
            openBrowsers = win32.listWindows()
              .filter((w) => /^(msedge|chrome|firefox|brave|opera|vivaldi|360se|360chrome|qqbrowser|sogouexplorer)\.exe$/i.test(w.app || ''))
              .slice(0, 5)
              .map((w) => ({ hwnd: w.hwnd, title: w.title }));
          } catch {}
          return { ...askWhichBrowser(args.url), openBrowsers };
        }
        if (mode === 'screen') {
          const target = args.url ? assertWebUrl(args.url) : '';
          if (!target) return { ok: false, error: 'mode:"screen" 需要 url：先告诉我要打开的地址' };
          spawnSafe('cmd.exe', ['/c', 'start', '', target], { detached: true, stdio: 'ignore', windowsHide: true });
          return {
            ok: true,
            mode: 'screen',
            url: target,
            next: '已经在你的默认浏览器里打开。接下来用 desktop_look 看画面、desktop_click / desktop_type 操作那个窗口。',
          };
```

</details>

**依据 2 · 源码核查**：[lib/web.mjs:758-795](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/web.mjs#L758-L795)

停止，临时与持久资料处理。

<details>
<summary>查看原文（38行）</summary>

```text
  async stop() {
    const child = this.child;
    this.child = null;
    // 先请求浏览器自己优雅退出（它才会把 cookie/登录态刷到磁盘），超时再强杀
    if (child && this.port) {
      try {
        const v = await fetch('http://127.0.0.1:' + this.port + '/json/version', { signal: AbortSignal.timeout(1200) });
        if (v.ok) {
          const info = await v.json();
          if (info && info.webSocketDebuggerUrl) {
            const cdp = new Cdp(info.webSocketDebuggerUrl);
            try { await cdp.call('Browser.close', {}, 1500); } catch {}
            cdp.close();
            for (let i = 0; i < 20; i++) {
              try { process.kill(child.pid, 0); await sleep(100); } catch { break; } // 进程已退出
            }
          }
        }
      } catch {}
    }
    try { this.cdp?.close(); } catch {}
    this.cdp = null;
    if (child && !child.killed) { try { child.kill(); } catch {} }
    this.status = 'stopped';
    await sleep(200);
    // 持久 profile 留着（登录态在里面）；只有临时 profile 才删
    if (this.profileDir && this.profile === 'temp') {
      for (let i = 0; i < 4; i++) {
        try { await rm(this.profileDir, { recursive: true, force: true }); break; } catch { await sleep(200 * (i + 1)); }
      }
      if (liveProfile === this.profileDir) liveProfile = null;
      this.profileDir = null;
    }
    if (this.profile === 'persistent') {
      // 只要我们确实关掉了自己启动的那个浏览器，就把“还记得的端口”清掉
      if (child) { try { rmSync(PROFILE_STATE, { force: true }); } catch {} }
      this.attached = false;
    }
```

</details>

#### 缺口

- 已连接浏览器真实所有权未验
  **影响**：保留原退出路径
  **进一步探讨**：仅以无登录状态做隔离核对

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样从可见结果判断是否值得使用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在获准测试 Windows 场景对照人工一次查看及操作。先检查没有动作时的目标与取消提示，再衡量真实误差、人工复核以及退出后的浏览器和进程。现有平台限制明确，关键目标不清就继续人工。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:63-76](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/package.json#L63-L76)

平台与运行条件。

<details>
<summary>查看原文（14行）</summary>

```text
  "os": [
    "win32"
  ],
  "scripts": {
    "test": "node tests/unit.mjs && node tests/smoke.mjs",
    "test:unit": "node tests/unit.mjs",
    "test:smoke": "node tests/smoke.mjs",
    "sync": "powershell -NoProfile -File scripts/sync.ps1",
    "test:e2e": "node tests/e2e.mjs",
    "test:all": "node tests/unit.mjs && node tests/smoke.mjs && node tests/e2e.mjs"
  },
  "engines": {
    "node": ">=18",
    "dsh": ">=0.2.0"
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1624-1645](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/index.js#L1624-L1645)

预览和实际执行分界。

<details>
<summary>查看原文（22行）</summary>

```text
      // 只看不算：把坐标换算结果原样交回去，不动鼠标。调坐标、写测试、排查“点偏了”都用它。
      if (dryRun === true) {
        const cr0 = (() => { try { return windowClientRect(w); } catch { return null; } })();
        return {
          ok: true, dryRun: true, window: w.hwnd, title: w.title, text: hitText, control: uiaInfo, via,
          at: { x: cx, y: cy },
          clientOriginScreen: cr0 ? { x: cr0.x, y: cr0.y } : null,
          clientSize: cr0 ? { w: cr0.w, h: cr0.h } : null,
          clientRelative: cr0 ? { x: cx - cr0.x, y: cy - cr0.y } : null,
          windowRelative: { x: cx - (rect ? rect.x : 0), y: cy - (rect ? rect.y : 0) },
          ...(hitInfo ? { hit: hitInfo } : {}),
          ...(snapped ? { snapped: true, askedAt: rawPoint } : {}),
          ...(blankPoint ? { blankPoint: true } : {}),
          ...(hitInfo && hitInfo.container ? { containerPoint: true } : {}),
          hint: 'dryRun: nothing was clicked. "at" is the final screen point it would have used' + (snapped ? ' (moved to the control centre that hit test reported).' : '.') + (blankPoint ? ' That point is empty space, not a control.' : ''),
        };
      }

      // 落点被别的程序挡住时先别点（通知、弹窗、别的窗口盖上来最常出这种事）
      if (force !== true) {
        const owner = win32.pointOwner(cx, cy);
        if (owner.root && owner.root !== w.hwnd) {
```

</details>

**依据 3 · 源码核查**：[lib/sequence.mjs:65-97](https://github.com/111xjyuan/dsh-desktop-sidecar/blob/73fc5d09ac4416e779bd20da7a85148db09f6ae9/lib/sequence.mjs#L65-L97)

回执可供手工检查。

<details>
<summary>查看原文（33行）</summary>

```text
      log.push(rec);
      if (!rec.ok && stopOnError) {
        rec.stopped = true;
        break;
      }
      // settle:true 表示「等这一片的像素稳定下来再走下一步」。
      // 答题页在点击后要 1s 左右才把「下一题」变成可点，固定 sleep 要么太短被吞、要么太慢。
      if (step.settle === true && primitives.waitSettled) {
        try { const st = await primitives.waitSettled(step.settleTimeout); rec.settled = !!(st && st.ok); } catch {}
      }
      if (step.waitAfter) await primitives.sleep(Number(step.waitAfter));
    } catch (e) {
      rec.ok = false;
      rec.error = String((e && e.message) || e);
      log.push(rec);
      if (stopOnError) { rec.stopped = true; break; }
    }
  }

  const failed = log.filter((x) => x.ok === false && !x.dryRun && x.error !== 'interrupted by the user').length;
  return {
    ok: !cancelled && !interrupted && failed === 0,
    executed: log.filter((x) => !x.dryRun).length,
    planned: list.length,
    failed, cancelled, interrupted,
    ...(interrupted && steerHit ? { steer: steerHit } : {}),
    dryRun: !!dryRun,
    ms: Date.now() - t0,
    log,
    hint: cancelled
      ? '用户按了 Esc，已中止。'
      : failed ? '有步骤失败：看 log 里的 error / changed=false，必要时先用 desktop_tree 或 desktop_read 确认目标。' : undefined,
  };
```

</details>

#### 缺口

- 持续复核与整体成本未知
  **影响**：暂观察
  **进一步探讨**：按结果、退出和误点三项汇总

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
