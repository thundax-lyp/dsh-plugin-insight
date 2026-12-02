# Kiwi DSH 采购助手

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[a459055](https://github.com/harrylabsj/kiwi/tree/a4590558491817b4874a65e5a834d071714d62c5/integrations/plugins/kiwi-dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/harrylabsj/kiwi) [![npm 30d 563](https://img.shields.io/static/v1?label=npm+30d&message=563&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@harrylabsj/kiwi-dsh-plugin) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@harrylabsj/kiwi-dsh-plugin)
<!-- END META -->

> **功能**：在 DSH 装采购技能和独立 MCP 服务接线。

> **亮点**：在 DSH 装采购技能和独立 MCP 服务接线。 [Q01](#research-q01)

> **主要限制**：同一插件可得到不同服务行为。[Q02](#research-q02)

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
  - [Q01 · 采购助手给询价工作增加什么？](#detail-section-11)
  - [Q02 · 安装包与采购服务的版本是否一致？](#detail-section-12)
  - [Q03 · 怎样试用询价又保留人工审批？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护询价与审批流程的采购团队

通过既有采购系统查找供应商并人工确认。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 采购技能 | 提供流程和接线 | 需已授权服务及人工审批 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、已授权采购系统 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH、已授权采购系统 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 装采购技能和独立 MCP 服务接线。 | 实际收益未测 |

> **思考**：同一插件可得到不同服务行为。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 装采购技能和独立 MCP 服务接线。 [Q01](#research-q01)

Patch 将技能及 stdio 客户端作为两行独立安装。运行时通过浮动 npm 版本解析服务，固定插件源码不能证明所取服务版本。MCP 启动容错允许技能存在却没有可调用的服务。采购批准和资金处理须依本组织现行权限。

<a id="detail-section-5"></a>

### 1.4 主要限制

同一插件可得到不同服务行为。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

管理询价的团队可先用虚构样本核连接。相比人工转抄各家信息，技能与 MCP 可在同一会话呈现候选并保留审批点。若真实授权、来源或后续状态不清，就回现行人工流程。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 integrations/plugins/kiwi-dsh-plugin/package.json、integrations/plugins/kiwi-dsh-plugin/cordis.patch.yml、integrations/plugins/kiwi-dsh-plugin/lib/index.js、integrations/plugins/kiwi-dsh-plugin/skills/kiwi-buyer/SKILL.md 及固定范围 inventory；组件：integrations/plugins/kiwi-dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：先用虚构商品需求和离线服务核建议、对照表及交接，保留人工审批。技能明确人工确认，仍要验证外部服务权限。来源、重复商务请求或退出不符时停用连接并回原审批。

**分析版本**

- **仓库**：[harrylabsj/kiwi](https://github.com/harrylabsj/kiwi)
- **版本号**：0.1.4（[固定提交 a459055](https://github.com/harrylabsj/kiwi/tree/a4590558491817b4874a65e5a834d071714d62c5)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

离线观察未经审批时如何结束，真实审批保持人工。[Q03](#research-q03)

先用虚构商品需求和离线服务核建议、对照表及交接，保留人工审批。技能明确人工确认，仍要验证外部服务权限。来源、重复商务请求或退出不符时停用连接并回原审批。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 80 | 53 | 22 | — |
| .md | source | 2 | 224 | — | — | 1936 |
| .mjs | source | 1 | 53 | 37 | 9 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/harrylabsj/kiwi/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 装采购技能和独立 MCP 服务接线。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 采购助手给询价工作增加什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

采购助理可用 DSH 内置技能明确商品要求，并在同一会话调用已接入的采购服务。相对手工执行多步询价，技能可统一约束交期、供应商对照与人工决定；实际覆盖取决于服务和授权。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/plugins/kiwi-dsh-plugin/lib/index.js:32-48](https://github.com/harrylabsj/kiwi/blob/a4590558491817b4874a65e5a834d071714d62c5/integrations/plugins/kiwi-dsh-plugin/lib/index.js#L32-L48)

实际技能内容与用途。

<details>
<summary>查看原文（17行）</summary>

```text
/** 加载 kiwi-buyer skill（fail-closed：缺失抛错，prepack validate 也会拦截）。 */
function loadSkill() {
  if (!existsSync(SKILL_PATH)) {
    throw new Error(`kiwi-dsh-plugin: skills/kiwi-buyer/SKILL.md not found (${SKILL_PATH})`)
  }
  const raw = readFileSync(SKILL_PATH, 'utf8')
  return {
    name: 'kiwi-buyer',
    description:
      'Kiwi Sourcing & Negotiation Kit —— 采购/购买/购物一般商品（非餐饮、非外卖、非生鲜）时使用：找商家/供应商、询价、比价、还价、问交期/MOQ。经 mcp__kiwi__* 的 13 个工具完成跨商家发现 → 询价 → 磋商 → 非绑定协议 → handoff（另含关注商家与其公开更新的 4 个工具）。',
    whenToUse: '用户表达采购意图（买 / 找供应商 / 询价 / 比价 / 还价 / 交期 / MOQ）时',
    invocation: { modelInvocable: true, userInvocable: true },
    source: 'bundled',
    provider: 'kiwi-dsh-plugin',
    content: stripFrontmatter(raw),
    path: SKILL_PATH,
    resourceBase: { kind: 'directory', path: SKILL_DIR },
```

</details>

**依据 2 · 源码核查**：[integrations/plugins/kiwi-dsh-plugin/lib/index.js:56-78](https://github.com/harrylabsj/kiwi/blob/a4590558491817b4874a65e5a834d071714d62c5/integrations/plugins/kiwi-dsh-plugin/lib/index.js#L56-L78)

宿主提供者接线。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx) {
  const skill = loadSkill()
  return ctx.skills.registerProvider(() => ({
    name: 'kiwi-dsh-plugin',
    async list() {
      return [
        {
          name: skill.name,
          description: skill.description,
          whenToUse: skill.whenToUse,
          invocation: skill.invocation,
          source: skill.source,
          provider: skill.provider,
          rank: 1,
          locator: skill.name,
          path: skill.path,
          resourceBase: skill.resourceBase,
        },
      ]
    },
    async get() {
      return skill
    },
```

</details>

#### 缺口

- 真实供应商响应和工作节省未验证
  **影响**：技能发现不等于实际询价可达
  **进一步探讨**：用虚构需求和本地服务替身核返回清单

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 安装包与采购服务的版本是否一致？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

Patch 将技能及 stdio 客户端作为两行独立安装。运行时通过浮动 npm 版本解析服务，固定插件源码不能证明所取服务版本。MCP 启动容错允许技能存在却没有可调用的服务。采购批准和资金处理须依本组织现行权限。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/plugins/kiwi-dsh-plugin/cordis.patch.yml:17-35](https://github.com/harrylabsj/kiwi/blob/a4590558491817b4874a65e5a834d071714d62c5/integrations/plugins/kiwi-dsh-plugin/cordis.patch.yml#L17-L35)

独立服务、浮动包与启动容错。

<details>
<summary>查看原文（19行）</summary>

```text
- insert:
    - id: mcp-kiwi
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: kiwi
        transport: stdio
        command: npx
        args:
          - '-y'
          - '@harrylabsj/kiwi@latest'
          - 'mcp'
          - 'serve'
        cwd: ''
        toolCallTimeoutMs: 60000
        failOnStartupError: false

    - id: kiwi-dsh-plugin
      name: '@harrylabsj/kiwi-dsh-plugin'
      config: {}
```

</details>

**依据 2 · 源码核查**：[integrations/plugins/kiwi-dsh-plugin/lib/index.js:33-37](https://github.com/harrylabsj/kiwi/blob/a4590558491817b4874a65e5a834d071714d62c5/integrations/plugins/kiwi-dsh-plugin/lib/index.js#L33-L37)

缺少包内技能立即报错。

```text
function loadSkill() {
  if (!existsSync(SKILL_PATH)) {
    throw new Error(`kiwi-dsh-plugin: skills/kiwi-buyer/SKILL.md not found (${SKILL_PATH})`)
  }
  const raw = readFileSync(SKILL_PATH, 'utf8')
```

#### 缺口

- 服务实际解析、依赖和停用未运行
  **影响**：同一插件可得到不同服务行为
  **进一步探讨**：记录被解析的包并用替身验证工具缺失回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样试用询价又保留人工审批？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先用虚构商品需求和离线服务核建议、对照表及交接，保留人工审批。技能明确人工确认，仍要验证外部服务权限。来源、重复商务请求或退出不符时停用连接并回原审批。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/plugins/kiwi-dsh-plugin/skills/kiwi-buyer/SKILL.md:95-100](https://github.com/harrylabsj/kiwi/blob/a4590558491817b4874a65e5a834d071714d62c5/integrations/plugins/kiwi-dsh-plugin/skills/kiwi-buyer/SKILL.md#L95-L100)

技能写明人工批准与支付边界。

```text
3. 用户确认后 `mcp__kiwi__kiwi_approve(approval_id, note?)`；拒绝则
   `mcp__kiwi__kiwi_reject(approval_id, reason?)`（deny 优先）。
4. 携带 `approval_id` 重试 `accept_agreement` / `handoff`。

**不要**绕过 approval；不要未经用户确认自动 `kiwi_approve`；Kiwi 不处理支付
（payment 恒 NEVER）。
```

**依据 2 · 源码核查**：[integrations/plugins/kiwi-dsh-plugin/lib/index.js:52-59](https://github.com/harrylabsj/kiwi/blob/a4590558491817b4874a65e5a834d071714d62c5/integrations/plugins/kiwi-dsh-plugin/lib/index.js#L52-L59)

技能卸载关联宿主 disposer。

```text
/**
 * apply(ctx)：注册 SkillProvider（数据驱动，单一 SKILL.md）。
 * 返回 registerProvider 的 disposer → Cordis 自动在卸载时清理。
 */
export function apply(ctx) {
  const skill = loadSkill()
  return ctx.skills.registerProvider(() => ({
    name: 'kiwi-dsh-plugin',
```

#### 缺口

- 真实商务副作用和退出未测
  **影响**：技能提示本身无法证明服务执行约束
  **进一步探讨**：离线观察未经审批时如何结束，真实审批保持人工

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
