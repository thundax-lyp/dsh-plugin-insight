# DSH OpenViking 记忆接入

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[ea1880e](https://github.com/Rxiain/dsh-openviking/tree/ea1880e0f1ec856229e1b7aee11d615964ee34d0)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Rxiain/dsh-openviking)
<!-- END META -->

> **功能**：在 DSH 连接已授权的 OpenViking 文库和会话回忆。

> **亮点**：在 DSH 连接已授权的 OpenViking 文库和会话回忆。 [Q01](#research-q01)

> **主要限制**：模型上下文增加可能让消费者误用原文。[Q02](#research-q02)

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
  - [Q01 · 记忆怎样返回当前会话？](#detail-section-11)
  - [Q02 · 回忆在前一步失败怎样继续？](#detail-section-12)
  - [Q03 · 怎样核回忆准确率和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：常从多个 DSH 会话回找相同项目历史的人员

人工查看原会话和已有项目笔记。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆回查 | 将结果放回现有会话 | 需要已授权服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与授权 OpenViking HTTP 服务 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 与授权 OpenViking HTTP 服务 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 连接已授权的 OpenViking 文库和会话回忆。 | 实际收益未测 |

> **思考**：模型上下文增加可能让消费者误用原文。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 连接已授权的 OpenViking 文库和会话回忆。 [Q01](#research-q01)

pre-step 保留宿主原拒绝，获准后尝试刷新库、确保服务会话并准备回忆，各分支独立收敛。取消后返回现有决策，缺回忆块也继续原输入；有块时追加为插件来源消息。

<a id="detail-section-5"></a>

### 1.4 主要限制

模型上下文增加可能让消费者误用原文。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

经常跨会话复核同一项目的人员可先用公开样本试回忆。相比逐个翻原会话，插件可按工作流追加类别和命中内容。若来源、权限或命中不符，就回原会话与笔记。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用两个隔离样本记录正反结论，复查模型是否能回正确项目原文。需要停止时撤掉测试连接并核素材留存，在原会话找来源。若工作区或来源不清就关闭回忆。

**分析版本**

- **仓库**：[Rxiain/dsh-openviking](https://github.com/Rxiain/dsh-openviking)
- **版本号**：0.1.0（[固定提交 ea1880e](https://github.com/Rxiain/dsh-openviking/tree/ea1880e0f1ec856229e1b7aee11d615964ee34d0)）
- **版本日期**：2026-09-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较原记录、查回忆和退出的总耗时。[Q03](#research-q03)

用两个隔离样本记录正反结论，复查模型是否能回正确项目原文。需要停止时撤掉测试连接并核素材留存，在原会话找来源。若工作区或来源不清就关闭回忆。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 822 | — | — | 6005 |
| .js | source | 11 | 3984 | 3498 | 545 | — |
| .mjs | source | 1 | 50 | 31 | 16 | — |
| .tsx | source | 1 | 763 | 633 | 88 | — |
| .ts | source | 10 | 4305 | 3288 | 701 | — |
| .mjs | test | 8 | 2912 | 2489 | 244 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Rxiain/dsh-openviking/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Rxiain/dsh-openviking/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Rxiain/dsh-openviking/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 连接已授权的 OpenViking 文库和会话回忆。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 记忆怎样返回当前会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主注册模型工具及有条件的命令，原模型上下文提供库类别或项目提示。首轮类别概览按 Agent 取，用于说明可用资源，不证明命中原句。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:284-313](https://github.com/Rxiain/dsh-openviking/blob/ea1880e0f1ec856229e1b7aee11d615964ee34d0/src/index.ts#L284-L313)

工具、命令及初始类别上下文。

<details>
<summary>查看原文（30行）</summary>

```text
  registerOpenVikingTools(ctx, client, sessionManager, { timeoutMs: () => current().timeoutMs });

  // Human slash commands: registered only when the DSH command registry is
  // mounted (deferred through the nested inject when it mounts after us).
  // Model tools, session hooks, and auto-commit behavior are untouched.
  registerOpenVikingCommands(ctx, {
    client,
    learn: createLearnService(client),
    timeoutMs: () => current().timeoutMs,
  });

  // Synchronous providers: read the per-agent slots only, never perform I/O
  // during prompt assembly. Empty text contributes nothing.
  ctx.systemPrompt.context({
    name: "openviking:repositories",
    order: 120,
    text: () => repoContext.getPrompt(),
  });

  // Session-start memory map: a compact category overview injected once per
  // session (oh-my-pi's Memory Guidance), so the agent knows what the library
  // holds and how to fetch details before the first user message arrives.
  ctx.systemPrompt.context({
    name: "openviking:memories-startup",
    order: 125,
    text: (assembly) => {
      const agent = assembly.agent;
      return agent ? recall.takeStartupBlock(String(agent.id)) : "";
    },
  });
```

</details>

#### 缺口

- 跨项目召回准确率未测
  **影响**：提示可能增加无关上下文
  **进一步探讨**：用两个相似项目的公开素材对照原记录

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 回忆在前一步失败怎样继续？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

pre-step 保留宿主原拒绝，获准后尝试刷新库、确保服务会话并准备回忆，各分支独立收敛。取消后返回现有决策，缺回忆块也继续原输入；有块时追加为插件来源消息。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:331-355](https://github.com/Rxiain/dsh-openviking/blob/ea1880e0f1ec856229e1b7aee11d615964ee34d0/src/index.ts#L331-L355)

明确取消、回忆分支及插件来源。

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.on(
    "agent/pre-step",
    async (payload, next) => {
      const decision = await next();
      if (decision.kind !== "enter" || payload.signal.aborted) return decision;

      await Promise.allSettled([
        repoContext.refresh({ signal: payload.signal }),
        sessionManager.ensureSession(payload.agent, payload.signal),
        recall.prepareStep(String(payload.agent.id), decision.messages, payload.signal),
      ]);
      if (payload.signal.aborted) return decision;

      const block = recall.takeBlock(String(payload.agent.id));
      if (!block) return decision;
      return {
        kind: "enter",
        messages: [
          ...decision.messages,
          createUserMessage({
            content: [{ type: "text", text: block }],
            source: { kind: "dsh-openviking", plugin: "dsh-openviking" },
          }),
        ],
      };
```

</details>

#### 缺口

- 实际服务、读权限和内容留存未验证
  **影响**：模型上下文增加可能让消费者误用原文
  **进一步探讨**：经授权用模拟服务检查成功、无结果及取消

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样核回忆准确率和退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用两个隔离样本记录正反结论，复查模型是否能回正确项目原文。需要停止时撤掉测试连接并核素材留存，在原会话找来源。若工作区或来源不清就关闭回忆。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:274-284](https://github.com/Rxiain/dsh-openviking/blob/ea1880e0f1ec856229e1b7aee11d615964ee34d0/src/index.ts#L274-L284)

卸载生命周期及工具注册。

<details>
<summary>查看原文（11行）</summary>

```text
  // auto-commit timer) and the disposer (closing, timer teardown, background
  // abort, chain drain, final state save).
  ctx.effect(async () => {
    await sessionManager.init();
    await repoContext.refresh();
    return async () => {
      await sessionManager.dispose();
    };
  }, "openviking:lifecycle");

  registerOpenVikingTools(ctx, client, sessionManager, { timeoutMs: () => current().timeoutMs });
```

</details>

**依据 2 · 源码核查**：[src/index.ts:342-355](https://github.com/Rxiain/dsh-openviking/blob/ea1880e0f1ec856229e1b7aee11d615964ee34d0/src/index.ts#L342-L355)

无回忆块直接保留原决策。

<details>
<summary>查看原文（14行）</summary>

```text
      if (payload.signal.aborted) return decision;

      const block = recall.takeBlock(String(payload.agent.id));
      if (!block) return decision;
      return {
        kind: "enter",
        messages: [
          ...decision.messages,
          createUserMessage({
            content: [{ type: "text", text: block }],
            source: { kind: "dsh-openviking", plugin: "dsh-openviking" },
          }),
        ],
      };
```

</details>

#### 缺口

- 实际退出和外部资料留存未知
  **影响**：重复索引、外部服务与模型需要资源
  **进一步探讨**：比较原记录、查回忆和退出的总耗时

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
