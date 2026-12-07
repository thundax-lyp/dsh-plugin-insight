# Better Panel

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4f798ff](https://github.com/Bai-2008/dsh-better-panel/tree/4f798ffcecf17d52cd15aaa617124c21b9784c12)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Bai-2008/dsh-better-panel)
<!-- END META -->

> **功能**：Cordis Host 载入并审查客户端产物；Web 客户端在输入区和浮层挂载模型选择及档位控件。

> **亮点**：相对原生菜单逐步选择，自建浮层让用户在同一界面反复比较多个模型和档位。[Q01](#research-q01)

> **主要限制**：Web 使用官方模型席并准备输入右侧退路。[Q02](#research-q02)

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
  - [Q01 · 更换模型与拖档位的重复操作怎样验收？](#detail-section-11)
  - [Q02 · 官方插槽契约和会话标识差异会导致什么？](#detail-section-12)
  - [Q03 · 把模型和档位放在一处，是否真少操作？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：日常在一个项目的多个 DSH 会话反复选模型和推理档位的用户。

使用 DSH 原生模型菜单和命令，切换后检查普通输入区的模型与档位。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 模型和档位操作 | 依赖模型目录、会话与槽位 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis Host 载入并审查客户端产物；Web 客户端在输入区和浮层挂载模型选择及档位控件。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 使用 DSH 原生模型菜单和命令，切换后检查普通输入区的模型与档位。 | 确认原状态 |
| 检查代表路径 | 经常调整模型档位的 DSH 用户可先用两个临时会话测试。 | 档位提交去抖。 |
| 对照和恢复 | 用键盘与指针两组同时核对写入、按键退避和拖动结算。 | 未证统一面板可用于常规会话或替代原生入口。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 DSH 和双会话目录 | 核对槽位和档位 | 耗时未测 |
| 持续 | 版本和焦点路径兼容 | 复核新模型 | 误选率未知 |
| 恢复 | 停用临时插件及原生命令 | 确认目标会话 | 恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 相对原生菜单逐步选择，自建浮层让用户在同一界面反复比较多个模型和档位。 | 未证统一面板可用于常规会话或替代原生入口。 |
| 假设目标 | 未验证假设：频繁切模型与档位时统一面板可减少点击和误选。 | 首次安装耗时、真实会话写入失败率、更新成本未知。 |

> **思考**：Web 使用官方模型席并准备输入右侧退路。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：相对原生菜单逐步选择，自建浮层让用户在同一界面反复比较多个模型和档位。[Q01](#research-q01)

主包和浮层独立检查。 Web 使用官方模型席并准备输入右侧退路。

<a id="detail-section-5"></a>

### 1.4 主要限制

Web 使用官方模型席并准备输入右侧退路。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

经常调整模型档位的 DSH 用户可先用两个临时会话测试。对比原生菜单，一处可观察模型和档位。出现额外改动或会话不符时关闭插件并回原生命令。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、lib/client.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host 与发布客户端源码，不运行模型、Desktop 和原生菜单。
- 下一步：用键盘与指针两组同时核对写入、按键退避和拖动结算。

**分析版本**

- **仓库**：[Bai-2008/dsh-better-panel](https://github.com/Bai-2008/dsh-better-panel)
- **版本号**：2.0.0（[固定提交 4f798ff](https://github.com/Bai-2008/dsh-better-panel/tree/4f798ffcecf17d52cd15aaa617124c21b9784c12)）
- **版本日期**：2026-10-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：频繁切模型与档位时统一面板可减少点击和误选。[Q03](#research-q03)

用键盘与指针两组同时核对写入、按键退避和拖动结算。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 1508 | — | — | 20775 |
| .js | source | 4 | 6731 | 4343 | 2060 | — |
| .mjs | source | 1 | 587 | 477 | 79 | — |
| .mjs | test | 2 | 4854 | 3711 | 811 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Bai-2008/dsh-better-panel/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Bai-2008/dsh-better-panel/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Bai-2008/dsh-better-panel/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：频繁调整模型档位时，如何确认当前会话提交正确值，面板不可用又如何退到原入口？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 更换模型与拖档位的重复操作怎样验收？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

相对原生菜单逐步选择，自建浮层让用户在同一界面反复比较多个模型和档位。用两个合成会话的不同默认档位核对只影响目标会话，拖动覆盖连续输入和确认落地，避免把颜色或视觉位置当成真实宿主值。固定客户端有移动去抖与一次最终提交。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/cordis.patch.yml#L1-L3)

真实挂载 Host 行。

```text
- insert:
    - id: better-panel
      name: dsh-better-panel
```

**依据 2 · 源码核查**：[lib/index.js:77-96](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/index.js#L77-L96)

Host 仅审出客户端包，功能在实际 Web 入口。

<details>
<summary>查看原文（20行）</summary>

```text
/**
 * @param ctx 宿主 cordis 上下文（本插件不使用它的任何能力）
 */
export function apply(ctx) {
  try {
    const candidate = ctx?.logger;
    const sink = typeof candidate === "function" ? candidate(PACKAGE_ID) : candidate;
    const log = (message) => {
      try {
        if (sink && typeof sink.info === "function") sink.info(`[${PACKAGE_ID}] ${message}`);
        else console.info(`[${PACKAGE_ID}] ${message}`);
      } catch {
        /* 连日志都不能抛 */
      }
    };
    auditClientBundle(log);
  } catch {
    /* 审计本身失败也必须让 apply 静默成功 */
  }
}
```

</details>

**依据 3 · 源码核查**：[lib/client.js:2773-2799](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/client.js#L2773-L2799)

真实客户端选择注册路径。

<details>
<summary>查看原文（27行）</summary>

```text
    function apply(ctx) {
      installStyles();
      if (ENABLE_OFFICIAL_MENU_SLIDER) {
        try {
          ctx.slots.inject(SLOT_NAME, function () {
            return ctx.slots.register(
              {
                name: SLOT_NAME,
                id: ENTRY_ID,
                order: ENTRY_ORDER,
                label: function () { return "Reasoning effort"; },
                // ⚠️ 用私有键名当"第二候选"，**不要**返回 `{sessionId}` —— 那会盖掉 kit 里正确的会话 id
                //（1.3.6 的真机事故：`binding.key` 与 kit 的 `sessionId` 不是同一个值时，目录永久解析不出来）。
                inject: function (sessionId) { return { __sessionKey: sessionId }; },
              },
              function SlotComponent(props) {
                return React.createElement(CodexEffortSlider, Object.assign({}, props, { __ctx: ctx }));
              },
            );
          });
        } catch (error) {
          // 注册失败只意味着这块控件不出现，绝不能连累宿主输入区。
          try { console.error("[" + PACKAGE_ID + "] 插槽注册失败，控件不会出现：", error); } catch (e) { /* 忽略 */ }
        }
        return;
      }
      registerPicker(ctx);
```

</details>

**依据 4 · 源码核查**：[lib/client.js:2850-2867](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/client.js#L2850-L2867)

在 overlay 注入模型选择面板。

<details>
<summary>查看原文（18行）</summary>

```text
      try {
        ctx.slots.inject(PICKER_PANEL_SLOT, function () {
          return ctx.slots.register(
            {
              name: PICKER_PANEL_SLOT,
              id: PICKER_PANEL_ID,
              order: PICKER_PANEL_ORDER,
              label: function () { return "Model picker panel"; },
              // 同上：私有键名（第二候选），绝不盖掉 kit 的 `sessionId`
              inject: function (sessionId) { return { __sessionKey: sessionId }; },
            },
            function SurfaceEntry(innerProps) {
              return React.createElement(PickerSurfaceSlot, Object.assign({}, innerProps, { __ctx: ctx }));
            },
          );
        });
      } catch (error) {
        try { console.error("[" + PACKAGE_ID + "] 浮层面板注册失败，自建面板不会出现：", error); } catch (e) { /* 忽略 */ }
```

</details>

**依据 5 · 源码核查**：[lib/client.js:2234-2251](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/client.js#L2234-L2251)

档位提交去抖。

<details>
<summary>查看原文（18行）</summary>

```text
      function requestCommit(levelId, immediate) {
        if (levelId === null || levelId === undefined) return;
        var pending = commitRef.current;
        var snapshot = currentState();
        if (effectiveEffortId(snapshot) === levelId && pending.queued === null && !pending.inFlight) return;
        pending.queued = levelId;
        if (pending.inFlight) return;
        if (immediate === true) {
          flush();
          return;
        }
        // 去抖：每次请求都重置计时器 —— 指针还在动就永远不落地（见 COMMIT_SETTLE_MS）。
        if (pending.timer !== null) clearTimeout(pending.timer);
        pending.timer = setTimeout(function () {
          pending.timer = null;
          flush();
        }, COMMIT_SETTLE_MS);
      }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 官方插槽契约和会话标识差异会导致什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

Web 使用官方模型席并准备输入右侧退路。浮层 chunk 缺失和主包缺失分别报警；插槽缺失、注册错误曾要求处理，并且绑定 key 作为第二候选，保留 kit 的 sessionId。Host 自身只做静态产物审查，成功不证明实际渲染。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:34-74](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/index.js#L34-L74)

主包和浮层独立检查。

<details>
<summary>查看原文（41行）</summary>

```text
function auditClientBundle(log) {
  const read = (name) => readFileSync(fileURLToPath(new URL(name, import.meta.url)), "utf8");

  try {
    const bundle = read("./client.js");
    const problems = [];
    if (!bundle.includes(`id: "${PACKAGE_ID}"`) && !bundle.includes(`id:"${PACKAGE_ID}"`)) problems.push("bundle id 不匹配");
    if (!bundle.includes("__ModuleLoader__.load")) problems.push("不是模块加载器 bundle");
    if (!bundle.includes("return module.exports")) problems.push("工厂没有交出 exports");
    if (!bundle.includes("conversation.input.right")) problems.push("没有声明目标插槽");
    if (!bundle.includes("conversation.input.overlay")) problems.push("没有声明自建浮层的插槽");
    if (!/exports\.apply\s*=/.test(bundle)) problems.push("没有导出 apply");
    if (problems.length > 0) {
      log(`客户端产物 lib/client.js 检查未通过（界面可能不会出现滑条）：${problems.join("；")}`);
      return;
    }
    log(`客户端产物 lib/client.js 就绪（${Buffer.byteLength(bundle, "utf8")} 字节，静态检查通过）`);
  } catch (error) {
    log(`客户端产物 lib/client.js 不可读（界面不会出现滑条）：${String(error)}`);
    return;
  }

  try {
    const picker = read("./client.picker.js");
    const problems = [];
    // chunk 是 `npm run build` 从 .src.js 生成的**自注册**产物（不再是 ESM）：
    // 宿主 serve 时不会替它包壳，所以它必须自己调 __ModuleLoader__.load 注册。
    if (!picker.includes("__ModuleLoader__.load")) problems.push("没有自注册（不是可用的包内 chunk）");
    if (!picker.includes('chunk: "client.picker.js"')) problems.push("注册时没带 chunk 文件名");
    if (!picker.includes("createPickerTrigger")) problems.push("没有导出 createPickerTrigger");
    if (!picker.includes("createPickerSurface")) problems.push("没有导出 createPickerSurface");
    if (!picker.includes("pickerStore")) problems.push("没有模块级 pickerStore（两条插槽共享开合状态）");
    if (!picker.includes("data-slot")) problems.push("没有双页 carousel 的舞台");
    if (problems.length > 0) {
      log(`自建浮层 lib/client.picker.js 检查未通过（自建面板不会出现，官方菜单那条路不受影响）：${problems.join("；")}`);
      return;
    }
    log(`自建浮层 lib/client.picker.js 就绪（${Buffer.byteLength(picker, "utf8")} 字节，静态检查通过）`);
  } catch (error) {
    log(`自建浮层 lib/client.picker.js 不可读（自建面板不会出现，官方菜单那条路不受影响）：${String(error)}`);
  }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:2878-2902](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/client.js#L2878-L2902)

先注册模型席，失败可并排挂载。

<details>
<summary>查看原文（25行）</summary>

```text
    function claimModelSeat(ctx) {
      if (triggerPlacement.claimed) return true;
      var handle = registerTrigger(ctx, PICKER_TRIGGER_SLOT, { priority: PICKER_TRIGGER_PRIORITY });
      if (handle === null) return false;
      triggerPlacement.claimed = true;
      triggerPlacement.modelDispose = handle;
      if (triggerPlacement.fallbackDispose !== null) {
        disposeHandle(triggerPlacement.fallbackDispose);
        triggerPlacement.fallbackDispose = null;
      }
      return true;
    }

    /** 退路：注册到 `conversation.input.right`（与官方那颗席按钮**并排**，不遮蔽任何东西）。 */
    function registerTriggerFallback(ctx) {
      if (triggerPlacement.claimed || triggerPlacement.fallbackDispose !== null) return;
      try {
        ctx.slots.inject(PICKER_TRIGGER_FALLBACK_SLOT, function () {
          if (triggerPlacement.claimed || triggerPlacement.fallbackDispose !== null) return;
          var handle = registerTrigger(ctx, PICKER_TRIGGER_FALLBACK_SLOT, { order: PICKER_TRIGGER_ORDER });
          if (handle !== null) triggerPlacement.fallbackDispose = handle;
        });
      } catch (error) {
        try { console.error("[" + PACKAGE_ID + "] 触发器注册失败，自建面板入口不会出现：", error); } catch (e) { /* 忽略 */ }
      }
```

</details>

**依据 3 · 源码核查**：[lib/client.js:2914-2924](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/client.js#L2914-L2924)

注入候选保留真正会话 ID。

<details>
<summary>查看原文（11行）</summary>

```text
            label: function () { return "Model picker trigger"; },
            /*
             * ⚠️ **不要把会话 id 直接叫 `sessionId` 返回**（1.3.6 的真机事故）：
             * 渲染器拼 props 的顺序是 `{...标准 kit, ...inject 的返回, …}`，返回 `{sessionId}`
             * 等于用 `binding.key` **盖掉** kit 里那个正确的会话 id。一旦两者不是同一个值
             * （真机上就发生了），`directoryFor()` 会抛 "resolved no scope / no binding"，
             * 界面永久停在"会话目录未就绪"，而官方 `/model` 一切正常 —— 极难查。
             * 所以换私有键名当**第二候选**，让 kit 的值活下来（见 `usePickerAccess`）。
             */
            inject: function (sessionId) { return { __sessionKey: sessionId }; },
          },
```

</details>

#### 缺口

- 实际桌面版本的插槽时序和不同 session ID 未运行。
  **影响**：控件可见不能证明修改落在当前会话或已恢复原入口。
  **进一步探讨**：在两个测试会话和临时缺 chunk 条件下核对写入与退路。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 把模型和档位放在一处，是否真少操作？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：频繁切模型与档位时统一面板可减少点击和误选。首次需要目标 Desktop 与两份合成模型目录；持续版本变化与无障碍检查；失败使用原生命令或移除测试插件并重启。测操作数、错写数、恢复时间，均未实测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2234-2251](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/lib/client.js#L2234-L2251)

去抖减少连续修改提交。

<details>
<summary>查看原文（18行）</summary>

```text
      function requestCommit(levelId, immediate) {
        if (levelId === null || levelId === undefined) return;
        var pending = commitRef.current;
        var snapshot = currentState();
        if (effectiveEffortId(snapshot) === levelId && pending.queued === null && !pending.inFlight) return;
        pending.queued = levelId;
        if (pending.inFlight) return;
        if (immediate === true) {
          flush();
          return;
        }
        // 去抖：每次请求都重置计时器 —— 指针还在动就永远不落地（见 COMMIT_SETTLE_MS）。
        if (pending.timer !== null) clearTimeout(pending.timer);
        pending.timer = setTimeout(function () {
          pending.timer = null;
          flush();
        }, COMMIT_SETTLE_MS);
      }
```

</details>

**依据 2 · 作者声明**：[README.md:213-227](https://github.com/Bai-2008/dsh-better-panel/blob/4f798ffcecf17d52cd15aaa617124c21b9784c12/README.md#L213-L227)

作者列原生退路和语义锚点限制。

<details>
<summary>查看原文（15行）</summary>

```text
## 已知限制

- **需要重启 DSH Desktop 才生效**（客户端 bundle 在启动时注入）。
- **官方模型菜单没有入口了**：那颗席按钮是官方菜单（模型列表 / 档位列表 / 键盘导航 / aria）的唯一入口，
  被接管之后就打不开了。切模型仍有两条路 —— 本插件的面板，以及官方的 **`/model` 命令**。
  想回退成"官方菜单 + 里面长滑条"，把 `ENABLE_OFFICIAL_MENU_SLIDER` 改成 `true`。
- **依赖官方语义锚点**（`aria-haspopup` / `aria-expanded` / `aria-controls` / `role`，不依赖哈希 class）。
  官方若改成非 `menuitem` 结构或不再用 `data-composer-card`，插件**静默退回"什么都不做"**（fail-open）。
- **模型列表与档位来自宿主目录**：目录没列到的模型，面板里也就看不到；徽标的"几档"同样以目录为准
  （目录还没列到、又不在本地兜底清单里时，宁可不显示徽标）。
- **模型列表的"新 → 旧"是启发式的**：宿主目录不带发布日期，顺序由 id / 显示名里的版本号与日期算出；
  名字里完全看不出新旧的模型一律沉底并保持宿主原顺序。只排自建面板那一屏（官方菜单里的顺序不动）。
- **8 档模型只有末档满能量**这条观感与参考实现不同：本插件是连续曲线（8 档 `Max` = 11/14），
  见 [MODIFICATIONS.md](MODIFICATIONS.md) 第七节第 4 条，是有意取舍。
- 老路 A（`ENABLE_OFFICIAL_MENU_SLIDER = true`）会给官方那一行加高约 20px + 滑条 28px，
```

</details>

#### 缺口

- 首次安装耗时、真实会话写入失败率、更新成本未知。
  **影响**：未证统一面板可用于常规会话或替代原生入口。
  **进一步探讨**：用键盘与指针两组同时核对写入、按键退避和拖动结算。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
