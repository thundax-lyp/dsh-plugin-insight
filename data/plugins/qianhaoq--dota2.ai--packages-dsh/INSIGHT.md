# DSH Dota 2 复盘教练

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[ae574e6](https://github.com/qianhaoq/dota2.ai/tree/ae574e6c5ae4adf08298e78465a4a2ea7f443022/packages/dsh)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/qianhaoq/dota2.ai)
<!-- END META -->

> **功能**：在 DSH 使用回放和教练入口。

> **亮点**：在 DSH 使用回放和教练入口。 [Q01](#research-q01)

> **主要限制**：处理路径可能涉及本地回放数据。[Q02](#research-q02)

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
  - [Q01 · 在 DSH 复盘对局相比另开工具增加什么？](#detail-section-11)
  - [Q02 · 云侧数据与本地宿主动作分别在哪里？](#detail-section-12)
  - [Q03 · 如何验证复盘收益并退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：要复盘自己对局的 DSH 用户

在原回放查看器核游戏状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 对局分析 | 读回放和模型报告 | 需格式与授权确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与允许的回放服务 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 与允许的回放服务 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 使用回放和教练入口。 | 实际收益未测 |

> **思考**：处理路径可能涉及本地回放数据。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 使用回放和教练入口。 [Q01](#research-q01)

插件搭建客户端与教练和回放服务，配置中支持网络服务并使用宿主生成能力。请求与流转交服务并传入取消信号。直接注册的是 DSH 入口，代码不能凭接口保证外部解析对所有回放格式可用。

<a id="detail-section-5"></a>

### 1.4 主要限制

处理路径可能涉及本地回放数据。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

需要复盘自己对局的用户可先用一场可分享回放。相比单独开查看器，宿主能在同一会话接教练与回放。若发生不明出网或结果无法定位原回放，就回原查看器。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh/package.json、packages/dsh/cordis.patch.yml、packages/dsh/src/index.js 及固定范围 inventory；组件：packages/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：选择一场可分享回放，只问一处可用游戏内事实交叉验证的片段。对照原 replay viewer，记录复盘耗时和生成结论差异。若有数据范围、暂停、错误回执或费用无法核对，撤试用 Profile 回原工具。

**分析版本**

- **仓库**：[qianhaoq/dota2.ai](https://github.com/qianhaoq/dota2.ai)
- **版本号**：0.2.3（[固定提交 ae574e6](https://github.com/qianhaoq/dota2.ai/tree/ae574e6c5ae4adf08298e78465a4a2ea7f443022)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

核只读播放、替身账务与宿主退出。[Q03](#research-q03)

选择一场可分享回放，只问一处可用游戏内事实交叉验证的片段。对照原 replay viewer，记录复盘耗时和生成结论差异。若有数据范围、暂停、错误回执或费用无法核对，撤试用 Profile 回原工具。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 370 | — | — | 4386 |
| .mjs | source | 4 | 887 | 746 | 78 | — |
| .tsx | source | 3 | 665 | 616 | 5 | — |
| .ts | source | 2 | 432 | 393 | 16 | — |
| .js | source | 9 | 3089 | 2754 | 173 | — |
| .js | test | 2 | 2343 | 2074 | 164 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/qianhaoq/dota2.ai/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 使用回放和教练入口。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 复盘对局相比另开工具增加什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要给自己的 Dota 对局复盘的玩家，可在 DSH 通过宿主的教练和 replay 工具开始。GUI 有独立 Typert Remote，可以提交或读取流式结果和导入本地回放；没有 GUI 服务时工具仍可存在。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh/src/index.js:110-126](https://github.com/qianhaoq/dota2.ai/blob/ae574e6c5ae4adf08298e78465a4a2ea7f443022/packages/dsh/src/index.js#L110-L126)

GUI Remote 与宿主工具分别挂载。

<details>
<summary>查看原文（17行）</summary>

```text
  // Mount Typert Remote when running in a GUI/Gateway profile (`dsh web` or Desktop).
  // Manifest registration (`./typert`) is owned by DSH's `typert-loader` in GUI profiles;
  // in headless CLI profiles without `typert`, this block stays dormant while tools/skill activate.
  ctx.inject(['typert'], (scope) => {
    scope.plugin(Dota2AiRemote, dshService);
  });

  for (const options of toolOptions({ coach: dshService.coach, replay: dshService.replay, lang: config.lang })) {
    const tool = defineTool(options);
    ctx.effect(() => ctx.tools.register(tool));
  }

  if (config.skillEnabled !== false) {
    const skill = skillRegistration();
    ctx.inject(['skills'], (scope) => {
      scope.effect(() => scope.skills.register(skill));
    });
```

</details>

**依据 2 · 源码核查**：[packages/dsh/src/index.js:38-62](https://github.com/qianhaoq/dota2.ai/blob/ae574e6c5ae4adf08298e78465a4a2ea7f443022/packages/dsh/src/index.js#L38-L62)

RPC 包装回放和流式请求。

<details>
<summary>查看原文（25行）</summary>

```text
export class Dota2AiRemote extends TypertRemoteService {
  constructor(ctx, service) {
    super(ctx, 'dota2ai', { namespace: 'dota2ai' });
    this._service = service;
  }

  request(req, signal) {
    return this._service.handleRequest(req, signal);
  }

  stream(req, signal) {
    return this._service.handleStream(req, signal);
  }

  getProfile() {
    return this._service.getProfile();
  }

  saveProfile(patch) {
    return this._service.saveProfile(patch);
  }

  importLocalDem(req, signal) {
    return this._service.importLocalDemRpc(req, signal);
  }
```

</details>

#### 缺口

- 回放格式和实际解析未执行
  **影响**：输入兼容决定能否开始复盘
  **进一步探讨**：用无敏感的短回放或替身核导入和结果关联

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 云侧数据与本地宿主动作分别在哪里？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

插件搭建客户端与教练和回放服务，配置中支持网络服务并使用宿主生成能力。请求与流转交服务并传入取消信号。直接注册的是 DSH 入口，代码不能凭接口保证外部解析对所有回放格式可用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh/src/index.js:90-108](https://github.com/qianhaoq/dota2.ai/blob/ae574e6c5ae4adf08298e78465a4a2ea7f443022/packages/dsh/src/index.js#L90-L108)

宿主服务、模型刷新和退出。

<details>
<summary>查看原文（19行）</summary>

```text
  const fetchImpl = (url, init = {}) => transportFetch(url, { ...init, headers: { ...headers, ...(init.headers ?? {}) } });

  const dshService = createDshService({
    ctx,
    config: { ...config, apiBase },
    env: process.env,
    fetchImpl,
    webSearchFetchImpl: transportFetch,
    llmPrimitives: { BlockAssembler, createUserMessage, createAssistantMessage, createToolResultMessage },
    log: (msg) => logger?.info?.(msg),
  });

  ctx.effect(() => () => dshService.shutdown());

  // Refresh available host models on activation and whenever provider topology updates.
  void dshService.models.refresh();
  ctx.on?.('llm/adapters-updated', () => {
    void dshService.models.refresh();
  });
```

</details>

**依据 2 · 源码核查**：[packages/dsh/src/index.js:44-61](https://github.com/qianhaoq/dota2.ai/blob/ae574e6c5ae4adf08298e78465a4a2ea7f443022/packages/dsh/src/index.js#L44-L61)

转交请求、流、档案及回放。

<details>
<summary>查看原文（18行）</summary>

```text
  request(req, signal) {
    return this._service.handleRequest(req, signal);
  }

  stream(req, signal) {
    return this._service.handleStream(req, signal);
  }

  getProfile() {
    return this._service.getProfile();
  }

  saveProfile(patch) {
    return this._service.saveProfile(patch);
  }

  importLocalDem(req, signal) {
    return this._service.importLocalDemRpc(req, signal);
```

</details>

#### 缺口

- 提供方实际出网字段和取消未验证
  **影响**：处理路径可能涉及本地回放数据
  **进一步探讨**：通过模拟服务记录导入失败、取消与出网范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验证复盘收益并退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

选择一场可分享回放，只问一处可用游戏内事实交叉验证的片段。对照原 replay viewer，记录复盘耗时和生成结论差异。若有数据范围、暂停、错误回执或费用无法核对，撤试用 Profile 回原工具。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh/src/index.js:102-108](https://github.com/qianhaoq/dota2.ai/blob/ae574e6c5ae4adf08298e78465a4a2ea7f443022/packages/dsh/src/index.js#L102-L108)

卸载触发服务停止。

```text
  ctx.effect(() => () => dshService.shutdown());

  // Refresh available host models on activation and whenever provider topology updates.
  void dshService.models.refresh();
  ctx.on?.('llm/adapters-updated', () => {
    void dshService.models.refresh();
  });
```

**依据 2 · 源码核查**：[packages/dsh/src/index.js:52-62](https://github.com/qianhaoq/dota2.ai/blob/ae574e6c5ae4adf08298e78465a4a2ea7f443022/packages/dsh/src/index.js#L52-L62)

档案与本地回放分别处理。

<details>
<summary>查看原文（11行）</summary>

```text
  getProfile() {
    return this._service.getProfile();
  }

  saveProfile(patch) {
    return this._service.saveProfile(patch);
  }

  importLocalDem(req, signal) {
    return this._service.importLocalDemRpc(req, signal);
  }
```

</details>

#### 缺口

- 清理、实际费用及结论正确率未知
  **影响**：使用联机服务可能增加成本
  **进一步探讨**：核只读播放、替身账务与宿主退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
