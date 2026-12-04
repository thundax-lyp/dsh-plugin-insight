# dsh-harmony

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[15b96ed](https://github.com/memorax-ai/dsh-harmony/tree/15b96edfda79788f4fc4a519c92400d380a8e1de)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/memorax-ai/dsh-harmony) [![npm 30d 2,811](https://img.shields.io/static/v1?label=npm+30d&message=2%2C811&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harmony) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harmony)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供运行时插件补丁协调、排序、配置和诊断，并可记录会话所绑定的补丁配置。

> **亮点**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，Harmony 把源码匹配、运行代次、宿主重装与客户端重建接进同一操作链，并保留单项失败与候选恢复信息。

> **主要限制**：[Q03](#research-q03) 和 [Q04](#research-q04) 显示，配置已提交仍可能伴随局部变换失败。会话补丁记录用于比较差异，不能独立证明旧会话按原条件运行。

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
  - [Q01 · 谁需要为本地补丁引入协调层？](#detail-section-11)
  - [Q02 · Provider 声明如何作用到目标，哪些检查能识别版本或匹配异常？](#detail-section-12)
  - [Q03 · 在线调序失败后可恢复哪些状态？](#detail-section-13)
  - [Q04 · 已有会话是否会复用原补丁，部署和失败恢复要承担什么？](#detail-section-14)
  - [Q05 · 怎样限制试用，并设计可证伪的状态收据？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要协调多个自有 DSH 插件补丁的维护者可以在一个受控 Profile 查看目标、顺序和配置变化。[Q01](#research-q01)

存在公开扩展点时优先使用 Cordis 原生入口；只有一个固定改动时，维护明确版本的 fork 可能更容易复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目标检查与排序 | 确认自有补丁匹配和相互顺序 | 对明确目标包，语义受宿主版本约束 |
| 配置启停及恢复 | 管理候选代次、刷新目标宿主和客户端入口 | 回滚可能失败，需独立验证界面 |
| 会话配置核对 | 查看绑定补丁的内容、版本与次序差异 | 需曾登记会话，不能代替旧行为重载 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 Node.js、DSH 与 Cordis | 是 | 提供启动包装、模块 hooks 和服务 | 核对固定版本与宿主入口 |
| 自有可信 Provider 与目标源码 | 应用特定改动时 | 验证补丁声明和目标选择器 | 禁用该改动，保留原宿主 |
| Web 客户端模块 | 操作 Web 设置时 | 更新配置并查看结果 | 从已有受控入口检查，并核实作用域 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 固定 | 维护者在可丢弃 Profile 固定版本和单个 UI 目标 | 原宿主操作有记录 |
| 试用 | 变更一项自有补丁并检查状态和界面 | 功能与匹配信息同时符合预期 |
| 回退 | 禁用补丁、恢复旧 Profile 并重开测试会话 | 实际界面和原工作流恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 开发机、模块及可丢弃配置 | 准备版本、目标和撤回条件 | 未测预检时延 |
| 持续 | 检查缓存和转换占用主机资源 | 每次升级复核目标和条件 | 未测 worker 的收益 |
| 失败恢复 | 可能重载或重启宿主 | 核对客户端、宿主与旧会话 | 任意外部副作用不由事务回收 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 调序和状态跟踪 | Provider 与 Patch 顺序、匹配状态、配置差异可观察 | 一般任务能减少多少维护时间 |
| 候选恢复 | 注册失败和重载异常有恢复分支 | 复杂生产环境下的端到端回滚一致性 |
| 会话配置比较 | 记录 Provider 版本、内容和顺序 | 旧状态能否在新配置严格重放 |

> **思考**：[Q03](#research-q03) 和 [Q04](#research-q04) 显示，配置已提交仍可能伴随局部变换失败。会话补丁记录用于比较差异，不能独立证明旧会话按原条件运行。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，Harmony 把源码匹配、运行代次、宿主重装与客户端重建接进同一操作链，并保留单项失败与候选恢复信息。

候选代次记录了源和配置，变换局部快照与宿主 reload 的恢复分别实现；多补丁冲突因此有可定位的状态层。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 和 [Q04](#research-q04) 显示，配置已提交仍可能伴随局部变换失败。会话补丁记录用于比较差异，不能独立证明旧会话按原条件运行。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用可丢弃的 Profile 和无副作用界面目标先查匹配状态再看实际效果。无法恢复原配置时，回到公开扩展点或固定分支。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持配置协调、局部状态记录和候选恢复路径；实际业务回滚、会话重放和代码信任边界仍需核对。

- 已检查：作者 README、包清单、源码路径 package.json、harmony.patch.yml、src/index.ts、src/launcher.ts、README.zh-CN.md、src/runtime.ts、src/hooks.ts、src/transform.ts、src/plugin.ts、src/session-profile.ts、src/builtins/session-profile.patch.cts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：本轮仅固定源码和包接线；未执行宿主、补丁或第三方依赖，也未验证出站和外部副作用。
- 下一步：给独立 UI 目标布置正常、选择器不匹配和重建失败三种受控条件，对照原界面、工作配置和客户端代次。

**分析版本**

- **仓库**：[memorax-ai/dsh-harmony](https://github.com/memorax-ai/dsh-harmony)
- **版本号**：0.8.19（[固定提交 15b96ed](https://github.com/memorax-ai/dsh-harmony/tree/15b96edfda79788f4fc4a519c92400d380a8e1de)）
- **版本日期**：2026-10-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出采集实际入口和客户端的应用收据，通过本地无副作用改动验证是否能减少状态误报。

给独立 UI 目标布置正常、选择器不匹配和重建失败三种受控条件，对照原界面、工作配置和客户端代次。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1478 | — | — | 13892 |
| .cjs | example | 10 | 66 | 63 | 0 | — |
| .ts | source | 29 | 11967 | 11271 | 38 | — |
| .ts | example | 1 | 15 | 13 | 0 | — |
| .cts | example | 2 | 22 | 21 | 0 | — |
| .mts | source | 2 | 371 | 349 | 2 | — |
| .cts | source | 9 | 677 | 620 | 2 | — |
| .ts | test | 11 | 1936 | 1830 | 10 | — |
| .js | example | 3 | 11 | 10 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/memorax-ai/dsh-harmony/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/memorax-ai/dsh-harmony/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/memorax-ai/dsh-harmony/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护多个 DSH 扩展的开发者，能否用 Harmony 把相互有依赖的本地补丁放进可追踪的加载与恢复流程？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁需要为本地补丁引入协调层？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已经维护自有 DSH Profile 和几个自有扩展的开发者，可能需要在上游没有公开钩子的指定界面修改一个渲染行为，随后在同一环境叠加第二项修改。一次合格的工作是记录目标插件版本、改动标识和顺序，核对实际显示，停用一项后复现另一项并能回到原配置。普通 Cordis 插件若有公开组件或服务入口，可直接注册扩展而避开目标源码变换。改上游本身或者维护一个只含单项修改的 fork 也能完成任务，在固定版本下甚至更容易审阅。
 
该包的额外价值在有多个已信任、自行维护的补丁必须同处一个 Profile 时出现。固定启动包装先安装 hooks，再发现组合配置中的候选补丁并做前置核查，随后运行具体的 DSH 入口。同一产品已有普通 Compose 层；Harmony 增加目标代码或运行时定义层的组织、顺序与观察。它并不代替上游发布，也没有材料说明目前有多少人反复付出维护成本。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:44-81](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/package.json#L44-L81)

根包绑定宿主补丁、内置 Provider 支持和 Web 设置。

<details>
<summary>查看原文（38行）</summary>

```text
  "dsh": {
    "plugin": {
      "schemaVersion": 1,
      "displayName": {
        "zh-CN": "Harmony",
        "en": "Harmony"
      },
      "summary": {
        "zh-CN": "一个用于在运行时修补、替换和装饰 DeepSeek Harness 插件的库。",
        "en": "A library for patching, replacing and decorating DeepSeek Harness plugins during runtime"
      },
      "category": "plugin-development",
      "compatibility": {
        "integrates": {
          "@deepseek-ai/dsh-client-ui-renderer": "^0.1.1-rc.2 || 0.2.0-rc.2 || >=0.2.1-alpha.2 <0.3.0-0"
        }
      }
    },
    "bundle": {
      "patch": "./harmony.patch.yml"
    },
    "harmony": {
      "patches": [
        "./lib/builtins/client-load-plan.patch.cjs",
        "./lib/builtins/cordis-service-index.patch.cjs",
        "./lib/builtins/settings.patch.cjs",
        "./lib/builtins/session-profile.patch.cjs"
      ]
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-settings-general",
        "@deepseek-ai/dsh-client-ui-settings-plugins"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[src/launcher.ts:50-80](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/launcher.ts#L50-L80)

DSH 组合入口被包装，读取目标 Profile 后执行补丁目标预检。

<details>
<summary>查看原文（31行）</summary>

```text
export async function launchDsh(args: string[], profile: string | undefined, profileDir: string | undefined): Promise<void> {
  const isPluginCommand = args[0] === 'plugin'
  const isDefaultDump = args.includes('--dump-default-config')
  const overlay = join(dirname(dirname(fileURLToPath(import.meta.url))), 'harmony.patch.yml')
  const hasHarmonyBundle = profileDir !== undefined && existsSync(join(profileDir, 'package.json'))
    && (JSON.parse(readFileSync(join(profileDir, 'package.json'), 'utf8')) as {
      dsh?: { profile?: { bundles?: string[] } }
    }).dsh?.profile?.bundles?.includes('dsh-harmony') === true
  const injectHarmony = !isPluginCommand && !isDefaultDump && profile !== undefined && !hasHarmonyBundle

  installModuleHooks()
  installFileTransforms()
  Object.assign(globalThis, {
    __dshHarmonyResolvePackageManifest: resolveProfilePackageManifest,
    __dshHarmonyClientDependencies: plannedClientDependencies,
  })

  if (!isPluginCommand && profileDir !== undefined && !existsSync(join(profileDir, 'package.json'))
    && profile !== undefined) {
    initShippedProfile(profileDir, profile)
  }

  let requiredProviderPatches: string[] = []
  if (!isPluginCommand && profileDir !== undefined && existsSync(join(profileDir, 'package.json'))) {
    const measure = process.env.DSH_HARMONY_PERF === '1' || loadPerformanceChannel.hasSubscribers
    const started = measure ? process.hrtime.bigint() : undefined
    const activation = configuredProfileActivation(profile!, profileDir, launcherPatchFiles(args), !isDefaultDump)
    requiredProviderPatches = activation.patches
    discoverProfile(profileDir, injectHarmony, activation.candidates)
    const transformed = measure ? process.hrtime.bigint() : undefined
    const inspections = await inspectPatchTargetsAsync()
```

</details>

**依据 3 · 源码核查**：[src/launcher.ts:93-105](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/launcher.ts#L93-L105)

最后仍运行所选 DSH 入口。

<details>
<summary>查看原文（13行）</summary>

```text
  const harmonyPatches = [
    ...requiredProviderPatches,
    ...(injectHarmony ? [overlay] : []),
  ]
  if (harmonyPatches.length > 0) {
    const index = args[0] === 'web' ? 3 : 2
    process.argv.splice(index, 0, ...harmonyPatches.flatMap(patch => ['--patch', patch]))
  }

  const entry = await import(pathToFileURL(dshEntry).href)
  // Older DSH entries execute on import; newer entries expose an explicit CLI.
  if (typeof entry.runCli === 'function') await entry.runCli()
}
```

</details>

**依据 4 · 作者声明**：[README.zh-CN.md:117-127](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/README.zh-CN.md#L117-L127)

作者描述顺序冲突与 Provider、Patch 单位。

<details>
<summary>查看原文（11行）</summary>

```text
在 TUI 中按 `Tab` 可切换 Provider 和 Patch 视图。Patch 视图支持单项及整组启停、Patch 排序、自动排序、运行状态和简要检查；profile 大于终端窗口时，两个视图都会保持选中项可见。

健康状态或顺序约束失败时，`status`、`patch-order show` 和 `provider-order show` 都以状态码 `1` 退出。`patch-order auto` 与 `provider-order auto` 会尽量保留当前相对顺序，同时把约束冲突降到最少。`inspect --summary` 不输出变换源码，`--patch <key>` 只保留指定 Patch 触及的目标。`reload` 只能用于正在运行的 Host。

## Patch 模型

Harmony 按一份全局 `patchOrder` 运行所有 Patch。Provider 级 `before` / `after` 负责通常的先后关系；单个 Patch 只要声明其中一项，就改用自己的规则。在 **设置 → Harmony** 中，用户可以移动整个 Provider，也可以把一个 Patch 插到另一个 Provider 的两个 Patch 之间。插件与 Patch 详情提供启停操作，Patch 状态页则是只读的运行时监视器。保存时，Harmony 会检查列表是否恰好包含每个已注册 Patch 一次。

插件级停用使用独立的 `provider/*` 标志，不会清除或创建单个 Patch 的停用标志。因此重新启用插件时，只会恢复此前本就单独启用的 Patch。

每个 Patch 都可以声明便于阅读的 `description`。Harmony 会在 Patch 状态和 JSON 输出中公开它，并在设置界面中显示，让用户在调整顺序或启停之前了解该 Patch 的作用。
```

</details>

#### 缺口

- 缺少实际多补丁团队的迁移与升级记录
  **影响**：工具组织能力不足以证明频繁需求或节省量
  **进一步探讨**：用同一个本地 UI 扩展，对照原生槽位、fork 和可选补丁的升级与退出工作量

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Provider 声明如何作用到目标，哪些检查能识别版本或匹配异常？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

Provider 的 package manifest 声明补丁文件，加载器读取实际文件和内容指纹，按 Provider 与 Patch ID 组合为稳定键。目标处理首先按目标包选出有序候选，跳过显式禁用项；版本范围不匹配会记录警告，是否进实际变换继续由目标文件与源码匹配决定。源码选择约束检查 match 数目，未匹配或不符 expect 时能构造具体错误；变换器为每项保存局部快照，失败便恢复该项之前的变换并记录 failed，其它补丁还能继续。因此不能从宿主能启动推断所有补丁成功，核心验收至少要对照目标文件、匹配数及实际行为。
 
模块解析会带上当前或父模块继承的加载代次，关联候选配置；前置检查并行只对互无耦合的非语义连通分量启用，语义分量留在主线程。结果按代次并回目标文件索引与状态。补丁对加载和行为拥有很强的控制能力，Provider 文件会被宿主加载执行，声明和 preflight 状态不能取代源码信任或可复现的功能验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime.ts:746-775](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/runtime.ts#L746-L775)

用清单声明、内容签名和 Node 加载实际 Provider。

<details>
<summary>查看原文（30行）</summary>

```text
function prepareProvider(
  info: PackageInfo,
  current?: ProviderRecord,
  stage = false,
  observed?: Set<string>,
): ProviderRecord | undefined {
  if (info.harmony?.patches === undefined) return undefined
  const declaredFiles = info.harmony.patches.map(declared => realpathSync(join(info.dir, declared)))
  const files = providerFiles(declaredFiles, info.dir, observed)
  const signature = providerSignature(info, files)
  if (current?.info.dir === info.dir && current.signature === signature) return current
  const registered: RegisteredPatch[] = []
  const ids = new Set<string>()
  let index = 0
  const fileSet = new Set(files)
  const restoreCache = beginCommonJSCacheUpdate(filename => stage ? insideDirectory(info.dir, filename) : fileSet.has(filename))
  if (stage) stagedProviderCaches.set(info.dir, restoreCache)
  for (const filename of declaredFiles) loadingPatchFiles.add(filename)
  try {
    for (const filename of declaredFiles) {
      const require = createRequire(join(info.dir, 'package.json'))
      const exported = require(filename) as HarmonyPatchDeclaration | HarmonyPatchDeclaration[]
        | { default?: HarmonyPatchDeclaration | HarmonyPatchDeclaration[] }
      const value = (exported as { default?: HarmonyPatchDeclaration | HarmonyPatchDeclaration[] }).default
        ?? exported as HarmonyPatchDeclaration | HarmonyPatchDeclaration[]
      for (const declaredPatch of Array.isArray(value) ? value : [value]) {
        const patch = isCompositePatch(declaredPatch)
          ? { ...declaredPatch, patches: declaredPatch.patches.map(member => normalizePatch(info.name, member)) }
          : normalizePatch(info.name, declaredPatch)
        if (ids.has(patch.id)) throw new Error(`dsh-harmony: duplicate patch id ${JSON.stringify(patch.id)} in ${JSON.stringify(info.name)}`)
```

</details>

**依据 2 · 源码核查**：[src/hooks.ts:87-105](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/hooks.ts#L87-L105)

解析阶段明确候选代次的继承关系。

<details>
<summary>查看原文（19行）</summary>

```text
  registerHooks({
    resolve(specifier, context, nextResolve) {
      const parentUrl = context.parentURL
      const marker = '?dsh-harmony='
      const index = specifier.lastIndexOf(marker)
      const cleanSpecifier = index === -1 ? specifier : specifier.slice(0, index)
      if (cleanSpecifier === 'dsh-harmony') return { url: runtime.aliases.index, shortCircuit: true }
      if (cleanSpecifier === 'dsh-harmony:plugin') return { url: runtime.aliases.plugin, shortCircuit: true }
      if (cleanSpecifier === 'dsh-harmony/settings') return { url: runtime.aliases.settings, shortCircuit: true }
      if (cleanSpecifier === 'dsh-harmony/package.json') return { url: runtime.aliases.manifest, shortCircuit: true }
      let nextGeneration = index === -1 ? undefined : specifier.slice(index + marker.length)
      const inherited = context.parentURL?.startsWith('file:')
        ? new URL(context.parentURL).searchParams.get('dsh-harmony') ?? undefined
        : undefined
      const requestedGeneration = Number(nextGeneration ?? inherited ?? runtime.currentGeneration())
      let result
      const profileDirectory = resolvingProfileDependency
        ? undefined
        : runtime.resolveProfileDependency(cleanSpecifier, context.parentURL, requestedGeneration)
```

</details>

**依据 3 · 源码核查**：[src/transform.ts:921-929](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/transform.ts#L921-L929)

匹配数门槛和错误内容。

```text
function expectedMatches(registered: PatchIdentity, patch: HarmonyPatch, count: number, target: string): void {
  const expected = 'expect' in patch ? patch.expect : undefined
  if (expected === undefined && count > 0 || expected === count) return
  const wanted = expected === undefined ? 'at least 1' : String(expected)
  throw new Error(`dsh-harmony: patch ${JSON.stringify(registered.key)} expected ${wanted} match(es) in ${target}, found ${count}`)
}

export function applySourcePatch(
  filename: string,
```

**依据 4 · 源码核查**：[src/runtime.ts:1539-1590](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/runtime.ts#L1539-L1590)

版本警告、目标失败、局部快照恢复与单项结果。

<details>
<summary>查看原文（52行）</summary>

```text
  const candidates = indexedPatches?.get(pkg.name) ?? orderedPatches(
    [...records].flatMap(provider => provider.patches)
      .filter(registered => registered.members.some(patch => patch.target.package === pkg.name)),
    order,
  )
  const recordStatus = bind && transformGeneration === generation
  const applicable: Array<{ registered: RegisteredPatch; members: HarmonyPatch[] }> = []
  for (const registered of candidates) {
    if (recordStatus) updateStatus(registered, { generation: transformGeneration })
    if (isPatchDisabled(registered, disabled)) {
      if (recordStatus) updateStatus(registered, { state: 'disabled', matches: 0, error: undefined, generation: transformGeneration })
      continue
    }
    const members: HarmonyPatch[] = []
    let memberError: string | undefined
    for (const patch of registered.members.filter(patch => patch.target.package === pkg.name)) {
      const warning = versionWarning(patch, pkg)
      if (recordStatus && warning !== undefined) {
        addStatusWarnings(registered, [warning], transformGeneration)
      }
      const file = resolvedTargetFile(patch, pkg)
      if (file === undefined) {
        memberError = missingTargetFileError(patch)
        break
      }
      if (file === relativeFile) members.push(patch)
    }
    if (memberError !== undefined) {
      if (recordStatus) updateStatus(registered, {
        state: 'failed', matches: 0, error: memberError, generation: transformGeneration,
      })
      continue
    }
    if (members.length > 0) applicable.push({ registered, members })
  }

  for (const { registered, members } of applicable) {
    const snapshot = snapshotWorkingTransform(state)
    try {
      const matches = applyRegisteredPatch(state, registered, members, transformGeneration)
      if (recordStatus) updateStatus(registered, {
        state: 'bound', matches, error: undefined, generation: transformGeneration,
      })
    } catch (error) {
      restoreWorkingTransform(state, snapshot)
      if (recordStatus) updateStatus(registered, {
        state: 'failed', matches: (error as { matches?: number }).matches ?? 0,
        error: error instanceof Error ? error.message : String(error), generation: transformGeneration,
      })
    }
  }
  return finishWorkingTransform(state, transformGeneration, bind)
```

</details>

**依据 5 · 源码核查**：[src/runtime.ts:2088-2128](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/runtime.ts#L2088-L2128)

并行检查只给独立非语义分量；主线程处理剩余并合并。

<details>
<summary>查看原文（41行）</summary>

```text
export async function inspectPatchTargetsAsync(): Promise<HarmonyPatchInspection[]> {
  if (workerThreads === 1) {
    trimInspectionWorkerPool(0)
    return inspectPatchTargets()
  }
  const items = orderedPatches([...providers.values()].flatMap(provider => provider.patches), patchOrder)
  const components = patchComponents(items)
  if (components.length < 2) {
    trimInspectionWorkerPool(0)
    return inspectPatchTargets()
  }

  const state = generationStates.get(generation)
  if (state !== undefined) {
    state.targetFiles = new Map()
    state.targetIndexComplete = true
    state.typescriptLoaderPackages = new Set()
  }
  for (const key of [...transformCache.keys()]) if (key.startsWith(`${generation}\0`)) transformCache.delete(key)

  const parallel = components.filter(component => component.every(item => item.members.every(patch => patchKind(patch) !== 'semantic')))
  const serial = components.filter(component => !parallel.includes(component))
  const tasks = parallel.map((component): ParallelInspectionTask => ({
    profileDir: activeProfileDir!,
    // Workers must discover exactly the candidate selection, including nested
    // providers that have not yet been committed to the live profile inventory.
    requestedProfilePackages: [...state!.profileDependencies.values()].map(directory => join(directory, 'package.json')),
    additionalProfilePackages: [],
    activePlugins: state!.activePlugins.map(plugin => ({ ...plugin, entryIds: [...plugin.entryIds] })),
    order: [...patchOrder],
    disabled: [...disabledPatchKeys],
    keys: component.map(item => item.key),
    generation,
  }))
  const pending = runParallelInspectionTasks(tasks, workerThreads)
  for (const component of serial) {
    inspectTargets(patchOrder, disabledPatchKeys, true, new Set(component.map(item => item.key)))
  }
  for (const result of await pending) mergeParallelInspection(result)
  trimInspectionWorkerPool(Math.min(workerThreads, tasks.length))
  return getPatchInspections()
```

</details>

#### 缺口

- 未测合作补丁与主线程或 worker 的结果是否完全相同
  **影响**：不估计启动收益或覆盖所有动态目标
  **进一步探讨**：在控件目标中验证重复主题改写以及同目标冲突在串并行模式的实际表现

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 在线调序失败后可恢复哪些状态？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

在线更新通过串行队列处理，有传期望修订号时先比较当前 revision。对需要跑组件的候选配置先进行源码预检，然后计算目标宿主入口重新加载、通知受影响客户端模块重建，随后提交候选。没有可重载目标时可直接提交配置。动作路径将宿主重装、Web 重建和候选 generation 分开记录，便于定位操作停在哪一段。遇到异常，依次尝试恢复旧宿主入口、回滚配置代次，再让已重建的客户端重新同步；恢复自身异常以汇总错误返回，不能保证界面自动回正。
 
需区分两种失败。目标内找不到期望节点时可能只把某项标成 failed 并恢复局部变换；候选会随着其它能变换的工作继续。事务异常时才跑整体回滚。两层都不能撤销已执行补丁代码产生的任意外部副作用。Profile 升级应在副本保留原始界面基线，只有实际宿主入口、客户端效果和项目状态均符合预期才算成功。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin.ts:670-692](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/plugin.ts#L670-L692)

在线 profile 更新排队并按期望 revision 检查冲突。

<details>
<summary>查看原文（23行）</summary>

```text
  const updateProfile = async (input: () => HarmonyProfileUpdate): Promise<HarmonyRuntimeProfileUpdateResult> => {
    const generation = await enqueueUpdate(async (beginReload) => {
      const transaction = await runTransaction('profile-update', () => {
        const requested = input()
        const candidate = prepareHarmonyProfileUpdate(currentProfile(), requested)
        if (requested.expectedRevision !== undefined && requested.expectedRevision !== profileRevision) {
          throw new HarmonyProfileConflictError(requested.expectedRevision, profileRevision)
        }
        return beginProfileUpdate({
          ...(requested.workerThreads === undefined ? {} : { workerThreads: candidate.workerThreads }),
          ...(requested.order === undefined ? {} : { order: candidate.order }),
          ...(requested.patchOrder === undefined ? {} : { patchOrder: candidate.patchOrder }),
          ...(requested.disabled === undefined ? {} : { disabled: candidate.disabled }),
        })
      }, beginReload)
      reconcileProfileRevision()
      return transaction.generation
    })
    return {
      mode: 'live',
      profile: profileView(profileRevision),
      generation,
      reload: { ...reloadStatus },
```

</details>

**依据 2 · 源码核查**：[src/plugin.ts:521-571](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/plugin.ts#L521-L571)

区分 preflight、宿主 reload、客户端重建和 commit。

<details>
<summary>查看原文（51行）</summary>

```text
  const applyTransaction = async (
    transaction: ProfileTransaction,
    beginReload: () => void,
    probe?: HarmonyLoadProbe,
    action?: ReloadAction,
  ): Promise<void> => {
    let restoreEntries: (() => Promise<void>) | undefined
    const rebuiltClients: string[] = []
    const modules = clientModules
    let failure: unknown
    try {
      if (transaction.targets.size === 0 && action === undefined) {
        await transaction.commit()
        warnCompatibility(transaction.profile)
        warnPatchStatuses()
        return
      }
      const packages = hostPackages(transaction.targets, action)
      assertNoSelfHostReload(packages)
      const transformStarted = probe === undefined ? undefined : process.hrtime.bigint()
      try {
        await inspectPatchTargetsAsync()
      } finally {
        if (probe !== undefined && transformStarted !== undefined) probe.transformMs += elapsedMilliseconds(transformStarted)
      }
      const hostReloadStarted = probe === undefined ? undefined : process.hrtime.bigint()
      try {
        const entries = hostEntries(packages)
        if (entries.length > 0) beginReload()
        restoreEntries = await reload(entries, transaction.generation, packages)
      } finally {
        if (probe !== undefined && hostReloadStarted !== undefined) probe.hostReloadMs = elapsedMilliseconds(hostReloadStarted)
      }
      const clientRebuildStarted = probe === undefined ? undefined : process.hrtime.bigint()
      try {
        const clientPackages = new Set(action?.client)
        for (const [packageName, files] of transaction.targets) {
          if (files.has('lib/client.js')) clientPackages.add(packageName)
        }
        for (const packageName of clientPackages) {
          if (modules === undefined) continue
          beginReload()
          rebuiltClients.push(packageName)
          modules.rebuilt(packageName)
        }
      } finally {
        if (probe !== undefined && clientRebuildStarted !== undefined) {
          probe.clientRebuildMs = elapsedMilliseconds(clientRebuildStarted)
        }
      }
      await transaction.commit()
```

</details>

**依据 3 · 源码核查**：[src/plugin.ts:574-597](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/plugin.ts#L574-L597)

独立尝试恢复、回滚及客户端重建，采集恢复异常。

<details>
<summary>查看原文（24行）</summary>

```text
    } catch (error) {
      failure = error
      const rollbackErrors = []
      try {
        await restoreEntries?.()
      } catch (rollbackError) {
        rollbackErrors.push(rollbackError)
      }
      try {
        transaction.rollback()
      } catch (rollbackError) {
        rollbackErrors.push(rollbackError)
      }
      for (const packageName of rebuiltClients.reverse()) {
        try {
          modules?.rebuilt(packageName)
        } catch (rollbackError) {
          rollbackErrors.push(rollbackError)
        }
      }
      if (rollbackErrors.length > 0) throw new AggregateError([error, ...rollbackErrors], 'dsh-harmony: transaction rollback failed')
      throw error
    } finally {
      finishLoadProbe(probe, transaction, failure === undefined ? 'succeeded' : 'failed', failure)
```

</details>

**依据 4 · 源码核查**：[src/runtime.ts:1575-1590](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/runtime.ts#L1575-L1590)

失败的局部变换回到进入前，不抛成整轮错误。

<details>
<summary>查看原文（16行）</summary>

```text
  for (const { registered, members } of applicable) {
    const snapshot = snapshotWorkingTransform(state)
    try {
      const matches = applyRegisteredPatch(state, registered, members, transformGeneration)
      if (recordStatus) updateStatus(registered, {
        state: 'bound', matches, error: undefined, generation: transformGeneration,
      })
    } catch (error) {
      restoreWorkingTransform(state, snapshot)
      if (recordStatus) updateStatus(registered, {
        state: 'failed', matches: (error as { matches?: number }).matches ?? 0,
        error: error instanceof Error ? error.message : String(error), generation: transformGeneration,
      })
    }
  }
  return finishWorkingTransform(state, transformGeneration, bind)
```

</details>

#### 缺口

- 未执行宿主激活失败和客户端重建失败的对照
  **影响**：恢复后一致性和外部状态不能从源码保证
  **进一步探讨**：给本地无副作用目标引入不兼容签名并观察旧接口、页面与配置能否一起恢复

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 已有会话是否会复用原补丁，部署和失败恢复要承担什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

组合包存在仍需启动包装进入有效状态。其 Node.js 声明为 ^22.15.0 或 >=23.5.0，Cordis 和目标宿主包在代码形态上需兼容；生产版本升级时，包名和语义版本正确也不能保证选择器命中。当前会话配置快照首次由宿主会话创建事件登记到独立文件，写入经文件锁和原子替换，同一会话已有快照时保留。核查时用 Patch 键、Provider 版本、内容签名和共有项顺序识别变化；未登记会话显式返回 untracked。内置客户端补丁插入会话打开前的判断，目标修改点找不到时有明确错误。它提供事前提示与开关，代码没有把旧源码和原会话一起重新启动；在挂载点或 UI 不支持时，也没有从一份清单自动恢复旧行为的证据。
 
一次性需要 Profile 和可信补丁源准备，主要支出是开发与核查时间。日常更新要核对目标版本、负载和用户会话的实际运行，恢复时可能需要重启、重新加载客户端及检查副本状态。缓存和 worker 机制能改善部分路径的构造成本，但没有本轮测量；线上服务费用亦无依据。日常只是调用稳定宿主扩展时，直接使用公开接口更容易维护。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:112-124](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/package.json#L112-L124)

固定运行环境及源码变换依赖声明。

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "node": "^22.15.0 || >=23.5.0"
  },
  "dependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh-atomic-write": "0.1.0-rc.8 || >=0.1.1-rc.1 <0.1.2-0",
    "@deepseek-ai/schemastery": "^3.18.1",
    "@phenomnomnominal/tsquery": "^6.2.0",
    "magic-string": "^0.30.21",
    "semver": "^7.8.5",
    "typescript": "^6.0.3",
    "yaml": "^2.9.0"
  },
```

</details>

**依据 2 · 源码核查**：[src/plugin.ts:317-344](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/plugin.ts#L317-L344)

有效模式门控与会话创建及刷盘记录。

<details>
<summary>查看原文（28行）</summary>

```text
export async function apply(ctx: Context): Promise<void> {
  if (process.env.DSH_HARMONY_ACTIVE !== '1') return waitForRuntimeChoice(ctx)

  const profileDir = currentProfile().dir
  const sessionProfiles = new HarmonySessionProfileStore(harmonyDataRoot(profileDir))
  const instanceProfileCheck = await sessionProfiles.startInstance(basename(profileDir), currentSessionPatchProfile())
  let instanceProfilePromptPending = instanceProfileCheck.state === 'mismatch'
  const takeInstanceProfileCheck = () => {
    if (instanceProfileCheck.state !== 'mismatch') return instanceProfileCheck
    if (!instanceProfilePromptPending) return { state: 'acknowledged' }
    instanceProfilePromptPending = false
    return instanceProfileCheck
  }
  if (instanceProfileCheck.state === 'mismatch') {
    const difference = instanceProfileCheck.difference
    ctx.logger.warn?.([
      `dsh-harmony: instance Patch profile changed from ${JSON.stringify(instanceProfileCheck.recorded.profile)} to ${JSON.stringify(instanceProfileCheck.current.profile)}`,
      difference.missing.length === 0 ? undefined : `missing: ${difference.missing.join(', ')}`,
      difference.added.length === 0 ? undefined : `added: ${difference.added.join(', ')}`,
      difference.changed.length === 0 ? undefined : `changed: ${difference.changed.join(', ')}`,
      difference.reordered ? 'application order changed' : undefined,
    ].filter(Boolean).join('; '))
  }
  ctx.on('session/created', (session: Session) => {
    void sessionProfiles.bind(session.id, currentSessionPatchProfile())
      .catch(error => ctx.logger.error(error))
  })
  ctx.on('session/flush', () => sessionProfiles.flush())
```

</details>

**依据 3 · 源码核查**：[src/session-profile.ts:157-187](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/session-profile.ts#L157-L187)

会话首次绑定有锁、原子写和未追踪状态。

<details>
<summary>查看原文（31行）</summary>

```text
export class HarmonySessionProfileStore {
  private tail = Promise.resolve()

  constructor(private readonly rootDir: string) {}

  bind(sessionId: string, current: HarmonySessionPatchProfile): Promise<HarmonySessionPatchProfile> {
    const operation = this.tail.then(async () => {
      const filename = join(this.rootDir, HARMONY_SESSION_PROFILE_FILE)
      return withFileLock(filename, async () => {
        const state = readState(this.rootDir)
        const existing = state.sessions[sessionId]
        if (existing !== undefined) return cloneProfile(existing)
        const bound = cloneProfile(current)
        state.sessions[sessionId] = bound
        await writeFileAtomic(filename, `${JSON.stringify(state, null, 2)}\n`, { mode: 0o600 })
        return cloneProfile(bound)
      })
    })
    this.tail = operation.then(() => undefined, () => undefined)
    return operation
  }

  check(sessionId: string, current: HarmonySessionPatchProfile): HarmonySessionPatchCheck {
    const recorded = readState(this.rootDir).sessions[sessionId]
    if (recorded === undefined) return { sessionId, state: 'untracked', current: cloneProfile(current) }
    const difference = compareSessionPatchProfiles(recorded, current)
    if (difference.missing.length === 0 && difference.added.length === 0
      && difference.changed.length === 0 && !difference.reordered) {
      return { sessionId, state: 'match', recorded: cloneProfile(recorded), current: cloneProfile(current) }
    }
    return {
```

</details>

**依据 4 · 源码核查**：[src/session-profile.ts:234-250](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/session-profile.ts#L234-L250)

按标识、版本、内容和顺序判定变化。

<details>
<summary>查看原文（17行）</summary>

```text
export function compareSessionPatchProfiles(
  recorded: HarmonySessionPatchProfile,
  current: HarmonySessionPatchProfile,
): HarmonySessionPatchDifference {
  const expected = new Map(recorded.patches.map(patch => [patch.key, patch]))
  const actual = new Map(current.patches.map(patch => [patch.key, patch]))
  const missing = recorded.patches.filter(patch => !actual.has(patch.key)).map(patch => patch.key)
  const added = current.patches.filter(patch => !expected.has(patch.key)).map(patch => patch.key)
  const changed = recorded.patches.filter((patch) => {
    const next = actual.get(patch.key)
    return next !== undefined
      && (next.providerVersion !== patch.providerVersion || next.fingerprint !== patch.fingerprint)
  }).map(patch => patch.key)
  const recordedCommon = recorded.patches.filter(patch => actual.has(patch.key)).map(patch => patch.key)
  const currentCommon = current.patches.filter(patch => expected.has(patch.key)).map(patch => patch.key)
  const reordered = recordedCommon.some((key, index) => currentCommon[index] !== key)
  return { missing, added, changed, reordered }
```

</details>

**依据 5 · 源码核查**：[src/builtins/session-profile.patch.cts:5-24](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/builtins/session-profile.patch.cts#L5-L24)

对应客户端加载锚点，由实际选择器插入打开检查。

<details>
<summary>查看原文（20行）</summary>

```text
const patch: HarmonySourcePatch = {
  id: 'session-profile-guard',
  description: 'Checks a session-bound Patch profile before its history is loaded.',
  target: sessionProfileTarget(activeDshVersion()),
  select: 'SourceFile',
  expect: 1,
  apply({ sourceFile, edit, query }) {
    const opens = query('MethodDeclaration').filter((node) => {
      const method = node as ts.MethodDeclaration
      return method.name.getText(sourceFile) === 'open'
        && method.body?.getText(sourceFile).includes('this.doOpen(this.openGeneration)') === true
    }) as ts.MethodDeclaration[]
    if (opens.length !== 1) throw new Error(`expected one Session.open declaration, found ${opens.length}`)
    const calls = query('CallExpression', opens[0]!).filter(node =>
      node.getText(sourceFile) === 'this.doOpen(this.openGeneration)') as ts.CallExpression[]
    if (calls.length !== 1) throw new Error(`expected one Session.doOpen call, found ${calls.length}`)
    edit.overwrite(calls[0]!.getStart(sourceFile), calls[0]!.getEnd(), `Promise.resolve(
          globalThis.__dshHarmonyBeforeSessionOpen?.(this.sessionId) ?? true
        ).then((allowed) => allowed ? this.doOpen(this.openGeneration) : undefined)`)
  },
```

</details>

#### 缺口

- 未运行多 Profile 会话迁移与旧数据恢复
  **影响**：只能说明匹配检查，不能保证用户会话严格重放旧行为
  **进一步探讨**：在非业务资料上记录首次绑定、排序变更、未跟踪会话和启动回退现象

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样限制试用，并设计可证伪的状态收据？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

面向有能力阅读 DSH 源码并拥有可丢弃 Profile 副本的扩展维护者，先选没有权限变更、支付、网络或文件写入的视觉目标，固定宿主、Provider 和插件提交。记录 Patch 状态、宿主入口实际行为、客户端效果和升级后禁用恢复。遇到版本警告或匹配失败时先停用该项并恢复原 Profile，旧会话仍不同则停止继续切换，到单独环境检查上游接口或维护固定分支。
 
一个可证伪的改进是在当前 status 与 generation 之外，提供按宿主入口和 Web 客户端绑定的应用收据，将“配置已提交”“变换命中”和“组件观察到新代次”分别写明。本文没有验证或实现该接口。用一项 UI 改动、一项找不到目标的补丁及一次客户端重建失败对比旧界面，如果新收据无法减少假完成或引入明显状态成本，现有诊断加功能样例足够。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime.ts:1566-1590](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/runtime.ts#L1566-L1590)

局部 failed 与 bound 状态可形成状态对照。

<details>
<summary>查看原文（25行）</summary>

```text
    if (memberError !== undefined) {
      if (recordStatus) updateStatus(registered, {
        state: 'failed', matches: 0, error: memberError, generation: transformGeneration,
      })
      continue
    }
    if (members.length > 0) applicable.push({ registered, members })
  }

  for (const { registered, members } of applicable) {
    const snapshot = snapshotWorkingTransform(state)
    try {
      const matches = applyRegisteredPatch(state, registered, members, transformGeneration)
      if (recordStatus) updateStatus(registered, {
        state: 'bound', matches, error: undefined, generation: transformGeneration,
      })
    } catch (error) {
      restoreWorkingTransform(state, snapshot)
      if (recordStatus) updateStatus(registered, {
        state: 'failed', matches: (error as { matches?: number }).matches ?? 0,
        error: error instanceof Error ? error.message : String(error), generation: transformGeneration,
      })
    }
  }
  return finishWorkingTransform(state, transformGeneration, bind)
```

</details>

**依据 2 · 源码核查**：[src/plugin.ts:538-573](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/plugin.ts#L538-L573)

提请分别跟踪宿主、客户端路径和提交。

<details>
<summary>查看原文（36行）</summary>

```text
      const packages = hostPackages(transaction.targets, action)
      assertNoSelfHostReload(packages)
      const transformStarted = probe === undefined ? undefined : process.hrtime.bigint()
      try {
        await inspectPatchTargetsAsync()
      } finally {
        if (probe !== undefined && transformStarted !== undefined) probe.transformMs += elapsedMilliseconds(transformStarted)
      }
      const hostReloadStarted = probe === undefined ? undefined : process.hrtime.bigint()
      try {
        const entries = hostEntries(packages)
        if (entries.length > 0) beginReload()
        restoreEntries = await reload(entries, transaction.generation, packages)
      } finally {
        if (probe !== undefined && hostReloadStarted !== undefined) probe.hostReloadMs = elapsedMilliseconds(hostReloadStarted)
      }
      const clientRebuildStarted = probe === undefined ? undefined : process.hrtime.bigint()
      try {
        const clientPackages = new Set(action?.client)
        for (const [packageName, files] of transaction.targets) {
          if (files.has('lib/client.js')) clientPackages.add(packageName)
        }
        for (const packageName of clientPackages) {
          if (modules === undefined) continue
          beginReload()
          rebuiltClients.push(packageName)
          modules.rebuilt(packageName)
        }
      } finally {
        if (probe !== undefined && clientRebuildStarted !== undefined) {
          probe.clientRebuildMs = elapsedMilliseconds(clientRebuildStarted)
        }
      }
      await transaction.commit()
      warnCompatibility(transaction.profile)
      warnPatchStatuses()
```

</details>

**依据 3 · 源码核查**：[src/plugin.ts:688-693](https://github.com/memorax-ai/dsh-harmony/blob/15b96edfda79788f4fc4a519c92400d380a8e1de/src/plugin.ts#L688-L693)

更新返回现有 generation 与 reload 视图。

```text
    return {
      mode: 'live',
      profile: profileView(profileRevision),
      generation,
      reload: { ...reloadStatus },
    }
```

#### 缺口

- 缺少收据设计落地和同一任务对照
  **影响**：不能认定能缩短定位或降低误判
  **进一步探讨**：把视图功能结果作为外部判准比较误报次数与恢复所需状态

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
