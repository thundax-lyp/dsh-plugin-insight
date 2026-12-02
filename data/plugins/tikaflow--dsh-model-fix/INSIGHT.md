# DSH Model Fix

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7a76923](https://github.com/TikaFlow/dsh-model-fix/tree/7a76923ffd2ecb4a29d564201b24328d37ef854b)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TikaFlow/dsh-model-fix)
<!-- END META -->

> **功能**：按本地设置和模型目录补充 DSH 提供方模型信息，并提供模型级恢复。

> **亮点**：将模型声明和路由兼容设置转换为带版本的更新，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：自动改主设置，内置恢复只对共有提供方下的模型，路由级配置和已删除提供方须独立备份，见 [Q03](#research-q03)。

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
  - [Q01 · 模型管理员能省掉哪些重复填表？](#detail-section-11)
  - [Q02 · 设置如何落盘，模型目录故障怎样处理？](#detail-section-12)
  - [Q03 · 启动备份能恢复整个配置吗？](#detail-section-13)
  - [Q04 · 怎样比较自动补齐与手工维护？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理多条 DSH 模型路由，反复核对容量、输入能力和推理级别。

按提供方文档手工维护 DSH 设置，并保留独立快照。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 补齐 | 统一维护多个模型资料 | 可能异步写设置 | 
 | 回退 | 恢复共存提供方的模型 | 独立快照用于其他设置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 DSH settings 与 llm | 必需 | 读取并应用设置 | 无法提交更新 | 
 | 模型目录缓存／网络 | 按路径 | 取得模型信息 | 可能以现有目录继续或重试 | 
 | 独立可恢复的配置 | 试用 | 隔离主配置 | 退出需回到手工配置 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 在测试 profile 留存非敏感模型配置 | 知原值与范围 | 
 | 对照 | 核对新增字段与当前模型文档 | 错误则不扩大范围 | 
 | 恢复 | 使用独立快照核对每层设置 | 不可把内置模型恢复视作整份撤销 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 设置服务与目录来源 | 核对自动改哪些项 | 多协议兼容未证 | 
 | 持续 | 缓存和目录网络 | 复核资料确不确切 | Provider 效果待验证 | 
 | 退出 | 记录路由和模型级配置 | 逐层恢复及对照 | 内置备份有范围约束 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 字段补充 | 按计划写入并处理版本冲突 | 模型真实能力 | 
 | 目录更新 | 有时效与有限重试 | 实际连接和数据范围 | 
 | 恢复 | 模型级回退和复活 | 全配置无证明 |

> **思考**：自动改主设置，内置恢复只对共有提供方下的模型，路由级配置和已删除提供方须独立备份，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将模型声明和路由兼容设置转换为带版本的更新，见 [Q01](#research-q01)、[Q02](#research-q02)。

将模型补齐计划、目录拉取和恢复计划隔开，有利于定位各自失败。

<a id="detail-section-5"></a>

### 1.4 主要限制

自动改主设置，内置恢复只对共有提供方下的模型，路由级配置和已删除提供方须独立备份，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察自动写入与独立快照恢复。[Q04](#research-q04) 只考虑独立测试 profile，路由兼容或恢复不明就继续手工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认设置事件、快速缓存和恢复范围，未执行提供方请求或真实设置更新。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/fix.ts、src/index.ts、src/refresh.ts、src/restore.ts、src/self-tune.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只读根挂载及自动填充、目录刷新、恢复范围，不操作账户、密钥和目标配置。
- 下一步：空白无敏感 profile 对照模型列表、实际设置修订和恢复。

**分析版本**

- **仓库**：[TikaFlow/dsh-model-fix](https://github.com/TikaFlow/dsh-model-fix)
- **版本号**：0.51.3（[固定提交 7a76923](https://github.com/TikaFlow/dsh-model-fix/tree/7a76923ffd2ecb4a29d564201b24328d37ef854b)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以独立模型列表比较手工配置与自动补齐，计量准确性和恢复工作量，见 [Q04](#research-q04)。

空白无敏感 profile 对照模型列表、实际设置修订和恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 49 | 1660 | — | — | 29195 |
| .ts | source | 62 | 7456 | 5729 | 1197 | — |
| .mjs | source | 4 | 144 | 90 | 24 | — |
| .tsx | source | 14 | 2455 | 2106 | 229 | — |
| .ts | test | 31 | 6194 | 5233 | 643 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/TikaFlow/dsh-model-fix/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/TikaFlow/dsh-model-fix/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/TikaFlow/dsh-model-fix/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者能否省去逐项填写模型资料，同时确认自动写入、远程目录与回退范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型管理员能省掉哪些重复填表？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

管理多个 DSH 模型时，维护者要核对不同模型的上下文容量、推理级别等资料。宿主挂载时准备设置服务与 LLM，捕获备份，之后读缓存、按最新配置填充、检查以前未结束的探测备份，再安排刷新。提供方自身真实能力仍靠独立结果确认。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:169-184](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/package.json#L169-L184)

根包的宿主版本与 Web 注入。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.2.1-rc.2"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings-plugins",
        "@deepseek-ai/dsh-client-ui-settings-models",
        "@deepseek-ai/dsh-client-ui-plugin-manager",
        "@deepseek-ai/dsh-client-ui-conversation"
      ]
```

</details>

**依据 2 · 源码核查**：[src/index.ts:93-105](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/index.ts#L93-L105)

启动链。

<details>
<summary>查看原文（13行）</summary>

```text
function runStartupChain(ctx: Context): void {
    void migrateConfig(ctx)
        .catch((error: unknown) => {
            ctx.logger.warn(`${PLUGIN_NAME}: 配置迁移失败，使用当前生效配置继续：${errorText(error)}`)
        })
        .then(() => readCache())
        .then((cached) => {
            if (cached) setCatalog(cached)
            void settle(ctx, fix(ctx),
                { refresh: true, afterFix: () => recoverProbeBackup(ctx) })
                .catch((error: unknown) => {
                    ctx.logger.warn(`${PLUGIN_NAME}: 填充失败：${errorText(error)}`)
                })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:110-132](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/index.ts#L110-L132)

备份与实际宿主事件。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config?: unknown): void {
    // hmr 事务感知：子 fiber 注入 hmr 执行上下文
    ctx.inject(['hmr'], (child) => {
        setHmrExecuting((child.get('hmr') as { executing?: unknown } | undefined)?.executing)
    })
    ctx.effect(function* () {
        // 备份仅此一次且必须早于一切写回（接线即起异步 fix）
        captureBackup(ctx)
        // 配置源取 apply 第二参的实时引用（.get() 须在工厂内每次读）；段变更按 ns 分流
        setConfigSource(() => resolveConfig(readVolatile(config)))
        ctx.on('settings/document-updated', (ns) => {
            if (ns === PLUGIN_NS) refillAfterOwnChange(ctx)
            else if (ns === API_NS) refillAfterApiChange(ctx)
        })
        // provider 拓扑变化（宿主 commit 后发出）：记忆清理跟着它走
        ctx.on('llm/adapters-updated', () => pruneMemory(ctx))
        installSubagentFollowParent(ctx) // 「跟随父智能体」，每请求现算
        installSelfTune(ctx) // 「自主调节档位」：按 userExperience.selfTune 装/卸工具与提示词段
        installEffortNameLocale(ctx) // 「本地化推理级别」：判定实时现算，无事件接线
        installRpc(ctx) // 浏览器半的 RPC channel
        runStartupChain(ctx)
        yield cancelRefreshRetry // 卸载后取消待触发的拉取重试
    }, `${PLUGIN_NAME}: 启动链`)
```

</details>

#### 缺口

- 真实模型能力未验证
  **影响**：补齐资料可能仍有误
  **进一步探讨**：只在无敏感测试配置核对两个模型

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 设置如何落盘，模型目录故障怎样处理？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

模型和兼容性配置形成 settings 操作，用读取到的版本提交；设置冲突时有限重试并重读，卸载后的检查会尽早退出。异步目录刷新按保鲜窗口及在途状态判断；成功替换目录，失败记录并有限重试。目录来源、实际通达及配置是否及时更新需要检查，更新目录和写设置不是同一事务。

#### 证据与依据

**依据 1 · 源码核查**：[src/fix.ts:166-209](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/fix.ts#L166-L209)

模型与路由设置计划、版本冲突。

<details>
<summary>查看原文（44行）</summary>

```text
                next[i] = patched
            }
            if (next) {
                ops.push({ op: 'set', path: ['providers', providerId, 'models'], value: next })
            }
        }
        // 路由级兼容性（与模型参数无关，故 models 缺失也要处理）；协议适用范围见 COMPAT_APIS
        // 非目标协议（如已从 completions 切到 responses）仅做残留清理（只删不加），无论开关如何。
        if (typeof api === 'string') {
            const effectiveCompat: CompatRules = COMPAT_APIS.has(api) ? compat : { disableDeveloper: false, disableStore: false }
            const plan = planProviderCompat(effectiveCompat, currentCompat)
            if (plan) {
                compatChanges++
                ops.push(plan.op === 'set'
                    ? { op: 'set', path: ['providers', providerId, 'compat'], value: plan.value }
                    : { op: 'unset', path: ['providers', providerId, 'compat'] })
            }
        }
    }
    return { ops, changes, compatChanges, excluded }
}

/** 填充与写回：读最新段 → `planFill` 出计划 → 写 `llm-pi-ai` → 返回变更模型数（不含 compat 计数，保持 RPC 契约）
 * 写回失败先告警再抛出；冲突限次重试时重读整段。刻意不走 writeback.ts 外壳（守卫与端点骨架不同形，理由见该文件头） */
export async function fix(ctx: Context, force = false): Promise<number> {
    for (let attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
        // 卸载后不再碰 settings（服务已 dispose，访问即抛 inactive context）
        if (!isFiberAlive(ctx)) return 0
        const descriptor = descriptorOf(ctx, API_NS)
        if (!descriptor) return 0
        const providers = providersOf(descriptor.user)
        if (!providers) return 0
        const cfg = getConfig()
        const plan = planFill(cfg, providers, getCatalog(), force)
        if (plan.ops.length === 0) return 0
        try {
            await queueTask(() => ctx.settings.mutate(API_NS, plan.ops, descriptor.revision))
            ctx.logger.info(`${PLUGIN_NAME}: 已变更 ${plan.changes} 个模型（补充/同步推理级别、容量字段、图片模态、清理空字段）、${plan.compatChanges} 个提供方的兼容性优化，跳过 ${plan.excluded} 个已排除提供方`)
            return plan.changes
        } catch (error) {
            if (isSettingsConflict(error) && attempt < MAX_ATTEMPTS) continue
            ctx.logger.warn(`${PLUGIN_NAME}: ${errorText(error)}`)
            // 已告警仍抛出：调用方按需处理（RPC 回传错误 / 事件侧吞掉），不静默吞错
            throw error
```

</details>

**依据 2 · 源码核查**：[src/refresh.ts:21-62](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/refresh.ts#L21-L62)

目录刷新、守卫与重试。

<details>
<summary>查看原文（42行）</summary>

```text
export function refreshIfStale(ctx: Context): void {
    const isFresh = Date.now() - lastRefreshAt < REFRESH_INTERVAL_MS
    if (refreshing || isFresh) return
    refresh(ctx)
}

function refresh(ctx: Context, retryCount = MAX_ATTEMPTS): void {
    // 单飞不变量在此兜底：并发在途的响应可能后发先至、把较旧目录覆盖回去；依赖调用方先判 refreshing 不够（新增调用点易漏判），此行不可删
    if (refreshing) return
    // 事件流守卫开启（写回在途）不启动拉取；本判定同时覆盖重试定时器触发路径
    if (isIgnoreAll()) return
    refreshing = true
    fetchLatest(ctx)
        .then((indexed) => {
            lastRefreshAt = Date.now() // 时间戳仅成功时落定：失败不封保鲜窗口
            setCatalog(indexed)
            // 结算不经 index.ts 事件入口，须在此自查守卫：写回在途期间照常填充会把刚删除的字段填回，故仅跳过填充
            if (isIgnoreAll() || !isFiberAlive(ctx)) {
                refreshing = false
                return
            }
            fix(ctx).catch((error) => {
                ctx.logger.warn(`${PLUGIN_NAME}: 填充失败：${errorText(error)}`)
            })
            refreshing = false
        })
        .catch((error) => {
            // 每次失败都记录，便于判断是一次成功还是重试后才成功
            const attempt = MAX_ATTEMPTS - retryCount + 1
            ctx.logger.warn(
                `${PLUGIN_NAME}: 拉取 models.dev 最新数据失败（第 ${attempt}/${MAX_ATTEMPTS} 次）：${errorText(error)}`,
            )
            if (--retryCount <= 0) { // 重试次数用尽则放弃，交由后续事件或重启再触发
                refreshing = false
                return
            }
            retryTimer = setTimeout(() => {
                retryTimer = undefined
                refreshing = false // 重试前复位在途守卫
                if (!isFiberAlive(ctx)) return
                refresh(ctx, retryCount)
            }, RETRY_DELAY_MS)
```

</details>

#### 缺口

- 网络请求和实际冲突均未运行
  **影响**：可能继续使用旧目录或需人工维护
  **进一步探讨**：核对固定目录及设置结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 启动备份能恢复整个配置吗？

**研究主题**：缺陷与关键质疑、效果与总成本

#### 完整回答

备份是启动时从可读提供方设置克隆到模块状态，缺失会报错。恢复只对仍存在的提供方处理模型列表，更新共存 ID、补回曾删除模型，且清理空壳；后加模型保留。整删提供方和路由兼容字段不由此模型恢复操作恢复，需独立配置副本。

#### 证据与依据

**依据 1 · 源码核查**：[src/restore.ts:14-31](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/restore.ts#L14-L31)

捕获范围与失败提示。

<details>
<summary>查看原文（18行）</summary>

```text
/** 捕获启动备份（只允许在 apply 最顶部调一次——晚于写回的补捕会把填充过的内容当原值恢复，比没有更危险；
 * 取不到仅告警，该次运行恢复时显式报错；重复 apply 不覆盖首启动备份） */
export function captureBackup(ctx: Context): void {
    if (backup !== undefined) return
    try {
        const apiDescriptor = descriptorOf(ctx, API_NS)
        const providers = providersOf(apiDescriptor?.user)
        if (!providers) {
            ctx.logger.warn(`${PLUGIN_NAME}: 未能捕获启动时备份（${API_NS} 不可读或无 providers 段），本次运行「恢复备份」不可用`)
            return
        }
        backup = structuredClone(providers)
        ctx.logger.info(`${PLUGIN_NAME}: 已捕获启动时备份（${Object.keys(backup).length} 个提供方）`)
    } catch (error) {
        ctx.logger.warn(`${PLUGIN_NAME}: 捕获启动时配置备份失败（恢复功能不可用）：${errorText(error)}`)
        backup = undefined
    }
}
```

</details>

**依据 2 · 源码核查**：[src/restore.ts:35-81](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/restore.ts#L35-L81)

按提供方、模型和目标范围构建恢复。

<details>
<summary>查看原文（47行）</summary>

```text
export function planRestore(
    backupProviders: Record<string, unknown> | undefined,
    currentProviders: Record<string, unknown>,
): { modelOps: SettingsPathOp[]; changed: number } {
    const modelOps: SettingsPathOp[] = []
    let changed = 0
    if (!isPlainObject(backupProviders)) return { modelOps, changed }
    for (const [providerId, backupProvider] of Object.entries(backupProviders)) {
        if (!isPlainObject(backupProvider)) continue
        const currentProvider = currentProviders[providerId]
        if (!isPlainObject(currentProvider)) continue
        const backupModels = backupProvider.models
        if (!Array.isArray(backupModels)) continue
        // 当前 models 键缺失/null＝删光按空数组处理（可全部复活）；其他非数组值（损坏）跳过，与备份侧同口径
        const rawCurrentModels = currentProvider.models
        if (rawCurrentModels !== undefined && rawCurrentModels !== null && !Array.isArray(rawCurrentModels)) continue
        const currentModels: Record<string, unknown>[] = Array.isArray(rawCurrentModels) ? rawCurrentModels : []
        const backupById = new Map<string, Record<string, unknown>>()
        for (const m of backupModels) {
            if (isPlainObject(m) && m.id !== undefined && m.id !== null) backupById.set(String(m.id), m)
        }
        const restored = currentModels.map((m) => {
            if (!isPlainObject(m) || m.id === undefined || m.id === null) return m
            const hit = backupById.get(String(m.id))
            // 恢复值过空壳清理（空壳留着等于把脏值写回去）；清理后与当前值相同视为「无可恢复」
            return hit === undefined ? m : stripEmptyFields(structuredClone(hit))
        })
        // 复活备份有而当前没有的 model（按 backupById 原序追加末尾，与回退共用同一份备份值）
        const presentIds = new Set<string>()
        for (const m of restored) {
            if (isPlainObject(m) && m.id !== undefined && m.id !== null) presentIds.add(String(m.id))
        }
        for (const [id, hit] of backupById) {
            if (presentIds.has(id)) continue
            presentIds.add(id)
            restored.push(stripEmptyFields(structuredClone(hit)))
        }
        let touched = 0
        for (let i = 0; i < currentModels.length; i++) {
            if (!deepEqualJson(currentModels[i], restored[i])) touched++
        }
        const revived = restored.length - currentModels.length
        if (touched === 0 && revived === 0) continue
        modelOps.push({ op: 'set', path: ['providers', providerId, 'models'], value: restored })
        changed += touched + revived
    }
    return { modelOps, changed }
```

</details>

**依据 3 · 源码核查**：[src/restore.ts:85-97](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/restore.ts#L85-L97)

缺备份时显式失败。

<details>
<summary>查看原文（13行）</summary>

```text
export async function restoreModels(ctx: Context): Promise<number> {
    // 备份缺失必须显式失败：回 0 会被显示成「已恢复 0 个模型」，与「确无可恢复」无法区分
    if (backup === undefined) throw new Error(`${PLUGIN_NAME}: 启动时未捕获到备份，本次运行无法恢复`)
    const { changed } = await guardedWritebackApi(ctx, {
        label: '恢复备份',
        unreadableProviders: () => {
            throw new Error(`${PLUGIN_NAME}: 当前 ${API_NS} 无 providers 段，无法恢复`)
        },
        plan: ({ providers }) => planRestore(backup, providers),
        noChange: '恢复备份：无可恢复的模型',
        done: ({ changed }) => `已恢复备份中的 ${changed} 个模型`,
    })
    return changed
```

</details>

#### 缺口

- 退出是否伴随异步落盘未知
  **影响**：配置可能仍需逐层确认
  **进一步探讨**：在隔离 profile 用两个静态清单复核

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较自动补齐与手工维护？

**研究主题**：采用判断、新假设与验证

#### 完整回答

用同一份无敏感测试配置列出两条正式文档可核对的模型。记录每个手工及自动新增字段的正确率、修正次数、准备与恢复耗时。确认额外自调工具在宿主服务齐且开关开启时才注册，避免用它变化误判单纯补齐。若设置范围或恢复不清就使用原设置。

#### 证据与依据

**依据 1 · 源码核查**：[src/self-tune.ts:125-170](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/self-tune.ts#L125-L170)

独立可选工具与配置开关。

<details>
<summary>查看原文（46行）</summary>

```text
export function installSelfTune(ctx: Context): void {
    ctx.inject(['tools', 'systemPrompt', 'sessionController', 'sessionProjections'], (child) => {
        const tools = (child.get as (name: string) => HostToolsService)('tools')
        const systemPrompt = (child.get as (name: string) => HostSystemPromptService)('systemPrompt')
        const sessionController = (child.get as (name: string) => HostSessionController)('sessionController')
        const projections = (child.get as (name: string) => HostSessionProjections)('sessionProjections')
        const toolDisposers: (() => void)[] = []
        let toolsLoaded = false

        /** 卸载两枚工具（重复调用安全：disposer 幂等） */
        function unloadTools(): void {
            for (const dispose of toolDisposers.splice(0)) dispose()
            toolsLoaded = false
        }

        /** 装载两枚工具（已加载则幂等跳过）；注册中途抛错（如同名工具冲突）时回滚已注册部分 */
        function load(): void {
            if (toolsLoaded) return
            try {
                toolDisposers.push(tools.register(queryTool(ctx, projections)))
                toolDisposers.push(tools.register(setTool(sessionController, projections)))
                toolsLoaded = true
            } catch (error) {
                unloadTools()
                ctx.logger.warn(`${PLUGIN_NAME}: 档位自调工具注入失败，功能未启用：${errorText(error)}`)
            }
        }

        child.effect(function* () {
            yield unloadTools
            try {
                yield systemPrompt.section({
                    name: 'model-fix:effort-tuning',
                    order: 3200,
                    text: () => getConfig().userExperience.selfTune ? EFFORT_PROMPT : '',
                })
            } catch (error) {
                ctx.logger.warn(`${PLUGIN_NAME}: 档位自调提示词段注册失败：${errorText(error)}`)
            }
            if (getConfig().userExperience.selfTune) load()
            child.on('settings/document-updated', (ns: string) => {
                if (ns === PLUGIN_NS) {
                    if (getConfig().userExperience.selfTune) load()
                    else unloadTools()
                }
            })
```

</details>

**依据 2 · 源码核查**：[src/fix.ts:188-209](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/fix.ts#L188-L209)

自动计划和写回。

<details>
<summary>查看原文（22行）</summary>

```text
/** 填充与写回：读最新段 → `planFill` 出计划 → 写 `llm-pi-ai` → 返回变更模型数（不含 compat 计数，保持 RPC 契约）
 * 写回失败先告警再抛出；冲突限次重试时重读整段。刻意不走 writeback.ts 外壳（守卫与端点骨架不同形，理由见该文件头） */
export async function fix(ctx: Context, force = false): Promise<number> {
    for (let attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
        // 卸载后不再碰 settings（服务已 dispose，访问即抛 inactive context）
        if (!isFiberAlive(ctx)) return 0
        const descriptor = descriptorOf(ctx, API_NS)
        if (!descriptor) return 0
        const providers = providersOf(descriptor.user)
        if (!providers) return 0
        const cfg = getConfig()
        const plan = planFill(cfg, providers, getCatalog(), force)
        if (plan.ops.length === 0) return 0
        try {
            await queueTask(() => ctx.settings.mutate(API_NS, plan.ops, descriptor.revision))
            ctx.logger.info(`${PLUGIN_NAME}: 已变更 ${plan.changes} 个模型（补充/同步推理级别、容量字段、图片模态、清理空字段）、${plan.compatChanges} 个提供方的兼容性优化，跳过 ${plan.excluded} 个已排除提供方`)
            return plan.changes
        } catch (error) {
            if (isSettingsConflict(error) && attempt < MAX_ATTEMPTS) continue
            ctx.logger.warn(`${PLUGIN_NAME}: ${errorText(error)}`)
            // 已告警仍抛出：调用方按需处理（RPC 回传错误 / 事件侧吞掉），不静默吞错
            throw error
```

</details>

**依据 3 · 源码核查**：[src/restore.ts:85-97](https://github.com/TikaFlow/dsh-model-fix/blob/7a76923ffd2ecb4a29d564201b24328d37ef854b/src/restore.ts#L85-L97)

模型恢复入口。

<details>
<summary>查看原文（13行）</summary>

```text
export async function restoreModels(ctx: Context): Promise<number> {
    // 备份缺失必须显式失败：回 0 会被显示成「已恢复 0 个模型」，与「确无可恢复」无法区分
    if (backup === undefined) throw new Error(`${PLUGIN_NAME}: 启动时未捕获到备份，本次运行无法恢复`)
    const { changed } = await guardedWritebackApi(ctx, {
        label: '恢复备份',
        unreadableProviders: () => {
            throw new Error(`${PLUGIN_NAME}: 当前 ${API_NS} 无 providers 段，无法恢复`)
        },
        plan: ({ providers }) => planRestore(backup, providers),
        noChange: '恢复备份：无可恢复的模型',
        done: ({ changed }) => `已恢复备份中的 ${changed} 个模型`,
    })
    return changed
```

</details>

#### 缺口

- 受控宿主效果未实测
  **影响**：目前只观察
  **进一步探讨**：对照更新前后字段并验证独立恢复

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
