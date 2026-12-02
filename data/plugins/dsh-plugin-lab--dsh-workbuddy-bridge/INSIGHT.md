# DSH WorkBuddy Bridge

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[33ef2fd](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/tree/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777)

<!-- BEGIN META -->
[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge) [![npm 30d 8,655](https://img.shields.io/static/v1?label=npm+30d&message=8%2C655&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workbuddy-bridge) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workbuddy-bridge)
<!-- END META -->

> **功能**：把本人已授权的 WorkBuddy 模型接入 DSH 会话，提供状态和用量观察。

> **亮点**：[Q01](#research-q01) 不切换会话即可使用已授权模型

> **主要限制**：[Q02](#research-q02) 账号归属、协议兼容、真实积分和上游授权未替代验收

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
  - [Q01 · 已授权的 WorkBuddy 用户在 DSH 获得什么？](#detail-section-11)
  - [Q02 · 桌面账号切换、未知格式和目录缓存何时应停止？](#detail-section-12)
  - [Q03 · 人工探测、积分观察和退出如何判断？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 在现有 DSH 会话使用本人的上游模型

回原桌面客户端单独执行模型请求

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 状态、档位探测与积分展示 | 本人授权账号、宿主与上游版本；未实测或读取凭据 |
| 后台 | 宿主注册和请求中转 | 本人授权账号、宿主与上游版本；未实测或读取凭据 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 和本人 WorkBuddy 登录 | 是 | 模型路由及个人账号 | 使用官方客户端 |
| 上游用量数据 | 积分观察时 | 记录响应可用用量 | 查官方账户记录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 只对本人授权账户比较普通无敏感短请求的返回 | 与旧路径结果一致 |
| 退出 | 对照官方余额和一条预计低成本的获授权请求，核对缺失用量 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本人获权账号一次短请求和账单对照 | 环境核对和对照 | 实际投入未测 |
| 退出 | 停路由，回官方客户端并核实际扣费 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 不切换会话即可使用已授权模型 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 账号归属、协议兼容、真实积分和上游授权未替代验收

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 不切换会话即可使用已授权模型

宿主模型适配器经本机代理传递请求及观察用量

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 账号归属、协议兼容、真实积分和上游授权未替代验收

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 对照官方余额和一条预计低成本的获授权请求，核对缺失用量

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/probe-control.tsx、src/credential/store.ts、src/index.ts、src/llm/adapter.ts、src/llm/shim.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[dsh-plugin-lab/dsh-workbuddy-bridge](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge)
- **版本号**：0.5.10（[固定提交 33ef2fd](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/tree/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 目录及账号一致时，减少个人跨客户端重复输入

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 69 | 5002 | — | — | 81475 |
| .mjs | source | 10 | 2522 | 1743 | 628 | — |
| .ts | source | 36 | 12382 | 7363 | 4400 | — |
| .tsx | source | 10 | 2589 | 1523 | 1009 | — |
| .ts | test | 43 | 14599 | 11381 | 2190 | — |
| .md | test | 4 | 111 | — | — | 1580 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照旧成功稿 a9d9b9c669649445ef14fddf8c74367b23ef7d9c Q01–Q04 与本次源码 33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777。适配器／代理／上游客户端新增会话级缓存亲和路径，桌面凭据读取调整产品兼容，手动探测改页面内确认。分别映射 Q01、Q02、Q03，旧 Q04 采用与退出收在 Q03。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已授权的 WorkBuddy 用户在 DSH 获得什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主把已挂载的提供商注册到 DSH 模型选择流程，用户可在现有 DSH 会话里用本人授权的上游模型。新版适配器向本机代理传递由会话派生的缓存亲和信息。固定改动支持按会话做路由内缓存关联，尚不能据此推断命中提高或费用下降。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:699-706](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/index.ts#L699-L706)

宿主注册提供商适配器

```text
    // directory entry joins with an empty `settingsNs`, which every page reads
    // as unconfigured and does not render. Nothing else consumes the
    // directory: the model picker's group headings come from the adapter's own
    // provider metadata and catalog, and `/model` resolves through the
    // adapter, so both are unaffected.
    const releaseAdapter = ctx.llm.registerAdapter([variant.id], workbuddy.adapter)
    try {
      ctx.effect(() => () => {
```

**依据 2 · 源码核查**：[src/llm/adapter.ts:314-319](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/llm/adapter.ts#L314-L319)

向本地代理附会话级缓存亲和信息

```text
      prepareHeaders({ sessionId }, headers) {
        if (sessionId && process.env['WORKBUDDY_HY4_CACHE_AFFINITY'] !== '0') {
          headers.set(CACHE_SESSION_HEADER, createHash('sha256').update(sessionId).digest('hex'))
        }
        return headers
      },
```

#### 缺口

- 真实宿主模型连通、缓存命中与上游可用性
  **影响**：决定能否替代另开客户端
  **进一步探讨**：只对本人授权账户比较普通无敏感短请求的返回

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 桌面账号切换、未知格式和目录缓存何时应停止？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

当期调整桌面应用登录载体的兼容范围。未知格式不继续猜测，桌面账号与刷新副本身份冲突时当前桌面优先；目录刷新用代际判断拒绝过期写回。上述状态不能保证当前所有系统和上游版本都兼容，也不解除账号和授权归属检查。若识别不到本人预期账号或产品，停止使用该路由并回原客户端核实。

#### 证据与依据

**依据 1 · 源码核查**：[src/credential/store.ts:523-527](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/credential/store.ts#L523-L527)

身份不符保留当前桌面账号

```text
    // file is the authority on who is signed in now; a differing identity means
    // the copy is stale regardless of its timestamp.
    if (desktop.uid !== own.uid || desktop.enterpriseId !== own.enterpriseId) return desktop
    return own.expiresAtMs > desktop.expiresAtMs ? own : desktop
  }
```

**依据 2 · 源码核查**：[src/credential/store.ts:671-675](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/credential/store.ts#L671-L675)

对桌面凭据格式分类并拒绝未知格式

```text
      const classification = classifyDesktopAuthDocument(text)
      if (classification.format === 'plaintext') return parseWorkBuddyAuth(text)
      if (classification.format === 'absent') continue
      if (classification.format === 'unrecognized') {
        throw new Error(
```

**依据 3 · 源码核查**：[src/index.ts:1109-1123](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/index.ts#L1109-L1123)

过期目录不写回

<details>
<summary>查看原文（15行）</summary>

```text
      } catch (error: unknown) {
        // Report only if this attempt is still the current one; a failure from
        // a superseded attempt must not overwrite the newer state's error.
        if (stopped || runtime.catalogGeneration !== generation) return
        runtime.lastFetchAtMs = Date.now()
        runtime.catalogError = error instanceof Error ? error.message.slice(0, 300) : String(error)
        ctx.logger.warn(
          `dsh-workbuddy-bridge: ${runtime.variant.displayName} catalog unavailable; serving the fallback list`,
          error,
        )
        runtime.invalidate()
        return
      }
      if (stopped || runtime.catalogGeneration !== generation) return
      runtime.lastFetchAtMs = Date.now()
```

</details>

#### 缺口

- 目标平台、产品版本、退出后已有状态与上游账号一致性
  **影响**：影响能否在维护期无误切换
  **进一步探讨**：仅核本人账号状态与界面反馈，无需读取凭据文件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 人工探测、积分观察和退出如何判断？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议已有本人 WorkBuddy 登录且要保留 DSH 会话流程的个人先观察。相较切换客户端，本桥在现有会话注册上游模型，手动探测保留确认但可能消耗积分，响应积分只按收到的合法用量观察。档位读数不能替代推理任务验收，积分观测不能作为正式账单；账号与扣费异常或数据去向不可核时，停用桥接并回官方客户端处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:699-706](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/index.ts#L699-L706)

宿主注册提供商适配器

```text
    // directory entry joins with an empty `settingsNs`, which every page reads
    // as unconfigured and does not render. Nothing else consumes the
    // directory: the model picker's group headings come from the adapter's own
    // provider metadata and catalog, and `/model` resolves through the
    // adapter, so both are unaffected.
    const releaseAdapter = ctx.llm.registerAdapter([variant.id], workbuddy.adapter)
    try {
      ctx.effect(() => () => {
```

**依据 2 · 源码核查**：[src/client/probe-control.tsx:21-26](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/client/probe-control.tsx#L21-L26)

手动探测确认改为页面内提示，仍会消耗积分

```text
 * - the **confirmation** is a popover anchored to the control, not a
 *   `window.confirm`. Probing spends real credit, so a confirmation stays — but
 *   it belongs next to the thing it acts on.
 *
 * The popover surface follows `dsh-ds-balance`'s balance popover, which itself
 * copies the host's own stat dialog: a portal to `document.body`, dismissed by
```

**依据 3 · 源码核查**：[src/llm/shim.ts:448-461](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge/blob/33ef2fd45228cd3e61b5e3b68e1e8ac33cd52777/src/llm/shim.ts#L448-L461)

收到最终合法用量才记录积分

<details>
<summary>查看原文（14行）</summary>

```text
        // intermediate usage frames, and only the final one is the total.
        if (frame !== undefined) observed = frame
      }
    })
    body.on('error', (error: unknown) => {
      logger?.warn('dsh-workbuddy-bridge: upstream stream failed mid-flight', error)
      if (!sawDone && res.writable) res.end('data: [DONE]\n\n')
    })
    // Report after the response is fully written, so the callback never runs
    // while the browser half is still waiting on this same request.
    body.on('end', () => {
      if (observeCredit !== undefined && observed !== undefined) {
        observeCredit(observed.id, observed.credit)
      }
```

</details>

#### 缺口

- 上游账单、探测导致的实际增量成本和用量归因
  **影响**：影响能否承担持续费用
  **进一步探讨**：对照官方余额和一条预计低成本的获授权请求，核对缺失用量

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
