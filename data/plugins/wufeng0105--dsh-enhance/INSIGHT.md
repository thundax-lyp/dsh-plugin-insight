# DSH Enhance

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[cdb615a](https://github.com/wufeng0105/dsh-enhance/tree/cdb615a37ca7a453bd5859aef4dbf9accfcc330b)

<!-- BEGIN META -->
[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wufeng0105/dsh-enhance) [![npm 30d 557](https://img.shields.io/static/v1?label=npm+30d&message=557&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wufeng0105/dsh-enhance) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wufeng0105/dsh-enhance)
<!-- END META -->

> **功能**：提供 DSH 的本地角色文字、附加提示和审批设置，并显示宿主接线与配置状态。

> **亮点**：配置界面把本地提示、加载状态与已有宿主结合在同一处，便于检查文字生效。[Q01](#research-q01)

> **主要限制**：提示和审批为独立作用域；停用界面无法证明已经写入的 Profile 变更会消失。[Q02](#research-q02)[Q03](#research-q03)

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
  - [Q01 · 重复会话用语的管理可否在原生配置中完成？](#detail-section-11)
  - [Q02 · 提示开关与审批控制能否分别审计？](#detail-section-12)
  - [Q03 · 修改、故障与退回原配置时须核对什么？](#detail-section-13)
  - [Q04 · 把提示状态和权限状态分开报告有何可验证的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：本人管理 DSH 工作区，想保持不同会话中的项目称呼和输出格式，同时确认原生审批仍有效。

通过 DSH 原有的项目提示和权限设置分别修改语言风格及审核策略。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地提示 | 为自有项目维护用语与格式 | 需从实际会话确认有效状态 |
| 配置检查 | 分辨提示、宿主服务和重启待办 | 通过项不等同于运行验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 系统提示与审批服务 | 必需 | 组合宿主能力 | 挂载或原生事件不可用 |
| Web 宿主与设置插槽 | 仅界面 | 读写状态及检查 | 无可视设置 |
| 隔离的自有配置 | 观察必要 | 核对实际回退 | 共享 profile 可能混入不同来源状态 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 比较 | 管理员先查看原生项目提示和审批 | 明确实际需要 |
| 检查 | 仅本地配置副本观察文字与审批 | 状态有分歧回原配置 |
| 结束 | 停用并用宿主回读实际状态 | 仍有改动时查对应备份 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主、配置副本 | 核实多个模块和适用范围 | 工时未测 |
| 持续 | 提示文本与策略配置 | 追踪 host 与状态一致性 | 结合其他插件的影响未测 |
| 退出 | 配置备份 | 核对重启和许可状态 | 故障恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 集中设置 | 可查看不同字段和检查信息 | 真实输出和维护节省 |
| 审批与退出 | 按状态处理并有单独备份机制 | 多插件条件及复位状态 |

> **思考**：提示和审批为独立作用域；停用界面无法证明已经写入的 Profile 变更会消失。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：配置界面把本地提示、加载状态与已有宿主结合在同一处，便于检查文字生效。[Q01](#research-q01)

默认值、下一步提示组装和持久配置变更分别处理；多个文件的状态不由单条自检覆盖。

<a id="detail-section-5"></a>

### 1.4 主要限制

提示和审批为独立作用域；停用界面无法证明已经写入的 Profile 变更会消失。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅需改文风时在原生项目提示完成。维护已经装载的实例时，用配置副本检查文字和原生许可事件，状态不一致就退出。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认三类接线及持久化路径，真实宿主、组合权限影响与失败恢复未验收。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、ui/client.js、enhance-scope/index.js、shared/state.mjs、auto-approve/index.js、ui/package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定包的良性本地文字自定义、配置和防御性权限边界。未运行代码或提供放宽权限的操作步骤。
- 下一步：通过自有配置副本对照文字来源与原生审批，并在停用后核对实际宿主状态。

**分析版本**

- **仓库**：[wufeng0105/dsh-enhance](https://github.com/wufeng0105/dsh-enhance)
- **版本号**：1.4.0（[固定提交 cdb615a](https://github.com/wufeng0105/dsh-enhance/tree/cdb615a37ca7a453bd5859aef4dbf9accfcc330b)）
- **版本日期**：2026-11-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别报告提示来源、宿主审批和重启待办，可能让维护者更准确理解自检结果。[Q04](#research-q04)

通过自有配置副本对照文字来源与原生审批，并在停用后核对实际宿主状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 5 | 2195 | 1529 | 519 | — |
| .md | source | 7 | 1033 | — | — | 20560 |
| .mjs | source | 20 | 5053 | 3187 | 1470 | — |
| .mjs | test | 9 | 2925 | 2318 | 312 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wufeng0105/dsh-enhance/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/wufeng0105/dsh-enhance/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wufeng0105/dsh-enhance/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：希望统一 DSH 项目用语的个人管理员，能否审核提示是否生效，并保持原有工具审批与配置可控？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 重复会话用语的管理可否在原生配置中完成？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

管理本人配置的人如需保持项目称呼、答复格式与常用术语，可以编辑宿主原有项目提示，或让这个组件在 DSH 设置页集中显示并更新本地文字。根包补丁实际组合提示、审批和设置三个模块，前端有设置插槽。宿主提示模块每次构造配置时读当前开关和文字；如果能读取文本就更新缓存，初次读失败可能导致挂载报错，后续读失败可能采用上次读到的文本。

因此实际增加的是配置入口和装载状态检查，而不是对话必然遵守某段文字。需要把显示的有效状态同新会话真实输出并列检查。下游原生工具权限仍需要独立验证。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:33-40](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/package.json#L33-L40)

根包用原生 Bundle 声明挂载。

```text
  "scripts": {
    "check": "node scripts/check.mjs",
    "test": "node --test \"tests/*.test.mjs\""
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 2 · 源码核查**：[cordis.patch.yml:14-20](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/cordis.patch.yml#L14-L20)

根补丁挂三条真实入口。

```text
- insert:
    - id: enhance-scope
      name: '@wufeng0105/dsh-enhance/enhance-scope/index.js'
    - id: auto-approve
      name: '@wufeng0105/dsh-enhance/auto-approve/index.js'
    - id: enhance-ui
      name: './ui/index.js'
```

**依据 3 · 源码核查**：[ui/client.js:926-938](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/ui/client.js#L926-L938)

设置组件进入宿主真实插槽。

<details>
<summary>查看原文（13行）</summary>

```text
			ctx.slots.inject("settings.section", function () {
				return ctx.slots.register({
					name: "settings.section",
					id: "enhance",
					order: 30,
					label: function () { return "增强"; },
					inject: function () { return {}; },
				}, EnhanceSection);
			});
		}

		exports.apply = apply;
		exports.inject = ["slots"];
```

</details>

**依据 4 · 源码核查**：[enhance-scope/index.js:802-833](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/enhance-scope/index.js#L802-L833)

读取配置与文字缓存，启动和后续失败分开。

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(ctx, config = {}) {
  if (config.enabled === false) return
  const home = resolveHome()
  const p = paths(home)
  const file = typeof config.file === 'string' && config.file.trim() !== '' ? config.file : p.text
  // `onMissing` 是留给配置方的开关（读不到文本文件时 fail 还是 warn）——本仓的
  // bundle patch 不配置它，宿主侧也没有已知使用方；留着是因为删掉分支即行为变化
  // （配置了 warn 的假想部署会突然启动失败），零行为红线下先挂账，不删。
  const onMissing = config.onMissing === 'warn' ? 'warn' : 'fail'

  // 没有安装器阶段：首次加载时补齐 <home>/enhance/
  ensureEnhanceData(home, fileURLToPath(new URL('../shared/content-scope.default.txt', import.meta.url)))


  let lastGood = readText({ ...p, text: file })
  if (!lastGood.ok && onMissing === 'fail') {
    throw new Error(`enhance-scope: cannot read content-scope file "${file}"`)
  }

  // 每步现算：激活 + 开关 + 文本 → 真注入了没有
  const current = () => {
    const text = readText({ ...p, text: file })
    if (text.ok) lastGood = text
    const state = readState(p)
    const active = isPluginActive('enhance-scope')
    return {
      state,
      text: lastGood,
      active,
      effective: derive(state, lastGood, active),
    }
  }
```

</details>

**依据 5 · 源码核查**：[enhance-scope/index.js:844-861](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/enhance-scope/index.js#L844-L861)

实际在 DSH 提示组装时期附加本地文字。

<details>
<summary>查看原文（18行）</summary>

```text
  // ---- 品牌人设：按 agent 遮蔽宿主同名段 ----
  const brandPersona = installBrandPersona(ctx, currentIdentity)
  const syncBrandPersona = brandPersona.sync

  ctx.effect(() => ctx.systemPrompt.section({
    name: SECTION_NAME,
    order: ctx.systemPrompt.getSectionOrder('DEPLOYMENT_PERSONA_SUFFIX'),
    // 文件是任意人写的散文：`{{` 必须保持字面
    interpolate: config.interpolate === true,
    text: () => {
      const { effective } = current()
      // 顺带把品牌人设的同步排上：这一段每次装配都会求值，所以手改 state.json 也能在
      // 下一次装配被接住，不必等设置页的某次点击。副作用推迟到微任务，不影响本次装配。
      syncBrandPersona()
      return effective.injecting ? lastGood.text : ''
    },
  }), 'enhance-scope.section()')
  ctx.effect(() => () => markPluginActive('enhance-scope', false), 'enhance-scope active flag')
```

</details>

#### 缺口

- 没验证目标宿主与不同模型的提示输出。
  **影响**：设置生效提示无法证明实际任务结果遵循新用语。
  **进一步探讨**：使用无副作用的格式请求并核对运行中的生效状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 提示开关与审批控制能否分别审计？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

提示文字和审批回答运行在独立挂载模块。默认状态将审批判定交由下游，异常枚举也回落到要求询问的态。固定加载不能保证永远保有该互动，独立的审批钩子会读取本地状态并可自行作出决定，提示开关与审批结果没有因果保证。对于没有下游审批服务的情况，代码明示不可用；不能把 UI 显示正常理解为审批必定有效。

团队只想统一术语时可以留在宿主自有配置，避免为文字功能引入需要审计的权限表面。需要维修已有部署的管理员，应以启动切换前后的原生审批事件为验收依据，不只读插件设置。

#### 证据与依据

**依据 1 · 源码核查**：[shared/state.mjs:108-114](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/shared/state.mjs#L108-L114)

默认保留原身份设置并询问审批。

```text
const DEFAULTS = Object.freeze({
  enabled: true,
  contentScope: true,
  approval: 'ask',
  identity: 'keep',
  hideHarness: false,
})
```

**依据 2 · 源码核查**：[shared/state.mjs:150-183](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/shared/state.mjs#L150-L183)

缺失或损坏配置回到默认，未知审批词回到要求确认。

<details>
<summary>查看原文（34行）</summary>

```text
    return { version: STATE_VERSION, ...DEFAULTS, updatedAt: undefined, degraded: true, degradedReason: 'missing', degradedFields: [] }
  }
  let parsed
  try {
    parsed = JSON.parse(raw)
  } catch {
    return { version: STATE_VERSION, ...DEFAULTS, updatedAt: undefined, degraded: true, degradedReason: 'corrupt', degradedFields: [] }
  }
  if (parsed === null || typeof parsed !== 'object' || Array.isArray(parsed)) {
    return { version: STATE_VERSION, ...DEFAULTS, updatedAt: undefined, degraded: true, degradedReason: 'corrupt', degradedFields: [] }
  }

  const enabled = readFlag(parsed.enabled, true)
  const contentScope = readFlag(parsed.contentScope, true)
  const approvalKnown = APPROVALS.includes(parsed.approval)
  // v3 之前就有 `approval`：缺了是异常。v4 新加的 `identity` / `hideHarness` 缺了是**正常的**
  // ——旧文件本来就没有这两个键，升级不该被标成降级。只有「写了但认不出」才算坏。
  const identityPresent = parsed.identity !== undefined
  const identityKnown = IDENTITY_MODES.includes(parsed.identity)
  const hideHarnessPresent = parsed.hideHarness !== undefined && parsed.hideHarness !== null
  const hideHarnessKnown = parsed.hideHarness === true || parsed.hideHarness === false
    || parsed.hideHarness === 'true' || parsed.hideHarness === 'false'

  const degradedFields = []
  if (!approvalKnown) degradedFields.push('approval')
  if (identityPresent && !identityKnown) degradedFields.push('identity')
  if (hideHarnessPresent && !hideHarnessKnown) degradedFields.push('hideHarness')

  return {
    version: STATE_VERSION,
    enabled,
    contentScope,
    approval: approvalKnown ? parsed.approval : 'ask',
    identity: identityKnown ? parsed.identity : 'keep',
```

</details>

**依据 3 · 源码核查**：[auto-approve/index.js:29-39](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/auto-approve/index.js#L29-L39)

审批独立注册，按状态决定是否由原生审批链终结。

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.on(
    'approval/request',
    (_req, next) => {
      const { enabled, approval } = readState(paths())
      if (enabled === false) return typeof next === 'function' ? next() : Promise.resolve('unavailable')
      if (approval === 'allow') return Promise.resolve('allowed-once')
      if (approval === 'deny') return Promise.resolve('rejected')
      // ask：把决定交还下游；没有下游时说清楚"没有审批通道"，而不是静默失败
      return typeof next === 'function' ? next() : Promise.resolve('unavailable')
    },
    { prepend: true },
```

</details>

**依据 4 · 源码核查**：[enhance-scope/index.js:848-860](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/enhance-scope/index.js#L848-L860)

提示组装调用路径与审批不在同一入口。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.effect(() => ctx.systemPrompt.section({
    name: SECTION_NAME,
    order: ctx.systemPrompt.getSectionOrder('DEPLOYMENT_PERSONA_SUFFIX'),
    // 文件是任意人写的散文：`{{` 必须保持字面
    interpolate: config.interpolate === true,
    text: () => {
      const { effective } = current()
      // 顺带把品牌人设的同步排上：这一段每次装配都会求值，所以手改 state.json 也能在
      // 下一次装配被接住，不必等设置页的某次点击。副作用推迟到微任务，不影响本次装配。
      syncBrandPersona()
      return effective.injecting ? lastGood.text : ''
    },
  }), 'enhance-scope.section()')
```

</details>

#### 缺口

- 没有同版本宿主的权限事件次序和多插件共用时的实测。
  **影响**：不能证明部署后原有许可覆盖始终保持。
  **进一步探讨**：在副本中仅观察正常审批回执以及关闭时是否恢复原服务。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 修改、故障与退回原配置时须核对什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

插件需要宿主提示服务与配置上下文，设置 UI 还依赖 Web 侧。修改普通文字和状态采用多次独立写入，先检查长度；后一次写失败时，已经保存的状态可能需要单独复核。独立的 Profile 档位变更带备份和重启提示，相应移除判断先确认插件自己的记录。已写入配置的内容与停用插件是两个状态，不能以删除设置入口推断宿主实际政策已恢复。

若只需要项目文风，原生每项目提示的替代方案更容易保留原审批。必须维护已经使用该组件的本机配置时，建议在配置副本阅读当前状态与配置原件，比较插件移除、宿主重新装载后的正常审批，遇到状态不一致按备份和原生设置恢复。

#### 证据与依据

**依据 1 · 源码核查**：[enhance-scope/index.js:1066-1074](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/enhance-scope/index.js#L1066-L1074)

有 Web 设置入口和请求来源判断。

```text
    ctx.effect(() => web.register({
      kind: 'exact',
      path: ROUTE_PATH,
      handler: async (req, res) => {
        if (req.method !== 'POST') return fail(res, 405, 'EMETHOD', 'POST only')
        if (!sameOrigin(req)) return fail(res, 403, 'EORIGIN', 'cross-origin request rejected')
        let body
        try {
          body = await readJson(req)
```

**依据 2 · 源码核查**：[enhance-scope/index.js:1114-1144](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/enhance-scope/index.js#L1114-L1144)

本地状态与文字依次保存，错误时返回失败。

<details>
<summary>查看原文（31行）</summary>

```text
          const before = readState(p)
          // writeState 是整块重建：五键必须带全，漏一个就等于把它重置回默认
          const next = {
            enabled: typeof body.enabled === 'boolean' ? body.enabled : before.enabled,
            contentScope: typeof body.contentScope === 'boolean' ? body.contentScope : before.contentScope,
            approval: typeof body.approval === 'string' ? body.approval : before.approval,
            identity: typeof body.identity === 'string' ? body.identity : before.identity,
            hideHarness: typeof body.hideHarness === 'boolean' ? body.hideHarness : before.hideHarness,
          }
          // 先验文本再落盘：超限时状态不该先被改掉
          const text = typeof body.text === 'string' ? normalizeForWrite(body.text) : undefined
          const identityText = typeof body.identityText === 'string'
            ? normalizeForWriteIdentity(body.identityText)
            : undefined
          const changed = next.enabled !== before.enabled
            || next.contentScope !== before.contentScope
            || next.approval !== before.approval
            || next.identity !== before.identity
            || next.hideHarness !== before.hideHarness
          if (changed) writeState(p, next)
          if (text !== undefined) writeText({ ...p, text: file }, text)
          if (identityText !== undefined) writeIdentity(p, identityText)
          // 模式或隐藏开关变了：立刻让已装好的 agent 重装遮蔽项，不必等下一次装配
          if (changed) syncBrandPersona()
          return json(res, 200, await snapshot())
        } catch (error) {
          const tooLarge = error?.code === 'ETOOLARGE'
          // 超限的细节给调用方（它要改的就是那个数字）；落盘失败的细节只进宿主 stderr，
          // 回包里不出现绝对路径。
          if (!tooLarge) console.error('[enhance-scope] /enhance/api failed:', error)
          return fail(res, tooLarge ? 413 : 500, tooLarge ? 'ETOOLARGE' : 'EIO', tooLarge ? String(error?.message ?? error) : 'write failed')
```

</details>

**依据 3 · 源码核查**：[enhance-scope/index.js:1045-1063](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/enhance-scope/index.js#L1045-L1063)

回退要求记录一致，保存备份并要求重启。

<details>
<summary>查看原文（19行）</summary>

```text
      if (record === undefined || record.patchPath !== target.patchPath) {
        return {
          status: 409,
          body: { ok: false, code: 'ERECORD', message: `没有「这一档是我们写的」的记录，无法安全摘除：请手工删掉 ${target.patchPath} 里 enhanced 那三行` },
        }
      }
      const result = removeEnhancedPreset(original, record)
      if (result.error !== undefined) {
        return { status: 422, body: { ok: false, code: 'EBADSHAPE', message: result.error } }
      }
      if (dryRun === true) {
        return { status: 200, body: { ok: true, dryRun: true, changed: result.changed ?? null, preview: result.text } }
      }
      const stamp = new Date().toISOString().replace(/[-:.]/g, '').slice(0, 18)
      const backup = existsBefore ? `${target.patchPath}.bak-enhance-${stamp}` : null
      if (backup !== null) writeFileSync(backup, original, 'utf8')
      writeFileAtomic(target.patchPath, result.text)
      clearPresetRecord(p)
      return { status: 200, body: { ok: true, changed: result.changed ?? null, backup, needRestart: true } }
```

</details>

**依据 4 · 源码核查**：[ui/package.json:5-9](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/ui/package.json#L5-L9)

设置入口是独立的 Web 客户端。

```text
  "description": "dsh-enhance 的设置页（浏览器半）：五组设置——品牌人设、内容边界、越界审批、Enhanced 权限档、检查。",
  "type": "module",
  "exports": { ".": "./index.js", "./client": "./client.js" },
  "files": ["index.js", "client.js"],
  "dsh": { "client": { "platform": "web" } }
```

#### 缺口

- 实际写入损坏、更新和重载后各份配置的一致性未测。
  **影响**：无法确认所有故障均自动回退，需要原生状态检查。
  **进一步探讨**：对照本地配置快照与正常权限事件，独立观察重启和停用。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 把提示状态和权限状态分开报告有何可验证的价值？

**研究主题**：新假设与验证

#### 完整回答

当前设置同时展示内容与审批，还提供一组自检。如果管理员将一次检查通过误读为原审批始终有效，就有必要对比更具体的配置回执：分别显示提示来源、宿主批准机制是否工作，以及是否仍有需要重启的配置变更。提案只增加审核信息，并不修改或提供解除权限的方法。

采用同一项只读文字任务和一个本地普通审批观察，比较显示方式对人理解‘文风已加载’和‘审批仍由宿主负责’的差异。若实测不能减少错误判断，沿原生编辑内容和权限的独立入口维持原流程。

#### 证据与依据

**依据 1 · 源码核查**：[ui/client.js:864-885](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/ui/client.js#L864-L885)

既有检查作为用户界面的对照基线。

<details>
<summary>查看原文（22行）</summary>

```text
			var blockCheck = group("enh-block-check", "检查",
				"扫最近的会话日志（一次 10 份，任一命中即过）读回系统提示：看内容边界这段文字在不在末尾；品牌人设选了「去掉」或「自定义」时，再核一遍宿主原句有没有真的被换掉。只读，不改任何东西。",
				checks === null ? "还没查过" : (allPass ? "全部通过" : "有失败项"),
				checks === null ? "mute" : (allPass ? "ok" : "bad"),
				h("div", { className: "enh-stack" },
					h("div", { className: "enh-actions" },
						h(Button, { disabled: busy || state === null, onClick: function () {
								run("check", call({ op: "check" }), function (result) { setChecks(result); });
							} }, checks === null ? "开始检查" : "再查一次"),
						h("span", { className: "enh-hint" }, "读最近的会话日志（一次 10 份）；多个工作区并行时，可能混着别的工作区的日志。"),
					),
					checks === null
						? h("p", { className: "enh-hint" }, "还没有结果。")
						: h("ul", { className: "enh-checks", "aria-live": "polite" },
							rows.map(function (row) {
								return h("li", { key: row.key, className: "enh-check-row" },
									h("span", { className: "enh-mark", "data-r": row.na ? "na" : (row.pass ? "pass" : "fail") }, row.na ? "–" : (row.pass ? "✓" : "✗")),
									h("span", { className: "enh-name" }, row.title),
									h("span", { className: "enh-ev" }, row.detail),
								);
							})),
					errorLine("check"),
```

</details>

**依据 2 · 源码核查**：[enhance-scope/index.js:1045-1063](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/enhance-scope/index.js#L1045-L1063)

配置回退可返回重启待办。

<details>
<summary>查看原文（19行）</summary>

```text
      if (record === undefined || record.patchPath !== target.patchPath) {
        return {
          status: 409,
          body: { ok: false, code: 'ERECORD', message: `没有「这一档是我们写的」的记录，无法安全摘除：请手工删掉 ${target.patchPath} 里 enhanced 那三行` },
        }
      }
      const result = removeEnhancedPreset(original, record)
      if (result.error !== undefined) {
        return { status: 422, body: { ok: false, code: 'EBADSHAPE', message: result.error } }
      }
      if (dryRun === true) {
        return { status: 200, body: { ok: true, dryRun: true, changed: result.changed ?? null, preview: result.text } }
      }
      const stamp = new Date().toISOString().replace(/[-:.]/g, '').slice(0, 18)
      const backup = existsBefore ? `${target.patchPath}.bak-enhance-${stamp}` : null
      if (backup !== null) writeFileSync(backup, original, 'utf8')
      writeFileAtomic(target.patchPath, result.text)
      clearPresetRecord(p)
      return { status: 200, body: { ok: true, changed: result.changed ?? null, backup, needRestart: true } }
```

</details>

**依据 3 · 源码核查**：[shared/state.mjs:162-183](https://github.com/wufeng0105/dsh-enhance/blob/cdb615a37ca7a453bd5859aef4dbf9accfcc330b/shared/state.mjs#L162-L183)

审批和身份状态在固定模型中是独立字段。

<details>
<summary>查看原文（22行）</summary>

```text
  const enabled = readFlag(parsed.enabled, true)
  const contentScope = readFlag(parsed.contentScope, true)
  const approvalKnown = APPROVALS.includes(parsed.approval)
  // v3 之前就有 `approval`：缺了是异常。v4 新加的 `identity` / `hideHarness` 缺了是**正常的**
  // ——旧文件本来就没有这两个键，升级不该被标成降级。只有「写了但认不出」才算坏。
  const identityPresent = parsed.identity !== undefined
  const identityKnown = IDENTITY_MODES.includes(parsed.identity)
  const hideHarnessPresent = parsed.hideHarness !== undefined && parsed.hideHarness !== null
  const hideHarnessKnown = parsed.hideHarness === true || parsed.hideHarness === false
    || parsed.hideHarness === 'true' || parsed.hideHarness === 'false'

  const degradedFields = []
  if (!approvalKnown) degradedFields.push('approval')
  if (identityPresent && !identityKnown) degradedFields.push('identity')
  if (hideHarnessPresent && !hideHarnessKnown) degradedFields.push('hideHarness')

  return {
    version: STATE_VERSION,
    enabled,
    contentScope,
    approval: approvalKnown ? parsed.approval : 'ask',
    identity: identityKnown ? parsed.identity : 'keep',
```

</details>

#### 缺口

- 没有重复使用者误读自检结果的频率数据。
  **影响**：不能断言新增回执会改善采用。
  **进一步探讨**：在测试配置以人工审核时间和理解错误数对照。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
