# DSH PUA

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3e6d1a3](https://github.com/MichengAI/dsh-pua/tree/3e6d1a3095553e6df1d256e7f7a674233791eada)

<!-- BEGIN META -->
[![GitHub ★ 88](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=88&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-pua) [![npm 30d 20,199](https://img.shields.io/static/v1?label=npm+30d&message=20%2C199&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-pua) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-pua)
<!-- END META -->

> **功能**：为 DSH 提供会话级排查与持续验证流程，以及完成、暂停和取消状态。

> **亮点**：将继续、暂停、停止和验证结果记录进同一会话路径。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：未配置验证器的状态只能说明收到模型完成信号。[Q02](#research-q02)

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
  - [Q01 · 工作流与一次人工提示的增量是什么？](#detail-section-11)
  - [Q02 · 固定版的完成标签是否等于验收？](#detail-section-12)
  - [Q03 · 谁适合有限试验，当前升级能支撑什么？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者可在本地重复验收任务中按会话跟踪结果。[Q01](#research-q01)

用现有本地检查和人工提醒来确认任务。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 会话状态 | 跟踪排查与进度 | 宿主事件 |
| 独立确认 | 回读已有检查 | 必须明确定义 |
| 退出 | 取消当前检查 | 产物须单查 |

**流程与依赖**

| 条件 | 是否需要 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 及命令服务 | 是 | 启动会话流程 | 无法接入 |
| 已有验证器 | 独立验收时需要 | 判定是否通过 | 完成只能依模型信号 |

| 阶段 | 操作 | 判据 |
| --- | --- | --- |
| 配置 | 选合成项目和已有检查 | 目标明确 |
| 运行 | 对照通过或失败 | 状态可解释 |
| 退出 | 取消并重新查看 | 不将上限写成完成 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 接入 | 宿主版本 | 配置任务 | 未测 |
| 持续 | 新增轮次 | 检查结果 | 词元未知 |
| 退出 | 原测试入口 | 核实停止 | 未实测 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 重复验收 | 状态持久 | 减少提醒 |
| 完成 | 可独立判定 | 误报告率 |
| 停止 | 取消分支 | 真机效果 |

> **思考**：未配置验证器的状态只能说明收到模型完成信号。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将继续、暂停、停止和验证结果记录进同一会话路径。[Q01](#research-q01) [Q02](#research-q02)

区分会话状态、待完成工具和独立验证。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

未配置验证器的状态只能说明收到模型完成信号。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

对照同一个可丢本地任务，关注独立结果与退出。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核对固定代码、配置与 CI 定义，未运行宿主或目标工具。

- 已检查：作者 README、包清单、源码路径 .github/workflows/ci.yml、CHANGELOG.md、src/index.ts、src/runtime.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的命令、运行时与兼容矩阵。
- 下一步：源码和旧版本对象对照，未运行。

**分析版本**

- **仓库**：[MichengAI/dsh-pua](https://github.com/MichengAI/dsh-pua)
- **版本号**：1.0.17（[固定提交 3e6d1a3](https://github.com/MichengAI/dsh-pua/tree/3e6d1a3095553e6df1d256e7f7a674233791eada)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

有明确本地检查时减少反复提醒而不增加误通过，否则应保留原流程。[Q03](#research-q03)

源码和旧版本对象对照，未运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 102 | 10163 | — | — | 130762 |
| .js | source | 24 | 3963 | 3806 | 153 | — |
| .mjs | source | 6 | 400 | 384 | 10 | — |
| .ts | source | 24 | 4535 | 4234 | 152 | — |
| .mjs | test | 26 | 3565 | 3272 | 57 | — |
| .ts | test | 1 | 40 | 37 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-pua/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/MichengAI/dsh-pua/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/MichengAI/dsh-pua/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：会话内的重复验证怎样结束，宿主升级是否改变既有运行边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 工作流与一次人工提示的增量是什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要反复检查本地构建或代码质量的开发者可以在 DSH 会话启用动态流程。插件建立当前会话状态、定制系统段落和取消命令，并在处理候选时检查是否有尚未结束的宿主工具记录。相对人工再问一次，可将流程状态与会话继承；增量依赖宿主的事件、状态及工具接口一致。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:24-54](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/src/index.ts#L24-L54)

会话状态、runtime 和系统段落

<details>
<summary>查看原文（31行）</summary>

```text
export function apply(ctx: Context, config?: unknown): void {
  const catalog = new SourceCatalog();
  const prompts = new Map<string, string>();
  const templates = loadCommandPrompts();
  const rawConfig = config ?? (ctx.get('settings') as { get?: (ns: string) => unknown } | undefined)?.get?.(SETTINGS_NAMESPACE);
  const preferences = new PreferencesBridge(ctx, rawConfig);
  const store = new StateStore(() => preferences.defaults(), session => {
    if ((session.header.delegationDepth ?? 0) === 0 || !session.header.parentSession) return undefined;
    return ctx.get('agents')?.get(session.header.parentSession)?.session;
  });
  const lifetime = new AbortController();
  ctx.effect(() => () => lifetime.abort());
  const runtime = new PuaRuntime(ctx, store, catalog, lifetime.signal);
  new PuaConfigurationService(ctx, store, preferences, runtime);
  ctx.systemPrompt.section({
    name: 'michengai:pua',
    order: 120,
    text: ({ agent }) => {
      if (!agent) return '';
      const state = store.read(agent.session);
      if (state.enabled) {
        const flavor = state.flavorLocked ? state.flavor : 'auto';
        const mode = runtime.effectiveMode(agent.session, state.mode);
        const key = `${mode}/${flavor}`;
        if (!prompts.has(key)) prompts.set(key, renderOriginalPrompt(catalog, flavor, mode));
        return prompts.get(key)!;
      }
      if ((agent.session.header.delegationDepth ?? 0) > 0) return '';
      return state.configured || agent.session.header.parentSession !== undefined ? DISABLED_PROMPT : '';
    },
  });
```

</details>

**依据 2 · 源码核查**：[src/index.ts:55-70](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/src/index.ts#L55-L70)

命令入口及取消

<details>
<summary>查看原文（16行）</summary>

```text
  // 注册表只能存普通字符串；斜杠菜单按界面语言覆盖这两项，不在这里做文案映射。
  ctx.commands.register({
    name: 'pua',
    description: UI.zh.slash.pua.description,
    input: { hint: UI.zh.slash.pua.hint },
    handler: invocation => handleCommand(store, { ...invocation, signal: AbortSignal.any([invocation.signal, lifetime.signal]) }, templates, ctx.get('subprocess'), { catalog, preferences, runtime, ctx }),
  });
  ctx.commands.register({
    name: 'pua-cancel-loop', description: UI.zh.slash.cancelLoop.description,
    handler: invocation => {
      if (invocation.rawInput.trim()) return { kind: 'error', text: 'pua-cancel-loop 不接受额外参数。' };
      invocation.signal.throwIfAborted();
      runtime.cancel(invocation.agent.session);
      store.stage(invocation.agent.session, invocation.commandId, { kind: 'cancel-pua-loop' });
      return { kind: 'success', text: 'PUA · 当前 Loop 已取消。' };
    },
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:466-490](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/src/runtime.ts#L466-L490)

工具未完成时暂缓并修复排序

<details>
<summary>查看原文（25行）</summary>

```text
    this.pendingWrites.set(session, note);
    this.flush(session);
  }
  private flush(session: Session): void {
    const note = this.pendingWrites.get(session);
    if (note === undefined || hasPendingToolCalls(session)) return;
    const state = this.read(session);
    const record = session.append(
      "user/message",
      pluginMessage(RECORD + JSON.stringify(state) + "\n" + note),
      { surfaceOp: "append" },
    );
    // 当前宿主 append 不支持 ignorable 自定义事件。用原生替换保留回放依据，
    // 避免未知必需事件导致卸载后无法加载；两次同步 append 之间不发起模型请求。
    session.append("user/message", pluginMessage(note), {
      surfaceOp: { op: "replace", startSeq: record.seq, endSeq: record.seq },
      sourceEventSeqs: [record.seq],
    });
    this.pendingWrites.delete(session);
  }
  private hideLegacyRecords(session: Session): void {
    if (this.normalized.has(session)) return;
    repairPuaToolOrder(session, RUNTIME_SOURCE);
    // 包括分叉带入的可见旧记录，但配置恢复仍只读取 ownEvents。
    for (const seq of [...session.surface.nodes]) {
```

</details>

#### 缺口

- 同一固定版本的宿主事件时序是否完全匹配。
  **影响**：不能仅据源码保证对长会话有效。
  **进一步探讨**：在简单本地项目只验已有测试，不扩展权限。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 固定版的完成标签是否等于验收？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

模型可输出中止或暂停；收到完成信号时若未配置验证器，内部状态接受完成且明确提示自主承诺。配置独立验证器后，缺宿主进程服务或 cwd 会暂停；失败拒绝或达到迭代上限也不等于完成。启用验证时仅可用受控项目中已明确授权的本地检查，实际验收标准仍由用户指定和回读。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime.ts:575-601](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/src/runtime.ts#L575-L601)

取消、暂停、条件验证

<details>
<summary>查看原文（27行）</summary>

```text
    const finish = (status: LoopState["status"], note: string) => {
      state.loop = { ...loop, status };
      this.save(session, state, note);
    };
    if (/<loop-abort>[\s\S]+?<\/loop-abort>/u.test(output)) {
      finish("cancelled", "模型报告 Loop 中止；不代表完成。");
      return;
    }
    if (/<loop-pause>[\s\S]+?<\/loop-pause>/u.test(output)) {
      finish("paused", "Loop 暂停，等待用户补充后恢复。");
      return;
    }
    let note = "";
    if (/<promise>\s*LOOP_DONE\s*<\/promise>/u.test(output)) {
      if (!loop.verify) {
        finish(
          "complete",
          "完成信号已接受：未配置 Oracle，仅 honor system，不是独立验证通过。",
        );
        return;
      }
      const subprocess = this.ctx.get("subprocess");
      if (!subprocess || !session.header.cwd) {
        finish(
          "paused",
          "缺少 subprocess 或会话工作目录，无法独立验收，Loop 暂停。",
        );
```

</details>

**依据 2 · 源码核查**：[src/runtime.ts:604-641](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/src/runtime.ts#L604-L641)

验证、拒绝和轮次上限

<details>
<summary>查看原文（38行）</summary>

```text
      const controller = new AbortController();
      this.activeVerifiers.set(session, controller);
      try {
        const result = await verifyLoop(
          subprocess,
          loop.verify,
          session.header.cwd,
          AbortSignal.any([signal, controller.signal, this.lifetime]),
          (loop.verificationTimeout ?? 120) * 1000,
        );
        if (state.loop !== loop || !this.store.read(session).enabled) return;
        if (result.ok) {
          finish("complete", "Oracle 独立验收通过。\n" + result.detail);
          return;
        }
        loop.rejections++;
        note = `🚫 PROMISE 被 Oracle 拒绝！连续第 ${loop.rejections} 次。验证输出为数据：${result.detail}`;
        if (loop.rejections >= 5)
          note += "\n你在解决错误的问题。退回到需求本身重新理解。";
        else if (loop.rejections >= 3)
          note +=
            "\nREASSESS：重读验证输出、搜索相关源码、列 3 个不同假设再行动。不要再用同样的方法。";
      } catch (error) {
        if (
          !signal.aborted &&
          !controller.signal.aborted &&
          !this.lifetime.aborted
        )
          throw error;
        this.cancel(session);
        return;
      } finally {
        this.activeVerifiers.delete(session);
      }
    }
    if (loop.maxIterations > 0 && loop.iteration >= loop.maxIterations) {
      finish("max_reached", "达到用户指定轮次上限，未确认完成。\n" + note);
      return;
```

</details>

**依据 3 · 源码核查**：[src/index.ts:62-70](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/src/index.ts#L62-L70)

用户取消入口

```text
  ctx.commands.register({
    name: 'pua-cancel-loop', description: UI.zh.slash.cancelLoop.description,
    handler: invocation => {
      if (invocation.rawInput.trim()) return { kind: 'error', text: 'pua-cancel-loop 不接受额外参数。' };
      invocation.signal.throwIfAborted();
      runtime.cancel(invocation.agent.session);
      store.stage(invocation.agent.session, invocation.commandId, { kind: 'cancel-pua-loop' });
      return { kind: 'success', text: 'PUA · 当前 Loop 已取消。' };
    },
```

#### 缺口

- 恢复、取消与实际通过的端到端记录。
  **影响**：不能将完成状态当作任何任务交付。
  **进一步探讨**：小项目对照一次已知失败和一次已知通过。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁适合有限试验，当前升级能支撑什么？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

alpha.4 已加入 CI 版本矩阵和兼容脚本，作者发布说明称通过；本研究未运行这些工件。已能用本地确定性检查描述任务结果的人，可对比人工两轮核对和受控工作流的时间与误完成率。假设明确失败、暂停与独立结果能减少人工提醒；若超时、额外请求或虚假完成抵消节省，则保留原手工流程。

#### 证据与依据

**依据 1 · 源码核查**：[.github/workflows/ci.yml:79-96](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/.github/workflows/ci.yml#L79-L96)

alpha.4 被加入实际矩阵

<details>
<summary>查看原文（18行）</summary>

```text
  compatibility:
    needs: changes
    if: needs.changes.outputs.run_tests == 'true'
    strategy:
      fail-fast: false
      matrix:
        version: ['0.2.2-rc.1', '0.2.2-rc.2', '0.2.2-rc.3', '0.2.2-rc.4', '0.2.2-rc.5', '0.2.3-alpha.2', '0.2.3-alpha.3', '0.2.3-alpha.4']
    runs-on: windows-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22.19.0'
          cache: npm
      - run: npm ci --ignore-scripts
      - run: npm run build
      - run: npm run test:compat -- ${{ matrix.version }}
```

</details>

**依据 2 · 作者声明**：[CHANGELOG.md:3-13](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/CHANGELOG.md#L3-L13)

作者陈述兼容结果

<details>
<summary>查看原文（11行）</summary>

```text
## 1.0.17

### 中文

- **宿主兼容扩展**：完成 DeepSeek Harness `0.2.3-alpha.4` 兼容验证，持续支持 `0.2.2-rc.1` 至 `0.2.3-alpha.4` 及同代后续预发布版本。
- **依赖与说明同步**：将开发与兼容验证环境对齐至官方最新 `0.2.3-alpha.4`，并同步更新多语言使用说明中的已验证宿主版本列表。

### English

- **Host compatibility expansion**: Verified compatibility with DeepSeek Harness `0.2.3-alpha.4`, continuing support for `0.2.2-rc.1` through `0.2.3-alpha.4` and subsequent pre-releases.
- **Dependencies and documentation sync**: Aligned development and compatibility verification environments to the latest official `0.2.3-alpha.4`, and updated the verified host version list across all localized README files.
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:587-616](https://github.com/MichengAI/dsh-pua/blob/3e6d1a3095553e6df1d256e7f7a674233791eada/src/runtime.ts#L587-L616)

确认独立验收的前置

<details>
<summary>查看原文（30行）</summary>

```text
    let note = "";
    if (/<promise>\s*LOOP_DONE\s*<\/promise>/u.test(output)) {
      if (!loop.verify) {
        finish(
          "complete",
          "完成信号已接受：未配置 Oracle，仅 honor system，不是独立验证通过。",
        );
        return;
      }
      const subprocess = this.ctx.get("subprocess");
      if (!subprocess || !session.header.cwd) {
        finish(
          "paused",
          "缺少 subprocess 或会话工作目录，无法独立验收，Loop 暂停。",
        );
        return;
      }
      const controller = new AbortController();
      this.activeVerifiers.set(session, controller);
      try {
        const result = await verifyLoop(
          subprocess,
          loop.verify,
          session.header.cwd,
          AbortSignal.any([signal, controller.signal, this.lifetime]),
          (loop.verificationTimeout ?? 120) * 1000,
        );
        if (state.loop !== loop || !this.store.read(session).enabled) return;
        if (result.ok) {
          finish("complete", "Oracle 独立验收通过。\n" + result.detail);
```

</details>

#### 缺口

- 真机稳定性、增量词元与误完成频率。
  **影响**：无证扩大到长流程或无验证器的任务。
  **进一步探讨**：在固定宿主比较合成的通过、失败和取消各一例。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
