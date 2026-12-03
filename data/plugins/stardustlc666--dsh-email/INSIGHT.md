# dsh-email

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[4f7424a](https://github.com/STARDUSTLC666/dsh-email/tree/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd)

<!-- BEGIN META -->
[![GitHub ★ 57](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=57&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-email) [![npm 30d 20,144](https://img.shields.io/static/v1?label=npm+30d&message=20%2C144&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-email) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-email)
<!-- END META -->

> **功能**：在 DSH 中管理多个邮箱，浏览和搜索邮件，并准备可核对后发送的回复草稿。

> **亮点**：同一工作台同时处理多账号阅读、草稿与确认，收件人规则和账号变化会使旧预览不能直接提交。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：回执未知时回到原邮箱核对。Sent 副本失败与 SMTP 提交状态彼此独立，避免因缺副本重复发信。[Q03](#research-q03)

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
  - [Q01 · 邮箱分拣、起草和发信核对之间怎么交接？](#detail-section-11)
  - [Q02 · 自动识别推断什么，账号与运行条件还需核对什么？](#detail-section-12)
  - [Q03 · 普通发送、定时与自动任务如何区分确认和可查结果？](#detail-section-13)
  - [Q04 · 怎样把试用限制在可逆的读信与草稿阶段？](#detail-section-14)
  - [Q05 · 能否减少提交未知时的核对成本？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常处理多个工作邮箱且已用 DSH 起草回复的人员，可以组织可审查的阅读和回信流程。[Q01](#research-q01)

原邮箱直接阅读和编辑，模型只处理人工复制的必要上下文。对应直接操作依然是退出与恢复路径。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 多账号阅读与分拣 | 整理未读和回复任务 | 需有效邮箱账号 |
| 草稿核对与发送 | 审核附件、收件人及发件账号 | 依赖当前修订和收件规则 |
| 定时发送 | 在确定时间待命提交 | 进程关闭错过后重开须重确认 |
| 邮件任务 | 可选的授权邮件驱动操作 | 与手工草稿流程分别配置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 的 settings、tools | 必需 | 挂载配置和模型工具 | 入口无法完成组装 |
| connection 与前端槽 | 使用浏览器必需 | 工作台路由及视图 | 界面能力受限 |
| 邮箱凭据及协议端点 | 真实操作必需 | 收发邮件 | 回到本地草稿或原邮箱 |
| 宿主审批 | 受控模型发信需具备 | 处理发送确认 | 审批不可用会拒绝相关路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户选择测试账号与连接配置 | 分别确认收发配置 |
| 2 | 用户读取样例并审核草稿 | 账号、正文、附件与规则吻合 |
| 3 | 受控场景下操作后核对 | 通过邮箱/替身证据确认状态；不确定时暂停重发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 账号与存储成本未知 | 核对协议、授权及兼容 | 需要宿主和测试账号 |
| 持续 | 代理、凭据及邮件存储费用依环境 | 复核规则、更新授权 | 实际负担未测 |
| 失败恢复 | 未量化 | 查已发送记录或保留未知 | 不得直接重复操作 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 减少界面切换 | 工作台和工具使用同一运行时 | 节约时间 |
| 绑定核对 | 预览、规则和修订与发信相关 | 实际误发变化 |
| 区分未知 | 提交未知时禁用直接重发 | 各服务提供方的回执完整程度 |

> **思考**：回执未知时回到原邮箱核对。Sent 副本失败与 SMTP 提交状态彼此独立，避免因缺副本重复发信。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一工作台同时处理多账号阅读、草稿与确认，收件人规则和账号变化会使旧预览不能直接提交。[Q01](#research-q01) [Q03](#research-q03)

发前绑定和发送锁处理并发修订。服务器回执从本地持久状态独立处理，承认落盘失败时存在未知。自动识别先使用离线映射但 DNS 查询仍有网络边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

回执未知时回到原邮箱核对。Sent 副本失败与 SMTP 提交状态彼此独立，避免因缺副本重复发信。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

使用虚构数据或替身先测阅读与草稿，邮件任务及定时均留关闭。核对 Outlook 登录所用应用与账号。遇到上传结果不确定先读回附件，遇到发信或副本异常先去原邮箱核对。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持工作台与发信控制。宿主和实账号的运行结果没有在本次验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、CHANGELOG.md、src/index.ts、src/autodiscover.ts、src/draft-web.ts、src/mail-tasks.ts、templates/panels/mailbox.js、templates/panels/drafts.js、src/oauth2.ts、src/microsoft-browser-oauth.ts、src/web.ts、src/mail-client.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查宿主装配、配置识别、OAuth 流转、视图偏好、普通草稿发信、已发送副本、附件、定时重启及自动任务回复的部分源码；未运行真实邮箱、模型、发送与登录。
- 下一步：用替身验证成功、拒绝、服务器已接收但本地回执失败等状态，确认不同宿主加载和关闭行为。

**分析版本**

- **仓库**：[STARDUSTLC666/dsh-email](https://github.com/STARDUSTLC666/dsh-email)
- **版本号**：1.1.1（[固定提交 4f7424a](https://github.com/STARDUSTLC666/dsh-email/tree/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把本地尝试与服务方回执关联可帮助处理 uncertain，待用可控替身和同场景核对验证。[Q05](#research-q05)

用替身验证成功、拒绝、服务器已接收但本地回执失败等状态，确认不同宿主加载和关闭行为。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 5 | 278 | 264 | 12 | — |
| .mjs | test | 96 | 18656 | 16622 | 917 | — |
| .md | source | 33 | 2840 | — | — | 62037 |
| .js | source | 56 | 37799 | 34343 | 3150 | — |
| .ts | source | 49 | 15686 | 13193 | 1888 | — |
| .mjs | example | 1 | 132 | 122 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-email/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=19&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-email/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 24](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=24&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-email/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：常用 DSH 的工作人员能否把多个邮箱的阅读、起草和发信核对放进同一工作台，且在配置、提交失败或自动任务时保有操作边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 邮箱分拣、起草和发信核对之间怎么交接？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

工作台把多账号阅读、模型检索、草稿工作台和通讯录接到一个邮件运行时。邮件正文和上下文由用户决定是否纳入会话；需要交付的是收件人、主题、正文与附件可复核的草稿。相比在传统邮箱与对话框往返复制，浏览与起草在同一入口，但插件仍依赖原邮件服务。新版叠卡与三栏/列表切换可影响阅读方式，作者描述不足以证明更快。通讯录放在本机并通过工作台路由共享，同一时刻仍应人工确认同名联系人。 阅读页从 localStorage 恢复本浏览器的 desk、3pane 或 list 配置，未命中默认 desk，切换也写入浏览器本地设置。这个接线支持延续窗口偏好，没有把邮箱文件夹、读信进度跨设备同步，可把它视为界面入口增量，不能从显示方式推导分拣速度风险。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:36-44](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/README.md#L36-L44)

作者说明多账号、工作台、联系人及自动化范围。

```text
## 核心能力

| 模块 | 核心特性 |
| :--- | :--- |
| **全协议多账号** | 支持 IMAP / POP3 / SMTP、Google / Outlook OAuth、AgentMail、腾讯企业邮预设、**按域名一键自动识别服务器**（离线库 / MX 反查 / SRV / Autoconfig / ISPDB）与内网自定义端点 |
| **「信桌」叠卡分拣** | 3 层航空信纸叠卡（左滑跳过、右滑展开全文、`Space`/`F` 3D 翻面看信封头）；1 键切回经典「三栏」并保留层级未读角标，另可切到 Gmail 式「列表」单行视图（无第三栏，点开邮件整块阅读） |
| **安全读信与草稿发送** | 默认拦截外部追踪图，支持 HTML/纯文本草稿核对后立即发送或定时发送，收件人禁止规则优先；支持 IMAP 文件夹管理与撤销删信 |
| **本地拼音通讯录** | 读信自动收集往来地址，写信 To/Cc 支持姓名、邮箱、全拼、拼音首字母与工号补全，数据仅保存在本机 SQLite |
| **信使互动与扩展能力** | 顶栏可召唤互动鲸鱼娘「信使」一键查新信；支持 8 种界面语言、13 套风格 × 8 套字体、进程内 `emailTasks` 订阅与可选「邮件任务」（默认关闭） |
```

**依据 2 · 作者声明**：[README.md:93-103](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/README.md#L93-L103)

作者举例分拣、草稿、核对。

<details>
<summary>查看原文（11行）</summary>

```text
## 开始使用

1. **连接邮箱**：打开「邮件 → 邮箱账号」，选择内置服务商、OAuth、AgentMail 或自定义服务器，先「测试连接」再保存启用。 Outlook 也可使用自己登记的桌面应用在浏览器登录。
2. **「信桌」分拣与读信**：切到「收发邮件」按账号/文件夹/未读/附件筛选；左滑跳过、右滑展开全文，按 `Space`/`F` 查看原始信封头，随时 1 键切回经典「三栏」。
3. **AI 协同起草**：点顶栏「信使」一键查新信，或在对话中让助手汇总未读与起草回复存入「草稿」（绝不越权直接发信）。
4. **核对与发送**：在「写邮件」或「草稿」中借助拼音通讯录补全收件人，核对正文与附件后确认**立即发送**或**定时发送**。

### 常用对话示例

- **汇总未读待办**：`汇总我工作邮箱里的未读重要邮件，按紧急程度列出待回复事项，先不要发送任何邮件。`
- **起草回复草稿**：`帮我针对刚才点开的这封邮件起草一封得体、简洁的回复草稿，存进草稿箱让我核对后再发。`
```

</details>

**依据 3 · 源码核查**：[src/index.ts:41-79](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/index.ts#L41-L79)

同一运行时串接设置、草稿、邮箱、通讯录与工具。

<details>
<summary>查看原文（39行）</summary>

```text
  const runtime = createEmailRuntime(ctx, config, settings=>new EmailService(settings,{...dependencies,replyLocale:dependencies.replyLocale??(()=>{
    try { const locale=ctx.settings.describe?.().find((row:any)=>row.ns==='locale');return locale?.user?.preference||locale?.base?.preference } catch { return undefined }
  })}))
  const backend = new EmailSettingsBackend(ctx, runtime.settingsScope, config,dependencies.fetch)
  backend.watchImpl = runtime.watch
  installEmailSettingsWeb(ctx, backend)
  const drafts = new EmailDraftBackend(runtime, backend)
  ctx.inject?.(['appReady'],(host:any)=>{
    if(typeof host.appReady?.onReady!=='function')return
    if(typeof host.effect==='function')host.effect(()=>{
      const off=host.appReady.onReady(()=>drafts.startScheduler())
      return typeof off==='function'?off:()=>{}
    })
    else host.appReady.onReady(()=>drafts.startScheduler())
  })
  const toolDisposers: Array<() => void> = []
  let cleaned = false
  const cleanupSession = () => {
    if (cleaned) return
    cleaned = true
    drafts.stopScheduler()
    disposeOAuthFlows()
    for (const dispose of toolDisposers) dispose()
  }
  ctx.effect?.(() => cleanupSession)
  ctx.on?.('dispose', cleanupSession)
  installEmailDrafts(ctx, drafts)
  // One owned address book shared by the reader and the composer. Its actions sit
  // on the mailbox route because that is the browser channel already authenticated
  // for mail operations; the store itself is plain local data.
  installEmailMailbox(ctx, new EmailMailboxBackend(runtime, drafts, undefined, new ContactsStore()))
  installMailTasks(ctx,new MailTaskBackend(runtime))
  installMailConsumers(ctx, new MailConsumerBackend(runtime, config))
  for (const definition of buildEmailTools(runtime, drafts)) {
    const off = ctx.tools.register(definition)
    if (typeof off === 'function') toolDisposers.push(off)
  }
  installSendApproval(ctx, runtime)
  installScheduleApproval(ctx,drafts)
```

</details>

**依据 4 · 源码核查**：[templates/panels/mailbox.js:6-20](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/templates/panels/mailbox.js#L6-L20)

可选阅读模式的持久化及默认值。

<details>
<summary>查看原文（15行）</summary>

```text
const VIEW_MODE_KEY = 'dsh-email.view-mode';
const VIEW_MODES = ['desk', '3pane', 'list'];
function storedViewMode() {
  try {
    const value = window.localStorage?.getItem(VIEW_MODE_KEY);
    return VIEW_MODES.includes(value) ? value : 'desk';
  } catch {
    return 'desk';
  }
}
function rememberViewMode(mode) {
  try {
    window.localStorage?.setItem(VIEW_MODE_KEY, mode);
  } catch { /* storage can be unavailable or full; the view still switches */ }
}
```

</details>

**依据 5 · 源码核查**：[templates/panels/mailbox.js:1072-1077](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/templates/panels/mailbox.js#L1072-L1077)

阅读面板从偏好读取初始值。

```text
}

function MailboxWorkbench({ active, onConfigure, onDraft, onAccountChange }) {
  const [viewMode, setViewMode] = useState(storedViewMode);
  const [deckIndex, setDeckIndex] = useState(0);
  const [flipped, setFlipped] = useState(false);
```

**依据 6 · 源码核查**：[templates/panels/mailbox.js:1392-1399](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/templates/panels/mailbox.js#L1392-L1399)

切换时更新状态并存浏览器本地。

```text
        setSelected(null);
        openedRow.current = null;
      }
      setSheetOpen(false);
      setViewMode(nextMode);
      rememberViewMode(nextMode);
    });
  }
```

#### 缺口

- 缺少同任务对照
  **影响**：无法判断阅读、起草是否节时
  **进一步探讨**：用虚构邮箱与同样的原邮件应用做未读归类和草稿对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动识别推断什么，账号与运行条件还需核对什么？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

新版把域名识别作为填配置前的一步。内置域名和离线映射先行，再尝试系统 DNS，公共域名可根据条件使用 DoH，MX/SRV 结果是配置候选。禁用线上查找的开关在所见片段中限制 DoH，系统 DNS 仍会执行；重视内网域名的团队需先核对网络与手工配置。发现过程不验证实际 IMAP／SMTP 登录。清单把最低 DSH 版本放宽到 rc.1，变更记录称既有 UI 有兜底，本次未加载 rc.1。POP3 没有配置 SMTP 时仍允许编辑但预览拒绝发信，需分开核对收信和发信。 Microsoft 登录按账号配置在 device 与 browser 间路由。浏览器模式需要登记的客户端应用，取得授权答复后同时检查访问令牌、离线续期与该设置账号的实际邮箱访问，验证通过才生成持久化步骤。对于浏览器与 DSH 不在同一主机的会话，设置页支持把回调地址交回同一个等待中的登录，并区分可修正输入错误与本次流程需重新开始。这个补偿不改变账号、组织和授权条件，未验证管理员策略允许何种登录。

#### 证据与依据

**依据 1 · 源码核查**：[src/autodiscover.ts:1041-1089](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/autodiscover.ts#L1041-L1089)

识别先离线；系统 DNS 与公共 DoH 条件独立。

<details>
<summary>查看原文（49行）</summary>

```text
export async function autodiscoverEmailServer(
  input: string,
  options: AutodiscoverOptions = {},
): Promise<AutodiscoverResult | null> {
  const domain = extractDiscoveryDomain(input)
  const callerSignal = options.signal
  callerSignal?.throwIfAborted()
  const deadline = AbortSignal.timeout(OVERALL_TIMEOUT_MS)
  const combined = callerSignal ? AbortSignal.any([callerSignal, deadline]) : deadline
  const stepMs = Math.min(8000, Math.max(500, Math.trunc(options.stepTimeoutMs ?? DEFAULT_STEP_TIMEOUT_MS)))
  const allowOnline = options.allowOnlineLookup !== false
  const isPublicDomain = publicDnsName(domain)
  const deps = options.dependencies ?? {}
  const checked: AutodiscoverSource[] = []

  // Layer 1: Built-in provider domain
  checked.push('builtin-domain')
  const builtin = matchBuiltInDomain(domain)
  if (builtin) return buildResult(domain, 'builtin-domain', builtin, checked)

  // Layer 2: Curated offline extended provider database
  checked.push('offline-db')
  const offline = matchOfflineProvider(domain)
  if (offline) return buildResult(domain, 'offline-db', offline, checked)

  const canUseDoh = allowOnline && isPublicDomain && (deps.queryPublicDnsJson !== undefined || (deps.resolveMx === undefined && deps.resolveSrv === undefined))
  const queryDoh = deps.queryPublicDnsJson ?? defaultQueryPublicDnsJson

  // Layer 3: DNS MX reverse-lookup (system DNS first, DoH fallback for public domains)
  callerSignal?.throwIfAborted()
  if (!deadline.aborted) {
    checked.push('mx')
    const resolveMx = deps.resolveMx ?? dnsResolveMx
    let mxRecords: MxRecord[] = []
    try {
      mxRecords = await runWithTimeout(() => resolveMx(domain), combined, stepMs)
    } catch {
      callerSignal?.throwIfAborted()
    }
    if (mxRecords.length === 0 && canUseDoh && !deadline.aborted) {
      try {
        const doc = await runWithTimeout(sig => queryDoh(domain, 15, sig), combined, stepMs)
        mxRecords = parsePublicDnsMxAnswer(doc, domain)
      } catch {
        callerSignal?.throwIfAborted()
      }
    }
    const mxMatch = matchMxRecords(mxRecords)
    if (mxMatch) return buildResult(domain, 'mx', mxMatch, checked)
```

</details>

**依据 2 · 源码核查**：[src/draft-web.ts:218-227](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/draft-web.ts#L218-L227)

POP3-only 发信拒绝，返回预览摘要。

<details>
<summary>查看原文（10行）</summary>

```text
    if (body.action === 'preview') {
      editable(draft); if (draft.revision !== body.revision) throw new DraftError('草稿已改变，请保存后重新预览', 'draft-conflict')
      if (!draft.subject) throw new DraftError('请先填写并保存邮件主题')
      const connection = this.connection(draft.account), matching = await matchRecipients(draft.to, draft.cc, connection.policy), attachments = await this.attachments(draft, connection.cap, signal)
      if (connection.config.transport === 'pop3' && !connection.config.smtp.host) throw new DraftError('此账号只配置了 POP3 收信；请先补全 SMTP 发信设置。草稿未发送且仍可编辑。', 'smtp-missing')
      if (connection.key !== this.connection(draft.account).key || (await this.store.get(id)).revision !== draft.revision) throw new DraftError('草稿或账号已改变，请重新预览', 'draft-conflict')
      const rendered = prepareMailBody(draft.text, draft.html)
      this.invalidate(id); if (this.plans.size >= 3) this.plans.delete(this.plans.keys().next().value!)
      const plan: Plan = { id: randomUUID(), created: this.now(), key: connection.key, draft, attachments }; this.plans.set(plan.id, plan)
      return { id: plan.id, draft: view(draft), body: { ...rendered, rich: richEmailBody(rendered.html, [], true) }, from: { address: connection.config.user, name: connection.config.senderName }, matching, attachments: attachments.map(({ id, filename, content }) => ({ id, filename, size: content.length, sha256: createHash('sha256').update(content).digest('hex') })), expiresAt: plan.created + 10 * 60 * 1000 }
```

</details>

**依据 3 · 源码核查**：[package.json:61-71](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/package.json#L61-L71)

宿主版本声明和 Cordis 路由。

<details>
<summary>查看原文（11行）</summary>

```text
  "license": "MIT",
  "packageManager": "pnpm@11.7.0",
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.2-rc.1"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:3-7](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/CHANGELOG.md#L3-L7)

作者说明 rc.1 兼容放宽及回退。

```text
## 1.1.1 (2026-12-02)

- 最低 Harness 版本声明放宽到 `>=0.2.2-rc.1`：`0.2.2-rc.1` 与 `0.2.2-rc.3` 之间本插件用到的宿主 API 没有破坏性变化，`0.2.2-rc.3` 新增的 UI 原语本就是可选加载并自带兜底。运行时代码、业务逻辑、配置结构与交互均未改动。
- Relax the minimum Harness declaration to `>=0.2.2-rc.1`: no host API used by this plugin changed in a breaking way between `0.2.2-rc.1` and `0.2.2-rc.3`, and the UI primitives introduced in `0.2.2-rc.3` were already optional with bundled fallbacks. Runtime code, business logic, configuration structure and interactions are unchanged.

```

**依据 5 · 源码核查**：[src/oauth2.ts:505-536](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/oauth2.ts#L505-L536)

账号配置选择 device、Microsoft browser 或 Google；手动回调只走浏览器流程。

<details>
<summary>查看原文（32行）</summary>

```text
export async function startOAuthLogin(
  name: string,
  cfg: OAuth2AccountConfig,
  current?: () => OAuth2AccountConfig | undefined,
): Promise<OAuthLoginStart> {
  const flow = oauthLoginFlowOf(cfg)
  const same = current === undefined
    ? undefined
    : () => {
      const latest = current()
      return latest !== undefined && oauthLoginFlowOf(latest) === flow ? latest : undefined
    }
  if (flow === 'google') return { flow, interval: 2, ...(await google.start(name, cfg, same)) }
  if (flow === 'browser') return { flow, interval: 2, ...(await browser.start(name, cfg, same)) }
  const start = await startDeviceFlow(name, cfg)
  return { flow, url: start.url, code: start.code, interval: start.interval, expiresIn: start.expiresIn }
}

/** One poll of whichever login `cfg` names. */
export async function pollOAuthLogin(name: string, cfg: OAuth2AccountConfig): Promise<OAuth2PollResult> {
  const flow = oauthLoginFlowOf(cfg)
  const result = flow === 'google' ? google.poll(name, cfg) : flow === 'browser' ? browser.poll(name, cfg) : await pollDeviceFlow(name, cfg)
  return result.status === 'ok' ? { status: 'ok', user: result.user ?? cfg.user } : { status: 'pending' }
}

/** Finish a browser login from a callback address the user pasted back. */
export async function submitOAuthCallback(name: string, cfg: OAuth2AccountConfig, text: unknown): Promise<OAuthCallbackResult> {
  const flow = oauthLoginFlowOf(cfg)
  if (flow === 'device') return { ok: false, message: '设备码登录不需要粘贴回调地址，请在微软页面输入代码后等待此处更新', retryable: false }
  const result = flow === 'google' ? await google.submitCallback(name, cfg, text) : await browser.submitCallback(name, cfg, text)
  return result.ok ? { ok: true, flow, user: cfg.user } : result
}
```

</details>

**依据 6 · 源码核查**：[src/microsoft-browser-oauth.ts:146-167](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/microsoft-browser-oauth.ts#L146-L167)

先验证实际邮箱访问和续期答复后才保存。

<details>
<summary>查看原文（22行）</summary>

```text
  /** POST the authorization code; returns the persistence step once the answer is a usable token. */
  private async redeem(input: { name: string; code: string; redirect: string; verifier: string; cfg: MicrosoftBrowserAccount; proxy?: string }): Promise<() => void> {
    const clientId = browserClientId(input.cfg)
    const { status, doc } = await this.exchange(input, clientId)
    if (status !== 200 || typeof doc.access_token !== 'string' || doc.access_token === '') {
      throw new MicrosoftBrowserOAuthError(exchangeFailure(doc, status, this.deps.mapTokenFailure?.(doc, status)))
    }
    if (typeof doc.refresh_token !== 'string' || !doc.refresh_token) throw new MicrosoftBrowserOAuthError('未获得离线访问授权，请重新登录 / Offline access was not granted')
    try {
      await (this.deps.verifyMailbox ?? verifyMicrosoftMailbox)(input.cfg.user, doc.access_token, input.proxy, doc.scope)
    } catch (error) {
      throw new MicrosoftBrowserOAuthError(error instanceof Error ? error.message : '无法验证 Outlook 邮箱访问权限 / Could not verify mailbox access')
    }
    const login: MicrosoftLogin = { user: input.cfg.user.trim(), clientId }
    return () => {
      try {
        this.deps.persist(input.name, login, doc)
      } catch (caught) {
        throw new MicrosoftBrowserOAuthError(caught instanceof Error && caught.message !== '' ? caught.message : '无法保存登录数据，请重新发起登录')
      }
    }
  }
```

</details>

**依据 7 · 源码核查**：[src/web.ts:1543-1558](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/web.ts#L1543-L1558)

设置页接受远程场景人工回送并报告错误可否重试。

<details>
<summary>查看原文（16行）</summary>

```text
   * Finish a browser login (Microsoft or Google) from a callback
   * address the user pasted back. The settings page offers this when the
   * browser runs on another machine, where the loopback redirect (`localhost`
   * for Microsoft, `127.0.0.1` for Google) cannot reach this process.
   * `retryable` marks an input problem (wrong address, wrong state, no code):
   * the login is still waiting and the page keeps it.
   */
  async oauthSubmit(name: unknown, callback: unknown): Promise<Record<string, unknown>> {
    try {
      const { name: account, cfg } = this.oauthAccount(name, 'oauthSubmit')
      const result = await submitOAuthCallback(account, cfg, callback)
      if (result.ok) return { ok: true, status: 'ok', flow: result.flow, user: result.user }
      return { ok: false, message: safeSettingsMessage(new Error(result.message), '登录失败：请稍后重试'), retryable: result.retryable }
    } catch (error) {
      return { ok: false, message: safeSettingsMessage(error, '登录失败：请稍后重试'), retryable: false }
    }
```

</details>

#### 缺口

- 未独立检查 rc.1 和各服务商连接
  **影响**：版本声明不能证明当前登录可用
  **进一步探讨**：固定宿主、协议和账号类型分开核对设置、收信及替身发信。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 普通发送、定时与自动任务如何区分确认和可查结果？

**研究主题**：缺陷与关键质疑、功能与机制

#### 完整回答

浏览器普通发送要求当前预览和显式确认，草稿和账号配置变化会拒绝旧计划。提交前在发信锁内检查禁止规则，进入 sending 状态后再调用真实传输。规则拒绝回草稿；无法确定提交时保存 uncertain，禁止直接重发。服务器收到了回执但本地保存失败同样提示去邮箱核对，服务器接收与最终投递应分开判断。定时走已授权草稿，在关闭程序期间错过到期后重开会回草稿。模型工具另安装发送审批，自动邮件任务又是独立流程，具备授权发件人、绑定工作区和复核连接策略的条件，不能用普通草稿确认推断其每次均人工审核。 开启保存已发送副本时，SMTP 已接受之后才单独尝试 IMAP，并用同一 Message-ID 先检查已存在的副本。Sent 文件夹无法唯一识别、IMAP 超时或连接池卸载都会将副本标为失败，SMTP 提交结果保持原样，不走 SMTP 授权重试。缺少副本不意味着未发出，应同时查提交回执与原邮箱，不凭空白 Sent 重发。

#### 证据与依据

**依据 1 · 源码核查**：[src/draft-web.ts:247-278](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/draft-web.ts#L247-L278)

确认、版本、策略、状态机和失败回执。

<details>
<summary>查看原文（32行）</summary>

```text
    if (body.action === 'send') {
      if(draft.sendAt)throw new DraftError('此草稿已填写定时时间；请确认定时发送，或先清除时间再立即发送')
      if (body.confirmed !== true) throw new DraftError('请核对预览后明确确认发送')
      const plan = typeof body.preview === 'string' ? this.plans.get(body.preview) : undefined
      if (!plan || plan.draft.id !== id) throw new DraftError('预览已过期或已用过，请重新预览', 'draft-preview-expired')
      return this.sendPlan(plan,signal)
    }
    throw new DraftError('不支持此草稿操作')
  }
  private async sendPlan(plan:Plan,signal?:AbortSignal,scheduled=false):Promise<{draft:unknown}>{
    const id=plan.draft.id
    const canSend=(draft:EmailDraft)=>{if(scheduled){if(draft.state!=='scheduled'||Date.parse(draft.sendAt||'')>this.now())throw new DraftError('定时已取消、改变或尚未到达','draft-conflict')}else editable(draft)}
    return this.store.sendLock(id,async current=>{
      const before=await this.store.get(id);canSend(before)
      if(before.revision!==plan.draft.revision||plan.key!==this.connection(before.account).key)throw new DraftError('草稿、账号或规则已改变，请重新预览','draft-conflict')
      await assertRecipientsAllowed(before.to,before.cc,this.connection(before.account).policy)
      const pool=this.runtime.getPool();current.throwIfAborted()
      const pending=await this.store.change(id,before.revision,value=>{canSend(value);value.state='sending';value.attemptAt=new Date(this.now()).toISOString()},current)
      this.invalidate(id)
      let unchanged=false;try{unchanged=plan.key===this.connection(before.account).key}catch{}
      if(!unchanged){await this.store.change(id,pending.revision,value=>{value.state='draft';delete value.attemptAt});throw new DraftError('账号或规则已改变，邮件未提交；请重新预览','draft-conflict')}
      let receipt:EmailSendResult
      try{receipt=await pool.sendPrepared(before.account,before.to,before.subject,before.text,before.cc,plan.attachments.map(({filename,content})=>({filename,content})),current,before.reply,before.html)}
      catch(error){
        if(error instanceof RecipientPolicyError){await this.store.change(id,pending.revision,value=>{value.state='draft';delete value.attemptAt});throw error}
        const failed=await this.store.change(id,pending.revision,value=>{value.state='uncertain';value.error='提交结果未确定；请先去邮箱核对，不会自动重发。'+this.safe(error)}).catch(()=>null)
        if(!failed)throw new DraftError('提交结果未确定，且回执未能保存；请先去邮箱核对，不要直接重发','draft-storage')
        return{draft:view(failed)}
      }
      try{return{draft:view(await this.store.change(id,pending.revision,value=>{value.state='sent';value.receipt=receipt}))}}
      catch{throw new DraftError('服务器已返回回执，但本地保存失败；请先核对邮箱，不要再次发送','draft-storage')}
    },signal)
```

</details>

**依据 2 · 源码核查**：[src/draft-web.ts:308-321](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/draft-web.ts#L308-L321)

重新启动发现过期定时，退回草稿。

<details>
<summary>查看原文（14行）</summary>

```text
  async startScheduler():Promise<void>{
    if(this.scheduleActive)return
    this.scheduleActive=true;this.scheduleController=new AbortController()
    try{
      await this.recover()
      // A closed app cannot deliver at the chosen time. Reopening asks for review.
      for(const draft of await this.store.list())if(draft.state==='scheduled'&&Date.parse(draft.sendAt!)<=this.now())await this.store.sendLock(draft.id,async current=>{
        const latest=await this.store.get(draft.id)
        if(latest.state==='scheduled')await this.store.change(latest.id,latest.revision,value=>{value.state='draft';value.error='DSH 关闭期间错过发送时间，未自动补发；请重新确认 / DSH was closed; confirm a new send time';delete value.scheduleKey;delete value.scheduledAttachments},current)
      }).catch(()=>{})
      await this.armSchedule()
    }catch(error){this.scheduleError=this.safe(error)}
  }
  async stopScheduler():Promise<void>{this.scheduleActive=false;this.scheduleGeneration++;if(this.scheduleTimer)clearTimeout(this.scheduleTimer);this.scheduleController?.abort();await this.scheduleWork}
```

</details>

**依据 3 · 源码核查**：[src/index.ts:67-79](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/index.ts#L67-L79)

邮箱、邮件任务、模型工具与审批分流。

<details>
<summary>查看原文（13行）</summary>

```text
  installEmailDrafts(ctx, drafts)
  // One owned address book shared by the reader and the composer. Its actions sit
  // on the mailbox route because that is the browser channel already authenticated
  // for mail operations; the store itself is plain local data.
  installEmailMailbox(ctx, new EmailMailboxBackend(runtime, drafts, undefined, new ContactsStore()))
  installMailTasks(ctx,new MailTaskBackend(runtime))
  installMailConsumers(ctx, new MailConsumerBackend(runtime, config))
  for (const definition of buildEmailTools(runtime, drafts)) {
    const off = ctx.tools.register(definition)
    if (typeof off === 'function') toolDisposers.push(off)
  }
  installSendApproval(ctx, runtime)
  installScheduleApproval(ctx,drafts)
```

</details>

**依据 4 · 源码核查**：[src/mail-tasks.ts:249-275](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/mail-tasks.ts#L249-L275)

自动回复重查规则和原邮件的发件人后提交。

<details>
<summary>查看原文（27行）</summary>

```text
            if (!c.autoReply) {
                await this.change(row.id, r => { r.state = 'completed'; r.message = '已完成，请打开 DSH 会话查看结果 / Completed; open the DSH session'; }, signal);
                return;
            }
            const latest = await this.store.read();
            if (!latest.config.enabled || row.policy !== this.connection(latest.config).policy)
                throw new Error('Configuration changed');
            const pool = this.runtime.getPool(), original = await pool.read(row.account, row.uid, row.folder, signal, { markRead: false });
            if (row.uidValidity && row.uidValidity !== original.uidValidity || original.from.length !== 1 || canonicalAddress(original.from[0].address || '').toLowerCase() !== row.sender)
                throw new Error('Original mail changed');
            await assertRecipientsAllowed(row.sender, '', parseRecipientPolicies(this.runtime.getSettingsValue().trustedRecipientsYaml).get(row.account));
            // A self-addressed command is the default. Ordinary reply composition
            // removes one's own address, so pin only the verified thread reference here
            // and deliver explicitly to the authorized sender without quoting the key.
            const reply = { uid: row.uid, folder: row.folder, ...(row.uidValidity ? { uidValidity: row.uidValidity } : {}), mode: 'reply' as const };
            if (/DSH-Key:\s*[A-Za-z0-9_-]{43}/i.test(answer))
                throw new Error('Task secret found in output');
            const continuation=(c.prefix||'dsh')+':'+row.workspace+':'+row.sessionId;
            const limited = answer.slice(0, 20000), rich = /<(?:p|div|h[1-6]|table|ul|ol|b|strong|em|a|blockquote)(?:\s|>)/i.test(limited), body = prepareMailBody(rich ? '' : limited, rich ? limited : undefined), replyText = body.text + '\n\nDSH session: ' + row.sessionId+'\nContinue subject: '+continuation, replyHtml = (body.html || '<div>' + escapeMailHtml(body.text).replace(/\n/g, '<br>') + '</div>') + '<p>DSH session: ' + escapeMailHtml(row.sessionId) + '</p><p>Continue subject: <code>'+escapeMailHtml(continuation)+'</code></p>';
            await this.change(row.id, r => { r.state = 'replying'; }, signal);
            if (row.policy !== this.connection((await this.store.read()).config).policy)
                throw new Error('Configuration changed before reply');
            try {
                const receipt = await pool.sendPrepared(row.account, row.sender, 'Re: ' + (c.prefix || 'dsh') + ':' + row.workspace + ':' + row.sessionId, replyText, '', [], signal, reply, replyHtml);
                if (receipt.rejected?.length || !receipt.accepted?.length)
                    throw new Error('No acceptance');
                await this.change(row.id, r => { r.state = 'replied'; r.message = '结果已回复授权发件人 / Result replied to the authorized sender'; });
```

</details>

**依据 5 · 源码核查**：[src/mail-client.ts:872-887](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/mail-client.ts#L872-L887)

IMAP 操作位于 SMTP retry 完成后的独立阶段。

<details>
<summary>查看原文（16行）</summary>

```text
      if (!looksLikeAuthFailure(error)) throw this.oauth2ErrorOf(error)
      // A fresh transporter is created for the retry so it cannot reuse the
      // credential that was just refused.
      try {
        info = await attempt(true)
      } catch (retryError) {
        if (signal !== undefined && Boolean(signal.aborted)) throw retryError
        throw this.oauth2ErrorOf(retryError)
      }
    }
    // Nothing below this point may turn an accepted SMTP submission into a
    // failed send, or enter the OAuth SMTP retry path again.
    if (sentSource) {
      info = { ...info, messageId: sentSource.messageId }
      info.sentCopy = await this.saveSentCopy(name, cfg, sentSource.raw, sentSource.messageId, signal)
    }
```

</details>

**依据 6 · 源码核查**：[src/mail-client.ts:891-901](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/mail-client.ts#L891-L901)

停止条件与 15 秒上限。

<details>
<summary>查看原文（11行）</summary>

```text
  private async saveSentCopy(name: string, cfg: ResolvedEmailConfig, raw: Buffer, messageId: string, signal?: AbortSignal): Promise<NonNullable<EmailSendResult['sentCopy']>> {
    const controller = new AbortController()
    this.sentCopyControllers.add(controller)
    // SMTP may settle after disposal. Keep its accepted receipt, but never
    // open an optional connection owned by the replaced or unloaded pool.
    if (this.disposed) controller.abort(new Error('邮箱连接池已卸载，已取消保存已发送副本'))
    const onCallerAbort = (): void => controller.abort(signal?.reason)
    signal?.addEventListener('abort', onCallerAbort, { once: true })
    if (signal?.aborted) onCallerAbort()
    const timer = setTimeout(() => controller.abort(new Error('保存已发送副本超时')), 15000)
    timer.unref?.()
```

</details>

**依据 7 · 源码核查**：[src/mail-client.ts:913-941](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/mail-client.ts#L913-L941)

核对已存在副本、APPEND 与独立失败回执。

<details>
<summary>查看原文（29行）</summary>

```text
    const work = async (): Promise<NonNullable<EmailSendResult['sentCopy']>> => {
      copySignal.throwIfAborted()
      if (cfg.transport) throw new MailError('此账号不支持 IMAP 已发送副本')
      const token = cfg.authKind === 'oauth2' ? await getFreshAccessToken(name, cfg) : undefined
      copySignal.throwIfAborted()
      // A separate connection lets cancellation close only this optional copy,
      // leaving a reader or another account operation untouched.
      client = this.createImap(imapAuthOf(cfg, token), cfg)
      await client.connect()
      copySignal.throwIfAborted()
      const listed = (await client.list()).filter(row => !row.flags?.has('\\Noselect'))
      copySignal.throwIfAborted()
      const matches = cfg.sentFolder ? listed.filter(row => row.path === cfg.sentFolder) : listed.filter(row => row.specialUse === '\\Sent')
      if (matches.length !== 1) throw new MailError(cfg.sentFolder ? '指定的已发送文件夹不存在或不可选择' : '无法唯一识别已发送文件夹，请设置 sentFolder 为已有文件夹路径')
      folder = matches[0].path
      await client.mailboxOpen(folder, { readOnly: true })
      copySignal.throwIfAborted()
      const existing = await client.search({ header: { 'message-id': messageId } }, { uid: true })
      copySignal.throwIfAborted()
      if (existing && existing.length > 0) return { status: 'exists', folder }
      const saved = await client.append(folder, raw, ['\\Seen'], new Date())
      copySignal.throwIfAborted()
      if (!saved) throw new MailError('IMAP 未确认已发送副本保存成功')
      this.folderCache.delete(name)
      return { status: 'saved', folder }
    }
    try { return await Promise.race([work(), aborted]) }
    catch (error) {
      return { status: 'failed', ...(folder ? { folder } : {}), error: '邮件已通过 SMTP 提交；已发送副本未确认保存，请先核对邮箱，不要重发邮件。' + redactCredentials(messageOf(error, 'IMAP 保存失败')).slice(0, 400) }
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样把试用限制在可逆的读信与草稿阶段？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先用虚构邮件或隔离测试账号验证读取和草稿；常用邮箱可延后接入，保留原邮件应用作为恢复路径。首次需要配置账号凭据和宿主，后续需管理授权更新、收件人规则、用户任务开关和主机可用性。退出前取消所有定时，核查 uncertain 信件，按原邮件应用确认服务器端结果。只读替身仍应检查正文、附件及通讯录是否被本地保存，真实密码或 OAuth token 不进入研究材料。无法核对账号时停止在草稿阶段。首次耗时、持续维护与现金成本未知。 发送预览和附件添加都会在当前草稿有本地编辑时先保存。顺序上传中每项明确成功即接入新修订。遇到后续返回不明，界面不会自动重传，而会尝试重新读取当前草稿修订和已保存附件。人工主动再试前须先核对列表；若刷新本身失败，上传报错仍保留，不能从报错推断附件一定没落盘。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:93-109](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/README.md#L93-L109)

作者指出接入和关闭应用的边界。

<details>
<summary>查看原文（17行）</summary>

```text
## 开始使用

1. **连接邮箱**：打开「邮件 → 邮箱账号」，选择内置服务商、OAuth、AgentMail 或自定义服务器，先「测试连接」再保存启用。 Outlook 也可使用自己登记的桌面应用在浏览器登录。
2. **「信桌」分拣与读信**：切到「收发邮件」按账号/文件夹/未读/附件筛选；左滑跳过、右滑展开全文，按 `Space`/`F` 查看原始信封头，随时 1 键切回经典「三栏」。
3. **AI 协同起草**：点顶栏「信使」一键查新信，或在对话中让助手汇总未读与起草回复存入「草稿」（绝不越权直接发信）。
4. **核对与发送**：在「写邮件」或「草稿」中借助拼音通讯录补全收件人，核对正文与附件后确认**立即发送**或**定时发送**。

### 常用对话示例

- **汇总未读待办**：`汇总我工作邮箱里的未读重要邮件，按紧急程度列出待回复事项，先不要发送任何邮件。`
- **起草回复草稿**：`帮我针对刚才点开的这封邮件起草一封得体、简洁的回复草稿，存进草稿箱让我核对后再发。`

## 开始前要知道

- 需自备邮箱授权码、OAuth 客户端（Gmail 需自建 Desktop app）或 AgentMail API Key；如需代理可配账号 `proxy` 或 `HTTPS_PROXY`（见 [使用说明](https://github.com/STARDUSTLC666/dsh-email/blob/main/docs/USAGE.md)）。
- 定时发送需保持 DSH 运行；自动邮件任务与结果回复默认关闭。
- 详细边界见 [图文邮件、定时发送与邮件任务](docs/OUTGOING-AUTOMATION.md) 与 [邮箱操作流程](docs/MAILBOX.md)。
```

</details>

**依据 2 · 源码核查**：[src/index.ts:56-73](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/index.ts#L56-L73)

卸载停止定时与 OAuth 生命周期，接入本地通讯录。

<details>
<summary>查看原文（18行）</summary>

```text
  const toolDisposers: Array<() => void> = []
  let cleaned = false
  const cleanupSession = () => {
    if (cleaned) return
    cleaned = true
    drafts.stopScheduler()
    disposeOAuthFlows()
    for (const dispose of toolDisposers) dispose()
  }
  ctx.effect?.(() => cleanupSession)
  ctx.on?.('dispose', cleanupSession)
  installEmailDrafts(ctx, drafts)
  // One owned address book shared by the reader and the composer. Its actions sit
  // on the mailbox route because that is the browser channel already authenticated
  // for mail operations; the store itself is plain local data.
  installEmailMailbox(ctx, new EmailMailboxBackend(runtime, drafts, undefined, new ContactsStore()))
  installMailTasks(ctx,new MailTaskBackend(runtime))
  installMailConsumers(ctx, new MailConsumerBackend(runtime, config))
```

</details>

**依据 3 · 源码核查**：[src/draft-web.ts:269-278](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/draft-web.ts#L269-L278)

退出和恢复必须人工处理提交未知。

<details>
<summary>查看原文（10行）</summary>

```text
      try{receipt=await pool.sendPrepared(before.account,before.to,before.subject,before.text,before.cc,plan.attachments.map(({filename,content})=>({filename,content})),current,before.reply,before.html)}
      catch(error){
        if(error instanceof RecipientPolicyError){await this.store.change(id,pending.revision,value=>{value.state='draft';delete value.attemptAt});throw error}
        const failed=await this.store.change(id,pending.revision,value=>{value.state='uncertain';value.error='提交结果未确定；请先去邮箱核对，不会自动重发。'+this.safe(error)}).catch(()=>null)
        if(!failed)throw new DraftError('提交结果未确定，且回执未能保存；请先去邮箱核对，不要直接重发','draft-storage')
        return{draft:view(failed)}
      }
      try{return{draft:view(await this.store.change(id,pending.revision,value=>{value.state='sent';value.receipt=receipt}))}}
      catch{throw new DraftError('服务器已返回回执，但本地保存失败；请先核对邮箱，不要再次发送','draft-storage')}
    },signal)
```

</details>

**依据 4 · 源码核查**：[templates/panels/drafts.js:324-344](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/templates/panels/drafts.js#L324-L344)

进入发送预览或添加附件前保存本地编辑。

<details>
<summary>查看原文（21行）</summary>

```text
      }
    });
  }

  function review() {
    return run(async () => {
      const current = dirty ? await save({ refresh: false }) : selected;
      setPreview(await draftApi('preview', { id: current.id, revision: current.revision }));
      setAcknowledged(false);
      setNotice('');
    });
  }

  function upload(event) {
    const files = Array.from(event.target.files || []);
    event.target.value = '';
    if (!files.length) return;
    return run(async () => {
      let current = dirty ? await save({ refresh: false }) : selected;
      const fresh = await draftApi('get', { id: current.id, revision: current.revision, checkAttachments: true });
      setData(old => ({ ...old, attachmentLimits: { ...old.attachmentLimits, [sender]: fresh.attachmentLimit } }));
```

</details>

**依据 5 · 源码核查**：[templates/panels/drafts.js:348-368](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/templates/panels/drafts.js#L348-L368)

保存成功附件和修订，出错回读，无自动重传。

<details>
<summary>查看原文（21行）</summary>

```text
      let added = 0;
      try {
        for (const file of files) {
          current = await draftApi('upload', { id: current.id, revision: current.revision }, file);
          adopt(current, false);
          added++;
        }
      } catch (error) {
        if (added) setNotice(dt('已确认添加 ', 'Added ') + added + dt(' 个附件；上传未全部完成，请核对已保存附件后再添加。', ' attachment(s); upload did not finish. Check the saved attachments before adding more.'));
        // Keep every confirmed upload and its new revision even when a later file fails.
        // An ambiguous failed request is never retried automatically.
        try {
          const refreshed = await reload();
          const latest = refreshed.drafts.find(draft => draft.id === current.id);
          // A response can be lost after the server committed an upload. Rebase
          // the editor on the returned revision so a deliberate retry can work.
          if (latest) adopt(latest, false);
        } catch { /* The upload failure remains the actionable error. */ }
        throw error;
      }
      setNotice(dt('附件已添加，尚未发送。请检查预览。', 'Attachments added. Review before sending.'));
```

</details>

#### 缺口

- 未检查各服务本地残留和账户回收
  **影响**：无法评价删除账号后的全量数据退出
  **进一步探讨**：使用专用 fixture 验证本地草稿、通讯录和附件的清理边界。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否减少提交未知时的核对成本？

**研究主题**：新假设与验证

#### 完整回答

可以检验把本地提交尝试编号、提供方返回标识与结果核对入口放在同一个页面的设计。固定源码把失败保留为 uncertain 并停止重发，当前抓到服务器回执但本地没有保存时用户仍须另去邮箱核对。采用传输替身产生成功、接受后首包丢失、拒绝及本地回执落盘失败四种案例，比较误重发次数、核对准确度和耗时。若提供方无法查证，结果应继续显示未知；若不能降低误重发或提示诱导错误确认，保留人工核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/draft-web.ts:256-278](https://github.com/STARDUSTLC666/dsh-email/blob/4f7424aed6ae03d25d1bb896a98a7b0e919ec8dd/src/draft-web.ts#L256-L278)

本地 attemptAt、服务器回执与 unknown 分支。

<details>
<summary>查看原文（23行）</summary>

```text
  private async sendPlan(plan:Plan,signal?:AbortSignal,scheduled=false):Promise<{draft:unknown}>{
    const id=plan.draft.id
    const canSend=(draft:EmailDraft)=>{if(scheduled){if(draft.state!=='scheduled'||Date.parse(draft.sendAt||'')>this.now())throw new DraftError('定时已取消、改变或尚未到达','draft-conflict')}else editable(draft)}
    return this.store.sendLock(id,async current=>{
      const before=await this.store.get(id);canSend(before)
      if(before.revision!==plan.draft.revision||plan.key!==this.connection(before.account).key)throw new DraftError('草稿、账号或规则已改变，请重新预览','draft-conflict')
      await assertRecipientsAllowed(before.to,before.cc,this.connection(before.account).policy)
      const pool=this.runtime.getPool();current.throwIfAborted()
      const pending=await this.store.change(id,before.revision,value=>{canSend(value);value.state='sending';value.attemptAt=new Date(this.now()).toISOString()},current)
      this.invalidate(id)
      let unchanged=false;try{unchanged=plan.key===this.connection(before.account).key}catch{}
      if(!unchanged){await this.store.change(id,pending.revision,value=>{value.state='draft';delete value.attemptAt});throw new DraftError('账号或规则已改变，邮件未提交；请重新预览','draft-conflict')}
      let receipt:EmailSendResult
      try{receipt=await pool.sendPrepared(before.account,before.to,before.subject,before.text,before.cc,plan.attachments.map(({filename,content})=>({filename,content})),current,before.reply,before.html)}
      catch(error){
        if(error instanceof RecipientPolicyError){await this.store.change(id,pending.revision,value=>{value.state='draft';delete value.attemptAt});throw error}
        const failed=await this.store.change(id,pending.revision,value=>{value.state='uncertain';value.error='提交结果未确定；请先去邮箱核对，不会自动重发。'+this.safe(error)}).catch(()=>null)
        if(!failed)throw new DraftError('提交结果未确定，且回执未能保存；请先去邮箱核对，不要直接重发','draft-storage')
        return{draft:view(failed)}
      }
      try{return{draft:view(await this.store.change(id,pending.revision,value=>{value.state='sent';value.receipt=receipt}))}}
      catch{throw new DraftError('服务器已返回回执，但本地保存失败；请先核对邮箱，不要再次发送','draft-storage')}
    },signal)
```

</details>

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
