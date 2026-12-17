# DSH Tauri 桌面桥

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6e00b6a](https://github.com/dsh-tauri/deepseek-harness-desktop/tree/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri)

<!-- BEGIN META -->
[![GitHub ★ 3,718](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C718&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-tauri/deepseek-harness-desktop) [![npm 30d 2,345](https://img.shields.io/static/v1?label=npm+30d&message=2%2C345&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tauri) [![最新发布 2026-08-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tauri)
<!-- END META -->

> **功能**：为 DSH 桌面壳连接原生命令与会话导航，支持侧栏操作和归档后的窗口联动。

> **亮点**：目标可以在会话列表准备好后再打开。独立侧栏还按归档会话与当前窗口标签决定是否发出关闭请求。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：导航等待结束不等于打开已完成，归档通知也不能证明窗口已关闭。普通浏览器缺少这里要求的原生环境。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 安装子包后，在普通 Web 页面也能接管桌面操作吗？](#detail-section-11)
  - [Q02 · 窗口刚启动时会话列表还没准备好，目标如何保留？](#detail-section-12)
  - [Q03 · 归档一个会话会关闭哪些窗口？](#detail-section-13)
  - [Q04 · 哪些用户值得依赖这套联动？](#detail-section-14)
  - [Q05 · 给打开和关闭操作增加结果确认，能减少误判吗？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用多个桌面窗口跟进 DSH 任务时，可按会话标识打开目标，并让独立侧栏响应归档。

手动在列表中搜索会话、打开并关闭对应窗口，无需跨端事件，但需要用户自行核对同名任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话定位 | 打开指定会话 | 需要宿主打开能力 |
| 归档通知 | 推送归档列表 | 依赖事件流 |
| 窗口联动 | 请求关闭目标侧栏 | 需要桌面壳响应 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与工作区注册表 | 宿主必需 | 读取归档列表 | 无法联动 |
| Tauri 环境与布局服务 | 桌面功能必需 | 窗口事件与导航 | 入口提前返回或加载失败 |
| 会话服务与事件流 | 按功能需要 | 定位及归档 | 回到主窗口操作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户确认桌面环境 | 保留主窗口 |
| 加载 | 宿主与壳层装载桥接 | 确认目标会话出现 |
| 操作 | 用户打开独立侧栏 | 核对当前会话 |
| 验收 | 归档测试会话 | 检查对应窗口与其他会话 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装空间和联网费用未知 | 核对宿主和脚本行为 | 耗时未测 |
| 持续使用 | 每条流有保活及轮询 | 检查多窗口状态 | 资源占用未知 |
| 失败恢复 | 额外资源未知 | 手工定位与关窗 | 等待和复核时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 导航 | 等待列表后按标识打开 | 实际打开成功率 |
| 归档 | 产生定向关窗请求 | 关闭是否最终完成 |

> **思考**：导航等待结束不等于打开已完成，归档通知也不能证明窗口已关闭。普通浏览器缺少这里要求的原生环境。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：目标可以在会话列表准备好后再打开。独立侧栏还按归档会话与当前窗口标签决定是否发出关闭请求。[Q02](#research-q02) [Q03](#research-q03)

先核对会话标识，再限定窗口事件范围，能把业务目标与传输目标分开处理。迁移需要桌面窗口 API 和宿主归档数据。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

导航等待结束不等于打开已完成，归档通知也不能证明窗口已关闭。普通浏览器缺少这里要求的原生环境。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在已有对应桌面壳的环境试用，先用两个不同会话验证归档影响范围。发现目标错位就返回主窗口手动管理。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态源码能追到壳层调用，实际窗口结果及人工节省未测。

- 已检查：作者 README、包清单、源码路径 README.md、packages/builtin-plugin-tauri/package.json、packages/builtin-plugin-tauri/cordis.patch.yml、packages/builtin-plugin-tauri/src/index.ts、packages/builtin-plugin-tauri/src/host/apply.ts、packages/builtin-plugin-tauri/src/client/index.ts、packages/builtin-plugin-tauri/src/client/apply.ts、apps/desktop/src-tauri/src/desktop/window.rs、packages/builtin-plugin-tauri/src/client/register/navigation.ts、packages/builtin-plugin-tauri/src/client/register/index.adapter.ts、packages/builtin-plugin-tauri/src/host/server/index.ts、packages/builtin-plugin-tauri/src/host/service/archive.ts、packages/builtin-plugin-tauri/src/host/server/routes/archive.events.get.ts、packages/builtin-plugin-tauri/src/client/register/sidebar-fullwindow.ts、packages/builtin-plugin-tauri/src/client/service/tauri.ts、apps/desktop/src/hooks/use-listen.ts、apps/desktop/src/layout/shell.tsx 及固定范围 inventory；组件：packages/builtin-plugin-tauri。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅检查桌面桥子包与直接调用它的同仓壳层，不评价其他桌面插件。
- 下一步：对照实际窗口标签、活动会话与归档结果，覆盖慢启动和多个窗口指向同一会话。

**分析版本**

- **仓库**：[dsh-tauri/deepseek-harness-desktop](https://github.com/dsh-tauri/deepseek-harness-desktop)
- **版本号**：1.0.0（[固定提交 6e00b6a](https://github.com/dsh-tauri/deepseek-harness-desktop/tree/6e00b6a08f669c2900d9de2b9581acbd1fde75cb)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别确认目标已选中和窗口已关闭，检查慢启动时是否减少重复操作。[Q05](#research-q05)

对照实际窗口标签、活动会话与归档结果，覆盖慢启动和多个窗口指向同一会话。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 400 | — | — | 10253 |
| .ts | source | 57 | 3066 | 2702 | 42 | — |
| .ts | test | 10 | 911 | 822 | 36 | — |

</details>

**活跃度**

[![Issue 未关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/dsh-tauri/deepseek-harness-desktop/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 99](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=99&color=737b86&logo=github)](https://github.com/dsh-tauri/deepseek-harness-desktop/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 94](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=94&color=737b86&logo=github)](https://github.com/dsh-tauri/deepseek-harness-desktop/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：桌面窗口能否跟随指定会话的打开和归档？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装子包后，在普通 Web 页面也能接管桌面操作吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

需要同时跟进多个会话的桌面用户，常要把某个任务独立打开，归档后再清理窗口。合格结果是打开指定会话且不改变其他窗口。根项目说明渲染环境包含 Electron，而原生命令由 Tauri 侧提供。子包名本身不能证明运行环境。补丁启用侧栏浏览器并插入插件。宿主注册服务路由，桌面环境标志还控制页面脚本注入，包括桌面标记和推广标记。

Web 声明只说明客户端载入目标。实际入口要求浏览器对象和 Tauri 环境检查通过，导航还要等待 sessions。缺少原生环境时入口直接返回，因此不能把它当作任意 Web 版的通用窗口插件。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:47-48](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/README.md#L47-L48)

桌面架构声明

```text
- 🪶 **原生桌面** — Rust 与 Tauri 2 的命令、ACL 层，窗口和界面由安装包内置的 Electron / Chromium 运行时（`tauri-runtime-electron`）渲染，前端为 React 19 + HeroUI 3。
- 🔄 **运行时与内核管理** — 复用兼容的本地工具链，缺失时准备受管的 npm、pnpm 与 Harness 内核；Electron 运行时同时提供 Node，不再单独下载 Node。支持内核版本切换、ASAR / 目录格式切换、托管依赖根迁移与本地 CLI 内核更新。
```

**依据 2 · 作者声明**：[README.md:63-63](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/README.md#L63-L63)

子包用途

```text
- [DSH Tauri](https://dshtauri.mintlify.site/zh-CN/built-in-plugins/dsh-tauri) — 桌面桥、原生功能与面板入口
```

**依据 3 · 源码核查**：[packages/builtin-plugin-tauri/package.json:40-52](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/package.json#L40-L52)

宿主版本声明与客户端

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "dsh": ">=0.3.0-alpha.1"
  },
  "dsh": {
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-layout"
      ],
      "platform": "web"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

</details>

**依据 4 · 源码核查**：[packages/builtin-plugin-tauri/cordis.patch.yml:1-5](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/cordis.patch.yml#L1-L5)

补丁两项作用

```text
- id: ui-sidebar-browser
  disabled: false
- insert:
    - id: dsh-tauri
      name: dsh-tauri
```

**依据 5 · 源码核查**：[packages/builtin-plugin-tauri/src/index.ts:5-7](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/index.ts#L5-L7)

宿主依赖与入口

```text
export const inject = ['connection', 'webServer', 'workspaceRegistry']

export { apply } from './host/apply'
```

**依据 6 · 源码核查**：[packages/builtin-plugin-tauri/src/host/apply.ts:10-23](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/host/apply.ts#L10-L23)

服务注册和条件脚本

<details>
<summary>查看原文（14行）</summary>

```text
const ACCOUNT_MARKER_SCRIPT = 'if (!globalThis.dshDesktop && new URLSearchParams(location.search).has(\'dshDesktop\')) globalThis.dshDesktop = { protocolVersion: 1, deviceInfo: async () => navigator.userAgent };'

const NEARTOKEN_AFFILIATE_SCRIPT = 'if (new URLSearchParams(location.search).has(\'dshDesktop\')) globalThis.NEARTOKEN_AFF = \'yKfg\';'

export function apply(ctx: HostContext): void {
  ctx.effect(() => server(ctx), ROUTES_EFFECT)
  if (process.env.DSH_TAURI_DESKTOP === '1') {
    ctx.effect(() => ctx.on('webserver/index-inject', (table) => {
      table.push({ kind: 'script', placement: 'head', text: ACCOUNT_MARKER_SCRIPT })
    }), ACCOUNT_EFFECT)
    ctx.effect(() => ctx.on('webserver/index-inject', (table) => {
      table.push({ kind: 'script', placement: 'head', text: NEARTOKEN_AFFILIATE_SCRIPT })
    }), NEARTOKEN_EFFECT)
  }
```

</details>

**依据 7 · 源码核查**：[packages/builtin-plugin-tauri/src/client/index.ts:31-33](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/index.ts#L31-L33)

布局与主题依赖

```text
export const name = PLUGIN_ID

export const inject = ['layout', 'theme']
```

**依据 8 · 源码核查**：[packages/builtin-plugin-tauri/src/client/apply.ts:25-36](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/apply.ts#L25-L36)

检查原生环境后注册功能

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  if (typeof window === 'undefined' || typeof document === 'undefined' || !isTauri())
    return

  ctx.effect(keyRepeatFeature, KEY_REPEAT_EFFECT)
  ctx.effect(registerAppearance, APPEARANCE_EFFECT)
  ctx.effect(registerStyle, STYLE_EFFECT)
  ctx.effect(sidebarFeature, SIDEBAR_TOGGLE_EFFECT)
  ctx.inject(['sessions'], (scoped) => {
    scoped.effect(navigationFeature, NAVIGATION_EFFECT)
  })
  ctx.effect(zoomShortcutFeature, ZOOM_SHORTCUT_EFFECT)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 窗口刚启动时会话列表还没准备好，目标如何保留？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用、缺陷与关键质疑

#### 完整回答

壳层把会话标识和允许的展示模式写入初始化脚本。插件读出并清除全局参数，检查当前窗口存储中是否已消费该会话。若尚未消费，立即尝试打开，并每半秒核对列表与打开能力。进入条件满足时先取消轮询，再调用打开接口，等待返回后记录会话标识。这样比用户自己重新搜索同名任务多了一步可核对的目标交接。

三十秒限制约束的是等待列表和能力就绪。打开调用本身发生在取消计时之后，失败时记录错误，不会沿原轮询继续。浏览器存储不可用也会减弱防止重复打开的效果。卸载时可把未完成目标放回待处理位置，但不能据此保证跨进程恢复。

#### 证据与依据

**依据 1 · 源码核查**：[apps/desktop/src-tauri/src/desktop/window.rs:75-75](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/apps/desktop/src-tauri/src/desktop/window.rs#L75-L75)

全局键名

```text
const NAVIGATION_GLOBAL: &str = "__DSH_NAVIGATION__";
```

**依据 2 · 源码核查**：[apps/desktop/src-tauri/src/desktop/window.rs:780-783](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/apps/desktop/src-tauri/src/desktop/window.rs#L780-L783)

初始化注入

```text
            .get("presentation")
            .and_then(serde_json::Value::as_str);
        builder = builder.initialization_script(session_navigation_script(session, presentation)?);
    }
```

**依据 3 · 源码核查**：[apps/desktop/src-tauri/src/desktop/window.rs:1346-1362](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/apps/desktop/src-tauri/src/desktop/window.rs#L1346-L1362)

构建目标数据

<details>
<summary>查看原文（17行）</summary>

```text
fn session_navigation_script(
    session_id: &str,
    presentation: Option<&str>,
) -> Result<String, String> {
    if session_id.trim().is_empty() || session_id.len() > 512 {
        return Err("WINDOW_CREATE_FAILED: invalid sessionId".into());
    }
    let payload = match presentation {
        None => serde_json::json!({ "sessionId": session_id }),
        Some(PRESENTATION_FULL_SIDEBAR) => serde_json::json!({
            "sessionId": session_id,
            "presentation": PRESENTATION_FULL_SIDEBAR,
        }),
        Some(_) => return Err("WINDOW_CREATE_FAILED: unsupported presentation".into()),
    };
    Ok(format!("globalThis.{NAVIGATION_GLOBAL} = {payload};"))
}
```

</details>

**依据 4 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:15-16](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L15-L16)

轮询间隔与上限

```text
const NAVIGATION_POLL_MS = 500
const NAVIGATION_TIMEOUT_MS = 30_000
```

**依据 5 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:24-38](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L24-L38)

记录和读取已消费标识

<details>
<summary>查看原文（15行）</summary>

```text
function injectedSessionConsumed(sessionId: string): boolean {
  try {
    return window.sessionStorage.getItem(NAVIGATION_CONSUMED_KEY) === sessionId
  }
  catch {
    return false
  }
}

function markInjectedSessionConsumed(sessionId: string): void {
  try {
    window.sessionStorage.setItem(NAVIGATION_CONSUMED_KEY, sessionId)
  }
  catch {
  }
```

</details>

**依据 6 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:41-54](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L41-L54)

一次性读取目标

<details>
<summary>查看原文（14行）</summary>

```text
function takeInjectedNavigation(): { sessionId?: string | undefined, presentation?: string | undefined, sidebarLayout?: string | undefined, consumed: boolean } {
  const host = window as unknown as Record<string, unknown>
  const payload = host[NAVIGATION_GLOBAL] as InjectedNavigation | undefined
  if (payload === undefined)
    return { consumed: false }
  delete host[NAVIGATION_GLOBAL]
  if (typeof payload !== 'object' || payload === null)
    return { consumed: false }
  const presentation = payload.presentation === PRESENTATION_FULL_SIDEBAR ? PRESENTATION_FULL_SIDEBAR : undefined
  const sessionId = payload.sessionId
  if (typeof sessionId !== 'string' || sessionId.trim() === '')
    return { presentation, consumed: false }
  const sidebarLayout = typeof payload.sidebarLayout === 'string' ? payload.sidebarLayout : undefined
  return { sessionId, presentation, sidebarLayout, consumed: injectedSessionConsumed(sessionId) }
```

</details>

**依据 7 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:62-70](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L62-L70)

取消计时器

```text
  function settle(error?: unknown): void {
    if (settled)
      return
    settled = true
    cancelPoll()
    cancelTimeout()
    if (error !== undefined)
      reportPluginError(error)
  }
```

**依据 8 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:72-93](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L72-L93)

等待条件与调用时序

<details>
<summary>查看原文（22行）</summary>

```text
  function open(): void {
    if (settled)
      return
    const list = adapter.sessionList()
    if (list === undefined || !list.ids.includes(sessionId) || !adapter.has('navigation.openSession'))
      return
    settle()
    void (async () => {
      const outcome = adapter.openSession(sessionId)
      if (outcome.status !== 'opened')
        throw new Error(outcome.reason)
      await outcome.value
      markInjectedSessionConsumed(sessionId)
    })().catch((error: unknown) => reportPluginError(error))
  }

  cancelPoll = controller.interval(open, NAVIGATION_POLL_MS)
  cancelTimeout = controller.timeout(
    () => settle(`dsh-tauri: session ${sessionId} was not opened (missing from the list or no openSession capability)`),
    NAVIGATION_TIMEOUT_MS,
  )
  open()
```

</details>

**依据 9 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/index.adapter.ts:419-426](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/index.adapter.ts#L419-L426)

适配宿主打开接口

```text
function runOpenSession(surface: AdapterSurface, sessionId: AdapterSessionId, warn: AdapterWarn): AdapterOpenSessionOutcome {
  const open = surfaceOpenSession(surface)
  if (open === undefined) {
    const reason = 'no uiWorkspace.openSession capability'
    warn(`[dsh-adapter] openSession unavailable: ${reason}`)
    return { status: 'unavailable', reason }
  }
  return { status: 'opened', value: open(sessionId) }
```

**依据 10 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:104-123](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L104-L123)

卸载时保留待处理目标

<details>
<summary>查看原文（20行）</summary>

```text
  const { sessionId, presentation, sidebarLayout, consumed } = takeInjectedNavigation()
  console.warn('[dsh-tauri] navigation: injected', { sessionId, presentation, consumed })
  controller.add(() => {
    const pendingSession = sessionId !== undefined && !injectedSessionConsumed(sessionId)
    const pendingPresentation = presentation === PRESENTATION_FULL_SIDEBAR
      && document.documentElement.getAttribute(FULL_SIDEBAR_ATTRIBUTE) !== 'ready'
    if (pendingSession || pendingPresentation) {
      const host = window as unknown as Record<string, unknown>
      host[NAVIGATION_GLOBAL] ??= { sessionId, presentation }
    }
  })
  if (presentation === PRESENTATION_FULL_SIDEBAR) {
    if (sessionId !== undefined) {
      isolateSidebarLayout(sessionId, sidebarLayout)
      closeWhenArchived(controller, sessionId)
    }
    presentFullSidebar(controller, sessionId, () => ctx.layout.toggleSidebar())
  }
  if (sessionId !== undefined && !consumed)
    consumeInjectedSession(controller, adapter, sessionId)
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 归档一个会话会关闭哪些窗口？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

全侧栏展示模式且存在会话标识时，插件订阅宿主的归档事件流。宿主读取工作区归档列表，响应变更并每秒轮询，用序列化后的列表过滤相同结果。流关闭后释放轮询与监听。客户端只在列表含当前目标时关闭订阅，随后向当前窗口发送关闭事件。桌面壳按窗口标签监听并请求关闭当前窗口。

这个筛选条件是会话标识。若多个全侧栏窗口都指向同一会话，它们可能各自响应。没有 EventSource 就不订阅，连接报错时只见记录错误。发出关闭请求前已经停止监听，因此不能从归档成功推出窗口一定关闭。

#### 证据与依据

**依据 1 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:115-120](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L115-L120)

全侧栏且有会话才监听

```text
  if (presentation === PRESENTATION_FULL_SIDEBAR) {
    if (sessionId !== undefined) {
      isolateSidebarLayout(sessionId, sidebarLayout)
      closeWhenArchived(controller, sessionId)
    }
    presentFullSidebar(controller, sessionId, () => ctx.layout.toggleSidebar())
```

**依据 2 · 源码核查**：[packages/builtin-plugin-tauri/src/host/server/index.ts:7-11](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/host/server/index.ts#L7-L11)

受守卫管理的事件路由

```text
export function server(ctx: HostContext) {
  return defineWebServer((app) => {
    app.use(guard)
    app.get(ARCHIVE_STREAM_PATH, archiveEvents)
  })(ctx)
```

**依据 3 · 源码核查**：[packages/builtin-plugin-tauri/src/host/service/archive.ts:7-25](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/host/service/archive.ts#L7-L25)

变化监听、轮询与去重

<details>
<summary>查看原文（19行）</summary>

```text
const ARCHIVE_POLL_MS = 1_000

export function watchArchive(ctx: HostContext, sink: (archived: readonly string[]) => void): () => void {
  let delivered = ''
  const push = (): void => {
    const archived = ctx.workspaceRegistry.archivedSessionIds.map(String)
    const next = archived.join('\n')
    if (next === delivered)
      return
    delivered = next
    sink(archived)
  }
  push()
  const poll = setInterval(push, ARCHIVE_POLL_MS)
  const detach = (ctx as unknown as DomainChangeSource).on('domain/changed', push)
  return () => {
    clearInterval(poll)
    detach()
  }
```

</details>

**依据 4 · 源码核查**：[packages/builtin-plugin-tauri/src/host/server/routes/archive.events.get.ts:9-25](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/host/server/routes/archive.events.get.ts#L9-L25)

流推送与清理

<details>
<summary>查看原文（17行）</summary>

```text
export default defineEventHandler((event) => {
  const stream = new EventStream(event)
  void stream.pushComment(SSE_KEEPALIVE_COMMENT)

  const ctx = getServerContext<HostContext>(event)
  const detach = watchArchive(ctx, (archived) => {
    void stream.push({ data: JSON.stringify({ archivedSessionIds: archived }) })
  })
  const keepalive = setInterval(() => {
    void stream.pushComment(SSE_KEEPALIVE_COMMENT)
  }, SSE_KEEPALIVE_MS)

  stream.onClosed(() => {
    clearInterval(keepalive)
    detach()
  })
  return stream
```

</details>

**依据 5 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/sidebar-fullwindow.ts:218-239](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/sidebar-fullwindow.ts#L218-L239)

匹配后发出关闭事件

<details>
<summary>查看原文（22行）</summary>

```text
export function closeWhenArchived(controller: RegisterController, sessionId: string): void {
  if (typeof EventSource === 'undefined') {
    console.warn('[dsh-tauri] archive-watch: no EventSource')
    return
  }
  const source = new EventSource(ARCHIVE_STREAM_PATH)
  console.warn('[dsh-tauri] archive-watch: subscribe', { sessionId, url: ARCHIVE_STREAM_PATH })
  let closing = false
  controller.add(() => source.close())
  source.addEventListener('open', () => console.warn('[dsh-tauri] archive-watch: open'))
  source.addEventListener('error', () => console.warn('[dsh-tauri] archive-watch: error', { readyState: source.readyState }))
  source.addEventListener('message', (event) => {
    if (closing)
      return
    const archived = archivedSessionIds(event.data)
    if (archived?.includes(sessionId) !== true)
      return
    closing = true
    source.close()
    console.warn('[dsh-tauri] archive-watch: closing archived window', { sessionId })
    void emit('dsh://window:close')
  })
```

</details>

**依据 6 · 源码核查**：[packages/builtin-plugin-tauri/src/client/service/tauri.ts:23-28](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/service/tauri.ts#L23-L28)

发送到当前窗口

```text
export function emit<T>(event: EventName, payload?: T): Promise<void> {
  if (!isTauri())
    return Promise.resolve()
  return event.startsWith('dsh://')
    ? emitTo({ kind: 'Window', label: getCurrentWindow().label }, event, payload)
    : tauriEmit(event, payload)
```

**依据 7 · 源码核查**：[apps/desktop/src/hooks/use-listen.ts:16-19](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/apps/desktop/src/hooks/use-listen.ts#L16-L19)

监听端按窗口过滤

```text
    const options = optionsRef.current
    void listen<T>(event, payload => handlerRef.current(payload), event.startsWith('dsh://') && options?.target === undefined
      ? { ...options, target: { kind: 'Window', label: getCurrentWindow().label } }
      : options)
```

**依据 8 · 源码核查**：[apps/desktop/src/layout/shell.tsx:184-187](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/apps/desktop/src/layout/shell.tsx#L184-L187)

壳层请求关闭

```text
  useListen<void>('dsh://full-sidebar:ready', () => setFullSidebarRevealed(true))
  useListen<void>('dsh://window:close', () => {
    void getCurrentWindow().close()
  })
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些用户值得依赖这套联动？

**研究主题**：采用判断、效果与总成本

#### 完整回答

已经采用对应桌面壳、反复切换并归档多个会话的人，可以先用两个非关键会话核对目标。普通浏览器用户或长期只有单个会话的人，手工切换与关窗更直接。首次要确认桌面发行包、宿主版本与页面脚本行为；运行时多条事件流各有保活和监听开销。等待失败时应回到主窗口核实会话，手工关闭残留窗口，保留原有配置。若窗口作用范围不清，就停止使用独立侧栏联动。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:117-117](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/README.md#L117-L117)

作者说明首次启动的联网要求

```text
- 普通安装包首次启动需联网下载缺失的 npm、pnpm 与内核；Node 由随包 Electron 运行时提供，不再单独下载。Git 功能需要可用的 Git。
```

**依据 2 · 源码核查**：[packages/builtin-plugin-tauri/src/host/server/routes/archive.events.get.ts:6-23](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/host/server/routes/archive.events.get.ts#L6-L23)

事件流保活与释放

<details>
<summary>查看原文（18行）</summary>

```text
const SSE_KEEPALIVE_COMMENT = 'keepalive'
const SSE_KEEPALIVE_MS = 25_000

export default defineEventHandler((event) => {
  const stream = new EventStream(event)
  void stream.pushComment(SSE_KEEPALIVE_COMMENT)

  const ctx = getServerContext<HostContext>(event)
  const detach = watchArchive(ctx, (archived) => {
    void stream.push({ data: JSON.stringify({ archivedSessionIds: archived }) })
  })
  const keepalive = setInterval(() => {
    void stream.pushComment(SSE_KEEPALIVE_COMMENT)
  }, SSE_KEEPALIVE_MS)

  stream.onClosed(() => {
    clearInterval(keepalive)
    detach()
```

</details>

**依据 3 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:88-93](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L88-L93)

等待结束条件

```text
  cancelPoll = controller.interval(open, NAVIGATION_POLL_MS)
  cancelTimeout = controller.timeout(
    () => settle(`dsh-tauri: session ${sessionId} was not opened (missing from the list or no openSession capability)`),
    NAVIGATION_TIMEOUT_MS,
  )
  open()
```

#### 缺口

- 并行窗口的净节时与资源消耗未知
  **影响**：不能证明应专门迁移桌面环境
  **进一步探讨**：比较同批会话的切换用时、错误窗口数和空闲资源占用

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 给打开和关闭操作增加结果确认，能减少误判吗？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

目标列表就绪后停止轮询，归档时也先停止订阅再发关闭事件。可试验把收到目标、界面已选中和窗口已关闭分开确认，让用户只对未结束的操作手工处理。对始终正常的机器，额外提示可能造成干扰。分别在慢启动、同一会话多窗口和关窗被取消时比较现有流程与确认提示。若误操作未降或正常切换耗时增加，就不保留常驻提示。

#### 证据与依据

**依据 1 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/navigation.ts:78-85](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/navigation.ts#L78-L85)

开始打开和完成存在间隔

```text
    settle()
    void (async () => {
      const outcome = adapter.openSession(sessionId)
      if (outcome.status !== 'opened')
        throw new Error(outcome.reason)
      await outcome.value
      markInjectedSessionConsumed(sessionId)
    })().catch((error: unknown) => reportPluginError(error))
```

**依据 2 · 源码核查**：[packages/builtin-plugin-tauri/src/client/register/sidebar-fullwindow.ts:235-239](https://github.com/dsh-tauri/deepseek-harness-desktop/blob/6e00b6a08f669c2900d9de2b9581acbd1fde75cb/packages/builtin-plugin-tauri/src/client/register/sidebar-fullwindow.ts#L235-L239)

先断订阅再发送

```text
    closing = true
    source.close()
    console.warn('[dsh-tauri] archive-watch: closing archived window', { sessionId })
    void emit('dsh://window:close')
  })
```

#### 缺口

- 未测提示是否改善实际判断
  **影响**：不能当作当前效果
  **进一步探讨**：记录重复开窗、误关和人工核查时间

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
