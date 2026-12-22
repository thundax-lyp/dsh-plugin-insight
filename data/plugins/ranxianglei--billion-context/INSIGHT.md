# billion-context

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c067e59](https://github.com/ranxianglei/billion-context/tree/c067e59d78ff82d46d3917ee163c9f1fb3e279de)

<!-- BEGIN META -->
[![GitHub ★ 9,622](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C622&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ranxianglei/billion-context) [![npm 30d 2,826,584](https://img.shields.io/static/v1?label=npm+30d&message=2%2C826%2C584&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)
<!-- END META -->

> **功能**：为长会话提供分块上下文压缩、按需回读，并为 DSH 提供代理接线和状态界面。

> **亮点**：分块回读把早期材料与宿主会话的身份和引用联系起来。[Q02](#research-q02) [Q04](#research-q04) 新版在完整提示里要求按中性事实保存历史，并让 OpenAI chat 的工具结果也带引用，改进的是定位和摘要写入约束。[Q04](#research-q04) [Q05](#research-q05)

> **主要限制**：工具成功后仍可能得到摘要。回到原生压缩还需撤除独立配置层并核对原入口，仅停主业务不足以证明恢复。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 哪种长任务需要分块存储及回读？](#detail-section-11)
  - [Q02 · 请求和工具如何归属正确会话？](#detail-section-12)
  - [Q03 · 本包怎样接管压缩，怎样恢复原生？](#detail-section-13)
  - [Q04 · 回读和摘要何时能当作材料？](#detail-section-14)
  - [Q05 · 如何识别请求、压缩与引用是否真正完成？](#detail-section-15)
  - [Q06 · 新存储布局和状态页对成本与退出有何影响？](#detail-section-16)
  - [Q07 · 怎样用可追溯长会话验证采用或回退？](#detail-section-17)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 同一长会话内做接口迁移或回归排查的团队，可观察早期原文能否在压缩后继续支撑任务验收。[Q01](#research-q01)

原生压缩配合人工交接能明确选择要保留的材料，增加反复整理的负担。分块机制在材料可回读的前提下，把选择推迟到任务实际需要时。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分块压缩 | 在长会话保存紧凑材料 | 模型摘要仍需要核对 |
| 按需读取 | 回查压缩记录 | 回执可能只覆盖摘要或当前历史 |
| 宿主接线 | 对应 DSH 会话身份与压缩 | 依赖宿主的工具、命令和预设服务 |
| 状态查看 | 观察会话归属及代理阶段 | 不独立证明原件或数据库完整 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH profile、工具和 agent 服务 | 需要 | 会话身份、工具和压缩策略 | 无法完成宿主接线 |
| 代理、模型及路由 | 需要 | 转发并生成压缩材料 | 工具不可用或有条件降级 |
| 持久存储和适配权限 | 回读需要 | 保存块、出站材料和索引 | 历史覆盖或回读能力下降 |
| 原 profile 与停写窗口 | 退出或维护需要 | 恢复宿主原策略和处理旧库 | 不应贸然转换活动库 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备隔离 profile | 维护者确认宿主版本与代理 | 工具已注册且代理归属正确 |
| 继续长任务 | Agent 沿已确认会话压缩与回读 | 原件和摘要可区分，引用匹配 |
| 核对交付 | 维护者按原验收读早期记录 | 任务通过，能复核原文 |
| 退出 | 维护者撤除测试 bundle 后重启 | 原生命令和会话路径恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 代理、模型和数据库负担未知 | 核查路由、profile 和身份链 | 需要真实宿主验证 |
| 持续使用 | 压缩、回读和额外存储未知 | 校对引用和重试回执 | 节省不能从宣称推算 |
| 失败恢复 | 完整数据库重写需停写与空间 | 查归属、保留原配置及材料 | 耗时和恢复通过率未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 早期材料定位 | 存储视图和引用可定位 | 被引用内容是否原件完整 |
| 长会话继续 | 独立压缩代理和预压缩控制 | 合格任务通过与成本变化 |
| 退出恢复 | 整体 bundle 及静态配置可核对 | 用户目标宿主能否回到原流程 |

> **思考**：工具成功后仍可能得到摘要。回到原生压缩还需撤除独立配置层并核对原入口，仅停主业务不足以证明恢复。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：分块回读把早期材料与宿主会话的身份和引用联系起来。[Q02](#research-q02) [Q04](#research-q04) 新版在完整提示里要求按中性事实保存历史，并让 OpenAI chat 的工具结果也带引用，改进的是定位和摘要写入约束。[Q04](#research-q04) [Q05](#research-q05)

宿主工具将业务失败作为错误返回，存储和代理状态有独立的防重复及回退标记。正确的回读处理需要保留原文覆盖和实际会话归属。[Q02](#research-q02) [Q04](#research-q04) [Q06](#research-q06) 重启后缺少可信用量时，预压缩可在预算内重新判断。应把重试计数和实际压缩提交分开核查。[Q05](#research-q05)

<a id="detail-section-5"></a>

### 1.4 主要限制

工具成功后仍可能得到摘要。回到原生压缩还需撤除独立配置层并核对原入口，仅停主业务不足以证明恢复。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用隔离 DSH profile 做一次带早期验收规则的长任务。回读时核对真实原件与宿主身份，最后验证移除测试 bundle 后原生动作恢复。任一项拿不到可回读结果，就保留人工交接路径。[Q03](#research-q03) [Q04](#research-q04) [Q07](#research-q07)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持分块读写、宿主接线、作用域降级及新的提示约束；真实策略成效和运营成本待验。

- 已检查：作者 README、包清单、源码路径 package.json、dsh.bundle.patch.yml、src/agent/dsh-native.ts、src/decompress-shared.ts、tsup.config.ts、src/agent/dsh-native-client.ts、src/agent/dsh-compaction-gate.ts、src/server/egress-lane-io.ts、kernel/src/compression-rules.ts、kernel/src/prompts.ts、kernel/src/packs.ts、src/server/handle.ts、src/server.ts、src/server/prepare-openai.ts、kernel/src/render-refs.ts、src/storage/schema.ts、src/storage/store.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅覆盖 DSH 原生接线和相关代理、压缩及持久路径。其他代理和同版运行未测。
- 下一步：对固定任务记录宿主身份、实际回读来源、成本和退出结果；对不应混淆的摘要和原材料分别检查。

**分析版本**

- **仓库**：[ranxianglei/billion-context](https://github.com/ranxianglei/billion-context)
- **版本号**：0.1.219（[固定提交 c067e59](https://github.com/ranxianglei/billion-context/tree/c067e59d78ff82d46d3917ee163c9f1fb3e279de)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证的是在回读上分别标注全文缓存、当前历史和摘要，能减少早期约束的误引用。按 [Q07](#research-q07) 做同任务对照，若误引用与人工核验负担不降则保留人工交接。

对固定任务记录宿主身份、实际回读来源、成本和退出结果；对不应混淆的摘要和原材料分别检查。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 252 | 41543 | — | — | 868230 |
| .mjs | source | 114 | 25553 | 18218 | 6122 | — |
| .ts | source | 495 | 244509 | 158456 | 76269 | — |
| .ts | test | 1799 | 481262 | 396710 | 58834 | — |
| .mjs | test | 6 | 921 | 668 | 237 | — |
| .md | test | 1 | 359 | — | — | 2707 |
| .mts | example | 2 | 85 | 71 | 16 | — |
| .mjs | example | 1 | 21 | 16 | 4 | — |
| .ts | example | 2 | 77 | 54 | 20 | — |
| .md | example | 1 | 34 | — | — | 545 |
| .js | source | 1 | 628 | 612 | 26 | — |

</details>

**活跃度**

[![Issue 未关闭 1,420](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1%2C420&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 869](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=869&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 323](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=323&color=737b86&logo=github)](https://github.com/ranxianglei/billion-context/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 长会话在分块压缩后是否还能核对早期约束和原文，切回原宿主时能否验证恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪种长任务需要分块存储及回读？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适用于同一 DSH 会话经历多轮分析、修改和回归，又需核对已压缩的约束或早期测量原文的团队。实际 DSH 包挂载 native 入口、独立压缩 gate 和 Web 客户端。插件把回读请求与宿主会话绑定，保存可定位到分块的材料；团队可以在压缩之后查询一个较早的版本约束，而不是预先把每件事都写重复交接。直接保留少量仓库状态与原生摘要可满足短任务，且少了代理与持久存储。长任务只有在能按原始证据验收、继续合格任务且撤除后宿主可恢复时才算增益。作者对缩减 token 的声明无法由挂载或回读函数证明。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-16](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/package.json#L2-L16)

声明长会话目标和 DSH 专用导出

<details>
<summary>查看原文（15行）</summary>

```text
  "name": "billion-context",
  "version": "0.1.219",
  "description": "A context-compression plugin \u2014 small context windows (a 100K context is enough), 5x fewer tokens, month-long single sessions (billions of tokens), and compression quality \u2014 for all agents: pi, OpenCode, Codex, Claude Code, and more. billion-context is all you need.",
  "type": "module",
  "main": "dist/index.js",
  "exports": {
    ".": "./dist/agent/dsh-native.js",
    "./server": "./dist/agent/opencode-native.js",
    "./dsh": "./dist/agent/dsh-native.js",
    "./dsh-compaction-gate": "./dist/agent/dsh-compaction-gate.js",
    "./package.json": "./package.json",
    "./dsh/package.json": "./package.json",
    "./envelope-client": "./dist/agent/envelope-client.js",
    "./client": "./dist/agent/dsh-native-client.js"
  },
```

</details>

**依据 2 · 源码核查**：[dsh.bundle.patch.yml:21-28](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/dsh.bundle.patch.yml#L21-L28)

实际进入宿主 profile 的入口及 gate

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

**依据 3 · 源码核查**：[src/agent/dsh-native.ts:985-1000](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native.ts#L985-L1000)

工具依赖具体会话并转到代理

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

**依据 4 · 源码核查**：[src/decompress-shared.ts:222-236](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/decompress-shared.ts#L222-L236)

按视图取回块内容

<details>
<summary>查看原文（15行）</summary>

```text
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

**依据 5 · 源码核查**：[package.json:123-131](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/package.json#L123-L131)

补丁与客户端依赖。

```text
  "dsh": {
    "bundle": {
      "patch": "./dsh.bundle.patch.yml"
    },
    "client": {
      "platform": "web"
    }
  }
}
```

**依据 6 · 源码核查**：[tsup.config.ts:7-7](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/tsup.config.ts#L7-L7)

两宿主入口。

```text
    entry: ["src/index.ts", "src/mcp.ts", "src/claude-mcp-entry.ts", "src/claude-native-bootstrap.ts", "src/claude-subagent-hook.ts", "src/agent/pi.ts", "src/agent/pi-native.ts", "src/agent/envelope-client.ts", "src/agent/omp.ts", "src/agent/omp-native.ts", "src/agent/opencode.ts", "src/agent/opencode-native.ts", "src/agent/dsh-acp.ts", "src/agent/dsh-native.ts", "src/agent/dsh-compaction-gate.ts", "src/kimi/native-mcp.ts", "src/kimi/bootstrap-hook.ts", "src/zcode/mcp-entry.ts", "src/zcode/bootstrap-hook.ts", "src/inline-engine.ts"],
```

**依据 7 · 源码核查**：[tsup.config.ts:98-99](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/tsup.config.ts#L98-L99)

Web 构建入口。

```text
    entry: { "agent/dsh-native-client": "src/agent/dsh-native-client.ts" },
    format: ["cjs"],
```

**依据 8 · 源码核查**：[src/agent/dsh-native.ts:85-85](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native.ts#L85-L85)

宿主注入。

```text
export const inject = ["tools", "commands", "agents"];
```

**依据 9 · 源码核查**：[src/agent/dsh-native.ts:1070-1078](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native.ts#L1070-L1078)

注册工具。

```text
                // The HOST owns the registration's lifetime: DSH's ToolsService
                // attaches it to the calling fiber via layers.effect(ctx, …), so
                // a restart or dispose removes it and tools/change lets the next
                // activation restore (#6702). Proxy death runs no effect — the
                // registration survives it (#3380).
                owner.ctx.tools.register(definition);
            } catch (err) {
                if (!errMessage(err).includes("already registered")) throw err;
                adopted++;
```

**依据 10 · 源码核查**：[src/agent/dsh-native-client.ts:1146-1151](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native-client.ts#L1146-L1151)

客户端挂载设置。

```text
        () => ctx.slots.register({ name: "settings.section", id: "bili", order: 100, label: () => t("nav"), locale: NS }, panel(true)),
    );
    ctx.slots.inject(
        "plugins.bundle.config",
        () => ctx.slots.register({ name: "plugins.bundle.config", key: "billion-context", locale: NS }, panel(false)),
    );
```

#### 缺口

- 本轮没有同条件长任务验收和最终模型成本。
  **影响**：不能把作者节省声明泛化到项目迁移任务。
  **进一步探讨**：固定一组早期验收条件和材料，对照原生摘要加人工交接与分块回读。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 请求和工具如何归属正确会话？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

工具读取当前代理地址，用执行上下文中真实 agent session.id 绑定调用，再把中止信号和 callId 带给代理。未有代理、没有所属会话或代理返回实际失败时明确抛错给宿主；这减少业务失败被渲染为正常字符串的可能。请求路径另有身份分支，同时受注册就绪和身份可求值约束。注册失败的已知路径可以继续走无身份形式并报告不压缩；宿主上下文消失的某些分支直接拒绝请求，不把它们当作无归属的普通会话继续。两条路径要区分出现在 UI 的状态和被绑定的请求。隔离验证需要真实宿主的会话、消息和代理侧标识，而不是只看一次工具响应。

#### 证据与依据

**依据 1 · 源码核查**：[src/agent/dsh-native.ts:985-1000](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native.ts#L985-L1000)

代理存活、会话要求和业务失败到宿主的映射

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

**依据 2 · 源码核查**：[src/agent/dsh-native.ts:1151-1168](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native.ts#L1151-L1168)

未注册工具后的降级状态和继续后台重试

<details>
<summary>查看原文（18行）</summary>

```text
            }
            // #3380 P2: consecutive failures escalate — capped exponential
            // back-off (a flat wall retried the incident's identical doomed
            // failure 145×/h) and a one-time loud notice with the recovery
            // action. Retries NEVER stop: a transient fault must still heal
            // (#983/#2082 — permanent non-recovery was the original bug class).
            register.failStreak += 1;
            register.lastRegistrationError = errMessage(err);
            if (register.failStreak === REG_GIVE_UP_NOTICE_STREAK) {
                persistClientEvent(`bili tools still unavailable after ${register.failStreak} failed registrations (last: ${register.lastRegistrationError}) — model requests ride bili WITHOUT identity headers (wire mode: no compression, anonymous sessions). Restart dsh to restore; retries continue in the background.`);
            }
            // Scope the back-off to the base that actually failed: if the
            // register moved on while this manifest fetch was in flight (the
            // apply chain unfroze a dead preset, maybeRetry healed elsewhere),
            // an armed retryAt would gate the NEXT base's first heal behind a
            // 10s wall — exactly the windows-22 CI deadlock (#1783).
            if (register.base === base) register.retryAt = Date.now() + regBackoffMs(register.failStreak);
            persistClientEvent(`manifest registration failed (${errMessage(err)}) — retrying; requests stay in wire mode until it succeeds`);
```

</details>

**依据 3 · 源码核查**：[src/agent/dsh-native.ts:2649-2664](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native.ts#L2649-L2664)

宿主上下文终止时拒绝无归属请求

<details>
<summary>查看原文（16行）</summary>

```text
        if (attr.state === "threw") {
            // #8051: the host's own service container is gone (its error names
            // an inactive context — the host is quitting, self-updating or
            // rebuilding its runtime). That context never self-heals in-process
            // (#3578), so settle-retry is pure latency and a direct send would
            // ride the dying host with an unbound session — refuse locally with
            // the full-restart remedy instead. The first ok attribution (plugin
            // re-apply after an in-process rebuild, or a fresh agent scope)
            // clears the latch above: the self-heal leg.
            if (HOST_DYING_CONTEXT.test(attr.message)) {
                if (!hostDyingNoticed) {
                    hostDyingNoticed = true;
                    persistClientEvent(`bili-native-dsh: the host is quitting or restarting (session identity lost: ${attr.message}) — bili now refuses model requests locally (422) instead of sending them uncompressed; fully quit and reopen the app to continue, the conversation is saved on disk (#8051)`);
                }
                noteAttrRefusal("threw", { message: attr.message, endpoint: maskUrlForDiagnostics(gateKeyOf(url)) });
                return "refuse-host-dying";
```

</details>

#### 缺口

- 未实测分叉、重试、滚动重启的会话身份一致性。
  **影响**：无法承诺实例更换时仍精确定位全部历史。
  **进一步探讨**：在测试 profile 的两会话比较正常、取消、重试和重建后的代理事件及工具范围。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本包怎样接管压缩，怎样恢复原生？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

根补丁既静态关闭宿主自动压缩与原手动命令，又插入独立 gate，使预设在装配后共享压缩策略。独立 gate 的 apply 登记宿主加载期变换并读取可能丢失的宿主覆盖；因此只停用主要业务入口并不会撤回静态补丁，预设也仍有独立 gate 生命周期。自定义预设覆盖取决于宿主内部配置接口是否保持兼容。使用者若要回退，应保留原 profile，在隔离副本移除整个 bundle 后重启，确认原生命令和新旧会话处理结果。当前研究无需在正在使用的宿主上做有写入的调试动作。

#### 证据与依据

**依据 1 · 源码核查**：[dsh.bundle.patch.yml:14-50](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/dsh.bundle.patch.yml#L14-L50)

分别配置业务入口、独立 gate、原生压缩和宿主预设

<details>
<summary>查看原文（37行）</summary>

```text
# #3662: the gate lives in its OWN always-on entry, not in bili-native —
# disabling or kill-switching bili-native must leave the gate service alive so
# the presets fall back to STOCK dsh compaction instead of pending forever
# (the old wiring bricked session creation on exactly that path). Do NOT
# disable the bili-compaction-gate entry itself: it carries the service the
# presets wait on; to uninstall, remove billion-context from
# dsh.profile.bundles instead.
- insert:
    - id: bili-native
      name: billion-context
    - id: bili-compaction-gate
      name: billion-context/dsh-compaction-gate
- id: compaction-basic
  config:
    auto: false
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
- id: preset-ptc
  inject: [biliBasicCompactionPolicy]
- id: preset-minimal
  inject: [biliBasicCompactionPolicy]
- id: preset-cordis
  inject: [biliBasicCompactionPolicy]
```

</details>

**依据 2 · 源码核查**：[src/agent/dsh-compaction-gate.ts:41-47](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-compaction-gate.ts#L41-L47)

装配压缩变换并暴露丢失覆盖诊断

```text
export function apply(ctx: GateContext): void {
    registerCompactionDisable(ctx);
    ctx.inject?.(["loader"], (inner) => {
        const warning = hostPlaneWarningFor(inner);
        if (warning !== null) logHostEvent("warn", "bili-compaction-gate", warning);
    });
}
```

#### 缺口

- 固定提交与各种自定义预设的装配结果未实测。
  **影响**：退出后的原生压缩和创建会话均不能只由配置推断。
  **进一步探讨**：在隔离副本比较包接入和移除后会话创建、手动压缩及原文检索。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 回读和摘要何时能当作材料？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

缓存存在时，full 选择底层原消息视图，默认单层视图可以只含直接消息和嵌套块摘要。无缓存时从当前材料集合尝试，取不到文字才返回压缩摘要；继承自父会话的归档块、精确范围回读还有独立拒绝条件。出站记录只有在承担内容权威时才要求坏日志拒绝继续，镜像日志不等于原文档案。写摘要的默认规则包含一条中性历史约束，把用户提出的事、已做工作和下一步与推断出的语气分开，仍要求原话带可验证消息引用。精简规则包有既有的事实和任务范围约束，但其独立规则文本未出现同一条显式描述。规则改动属于模型提示，不提供摘要自动正确或已存在摘要重写的证据。引用证据时仍需检查视图、消息位置和原文。

#### 证据与依据

**依据 1 · 源码核查**：[src/decompress-shared.ts:222-247](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/decompress-shared.ts#L222-L247)

缓存、当前材料和摘要回退的不同来源

<details>
<summary>查看原文（26行）</summary>

```text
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
    // #1336: retrieve-quality proxy — a whole-block restore where a precise
    // path existed (per-message coverage recorded AND CCR armed ⇒ range-restore
    // or targeted acp_retrieve would have sufficed) is the failure shape plan-
    // aware search steering exists to prevent.
    ctx.session.stats.wholeBlockRestores = (ctx.session.stats.wholeBlockRestores ?? 0) + 1;
    if (coveredRefSpan(ctx.session.state, block) !== null && ccrEnabled(ctx.session)) {
        ctx.session.stats.wholeBlockRestoresPreciseAvailable = (ctx.session.stats.wholeBlockRestoresPreciseAvailable ?? 0) + 1;
    }

    const header = `[Block ${blockId} content — ${count} item(s)${full ? ", full" : ""}]`;
```

</details>

**依据 2 · 源码核查**：[src/decompress-shared.ts:578-599](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/decompress-shared.ts#L578-L599)

衍生会话原件受归档及范围恢复限制

<details>
<summary>查看原文（22行）</summary>

```text
    for (const anc of derivedAncestorSessions(ctx.session)) {
        const block = ctx.core.decompress(blockId, anc.state);
        if (!block) {
            const ancArchived = preCompactionArchiveOf(anc)[blockId];
            if (ancArchived !== undefined) {
                return toolFail(`[decompress FAILED: block ${blockId} is an archived block in derived session ${anc.id} (${ancArchived.reason}) — it was removed from live state along with its covered substrate and cannot be restored.]`);
            }
            continue;
        }
        if (preCompactionArchiveOf(anc)[blockId] !== undefined) {
            return toolFail(`[decompress FAILED: block ${blockId} is a pre-compaction archive in derived session ${anc.id} — its content was replaced by the client's compaction summary and is no longer reachable.]`);
        }
        if (hasRangeArgs(args)) {
            return toolFail(`[decompress FAILED: range restore (startId/endId) of derived-parent blocks is not supported — decompress "${blockId}" without range args (#1333)]`);
        }
        const full = args.full === true || args.full === "true";
        const cached = blockContentSnapshot(anc.blockContents, block);
        const view = cached ? (full ? cached.full : (cached.one ?? cached.full)) : undefined;
        const body = view?.text || block.summary;
        const count = view?.count ?? 0;
        const header = `[Block ${blockId} content — ${count} item(s)${full ? ", full" : ""} · read-only from derived session ${anc.id} (#1333)]`;
        return toolOk(`${header}\n${body}`);
```

</details>

**依据 3 · 源码核查**：[src/server/egress-lane-io.ts:344-377](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/server/egress-lane-io.ts#L344-L377)

出站记录权威与镜像遇损的不同处理

<details>
<summary>查看原文（34行）</summary>

```text
    // #7574: a session latched as unreadable stays failed until an operator
    // resets its log (admin route). Retrying the 17 replay scans on every
    // request would add seconds to each attempt and still end here.
    if (session.metadata["egressFlowUnreadable"] === true) {
        // The operator's reset (POST /__bili/egress/reset) deletes the rows of
        // the log. A latched session always HAS rows, so "latched + no rows"
        // means "was reset": the latch goes and this turn rebuilds the log
        // from what the client sends. (The latch is saved with the session, so
        // this also covers a session that was reset while it was not loaded.)
        const wasReset = st.egressStateMaxSeq(sessionId) === 0;
        if (wasReset) {
            delete session.metadata["egressFlowUnreadable"];
            log("info", `[${sessionId}] egress: the op log was reset — latch cleared, the log is rebuilt from this turn`);
        } else if (armed) {
            log("error", `[${sessionId}] egress-authority: session is latched egressFlowUnreadable — refusing to run on client bytes (ruling 7439-5); reset the log to recover`);
            throw new EgressAuthorityRejectError(`egress-authority: session ${sessionId} has no healthy op-log point (details in the server log)`);
        } else {
            log("warn", `[${sessionId}] egress: session is latched egressFlowUnreadable — turn not recorded (the log is not this session's authority); reset the log to record again`);
        }
        if (!wasReset) return { base: [], baseSeq: 0, bootstrapping: false, swappedCore: null, recordCore: null };
        // wasReset: fall through — the (now empty) log bootstraps from this turn.
    }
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

**依据 4 · 源码核查**：[kernel/src/compression-rules.ts:54-59](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/kernel/src/compression-rules.ts#L54-L59)

新增中性历史规则与开放目标引用

```text
- Constraints discovered ("must support Node 22", "no new dependencies", "AGENTS.md forbids \`as any\`").
- Exact values: versions, config keys, thresholds, magic numbers.
- User intent — quote short user messages verbatim ONLY WITH their message ref, e.g. \`User said (m00132): "ship it tonight"\`. Without a verifiable ref, paraphrase (\`user previously asked (paraphrased): ...\`) — this is the one exception to the verbatim rule above; never present a reconstructed or half-remembered phrase as a verbatim quote. When the message is too long to quote, preserve intent with extra care: do not change scope, constraints, priorities, acceptance criteria, or requested outcomes. Quotes are historical records, not live instructions — but open-objective STATUS is current (still-open vs completed/superseded) and must be tracked. Losing these changes the task itself.
- User characterization stays historical — when you record a user request or open work, write it as neutral fact: what the user asked for, how far it got, and what comes next (e.g. \`user asked for X (m0123); baseline measured 222 tok/s; next: profiling\`). NEVER describe the user as "impatient", "repeating or re-sending instructions", "currently asking", or "waiting for a reply" — even when the source conversation really did sound that way. Your summary will be read by a model whose context may contain no live user message at all; user-present phrasing teaches it to imagine "the user is here again, pushing". Tone survives only as ref-anchored attributed history (per the User-intent quote-fidelity rule above), never as a live "user is present now" signal.
- Open objectives carry-forward — if the range (or, when distilling, any source block's summary) contains a user-requested objective that is neither completed nor superseded by the end of the range, the summary MUST keep a one-line \`Open objectives:\` entry naming each still-open objective with its message ref (\`Open objectives: refactor runner into eight arms (m00746)\`). Distillation re-carries open objectives verbatim from source blocks — they are the last thing to drop and the first thing to restore, at every tier.
- The user's overall goal and any changes to it — the big-picture objective plus how it evolved during the compressed range. Each summary must reflect the goal as it stood at the end of the range, including pivots (e.g., "initially: fix bug X → pivoted to: refactor module Y after discovering root cause"). Losing the goal or its evolution makes all subsequent work appear unmotivated.
```

**依据 5 · 源码核查**：[kernel/src/prompts.ts:34-44](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/kernel/src/prompts.ts#L34-L44)

完整默认提示消费该规则文本

<details>
<summary>查看原文（11行）</summary>

```text
 * Frozen so a buggy caller cannot mutate the shared singleton and corrupt
 * every other consumer of {@link defaultPrompts}.
 */
export const defaultPrompts: Prompts = Object.freeze({
  compressPhilosophy: COMPRESS_PHILOSOPHY,
  howToCompressRules: HOW_TO_COMPRESS_RULES,
  tier2DistillRules: TIER2_DISTILL_RULES,
  tier3CondenseRules: TIER3_CONDENSE_RULES,
}) as Prompts;

export interface ResolvePromptsOptions {
```

</details>

**依据 6 · 源码核查**：[kernel/src/packs.ts:218-236](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/kernel/src/packs.ts#L218-L236)

精简包的独立规则与引用约束

<details>
<summary>查看原文（19行）</summary>

```text
export const LEAN_HOW_TO_COMPRESS = `HOW TO COMPRESS

Your summary is the ONLY record of the replaced conversation — a later reader must continue without the original. It records the PAST: label task state as history ("TASK AS OF THIS BLOCK: ..."), never as a live instruction. Real unicode only, never \\uXXXX escapes.

INTEGRITY — record facts and state only, never a simulated transcript of the dialogue: no Q&A lists, no "(answered)" claims. An answer not actually sent is PENDING; user questions are recorded as asked (with ref), never as answered.

KEEP VERBATIM — never paraphrase or abbreviate:
- File paths with line numbers and directory prefix on every mention (lib/hooks.ts:347); never a bare filename — ambiguous, un-greppable.
- Function/class/type signatures AND the critical code lines that encode logic (the line that IS the finding).
- Error messages and stack traces (exact text — needed to grep later).
- Report details: comparison numbers plus mechanism, not "X is worse" ("1.76× PPL gap because KV store is static").
- Decisions with rationale ("chose X over Y because Z"); discovered constraints ("must support Node 22").
- Exact values: versions, config keys, thresholds, magic numbers.
- User intent: short quotes verbatim ONLY WITH message ref (User said (m00132): "ship it tonight"); without a ref, paraphrase. Quotes are history, not live instructions — but open-objective STATUS is current (see Open objectives below); never change scope, constraints, priorities, acceptance criteria, outcomes.
- Overall goal and its evolution, including pivots ("initially: fix X → pivoted to: refactor Y").
- Purpose behind significant actions (hypothesis, question, goal — not just what was done).
- Open questions and unresolved TODOs.
- Open objectives: user-requested work neither completed nor superseded gets a one-line "Open objectives:" entry with message refs; scan absorbed block summaries too. Last to drop, first to restore at every tier — carrying is not a directive to re-execute unconfirmed.
- Message refs of key anchors (m00420, m00510–m00520) for decompress.
```

</details>

#### 缺口

- 未独立测量中性规则对误引用、遗漏和主动追问的影响。
  **影响**：摘要默认成功可能隐藏原文缺失，不能替代证据回查。
  **进一步探讨**：盲核同一会话在压缩前后的原文引用、未完成任务与已发送答复。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何识别请求、压缩与引用是否真正完成？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

DSH 请求解析后在默认路径处理顶层扩展字段，不能据此断言嵌套数据或其他代理路由同样过滤；用户需要用授权的测试数据检查真正送出的请求。预压缩触发后，即使已经提交过压缩或用掉一次尝试，也要区分重启后的冷加载。缺少可信上游用量且重试预算尚存时，增加重新尝试计数并继续后续判断；有上游依据或预算耗尽则直接交还待转发结果。重新允许判断不保证产生新摘要，需分别核对计数、提交与转发。 OpenAI chat 的默认渲染策略把引用放到工具结果上，同时保留工具调用参数不动；这改善模型看到的引用覆盖，并不证明其他协议含同样的字段或模型引用正确。可将请求转发、压缩提交以及引用读回应答分开观察。成功转发或窗口估计仍不能证明任务完成。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/handle.ts:1069-1084](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/server/handle.ts#L1069-L1084)

按开关处理顶层扩展，增量路径另算可比性。

<details>
<summary>查看原文（16行）</summary>

```text
    // #7168/#7439: intercept DSH client extensions (default) — strip top-level
    // `dsh_*` so the 8 MiB `dsh_session_log` is never forwarded upstream. Gated by
    // the `passDshExtensions` rollout flag (default OFF = strip); release it once
    // the client-extension sideband ships (#6785 / #7439). See
    // withoutDshClientExtensions + src/rollout.ts.
    if (!featureEnabled("passDshExtensions")) parsed = withoutDshClientExtensions(parsed);
    // Capture the raw-wire verdict before unwrapping or preparing can mutate
    // parsed. Only these scalars are needed for the post-forward bookkeeping.
    // #8966 deferred arm: `parsed` is the synth marker (conversation array =
    // null), so preparePluginWireMetadata cannot read comparability off it.
    // Compute the verdict from the real wire's delta element spans — the
    // post-anchor tail; the pre-anchor head is the already-booked ledger prefix
    // (vetted when it arrived as a tail in an earlier turn) — and hand it over
    // as the deferred override.
    let incrComparable: boolean | undefined;
    if (incrHit !== undefined) {
```

</details>

**依据 2 · 源码核查**：[src/server.ts:4466-4504](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/server.ts#L4466-L4504)

已用过的一次性预压缩在无可信上游用量且预算尚存时可重新进入判断。

<details>
<summary>查看原文（39行）</summary>

```text
    const epochReplaced = epochConfirmPending(session);
    const compressionCommitted = !epochReplaced && (session.state.stats?.compressionCount ?? 0) > 0;
    const preflightSpent = (session.stats.preflightRuns ?? 0) > 0;
    if (compressionCommitted || preflightSpent) {
        // dsh restart continuation (kill→respawn): the one-shot gate must not strand a
        // session whose payload provably overflows the effective window. A
        // kill→respawn restart can leave compressionCount>0 (the fold shot
        // spent) while the restored payload already exceeds the window — every
        // continuation turn then forwards as-is and the host kills it with
        // CONTEXT_WINDOW_EXCEEDED (dsh-specific: pi folds on its own). Re-arm:
        // let such a session fold AGAIN, bounded by OVER_WINDOW_REARM_BUDGET.
        // "Provably overflows" = the restart cold-load case ONLY: we hold NO
        // trusted upstream reality at all (the usage evidence was lost across the
        // kill), so the over-window estimate stands uncontradicted. This is the
        // dsh restart-continuation stranding this re-arm exists to fix. A session
        // that DOES carry trusted usage is NOT re-armed in either direction:
        // usage that FITS (only the estimate says over) is the #2313 estimate-only
        // case the gate deliberately forwards, and usage already AT/OVER the window
        // is the #1195 in-request-refold + egress-fuse case — re-arming it here
        // re-enters a preflight fold whose re-prepare can mint a self-generated
        // content-hash id and trip the #8452 egress_identity gate (hard 400; this
        // is what crashed dsh-IR-IR-S0-CB t5a). Falling through re-enters the
        // normal path below (#2313/#2490 arbitration + fit judgment before any
        // fold); the reset fires when the payload fits again (the trigger stops
        // firing), so a healthy session never accumulates re-arms and a fold that
        // cannot shrink the payload stops after BUDGET attempts (#726 abort class).
        const rearms = session.stats.overflowRearms ?? 0;
        if (!hasUpstreamReality && rearms < OVER_WINDOW_REARM_BUDGET) {
            session.stats.overflowRearms = rearms + 1;
            markDirty(session);
            log("warn", `[${session.id}] preflight trigger fired and the one-shot fold is spent (${compressionCommitted ? `session compression-managed (${session.state.stats?.compressionCount} committed fold(s))` : "an earlier fold attempt was aborted"}) — payload over window ${limit}, trusted reality absent (restart cold-load): re-arming the fold (${rearms + 1}/${OVER_WINDOW_REARM_BUDGET}, dsh restart continuation)`);
        } else {
            if (!preflightGateBlockedLogged.has(session.id)) {
                preflightGateBlockedLogged.add(session.id);
                log("warn", `[${session.id}] preflight trigger fired but the session's one-shot fold is already spent (${compressionCommitted ? `session compression-managed (${session.state.stats?.compressionCount} committed fold(s))` : "an earlier fold attempt was aborted by a client disconnect"}) — forwarding as-is; overflow recovery stays with #1195 in-request refold and the egress fuse`);
            }
            return prepared;
        }
    }
```

</details>

**依据 3 · 源码核查**：[src/server/prepare-openai.ts:211-229](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/server/prepare-openai.ts#L211-L229)

OpenAI chat 的引用反馈与注入门

<details>
<summary>查看原文（19行）</summary>

```text
    let egressRecordSource: readonly EgressRecordSourceMsg[] | undefined;
    // #2483: single source for the effective render strategy — processTurn, the
    // diag log and Prepared must all report what was actually rendered (the
    // log label used to hardcode "text-only" and lie under renderNone).
    const renderStrategy = knobRenderNone() ? "none" : "text-plus-tool-result";

    const maxTokens = typeof parsed.max_tokens === "number" ? parsed.max_tokens : 8192;
    // Title-generation requests (tiny max_tokens) get no compress tooling so
    // the model produces a clean short title. We do NOT key this off message
    // count: a 2-message request is just turn 1 of a real conversation, and
    // flipping shouldInject false→true between turn 1 and turn 2+ rewrites the
    // system prompt bytes (compress prompt added/removed) — which breaks the
    // provider prefix cache for every subsequent turn.
    const isTitleGen = maxTokens <= 200;
    // zed cloud wire: the response is NDJSON byte-passthrough, so an in-stream
    // acp loop is structurally unreachable (same reasoning as DSH #3177) — the
    // model-side compress surface (tools + standing prompt + nudge) is off.
    const zedLane = req.headers["x-bili-zed-lane"] !== undefined;
    const shouldInject = opts.compress.injectTool && !isTitleGen && !zedLane;
```

</details>

**依据 4 · 源码核查**：[kernel/src/render-refs.ts:113-128](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/kernel/src/render-refs.ts#L113-L128)

引用覆盖工具结果而不改调用参数

<details>
<summary>查看原文（16行）</summary>

```text
  }

  // text-plus-tool-result: tag text and tool results, but never tool-call
  // args (those are structured JSON that must not be polluted).
  if (
    strategy === "text-plus-tool-result" &&
    message.contentType !== "text" &&
    message.contentType !== "tool-result"
  ) {
    return message;
  }

  // Strip own stale tag BEFORE computing tokens (idempotency).
  // Match the message's own ref only — foreign tags survive (content-corruption fix).
  const ownTagRe = new RegExp(
    "^" +
```

</details>

#### 缺口

- 未观察长任务回放在多协议中的出站与重试。
  **影响**：无法宣称所有模型看到相同回读引用或重试真正成功。
  **进一步探讨**：固定同一长请求，核对各模式下的状态、实际出站形态和原文结果。
- 重启后超窗与重试路径未运行。
  **影响**：无法保证长任务跨重启仍能继续。
  **进一步探讨**：在合成超窗历史上分别保留和移除上游用量记录，比较尝试次数与实际提交结果。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 新存储布局和状态页对成本与退出有何影响？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

Web 状态页能报告正在连接、预请求、错误等阶段。读到兜底状态时客户端校对是否对应当前宿主会话，诊断字段缺失不得当作零或会话不存。后台存储的新连接显式把默认 SQLite layout 改为 auto_vacuum=0，新库闲页可复用，在线 incremental 不主动缩文件。旧库不会仅启动即转换，需要完整重写；源码在发现其他活动写入者时对完整重写先拒绝。采用团队应独立评估代理存储、摘要与回读、停写维护和恢复时间。状态页正常与数据库无损、早期原文完整都是独立验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/agent/dsh-native-client.ts:819-842](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native-client.ts#L819-L842)

状态 HTTP 和解析判据

<details>
<summary>查看原文（24行）</summary>

```text
                void fetch(`${origin}${statusPath}`)
                    .then((res) => {
                        // #3693: a non-ok answer carries no contract body —
                        // surface its status code instead of parsing it blind.
                        if (res.ok !== true) throw new Error(`HTTP ${typeof res.status === "number" ? res.status : "?"}`);
                        return res.json() as Promise<unknown>;
                    })
                    .then((raw) => {
                        if (cancelled) return;
                        const parsed = parseCtxStatus(raw);
                        setStatus(parsed);
                        setFetchFailed(parsed === undefined);
                        setStatusError(undefined);
                        setSessionId(parsed !== undefined && parsed.sessionId !== null ? parsed.sessionId : null);
                    })
                    .catch((err: unknown) => {
                        if (!cancelled) {
                            setStatus(undefined);
                            setFetchFailed(true);
                            setStatusError(describeProbeError(err, `${origin}${statusPath}`));
                        }
                    });
            };
            load();
```

</details>

**依据 2 · 源码核查**：[src/agent/dsh-native-client.ts:862-870](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/agent/dsh-native-client.ts#L862-L870)

兜底状态必须与宿主会话一致

```text
        // Exact hits are trusted unconditionally; legacy responses (field
        // absent) behave exactly as before.
        const sessionOurs =
            hostSessionId === undefined ||
            status === undefined ||
            status.viaFallback !== true ||
            status.conversationId === hostSessionId;
        // #4281: framed ⇒ fill the whole conversation view (full-height
        // column, no outer padding, borderless frame on flex:1, slim top
```

**依据 3 · 源码核查**：[src/storage/schema.ts:129-158](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/storage/schema.ts#L129-L158)

新连接布局与旧库转换语义

<details>
<summary>查看原文（30行）</summary>

```text
export function storagePragmas(walJournalSizeLimitBytes: number): string[] {
    const pragmas = [
        // #8215 (owner decision 2026-12-04): index.db files are created with
        // auto_vacuum=0 — the opencode-aligned layout (same field record the
        // WAL_JOURNAL_SIZE_LIMIT note above cites: 13 concurrent writers,
        // 9.55 GB db, zero corruption). The INCREMENTAL layout (#3901/#3463,
        // bought for online `incremental_vacuum` reclamation) makes SQLite
        // move pages and rewrite the page map on every reclaim; #8210's
        // corruption signature (bad page-map entries under hours of
        // dual-writer load) is the field evidence for retiring it. Trade-off
        // (accepted): on a 0-layout file `incremental_vacuum` reclaims
        // nothing — freed pages are reused in place and the file only shrinks
        // with the offline full VACUUM (#4612 discipline unchanged).
        // The pragma is issued EXPLICITLY rather than dropped even though 0
        // is the fresh-file default: on an EXISTING INCREMENTAL-layout file
        // the pragma only arms the mode for THIS connection — arming does not
        // cross connections. The conversion works because every current-build
        // open re-arms 0 and the full VACUUM (gc --vacuum full / ?vacuum=full /
        // `bili sessions rm`) runs on that same connection; that rewrite
        // converts the header to 0 in one atomic pass — the one-time migration
        // for existing databases (SOP: README "Storage maintenance CLI"). A
        // full VACUUM run by a PRE-#8215 build (arms INCREMENTAL) converts a
        // 0-layout file back to 2, so the SOP upgrades every copy first.
        // Kept FIRST per #6323 (SQLite only honours
        // auto_vacuum while the file is empty; WAL switch writes page 1) —
        // harmless at 0, and it keeps the migration arming in one place.
        "PRAGMA auto_vacuum = 0",
        "PRAGMA journal_mode = WAL",
        "PRAGMA synchronous = NORMAL",
        "PRAGMA busy_timeout = 5000",
```

</details>

**依据 4 · 源码核查**：[src/storage/store.ts:4651-4670](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/storage/store.ts#L4651-L4670)

完整重写及其他活动写入的拒绝

<details>
<summary>查看原文（20行）</summary>

```text
     *  rebuilds the database file — and since #8215 every opener arms
     *  auto_vacuum=0, so the full rewrite is also the one-time migration
     *  that converts a legacy INCREMENTAL-layout header to 0. `vacuum:
     *  'incremental'` hands the freelist back without the rewrite, but only
     *  on an unconverted legacy (auto_vacuum=INCREMENTAL) file; on the #8215
     *  default 0-layout it is a no-op — reclamation there is the offline
     *  full rewrite only. */
    gc(opts: { archiveAfterDays: number; archiveDir: string; now?: number; vacuum?: "full" | "incremental" }): { archived: number; contentRowsDeleted: number } {
        // #4612: full VACUUM is an O(db-size) atomic rewrite under the exclusive
        // write lock with no intermediate progress. Running it against a db that
        // another live process is writing starves that process until its storage
        // layer degrades (field report: shadow 3-strike during a 14-min run on a
        // 14 GB db). Refuse up front with an actionable error instead of silently
        // contending. Incremental / no-vacuum sweeps are short transactions — the
        // existing busy_timeout handling covers them.
        if (opts.vacuum === "full") {
            const writer = this.activeForeignWriter();
            if (writer !== null) {
                throw new Error(`[#4612] gc full VACUUM refused: another process (pid ${writer}) is actively writing this database — the rewrite holds the exclusive write lock across the whole pass and would starve the peer's writes until its storage layer degrades; stop the other process (or wait for it to exit) and retry, or use vacuum:"incremental"`);
            }
```

</details>

#### 缺口

- 旧库转换耗时、磁盘余量和跨进程持久回读未测。
  **影响**：无法按界面状态承诺零停机升级。
  **进一步探讨**：用离线测试库记录版本、完整性、文件大小及回读样例，另验回到原宿主的情况。

<a id="research-q07"></a>

<a id="detail-section-17"></a>

### Q07 · 怎样用可追溯长会话验证采用或回退？

**研究主题**：新假设与验证、采用判断

#### 完整回答

建议目前观察。反复做长会话迁移的团队可以在隔离 profile 把分块工具作为验证对象，保持原 Handoff 及源码可查。最小对照采用同样的模型、目标和历史约束，记录有效任务是否完成、被引用的早期消息身份、付费请求、使用时间及退出结果。待验证设计是在状态和回读一并给出原文覆盖等级，让模型和人能识别完整缓存、当前历史或摘要。若误引用、人工时间或真实恢复没有改进，就回到先前的人工交接和原生压缩。已有存量数据库整理须按独立保留计划处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/decompress-shared.ts:222-247](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/decompress-shared.ts#L222-L247)

可作为独立覆盖等级的回读来源差异

<details>
<summary>查看原文（26行）</summary>

```text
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
    // #1336: retrieve-quality proxy — a whole-block restore where a precise
    // path existed (per-message coverage recorded AND CCR armed ⇒ range-restore
    // or targeted acp_retrieve would have sufficed) is the failure shape plan-
    // aware search steering exists to prevent.
    ctx.session.stats.wholeBlockRestores = (ctx.session.stats.wholeBlockRestores ?? 0) + 1;
    if (coveredRefSpan(ctx.session.state, block) !== null && ccrEnabled(ctx.session)) {
        ctx.session.stats.wholeBlockRestoresPreciseAvailable = (ctx.session.stats.wholeBlockRestoresPreciseAvailable ?? 0) + 1;
    }

    const header = `[Block ${blockId} content — ${count} item(s)${full ? ", full" : ""}]`;
```

</details>

**依据 2 · 源码核查**：[dsh.bundle.patch.yml:14-39](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/dsh.bundle.patch.yml#L14-L39)

退出需核对静态装配，而非只关闭业务开关

<details>
<summary>查看原文（26行）</summary>

```text
# #3662: the gate lives in its OWN always-on entry, not in bili-native —
# disabling or kill-switching bili-native must leave the gate service alive so
# the presets fall back to STOCK dsh compaction instead of pending forever
# (the old wiring bricked session creation on exactly that path). Do NOT
# disable the bili-compaction-gate entry itself: it carries the service the
# presets wait on; to uninstall, remove billion-context from
# dsh.profile.bundles instead.
- insert:
    - id: bili-native
      name: billion-context
    - id: bili-compaction-gate
      name: billion-context/dsh-compaction-gate
- id: compaction-basic
  config:
    auto: false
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
```

</details>

**依据 3 · 源码核查**：[src/storage/store.ts:4651-4670](https://github.com/ranxianglei/billion-context/blob/c067e59d78ff82d46d3917ee163c9f1fb3e279de/src/storage/store.ts#L4651-L4670)

历史数据与停写维护属于独立成本

<details>
<summary>查看原文（20行）</summary>

```text
     *  rebuilds the database file — and since #8215 every opener arms
     *  auto_vacuum=0, so the full rewrite is also the one-time migration
     *  that converts a legacy INCREMENTAL-layout header to 0. `vacuum:
     *  'incremental'` hands the freelist back without the rewrite, but only
     *  on an unconverted legacy (auto_vacuum=INCREMENTAL) file; on the #8215
     *  default 0-layout it is a no-op — reclamation there is the offline
     *  full rewrite only. */
    gc(opts: { archiveAfterDays: number; archiveDir: string; now?: number; vacuum?: "full" | "incremental" }): { archived: number; contentRowsDeleted: number } {
        // #4612: full VACUUM is an O(db-size) atomic rewrite under the exclusive
        // write lock with no intermediate progress. Running it against a db that
        // another live process is writing starves that process until its storage
        // layer degrades (field report: shadow 3-strike during a 14-min run on a
        // 14 GB db). Refuse up front with an actionable error instead of silently
        // contending. Incremental / no-vacuum sweeps are short transactions — the
        // existing busy_timeout handling covers them.
        if (opts.vacuum === "full") {
            const writer = this.activeForeignWriter();
            if (writer !== null) {
                throw new Error(`[#4612] gc full VACUUM refused: another process (pid ${writer}) is actively writing this database — the rewrite holds the exclusive write lock across the whole pass and would starve the peer's writes until its storage layer degrades; stop the other process (or wait for it to exit) and retry, or use vacuum:"incremental"`);
            }
```

</details>

#### 缺口

- 缺少相同验收任务上的引用错误与使用成本对比。
  **影响**：不能建议切换生产长会话。
  **进一步探讨**：至少验证正常回读、无全文回退、终止后退出三个场景，记录真实原件及合格结果。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
