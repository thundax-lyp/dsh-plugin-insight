# Petdex for DeepSeek Harness

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[917ede6](https://github.com/crafter-station/petdex/tree/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh)

<!-- BEGIN META -->
[![GitHub ★ 4,411](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C411&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/crafter-station/petdex)
<!-- END META -->

> **功能**：把 DSH Web 会话的活动、等待和完成状态映射到本机 Petdex 桌面宠物。

> **亮点**：给同一个根会话聚合子任务进度和待批准信号，减少为了知道是否该切回而查看多个窗口的必要操作。[Q02](#research-q02)

> **主要限制**：队列和服务故障会损失提醒，状态与气泡也可能只更新其一。审批和结果仍需返回 DSH Web 确认。[Q03](#research-q03)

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
  - [Q01 · 安装后什么信号能说明事件桥已经接通，怎样退出？](#detail-section-11)
  - [Q02 · 并行子会话的进度、批准和完成怎样变成卡片？](#detail-section-12)
  - [Q03 · 什么时候会漏提醒，有什么验证和退路？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：常将 DSH Web 留在后台、已在 macOS 上启用 Petdex 的开发者，可在桌面查看哪些任务需要返回处理。

手工切回 DSH Web 查看各会话当前进度、批准和结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 根会话状态投影 | 在桌面观察任务活动和完成 | 依赖 DSH 序列事件及 Petdex 同用户回环服务 |
| 待批准提示 | 提醒用户返回 Web | 不会代替用户批准，卡片可能滞后 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Petdex 本机服务与令牌 | 必需 | 接收状态和气泡 | 桌面无更新，DSH 会话继续 |
| macOS 与 DSH Web profile | 当前作者支持范围 | 安装并接入宿主监听 | 其他环境尚未验证 |
| 首次安装的 npx 与 npm 访问 | 安装时必需 | 由桌面 app 发起配置 | 无法按作者的流程安装 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 安装 | 开发者从桌面设置启动安装 | 确认命中实际使用的 profile |
| 重启 | 开发者重启 DSH Web 再发起普通任务 | 桌面出现匹配当前任务的事件 |
| 退出 | 开发者移除插件并重启 | 任务继续在 DSH Web 查看 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 网络资源和安装时间未知 | 安装、重启和验证 profile | 现有 Petdex 环境 |
| 持续使用 | 本机服务和消息资源未知 | 仅把桌面当提醒，返回宿主行动 | 漏提醒频率未知 |
| 失败恢复 | 无可核实金额 | 检查 hooks、profile 或卸载 | 两个请求可能部分更新 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 减少查看频次 | 根会话状态经回环服务转发 | 真实每任务节时 |
| 提示待批准 | 聚合未决批准并映射桌面状态 | 所有负载下的可见性和顺序 |

> **思考**：队列和服务故障会损失提醒，状态与气泡也可能只更新其一。审批和结果仍需返回 DSH Web 确认。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：给同一个根会话聚合子任务进度和待批准信号，减少为了知道是否该切回而查看多个窗口的必要操作。[Q02](#research-q02)

有界队列保护宿主，对非关键消息执行按根覆盖。客户端不把输出或参数转给桌面，事件标识仍作为追踪信息转发。

<a id="detail-section-5"></a>

### 1.4 主要限制

队列和服务故障会损失提醒，状态与气泡也可能只更新其一。审批和结果仍需返回 DSH Web 确认。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在现有 Petdex 中用一个无敏感内容的 DSH Web 会话观察开始、待批准和结束；记录不一致时直接回 DSH Web。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定子包的宿主接入、事件正规化和本机投递。待检验 macOS 桌面的真实回执、延迟和故障可见性。

- 已检查：作者 README、包清单、源码路径 packages/petdex-desktop-native/integrations/dsh/README.md、packages/petdex-desktop-native/integrations/dsh/package.json、packages/petdex-desktop-native/integrations/dsh/src/index.js、packages/petdex-desktop-native/integrations/dsh/src/normalize.js、packages/petdex-desktop-native/src/hook_server.zig 及固定范围 inventory；组件：packages/petdex-desktop-native/integrations/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 子包、文档与同仓 Petdex 回环接口，未做实际桌面验证。
- 下一步：以两个会话的正常终止和服务短暂中断为对照，分别查看卡片及时性和是否有失效提示。

**分析版本**

- **仓库**：[crafter-station/petdex](https://github.com/crafter-station/petdex)
- **版本号**：0.1.0（[固定提交 917ede6](https://github.com/crafter-station/petdex/tree/917ede68d558e80330a3bb09261c73e349941d47)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把回环服务最后确认的消息时间和陈旧状态呈现在桌面，可能让开发者更容易识别提醒失真。[Q03](#research-q03)

以两个会话的正常终止和服务短暂中断为对照，分别查看卡片及时性和是否有失效提示。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | test | 3 | 410 | 371 | 4 | — |
| .md | source | 1 | 70 | — | — | 595 |
| .js | source | 2 | 333 | 301 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/crafter-station/petdex/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=7&color=737b86&logo=github)](https://github.com/crafter-station/petdex/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/crafter-station/petdex/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：开发者能否把 Petdex 作为 DSH Web 会话的桌面状态提醒，并知道何时必须回到宿主确认结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装后什么信号能说明事件桥已经接通，怎样退出？

**研究主题**：场景与需求、依赖、兼容与流程、效果与总成本

#### 完整回答

已有 Petdex 的 macOS 开发者，若常把 DSH Web 留在后台，可以用桌面宠物提醒自己返回检查。README 给出的起步顺序是从桌面设置安装、重启 DSH Web 再触发真实会话事件，安装完成只表示准备重启。组件为私包，由内嵌归档交付，清单的入口绑定 src/index.js。宿主启动时登记已有会话，并监听后续创建、销毁和事件；运行用户需能读取同一桌面凭据。若使用自定义 DSH_HOME，桌面进程和发起 DSH 的 shell 应指到相同 profile，否则安装成功也可能装进别处。退出按作者流程移除该 profile 中的插件并重启。所需安装时间和网络耗量没有测量。

#### 证据与依据

**依据 1 · 作者声明**：[packages/petdex-desktop-native/integrations/dsh/README.md:3-23](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/README.md#L3-L23)

作者区分支持范围、安装、重启和真实事件回执。

<details>
<summary>查看原文（21行）</summary>

````text
This bundled plugin mirrors normalized DeepSeek Harness Web session events into the local Petdex desktop app.

The first release supports macOS and the DSH `web` profile. Petdex must be running with hooks enabled. Installation requires `npx` and network access to the npm registry; it supplies its own pinned DSH CLI and `pnpm`, so a global `pnpm` installation is not required.

## Install from Petdex

Start DSH Web as usual:

```bash
npx @deepseek-ai/dsh web
```

Open Petdex Settings, find DeepSeek Harness under Agents, and select Install. When the command finishes, restart DSH Web manually and start or continue a task.

The installed profile is not hot-loaded. Petdex shows `Connected` only after the restarted plugin receives and forwards a real DSH event; installation by itself reports that a restart is required.

## Custom DSH home

Petdex reads the DSH Web profile from `$DSH_HOME/profiles/web` when `DSH_HOME` is present in the Petdex process environment. Otherwise it uses `~/.dsh/profiles/web`.

A Finder-launched app does not inherit variables defined only in an interactive shell. If DSH uses a custom home, make the same `DSH_HOME` available to Petdex before installing or checking the integration.
````

</details>

**依据 2 · 作者声明**：[packages/petdex-desktop-native/integrations/dsh/README.md:49-53](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/README.md#L49-L53)

作者描述卸载范围与重启。

```text
## Remove

Select Remove from the same Petdex Settings row. The command removes only `@petdex/dsh-plugin` from the DSH `web` profile. It does not modify DSH profiles, sessions, models, or other plugins.

Restart DSH Web after removal so the running process unloads the plugin.
```

**依据 3 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/package.json:2-17](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/package.json#L2-L17)

私包、发布文件和装配的宿主补丁。

<details>
<summary>查看原文（16行）</summary>

```text
  "name": "@petdex/dsh-plugin",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "main": "./src/index.js",
  "files": [
    "src/index.js",
    "src/normalize.js",
    "cordis.patch.yml",
    "LICENSE"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

</details>

**依据 4 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/src/index.js:151-162](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/src/index.js#L151-L162)

已有会话接入与全局监听。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx, config = {}) {
  const bridge = createBridge(config);
  for (const session of ctx.sessions.list()) bridge.onCreated(session);
  const global = { global: true };
  ctx.on("session/created", (session) => bridge.onCreated(session), global);
  ctx.on("session/disposed", (session) => bridge.onDisposed(session), global);
  ctx.on(
    "session/event",
    (session, event) => bridge.onEvent(session, event),
    global,
  );
}
```

</details>

#### 缺口

- 未验证实际桌面安装及非默认 DSH_HOME 路径
  **影响**：无法保证任一机器上的提醒可见
  **进一步探讨**：用固定 Web profile 检查插件已加载，再制造一个普通任务并记录桌面状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 并行子会话的进度、批准和完成怎样变成卡片？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

相较反复切回 DSH Web，本插件将多个子会话脉冲折到根会话卡片，供开发者在桌面查看。正规化器维护会话父链与各源序列号，忽略已见或倒序事件；批准请求以来源会话及批准标识记在根会话上，仍有未决项时继续保持待注意。一个子会话结束只得到子会话动态，根会话结束才映射完成、阻塞和失败。发送的两份请求分别更新全局状态和带会话标识的气泡，文本是映射得到的提示；这里看见会话标识和事件类型，但正文和工具参数不在线上字段中。接口指向同用户桌面令牌保护的回环服务；是否呈现同一根卡片和正确终态仍需在桌面端按实际事件核对。

#### 证据与依据

**依据 1 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/src/normalize.js:63-90](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/src/normalize.js#L63-L90)

父链、循环检查和源序列前进。

<details>
<summary>查看原文（28行）</summary>

```text
  function rootFor(sourceSessionId) {
    let current = sourceSessionId;
    const seen = new Set([current]);
    for (let depth = 0; depth < MAX_PARENT_DEPTH; depth += 1) {
      const info = sessions.get(current);
      if (info?.origin !== "subagent" || !info.parentSession) return current;
      if (seen.has(info.parentSession)) return null;
      current = info.parentSession;
      seen.add(current);
    }
    return null;
  }

  function baseProjection(session, event) {
    rememberSession(session);
    const sourceSessionId = safeId(session?.id);
    if (!sourceSessionId || !Number.isSafeInteger(event?.seq)) return null;
    const previousSeq = highWater.get(sourceSessionId);
    if (previousSeq !== undefined && event.seq <= previousSeq) return null;
    highWater.set(sourceSessionId, event.seq);

    const rootSessionId = rootFor(sourceSessionId);
    if (!rootSessionId) return null;
    return {
      rootSessionId,
      sourceSessionId,
      sourceSeq: event.seq,
      occurredAt: Number.isFinite(event.time) ? event.time : Date.now(),
```

</details>

**依据 2 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/src/normalize.js:99-161](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/src/normalize.js#L99-L161)

待批准聚合与根/子会话结束的差别。

<details>
<summary>查看原文（63行）</summary>

```text
    if (event.type === "approval/asked") {
      const open = approvals.get(base.rootSessionId) ?? new Set();
      open.add(`${base.sourceSessionId}:${approvalId(event)}`);
      approvals.set(base.rootSessionId, open);
      return {
        kind: "intervention.requested",
        ...base,
        state: "waiting",
        text: "Needs your attention",
        busy: true,
      };
    }

    if (event.type === "approval/decided") {
      const open = approvals.get(base.rootSessionId) ?? new Set();
      open.delete(`${base.sourceSessionId}:${approvalId(event)}`);
      if (open.size === 0) approvals.delete(base.rootSessionId);
      return {
        kind:
          open.size === 0 ? "intervention.resolved" : "intervention.requested",
        ...base,
        state: open.size === 0 ? "running" : "waiting",
        text: open.size === 0 ? "Working" : "Needs your attention",
        busy: true,
      };
    }

    if (event.type === "turn/end") {
      if (base.sourceSessionId !== base.rootSessionId) {
        return {
          kind: "subagent.updated",
          ...base,
          state: "running",
          text: "Subagent finished",
          busy: true,
        };
      }
      const reason = safeId(event.data?.reason?.kind) ?? "error";
      if (reason === "completed") {
        return {
          kind: "turn.completed",
          ...base,
          state: "waving",
          text: "Done",
          busy: false,
        };
      }
      if (reason === "blocked" || reason === "max-tokens") {
        return {
          kind: "turn.blocked",
          ...base,
          state: "waiting",
          text: "Needs your attention",
          busy: true,
        };
      }
      return {
        kind: "turn.failed",
        ...base,
        state: "failed",
        text: "Stopped",
        busy: false,
      };
```

</details>

**依据 3 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/src/index.js:24-48](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/src/index.js#L24-L48)

实际转发字段范围，不发送正文。

<details>
<summary>查看原文（25行）</summary>

```text
export function projectionToRequests(projection, token) {
  const headers = { "x-petdex-update-token": token };
  return [
    {
      path: "/state",
      headers,
      body: { state: projection.state, agent_source: "dsh" },
    },
    {
      path: "/bubble",
      headers,
      body: {
        text: projection.text,
        title: "DeepSeek Harness",
        busy: projection.busy,
        agent_source: "dsh",
        session_id: projection.rootSessionId,
        source_app: "default_browser",
        integration_version: INTEGRATION_VERSION,
        source_session_id: projection.sourceSessionId,
        source_seq: projection.sourceSeq,
        event_kind: projection.kind,
      },
    },
  ];
```

</details>

**依据 4 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/src/index.js:71-79](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/src/index.js#L71-L79)

同用户令牌与两请求并发投递。

```text
async function deliverToPetdex(projection) {
  const tokenPath = join(homedir(), ".petdex", "runtime", "update-token");
  const token = (await readFile(tokenPath, "utf8")).trim();
  if (!token) return;
  await Promise.all(
    projectionToRequests(projection, token).map((request) =>
      postRequest(request),
    ),
  );
```

**依据 5 · 源码核查**：[packages/petdex-desktop-native/src/hook_server.zig:2-6](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/src/hook_server.zig#L2-L6)

桌面回环服务的接口契约。

```text
//! 127.0.0.1:7777. Same contract the hooks already speak: token-gated
//! POST /state, /bubble and /bubble/title (header x-petdex-update-token, token file
//! at ~/.petdex/runtime/update-token mode 0600, regenerated per
//! session), shared 30/s rate limit, and the read endpoints /health,
//! /whoami, /state, /bubble, /init-status. /update endpoints answer
```

#### 缺口

- 未获得固定版本并发会话的桌面状态轨迹
  **影响**：不能承诺跨会话顺序或准确可见性
  **进一步探讨**：比较两个根及各自子会话的 DSH 事件序列与卡片状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候会漏提醒，有什么验证和退路？

**研究主题**：缺陷与关键质疑、新假设与验证、采用判断

#### 完整回答

队列允许覆盖相同根会话的旧非关键进度，有压力时先淘汰可替换进度；队列满且全为关键事件时，新关键事件仍可能挤掉队首。两请求并发无事务边界，可能只更新其中一个显示面。每个网络请求有短超时，投递错误被吞掉以免拖累 DSH，缺令牌时也不发送。桌面显得空闲因此不能证明 DSH 任务完成或无需批准；动作和结果仍以 DSH Web 为准。可试验让桌面明确标记最后一次收到的 DSH 进度及是否过期，比较同任务在桌面停止和恢复期间误判次数；若现设计已能提供同等识别率，或额外状态让无关提醒变多，就没有改动依据。

#### 证据与依据

**依据 1 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/src/index.js:51-79](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/src/index.js#L51-L79)

短超时、无令牌停发和并发请求。

<details>
<summary>查看原文（29行）</summary>

```text
async function postRequest(request) {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), REQUEST_TIMEOUT_MS);
  try {
    const response = await fetch(`${HOOK_SERVER}${request.path}`, {
      method: "POST",
      headers: {
        ...request.headers,
        "content-type": "application/json",
      },
      body: JSON.stringify(request.body),
      signal: controller.signal,
    });
    if (!response.ok)
      throw new Error(`Petdex hook returned ${response.status}`);
  } finally {
    clearTimeout(timeout);
  }
}

async function deliverToPetdex(projection) {
  const tokenPath = join(homedir(), ".petdex", "runtime", "update-token");
  const token = (await readFile(tokenPath, "utf8")).trim();
  if (!token) return;
  await Promise.all(
    projectionToRequests(projection, token).map((request) =>
      postRequest(request),
    ),
  );
```

</details>

**依据 2 · 源码核查**：[packages/petdex-desktop-native/integrations/dsh/src/index.js:88-128](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/src/index.js#L88-L128)

异常吞掉、合并和淘汰的确切条件。

<details>
<summary>查看原文（41行）</summary>

```text
  async function drain() {
    while (pending.length > 0) {
      const projection = pending.shift();
      try {
        await deliver(projection);
      } catch {
        // Petdex is optional UI. Its absence must never affect DSH.
      }
    }
  }

  function ensureDrain() {
    if (draining) return;
    draining = drain().finally(() => {
      draining = null;
      if (pending.length > 0) ensureDrain();
    });
  }

  function enqueue(projection) {
    if (!isCritical(projection)) {
      for (let index = pending.length - 1; index >= 0; index -= 1) {
        const queued = pending[index];
        if (
          queued.rootSessionId === projection.rootSessionId &&
          !isCritical(queued)
        ) {
          pending[index] = projection;
          ensureDrain();
          return;
        }
      }
    }

    if (pending.length >= MAX_PENDING) {
      const replaceable = pending.findIndex((event) => !isCritical(event));
      if (replaceable >= 0) pending.splice(replaceable, 1);
      else if (!isCritical(projection)) return;
      else pending.shift();
    }
    pending.push(projection);
```

</details>

**依据 3 · 作者声明**：[packages/petdex-desktop-native/integrations/dsh/README.md:35-47](https://github.com/crafter-station/petdex/blob/917ede68d558e80330a3bb09261c73e349941d47/packages/petdex-desktop-native/integrations/dsh/README.md#L35-L47)

批准仅信息提示，点击宠物也有浏览器定位限制。

<details>
<summary>查看原文（13行）</summary>

```text
| Turn failed or stopped | `failed`, expiring card |

Approvals are informational. Petdex does not approve or reject requests; it shows the orange attention state and leaves the action in DSH Web.

## Runtime behavior

Each top-level DSH session owns one Petdex task card. Subagent sessions resolve to their top-level parent, and workflow, goal, and compaction events update that parent card instead of creating separate cards.

The plugin listens only to official session lifecycle events. It forwards a strict, content-free projection containing normalized state, display text, session identifiers, sequence number, and event kind. Prompts, tool arguments, model output, and approval contents are not forwarded. Requests go only to Petdex's token-gated loopback hook server.

Events are ordered per source session. Duplicate or stale sequence numbers are ignored, replaceable progress updates may be coalesced, and intervention or final turn events remain prioritized.

Clicking the pet activates the currently running macOS default browser. It does not identify the browser or tab that owns a DSH session, navigate to a session URL, or create a new tab.
```

</details>

#### 缺口

- 没有高频事件及服务中断的真实桌面观测
  **影响**：通常负载下丢关键事件的概率未知
  **进一步探讨**：对同样的合法会话动作分别在服务正常与停止期间记录卡片遗漏、延迟及回退操作

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
