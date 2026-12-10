# DSH Codex UI

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[cf7c6f9](https://github.com/MichengAI/dsh-codex-ui/tree/cf7c6f92d8e6e76a19050975d8dac364bf736a0f)

<!-- BEGIN META -->
[![GitHub ★ 324](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=324&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-codex-ui) [![npm 30d 51,055](https://img.shields.io/static/v1?label=npm+30d&message=51%2C055&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-codex-ui) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-codex-ui)
<!-- END META -->

> **功能**：为 DSH 添加输入历史、可选预测、侧栏分区、设置外观和桌面界面增强。

> **亮点**：输入历史在同一编辑器召回，预测可独立避让，工作区新版菜单通过宿主类型优先识别。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：预测会将未发送草稿及选取的上下文交给模型，持久历史和界面停用也不是同一个清理动作。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 已发送输入怎样保留，能否只用历史？](#detail-section-11)
  - [Q02 · 两套预测并存时如何避让，什么资料会出站？](#detail-section-12)
  - [Q03 · 侧栏菜单改动怎样适配新版和老版宿主？](#detail-section-13)
  - [Q04 · 玻璃主题的改动清理哪些界面影响？](#detail-section-14)
  - [Q05 · 先启用什么，如何验证可退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：常用 DSH 的个人可在一个会话中找回已提交的输入，或调整工作区菜单和阅读布局。

手动查找已提交的对话或从外部文件粘贴，以及沿用原宿主设置和侧栏。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 输入历史 | 从输入框召回已提交文本 | 范围由会话或工作区区分 |
| 可选预测 | 根据近期文本预测或续写 | 资料发送给已配置模型 |
| 侧栏分区 | 整理工作区菜单 | 宿主类型或 DOM 兼容路径 |
| 材质主题 | 调整设置、侧栏和输入外观 | 依赖实际宿主结构及平台 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH 版本和 Web 客户端 | 必需 | 挂载视图与输入 | 退原生 |
| 当前浏览器存储 | 跨会话持久需要 | 保存历史 | 本次可保留内存历史 |
| 合法且可用模型 | 仅预测需要 | 生成候选 | 关闭预测 |
| 宿主槽与版面结构 | 侧栏、设置或主题需要 | 挂载视觉与动作 | 兼容路径仍需检查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户建立隔离 profile 并核对版本 | 只选择需要的增强 |
| 试用 | 用无敏输入检查历史和菜单 | 召回范围符合预期 |
| 退出 | 停用增强并检查实际残留 | 原生操作正常、存储符合意图 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容宿主 | 核对所需组件 | 时长未知 |
| 持续 | 仅预测另产生模型请求 | 验证存储和上下文 | 未测真实费用 |
| 恢复 | 保留原配置 | 查浏览器记录与交互 | 未测试各宿主实际退出 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 历史 | 依据当前范围召回 | 节时和误召回率 |
| 预测共存 | 默认检测与宿主协调 | 同版本竞争和实际请求次数 |
| 侧栏与外观 | 目标识别和部分样式清理 | 实际桌面兼容性 |

> **思考**：预测会将未发送草稿及选取的上下文交给模型，持久历史和界面停用也不是同一个清理动作。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：输入历史在同一编辑器召回，预测可独立避让，工作区新版菜单通过宿主类型优先识别。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

预测注册与浏览器历史独立，菜单判断优先接宿主类型并带 DOM 降级，主题标签随着匹配条件清理。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

预测会将未发送草稿及选取的上下文交给模型，持久历史和界面停用也不是同一个清理动作。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先试历史召回并关闭预测，用无敏输入核查存储范围，再单独验证侧栏和退出。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持按功能挂载和针对性的菜单与外观修订，实际宿主兼容和操作收益尚待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/client/composer/InputHistoryDock.tsx、src/client/composer/input-history.ts、README.zh-CN.md、src/composer-plugin.ts、src/profile-resolver.ts、src/composer-prediction.ts、src/client/sidebar/sections/index.ts、CHANGELOG.zh-CN.md、src/client/theme/glass-seams.ts、src/client/theme/glass.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的输入历史、预测、侧栏和外观代表路径。未运行代码、宿主或视觉测试，未判断标题或其他分发包的新增效果。
- 下一步：在相应宿主比较旧新版的预测状态、普通工作区与会话菜单及停用后的原生界面。

**分析版本**

- **仓库**：[MichengAI/dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui)
- **版本号**：2.4.18（[固定提交 cf7c6f9](https://github.com/MichengAI/dsh-codex-ui/tree/cf7c6f92d8e6e76a19050975d8dac364bf736a0f)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

短期只用内存历史或许可保留召回便利并减少残留。用重启后的记录、操作耗时和意外召回复核。[Q05](#research-q05)

在相应宿主比较旧新版的预测状态、普通工作区与会话菜单及停用后的原生界面。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 16 | 4246 | — | — | 64195 |
| .js | source | 1 | 17824 | 16447 | 1485 | — |
| .mjs | source | 25 | 8391 | 7736 | 494 | — |
| .js | example | 1 | 22 | 21 | 1 | — |
| .mjs | example | 1 | 13 | 12 | 1 | — |
| .ts | source | 72 | 19312 | 16421 | 1664 | — |
| .tsx | source | 13 | 4638 | 3960 | 400 | — |
| .ts | test | 63 | 16998 | 14207 | 971 | — |
| .mjs | test | 3 | 250 | 238 | 8 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/MichengAI/dsh-codex-ui/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 38](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=38&color=737b86&logo=github)](https://github.com/MichengAI/dsh-codex-ui/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 38](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=38&color=737b86&logo=github)](https://github.com/MichengAI/dsh-codex-ui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在日常 DSH 中输入历史、预测与版面增强怎样独立启用，固定更新减少哪些冲突，什么情况仍应回原生？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已发送输入怎样保留，能否只用历史？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件在宿主根包下分别配置输入、侧栏、主题、标题等功能，客户端有独立输入历史注册入口。输入历史监听当前会话新增的实际用户文本及宿主成功清空的特定命令输入；挂载时只建立事件版本基线，不从整个旧宿主历史回填。范围默认按会话，选工作区时按相同目录归集，拿不到目录则退到会话标识。记录按范围限制数量与整体体积，优先保存在浏览器本地存储，浏览器存储不可用时当次仍可用内存。停用回调取消事件和界面挂接，源码没有证明会擦掉已经保存的记录。相对复制历史对话或手工笔记，一贯的快捷召回减少查找和粘贴，适合反复修改提示词的个人用户。预测是另一条宿主能力，可以先关闭，再观察历史召回是否足够。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-17](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/cordis.patch.yml#L3-L17)

功能子入口与根包独立挂载。

<details>
<summary>查看原文（15行）</summary>

```text
- insert:
    - id: codex-ui-session-title
      name: '@michengai/dsh-codex-ui/session-title'
    - id: codex-ui-settings-skin
      name: '@michengai/dsh-codex-ui/settings-skin'
    - id: codex-ui-composer
      name: '@michengai/dsh-codex-ui/composer'
    - id: codex-ui-sidebar
      name: '@michengai/dsh-codex-ui/sidebar'
    - id: codex-ui-theme
      name: '@michengai/dsh-codex-ui/theme'
    - id: codex-ui-desktop-menu
      name: '@michengai/dsh-codex-ui/desktop-menu'
    - id: codex-ui
      name: '@michengai/dsh-codex-ui'
```

</details>

**依据 2 · 源码核查**：[src/client/composer/InputHistoryDock.tsx:51-80](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/composer/InputHistoryDock.tsx#L51-L80)

当前会话事件、作用域以及成功提交的监听。

<details>
<summary>查看原文（30行）</summary>

```text
    if (binding === undefined) return
    const scope = scopeMode === 'workspace'
      ? ctx.sessions.list.getSnapshot().byId[sessionId]?.cwd ?? sessionId
      : sessionId
    const input = ctx.conversation.input.for(binding.ctx)
    const menu = ctx.inputTriggers.sessionOf(binding.ctx).menu
    // 挂载只建立版本基线，历史窗口和未挂载期间的输入不回灌；多实例共用版本去重。
    seen.set(binding, binding.eventSource.getSnapshot().revision)
    const collect = () => {
      const snapshot = binding.eventSource.getSnapshot()
      // 完整窗口替换可重设版本基线，兼容宿主重建窗口后计数归零；不回灌窗口内容。
      if (snapshot.change.kind !== 'replace' && snapshot.revision <= (seen.get(binding) ?? -1)) return
      seen.set(binding, snapshot.revision)
      if (snapshot.change.kind !== 'append') return
      for (const entry of snapshot.change.entries) {
        if (entry.event.type !== 'user/message' || entry.event.data.source?.kind !== 'user') continue
        const text = entry.event.data.content.filter(block => block.type === 'text').map(block => block.text).join('')
        history.add(scope, text)
      }
    }
    const offEvents = binding.eventSource.subscribe(collect)
    let previous = input.state.getSnapshot()
    const offInput = input.state.subscribe(() => {
      const next = input.state.getSnapshot()
      // 宿主成功提交命令后才清空草稿并回到 plain；失败保留 claimed 和原文。
      if (previous.phase === 'submitting' && next.phase === 'plain' && next.draft === ''
        && !hasDraftAttachments(previous) && previous.occurrences.length === 0) {
        history.add(scope, previous.draft)
      }
      previous = next
```

</details>

**依据 3 · 源码核查**：[src/client/composer/InputHistoryDock.tsx:110-129](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/composer/InputHistoryDock.tsx#L110-L129)

真实浏览器存储和卸载方法。

<details>
<summary>查看原文（20行）</summary>

```text
export function registerInputHistory(ctx: Context): () => void {
  let storage: Storage | undefined
  try { storage = window.localStorage } catch { console.warn('[michengai-codex-ui] 浏览器存储不可用，使用内存输入历史。') }
  const history = new InputHistory(storage)
  const seen = new WeakMap<object, number>()
  const stopScope = observeHistoryScope()
  function Dock(props: PropsRuntime<'conversation.input.dock'>) {
    return <InputHistoryDock ctx={ctx} sessionId={props.session.sessionId} history={history} seen={seen} />
  }
  const unregisterDock = ctx.slots.inject('conversation.input.dock', () => ctx.slots.register({
    name: 'conversation.input.dock', id: 'codex-ui-input-history', order: -100,
  }, Dock))
  const unregisterHint = ctx.slots.inject('conversation.input.dock', () => ctx.slots.register({
    name: 'conversation.input.dock', id: 'codex-ui-input-history-hint', order: -100, locale: NS,
  }, InputHistoryHint))
  return () => {
    stopScope()
    unregisterDock()
    unregisterHint()
  }
```

</details>

**依据 4 · 源码核查**：[src/client/composer/input-history.ts:9-44](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/composer/input-history.ts#L9-L44)

持久化、内存降级与保存上限。

<details>
<summary>查看原文（36行）</summary>

```text
export class InputHistory {
  private readonly scopes = new Map<string, string[]>()
  constructor(private readonly storage?: StorageFace, private readonly limit = 200, private readonly warn: (message: string) => void = console.warn) {
    try {
      const current = storage?.getItem(HISTORY_KEY)
      const raw = current ?? storage?.getItem(LEGACY_HISTORY_KEY)
      if (!raw) return
      if (raw.length > MAX_STORAGE_LENGTH) throw new Error('历史数据过大')
      const data: unknown = JSON.parse(raw)
      if (typeof data !== 'object' || data === null || Array.isArray(data)) throw new Error('历史格式无效')
      for (const [key, value] of Object.entries(data).slice(-MAX_SCOPES)) {
        if (Array.isArray(value)) this.scopes.set(key, value.filter((item): item is string => typeof item === 'string' && item.length <= 8_000).slice(-limit))
      }
      // 迁移后只写新键，保留旧数据供回退；已有新键时不重复导入。
      if (current === null || current === undefined) storage?.setItem(HISTORY_KEY, JSON.stringify(Object.fromEntries(this.scopes)))
    } catch { warn('输入历史读取失败，本次使用内存历史。') }
  }
  list(scope: string): readonly string[] { return this.scopes.get(scope) ?? [] }
  add(scope: string, text: string): void {
    if (!text.trim() || text.length > 8_000) return
    const previous = this.scopes.get(scope) ?? []
    if (previous.at(-1) === text) return
    this.scopes.delete(scope)
    this.scopes.set(scope, [...previous, text].slice(-this.limit))
    while (this.scopes.size > MAX_SCOPES) this.scopes.delete(this.scopes.keys().next().value!)
    let serialized = JSON.stringify(Object.fromEntries(this.scopes))
    while (serialized.length > MAX_STORAGE_LENGTH && this.scopes.size) {
      const oldest = this.scopes.keys().next().value!
      const entries = this.scopes.get(oldest)!
      entries.shift()
      if (!entries.length) this.scopes.delete(oldest)
      serialized = JSON.stringify(Object.fromEntries(this.scopes))
    }
    try { this.storage?.setItem(HISTORY_KEY, serialized) }
    catch { this.warn('输入历史无法保存到浏览器，本次仍可使用。') }
  }
```

</details>

**依据 5 · 作者声明**：[README.zh-CN.md:189-194](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/README.zh-CN.md#L189-L194)

作者说明预测开关与历史召回范围可独立配置。

```text
| :--- | :--- |
| **采纳输入预测续写** | 打字停顿弹出高亮候选项时，按 `Tab` 键一键采纳补全；按 `Alt + ↓` / `Alt + ↑` 循环切换多条候选，按 `Esc` 退出。 |
| **切换输入预测模式** | 打开「设置 → Codex UI」，在「输入框增强」卡片选择「智能输入预测」模式（关闭 / 仅续写 / 推测+续写）；支持在 Profile 的 `cordis.patch.yml` 中配置 `config.prediction: false` 实现站点级统一锁定。 |
| **找回历史输入** | 输入框为空时按键盘 `↑` / `↓` 方向键，即时召回当前会话（或同一工作区，可在设置中切换）提交过的历史文本（每个作用域最多 200 条）。 |
| **切换历史召回范围** | 在「设置 → Codex UI → 输入框增强」卡片选择「历史召回范围」：默认「当前会话」只召回本会话输入；切到「当前工作区」后与同一 cwd 的所有会话共享，在未被最近 100 个作用域的容量上限淘汰前，旧的工作区历史也会重新可见。 |
| **调节输入框宽度** | 悬停至输入框左右边缘，拖拽蓝色手柄即可自定义最舒适的编写宽度。 |
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 两套预测并存时如何避让，什么资料会出站？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

新版本没有显式配置时，查找当前 profile 清单中的已启用外部预测插件；有同名竞争时关内置引擎。如果显式设为允许或关闭，宿主优先按该设置判断。自动检测基于当前 profile 记录，读取失败时返回没有发现冲突，不能当已验两个插件真实生命周期。引擎协调在加载和状态请求时运行；不该运行就调用已有卸载器。外部预测停用后可在下一次协调重新加载，但源码没有证实所有宿主会自动在卸载瞬间触发该检查。

内置预测可取近期真实用户、助手文本和受选项约束的工具摘要；续写模式还拼入未发送草稿。后续实际通过宿主 LLM 发送到所选模型线路，与本地历史召回的资料路径不同。丢弃非用户的内部上下文改善相关性，但仍需事先明确这些用户上下文和工具摘要可以提供给该线路。界面只打开历史且不需要预测的用户应当保持预测关闭。

#### 证据与依据

**依据 1 · 源码核查**：[src/composer-plugin.ts:53-67](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/composer-plugin.ts#L53-L67)

显式配置优先及默认外部冲突避让。

<details>
<summary>查看原文（15行）</summary>

```text
/**
 * 判定站点级是否允许启用内置输入预测：
 * - 显式配置 `prediction: false` 时直接关闭；
 * - 显式配置 `prediction: true` 时允许覆盖并开启；
 * - 未显式配置时，若同 Profile 已启用 `dsh-composer-predictions` 则自动避让关闭，避免双插件同槽竞态与重复 token 消耗。
 */
export function resolvePredictionDecision(config: ComposerPluginConfig | undefined, ctx?: Context): PredictionDecision {
  if (config !== null && typeof config === 'object') {
    if (config.prediction === false) return { allowed: false }
    if (config.prediction === true) return { allowed: true }
  }
  const conflictWith = detectExternalPredictionPlugin(undefined, ctx)
  if (conflictWith !== undefined) return { allowed: false, conflictWith }
  return { allowed: true }
}
```

</details>

**依据 2 · 源码核查**：[src/profile-resolver.ts:89-110](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/profile-resolver.ts#L89-L110)

检测依据本地 profile 清单及停用状态，读取失败不报冲突。

<details>
<summary>查看原文（22行）</summary>

```text
export function detectExternalPredictionPlugin(homeDir?: string, ctx?: Context): string | undefined {
  try {
    const { profileDir } = resolveCurrentProfile(ctx, homeDir)
    const manifestPath = join(profileDir, 'package.json')
    if (!existsSync(manifestPath)) return undefined
    const manifest = JSON.parse(readFileSync(manifestPath, 'utf8')) as {
      dsh?: { profile?: { bundles?: unknown } }
      dependencies?: unknown
    }
    const bundles = manifest.dsh?.profile?.bundles
    let declared = false
    if (Array.isArray(bundles)) {
      declared = bundles.includes(EXTERNAL_PREDICTION_PLUGIN)
    } else if (manifest.dependencies !== null && typeof manifest.dependencies === 'object') {
      declared = Object.hasOwn(manifest.dependencies, EXTERNAL_PREDICTION_PLUGIN)
    }
    if (!declared) return undefined
    if (isSubPluginDisabledOnDisk(EXTERNAL_PREDICTION_ENTRY_ID, homeDir, ctx)) return undefined
    return EXTERNAL_PREDICTION_PLUGIN
  } catch {
    return undefined
  }
```

</details>

**依据 3 · 源码核查**：[src/composer-plugin.ts:82-117](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/composer-plugin.ts#L82-L117)

协调宿主预测引擎注册/卸载并记录错误。

<details>
<summary>查看原文（36行）</summary>

```text
  let disposeEngine: (() => void) | undefined
  const reconcilePredictionEngine = () => {
    const disabled = isSubPluginDisabledOnDisk('codex-ui-composer', undefined, ctx)
    let decision = resolvePredictionDecision(config, ctx)
    const shouldRun = !disabled && decision.allowed

    if (shouldRun && !disposeEngine) {
      try {
        disposeEngine = applyPredictions(ctx, config)
      } catch (error) {
        disposeEngine = undefined
        decision = { allowed: false, ...(decision.conflictWith !== undefined ? { conflictWith: decision.conflictWith } : {}) }
        ctx.logger?.warn?.('[Codex UI] 动态注册预测引擎失败，已降级关闭预测：%s', error instanceof Error ? error.message : String(error))
      }
    } else if (!shouldRun && disposeEngine) {
      const dispose = disposeEngine
      disposeEngine = undefined
      try {
        dispose()
      } catch (error) {
        ctx.logger?.warn?.('[Codex UI] 注销预测引擎异常：%s', error instanceof Error ? error.message : String(error))
      }
    }

    return { disabled, decision }
  }

  // 1. 注册标准预测引擎（对齐成熟参考插件）；站点级关闭或检测到外部预测插件避让时完全不注册，也就不可能产生模型调用
  ctx.effect(() => {
    reconcilePredictionEngine()
    return () => {
      const dispose = disposeEngine
      disposeEngine = undefined
      dispose?.()
    }
  }, 'michengai-codex-ui: composer predictions engine')
```

</details>

**依据 4 · 源码核查**：[src/composer-plugin.ts:119-139](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/composer-plugin.ts#L119-L139)

状态请求触发重新协调。

<details>
<summary>查看原文（21行）</summary>

```text
  // 2. 状态端点
  ctx.effect(() => {
    const webServer = (ctx as any).webServer ?? (ctx as any).get?.('webServer')
    if (!webServer || typeof webServer.register !== 'function') return () => {}

    const disposeStatus = webServer.register({
      kind: 'exact',
      path: statusEndpoint,
      auth: 'anonymous',
      handler: (_request: any, response: any) => {
        const { disabled, decision } = reconcilePredictionEngine()
        response.writeHead(200, {
          'content-type': 'application/json; charset=utf-8',
          'cache-control': 'no-store',
        })
        response.end(JSON.stringify({
          enabled: !disabled,
          prediction: decision.allowed,
          ...(decision.conflictWith !== undefined ? { conflictWith: decision.conflictWith } : {}),
        }))
      },
```

</details>

**依据 5 · 源码核查**：[src/composer-prediction.ts:770-803](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/composer-prediction.ts#L770-L803)

真实人类/助手消息及可选工具摘要。

<details>
<summary>查看原文（34行）</summary>

```text
  for (const message of session.deriveMessages()) {
    if (message === null || typeof message !== 'object') continue
    const blocks = Array.isArray(message.content) ? message.content : []

    if (message.role === 'assistant' || isHumanUserMessage(message)) {
      const text = plainText(blocks)
      if (text !== '') {
        picked.push({ role: message.role, text: clip(formatHumanMessageText(message, text), MAX_MESSAGE_CHARS) })
      }
      if (message.role === 'assistant' && options.maxToolNotes > 0) {
        for (const block of blocks) {
          if (block === null || typeof block !== 'object' || block.type !== 'tool-call') continue
          const note = {
            name: typeof block.name === 'string' ? block.name : 'tool',
            input: clip(typeof block.arguments === 'string' ? block.arguments : '', 400),
            result: '',
            failed: false,
          }
          notes.push(note)
          if (typeof block.id === 'string' && block.id !== '') callsById.set(block.id, note)
        }
      }
      // DSH 工具结果以 tool-result block 形式存放在 message.content 中
      if (options.maxToolNotes > 0) {
        for (const block of blocks) {
          if (block === null || typeof block !== 'object' || block.type !== 'tool-result') continue
          const callId = typeof block.toolCallId === 'string' ? block.toolCallId : (typeof block.id === 'string' ? block.id : '')
          const resText = clip(extractToolResultText(block), 500)
          const note = callId !== '' ? callsById.get(callId) : undefined
          if (note !== undefined) {
            note.result = resText
            note.failed = block.isError === true
          } else {
            notes.push({ name: 'tool', input: '', result: resText, failed: block.isError === true })
```

</details>

**依据 6 · 源码核查**：[src/composer-prediction.ts:846-876](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/composer-prediction.ts#L846-L876)

带预算的上下文与续写草稿实际进入提示。

<details>
<summary>查看原文（31行）</summary>

```text
  const tail = picked.slice(-options.maxMessages)
  const kept = []
  let budget = options.maxChars
  for (let index = tail.length - 1; index >= 0; index -= 1) {
    const message = tail[index]
    if (message.text.length > budget) {
      if (budget > 200) kept.unshift({ role: message.role, text: `…${message.text.slice(-budget)}` })
      break
    }
    budget -= message.text.length
    kept.unshift(message)
  }

  const lines: string[] = [PREDICTION_LABELS.conversation, JSON.stringify(kept)]
  const recent = options.maxToolNotes > 0 ? notes.slice(-options.maxToolNotes) : []
  if (recent.length > 0) {
    lines.push('', PREDICTION_LABELS.tools)
    for (const note of recent) {
      const status = note.failed ? 'failed' : 'ok'
      const result = note.result === '' ? '' : ` result=${JSON.stringify(clip(note.result, 320))}`
      lines.push(`- ${note.name}(${clip(note.input, 320)}) -> ${status}${result}`)
    }
  }

  if (mode === 'continue') {
    lines.push('', PREDICTION_LABELS.draft, JSON.stringify(draft), '', PREDICTION_CUES.continue)
  } else {
    lines.push('', PREDICTION_CUES.next)
  }
  const lastAssistant = picked.filter((message: any) => message.role === 'assistant').at(-1)?.text ?? ''
  return { prompt: lines.join('\n'), lastAssistant }
```

</details>

**依据 7 · 源码核查**：[src/composer-prediction.ts:441-455](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/composer-prediction.ts#L441-L455)

由宿主模型接口真正取得行为并发出预测请求。

<details>
<summary>查看原文（15行）</summary>

```text
    let call: any
    try {
      call = await llm.prepareCall(callConfig, deadline.signal)
    } catch (error: any) {
      const msg = String(error?.message || error?.code || '')
      if (targetEffort !== undefined && (error?.code === 'UNSUPPORTED_REASONING_EFFORT' || msg.includes('does not support reasoning effort'))) {
        call = await llm.prepareCall(baseConfig, deadline.signal)
      } else {
        throw error
      }
    }
    const messages = [{ role: 'user', content: [{ type: 'text', text: built.prompt }] }]
    // `sessionId` 必须随请求下发：OpenCode 兼容网关按 `x-opencode-session` 头路由，
    // 缺失该头的辅助请求会被 400 拒绝（MissingSessionID），预测永远不会出现。
    for await (const chunk of call.stream({ ...call.config, messages, system, sessionId, purpose: 'composer-prediction', signal: deadline.signal })) {
```

</details>

#### 缺口

- 当前宿主的实时状态同步与模型实际计费未验证
  **影响**：不能保证两个插件装卸时无重复请求或额外费用
  **进一步探讨**：用无敏短草稿和受控线路验证状态变化及调用记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 侧栏菜单改动怎样适配新版和老版宿主？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

工作区菜单插入之前优先读取宿主的活动菜单对象。宿主提供可靠类型时，仅工作区菜单继续注入。旧宿主或没有对应服务时改读实际 DOM 菜单文案，先过滤属于工作区菜单的“归档所有会话”翻译，再用余下关键词判断是否误挂到普通会话菜单。这样能处理作者报告的新版本日语和俄语菜单含有会话词而被误判的场景，又保留旧宿主降级路径。兼容仍受宿主 DOM、支持语言和新菜单文案变化影响，不能从针对性分支推断所有本地设置都没有回归。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/sidebar/sections/index.ts:256-268](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/sidebar/sections/index.ts#L256-L268)

新版工作区菜单独有文案按多语言给出集合。

<details>
<summary>查看原文（13行）</summary>

```text
/** 宿主 0.2.3-alpha.4+ 在工作区菜单新增「归档所有会话」；日/俄文案含「セッション」「сеанс」，不可误判为会话菜单。 */
const WORKSPACE_ARCHIVE_ALL_SESSIONS_LABELS = new Set([
  '归档所有会话',
  'Archive all sessions',
  'すべてのセッションをアーカイブ',
  'Archivar todas las sesiones',
  'Archiver toutes les sessions',
  'Alle Sitzungen archivieren',
  'Архивировать все сеансы',
  'Arquivar todas as sessões',
])

export function observeWorkspaceSections(
```

</details>

**依据 2 · 源码核查**：[src/client/sidebar/sections/index.ts:2099-2135](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/sidebar/sections/index.ts#L2099-L2135)

先用宿主类型，缺失后再用 DOM 判断。

<details>
<summary>查看原文（37行）</summary>

```text
    // 严密防线：优先读取宿主 0.2.3+ 原生 contextMenus.active 目标类型；若不可用（0.2.2 宿主或纯 DOM 场景），
    // 再检查菜单项文案，剔除工作区「归档所有会话」多语言文案后判定是否为会话菜单。此选项专属项目文件夹。
    let activeKind: string | undefined
    try {
      const menusService = (ctx as unknown as { get?: (name: string) => unknown }).get?.('contextMenus') as
        | { active?: { getSnapshot?: () => { kind?: string } | null } }
        | undefined
      const snapshot = menusService?.active?.getSnapshot?.()
      if (snapshot !== null && snapshot !== undefined && typeof snapshot.kind === 'string') {
        activeKind = snapshot.kind
      }
    } catch {
      // 旧版宿主或测试替身未提供 contextMenus.active 时回退下方的 DOM 文案判定。
    }
    if (activeKind !== undefined && activeKind !== 'workspace') {
      assigningWorkspaceId = undefined
      return
    }
    if (activeKind !== 'workspace') {
      const menuItemsText = Array.from(menu.querySelectorAll('button[role="menuitem"]'))
        .map(b => (b.textContent ?? '').replace(/\s+/g, ' ').trim())
        .filter(label => !WORKSPACE_ARCHIVE_ALL_SESSIONS_LABELS.has(label))
        .join(' ')
      if (
        menuItemsText.includes('置顶会话') ||
        menuItemsText.includes('分叉会话') ||
        menuItemsText.includes('删除会话') ||
        menuItemsText.includes('Session ID') ||
        menuItemsText.includes('移动到工作区') ||
        /\b(session|fork|sitzung|séance|сесси|сеанс|sessão|sesión)\b/i.test(menuItemsText) ||
        menuItemsText.includes('セッション') ||
        menuItemsText.includes('сеанс') ||
        menuItemsText.includes('sesión')
      ) {
        assigningWorkspaceId = undefined
        return
      }
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.zh-CN.md:3-7](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/CHANGELOG.zh-CN.md#L3-L7)

作者明确兼容问题和受影响版本。

```text
## [2.4.18] - 2026-12-07

- **兼容 DeepSeek Harness `0.2.3-alpha.4` 并保持对 `0.2.2-rc.1+` 老版本宿主的支持**：
  - 修复在 DeepSeek Harness `0.2.3-alpha.4` 的部分语言（如日语、俄语）环境下，工作区右键/更多菜单因包含新增的「归档所有会话」选项而被误判、导致「置顶」与「分区」菜单项未显示的问题；
  - 保持对 `0.2.2-rc.1` 及以上 `0.2.x` 宿主版本的完整兼容，并同步更新多语言 README 中的宿主兼容性验证说明。
```

#### 缺口

- 实际日语、俄语、多版本菜单没有运行核验
  **影响**：无法断言所有定制宿主布局继续操作
  **进一步探讨**：在试用环境核对工作区和普通会话菜单的显示与点击

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 玻璃主题的改动清理哪些界面影响？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

固定路径将应用设置材质的节点从广义弹窗收窄到预设角色结构，排除页面 body，跟踪本轮仍满足选择器的节点，旧节点不再匹配时移除属性。输入卡片的视觉层是另一个标记，避免把所有过渡效果套在整个对话。版本说明另区分浮动材质与兼容模式，主题仍依赖宿主 DOM 结构及平台提供的背景支持。新增清理检查降低第三方页关闭弹窗后残留样式的可能性，是否能完整恢复可点击区域和原生会话排版仍须在相同平台输入、切换、关闭模式反复观察。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/theme/glass-seams.ts:61-93](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/theme/glass-seams.ts#L61-L93)

收窄角色选择器、不修改 body 以及同步移除失配标记。

<details>
<summary>查看原文（33行）</summary>

```text
  // ⚠ 排除 body 与非模态遮罩容器（Issue #102、Issue #129）：
  // 宿主设置壳（SettingsPanel）与通用弹窗（Modal）外层均为 [role="presentation"]，
  // 第三方插件页根（如 dsh-super-kanban 的 .sk-page）及窄屏侧栏列也可能直接挂载
  // [role="dialog"][aria-modal="true"]；限定到 [role="presentation"] 并开启 sync 清理，
  // 避免误伤第三方页面或弹窗卸载后残留半透明样式。
  {
    attribute: 'data-dsh-glass-settings',
    selector: '[role="presentation"]:has(> [role="dialog"][aria-modal="true"])',
    sync: true,
  },
]

function stamp(seam: Seam): void {
  const matched = seam.sync ? new Set<Element>() : undefined
  if (seam.first) {
    const el = document.querySelector(seam.selector)
    if (el !== null && el !== document.body) {
      matched?.add(el)
      if (!el.hasAttribute(seam.attribute)) el.setAttribute(seam.attribute, '')
    }
  } else {
    for (const el of document.querySelectorAll(seam.selector)) {
      if (el !== document.body) {
        matched?.add(el)
        if (!el.hasAttribute(seam.attribute)) el.setAttribute(seam.attribute, '')
      }
    }
  }
  if (!matched) return
  for (const el of document.querySelectorAll(`[${seam.attribute}]`)) {
    if (el !== document.body && !matched.has(el)) el.removeAttribute(seam.attribute)
  }
}
```

</details>

**依据 2 · 源码核查**：[src/client/theme/glass-seams.ts:95-105](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/theme/glass-seams.ts#L95-L105)

输入卡材质层有独立 DOM 节点。

<details>
<summary>查看原文（11行）</summary>

```text
const COMPOSER_SURFACE_ATTRIBUTE = 'data-dcu-glass-composer-surface'

function stampAll(): void {
  for (const seam of SEAMS) stamp(seam)
  for (const card of document.querySelectorAll('[data-composer-card]')) {
    if (card.querySelector(`:scope > [${COMPOSER_SURFACE_ATTRIBUTE}]`)) continue
    const surface = document.createElement('div')
    surface.setAttribute(COMPOSER_SURFACE_ATTRIBUTE, '')
    surface.setAttribute('aria-hidden', 'true')
    card.prepend(surface)
  }
```

</details>

**依据 3 · 源码核查**：[src/client/theme/glass.ts:47-56](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/theme/glass.ts#L47-L56)

macOS 主区与 compat 样式差异的接线。

<details>
<summary>查看原文（10行）</summary>

```text
  // macOS Desktop 宿主在 html[data-platform=darwin] body 声明了 background: transparent（特异度 0,1,2），
  // 会压过上游的 [data-dsh-glass] body（0,1,1），使云母浮动模式透明掉 centerCol 后主区域透出系统灰底（Issue #128）。
  // 为云母浮动模式补充 html[data-dsh-glass][data-dsh-glass-float] > body（0,2,2）稳定压过宿主透明规则，
  // 同时保留原 [data-dsh-glass] body（0,1,1），让 macOS compat 模式维持原生侧栏 vibrancy 透视（centerCol 仍由宿主铺底）。
  .replaceAll(
    '[data-dsh-glass] body,[data-dsh-glass] [data-dsh-glass-ground-sample]{',
    'html[data-dsh-glass][data-dsh-glass-float] > body,[data-dsh-glass] body,[data-dsh-glass] [data-dsh-glass-ground-sample]{',
  )
  .replaceAll('[data-dsh-glass-float] [data-composer-card]:before', '[data-dsh-glass-float] [data-composer-card] > [data-dcu-glass-composer-surface]')
  .replaceAll('[data-dsh-glass-compat] [data-composer-card]:before', '[data-dsh-glass-compat] [data-composer-card] > [data-dcu-glass-composer-surface]')
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.zh-CN.md:20-32](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/CHANGELOG.zh-CN.md#L20-L32)

作者报告的新版本侧栏、弹窗和底部布局问题。

<details>
<summary>查看原文（13行）</summary>

```text
## [2.4.16] - 2026-12-03

- **修复 macOS 云母浮动模式下主区域底色未正常铺设的问题（Issue #128）**：
  - 修复在 macOS 桌面端开启云母（Mica）浮动玻璃模式时，主会话区背景未覆盖为玻璃渐变底色而透出系统底层灰底的问题，同时在平铺（compat）模式下继续保留原生侧栏透视效果。
- **修复玻璃质感下第三方插件页面与抽屉异常变透明的问题（Issue #129）**：
  - 修复开启玻璃质感与云母外观后，在第三方插件页面（如任务看板）打开详情抽屉或模态弹窗时，抽屉背景变成无模糊半透明并透出底层文字、且关闭后整页卡片仍保持半透明的问题；
  - 同时避免窄屏窗口下打开与收起侧栏抽屉时对侧栏背景样式造成多余影响，保留原生设置窗口及弹窗原有玻璃质感不变。

## [2.4.15] - 2026-12-02

- **保持云母浮动模式下会话面板底部操作完整可见与可点击（PR #126，感谢 @ACGNnsj）**：
  - 修复开启云母（Mica）浮动玻璃模式并在对话中展开会话面板（如后台任务面板）时，面板底部延伸进输入区域下方，导致末行条目及底部「收起」等操作被输入框遮挡、无法点击的问题；
  - 现已为对话区内的浮动会话面板收窄最大可视高度，使其底部稳定停在输入栏上方并保留留白，同时保持平铺模式与其余独立面板的原有高度和自适应折叠外观不变。
```

</details>

#### 缺口

- 真实桌面渲染、焦点与第三方页面未独立核验
  **影响**：不能推断所有宿主动态布局及主题都可恢复
  **进一步探讨**：在目标模式和同类弹窗上执行开闭、输入与切回原布局的比较

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 先启用什么，如何验证可退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合匹配版本 DSH 的个人用户在隔离浏览器或 profile 试用一次历史召回。先关内置预测，用一段无敏、需要反复修订的输入比较手工查找和快捷召回，记录完成操作次数、历史打开范围和清理后的现象。再单独测试侧栏和设置时，可以比较工作区菜单能否正常操作、关闭主题后默认设置能否打开。退出时停用对应增强后检查原生输入、菜单和视图是否仍可用；如浏览器持久记录不应保留，要按存储边界核查而非只看按钮关闭。长对话启用真实模型预测可能有额外请求和费用，这不属于初次历史试用需要的条件。

可检验的假设是，在不需要跨重启复用时，采用只保留当次会话的历史能力能保住大部分召回便利，并减少旧输入复制到新会话的风险。分别对内存与浏览器持久历史检查误召回、找回时间和重启后的可见项。若主要价值依赖跨重启找回，或内存方式显著增加重录成本，则应用场景需要收窄。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/composer/InputHistoryDock.tsx:110-129](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/composer/InputHistoryDock.tsx#L110-L129)

浏览器不可用时可用内存和独立卸载入口。

<details>
<summary>查看原文（20行）</summary>

```text
export function registerInputHistory(ctx: Context): () => void {
  let storage: Storage | undefined
  try { storage = window.localStorage } catch { console.warn('[michengai-codex-ui] 浏览器存储不可用，使用内存输入历史。') }
  const history = new InputHistory(storage)
  const seen = new WeakMap<object, number>()
  const stopScope = observeHistoryScope()
  function Dock(props: PropsRuntime<'conversation.input.dock'>) {
    return <InputHistoryDock ctx={ctx} sessionId={props.session.sessionId} history={history} seen={seen} />
  }
  const unregisterDock = ctx.slots.inject('conversation.input.dock', () => ctx.slots.register({
    name: 'conversation.input.dock', id: 'codex-ui-input-history', order: -100,
  }, Dock))
  const unregisterHint = ctx.slots.inject('conversation.input.dock', () => ctx.slots.register({
    name: 'conversation.input.dock', id: 'codex-ui-input-history-hint', order: -100, locale: NS,
  }, InputHistoryHint))
  return () => {
    stopScope()
    unregisterDock()
    unregisterHint()
  }
```

</details>

**依据 2 · 源码核查**：[src/client/composer/input-history.ts:26-44](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/composer/input-history.ts#L26-L44)

已经保存输入的本地条目及裁剪规则。

<details>
<summary>查看原文（19行）</summary>

```text
  list(scope: string): readonly string[] { return this.scopes.get(scope) ?? [] }
  add(scope: string, text: string): void {
    if (!text.trim() || text.length > 8_000) return
    const previous = this.scopes.get(scope) ?? []
    if (previous.at(-1) === text) return
    this.scopes.delete(scope)
    this.scopes.set(scope, [...previous, text].slice(-this.limit))
    while (this.scopes.size > MAX_SCOPES) this.scopes.delete(this.scopes.keys().next().value!)
    let serialized = JSON.stringify(Object.fromEntries(this.scopes))
    while (serialized.length > MAX_STORAGE_LENGTH && this.scopes.size) {
      const oldest = this.scopes.keys().next().value!
      const entries = this.scopes.get(oldest)!
      entries.shift()
      if (!entries.length) this.scopes.delete(oldest)
      serialized = JSON.stringify(Object.fromEntries(this.scopes))
    }
    try { this.storage?.setItem(HISTORY_KEY, serialized) }
    catch { this.warn('输入历史无法保存到浏览器，本次仍可使用。') }
  }
```

</details>

**依据 3 · 源码核查**：[src/composer-plugin.ts:53-67](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/composer-plugin.ts#L53-L67)

预测可以独立关闭。

<details>
<summary>查看原文（15行）</summary>

```text
/**
 * 判定站点级是否允许启用内置输入预测：
 * - 显式配置 `prediction: false` 时直接关闭；
 * - 显式配置 `prediction: true` 时允许覆盖并开启；
 * - 未显式配置时，若同 Profile 已启用 `dsh-composer-predictions` 则自动避让关闭，避免双插件同槽竞态与重复 token 消耗。
 */
export function resolvePredictionDecision(config: ComposerPluginConfig | undefined, ctx?: Context): PredictionDecision {
  if (config !== null && typeof config === 'object') {
    if (config.prediction === false) return { allowed: false }
    if (config.prediction === true) return { allowed: true }
  }
  const conflictWith = detectExternalPredictionPlugin(undefined, ctx)
  if (conflictWith !== undefined) return { allowed: false, conflictWith }
  return { allowed: true }
}
```

</details>

**依据 4 · 源码核查**：[src/client/theme/glass-seams.ts:81-93](https://github.com/MichengAI/dsh-codex-ui/blob/cf7c6f92d8e6e76a19050975d8dac364bf736a0f/src/client/theme/glass-seams.ts#L81-L93)

样式有具体清理行为，可作为恢复验收线索。

<details>
<summary>查看原文（13行）</summary>

```text
  } else {
    for (const el of document.querySelectorAll(seam.selector)) {
      if (el !== document.body) {
        matched?.add(el)
        if (!el.hasAttribute(seam.attribute)) el.setAttribute(seam.attribute, '')
      }
    }
  }
  if (!matched) return
  for (const el of document.querySelectorAll(`[${seam.attribute}]`)) {
    if (el !== document.body && !matched.has(el)) el.removeAttribute(seam.attribute)
  }
}
```

</details>

#### 缺口

- 真实输入节时、跨会话误召回及可访问性未实测
  **影响**：避免把界面变化说成操作收益
  **进一步探讨**：用普通任务对照两种保存边界及禁用前后的宿主行为

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
