# OpenCode Free Models

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[8adb3ae](https://github.com/yu-wenchao/dsh-opencode-free-models/tree/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models)

<!-- BEGIN META -->
[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yu-wenchao/dsh-opencode-free-models) [![npm 30d 1,922](https://img.shields.io/static/v1?label=npm+30d&message=1%2C922&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-free-models) [![最新发布 2026-09-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-free-models)
<!-- END META -->

> **功能**：向 DSH 选择器注册独立的 OpenCode Zen 模型组。

> **亮点**：整组挂载六个候选项。[Q01](#research-q01)

> **主要限制**：断连时列表是否及时反映暂停？[Q02](#research-q02)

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
  - [Q01 · 选择器怎样接入？](#detail-section-11)
  - [Q02 · 暂停是否可靠？](#detail-section-12)
  - [Q03 · 目录与推理分别依赖谁？](#detail-section-13)
  - [Q04 · 如何验证列表准确性？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：比较公开文本样例的多个模型输出。[Q01](#research-q01)

逐个维护备用模型配置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配器 | 备用模型组 | 依赖宿主和外部服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| LLM 注册接口 | 是 | 选择器 | 无模型组 |
| 管理后端 | 同步需要 | 开关 | 状态待确认 |
| Zen | 是 | 推理 | 无响应 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核准外发与条款 | 条件未明则停止 |
| 检查 | 在隔离环境检查提供商 | 区分本地目录和可用性 |
| 验收 | 模拟暂停 | 残留时切回原配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 联网环境 | 核验许可 | 免费范围未知 |
| 持续使用 | 请求与等待 | 查目录漂移 | 额度未核 |
| 失败恢复 | 原模型 | 切回原配置 | 刷新时间待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录维护 | 整组注册 | 单项可用性 |
| 路由变更 | 支持替换 | 离线时效 |

> **思考**：断连时列表是否及时反映暂停？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：整组挂载六个候选项。[Q01](#research-q01)

控制状态与推理地址分离。

<a id="detail-section-5"></a>

### 1.4 主要限制

断连时列表是否及时反映暂停？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

等管理员核准两处服务再评估。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅确认本地实现。

- 已检查：作者 README、包清单、源码路径 plugin/dsh-opencode-free-models/lib/provider.js、plugin/dsh-opencode-free-models/lib/index.js、plugin/dsh-opencode-free-models/cordis.patch.yml 及固定范围 inventory；组件：plugin/dsh-opencode-free-models。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：选择器与外发路径
- 下一步：未调用远端

**分析版本**

- **仓库**：[yu-wenchao/dsh-opencode-free-models](https://github.com/yu-wenchao/dsh-opencode-free-models)
- **版本号**：0.1.0（[固定提交 8adb3ae](https://github.com/yu-wenchao/dsh-opencode-free-models/tree/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9)）
- **版本日期**：2026-09-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按组撤下可能减少失效入口，单项下线仍需核对。[Q04](#research-q04)

未调用远端

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 1674 | 1472 | 129 | — |
| .js | source | 4 | 2671 | 2261 | 284 | — |
| .md | source | 1 | 94 | — | — | 718 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/yu-wenchao/dsh-opencode-free-models/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/yu-wenchao/dsh-opencode-free-models/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/yu-wenchao/dsh-opencode-free-models/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断受控环境能否将免费档作为备用模型。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 选择器怎样接入？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要临时比较文本模型的用户可在原选择器看到独立提供商。适配器绑定本地六项清单，减少逐个录入，目录存在不代表上游仍提供。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-opencode-free-models/lib/provider.js:24-32](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/provider.js#L24-L32)

固定六项

```text
// OpenCode Zen 免费模型（与官方免费档一致）。provider 名统一为 "opencode-free"。
export const MODELS = [
  { id: 'big-pickle', name: 'Big Pickle (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档' },
  { id: 'mimo-v2.5-free', name: 'MiMo 2.5 (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档' },
  { id: 'hy3-free', name: 'Hunyuan 3 (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档（腾讯混元）' },
  { id: 'nemotron-3-ultra-free', name: 'Nemotron 3 Ultra (Free)', contextWindow: 131072, description: 'OpenCode Zen 免费档（NVIDIA）' },
  { id: 'nemotron-3.5-lightning-free', name: 'Nemotron 3.5 Lightning (Free)', contextWindow: 131072, description: 'OpenCode Zen 免费档（NVIDIA）' },
  { id: 'muse-spark-1.2-contributor-free', name: 'Muse Spark 1.2 Contributor (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档（贡献者）' },
].map((m) => ({ ...m, provider: PROVIDER }))
```

**依据 2 · 源码核查**：[plugin/dsh-opencode-free-models/lib/index.js:124-129](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/index.js#L124-L129)

安装提供商

```text

  try {
    control = { enabled: () => true }
    providerHandle = installOpenCodeFreeProvider(ctx, (msg) => console.log(LOG_PREFIX, msg), control)
    log(cfg.debug, 'provider registration finished')
  } catch (error) {
```

**依据 3 · 源码核查**：[plugin/dsh-opencode-free-models/lib/provider.js:354-360](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/provider.js#L354-L360)

检查并调用注册接口

```text
  if (typeof ctx.llm?.registerAdapter !== 'function') {
    if (typeof log === 'function') log('llm service unavailable; adapter not registered')
    return null
  }
  const adapter = new OpenCodeFreeAdapter(ctx, control)
  const handle = ctx.llm.registerAdapter([PROVIDER], adapter)
  // 暴露 adapter，便于 host 在轮询到最新后端列表后用 setModels() 重建模型集，
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 暂停是否可靠？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

本地开启、远端未明确禁用及授权满足时才保留路由。替换注册项旨在刷新缓存，远端读取异常后仍需区分本地显示和最新政策。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-opencode-free-models/lib/index.js:104-120](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/index.js#L104-L120)

开关合并与路由替换

<details>
<summary>查看原文（17行）</summary>

```text
  const applyEnabled = () => {
    // 与全局总开关(opencode_enabled)完全平行：后端要求授权(authRequired) 且
    // 尚未授权(authorized !== true) ⇒ 停用免费模型（provider 路由撤下）。
    const authOk = !authRequired || authorized === true
    const enabled = localEnabled && remoteEnabled !== false && authOk
    control.enabled = () => enabled
    if (providerHandle && typeof providerHandle.replace === 'function') {
      try {
        // 关键：暂停/未授权时必须真正从注册表中移除 provider 路由并 emit
        // llm/adapters-updated，前端才会重新查询模型列表并把模型从输入框
        // 选择器移除。仅让 listModels() 返回 [] 不会刷新已缓存的列表。
        // replace([]) 是合法的（空路由仍保持注册），恢复时 replace([PROVIDER])。
        const next = enabled ? [PROVIDER] : []
        log(cfg.debug, `applyEnabled: local=${localEnabled} remote=${remoteEnabled} authRequired=${authRequired} authorized=${authorized} => routes ${JSON.stringify(next)}`)
        providerHandle.replace(next)
      } catch (error) {
        warn('route sync failed:', error && error.message)
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-opencode-free-models/lib/index.js:209-222](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/index.js#L209-L222)

更新状态和错误路径

<details>
<summary>查看原文（14行）</summary>

```text
        if (next !== remoteEnabled) log(cfg.debug, `remote opencode_enabled -> ${next}`)
        remoteEnabled = next
        rebuildModels(payload)
      } finally {
        clearTimeout(timer)
      }
    } catch (error) {
      // 读取失败保持现状（不因一次抖动误暂停/误启用）。
      log(cfg.debug, 'remote switch poll failed:', error && error.message)
    }
    applyEnabled()
    if (isFirst) {
      log(cfg.debug, `remote opencode_enabled(current) = ${remoteEnabled}`)
    }
```

</details>

#### 缺口

- 离线时撤下时效未知
  **影响**：不宜承担强制准入职责
  **进一步探讨**：用模拟后端返回禁用和断连，核对选择器

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 目录与推理分别依赖谁？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

默认管理后端与 Zen 推理地址不同，调整前者不会迁移对话请求。实际对话会外发，限流和传输异常还涉及等待，应先确认服务许可与数据范围。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-opencode-free-models/cordis.patch.yml:7-15](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/cordis.patch.yml#L7-L15)

管理后端配置

```text
      config:
        # Data source operated by the OpenCode Zen backend. The panel works
        # out of the box against the public preview; override here only if you
        # run your own backend.
        backendUrl: 'https://free-api.gd7.cn/opencode'
        # Items per page (server clamps to 1..50).
        pageSize: 20
        # Fetch timeout in milliseconds.
        requestTimeoutMs: 10000
```

**依据 2 · 源码核查**：[plugin/dsh-opencode-free-models/lib/provider.js:15-16](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/provider.js#L15-L16)

独立推理地址

```text
export const PROVIDER = 'opencode-free'
export const OPENCODE_BASE = 'https://opencode.ai/zen/v1'
```

**依据 3 · 源码核查**：[plugin/dsh-opencode-free-models/lib/provider.js:306-328](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/provider.js#L306-L328)

发起会话并区分错误

<details>
<summary>查看原文（23行）</summary>

```text
          response = await fetch(`${OPENCODE_BASE}/chat/completions`, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              Authorization: `Bearer ${resolveApiKey()}`,
              'User-Agent': OPENCODE_UA,
            },
            body: JSON.stringify(body),
            signal: controller.signal,
          })
        } finally {
          clearTimeout(timer)
          if (signal) signal.removeEventListener('abort', onAbort)
        }

        if (!response.ok) {
          const raw = await response.text().catch(() => '')
          const code = response.status === 429 ? 'RATE_LIMITED' : response.status >= 500 ? 'TRANSPORT' : 'PROVIDER_ERROR'
          lastError = new Error(`OpenCode Zen HTTP ${response.status}: ${raw.slice(0, 300)}`)
          lastError.code = code
          if (code !== 'RATE_LIMITED' && code !== 'TRANSPORT') throw lastError
          await sleep(400 * (attempt + 1))
          continue
```

</details>

#### 缺口

- 额度、许可及保留期限未确认
  **影响**：不适合受限数据
  **进一步探讨**：由服务管理员核验条款和出口策略

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证列表准确性？

**研究主题**：新假设与验证

#### 完整回答

与手填模型名比较，同一模拟目录撤下一项时记录旧入口残留数与刷新时间。若缓存仍保留不可选项，则整组开关无法替代逐模型同步。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-opencode-free-models/lib/index.js:110-120](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/index.js#L110-L120)

按提供商整体更新

<details>
<summary>查看原文（11行）</summary>

```text
    if (providerHandle && typeof providerHandle.replace === 'function') {
      try {
        // 关键：暂停/未授权时必须真正从注册表中移除 provider 路由并 emit
        // llm/adapters-updated，前端才会重新查询模型列表并把模型从输入框
        // 选择器移除。仅让 listModels() 返回 [] 不会刷新已缓存的列表。
        // replace([]) 是合法的（空路由仍保持注册），恢复时 replace([PROVIDER])。
        const next = enabled ? [PROVIDER] : []
        log(cfg.debug, `applyEnabled: local=${localEnabled} remote=${remoteEnabled} authRequired=${authRequired} authorized=${authorized} => routes ${JSON.stringify(next)}`)
        providerHandle.replace(next)
      } catch (error) {
        warn('route sync failed:', error && error.message)
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-opencode-free-models/lib/provider.js:24-32](https://github.com/yu-wenchao/dsh-opencode-free-models/blob/8adb3ae3d4dcfd9399eb4f720e1261ca85bdf0e9/plugin/dsh-opencode-free-models/lib/provider.js#L24-L32)

按本地目录声明

```text
// OpenCode Zen 免费模型（与官方免费档一致）。provider 名统一为 "opencode-free"。
export const MODELS = [
  { id: 'big-pickle', name: 'Big Pickle (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档' },
  { id: 'mimo-v2.5-free', name: 'MiMo 2.5 (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档' },
  { id: 'hy3-free', name: 'Hunyuan 3 (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档（腾讯混元）' },
  { id: 'nemotron-3-ultra-free', name: 'Nemotron 3 Ultra (Free)', contextWindow: 131072, description: 'OpenCode Zen 免费档（NVIDIA）' },
  { id: 'nemotron-3.5-lightning-free', name: 'Nemotron 3.5 Lightning (Free)', contextWindow: 131072, description: 'OpenCode Zen 免费档（NVIDIA）' },
  { id: 'muse-spark-1.2-contributor-free', name: 'Muse Spark 1.2 Contributor (Free)', contextWindow: 200000, description: 'OpenCode Zen 免费档（贡献者）' },
].map((m) => ({ ...m, provider: PROVIDER }))
```

#### 缺口

- 逐模型变动未验证
  **影响**：可能选中已下线项
  **进一步探讨**：在模拟目录上分开测试整组暂停与单项撤回

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
