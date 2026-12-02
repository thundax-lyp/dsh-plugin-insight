# Codex Effort Slider

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[d74208b](https://github.com/Microqian2th/dsh-codex-effort-slider/tree/d74208b55619c5a34fe31297c276732eef3a47a9)

<!-- BEGIN META -->
[![GitHub ★ 291](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=291&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Microqian2th/dsh-codex-effort-slider) [![npm 30d 12,238](https://img.shields.io/static/v1?label=npm+30d&message=12%2C238&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-effort-slider) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-effort-slider)
<!-- END META -->

> **功能**：在 DSH 输入区增加推理档位滑条，颜色反馈可随拖动改变。

> **亮点**：滑条允许连续拖动到离散等级，拖动反馈与提交可分别观察，见 [Q01](#research-q01)。

> **主要限制**：队列只存档位 ID。切模型前后的确认与状态不能只看颜色，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 滑条给常切档使用者增加什么？](#detail-section-11)
  - [Q02 · 拖动何时写宿主？](#detail-section-12)
  - [Q03 · 切换模型或会话时怎么确认？](#detail-section-13)
  - [Q04 · 什么条件下值得留用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：连续试用同一模型的几个档位。

用默认模型菜单直接选择档位。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 滑条 | 选择已有档位 | 不增加模型能力 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH Web 槽和模型目录 | 必需 | 呈现并写档位 | 回官方菜单 | 
 | Node 22+ | 基础 | 宿主加载 | 版本不兼容 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 选择可回滚的模型会话 | 记录初始档位 | 
 | 核对 | 拖动并读回官方菜单 | 最终档位一致 | 
 | 退出 | 恢复原菜单与初始值 | 不依赖颜色 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 测试 profile | 核对加载 | 耗时未知 | 
 | 持续 | 浏览器动画 | 确认选择和兼容 | 帧耗未测 | 
 | 退出 | 默认控件 | 复核宿主档位 | 在途写不等同回滚 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 档位调整 | 离散等级映射与提交 | 误选率 | 
 | 提示 | 颜色和乐观回执 | 宿主实际确认 |

> **思考**：队列只存档位 ID。切模型前后的确认与状态不能只看颜色，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：滑条允许连续拖动到离散等级，拖动反馈与提交可分别观察，见 [Q01](#research-q01)。

宿主目录是实际模型选项的权威，回滚显示由客户端管理。

<a id="detail-section-5"></a>

### 1.4 主要限制

队列只存档位 ID。切模型前后的确认与状态不能只看颜色，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立 profile 拖动一次，复核宿主实际值，失效就恢复官方控件，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主挂载、客户端与目录接线，未执行。

- 已检查：作者 README、包清单、源码路径 lib/client.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根、Web 挂载、提交和状态边界。
- 下一步：对照同任务误选、延迟及退场，不运行目标源码。

**分析版本**

- **仓库**：[Microqian2th/dsh-codex-effort-slider](https://github.com/Microqian2th/dsh-codex-effort-slider)
- **版本号**：1.1.9（[固定提交 d74208b](https://github.com/Microqian2th/dsh-codex-effort-slider/tree/d74208b55619c5a34fe31297c276732eef3a47a9)）
- **版本日期**：2026-11-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在多档支持量的模型上比较鼠标和键盘效率与误选，见 [Q04](#research-q04)。

对照同任务误选、延迟及退场，不运行目标源码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 2996 | 2040 | 854 | — |
| .mjs | source | 1 | 553 | 452 | 73 | — |
| .md | source | 1 | 333 | — | — | 5408 |
| .mjs | test | 2 | 2526 | 2027 | 317 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/Microqian2th/dsh-codex-effort-slider/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/Microqian2th/dsh-codex-effort-slider/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Microqian2th/dsh-codex-effort-slider/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：频繁调整推理档位时，如何确认界面预览和宿主设置一致？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 滑条给常切档使用者增加什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

Web 客户端注册到会话输入槽。使用者可在模型支持的离散等级中拖动，而不用每次点菜单。新版收起态颜色随 shownPct 变化，输入区还可有彩条；这都属于展示，实际档位要以宿主为准。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2817-2838](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/client.js#L2817-L2838)

实际插槽。

<details>
<summary>查看原文（22行）</summary>

```text
    function apply(ctx) {
      installStyles();
      try {
        ctx.slots.inject(SLOT_NAME, function () {
          return ctx.slots.register(
            {
              name: SLOT_NAME,
              id: ENTRY_ID,
              order: ENTRY_ORDER,
              label: function () { return "Reasoning effort"; },
              // 会话 id 的第二条来路（标准 props 一般已经带了；两条都走 props.sessionId）。
              inject: function (sessionId) { return { sessionId: sessionId }; },
            },
            function SlotComponent(props) {
              return React.createElement(CodexEffortSlider, Object.assign({}, props, { __ctx: ctx }));
            },
          );
        });
      } catch (error) {
        // 注册失败只意味着这块控件不出现，绝不能连累宿主输入区。
        try { console.error("[codex-effort-slider] 插槽注册失败，控件不会出现：", error); } catch (e) { /* 忽略 */ }
      }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:2031-2068](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/client.js#L2031-L2068)

颜色、宿主元素和输入区样式。

<details>
<summary>查看原文（38行）</summary>

```text
      // perf (#24)：把「紫边」和「数值文字变色」两个高频 effect 合并成一个 layout effect ✓
      //   · useEffect 是**绘制后**执行 → 写 style 会再触发一次回流 ✗
      //   · layout effect 在绘制前同步执行 ✓；合并也少一半 React 提交开销 ✓
      //   ⚠️ 用 `useLayoutEffect || useEffect` 兜底 ✓ —— 测试用的极简 React 没有 useLayoutEffect ✗，
      //      真宿主（React 18/19）一定有 ✓，所以线上只会走 layout effect ✓。
      var useLayoutEffect = React.useLayoutEffect || React.useEffect;
      useLayoutEffect(function () {
        if (host !== null && host.row && host.row.style) {
          host.row.style.boxShadow = energyOn
            ? "inset 0 0 0 1px rgba(168,85,247," + (0.16 + 0.34 * energy).toFixed(2) + ")"
            : "";
        }
        // 数值文字（"Max"）颜色跟着位置走：只改颜色，文字内容一个字都不碰 ✓
        if (host !== null && host.value && host.value.style) {
          host.value.style.color = valueColorFor(shownPct, shownLevel);
        }
        // 记住官方值元素 ✓（拖动中 moveTo 会命令式改它的文字，不写 store ✓）
        valueElRef.current = host !== null && host.value ? host.value : null;
      }, [host, energyOn, energy, shownPct, shownLevel]);

      // **收起态**那一行的档位文字（模型席按钮上的 "High"，菜单没打开时就看得见）也跟着变色。
      // 颜色交给桥保管：官方重渲染换了节点时，桥会在重新抓到的那一刻补上，不必等 React。
      // 注意这里用**已生效**的档位（不是拖动中的草稿）—— 收起态显示的是真实档位。
      React.useEffect(function () {
        if (bridgeRef.current === null) return;
        // 2026-11-17：席上档位的**颜色也跟随拖动** ✓（用户「一起跟吧」）——
        // 原来按已生效档位（避免颜色跳），现在和文字保持一致 ✓。
        bridgeRef.current.setSeatColor(valueColorFor(shownPct, shownLevel));
      }, [levelCount, shownPct, shownLevel]);

      // 对话栏彩条 ✓：开关来自设置（composerBar ✓），颜色跟随当前档位 ✓
      React.useEffect(function () {
        if (bridgeRef.current === null) return;
        var on = readSettings().composerBar !== false;
        // off 档 valueColorFor 返回 ""（官方语义"灰 = 不写色"）→ 彩环也不显示 ✓
        // 彩环强度直接来自 energy ✓（不再看档位色 ✓：和滑条那一圈同一套逻辑 ✓）
        bridgeRef.current.setComposerBar(on ? energyFor(shownPct) : 0);
      }, [shownPct, settingsTick]);
```

</details>

#### 缺口

- 真实识别收益未知
  **影响**：颜色不能替代确认
  **进一步探讨**：比较默认控件和滑条

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 拖动何时写宿主？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

当前函数从待发槽取等级 ID，重新读当前模型与目录、去重后提交；按在途状态合并剩余操作。显式拒绝或异常清乐观显示并提示。它没有改变宿主模型的等级集合。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2104-2146](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/client.js#L2104-L2146)

实际选择参数及预检。

<details>
<summary>查看原文（43行）</summary>

```text
      function flush() {
        var pending = commitRef.current;
        if (pending.timer !== null) {
          clearTimeout(pending.timer);
          pending.timer = null;
        }
        var levelId = pending.queued;
        pending.queued = null;
        if (pending.safetyTimer !== null) { clearTimeout(pending.safetyTimer); pending.safetyTimer = null; }
        tracePush({ k: "flush", id: levelId });
        if (levelId === null || levelId === undefined || access === null) return;

        var snapshot = currentState();
        var current = snapshot && snapshot.current;
        if (!current || typeof current.provider !== "string" || typeof current.model !== "string") {
          setError("模型目录尚未就绪，无法写入档位");
          return;
        }
        // 发送前再判一次：可能宿主已经把这个档位写好了（去重的第二道闸）。
        if (effectiveEffortId(snapshot) === levelId) { tracePush({ k: "flush-skip", id: levelId, why: "dedupe" }); return; }

        var directory = access.directory();
        if (directory === null || typeof directory.select !== "function") {
          setError("模型目录不可用，档位未写入");
          return;
        }

        pending.inFlight = true;
        optimisticIdRef.current = levelId;
        setOptimistic({ id: levelId });
        setError(null);
        setBusy(true);

        var result;
        try {
          result = directory.select({
            provider: current.provider,
            model: current.model,
            reasoningEffort: levelId,
          });
        } catch (error) {
          result = Promise.reject(error);
        }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:2148-2169](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/client.js#L2148-L2169)

完成与待发。

<details>
<summary>查看原文（22行）</summary>

```text
        Promise.resolve(result).then(
          function (outcome) {
            pending.inFlight = false;
            tracePush({ k: outcome && outcome.ok === false ? "commit-fail" : "commit-ok" });
            if (outcome && outcome.ok === false) {
              optimisticIdRef.current = null;
              setOptimistic(null);
              setError(errorText(outcome.error));
            }
          },
          function (error) {
            pending.inFlight = false;
            optimisticIdRef.current = null;
            setOptimistic(null);
            setError(errorText(error));
          },
        ).then(function () {
          setBusy(false);
          // 在途合并：拖动期间攒下的最新值在这里补发。
          tracePush({ k: "commit-settle", inFlight: pending.inFlight, queued: pending.queued });
          if (pending.queued !== null) flush();
        });
```

</details>

#### 缺口

- 宿主实际切档未验证
  **影响**：要读回菜单
  **进一步探讨**：在同会话测试两个档位

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 切换模型或会话时怎么确认？

**研究主题**：缺陷与关键质疑

#### 完整回答

队列仍仅保存档位 ID，提交取当时目录模型。改模型或会话期间不能证明排队选择总绑定旧目标。组件卸载明确清降频和待发，未见撤回已发请求。乐观显示超时可回退并出现提示，宿主最终值仍需核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2070-2098](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/client.js#L2070-L2098)

超时和卸载。

<details>
<summary>查看原文（29行）</summary>

```text
      // 宿主追上乐观值 → 撤掉乐观态（此后以真实目录为准）。
      React.useEffect(function () {
        if (optimisticId !== null && effectiveId === optimisticId) setOptimistic(null);
      }, [effectiveId, optimisticId]);

      // 超时兜底：宿主迟迟不回报就回滚并说明，不继续假装已生效。
      React.useEffect(function () {
        if (optimisticId === null) return undefined;
        var handle = setTimeout(function () {
          if (optimisticIdRef.current === optimisticId) {
            optimisticIdRef.current = null;
            setOptimistic(null);
            setError("档位切换超时，宿主未回报结果（已回滚显示）");
          }
        }, COMMIT_DEADLINE_MS);
        return function () { clearTimeout(handle); };
      }, [optimisticId]);

      // 组件卸载：清掉降频定时器（否则会在卸载后写一次宿主）。
      React.useEffect(function () {
        return function () {
          var pending = commitRef.current;
          if (pending.timer !== null) {
            clearTimeout(pending.timer);
            pending.timer = null;
          }
          pending.queued = null;
        };
      }, []);
```

</details>

**依据 2 · 源码核查**：[lib/client.js:2110-2143](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/client.js#L2110-L2143)

未绑定模型身份的档位。

<details>
<summary>查看原文（34行）</summary>

```text
        var levelId = pending.queued;
        pending.queued = null;
        if (pending.safetyTimer !== null) { clearTimeout(pending.safetyTimer); pending.safetyTimer = null; }
        tracePush({ k: "flush", id: levelId });
        if (levelId === null || levelId === undefined || access === null) return;

        var snapshot = currentState();
        var current = snapshot && snapshot.current;
        if (!current || typeof current.provider !== "string" || typeof current.model !== "string") {
          setError("模型目录尚未就绪，无法写入档位");
          return;
        }
        // 发送前再判一次：可能宿主已经把这个档位写好了（去重的第二道闸）。
        if (effectiveEffortId(snapshot) === levelId) { tracePush({ k: "flush-skip", id: levelId, why: "dedupe" }); return; }

        var directory = access.directory();
        if (directory === null || typeof directory.select !== "function") {
          setError("模型目录不可用，档位未写入");
          return;
        }

        pending.inFlight = true;
        optimisticIdRef.current = levelId;
        setOptimistic({ id: levelId });
        setError(null);
        setBusy(true);

        var result;
        try {
          result = directory.select({
            provider: current.provider,
            model: current.model,
            reasoningEffort: levelId,
          });
```

</details>

#### 缺口

- 同名等级与宿主接受未运行
  **影响**：可能误应用或给错觉
  **进一步探讨**：用隔离会话核对宿主事实

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么条件下值得留用？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

需有 Web 槽、模型目录和兼容 Node。先用无敏会话对比键盘或拖动与官方菜单，记录错误档位与延迟。若宿主不匹配，移除测试配置只用官方菜单。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:47-57](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/package.json#L47-L57)

声明的依赖及 Web。

<details>
<summary>查看原文（11行）</summary>

```text
  "engines": {
    "node": ">=22"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:24-40](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/index.js#L24-L40)

静态产物诊断。

<details>
<summary>查看原文（17行）</summary>

```text
 * 静态核对客户端产物：只读文件、查关键标志，**不执行**产物。
 * 任何问题只告警，绝不阻断启动（这份产物坏了，坏的也只是那一块控件）。
 */
function auditClientBundle(log) {
  try {
    const bundle = readFileSync(fileURLToPath(new URL("./client.js", import.meta.url)), "utf8");
    const problems = [];
    if (!bundle.includes(`id: "${PACKAGE_ID}"`) && !bundle.includes(`id:"${PACKAGE_ID}"`)) problems.push("bundle id 不匹配");
    if (!bundle.includes("__ModuleLoader__.load")) problems.push("不是模块加载器 bundle");
    if (!bundle.includes("return module.exports")) problems.push("工厂没有交出 exports");
    if (!bundle.includes("conversation.input.right")) problems.push("没有声明目标插槽");
    if (!/exports\.apply\s*=/.test(bundle)) problems.push("没有导出 apply");
    if (problems.length > 0) {
      log(`客户端产物 lib/client.js 检查未通过（界面可能不会出现滑条）：${problems.join("；")}`);
      return;
    }
    log(`客户端产物 lib/client.js 就绪（${Buffer.byteLength(bundle, "utf8")} 字节，静态检查通过）`);
```

</details>

**依据 3 · 源码核查**：[lib/client.js:2680-2705](https://github.com/Microqian2th/dsh-codex-effort-slider/blob/d74208b55619c5a34fe31297c276732eef3a47a9/lib/client.js#L2680-L2705)

节点身份变更刷新缓存。

<details>
<summary>查看原文（26行）</summary>

```text
      React.useEffect(function () {
        var rate = speedFor(shownPct);
        // 组件里没有 doc 变量 ✓ —— 用轨道节点的 ownerDocument ✓（回退到全局 document ✓）
        var track = trackRef.current;
        var dom = (track && track.ownerDocument) || (typeof document !== "undefined" ? document : null);
        if (!dom) return;
        var nodes = dom.querySelectorAll(".ces-inline .ces-star");
        if (!nodes || nodes.length === 0) return;
        var cache = starRateCacheRef.current;
        var stale = !cache || cache.length !== nodes.length;
        if (!stale) {
          for (var c = 0; c < cache.length; c += 1) {
            var entry = cache[c];
            if (!entry || entry.el !== nodes[c]) { stale = true; break; }
            if (typeof entry.el.isConnected === "boolean" && entry.el.isConnected === false) { stale = true; break; }
            // 新节点刚挂上时 getAnimations() 可能还是空 ✓ → 下帧自愈重建 ✓（否则永远停在 1× ✓）
            if (!entry.anims) { stale = true; break; }
          }
        }
        if (stale) {
          cache = [];
          for (var n = 0; n < nodes.length; n += 1) {
            var el = nodes[n];
            var list = el && typeof el.getAnimations === "function" ? el.getAnimations() : [];
            cache.push({ el: el, anims: list.length > 0 ? list : null });
          }
```

</details>

#### 缺口

- 实际拖动与回滚兼容待测
  **影响**：有限试用
  **进一步探讨**：比较真实宿主中精确选择

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
