# AI-HUB 移动端插件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[59c6d11](https://github.com/WNLUO/dsh-mobile-plugin/tree/59c6d11811c63a5c828b5f8e02450b009e0245ed)

<!-- BEGIN META -->
[![GitHub ★ 988](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=988&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WNLUO/dsh-mobile-plugin) [![npm 30d 11,601,368](https://img.shields.io/static/v1?label=npm+30d&message=11%2C601%2C368&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin) [![最新发布 2026-12-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin)
<!-- END META -->

> **功能**：为手机和平板提供 DSH 桌面会话接口，支持通过局域网或中转连接电脑。

> **亮点**：手机没拿到发送响应时，还能结合宿主接收记录与近期历史核实普通消息，减少仅凭聊天文本猜测的需要。[Q03](#research-q03)

> **主要限制**：投递命中不代表模型已完成。已派发命令的记录键又与普通查询不同，不能据一次未命中决定重发。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 手机续聊依赖哪一端持续运行？](#detail-section-11)
  - [Q02 · 能查看会话的手机也能发送和撤销设备吗？](#detail-section-12)
  - [Q03 · 手机丢失发送响应后，如何判断宿主收到了普通消息？](#detail-section-13)
  - [Q04 · 斜杠命令可以直接套用普通投递判断吗？](#detail-section-14)
  - [Q05 · 哪些情况下值得承担额外的部署与维护？](#detail-section-15)
  - [Q06 · 如何检验更细的回执提示是否有用？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：离开工位的用户可以在手机上继续电脑里的 DSH 会话，查看上一条消息的接收情况。

远程桌面可以查看原窗口，复制聊天摘要也能异地接续。前者需操作完整桌面，后者需重新匹配原任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 手机续聊 | 向原会话发送内容 | 需要输入权限 |
| 回查 | 确认接收与轮次状态 | 受历史保留范围限制 |
| 设备管理 | 撤销配对设备 | 断流另需验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的 DSH 与 Web 服务 | 必需 | 挂载移动接口 | 无法接入当前会话 |
| 已配对的移动端 | 远程操作需要 | 按设备权限请求 | 可能只能查看 |
| 可达线路 | 必需 | 连接宿主 | 需检查宿主和网络 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核对宿主和配对权限 | 确认可撤销 |
| 加载 | 宿主启动运行时 | 核对当前版本 |
| 试发 | 用户在独立会话发送一条消息 | 原会话能查回执 |
| 验收 | 用户比对两端答复并撤销设备 | 检查旧连接及重连结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 客户端与网络费用未知 | 安装配对和核对线路 | 耗时未测 |
| 持续使用 | 宿主在线、流量与模型额度 | 跟进权限及版本 | 费用依部署而变 |
| 失败恢复 | 重新下载和联网费用未知 | 复核设备与消息状态 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 投递回查 | 可合并接收记录与历史 | 弱网误重发率 |
| 设备撤销 | 返回撤销量和断流数 | 所有线路的退出效果 |

> **思考**：投递命中不代表模型已完成。已派发命令的记录键又与普通查询不同，不能据一次未命中决定重发。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：手机没拿到发送响应时，还能结合宿主接收记录与近期历史核实普通消息，减少仅凭聊天文本猜测的需要。[Q03](#research-q03)

同一上下文中的并发请求可共用结果，持久接收记录又独立支持回查。移植时需要宿主保留请求标识，并区分命令与对话事件。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

投递命中不代表模型已完成。已派发命令的记录键又与普通查询不同，不能据一次未命中决定重发。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用独立会话验证手机和电脑看到同一轮答复，再核对设备撤销和重新连接。无法确认线路或退出效果时，关闭移动入口并回到桌面。[Q02](#research-q02) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认普通消息回查与权限区分，跨设备体验和提示收益尚未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/index.js、lib/shell/runtime.js、lib/impl.js、lib/routes/mobile-api.js、lib/mobile/guarded.js、lib/mobile/permissions.js、lib/mobile/paired-devices.js、lib/mobile/session-send.js、lib/mobile/session-cache.js、lib/mobile/delivery-receipts.js、lib/mobile/session-delivery.js、lib/mobile/turn-step-pages.js、lib/shared/binary-download.cjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查桌面插件及包内实现，未验证手机端实际展示、运营中转或系统更新。
- 下一步：在可控会话对照两端消息、命令事件和最后答复，记录断线恢复与设备撤销后的实际状态。

**分析版本**

- **仓库**：[WNLUO/dsh-mobile-plugin](https://github.com/WNLUO/dsh-mobile-plugin)
- **版本号**：0.5.197（[固定提交 59c6d11](https://github.com/WNLUO/dsh-mobile-plugin/tree/59c6d11811c63a5c828b5f8e02450b009e0245ed)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把接收、历史出现和任务结束分开提示，观察弱网下的误重发是否减少。[Q06](#research-q06)

在可控会话对照两端消息、命令事件和最后答复，记录断线恢复与设备撤销后的实际状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 51 | 5550 | — | — | 106803 |
| .js | source | 260 | 71082 | 48978 | 18039 | — |
| .mjs | source | 27 | 5439 | 4089 | 983 | — |
| .cjs | source | 145 | 31218 | 22603 | 6981 | — |
| .cjs | test | 423 | 109594 | 89652 | 12367 | — |
| .ts | source | 42 | 15779 | 13824 | 1590 | — |
| .tsx | source | 54 | 13588 | 10791 | 2171 | — |
| .mjs | test | 3 | 644 | 515 | 81 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 78](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=78&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 73](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=73&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：离开电脑后，能否可靠判断同一消息已被宿主接收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机续聊依赖哪一端持续运行？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

需要离开工位又想跟进长任务的人，可以在手机上操作电脑里的既有会话。与把摘要复制到另一段聊天相比，原工作区和会话身份得以保留。若只是偶尔看最终结果，回到电脑再查看也许更简单。移动端合格的结果要能对应原会话和实际轮次。

桌面补丁把服务插入当前配置，依赖 Web 服务的外壳启动运行时，再由选中的实现挂载移动路由。当前包中的实现允许公用中转保底，只有显式关闭该选项才禁用这条装配。中转和同网直连都需要可达的宿主，不能据此推断电脑休眠后仍能续聊。更新后还要核对实际运行版本，不能仅凭磁盘文件推断。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:40-44](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/README.md#L40-L44)

作者描述两端工作区和已读同步

```text

- 新建、接着聊、改名、搜索会话，也能从任意一条分出分支单独往下走。
- 工作区建、改名、删除、置顶、归档都在手机上完成，排序会同步回电脑。
- 回复逐块流式到达，跑到一半就能看见；工具调用也是实时的。
- 手机上读过，电脑那边的未读绿点跟着消失；侧边栏的展开状态两边同步。
```

**依据 2 · 作者声明**：[README.md:58-59](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/README.md#L58-L59)

列出连接方式

```text
- 连法有好几条，手机自己挨个试、挑能通的那条：经 relay v2 隧道从公网连回来、同一个 Wi-Fi 下走局域网直连，也能用自建穿透的直连地址、IPv6 直连、TCP 直连和点对点直连。
- 局域网默认端口是 **51887**，已有配置沿用保存的端口。占用时先重试原端口，仍被占就自动换到可用端口并保存——不看你配了什么、也不看手机是什么版本；只有自己勾了「固定端口」才保留原端口并提示释放占用。公网入口另走插件专属回环入口，不再依赖局域网默认端口；被占时自动绕开，绕不开时面板弹窗给指引。
```

**依据 3 · 源码核查**：[package.json:2-11](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/package.json#L2-L11)

包入口与宿主版本声明

<details>
<summary>查看原文（10行）</summary>

```text
  "name": "dsh-mobile-plugin",
  "version": "0.5.197",
  "description": "Mobile API (/api/mobile/v1) and relay client for the DSH mobile app — desktop profile build (dsh 0.2.x / 0.3.x, peers resolved by the host)",
  "license": "MIT",
  "icon": "./icon.png",
  "engines": {
    "dsh": ">=0.2.0-0 || ^0.3.0-0"
  },
  "type": "module",
  "main": "lib/index.js",
```

</details>

**依据 4 · 源码核查**：[package.json:103-113](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/package.json#L103-L113)

补丁与客户端依赖

<details>
<summary>查看原文（11行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer"
      ]
```

</details>

**依据 5 · 源码核查**：[cordis.patch.yml:19-21](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/cordis.patch.yml#L19-L21)

加载插件

```text
- insert:
    - id: dsh-mobile
      name: 'dsh-mobile-plugin'
```

**依据 6 · 源码核查**：[lib/index.js:44-44](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/index.js#L44-L44)

声明 Web 依赖

```text
export const inject = ['webServer']
```

**依据 7 · 源码核查**：[lib/index.js:220-224](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/index.js#L220-L224)

运行时启动并报告版本

```text
  runtime
    .start(ctx, { log })
    .then(() => {
      log('info', 'dsh-mobile-plugin: 已装载 %s（来源 %s）', runtime.status().version, runtime.status().source)
      // 每 2 分钟让已落盘的正式版接管 OTA，并补上「盘上比运行中新」的那次换代（补换代不
```

**依据 8 · 源码核查**：[lib/shell/runtime.js:326-336](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/shell/runtime.js#L326-L336)

执行所选代的实现

<details>
<summary>查看原文（11行）</summary>

```text
    // 用代自己声明的 inject，不写死：`lib/impl.js` 的 inject 是**按运行时二选一**的
    // （旧运行时多一个 `apiProxy`，0.2.0 没有）。写死成 `['webServer','sessions']` 会让
    // 旧运行时上读 `ctx.apiProxy` 抛 "cannot get property apiProxy without inject"。
    // 测试里的假代没声明 inject 时退回外壳默认值。
    const inject = Array.isArray(loaded.inject) && loaded.inject.length > 0 ? loaded.inject : DEFAULT_INJECT
    beginActivation()
    const owner = stageHttp
    const apply = (generationCtx, config) => loaded.apply(generationCtx.extend({
      get webServer() {
        // 按调用方重新取服务，保留子插件的 Context 与 Service 内部 effect 归属。
        const server = Reflect.get(generationCtx, 'webServer', this)
```

</details>

**依据 9 · 源码核查**：[lib/impl.js:475-477](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/impl.js#L475-L477)

中转开关

```text
  // 2026-12-14：publicRelayFallback 显式 false 时不装配公用中转保底，开关从 relay.json 的配置投影里读。
  const publicRelay = mountPublicRelay({ enabled: settings.get().publicRelayFallback !== false, mount, warn, settings, getState: () => state, ctx, name, upstreamPortOf: () => ctx.webServer.port, upstreamHostOf: () => ctx.webServer.host, ipVersionPolicy: state.ipVersionPolicy })
  publicRelayFacade = publicRelay
```

**依据 10 · 源码核查**：[lib/impl.js:834-838](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/impl.js#L834-L838)

注册移动路由

```text
  mount('移动端路由', () => registerMobileRoutes({
    registerRoute,
    remoteComputers,
    // 直连隧道：已配对的手机走这条拿到自己的入口地址，不用重新扫码。
    tailcat,
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 能查看会话的手机也能发送和撤销设备吗？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

这些操作走带守卫的路由，权限表把投递查询、输入和设备撤销分开。缺少对应权限会被拒绝。只查看结果的设备无需为此授予管理权限，能查回执也不能证明可以续发。

设备撤销路由把当前实例的凭据库与可用的断流回调交给处理器。先调用库撤销，随后尽力关闭流，后一步失败不会撤回前一步。这样能保留已完成的管理操作，但返回成功时仍需分别核对撤销量、现有连接和重新连接结果。不能把设备管理界面的一次操作扩展为所有网络路径已退出。

#### 证据与依据

**依据 1 · 源码核查**：[lib/routes/mobile-api.js:291-291](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/routes/mobile-api.js#L291-L291)

路由套用守卫

```text
  const route = (path, handler) => registerRoute({ kind: 'exact', path, handler: guarded(activity.withInteractionNote(path, handler)) })
```

**依据 2 · 源码核查**：[lib/mobile/guarded.js:56-71](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/guarded.js#L56-L71)

权限不足时拒绝

<details>
<summary>查看原文（16行）</summary>

```text
    // 按设备权限子集校验本条路由（见 lib/mobile/permissions.js）。位置定死在「已鉴权、
    // 已挂 record」之后、「解封」之前：越权能直接回**明文 403**，客户端不必解信封就能读懂；
    // 而 401（没登录/被踢/过期）与 403（登录了但缺这一位）必须是两种处置，不能混。
    // BASE 路由 resolve 回 null、老凭据 / 无记录 has 恒真，都自然放行。
    if (resolvePermission) {
      const need = resolvePermission(req.url || req.originalUrl || '', req.method)
      if (need === 'unknown') {
        // 没分类的路由 fail-closed：宁可这条功能报错，也别给它开一个静默的全权口子。
        return sendJson(res, 403, { ok: false, error: { code: 'permission-unclassified', message: '这条接口没有登记所需权限，暂不放行' } })
      }
      if (need && (!hasPermission || !hasPermission(req.__dshRecord, need))) {
        const granted = req.__dshRecord && Array.isArray(req.__dshRecord.permissions) ? req.__dshRecord.permissions.slice() : null
        return sendJson(res, 403, {
          ok: false,
          error: { code: 'permission-denied', message: '这台手机没有这个操作的权限，请到电脑端的插件里把权限提上来', required: need, granted },
        })
```

</details>

**依据 3 · 源码核查**：[lib/mobile/permissions.js:179-179](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/permissions.js#L179-L179)

查看权限

```text
  '/api/mobile/v1/session/delivery': V.VIEW,
```

**依据 4 · 源码核查**：[lib/mobile/permissions.js:302-302](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/permissions.js#L302-L302)

输入权限

```text
  '/api/mobile/v1/session/send': V.INPUT,
```

**依据 5 · 源码核查**：[lib/mobile/permissions.js:415-415](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/permissions.js#L415-L415)

管理权限

```text
  '/api/mobile/v1/paired-devices/revoke': V.MANAGE,
```

**依据 6 · 源码核查**：[lib/routes/mobile-api.js:809-813](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/routes/mobile-api.js#L809-L813)

传递撤销依赖

```text
  route('/api/mobile/v1/paired-devices/revoke', (ctx, req, res) => pairedDevices.handlePairedDevicesRevoke(req, res, {
    store: credentials,
    instanceId: state.instanceId || '',
    dropDeviceStreams: typeof dropDeviceStreams === 'function' ? dropDeviceStreams : undefined,
  }))
```

**依据 7 · 源码核查**：[lib/mobile/paired-devices.js:156-166](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/paired-devices.js#L156-L166)

撤销与断流分别处理

<details>
<summary>查看原文（11行）</summary>

```text
  let revoked = 0;
  try {
    revoked = store.revokeDevice(instanceId, deviceId);
  } catch (error) {
    return sendJson(res, 500, { ok: false, error: { code: 'internal', message: String(error && error.message ? error.message : error) } });
  }
  let closed = 0;
  try {
    closed = typeof deps.dropDeviceStreams === 'function' ? deps.dropDeviceStreams(deviceId, res) : 0;
  } catch { /* 尽力：断流失败不影响吊销已经落地 */ }
  return sendJson(res, 200, { ok: true, revoked, closed });
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 手机丢失发送响应后，如何判断宿主收到了普通消息？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

发送方给出客户端消息标识后，插件将它和会话标识结合，在同一上下文中复用进行中的请求。宿主成功接收后记录回执，明确拒绝时释放记录。省略标识就直接调用，缺少这层关联。持久副本写入失败不会改变发送响应，落盘成功的记录按三天有效期读取。持久记录用于回查，不能仅据此承诺跨重启发送只执行一次。

回查同时看接收记录和最近 200 条消息。任一命中都可表示已投递，只有对应消息带序号时才返回序号。没有回执且历史读取失败会分别报告会话不存在或宿主调用异常。历史窗口之外且回执过期时，未命中也无法证明当初没收到。要判断任务是否结束，还要看具体轮次的步骤与最终答复，步骤本身也可能已不可取。

#### 证据与依据

**依据 1 · 源码核查**：[lib/routes/mobile-api.js:608-611](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/routes/mobile-api.js#L608-L611)

分别注册发送与回查

```text
  route('/api/mobile/v1/session/send', sessions.handleSend)
  // 「这一发到底进没进」：App 的离线发件箱在重发之前先问一句（按 clientMessageId 回查
  // 会话正文）。只读、只看最近一窗，见 mobile/session-delivery.js。
  route('/api/mobile/v1/session/delivery', sessionDelivery.handleSessionDelivery)
```

**依据 2 · 源码核查**：[lib/mobile/session-send.js:100-110](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-send.js#L100-L110)

有无标识走不同路径

<details>
<summary>查看原文（11行）</summary>

```text
function promptOnce(ctx, clientMessageId, payload) {
  const rpcId = mobilePromptRpcId(clientMessageId);
  // 把这一发认回去的身份一起送进宿主的 prompt 请求（`request.requestId`，见
  // host-bridge/endpoints.js）。宿主要是不认识它，user 消息的 `source.rpcId` 就是那个
  // 端点自己生成的 `mobile-prompt-<uuid>` —— App 那边 `clientMessageId` 永远对不上，
  // 只能靠「同文本 + 同图数」猜着认领乐观行（实时帧里的图一旦漏读，张数对不上就彻底认领不了）。
  const request = clientMessageId ? { ...payload, requestId: rpcId } : payload;
  if (!clientMessageId) return callSessions(ctx, 'prompt', request, rpcId);
  // 同一个 clientMessageId 在本会话里只承诺一次：内核重试、以及隔了几分钟用户手点的
  // 那次，都拿同一份结果（口径见 session-cache 的 `promptOnceFor`）。
  return promptOnceFor(ctx, `${payload.sessionId}:${clientMessageId}`, () => callSessions(ctx, 'prompt', request, rpcId), rememberHostAccepted);
```

</details>

**依据 3 · 源码核查**：[lib/mobile/session-send.js:201-220](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-send.js#L201-L220)

提交与成功响应

<details>
<summary>查看原文（20行）</summary>

```text
  let promptResponse;
  try {
    promptResponse = await promptOnce(ctx, typeof body.clientMessageId === 'string' ? body.clientMessageId : '', {
      sessionId: body.sessionId,
      // 继续只接受 queue 模式（宿主 `prompt` 对空内容只在这一档放行）。
      ...(continuation ? { mode: 'queue' } : mode !== undefined ? { mode } : {}),
      content,
    });
  } catch (error) {
    const normalized = promptErrorObject(error);
    if (normalized.code === MODEL_UNAVAILABLE_ERROR.code) invalidateSessionModels(ctx, req, body.sessionId);
    return sendJson(res, 400, { ok: false, error: continuation ? continuationError(normalized) : normalized });
  }
  const { error } = unwrap(promptResponse);
  if (error) {
    const normalized = promptErrorObject(error);
    if (normalized.code === MODEL_UNAVAILABLE_ERROR.code) invalidateSessionModels(ctx, req, body.sessionId);
    return sendJson(res, 400, { ok: false, error: continuation ? continuationError(normalized) : normalized });
  }
  sendJson(res, 200, { ok: true, accepted: true });
```

</details>

**依据 4 · 源码核查**：[lib/mobile/session-cache.js:497-522](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-cache.js#L497-L522)

复用请求与成功后回调

<details>
<summary>查看原文（26行）</summary>

```text
function promptOnceFor(ctx, key, run, onAccepted) {
  const state = sendIdempotencyStateOf(ctx);
  const existing = state.get(key);
  if (existing) return existing.promise;

  const promise = Promise.resolve().then(run);
  const record = { promise, accepted: false };
  state.set(key, record);
  const release = () => { if (state.get(key) === record) state.delete(key); };
  promise.then(
    (response) => {
      // 留下的这条记录就是「这一发已经交给宿主了」的回执；宿主明确拒绝（信封 ok 不为真）
      // 就当场释放 —— 一次业务错误不能被固化成「这个 id 永远只回这一句」。这里只看收没
      // 收下，不拆错误信封（拆信封在 envelope.js，这里只认信封的 ok）。
      const accepted = Boolean(response && response.result && response.result.ok === true);
      if (!accepted) {
        release();
        return;
      }
      record.accepted = true;
      // 回包前把「已收下」写进持久记录：重启后 delivery 回查还能认出这一发。
      if (typeof onAccepted === 'function') onAccepted(key);
    },
    release,
  );
  return promise;
```

</details>

**依据 5 · 源码核查**：[lib/mobile/delivery-receipts.js:10-12](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/delivery-receipts.js#L10-L12)

回执有效期

```text
const DELIVERY_RECEIPT_VERSION = 1;
const DELIVERY_RECEIPT_TTL_MS = 3 * 24 * 60 * 60 * 1000;
const DELIVERY_RECEIPT_FILE = 'session-delivery-receipts.json';
```

**依据 6 · 源码核查**：[lib/mobile/delivery-receipts.js:56-64](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/delivery-receipts.js#L56-L64)

持久化失败被容忍

```text
function rememberHostAccepted(key, at = Date.now()) {
  try {
    const file = deliveryReceiptFile();
    const entries = liveReceipts(readReceipts(file), at);
    entries[key] = { acceptedAt: at };
    saveReceipts(file, entries);
  } catch {
    /* 第三道防线写不进去，不改变这次发送的结果 */
  }
```

**依据 7 · 源码核查**：[lib/mobile/delivery-receipts.js:74-82](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/delivery-receipts.js#L74-L82)

内存与磁盘查询

```text
function wasHostAccepted(ctx, key, at = Date.now()) {
  try {
    const record = sendIdempotencyStateOf(ctx).get(key);
    if (record && record.accepted === true) return true;
    const entry = readReceipts(deliveryReceiptFile())[key];
    return Boolean(entry && typeof entry === 'object' && Number.isFinite(entry.acceptedAt) && entry.acceptedAt > at - DELIVERY_RECEIPT_TTL_MS);
  } catch {
    return false;
  }
```

**依据 8 · 源码核查**：[lib/mobile/session-delivery.js:27-27](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-delivery.js#L27-L27)

历史窗口

```text
const DELIVERY_HISTORY_WINDOW = 200;
```

**依据 9 · 源码核查**：[lib/mobile/session-delivery.js:47-58](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-delivery.js#L47-L58)

回执和读取错误分支

<details>
<summary>查看原文（12行）</summary>

```text
  const accepted = wasHostAccepted(ctx, `${sessionId}:${clientMessageId}`);
  const { value, error } = unwrap(await callSessions(ctx, 'history', { sessionId, maxMessages: DELIVERY_HISTORY_WINDOW }, 'mobile', signal));
  if (signal.aborted) return;
  if (!accepted && error) {
    const missing = error.code === 'session-not-found';
    return sendJson(res, missing ? 404 : 502, {
      ok: false,
      error: {
        code: typeof error.code === 'string' ? error.code : 'host-call-failed',
        message: typeof error.message === 'string' && error.message ? error.message : '读取会话历史失败',
      },
    });
```

</details>

**依据 10 · 源码核查**：[lib/mobile/session-delivery.js:60-67](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-delivery.js#L60-L67)

命中和序号条件

```text
  const events = (value && Array.isArray(value.events)) ? value.events : [];
  const messages = deriveMessages(events);
  const hit = messages.find((message) => message.clientMessageId === clientMessageId);
  sendJson(res, 200, {
    ok: true,
    delivered: Boolean(hit) || accepted,
    ...(hit && typeof hit.seq === 'number' ? { seq: hit.seq } : {}),
  });
```

**依据 11 · 源码核查**：[lib/routes/mobile-api.js:580-580](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/routes/mobile-api.js#L580-L580)

注册步骤读取

```text
  route('/api/mobile/v1/session/turn-steps', turnStepPages.handleTurnSteps)
```

**依据 12 · 源码核查**：[lib/mobile/turn-step-pages.js:259-267](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/turn-step-pages.js#L259-L267)

步骤缺失返回错误

```text
    const result = await fetchTurnSteps(ctx, { sessionId, turn, cursor, limit, address, signal });
    if (signal.aborted) return;
    if (!result) {
      return sendJson(res, 404, {
        ok: false,
        error: { code: 'turn-not-found', message: '这一轮的步骤已经不在电脑上了' },
      });
    }
    return sendJson(res, 200, { ok: true, ...result });
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 斜杠命令可以直接套用普通投递判断吗？

**研究主题**：缺陷与关键质疑、功能与机制

#### 完整回答

单个斜杠文本会先尝试命令派发。命中的命令返回命令专用标记，未命中时仍可能走普通文本。两条分支虽然共用内存去重函数，命令记录在会话和客户端标识之间还插入 command 标记。普通投递查询直接拼接会话与客户端标识，因此查不到单独以命令键写下的记录。即便历史事件可能另行提供线索，也不能把普通投递阴性当作重新执行命令的许可。应先看命令事件和目标状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/session-send.js:160-180](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-send.js#L160-L180)

命令派发、专用键和成功响应

<details>
<summary>查看原文（21行）</summary>

```text
  // 已知命令：注册表执行（command/run + command/done 随事件流回传），响应标注 handledAs 供
  // 客户端跳过「乐观 pending 气泡 + running 态」；未知命令/语法不符（execute 返回 undefined）
  // 与网关未组合时回退普通消息（对齐桌面 miss 落入默认 sink，`/foo` 仍按文本发送）。
  const singleText = singleTextOf(content);
  if (singleText !== null && singleText.trim().startsWith('/')) {
    const line = singleText.trim();
    const clientMessageId = typeof body.clientMessageId === 'string' ? body.clientMessageId : '';
    // 命令同样按 clientMessageId 去重：传输内核换通道重投同一次发送时，命令绝不能执行第二遍。
    // 口径与普通消息的 promptOnceFor 一致 —— 只有真正派发成功才留下去重记录；未知命令 / 网关
    // 未组合 / 派发失败都释放，允许重投真的再试一次。
    const runCommand = () => executeCommand(ctx, body.sessionId, line).then((outcome) => ({ outcome, result: { ok: outcome.execution !== undefined } }));
    const dispatched = clientMessageId ? await promptOnceFor(ctx, `${body.sessionId}:command:${clientMessageId}`, runCommand, rememberHostAccepted) : await runCommand();
    const outcome = dispatched.outcome;
    if (outcome.error) {
      const failure = outcome.error.failure
        || { code: 'command-error', message: outcome.error.message || String(outcome.error), details: {} };
      return sendJson(res, 400, { ok: false, error: failure });
    }
    if (outcome.execution !== undefined) {
      return sendJson(res, 200, { ok: true, accepted: true, handledAs: 'command' });
    }
```

</details>

**依据 2 · 源码核查**：[lib/mobile/session-send.js:106-110](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-send.js#L106-L110)

普通消息键

```text
  const request = clientMessageId ? { ...payload, requestId: rpcId } : payload;
  if (!clientMessageId) return callSessions(ctx, 'prompt', request, rpcId);
  // 同一个 clientMessageId 在本会话里只承诺一次：内核重试、以及隔了几分钟用户手点的
  // 那次，都拿同一份结果（口径见 session-cache 的 `promptOnceFor`）。
  return promptOnceFor(ctx, `${payload.sessionId}:${clientMessageId}`, () => callSessions(ctx, 'prompt', request, rpcId), rememberHostAccepted);
```

**依据 3 · 源码核查**：[lib/mobile/session-delivery.js:46-48](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-delivery.js#L46-L48)

查询使用普通键

```text
  // 持久回执补上「宿主收下了、user/message 还没写出」那一段；内存表由查询函数一并看。
  const accepted = wasHostAccepted(ctx, `${sessionId}:${clientMessageId}`);
  const { value, error } = unwrap(await callSessions(ctx, 'history', { sessionId, maxMessages: DELIVERY_HISTORY_WINDOW }, 'mobile', signal));
```

**依据 4 · 源码核查**：[lib/mobile/session-delivery.js:60-65](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-delivery.js#L60-L65)

还可能命中历史

```text
  const events = (value && Array.isArray(value.events)) ? value.events : [];
  const messages = deriveMessages(events);
  const hit = messages.find((message) => message.clientMessageId === clientMessageId);
  sendJson(res, 200, {
    ok: true,
    delivered: Boolean(hit) || accepted,
```

#### 缺口

- 手机端响应丢失后是否另查命令事件未核实
  **影响**：无法量化用户实际重发概率
  **进一步探讨**：用无副作用命令比较命令事件、历史记录与客户端展示

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪些情况下值得承担额外的部署与维护？

**研究主题**：采用判断、效果与总成本、依赖、兼容与流程

#### 完整回答

对反复离开工位且电脑可持续运行的用户，可先在可信局域网、独立会话和受限设备权限下试用。显式核对中转开关并验证实际线路。首次需安装匹配的移动客户端并配对，持续需要宿主在线、网络和原有推理额度。不能可靠撤销设备或任务必须依赖不允许的线路时，应停用移动接入并回到桌面。

维护时，共享下载器设置空闲和总时限，并核对最终摘要。这可以识别等待过久或内容不符，不能保证所有更新都走该函数，更不能证明新版本能挂载。失败后需要核对实际加载版本、恢复线路并检查原会话进度。

#### 证据与依据

**依据 1 · 源码核查**：[lib/impl.js:475-477](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/impl.js#L475-L477)

可选中转条件

```text
  // 2026-12-14：publicRelayFallback 显式 false 时不装配公用中转保底，开关从 relay.json 的配置投影里读。
  const publicRelay = mountPublicRelay({ enabled: settings.get().publicRelayFallback !== false, mount, warn, settings, getState: () => state, ctx, name, upstreamPortOf: () => ctx.webServer.port, upstreamHostOf: () => ctx.webServer.host, ipVersionPolicy: state.ipVersionPolicy })
  publicRelayFacade = publicRelay
```

**依据 2 · 源码核查**：[lib/shared/binary-download.cjs:143-150](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/shared/binary-download.cjs#L143-L150)

下载等待限制

```text
    if (!controller) return;
    clearTimeoutImpl(idleTimer);
    idleTimer = setTimeoutImpl(() => { timedOut = true; controller.abort(); }, idleMs);
  };
  if (controller) {
    armIdle();
    hardTimer = setTimeoutImpl(() => { timedOut = true; controller.abort(); }, hardMs);
  }
```

**依据 3 · 源码核查**：[lib/shared/binary-download.cjs:217-228](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/shared/binary-download.cjs#L217-L228)

摘要与结果

<details>
<summary>查看原文（12行）</summary>

```text
    const got = hash.digest('hex');
    if (expectedSha256 && got !== expectedSha256) {
      try { fs.rmSync(targetPath, { force: true }); } catch { /* 半截坏字节也不留 */ }
      return {
        ok: false,
        code: 'checksum',
        message: `下载内容的 sha256 与预期不一致（预期 ${expectedSha256}，实际 ${got}）`,
        partialBytes: 0,
        timedOut: false,
      };
    }
    return { ok: true, path: targetPath, bytes: written, sha256: got };
```

</details>

**依据 4 · 源码核查**：[lib/index.js:220-224](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/index.js#L220-L224)

启动时回读版本

```text
  runtime
    .start(ctx, { log })
    .then(() => {
      log('info', 'dsh-mobile-plugin: 已装载 %s（来源 %s）', runtime.status().version, runtime.status().source)
      // 每 2 分钟让已落盘的正式版接管 OTA，并补上「盘上比运行中新」的那次换代（补换代不
```

**依据 5 · 源码核查**：[lib/mobile/paired-devices.js:156-166](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/paired-devices.js#L156-L166)

退出后的复查范围

<details>
<summary>查看原文（11行）</summary>

```text
  let revoked = 0;
  try {
    revoked = store.revokeDevice(instanceId, deviceId);
  } catch (error) {
    return sendJson(res, 500, { ok: false, error: { code: 'internal', message: String(error && error.message ? error.message : error) } });
  }
  let closed = 0;
  try {
    closed = typeof deps.dropDeviceStreams === 'function' ? deps.dropDeviceStreams(deviceId, res) : 0;
  } catch { /* 尽力：断流失败不影响吊销已经落地 */ }
  return sendJson(res, 200, { ok: true, revoked, closed });
```

</details>

#### 缺口

- 线路费用、排障分钟和每次续聊成功率缺少实测
  **影响**：不能推算远程操作节省的总时间
  **进一步探讨**：对照远程与返回工位处理的相同任务，分别记录在线费用、等待和排障时间

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 如何检验更细的回执提示是否有用？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

回执命中与消息序号可以分离，轮次步骤又依赖电脑保留记录。可试验把已接收、历史已出现和任务已结束分别显示，命令另列执行状态。若用户真正等待的是线路恢复，多一层状态可能只增加阅读负担。使用同一批无副作用任务，分别安排回包丢失、历史延迟和步骤过期，对照现有展示与分层提示。若误重发没有减少或正确判断耗时明显增加，就放弃该改动。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/session-delivery.js:63-66](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/session-delivery.js#L63-L66)

已投递与序号分开

```text
  sendJson(res, 200, {
    ok: true,
    delivered: Boolean(hit) || accepted,
    ...(hit && typeof hit.seq === 'number' ? { seq: hit.seq } : {}),
```

**依据 2 · 源码核查**：[lib/mobile/turn-step-pages.js:261-267](https://github.com/WNLUO/dsh-mobile-plugin/blob/59c6d11811c63a5c828b5f8e02450b009e0245ed/lib/mobile/turn-step-pages.js#L261-L267)

步骤未必仍存在

```text
    if (!result) {
      return sendJson(res, 404, {
        ok: false,
        error: { code: 'turn-not-found', message: '这一轮的步骤已经不在电脑上了' },
      });
    }
    return sendJson(res, 200, { ok: true, ...result });
```

#### 缺口

- 尚无分层提示对照结果
  **影响**：不计入已实现收益
  **进一步探讨**：对普通消息和命令分别统计误重发与决策耗时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
