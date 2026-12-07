# Factory Provider

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f64f7f7](https://github.com/Dalizi2026/dsh-factory-provider/tree/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Dalizi2026/dsh-factory-provider)
<!-- END META -->

> **功能**：将已有授权的 Factory 模型接入 DSH，提供模型选择、用量和压缩配置。

> **亮点**：给现有宿主提供模型入口、格式适配和分离的资源清理。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：目标宿主、模型授权、上游计量和真实卸载都要分别核对。[Q02](#research-q02)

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
  - [Q01 · 已有权限的模型如何进 DSH？](#detail-section-11)
  - [Q02 · 长工具参数和卸载如何处理？](#detail-section-12)
  - [Q03 · 如何验证单一授权模型值得保留？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 Factory 权限的用户可从 DSH 选择自己能用的模型。[Q01](#research-q01)

独立打开官方客户端处理同一个获准任务。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 模型选择 | 提供宿主入口 | 合法模型权限 |
| 流适配 | 拆分再组工具参数 | 遇不完整报错 |
| 清理 | 卸载自有路由与配置 | 需回读 settings |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH Web 和设置 | 是 | 装配网关与目录 | 功能受限 |
| 已有账号权限 | 是 | 使用外部模型 | 无法调用 |

| 阶段 | 操作 | 判据 |
| --- | --- | --- |
| 选择 | 核对单模型 | 已授权可见 |
| 运行 | 验证相同短任务 | 账单、结果可查 |
| 退出 | 停用并确认 | 原入口可用 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 初次 | 包与宿主 | 版本对照 | 耗时未测 |
| 持续 | 真实上游计量 | 复核模型 | 成本未测 |
| 退出 | 官方客户端 | 查配置 | 实际恢复未知 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 注册 | 网关与目录 | 真实授权 |
| 长参数 | 缓存并验证完整 | 运行效果 |
| 回退 | 清理逻辑 | 配置真正移除 |

> **思考**：目标宿主、模型授权、上游计量和真实卸载都要分别核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：给现有宿主提供模型入口、格式适配和分离的资源清理。[Q01](#research-q01) [Q02](#research-q02)

分开挂载、上游请求、流式组装和配置清理。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

目标宿主、模型授权、上游计量和真实卸载都要分别核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

检查同一个真实授权和简单输出，再决定是否保留宿主入口。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态核对定版进入、组装和清理路径，未请求外部账号。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/google-arguments.js、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的 gateway、provider 与流处理。
- 下一步：静态核查入参与状态和作者范围，未运行。

**分析版本**

- **仓库**：[Dalizi2026/dsh-factory-provider](https://github.com/Dalizi2026/dsh-factory-provider)
- **版本号**：1.4.2（[固定提交 f64f7f7](https://github.com/Dalizi2026/dsh-factory-provider/tree/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf)）
- **版本日期**：2026-11-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

已授权任务若能保持结果和账单一致，内嵌选择可减少切换；若出错或维护抵消则否决。[Q03](#research-q03)

静态核查入参与状态和作者范围，未运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 569 | — | — | 12063 |
| .js | source | 25 | 7713 | 6464 | 975 | — |
| .mjs | test | 19 | 5849 | 5251 | 321 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Dalizi2026/dsh-factory-provider/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Dalizi2026/dsh-factory-provider/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Dalizi2026/dsh-factory-provider/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查已有授权的 Factory 模型如何交付给 DSH，错误、长工具参数和停用如何收束？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有权限的模型如何进 DSH？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已经有 Factory 模型权限的 DSH 使用者可从宿主选择当前账号允许的模型。Cordis 挂载本机插件；应用负责注册网关路由，并用 llm-pi-ai 的 settings 接口同步自己拥有的 provider 条目。宿主没有网关或设置服务时，这部分接线会缺失。相对手动切换官方客户端，集成增加宿主选择和可见配置，不能据目录推断账号权限。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:18-25](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/cordis.patch.yml#L18-L25)

实际 bundle 装配

```text
- insert:
    - id: dsh-factory-provider
      name: dsh-factory-provider
      config:
        enabled: true
        routes:
          - generic
          - anthropic
```

**依据 2 · 源码核查**：[lib/index.js:283-308](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/lib/index.js#L283-L308)

按所有权写和移除 provider

<details>
<summary>查看原文（26行）</summary>

```text
/** Reconcile the owned provider profiles: write/refresh the enabled ones,
 * remove ours that are no longer wanted. Revision-fenced with one retry.
 * Returns a diagnostic record for the status route. */
async function reconcileProviders(settings, desired, log) {
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const current = readProviders(settings);
    if (current === undefined) {
      log?.warn("dsh-factory-provider: llm-pi-ai settings namespace not found — providers not written");
      return { reconcile: "no-namespace" };
    }
    const ops = [];
    for (const [key, entry] of desired) {
      const existing = current.providers[key];
      if (JSON.stringify(existing) !== JSON.stringify(entry)) {
        ops.push({ op: "set", path: ["providers", key], value: entry });
      }
    }
    for (const [key, entry] of Object.entries(current.providers)) {
      if (desired.has(key)) continue;
      if (OWNED_BASE_RE.test(String(entry?.baseURL ?? ""))) {
        ops.push({ op: "unset", path: ["providers", key] });
      }
    }
    if (ops.length === 0) return { reconcile: "clean", wrote: 0 };
    // Journal what the plugin saw against what it is about to write. Without
    // this, "the write succeeded but the model list never changed" is
```

</details>

**依据 3 · 源码核查**：[lib/index.js:490-509](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/lib/index.js#L490-L509)

缺 webServer 时停止并实际注册

<details>
<summary>查看原文（20行）</summary>

```text

  ctx.inject(["webServer", "settings"], (sctx) => {
    const webServer = sctx.webServer;
    const settings = sctx.settings;
    const port = webServer?.port;
    if (!webServer || port === undefined) {
      log?.warn("dsh-factory-provider: webServer/port unavailable — gateway and providers not registered");
      return () => {};
    }

    // Every registration this half makes goes through here. Registering one at
    // a time keeps partial progress, and collecting the disposers in one list
    // means unload releases everything: the two route groups used to share a
    // single variable, so the second assignment silently dropped the first
    // group's disposers.
    const disposers = [];
    const registerRoute = (route) => {
      try {
        const dispose = webServer.register(route);
        if (typeof dispose === "function") disposers.push(dispose);
```

</details>

#### 缺口

- 同版 DSH 真实装配和模型权限未独立验证。
  **影响**：无法保证任一模型列表均有效。
  **进一步探讨**：仅在合法账号中核对一种普通文本模型。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 长工具参数和卸载如何处理？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

Gemini 流中不完整的参数由状态容器累计，完成后才交付工具调用，遇到终止仍有挂起项则报错。插件卸载记录各条路由的 disposer，单条失败不会挡余下清理，已写入的自有 provider 另需 settings 成功移除。作者报告 rc.3 和 rc.5 的回归结果，明确没有付费推理；真实宿主终端与账单都需按环境核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/google-arguments.js:145-170](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/lib/google-arguments.js#L145-L170)

完整参数才释放且拒绝不完整终态

<details>
<summary>查看原文（26行）</summary>

```text
        if (!state) {
          state = { args: Object.create(null), part: {}, name: call.name, id: call.id, strings: new Set(), size: 0 };
          pending.set(key, state);
        } else {
          if ((call.name && state.name && call.name !== state.name) || (call.id && state.id && call.id !== state.id)) throw invalid();
          state.name ??= call.name; state.id ??= call.id;
        }
        for (const [name, value] of Object.entries(part)) if (name !== 'functionCall') setOwn(state.part, name, value);
        if (call.partialArgs !== undefined && !Array.isArray(call.partialArgs)) throw invalid();
        for (const fragment of call.partialArgs ?? []) applyArgument(state, fragment);
        if (call.willContinue !== true) {
          if (!state.name || state.strings.size) throw invalid();
          output.push({ ...state.part, functionCall: { name: state.name,
            ...(state.id === undefined ? {} : { id: state.id }), args: state.args } });
          pending.delete(key);
        }
      }
      if (candidate.finishReason && pending.has(key)) throw invalid();
      // Empty text is a real SDK event with no visible content. It preserves
      // stream activity during a long call; SSE comments alone do not reset
      // pi-ai's event watchdog. Never expose an unfinished functionCall.
      candidate.content.parts = output.length ? output : [{ text: '' }];
    }
    return frame;
  }
  return { accept, finish() { if (pending.size) throw invalid(); } };
```

</details>

**依据 2 · 源码核查**：[lib/index.js:517-542](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/lib/index.js#L517-L542)

路由及自有配置清理

<details>
<summary>查看原文（26行）</summary>

```text
    // Unload runs this after the routes are gone. A failing settings write must
    // not turn the disposer into a throwing one, and the reason has to be
    // visible rather than swallowed.
    const cleanupProviders = () => {
      try {
        void outsideSettingsTransaction(sctx, () => removeOwnedProviders(settings, log));
      } catch (error) {
        log?.warn(
          `dsh-factory-provider: provider cleanup failed: ${error instanceof Error ? error.message : String(error)}`,
        );
      }
    };

    const disposeRoutes = () => {
      // Idempotent, and one throwing disposer must not strand the rest.
      for (const dispose of disposers.splice(0)) {
        try {
          dispose();
        } catch (error) {
          log?.warn(`dsh-factory-provider: route dispose failed: ${error instanceof Error ? error.message : String(error)}`);
        }
      }
    };

    // Gateway routes (status stays available even when disabled, for diagnostics).
    for (const route of gateway.routes) registerRoute(route);
```

</details>

**依据 3 · 作者声明**：[README.md:11-19](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/README.md#L11-L19)

作者兼容试验与未跑付费声明

```text
## 1.4.2：验证 DSH 0.2.1-rc.5

比对官方 rc.5 与 rc.3 的实际运行包，插件使用的 SettingsForms、ConfigEditor、HMR、pi-ai 适配器和压缩接口实现一致，无需改写转发协议。扩展完整 Web profile 回归，检查图片与请求元数据适配在首次加载、重新启用和重启后确实挂接，避免仅凭模型目录出现就判定成功。

rc.5 和 rc.3 各 **330 项通过、0 失败、0 跳过**，包含配置实际保存、模型注册、多图、摘要、413 恢复、工具回传、流取消及同模型上游轮换。模型参数、缓存策略与用户设置保持原样，未执行真实付费推理请求。详见 [rc.5 兼容验证说明](docs/DSH-0.2.1-rc.5-compatibility.md)。

Argon 声明了工具时默认开启参数流式传输；插件收齐参数后才输出一次完整工具调用，保留签名、调用 ID 和用量。分段进度会传给宿主空闲计时器，真正无数据时仍正常超时。显式关闭参数流式传输时保留用户选择；其他模型不自动开启。详见 [Argon 修复说明](docs/Gemini-Argon-streaming-fix.md)。

本机已从旧插件升级至 1.4.2，重启后网关显示 `applied`，图片与请求元数据适配正常挂接。设置页保存及恢复通过，原有模型选择、压缩设置和账号文件保持一致；额度和 Token 统计页面正常加载。最终安装包另通过 43 项宿主回归。本轮没有调用付费模型。
```

#### 缺口

- 实际长工具流、清理失败及新宿主的复现情况。
  **影响**：大输入和回退仍有风险。
  **进一步探讨**：用手工合成的无敏感请求验证普通响应与卸载。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验证单一授权模型值得保留？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

只考虑真实得到许可的账号和模型，采用相同简单任务分别走官方客户端和 DSH，记录人工切换、错误、上游计量、停用后的目录以及回到原入口的步骤。假设集中模型选择降低操作成本，但上游账单不变且宿主出错要可解释；若版本、计量或终止无法核查，则保留官方客户端。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:283-308](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/lib/index.js#L283-L308)

可检查变更前后自有目录

<details>
<summary>查看原文（26行）</summary>

```text
/** Reconcile the owned provider profiles: write/refresh the enabled ones,
 * remove ours that are no longer wanted. Revision-fenced with one retry.
 * Returns a diagnostic record for the status route. */
async function reconcileProviders(settings, desired, log) {
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const current = readProviders(settings);
    if (current === undefined) {
      log?.warn("dsh-factory-provider: llm-pi-ai settings namespace not found — providers not written");
      return { reconcile: "no-namespace" };
    }
    const ops = [];
    for (const [key, entry] of desired) {
      const existing = current.providers[key];
      if (JSON.stringify(existing) !== JSON.stringify(entry)) {
        ops.push({ op: "set", path: ["providers", key], value: entry });
      }
    }
    for (const [key, entry] of Object.entries(current.providers)) {
      if (desired.has(key)) continue;
      if (OWNED_BASE_RE.test(String(entry?.baseURL ?? ""))) {
        ops.push({ op: "unset", path: ["providers", key] });
      }
    }
    if (ops.length === 0) return { reconcile: "clean", wrote: 0 };
    // Journal what the plugin saw against what it is about to write. Without
    // this, "the write succeeded but the model list never changed" is
```

</details>

**依据 2 · 源码核查**：[lib/index.js:517-542](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/lib/index.js#L517-L542)

可复核释放的状态

<details>
<summary>查看原文（26行）</summary>

```text
    // Unload runs this after the routes are gone. A failing settings write must
    // not turn the disposer into a throwing one, and the reason has to be
    // visible rather than swallowed.
    const cleanupProviders = () => {
      try {
        void outsideSettingsTransaction(sctx, () => removeOwnedProviders(settings, log));
      } catch (error) {
        log?.warn(
          `dsh-factory-provider: provider cleanup failed: ${error instanceof Error ? error.message : String(error)}`,
        );
      }
    };

    const disposeRoutes = () => {
      // Idempotent, and one throwing disposer must not strand the rest.
      for (const dispose of disposers.splice(0)) {
        try {
          dispose();
        } catch (error) {
          log?.warn(`dsh-factory-provider: route dispose failed: ${error instanceof Error ? error.message : String(error)}`);
        }
      }
    };

    // Gateway routes (status stays available even when disabled, for diagnostics).
    for (const route of gateway.routes) registerRoute(route);
```

</details>

**依据 3 · 作者声明**：[README.md:11-19](https://github.com/Dalizi2026/dsh-factory-provider/blob/f64f7f777b8eeac8e876fb53d7909ef22bc31fcf/README.md#L11-L19)

作者确认兼容范围及计费缺口

```text
## 1.4.2：验证 DSH 0.2.1-rc.5

比对官方 rc.5 与 rc.3 的实际运行包，插件使用的 SettingsForms、ConfigEditor、HMR、pi-ai 适配器和压缩接口实现一致，无需改写转发协议。扩展完整 Web profile 回归，检查图片与请求元数据适配在首次加载、重新启用和重启后确实挂接，避免仅凭模型目录出现就判定成功。

rc.5 和 rc.3 各 **330 项通过、0 失败、0 跳过**，包含配置实际保存、模型注册、多图、摘要、413 恢复、工具回传、流取消及同模型上游轮换。模型参数、缓存策略与用户设置保持原样，未执行真实付费推理请求。详见 [rc.5 兼容验证说明](docs/DSH-0.2.1-rc.5-compatibility.md)。

Argon 声明了工具时默认开启参数流式传输；插件收齐参数后才输出一次完整工具调用，保留签名、调用 ID 和用量。分段进度会传给宿主空闲计时器，真正无数据时仍正常超时。显式关闭参数流式传输时保留用户选择；其他模型不自动开启。详见 [Argon 修复说明](docs/Gemini-Argon-streaming-fix.md)。

本机已从旧插件升级至 1.4.2，重启后网关显示 `applied`，图片与请求元数据适配正常挂接。设置页保存及恢复通过，原有模型选择、压缩设置和账号文件保持一致；额度和 Token 统计页面正常加载。最终安装包另通过 43 项宿主回归。本轮没有调用付费模型。
```

#### 缺口

- 真实使用和成本未对比。
  **影响**：仅可考虑小范围试用。
  **进一步探讨**：从一个已授权模型开始核查实际结果。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
