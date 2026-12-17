# billion-context

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[00a9b42](https://github.com/ranxianglei/billion-context/tree/00a9b423b5067f3f8504c73b11411e4b8e42116d)

<!-- BEGIN META -->
[![GitHub ★ 9,480](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C480&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ranxianglei/billion-context) [![npm 30d 3,470,864](https://img.shields.io/static/v1?label=npm+30d&message=3%2C470%2C864&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
<!-- END META -->

> **功能**：在长会话中按范围压缩历史，支持查找和回读压缩块。

> **亮点**：按块记下压缩前的材料，让开发者能在会话内回查某段讨论。代理还能在提交前拒绝没有净缩减的候选。[Q03](#research-q03)

> **主要限制**：回执里的 full 反映请求选项。缓存与消息都缺失时，即使出现这一标记，正文仍可能只剩摘要。[Q04](#research-q04)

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
  - [Q01 · 插件怎样接管压缩，关闭主入口能恢复原状吗？](#detail-section-11)
  - [Q02 · 宿主工具如何找到本次迁移会话，哪些错误会暴露？](#detail-section-12)
  - [Q03 · 一段历史什么时候才换成摘要，原文留下多少？](#detail-section-13)
  - [Q04 · 回读显示 full 可以作为验收原件吗？](#detail-section-14)
  - [Q05 · 谁值得承担试用和恢复成本，怎样判断应当退出？](#detail-section-15)
  - [Q06 · 给回执增加来源标记能否减少误引？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复迁移接口的开发者可用压缩块定位早期约束，再与独立规范核对。[Q05](#research-q05)

手工维护原始规范节选容易逐字复核，代价是切换任务时反复挑选材料。宿主基础压缩也能缩短历史，这里可单独请求某个块。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 范围压缩 | 缩短会话材料 | 需有效会话，可能拒绝无净缩减的范围 |
| 整块回读 | 找回早期讨论 | 缺失时可退回摘要 |
| 状态命令 | 区分代理失联与未检测到代理 | 不能证明内容完整 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 配置及工具、命令、代理服务 | 原生接入必需 | 注册工具与门控 | 预设或工具无法就绪，兼容版本未测 |
| 本地代理与模型路由 | 执行必需 | 建立会话历史 | 可能出现未知会话，模型费用未知 |
| 原始规范和可恢复配置 | 本次试用必需 | 核对与退出 | 无从确认原文或恢复原命令 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员复制配置并保留原件 | 确认可独立启动 |
| 加载 | 在副本添加根包并启动 DSH | 创建会话，检查 acp 状态 |
| 执行 | 开发者压缩长讨论再按块回读 | 检查条数和正文，失败回看原件 |
| 验收 | 比对兼容条款并切回原配置 | 条款齐全且原命令恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 代理与试调用资源 | 管理员配置路由 | 单价和耗时未知 |
| 持续使用 | 摘要、回读令牌和缓存空间 | 开发者核对条款 | 缓存增长未量化 |
| 失败恢复 | 重跑模型请求 | 排查会话与恢复原配置 | 重试次数未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 历史缩短 | 检查局部净变化 | 整次交付费用 |
| 原文核验 | 可回读缓存视图 | 缓存缺失时的完整率 |

> **思考**：回执里的 full 反映请求选项。缓存与消息都缺失时，即使出现这一标记，正文仍可能只剩摘要。[Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：按块记下压缩前的材料，让开发者能在会话内回查某段讨论。代理还能在提交前拒绝没有净缩减的候选。[Q03](#research-q03)

将门控服务与业务入口分开，可让关闭主功能的预设继续取得依赖。移植时必须同时检查宿主内部配置钩子、静态命令补丁以及服务发布顺序。

<a id="detail-section-5"></a>

### 1.4 主要限制

回执里的 full 反映请求选项。缓存与消息都缺失时，即使出现这一标记，正文仍可能只剩摘要。[Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先记录原配置下的命令和验收结果，再在副本中压缩一段包含例外条款的讨论。核对条数、实际正文和恢复后的命令，任何一项异常就停止扩大试用。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已从源码查到分块与回退分支。来源提示属于待验证设计，节费和宿主兼容性未实测。

- 已检查：作者 README、包清单、源码路径 package.json、dsh.bundle.patch.yml、src/agent/dsh-native.ts、src/agent/dsh-compaction-gate.ts、src/agent/dsh-compaction-disable.ts、src/agent/shared.ts、src/server/admin.ts、src/plugin.ts、src/loop/core.ts、src/external-summary-compress.ts、src/stream.ts、src/decompress-shared.ts、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖 DSH 原生服务、普通范围压缩与整块回读。未穷举独立摘要服务、跨会话恢复、存储持久性和网页交互。
- 下一步：对同一份迁移清单记录误引、费用和耗时，再用缓存缺失样例比较来源提示的影响。

**分析版本**

- **仓库**：[ranxianglei/billion-context](https://github.com/ranxianglei/billion-context)
- **版本号**：0.1.219（[固定提交 00a9b42](https://github.com/ranxianglei/billion-context/tree/00a9b423b5067f3f8504c73b11411e4b8e42116d)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验给回执附上正文来源，观察审阅者能否少把摘要当成原件。若误引不降，保留人工核对。[Q06](#research-q06)

对同一份迁移清单记录误引、费用和耗时，再用缓存缺失样例比较来源提示的影响。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 252 | 41467 | — | — | 857247 |
| .mjs | source | 116 | 26495 | 18887 | 6363 | — |
| .ts | source | 489 | 239237 | 155758 | 73841 | — |
| .ts | test | 1773 | 475216 | 392413 | 57549 | — |
| .mjs | test | 5 | 863 | 644 | 205 | — |
| .md | test | 1 | 359 | — | — | 2707 |
| .mts | example | 2 | 85 | 71 | 16 | — |
| .mjs | example | 1 | 21 | 16 | 4 | — |
| .ts | example | 2 | 77 | 54 | 20 | — |
| .md | example | 1 | 34 | — | — | 545 |
| .js | source | 1 | 628 | 612 | 26 | — |

</details>

**活跃度**

[![Issue 未关闭 1,343](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1%2C343&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 995](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=995&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 390](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=390&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 开发者能否在长会话迁移接口时找回早期验收条件，并在失败时安全切回原配置？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件怎样接管压缩，关闭主入口能恢复原状吗？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

在独立 DSH 配置中加入根包后，加载器按清单挂入原生服务和独立门控。前者需要工具、命令和代理服务，启动时声明接管压缩。门控本身没有必需注入项，它先接入配置解析，再发布预设等待的服务。只有接管声明生效且解析结果含嵌套压缩行时才改写插件树。这样可以覆盖按顶层 ID 改不到的预设，但依赖宿主内部钩子。加载器可选检查只在能枚举行时告警，静默不能证明配置正确。

冷启动时主入口若选择关闭，会在声明前返回。此时门控允许嵌套配置原样通过，但顶层自动压缩和手动命令仍受静态补丁影响。直接禁用门控还会让依赖它的预设缺少服务。退出时应切回原配置，重启并逐项验证新建会话、自动压缩和手动命令。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:7-11](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/package.json#L7-L11)

根与门控分别导出。

```text
  "exports": {
    ".": "./dist/agent/dsh-native.js",
    "./server": "./dist/agent/opencode-native.js",
    "./dsh": "./dist/agent/dsh-native.js",
    "./dsh-compaction-gate": "./dist/agent/dsh-compaction-gate.js",
```

**依据 2 · 源码核查**：[package.json:123-126](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/package.json#L123-L126)

清单声明补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./dsh.bundle.patch.yml"
    },
```

**依据 3 · 源码核查**：[dsh.bundle.patch.yml:21-28](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/dsh.bundle.patch.yml#L21-L28)

双入口及自动压缩设置。

```text
- insert:
    - id: bili-native
      name: billion-context
    - id: bili-compaction-gate
      name: billion-context/dsh-compaction-gate
- id: compaction-basic
  config:
    auto: false
```

**依据 4 · 源码核查**：[dsh.bundle.patch.yml:38-50](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/dsh.bundle.patch.yml#L38-L50)

命令禁用和预设依赖独立存在。

<details>
<summary>查看原文（13行）</summary>

```text
- id: command-compact
  disabled: true
# #3354: keep in sync with writeDshAcpPatch in src/launcher.ts — entry inject
# lists are REPLACED by patches, not concatenated; if a future dsh ships its
# own inject list on these entries, merge manually in BOTH layers.
- id: preset-standard
  inject: [biliBasicCompactionPolicy]
- id: preset-ptc
  inject: [biliBasicCompactionPolicy]
- id: preset-minimal
  inject: [biliBasicCompactionPolicy]
- id: preset-cordis
  inject: [biliBasicCompactionPolicy]
```

</details>

**依据 5 · 源码核查**：[src/agent/dsh-native.ts:85-85](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-native.ts#L85-L85)

主入口所需服务。

```text
export const inject = ["tools", "commands", "agents"];
```

**依据 6 · 源码核查**：[src/agent/dsh-native.ts:2149-2165](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-native.ts#L2149-L2165)

关闭分支早于声明。

<details>
<summary>查看原文（17行）</summary>

```text
export async function apply(ctx: PluginContext): Promise<void> {
    const plan = planNativeDsh(process.env);
    if (plan.mode === "off") return;
    // #3616: a fresh activation is a fresh origin world — in-flight recoveries
    // from the previous world are superseded here (their late landings must not
    // write this world's register/state). Off-mode arms nothing and bumps
    // nothing: invalidating recoveries on a kill-switch could strand the lane.
    originGen += 1;

    // #3354/#3662: declare that THIS process owns compression so the always-on
    // gate entry's load-time overlay (#3354) actually disables the web-profile
    // preset instances no patch layer can address by id (#1772/#2360). The
    // declaration — not the registration — is what's gated on plan.mode: a
    // kill-switched or disabled bili-native never declares, and the gate then
    // leaves every row stock while its service still lets the presets boot
    // (disabling the plugin must not brick session creation, #3662).
    declareDshCompactionActive();
```

</details>

**依据 7 · 源码核查**：[src/agent/dsh-compaction-gate.ts:29-46](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-compaction-gate.ts#L29-L46)

独立门控可选读取加载器并告警。

<details>
<summary>查看原文（18行）</summary>

```text
export const name = "bili-compaction-gate";
export const inject: string[] = [];

/** Boot-time alarm text for a profile whose host-plane override is gone
 *  (null = the declaration survived, or the row is stock-disabled). */
export function hostPlaneWarningFor(inner: LoaderFace): string | null {
    const entries = inner.loader?.entries?.();
    if (entries === undefined) return null;
    const lost = hostPlaneRowsMissingAutoFalse(entries);
    return lost.length === 0 ? null : hostPlaneOverrideLostWarning(lost);
}

export function apply(ctx: GateContext): void {
    registerCompactionDisable(ctx);
    ctx.inject?.(["loader"], (inner) => {
        const warning = hostPlaneWarningFor(inner);
        if (warning !== null) logHostEvent("warn", "bili-compaction-gate", warning);
    });
```

</details>

**依据 8 · 源码核查**：[src/agent/dsh-compaction-disable.ts:330-351](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-compaction-disable.ts#L330-L351)

接管判定与结构匹配均成立才改配置，之后提供服务。

<details>
<summary>查看原文（22行）</summary>

```text
        ctx.on("internal/config", function (fiber: unknown, next: () => unknown): unknown {
            const resolved = next();
            // #3662: honor the process verdict — without an active declaration
            // from bili-native every row passes through stock.
            if (!isDshCompactionActive()) return resolved;
            // #4147: match STRUCTURALLY, not by entry name — custom presets run
            // their compaction inside nested rows under their own entry, and a
            // name filter leaves exactly those armed. Rewrite only when the
            // tree actually nests a compaction row, so unrelated entries keep
            // their resolved config object identity.
            const config = (resolved ?? {}) as { plugins?: unknown };
            if (!Array.isArray(config.plugins)) return resolved;
            const compactionRows = countCompactionRows(config.plugins);
            if (compactionRows === 0) return resolved;
            const rawName = entryNameOf(fiber);
            const entryName = typeof rawName === "string" ? rawName : "unnamed-entry";
            noteGateCoverage(entryName.slice(0, 120), compactionRows, entryName === DSH_AGENT_PRESET_PACKAGE);
            return { ...config, plugins: disableBasicCompaction(config.plugins) };
        }, { global: true });
    }
    // Publish only after the middleware is registered; the host owns both lifetimes.
    ctx.reflect?.provide?.(BILI_COMPACTION_DISABLE_SERVICE, Object.freeze({ owner: "billion-context", issue: "#3354" }));
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主工具如何找到本次迁移会话，哪些错误会暴露？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

接口迁移跨多轮时，模型要查的是发起调用的会话。原生工具执行时重读代理地址，从执行上下文取会话号，再携带调用标识与取消信号发送请求。代理未就绪和缺失会话号都会在转发前失败，业务失败则由宿主收到异常。地址可随代理恢复而变，但已有会话号仍可能没有对应模型流量，尤其在传输绕过拦截时。遇到未知会话应核对同一轮模型请求与代理日志，再决定是否重试。

服务端将提前断开转成取消信号，正常结束不触发。工具处理器使用会话配置，有原始历史时额外传入压缩视图。信号传到压缩分支能让下游感知放弃，无法据此推算已发请求会获退款或所有状态都会撤销。

#### 证据与依据

**依据 1 · 源码核查**：[src/agent/dsh-native.ts:1074-1076](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-native.ts#L1074-L1076)

宿主注册工具定义。

```text
                // registration survives it (#3380).
                owner.ctx.tools.register(definition);
            } catch (err) {
```

**依据 2 · 源码核查**：[src/agent/dsh-native.ts:985-1000](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-native.ts#L985-L1000)

执行期取得地址、会话并传播错误。

<details>
<summary>查看原文（16行）</summary>

```text
        execute: async (args, exec) => {
            // #983: read the LIVE base — a respawn after a proxy death moves
            // the origin, and a captured base would keep firing at a dead port.
            const base = register.base;
            if (base === undefined) {
                throw new Error("bili: proxy is down — recovery in progress, retry shortly");
            }
            const sid = exec.agent?.session?.id;
            if (typeof sid !== "string" || sid.length === 0) {
                throw new Error(`bili tool ${tool.name} requires an owning agent session`);
            }
            const out = await forwardTool(base, sid, tool.name, args, exec.signal, true, exec.callId);
            // #2204: dsh tool results are plain strings — a business failure
            // throws so the host renders an error, not success text.
            if (out.failed) throw new Error(out.text);
            return out.text;
```

</details>

**依据 3 · 源码核查**：[src/agent/shared.ts:389-397](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/shared.ts#L389-L397)

工具 POST 和响应检查。

```text
    const { ok, status, json } = await fetchJson(`${proxyBase}/__bili/plugin/tool`, {
        method: "POST",
        headers: { "content-type": "application/json" },
        body: JSON.stringify(body),
    }, effectiveToolTimeoutMs(proxyBase, tool), signal);
    const data = json as { ok?: boolean; result?: string; error?: string; outcome?: unknown; blocksCreated?: unknown } | undefined;
    if (!ok || !data?.ok) {
        throw new Error(`bili proxy tool ${tool} failed (${status}): ${data?.error ?? "unknown error"}`);
    }
```

**依据 4 · 源码核查**：[src/server/admin.ts:965-981](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/server/admin.ts#L965-L981)

非正常结束触发取消。

<details>
<summary>查看原文（17行）</summary>

```text
    if (req.method === "POST" && req.url === "/__bili/plugin/tool") {
        try {
            const body = await readBody(req);
            const webOrigin = `http://${opts.host === "0.0.0.0" ? "localhost" : opts.host}:${req.socket?.localPort ?? opts.port}`;
            // #8146: the CALLER's cancellation must reach the tool execution.
            // A host-side tool timeout (the OpenCode host gives up on a slow
            // tool call) closes the request without a reply; without a signal
            // the proxy keeps summarizing for a caller that is gone — the
            // tokens are spent, the shared summary queue slot stays held, and
            // the failure the caller never saw cannot count toward the
            // consecutive-failure protection. The controller fires only on a
            // PREMATURE close (a normal reply sets writableEnded first).
            const caller = new AbortController();
            res.on("close", () => {
                if (!res.writableEnded) caller.abort();
            });
            return await handlePluginTool(body.toString("utf8"), res, { core, config, log, webOrigin, inlineLane: opts.inlineLane === true, signal: caller.signal });
```

</details>

**依据 5 · 源码核查**：[src/plugin.ts:2646-2650](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/plugin.ts#L2646-L2650)

未知会话与代理流量缺失的提示。

```text
            ok: false,
            error: !entry
                ? "unknown plugin conversation (no model request has arrived with this conversation id yet — if your messages ARE still reaching the model, its LLM transport may be bypassing this proxy's fetch interception (SDK-injected fetch / non-global dispatcher), the host's attribution may have left this traffic unclaimed by the proxy, or the id may be stale after a host resume; check bili.log for processTurn lines)"
                : "unknown plugin conversation (id registered but its session is not resident in this proxy instance — a fresh model request re-binds it)",
        }));
```

**依据 6 · 源码核查**：[src/plugin.ts:2719-2734](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/plugin.ts#L2719-L2734)

使用有效配置并传递原始视图及信号。

<details>
<summary>查看原文（16行）</summary>

```text
            const toolResult = await executeProxyToolAsync(tool, args, {
                core: deps.core,
                // #833: run proxy tools under the session's last resolved Config
                // (same values the wire path used), not the base kernelConfig.
                config: effectiveConfig(session, deps.config),
                messages,
                // #2627: compress against the RAW history, not the processed
                // outbound view — on the Responses wire that view carries the
                // synthetic acp_turn_sep_* ordering separators, which would be
                // registered into new blocks' coverage and read back as
                // permanent drift against the client's unchanged history
                // (same split as the relay loop ctx).
                compressMessages: mem && mem.original.length > 0 ? stampEgressSeqs(getStore()?.egressOpLogStore(), session.id, mem.original) : undefined,
                session,
                log: (m) => deps.log("info", `[${session.id}] [plugin] ${m}`),
            }, callId, undefined, deps.signal);
```

</details>

**依据 7 · 源码核查**：[src/loop/core.ts:455-457](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/loop/core.ts#L455-L457)

压缩进入可配置路径。

```text
    if (toolName !== "compress") return executeProxyTool(toolName, args, ctx, callId, rawArguments);
    const input = typeof rawArguments === "string" && rawArguments.length > 0 ? rawArguments : args;
    return applyConfiguredCompression(input, ctx, callId, signal);
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 一段历史什么时候才换成摘要，原文留下多少？

**研究主题**：功能与机制、贡献与相对优势、效果与总成本

#### 完整回答

未配置独立摘要计划时，代理解析范围，把当前状态与消息交给内核。它记录原块和摘要，对新块用覆盖的令牌量减去摘要估计量，重折叠则比较摘要变化。满足新建块和触及块条件而总净缩减不为正时，在状态赋值前返回拒绝。把一条短接口约束扩写成长解释，可能只得到拒绝回执。

提交后，缓存环节跳过已有块。对新块分别收集单层和完整视图，至少一项有内容才写缓存，相同视图只保存一份。相比复制整段聊天到交接文档，块号能提供会话内的回查位置，代价是保留材料并维护索引。净缩减只度量局部估算，不含生成摘要、再次读取和前缀缓存变化的价格。

#### 证据与依据

**依据 1 · 源码核查**：[src/external-summary-compress.ts:48-52](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/external-summary-compress.ts#L48-L52)

无独立计划时进入范围处理。

```text
        return compressResult(`[Compression FAILED: external summary configuration is invalid. Nothing compressed. ${advice}]${guard}`, "refused", 0);
    }
    if (!plan) return applyRanges(parseCompressInput(input, callId), ctx);
    const parsed = parseCompressInput(withOptionalSummaries(input), callId);
    if (parsed.ranges.length === 0) return applyRanges(parsed, ctx);
```

**依据 2 · 源码核查**：[src/stream.ts:1576-1584](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/stream.ts#L1576-L1584)

内核输入及比较基线。

```text
        const res = ctx.core.applyCompression({
            ranges,
            messages: ctx.compressMessages ?? ctx.messages,
            state: ctx.session.state,
            config: ctx.config,
        });
        const beforeIds = new Set(ctx.session.state.blocks.map((b) => b.blockId));
        const beforeSummaries = new Map(ctx.session.state.blocks.map((b) => [b.blockId, b.summary] as const));
        const r = res.result;
```

**依据 3 · 源码核查**：[src/stream.ts:1657-1669](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/stream.ts#L1657-L1669)

按块累积差值及拒绝条件。

<details>
<summary>查看原文（13行）</summary>

```text
        let netDelta = 0;
        let touchedBlocks = 0;
        for (const b of res.state.blocks) {
            const prev = beforeSummaries.get(b.blockId);
            if (prev === undefined) {
                touchedBlocks += 1;
                netDelta += b.compressedTokens - defaultCountTokens(b.summary);
            } else if (prev !== b.summary) {
                touchedBlocks += 1;
                netDelta += defaultCountTokens(prev) - defaultCountTokens(b.summary);
            }
        }
        if (r.blocksCreated > 0 && touchedBlocks > 0 && netDelta <= 0) {
```

</details>

**依据 4 · 源码核查**：[src/stream.ts:1683-1687](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/stream.ts#L1683-L1687)

拒绝先于状态替换。

```text
            ctx.log(`[acp-proxy: compress REFUSED ${detail} — no net shrink (net delta=${netDelta} tok across ${touchedBlocks} touched block(s)); state left uncommitted, prefix cache untouched]`);
            const receipt = `[Compression refused: no net shrink — the summary you supplied is not smaller than the range it replaces (${netDesc}). Nothing was folded: no block was created and the context prefix/cache were left untouched.${revNote} Do not re-issue this same range and summary; supply a much shorter summary for the range, target a larger span so the summary shrinks it, or continue your task without compressing.${repeatGuard !== "" ? " " + repeatGuard : ""}]`;
            return compressResult(receipt, "refused", 0, "gate:no-net-shrink");
        }
        ctx.session.state = res.state;
```

**依据 5 · 源码核查**：[src/stream.ts:1709-1721](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/stream.ts#L1709-L1721)

有内容的新块才缓存视图。

<details>
<summary>查看原文（13行）</summary>

```text
        const contentSource = ctx.messages.length > 0 ? ctx.messages : (ctx.compressMessages ?? ctx.messages);
        for (const b of res.state.blocks) {
            if (beforeIds.has(b.blockId)) continue;
            const full = collectBlockContent(res.state, b, contentSource, { full: true });
            const one = collectBlockContent(res.state, b, contentSource, { full: false });
            if (full.count > 0 || one.count > 0) {
                const sameView = one.text === full.text && one.count === full.count;
                cacheBlockContent(ctx.session, b.blockId, {
                    one: sameView ? null : { text: one.text, count: one.count },
                    full: { text: full.text, count: full.count },
                });
            }
        }
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 回读显示 full 可以作为验收原件吗？

**研究主题**：缺陷与关键质疑、功能与机制、工程质量与复用

#### 完整回答

不能。以本会话普通整块回读为例，客户端压缩前的归档块会明确失败，指定范围另走分支。可读块命中缓存时按请求选择视图，未命中则从可用消息重新收集，收集文本为空仍会用摘要填正文。回执中的 full 取决于请求参数，条数取自收集结果。即使看到 full，也可能同时看到零条和非空摘要。

指定文件或长正文可能只返回文件位置。内联路径还区分活动状态，非活动块直接成功，活动块可标记已恢复并提示重折叠。该标记便于后续编辑，但不能确认接口约束没有损失。验收时必须打开实际正文，逐字比对原规范中的否定词、例外和数值。

#### 证据与依据

**依据 1 · 源码核查**：[src/loop/core.ts:474-476](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/loop/core.ts#L474-L476)

回读分派。

```text
    if (toolName === "decompress") {
        return resolveDecompress(args, ctx);
    }
```

**依据 2 · 源码核查**：[src/decompress-shared.ts:209-218](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/decompress-shared.ts#L209-L218)

归档和区间分流。

<details>
<summary>查看原文（10行）</summary>

```text
    const archived = preCompactionArchiveOf(ctx.session);
    if (archived[blockId] !== undefined) {
        return toolFail(`[decompress FAILED: block ${blockId} is a pre-compaction archive — its content was in the history BEFORE the client's native compaction and is no longer reachable (replaced by the client's compaction summary). decompress is unavailable for archived blocks.]`);
    }
    // #1712: blank/whitespace range fields mean "unspecified" — hosts and models
    // emit "" for optional fields, and treating that as a range request produced
    // an unsatisfiable retry loop (fill in a real range → refused in plugin mode).
    if (hasRangeArgs(args)) {
        return resolveDecompressRange(args, ctx, block);
    }
```

</details>

**依据 3 · 源码核查**：[src/decompress-shared.ts:221-236](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/decompress-shared.ts#L221-L236)

缓存、重新收集与摘要回退。

<details>
<summary>查看原文（16行）</summary>

```text
    const cached = blockContentSnapshot(ctx.session.blockContents, block);
    let body: string;
    let count: number;
    if (cached) {
        // Honor the full flag: `one` = direct msgs + nested child summaries,
        // `full` = all original messages. Returning the cached full text
        // unconditionally would break the default one-level semantics.
        // `one === null` means the two views were byte-identical at cache
        // time and deduped to one copy (#401).
        const view = full ? cached.full : (cached.one ?? cached.full);
        body = view.text;
        count = view.count;
    } else {
        const collected = collectBlockContent(ctx.session.state, block, ctx.compressMessages ?? ctx.messages, { full });
        body = collected.text || block.summary;
        count = collected.count;
```

</details>

**依据 4 · 源码核查**：[src/decompress-shared.ts:247-259](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/decompress-shared.ts#L247-L259)

标题和文件分支。

<details>
<summary>查看原文（13行）</summary>

```text
    const header = `[Block ${blockId} content — ${count} item(s)${full ? ", full" : ""}]`;
    const toFileOut = toFilePointer(args, ctx, header, body);
    if (toFileOut !== null) return toFileOut;
    const safeBlockId = blockId.replace(/[^a-zA-Z0-9_-]/g, "-");
    const outPath = body.length > 10000 ? join(tmpdir(), `acp-decompress-${safeBlockId}-${randomUUID()}.txt`) : null;
    if (outPath) {
        try {
            mkdirSync(dirname(outPath), { recursive: true });
            writeFileSync(outPath, body, { encoding: "utf8", mode: 0o600, flag: "wx" });
            trackedTempFiles.push({ path: outPath, mtimeMs: Date.now() });
            reapTempFiles();
            return toolOk(`${header}\nContent (${body.length} chars) written to: ${outPath}\nUse the read tool to access it.`);
        } catch (e) {
```

</details>

**依据 5 · 源码核查**：[src/decompress-shared.ts:273-284](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/decompress-shared.ts#L273-L284)

内联成功与状态更新。

<details>
<summary>查看原文（12行）</summary>

```text
    if (!block.active) return toolOk(`${header}\n${body}`);
    // The kernel result is idempotent — a repeat restore recomputes the same
    // span, so the hint stays byte-identical across repeats (old contract:
    // repeat decompress returns identical content). Only the FIRST restore
    // pays the state write + persist.
    const marked = markBlockRestoredInline(ctx.session.state, blockId);
    if (block.restoredInline !== true) {
        ctx.session.state = marked.state;
        markDirty(ctx.session);
        ctx.log(`[acp-decompress-inline] ${blockId}: flagged restoredInline${marked.result?.restoredStartRef ? ` (${marked.result.restoredStartRef}–${marked.result.restoredEndRef})` : ""}`);
    }
    return toolOk(`${header}\n${body}\n\n${refoldHint(blockId, marked.result)}`);
```

</details>

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 谁值得承担试用和恢复成本，怎样判断应当退出？

**研究主题**：场景与需求、效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

适合在同一 DSH 长会话反复修改接口且保留独立验收规范的开发者。每次切换模块都要把早期兼容条件带回当前讨论，漏掉一个禁止变更的字段就可能返工。短任务直接附上规范节选通常更省事。试用者应先复制配置并确认能恢复，管理员负责模型路由和缓存空间，开发者负责逐项核对。状态命令能区分曾就绪后失联和未检测到代理，网页注入的地址可能为空，两者都不能证明历史完整。

同一模型下分别用人工交接和插件完成相同迁移。只计全部约束通过的交付，把失败重跑的调用费和复核工时分别摊入。遇到原文缺失、代理反复失联或原配置无法恢复就停止，保留规范和人工交接。作者的节省倍数缺少这里所需的同任务账单。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:5-7](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/README.md#L5-L7)

作者对压缩与节省的定位。

```text
<p align="center"><strong>Context-compression plugin</strong> — <em>billion-context is all you need.</em></p>

<p align="center"><sub>small context windows (100K is enough) · <em>5× fewer tokens</em> · month-long single sessions (billions of tokens) · high compression quality</sub></p>
```

**依据 2 · 源码核查**：[src/agent/dsh-native.ts:3387-3396](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-native.ts#L3387-L3396)

状态及缓存命令。

<details>
<summary>查看原文（10行）</summary>

```text
    ctx.commands.register({
        name: "acp",
        description: "Show bili context-compression status",
        handler: (invocation) => statusOutcome(ctx, invocation),
    });
    ctx.commands.register({
        name: "acp-cache",
        description: "Prompt-cache reconciliation (same report as the acp_cache tool)",
        handler: (invocation) => cacheOutcome(ctx, invocation),
    });
```

</details>

**依据 3 · 源码核查**：[src/agent/dsh-native.ts:1877-1887](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-native.ts#L1877-L1887)

失联和未检测到代理的提示不同。

<details>
<summary>查看原文（11行）</summary>

```text
async function statusOutcome(ctx: PluginContext, invocation?: CommandInvocation): Promise<CommandOutcome> {
    const base = register.base;
    if (!base) {
        // #3380 P3: toolsReady implies a proxy WAS serving this session — a
        // missing origin is then a transient outage with recovery running,
        // not a missing install.
        return {
            kind: "error",
            text: register.toolsReady
                ? "bili: proxy temporarily unreachable — it was serving this session before and recovery is running in the background; compression resumes automatically when it answers."
                : "bili: no proxy detected — install via `bili plugin install dsh` or launch through `bili dsh`.",
```

</details>

**依据 4 · 源码核查**：[src/agent/dsh-native.ts:2214-2216](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/agent/dsh-native.ts#L2214-L2216)

界面注入允许空地址。

```text
        const origin = currentOrigin();
        table.push({ kind: "global", name: "__BILI__", value: withCtxTabFace(origin !== undefined && adminRelayEnabled() ? { origin: null, relay: true } : { origin: origin ?? null }) });
    });
```

**依据 5 · 源码核查**：[dsh.bundle.patch.yml:38-39](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/dsh.bundle.patch.yml#L38-L39)

退出需复查手动命令。

```text
- id: command-compact
  disabled: true
```

#### 缺口

- 缺少同一迁移任务的独立对照账单和人工记录。
  **影响**：不能认定每次合格交付更便宜。
  **进一步探讨**：按相同约束清单保留模型账单、返工次数和核验时间。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 给回执增加来源标记能否减少误引？

**研究主题**：新假设与验证、工程质量与复用

#### 完整回答

可试验在整块回执增加“缓存、当前历史、摘要回退”来源标记，同时保留条数。现有分支已经知道正文来自哪里，现有标题主要表达请求选项。如果开发者把 full 当作原件保证，显式标记可能减少误引。如果他们本来就核对条数和规范，增加提示只会占用上下文。

在同样的接口样例中混入缺失例外条款的摘要，分别展示原回执与带来源的回执，交叉随机分配给审阅者。比较错误通过数、核对时间与额外令牌。若错误未减少或复核时间增加且无质量改善，放弃此改动。

#### 证据与依据

**依据 1 · 源码核查**：[src/decompress-shared.ts:230-236](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/decompress-shared.ts#L230-L236)

正文来源可在分支中区分。

```text
        const view = full ? cached.full : (cached.one ?? cached.full);
        body = view.text;
        count = view.count;
    } else {
        const collected = collectBlockContent(ctx.session.state, block, ctx.compressMessages ?? ctx.messages, { full });
        body = collected.text || block.summary;
        count = collected.count;
```

**依据 2 · 源码核查**：[src/decompress-shared.ts:247-249](https://github.com/ranxianglei/billion-context/blob/00a9b423b5067f3f8504c73b11411e4b8e42116d/src/decompress-shared.ts#L247-L249)

标题使用请求选项和数量。

```text
    const header = `[Block ${blockId} content — ${count} item(s)${full ? ", full" : ""}]`;
    const toFileOut = toFilePointer(args, ctx, header, body);
    if (toFileOut !== null) return toFileOut;
```

#### 缺口

- 来源提示对审阅行为的影响未经验证。
  **影响**：不能算作已有优势。
  **进一步探讨**：对缓存命中和摘要回退分层统计误引率。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
