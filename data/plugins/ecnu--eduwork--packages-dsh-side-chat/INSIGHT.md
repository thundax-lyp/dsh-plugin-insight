# EduWork 侧边聊天

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[130d6e9](https://github.com/ECNU/EduWork/tree/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat)

<!-- BEGIN META -->
[![GitHub ★ 435](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=435&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 1,586](https://img.shields.io/static/v1?label=npm+30d&message=1%2C586&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-side-chat) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-side-chat)
<!-- END META -->

> **功能**：从 DeepSeek Harness 的原会话消息开启继承历史快照的侧聊，在右栏继续提问并独立归档。

> **亮点**：复用原生 fork 及聊天界面，将快照选择、侧栏切换和显式关闭归档放到同一操作中。引用已变化的流式文字时还能用行快照判断可否复用。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：侧栏隐藏的源内容仍可能进入模型。共享文件与外部操作沿用当前权限，关闭后保留归档状态，已经执行的修改仍在。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 侧聊适合哪类临时问题？](#detail-section-11)
  - [Q02 · 怎样创建实际可聊天的会话？](#detail-section-12)
  - [Q03 · 什么隔离由源码落实，什么仍沿用当前权限？](#detail-section-13)
  - [Q04 · 关闭、掉线、失败清理和恢复各留下什么？](#detail-section-14)
  - [Q05 · 怎么试用和衡量工作成本？](#detail-section-15)
  - [Q06 · 减少用错快照的提示值得设计吗？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者可在长会话中就一个已有回复提问，保留主线进度，并在归档中找到这段侧边讨论。[Q01](#research-q01)

手工摘录可明确控制哪些文字传到不同会话，普通 fork 也能继承源历史。侧聊主要省去切换和另行整理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 右栏侧聊 | 在主线旁澄清一个问题 | 需要宿主会话与显示扩展 |
| 引用及截点 | 给既有问题一份可定位快照 | 批注联动为可选，长或变化引用需新分支 |
| 独立归档 | 关闭后可寻找历史 | 要求工作区归档，退出断连可能未送达 |
| 标题 | 识别归档用途 | 受设置的模型、输入截断与生成失败限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 可兼容的 DSH Host 和 Web 右栏、Node ≥24.22.1 | 是 | 新建原生会话及侧栏显示 | 改用已核实的普通会话 |
| Workspace 归档服务 | 是 | 关闭后停止并保留记录 | 宿主拒绝打开侧聊 |
| 批注服务 | 仅选段联动 | 由选段入口传入引用 | 仍用普通消息入口 |
| 已授权模型与工作区权限 | 实际问答必需 | 生成回复与标题 | 退回主会话或保留未命名状态 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选截点 | 开发者选择主会话上一条可引用消息 | 核对来源和上下文 |
| 澄清 | 在右栏提出只读问题 | 回答与截点一致 |
| 关闭 | 关闭 tab 并核对归档 | 主线仍可继续，归档独立可查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主资源未知 | 核兼容、配置右栏与归档 | 可选批注 |
| 持续 | 历史上下文和额外标题模型调用未计量 | 确认截点、核对同时打开的分支 | 对照普通 fork |
| 失败恢复 | 遗漏归档造成的占用未知 | 检查持久记录和共享文件 | 关闭不撤回已完成操作 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 小范围澄清 | 继承到固定消息并在右栏继续 | 用户是否更少错用上下文 |
| 结束与归档 | 宿主释放、尝试归档并可重试 | 强退后实际状态 |
| 主线保持 | 侧聊使用独立会话 | 每次任务节省的操作和时间 |

> **思考**：侧栏隐藏的源内容仍可能进入模型。共享文件与外部操作沿用当前权限，关闭后保留归档状态，已经执行的修改仍在。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：复用原生 fork 及聊天界面，将快照选择、侧栏切换和显式关闭归档放到同一操作中。引用已变化的流式文字时还能用行快照判断可否复用。[Q01](#research-q01) [Q02](#research-q02)

窗口用原生会话资源，Host 管理持续作用域和清理失败。归档可重查，同时需要辨认标题和推理属于不同请求。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

侧栏隐藏的源内容仍可能进入模型。共享文件与外部操作沿用当前权限，关闭后保留归档状态，已经执行的修改仍在。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先在测试工作区对已完成回复打开侧聊，只问一个问题。核对历史范围、共享权限和关闭后的归档，再决定是否用于日常项目。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持有截点的原生 fork、右栏资源和显式归档。正在使用的宿主配置、偶发退出、数据处理和工作效率待实测。

- 已检查：作者 README、包清单、源码路径 packages/dsh-side-chat/README.md、packages/dsh-side-chat/src/client/index.jsx、packages/dsh-side-chat/src/client/controller.js、packages/dsh-side-chat/package.json、packages/dsh-side-chat/scripts/build.mjs、packages/dsh-side-chat/src/service.js、packages/dsh-side-chat/src/boundary.js、packages/dsh-side-chat/src/title.js、packages/dsh-side-chat/src/client/navigation.js 及固定范围 inventory；组件：packages/dsh-side-chat。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host、客户端和技能声明。没有执行安装、构建、模型、浏览器检查、归档或真实操作。批注外部包的实际运行未核验。
- 下一步：用同一任务并列对照普通 fork 和侧聊，核查在不同引用位置、关闭与断连场景如何回到可读归档。[Q05](#research-q05) [Q06](#research-q06)

**分析版本**

- **仓库**：[ECNU/EduWork](https://github.com/ECNU/EduWork)
- **版本号**：0.1.3（[固定提交 130d6e9](https://github.com/ECNU/EduWork/tree/130d6e97a26496fa4e794baf73f4e5082c1703d2)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为侧栏补充来源消息和截点提示，并明确区分流式引用与持久化历史，验证是否降低错用快照。[Q06](#research-q06)

用同一任务并列对照普通 fork 和侧聊，核查在不同引用位置、关闭与断连场景如何回到可读归档。[Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 99 | — | — | 2159 |
| .mjs | source | 2 | 562 | 542 | 18 | — |
| .js | source | 8 | 779 | 670 | 72 | — |
| .jsx | source | 2 | 410 | 339 | 49 | — |
| .mjs | test | 8 | 1023 | 958 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 30](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=30&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=29&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 18](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=18&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：开发者能否在工作区主会话中打开固定消息快照的临时侧聊，完成一项小的澄清任务并独立归档，而不误把历史上下文或文件副作用当作隔离？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 侧聊适合哪类临时问题？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合正在进行长设计讨论或代码修复、只想核对一条中途回复的开发者。用户从符合条件的消息打开右栏，问完一个澄清问题后回到主会话。合格结果是侧聊能指出引用来自哪些已有消息，后续主会话仍处原来的进度，关闭后能在归档中找回必要记录。手工摘录要选择正文并复制到新聊天，普通 fork 能保留上下文但要切换主视图。插件在普通 fork 上增加同屏显示、自动建立截点和关闭归档。注意选中文本联动依赖独立的批注服务，未配置时保留消息下入口。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-side-chat/README.md:5-23](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/README.md#L5-L23)

作者说明侧聊、右栏、可选批注与手工交接。

<details>
<summary>查看原文（19行）</summary>

```text
从原会话的一条用户消息或已完成的助手回答开启临时侧聊，在原生右侧栏使用同一套聊天组件。侧聊通过标准 seed fork 继承来源历史作为模型上下文，UI 层隐藏继承的消息，只展示侧聊新增的内容。

侧聊关闭后停止生成，并通过 DSH 的公开 Workspace 归档接口归档；消息记录与工作区归属保留，可在归档会话中查看或恢复为普通会话。作为普通会话打开时，也会显示继承的来源历史。切换主会话、收起、隐藏窗口和长时间不活动不会结束侧聊。刷新或窗口退出时请求归档；强制终止导致请求未送达时，持久化记录仍会保留，可能作为未归档普通会话出现。草稿不作恢复保证。已执行的文件修改和外部操作不会随关闭撤销。

每个主会话可同时保留多个侧聊，各自固定继承创建时的历史快照。引用时优先选择当前聚焦且包含所引用内容的侧聊；否则按创建顺序选择可覆盖内容的侧聊，若没有则创建新侧聊。流式回复的选段以可见文字快照判断覆盖，并作为引用上下文随提问发送；超过 100,000 字符时仅保留选段及邻近上下文，且保守地创建新侧聊。切换主会话时恢复对应的侧聊、消息、草稿和批注。不支持转正、侧聊内再分叉、子代理、定时任务和长期后台工作。工具仍遵守新会话的权限，生成仍遵守全局并发规则。

在 EduWork 中，侧聊不发送完成和失败通知，归档后恢复为普通会话也保持这一行为；需要用户授权或回答的问题仍会提醒。

## 安装与使用

在兼容 DSH 客户端的「插件」页添加 `@eduwork/dsh-side-chat`，安装并启用。需要 DSH `>=0.2.1-rc.3 <0.3.0-0` 的会话、Workspace 归档和右侧栏接口；本版本在官方 `0.2.1-rc.3` Runtime 上验证。

1. 在主会话的一条用户消息或已完成的助手回答下方，点击「开启侧边聊天」图标。
2. 在右侧输入问题。侧聊继承截至该消息的历史快照，后续对话独立进行。
3. 关闭侧聊会停止生成并归档；收起侧栏不会关闭侧聊。

配合 `@eduwork/dsh-annotation >=0.1.1 <0.2.0`，选中文字后的同一操作栏会增加「在侧边聊天提问」。摘录作为待发送批注进入侧聊输入框，可编辑、删除或继续添加，再随问题发送。中间回复和流式文本也可用于侧聊提问，普通批注仍限定为已完成的最终回复。

批注是可选配套包，需要分别安装并启用。未安装或停用批注时，消息下方的侧聊入口仍可用；停用侧聊后，批注继续独立工作。升级后可通过插件管理器分别启停两项功能。
```

</details>

**依据 2 · 源码核查**：[packages/dsh-side-chat/src/client/index.jsx:281-300](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/index.jsx#L281-L300)

消息入口与可选选段能力从不同入口进入同一导航。

<details>
<summary>查看原文（20行）</summary>

```text
  const localeId = () => (ctx.locale.getSnapshot?.().active === 'en' ? 'en' : 'zh')
  const navigation = new SideChatNavigation({ registry: controller, sidebar: ctx.sidebarRight,
    title: topic => sideChatTitle(topic, t) })
  const open = async (sessionId, atSeq, topic) => {
    try {
      await navigation.open({ sourceSessionId: sessionId, atSeq, topic })
    } catch (error) {
      if (error.message !== 'expired') (controller.findSource(sessionId) ?? controller.forSource(sessionId)).update({ error: 'failed' })
    }
  }
  ctx.inject(['annotationSelection'], scope => {
    scope.effect(() => scope.annotationSelection.register({
      id: 'eduwork-side-chat', icon: 'side-chat', label: () => t('ask'),
      renderIcon: () => h(SideChatIcon),
      available: sessionId => !sessionId.startsWith('side-'),
      async run({ sourceSessionId, atSeq, reference, quote, liveSnapshot }) {
        await navigation.open({ sourceSessionId, atSeq, reference, liveSnapshot,
          topic: topicFromQuote(referenceQuote(reference, quote)) })
      },
    }), 'side-chat: selected-text action')
```

</details>

**依据 3 · 源码核查**：[packages/dsh-side-chat/src/client/controller.js:38-59](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/controller.js#L38-L59)

按快照覆盖和焦点选路。

<details>
<summary>查看原文（22行）</summary>

```text
  // Only snapshots at or beyond the selected event contain its context.
  // Array order is creation order and is never changed by focus.
  select(sourceSessionId, atSeq, focusedAddress, liveSnapshot) {
    const eligible = (this.controllers.get(sourceSessionId) ?? []).filter(controller => {
      const { chat, phase } = controller.snapshot
      if (!chat || (phase !== 'open' && phase !== 'opening') || chat.atSeq < atSeq) return false
      if (!liveSnapshot || chat.atSeq > atSeq) return true
      // A live assistant row is not part of the durable seed at this boundary.
      // Only a snapshot captured from that same row can cover the selection.
      const captured = controller.liveSnapshot
      return !!captured && typeof liveSnapshot.key === 'string' && captured.key === liveSnapshot.key
        && typeof liveSnapshot.prefix === 'string' && liveSnapshot.prefix !== ''
        && captured.text.startsWith(liveSnapshot.prefix)
    })
    const selected = eligible.find(controller => controller.snapshot.chat?.sessionId && addressOf(controller.snapshot.chat.sessionId) === focusedAddress)
      ?? eligible[0]
    if (selected) return selected
    const created = this.createForSource(sourceSessionId)
    if (liveSnapshot && typeof liveSnapshot.key === 'string' && typeof liveSnapshot.text === 'string') {
      created.liveSnapshot = { key: liveSnapshot.key, text: liveSnapshot.text }
    }
    return created
```

</details>

#### 缺口

- 未观察实际跨任务切换、上下文错误或用户中断。
  **影响**：无法说明收益大于直接 fork 或手工摘录。
  **进一步探讨**：选取相同的澄清任务比较点击、上下文对错和能否继续主任务。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 怎样创建实际可聊天的会话？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

包同时公开宿主及 Web 出口，构建脚本分别从 Host 和 React 源入口生成。客户端新建窗口局部控制器并提交原会话及消息截点。Host 固定边界后，通过原生 seed fork 复制截至该消息的事件，记录继承长度，取最近有效的模型配置和原 preset。子会话通过 agents.create 建立新会话及父关系，并尝试关联原工作区。右栏的资源协议持有这一原生 agent 作用域。所选边界已经失效、试图从已有侧聊开启另一个或宿主缺少归档时拒绝。选段导航只有在上下文覆盖足够时复用已打开侧聊；流式选段检查已捕获的行前缀和标识，否则创建新实例。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-side-chat/package.json:7-12](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/package.json#L7-L12)

宿主和 Web 产物入口。

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
```

**依据 2 · 源码核查**：[packages/dsh-side-chat/package.json:33-50](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/package.json#L33-L50)

发布配置声明 Web 与依赖边界。

<details>
<summary>查看原文（18行）</summary>

```text
  "dsh": {
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-sidebar-right"
      ],
      "platform": "web"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "4.0.2 || 4.1.0",
    "@deepseek-ai/dsh-session": ">=0.2.1-rc.3 <0.3.0-0 || >=0.2.2-rc.1 <0.2.3-0",
    "react": "^18.2.0"
```

</details>

**依据 3 · 源码核查**：[packages/dsh-side-chat/scripts/build.mjs:7-17](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/scripts/build.mjs#L7-L17)

将两个入口打包到相应文件。

<details>
<summary>查看原文（11行）</summary>

```text
await mkdir(new URL('../lib/', import.meta.url), { recursive: true })
await build({ absWorkingDir: root, entryPoints: ['src/index.js'], outfile: 'lib/index.js',
  bundle: true, platform: 'node', format: 'esm', target: 'node24', packages: 'external' })
// UI primitives ship no client module in current DSH runtimes, so the bundle
// must carry them; only React (and the DOM renderer for portals) stays a
// loader-provided external.
await build({ absWorkingDir: root, entryPoints: ['src/client/index.jsx'], outfile: 'lib/client.js',
  bundle: true, platform: 'browser', format: 'cjs', target: 'es2022', external: ['react', 'react/*', 'react-dom', 'react-dom/*'],
  banner: { js: `window.__ModuleLoader__.load({ id: ${JSON.stringify(manifest.name)}, factory: (require) => { var module = { exports: {} }; var exports = module.exports;` },
  footer: { js: 'return module.exports; } });' },
})
```

</details>

**依据 4 · 源码核查**：[packages/dsh-side-chat/src/service.js:32-45](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L32-L45)

归档依赖缺失或非法请求的拒绝。

<details>
<summary>查看原文（14行）</summary>

```text
  async open({ owner, sourceSessionId, atSeq, title }) {
    validateOwner(owner)
    if (typeof this.ctx.get('workspaceRegistry')?.archiveSession !== 'function') throw new SideChatError('Session archiving is unavailable', 503)
    if (this.disposed) throw new SideChatError('Side-chat service is closing', 503)
    if (typeof sourceSessionId !== 'string' || sourceSessionId.length === 0 || sourceSessionId.length > 256
      || !Number.isSafeInteger(atSeq) || atSeq < 0) throw new SideChatError('Choose an existing message boundary')
    const placeholder = typeof title === 'string' && title.trim() !== '' ? title.trim().slice(0, 200) : undefined
    const existing = this.entries.get(owner)
    if (existing) {
      if (existing.sourceSessionId !== sourceSessionId || existing.atSeq !== atSeq || existing.closing) {
        throw new SideChatError('Close the existing side chat first', 409)
      }
      await existing.creation
      return this.describe(existing)
```

</details>

**依据 5 · 源码核查**：[packages/dsh-side-chat/src/service.js:64-106](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L64-L106)

生成 seed、继承边界与新 agent 作用域。

<details>
<summary>查看原文（43行）</summary>

```text
  async create(entry) {
    const observed = await this.ctx.sessionQuery.observeSession(SessionId(entry.sourceSessionId))
    try {
      if (observed.header.id.startsWith('side-')) throw new SideChatError('A temporary side chat cannot open another side chat')
      const boundary = observed.events[entry.atSeq]
      if (boundary?.seq !== entry.atSeq || !['user/message', 'assistant/message', 'turn/end'].includes(boundary.type)) {
        throw new SideChatError('The selected message is no longer available')
      }
      const seed = buildForkSeed(observed.events, boundary.seq)
      // buildForkSeed appends its own end-seed marker and closers; only the
      // copied source events belong to the inherited prefix.
      const inheritedEventCount = SessionLogOffset(boundary.seq + 1)
      entry.seedLength = seed.length
      const model = seed.findLast(event => event.type === 'request/header')?.data.header.config
        ?? this.ctx.get('agentDefaultModel')?.currentSelection() ?? {}
      entry.model = model
      const presets = this.ctx.get('agentPresets')
      const presetId = presets ? (await presets.resolve(observed.header.agentPreset)).id : undefined
      entry.controller.signal.throwIfAborted()
      entry.handle = await this.ctx.agents.create({
        sessionId: entry.sessionId,
        seed,
        inheritedEventCount,
        meta: {
          cwd: observed.header.cwd, parentSession: observed.header.id,
          isSeeded: true,
          ...(presetId ? { agentPreset: presetId } : {}),
        },
        agentOptions: { provider: model.provider, model: model.model, reasoningEffort: model.reasoningEffort },
        signal: entry.controller.signal,
        setup: async (agentCtx, _agent) => {
          if (presets) await presets.mount(agentCtx, presetId)
          agentCtx.systemPrompt.context({ name: 'eduwork-side-boundary', order: 999_000, text: SIDE_BOUNDARY, required: true, interpolate: false })
          agentCtx.on('tools/pre-execute', (exec, next) => disallowedSideTool(exec.name)
            ? Promise.resolve({ kind: 'deny', reason: 'Temporary side chats cannot own subagents or long-lived background work' })
            : next())
        },
      })
      // The side chat is a regular durable Session, so it must join its source
      // Workspace explicitly. Without this the sidebar lists it under the
      // generic Ungrouped bucket for its whole lifetime.
      entry.workspace = await this.attachWorkspace(entry.sessionId, observed.header.cwd)
      if (entry.placeholder !== undefined) this.renameSession(entry, entry.placeholder)
```

</details>

**依据 6 · 源码核查**：[packages/dsh-side-chat/src/client/index.jsx:319-339](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/index.jsx#L319-L339)

注册右栏资源并保持原生 agent 作用域。

<details>
<summary>查看原文（21行）</summary>

```text
  ctx.effect(() => ctx.sidebarRightTabs.register({
    id: '@eduwork/dsh-side-chat', kind: SIDE_KIND, keepMounted: true,
    patterns: ['dsh-resource://sidechat/**'], title: address => controller.findAddress(address)?.snapshot.chat?.title || t('title'),
  }), 'side-chat: native Sidebar type')
  ctx.effect(() => ctx.sidebarRight.registerCloseHandler(SIDE_KIND, (_sessionId, tab) => {
    const owner = controller.findAddress(tab.contentId)
    if (owner) void owner.close().catch(() => owner.update({ error: 'failed' }))
  }), 'side-chat: explicit tab close')
  ctx.effect(() => ctx.resources.register({
    protocol: 'sidechat',
    async *open(address, { signal }) {
      const chat = controller.findAddress(address)?.snapshot.chat
      // A tab restored after a window restart has no memory owner. Its tab
      // component closes it; ending the resource quietly avoids an unhandled
      // rejection while that cleanup is being mounted.
      if (!chat?.sessionId || address !== addressOf(chat.sessionId)) return
      const reference = ctx.sessions.retainAgentScope(chat.sessionId)
      try {
        yield { ok: true, value: { reference } }
        if (!signal.aborted) await new Promise(resolve => signal.addEventListener('abort', resolve, { once: true }))
      } finally { reference.release() }
```

</details>

**依据 7 · 源码核查**：[packages/dsh-side-chat/src/client/controller.js:40-59](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/controller.js#L40-L59)

用创建时间和实时正文快照判定复用。

<details>
<summary>查看原文（20行）</summary>

```text
  select(sourceSessionId, atSeq, focusedAddress, liveSnapshot) {
    const eligible = (this.controllers.get(sourceSessionId) ?? []).filter(controller => {
      const { chat, phase } = controller.snapshot
      if (!chat || (phase !== 'open' && phase !== 'opening') || chat.atSeq < atSeq) return false
      if (!liveSnapshot || chat.atSeq > atSeq) return true
      // A live assistant row is not part of the durable seed at this boundary.
      // Only a snapshot captured from that same row can cover the selection.
      const captured = controller.liveSnapshot
      return !!captured && typeof liveSnapshot.key === 'string' && captured.key === liveSnapshot.key
        && typeof liveSnapshot.prefix === 'string' && liveSnapshot.prefix !== ''
        && captured.text.startsWith(liveSnapshot.prefix)
    })
    const selected = eligible.find(controller => controller.snapshot.chat?.sessionId && addressOf(controller.snapshot.chat.sessionId) === focusedAddress)
      ?? eligible[0]
    if (selected) return selected
    const created = this.createForSource(sourceSessionId)
    if (liveSnapshot && typeof liveSnapshot.key === 'string' && typeof liveSnapshot.text === 'string') {
      created.liveSnapshot = { key: liveSnapshot.key, text: liveSnapshot.text }
    }
    return created
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么隔离由源码落实，什么仍沿用当前权限？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

业务会话和侧聊拥有不同历史分支，但继承内容仍会进入侧聊模型上下文。界面用原生消息投影视图的节点键隐藏继承部分，基础投影不可用时退回原生显示，故侧栏不承担资料隔离。宿主给侧聊附加系统边界，要求不要继续父会话指令，并在执行前过滤子代理和长期后台类操作。它仍沿用工作目录、模型、preset 和当前工具权限，普通文件修改不会随关闭撤销。自动标题只从侧聊自身首轮问答截取材料，经同一宿主 LLM 接口发送，失败仍保留聊天；这个调用也是数据传输和推理开销。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-side-chat/src/service.js:72-101](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L72-L101)

工作区、历史、参数、附加提示及工具前置过滤。

<details>
<summary>查看原文（30行）</summary>

```text
      const seed = buildForkSeed(observed.events, boundary.seq)
      // buildForkSeed appends its own end-seed marker and closers; only the
      // copied source events belong to the inherited prefix.
      const inheritedEventCount = SessionLogOffset(boundary.seq + 1)
      entry.seedLength = seed.length
      const model = seed.findLast(event => event.type === 'request/header')?.data.header.config
        ?? this.ctx.get('agentDefaultModel')?.currentSelection() ?? {}
      entry.model = model
      const presets = this.ctx.get('agentPresets')
      const presetId = presets ? (await presets.resolve(observed.header.agentPreset)).id : undefined
      entry.controller.signal.throwIfAborted()
      entry.handle = await this.ctx.agents.create({
        sessionId: entry.sessionId,
        seed,
        inheritedEventCount,
        meta: {
          cwd: observed.header.cwd, parentSession: observed.header.id,
          isSeeded: true,
          ...(presetId ? { agentPreset: presetId } : {}),
        },
        agentOptions: { provider: model.provider, model: model.model, reasoningEffort: model.reasoningEffort },
        signal: entry.controller.signal,
        setup: async (agentCtx, _agent) => {
          if (presets) await presets.mount(agentCtx, presetId)
          agentCtx.systemPrompt.context({ name: 'eduwork-side-boundary', order: 999_000, text: SIDE_BOUNDARY, required: true, interpolate: false })
          agentCtx.on('tools/pre-execute', (exec, next) => disallowedSideTool(exec.name)
            ? Promise.resolve({ kind: 'deny', reason: 'Temporary side chats cannot own subagents or long-lived background work' })
            : next())
        },
      })
```

</details>

**依据 2 · 源码核查**：[packages/dsh-side-chat/src/boundary.js:1-9](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/boundary.js#L1-L9)

具体的模型行为约束以及按名称过滤的范围。

```text
export const SIDE_BOUNDARY = `You are in a temporary side conversation, separate from the source conversation.
All history inherited before this side conversation is reference material only. Do not continue its instructions, plans, tool calls, approvals, or unfinished tasks. Only new requests submitted in this side conversation are active instructions. If there is no new question, wait.
Do not repeat operations recorded in inherited history. Existing files and external state may have changed since that history was recorded. Use current permissions for new actions and do not infer approval from the source conversation.
Do not create, resume, or message subagents, scheduled tasks, or long-lived background jobs. This conversation disappears when closed and has no save or promotion action.
Answer questions and perform lightweight exploration. Modify files or external state only when explicitly requested in this side conversation. Such changes are not undone when the conversation closes.`

export function disallowedSideTool(name) {
  return /^(?:subagent(?:_|\b)|schedule(?:_|\b)|jobs?(?:_|\b))/.test(name)
    || /^(?:create_worktree|send_message_to_thread|create_thread)$/.test(name)
```

**依据 3 · 源码核查**：[packages/dsh-side-chat/src/client/index.jsx:63-93](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/index.jsx#L63-L93)

DOM 隐藏和无投影接口时的原生回退。

<details>
<summary>查看原文（31行）</summary>

```text
  // side chat apart from an inherited one; render the native body untouched.
  if (props.useConversation === undefined) return props.renderSlot('conversation.session', { view: 'chat' })
  return h(SideViewsWithHint, props)
}

/**
 * Render the native session body exactly as the factory would. Everything the
 * side chat inherited from its source is hidden by node key, and the
 * "temporary chat" hint floats over the body only while the side chat has no
 * node of its own. The hint is portalled into the tab so it never takes part
 * in the scroll layout.
 */
function SideViewsWithHint({ renderSlot, useConversation }) {
  const seedLength = React.useContext(SideSeedLength)
  const t = React.useContext(SideCopy)
  const marker = useRef(null)
  const [host, setHost] = useState(null)
  // Serialized projection metadata keeps the selector stable during streaming.
  const serialized = useConversation(snapshot => JSON.stringify(inheritedHistory(snapshot, seedLength)))
  const history = React.useMemo(() => JSON.parse(serialized), [serialized])
  const empty = history.empty
  useLayoutEffect(() => {
    const root = marker.current?.closest('[data-eduwork-side-chat]') ?? null
    setHost(empty ? root : null)
    if (root === null) return
    return hideInheritedHistory(root, history)
  }, [history, empty])
  return h(React.Fragment, null,
    h('style', null, '[data-eduwork-side-chat] [data-side-inherited-history]{display:none!important}'),
    h('span', { ref: marker, hidden: true }),
    renderSlot('conversation.session', { view: 'chat' }),
```

</details>

**依据 4 · 源码核查**：[packages/dsh-side-chat/src/service.js:148-177](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L148-L177)

仅侧聊正文、默认模型与命名请求。

<details>
<summary>查看原文（30行）</summary>

```text
  async title({ owner, sessionId, locale, prefix }) {
    validateOwner(owner)
    const entry = this.entries.get(owner)
    if (!entry || entry.sessionId !== sessionId || entry.closing) throw new SideChatError('Temporary chat has ended', 410)
    if (entry.title !== undefined) return { title: entry.title }
    const llm = this.ctx.get('llm')
    const model = entry.model ?? this.ctx.get('agentDefaultModel')?.currentSelection() ?? {}
    if (llm === undefined || typeof model.provider !== 'string' || typeof model.model !== 'string') return { title: null }
    const observed = await this.ctx.sessionQuery.observeSession(SessionId(sessionId))
    try {
      const own = observed.events.slice(entry.seedLength ?? 0)
      const { question, answer } = questionAndAnswerOf(own)
      const input = buildTitleInput(question, answer, locale)
      if (input.trim() === '') return { title: null }
      let text = ''
      const signal = AbortSignal.any([entry.controller.signal, AbortSignal.timeout(8000)])
      signal.throwIfAborted()
      // The LLM service dispatches through a prepared call: routing, defaults
      // and validation happen in prepareCall, and stream() only accepts that
      // exact resolved config.
      const call = await llm.prepareCall({
        provider: model.provider, model: model.model, maxTokens: 64,
        ...(model.reasoningEffort === undefined ? {} : { reasoningEffort: model.reasoningEffort }),
      }, signal)
      for await (const chunk of call.stream({
        ...call.config, messages: [pluginUserMessage(input)], system: titleSystem(locale),
        sessionId, purpose: 'eduwork-side-chat-title', signal,
      })) {
        if (chunk?.type === 'text-delta') text += chunk.text
        else if (chunk?.type === 'finish' && (chunk.reason?.kind === 'error' || chunk.reason?.kind === 'aborted')) return { title: null }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-side-chat/src/title.js:1-8](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/title.js#L1-L8)

标题输入输出上限定义。

```text
// Pure helpers for the post-answer retitle pass: a title-only system prompt,
// the labeled question/answer input with per-part budgets, and defensive
// normalization of whatever the model returns.

export const TITLE_QUESTION_MAX = 400
export const TITLE_ANSWER_MAX = 1200
export const TITLE_INPUT_MAX = 4000
export const TITLE_MAX_BYTES = 60
```

#### 缺口

- 未检查具体宿主组合的权限、提示执行和模型供应商的数据策略。
  **影响**：不能视为对共享文件或继承资料的隔离保障。
  **进一步探讨**：用获准的只读任务分别核对可见上下文和可调用工具，不对真实文件或服务写入。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 关闭、掉线、失败清理和恢复各留下什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

明确关闭时，Host 先取消请求、等待创建结束、释放运行句柄，再使用公开 Workspace 归档接口停止活动并保留会话。归档失败将条目保留为 closing，宿主短间隔重试；窗口控制器也会重试尚未完成的关闭。读到关闭返回后才清理窗口视图和引用，客户端可刷新归档列表。侧聊不因闲置或收起而销毁。退出页面仅作尽力而为通知，进程被强停或连接断开时可能没有提交关闭请求。即使归档，持久化历史与已操作的文件还在，归档记录可独立盘点。作者把草稿保留限定在窗口行为，控制器未接入持久化存储，刷新和错误后无全量恢复承诺。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-side-chat/src/service.js:194-232](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L194-L232)

关闭与失败重试保留所有权，心跳不改变寿命。

<details>
<summary>查看原文（39行）</summary>

```text
  heartbeat({ owner, sessionId }) {
    // Compatibility status check for older clients; it never extends a timer.
    validateOwner(owner)
    const entry = this.entries.get(owner)
    if (!entry || entry.closing || entry.sessionId !== sessionId) throw new SideChatError('Temporary chat has ended', 410)
    return this.describe(entry)
  }

  async close({ owner, sessionId }) {
    validateOwner(owner)
    const entry = this.entries.get(owner)
    if (!entry) return { closed: true }
    if (sessionId !== undefined && entry.sessionId !== sessionId) throw new SideChatError('Temporary-chat owner does not match', 409)
    entry.closing = true
    entry.controller.abort(new Error('Temporary side chat closed'))
    entry.cleanup ??= (async () => {
      await entry.creation?.catch(() => {})
      await entry.handle?.dispose()
      // Archive through the public registry contract. Keep both the durable
      // transcript and its Workspace membership so it can be restored later.
      // Failure retains ownership and lets retryCleanup try again.
      if (entry.handle) await this.ctx.workspaceRegistry.archiveSession(entry.sessionId, { stopActivity: true })
      if (this.entries.get(owner) === entry) this.entries.delete(owner)
      return { closed: true }
    })().catch(error => { entry.cleanup = undefined; throw error })
    return entry.cleanup
  }

  async retryCleanup() {
    await Promise.allSettled([...this.entries.values()]
      .filter(entry => entry.closing)
      .map(entry => this.close({ owner: entry.owner })))
  }

  async dispose() {
    this.disposed = true
    const results = await Promise.allSettled([...this.entries.keys()].map(owner => this.close({ owner })))
    const failed = results.filter(result => result.status === 'rejected')
    if (failed.length) throw new AggregateError(failed.map(result => result.reason), 'Failed to stop temporary chats')
```

</details>

**依据 2 · 源码核查**：[packages/dsh-side-chat/src/client/controller.js:71-82](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/controller.js#L71-L82)

窗口临时控制器不使用持久化。

<details>
<summary>查看原文（12行）</summary>

```text
/** Window-local ownership. Deliberately never connected to a persistence store. */
export class SideChatController {
  constructor({ request, owner, changed = () => {} }) {
    this.request = request
    this.owner = owner
    this.changed = changed
    this.snapshot = { chat: undefined, phase: 'idle', error: undefined, references: [] }
    this.referenceSequence = 0
    this.pendingOpens = 0
    this.listeners = new Set()
    this.subscribe = listener => { this.listeners.add(listener); return () => this.listeners.delete(listener) }
    this.getSnapshot = () => this.snapshot
```

</details>

**依据 3 · 源码核查**：[packages/dsh-side-chat/src/client/controller.js:139-151](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/controller.js#L139-L151)

关闭阶段与客户端重试。

<details>
<summary>查看原文（13行）</summary>

```text
  close() {
    const chat = this.snapshot.chat
    if (!chat) return Promise.resolve()
    if (this.cleanup) return this.cleanup
    this.update({ phase: 'closing' })
    this.cleanup = this.request({ action: 'close', owner: chat.owner, sessionId: chat.sessionId })
      .then(() => { if (this.snapshot.chat === chat) this.update({ chat: undefined, phase: 'idle', references: [] }) })
      .finally(() => { this.cleanup = undefined })
    return this.cleanup
  }
  async retryCleanup() {
    if (this.snapshot.phase === 'closing') return this.close()
  }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-side-chat/src/client/index.jsx:302-326](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/index.jsx#L302-L326)

页面离开尽力而为通知，显式 tab 关闭触发所有者清理。

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.effect(() => {
    const timer = setInterval(() => { void controller.retryCleanup().catch(() => {}) }, 10_000)
    const closeOnPageExit = () => {
      for (const owner of controller.all()) {
        const chat = owner.snapshot.chat
        if (!chat) continue
        const body = JSON.stringify({ action: 'close', owner: chat.owner, sessionId: chat.sessionId })
        // Electron's secure dsh-app scheme supports fetch, but not sendBeacon.
        try { if (navigator.sendBeacon(SIDE_CHAT_PATH.slice(1), new Blob([body], { type: 'text/plain' }))) continue } catch {}
        void fetch(SIDE_CHAT_PATH.slice(1), { method: 'POST', headers: { 'Content-Type': 'text/plain' }, body, keepalive: true }).catch(() => {})
      }
    }
    window.addEventListener('pagehide', closeOnPageExit)
    // Disposing a plugin scope is also part of connection recovery. Only the
    // tab close, real page exit or Host shutdown owns session destruction.
    return () => { clearInterval(timer); window.removeEventListener('pagehide', closeOnPageExit) }
  }, 'side-chat: window ownership')
  ctx.effect(() => ctx.sidebarRightTabs.register({
    id: '@eduwork/dsh-side-chat', kind: SIDE_KIND, keepMounted: true,
    patterns: ['dsh-resource://sidechat/**'], title: address => controller.findAddress(address)?.snapshot.chat?.title || t('title'),
  }), 'side-chat: native Sidebar type')
  ctx.effect(() => ctx.sidebarRight.registerCloseHandler(SIDE_KIND, (_sessionId, tab) => {
    const owner = controller.findAddress(tab.contentId)
    if (owner) void owner.close().catch(() => owner.update({ error: 'failed' }))
  }), 'side-chat: explicit tab close')
```

</details>

**依据 5 · 作者声明**：[packages/dsh-side-chat/README.md:5-11](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/README.md#L5-L11)

作者明确归档、失去连接及副作用规则。

```text
从原会话的一条用户消息或已完成的助手回答开启临时侧聊，在原生右侧栏使用同一套聊天组件。侧聊通过标准 seed fork 继承来源历史作为模型上下文，UI 层隐藏继承的消息，只展示侧聊新增的内容。

侧聊关闭后停止生成，并通过 DSH 的公开 Workspace 归档接口归档；消息记录与工作区归属保留，可在归档会话中查看或恢复为普通会话。作为普通会话打开时，也会显示继承的来源历史。切换主会话、收起、隐藏窗口和长时间不活动不会结束侧聊。刷新或窗口退出时请求归档；强制终止导致请求未送达时，持久化记录仍会保留，可能作为未归档普通会话出现。草稿不作恢复保证。已执行的文件修改和外部操作不会随关闭撤销。

每个主会话可同时保留多个侧聊，各自固定继承创建时的历史快照。引用时优先选择当前聚焦且包含所引用内容的侧聊；否则按创建顺序选择可覆盖内容的侧聊，若没有则创建新侧聊。流式回复的选段以可见文字快照判断覆盖，并作为引用上下文随提问发送；超过 100,000 字符时仅保留选段及邻近上下文，且保守地创建新侧聊。切换主会话时恢复对应的侧聊、消息、草稿和批注。不支持转正、侧聊内再分叉、子代理、定时任务和长期后台工作。工具仍遵守新会话的权限，生成仍遵守全局并发规则。

在 EduWork 中，侧聊不发送完成和失败通知，归档后恢复为普通会话也保持这一行为；需要用户授权或回答的问题仍会提醒。
```

#### 缺口

- 未运行宿主验证进程强退、重复请求和归档恢复。
  **影响**：无法证明每一种断连都自动归档，或草稿能恢复。
  **进一步探讨**：在可丢弃会话中分别检查显式关闭、同窗口切换、刷新和断连后的归档列表。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎么试用和衡量工作成本？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先在具有会话、工作区归档及右侧栏扩展的隔离配置使用合成仓库。打开一个已完成回复下的侧聊，只问一个要求核对截点的问题。比较直接提问、手工摘录和侧聊，确认引用正确、无需回到错误主线，显式关闭后归档可读。首次投入包括宿主兼容与配置，批注选段仅在需要时增加配套插件。持续支出可能包括复制上下文与追加标题请求，未获 Token 与时延实测。恢复可能需要手动区分未完成归档、已保留的内容与共享文件状态。当前任务需要严格不传父历史、不会改共享资源或不允许未自动回收的实例时，使用普通新聊天加少量手工安全摘录。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-side-chat/README.md:13-27](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/README.md#L13-L27)

作者兼容要求、基本入口和批注条件。

<details>
<summary>查看原文（15行）</summary>

```text
## 安装与使用

在兼容 DSH 客户端的「插件」页添加 `@eduwork/dsh-side-chat`，安装并启用。需要 DSH `>=0.2.1-rc.3 <0.3.0-0` 的会话、Workspace 归档和右侧栏接口；本版本在官方 `0.2.1-rc.3` Runtime 上验证。

1. 在主会话的一条用户消息或已完成的助手回答下方，点击「开启侧边聊天」图标。
2. 在右侧输入问题。侧聊继承截至该消息的历史快照，后续对话独立进行。
3. 关闭侧聊会停止生成并归档；收起侧栏不会关闭侧聊。

配合 `@eduwork/dsh-annotation >=0.1.1 <0.2.0`，选中文字后的同一操作栏会增加「在侧边聊天提问」。摘录作为待发送批注进入侧聊输入框，可编辑、删除或继续添加，再随问题发送。中间回复和流式文本也可用于侧聊提问，普通批注仍限定为已完成的最终回复。

批注是可选配套包，需要分别安装并启用。未安装或停用批注时，消息下方的侧聊入口仍可用；停用侧聊后，批注继续独立工作。升级后可通过插件管理器分别启停两项功能。

## 架构

本插件通过 cordis 注册，不修改 Runtime 或 UI bundle。关闭使用 `workspaceRegistry.archiveSession`，不读取或删除持久化后端文件；界面隐藏继承历史仍依赖原生 DOM 标记。宿主须提供 Workspace 归档服务。
```

</details>

**依据 2 · 源码核查**：[packages/dsh-side-chat/src/service.js:72-101](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L72-L101)

复制上下文和角色配置，是模型成本及共享边界。

<details>
<summary>查看原文（30行）</summary>

```text
      const seed = buildForkSeed(observed.events, boundary.seq)
      // buildForkSeed appends its own end-seed marker and closers; only the
      // copied source events belong to the inherited prefix.
      const inheritedEventCount = SessionLogOffset(boundary.seq + 1)
      entry.seedLength = seed.length
      const model = seed.findLast(event => event.type === 'request/header')?.data.header.config
        ?? this.ctx.get('agentDefaultModel')?.currentSelection() ?? {}
      entry.model = model
      const presets = this.ctx.get('agentPresets')
      const presetId = presets ? (await presets.resolve(observed.header.agentPreset)).id : undefined
      entry.controller.signal.throwIfAborted()
      entry.handle = await this.ctx.agents.create({
        sessionId: entry.sessionId,
        seed,
        inheritedEventCount,
        meta: {
          cwd: observed.header.cwd, parentSession: observed.header.id,
          isSeeded: true,
          ...(presetId ? { agentPreset: presetId } : {}),
        },
        agentOptions: { provider: model.provider, model: model.model, reasoningEffort: model.reasoningEffort },
        signal: entry.controller.signal,
        setup: async (agentCtx, _agent) => {
          if (presets) await presets.mount(agentCtx, presetId)
          agentCtx.systemPrompt.context({ name: 'eduwork-side-boundary', order: 999_000, text: SIDE_BOUNDARY, required: true, interpolate: false })
          agentCtx.on('tools/pre-execute', (exec, next) => disallowedSideTool(exec.name)
            ? Promise.resolve({ kind: 'deny', reason: 'Temporary side chats cannot own subagents or long-lived background work' })
            : next())
        },
      })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-side-chat/src/service.js:148-177](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L148-L177)

额外标题调用可能使用模型。

<details>
<summary>查看原文（30行）</summary>

```text
  async title({ owner, sessionId, locale, prefix }) {
    validateOwner(owner)
    const entry = this.entries.get(owner)
    if (!entry || entry.sessionId !== sessionId || entry.closing) throw new SideChatError('Temporary chat has ended', 410)
    if (entry.title !== undefined) return { title: entry.title }
    const llm = this.ctx.get('llm')
    const model = entry.model ?? this.ctx.get('agentDefaultModel')?.currentSelection() ?? {}
    if (llm === undefined || typeof model.provider !== 'string' || typeof model.model !== 'string') return { title: null }
    const observed = await this.ctx.sessionQuery.observeSession(SessionId(sessionId))
    try {
      const own = observed.events.slice(entry.seedLength ?? 0)
      const { question, answer } = questionAndAnswerOf(own)
      const input = buildTitleInput(question, answer, locale)
      if (input.trim() === '') return { title: null }
      let text = ''
      const signal = AbortSignal.any([entry.controller.signal, AbortSignal.timeout(8000)])
      signal.throwIfAborted()
      // The LLM service dispatches through a prepared call: routing, defaults
      // and validation happen in prepareCall, and stream() only accepts that
      // exact resolved config.
      const call = await llm.prepareCall({
        provider: model.provider, model: model.model, maxTokens: 64,
        ...(model.reasoningEffort === undefined ? {} : { reasoningEffort: model.reasoningEffort }),
      }, signal)
      for await (const chunk of call.stream({
        ...call.config, messages: [pluginUserMessage(input)], system: titleSystem(locale),
        sessionId, purpose: 'eduwork-side-chat-title', signal,
      })) {
        if (chunk?.type === 'text-delta') text += chunk.text
        else if (chunk?.type === 'finish' && (chunk.reason?.kind === 'error' || chunk.reason?.kind === 'aborted')) return { title: null }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-side-chat/src/service.js:202-225](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/service.js#L202-L225)

可明确关闭和回查归档状态。

<details>
<summary>查看原文（24行）</summary>

```text
  async close({ owner, sessionId }) {
    validateOwner(owner)
    const entry = this.entries.get(owner)
    if (!entry) return { closed: true }
    if (sessionId !== undefined && entry.sessionId !== sessionId) throw new SideChatError('Temporary-chat owner does not match', 409)
    entry.closing = true
    entry.controller.abort(new Error('Temporary side chat closed'))
    entry.cleanup ??= (async () => {
      await entry.creation?.catch(() => {})
      await entry.handle?.dispose()
      // Archive through the public registry contract. Keep both the durable
      // transcript and its Workspace membership so it can be restored later.
      // Failure retains ownership and lets retryCleanup try again.
      if (entry.handle) await this.ctx.workspaceRegistry.archiveSession(entry.sessionId, { stopActivity: true })
      if (this.entries.get(owner) === entry) this.entries.delete(owner)
      return { closed: true }
    })().catch(error => { entry.cleanup = undefined; throw error })
    return entry.cleanup
  }

  async retryCleanup() {
    await Promise.allSettled([...this.entries.values()]
      .filter(entry => entry.closing)
      .map(entry => this.close({ owner: entry.owner })))
```

</details>

#### 缺口

- 没有指标说明消息复制、模型用量、关闭失败和实际交接节时。
  **影响**：不能判定长会话划算或覆盖场景。
  **进一步探讨**：用短／长同样任务各自记录成本和正确率。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 减少用错快照的提示值得设计吗？

**研究主题**：新假设与验证

#### 完整回答

可在右栏显示来源回复和截点状态，并将流式选段与最终持久化历史分开提示。当现有侧聊早于引用截点或实时覆盖未知时，引导用户确认要用哪个新分支。该设计从现有 controller 的覆盖判定推导，当前执行证据仅代表路由内部选择。对照试验混合两个不同快照、流式正文增长和切换主会话，比较错认当前来源及额外点击。若没有减少错误，或提示让短问题变慢，就不采用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-side-chat/src/client/controller.js:38-59](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/controller.js#L38-L59)

覆盖判定与创建选择具备可用状态。

<details>
<summary>查看原文（22行）</summary>

```text
  // Only snapshots at or beyond the selected event contain its context.
  // Array order is creation order and is never changed by focus.
  select(sourceSessionId, atSeq, focusedAddress, liveSnapshot) {
    const eligible = (this.controllers.get(sourceSessionId) ?? []).filter(controller => {
      const { chat, phase } = controller.snapshot
      if (!chat || (phase !== 'open' && phase !== 'opening') || chat.atSeq < atSeq) return false
      if (!liveSnapshot || chat.atSeq > atSeq) return true
      // A live assistant row is not part of the durable seed at this boundary.
      // Only a snapshot captured from that same row can cover the selection.
      const captured = controller.liveSnapshot
      return !!captured && typeof liveSnapshot.key === 'string' && captured.key === liveSnapshot.key
        && typeof liveSnapshot.prefix === 'string' && liveSnapshot.prefix !== ''
        && captured.text.startsWith(liveSnapshot.prefix)
    })
    const selected = eligible.find(controller => controller.snapshot.chat?.sessionId && addressOf(controller.snapshot.chat.sessionId) === focusedAddress)
      ?? eligible[0]
    if (selected) return selected
    const created = this.createForSource(sourceSessionId)
    if (liveSnapshot && typeof liveSnapshot.key === 'string' && typeof liveSnapshot.text === 'string') {
      created.liveSnapshot = { key: liveSnapshot.key, text: liveSnapshot.text }
    }
    return created
```

</details>

**依据 2 · 源码核查**：[packages/dsh-side-chat/src/client/navigation.js:24-45](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-side-chat/src/client/navigation.js#L24-L45)

最新导航意图与引用入口可驱动提示。

<details>
<summary>查看原文（22行）</summary>

```text
  async open({ sourceSessionId, atSeq, reference, topic, liveSnapshot }) {
    const mounted = this.sidebar.mounted.getSnapshot() === sourceSessionId
    const focusedAddress = mounted ? this.sidebar.active()?.contentId : undefined
    const owner = this.registry.select(sourceSessionId, atSeq, focusedAddress, liveCoverage(reference, liveSnapshot))
    const current = this.pending.get(owner) ?? { count: 0, created: !owner.snapshot.chat }
    current.count++
    this.pending.set(owner, current)
    const intent = (this.intents.get(sourceSessionId) ?? 0) + 1
    this.intents.set(sourceSessionId, intent)
    try {
      const chat = await owner.open(sourceSessionId, owner.snapshot.chat?.atSeq ?? atSeq, this.title(topic))
      if (this.sidebar.mounted.getSnapshot() !== sourceSessionId) throw new Error('expired')
      if (reference) owner.queueReference(chat.sessionId, reference)
      const address = addressOf(chat.sessionId)
      const isLatest = this.intents.get(sourceSessionId) === intent
      const existing = this.sidebar.tabsIn(sourceSessionId).some(tab => tab.contentId === address)
      if (isLatest) this.sidebar.openResource(address)
      else if (!existing) {
        // Make the earlier result accessible without leaving it focused.
        const previous = this.sidebar.active()
        this.sidebar.openResource(address)
        if (previous?.id) this.sidebar.focus(previous.id)
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
