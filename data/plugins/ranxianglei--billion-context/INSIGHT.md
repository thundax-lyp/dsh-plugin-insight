# billion-context

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c18f6b7](https://github.com/ranxianglei/billion-context/tree/c18f6b7decef3f47ba06b7771fd1c1795fec15f8)

<!-- BEGIN META -->
[![GitHub ★ 8,719](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8%2C719&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ranxianglei/billion-context) [![npm 30d 3,554,772](https://img.shields.io/static/v1?label=npm+30d&message=3%2C554%2C772&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
<!-- END META -->

> **功能**：为长会话提供分块上下文压缩与按需回读，并在 DSH 中接入压缩代理、工具和状态界面。

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示分块回读与宿主身份进入同一工作流。[Q03](#research-q03) 的双层压缩控制和 [Q05](#research-q05) 的一次预压缩门槛提供可追踪的协作条件，尚无同版本任务成效。

> **主要限制**：[Q04](#research-q04) 的成功回读可能包含当前历史或摘要，不能自动充当原文。[Q03](#research-q03) 的静态补丁也会在只停业务入口后继续影响原生压缩，实际退出必须单独验证。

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
  - [Q01 · 哪类长会话需要分块回读？](#detail-section-11)
  - [Q02 · 请求、工具和回读怎样归到正确会话？](#detail-section-12)
  - [Q03 · 何时压缩规则改变，如何退出？](#detail-section-13)
  - [Q04 · 回读何时能够引用原文？](#detail-section-14)
  - [Q05 · 过滤与重试如何减少假成功？](#detail-section-15)
  - [Q06 · 状态页怎样支撑采用与退出？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 内持续迁移接口或排查回归，且需要准确回查早期原文的团队，可观察分块回读能否帮助维持任务验收。

少量稳定约束由原生压缩加人工交接保留，用户直接对照原件。长会话的频繁回读可从代理和本地会话材料获益，但需先核对完整性。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 分块压缩 | 聚合长会话上下文 | 依赖代理、模型和配置覆盖 |
| 回读 | 找回记忆块相关材料 | 可能只得到部分历史或摘要 |
| 会话诊断 | 检查压缩及材料覆盖 | 诊断缺行可能是数据不可得 |
| Web 标签 | 查看会话状态 | 仅有 Web slots 的客户端可用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 含 dist 的包和 DSH Cordis | 必需 | 解析根、gate 与 Web 入口 | 该位置无法加载 |
| tools、commands、agents | 原生入口必需 | 注册命令及获得会话归属 | 拒绝无主调用 |
| 配置钩子与反射 | 压缩策略所需 | 加载和预设覆盖 | 某些配置不生效 |
| 代理、模型服务、可写目录 | 任务所需 | 压缩与材料读写 | 排查代理和本地材料 |
| Web slots | 可选 | 显示状态界面 | 改用宿主命令或日志 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 固定环境 | 维护者记录宿主、代理、模型及原 profile | 宿主和原始材料可回读 |
| 核对任务 | 用户检查会话与压缩，按需读原文 | 任务和原约束都能复核 |
| 核对退出 | 用户移除 bundle 并重启 | 原预设与压缩恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 包、代理、磁盘 | 检查宿主和配置 | 时间未知 |
| 持续 | 转发、摘要、回读和存储 | 核对材料与归属 | 净费用未知 |
| 失败与退出 | 重试、恢复和材料留存 | 排障、移除、重启 | 恢复时间和清理范围未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 会话内检索 | 绑定宿主会话及调用身份 | 分叉并行时实际正确性 |
| 原文回读 | 区分缓存、历史与摘要路径 | 长期完整性 |
| 压缩流程 | 有独立配置 gate 和重试条件 | 所有预设与真实退出 |

> **思考**：[Q04](#research-q04) 的成功回读可能包含当前历史或摘要，不能自动充当原文。[Q03](#research-q03) 的静态补丁也会在只停业务入口后继续影响原生压缩，实际退出必须单独验证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示分块回读与宿主身份进入同一工作流。[Q03](#research-q03) 的双层压缩控制和 [Q05](#research-q05) 的一次预压缩门槛提供可追踪的协作条件，尚无同版本任务成效。

[Q02](#research-q02) 的身份补齐使用不满足即降级的门槛，[Q03](#research-q03) 将静态配置生命周期与业务入口拆开便于解释停用结果。[Q04](#research-q04) 显示记录完整性仍依赖具体会话和存储分支。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q04](#research-q04) 的成功回读可能包含当前历史或摘要，不能自动充当原文。[Q03](#research-q03) 的静态补丁也会在只停业务入口后继续影响原生压缩，实际退出必须单独验证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q06](#research-q06) 建议先保持观察。固定原约束并准备可回退 profile，核对任务和材料一致性；遇到归属问题、错引或不可逆压缩变更时退出到人工交接。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码可追踪消息归属门槛、压缩配置与回读分支。跨宿主兼容、长期留存、实际采用成本，以及来源标签的效果尚未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、dsh.bundle.patch.yml、src/agent/dsh-native.ts、src/agent/dsh-compaction-gate.ts、src/agent/dsh-compaction-disable.ts、src/decompress-shared.ts、src/server/egress-lane-io.ts、src/server/handle.ts、src/server.ts、src/preflight.ts、src/plugin.ts、src/agent/dsh-native-client.ts、tsup.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读固定 DSH 模块与共用代理关键路径、更新基线和精确提交差异。未执行目标包、测试、代理、模型或宿主。其他宿主协议和存储驱动未经逐项审核。
- 下一步：用固定宿主、模型和脱敏任务比较原生压缩加人工交接与本包，核对回读来源、分支归属、停用前后原生压缩和使用时间。

**分析版本**

- **仓库**：[ranxianglei/billion-context](https://github.com/ranxianglei/billion-context)
- **版本号**：0.1.218（[固定提交 c18f6b7](https://github.com/ranxianglei/billion-context/tree/c18f6b7decef3f47ba06b7771fd1c1795fec15f8)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q06](#research-q06) 推导回读收据明确标记原文来源和覆盖率的方案。比较误引用、任务验收与处置成本，尚未验证。

用固定宿主、模型和脱敏任务比较原生压缩加人工交接与本包，核对回读来源、分支归属、停用前后原生压缩和使用时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 223 | 31098 | — | — | 680428 |
| .ts | source | 477 | 228066 | 150372 | 68285 | — |
| .mjs | source | 47 | 9462 | 6720 | 2252 | — |
| .ts | test | 1693 | 451375 | 374845 | 52546 | — |
| .mjs | test | 5 | 863 | 644 | 205 | — |
| .md | test | 1 | 359 | — | — | 2707 |
| .mts | example | 2 | 85 | 71 | 16 | — |
| .mjs | example | 1 | 21 | 16 | 4 | — |
| .ts | example | 2 | 77 | 54 | 20 | — |
| .md | example | 1 | 34 | — | — | 545 |
| .js | source | 1 | 620 | 604 | 26 | — |

</details>

**活跃度**

[![Issue 未关闭 978](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=978&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1,405](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1%2C405&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 828](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=828&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对需要在长会话中核对早期原文的 DSH 团队，这一版本如何决定压缩、身份和留存，什么证据足以让他们继续采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪类长会话需要分块回读？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适用对象是在同一 DSH 会话迁移接口或反复排查回归，必须回看早期输入、约束和验收结果的团队。合格交付应通过原验收并能把引用的早期约束对应到原材料。根包补丁挂载原生入口和独立压缩策略，作者说明其把块摘要送入代理、按需回读，并尝试保持前缀稳定。固定源可确认模型侧的宿主会话归属和回读路径，跨宿主、旧版本或作者基准的结果对该版本不直接适用。

如果只有少量稳定约束，原生压缩加人工交接文件足以逐字核查，且不引入新的代理和存储。本包的差异是把可引用的分块记录纳入会话工作流，用户不必为每一轮预先挑出全部保留内容。节省的人工量取决于块能否正确定位和回读。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:73-79](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/README.md#L73-L79)

作者定位为代理中间的增量分块压缩与回读。

```text
`billion-context` sits between **any** agent and its model API, rewriting Anthropic/OpenAI streams with [acp-kernel](https://github.com/ranxianglei/acp-kernel) compression. The model decides **when** and **what** to compress into high-fidelity summaries — not a hard truncation limit.

## Why

Long coding sessions blow up context. Each provider charges per token, and once you pass the context window the session degrades or dies. `billion-context` compresses consumed conversation into layered summaries so you can run a single session for days — billions of tokens through one context window.

Unlike a host's built-in summarizer, compression here is **incremental, reversible, and prefix-cache friendly**: summaries are written in small ranges, can be decompressed on demand, and the cache prefix stays intact.
```

**依据 2 · 源码核查**：[package.json:7-14](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/package.json#L7-L14)

入口分为宿主、压缩配置与客户端。

```text
  "exports": {
    ".": "./dist/agent/dsh-native.js",
    "./server": "./dist/agent/opencode-native.js",
    "./dsh": "./dist/agent/dsh-native.js",
    "./dsh-compaction-gate": "./dist/agent/dsh-compaction-gate.js",
    "./package.json": "./package.json",
    "./dsh/package.json": "./package.json",
    "./client": "./dist/agent/dsh-native-client.js"
```

**依据 3 · 源码核查**：[dsh.bundle.patch.yml:21-28](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/dsh.bundle.patch.yml#L21-L28)

宿主挂载和压缩配置组合。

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

#### 缺口

- 独立 DSH 对照没有执行
  **影响**：不能推断任务合格率或净节约
  **进一步探讨**：以固定原始约束及验收标准比较原生压缩加交接文件和本包

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 请求、工具和回读怎样归到正确会话？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主工具读取活跃代理地址及调用所属会话，未绑定会话即拒绝，并把 callId 与中止信号交给代理。业务失败向宿主抛出错误，避免把失败字符串渲染成成功。请求侧新增按代理就绪与归属条件写入消息身份的机会。全量重发须能在固定支持的格式里把线上数组元素与宿主消息顺序配对，不能配对或没有适用正文则退回既有识别。增量请求由自身路径负责，避免多次写入同一请求。已就绪和会话归属的检查不能代替跨进程运行验证。

这将宿主提供的消息身份与代理的分块材料关联起来，价值在于分叉或重试时先判断是否属于同一会话。静态源码只展示保守降级条件，没有以未校验身份主张绝对不会串会话。

#### 证据与依据

**依据 1 · 源码核查**：[src/agent/dsh-native.ts:930-942](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-native.ts#L930-L942)

工具以活跃代理及所属会话发送调用，失败显式抛出。

<details>
<summary>查看原文（13行）</summary>

```text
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

**依据 2 · 源码核查**：[src/agent/dsh-native.ts:1362-1375](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-native.ts#L1362-L1375)

全量数组须能逐元素配对，并限制适用格式。

<details>
<summary>查看原文（14行）</summary>

```text
 *  walkers (the SAME functions the pi/omp lanes pin with) prove
 *  wire-element ⇔ host-message pairing by order-preserving fingerprints and
 *  bail all-or-nothing. Element-granular, NOT core-granular (#7439
 *  follow-up): the kernel splits one wire element into N cores (parallel
 *  tool calls / reasoning+text / text+image parts), and the server dual-modes
 *  the pin — per-core when every element is 1:1, wire-groups with derived
 *  sibling ids when split.
 */
function resolveEnvelopeMsgIds(parsed: Record<string, unknown>, hostMessages: unknown): string[] | undefined {
    const fmt = detectWireFormat(parsed);
    if (fmt !== "openai" && fmt !== "anthropic" && fmt !== "responses") return undefined; // google stays content-derived (#6525 v1)
    const wire = fmt === "responses" ? parsed.input : parsed.messages;
    if (!Array.isArray(wire)) return undefined;
    if (!Array.isArray(hostMessages) || hostMessages.length === 0) return undefined;
```

</details>

**依据 3 · 源码核查**：[src/agent/dsh-native.ts:2937-2956](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-native.ts#L2937-L2956)

运行时对归属、增量标记以及正文格式作门槛检查。

<details>
<summary>查看原文（20行）</summary>

```text
    async function maybeStampEnvelopeMsgIds(ctx: PluginContext, _url: string, init: RequestInit | undefined): Promise<void> {
        if (!register.toolsReady || init === undefined) return;
        const attr = attributionOf(ctx);
        if (attr.state !== "ok") return; // non-plugin traffic carries no msgid channel
        // Explicit guard (review m2): once the incremental lane diverted this
        // request it owns the body — the delta form pins msgIds itself and the
        // envelope must not re-stamp it. The marker header is set atomically
        // with the swap, so its presence IS the "lane diverted" flag (the
        // walker's delta-shape bail was the only guard before; keep both).
        if (new Headers(init.headers).has(INCREMENTAL_TURN_MARKER_HEADER)) return;
        const body = init.body;
        if (typeof body !== "string" || body.length === 0) return; // stream/Request bodies ride content-derived
        const parsed = (await parsedBodyOnce(init)) as Record<string, unknown> | undefined;
        if (parsed === undefined) return;
        const coreAligned = resolveEnvelopeMsgIds(parsed, dispatchScope.getStore()?.messages);
        if (coreAligned === undefined) return;
        // #7064 §8: steady-state suppression — the pf tail-ids channel
        // (captured at the pfCaptureIds site above, same chokepoint) carries
        // anchor+new and the server pins the prefix from the ledger; the
        // full list rides only at bootstrap / reanchor (pfSuppressFullMsgIds).
```

</details>

#### 缺口

- 并行重发和分叉归属未在真实宿主验证
  **影响**：不能承诺回读绝不串会话
  **进一步探讨**：对隔离 profile 的原会话及分支核对已知素材与回读范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时压缩规则改变，如何退出？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

根 bundle 一方面关闭基本自动压缩设置，另一方面独立挂载压缩配置入口，覆盖宿主加载过程中处于预设内部的配置。该入口将配置变换绑定到宿主钩子，并依赖反射注册服务让预设继续加载。新版补丁还静态关闭宿主手动压缩命令，避免按钮请求到一个由插件拒绝的压缩路径。仅关闭原生业务入口并不会撤销独立 gate 或静态命令条目。

退出须以移除 bundle、重启并核对原 profile 的预设与命令为判据。宿主内部钩子或服务提供方式变化时，单条“已加载”不能保证覆盖自定义预设。使用者要在计划退出前保存原配置，验证原生压缩和会话读回是否恢复。

#### 证据与依据

**依据 1 · 源码核查**：[dsh.bundle.patch.yml:21-28](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/dsh.bundle.patch.yml#L21-L28)

挂载原生入口和独立 gate，并关闭自动压缩。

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

**依据 2 · 源码核查**：[dsh.bundle.patch.yml:29-44](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/dsh.bundle.patch.yml#L29-L44)

配置静态禁用手动命令，预设依赖 gate 服务。

<details>
<summary>查看原文（16行）</summary>

```text
# #7154: `/compact` drives the SAME host-side compaction call bili's wire
# guard refuses unconditionally (#1729) — on a lane bili owns the command has
# no outcome except failure, and dsh reports that failure as "Compaction could
# not produce a useful summary", which blames the model for a policy refusal.
# Stand it down with the same static semantics as the `auto: false` row above
# (a kill-switched bili-native does not bring it back either). To get the
# command back, set `disabled: false` for this id in the profile's own
# cordis.patch.yml — be aware every invocation is still refused at the wire.
# Keep in sync with the launcher overlay (writeDshAcpPatch).
- id: command-compact
  disabled: true
# #3354: keep in sync with writeDshAcpPatch in src/launcher.ts — entry inject
# lists are REPLACED by patches, not concatenated; if a future dsh ships its
# own inject list on these entries, merge manually in BOTH layers.
- id: preset-standard
  inject: [biliBasicCompactionPolicy]
```

</details>

**依据 3 · 源码核查**：[src/agent/dsh-compaction-gate.ts:41-46](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-compaction-gate.ts#L41-L46)

实际调用压缩配置接线。

```text
export function apply(ctx: GateContext): void {
    registerCompactionDisable(ctx);
    ctx.inject?.(["loader"], (inner) => {
        const warning = hostPlaneWarningFor(inner);
        if (warning !== null) logHostEvent("warn", "bili-compaction-gate", warning);
    });
```

**依据 4 · 源码核查**：[src/agent/dsh-compaction-disable.ts:327-335](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-compaction-disable.ts#L327-L335)

宿主提供相应回调时安装加载期变换。

```text
export function registerCompactionDisable(ctx: CompactionDisableHost): void {
    if (typeof ctx.on === "function") {
        // Preset entries must carry the gate: sibling imports may finish out of order.
        ctx.on("internal/config", function (fiber: unknown, next: () => unknown): unknown {
            const resolved = next();
            // #3662: honor the process verdict — without an active declaration
            // from bili-native every row passes through stock.
            if (!isDshCompactionActive()) return resolved;
            // #4147: match STRUCTURALLY, not by entry name — custom presets run
```

**依据 5 · 源码核查**：[src/agent/dsh-compaction-disable.ts:348-351](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-compaction-disable.ts#L348-L351)

尝试提供等待该服务的预设标记。

```text
        }, { global: true });
    }
    // Publish only after the middleware is registered; the host owns both lifetimes.
    ctx.reflect?.provide?.(BILI_COMPACTION_DISABLE_SERVICE, Object.freeze({ owner: "billion-context", issue: "#3354" }));
```

#### 缺口

- 实际宿主的预设、内部钩子和卸载结果未知
  **影响**：命令缺失或预设异常时不能宣称可逆
  **进一步探讨**：固定宿主版本并在测试 profile 核对移除前后的任务与原生压缩

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 回读何时能够引用原文？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

当前源码至少有三种回读材料。缓存快照的全量视图保存原消息，单层视图允许嵌套块沿用子摘要。没有缓存时尝试从当前材料收集，仍没有文字才回落到块摘要。客户端原生压缩前的已归档块明确拒绝。大结果可能写临时文件并返回路径，写入失败另有回执，路径能否被宿主读取仍需验证。引用合格与否应检查会话范围、材料原文和返回方式，不能仅凭成功状态或字数。

代理的出站记录与旧会话材料也不是同一来源。启用记录权威且日志没有健康点时，代码标记不可读并拒绝继续；仅镜像记录损坏可跳过该轮的记录。一次记录并发冲突也可导致日志不前进。因而状态可继续服务并不等价于全部原文已进入同一来源。

#### 证据与依据

**依据 1 · 源码核查**：[src/decompress-shared.ts:208-217](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/decompress-shared.ts#L208-L217)

归档块被拒绝，显式范围走单独路径。

<details>
<summary>查看原文（10行）</summary>

```text
    }
    const archived = preCompactionArchiveOf(ctx.session);
    if (archived[blockId] !== undefined) {
        return toolFail(`[decompress FAILED: block ${blockId} is a pre-compaction archive — its content was in the history BEFORE the client's native compaction and is no longer reachable (replaced by the client's compaction summary). decompress is unavailable for archived blocks.]`);
    }
    // #1712: blank/whitespace range fields mean "unspecified" — hosts and models
    // emit "" for optional fields, and treating that as a range request produced
    // an unsatisfiable retry loop (fill in a real range → refused in plugin mode).
    if (hasRangeArgs(args)) {
        return resolveDecompressRange(args, ctx, block);
```

</details>

**依据 2 · 源码核查**：[src/decompress-shared.ts:220-237](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/decompress-shared.ts#L220-L237)

分辨缓存全量、单层和回落材料。

<details>
<summary>查看原文（18行）</summary>

```text
    const full = args.full === true || args.full === "true";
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
    }
```

</details>

**依据 3 · 源码核查**：[src/decompress-shared.ts:249-261](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/decompress-shared.ts#L249-L261)

大材料进入文件，写失败有单独回执。

<details>
<summary>查看原文（13行）</summary>

```text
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
            return exportFailureReceipt(outPath, e, body);
        }
```

</details>

**依据 4 · 源码核查**：[src/server/egress-lane-io.ts:243-254](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/server/egress-lane-io.ts#L243-L254)

记录型和权威型日志在坏点的表现不同。

<details>
<summary>查看原文（12行）</summary>

```text
    // The walk-back (and the truncation it performs) is for authority
    // sessions only — a mirror log is never repaired by deleting rows.
    const base0 = recoverEgressBase(st, sessionId, { walk: armed });
    if (base0 === null) {
        if (!armed) {
            log("error", `[${sessionId}] egress: the op log is damaged — turn not recorded (the log is not this session's authority; POST /__bili/egress/reset { sessionId } drops it)`);
            return { base: [], baseSeq: 0, bootstrapping: false, swappedCore: null, recordCore: null };
        }
        log("error", `[${sessionId}] egress-authority: no healthy flow point — refusing to run on client bytes (ruling 7439-5); latching egressFlowUnreadable, session-level recovery required`);
        session.metadata["egressFlowUnreadable"] = true;
        throw new EgressAuthorityRejectError(`egress-authority: session ${sessionId} has no healthy op-log point (details in the server log)`);
    }
```

</details>

**依据 5 · 源码核查**：[src/server/egress-lane-io.ts:343-351](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/server/egress-lane-io.ts#L343-L351)

存储并发或写失败可跳过记录。

```text
    } catch (err) {
        if (err instanceof EgressConcurrentWriteError) {
            log("warn", `[${sessionId}] egress op-log recording skipped this turn (another request on this session recorded first): ${String(err)}`);
        } else {
            log("warn", `[${sessionId}] egress op-log recording skipped this turn (record failed — the log will not advance until the corruption is resolved; this turn serves the memory-swapped core from the last healthy base, NOT the raw client resend): ${String(err)}`);
        }
    }
    if (outcome.bootstrapping) return outcome.recordCore;
    return outcome.swappedCore;
```

#### 缺口

- 日志分支与回读原件未在新版数据库运行核对
  **影响**：长期连续性和完整性未验证
  **进一步探讨**：以相同固定原件核对缓存全量、部分历史、摘要与日志错误分支

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 过滤与重试如何减少假成功？

**研究主题**：依赖、兼容与流程、工程质量与复用、效果与总成本

#### 完整回答

代理正常解析请求后，默认按顶层字段名前缀过滤 DSH 扩展。嵌套对象没有递归改写，配置也允许运送扩展。该结论仅限这条解析到转发的分支，不能替代对实际走线或外部服务看到什么的核查。

预压缩检查对已有提交压缩或消耗过一次名额的会话提前返回，日志明确本次继续按准备请求转发。这样不会在每次断连重来的同一路径重复等待压缩，但请求仍可能超出窗口；有机会走后续的溢出处理，最终任务不一定继续。一次模型转发、一次压缩及一次回读分别消耗时间和资源，源码估算不代表最终收费或任务耗时。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/handle.ts:130-135](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/server/handle.ts#L130-L135)

仅在解析对象的顶层去掉匹配字段。

```text
    if (typeof parsed !== "object" || parsed === null || Array.isArray(parsed)) return parsed;
    const rec = parsed as Record<string, unknown>;
    if (!Object.keys(rec).some((k) => k.startsWith("dsh_"))) return parsed;
    const out: Record<string, unknown> = {};
    for (const [k, v] of Object.entries(rec)) if (!k.startsWith("dsh_")) out[k] = v;
    return out;
```

**依据 2 · 源码核查**：[src/server/handle.ts:811-816](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/server/handle.ts#L811-L816)

功能条件决定该解析分支是否过滤。

```text
    // #7168/#7439: intercept DSH client extensions (default) — strip top-level
    // `dsh_*` so the 8 MiB `dsh_session_log` is never forwarded upstream. Gated by
    // the `passDshExtensions` rollout flag (default OFF = strip); release it once
    // the client-extension sideband ships (#6785 / #7439). See
    // withoutDshClientExtensions + src/rollout.ts.
    if (!featureEnabled("passDshExtensions")) parsed = withoutDshClientExtensions(parsed);
```

**依据 3 · 源码核查**：[src/server.ts:4261-4269](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/server.ts#L4261-L4269)

已提交压缩或名额已用时不再执行同一预压缩。

```text
    const epochReplaced = epochConfirmPending(session);
    const compressionCommitted = !epochReplaced && (session.state.stats?.compressionCount ?? 0) > 0;
    const preflightSpent = (session.stats.preflightRuns ?? 0) > 0;
    if (compressionCommitted || preflightSpent) {
        if (!preflightGateBlockedLogged.has(session.id)) {
            preflightGateBlockedLogged.add(session.id);
            log("warn", `[${session.id}] preflight trigger fired but the session's one-shot fold is already spent (${compressionCommitted ? `session compression-managed (${session.state.stats?.compressionCount} committed fold(s))` : "an earlier fold attempt was aborted by a client disconnect"}) — forwarding as-is; overflow recovery stays with #1195 in-request refold and the egress fuse`);
        }
        return prepared;
```

**依据 4 · 源码核查**：[src/preflight.ts:3813-3813](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/preflight.ts#L3813-L3813)

预压缩结果把已中止区分为失败。

```text
    if (deps.signal?.aborted) failure = ABORTED_FAILURE;
```

#### 缺口

- 实际宿主可达请求分支及失败时长未实测
  **影响**：无法据此说明所有外发材料或端到端可用性
  **进一步探讨**：以合成材料和隔离代理观察解析与未压缩路径，记录请求与回执而非费用推断

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 状态页怎样支撑采用与退出？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

使用者可查看宿主命令和 Web 会话标签。源码中的 protectedMass 是按需诊断，估算不可分配给压缩的材料；诊断失败可只缺一行，不能读作零，也不等于原件完整。部分原生客户端没有 Web 面板表面，宿主记录和能力必须另核对。建议能试验独立 profile 的长会话团队先观察，以原生压缩加人工交接为基线，核对任务验收、回读原文、宿主状态和退回效果。

首次需准备宿主、代理与可写目录。持续有摘要和转发请求、临时原件及会话存储开销，失败后可能多次排障、重试或回读。退出包括移除 bundle、重启和核对原 profile，另外按本地材料留存需求处理代理数据库与临时文件。没有足够材料量化开销、停机时间和清理范围。

未验证假设是把原文来源和覆盖标签放入回读及状态收据，明确标记缓存全文、部分历史或摘要。用同一组有固定约束的任务比较误引用率、验收通过、回读次数和人工时间。若标签不减少错误或显著增加人工负担，则继续用人工交接。在真实宿主出现会话归属不明、错误引用或原生压缩无法恢复时停止。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin.ts:2234-2257](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/plugin.ts#L2234-L2257)

按需统计不可用于压缩的材料，失败为诊断降级。

<details>
<summary>查看原文（24行）</summary>

```text
    // ledger opt-in (protectedMass param); this panel is on-demand, so the
    // one extra relaxed offer pass is paid only when a human asks for /acp.
    // Advisory: any failure just omits the line.
    let protectedMass: ProtectedMassLedger | undefined;
    let protectedMassLine: string | undefined;
    if (messages.length > 0) {
        try {
            const audit = uncoveredAudit({
                core: deps.core,
                messages,
                state: session.state,
                config: ccrLoopConfig(session, pluginCfg),
                tokenCount: statusInputBaseline(session),
                contentStore: contentStoreOf(session),
                applyView: mem && mem.original.length > 0 ? mem.original : undefined,
                normalRanges: nudge?.compressibleRanges,
            });
            const pmLine = formatProtectedMass(audit.mass);
            if (pmLine !== null) {
                protectedMass = audit.mass;
                protectedMassLine = pmLine;
            }
        } catch {}
    }
```

</details>

**依据 2 · 源码核查**：[src/agent/dsh-native-client.ts:1163-1166](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-native-client.ts#L1163-L1166)

客户端向宿主会话槽注册界面。

```text
        ctx.slots.inject(
            "conversation.view",
            () => ctx.slots.register({ name: "conversation.view", id: "bili-context", order: 30, label: () => ctxGate.label ?? t("tab_ctx"), locale: NS }, contextPanel()),
        );
```

**依据 3 · 源码核查**：[src/agent/dsh-native.ts:3055-3064](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/agent/dsh-native.ts#L3055-L3064)

原生客户端缺乏 Web 表面的兼容提示。

<details>
<summary>查看原文（10行）</summary>

```text
    // DSH Go host posture (#6588): that host ships its own dsh runtime inside a
    // proot rootfs and its client is native, so this bundle's web client face
    // (dsh.client.platform: web — the Context tab and the settings page) has no
    // surface to render into while the host-side lane is unaffected. One probe,
    // never a gate; the durable record is the readable one there (the host
    // exposes at most its last engine log lines elsewhere).
    if (!dshGoHostNoted) {
        try {
            if (isDshGoHost()) {
                logHostEvent("info", "[dsh-client]", "bili-native-dsh: DSH Go host (third-party Android app) — the plugin's web client face (Context tab, settings page) has no surface in its native client; the host-side lane is unaffected (#6588)");
```

</details>

**依据 4 · 源码核查**：[src/decompress-shared.ts:224-236](https://github.com/ranxianglei/billion-context/blob/c18f6b7decef3f47ba06b7771fd1c1795fec15f8/src/decompress-shared.ts#L224-L236)

材料可为缓存、当前历史收集或摘要，为来源标签提供机制依据。

<details>
<summary>查看原文（13行）</summary>

```text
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

#### 缺口

- 没有同版本任务对照、真实退出及费用记录
  **影响**：证据仅支持有条件观察
  **进一步探讨**：在脱敏固定任务中记录误引、资源与退出效果，保留人工交接

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
