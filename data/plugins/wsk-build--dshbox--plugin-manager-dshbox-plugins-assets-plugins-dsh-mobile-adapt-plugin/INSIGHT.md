# DSHBox 移动页面适配

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e999c89](https://github.com/WSK-build/DSHBox/tree/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin)

<!-- BEGIN META -->
[![GitHub ★ 853](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=853&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WSK-build/DSHBox)
<!-- END META -->

> **功能**：DSHBox 内置的 DSH Web 插件，为移动布局增加返回键分层处理，以及 Gecko 环境的键盘视口适配。

> **亮点**：在 DSH 原生页面旁增设移动返回与 Gecko 键盘处理，用户仍然操作原有设置和会话侧栏。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：快速连按依赖历史落点和定时区分，键盘适配又依赖 Gecko 视觉视口与宿主 DOM。两者有各自的内核与版本边界。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · DSHBox 返回键何时只关闭最上层，何时由原版处理？](#detail-section-11)
  - [Q02 · 键盘是否还会直接上移输入框，宿主差异如何隔离？](#detail-section-12)
  - [Q03 · 使用者何时打开或退出，怎样验证它是否比原版稳定？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 Android 的当前会话调设置或打开侧栏时，用户希望先退出当前覆盖界面，再离开会话。[Q01](#research-q01)

关闭适配并刷新后，比对同一 DSHBox 内核的宿主原生返回与窄屏布局。原生适配足够时，启用附加层缺少收益。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分层返回 | 先退出设置或侧栏 | 须开启适配，官方浮动右栏不在同一范围 |
| Gecko 键盘视口 | 保留顶栏和会话框架可操作 | 仅 Gecko，须有视觉视口且聚焦编辑控件 |
| 适配设置开关 | 恢复使用原生 DSH 行为 | 依赖本地存储跨刷新记住，必要时刷新复核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSHBox 的 DSH Web 环境及 layout 服务 | 是 | 获取原生侧栏与设置状态 | 不挂载适配 |
| Gecko 与 visualViewport | 仅键盘视口分支 | 协调 AppFrame 和顶栏 | 沿用设备原有表现 |
| 浏览器本地存储 | 仅保存开关 | 跨刷新记住选择 | 当场可切换，重载可能恢复默认 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户打开可丢弃的新聊天 | 先记录内核与停用后的基线 |
| 操作 | 打开两层设置并返回，聚焦输入并收起键盘 | 仍留在同一会话，顶栏恢复 |
| 退出 | 用户关闭适配并刷新 | 复核原始页面返回流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 复用当前 Android 环境 | 核对 DSHBox 内核 | 未运行目标设备 |
| 持续 | 浏览器监听与视口更新 | 宿主升级后复验 | 耗电与复验工时未知 |
| 失败恢复 | 沿用原来环境 | 停用、刷新、重开测试会话 | 少数返回错位的恢复效果未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 按层返回 | 符合历史条件时执行原生关闭 | 设备连按与浮动侧栏覆盖 |
| 键盘视口 | Gecko 下满足条件时调整 AppFrame 与顶栏 | 其他浏览器差异与实际遮挡次数 |

> **思考**：快速连按依赖历史落点和定时区分，键盘适配又依赖 Gecko 视觉视口与宿主 DOM。两者有各自的内核与版本边界。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 原生页面旁增设移动返回与 Gecko 键盘处理，用户仍然操作原有设置和会话侧栏。[Q01](#research-q01) [Q02](#research-q02)

避免把 DOM 回显和官方布局状态混算，配合历史对账降低一部分异步误判；宿主版本变化仍会使 DOM 兜底失效。[Q01](#research-q01)

<a id="detail-section-5"></a>

### 1.4 主要限制

快速连按依赖历史落点和定时区分，键盘适配又依赖 Gecko 视觉视口与宿主 DOM。两者有各自的内核与版本边界。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

可先在任意可重开的对话做一次设置二级页返回和键盘收起。出现会话误退或样式残留就关闭适配、刷新并沿用原版。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查固定发布子包源码及实际接线。Android 实机、宿主版本适配和收益均未运行验证。

- 已检查：作者 README、包清单、源码路径 plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js、README.md 及固定范围 inventory；组件：plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核查 DSHBox 仓库中固定的 dsh-mobile-adapt Web 子包与主仓说明。独立 APK 其他插件能力未计入。
- 下一步：未部署 Android。可用同内核、同聊天状态对照启停返回手势以及键盘姿态。[Q03](#research-q03)

**分析版本**

- **仓库**：[WSK-build/DSHBox](https://github.com/WSK-build/DSHBox)
- **版本号**：1.5.2（[固定提交 e999c89](https://github.com/WSK-build/DSHBox/tree/e999c89378a37df141910fb0b3915451c5969332)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证：显示浏览器内核、焦点和返回来源判定，可能减少用户因误退而反复切换或刷新。若同任务对照无帮助，保留原有开关。[Q03](#research-q03)

未部署 Android。可用同内核、同聊天状态对照启停返回手势以及键盘姿态。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1962 | 1341 | 600 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-11），可前往 [GitHub Issues](https://github.com/WSK-build/DSHBox/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSHBox 的页面适配插件能否让 DSH 移动会话在系统返回和 Gecko 键盘弹起时保持可操作？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSHBox 返回键何时只关闭最上层，何时由原版处理？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合在 Android 上一边写 DSH 消息，一边查侧栏或改设置的人。直接使用宿主返回时，浏览器返回和收起对话上层界面取决于宿主和内核；插件的具体增量是按照设置二级页、设置弹窗、展开侧栏或活动面板计算层数，用当前文档的 History 标记为这些层保留可返回位置。右栏优先读官方 sidebarRight 服务状态，只有无法读取才查渲染 DOM；官方浮动右栏与展开侧栏不同，没有被计入同一分支。

popstate 比较落点标记和记录的层数，只在实际退过一个标记时调用关闭动作。应用自己消耗已无对应层的历史标记时，在时间及落点条件符合的情况下只更新计数；刚关闭侧栏后紧接的真实返回因此仍须靠这些条件区分。停用开关后层深为零，动作放回宿主。源码支持避免把某些返回动作直接变为离开聊天的设计，未观测真实 Android 物理返回序列。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js:1362-1410](https://github.com/WSK-build/DSHBox/blob/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js#L1362-L1410)

官方服务优先、浮动例外、层深和设置／左栏关闭动作。

<details>
<summary>查看原文（49行）</summary>

```text
        try {
          var panel = document.querySelector('[data-sidebar-right-open]');
          return panel && !panel.closest('[hidden], [aria-hidden="true"]') ? panel : null;
        } catch (e) { return null; }
      }
      // 判据以官方服务面为准：它读 store，与官方动作同源同步；DOM 属性是渲染结果，
      // 只在服务读不到（旧内核 / 未就绪）时兜底。两者不混用——否则刚收起时若 DOM
      // 落后半拍，写后校验会把"已关成功"误判成失败。
      // 注意浮动形态（官方 `float()`）**有意不计入**：服务 `isExpanded()` 只反映列的
      // expanded，浮动面板在列收起时仍渲染（见段首"未覆盖"说明），这里从"偶然撞上"
      // 改为"确定不算"，行为可预测。
      function rightbarOpen() {
        try {
          var sr = typeof ctx.get === 'function' ? ctx.get('sidebarRight') : null;
          if (sr && typeof sr.isExpanded === 'function') return !!sr.isExpanded();
        } catch (e) { /* 落到 DOM 兜底 */ }
        return !!rightbarPanelEl();
      }
      function openLayerDepth() {
        // 官方原版（适配开关关）：不接管返回键，一层都不压 —— 返回键交还原生宿主。
        if (!enabled) return 0;
        var depth = 0;
        var dlg = settingsDialog();
        if (dlg) {
          depth += 1; // 设置弹窗（一级）
          if (settingsBackButton(dlg)) depth += 1; // 设置二级页
        }
        if (drawerOpen()) depth += 1; // 原生抽屉
        if (rightbarOpen()) depth += 1;
        if (panelActive()) depth += 1;
        return depth;
      }
      function closeTopLayer() {
        // 官方原版（适配开关关）：不接管返回键，放行给宿主。
        if (!enabled) return false;
        var dlg = settingsDialog();
        if (dlg) {
          // 设置二级页 → 触发原生返回控件回一级；否则原生关闭设置面板。
          var back = settingsBackButton(dlg);
          if (back) {
            try { back.click(); } catch (e) { bootLog('settings-back-fail:' + (e && e.message || e)); }
            return true;
          }
          return closeSettings(dlg);
        }
        if (drawerOpen()) {
          try { ctx.layout.toggleSidebar(); } catch (e) { /* noop */ }
          return true;
        }
```

</details>

**依据 2 · 源码核查**：[plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js:1473-1513](https://github.com/WSK-build/DSHBox/blob/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js#L1473-L1513)

回退来源由落点和时序判断，真实回退后再对账。

<details>
<summary>查看原文（41行）</summary>

```text
            backState.mark = depth;
            backState.swallow += extra;
            backState.lastSelfPopAt = Date.now();
            for (var j = 0; j < extra; j++) history.back();
          }
        } catch (e) { bootLog('back-reconcile-fail:' + (e && e.message || e)); }
      }
      window.__dshboxCloseTopLayer = closeTopLayer;
      window.__dshboxReconcileBack = reconcileBackSentinels;
      if (!window.__dshboxBackBound) {
        window.__dshboxBackBound = true;
        window.addEventListener('popstate', function (event) {
          try {
            // 落点标记：是我们压的哨兵条目则 >0，原始文档为 0。
            var dest = (event && event.state && event.state.dshboxBack) || 0;
            // 自己发起的回退（关层时吃哨兵）：只销账、不再关层。窗口收紧到 500ms
            // 且要求落点仍在我们标记范围内——否则当作真实回退，不吃（否则会吞掉
            // 紧随其后的一次合法返回，表现为"按了没反应"）。
            if (backState.swallow > 0 &&
                Date.now() - backState.lastSelfPopAt < 500 &&
                dest <= backState.mark) {
              backState.swallow -= 1;
              backState.mark = dest;
              return;
            }
            backState.swallow = 0;
            if (dest < backState.mark) {
              // 真实回退：声明层数减一，再关掉最上面那层。
              backState.mark = dest;
              if (backState.pushed > 0) backState.pushed -= 1;
              if (typeof window.__dshboxCloseTopLayer === 'function') window.__dshboxCloseTopLayer();
            } else {
              // 前进，或落点在哨兵范围之外（旧文档条目等）：不动层。
              backState.mark = dest;
            }
          } catch (e) { bootLog('back-pop-fail:' + (e && e.message || e)); }
          // 关层会改 DOM/状态，但 childList 观察器与属性观察器的触发不保证覆盖所有
          // 路径；这里无条件补一次对账，避免 pushed 与真实层数漂移后"按返回空转一次"。
          if (typeof window.__dshboxReconcileBack === 'function') window.__dshboxReconcileBack();
        });
      }
```

</details>

#### 缺口

- 实体返回键、手势与内核历史同步未测
  **影响**：无法确认快速连按时是否总保持会话
  **进一步探讨**：记录相同层序列的插件启停结果及最终 URL

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 键盘是否还会直接上移输入框，宿主差异如何隔离？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

当前启用的是 Gecko 专属视觉视口补偿。从真实安装点可见它在开关打开且检测为 Gecko 时先安装 AppFrame 高度处理，再接顶栏固定，避免同一帧先固定再重复补偿。旧通用输入框上移函数保留在文件中，调用已经注释；观察到定义也不能作为 System WebView 会抬升输入卡的依据。

AppFrame 分支要求 visualViewport 存在、可编辑控件有焦点且其高度小于窗口高度，才拼接视觉高度与顶端偏移、修改选中左／右栏共同框架。切换框架前还原旧节点，窗口恢复或者失去焦点也回到原样式。有 viewport 缺失、焦点未识别、找不到容器时提前还原或返回。这个约束保留了 DSH 原生窄屏布局，同时依赖当前宿主渲染结构，插件没有替移动内核补齐视口 API。System WebView 键盘可操作性不能据 Gecko 实现推断。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js:1131-1148](https://github.com/WSK-build/DSHBox/blob/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js#L1131-L1148)

Gecko、视觉视口与焦点门槛。

<details>
<summary>查看原文（18行）</summary>

```text
    function installGeckoKeyboardFrame(getEnabled) {
      if (window.__dshGeckoKeyboardFrame === true) return;
      window.__dshGeckoKeyboardFrame = true;
      if (!isGecko()) return;
      var vv = window.visualViewport;
      if (!vv) return;

      var frame = null;
      var saved = null;
      var scheduled = false;

      function isEditableFocus() {
        var el = document.activeElement;
        if (!el || typeof el.tagName !== 'string') return false;
        if (el.tagName === 'INPUT' || el.tagName === 'TEXTAREA' || el.tagName === 'SELECT') return true;
        if (typeof el.getAttribute === 'function' && el.getAttribute('contenteditable') === 'true') return true;
        if (typeof el.getAttribute === 'function') {
          var role = el.getAttribute('role');
```

</details>

**依据 2 · 源码核查**：[plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js:1179-1223](https://github.com/WSK-build/DSHBox/blob/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js#L1179-L1223)

可见高度写入、还原分支及调度。

<details>
<summary>查看原文（45行）</summary>

```text
      function apply() {
        if (!getEnabled || !getEnabled()) { restore(); return; }
        var innerHeight = window.innerHeight || 0;
        var vvHeight = Math.round(vv.height || 0);
        var offsetTop = Math.max(0, Math.round(vv.offsetTop || 0));
        var editable = isEditableFocus();
        var next = findFrame();
        if (innerHeight <= 0 || vvHeight <= 0 || vvHeight >= innerHeight || !editable) {
          restore();
          return;
        }
        if (!next) { restore(); return; }
        if (frame !== next) {
          restore();
          frame = next;
          saved = { height: frame.style.height || '', minHeight: frame.style.minHeight || '' };
        }
        var target = Math.min(innerHeight, vvHeight + offsetTop);
        var height = target + 'px';
        if (frame.style.height !== height) frame.style.height = height;
        if (frame.style.minHeight !== '0') frame.style.minHeight = '0';
        window.__dshGeckoKeyboardFrameActive = true;
        if (typeof window.__dsh_kb_topbar_refresh === 'function') {
          try { window.__dsh_kb_topbar_refresh(); } catch (e) { /* noop */ }
        }
      }

      function scheduleApply() {
        if (scheduled) return;
        scheduled = true;
        var run = function () {
          scheduled = false;
          try { apply(); } catch (e) { bootLog('kb-frame-fail:' + (e && e.message || e)); }
        };
        if (typeof window.requestAnimationFrame === 'function') window.requestAnimationFrame(run);
        else setTimeout(run, 0);
      }

      window.__dsh_kb_frame_restore = restore;
      vv.addEventListener('resize', scheduleApply);
      vv.addEventListener('scroll', scheduleApply);
      window.addEventListener('resize', scheduleApply);
      document.addEventListener('focusin', scheduleApply, true);
      document.addEventListener('focusout', function () { setTimeout(scheduleApply, 0); }, true);
      scheduleApply();
```

</details>

**依据 3 · 源码核查**：[plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js:1643-1657](https://github.com/WSK-build/DSHBox/blob/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js#L1643-L1657)

停用旧路径并调用 Gecko 专属处理。

<details>
<summary>查看原文（15行）</summary>

```text
      // 注意：setEnabled 里对 window.__dsh_kb_lift 的清理可以留着 ——
      // 本段停用后该字段不会再被写入，清理分支自然不生效，无副作用。
      // try { installKeyboardFix(); } catch (e) { bootLog('kb-fail:' + (e && e.message || e)); }

      // 9b) Gecko 键盘顶栏钉住（仅 Gecko；System WebView 零动作）。
      //     与 composer 上移逻辑（installKeyboardFix）共存：本段只处理顶栏、不碰 composer 卡片。
      //     开关关闭或 System WebView 下此处不进入安装路径（installGeckoTopBarPin 内部再二次守门）。
      // frame 先于顶栏安装：视觉视口事件按注册顺序派发，frame 先置 active，
      // 顶栏同一拍就会走互斥分支，避免「顶栏已 pin + frame 再收窄」的一帧双补偿。
      try {
        if (enabled && isGecko()) installGeckoKeyboardFrame(function () { return enabled; });
      } catch (e) { bootLog('kb-frame-install-fail:' + (e && e.message || e)); }
      try {
        if (enabled && isGecko()) installGeckoTopBarPin(function () { return enabled; });
      } catch (e) { bootLog('gecko-topbar-fail:' + (e && e.message || e)); }
```

</details>

#### 缺口

- 不同 GeckoView 版本在平移、横屏及分屏下的事件顺序未测
  **影响**：可能产生残留样式或不用补偿的重复位移
  **进一步探讨**：记录相同页面聚焦、旋转、收键盘时两栏可见状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 使用者何时打开或退出，怎样验证它是否比原版稳定？

**研究主题**：依赖、兼容与流程、效果与总成本、新假设与验证、采用判断

#### 完整回答

已有 DSHBox、支持所需布局服务且在 Gecko 内遇到键盘顶栏遮挡或返回过早离开会话的人，可以先在普通测试对话比较开启前后。apply 缺 layout 就返回，body 尚未准备好则等 DOMContentLoaded。启停置本地存储，访问失败时当前页仍能切换，重载可能恢复默认开启。关闭时立刻清理已知样式、计算应该消耗的历史条目，部分加载期行为需要刷新比较。首次人工成本是核对内核并准备测试会话，之后宿主布局升级要复验，未测耗时及耗电。适配关闭再刷新后同样能完成动作时，沿用宿主默认行为。

假设：在调试状态旁显示内核、最近一次焦点判断及历史落点是否属于插件，可缩短用户判断要不要重启网页的时间。用同一 DSHBox 版本和测试设备，对照现有启停开关做设置二级页返回、聚焦输入及横屏三项；以误退次数、仍遮挡的次数和诊断步骤为指标。若没有减少错误决策或提示判断比现实更差，放弃加提示。这个设想没有实现。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js:1253-1286](https://github.com/WSK-build/DSHBox/blob/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js#L1253-L1286)

宿主服务、DOM 就绪和默认持久化分支。

<details>
<summary>查看原文（34行）</summary>

```text
    exports.apply = function apply(ctx) {
      if (!ctx || !ctx.layout) return;

      // body-ready 守卫：本插件脚本注入在 <head>，若模块系统抢在 <body> 解析
      // 完成前调用 apply()，段 1/3/4/5 的 document.body 操作会抛 TypeError 并
      // 连累其后所有段（表现为开关行与返回键一起消失、刷新又好）。
      // 未就绪则挂 DOMContentLoaded 重入一次；重入安全（所有创建均幂等：
      // 注入行判存 + __dsh_mobile_nav_bound 标志）。
      if (!document.body) {
        bootLog('apply-deferred(no-body)');
        document.addEventListener('DOMContentLoaded', function () {
          try { apply(ctx); } catch (e) { bootLog('apply-retry-fail:' + (e && e.message || e)); }
        }, { once: true });
        return;
      }
      bootLog('apply');

      // 1) 注入全局样式（幂等）。
      //    只保留**不与 DSH 0.2.2 原生窄屏布局冲突**的触控友好微调；布局类规则
      //    （grid 模板覆盖 / 固定全屏抽屉 / #root 高度 / handle 隐藏 / rightbar
      //    轨道钉死 / 汉堡 / 遮罩 / 两步式设置）已随 0.2.2 的原生窄屏布局删除。
      var style = document.querySelector('style[data-plugin="@local/dsh-mobile-adapt"]');
      if (style === null) {
        style = document.createElement('style');
        style.setAttribute('data-plugin', '@local/dsh-mobile-adapt');
        style.textContent = MOBILE_CSS;
        document.head.appendChild(style);
      }

      // 2) 适配开关状态（热切换、持久化）。
      //    localStorage 在部分 WebView 配置下会抛 SecurityError，裸读会杀死本段
      //    及其后全部段 —— 读失败按默认开处理，仅失去跨刷新持久化。
      var enabled = true;
      try { enabled = localStorage.getItem('dsh-mobile-enabled') !== '0'; } catch (e) { bootLog('ls-read-fail'); }
```

</details>

**依据 2 · 源码核查**：[plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js:1288-1308](https://github.com/WSK-build/DSHBox/blob/e999c89378a37df141910fb0b3915451c5969332/plugin-manager/dshbox-plugins/assets/plugins/dsh-mobile-adapt/plugin/lib/client.js#L1288-L1308)

启停即时清理、刷新影响和层标记收敛。

<details>
<summary>查看原文（21行）</summary>

```text
      function setEnabled(v) {
        enabled = !!v;
        try { localStorage.setItem('dsh-mobile-enabled', enabled ? '1' : '0'); } catch (e) { /* 存不下也要当场生效 */ }
        if (style) style.disabled = !enabled; // 触控微调随开关热切换
        // 键盘修复的 transform 清理
        if (window.__dsh_kb_lift) { window.__dsh_kb_lift.style.transform = ''; window.__dsh_kb_lift = null; }
        // Gecko 顶栏/AppFrame 清理：开关关闭时还原（即便键盘此刻正弹起）。
        if (typeof window.__dsh_kb_frame_restore === 'function') {
          try { window.__dsh_kb_frame_restore(); } catch (e) { /* noop */ }
        }
        if (typeof window.__dsh_kb_topbar_restore === 'function') {
          try { window.__dsh_kb_topbar_restore(); } catch (e) { /* noop */ }
        }
        // brand 文本随模式切换（当前为 no-op，见段 10 的说明）
        applyBrand();
        // 已注入的开关行同步开关态（可能有多个实例：面板重开未卸载时）
        syncMobileRows();
        // 关模式要确定性把已压的返回哨兵吃净（见段 7b）：不能只靠 toast 挂载产生的
        // 突变把对账"顺带"带起来——toast 整段在 try/catch 里，失败就漏吃。
        reconcileBackSentinels();
        // 悬浮提示"请刷新页面"：适配逻辑（键盘抑制等）在装载期安装，开关要刷新
```

</details>

#### 缺口

- 缺真实设备上持续采用和异常退出观察
  **影响**：采用建议限于可逆试用，无法给出节时或稳定性数字
  **进一步探讨**：用可重开的新会话核对关闭、刷新、再次进入的结果

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
