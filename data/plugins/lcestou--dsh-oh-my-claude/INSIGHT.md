# DSH Oh My Claude

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7f63ef7](https://github.com/lcestou/dsh-oh-my-claude/tree/7f63ef73d77a41901b313311d55e19be263eaa80)

<!-- BEGIN META -->
[![GitHub ★ 56](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=56&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lcestou/dsh-oh-my-claude) [![npm 30d 8,579](https://img.shields.io/static/v1?label=npm+30d&message=8%2C579&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-oh-my-claude) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-oh-my-claude)
<!-- END META -->

> **功能**：把 Claude Code 任务接到 DSH，同时保留宿主审批与会话修复线索。

> **亮点**：接入当前 DSH 会话并为审批、修复提供独立回执。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：能打开会话也无法证明外部上下文均已恢复。[Q03](#research-q03)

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
  - [Q01 · Claude Code 用户在 DSH 能复用什么？](#detail-section-11)
  - [Q02 · 请求审批分支如何处理未知或失败？](#detail-section-12)
  - [Q03 · 记录损坏后修复能保证哪些结果？](#detail-section-13)
  - [Q04 · 怎样验证采用条件及退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有受管 Claude Code 环境并愿意逐条核接线的维护者

在原 Claude Code 入口手工处理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型接入 | 复用 Claude Code | 需已授权环境 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与合规 Claude Code | 必需 | 任务与审批 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试验 | 隔离只读任务 | 核工作区与回执 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 实际模型及宿主 | 核配置和历史恢复 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话 | 审批与修复路径可查 | 现场恢复未测 |

> **思考**：能打开会话也无法证明外部上下文均已恢复。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：接入当前 DSH 会话并为审批、修复提供独立回执。[Q01](#research-q01) [Q03](#research-q03)

根组件注册宿主适配器，结合远端目录、审批和会话读回。

<a id="detail-section-5"></a>

### 1.4 主要限制

能打开会话也无法证明外部上下文均已恢复。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

维护合规 Claude Code 环境的 DSH 用户可先观察一个只读任务。相比另开 CLI，宿主可协调适配器和已需要的审批，并核会话读回。若位置、审批或恢复不符，就回原 CLI。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/adapter.ts、src/adapter/box-route.ts、src/adapter/class.ts、src/session-heal.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：维护者在经授权的工作区用一条只读任务对照原本 Claude Code。记录实际位置、审批回执、恢复后读取范围及用量。远端探测结果和任务执行权限分别测试，若审批或原 workspace 不能确认，就撤试用配置，恢复原 CLI。

**分析版本**

- **仓库**：[lcestou/dsh-oh-my-claude](https://github.com/lcestou/dsh-oh-my-claude)
- **版本号**：1.7.2（[固定提交 7f63ef7](https://github.com/lcestou/dsh-oh-my-claude/tree/7f63ef73d77a41901b313311d55e19be263eaa80)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同一只读任务从两入口核位置、权限和会话回读。[Q04](#research-q04)

维护者在经授权的工作区用一条只读任务对照原本 Claude Code。记录实际位置、审批回执、恢复后读取范围及用量。远端探测结果和任务执行权限分别测试，若审批或原 workspace 不能确认，就撤试用配置，恢复原 CLI。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3030 | — | — | 79798 |
| .js | source | 109 | 35709 | 26630 | 9172 | — |
| .ts | source | 238 | 76988 | 51120 | 14040 | — |
| .ts | test | 175 | 46590 | 36045 | 4011 | — |
| .tsx | source | 50 | 28017 | 21701 | 3668 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lcestou/dsh-oh-my-claude/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=17&color=737b86&logo=github)](https://github.com/lcestou/dsh-oh-my-claude/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/lcestou/dsh-oh-my-claude/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：把 Claude Code 任务接到 DSH，同时保留宿主审批与会话修复线索。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Claude Code 用户在 DSH 能复用什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有合规 Claude Code 环境的维护者可由 DSH 登记 provider/adapter，在当前宿主启动同类任务。新增远端目录探测有缓存，初次未缓存等待探测，之后过期时先用现有结果并后台刷新。远端目录可见不能证明实际执行路径及授权都有效。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.ts:200-218](https://github.com/lcestou/dsh-oh-my-claude/blob/7f63ef73d77a41901b313311d55e19be263eaa80/src/adapter.ts#L200-L218)

真实宿主注册。

<details>
<summary>查看原文（19行）</summary>

```text
/** The entry point dsh calls: build the adapter, register its provider and adapter, probe the login, and pin the instance on globalThis so a re-instantiation at boot shares the one already running. */
export function apply(ctx: PluginContext, config: Schemastery.TypeT<typeof Config>) {
  // Looked up on every read: `settings` is not in `inject`, so at apply it may not be mounted yet, and
  // a reference taken now stays undefined for the life of the process (every header wrote English).
  bindServerLocale({
    describe: (options) => ctx.get("settings")?.describe?.(options) ?? [],
  });
  const adapter = new ClaudeCodeAdapter(ctx, config);
  const claudeHome = adapter.claudeHome;
  ctx.llm.registerConfigurableProviders([
    {
      provider: adapter.providerId,
      displayName: adapter.displayName,
      settingsNs: adapter.settingsNs,
      settingsPath: [],
    },
  ]);
  adapter.registration = ctx.llm.registerAdapter([adapter.providerId], adapter);
  void opinions.prime();
```

</details>

**依据 2 · 源码核查**：[src/adapter/box-route.ts:198-214](https://github.com/lcestou/dsh-oh-my-claude/blob/7f63ef73d77a41901b313311d55e19be263eaa80/src/adapter/box-route.ts#L198-L214)

远端目录保留及刷新。

<details>
<summary>查看原文（17行）</summary>

```text
export async function boxRouteOf(
  host: string,
  run: BoxRunner = sshRun,
  now = Date.now(),
): Promise<BoxRoute | undefined> {
  const hit = kept.get(host);

  if (!hit) {
    return refreshBoxRoute(host, run);
  }

  if (now - hit.at >= PROBE_TTL_MS) {
    void refreshBoxRoute(host, run);
  }

  return hit.box;
}
```

</details>

#### 缺口

- 本地和远端运行环境未验证
  **影响**：缓存可能陈旧或缺权限
  **进一步探讨**：用合规离线替身核所选工作区、模型和提供方

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 请求审批分支如何处理未知或失败？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

已进入宿主审批分支的请求须绑定当前 Agent。没有审批服务或代理时明确拒绝；审批调用绑定工具号和取消信号，异常返回拒绝。不能据这个分支推导任何 Claude 工具都送宿主审批。远端任务同样需由管理员确定权限与实际影像。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter/class.ts:10257-10277](https://github.com/lcestou/dsh-oh-my-claude/blob/7f63ef73d77a41901b313311d55e19be263eaa80/src/adapter/class.ts#L10257-L10277)

绑定宿主审批及拒绝路径。

<details>
<summary>查看原文（21行）</summary>

```text
    const approval = this.ctx?.approval;

    if (!approval || !agent) {
      return denyResult(toolUseId, "dsh approval is unavailable for this session");
    }

    let outcome: ApprovalOutcome;

    try {
      outcome = await approval.request({
        agent,
        toolName,
        // dsh's ACP bridge (DSH Desktop) answers only a request that names its tool call; without
        // it the waterfall falls through and every ask settles "unavailable" in a millisecond (#202).
        callId: toolUseId,
        reason: permissionReason(toolName, input, request),
        signal,
      });
    } catch (error) {
      return denyResult(toolUseId, `approval failed: ${errorText(error)}`);
    }
```

</details>

**依据 2 · 源码核查**：[src/adapter/class.ts:10290-10292](https://github.com/lcestou/dsh-oh-my-claude/blob/7f63ef73d77a41901b313311d55e19be263eaa80/src/adapter/class.ts#L10290-L10292)

单次已授权的处理。

```text
    if (outcome === "allowed-once") {
      return allowResult(toolUseId, input);
    }
```

#### 缺口

- 宿主实际审批 UI 和各子工具范围未测
  **影响**：需独立确认审批、停止与审计
  **进一步探讨**：仅模拟已需审批动作，核拒绝和取消都不执行

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 记录损坏后修复能保证哪些结果？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

当前固定修复先用会话目录验证内存副本，修复无变化或迁移拒绝时返回未知。可落盘时保存备份后重试加载，重试失败还原备份。修复能恢复 DSH 可读性，不能重建外部 CLI 所有任务上下文、工具副作用或远端留存。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-heal.ts:154-183](https://github.com/lcestou/dsh-oh-my-claude/blob/7f63ef73d77a41901b313311d55e19be263eaa80/src/session-heal.ts#L154-L183)

先迁移后落盘、重试失败恢复备份。

<details>
<summary>查看原文（30行）</summary>

```text
  if (catalog === undefined) {
    return unknown("no session-format catalog");
  }

  const fixed = repair(structuredClone(log.rows), log.header.version);
  const refused = migrate(catalog, log.header, structuredClone(fixed.rows));

  if (refused !== undefined) {
    return unknown(refused);
  }

  if (!fixed.addedHead && fixed.droppedCalls === 0 && fixed.closedCalls === 0) {
    return unknown(`nothing to repair for: ${reason.slice(0, 200)}`);
  }

  const bak = writeLog(path, log.header, fixed.rows);

  const did = {
    droppedCalls: fixed.droppedCalls,
    addedHead: fixed.addedHead,
    closedCalls: fixed.closedCalls,
  };

  const again = await probeLoad(host, id);

  if (again === undefined) {
    return settle({ path, ...(await statPair(path)), verdict: "healed", bak, did, at: Date.now() });
  }

  restoreBak(path, bak);
```

</details>

#### 缺口

- 重启后外部会话和本地记录一致性未执行
  **影响**：修复后仍可能缺失上下文
  **进一步探讨**：用无敏感日志替身核原备份、修复日志和加载身份

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证采用条件及退出？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

维护者在经授权的工作区用一条只读任务对照原本 Claude Code。记录实际位置、审批回执、恢复后读取范围及用量。远端探测结果和任务执行权限分别测试，若审批或原 workspace 不能确认，就撤试用配置，恢复原 CLI。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter/box-route.ts:198-214](https://github.com/lcestou/dsh-oh-my-claude/blob/7f63ef73d77a41901b313311d55e19be263eaa80/src/adapter/box-route.ts#L198-L214)

远端探测缓存及刷新。

<details>
<summary>查看原文（17行）</summary>

```text
export async function boxRouteOf(
  host: string,
  run: BoxRunner = sshRun,
  now = Date.now(),
): Promise<BoxRoute | undefined> {
  const hit = kept.get(host);

  if (!hit) {
    return refreshBoxRoute(host, run);
  }

  if (now - hit.at >= PROBE_TTL_MS) {
    void refreshBoxRoute(host, run);
  }

  return hit.box;
}
```

</details>

**依据 2 · 源码核查**：[src/session-heal.ts:169-183](https://github.com/lcestou/dsh-oh-my-claude/blob/7f63ef73d77a41901b313311d55e19be263eaa80/src/session-heal.ts#L169-L183)

有备份和失败恢复。

<details>
<summary>查看原文（15行）</summary>

```text
  const bak = writeLog(path, log.header, fixed.rows);

  const did = {
    droppedCalls: fixed.droppedCalls,
    addedHead: fixed.addedHead,
    closedCalls: fixed.closedCalls,
  };

  const again = await probeLoad(host, id);

  if (again === undefined) {
    return settle({ path, ...(await statPair(path)), verdict: "healed", bak, did, at: Date.now() });
  }

  restoreBak(path, bak);
```

</details>

#### 缺口

- 真实远端任务、费用和退出未验证
  **影响**：路径和权限不可混用
  **进一步探讨**：比较手工 CLI 与 DSH 的审批、保留输出和实际账单

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
