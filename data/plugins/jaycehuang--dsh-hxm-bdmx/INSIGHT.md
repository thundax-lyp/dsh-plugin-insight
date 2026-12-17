# HXM 本地模型

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[2b62f41](https://github.com/JayceHuang/dsh-hxm-bdmx/tree/2b62f41d914a630d47178ee3482e5914a3259ce0)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JayceHuang/dsh-hxm-bdmx) [![npm 30d 2,562](https://img.shields.io/static/v1?label=npm+30d&message=2%2C562&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hxm-bdmx) [![最新发布 2026-12-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hxm-bdmx)
<!-- END META -->

> **功能**：管理本机推理服务，按硬件选择运行包并写入 DSH 模型设置。

> **亮点**：注册本地提供商与更换默认项分开。[Q01](#research-q01)

> **主要限制**：没有内存警告是否源于读不到可用量？[Q02](#research-q02)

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
  - [Q01 · 如何替代手配服务？](#detail-section-11)
  - [Q02 · 内存判断会漏报吗？](#detail-section-12)
  - [Q03 · 什么环境可以接入？](#detail-section-13)
  - [Q04 · 长对话是否更稳？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：桌面用户希望先保留原默认模型试跑本机推理。[Q01](#research-q01)

手工启动 llama-server 并填写自定义接口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型部署 | 启动服务并写路由 | 需匹配平台与内存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配平台运行包 | 是 | 推理 | 无对应预置包 |
| 权重与空闲内存 | 是 | 加载 | 可能卡顿 |
| pi-ai 和设置 | 自动接入需要 | 写路由 | 改手配或停止 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核对平台与磁盘 | 选择小模型 |
| 启动 | 查看内存并导入权重 | 不足则停止 |
| 接入 | 保留默认项试问 | 确认本地响应 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 权重与运行包 | 核验来源 | 体积依模型 |
| 持续使用 | 内存与算力 | 观察延迟 | 吞吐待测 |
| 失败恢复 | 原模型配置 | 停服务并恢复 | 清理耗时待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 自动接入 | 写入路由 | 版本兼容 |
| 内存提醒 | 计算缺口 | 未知值可能漏报 |

> **思考**：没有内存警告是否源于读不到可用量？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：注册本地提供商与更换默认项分开。[Q01](#research-q01)

检查受内存采样和宿主窗口策略约束。

<a id="detail-section-5"></a>

### 1.4 主要限制

没有内存警告是否源于读不到可用量？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

从小模型和独立配置开始。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认配置与检查逻辑。

- 已检查：作者 README、包清单、源码路径 src/routes.js、src/link.js、src/memory.js、src/runtime.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：推理接入与资源检查
- 下一步：未下载模型或测速

**分析版本**

- **仓库**：[JayceHuang/dsh-hxm-bdmx](https://github.com/JayceHuang/dsh-hxm-bdmx)
- **版本号**：0.1.10（[固定提交 2b62f41](https://github.com/JayceHuang/dsh-hxm-bdmx/tree/2b62f41d914a630d47178ee3482e5914a3259ce0)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

调整声明窗口或能减少长对话超限。[Q04](#research-q04)

未下载模型或测速

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 592 | — | — | 11137 |
| .js | source | 29 | 3890 | 2849 | 792 | — |
| .jsx | source | 15 | 1443 | 1225 | 145 | — |
| .mjs | source | 4 | 272 | 231 | 24 | — |
| .js | test | 11 | 2063 | 1832 | 144 | — |

</details>

**活跃度**

[![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/JayceHuang/dsh-hxm-bdmx/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：评估本机部署模型能否从选型走到 DSH 对话。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何替代手配服务？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户可下载或导入模型，发起启动任务，再将本机服务注册为 pi-ai 路由。与手动启动进程后抄地址相比，注册和设为默认可分开，适合先保留原默认模型。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.js:53-61](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/routes.js#L53-L61)

导入和启动任务

```text
    case 'model/download': return json(res, 200, { job: await desk.downloadModel(body.id, { autoStart: body.autoStart === true }) })
    case 'model/import': return json(res, 200, { job: await desk.importModel(body.id, body.dir, { autoStart: body.autoStart === true }) })
    case 'model/delete': await desk.deleteModel(body.id); return json(res, 200, { ok: true })
    case 'model/start': {
      // Asked before starting, unless the user already answered "start anyway" (force).
      const short = body.force === true ? null : await startShortage(desk, body.id)
      if (short) return json(res, 200, { short })
      return json(res, 200, { job: desk.startModel(body.id, typeof body.makeDefault === 'boolean' ? { makeDefault: body.makeDefault } : {}) })
    }
```

**依据 2 · 源码核查**：[src/link.js:51-59](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/link.js#L51-L59)

构造本机路由

```text
export function providerRoute({ port, modelId, name, context }) {
  return {
    displayName: '本地模型',
    api: 'openai-completions',
    baseURL: `http://127.0.0.1:${port}/v1`,
    apiKeyEnv: KEY_ENV,
    models: [{ id: modelId, name, contextWindow: statedWindow(context), maxTokens: REPLY_TOKENS, reasoningEfforts: false }],
  }
}
```

**依据 3 · 源码核查**：[src/link.js:75-86](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/link.js#L75-L86)

写入提供商后按需设默认

<details>
<summary>查看原文（12行）</summary>

```text
export async function registerModel(ctx, route, { makeDefault, apiKey }) {
  ensureKey(process.env, apiKey)
  await ensureStoredKey(ctx, apiKey)
  const settings = settingsOf(ctx)
  const pi = describe(settings, PI_AI)
  if (!pi) throw new Error('DSH 里没有找到 llm-pi-ai 模块，无法添加自定义模型')
  await settings.mutate(PI_AI, [{ op: 'set', path: ['providers', PROVIDER], value: route }], pi.revision)
  if (!makeDefault) return { registered: true, isDefault: false }
  const modelId = route.models[0].id
  try {
    const dm = describe(settings, DEFAULT_MODEL)
    if (!dm) throw new Error('没有找到默认模型设置')
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 内存判断会漏报吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

内存不足提示取决于有效的计划量与可用量，缺失数值也返回空。启动前提示可由用户确认跳过，因此无提示不能解释成一定放得下。

#### 证据与依据

**依据 1 · 源码核查**：[src/memory.js:44-53](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/memory.js#L44-L53)

未知量与余量充足均可返回空

<details>
<summary>查看原文（10行）</summary>

```text
 * How far the memory available now falls short of what the model will take, or null when it is enough.
 * @param {number|null} availBytes from availableBytes(), plus what a model we are about to replace gives back
 */
export function ramShortage(fit, hw, availBytes) {
  const planned = ramNeed(fit, hw)
  if (!(planned > 0) || !(availBytes > 0)) return null
  const short = planned - availBytes
  if (!(short > MEM_SLACK)) return null
  const total = hw.ramBytes || 0
  return { kind: 'ram', usedBytes: Math.round(Math.max(0, total - availBytes)), freeBytes: Math.round(availBytes), plannedBytes: Math.round(planned), shortBytes: Math.round(short) }
```

</details>

**依据 2 · 源码核查**：[src/routes.js:56-61](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/routes.js#L56-L61)

按用户选择触发检查

```text
    case 'model/start': {
      // Asked before starting, unless the user already answered "start anyway" (force).
      const short = body.force === true ? null : await startShortage(desk, body.id)
      if (short) return json(res, 200, { short })
      return json(res, 200, { job: desk.startModel(body.id, typeof body.makeDefault === 'boolean' ? { makeDefault: body.makeDefault } : {}) })
    }
```

#### 缺口

- 繁忙机器实际峰值未知
  **影响**：可能拖慢桌面
  **进一步探讨**：记录同模型不同负载的峰值与首字延迟

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么环境可以接入？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

运行包覆盖 macOS ARM、Windows x64 及两种 Linux 架构，需预留模型文件和推理内存。缺少设置接口需手配，缺 pi-ai 会阻止自动注册。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime.js:12-18](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/runtime.js#L12-L18)

分平台二进制与摘要

```text
/** One asset per platform. Windows and Linux use the Vulkan build: one small download that works on NVIDIA, AMD and Intel GPUs. */
export const ASSETS = {
  'darwin-arm64': { file: `llama-${TAG}-bin-macos-arm64.tar.gz`, size: 17065928, sha256: '532a020383a8f6a6431a5ea84bf8c65e5cfa8e6be6a89d1f6ef40d5a283b366e', backend: 'metal' },
  'win32-x64': { file: `llama-${TAG}-bin-win-vulkan-x64.zip`, size: 38599366, sha256: '773341304d3cec928b746586ecc2d7d08a8a03e12dbaef13bc01b5353b1de87e', backend: 'vulkan' },
  'linux-x64': { file: `llama-${TAG}-bin-ubuntu-vulkan-x64.tar.gz`, size: 36501538, sha256: 'aadbc4fdc0ea7fea4ed613768fa225f8fe2742b6d85c3cfb8363a8748b2297fa', backend: 'vulkan' },
  'linux-arm64': { file: `llama-${TAG}-bin-ubuntu-vulkan-arm64.tar.gz`, size: 29300770, sha256: '8ec919d3c2cb9ea3d4e9809d5121db68707c516f265f5a99f7ed91eab38bafcb', backend: 'vulkan' },
}
```

**依据 2 · 源码核查**：[src/link.js:61-65](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/link.js#L61-L65)

缺设置接口提示

```text
function settingsOf(ctx) {
  const settings = ctx.get('settings')
  if (!settings) throw new Error('这个版本的 DSH 没有开放设置接口，请在「设置 → 模型」里手动添加自定义模型 API')
  return settings
}
```

**依据 3 · 源码核查**：[src/link.js:78-82](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/link.js#L78-L82)

模块存在性检查

```text
  const settings = settingsOf(ctx)
  const pi = describe(settings, PI_AI)
  if (!pi) throw new Error('DSH 里没有找到 llm-pi-ai 模块，无法添加自定义模型')
  await settings.mutate(PI_AI, [{ op: 'set', path: ['providers', PROVIDER], value: route }], pi.revision)
  if (!makeDefault) return { registered: true, isDefault: false }
```

#### 缺口

- 实际权重大小与吞吐未知
  **影响**：需按机型控制试点
  **进一步探讨**：先选小模型核算磁盘与响应时间

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 长对话是否更稳？

**研究主题**：新假设与验证

#### 完整回答

对至少65536的窗口，按四分之三上下文加回复和宿主余量声明容量。与直接声明原窗口比较，若压缩未提前或溢出未减少，需重审宿主压缩规则。

#### 证据与依据

**依据 1 · 源码核查**：[src/link.js:32-48](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/link.js#L32-L48)

声明窗口的目的和公式

<details>
<summary>查看原文（17行）</summary>

```text
 * The window we tell DSH, which is larger than the one llama-server really has.
 * DSH shortens a long conversation by itself (a summary replaces the older part) once it passes
 * min(window x 0.8, window - reply - 65536). That rule is made for online models with huge windows: told the real
 * 65536 it comes out below zero, DSH logs a warning and never shortens anything ahead of time. The conversation grows
 * until llama-server refuses it; the one rescue DSH then tries sends the whole history for a summary, which no longer
 * fits either. So we state the window that makes the rule start at 75% of the real one.
 * Measured 2026-12-17 on DSH 0.3.0-rc.3 (0.2.2-rc.5 has the same rule in its source), Qwen4 35B, llama-server at
 * 65536, 13 turns of about 5K tokens:
 *   told 65536: nothing shortened, turn 10 failed with CONTEXT_WINDOW_EXCEEDED;
 *   told 122880: shortened at 49K (twice, about a minute each), all 13 turns answered, never above 53.3K.
 * Should DSH fix its rule, the worst case is the old behaviour: it would again only react after a refusal.
 * 32768 stays as it is: DSH keeps 16% of what it was told as recent messages, about 14K here, and its own
 * instructions take about 19K, so a shortened conversation would still not fit.
 */
export function statedWindow(context) {
  return context >= 65536 ? Math.floor(context * 0.75) + REPLY_TOKENS + DSH_HEADROOM : context
}
```

</details>

**依据 2 · 源码核查**：[src/link.js:51-58](https://github.com/JayceHuang/dsh-hxm-bdmx/blob/2b62f41d914a630d47178ee3482e5914a3259ce0/src/link.js#L51-L58)

写入模型配置

```text
export function providerRoute({ port, modelId, name, context }) {
  return {
    displayName: '本地模型',
    api: 'openai-completions',
    baseURL: `http://127.0.0.1:${port}/v1`,
    apiKeyEnv: KEY_ENV,
    models: [{ id: modelId, name, contextWindow: statedWindow(context), maxTokens: REPLY_TOKENS, reasoningEfforts: false }],
  }
```

#### 缺口

- 宿主版本改变时效果未知
  **影响**：长对话仍可能中断
  **进一步探讨**：固定历史长度跨版本记录压缩点和拒绝次数

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
