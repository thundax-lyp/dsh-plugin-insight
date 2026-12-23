# DSH Plugin Manager

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[e7174d9](https://github.com/zhu1090093659/dsh-web/tree/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager)

<!-- BEGIN META -->
[![GitHub ★ 10,876](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C876&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 44,791](https://img.shields.io/static/v1?label=npm+30d&message=44%2C791&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager)
<!-- END META -->

> **功能**：在 DSH 插件页检查安装版本和注册表版本，并提示宿主兼容条件。

> **亮点**：将配置内版本与注册表清单集中比较，减少逐个切换页面的操作。[Q01](#research-q01)

> **主要限制**：查不到清单与版本相同都可能不出现在结果里，空列表不能证明全量一致。[Q01](#research-q01)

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
  - [Q01 · 无更新是否可信？](#detail-section-11)
  - [Q02 · 兼容与加载状态如何区分？](#detail-section-12)
  - [Q03 · 如何避免错误配置？](#detail-section-13)
  - [Q04 · 怎样检验漏检？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理多份配置时，需要查清哪些依赖有版本差异。[Q01](#research-q01)

逐包查看注册表较慢，但能直接识别获取失败。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 版本检查 | 盘点依赖 | 受来源与网络影响 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH ≥0.3.0-rc.4 | 清单要求 | 挂载 | 兼容未证 |
| 可读配置与注册表 | 检查所需 | 取清单 | 可能漏项 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者核对隔离配置 | 确认装包名单 |
| 检查 | 打开详情页 | 逐项对照来源 |
| 退出 | 发现缺口回手工检查 | 不直接更新 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 配置副本 | 核对版本 | 工时未知 |
| 持续使用 | 网络请求 | 查漏项 | 流量未知 |
| 失败恢复 | 重查请求 | 逐包核实 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 比较 | 提示版本差异 | 清单完整性 |
| 升级 | 提示重启 | 实际生效 |

> **思考**：查不到清单与版本相同都可能不出现在结果里，空列表不能证明全量一致。[Q01](#research-q01)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将配置内版本与注册表清单集中比较，减少逐个切换页面的操作。[Q01](#research-q01)

锁外取清单，锁内重新读取配置，分开处理远端等待与本地写入。

<a id="detail-section-5"></a>

### 1.4 主要限制

查不到清单与版本相同都可能不出现在结果里，空列表不能证明全量一致。[Q01](#research-q01)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在副本盘点，若清单缺失改为逐包复核。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核实网关和页面分支，未验证实际升级。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin-manager/cordis.patch.yml、packages/dsh-plugin-manager/src/client/index.ts、packages/dsh-plugin-manager/src/host/routes.ts、packages/dsh-plugin-manager/src/client/BuiltinPlugins.tsx、packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx、packages/dsh-plugin-manager/src/core/updates.ts、packages/dsh-plugin-manager/package.json、packages/dsh-plugin-manager/src/index.ts、packages/dsh-plugin-manager/src/host/gateway.ts 及固定范围 inventory；组件：packages/dsh-plugin-manager。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：没有查询真实注册表或执行更新。
- 下一步：以混合来源清单测试空结果解释。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.33（[固定提交 e7174d9](https://github.com/zhu1090093659/dsh-web/tree/e7174d92105a0264ea4c9389a6d870cf7aa93b61)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把缺失与排除分开计数，检验是否减少漏判。[Q04](#research-q04)

以混合来源清单测试空结果解释。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 377 | — | — | 13572 |
| .tsx | source | 4 | 1447 | 1295 | 38 | — |
| .ts | source | 25 | 5045 | 4402 | 246 | — |
| .ts | test | 32 | 8233 | 6359 | 837 | — |
| .tsx | test | 5 | 2052 | 1465 | 258 | — |

</details>

**活跃度**

[![近30天新建 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断能否在 DSH 原生页面准确辨别需要更新的插件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 无更新是否可信？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

管理多个 profile 的人员可在原生详情页查看插件版本差异，免去逐个打开注册表查包名。网关按当前配置快照收集直接注册表依赖和迁移目标，并发上限为六。读取失败会被转换为缺少清单。普通依赖缺清单、版本相同或来源不匹配都会跳过；版本不等也不自动表示远端更新。因此空列表不能作为全量已更新的凭据，合格盘点要保留已装项、来源和未确认项。内置插件和 Agent 预设通过独立页签注册。预设行显示模块状态和损坏原因，这些信息不能用更新列表代替。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/cordis.patch.yml:4-5](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/cordis.patch.yml#L4-L5)

装配入口。

```text
    - id: ui-plugin-manager-update-check
      name: '@linxin666/dsh-client-ui-plugin-manager'
```

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/client/index.ts:360-401](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/client/index.ts#L360-L401)

详情视图。

<details>
<summary>查看原文（42行）</summary>

```text
  ctx.slots.inject('plugins.tab', () => {
    try {
      return ctx.slots.register({
        name: 'plugins.tab',
        id: 'builtin-plugins',
        order: 20,
        label: () => ctx.locale.bind(NS)('builtinGroup'),
        locale: NS,
        inject: () => ({ resolveText: (text: DisplayText) => ctx.locale.resolveText(text) }),
      }, BuiltinPluginsTab)
    } catch (error) {
      console.warn('plugin-manager: registering the built-in plugins tab failed', error)
      return () => {}
    }
  })

  ctx.slots.inject('plugins.tab', () => {
    try {
      return ctx.slots.register({
        name: 'plugins.tab',
        id: 'agent-presets',
        order: 30,
        label: () => ctx.locale.bind(NS)('presetGroup'),
        locale: NS,
        inject: () => ({ resolveText: (text: DisplayText) => ctx.locale.resolveText(text) }),
      }, AgentPresetsTab)
    } catch (error) {
      console.warn('plugin-manager: registering the agent presets tab failed', error)
      return () => {}
    }
  })

  // The official page declares this slot at runtime; inject waits for that declaration.
  ctx.slots.inject('plugins.detail.section', () => {
    try {
      return ctx.slots.register({
        name: 'plugins.detail.section',
        id: 'family-update-check',
        order: 30,
        locale: NS,
        inject: () => face,
      }, PluginUpdatePatch)
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:63-63](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/routes.ts#L63-L63)

并发上限。

```text
const REGISTRY_FETCH_CONCURRENCY = 6
```

**依据 4 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:78-89](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/routes.ts#L78-L89)

失败转为空值。

<details>
<summary>查看原文（12行）</summary>

```text
  let cursor = 0
  const workers = Array.from({ length: Math.min(REGISTRY_FETCH_CONCURRENCY, unique.length) }, async () => {
    while (cursor < unique.length) {
      const current = unique[cursor]
      cursor += 1
      if (current === undefined) break
      const manifest = await fetchManifest(current).catch(() => undefined)
      results.set(current, manifest)
    }
  })
  await Promise.all(workers)
  return results
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:540-549](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/routes.ts#L540-L549)

来源筛选。

<details>
<summary>查看原文（10行）</summary>

```text
    const patchText = await readPatchText(facts.patchPath)
    const snapshot = await snapshotGateway(facts, patchText)
    const prefetchNames: string[] = []
    for (const plugin of snapshot.plugins) {
      const migration = legacyMigrationFor(plugin.id)
      if (migration !== undefined) prefetchNames.push(migration.to)
      else if (plugin.source.kind === 'npm' && isDirectRegistrySpec(plugin.source.spec)) prefetchNames.push(plugin.id)
    }
    const manifests = await prefetchManifests(prefetchNames, fetchManifest)
    const updates: Array<{ id: string; current: string; latest: string; kind?: 'update' | 'migrate'; target?: string; targetVersion?: string; requiresDsh?: string; compatible?: boolean; hostVersion?: string }> = []
```

</details>

**依据 6 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:584-598](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/routes.ts#L584-L598)

清单比较与输出。

<details>
<summary>查看原文（15行）</summary>

```text
      if (plugin.source.kind !== 'npm' || !isDirectRegistrySpec(plugin.source.spec)) continue
      const manifest = manifests.get(plugin.id)
      if (manifest === undefined || manifest.version === plugin.version) continue
      const update: { id: string; current: string; latest: string; requiresDsh?: string; compatible?: boolean; hostVersion?: string } =
        { id: plugin.id, current: plugin.version, latest: manifest.version }
      const requiresDsh = dshRequirementOf(manifest)
      if (requiresDsh !== undefined) {
        update.requiresDsh = requiresDsh
        const verdict = await compatibleVerdict(requiresDsh)
        update.compatible = verdict.compatible
        if (verdict.hostVersion !== undefined) update.hostVersion = verdict.hostVersion
      }
      updates.push(update)
    }
    writeJson(res, 200, { updates })
```

</details>

**依据 7 · 源码核查**：[packages/dsh-plugin-manager/src/client/BuiltinPlugins.tsx:652-669](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/client/BuiltinPlugins.tsx#L652-L669)

预设行状态与异常提示

<details>
<summary>查看原文（18行）</summary>

```text
                    return (
                      <li
                        key={row.entryId ?? `${selectedPreset.id}:${String(index)}`}
                        className={css.presetRow}
                        data-dsh-part="preset-row"
                        data-preset-state={presetRowState(row)}
                      >
                        <span className={css.presetRowMain}>
                          <span className={css.presetRowName}>{title}</span>
                          {details.length > 0 && <span className={css.presetRowModule}>{details.join(' · ')}</span>}
                        </span>
                        <span className={css.presetRowState}>{presetRowText(row, t)}</span>
                      </li>
                    )
                  })}
                </ul>
              ) : (
                <p className={css.presetBroken} role="alert">{t('presetBroken', { reason: selectedPreset.broken })}</p>
```

</details>

#### 缺口

- 真实注册表失查比例未知。
  **影响**：不能估计覆盖率。
  **进一步探讨**：对照脱敏清单和既有请求记录区分未查与相同版本。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 兼容与加载状态如何区分？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

发布清单声明 DSH 条件时网关附带兼容判断。客户端只有明确 false 才分成低于最低要求或无法核实，未带标记时可处于开放状态。批量过滤也接受没有否定标记的项。更新路径先在锁外获取清单，再在锁内重读配置，减少等待，但不能代替最终运行验证。操作返回后页面单独处理重启提示，下载落地与宿主加载是两次判断。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx:79-85](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx#L79-L85)

开放与未核实判定。

```text
// Only a blocked row with hostVersion was compared; an absent hostVersion means unverified.
export type DshGate = 'open' | 'below-minimum' | 'unverified'

export function dshGateOf(item: Pick<PluginUpdateItem, 'compatible' | 'hostVersion'> | undefined): DshGate {
  if (item?.compatible !== false) return 'open'
  return item.hostVersion === undefined ? 'unverified' : 'below-minimum'
}
```

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/core/updates.ts:41-46](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/core/updates.ts#L41-L46)

批量过滤条件。

```text
export function isUpdateApplicable(item: PluginUpdateItem): boolean {
  return item.compatible !== false
}

export function applicableUpdates(items: readonly PluginUpdateItem[]): PluginUpdateItem[] {
  return thirdPartyUpdates(items).filter(isUpdateApplicable)
```

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:383-399](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/routes.ts#L383-L399)

锁前预取和锁内重读。

<details>
<summary>查看原文（17行）</summary>

```text
    // Prefetch registry manifests outside the mutation lock with bounded concurrency.
    const preSnapshot = await snapshotGateway(facts, await readPatchText(facts.patchPath))
    const prefetchNames: string[] = []
    for (const target of targets) {
      const row = preSnapshot.plugins.find(plugin => plugin.id === target)
      if (row === undefined) continue
      const migration = legacyMigrationFor(target)
      if (migration !== undefined) {
        prefetchNames.push(migration.to)
      } else if (row.source.kind === 'npm' && isDirectRegistrySpec(row.source.spec)) {
        prefetchNames.push(target)
      }
    }
    const manifests = await prefetchManifests(prefetchNames, fetchManifest)
    const entries = await gateway.withMutationLock(async () => {
      const snapshot = await snapshotGateway(facts, await readPatchText(facts.patchPath))
      const plan: GatewayUpdateEntry[] = []
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx:208-224](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx#L208-L224)

完成、重启和错误状态。

<details>
<summary>查看原文（17行）</summary>

```text
  const onUpdate = (): void => {
    if (busyRef.current || found === undefined || ignored) return
    busyRef.current = true
    setBusy('update')
    setError(undefined)
    void update(found.id).then(result => {
      setFound(undefined)
      setChecked(false)
      setDirty(true)
      // A landed version not yet loaded is a restart fact, not an update failure.
      setRestartRequired(result.restartRequired.length > 0 ? result.plugin.version : undefined)
    }).catch(reason => {
      setError(t('failed', { reason: messageOf(reason) }))
    }).finally(() => {
      busyRef.current = false
      setBusy(undefined)
    })
```

</details>

#### 缺口

- 未核对实际加载后的版本。
  **影响**：不能据页面状态宣布升级成功。
  **进一步探讨**：在测试配置分别记录清单版本、重启提示和实际加载版本。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何避免错误配置？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

建议只用隔离配置做只读检查。宿主无法解析目标配置或目录不存在时不装配网关。通道检测等待 CLI 输出有单独时限，非零退出会返回否定，不能据此断言官方通道永久缺失。管理员需核对宿主版本、网络和目标 profile，按一次可解释的版本清单分别计请求量与排障时间。遇到覆盖缺口回到逐包核对，退出清理路由不代表撤销已经发生的升级。最低宿主为 0.3.0-rc.4。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/package.json:23-28](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/package.json#L23-L28)

最低宿主。

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.3.0-rc.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
```

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/index.ts:30-42](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/index.ts#L30-L42)

目标配置。

<details>
<summary>查看原文（13行）</summary>

```text
function applyImpl(ctx: Context): void {
  // Gateway mode needs a resolved boot profile; otherwise the browser uses official channels.
  let facts
  const launched = launchedProfile(ctx)
  try {
    facts = resolveProfile(process.argv, process.env, launched)
  } catch (error) {
    console.error('[plugin-manager]', error instanceof Error ? error.message : String(error))
    return
  }
  if (!profileExists(facts.profileDir)) return

  const gateway = new CliGateway(facts, process.env, { nativeManager: () => officialManager(ctx) })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:17-19](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/gateway.ts#L17-L19)

检测等待时间。

```text
const ADD_TIMEOUT_MS = 6 * 60_000
const REMOVE_TIMEOUT_MS = 2 * 60_000
const DETECT_CHANNELS_TIMEOUT_MS = 30_000
```

**依据 4 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:430-438](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/gateway.ts#L430-L438)

通道检测。

```text
): Promise<boolean> {
  const output = createOutputCapture(MAX_DUMP_CONFIG_BYTES)
  const child = spawnImpl(binary, ['--profile', profileName, '--dump-config'], env)
  child.stdout?.on('data', (chunk: Buffer) => { capture(chunk, output) })
  child.stderr?.on('data', (chunk: Buffer) => { capture(chunk, output) })
  const code = await awaitCliExit(child, output, DETECT_CHANNELS_TIMEOUT_MS)
  if (code !== 0) return false
  return OFFICIAL_INSTALLER_PATTERN.test(output.read())
}
```

**依据 5 · 源码核查**：[packages/dsh-plugin-manager/src/index.ts:47-53](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/index.ts#L47-L53)

路由释放。

```text
  ctx.effect(() => {
    const disposers = makeGatewayRoutes({ facts, gateway, cliAvailable, installAnchor })
      .map(route => ctx.webServer.register(route))
    return () => {
      for (const dispose of disposers) dispose()
    }
  }, 'plugin-manager: gateway routes')
```

#### 缺口

- 网络与 CLI 失败下的耗时未知。
  **影响**：不建议直接批量写入。
  **进一步探讨**：统计小型测试配置检查时长与手工复核数量。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检验漏检？

**研究主题**：新假设与验证

#### 完整回答

若把查到、未查和无需比较的数量随清单显示，维护者可能更少误读空结果。仅显示失败总数又可能掩盖不同来源的正常排除。对照已知包清单，分别统计误报全部最新次数与复核分钟数。若误报不降，继续人工逐包检查。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:84-85](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/routes.ts#L84-L85)

读取失败状态。

```text
      const manifest = await fetchManifest(current).catch(() => undefined)
      results.set(current, manifest)
```

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:584-586](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-plugin-manager/src/host/routes.ts#L584-L586)

过滤原因不同。

```text
      if (plugin.source.kind !== 'npm' || !isDirectRegistrySpec(plugin.source.spec)) continue
      const manifest = manifests.get(plugin.id)
      if (manifest === undefined || manifest.version === plugin.version) continue
```

#### 缺口

- 提示对用户判断的影响未知。
  **影响**：尚不能视为已有能力。
  **进一步探讨**：用相同版本、失查和混合来源三种清单比较误判，若错误不降则放弃。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
