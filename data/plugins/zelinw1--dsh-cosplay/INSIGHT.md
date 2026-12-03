# dsh-cosplay

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[11a7245](https://github.com/ZelinW1/dsh-cosplay/tree/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZelinW1/dsh-cosplay) [![npm 30d 3,711](https://img.shields.io/static/v1?label=npm+30d&message=3%2C711&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cosplay) [![最新发布 2026-10-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cosplay)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中设置和切换角色人格，维护可导入与导出 JSON 的角色卡库。

> **亮点**：角色库、导入和宿主级 persona 组装连在一起，让重复对话不必逐次粘贴同一个提示。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：被选角色影响同一 profile 的对话，自由文本会进入系统提示。生成行为与跨应用完整兼容均未验证。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 持久角色卡何时进入提示，新会话和已有会话如何受到影响？](#detail-section-11)
  - [Q02 · 浏览器设置页与角色工具是如何读写配置及退回失败的？](#detail-section-12)
  - [Q03 · 导入卡的哪些字段会进入模型，兼容和交互何处有限？](#detail-section-13)
  - [Q04 · 什么情况下值得用独立 profile 试用，怎样退出？](#detail-section-14)
  - [Q05 · 按会话启用是否值得替代全局 persona？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合反复以相同人物设定进行对话创作的 DSH 用户。正确结果是角色设定可复用且普通会话仍可分离。[Q01](#research-q01)

手工把角色说明粘到单个会话，控制范围小但反复切换角色时需维护和复制多个版本。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 角色卡库 | 保存复用不同人物设定 | 受配置与导入字段范围约束 |
| 动态 persona | 向后续模型步骤加入角色 | 与整个 profile 的开关联动 |
| 设置页和工具 | 切换、维护与导出卡片 | 设置页依赖 Typert，切换受开关约束 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 宿主、settings 和 systemPrompt | 必需 | 持久配置和装配变量 | 无法应用 |
| Typert 与 Web 插槽 | 客户端必需 | 角色设置页 | 设置能力缺失 |
| 模型 | 实际对话必需 | 根据角色卡生成 | 角色行为无法验证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 创作者在独立 profile 启用插件并重启 | 设置页出现 |
| 2 | 准备可信的自建角色卡并激活 | 后续对话获得预期风格 |
| 3 | 停止扮演时关闭并核对 | 普通会话无新增 persona |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未量化 | 安装重启和审核卡片 | 依赖宿主版本 |
| 持续 | 增加提示的资源开销未知 | 管理角色与 profile | 需注意全局范围 |
| 失败恢复 | 未量化 | 关闭、换新会话、导出备份 | 配置清理未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 复用角色 | 全局变量读取选中角色 | 输出一致程度 |
| 导入导出 | 支持可列出的 JSON 字段 | 与第三方完整兼容 |
| 切换退出 | 开关关闭后为空提示 | 历史对话的角色影响 |

> **思考**：被选角色影响同一 profile 的对话，自由文本会进入系统提示。生成行为与跨应用完整兼容均未验证。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：角色库、导入和宿主级 persona 组装连在一起，让重复对话不必逐次粘贴同一个提示。[Q01](#research-q01) [Q03](#research-q03)

全局角色状态经宿主 volatile Config 更新，Web 通过 Typert 与设置槽衔接。导入对重名 ID 明确询问，字段有白名单且未声称完全还原第三方卡格式。

<a id="detail-section-5"></a>

### 1.4 主要限制

被选角色影响同一 profile 的对话，自由文本会进入系统提示。生成行为与跨应用完整兼容均未验证。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立 profile 用自建卡试一次启用、切换与关闭；先导出有价值的卡片。任何普通任务风格失真时回到独立非创作会话，不混用未审核卡。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认挂载和配置。未运行模型，风格、普通任务效果和互换兼容未测。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/index.js、src/client.js、src/store.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码级核对角色库、挂载和系统提示装配。未执行实际角色对话或功能测试。
- 下一步：同模型对照启用及关闭，测试可信卡、重复 ID 和角色/普通任务交错。

**分析版本**

- **仓库**：[ZelinW1/dsh-cosplay](https://github.com/ZelinW1/dsh-cosplay)
- **版本号**：0.5.1（[固定提交 11a7245](https://github.com/ZelinW1/dsh-cosplay/tree/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd)）
- **版本日期**：2026-10-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将同一角色库与各会话独立开关配合，可能减少普通任务受影响，仍需对照验证。[Q05](#research-q05)

同模型对照启用及关闭，测试可信卡、重复 ID 和角色/普通任务交错。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 61 | — | — | 748 |
| .js | source | 4 | 1254 | 971 | 210 | — |
| .mjs | test | 3 | 622 | 496 | 73 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/ZelinW1/dsh-cosplay/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/ZelinW1/dsh-cosplay/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ZelinW1/dsh-cosplay/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：单人重复创作角色对话时，角色库如何避免每次重新贴模板，其全局 persona、导入与退出边界是什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 持久角色卡何时进入提示，新会话和已有会话如何受到影响？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适合反复写角色对话、需要在不同会话复用角色资料的作者。保存角色后，宿主通过运行时 Config 读取开关与当前角色，系统提示变量每次装配求值。关闭时为空；开启未激活则生成引导；有激活卡则附在宿主 persona 之后。与每个会话手写角色提示相比，跨会话复用和下一步骤切换是明确增量，同时同一 profile 的非创作对话也受到当前角色影响。关闭只影响后续装配，已发消息和模型在上下文中看到的既有角色影响并不会由插件撤销。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:304-327](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/index.js#L304-L327)

读最新 Config 且将全局状态写入设置。

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx, config) {
  // ── 状态源 ────────────────────────────────────────────────────────────────
  // 读：以运行时 Config 为准——0.2.x 把**每个 volatile 字段**单独包成带 `.get()` 的
  // 引用（整对象本身不是引用），且 loader 在提交 volatile 变更时就地改写这些引用，
  // 所以逐字段解包后才能读到最新值。普通对象（桩测试）下 readField 原样返回。
  const readState = () => readField(config) ?? {}
  const read = () => normalizeState({
    enabled: readField(readState().enabled),
    thinkingStyle: readField(readState().thinkingStyle),
    activeRole: readField(readState().activeRole),
    roles: readField(readState().roles),
  })

  const write = async (next) => {
    // 序列化：activeRole 的 null 语义 → 空串（schema 无 null 类型）
    const patch = {
      enabled: next.enabled === true,
      thinkingStyle: next.thinkingStyle === 'role' ? 'role' : 'neutral',
      activeRole: next.activeRole ?? '',
      roles: next.roles,
    }
    await writeConfig(ctx, patch)
    return read()
  }
```

</details>

**依据 2 · 源码核查**：[src/index.js:344-351](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/index.js#L344-L351)

persona 区块及变量实际注册。

```text
  // ── 人格注入（全局，随变量每次组装求值；含思维链指令，见 store.js） ──────
  ctx.systemPrompt.variable('cosplay_active', () => renderActivePersona(read()))
  ctx.systemPrompt.section({
    name: PERSONA_SECTION_ADDON,
    // 0.2.x 内置 persona 后缀段 order = 10200；本段紧随其后
    order: 10250,
    text: '{{cosplay_active}}',
  })
```

**依据 3 · 源码核查**：[src/store.js:159-167](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/store.js#L159-L167)

关闭、未激活及激活三个分支。

```text
export function renderActivePersona(state) {
  if (!state.enabled) return ''
  const active = state.activeRole ? findRole(state, state.activeRole) : undefined
  if (!active) {
    return 'Cosplay 模式已开启但未选择角色。可用 cosplay_list 查看、cosplay_switch 切换，或在设置页「角色扮演」中激活一个角色；在此之前请保持默认的助手身份与风格。'
  }
  const directive = THINKING_DIRECTIVES[state.thinkingStyle]
  const persona = renderPersona(active)
  return directive ? `${persona}\n${directive}` : persona
```

#### 缺口

- 未测模型服从和既有会话行为
  **影响**：不能确认角色一致性与正常任务质量
  **进一步探讨**：在同一模型上分别以新旧会话对照手工提示、启用和关闭后的表现。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 浏览器设置页与角色工具是如何读写配置及退回失败的？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

包装直接公布宿主和浏览器 JS，profile 插入 cosplay-core。本机服务用于读写 volatile 字段；面板先通过 Typert 注册模块，等 remote.cosplay 后才向 settings.section 注入。远程服务解析失败时没有面板能力，写入无 ctx.settings.update 时生产路径抛出错误。关闭 persona 不关闭角色库管理动作，切换工具受 enabled 约束，管理工具仍可存卡。工具写配置不意味着某次模型写故事或调用其他工具已经成功。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:10-19](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/package.json#L10-L19)

JS 出口与源码发布。

<details>
<summary>查看原文（10行）</summary>

```text
  "main": "src/index.js",
  "exports": {
    ".": "./src/index.js",
    "./client": "./src/client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "src/",
    "cordis.patch.yml"
  ],
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:11-14](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/cordis.patch.yml#L11-L14)

根入口与配置挂载。

```text
- insert:
    - id: cosplay-core
      name: 'dsh-cosplay'
      config: {}
```

**依据 3 · 源码核查**：[src/index.js:125-135](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/index.js#L125-L135)

真实生产更新依赖和错误。

<details>
<summary>查看原文（11行）</summary>

```text
async function writeConfig(ctx, patch) {
  if (typeof ctx.settings?.update === 'function') {
    await ctx.settings.update(ENTRY_ID, patch)
    return
  }
  // 桩测试/无 settings 服务：交给测试钩子把补丁写回桩 Config
  if (typeof ctx.__test?.applyConfigPatch === 'function') {
    ctx.__test.applyConfigPatch(patch)
    return
  }
  throw new Error('dsh-cosplay: ctx.settings.update 不可用，无法持久化角色库')
```

</details>

**依据 4 · 源码核查**：[src/client.js:181-193](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/client.js#L181-L193)

构建浏览器端 remote 依赖与设置槽。

<details>
<summary>查看原文（13行）</summary>

```text
          const ui = ctx.inject(['remote.cosplay', 'slots'], (child) => {
            const remote = child.remote?.cosplay
            if (remote === undefined) {
              throw new Error('the cosplay Remote namespace did not resolve after mount')
            }
            cosplayRemote = remote
            unregister = child.slots.inject('settings.section', () =>
              child.slots.register(
                // 0.2.x 的 slots.register 以 options.priority 为主排序键（值越小越先渲染），
                // order 仍作为同优先级内的次级键。
                { name: 'settings.section', id: 'cosplay', priority: 100, label: '角色扮演' },
                () => React.createElement(CosplaySection, { store }),
              ),
```

</details>

**依据 5 · 源码核查**：[src/index.js:397-419](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/index.js#L397-L419)

switch 受开关约束；upsert 管理独立。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'cosplay_switch',
    description: '切换当前扮演的角色（按角色 id）；id 传 null 可退出扮演、恢复默认身份。Cosplay 开关未开启时不可用。',
    parameters: {
      id: { type: 'string', required: true, description: '目标角色 id；传字符串 "null" 表示退出扮演。' },
    },
    output: textOutput,
    async execute(args) {
      const state = read()
      if (!state.enabled) {
        return 'Cosplay 模式未开启。请先在设置页「角色扮演」中打开开关（或安装后由用户主动开启），再切换角色。'
      }
      const id = args.id === 'null' ? null : args.id
      const next = setActiveRole(state, id)
      await write(next)
      return id === null ? '已退出扮演，恢复默认身份。' : `已切换到角色「${findRole(next, id).name}」。`
    },
  }))

  ctx.tools.register(defineTool({
    name: 'cosplay_upsert',
    description:
      '创建或更新一个角色（角色库管理，开关关闭时也可用）。未提供 id 时创建新角色（按 name 生成 id）；提供 id 时更新既有角色。字段兼容酒馆（SillyTavern）v2 角色卡。支持用户随时自定义任何角色。',
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 导入卡的哪些字段会进入模型，兼容和交互何处有限？

**研究主题**：缺陷与关键质疑、功能与机制

#### 完整回答

浏览器接受 v2 data 包裹或可辨认的扁平 JSON，要求非空 name，其他已列文本和字符串标签才写入。重复插件 ID 会询问覆盖，取消会去掉 ID 按新卡导入。渲染按固定字段顺序拼接，角色卡的自由文本含 system_prompt 和 post_history_instructions，作为高层提示的一部分使用；未经审核的卡可能影响任务风格和约束。部分导入信息如 first_mes 和标签可保留用于互换，但不直接进入已见渲染函数。角色式/中立式思考都只是额外提示文本，源码没有独立推理模式或模型行为隔离。

#### 证据与依据

**依据 1 · 源码核查**：[src/client.js:29-56](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/client.js#L29-L56)

明确有限字段映射与 name 检查。

<details>
<summary>查看原文（28行）</summary>

```text
    // 酒馆 v2 导入导出映射（与主机侧 store.js 保持一致）
    const CARD_TEXT_FIELDS = ['description', 'personality', 'scenario', 'first_mes', 'mes_example', 'system_prompt', 'post_history_instructions', 'creator_notes', 'character_version', 'creator']
    const PLUGIN_FIELDS = ['style', 'rules', 'behavior']
    function toV2Card(role) {
      const data = { name: role.name }
      for (const field of CARD_TEXT_FIELDS) if (role[field]) data[field] = role[field]
      if (Array.isArray(role.tags) && role.tags.length > 0) data.tags = [...role.tags]
      const plugin = { id: role.id }
      if (role.emoji) plugin.emoji = role.emoji
      for (const field of PLUGIN_FIELDS) if (role[field]) plugin[field] = role[field]
      data.extensions = { dshCosplay: plugin }
      return { spec: 'chara_card_v2', spec_version: '2.0', data }
    }
    function fromV2Card(card) {
      const data = card && typeof card === 'object' && card.data && typeof card.data === 'object'
        ? card.data
        : card && typeof card === 'object' && typeof card.name === 'string'
          ? card
          : {}
      const name = typeof data.name === 'string' ? data.name.trim() : ''
      if (!name) throw new Error('导入的角色卡缺少 name 字段')
      const ext = data.extensions && typeof data.extensions === 'object' && data.extensions.dshCosplay ? data.extensions.dshCosplay : {}
      const role = { name, emoji: typeof ext.emoji === 'string' ? ext.emoji : '' }
      for (const field of CARD_TEXT_FIELDS) if (typeof data[field] === 'string') role[field] = data[field]
      if (Array.isArray(data.tags)) role.tags = data.tags.filter((t) => typeof t === 'string')
      for (const field of PLUGIN_FIELDS) if (typeof ext[field] === 'string') role[field] = ext[field]
      if (typeof ext.id === 'string' && ext.id) role.id = ext.id
      return role
```

</details>

**依据 2 · 源码核查**：[src/client.js:263-279](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/client.js#L263-L279)

用户进行文件解析、冲突处理和保存。

<details>
<summary>查看原文（17行）</summary>

```text
      const importFileRef = React.useRef(null)
      const importRole = useCallback(async (file) => {
        try {
          const text = await file.text()
          const card = fromV2Card(JSON.parse(text))
          // id 冲突确认：相同 id 默认覆盖；取消则去掉 id 新建（不覆盖）
          if (card.id && (value?.roles ?? []).some((r) => r.id === card.id)) {
            if (typeof window !== 'undefined' && !window.confirm(`角色「${card.name}」(id=${card.id}) 已存在。\n确定 = 覆盖现有角色\n取消 = 作为新角色导入`)) {
              delete card.id
            }
          }
          await store.mutate((r) => r.upsertRole(card))
          if (!value?.activeRole) await store.mutate((r) => r.setActiveRole(card.id ?? null))
          if (importFileRef.current) importFileRef.current.value = ''
        } catch (error) {
          reportError(error)
        }
```

</details>

**依据 3 · 源码核查**：[src/store.js:123-136](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/store.js#L123-L136)

实际装入 persona 的顺序和字段。

<details>
<summary>查看原文（14行）</summary>

```text
export function renderPersona(role) {
  if (!role) return ''
  const parts = [`你正在扮演角色「${role.name}」${role.emoji ?? ''}`.trim()]
  if (role.system_prompt) parts.push(role.system_prompt.trim())
  if (role.description) parts.push(`【身份】${role.description}`)
  if (role.personality) parts.push(`【性格】${role.personality}`)
  if (role.style) parts.push(`【语气】${role.style}`)
  if (role.rules) parts.push(`【守则】${role.rules}`)
  if (role.behavior) parts.push(`【行为】${role.behavior}`)
  if (role.scenario) parts.push(`【场景】${role.scenario}`)
  if (role.mes_example) parts.push(`【示例对话】${role.mes_example}`)
  if (role.post_history_instructions) parts.push(role.post_history_instructions.trim())
  parts.push('始终保持角色设定与口吻，同时继续作为 Agent 助手为用户完成实际工作（编码、读写文件、检索资料等）。')
  return parts.join('\n')
```

</details>

**依据 4 · 源码核查**：[src/store.js:159-167](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/store.js#L159-L167)

附加可能的风格指令。

```text
export function renderActivePersona(state) {
  if (!state.enabled) return ''
  const active = state.activeRole ? findRole(state, state.activeRole) : undefined
  if (!active) {
    return 'Cosplay 模式已开启但未选择角色。可用 cosplay_list 查看、cosplay_switch 切换，或在设置页「角色扮演」中激活一个角色；在此之前请保持默认的助手身份与风格。'
  }
  const directive = THINKING_DIRECTIVES[state.thinkingStyle]
  const persona = renderPersona(active)
  return directive ? `${persona}\n${directive}` : persona
```

#### 缺口

- 与其他角色卡应用的完整往返兼容未测
  **影响**：不能假定所有 v2 字段保留或执行
  **进一步探讨**：选含扩展及未支持字段的无害样例，先纪要差异再决定导入。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么情况下值得用独立 profile 试用，怎样退出？

**研究主题**：效果与总成本、采用判断

#### 完整回答

低频用一个聊天提示足够，重复复用多卡才会有管理价值。启用建议放在独立创作 profile，先用自己编的短卡，保持默认关闭直到准备好，再明确激活；结束时关闭并用新会话确认。首次装载需重启，管理内容和冲突要审核，联合导入也须核对数据字段。其他任务重视语气和规则一致性时，不与创作的全局开关混用。未量化运行成本、额外提示长度引入的资源成本或创作时间。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:17-44](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/README.md#L17-L44)

作者说明安装重启和开关。

<details>
<summary>查看原文（28行）</summary>

````text
## 安装

### 桌面版

在左侧栏 **插件** 页安装本插件，或让 Agent 帮你装：

```
安装插件 dsh-cosplay
```

装完**完全退出并重启**桌面版（关窗口不等于退出，后台仍会继续跑任务）。

### 命令行

```bash
dsh plugin --profile <profile> add dsh-cosplay
```

装完重启 dsh 即可。前提：pnpm 在 PATH（Windows 上确保 `pnpm.cmd` 可用）。

> 依赖说明：运行时只需额外装一个 `@deepseek-ai/schemastery`；其余服务包（cordis、dsh-settings、dsh-tools、dsh-system-prompt、dsh-typert-protocol）由 dsh 自带解析，无需单独安装。

## 使用

1. 打开设置 → 「角色扮演」→ 打开开关（默认关闭）。
2. 选一个角色（默认蓝色大肥鱼），也可以新建、导入，或让 Agent 帮你生成。
3. 新建一个会话正常聊天——下一轮对话起，Agent 就是那个角色了。
4. 想换角色：设置页点「设为当前」，或对话里让 Agent 用 `cosplay_switch` 切换；随时关开关恢复默认。
````

</details>

**依据 2 · 源码核查**：[src/index.js:87-95](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/index.js#L87-L95)

默认关闭与角色库的配置生命周期。

```text
export const Config = z.object({
  enabled: z.boolean().default(false).volatile(),
  thinkingStyle: z.union(['neutral', 'role']).default('neutral').volatile(),
  // 默认激活内置示例角色：该意图必须落在 schema 默认值上，否则首次写入
  // （补丁里 activeRole 为空串）会把"默认激活"抹掉。用户主动退出扮演写入空串后，
  // 空串即用户选择，不会被默认值覆盖。
  activeRole: z.string().default(DEFAULT_ROLES[0].id).volatile(),
  roles: z.array(RoleCardSchema).default(DEFAULT_ROLES).volatile(),
})
```

**依据 3 · 源码核查**：[src/store.js:159-167](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/store.js#L159-L167)

关闭变为空段，历史聊天处理独立。

```text
export function renderActivePersona(state) {
  if (!state.enabled) return ''
  const active = state.activeRole ? findRole(state, state.activeRole) : undefined
  if (!active) {
    return 'Cosplay 模式已开启但未选择角色。可用 cosplay_list 查看、cosplay_switch 切换，或在设置页「角色扮演」中激活一个角色；在此之前请保持默认的助手身份与风格。'
  }
  const directive = THINKING_DIRECTIVES[state.thinkingStyle]
  const persona = renderPersona(active)
  return directive ? `${persona}\n${directive}` : persona
```

#### 缺口

- 未知插件停用是否清除 profile 内的角色配置
  **影响**：退出需要分开核对运行与保存资料
  **进一步探讨**：以少量测试卡验证关闭及卸载后配置状态。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 按会话启用是否值得替代全局 persona？

**研究主题**：新假设与验证

#### 完整回答

会话范围可作为未来假设。用单独的会话开关保留跨会话卡库，同时在授权会话内绑定角色，避免创作和普通任务互相串味。现有配置全局且每次组装读取同一角色，所以有若干交替任务可用来检验。对照全局和按会话方案，比较角色更换耗时、误影响非创作回复及普通任务质量。若可通过独立 profile 达到同样控制且维护更少，则保留现设计。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:304-315](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/index.js#L304-L315)

全局配置供同一插件实例读取。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx, config) {
  // ── 状态源 ────────────────────────────────────────────────────────────────
  // 读：以运行时 Config 为准——0.2.x 把**每个 volatile 字段**单独包成带 `.get()` 的
  // 引用（整对象本身不是引用），且 loader 在提交 volatile 变更时就地改写这些引用，
  // 所以逐字段解包后才能读到最新值。普通对象（桩测试）下 readField 原样返回。
  const readState = () => readField(config) ?? {}
  const read = () => normalizeState({
    enabled: readField(readState().enabled),
    thinkingStyle: readField(readState().thinkingStyle),
    activeRole: readField(readState().activeRole),
    roles: readField(readState().roles),
  })
```

</details>

**依据 2 · 源码核查**：[src/index.js:344-351](https://github.com/ZelinW1/dsh-cosplay/blob/11a7245e801d5f5b4b5b0d7fbfff3c29fcccf2bd/src/index.js#L344-L351)

全局 persona 的注册位置。

```text
  // ── 人格注入（全局，随变量每次组装求值；含思维链指令，见 store.js） ──────
  ctx.systemPrompt.variable('cosplay_active', () => renderActivePersona(read()))
  ctx.systemPrompt.section({
    name: PERSONA_SECTION_ADDON,
    // 0.2.x 内置 persona 后缀段 order = 10200；本段紧随其后
    order: 10250,
    text: '{{cosplay_active}}',
  })
```

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
