# SCNet Connect

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[851da2b](https://github.com/Phoeky/dsh-scnet-connect/tree/851da2b0da7359fb907b8906c6434df8f60b63ef)

<!-- BEGIN META -->
[![GitHub ★ 38](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=38&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Phoeky/dsh-scnet-connect) [![npm 30d 4,061](https://img.shields.io/static/v1?label=npm+30d&message=4%2C061&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-scnet-connect) [![最新发布 2026-12-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-scnet-connect)
<!-- END META -->

> **功能**：按目录价格标签筛选 SCNet 候选并记录模型用量。

> **亮点**：集中维护候选及优先项。[Q01](#research-q01)

> **主要限制**：空目录仍有内置项，谁来确认当前权益？[Q02](#research-q02)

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
  - [Q01 · 候选如何出现？](#detail-section-11)
  - [Q02 · 空目录会停止吗？](#detail-section-12)
  - [Q03 · 本地统计能否对账？](#detail-section-13)
  - [Q04 · 如何测量选错付费模型风险？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有平台授权的用户在 DSH 挑选试用模型。[Q01](#research-q01)

逐项录入并手工核查价格。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型筛选 | 选择价格标签 | 内置项需另核权益 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^22.19 或 ≥24 | 是 | 运行 | 兼容性不足 |
| 平台账户及网络 | 是 | 调用 | 无法确认权益 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员确认服务授权和价格 | 缺信息则停用 |
| 检查 | 用户核对已存偏好和来源 | 内置项单独确认 |
| 验收 | 对照用量与平台账单 | 差异需查明 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 账户权益 | 确认计价 | 免费时限未知 |
| 持续使用 | 推理用量 | 复查价格 | 以平台为准 |
| 失败恢复 | 原模型 | 停用并对账 | 空用量可能遗漏 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 自动筛选 | 按标签排序 | 即时价格 |
| 用量 | 汇总缓存读写 | 结算口径 |

> **思考**：空目录仍有内置项，谁来确认当前权益？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：集中维护候选及优先项。[Q01](#research-q01)

回退保留候选，用量可能缺失。

<a id="detail-section-5"></a>

### 1.4 主要限制

空目录仍有内置项，谁来确认当前权益？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

限授权账号且先核对计价。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅确认筛选和统计逻辑。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/scnet-catalog.js、package.json、lib/scnet-usage.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：价格筛选与统计
- 下一步：未访问账户或平台

**分析版本**

- **仓库**：[Phoeky/dsh-scnet-connect](https://github.com/Phoeky/dsh-scnet-connect)
- **版本号**：2.2.4（[固定提交 851da2b](https://github.com/Phoeky/dsh-scnet-connect/tree/851da2b0da7359fb907b8906c6434df8f60b63ef)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列显示来源和权益可能减少误选。[Q04](#research-q04)

未访问账户或平台

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 15 | 8909 | 6813 | 1606 | — |
| .md | source | 1 | 598 | — | — | 9037 |
| .mjs | source | 28 | 3712 | 3191 | 264 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Phoeky/dsh-scnet-connect/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/Phoeky/dsh-scnet-connect/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/Phoeky/dsh-scnet-connect/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断能否按免费标签控制 SCNet 试用支出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 候选如何出现？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

有授权的 SCNet 用户可在 DSH 选择一组候选。默认启用免费过滤，但已保存的偏好优先。目录按价格标签筛选并优先默认项，适配器把结果接入宿主，省去逐项维护。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:230-234](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/index.js#L230-L234)

默认过滤

```text
    verifyWithGateway: config?.verifyWithGateway !== false,
    retryOnTransientErrors: config?.retryOnTransientErrors !== false,
    recordUsage: config?.recordUsage !== false,
    freeOnly: config?.freeOnly !== false,
  };
```

**依据 2 · 源码核查**：[lib/index.js:266-269](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/index.js#L266-L269)

已存设置优先

```text
  /** 生效的「只注册免费模型」：设置页写过的值优先于配置文件。 */
  const initialFreeOnly =
    typeof storedPreferences.freeOnly === 'boolean' ? storedPreferences.freeOnly : options.freeOnly;
  /** 生效的「每日自动领取免费额度」：设置页开关持久化在偏好文件里，默认关闭。 */
```

**依据 3 · 源码核查**：[lib/scnet-catalog.js:55-62](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/scnet-catalog.js#L55-L62)

按标签筛选排序

```text
export function pickFreeModels(catalog) {
  const all = Array.isArray(catalog?.models) ? catalog.models : [];
  const free = all.filter((model) => model?.priceLabel === FREE_PRICE_LABEL);
  if (free.length === 0) return [];
  const preferred = free.filter((model) => model.id.toLowerCase() === DEFAULT_MODEL_ID.toLowerCase());
  const rest = free.filter((model) => model.id.toLowerCase() !== DEFAULT_MODEL_ID.toLowerCase());
  return [...preferred, ...rest];
}
```

**依据 4 · 源码核查**：[lib/index.js:1078-1081](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/index.js#L1078-L1081)

安装路由

```text
  try {
    registration = ctx.llm.registerAdapter([PROVIDER_ID], adapter);
    adapterRegistered = true;
    registrationError = undefined;
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 空目录会停止吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

免费筛选无结果时仍返回内置 SCNet-Max，并区分目录为空和不可用。候选存在不足以证明当前权益覆盖，不能把筛选器当支出上限。

#### 证据与依据

**依据 1 · 源码核查**：[lib/scnet-catalog.js:255-273](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/scnet-catalog.js#L255-L273)

空结果退回内置项

<details>
<summary>查看原文（19行）</summary>

```text
    const free = pickFreeModels(catalog);
    if (free.length > 0) {
      return {
        models: free,
        source: 'client-catalog',
        path: catalog.path,
        modifiedAt,
        updatedAt,
      };
    }
    return {
      models: [{ ...BUILTIN_MODEL }],
      source: catalog ? 'client-catalog-empty' : 'builtin',
      path: catalog?.path,
      modifiedAt,
      updatedAt,
      error: catalog
        ? '客户端模型目录里没有标记为 free 的模型，已退回内置 SCNet-Max'
        : '未找到客户端模型目录（~/.sclaw/agent/models.json），已退回内置 SCNet-Max',
```

</details>

#### 缺口

- 内置候选的即时计价未知
  **影响**：可能误判成本
  **进一步探讨**：核对账号权益后才使用，缺价格则停止

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地统计能否对账？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

依赖兼容 Node、平台服务和获准账户。记录器汇总未缓存输入及缓存读写，无令牌返回的请求不会进入统计。适合查使用趋势，结算应另核平台账单。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:29-32](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/package.json#L29-L32)

Node 版本范围

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.3.0-rc.1"
  },
```

**依据 2 · 源码核查**：[lib/index.js:427-435](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/index.js#L427-L435)

记录流用量

```text
            yield chunk;
          }
        } finally {
          if (last) {
            try {
              usage.record({ model: streamOptions.model, usage: last });
            } catch {
              // 统计失败不影响对话。
            }
```

**依据 3 · 源码核查**：[lib/scnet-usage.js:200-215](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/scnet-usage.js#L200-L215)

汇总及空用量处理

<details>
<summary>查看原文（16行）</summary>

```text
      if (!enabled || disposed) return;
      const usage = info.usage;
      if (!usage || typeof usage !== 'object') return;
      const uncachedInputTokens = count(usage.inputTokens ?? usage.input);
      const cacheReadTokens = count(usage.cacheReadTokens ?? usage.cacheRead);
      const cacheWriteTokens = count(usage.cacheWriteTokens ?? usage.cacheWrite);
      const outputTokens = count(usage.outputTokens ?? usage.output);
      const reasoningTokens = count(usage.reasoningTokens ?? usage.reasoning);
      // harness 的 inputTokens 是「未命中缓存」的部分；输入总量要把缓存部分加回来。
      const promptTokens =
        count(usage.promptTokens) || uncachedInputTokens + cacheReadTokens + cacheWriteTokens;
      const totalTokens = count(usage.totalTokens) || promptTokens + outputTokens;
      // 没有 token 的 error/空 usage 不计数（例如连接都没建立）。
      if (promptTokens === 0 && outputTokens === 0) return;

      data.requests += 1;
```

</details>

#### 缺口

- 本地与平台统计口径差异未测
  **影响**：无法直接核算费用
  **进一步探讨**：用脱敏账单按模型核对

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何测量选错付费模型风险？

**研究主题**：新假设与验证

#### 完整回答

在正常、无标签和无目录三种样本下，对比只看选择器与同时展示来源及权益的选择结果。若后者未减少误选，来源标注不足以支持预算控制。

#### 证据与依据

**依据 1 · 源码核查**：[lib/scnet-catalog.js:255-273](https://github.com/Phoeky/dsh-scnet-connect/blob/851da2b0da7359fb907b8906c6434df8f60b63ef/lib/scnet-catalog.js#L255-L273)

可区分来源的回退信息

<details>
<summary>查看原文（19行）</summary>

```text
    const free = pickFreeModels(catalog);
    if (free.length > 0) {
      return {
        models: free,
        source: 'client-catalog',
        path: catalog.path,
        modifiedAt,
        updatedAt,
      };
    }
    return {
      models: [{ ...BUILTIN_MODEL }],
      source: catalog ? 'client-catalog-empty' : 'builtin',
      path: catalog?.path,
      modifiedAt,
      updatedAt,
      error: catalog
        ? '客户端模型目录里没有标记为 free 的模型，已退回内置 SCNet-Max'
        : '未找到客户端模型目录（~/.sclaw/agent/models.json），已退回内置 SCNet-Max',
```

</details>

#### 缺口

- 未测用户对回退提示的理解
  **影响**：不能断言会避免误选
  **进一步探讨**：以模拟权益表统计误选数

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
