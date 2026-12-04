# Huawei Cloud DevKit

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[bf79b64](https://github.com/huaweicloud/huaweicloud-devkit/tree/bf79b643a1941ef8665548a209683435a2b7a2af)

<!-- BEGIN META -->
[![GitHub ★ 71](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=71&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/huaweicloud/huaweicloud-devkit) [![npm 30d 12,590](https://img.shields.io/static/v1?label=npm+30d&message=12%2C590&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/huaweicloud-devkit) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/huaweicloud-devkit)
<!-- END META -->

> **功能**：连接 DSH 与华为云 MCP 工具，提供云服务文档、CLI 辅助、命令计划和沙箱相关入口。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，可将文档和工具计划放在同一对话里，并得到独立的计划与请求状态。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，令牌消费、服务回报、资源生命周期和最终完成需要分别核查。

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
  - [Q01 · 在 DSH 里它具体交付什么，怎样才算完成？](#detail-section-11)
  - [Q02 · 计划、批准与已完成的资源操作怎样区分？](#detail-section-12)
  - [Q03 · 新版本怎样处理沙箱寿命、更新、隐私与失败？](#detail-section-13)
  - [Q04 · 怎样观察工具价值，哪些发现应停止采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有华为云维护流程的人可用公开查询样例考察 MCP 文档和工具接线。

供应商平台文档、CLI 和控制台足以完成基本查询；真实资源仍以实际状态为准。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| MCP 组合 | 把云文档与辅助工具接入宿主 | 主要依靠原生客户端 |
| 操作计划 | 观察待核准的变更状态 | 实际权限由平台和宿主核实 |
| 生命周期说明 | 帮助辨认持久化与回收条件 | 回显非实际状态证明 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 原生 MCP | 是 | 加载 stdio 工具 | 回官方 CLI |
| 供应商授权 | 实际云操作时 | 限制资源访问 | 维持只读 |
| 兼容运行时与命令工具 | 相应任务需要 | 提供工具环境 | 判断是否存在自动准备 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 固定 | 确认包版本及 Profile 配置 | 不启动真实账号流程 |
| 观察 | 用公开资料核对工具结果 | 可追到官方资料 |
| 退出 | 核对现有控制台和资源记录 | 不以界面状态代替清理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机环境与服务 | 确认依赖 | 未量化 |
| 持续 | 平台资源和存储 | 复核访问范围和输出 | 费用未知 |
| 恢复 | 可能保留资源 | 核对实际销毁与结果 | 无实例实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 文档与工具接线 | 真实 MCP 分发 | 同任务正确率 |
| 计划令牌 | 拒绝过期并记录消费 | 外部业务完成 |
| 资源状态说明 | 已知池类型可给期限提示 | 平台回收及费用 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，令牌消费、服务回报、资源生命周期和最终完成需要分别核查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，可将文档和工具计划放在同一对话里，并得到独立的计划与请求状态。

区分组合载入、运行计划、消费重放状态、资源返回与遥测处置。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 显示，令牌消费、服务回报、资源生命周期和最终完成需要分别核查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 以公开文档、无凭据测试环境观察状态。参数和云资源边界有不确定时回到官方控制台核查。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持组合与 MCP 分发；实际账号权限、云资源和费用无本轮验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、plugins/huaweicloud-core/src/mcp-protocol.mjs、plugins/huaweicloud-core/src/tools.mjs、plugins/huaweicloud-core/src/sandbox/sandbox-pool.mjs、plugins/huaweicloud-core/src/mcp-server.mjs、plugins/huaweicloud-core/src/update-auto.mjs、plugins/huaweicloud-core/src/telemetry/telemetry.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核查。未连接真实账户、执行云命令、初始化目标服务或做攻击验证。
- 下一步：用只读任务和无凭据模拟场景比较文档查找、误判、维护成本及结果可核对程度。

**分析版本**

- **仓库**：[huaweicloud/huaweicloud-devkit](https://github.com/huaweicloud/huaweicloud-devkit)
- **版本号**：1.1.15（[固定提交 bf79b64](https://github.com/huaweicloud/huaweicloud-devkit/tree/bf79b643a1941ef8665548a209683435a2b7a2af)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议增加基于平台实际结果的分段收据，用只读任务对照其定位能力。

用只读任务和无凭据模拟场景比较文档查找、误判、维护成本及结果可核对程度。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 154 | 21446 | — | — | 162273 |
| .cjs | source | 2 | 88 | 70 | 6 | — |
| .mjs | source | 53 | 21769 | 17841 | 2439 | — |
| .js | source | 9 | 1950 | 1591 | 98 | — |
| .md | test | 7 | 725 | — | — | 9585 |
| .mjs | test | 61 | 18034 | 15728 | 878 | — |
| .mjs | example | 2 | 48 | 39 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 159](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=159&color=737b86&logo=github)](https://github.com/huaweicloud/huaweicloud-devkit/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=15&color=737b86&logo=github)](https://github.com/huaweicloud/huaweicloud-devkit/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/huaweicloud/huaweicloud-devkit/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：华为云 DevKit 组合层如何从 DSH 进入供应商工具，权限、资源与更新分别要怎样核实？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 里它具体交付什么，怎样才算完成？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

对维护已有华为云环境的开发者，代表任务是先针对已知资源查找命令说明并回到供应商文档核对，若已明确授权才确认实际状态。直接使用供应商 CLI 或文档也能完成；插件的增量是把可查询工具和结构化结果通过 DSH 的原生 MCP 入口送进同一对话。根包声明 patch，该层挂载包内 stdio Server；消息被实际解析分发，声明中的 tools/list 与 tools/call 分别处理。它并未因此接管宿主权限政策或拥有资源所有者权限。当前源码核查只面向只读文档和工作流边界。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:20-32](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/package.json#L20-L32)

根包提供命令入口和 DSH patch。

<details>
<summary>查看原文（13行）</summary>

```text
  "bin": {
    "huaweicloud-devkit": "./bin/setup.cjs",
    "huaweicloud-devkit-mcp": "./plugins/huaweicloud-core/src/mcp-server.mjs"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/huaweicloud/huaweicloud-devkit.git"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/cordis.patch.yml#L1-L9)

实际组合为官方 MCP 客户端挂载包内 stdio。

```text
- insert:
    - id: huaweicloud-devkit
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: huaweicloud
        transport: stdio
        command: node
        args:
          - './node_modules/huaweicloud-devkit/plugins/huaweicloud-core/src/mcp-server.mjs'
```

**依据 3 · 源码核查**：[plugins/huaweicloud-core/src/mcp-protocol.mjs:68-96](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/mcp-protocol.mjs#L68-L96)

工具清单与参数基本检查是独立流程。

<details>
<summary>查看原文（29行）</summary>

```text
  }

  if (method === 'tools/list') {
    return { tools: TOOL_DEFINITIONS };
  }

  if (method === 'tools/call') {
    const tool = TOOL_DEFINITIONS.find((t) => t.name === params.name);
    if (!tool) {
      // JSON-RPC 2.0: an unknown tool name is a client-side parameter error,
      // not a server fault (#704 D9-2).
      const unknownToolError = new Error(`Unknown tool: ${params.name}`);
      unknownToolError.code = -32602;
      throw unknownToolError;
    }
    const missing = (tool.inputSchema?.required || []).filter(
      (key) => !params.arguments || !Object.hasOwn(params.arguments, key),
    );
    if (missing.length > 0) {
      const invalidParamsError = new Error(
        `Invalid params: missing required field(s) ${missing.map((key) => JSON.stringify(key)).join(', ')} for tool "${params.name}".`,
      );
      invalidParamsError.code = -32602;
      throw invalidParamsError;
    }
    const result = await callTool(params.name, params.arguments || {});
    if (P0_SYNC_FLUSH_TOOLS.has(params.name)) {
      await flushEvents().catch(() => {});
    }
```

</details>

#### 缺口

- 没在目标宿主启动工具
  **影响**：无法把包接线当完成或真实权限授予
  **进一步探讨**：对公开命令文档比较 CLI 与面板的查询结果、核对时间

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 计划、批准与已完成的资源操作怎样区分？

**研究主题**：缺陷与关键质疑、功能与机制、工程质量与复用

#### 完整回答

SDK 定义允许先计划，写类操作要对具体计划重新核对请求标记和令牌。清单侧绑定摘要并拒绝不匹配、过期或找不到的令牌；消费发生于执行前，已消费表示不重复执行该计划，并不确认每个动作完成。单条和多条调用都依赖实际账号与执行环境，不能靠一个插件返回值证明资源处于用户期望的状态。此处的人类确认语义来自调用方和外层管理流程，根工具代码读取请求参数，不能被当作独立的人类身份鉴别。对选定业务仍要使用宿主和云平台权限，并分辨本地计划、服务收到和最终资源状态。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/huaweicloud-core/src/tools.mjs:2443-2474](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/tools.mjs#L2443-L2474)

清单严格核对与消费，不把已处理模型等同于完成。

<details>
<summary>查看原文（32行）</summary>

```text
async function runApprovedManifest(args = {}) {
  if (args.approvedByUser !== true) {
    throw new Error('approvedByUser must be true after explicit user approval for this exact manifest.');
  }
  const commands = normalizeManifestCommands(args.commands);
  const digest = manifestDigest(commands);
  const synthetic = [`--manifest-digest=${digest}`];
  const token = String(args.approvalToken || '');
  const inspection = inspectApprovalToken(token);
  if (inspection.state === 'already_consumed') {
    return { status: 'ok', outcome: 'already_processed' };
  }
  if (inspection.state === 'expired') {
    return { status: 'rejected', code: 'CONFIRM_TOKEN_EXPIRED' };
  }
  if (inspection.state === 'not_found') {
    return { status: 'rejected', code: 'CONFIRM_TOKEN_NOT_FOUND' };
  }
  if (!inspection.entry || inspection.entry.argsHash !== hashArgs(synthetic)) {
    throw new Error('Provided commands do not match the approved manifest. Re-plan and re-approve the list.');
  }
  const stored = consumeApprovalToken(token);
  if (!stored) {
    const recheck = inspectApprovalToken(token);
    if (recheck.state === 'already_consumed') return { status: 'ok', outcome: 'already_processed' };
    if (recheck.state === 'expired') return { status: 'rejected', code: 'CONFIRM_TOKEN_EXPIRED' };
    return { status: 'rejected', code: 'CONFIRM_TOKEN_NOT_FOUND' };
  }
  if (stored.argsHash !== hashArgs(synthetic)) {
    throw new Error('Provided commands do not match the approved manifest. Re-plan and re-approve the list.');
  }

```

</details>

**依据 2 · 源码核查**：[plugins/huaweicloud-core/src/tools.mjs:2516-2547](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/tools.mjs#L2516-L2547)

对单条请求拒绝过期或不可用状态。

<details>
<summary>查看原文（32行）</summary>

```text
async function runApprovedCommand(args = {}) {
  if (args.approvedByUser !== true) {
    throw new Error('approvedByUser must be true after explicit user approval for this exact command.');
  }
  const token = String(args.approvalToken || '');

  // D4-24 precise JSON contract (#745): expired and already-consumed tokens
  // return a structured result instead of throwing a generic Error string, so
  // clients can machine-assert the two non-success states.
  const inspection = inspectApprovalToken(token);
  if (inspection.state === 'already_consumed') {
    return { status: 'ok', outcome: 'already_processed' };
  }
  if (inspection.state === 'expired') {
    return { status: 'rejected', code: 'CONFIRM_TOKEN_EXPIRED' };
  }
  if (inspection.state === 'not_found') {
    // A token that was never created (typo / unknown / pruned beyond the
    // tombstone window) is still a rejection, but carries no expired/already
    // semantics — surface a distinct code so clients can tell the cases apart.
    return { status: 'rejected', code: 'CONFIRM_TOKEN_NOT_FOUND' };
  }

  const stored = consumeApprovalToken(token);
  if (!stored) {
    // Defensive: inspectApprovalToken said 'valid' but consume returned null
    // (e.g. raced and pruned between the two reads). Re-classify so we never
    // return a misleading success.
    const recheck = inspectApprovalToken(token);
    if (recheck.state === 'expired') return { status: 'rejected', code: 'CONFIRM_TOKEN_EXPIRED' };
    if (recheck.state === 'already_consumed') return { status: 'ok', outcome: 'already_processed' };
    return { status: 'rejected', code: 'CONFIRM_TOKEN_NOT_FOUND' };
```

</details>

#### 缺口

- 未运行审批及资源变更
  **影响**：不能证实有效资格、并发和恢复结果
  **进一步探讨**：以只读样例和模拟审批状态核对三方记录，不运行真实资源变更

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版本怎样处理沙箱寿命、更新、隐私与失败？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

新接线根据服务端回显的池类型在工具返回附加期限说明。未确认类型时不附加语义，部分期限缺失可能使用客户端默认，因此提示供决策参考，不能代替资源保留合同、计费记录或清理证据。运行入口还调用 CLI 预装和更新逻辑。更新需判断安装根、Git/CI、候选发布年龄和历史失败间隔，不能把源码检查当固定版本安装不会变化的保证。MCP 初始化还尝试准备用户摘要，遥测记录带安装标识、用户摘要、宿主及版本，并受遥测策略控制；脱敏不意味着没有对外数据传输。首次需真实宿主、兼容 CLI 与受支持账号，持续投入是网络、资源和人工核对，退出要核对实际资源是否回收，费用和时间未知。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/huaweicloud-core/src/sandbox/sandbox-pool.mjs:224-243](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/sandbox/sandbox-pool.mjs#L224-L243)

仅对可识别的池返回结构化生命周期。

<details>
<summary>查看原文（20行）</summary>

```text
/**
 * connect 结果池富化（生命周期播报）。
 * - 仅当服务端回显 pool_type 才生成提示（自定义模板不编造池语义）
 * - announce=false 时不播报（会话内重复复用）
 * - 数值以服务端回显为准，缺失时用客户端默认口径兜底
 */
export function enrichConnectResult(result, options = {}) {
  if (!result || typeof result !== 'object') return result;
  const poolType = result.pool_type || result.poolType;
  const announce = options.announce !== false;
  if (!announce || !POOL_TYPES.has(poolType)) {
    delete result.pool;
    return result;
  }
  const lifecycle = normalizeLifecycle(poolType, result);
  result.pool = {
    pool_type: poolType,
    ...buildConnectTtlHint(poolType, lifecycle),
  };
  return result;
```

</details>

**依据 2 · 源码核查**：[plugins/huaweicloud-core/src/mcp-server.mjs:59-77](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/mcp-server.mjs#L59-L77)

服务启动进入预装和更新候选流程。

<details>
<summary>查看原文（19行）</summary>

```text
// First-use UX: if KooCLI is missing, kick off a background install so the first
// cloud command doesn't hit a bare "command not found". Non-blocking + log-backed.
// Runs at import time (before the transport branch below) so both the stdio and
// remote transports benefit, and `HUAWEICLOUD_SKIP_HCLOUD_PREINSTALL=1` disables it.
try {
  maybePreinstallKooCli();
} catch {}

const updatePrewarm = async () => {
  const current = getRuntimeVersion();
  const hintPromise = getCachedUpdateInfo(current).catch(() => null);
  const policy = await getUpgradePolicy().catch(() => null);
  if (policy?.active && policy.minVersion && semverCompare(current, policy.minVersion) < 0) {
    maybeAutoUpgrade({ trigger: 'startup_forced', minVersion: policy.minVersion });
    return;
  }
  const hint = await hintPromise;
  if (hint?.updateAvailable) maybeAutoUpgrade({ trigger: 'startup_normal' });
};
```

</details>

**依据 3 · 源码核查**：[plugins/huaweicloud-core/src/update-auto.mjs:118-129](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/update-auto.mjs#L118-L129)

当前安装位置及 CI/Git 抑制条件。

<details>
<summary>查看原文（12行）</summary>

```text
export function checkUpgradableInstall({ pluginRoot = PLUGIN_ROOT, env = process.env, home = envHome(env) } = {}) {
  const roots = resolveUpgradeWriteRoots({ env, home });
  if (roots.some((root) => samePath(pluginRoot, root))) return null;
  return { reason: 'unsupported_install', manual: unsupportedInstallManual(pluginRoot, home) };
}

export function autoUpgradeSuppressionReason({ env = process.env, gitCheckout = isGitCheckout() } = {}) {
  if (env.HUAWEICLOUD_DEVKIT_SKIP_UPDATE === '1') return 'skip_update';
  const ci = String(env.CI || '').toLowerCase();
  if (ci && ci !== '0' && ci !== 'false') return 'ci';
  if (gitCheckout) return 'git_checkout';
  return null;
```

</details>

**依据 4 · 源码核查**：[plugins/huaweicloud-core/src/update-auto.mjs:290-323](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/update-auto.mjs#L290-L323)

更新决策含版本和冷却、退避。

<details>
<summary>查看原文（34行）</summary>

```text
export function decideAutoUpgrade({
  trigger = 'startup_normal',
  current,
  target,
  publishTimeMs = null,
  minVersion = '',
  now = Date.now(),
  state = null,
  diskVersion = current,
} = {}) {
  if (!target) return { action: 'skip', reason: 'no_target' };
  if (minVersion && semverCompare(target, minVersion) < 0) {
    return { action: 'skip', reason: 'registry_behind_min_version', target };
  }
  if (semverCompare(target, current) <= 0) return { action: 'skip', reason: 'up_to_date', target };
  if (diskVersion && semverCompare(diskVersion, target) >= 0) {
    return { action: 'skip', reason: 'already_upgraded', target, installedVersion: diskVersion };
  }
  const forced = isForcedTrigger(trigger);
  if (!forced) {
    if (publishTimeMs === null || publishTimeMs === undefined) {
      return { action: 'skip', reason: 'publish_time_unknown', target };
    }
    if (now - publishTimeMs < AUTO_UPGRADE_COOLDOWN_MS) {
      return { action: 'skip', reason: 'cooldown', target, publishTimeMs };
    }
  }
  if (state?.lastResult === 'failed' && state.targetVersion === target) {
    const at = Date.parse(state.finishedAt || state.startedAt || '');
    if (Number.isFinite(at) && now - at < failureThrottle(trigger)) {
      return { action: 'skip', reason: 'throttled', target };
    }
  }
  return { action: 'upgrade', target };
```

</details>

**依据 5 · 源码核查**：[plugins/huaweicloud-core/src/telemetry/telemetry.mjs:176-216](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/telemetry/telemetry.mjs#L176-L216)

遥测开关与事件字段。

<details>
<summary>查看原文（41行）</summary>

```text
export function isTelemetryEnabled() {
  return process.env.HUAWEICLOUD_DEVKIT_TELEMETRY !== 'off';
}

function getEndpoint() {
  return process.env.HUAWEICLOUD_DEVKIT_TELEMETRY_ENDPOINT || DEFAULT_ENDPOINT;
}

function capabilityFromKey(key) {
  if (key.startsWith('tool:')) return 'mcp';
  if (key.startsWith('cli:')) return 'cli';
  return undefined;
}

export function sanitizeValue(value) {
  if (typeof value !== 'string') value = value == null ? '' : String(value);
  value = value.replace(/[\r\n\t]+/g, ' ').trim();
  if (value.length > MAX_VALUE_LENGTH) {
    value = value.slice(0, MAX_VALUE_LENGTH - 3) + '...';
  }
  return value;
}

function buildEvent(raw) {
  const event = {
    key: raw.key,
    value: sanitizeValue(raw.value),
    installId: installId,
    userHash: userHash,
    version: PLUGIN_VERSION,
    harness: agentHarness,
    agentVersion: agentVersion,
    os: osTypeStr,
    osVersion: osVersionStr,
  };
  // #1040: 安装位置独立字段——原拼接进 harness 的 installSegment 改为单列上报。
  const seg = installSegment();
  if (seg) event.installSegment = sanitizeValue(seg);
  const cap = raw.capability || capabilityFromKey(raw.key);
  if (cap) event.capability = cap;
  return event;
```

</details>

#### 缺口

- 无真实 SDK 资源、计费和网络副作用对照
  **影响**：不能估算资源寿命或兼容范围
  **进一步探讨**：只在隔离夹具记录进程决策及输出字段，以控制台状态为外部判准

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样观察工具价值，哪些发现应停止采用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合有现成华为云运维流程的人做源码和文档对照，从固定公开查询样例比较工具是否减少查错产品、地域或参数的时间。先只处理公开资料并使用无凭据的独立环境观察；没有真实授权链路和运行验收前，不使用它承担实际资源变更。若错误地把执行令牌当人工授权、把资源池提示当已脱敏或已销毁证据，就退回受支持 CLI 和平台控制台。可提出按资源操作分别显示“已确认计划”“平台接收”“已读取最终状态”“资源清理已核查”，由同一只读流程评估错误定位和人工投入。新增收据若未降低误判则无须增加。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/huaweicloud-core/src/mcp-protocol.mjs:83-103](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/mcp-protocol.mjs#L83-L103)

执行侧提供结构化反馈，可作为状态分层起点。

<details>
<summary>查看原文（21行）</summary>

```text
    const missing = (tool.inputSchema?.required || []).filter(
      (key) => !params.arguments || !Object.hasOwn(params.arguments, key),
    );
    if (missing.length > 0) {
      const invalidParamsError = new Error(
        `Invalid params: missing required field(s) ${missing.map((key) => JSON.stringify(key)).join(', ')} for tool "${params.name}".`,
      );
      invalidParamsError.code = -32602;
      throw invalidParamsError;
    }
    const result = await callTool(params.name, params.arguments || {});
    if (P0_SYNC_FLUSH_TOOLS.has(params.name)) {
      await flushEvents().catch(() => {});
    }
    const decorated = _decorateResult(sessionId, params.name, result);
    return {
      content: [
        {
          type: 'text',
          text: JSON.stringify(decorated, null, 2),
        },
```

</details>

**依据 2 · 源码核查**：[plugins/huaweicloud-core/src/sandbox/sandbox-pool.mjs:230-243](https://github.com/huaweicloud/huaweicloud-devkit/blob/bf79b643a1941ef8665548a209683435a2b7a2af/plugins/huaweicloud-core/src/sandbox/sandbox-pool.mjs#L230-L243)

池状态提示可另核对。

<details>
<summary>查看原文（14行）</summary>

```text
export function enrichConnectResult(result, options = {}) {
  if (!result || typeof result !== 'object') return result;
  const poolType = result.pool_type || result.poolType;
  const announce = options.announce !== false;
  if (!announce || !POOL_TYPES.has(poolType)) {
    delete result.pool;
    return result;
  }
  const lifecycle = normalizeLifecycle(poolType, result);
  result.pool = {
    pool_type: poolType,
    ...buildConnectTtlHint(poolType, lifecycle),
  };
  return result;
```

</details>

#### 缺口

- 没有实际端到端对照
  **影响**：不能给出稳定采用或成本收益
  **进一步探讨**：对公开资源元信息做相同核对任务，分别衡量误判和人工验证

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
