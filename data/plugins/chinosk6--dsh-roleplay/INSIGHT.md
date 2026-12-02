# DSH Roleplay

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[3b92620](https://github.com/chinosk6/dsh-roleplay/tree/3b926200a93e50cd5e3609d0bbb074307a52f7e9)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chinosk6/dsh-roleplay) [![npm 30d 2,856](https://img.shields.io/static/v1?label=npm+30d&message=2%2C856&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-roleplay) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-roleplay)
<!-- END META -->

> **功能**：为 DSH 提供角色创作、角色会话与图像入口。

> **亮点**：bundle 定义角色模式与创作预设，客户端配置会话对话区与设置页，角色会话入口区别于普通工作区。 见 [Q01](#research-q01)。

> **主要限制**：两个会话预设各有局部工具，普通会话额外的图像工具按宿主设置启停。代码检查同名冲突，关闭会释放全局注册。允许附参考图时仍要逐项核对发送范围。 见 [Q02](#research-q02)。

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
  - [Q01 · 哪里能进入角色创作与会话？](#detail-section-11)
  - [Q02 · 图像工具影响所有会话吗？](#detail-section-12)
  - [Q03 · 存储和设置是否只是提示词？](#detail-section-13)
  - [Q04 · 怎样观察角色一致性与退出成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：创作者在不同会话中管理角色创作和对话

手工维护角色笔记并在独立工具生成图像

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | Agent/Preset | 角色会话与角色工坊。 | 具体留存及恢复未验 | 
 | 模型工具 | 会话范围的图像和角色操作。 | 具体留存及恢复未验 | 
 | 界面 | 角色对话和设置面板。 | 具体留存及恢复未验 | 
 | Host 路由 | 角色服务入口。 | 具体留存及恢复未验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容 DSH、可写存储和获准图像服务 | 回手工维护角色笔记并在独立工具生成图像 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 创作者在不同会话中管理角色创作和对话 | 固定插件载入 | 
 | 对照 | 检查同角色跨两段对话的延续和退出 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容 DSH、可写存储和获准图像服务 | 验收入口 | 实际时间未知 | 
 | 持续 | 两个会话预设各有局部工具，普通会话额外的图像工具按宿主设置启停。代码检查同名冲突，关闭会释放全局注册。允许附参考图时仍要逐项核对发送范围。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 手工维护角色笔记并在独立工具生成图像 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 会话 preset、局部模型工具和工作区界面配合 | 创作质量和时长未知 |

> **思考**：两个会话预设各有局部工具，普通会话额外的图像工具按宿主设置启停。代码检查同名冲突，关闭会释放全局注册。允许附参考图时仍要逐项核对发送范围。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：bundle 定义角色模式与创作预设，客户端配置会话对话区与设置页，角色会话入口区别于普通工作区。 见 [Q01](#research-q01)。

宿主初始化独立数据目录、服务和 HTTP 路由，并可接管自身设置呈现。需要存储、Web 和 tools 服务；未经部署无法判断端到端访问和长期数据。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

两个会话预设各有局部工具，普通会话额外的图像工具按宿主设置启停。代码检查同名冲突，关闭会释放全局注册。允许附参考图时仍要逐项核对发送范围。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

需要重复维护原创角色的创作者可以观察两类预设。比临时粘贴角色笔记多一个有设置和局部工具的会话工作区。全局工具边界、存储或外部图像成本未核对时沿用人工流程。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 client/index.tsx、cordis.patch.yml、src/agent.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：检查同角色跨两段对话的延续和退出

**分析版本**

- **仓库**：[chinosk6/dsh-roleplay](https://github.com/chinosk6/dsh-roleplay)
- **版本号**：0.6.3（[固定提交 3b92620](https://github.com/chinosk6/dsh-roleplay/tree/3b926200a93e50cd5e3609d0bbb074307a52f7e9)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

检查同角色跨两段对话的延续和退出 见 [Q04](#research-q04)。

检查同角色跨两段对话的延续和退出

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 26 | 6404 | 4936 | 1106 | — |
| .tsx | source | 12 | 3077 | 2462 | 450 | — |
| .md | source | 2 | 217 | — | — | 626 |
| .mjs | source | 3 | 186 | 129 | 44 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/chinosk6/dsh-roleplay/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：创作者在不同会话中管理角色创作和对话能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪里能进入角色创作与会话？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

bundle 定义角色模式与创作预设，客户端配置会话对话区与设置页，角色会话入口区别于普通工作区。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-13](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/cordis.patch.yml#L3-L13)

区分主机和会话模式。

<details>
<summary>查看原文（11行）</summary>

```text
#
# The host row `roleplay` carries both halves: the host plugin (settings,
# storage, HTTP surface) and — through this package's `dsh.client`
# declaration — the browser bundle served at /plugins/dsh-roleplay/client.js.
# Its live settings are the row's own volatile Config fields; the settings
# page writes them into the profile patch under this id.
#
# The two session modes are `@deepseek-ai/dsh-agent-preset` declarations: the
# preset registry no longer scans a directory, so presets are ordinary rows.
# The session-plane plugin (`dsh-roleplay/agent`) is mounted only inside them.
# Their ids (`roleplay`, `character-forge`) are what sessions record, so they
```

</details>

**依据 2 · 源码核查**：[client/index.tsx:46-77](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/client/index.tsx#L46-L77)

设置和输入区。

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(ctx: ClientContext): void {
  injectCss()
  wireRuntime({
    sessions: ctx.sessions as never,
    workspaces: ctx.workspaces as never,
    slots: ctx.slots as never,
  })

  // ── locale wiring ──
  ctx.effect(() => ctx.locale.register(LOCALE_NS, { zh, en }), 'dsh-roleplay: dictionaries')
  const t = ctx.locale.bind(LOCALE_NS)
  setLocale(ctx.locale.getLocale().active)
  ctx.effect(
    () => ctx.locale.subscribe(() => { setLocale(ctx.locale.getLocale().active) }),
    'dsh-roleplay: locale mirror',
  )

  ctx.slots.inject('settings.section', () =>
    ctx.slots.register(
      { name: 'settings.section', id: 'roleplay', order: 40, label: () => t('rp.settings.title'), locale: LOCALE_NS },
      RoleplaySettingsSection as never,
    ))

  ctx.slots.inject('conversation.input.dock', () =>
    ctx.slots.register(
      { name: 'conversation.input.dock', id: 'roleplay-dock', order: 10 },
      RoleplayDock as never,
    ))

  ctx.slots.inject('tool.call.toolview', () => [
    ctx.slots.register({ name: 'tool.call.toolview', key: 'generate_image' }, GenerateImageView as never),
    // The host-plane global variant (ordinary sessions) renders identically.
```

</details>

#### 缺口

- 真实创作连续性未知
  **影响**：使用原创角色笔记
  **进一步探讨**：比较同一原创角色的开场及重开

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 图像工具影响所有会话吗？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

两个会话预设各有局部工具，普通会话额外的图像工具按宿主设置启停。代码检查同名冲突，关闭会释放全局注册。允许附参考图时仍要逐项核对发送范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/agent.ts:198-214](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/src/agent.ts#L198-L214)

会话局部工具。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  const service = () => ctx.roleplay

  // Both modes have their own scoped generate_image; the host-plane global
  // variant would only confuse the model with a second image tool.
  blockGlobalImageTool(ctx)

  if (config.mode === 'forge') {
    ctx.systemPrompt.variable('user_macro', () => '{{user}}')
    ctx.systemPrompt.variable('char_macro', () => '{{char}}')
    ctx.systemPrompt.section({
      name: PERSONA_SECTION_NAME,
      order: personaSectionOrder(ctx),
      text: () => [forgePersona(), nsfwEnhanceSection()].join('\n\n'),
    })
    ctx.systemPrompt.section({
      name: 'roleplay:forge-card',
```

</details>

**依据 2 · 源码核查**：[src/index.ts:55-80](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/src/index.ts#L55-L80)

宿主全局开关及冲突。

<details>
<summary>查看原文（26行）</summary>

```text
  let disposeGlobalImageTool: (() => void) | undefined
  const syncGlobalImageTool = () => {
    const enabled = settings.get().allowImageToolOutsideRoleplay
    if (enabled && !disposeGlobalImageTool) {
      if (ctx.tools.get(GLOBAL_IMAGE_TOOL_NAME) !== undefined) {
        ctx.logger.warn('global tool "%s" already exists (another plugin?); leaving the outside-role-play image tool unregistered', GLOBAL_IMAGE_TOOL_NAME)
        return
      }
      try {
        disposeGlobalImageTool = registerImageTool(ctx, {
          name: GLOBAL_IMAGE_TOOL_NAME,
          background: true,
          uploadReference: true,
          fileReference: true,
          flavor: 'generic',
        })
      } catch (error) {
        ctx.logger.warn('failed to register the outside-role-play image tool: %s', error)
      }
    } else if (!enabled && disposeGlobalImageTool) {
      disposeGlobalImageTool()
      disposeGlobalImageTool = undefined
    }
  }
  syncGlobalImageTool()
  ctx.effect(() => settings.watch(syncGlobalImageTool), 'roleplay.watch(global image tool)')
```

</details>

#### 缺口

- 真实服务计费、数据保留未知
  **影响**：关闭全局开关并保留独立服务
  **进一步探讨**：比较三个会话类型的工具目录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 存储和设置是否只是提示词？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主初始化独立数据目录、服务和 HTTP 路由，并可接管自身设置呈现。需要存储、Web 和 tools 服务；未经部署无法判断端到端访问和长期数据。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:19-20](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/src/index.ts#L19-L20)

宿主依赖。

```text
export const name = 'roleplay'
export const inject = ['storageDomain', 'webServer', 'tools']
```

**依据 2 · 源码核查**：[src/index.ts:27-45](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/src/index.ts#L27-L45)

数据目录和服务装载。

<details>
<summary>查看原文（19行）</summary>

```text
export const Config: z<Config> = z.object({
  dataDir: z.string(),
  ...volatileSettingsFields,
}) as unknown as z<Config>

export async function apply(ctx: Context, config: Config): Promise<void> {
  const dataDir = config.dataDir?.trim() ? config.dataDir : dshHomePath('roleplay')
  const settings = createSettingsStore(ctx, config)
  const service = new RoleplayService(ctx, dataDir, settings)
  await service.start()
  registerRoutes(ctx, service)
  gateRoleplayTools(ctx, settings)

  // This plugin ships its own settings page, so ask clients not to generate
  // one from the schema. Optional: the plugin runs without the settings
  // service (writes then fail with a clear message, see settings.ts).
  const owner = ctx.fiber
  ctx.inject(['settings'], (settingsCtx) => {
    settingsCtx.effect(() => settingsCtx.settings.configure({ auto: false }, owner), 'settings.configure()')
```

</details>

#### 缺口

- 具体留存及恢复未验
  **影响**：独立记录角色素材
  **进一步探讨**：在空配置核对保存位置和会话恢复

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样观察角色一致性与退出成本？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

选一个原创角色和一段无敏对话，对照手工角色笔记，测试重开、全局工具关闭和回原配置。引用图像或远端计费不清时分别沿用人工流程。

#### 证据与依据

**依据 1 · 源码核查**：[client/index.tsx:63-75](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/client/index.tsx#L63-L75)

设置和会话入口。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.slots.inject('settings.section', () =>
    ctx.slots.register(
      { name: 'settings.section', id: 'roleplay', order: 40, label: () => t('rp.settings.title'), locale: LOCALE_NS },
      RoleplaySettingsSection as never,
    ))

  ctx.slots.inject('conversation.input.dock', () =>
    ctx.slots.register(
      { name: 'conversation.input.dock', id: 'roleplay-dock', order: 10 },
      RoleplayDock as never,
    ))

  ctx.slots.inject('tool.call.toolview', () => [
```

</details>

**依据 2 · 源码核查**：[src/index.ts:55-80](https://github.com/chinosk6/dsh-roleplay/blob/3b926200a93e50cd5e3609d0bbb074307a52f7e9/src/index.ts#L55-L80)

全局开关退出。

<details>
<summary>查看原文（26行）</summary>

```text
  let disposeGlobalImageTool: (() => void) | undefined
  const syncGlobalImageTool = () => {
    const enabled = settings.get().allowImageToolOutsideRoleplay
    if (enabled && !disposeGlobalImageTool) {
      if (ctx.tools.get(GLOBAL_IMAGE_TOOL_NAME) !== undefined) {
        ctx.logger.warn('global tool "%s" already exists (another plugin?); leaving the outside-role-play image tool unregistered', GLOBAL_IMAGE_TOOL_NAME)
        return
      }
      try {
        disposeGlobalImageTool = registerImageTool(ctx, {
          name: GLOBAL_IMAGE_TOOL_NAME,
          background: true,
          uploadReference: true,
          fileReference: true,
          flavor: 'generic',
        })
      } catch (error) {
        ctx.logger.warn('failed to register the outside-role-play image tool: %s', error)
      }
    } else if (!enabled && disposeGlobalImageTool) {
      disposeGlobalImageTool()
      disposeGlobalImageTool = undefined
    }
  }
  syncGlobalImageTool()
  ctx.effect(() => settings.watch(syncGlobalImageTool), 'roleplay.watch(global image tool)')
```

</details>

#### 缺口

- 创作质量和时长未知
  **影响**：保留原创角色笔记
  **进一步探讨**：检查同角色跨两段对话的延续和退出

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
