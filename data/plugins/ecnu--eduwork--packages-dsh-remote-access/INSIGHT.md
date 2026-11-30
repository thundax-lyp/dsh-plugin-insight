# EduWork 远程访问

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[130d6e9](https://github.com/ECNU/EduWork/tree/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access)

<!-- BEGIN META -->
[![GitHub ★ 435](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=435&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 2,337](https://img.shields.io/static/v1?label=npm+30d&message=2%2C337&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-remote-access) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-remote-access)
<!-- END META -->

> **功能**：通过自托管中继和已配对设备访问 DeepSeek Harness，查看会话、处理任务与下载结果。

> **亮点**：将 DSH 的会话视图与交互集中到通过设备许可的浏览器，在不暴露整台桌面的情况下保留任务查看和结果交接。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：传输加密无法替代对中继网页、浏览器来源和宿主权限的信任。用户停用或撤销设备后，仍要回读任务和连接的各自状态。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 哪种远程交接值得接入？](#detail-section-11)
  - [Q02 · 宿主、中继与浏览器怎么组成服务？](#detail-section-12)
  - [Q03 · 已配对设备能做什么，信任边界是什么？](#detail-section-13)
  - [Q04 · 关闭、撤销、断线与版本变化如何影响交付？](#detail-section-14)
  - [Q05 · 何时值得试用，怎样退出？](#detail-section-15)
  - [Q06 · 将请求方和待审内容前置能改善远程确认吗？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：机构开发者可在获准的设备上查看耗时任务，确认当前工作区中的等待状态或已有结果。[Q01](#research-q01)

本地查看和受管远程桌面能完成类似查看。专用界面缩小直接承载的操作范围，但引入自管中继和浏览器配对维护。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 已配对设备状态查看 | 从浏览器确认会话与已有成果 | 信任中继网页、设备和 Host |
| 宿主交互 | 在批准的 DSH 操作范围内响应 | 远端直接能力受宿主限制，须保留审批 |
| 关闭与设备撤销 | 结束全部或个别设备访问 | 已完成的任务状态需单独回读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 DSH Web 依赖 | 是 | 提供可控宿主视图 | 沿用已有访问方式 |
| 可信 HTTPS／WebSocket 中继和受管浏览器 | 是 | 建立加密传输和可信页面 | 保持关闭 |
| 中继接入身份、逐设备许可 | 是 | 限制登陆范围与实际访问设备 | 不建立访问 |
| 机构身份服务 | 机构接入时 | 本地组织身份与续接 | 不能视为已部署机构模式 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核对版本与部署边界 | 允许的设备、项目与数据清楚 |
| 确认 | 所有者仅批准一个测试设备 | 同版本下只能看到获准范围 |
| 查看 | 开发者回读测试会话与结果 | 可识别所属工作区和操作状态 |
| 关闭 | 管理员撤销试用设备再核对宿主 | 已撤销连接停止、测试状态可盘点 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 中继、域名、接入规格未计量 | 处理身份、可信来源和设备许可 | 受管配置 |
| 持续 | 中继带宽、模型及运维未计量 | 处理版本、告警、设备生命周期 | 按可核对的人工确认任务计量 |
| 失败恢复 | 断开和回退所需时间未测 | 校验连接、审批和既有任务处置 | 合规退出还需查看相关记录 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 访问框架 | 受管的设备通道与宿主允许范围 | 真实浏览器和身份链运行 |
| 退出 | 可关闭访问与撤销设备传输 | 工作区或已提交任务的剩余状态 |
| 远程工作 | 设计支持查看和任务交接 | 与现有受管工具的效果差异 |

> **思考**：传输加密无法替代对中继网页、浏览器来源和宿主权限的信任。用户停用或撤销设备后，仍要回读任务和连接的各自状态。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将 DSH 的会话视图与交互集中到通过设备许可的浏览器，在不暴露整台桌面的情况下保留任务查看和结果交接。[Q01](#research-q01) [Q03](#research-q03)

宿主把开启、准入和撤销拆到独立服务，使部署方能逐层检查。版本记录还区分 Host 与中继上的修正。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

传输加密无法替代对中继网页、浏览器来源和宿主权限的信任。用户停用或撤销设备后，仍要回读任务和连接的各自状态。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 等待可信发布和受管环境验收。先验证一台测试设备能正确查看任务并被撤销，再判断是否开通生产会话。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持默认关闭、许可设备和受控宿主接入。当前源码版本、移动浏览器及机构授权尚缺同组合验收。

- 已检查：作者 README、包清单、源码路径 packages/dsh-remote-access/README.md、packages/dsh-remote-access/src/connections/handler.ts、packages/dsh-remote-access/package.json、packages/dsh-remote-access/src/plugin.ts、packages/dsh-remote-access/src/remote-access.ts、packages/dsh-remote-access/src/devices/pairing.ts、packages/dsh-remote-access/src/connections/connections.ts、packages/dsh-remote-access/src/web/anchors.ts、packages/dsh-remote-access/CHANGELOG.md 及固定范围 inventory；组件：packages/dsh-remote-access。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定适配器及项目文档，防御性评估允许范围和可信部署。未运行插件、浏览器、中继、设备授权或宿主任务。
- 下一步：在机构批准的同版本闭环做只读合成任务，先验证所见成果、设备停用及宿主状态，再评估受控人工确认。[Q04](#research-q04) [Q06](#research-q06)

**分析版本**

- **仓库**：[ECNU/EduWork](https://github.com/ECNU/EduWork)
- **版本号**：0.1.8（[固定提交 130d6e9](https://github.com/ECNU/EduWork/tree/130d6e97a26496fa4e794baf73f4e5082c1703d2)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把宿主、工作区和最新待审内容一起展示，测试是否能减少移动端误认任务或误批。[Q06](#research-q06)

在机构批准的同版本闭环做只读合成任务，先验证所见成果、设备停用及宿主状态，再评估受控人工确认。[Q04](#research-q04) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 10 | 980 | — | — | 15692 |
| .mjs | source | 1 | 15 | 13 | 3 | — |
| .ts | source | 38 | 4491 | 3438 | 695 | — |
| .tsx | source | 2 | 473 | 398 | 38 | — |
| .ts | test | 19 | 2164 | 1897 | 125 | — |

</details>

**活跃度**

[![Issue 未关闭 30](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=30&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=29&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)

暂未获取：近30天关闭。

统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：机构用户能否在离开电脑时完成一次获准的 DSH 状态查看和人工确认，并让管理员核对可信来源、设备权限与撤销？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪种远程交接值得接入？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合经机构同意、离开电脑时仍要查看一段长任务的开发者。以获准的测试设备为例，合格结果是回到正确工作区、看清是否等待人以及能否打开已有成果，只有明确请求的决定才经授权做出。手工回电脑或受管远程桌面一样可查看任务。插件的增量是直接投影 DSH 相关页面与交互，采用设备配对、宿主准入和机构可自托管的中继。管理员仍需解决浏览器信任、部署和用户授权。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-remote-access/README.md:5-10](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/README.md#L5-L10)

作者定义远程会话任务及中继分工。

```text
`@eduwork/dsh-remote-access` 让你在手机或其他电脑的浏览器里使用另一台电脑上的 DeepSeek Harness（DSH）：查看和新建会话、继续或取消任务、审批、回答提问、查看和下载结果。连接经自托管的中继服务器转发，端到端加密，中继看不到内容。每台设备都要在电脑上核对配对码、确认后才能连接，也可以随时移除。

包里有两部分：

- **DSH 插件**：运行在被访问的电脑上，在设置页开关远程访问、添加和移除设备。
- **中继服务**：部署在有公网地址的服务器上，转发密文，并提供手机上打开的网页。
```

**依据 2 · 作者声明**：[packages/dsh-remote-access/README.md:59-65](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/README.md#L59-L65)

明确远端状态、结果与功能限制。

```text
## 远程设备能做什么

可以选择已有工作区，查看或新建会话，继续和取消任务，审批或回答提问，查看和下载结果；宿主已安装相应插件时，还可以使用 Studio 成果和日历。

手机上看到的就是 DSH 自己的界面。DSH 0.2.2 起自带手机布局：会话列表从左上角以抽屉打开，选中会话或面板后自动收起；设置铺满屏幕，各分区排成一行标签。设置在远程设备上只能查看。对话中的耗时、重试、审批和提问与电脑上一致。

远端不能直接调用打开本机窗口、程序或发出通知的接口，不能注册或删除工作区、修改设置、管理账号、插件、凭据、技能、记忆或远程访问本身，也不能直接使用终端与代码执行接口。**通过 Agent 发起的任务仍可能执行命令，沿用该会话的权限与审批规则**；禁止直接调用终端接口不等于禁止 Agent 使用工具。完整清单见 [src/gate/gate.ts](src/gate/gate.ts)，未列出的接口一律拒绝。
```

**依据 3 · 源码核查**：[packages/dsh-remote-access/src/connections/handler.ts:23-41](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/connections/handler.ts#L23-L41)

宿主只分发通过策略的请求和流。

<details>
<summary>查看原文（19行）</summary>

```text
export function remoteHandler(adapter: HostAdapter, peer: Peer, onRefused: (name: string) => void): TunnelHandler {
  return {
    async fetch(request) {
      const { pathname } = new URL(request.url)
      if (pathname !== '/api' && !pathname.startsWith('/api/')) return adapter.page(request, peer)
      if (allowsApiRequest(request.method, pathname)) return adapter.api(request, peer)
      const body = request.method === 'POST' ? await request.text() : ''
      const call = rpcCall(body)
      if (allowsApiCall(request.method, pathname, call?.payload?.args)) return adapter.api(new Request(request, { body }), peer)
      onRefused(`${request.method} ${pathname}`)
      return refusal(call?.rpcId, new Refused(pathname.slice('/api/'.length)))
    },
    openStream(endpoint, payload, uplink, signal) {
      if (allowsEndpoint(endpoint)) return adapter.openStream(endpoint, payload, uplink, peer, signal)
      onRefused(`stream ${endpoint}`)
      throw new Refused(endpoint)
    },
    streamFailure: error => error instanceof Refused ? failureOf(error) : adapter.streamFailure(error),
  }
```

</details>

#### 缺口

- 没有同任务的远程桌面对照和用户材料。
  **影响**：跨设备操作的便捷与风险净值未核验。
  **进一步探讨**：用同样的只读任务查看等待状态与结果，比较手上的远程方案。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主、中继与浏览器怎么组成服务？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

包独立发布宿主、Web 客户端和中继。宿主加载插件时默认关闭远程通路。开关与凭据更新触发串行重启，只有获得设置和有效路由才创建访问服务。中继接入身份和设备访问身份各自核验。正常模式下中继的工作是转发连接，设备经加密信道认证后才能获得服务，首次设备还需电脑端人工确认。Host 使用自有设备存储登记已批准公钥。服务与 UI 的 “在线” 和某台设备已获准是两种状态；任一层失败，不能把中继可达当作可使用设备。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-remote-access/package.json:7-16](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/package.json#L7-L16)

显示不同参与方的发布入口。

<details>
<summary>查看原文（10行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./typert": "./lib/typert.js",
    "./package.json": "./package.json"
  },
  "bin": {
    "eduwork-remote-relay": "lib/relay.js"
  },
```

</details>

**依据 2 · 源码核查**：[packages/dsh-remote-access/src/plugin.ts:117-129](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/plugin.ts#L117-L129)

宿主依赖及串行重启记录。

<details>
<summary>查看原文（13行）</summary>

```text
export default class RemoteDevices extends TypertRemoteService {
  static inject = ['webServer', 'connection', 'typertGateway', 'credentials']
  static Config = Config

  private readonly config: Schemastery.TypeT<typeof Config>
  /** The providing context's services; `this.ctx` is the caller's when reached through a proxy. */
  private readonly dsh: Context
  private readonly logger
  /** Restarts run one after another; methods wait for the latest. */
  private settled = Promise.resolve()
  private readonly restartLater: () => void
  private disposed = false
  private failed = false
```

</details>

**依据 3 · 源码核查**：[packages/dsh-remote-access/src/plugin.ts:264-290](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/plugin.ts#L264-L290)

启用和有效路由先于建立实际访问。

<details>
<summary>查看原文（27行）</summary>

```text
  private async restart(): Promise<void> {
    this.stopProbes()
    this.access?.stop()
    this.access = undefined
    this.failed = false
    this.signedOut = false
    try {
      const account = await this.account()
      if (this.disposed || !this.config.enabled.get()) return
      const route = await this.route(account)
      if (route === 'sign-in') this.signedOut = true
      if (typeof route !== 'object') return
      const access = new RemoteAccess({
        adapter: createHostAdapter(this.dsh, this.config.distIndex || frontendIndex()),
        store: await this.openStore(),
        relay: route.relay,
        credential: route.credential,
        hostName: this.config.hostName.get() || hostname(),
        warn: message => this.logger.warn(message),
      })
      this.stopProbes()
      access.start()
      this.access = access
    } catch (error) {
      this.logger.warn(error instanceof Error ? error.message : String(error))
      this.failed = true
    }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-remote-access/src/remote-access.ts:125-146](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/remote-access.ts#L125-L146)

设备连接须经过信道和配对准入才进入服务。

<details>
<summary>查看原文（22行）</summary>

```text
  async #serve(socket: SocketLike): Promise<void> {
    const { identity } = this.#options.store
    let channel: Channel
    try {
      channel = await Channel.accept(socket, identity.noise, prologue('relay', identity.hostId), AbortSignal.timeout(HANDSHAKE_MS))
    } catch {
      return
    }
    if (this.#stopped) return channel.close(Close.normal, 'remote access stopped')
    this.#channels.add(channel)
    channel.signal.addEventListener('abort', () => this.#channels.delete(channel), { once: true })
    try {
      const device = await this.#pairing.admit(channel, this.#options.hostName)
      if (device === undefined) return
      this.#options.store.seen(device.key, new Date().toISOString()).catch(error => this.#options.warn(String(error)))
      const served = this.#connections.serve(channel, device.key)
      this.#changed()
      await served
      this.#changed()
    } catch (error) {
      channel.close(Close.unavailable, 'host error')
      throw error
```

</details>

**依据 5 · 源码核查**：[packages/dsh-remote-access/src/devices/pairing.ts:67-96](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/devices/pairing.ts#L67-L96)

已登记设备认证和首次设备等待人工确认。

<details>
<summary>查看原文（30行）</summary>

```text
  /** The admitted device once `ready` was sent; undefined once the channel was refused and closed. */
  async admit(channel: Channel, hostName: string): Promise<Device | undefined> {
    const deadline = setTimeout(() => channel.close(Close.timeout, 'no device authentication'), this.#options.authMs)
    let auth: AuthFrame | undefined
    try {
      auth = await verifyAuth((await channel.receive()).header, channel.hash)
    } catch {
      return undefined
    } finally {
      clearTimeout(deadline)
    }
    if (auth === undefined) {
      channel.close(Close.protocolError, 'invalid device authentication')
      return undefined
    }
    const known = this.#store.device(auth.key)
    if (known !== undefined) {
      channel.send({ t: 'ready', host: hostName })
      return known
    }
    if (auth.invite === undefined) return refuse(channel, 'unknown-device')
    if (!this.#redeem(auth.invite)) return refuse(channel, 'invalid-invite')
    const name = auth.name ?? ''
    channel.send({ t: 'pending', host: hostName })
    const answer = await this.#ask(channel, auth.key, name, await pairingCode(channel.hash))
    if (answer !== 'approved') return answer === 'closed' ? undefined : refuse(channel, answer)
    const device = { key: auth.key, name, pairedAt: new Date().toISOString() }
    await this.#store.add(device)
    channel.send({ t: 'ready', host: hostName })
    return device
```

</details>

**依据 6 · 作者声明**：[packages/dsh-remote-access/README.md:35-55](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/README.md#L35-L55)

作者说明手工中继身份、可选机构登录和设备配对。

<details>
<summary>查看原文（21行）</summary>

````text
### 在电脑上开启

在 DSH 中安装插件后重启：

```sh
dsh plugin --profile web add @eduwork/dsh-remote-access
```

打开“设置 → 远程访问”，填写中继服务器和接入密钥，勾选“允许远程访问”。显示“已连接”后即可添加设备。远程访问默认关闭。“测试连接”分别说明中继能否访问、身份能否通过，未开启时也可以测试；连接失败时可点“重试”。

机构的发行版可以预置自己的中继和登录（插件设置 `organization: { relay, oidcProfileId }`，`oidcProfileId` 是 [dsh-oidc](../dsh-oidc/README.md) 中的机构配置）。这时设置页默认使用机构账号：显示登录状态，未登录时可直接登录，登录后勾选“允许远程访问”即可，退出登录后远程访问随之停止。中继由发行版决定，设置页不显示也不能修改。用户也可以改选“使用自己的中继服务器”，填写中继和接入密钥。

机构登录模式还要求宿主安装提供 `identityToken(profileID)` 接口的 `@eduwork/dsh-oidc@0.3.1` 或后续兼容版本；旧版 `0.3.0` 不包含该接口。使用接入密钥的独立部署不依赖 OIDC 插件。

### 添加和移除设备

1. 在电脑上点“添加设备”，出现二维码和链接。链接 10 分钟内有效，只能用一次。
2. 在手机上扫码或打开链接，填写设备名称，点“开始配对”。
3. 确认手机和电脑上显示的 6 位配对码一致后，在电脑上点“允许”。

之后在这台设备上打开中继地址就会连接到电脑；断线后自动重连。iPhone 和 iPad 需要 iOS / iPadOS 16.4 或更高版本；请先把页面添加到主屏幕，从主屏幕打开后再粘贴配对链接：只在 Safari 里配对的设备，7 天不用会丢失配对。
````

</details>

#### 缺口

- 没有观察实际客户端、机构 SSO 与特定浏览器组合。
  **影响**：不能确认使用的部署与材料一致或配对全链通过。
  **进一步探讨**：部署方在受管同版本环境只验证授权设备的可见状态与批准流程。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 已配对设备能做什么，信任边界是什么？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

配对后的浏览器获准访问的是宿主策略允许的会话、结果和交互。宿主容许集合对普通请求和流分别检查，拒绝则返回失败。可从 remote 会话委派给 Agent 的任务沿用当前权限，远端直调被限制不能替代 Agent 审批规则。端到端信道与浏览器页面的可信分发是不同边界。中继提供网页，受配对的电脑提供界面；在同源部署中，路径无法形成浏览器安全隔离。采用范围应选受管设备和可信中继，部署者要确认来源与嵌入条件，持续核对授权和撤销，尤其避免把手机状态查看等同无写入风险。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-remote-access/src/connections/handler.ts:23-41](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/connections/handler.ts#L23-L41)

按请求类别通过权限判断才进 Host。

<details>
<summary>查看原文（19行）</summary>

```text
export function remoteHandler(adapter: HostAdapter, peer: Peer, onRefused: (name: string) => void): TunnelHandler {
  return {
    async fetch(request) {
      const { pathname } = new URL(request.url)
      if (pathname !== '/api' && !pathname.startsWith('/api/')) return adapter.page(request, peer)
      if (allowsApiRequest(request.method, pathname)) return adapter.api(request, peer)
      const body = request.method === 'POST' ? await request.text() : ''
      const call = rpcCall(body)
      if (allowsApiCall(request.method, pathname, call?.payload?.args)) return adapter.api(new Request(request, { body }), peer)
      onRefused(`${request.method} ${pathname}`)
      return refusal(call?.rpcId, new Refused(pathname.slice('/api/'.length)))
    },
    openStream(endpoint, payload, uplink, signal) {
      if (allowsEndpoint(endpoint)) return adapter.openStream(endpoint, payload, uplink, peer, signal)
      onRefused(`stream ${endpoint}`)
      throw new Refused(endpoint)
    },
    streamFailure: error => error instanceof Refused ? failureOf(error) : adapter.streamFailure(error),
  }
```

</details>

**依据 2 · 作者声明**：[packages/dsh-remote-access/README.md:59-75](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/README.md#L59-L75)

产品说明的远端能力、Agent、同源派生与共同信任边界。

<details>
<summary>查看原文（17行）</summary>

```text
## 远程设备能做什么

可以选择已有工作区，查看或新建会话，继续和取消任务，审批或回答提问，查看和下载结果；宿主已安装相应插件时，还可以使用 Studio 成果和日历。

手机上看到的就是 DSH 自己的界面。DSH 0.2.2 起自带手机布局：会话列表从左上角以抽屉打开，选中会话或面板后自动收起；设置铺满屏幕，各分区排成一行标签。设置在远程设备上只能查看。对话中的耗时、重试、审批和提问与电脑上一致。

远端不能直接调用打开本机窗口、程序或发出通知的接口，不能注册或删除工作区、修改设置、管理账号、插件、凭据、技能、记忆或远程访问本身，也不能直接使用终端与代码执行接口。**通过 Agent 发起的任务仍可能执行命令，沿用该会话的权限与审批规则**；禁止直接调用终端接口不等于禁止 Agent 使用工具。完整清单见 [src/gate/gate.ts](src/gate/gate.ts)，未列出的接口一律拒绝。

## 安全

- 电脑和设备之间端到端加密，中继只转发密文。配对链接固定了电脑的公钥，中继无法冒充电脑。
- 设备密钥由浏览器生成且不可导出，电脑只保存设备公钥。每次连接都要用设备密钥签名。
- 接入密钥和机构登录只决定谁能使用这台中继，不能用来连接别人的电脑。接入密钥保存在 DSH 的凭据里（`EDUWORK_REMOTE_ACCESS_KEY`），不写进插件设置；机构登录的 ID Token 只发给发行版预置的中继，设置页不能更改这个地址。
- 手机上打开的网页由中继提供，部署中继的人可以修改它。请只使用你信任的中继。
- 手机上显示的 DSH 界面由所连的电脑提供，与中继网页同源。浏览器按来源（协议、主机、端口）而非路径隔离数据，因此一台电脑提供的界面能使用此浏览器与其他电脑的配对去连接它们。请只与自己的电脑配对。
- 同理，中继与其他网站同源时，那些网站的脚本能使用这里的配对连接电脑；任何一台被配对的电脑提供的界面，也能以用户的身份访问那些网站及脚本可访问的浏览器数据。独立域名能缩小信任范围；若选择同域路径集成，需要接受这项共同信任边界，路径前缀和普通 iframe 均不提供隔离。
- 允许其他页面嵌入中继的网页后，那些页面能把它显示在自己的页面里并加以遮挡，诱导用户点击（例如批准命令）。只允许你信任的页面嵌入。
```

</details>

**依据 3 · 源码核查**：[packages/dsh-remote-access/src/remote-access.ts:118-123](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/remote-access.ts#L118-L123)

宿主保存的许可可撤销，并通知连接服务。

```text
  /** Forget the device and end its connections at once. */
  async revoke(key: string): Promise<void> {
    await this.#options.store.remove(key)
    this.#connections.revoke(key)
    this.#changed()
  }
```

#### 缺口

- 未对浏览器分发、权限覆盖、受管身份边界进行独立验收。
  **影响**：无法证明配对的实际端点组合满足部署方政策。
  **进一步探讨**：先在机构受控环境只读核对审批视图、来源与最小数据权限，再进行有授权的验收。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 关闭、撤销、断线与版本变化如何影响交付？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

关闭使 Host 停止访问服务并关闭所有设备信道。撤销是删除单台设备登记，再终止该设备连接。连接重试和机构凭据续接可提高可达性，设备动作为否成功需要查实际会话，不从重新连接推定请求已完成。固定包 0.1.8 变更记录尚标未发布，列出宿主侧机构模型授权上下文修正、浏览器侧锚点布局回退及远端侧聊兼容。浏览器功能探测给出布局差异的静态依据。包的参与方应按其位置检查版本，不能用作者对单组件修复的记录证明所有组合实际通过。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-remote-access/src/remote-access.ts:77-86](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/remote-access.ts#L77-L86)

关闭中继链并关设备信道。

<details>
<summary>查看原文（10行）</summary>

```text
  start(): void {
    this.#link.start()
  }

  /** Final: the link goes down and every device is disconnected, including those still pairing. */
  stop(): void {
    this.#stopped = true
    this.#link.stop()
    for (const channel of this.#channels) channel.close(Close.normal, 'remote access stopped')
  }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-remote-access/src/remote-access.ts:118-123](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/remote-access.ts#L118-L123)

设备撤销同时清理登记和传输。

```text
  /** Forget the device and end its connections at once. */
  async revoke(key: string): Promise<void> {
    await this.#options.store.remove(key)
    this.#connections.revoke(key)
    this.#changed()
  }
```

**依据 3 · 源码核查**：[packages/dsh-remote-access/src/connections/connections.ts:46-51](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/connections/connections.ts#L46-L51)

按设备向当前连接发出撤销并关闭。

```text
  /** Tell each of the device's connections it was revoked, then close them. */
  revoke(deviceKey: string): void {
    for (const channel of this.#byDevice.get(deviceKey) ?? []) {
      channel.send({ t: 'revoked' })
      channel.close(Close.forbidden, 'revoked')
    }
```

**依据 4 · 源码核查**：[packages/dsh-remote-access/src/web/anchors.ts:238-243](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/web/anchors.ts#L238-L243)

未支持 CSS 原生锚点时启用浏览器回退。

```text
  }).observe(document, { childList: true, subtree: true, attributes: true, attributeFilter: ['style', 'class', 'hidden'] })
  for (const sheet of document.querySelectorAll('style, link')) readSheet(sheet)
}

// Firefox 113–127 lacks registered properties; its cards stay unplaced rather than the preamble stopping.
if (typeof CSS !== 'undefined' && !CSS.supports('anchor-name', '--a') && typeof CSS.registerProperty === 'function') install()
```

**依据 5 · 作者声明**：[packages/dsh-remote-access/CHANGELOG.md:3-15](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/CHANGELOG.md#L3-L15)

作者记录尚未发布的兼容和修正，以及更新参与方。

<details>
<summary>查看原文（13行）</summary>

```text
## 0.1.8 — Unreleased

- 修复远程设备上机构模型一直加载失败（“Gateway authorization changed; start a new model request”），刷新页面也不恢复，电脑上却正常。中继与机构模型服务同域名时，电脑到中继的连接可能接着用一次模型请求留下的网络连接，那次请求的授权就带进了远程设备的所有请求，重新登录后它失效，模型列表随之失败。电脑到中继的连接现在不再沿用这份授权。只需更新电脑端，中继不用更新。

- Fix organization models that kept failing to load on remote devices ("Gateway authorization changed; start a new model request"), even after reloading, while the computer listed them. With the relay on the domain of the organization's model service, the computer's connection to the relay could take over a network connection a model request had left open, and every request from a remote device then carried that request's authorization, which no longer held once the member signed in again. The computer's relay connections no longer carry it over. Only computers need updating; the relay does not.

- 修复 iOS / iPadOS 16.4–18 上，远程界面里的菜单和卡片出现在窗口角落，而不在所点的按钮旁边：访问模式、模型选择、会话统计、Token 用量、上下文用量、本轮用量以及各处“更多”菜单都受影响。DSH 用 CSS 锚点定位摆放它们，Safari 从 iOS 26 才支持；远程网页现在会在浏览器不支持时自己把它们放到按钮旁边。只需更新中继，电脑端不用更新。

- Fix menus and cards in the remote interface on iOS / iPadOS 16.4–18 that appeared in a corner of the window instead of next to the control that opened them: access mode, model selection, session statistics, token usage, context usage, turn usage and the "more" menus. DSH places them with CSS anchor positioning, which Safari supports only from iOS 26; the remote web page now places them next to their controls when the browser cannot. Only the relay needs updating; computers do not.

- 远程设备现在可以使用侧边聊天。此前电脑拒绝远程设备开启和关闭侧边聊天，设备上反复提示“操作失败，请重试。”需要更新电脑端，中继不用更新；提示反复出现和提示文字看不清的问题由侧边聊天插件 `@eduwork/dsh-side-chat` 修复，电脑上的这个插件也要一并更新。

- Remote devices can now use side chats. The computer used to refuse to open or close one for a remote device, which then kept showing "Something went wrong. Try again." Computers need updating; the relay does not. The repeated and hard-to-read notice is fixed in the side chat plugin `@eduwork/dsh-side-chat`, which computers need to update as well.
```

</details>

#### 缺口

- 未实测断连、撤销后会话续接或 UI 修正。
  **影响**：不能把启动或配置令牌有效当作可用性、结果或完整撤销。
  **进一步探讨**：使用测试设备检查禁用和单设备撤销时的连接状态，回读宿主的会话任务记录。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时值得试用，怎样退出？

**研究主题**：效果与总成本、采用判断

#### 完整回答

接入需可信的中继、受管电脑和浏览器，设明确允许的项目与审批任务，再用隔离配置和低风险内容验证。首次投入含中继和域名、TLS、账号、配对及权限核验。持续投入含中继上行、日志与告警、终端和宿主升级、人员处理，以及不变的模型任务费用。失去设备或配置错误时在电脑上撤销设备或关开关，再看处置是否真正生效；如需退出组织部署，另行盘点签入、设备列表、中继日志与已执行任务。固定提交的变更记录将 0.1.8 标为未发布，实际发布载体、浏览器和最小授权未独立核验，先观察，不推荐投入实际团队权限与发布环境。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-remote-access/README.md:7-16](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/README.md#L7-L16)

作者描述中继、HTTPS 与宿主两部分。

<details>
<summary>查看原文（10行）</summary>

```text
包里有两部分：

- **DSH 插件**：运行在被访问的电脑上，在设置页开关远程访问、添加和移除设备。
- **中继服务**：部署在有公网地址的服务器上，转发密文，并提供手机上打开的网页。

## 使用

### 部署中继

需要 Node.js 24.22.1 或更新版本，以及为中继域名提供 HTTPS 并转发 WebSocket 的反向代理。
```

</details>

**依据 2 · 作者声明**：[packages/dsh-remote-access/README.md:35-57](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/README.md#L35-L57)

客户端要求与身份和设备维护。

<details>
<summary>查看原文（23行）</summary>

````text
### 在电脑上开启

在 DSH 中安装插件后重启：

```sh
dsh plugin --profile web add @eduwork/dsh-remote-access
```

打开“设置 → 远程访问”，填写中继服务器和接入密钥，勾选“允许远程访问”。显示“已连接”后即可添加设备。远程访问默认关闭。“测试连接”分别说明中继能否访问、身份能否通过，未开启时也可以测试；连接失败时可点“重试”。

机构的发行版可以预置自己的中继和登录（插件设置 `organization: { relay, oidcProfileId }`，`oidcProfileId` 是 [dsh-oidc](../dsh-oidc/README.md) 中的机构配置）。这时设置页默认使用机构账号：显示登录状态，未登录时可直接登录，登录后勾选“允许远程访问”即可，退出登录后远程访问随之停止。中继由发行版决定，设置页不显示也不能修改。用户也可以改选“使用自己的中继服务器”，填写中继和接入密钥。

机构登录模式还要求宿主安装提供 `identityToken(profileID)` 接口的 `@eduwork/dsh-oidc@0.3.1` 或后续兼容版本；旧版 `0.3.0` 不包含该接口。使用接入密钥的独立部署不依赖 OIDC 插件。

### 添加和移除设备

1. 在电脑上点“添加设备”，出现二维码和链接。链接 10 分钟内有效，只能用一次。
2. 在手机上扫码或打开链接，填写设备名称，点“开始配对”。
3. 确认手机和电脑上显示的 6 位配对码一致后，在电脑上点“允许”。

之后在这台设备上打开中继地址就会连接到电脑；断线后自动重连。iPhone 和 iPad 需要 iOS / iPadOS 16.4 或更高版本；请先把页面添加到主屏幕，从主屏幕打开后再粘贴配对链接：只在 Safari 里配对的设备，7 天不用会丢失配对。

在电脑的“已配对设备”里点“移除”，该设备立即断开，之后不能再连接。
````

</details>

**依据 3 · 源码核查**：[packages/dsh-remote-access/src/plugin.ts:264-290](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/plugin.ts#L264-L290)

启停和账户配置在宿主生效。

<details>
<summary>查看原文（27行）</summary>

```text
  private async restart(): Promise<void> {
    this.stopProbes()
    this.access?.stop()
    this.access = undefined
    this.failed = false
    this.signedOut = false
    try {
      const account = await this.account()
      if (this.disposed || !this.config.enabled.get()) return
      const route = await this.route(account)
      if (route === 'sign-in') this.signedOut = true
      if (typeof route !== 'object') return
      const access = new RemoteAccess({
        adapter: createHostAdapter(this.dsh, this.config.distIndex || frontendIndex()),
        store: await this.openStore(),
        relay: route.relay,
        credential: route.credential,
        hostName: this.config.hostName.get() || hostname(),
        warn: message => this.logger.warn(message),
      })
      this.stopProbes()
      access.start()
      this.access = access
    } catch (error) {
      this.logger.warn(error instanceof Error ? error.message : String(error))
      this.failed = true
    }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-remote-access/src/remote-access.ts:77-86](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/remote-access.ts#L77-L86)

主动停用会关闭传输。

<details>
<summary>查看原文（10行）</summary>

```text
  start(): void {
    this.#link.start()
  }

  /** Final: the link goes down and every device is disconnected, including those still pairing. */
  stop(): void {
    this.#stopped = true
    this.#link.stop()
    for (const channel of this.#channels) channel.close(Close.normal, 'remote access stopped')
  }
```

</details>

**依据 5 · 作者声明**：[packages/dsh-remote-access/CHANGELOG.md:1-7](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/CHANGELOG.md#L1-L7)

变更记录中的版本标签，实际发布载体未核验。

```text
# 变更记录 / Changelog

## 0.1.8 — Unreleased

- 修复远程设备上机构模型一直加载失败（“Gateway authorization changed; start a new model request”），刷新页面也不恢复，电脑上却正常。中继与机构模型服务同域名时，电脑到中继的连接可能接着用一次模型请求留下的网络连接，那次请求的授权就带进了远程设备的所有请求，重新登录后它失效，模型列表随之失败。电脑到中继的连接现在不再沿用这份授权。只需更新电脑端，中继不用更新。

- Fix organization models that kept failing to load on remote devices ("Gateway authorization changed; start a new model request"), even after reloading, while the computer listed them. With the relay on the domain of the organization's model service, the computer's connection to the relay could take over a network connection a model request had left open, and every request from a remote device then carried that request's authorization, which no longer held once the member signed in again. The computer's relay connections no longer carry it over. Only computers need updating; the relay does not.
```

#### 缺口

- 未测网络资源、运维成本和权限有效性。
  **影响**：不能证明达到机构部署要求或成本较低。
  **进一步探讨**：在已有审批和设备注销流程的环境先验证只读任务，再决定是否开通更广权限。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 将请求方和待审内容前置能改善远程确认吗？

**研究主题**：新假设与验证

#### 完整回答

可以给移动端的人工确认画面统一展示宿主名、工作区、被查看的任务和待审内容，刷新后也要求对照宿主的最新状态。这一候选面向误认项目或误批旧请求。用合成页面做对照，一组看原先信息，一组看候选布局，任务包括相近项目名及已失效请求。比较对象辨认正确率、误批、操作时间和无意透露信息。若错误率不降、界面增加混淆或展示超出原权限，则不推行。当前只确认有 DSH 界面与权限分层，未确认此候选已实现。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-remote-access/README.md:59-65](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/README.md#L59-L65)

同类远端批准与会话交付是具体的人工任务。

```text
## 远程设备能做什么

可以选择已有工作区，查看或新建会话，继续和取消任务，审批或回答提问，查看和下载结果；宿主已安装相应插件时，还可以使用 Studio 成果和日历。

手机上看到的就是 DSH 自己的界面。DSH 0.2.2 起自带手机布局：会话列表从左上角以抽屉打开，选中会话或面板后自动收起；设置铺满屏幕，各分区排成一行标签。设置在远程设备上只能查看。对话中的耗时、重试、审批和提问与电脑上一致。

远端不能直接调用打开本机窗口、程序或发出通知的接口，不能注册或删除工作区、修改设置、管理账号、插件、凭据、技能、记忆或远程访问本身，也不能直接使用终端与代码执行接口。**通过 Agent 发起的任务仍可能执行命令，沿用该会话的权限与审批规则**；禁止直接调用终端接口不等于禁止 Agent 使用工具。完整清单见 [src/gate/gate.ts](src/gate/gate.ts)，未列出的接口一律拒绝。
```

**依据 2 · 源码核查**：[packages/dsh-remote-access/src/connections/handler.ts:23-41](https://github.com/ECNU/EduWork/blob/130d6e97a26496fa4e794baf73f4e5082c1703d2/packages/dsh-remote-access/src/connections/handler.ts#L23-L41)

产品接入独立的已获准操作路径，真实授权继续由宿主管理。

<details>
<summary>查看原文（19行）</summary>

```text
export function remoteHandler(adapter: HostAdapter, peer: Peer, onRefused: (name: string) => void): TunnelHandler {
  return {
    async fetch(request) {
      const { pathname } = new URL(request.url)
      if (pathname !== '/api' && !pathname.startsWith('/api/')) return adapter.page(request, peer)
      if (allowsApiRequest(request.method, pathname)) return adapter.api(request, peer)
      const body = request.method === 'POST' ? await request.text() : ''
      const call = rpcCall(body)
      if (allowsApiCall(request.method, pathname, call?.payload?.args)) return adapter.api(new Request(request, { body }), peer)
      onRefused(`${request.method} ${pathname}`)
      return refusal(call?.rpcId, new Refused(pathname.slice('/api/'.length)))
    },
    openStream(endpoint, payload, uplink, signal) {
      if (allowsEndpoint(endpoint)) return adapter.openStream(endpoint, payload, uplink, peer, signal)
      onRefused(`stream ${endpoint}`)
      throw new Refused(endpoint)
    },
    streamFailure: error => error instanceof Refused ? failureOf(error) : adapter.streamFailure(error),
  }
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
