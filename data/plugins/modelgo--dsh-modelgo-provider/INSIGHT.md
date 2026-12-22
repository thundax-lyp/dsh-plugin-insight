# ModelGo

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[7968699](https://github.com/modelgo/dsh-modelgo-provider/tree/79686994090cbb4ecc52aeb09410ee190753386b)

<!-- BEGIN META -->
[![GitHub ★ 787](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=787&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/modelgo/dsh-modelgo-provider) [![npm 30d 9,176](https://img.shields.io/static/v1?label=npm+30d&message=9%2C176&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@model-go/dsh-modelgo-provider) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@model-go/dsh-modelgo-provider)
<!-- END META -->

> **功能**：将 ModelGo 模型接入 DSH 选择器，管理显示偏好、查看用量估算并按需开启生图。

> **亮点**：同一选择器可复用站点返回的型号、别名和显示偏好，省去逐项维护入口。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：旧缓存与手填型号仍可能出现在列表中，计量失败也可能漏记费用。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 已有兼容接口的用户为何还要接入选择器？](#detail-section-11)
  - [Q02 · 从安装到收到回答要经过哪些服务？](#detail-section-12)
  - [Q03 · 目录仍有模型就代表权限有效吗？](#detail-section-13)
  - [Q04 · 如何控制一次试用的费用与副作用？](#detail-section-14)
  - [Q05 · 标出目录来源能否减少误选？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多项目用户在切换型号时核对当前站点与模型权限。

手填兼容接口和模型编号，另查站点账单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型选择 | 按账号发现并筛选型号 | 可见不保证可调用 |
| 用量估算 | 记录分片用量与耗时 | 账单另查 |
| 生图 | 生成并保存图片 | 须启用且有模型和协议 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 匹配 DSH 和 Node | 是 | 加载适配器 | 保留原路由 |
| 站点凭据与网络 | 调用需要 | 请求模型 | 检查空列表成因 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 用户核对站点及凭据 | 确认可见型号 |
| 验证 | 获准后发送短消息 | 核对回答与扣费 |
| 退出 | 用户恢复原供应商 | 停止额外调用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 已有账户和宿主 | 核对版本 | 耗时未知 |
| 持续 | 模型扣费及图片存储 | 比对账单 | 估算可能漏记 |
| 恢复 | 重试潜在扣费 | 核对缓存和授权 | 未测损失 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 型号管理 | 可筛选站点列表 | 实际权限 |
| 费用核对 | 记录用量与估算 | 是否完整 |

> **思考**：旧缓存与手填型号仍可能出现在列表中，计量失败也可能漏记费用。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一选择器可复用站点返回的型号、别名和显示偏好，省去逐项维护入口。[Q01](#research-q01) [Q02](#research-q02)

共享刷新可减少并发拉取，但缓存失效与显式配置的差别应向使用者说明。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

旧缓存与手填型号仍可能出现在列表中，计量失败也可能漏记费用。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

保留原供应商，关闭生图并核对密钥来源。获得预算后再用一条短消息比对账单，费用异常时退回旧路由。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持发现和调用接线，真实权限、模型效果与扣费未验证。

- 已检查：作者 README、包清单、源码路径 README.zh.md、lib/panel.js、lib/adapter.js、package.json、cordis.patch.yml、index.js、client.js、lib/catalog.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查双端入口、目录、推理流、用量与可选生图。没有安装、提交密钥或调用站点。
- 下一步：分别模拟离线与权限拒绝，再比较带来源标记的选择器。[Q05](#research-q05)

**分析版本**

- **仓库**：[modelgo/dsh-modelgo-provider](https://github.com/modelgo/dsh-modelgo-provider)
- **版本号**：0.7.0（[固定提交 7968699](https://github.com/modelgo/dsh-modelgo-provider/tree/79686994090cbb4ecc52aeb09410ee190753386b)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

标注型号来源和最后刷新时间可能减少权限变化后的误选，需对照验证。[Q05](#research-q05)

分别模拟离线与权限拒绝，再比较带来源标记的选择器。[Q05](#research-q05)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 17 | 5431 | 4270 | 880 | — |
| .md | source | 4 | 594 | — | — | 10831 |
| .mjs | source | 9 | 720 | 512 | 167 | — |
| .js | test | 11 | 2318 | 2041 | 103 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/modelgo/dsh-modelgo-provider/issues?q=is%3Aissue+is%3Aopen) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/modelgo/dsh-modelgo-provider/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)

暂未获取：近30天新建。

统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：ModelGo 用户能否在 DSH 确认模型权限并判断调用成本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有兼容接口的用户为何还要接入选择器？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

经常在项目间切换模型的 ModelGo 用户，手填兼容站点和模型 ID 时需维护每把密钥可用的型号。插件把站点列表、显示名、上下文窗口和可选价格交给同一设置页，用户能缩小选择范围。对固定单模型，这点便利未必抵得上额外插件。验收至少要让预期型号在当前账号下完成一轮获准请求，隐藏型号仅改变选择器展示，已有会话仍可引用它。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh.md:21-21](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/README.zh.md#L21-L21)

作者将模型选择作为入口。

```text
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（dsh）的 [ModelGo](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) 模型提供商插件：把 ModelGo 的模型接入 DSH 的模型选择器。装好、填 Key，就能在对话里选用。
```

**依据 2 · 源码核查**：[lib/panel.js:48-68](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/panel.js#L48-L68)

面板组合型号、显示偏好、价格与可写状态。

<details>
<summary>查看原文（21行）</summary>

```text
    async models(_payload, signal) {
      const picker = host.picker();
      const { site, items, prices } = await listed(signal);
      return {
        currency: prices ? currencyOf(prices) : undefined,
        models: items.map(({ model }) => ({
          id: model.id,
          // What the picker says without a custom name: the config file's name, else the id.
          defaultName: model.name,
          name: picker.names[model.id] ?? '',
          shown: isShown(picker, model.id),
          recommended: RECOMMENDED.includes(model.id),
          image: model.input.includes('image'),
          contextWindow: model.contextWindow,
          ...(prices?.prices[model.id] ? { price: prices.prices[model.id] } : {}),
        })),
        showNew: picker.showNew,
        untouched: isDefaultPicker(picker),
        pinned: site.models.length,
        writable: host.settings()?.writable !== false && typeof host.settings()?.mutate === 'function',
      };
```

</details>

**依据 3 · 源码核查**：[lib/adapter.js:210-222](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/adapter.js#L210-L222)

列举和解析是两条路径。

<details>
<summary>查看原文（13行）</summary>

```text
  async listModels(provider) {
    const bound = this.host.capture(provider);
    let resolved;
    // No key yet, or the site is unreachable: offer nothing rather than fail the picker.
    try { resolved = await bound.models(); } catch (error) { this.host.reportError(provider, error); return []; }
    // The user's choice of models narrows this list only; a hidden model still answers where it is in use.
    return this.host.present(provider, resolved.items.map(({ model }) => ({ provider, id: model.id, name: model.name, inputModalities: model.input })));
  }

  async resolveModel(provider, model, signal) {
    const { inner } = await this.bind(provider, signal);
    return inner.resolveModel(provider, model, signal);
  }
```

</details>

#### 缺口

- 没有实际账号的切换记录。
  **影响**：无法量化手动维护频率。
  **进一步探讨**：按同一组模型变更比较更新次数与误选。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 从安装到收到回答要经过哪些服务？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

清单声明 Node 22.19.0 起及分段的 DSH 0.2、0.3 兼容范围，直接导出宿主和 Web 客户端。补丁插入插件，宿主要求 llm，已启用站点注册适配器，路由冲突会告警并在适配器更新时重试。凭据服务解析值优先，缺值回退到启动环境。两处都没有时会抛错，选择器捕获后可显示空列表。插件按站点、密钥指纹和版本标记复用 PiAiAdapter，调用流检查模型后透传分片并计量。推理能力来自上游，Web 端提供配置、工具结果和轮次展示。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:16-31](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/package.json#L16-L31)

直接发布双端文件。

<details>
<summary>查看原文（16行）</summary>

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./icon": "./icon.png",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
  },
  "files": [
    "index.js",
    "client.js",
    "icon.png",
    "lib/*.js",
    "data/*.json",
    "locale/*.json",
    "docs/quickstart.*.md",
    "cordis.patch.yml",
```

</details>

**依据 2 · 源码核查**：[package.json:44-54](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/package.json#L44-L54)

引擎及同级依赖。

<details>
<summary>查看原文（11行）</summary>

```text
  "engines": {
    "node": ">=22.19.0",
    "dsh": ">=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-0 <0.2.3-0 || >=0.2.3-0 <0.3.0-0 || >=0.3.0-0 <0.4.0-0"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-credentials": ">=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-0 <0.2.3-0 || >=0.2.3-0 <0.3.0-0 || >=0.3.0-0 <0.4.0-0",
    "@deepseek-ai/dsh-llm": ">=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-0 <0.2.3-0 || >=0.2.3-0 <0.3.0-0 || >=0.3.0-0 <0.4.0-0",
    "@deepseek-ai/dsh-llm-pi-ai": ">=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-0 <0.2.3-0 || >=0.2.3-0 <0.3.0-0 || >=0.3.0-0 <0.4.0-0",
    "@deepseek-ai/schemastery": "^3.18.1",
    "@earendil-works/pi-ai": ">=1.0.0 <2.0.0"
  },
```

</details>

**依据 3 · 源码核查**：[package.json:84-96](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/package.json#L84-L96)

补丁与客户端依赖。

<details>
<summary>查看原文（13行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-settings-models",
        "@deepseek-ai/dsh-api-remotes"
      ]
    }
  },
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:10-12](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/cordis.patch.yml#L10-L12)

插入包名。

```text
- insert:
    - id: modelgo
      name: '@model-go/dsh-modelgo-provider'
```

**依据 5 · 源码核查**：[index.js:40-40](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L40-L40)

要求 llm。

```text
export const inject = ['llm'];
```

**依据 6 · 源码核查**：[index.js:117-132](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L117-L132)

密钥优先级与缺失提示。

<details>
<summary>查看原文（16行）</summary>

```text
  const readKey = async (site) => {
    const stored = (await ctx.get('credentials')?.resolve(credentialRef(site.apiKeyEnv)))?.value;
    // Headless and bare compositions may mount no credential service; the launching environment still answers.
    return { value: stored ?? process.env[site.apiKeyEnv], source: stored ? 'dsh' : 'environment' };
  };
  const keyFor = async (site) => {
    const ref = credentialRef(site.apiKeyEnv);
    const { value } = await readKey(site);
    if (!value) {
      throw new LlmError(
        `modelgo: no key set. Open Settings → Models, find ModelGo and paste a key (create one at ${site.console}).`,
        'MISSING_CREDENTIAL',
      );
    }
    return assertUsableApiKey(value, 'modelgo', ref);
  };
```

</details>

**依据 7 · 源码核查**：[index.js:216-227](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L216-L227)

构建适配器。

<details>
<summary>查看原文（12行）</summary>

```text
  const adapter = new ModelGoAdapter({
    site: siteFor,
    capture,
    present: (provider, rows) => presentModels(pickerFor(provider), rows),
    reportError,
    logger: ctx.logger,
    retryPolicy: () => resolveRetryPolicy(current().retryPolicy, 'modelgo retryPolicy'),
    streamIdleTimeoutMs: () => current().streamIdleTimeoutMs ?? 300_000,
    onUsage,
    resolveAttachments: () => ctx.get('attachments'),
    resolveImageAccess: (attachments, ref) => resolveImageAttachmentAccess(attachments, (hostPath) => ctx.get('fs')?.processPathFromHostPath(hostPath), ref),
  });
```

</details>

**依据 8 · 源码核查**：[index.js:265-284](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L265-L284)

注册、释放、冲突重查。

<details>
<summary>查看原文（20行）</summary>

```text
    if (registeredRoutes.length === routes.length && registeredRoutes.every((r, i) => r === routes[i])) return;
    try {
      if (!routes.length) { registration?.(); registration = undefined; }
      else if (registration) registration.replace(routes);
      else registration = ctx.llm.registerAdapter(routes, adapter);
      registeredRoutes = routes;
    } catch (error) {
      // Another adapter holds a route; `llm/adapters-updated` retries once it is released.
      ctx.logger.warn(`modelgo: provider routes are not all available yet (${error.code ?? error.message})`);
    }
  };
  ensureRegistration();
  ctx.effect(() => () => {
    registration?.(); registration = undefined; registeredRoutes = [];
    directory?.(); directory = undefined; directoryKey = undefined;
  });
  ctx.on('llm/adapters-updated', () => {
    const routes = sites().filter((site) => site.enabled).map((site) => site.id);
    if (routes.length !== registeredRoutes.length || routes.some((r, i) => r !== registeredRoutes[i])) ensureRegistration();
  });
```

</details>

**依据 9 · 源码核查**：[lib/adapter.js:178-206](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/adapter.js#L178-L206)

按配置绑定底层适配器。

<details>
<summary>查看原文（29行）</summary>

```text
    const streamIdleTimeoutMs = this.host.streamIdleTimeoutMs();
    const apiKey = await bound.requireApiKey();
    const resolved = await bound.models({ signal });
    const stamp = JSON.stringify([site, fingerprint(apiKey), resolved.stamp, streamIdleTimeoutMs, retryPolicy]);
    const cached = this.bound.get(provider);
    if (cached?.stamp === stamp) return cached.value;
    const profile = {
      provider: site.id,
      displayName: site.displayName,
      apiKeyEnv: bound.apiKeyRef,
      headers: site.headers,
      streamIdleTimeoutMs,
      ...imageProfileFields(resolved.maxRequestBytes),
      retryPolicy,
      configuredMaxTokens: new Map(resolved.items.filter((r) => r.pinnedMaxTokens).map((r) => [r.model.id, r.pinnedMaxTokens])),
      modelErrors: new Map(),
      piProvider: piProviderFor(site, resolved.items.map((r) => r.model)),
    };
    const profiles = new Map([[site.id, profile]]);
    const inner = new PiAiAdapter({
      profiles: () => profiles,
      resolveApiKey: async () => apiKey,
      auth: undefined,
      resolveAttachments: this.host.resolveAttachments,
      resolveImageAccess: this.host.resolveImageAccess,
      onReplayDegrade: ({ model: id, reason }) => this.host.logger?.warn?.(`modelgo: replay degraded for ${id}: ${reason}`),
    });
    const value = { inner, resolved };
    this.bound.set(provider, { stamp, value });
```

</details>

**依据 10 · 源码核查**：[lib/adapter.js:210-236](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/adapter.js#L210-L236)

空列表处理和流式调用。

<details>
<summary>查看原文（27行）</summary>

```text
  async listModels(provider) {
    const bound = this.host.capture(provider);
    let resolved;
    // No key yet, or the site is unreachable: offer nothing rather than fail the picker.
    try { resolved = await bound.models(); } catch (error) { this.host.reportError(provider, error); return []; }
    // The user's choice of models narrows this list only; a hidden model still answers where it is in use.
    return this.host.present(provider, resolved.items.map(({ model }) => ({ provider, id: model.id, name: model.name, inputModalities: model.input })));
  }

  async resolveModel(provider, model, signal) {
    const { inner } = await this.bind(provider, signal);
    return inner.resolveModel(provider, model, signal);
  }

  async prepareCall(provider, model, signal) {
    const { inner } = await this.bind(provider, signal);
    const prepared = await inner.prepareCall(provider, model, signal);
    return { model: prepared.model, stream: (options) => metered(streamOf(prepared.stream(options), options), { provider, model, ...options }, this.host.onUsage) };
  }

  async *stream(options) {
    const { inner, resolved } = await this.bind(options.provider, options.signal);
    if (!resolved.items.some((r) => r.model.id === options.model)) {
      throw new LlmError(`modelgo: "${options.provider}" offers no chat model "${options.model}"`, 'UNKNOWN_MODEL');
    }
    yield* metered(streamOf(inner.stream(options), options), options, this.host.onUsage);
  }
```

</details>

**依据 11 · 源码核查**：[client.js:2435-2455](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/client.js#L2435-L2455)

挂载设置和用量视图。

<details>
<summary>查看原文（21行）</summary>

```text
        ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({
          name: 'plugins.bundle.config',
          key: PACKAGE,
          inject: () => ({ modelgo: { remote: ctx.remote, connection: () => connection } }),
        }, ModelGoConfigPage));
        ctx.slots.inject('tool.call.toolview', () => ctx.slots.register({
          name: 'tool.call.toolview',
          key: IMAGE_TOOL,
        }, ImageToolView));
        // Optional: session titles on the usage page. Without it rows show a short id.
        ctx.inject(['sessions'], (scope) => {
          if (typeof scope.sessions?.list?.getSnapshot !== 'function') return;
          sessionsSource = scope.sessions;
          scope.effect(() => () => { sessionsSource = undefined; });
        });
        ctx.inject(['uiConversation'], (scope) => {
          if (typeof scope.uiConversation?.events?.register !== 'function') return;
          scope.uiConversation.events.register(turnImages);
          scope.uiConversation.events.register(turnCost);
          scope.slots.inject('conversation.chat.turnTail', () => scope.slots.register({
            name: 'conversation.chat.turnTail',
```

</details>

#### 缺口

- 未安装宿主或请求推理。
  **影响**：不能确认依赖组合与流兼容。
  **进一步探讨**：在指定版本检查一轮不含敏感信息的短回答。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 目录仍有模型就代表权限有效吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

不能。目录按站点和密钥复用已有结果，过期时先返回旧值再后台刷新。相同请求共享刷新，适合减少重复拉取，但临时网络错误仍保留旧列表，认证错误才清理内存和磁盘。即使拉取失败，显式配置型号且未取消时仍可组装候选。共享刷新可借鉴，移植时必须保留身份分区、失效信号和取消语义。仅在选择器看到名称不足以恢复业务。

#### 证据与依据

**依据 1 · 源码核查**：[lib/catalog.js:181-195](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/catalog.js#L181-L195)

缓存命中先返回，强制请求另走刷新。

<details>
<summary>查看原文（15行）</summary>

```text
  async get(site, apiKey, { signal, force = false } = {}) {
    const key = this.keyOf(site, apiKey);
    let hit = this.lists.get(key);
    if (!hit && !force) {
      // First read since start: the copy from the previous run answers, and is refreshed behind it.
      const saved = this.loadDisk(site, apiKey);
      if (saved) { hit = { at: -Infinity, value: saved }; this.lists.set(key, hit); }
    }
    if (hit && !force) {
      const lifetime = hit.failed || hit.partial ? RETRY_MS : this.ttlMs;
      if (this.now() - hit.at >= lifetime) this.refresh(site, apiKey, key).catch(() => {});
      return hit.value;
    }
    return raceAbort(this.refresh(site, apiKey, key), signal);
  }
```

</details>

**依据 2 · 源码核查**：[lib/catalog.js:201-221](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/catalog.js#L201-L221)

合并在途请求并按错误种类失效。

<details>
<summary>查看原文（21行）</summary>

```text
  refresh(site, apiKey, key) {
    const running = this.inflight.get(key);
    if (running) return running;
    const task = (async () => {
      const hit = this.lists.get(key);
      try {
        const body = await fetchJson(`${site.baseURL}/v1/models`, this.request(site, apiKey));
        const value = { siteId: site.id, fetchedAt: this.now(), entries: parseModelList(body) };
        const complete = await this.fillProtocols(site, apiKey, value.entries);
        this.lists.set(key, { at: this.now(), value, partial: !complete });
        if (complete) this.saveDisk(site, apiKey, value);
        const ids = (list) => list.entries.filter(isChatModel).map((e) => e.id).join('\n');
        if (hit && ids(hit.value) !== ids(value)) this.onChange?.(site.id);
        return value;
      } catch (error) {
        if (error.code === 'AUTH') { this.lists.delete(key); this.dropDisk(site); }
        else if (hit) this.lists.set(key, { at: this.now(), value: hit.value, failed: true });
        this.onError?.(site.id, error);
        throw error;
      } finally {
        this.inflight.delete(key);
```

</details>

**依据 3 · 源码核查**：[index.js:188-200](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L188-L200)

显式列表可在发现失败时保留。

<details>
<summary>查看原文（13行）</summary>

```text
  /** The models one site serves for this key, resolved to pi-ai models. */
  const modelsFor = async (site, apiKey, { signal } = {}) => {
    const explicit = site.models;
    let listed;
    try { listed = await listFor(site, apiKey, { signal }); } catch (error) { if (!explicit.length || signal?.aborted) throw error; }
    const byId = new Map((listed?.entries ?? []).map((entry) => [entry.id, entry]));
    const wanted = explicit.length
      ? explicit.map((override) => ({ entry: byId.get(override.id) ?? { id: override.id }, override }))
      : [...byId.values()].filter(isChatModel).map((entry) => ({ entry, override: undefined }));
    const table = pricesFor(site);
    const items = wanted.map(({ entry, override }) => resolveModel(site, entry, { override, price: table?.prices[entry.id] })).filter(Boolean);
    const caps = (listed?.entries ?? []).map((e) => e.maxRequestBytes).filter(Boolean);
    return { items, stamp: `${listed?.fetchedAt ?? 0}|${table?.fetchedAt ?? 0}`, maxRequestBytes: caps.length ? Math.min(...caps) : undefined, prices: table };
```

</details>

#### 缺口

- 没有目标站点拒绝权限的现场记录。
  **影响**：无法判断旧条目实际停留时间。
  **进一步探讨**：隔离模拟断网与认证拒绝，核对下一次列举。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何控制一次试用的费用与副作用？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先保留原路由，核对依赖、凭据来源与模型列表，不开启生图。只有明确预算并获准后才发一次短文本，对照服务账单核实模型和扣费。流封装在结束时尽力记录用量和耗时，统计回调失败可被忽略，插件估算无法作为完整账单。生图要同时启用站点、工具与指定模型，执行时再核协议并保存结果。作者提示可能直接调用和扣费，本地图片需要另行管理。若记录缺失或权限不符，停止请求、切回原路由并分别检查凭据服务与环境配置。按每次合格回答记录现金支出和排障时间。

#### 证据与依据

**依据 1 · 源码核查**：[lib/adapter.js:99-124](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/adapter.js#L99-L124)

结束与中止路径记录用量，计数失败不阻塞。

<details>
<summary>查看原文（26行）</summary>

```text
async function* metered(source, options, onUsage) {
  const time = Date.now();
  let first;
  let usage;
  let end;
  let finished = false;
  try {
    for await (const chunk of source) {
      if (first === undefined && OUTPUT.has(chunk?.type)) first = Date.now();
      if (chunk?.type === 'usage' && chunk.usage) usage = chunk.usage;
      if (chunk?.type === 'finish') { finished = true; end = endOf(chunk.reason); }
      yield chunk;
    }
  } catch (error) {
    finished = true;
    const code = typeof error?.code === 'string' ? error.code : undefined;
    end = options.signal?.aborted || ABORT.has(code) || error?.name === 'AbortError' ? { outcome: 'aborted', code: code === 'ABORTED' ? code : undefined } : { outcome: 'error', code };
    throw error;
  } finally {
    // The consumer stopped reading before the call finished.
    if (!finished) end = { outcome: 'aborted' };
    if (onUsage && (usage || end)) {
      const now = Date.now();
      const timing = { firstMs: first === undefined ? undefined : first - time, totalMs: now - time, ...(end ?? {}) };
      try { onUsage({ provider: options.provider, model: options.model, sessionId: options.sessionId, purpose: options.purpose, usage: usage ?? {}, time, timing }); } catch { /* counting is best effort */ }
    }
```

</details>

**依据 2 · 源码核查**：[index.js:170-174](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L170-L174)

本地记录包含估算。

```text
    if (!pricingConfig().enabled) return;
    let site;
    try { site = siteFor(provider); } catch { return; }
    usageLog.record(usageRow({ time, sessionId, model, purpose, usage, timing, estimate: estimateFor(site, model, usage, time) }));
  };
```

**依据 3 · 源码核查**：[index.js:313-345](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L313-L345)

协议检查、生成、保存与工具开关。

<details>
<summary>查看原文（33行）</summary>

```text
  const runImage = async (model, args, signal) => {
    const site = structuredClone(sites()[0]);
    const apiKey = await keyFor(site);
    const known = (await listFor(site, apiKey, { signal })).entries.find((entry) => entry.id === model);
    const protocol = imageProtocol(known?.protocols ?? await catalog.protocolsFor(site, apiKey, model, { signal }));
    if (!protocol) throw new Error(`The site does not currently offer "${model}" for image generation with this key. The user can pick another image model under Plugins → ModelGo. Nothing was sent.`);
    const body = imageRequest(protocol, model, args);
    let result;
    try {
      result = await generateImages({ site, apiKey, headers: attributionHeaders(), protocol, body, signal });
    } catch (error) {
      if (signal?.aborted) throw error;
      throw new Error(redact(explainImageError(error, { model, protocol }), apiKey));
    }
    return { model, images: await saveImages(imagesDir, result.images), ...(result.problems.length ? { problems: result.problems } : {}) };
  };
  let tools;
  let offered;
  const syncImageTool = () => {
    const { enabled, model } = imageConfig();
    const wanted = tools && enabled && sites()[0].enabled ? model : undefined;
    if (offered?.model === wanted) return;
    offered?.dispose();
    offered = undefined;
    if (!wanted) return;
    try {
      offered = { model: wanted, dispose: tools.register(imageTool({ model: wanted, run: (args, signal) => runImage(wanted, args, signal) })) };
    } catch (error) {
      ctx.logger.warn(`modelgo: ${IMAGE_TOOL} is not available: ${error.message}`);
    }
  };
  ctx.inject(['tools'], (scope) => {
    tools = scope.tools;
```

</details>

**依据 4 · 作者声明**：[README.zh.md:122-129](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/README.zh.md#L122-L129)

作者说明扣费、持久文件和估算边界。

```text
> 每生成一张图，都按 ModelGo 的价格从你的账户扣费。工具打开后，模型会直接调用，不会每次先问你。

生成一张图需要几秒到几分钟，取决于模型和质量。图片保存在 DSH 目录的 `plugin-data/dsh-modelgo-provider/images` 里，不会自动删除。

### 估算费用

> [!NOTE]
> 金额按官网标价估算，不是实际账单；实际以 ModelGo 账单为准。
```

**依据 5 · 源码核查**：[index.js:265-280](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L265-L280)

无路由可解除注册。

<details>
<summary>查看原文（16行）</summary>

```text
    if (registeredRoutes.length === routes.length && registeredRoutes.every((r, i) => r === routes[i])) return;
    try {
      if (!routes.length) { registration?.(); registration = undefined; }
      else if (registration) registration.replace(routes);
      else registration = ctx.llm.registerAdapter(routes, adapter);
      registeredRoutes = routes;
    } catch (error) {
      // Another adapter holds a route; `llm/adapters-updated` retries once it is released.
      ctx.logger.warn(`modelgo: provider routes are not all available yet (${error.code ?? error.message})`);
    }
  };
  ensureRegistration();
  ctx.effect(() => () => {
    registration?.(); registration = undefined; registeredRoutes = [];
    directory?.(); directory = undefined; directoryKey = undefined;
  });
```

</details>

#### 缺口

- 未核对实际账单与保存目录。
  **影响**：无法保证总开销。
  **进一步探讨**：获准后对照单轮用量和账单，另核本地存储。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 标出目录来源能否减少误选？

**研究主题**：新假设与验证

#### 完整回答

未验证设想是在模型旁区分最近刷新、旧缓存和手填覆盖，并显示上次成功时间。相比统一显示型号，这能让用户在旧权限还可见时决定等待。用相同的权限变更和离线样本对比误选率、等待时长。若误选不降或等待超过人工核查耗时，就撤掉提示。

#### 证据与依据

**依据 1 · 源码核查**：[lib/catalog.js:189-194](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/lib/catalog.js#L189-L194)

可依据缓存年龄区分刷新状态。

```text
    if (hit && !force) {
      const lifetime = hit.failed || hit.partial ? RETRY_MS : this.ttlMs;
      if (this.now() - hit.at >= lifetime) this.refresh(site, apiKey, key).catch(() => {});
      return hit.value;
    }
    return raceAbort(this.refresh(site, apiKey, key), signal);
```

**依据 2 · 源码核查**：[index.js:192-199](https://github.com/modelgo/dsh-modelgo-provider/blob/79686994090cbb4ecc52aeb09410ee190753386b/index.js#L192-L199)

手填候选有独立来源。

```text
    try { listed = await listFor(site, apiKey, { signal }); } catch (error) { if (!explicit.length || signal?.aborted) throw error; }
    const byId = new Map((listed?.entries ?? []).map((entry) => [entry.id, entry]));
    const wanted = explicit.length
      ? explicit.map((override) => ({ entry: byId.get(override.id) ?? { id: override.id }, override }))
      : [...byId.values()].filter(isChatModel).map((entry) => ({ entry, override: undefined }));
    const table = pricesFor(site);
    const items = wanted.map(({ entry, override }) => resolveModel(site, entry, { override, price: table?.prices[entry.id] })).filter(Boolean);
    const caps = (listed?.entries ?? []).map((e) => e.maxRequestBytes).filter(Boolean);
```

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
