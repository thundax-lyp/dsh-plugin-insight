# dsh-minecraft-ui

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[ec5313b](https://github.com/TFboy1/dsh-minecraft-ui/tree/ec5313b87f8688b82421f124cc2f3887c84b3a8c)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TFboy1/dsh-minecraft-ui) [![npm 30d 986](https://img.shields.io/static/v1?label=npm+30d&message=986&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-minecraft-ui) [![最新发布 2026-08-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-minecraft-ui)
<!-- END META -->

> **功能**：把 DeepSeek Harness 会话和工具状态映射到可交互的方块世界，并保留宿主工作台入口。

> **亮点**：把运行会话的状态、快捷选择和工作台联到同一场景对象，可视化与真实宿主会话共享身份。[Q01](#research-q01)

> **主要限制**：世界存档写错可能静默，运行视图限制六项。能力箱实际修改活跃 agent 的工具限制。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 正在运行的代理怎样变成可操作的场景对象？](#detail-section-11)
  - [Q02 · 渲染、世界状态和退出依赖哪些宿主或浏览器能力？](#detail-section-12)
  - [Q03 · 能力箱与社区箱是否具有真实宿主副作用？](#detail-section-13)
  - [Q04 · 体验和常规工作之间怎样切换才可验证？](#detail-section-14)
  - [Q05 · 场景对象能否帮助更快找出真正需要干预的任务？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：熟悉 DSH 且偏好体素空间的用户，可在 Web 测试 profile 中观察并进入运行会话。[Q01](#research-q01)

直接用原生 DSH 会话列表、工作台和工具设置。已有原生路径更快抵达大批会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 场景状态与导航 | 在方块世界观察和选择运行会话 | 只显示部分运行会话 |
| 能力箱 | 调整宿主已知工具的会话限制 | 需要活跃 agent，权限由宿主把控 |
| 社区宝箱 | 浏览、收藏与确认候选 | 确认只演练，不修改 profile |
| 世界存档 | 保留场景和物品 | 浏览器 IndexedDB，故障提示有限 |

#### 启动与依赖

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| Web shell、会话与工作区服务 | 必需 | 挂载平面并复用宿主会话 | 无法进入世界和选择任务 |
| 浏览器 3D 渲染、指针与键盘操作 | 体验需要 | 控制体素环境 | 场景响应受限 |
| IndexedDB | 长期场景状态需要 | 本机记录世界与物品 | 可能回到默认世界 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 在测试 Web profile 安装后进入覆盖层 | 场景可进入、原生入口仍可用 |
| 2 | 打开正在运行的会话并比对对象状态 | 只将看到的对象作为状态提示 |
| 3 | 退出并回宿主核对设置 | 确认关闭覆盖层、工具规则及浏览器资料 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件和未知项 |
| --- | --- | --- | --- |
| 首次 | 未量化 | 启用、学习场景键位 | 依赖 Web 环境 |
| 持续 | 3D 资源未知 | 在场景和原生工作台间切换 | 对象最多六项 |
| 失败恢复 | 未量化 | 退出、重载或核对本地存档 | 存档失败可能无提示 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可视化运行状态 | 读取实际会话事件和工具流 | 能否提升监控效率 |
| 对象打开会话 | 调用宿主 sessions.open | 在不同客户端的操作可靠性 |
| 能力管理 | 宿主 tools scope 修改 | 真实权限策略与多用户隔离 |

> **思考**：世界存档写错可能静默，运行视图限制六项。能力箱实际修改活跃 agent 的工具限制。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把运行会话的状态、快捷选择和工作台联到同一场景对象，可视化与真实宿主会话共享身份。[Q01](#research-q01)

浏览器世界存档和真实会话分开，活动状态订阅在退出清理。宿主 RPC 对已知工具应用运行态限制，社区安装只输出演练状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

世界存档写错可能静默，运行视图限制六项。能力箱实际修改活跃 agent 的工具限制。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用测试 profile 同时打开少量非关键任务，核对场景对象和原生会话 ID。专业管理回到原生列表；安装社区插件的独立决定需依照宿主流程。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持场景映射、浏览器持久化以及宿主能力操作。三维性能、长期效果和实际安装未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/index.js、lib/client.js、client/src/index.jsx、client/src/persistence.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对宿主产物和浏览器接线。未运行浏览器、发布产物、外部插件或硬件性能测试。
- 下一步：同组多会话核对图形状态、点击切换、退出与不改变 profile 的社区演练。

**分析版本**

- **仓库**：[TFboy1/dsh-minecraft-ui](https://github.com/TFboy1/dsh-minecraft-ui)
- **版本号**：0.3.0（[固定提交 ec5313b](https://github.com/TFboy1/dsh-minecraft-ui/tree/ec5313b87f8688b82421f124cc2f3887c84b3a8c)）
- **版本日期**：2026-08-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按待干预状态突出对象可能改善任务识别，需与宿主原生列表做同组比较。[Q05](#research-q05)

同组多会话核对图形状态、点击切换、退出与不改变 profile 的社区演练。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 1383 | — | — | 10286 |
| .js | source | 22 | 30896 | 24706 | 6650 | — |
| .jsx | source | 13 | 119 | 115 | 0 | — |
| .mjs | source | 2 | 146 | 126 | 4 | — |
| .js | test | 10 | 257 | 238 | 3 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/TFboy1/dsh-minecraft-ui/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/TFboy1/dsh-minecraft-ui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：玩家式工作区如何把代理状态与原宿主会话联结，什么时候这种额外交互层值得采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 正在运行的代理怎样变成可操作的场景对象？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在同一 Web DSH 查看多个正在跑的会话时，使用者可以通过场景对象看最近工作并打开相应会话。客户端通过宿主 sessions 绑定订阅每个运行会话，提取活动工具、部分输出、审批队列等，优先显示正在运行的调用；结果按更新时间排序且最多六项。右键目标时先释放游戏指针，再调用宿主 sessions.open，工作台的游戏合成面板只是独立覆盖。相对原生会话列表，改善途径是将运行可视化和开会话交给场景对象。项目并未在这个路径建立独立会话执行器或调度能力。

#### 证据与依据

**依据 1 · 源码核查**：[client/src/index.jsx:15-29](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/client/src/index.jsx#L15-L29)

宿主 sessions、workspaces 和 connection 交给覆盖层。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx) {
  services = { sessions: ctx.sessions, workspaces: ctx.workspaces, connection: ctx.connection, get modelDirectories(){ return ctx.get("modelDirectories"); } };
  ctx.effect(() => {
    const old = document.querySelector('style[data-plugin-css="minecraft-ui/game"]');
    if (old) old.remove();
    const tag = document.createElement("style");
    tag.dataset.pluginCss = "minecraft-ui/game";
    tag.textContent = CSS;
    document.head.appendChild(tag);
    document.body.classList.add("minecraft-game-active");
    const blockContextMenu=event=>{if(event.target?.closest?.(".mc-game-root"))event.preventDefault()};document.addEventListener("contextmenu",blockContextMenu,true);
    return () => { document.removeEventListener("contextmenu",blockContextMenu,true);document.body.classList.remove("minecraft-game-active"); tag.remove(); };
  }, "minecraft-ui: game stylesheet");
  ctx.effect(() => ctx.slots.inject("shell.overlay", () => ctx.slots.register({ name: "shell.overlay", id: "minecraft-world", order: -1000 }, (props) => React.createElement(MinecraftBoundary, null, React.createElement(MinecraftRoot, { ...props, services })))), "minecraft-ui: world overlay on native shell");
}
```

</details>

**依据 2 · 源码核查**：[lib/client.js:28869-28912](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/client.js#L28869-L28912)

从会话订阅折叠状态及最多六项。

<details>
<summary>查看原文（44行）</summary>

```text
function deriveRunningWork(summary, snapshot) {
  if (!summary?.running) return null;
  const calls = snapshot?.runningCalls || [], call = calls.at(-1);
  if (call) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: `\u5DE5\u5177 \xB7 ${call.name || "Tool"}`, toolName: call.name || "", kind: "tool", callId: call.callId || "" };
  const partial = [...snapshot?.partial?.blocks || []].reverse().find((block) => textOf(block) || block?.name);
  const partialProgress = blockProgress(partial);
  if (partialProgress) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: partialProgress, kind: partial?.kind || partial?.type || "progress" };
  const pending = (snapshot?.pending || []).at(-1);
  if (pending) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: pending.kind === "approval" ? "\u7B49\u5F85\u64CD\u4F5C\u6279\u51C6" : pending.kind === "question" ? "\u7B49\u5F85\u56DE\u7B54\u95EE\u9898" : `\u7B49\u5F85 \xB7 ${pending.kind || "\u4EA4\u4E92"}`, kind: "waiting" };
  if (snapshot?.queue?.length) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: `\u961F\u5217 \xB7 ${snapshot.queue.length} \u6761\u6D88\u606F`, kind: "queue" };
  const latest = nodeProgress((snapshot?.nodes || []).at(-1));
  return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: latest || "\u6B63\u5728\u5904\u7406\u5DE5\u4F5C", kind: "running" };
}
function runningWorkList(rows = [], snapshots = /* @__PURE__ */ new Map(), limit = 6) {
  return rows.filter((row) => row?.running).sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0)).map((row) => deriveRunningWork(row, snapshots.get(row.id))).filter(Boolean).slice(0, limit);
}

// client/src/game-root.jsx
var import_jsx_runtime12 = require("react/jsx-runtime");
function useConversation(binding) {
  return (0, import_react13.useSyncExternalStore)((0, import_react13.useCallback)((n) => {
    const off = binding?.session?.subscribe(n);
    return typeof off === "function" ? off : () => {
    };
  }, [binding]), (0, import_react13.useCallback)(() => binding?.session?.getSnapshot() ?? null, [binding]), () => null);
}
function useRunningWork(rows, services2) {
  const runningKey = rows.filter((row) => row.running).map((row) => row.id).join("|");
  const [work, setWork] = (0, import_react13.useState)([]);
  (0, import_react13.useEffect)(() => {
    let live = true;
    const active = rows.filter((row) => row.running).map((row) => ({ row, binding: services2.sessions.binding(row.id) }));
    const refresh = () => {
      if (!live) return;
      const snapshots = new Map(active.map(({ row, binding }) => [row.id, binding?.session?.getSnapshot?.()]));
      setWork(runningWorkList(active.map((x) => x.row), snapshots));
    };
    const offs = active.map(({ binding }) => binding?.session?.subscribe?.(refresh)).filter((off) => typeof off === "function");
    refresh();
    return () => {
      live = false;
      offs.forEach((off) => off());
    };
  }, [runningKey, services2]);
```

</details>

**依据 3 · 源码核查**：[lib/client.js:27286-27293](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/client.js#L27286-L27293)

点击命中对象选择会话和工作台。

```text
  useTarget() {
    const npc = this.targetNpc(), hit = this.targetBlock();
    if (npc && (!hit || npc.userData.rayDistance < hit.distance)) {
      this.releaseForUi();
      this.options.onSelectSession(npc.userData.sessionId);
      this.options.onFacility?.("workbench", { sessionId: npc.userData.sessionId });
      return;
    }
```

**依据 4 · 源码核查**：[lib/client.js:29147-29156](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/client.js#L29147-L29156)

消费者将选择委托给宿主 sessions.open。

<details>
<summary>查看原文（10行）</summary>

```text
          next.armor[k] = { ...s, durability: s.durability - 1 };
          if (next.armor[k].durability <= 0) next.armor[k] = null;
        }
        setPlayer(next);
      }, onSelectSession: (id) => services2.sessions.open(id) });
      engineRef.current = e;
    } catch (err) {
      setLoadError(err?.stack || String(err));
    }
    return () => {
```

</details>

**依据 5 · 源码核查**：[lib/client.js:28487-28518](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/client.js#L28487-L28518)

工作台页负责控制原生显示层与游戏合成。

<details>
<summary>查看原文（32行）</summary>

```text
function WorkbenchScreen({ player, onCraft, onClose }) {
  const [tab, setTab] = (0, import_react9.useState)("dsh");
  (0, import_react9.useEffect)(() => {
    document.body.classList.add("minecraft-workbench-open");
    const key = (e) => {
      if (e.key === "Escape") {
        e.preventDefault();
        e.stopPropagation();
        onClose();
      }
    };
    window.addEventListener("keydown", key, true);
    return () => {
      window.removeEventListener("keydown", key, true);
      document.body.classList.remove("minecraft-workbench-open");
    };
  }, [onClose]);
  return /* @__PURE__ */ (0, import_jsx_runtime8.jsxs)("div", { className: "dsh-native-portal", children: [
    /* @__PURE__ */ (0, import_jsx_runtime8.jsxs)("header", { className: "dsh-native-chrome", children: [
      /* @__PURE__ */ (0, import_jsx_runtime8.jsxs)("div", { children: [
        /* @__PURE__ */ (0, import_jsx_runtime8.jsx)("span", { children: "DSHcraft" }),
        /* @__PURE__ */ (0, import_jsx_runtime8.jsx)("b", { children: "\u539F\u751F\u5DE5\u4F5C\u53F0\u6838\u5FC3" })
      ] }),
      /* @__PURE__ */ (0, import_jsx_runtime8.jsxs)("nav", { children: [
        /* @__PURE__ */ (0, import_jsx_runtime8.jsx)("button", { className: tab === "dsh" ? "active" : "", onClick: () => setTab("dsh"), children: "\u25A3 \u5BF9\u8BDD" }),
        /* @__PURE__ */ (0, import_jsx_runtime8.jsx)("button", { className: tab === "craft" ? "active" : "", onClick: () => setTab("craft"), children: "\u2318 3\xD73 \u5408\u6210" })
      ] }),
      /* @__PURE__ */ (0, import_jsx_runtime8.jsx)("small", { children: "VANILLA DSH \xB7 BLOCK SKIN" }),
      /* @__PURE__ */ (0, import_jsx_runtime8.jsx)("button", { className: "close", onClick: onClose, children: "\xD7" })
    ] }),
    tab === "craft" && /* @__PURE__ */ (0, import_jsx_runtime8.jsx)("section", { className: "dsh-native-craft-layer", children: /* @__PURE__ */ (0, import_jsx_runtime8.jsx)(CraftPanel, { player, onCraft }) })
  ] });
```

</details>

#### 缺口

- 没有与原生列表对照实测
  **影响**：不能证明更快找到工作或减少误操作
  **进一步探讨**：用同一个并行会话集比较识别与切换。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 渲染、世界状态和退出依赖哪些宿主或浏览器能力？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

插件向 Web 的 shell.overlay 注册世界并注入样式，指针锁、键盘和渲染都由浏览器环境承担。退出清除样式与监听。世界版本、物品、位置和选择通过 IndexedDB 单条本地记录保存，当前宿主会话仍由原生服务提供。读数据库失败时返回空并走默认世界；写入异常被捕获不回报。因此“游戏状态保存”不能等同于账号级跨浏览器同步，存档异常的用户可见性有限。客户端渲染异常会显示重载按钮，不自动修复本地存档。

#### 证据与依据

**依据 1 · 源码核查**：[client/src/index.jsx:5-29](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/client/src/index.jsx#L5-L29)

错误边界、重载 UI、注入与清理。

<details>
<summary>查看原文（25行）</summary>

```text
let services = null;
class MinecraftBoundary extends React.Component {
  constructor(props){ super(props); this.state={error:null}; }
  static getDerivedStateFromError(error){ return {error}; }
  componentDidCatch(error,info){ console.error("minecraft-ui root crashed",error,info); }
  render(){ if(this.state.error)return React.createElement("main",{className:"mc-fatal"},React.createElement("h1",null,"DSHcraft 遇到错误"),React.createElement("pre",null,String(this.state.error?.stack||this.state.error)),React.createElement("button",{onClick:()=>location.reload()},"重新载入世界")); return this.props.children; }
}

export const inject = ["slots", "sessions", "workspaces", "connection"];

export function apply(ctx) {
  services = { sessions: ctx.sessions, workspaces: ctx.workspaces, connection: ctx.connection, get modelDirectories(){ return ctx.get("modelDirectories"); } };
  ctx.effect(() => {
    const old = document.querySelector('style[data-plugin-css="minecraft-ui/game"]');
    if (old) old.remove();
    const tag = document.createElement("style");
    tag.dataset.pluginCss = "minecraft-ui/game";
    tag.textContent = CSS;
    document.head.appendChild(tag);
    document.body.classList.add("minecraft-game-active");
    const blockContextMenu=event=>{if(event.target?.closest?.(".mc-game-root"))event.preventDefault()};document.addEventListener("contextmenu",blockContextMenu,true);
    return () => { document.removeEventListener("contextmenu",blockContextMenu,true);document.body.classList.remove("minecraft-game-active"); tag.remove(); };
  }, "minecraft-ui: game stylesheet");
  ctx.effect(() => ctx.slots.inject("shell.overlay", () => ctx.slots.register({ name: "shell.overlay", id: "minecraft-world", order: -1000 }, (props) => React.createElement(MinecraftBoundary, null, React.createElement(MinecraftRoot, { ...props, services })))), "minecraft-ui: world overlay on native shell");
}
```

</details>

**依据 2 · 源码核查**：[client/src/persistence.js:1-36](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/client/src/persistence.js#L1-L36)

浏览器存档的读写和异常处理。

<details>
<summary>查看原文（36行）</summary>

```text
const DB_NAME = "dsh-minecraft-ui";
const STORE = "worlds";
const KEY = "overworld-v1";

function openDb() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(DB_NAME, 1);
    request.onupgradeneeded = () => {
      if (!request.result.objectStoreNames.contains(STORE)) request.result.createObjectStore(STORE);
    };
    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}
export async function loadSave() {
  try {
    const db = await openDb();
    const value = await new Promise((resolve, reject) => {
      const request = db.transaction(STORE, "readonly").objectStore(STORE).get(KEY);
      request.onsuccess = () => resolve(request.result ?? null);
      request.onerror = () => reject(request.error);
    });
    db.close();
    return value;
  } catch { return null; }
}
export async function saveGame(value) {
  try {
    const db = await openDb();
    await new Promise((resolve, reject) => {
      const request = db.transaction(STORE, "readwrite").objectStore(STORE).put(value, KEY);
      request.onsuccess = () => resolve();
      request.onerror = () => reject(request.error);
    });
    db.close();
  } catch {}
```

</details>

**依据 3 · 源码核查**：[lib/client.js:29061-29089](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/client.js#L29061-L29089)

按存档版本迁移与默认创建场景。

<details>
<summary>查看原文（29行）</summary>

```text
  (0, import_react13.useEffect)(() => {
    let alive = true;
    loadSave().then((save) => {
      if (!alive) return;
      const world = applyWorldSave(save?.world || { seed: 1337 }), p = migratePlayer(save?.version >= 2 ? save?.player : save?.inventory), cs = save?.chests || {}, pos = save?.playerPosition || save?.position || (save?.player?.x != null ? save.player : save?.playerPos);
      const spawn = pos?.x != null ? pos : playerSpawn(world), sel = Number.isInteger(save?.selected) ? save.selected : 0;
      worldRef.current = world;
      playerRef.current = p;
      chestsRef.current = cs;
      selectedRef.current = sel;
      setPlayerState(p);
      setChestsState(cs);
      setSelectedState(sel);
      setInitial({ world, player: spawn });
    }).catch((e) => setLoadError(String(e)));
    return () => {
      alive = false;
    };
  }, []);
  const persist = (0, import_react13.useCallback)(() => {
    const e = engineRef.current;
    if (!e || !worldRef.current || !playerRef.current) return;
    saveGame({ version: 2, world: serializeWorld(worldRef.current), playerPosition: e.snapshotPlayer(), player: playerRef.current, chests: chestsRef.current, selected: selectedRef.current });
  }, []);
  (0, import_react13.useEffect)(() => {
    if (!initial || !mountRef.current) return;
    let last = 0;
    try {
      const e = new VoxelGame(mountRef.current, { world: initial.world, player: initial.player, selected: selectedRef.current, workActivities, isUiOpen: () => !!uiRef.current, isSessionListOpen: () => tabRef.current, onTab: setTabOpen, onTabSelect: (i) => {
```

</details>

#### 缺口

- 未验证浏览器性能、指针支持和异常恢复
  **影响**：无法确定低端机或触屏可用性
  **进一步探讨**：用隔离宿主和浏览器记录帧、退出与恢复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能力箱与社区箱是否具有真实宿主副作用？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

能力设置会改变当前活跃 agent 的宿主 tools 限制。入口先核对已知全局工具集合，不接受受特殊处理的工具，重应用时先释放之前的限制；按会话存储资格并在创建事件恢复。对宿主不可见或不是活跃会话时会拒绝操作；这是持续操作配置，不能从图形图标判断实际权限边界。社区箱先获取并缓存目录，收集条目后安装准备只生成限时确认；确认始终输出 dry-run，提示另走 Guardian 阶段，不调用 CLI 或改 profile。目录标题和风险表述不能代替独立安装判断。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:149-170](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/index.js#L149-L170)

会话能力保存与宿主限制实际实现。

<details>
<summary>查看原文（22行）</summary>

```text
  const persistCapabilities = async () => {
    const sessions = Object.fromEntries([...disabled].map(([id, set]) => [id, [...set].sort()]));
    await mkdir(dirname(capabilityFile), { recursive: true });
    await writeFile(capabilityFile, JSON.stringify({ version: 1, sessions }, null, 2), "utf8");
  };
  const persistCommunity = async () => {
    await mkdir(dirname(communityFile), { recursive: true });
    await writeFile(communityFile, JSON.stringify({ version: 1, ...community }, null, 2), "utf8");
  };
  const agentFor = (id) => {
    const agent = ctx.agents.get(id);
    if (!agent) throw new Error(`session agent not live: ${id}`);
    return agent;
  };
  const applyMask = (id) => {
    liveDisposers.get(id)?.dispose?.();
    liveDisposers.delete(id);
    const known = new Set(ctx.tools.schemas().map((item) => item.name));
    const deny = [...disabled.get(id) || []].filter((toolName) => known.has(toolName) && toolName !== "run_code");
    if (!deny.length) return;
    const agent = agentFor(id);
    liveDisposers.set(id, { agent, dispose: agent.ctx.tools.restrict({ deny }) });
```

</details>

**依据 2 · 源码核查**：[lib/index.js:228-249](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/index.js#L228-L249)

RPC 改变已知工具的限制范围。

<details>
<summary>查看原文（22行）</summary>

```text
  const disposeRpc = ctx.connection.rpc.handle(
    CHANNEL,
    async (endpoint, payload = {}) => {
      await ready;
      if (!active) return fail("minecraft-ui is no longer active");
      try {
        const sessionId = String(payload.sessionId || "");
        if (endpoint === "capabilities.list") {
          if (!sessionId) throw new Error("sessionId required");
          applyMask(sessionId);
          return ok({ items: listCapabilities(sessionId) });
        }
        if (endpoint === "capabilities.set") {
          if (!sessionId) throw new Error("sessionId required");
          const id = String(payload.id || "");
          const known = new Set(ctx.tools.schemas().map((item) => item.name));
          if (!known.has(id) || id === "run_code") throw new Error(`capability is not restrictable: ${id}`);
          const set = disabled.get(sessionId) || /* @__PURE__ */ new Set();
          payload.enabled ? set.delete(id) : set.add(id);
          disabled.set(sessionId, set);
          applyMask(sessionId);
          await persistCapabilities();
```

</details>

**依据 3 · 源码核查**：[lib/index.js:278-317](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/index.js#L278-L317)

收集和 dry-run 确认可达结果。

<details>
<summary>查看原文（40行）</summary>

```text
        if (endpoint === "community.collection.claim") {
          const id = String(payload.id || "");
          const data = await loadCatalog();
          if (!data.items.some((item) => item.id === id)) throw new Error("plugin is not in curated catalog");
          if (!community.collected.includes(id)) community.collected.push(id);
          await persistCommunity();
          return ok({ claimed: true, id });
        }
        if (endpoint === "community.install.prepare") {
          const id = String(payload.id || "");
          const data = await loadCatalog();
          const plugin = data.items.find((item) => item.id === id);
          if (!plugin || !community.collected.includes(id)) throw new Error("collect this curated plugin first");
          const token = `install-${Date.now()}-${Math.random().toString(36).slice(2)}`;
          installTokens.set(token, {
            id,
            command: plugin.installCommand,
            expires: Date.now() + settings.confirmationTtlMs
          });
          return ok({
            token,
            plugin,
            command: plugin.installCommand,
            mode: "dry-run",
            requiresGuardian: true,
            warnings: ["\u7B2C\u4E09\u65B9\u63D2\u4EF6\u4F1A\u5728 Host \u4E2D\u6267\u884C\u4EE3\u7801", "\u5019\u9009\u63D2\u4EF6\u5FC5\u987B\u7ECF\u8FC7 Guardian stage \u4E0E canary", ...plugin.riskFlags]
          });
        }
        if (endpoint === "community.install.confirm") {
          const token = String(payload.token || "");
          const row = installTokens.get(token);
          installTokens.delete(token);
          if (!row || row.expires < Date.now()) throw new Error("install confirmation expired");
          return ok({
            status: "dry-run",
            id: row.id,
            command: row.command,
            requiresGuardian: true,
            message: "\u672A\u4FEE\u6539\u4EFB\u4F55 profile\uFF1B\u8BF7\u901A\u8FC7 Guardian stage/canary \u5B89\u88C5\u5019\u9009\u63D2\u4EF6\u3002"
          });
```

</details>

**依据 4 · 源码核查**：[lib/index.js:326-347](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/index.js#L326-L347)

agent 与插件卸载清理。

<details>
<summary>查看原文（22行）</summary>

```text
  const offCreated = ctx.on("agent/created", ({ agent }) => {
    ready.then(() => {
      if (active && disabled.has(agent.sessionId)) applyMask(agent.sessionId);
    }).catch(() => {
    });
  });
  const offDisposed = ctx.on("agent/disposed", ({ agent }) => {
    const row = liveDisposers.get(agent.sessionId);
    if (row?.agent === agent) {
      row.dispose();
      liveDisposers.delete(agent.sessionId);
    }
  });
  return () => {
    active = false;
    for (const controller of requests) controller.abort();
    requests.clear();
    disposeRpc?.();
    offCreated?.();
    offDisposed?.();
    for (const row of liveDisposers.values()) row.dispose();
    liveDisposers.clear();
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 体验和常规工作之间怎样切换才可验证？

**研究主题**：效果与总成本、采用判断

#### 完整回答

用于个人演示或偏好体素视图、已经了解宿主工作流的人，可以在测试 profile 选择少数活跃任务验证房间对象与真实会话是否一致。如果需要快速定位较多活跃任务、移动设备输入或稳定自动化，原生列表更短而且覆盖超过六个对象。接入需保留 Web 环境与浏览器输入能力，运行期负担来自 3D 绘制与双份场景/宿主状态，未测资源。关闭后应核对原生菜单与会话工具状态，重要权限由宿主配置确认。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:117-136](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/README.md#L117-L136)

作者区分体素交互与宿主工作台。

<details>
<summary>查看原文（20行）</summary>

```text
## 功能

### 方块世界

- 基于 Three.js 的第一人称体素世界。
- 可移动、跳跃、疾跑、潜行、挖掘、放置方块和切换快捷栏。
- 世界差异、玩家位置、背包、箱子与选择状态可持久化。
- 方块破坏后生成世界掉落物，包含弹出、下落、旋转、拾取延迟和靠近自动拾取。
- 背包空间不足时，未能拾取的剩余数量继续留在世界中。

### 原生 DSH 工作台

按 `G` 或使用室内工作台进入 Minecraft 风格的原生 DSH 界面：

- Workspace / Project 文件夹展开、收起和排序。
- 新建、打开、重命名、Fork、归档 Session。
- 原生“对话 / 轨迹”视图和历史分页。
- 原生 Composer、Queue、Steer、Stop、Slash Command 与附件逻辑。
- 原生权限模式、审批、模型、推理强度、Context 和 Token 统计。
- 额外提供 3×3 合成面板，但不替代原生会话功能。
```

</details>

**依据 2 · 源码核查**：[lib/client.js:28882-28884](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/client.js#L28882-L28884)

限制运行对象数量。

```text
function runningWorkList(rows = [], snapshots = /* @__PURE__ */ new Map(), limit = 6) {
  return rows.filter((row) => row?.running).sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0)).map((row) => deriveRunningWork(row, snapshots.get(row.id))).filter(Boolean).slice(0, limit);
}
```

**依据 3 · 源码核查**：[client/src/index.jsx:17-28](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/client/src/index.jsx#L17-L28)

覆盖层退出路径结点。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.effect(() => {
    const old = document.querySelector('style[data-plugin-css="minecraft-ui/game"]');
    if (old) old.remove();
    const tag = document.createElement("style");
    tag.dataset.pluginCss = "minecraft-ui/game";
    tag.textContent = CSS;
    document.head.appendChild(tag);
    document.body.classList.add("minecraft-game-active");
    const blockContextMenu=event=>{if(event.target?.closest?.(".mc-game-root"))event.preventDefault()};document.addEventListener("contextmenu",blockContextMenu,true);
    return () => { document.removeEventListener("contextmenu",blockContextMenu,true);document.body.classList.remove("minecraft-game-active"); tag.remove(); };
  }, "minecraft-ui: game stylesheet");
  ctx.effect(() => ctx.slots.inject("shell.overlay", () => ctx.slots.register({ name: "shell.overlay", id: "minecraft-world", order: -1000 }, (props) => React.createElement(MinecraftBoundary, null, React.createElement(MinecraftRoot, { ...props, services })))), "minecraft-ui: world overlay on native shell");
```

</details>

**依据 4 · 源码核查**：[lib/index.js:339-347](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/index.js#L339-L347)

程序注销限制与挂载。

```text
  return () => {
    active = false;
    for (const controller of requests) controller.abort();
    requests.clear();
    disposeRpc?.();
    offCreated?.();
    offDisposed?.();
    for (const row of liveDisposers.values()) row.dispose();
    liveDisposers.clear();
```

#### 缺口

- 缺少资源和多会话切换成本对照
  **影响**：不能量化采用价值
  **进一步探讨**：测同工作负载在低端设备和桌面通过两种界面找到任务的时间。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 场景对象能否帮助更快找出真正需要干预的任务？

**研究主题**：新假设与验证

#### 完整回答

未来可让报告只把等待真审批和失败的任务分组突出，保留原生列表入口。当前以运行及最后更新时间为基础，活动工具优先，紧急程度不等于最近更新时间。对相同通知任务，用人工盲评比较场景默认视图、原生列表和状态优先视图，各自测识别时间、遗漏审批次数及误开会话。若场景动作没有改善识别或限制导致重要任务被隐藏，则保留原生入口为主。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:28869-28884](https://github.com/TFboy1/dsh-minecraft-ui/blob/ec5313b87f8688b82421f124cc2f3887c84b3a8c/lib/client.js#L28869-L28884)

运行对象选择条件和优先顺序。

<details>
<summary>查看原文（16行）</summary>

```text
function deriveRunningWork(summary, snapshot) {
  if (!summary?.running) return null;
  const calls = snapshot?.runningCalls || [], call = calls.at(-1);
  if (call) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: `\u5DE5\u5177 \xB7 ${call.name || "Tool"}`, toolName: call.name || "", kind: "tool", callId: call.callId || "" };
  const partial = [...snapshot?.partial?.blocks || []].reverse().find((block) => textOf(block) || block?.name);
  const partialProgress = blockProgress(partial);
  if (partialProgress) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: partialProgress, kind: partial?.kind || partial?.type || "progress" };
  const pending = (snapshot?.pending || []).at(-1);
  if (pending) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: pending.kind === "approval" ? "\u7B49\u5F85\u64CD\u4F5C\u6279\u51C6" : pending.kind === "question" ? "\u7B49\u5F85\u56DE\u7B54\u95EE\u9898" : `\u7B49\u5F85 \xB7 ${pending.kind || "\u4EA4\u4E92"}`, kind: "waiting" };
  if (snapshot?.queue?.length) return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: `\u961F\u5217 \xB7 ${snapshot.queue.length} \u6761\u6D88\u606F`, kind: "queue" };
  const latest = nodeProgress((snapshot?.nodes || []).at(-1));
  return { sessionId: summary.id, title: summary.displayTitle || summary.id, progress: latest || "\u6B63\u5728\u5904\u7406\u5DE5\u4F5C", kind: "running" };
}
function runningWorkList(rows = [], snapshots = /* @__PURE__ */ new Map(), limit = 6) {
  return rows.filter((row) => row?.running).sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0)).map((row) => deriveRunningWork(row, snapshots.get(row.id))).filter(Boolean).slice(0, limit);
}
```

</details>

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
