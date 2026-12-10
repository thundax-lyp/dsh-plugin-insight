# Bili Whale

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e60852b](https://github.com/Alterssss/dsh-bili-whale/tree/e60852b303630764f3b74f9d36a16e825aeed3c3)

<!-- BEGIN META -->
[![GitHub ★ 1,189](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C189&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Alterssss/dsh-bili-whale)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中安排 B 站浏览、记录视频与互动足迹，并按场景整理日记、记忆和分享。

> **亮点**：[Q01](#research-q01) 在窗台和足迹上以来源事件聚合视频、精选帧和日记，并用较短投影向模型提供部分记忆。[Q02](#research-q02) 后台按认领和单独回执控制提示重投。

> **主要限制**：[Q03](#research-q03) 设置页和工具共用监听默认值，调度仍读原文件。缺键时显示值和运行分支可能不同；外部失败回执需要回读才能判断是否已发生。持续账号运行不宜直接依赖默认。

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
  - [Q01 · 对多天浏览 B 站并手工整理内容的人，插件如何把来源和摘要接成可回看的记录？](#detail-section-11)
  - [Q02 · 新版如何区分聊后唤起、宿主受理和外部私信，重启后会不会把同一条任务再投？](#detail-section-12)
  - [Q03 · 默认听什么、谁能换账号、公开评论开关及审批能否保证没有意外出站？](#detail-section-13)
  - [Q04 · 什么范围适合目前观察，首次、持续、失败恢复和退出需要谁处理？](#detail-section-14)
  - [Q05 · 怎样用可验证任务记录区分「提示已投」「动作已做」和「公开可见」？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望长期整理 B 站阅读材料的个人可查视频、帧、预约和日记后的来源记录，适合愿意维护专用账号与隔离实例的用户。

人工收藏视频并写笔记的流程更容易控制网络动作和来源，便于偶发使用。频繁浏览的人可对照插件视图是否确实省下了回查工作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 窗台和足迹 | 回查视频、日记与精选帧 | 来源完整性仍需人工核对 |
| 记忆投影 | 向模型提供适合场景的简短上下文 | 过滤已撤回和不适用来源；实际输出待核 |
| 聊后调度 | 在合法窗口给宿主会话投递后续思考 | 受静默条件、频次、占用和未知回执控制 |
| 账号和草稿管理 | 核验登录账号或处理待审回复 | 切号需避免继承旧草稿；HTTP 信任依赖宿主 |
| 公开评论控制 | 在 CLI 与派发阶段拒绝禁用的评论 | 须明确设置关，覆盖该评论路径 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH sessionController、WebServer 与 connection | 是 | 运行后台、接受会话和管理请求 | 宿主功能缺失使对应入口失败或受限 |
| 独立 Node 与专用工作区 | CLI 和计划任务需用 | 运行本机工具脚本并隔离数据 | 桌面可执行文件不能直接当 Node |
| 可核验账号、网络和模型 | 对应在线浏览与总结需要 | 读取视频并形成摘要或提示 | 无账号、服务或预算时应继续离线观察 |
| ffmpeg 和视频素材 | 仅特定视频路径 | 抽帧与图像证据 | 静态资料仍可核查，抽帧和下载范围变化 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 操作者检查隔离配置、明确关外部通道 | 查看实际调度及调用范围；预期外网络暂停 |
| 回读 | 用户核无敏感样本的足迹、视频来源和日期 | 能从摘要回到事件；缺源条目重查 |
| 退出 | 停止该实例调度并核对已排队的会话与记录 | 保留必要日志；原平台已执行动作需另核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 专用存储和工具资源，金额未知 | 核对宿主、账号、最小配置和版本 | 安装及迁移耗时未测 |
| 持续 | 模型、图片与轮询占用，额度未知 | 维护范围并核作用来源 | 上下文字符数难折算到账单 |
| 失败恢复 | 回读、重建缓冲和额外调用的资源未知 | 人工查账户、调度记录和平台状态 | 外部回执未知时无法安全按普通报错重试 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 视频阅读回查 | 足迹有视频、帧与事件字段 | 摘要内容是否可靠、是否省时 |
| 个人记忆 | 场景化短投影和来源过滤 | 模型实际引用和私密内容的全路径边界 |
| 有界任务调度 | 待查回执与稳定请求键 | 长期运行时的漏投、重复率和维护耗时 |

> **思考**：[Q03](#research-q03) 设置页和工具共用监听默认值，调度仍读原文件。缺键时显示值和运行分支可能不同；外部失败回执需要回读才能判断是否已发生。持续账号运行不宜直接依赖默认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在窗台和足迹上以来源事件聚合视频、精选帧和日记，并用较短投影向模型提供部分记忆。[Q02](#research-q02) 后台按认领和单独回执控制提示重投。

[Q02](#research-q02) 条件化认领和宿主受理记录，使晚到回执可回读。落盘对一组常见暂时文件错误退避重试，单文件原子替换仍无法覆盖外部请求的提交点。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 设置页和工具共用监听默认值，调度仍读原文件。缺键时显示值和运行分支可能不同；外部失败回执需要回读才能判断是否已发生。持续账号运行不宜直接依赖默认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 暂留观察。先将公开发言和主动互动明确关掉，用隔离、无敏感样本核来源与调度日志。出现无来源的摘要、意外出站或说不清的发送状态，停止调度并回手工笔记。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主调度、记忆视图和一部分程序硬门。持续浏览效果、实际权限和窄场景收益为未验证判断。状态串联属于设计假设。

- 已检查：作者 README、包清单、源码路径 package.json、lib/index.js、lib/client.js、lib/footprints.js、tools/lib/memory-context.mjs、lib/chat-afterglow.js、lib/scheduler.js、lib/session-delivery.js、tools/lib/life-persistence.mjs、tools/lib/config.mjs、tools/lib/traffic.mjs、tools/commands/comment.mjs、tools/lib/life-runtime.mjs、lib/credentials.js、README.md、lib/social-worker.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖根包、宿主与客户端、调度/回执、足迹与记忆投影、公开评论闸门、账号保存及配置读取。多实例宿主兼容、所有 CLI、实际模型与平台行为未逐一确认。
- 下一步：[Q05](#research-q05) 比较首装与旧配置的真实有效值，并在模拟外部服务捕捉提示受理和发送回执。观察窗口采用无真实账号、无生产出站的测试条件。

**分析版本**

- **仓库**：[Alterssss/dsh-bili-whale](https://github.com/Alterssss/dsh-bili-whale)
- **版本号**：1.1.0（[固定提交 e60852b](https://github.com/Alterssss/dsh-bili-whale/tree/e60852b303630764f3b74f9d36a16e825aeed3c3)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 将宿主受理、外部动作及可见状态串为一个可回读记录，可能减少重复发送和补查步骤。可在模拟外部服务的隔离实例对照验证。

[Q05](#research-q05) 比较首装与旧配置的真实有效值，并在模拟外部服务捕捉提示受理和发送回执。观察窗口采用无真实账号、无生产出站的测试条件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 28 | 4357 | — | — | 51537 |
| .js | source | 25 | 4649 | 4152 | 358 | — |
| .mjs | source | 182 | 18152 | 15889 | 1659 | — |
| .mjs | test | 3 | 346 | 290 | 20 | — |

</details>

**活跃度**

[![Issue 未关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/Alterssss/dsh-bili-whale/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=21&color=737b86&logo=github)](https://github.com/Alterssss/dsh-bili-whale/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)

暂未获取：近30天关闭。

统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：个人用户如何从这套 DSH 后台取得可查来源的 B 站浏览摘要与记忆，并知道调度、账户、外部互动和退出分别处于什么状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对多天浏览 B 站并手工整理内容的人，插件如何把来源和摘要接成可回看的记录？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

可控用例是维护一份个人视频阅读摘要。与浏览后手工收藏和写备注相比，DSH 插件将时间安排、读到的内容、精选帧与事后查看接在同一套个人状态上。合格结果要能从标题或想法回查视频和必要的时间点，并辨认原始记录、模型归纳和私密内容的范围。偶尔搜视频或只保留链接的用户没有明显必要维护这套长期状态。

清单声明根 bundle，补丁插入实际的宿主入口，依赖 sessionController、WebServer、connection，启动运行时调度并提供设置接口。客户端将视图挂在「养鱼」。当前固定版本的足迹 GET 从 life 事件与 shelf 聚合视频、评论、日记、精选帧、预约等，播放器相关帧按 assetId 读取。主要贡献是让使用者不用将所有日记当原始证据翻找，也无需把落盘审计字段全送给模型。记忆渲染只对 pattern 和 understanding 送出较短摘要及定位 ID；演变投影仍会过滤已撤回、删除或不适合场景的来源。上述是展示与上下文机制，不能据 UI 记录数量判断模型理解或回忆正确。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:13-39](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/package.json#L13-L39)

根包的实际宿主、客户端导出及补丁声明。

<details>
<summary>查看原文（27行）</summary>

```text
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "tools",
    "behavior",
    "cordis.patch.yml",
    "README.md",
    "LICENSE",
    "NOTICE.md",
    "LIFE-STATE-CONTRACT.md",
    "vendor",
    "stickers"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:661-682](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L661-L682)

宿主启动后台并在卸载时停止调度。

<details>
<summary>查看原文（22行）</summary>

```text
    // ── 自主生物钟（2026-10-18）：插件自己 tick，到点自己叫醒她（不靠对话框 ✓）────────
    let sched = null
    // 2026-10-21 修（Issue #8-3）：时钟起不来时以前只 console.warn ✗
    //   用户在设置页看不出「它永远不会醒」→ 现在把状态记下来，/deps 带出去 ✓
    try {
      sched = startScheduler(ctx, {
        dshHome: DSH_HOME,
        biliMjs: resolveBiliMjs(),
        cwd: resolveWorkDir(readConfig().home, WORK_DIR),
        sessionId: 'bili-whale',
        log: (m) => { try { console.log(m) } catch(e) { if(e.code!=='ENOENT')diagnose('host-optional-operation',e) } },
      })
      SCHED_STATUS = { ok: true, reason: '定时器已注册（每 60 秒）；实际运行情况见调度诊断 lastTickAt', at: new Date().toISOString() }
    } catch (e) {
      SCHED_STATUS = { ok: false, reason: String(e?.message ?? e).slice(0, 300), at: new Date().toISOString() }
      try { console.warn('[bili-whale] 生物钟启动失败：' + e.message) } catch(e) { if(e.code!=='ENOENT')diagnose('host-optional-operation',e) }
    }

    ctx.effect(() => () => {
      try { sched?.stop() } catch(e) { if(e.code!=='ENOENT')diagnose('host-optional-operation',e) }
      for (const d of disposers) { try { d() } catch(e) { if(e.code!=='ENOENT')diagnose('host-optional-operation',e) } }
    })
```

</details>

**依据 3 · 源码核查**：[lib/client.js:959-978](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/client.js#L959-L978)

Web 客户端实际注册设置区。

<details>
<summary>查看原文（20行）</summary>

```text
    const inject = ["slots"];
    const NS = "bili-whale";
    const NAMES = { nav: "养鱼" };

    function apply(ctx) {
      ctx.effect(
        () =>
          ctx.slots.inject("settings.section", () =>
            ctx.slots.register(
              { name: "settings.section", id: NS, order: 6, label: () => NAMES.nav },
              BiliWhaleSection,
            ),
            "bili-whale: settings section",
          ),
        "bili-whale: settings section",
      );
    }

    exports.apply = apply;
    exports.inject = inject;
```

</details>

**依据 4 · 源码核查**：[lib/index.js:331-354](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L331-L354)

足迹 GET 及受校验的帧解析入口。

<details>
<summary>查看原文（24行）</summary>

```text
    route('prefix', '/dsh-bili/api/footprints', async (req, res) => {
      if (!isTrustedReq(req)) { json(res, 403, { ok: false, error: '不受信任的访问来源' }); return }
      if (req.method !== 'GET') { json(res, 405, { ok: false }); return }
      const u = new URL(req.url, 'http://local')
      const days = Math.min(90, Math.max(1, Number(u.searchParams.get('days') ?? 7) || 7))
      json(res, 200, buildFootprints(lifeStore(readConfig()), { days }))
    })
    route('prefix', '/dsh-bili/api/frames', async (req, res) => {
      if (!isTrustedReq(req)) { json(res, 403, { ok: false, error: '不受信任的访问来源' }); return }
      if (req.method !== 'GET') { json(res, 405, { ok: false }); return }
      let assetId = ''
      try { assetId = decodeURIComponent(new URL(req.url, 'http://local').pathname.split('/').pop() || '') } catch { json(res, 400, { ok: false, error: 'assetId 无效' }); return }
      try {
        const store = lifeStore(readConfig())
        const frame = resolveFrameAsset({ root: store.dir, assetId })
        const ext = path.extname(frame.path).toLowerCase()
        res.statusCode = 200
        res.setHeader('content-type', ext === '.png' ? 'image/png' : ext === '.webp' ? 'image/webp' : ext === '.gif' ? 'image/gif' : 'image/jpeg')
        res.setHeader('cache-control', 'private, max-age=3600')
        res.end(fs.readFileSync(frame.path))
      } catch (e) {
        const bad = /格式|越界/.test(String(e.message))
        json(res, bad ? 400 : 404, { ok: false, error: bad ? 'assetId 无效' : '图片不存在' })
      }
```

</details>

**依据 5 · 源码核查**：[lib/footprints.js:11-39](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/footprints.js#L11-L39)

从固定的事件与窗台聚合回读视图。

<details>
<summary>查看原文（29行）</summary>

```text
export function buildFootprints(life, { days = 7, now = Date.now(), apiPrefix = '/dsh-bili/api' } = {}) {
  const from = now - Math.max(1, Number(days) || 7) * DAY
  const s = typeof life.read === 'function' ? life.read() : {}
  const events = (s.events ?? []).filter(e => e && e.at >= from)
  const view = life.shelf?.readView ? life.shelf.readView({ scene: 'private-reply', at: now }) : { items: [] }
  const history = life.shelf?.history ? life.shelf.history({ scene: 'private-reply', limit: 100 }) : []
  const schedule = createSelfSchedule({ dir: life.dir, now: () => now })
  const links = new Map(schedule.list({ includeDone: true }).map(x => [x.itemId, x]))
  const shelfItems = view.items ?? []
  const frames = shelfItems.filter(e => e.kind === 'frame').map(e => ({
    itemId: e.itemId, assetId: e.data.assetId, bv: e.data.bv, p: e.data.p, timeSec: e.data.timeSec, why: e.data.why, at: e.at,
    thumbUrl: apiPrefix + '/frames/' + e.data.assetId,
  }))
  const appointments = shelfItems.filter(e => e.kind === 'appointment').map(e => ({
    itemId: e.itemId, dueAt: e.data.dueAt, target: e.data.target, note: e.data.note, status: e.data.status,
    frameAssetId: links.get(e.itemId)?.frameAssetId ?? null, at: e.at,
  }))
  const pockets = shelfItems.filter(e => e.kind === 'pocket').map(e => ({ itemId: e.itemId, ...e.data, at: e.at }))
  const haunts = shelfItems.filter(e => e.kind === 'haunt').map(e => ({ itemId: e.itemId, ...e.data, at: e.at }))
  const echoes = shelfItems.filter(e => e.kind === 'echo').map(e => ({ eventId: e.itemId, itemId: e.itemId, at: e.at, rpid: e.data.replyId, reply: e.data.shareText ?? '', text: e.data.shareText ?? '', title: e.data.originalComment ?? '', disposition: e.data.status, ad: false, silenced: e.data.status === 'ignore' }))
  const videos = events.filter(e => e.kind === 'video-read').map(e => ({
    bv: (text(e.target).match(/BV[0-9A-Za-z]{10}/) ?? [])[0] ?? null,
    title: text(e.text).split('\n').find(x => x.trim())?.slice(0, 100) ?? '',
    at: e.at, status: 'read',
  }))
  const comments = events.filter(e => e.kind === 'sent' && e.channel === 'comment').map(e => ({
    text: text(e.text).slice(0, 200), at: e.at, target: e.target ?? null, receipt: e.receipt ?? null,
  }))
  const diaries = events.filter(e => e.kind === 'diary').map(e => ({ at: e.at, scope: e.data?.scope ?? 'public', text: text(e.text).slice(0, 400) }))
```

</details>

**依据 6 · 源码核查**：[tools/lib/memory-context.mjs:59-87](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/memory-context.mjs#L59-L87)

摘要投影和相关来源过滤分别处理。

<details>
<summary>查看原文（29行）</summary>

```text
const excerpt=(value,n)=>{const chars=Array.from(String(value??'').replace(/\s+/g,' ').trim());return chars.length>n?chars.slice(0,n-1).join('')+'…':chars.join('')}
// Prompt-facing projection. The stored memory keeps its audit fields; only the
// pattern/understanding rows sent to the model are dehydrated.
export function renderMemoryForPrompt(m,{links=[],selection=null}={}){
  const base={id:m.id,version:m.version??1,type:m.type,subject:m.subject??'world',text:m.text,scope:m.scope,status:m.status,epistemic:m.epistemic}
  if(m.type==='pattern'||m.type==='understanding')return base
  const row=selection?.find(r=>r.memory.id===m.id)?.view
  return {...base,policy:m.policy,effect:m.effect,
    lifecycle:row?{tier:row.tier,validity:row.validity,temporalKind:row.temporalKind}:undefined,
    observationWindow:m.observationWindow,behaviorLinks:links.length?links:undefined,
    appliesTo:m.appliesTo,doThis:m.doThis,falsifiedBy:m.falsifiedBy,
    alternatives:m.alternatives,authority:m.authority??m.origin,sourceCount:m.sourceIds?.length}
}
function evolutionLine(s,m,scene,at,lookup,excluded){
  const deleted=new Set([...(s.cognition?.deletedIds??[]),...excluded])
  const withdrawn=x=>x?.withdrawn===true||x?.deleted===true||['deleted','revoked','withdrawn'].includes(x?.status)
  const denied=(e)=>withdrawn(e)||withdrawn(e?.data)||deleted.has(e?.id)||
    (publicScene(scene)&&(e?.visibility==='private'||e?.data?.visibility==='private'))
  const allowed=x=>x&&!withdrawn(x)&&applicable(x,scene,at)&&!deleted.has(x.id)&&
    !(x.lifecycle?.recallControl && x.lifecycle.recallControl!=='enabled')&&
    ![...(x.sourceIds??[]),...(x.originEvidenceIds??[])].some(id=>deleted.has(id))&&!['revoked','deleted','withdrawn'].includes(x.status)
  if(!allowed(m)||m.baseId!==m.id||m.baseVersion!==m.version-1)return
  const event=s.events.find(e=>e.kind==='memory-formed'&&e.data?.memory?.id===m.id&&e.data.memory.version===m.baseVersion)??lookup?.(m.id,m.baseVersion)
  const old=event?.data?.memory
  if(!allowed(old)||denied(event)||
    s.events.some(e=>e.kind==='memory-revoked'&&e.target===m.id&&e.at>=(old.at??event.at??0)))return
  const fresh=(m.counterEvidenceIds??[]).filter(id=>!(old.counterEvidenceIds??[]).includes(id))
  const evidence=s.events.find(e=>fresh.includes(e.id)&&!denied(e)&&!(e.originEvidenceIds??[]).some(id=>deleted.has(id))&&
    !['revoked','withdrawn','deleted'].includes(e.status)&&visible(e,scene)&&(!e.scope?.scenes||e.scope.scenes.includes(scene))&&e.text)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版如何区分聊后唤起、宿主受理和外部私信，重启后会不会把同一条任务再投？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

聊后补话沿用 chat.followup；使用者有新消息时旧轮次失效，插件从上一次回复设定 10–18 分钟观察窗口，25 分钟后过期。静默时段、次数、冷却、有效聊天状态、网络和待查的发送状态均限制认领。认领在锁内保存，调度选择 private-main 会话及 private-reply 记忆场景。调度器使用自己的稳定宿主 requestId 来投 prompt，认领记录用于判断这次机会是否还能结案，不能把这两个字段当作同一个存储键。

实际宿主投递先持久化 dispatching，再调用 controller.prompt。即便调用方已不再等待，promise 得到受理仍尝试记录 accepted；入口遇同 ID 已受理不重发，dispatching 或 unconfirmed 需要核查。此处调度指标 delivered 表示宿主队列受理，模型是否补话、平台是否接受私信和对方是否读到仍需各自证据。新版底座对短暂文件占用做有界退避，并用同目录临时文件完成写入；只有写入成功才形成新检查点。它能缩小单文件半写窗口，不能把宿主受理、计划、账本和外部请求变成整体事务。

#### 证据与依据

**依据 1 · 源码核查**：[lib/chat-afterglow.js:46-78](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/chat-afterglow.js#L46-L78)

锁内认领前核对有效对话、开关和观察窗口。

<details>
<summary>查看原文（33行）</summary>

```text
// tick claims one host prompt, not a platform DM. Use the same requestId for delivery-state recovery.
export function createChatAfterglow({life,config,now=Date.now,random=Math.random}){
  const file=path.join(life.dir,'afterglow.json')
  async function transaction(fn){
    let release
    for(let i=0;!release;i++){
      try{release=await acquireProcessLock(file)}catch(e){if(i>=39)throw e;await delay(25)}
    }
    try{
      const s=readState(file),before=JSON.stringify(s),result=fn(s)
      if(JSON.stringify(s)!==before)atomicWriteJson(file,s)
      return result
    }finally{await release()}
  }
  function evaluate(s,env,checking){
    const full=typeof config==='function'?config():config
    const chat=opportunityChatConfig(full?.chat),at=now()
    const mid=String(full?.owner?.mid??'')
    const data=life.read(),{owner,reply}=latestTurn(data.events,mid)
    const disabled=!mid||!chat.followup||full?.life?.enabled===false||full?.life?.paused||data.settings?.paused
    if(disabled){
      if(s.turn?.status==='waiting')s.turn.status='cancelled'
      return {status:'disabled'}
    }
    if(owner&&(s.ownerAt===null||owner.at>s.ownerAt)){
      s.ownerAt=owner.at
      s.turn=null // A late acknowledgment of the old prompt still settles s.pending.
    }
    if(!owner||s.ownerAt!==owner.at)return {status:'idle'}
    if(!s.turn&&reply){
      const jitter=10+Math.min(8,Math.floor(Math.max(0,random())*9))
      const legacy=data.affect?.chatAttempts?.includes('followup:'+owner.at)
      s.turn={ownerAt:owner.at,replyAt:reply.at,dueAt:reply.at+jitter*MIN,expireAt:reply.at+25*MIN,status:legacy?'consumed':'waiting'}
```

</details>

**依据 2 · 源码核查**：[lib/chat-afterglow.js:80-116](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/chat-afterglow.js#L80-L116)

明确静默、预算、过期及不确定回执的处理。

<details>
<summary>查看原文（37行）</summary>

```text
    const t=s.turn
    if(!t)return {status:'idle'}
    const sameClaim=checking&&checking===s.pending?.requestId&&t.ownerAt===s.pending.ownerAt&&t.status==='claimed'
    if(checking&&!sameClaim)return {status:'stale'}
    if(sameClaim&&s.pending.unconfirmed)return {status:'deferred',reason:'unconfirmed'}
    if(!sameClaim&&t.status!=='waiting')return {status:t.status==='claimed'?'consumed':t.status}
    if(at>=t.expireAt){if(!sameClaim)t.status='expired';return {status:'expired'}}
    if(at<t.dueAt)return {status:'waiting',dueAt:t.dueAt,expireAt:t.expireAt}
    const today=s.delivered.filter(t=>day(t)===day(at)).length+followupAttemptsToday(data.affect??{},at)
    const last=s.delivered.at(-1)
    const pendingSend=Object.values(data.pending??{}).some(p=>p.channel==='dm'&&String(p.target)===mid)||
      data.settings?.dmBatches?.some(b=>String(b.owner)===mid&&['sending','unconfirmed'].includes(b.status))||
      data.affect?.pendingInitiative?.status==='uncertain'
    const reason=hour(at)>=23||hour(at)<9?'quiet':today>=chat.dailyMax?'daily-max':
      last!=null&&at-last<45*MIN?'cooldown':env.busy?'busy':env.networkPaused?'network':
      env.unconfirmed||pendingSend||(!sameClaim&&s.pending)?'unconfirmed':null
    if(reason)return {status:'deferred',reason,expireAt:t.expireAt}
    const requestId=sameClaim?checking:'afterglow:'+createHash('sha256').update(JSON.stringify([full.self?.mid,mid,t.ownerAt])).digest('hex')
    if(!sameClaim){
      t.status='claimed'
      s.pending={requestId,ownerAt:t.ownerAt,claimedAt:at}
    }
    return {status:sameClaim?'ready':'claimed',requestId,ownerAt:t.ownerAt,replyAt:t.replyAt,dueAt:t.dueAt,
      expireAt:t.expireAt,elapsedMinutes:Math.round((at-t.replyAt)/MIN),sessionRole:'private-main',memoryScene:'private-reply'}
  }
  function settle(requestId,outcome,acceptedAt){
    return transaction(s=>{
      if(!s.pending||s.pending.requestId!==requestId)return {status:'stale'}
      if(outcome==='unconfirmed'){s.pending.unconfirmed=true;return {status:outcome}}
      if(outcome==='delivered'){
        const at=acceptedAt??now()
        if(!validAt(at)||at<s.pending.claimedAt||at>now())throw Error('无效的宿主受理时间')
        s.delivered=[...s.delivered,at].slice(-4)
      }
      if(s.turn?.ownerAt===s.pending.ownerAt)s.turn.status=outcome
      s.pending=null
      return {status:outcome}
```

</details>

**依据 3 · 源码核查**：[lib/scheduler.js:346-370](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/scheduler.js#L346-L370)

调度占用、两个标识和宿主投递的实际账本逻辑。

<details>
<summary>查看原文（25行）</summary>

```text
  async function afterglowTick(){
    if(stopped)return false
    const cfg=readCfgNow(),life=getLife(cfg),state=life.read()
    const unconfirmed=Object.values(state.pending??{}).some(p=>p.channel==='dm')||
      (state.settings?.dmBatches??[]).some(b=>['sending','unconfirmed'].includes(b.status))
    const env={busy:!!(ownerBusyNow()||wakeRunner.current||promptBusy),unconfirmed,networkPaused:networkPaused()}
    const afterglow=createChatAfterglow({life,config:readCfgNow})
    let claim=null
    const pending=await afterglow.pending()
    if(pending)claim=await afterglow.checkClaim(pending.requestId,env)
    else claim=await afterglow.tick(env)
    if(!claim||!['claimed','ready'].includes(claim.status))return false
    const requestId='bili-whale-afterglow:'+claim.ownerAt
    let sticker=''
    try{sticker=stickerHint()}catch(e){diagnose('sticker-catalog',e)}
    const text=buildAfterglowPrompt({elapsedMinutes:claim.elapsedMinutes,stickerHint:sticker})
    try{
      await deliverPrompt({requestId,text,signal:lifecycle.signal,memoryScene:'private-reply',sessionRole:'private-main',taskKind:'afterglow'})
      await afterglow.markDelivered(claim.requestId,Date.now())
      health.note('afterglow','delivered',{requestId,ownerAt:claim.ownerAt})
      return true
    }catch(error){
      const unconfirmed=isUnconfirmedDelivery(error)||error.code==='PROMPT_BUSY'
      try{await afterglow.markFailed(claim.requestId,{unconfirmed})}catch(e){diagnose('afterglow-settle',e)}
      health.note('afterglow',unconfirmed?'unconfirmed':'failed',{requestId,code:error.code??error.name})
```

</details>

**依据 4 · 源码核查**：[lib/session-delivery.js:99-109](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/session-delivery.js#L99-L109)

按 requestId 避免重发已受理或待核查的提示。

<details>
<summary>查看原文（11行）</summary>

```text
      const requestId=request.requestId??crypto.randomUUID()
      const deliver=async()=>{
        checkAbort(signal)
        const existing=readDeliveries(dshHome).find(r=>r.requestId===requestId)
        if(scopeKey&&existing?.scopeKey&&existing.scopeKey!==scopeKey){
          if(!compatibleScopeKeys.includes(existing.scopeKey))throw Error('任务回执属于另一账号或场景，需核查任务 ID')
          recoveryScopes.set(requestId,existing.scopeKey)
        }
        if(restrictedDraft&&existing&&existing.phase!=='create')throw unconfirmed(requestId)
        if(existing?.status==='accepted')return // Retry an ack, never an already accepted prompt.
        if(existing&&['dispatching','unconfirmed'].includes(existing.status))throw unconfirmed(requestId)
```

</details>

**依据 5 · 源码核查**：[lib/session-delivery.js:176-205](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/session-delivery.js#L176-L205)

先记录 dispatching，再调用宿主并异步收敛为 accepted 或未确认。

<details>
<summary>查看原文（30行）</summary>

```text
        checkAbort(signal)
        const attempt=crypto.randomUUID()
        const channel=requestId.startsWith('bili-whale-wake:')?'wake':requestId.startsWith('bili-whale-self:')?'self':requestId.startsWith('bili-whale-afterglow:')?'afterglow':requestId.includes('-dm-')?'dm':requestId.includes('-listen-')?'comment':requestId.includes('-activity-')?'activity':'other'
        outcome(requestId,{attempt,channel,sessionRole,taskKind,memoryScene,sessionId:state.id,requestedSessionId,createdSessionId:created?.sessionId??null,promptCharacters:content.filter(c=>c.type==='text').reduce((n,c)=>n+c.text.length,0),behaviorSections:chapters.map(c=>c.id),expressionScenes,status:'dispatching',phase:'prompt',startedAt,retained:retainUntilAck||!!restrictedDraft,error:null})
        const raw=Promise.resolve().then(()=>{
          checkAbort(signal)
          if(contextGeneration&&contextGeneration()!==generation)throw Error('记忆权限已变化，停止旧上下文投递')
          const input={...request,requestId,sessionId:state.id,content}
          return restrictedDraft?restrictedDraft(input,signal):controller.prompt(input,signal)
        })
        const tracked=raw.then(handle=>{
          // Admission can arrive after our timeout. Observe its result even if the caller has stopped waiting.
          if(restrictedDraft)Promise.resolve(handle?.result).catch(()=>{})
          try { outcome(requestId,{status:'accepted',error:null}) }
          catch(e) {log('宿主已接受投递，但保存回执失败：'+e.message)}
          return handle
        },e=>{
          try {outcome(requestId,{status:restrictedDraft||signal?.aborted?'unconfirmed':'failed',error:String(e?.message??e).slice(0,300)})}
          catch(writeError){log('保存投递错误失败：'+writeError.message)}
          throw e
        })
        let handle
        try {handle=await bounded(tracked,signal,true,requestId,deadline)}
        catch(e) {
          if(isUnconfirmedDelivery(e)||signal?.aborted){
            const current=readDeliveries(dshHome).find(r=>r.requestId===requestId)
            if(current?.status!=='accepted')outcome(requestId,{status:'unconfirmed',error:String(e.message).slice(0,300)})
            throw unconfirmed(requestId)
          }
          throw e
```

</details>

**依据 6 · 源码核查**：[tools/lib/life-persistence.mjs:7-30](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/life-persistence.mjs#L7-L30)

仅指定暂时性文件错误有限重试。

<details>
<summary>查看原文（24行）</summary>

```text
// Windows 上 rename 可能被安全软件/索引器/并发读者短暂占住（EPERM/EACCES/EBUSY）。
// 这是原子替换的固有抖动，不是数据错误：短暂退避后重试，拿到锁的那个瞬间就能完成。
const RENAME_RETRY_CODES = new Set(['EPERM', 'EACCES', 'EBUSY'])
const RENAME_ATTEMPTS = 8

function sleepSync(ms) {
  Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, ms)
}

function retryFile(operation, { retry = true } = {}) {
  let delay = 20
  for (let attempt = 0; ; attempt += 1) {
    try {
      return operation()
    } catch (error) {
      if (!retry || !RENAME_RETRY_CODES.has(error.code) || attempt >= RENAME_ATTEMPTS - 1) throw error
      sleepSync(delay)
      delay = Math.min(300, delay * 2)
    }
  }
}

export function renameWithRetry(from, to, opts) {
  return retryFile(() => fs.renameSync(from, to), opts)
```

</details>

**依据 7 · 源码核查**：[tools/lib/life-persistence.mjs:54-72](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/life-persistence.mjs#L54-L72)

同目录临时写入、fsync 和替换。

<details>
<summary>查看原文（19行）</summary>

```text
export function atomicWriteJson(file, value, opts) {
  atomicWriteText(file, JSON.stringify(value) + '\n', opts)
}

export function atomicWriteText(file, text, opts) {
  fs.mkdirSync(path.dirname(file), { recursive: true })
  const tmp = file + '.' + id() + '.tmp'
  try {
    const fd = fs.openSync(tmp, 'w', 0o600)
    try {
      fs.writeFileSync(fd, text)
      fs.fsyncSync(fd)
    } finally {
      fs.closeSync(fd)
    }
    renameWithRetry(tmp, file, opts)
  } finally {
    retryFile(() => fs.rmSync(tmp, { force: true }), opts)
  }
```

</details>

#### 缺口

- 未在固定版本真实宿主验证加载、断电和晚到回执。
  **影响**：无法承诺跨所有崩溃点的恰好一次或真实回话符合预期。
  **进一步探讨**：用隔离会话核对认领、prompt 受理和平台回执各自的记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 默认听什么、谁能换账号、公开评论开关及审批能否保证没有意外出站？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

Host 设置默认和 CLI 默认已共用 LISTEN_DEFAULTS，旧版该两处的三项默认冲突有明确变化。但定时调度仍读原始配置。缺字段时私信分支遇未设置会停，评论分支只在显式 false 时提前退出，因此当作息、现有登录与网络条件被满足时，缺字段可能进入评论轮询；不能将设置页合并后的值直接当运行值。流量机制先记录预算和待处理指纹，未知结果保留并阻止同一指纹自动重发；三种间隔当前可配置为零，所以旧研究中最短冷却仍固定的结论已经过时。预算计的是尝试预留，非公开评论计数。

公开评论有实际开关，进入 CLI、reserve 前和调用前重读；但默认值需操作者确认，且只覆盖走该守卫的评论步骤。审核路由 take 草稿再调用发送，失败分支尝试放回，返回错误也不能证明网络未发送。原子凭据保存会先验证登录，与待审草稿账号比较，并复核文件未变化，不能因此推断所有操作都由人批准。HTTP 路由一般调用 DSH 的信任和认证检查；如果 connection 服务存在但没有 requestRejection，源码改用实际回环连接及来源检查的兼容路径。依赖宿主版本不能省略。结论是目前有可核验的部分硬门与本地记录，真实授权范围与当前有效配置仍需读回，才适合打开有外部副作用的通道。

#### 证据与依据

**依据 1 · 源码核查**：[tools/lib/config.mjs:26-35](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/config.mjs#L26-L35)

共用监听默认值及风险预算示例。

<details>
<summary>查看原文（10行）</summary>

```text
// 监听默认值只此一份：插件、CLI、调度器都从这里取（第 8 项）
export const LISTEN_DEFAULTS = Object.freeze({ onlyOwner: false, comment: false, commentIntervalSec: 60, scope: 'both', oncePerPerson: true, allDay: false, dm: true, dmIntervalSec: 60 });

/** 中性默认值：不含任何作者的个人信息，换个人也能跑。 */
export const DEFAULTS = {
  chat: CHAT_DEFAULTS,
  life: LIFE_DEFAULTS,
  sessionRotateDays: 0,
  personaOncePerSession: true,
  risk: { minGapMs: 1500, readHourly: 600, readDaily: 3000, writeHourly: 12, writeDaily: 30, writeGapSec: 120, dmGapSec: 60 },
```

</details>

**依据 2 · 源码核查**：[lib/index.js:119-126](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L119-L126)

设置默认合并复用监听常量。

```text
  quota: { shareDaily: 3 },
  diary: { push: true, enabled: true },   // 2026-10-20：写日记不可关；只留"要不要推送"一个开关
  // ④ 2026-10-18：补上 persona / self（和 tools/lib/config.mjs 对齐 ✓ 否则设置页首次打开是空的 ✗）
  persona: { name: '', ownerTitle: '主人', selfClaim: '我' },
  self: { mid: '', name: '' },
  notify: { type: 'none', url: '', template: 'text', cmd: '' },
  listen: { ...LISTEN_DEFAULTS },
  share: { aiCommentGuard: false, aiThreshold: 30, enabled: true, via: 'dm', minScore: 13, silentAfterDays: 3, },
```

**依据 3 · 源码核查**：[lib/scheduler.js:172-182](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/scheduler.js#L172-L182)

调度读取原始 JSON，而非设置视图。

<details>
<summary>查看原文（11行）</summary>

```text
  const STATE = path.join(dshHome, 'whale-night.json')
  const CFG_FILE_REF = process.env.BILI_WHALE_CONFIG || path.join(dshHome, 'bili-whale.config.json')     // 监听循环每次重读（改配置立刻生效 ✓）
  const CRED_REF = credentialsPath
  const readJson = file => JSON.parse(readTextWithRetry(file))
  const readState = () => { try { return readJson(STATE) } catch(e) { if(e.code==='ENOENT')return null;diagnose('scheduler-state-read',e);throw e } }
  // 2026-10-22：tick() 里拿不到别处闭包的 cfg ✗（实测 ReferenceError: cfg is not defined）
  //   给一个「每次现读」的小函数 —— 顺带好处：设置页一保存，下一次唤醒就用新值 ✓
  const readCfgNow = () => { try { return readJson(CFG_FILE_REF) } catch(e) { if(e.code==='ENOENT')return {};diagnose('scheduler-config-read',e);throw e } }
  let storeKey,storeValue
  const getLife=(cfg)=>{const key=JSON.stringify([cfg.self?.mid,cfg.owner,cfg.life]);if(key!==storeKey){storeValue=lifeStore(cfg,{dshHome});storeKey=key}return storeValue}
  const networkPaused = () => { try { const c=readJson(CRED_REF); return !!trafficGuard().pauseReason(makeHeaders(c)) } catch(e) { diagnose('scheduler-network-paused',e);return true } }
```

</details>

**依据 4 · 源码核查**：[lib/scheduler.js:603-615](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/scheduler.js#L603-L615)

缺私信标志的提前退出分支。

<details>
<summary>查看原文（13行）</summary>

```text
      if (stopped || dmBusy) return
      let cfg
      cfg = readCfgNow()
      const L = cfg.listen ?? {}
      if (!L.dm) {
        // 2026-10-24：关掉私信监听时把退避计数清零 ✓
        //   否则关一会儿再打开，第一次轮询还要按旧 dmFailures 等最多 15 分钟 ✗
        dmFailures = 0; lastDmAt = 0
        return
      }
      if (networkPaused()) return
      // 正常空闲保持配置的基础间隔；只有失败才指数退避。
      if (Date.now() - lastDmAt < pollDelay(L.dmIntervalSec ?? 60, dmFailures)) return
```

</details>

**依据 5 · 源码核查**：[lib/scheduler.js:713-731](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/scheduler.js#L713-L731)

评论仅在显式 false 或其他条件不满足时退出。

<details>
<summary>查看原文（19行）</summary>

```text
    cfg = readCfgNow()
    const L = cfg.listen ?? {}
    if (L.comment === false) {
      // 2026-10-24 修（和私信那个同一类坑）：关掉时把退避计数清零 ✓
      //   否则关一会儿再打开，第一次轮询还要按旧 commentFailures 等最多 15 分钟 ✗
      commentFailures = 0; lastListenAt = 0
      return
    }
    // 下限 60 秒（2026-10-18 测试期曾临时放宽到 2 秒 ✓ 已还原 ✓ —— B站 接口经不起每 2 秒锤 ✗）
    // 2026-10-24 修：窗口判断挪到「消耗间隔」【之前】✓
    //   以前是先 lastListenAt = now 再判断窗口 ✗
    //   → 窗口外白等一轮，窗口一开还得再等一整个退避间隔 ✗
    // 「全天」关掉时：只在她醒着的窗口里听（省 token / 更自然 ✓）
    if (!L.allDay && !inWindow(cfg)) {
      commentFailures = 0; lastListenAt = 0   // 窗口外不算失败 ✓ 也不占间隔 ✓
      return
    }
    if (networkPaused()) return
    const interval = pollDelay(L.commentIntervalSec ?? 60, commentFailures)
```

</details>

**依据 6 · 源码核查**：[tools/lib/traffic.mjs:13-29](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/traffic.mjs#L13-L29)

间隔支持配置覆盖，局部允许零。

<details>
<summary>查看原文（17行）</summary>

```text
export function riskSettings() {
  let cfg = {}
  try { cfg = JSON.parse(readTextWithRetry(configPath)).risk ?? {} } catch(e) { if(e.code!=='ENOENT'){diagnose('traffic-config-read',e);throw new TrafficError('请求保护配置无法读取，已停止网络请求')} }
  const result = { ...RISK_DEFAULTS }
  for (const key of Object.keys(result)) {
    const n = Number(cfg[key])
    // 2026-10-23 改：dmGapSec 允许 0（主人要求「私信冷却不要」✗）
    //   其他预算类仍然是 >0 才生效 ✓（0 会被当成没填 ✓ 防手滑关掉闸门）
    // 2026-10-29 测试期（主人要求）：三个冷却键都允许显式 0
    //   原来是 n>0 才生效 ✗ → 写 0 会被当成"没填"，回落到默认 120 秒
    const GAP_KEYS = new Set(['dmGapSec', 'writeGapSec', 'minGapMs'])
    if (Number.isFinite(n) && (n > 0 || GAP_KEYS.has(key))) result[key] = Math.max(0, Math.floor(n))
  }
  // 2026-10-29 测试期：minGapMs 也允许 0（原先是 Math.max(500, ...)）
  //   正式使用时应改回 Math.max(500, ...)
  result.minGapMs = Math.max(0, Number(result.minGapMs) || 0)
  // 2026-10-29 测试期（主人要求）：writeGapSec 允许 0，不再强制最低 30 秒
```

</details>

**依据 7 · 源码核查**：[tools/lib/traffic.mjs:145-156](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/traffic.mjs#L145-L156)

把已保留发送、未知及计费预留作为状态而非成功数。

<details>
<summary>查看原文（12行）</summary>

```text
      for (const [key, item] of Object.entries(s.operations)) if (item.status !== 'unknown' && item.status !== 'pending' && timestamp - item.at > 86400000) delete s.operations[key]
      if (writing) {
        if (s.operations[id]) throw new TrafficError(`相同操作已提交或结果待核查，禁止重复发送；操作 ID：${id}`)
        if (Object.keys(s.operations).length >= 2000) throw new TrafficError('发送记录已满，请先核查未确认操作')
        const gap = (url.pathname.endsWith('/send_msg') ? cfg.dmGapSec : cfg.writeGapSec) * 1000
        if (a.lastWrite && timestamp - a.lastWrite < gap && !url.pathname.endsWith('/reply/del')) throw Object.assign(new TrafficError('写操作冷却中，请稍后再发送'), { cooldownMs: a.lastWrite + gap - timestamp })
        if ((a.writeHour ?? 0) >= cfg.writeHourly || (a.writeDay ?? 0) >= cfg.writeDaily) throw new TrafficError('已达到本地写操作预算，本次不发送')
      } else if ((a.readHour ?? 0) >= cfg.readHourly || (a.readDay ?? 0) >= cfg.readDaily) throw new TrafficError('已达到本地读取预算，请等待预算窗口恢复')
      const slot = Math.max(timestamp, Number(s.nextAt ?? 0))
      if (slot - timestamp > 30000) throw new TrafficError('请求队列已满，本次停止')
      s.nextAt = slot + cfg.minGapMs
      if (writing) { a.writeHour=(a.writeHour??0)+1; a.writeDay=(a.writeDay??0)+1; a.lastWrite=timestamp; s.operations[id]={at:timestamp,status:'pending',endpoint:url.pathname} }
```

</details>

**依据 8 · 源码核查**：[tools/lib/traffic.mjs:218-230](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/traffic.mjs#L218-L230)

明确拒绝、已确认、未知分别落状态。

<details>
<summary>查看原文（13行）</summary>

```text
        if (manual) { s.manual ??= {}; s.manual[account] = {at:now(),code:Number.isFinite(code)?code:response.status} }
        if (id) {
          if (response.ok && code === 0) s.operations[id].status = 'confirmed'
          else if (payload && Number.isFinite(code) && code !== 0) delete s.operations[id]
          else s.operations[id].status = 'unknown'
        }
        s.last = { at: now(), endpoint: url.pathname, method, http: response.status, code: Number.isFinite(code)?code:null, phase:bodyError?'response-body-error':'complete',...(bodyError?{errorCode:bodyError}:{}),elapsedMs:now()-startedAt,...timing }
      }).catch(() => console.error('[bili-whale] 网络请求已返回，traffic-state 记账失败；请核查，勿重发'))
      return response
    } catch (e) {
      await locked(s => { s.last={at:now(),endpoint:url.pathname,method,phase,elapsedMs:now()-startedAt,...timing,errorCode:String(e.code??e.name??'error').replace(/[^a-zA-Z0-9_-]/g,'').slice(0,60)}; if(s.active?.token===requestToken)delete s.active; if (id) { if (!dispatched) delete s.operations[id]; else if (s.operations[id]) s.operations[id].status='unknown' } })
      if (dispatched && writing) throw new TrafficError(`发送结果不确定，已禁止自动重发。请回读核查；操作 ID：${id}`)
      throw e
```

</details>

**依据 9 · 源码核查**：[tools/commands/comment.mjs:78-86](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/commands/comment.mjs#L78-L86)

CLI 先实际检查公开评论开关。

```text
const args = new Map()
for (let i = 2; i < process.argv.length; i += 1) {
  const a = process.argv[i]
  if (a.startsWith('--')) args.set(a.slice(2), process.argv[i + 1]?.startsWith('--') ? true : process.argv[++i] ?? true)
}
try{assertPublicCommentEnabled()}catch(e){console.error(e.message);process.exit(2)}
if(args.has('draft')){
  try{commentFromDraft(lifeStore(),args,config());AUTO=args.has('auto');SHARE=args.has('share')}
  catch(e){console.error(e.message);process.exit(2)}
```

**依据 10 · 源码核查**：[tools/lib/life-runtime.mjs:7-37](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/life-runtime.mjs#L7-L37)

发送守卫及派发前再查开关，阻断时标为未发。

<details>
<summary>查看原文（31行）</summary>

```text
export function assertPublicCommentEnabled(cfg=config({fresh:true})) {
  if(cfg.life?.publicComment===false){
    const code='PUBLIC_COMMENT_DISABLED'
    throw Object.assign(Error(code+': 已关闭公开评论（life.publicComment=false）'),{code})
  }
}

export async function guardSend(request,{dry=false}={}) {
  const cfg=config({fresh:true})
  const isComment=request.channel==='comment'
  if(isComment)assertPublicCommentEnabled(cfg)
  const store=lifeStore(cfg)
  // Preferences are evaluated inside reserve as well; a concurrent approval
  // must not leave a check-to-send bypass window.
  request.ownerName=String(cfg.owner?.name??'')
  const result=store.check(request)
  if(!result.allow)throw Error(result.reason)
  if(dry)return {store,token:null}
  const token=await store.reserve(request)
  if(isComment){
    const dispatch=store.dispatch
    store.dispatch=async (operationId,invoke)=>{
      let blocked
      try{
        return await dispatch(operationId,()=>{
          try{assertPublicCommentEnabled()}catch(error){blocked=error;throw error}
          return invoke()
        })
      }catch(error){
        if(blocked && error===blocked)await store.settle(operationId,{status:'not-sent',verified:true})
        throw error
```

</details>

**依据 11 · 源码核查**：[lib/index.js:567-589](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L567-L589)

草稿人工批准入口及实际 CLI 派发。

<details>
<summary>查看原文（23行）</summary>

```text
    route('exact', '/dsh-bili/api/pending/approve', async (req, res) => {
      if (!isTrustedReq(req)) { json(res, 403, { ok: false, error: '不受信任的访问来源' }); return }
      if (req.method !== 'POST') { json(res, 405, { ok: false }); return }
      const b = JSON.parse(await readBody(req) || '{}')
      const id = String(b.id ?? '')
      if (!id) { json(res, 400, { ok: false, error: '需要 id' }); return }
      const bili = resolveBiliMjs()
      // 2026-10-21 修（审查 P1-2）：下面回调里用了 cfg.listen，但本作用域【没有 cfg】✗
      //   → ReferenceError，而草稿已被 take 掉 → 静默丢失 ✗
      let cfgNow = {}
      cfgNow = readConfig()
      // ① 从队列取出（取不到 = 已经发过/删过 ✓）
      execNode([bili, 'reply-draft', 'take', id], { timeout: 20000, windowsHide: true }, (err, stdout) => {
        let item = null
        try { item = JSON.parse(String(stdout ?? '')) } catch(e) { if(e.code!=='ENOENT')diagnose('host-optional-operation',e) }
        if (!item) { json(res, 400, { ok: false, error: '队列里没有这条（可能已经发过）' }); return }
        // ② 真发（--auto → 自动报备 ✓；--once-per-person → 判重 ✓）
        const args = ['comment', '--oid', item.oid, '--root', item.root, '--parent', item.parent,
          '--message', item.message, '--auto', ...(cfgNow.listen?.oncePerPerson !== false ? ['--once-per-person'] : []), '--go']
        if (item.bvid) args.push('--bvid', item.bvid)
        execNode([bili, ...args], { timeout: 360000, windowsHide: true }, (e2, out2, err2) => {
          const text = String(out2 ?? '')
          const ok = !e2 && /code=0/.test(text)
```

</details>

**依据 12 · 源码核查**：[lib/index.js:595-608](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L595-L608)

错误时只尝试放回，返回带发送结果和回执。

<details>
<summary>查看原文（14行）</summary>

```text
          // 2026-10-21：发送失败 → 草稿放回队列，别悄悄丢掉 ✗
          if (!ok) {
            try {
              const back = ['reply-draft', 'add', '--oid', item.oid, '--message', item.message]
              if (item.bvid) back.push('--bvid', item.bvid)
              if (item.root) back.push('--root', item.root)
              if (item.parent) back.push('--parent', item.parent)
              if (item.who) back.push('--who', item.who)
              if (item.src) back.push('--src', item.src)
              execNode([bili, ...back], { timeout: 20000, windowsHide: true }, () => {})
              console.error('[pending/approve] 发送失败，草稿已放回队列：' + id)
            } catch (e) { console.error('[pending/approve] 放回草稿也失败：' + e.message) }
          }
          json(res, 200, { ok, rpid, out: text.slice(-600), err: String(err2 ?? '').slice(0, 400) })
```

</details>

**依据 13 · 源码核查**：[lib/credentials.js:48-83](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/credentials.js#L48-L83)

验证登录、同账号限制和临时文件提交顺序。

<details>
<summary>查看原文（36行）</summary>

```text
    const task = tail.then(async () => {
      check()
      const credentials = parseManualCookie(input)
      const oldText = read(file)
      const account = await verify(credentials, { signal })
      check()
      let items, pendingText
      try {
        pendingText = read(pending)
        items = pendingText === null ? [] : JSON.parse(pendingText).items
        if (!Array.isArray(items)) throw Error()
      } catch { throw new AuthError('无法读取待审草稿，未替换登录态；请先检查待审队列。') }
      if (items.length) {
        let oldAccount
        try { if (oldText) oldAccount = await verify(parseManualCookie(JSON.parse(oldText)), { signal }) }
        catch { /* An unverified identity is not permission to transfer old drafts. */ }
        if (!oldAccount || oldAccount.mid !== account.mid)
          throw new AuthError('仍有待审草稿，不能切换账号；请先用原账号处理或拒绝草稿，再重新登录。')
      }
      check()
      if (signal?.aborted) throw new AuthError('登录已取消，未保存。')
      if (read(file) !== oldText) throw new AuthError('登录态已在别处变化，请重新扫码。')
      if (read(pending) !== pendingText) throw new AuthError('待审草稿已变化，未替换登录态；请处理后重试。')
      const temp = `${file}.${randomUUID()}.tmp`
      try {
        if (fs.existsSync(file) && fs.lstatSync(file).isSymbolicLink()) throw Error()
        fs.mkdirSync(path.dirname(file), { recursive: true })
        const fd = fs.openSync(temp, 'wx', 0o600)
        try {
          // Restrict the empty file before it ever contains credentials.
          protect(temp)
          check()
          fs.writeFileSync(fd, JSON.stringify(credentials, null, 2) + '\n')
          fs.fsyncSync(fd)
        } finally { fs.closeSync(fd) }
        renameWithRetry(temp, file)
```

</details>

**依据 14 · 源码核查**：[lib/index.js:213-257](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L213-L257)

宿主鉴权与回环兼容分别处理。

<details>
<summary>查看原文（45行）</summary>

```text
    // 没有宿主鉴权接口时，Host 只能说明访问目标，还需确认实际连接和浏览器来源。
    function localConnectionRequest(req) {
      const host = req.headers?.host
      if (!isLoopbackReq(req) || !/^(?:localhost|127\.0\.0\.1|\[::1\])(?::\d+)?$/i.test(host)) return false
      const peer = req.socket?.remoteAddress?.replace(/^::ffff:/i, '')
      if (peer !== '::1' && !(isIP(peer ?? '') === 4 && peer.startsWith('127.'))) return false
      if (req.headers['sec-fetch-site'] === 'cross-site') return false
      const origin = req.headers.origin
      if (origin === undefined) return true
      return origin === new URL((req.socket.encrypted ? 'https://' : 'http://') + host).origin
    }

    // P1-1（Kimi 评审 #8）：这条路以前是 fail-open —— connection 缺失/抛错就**放行** ✗
    // 安全组件的默认值必须是"关"：栅栏不可用 → 拒绝（写操作尤其），只对静态页面留一条活路。
    function rejected(req, res, { strict = true } = {}) {
      if (isTrustedReq(req) === false) {
        json(res, 403, { ok: false, error: '不受信任的访问来源' })
        return true
      }
      try {
        const conn = ctx.get('connection') || ctx.connection
        if (conn && typeof conn.requestRejection !== 'function') {
          if (!localConnectionRequest(req)) {
            json(res, 403, { ok: false, error: '当前宿主仅允许回环访问' })
            return true
          }
          diagnose('connection.requestRejection 缺失，启用回环兼容模式', { code: 'DSH_LOOPBACK_FALLBACK' })
          return false
        }
        if (!conn) {
          if (!rejected.warned) {
            rejected.warned = true
            console.warn('[bili-whale] 信任栅栏不可用：connection 服务缺失 → 按 fail-closed 处理')
          }
          if (strict) { json(res, 503, { ok: false, error: '信任栅栏不可用，拒绝访问（fail-closed）' }); return true }
          return false
        }
        const code = conn.requestRejection(req)
        if (code === undefined || code === null || code === false) return false
        res.statusCode = typeof code === 'number' ? code : 403
        res.end()
        return true
      } catch (e) {
        if (strict) { json(res, 503, { ok: false, error: '信任栅栏异常，拒绝访问（fail-closed）' }); return true }
        return false
```

</details>

#### 缺口

- 未对照各宿主版本中的实际请求权限和新装配置。
  **影响**：不能仅凭配置页面断言当前运行中没有轮询或写请求。
  **进一步探讨**：在无真实凭据的测试环境，用新装、旧局部和显式配置分别记录有效开关和尝试出站的类型。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么范围适合目前观察，首次、持续、失败恢复和退出需要谁处理？

**研究主题**：效果与总成本、缺陷与关键质疑、采用判断

#### 完整回答

面向愿维护隔离实例与专用账号的个人开发用户。目前适合先观察在导入无敏感样本后能否回查一页足迹、一个视频来源和一个日记判断。主动分享与独立动态工作路径仍需对照账号、时间及来源，例如动态工作者要求近 24 小时内未消费的视频事件并检查额度，但这个资格检查不保证生成内容成立或外部发出成功。模型私密上下文、B站读写与本机状态是不同暴露面。对于日记是否贴合来源、长期维护负担是否值得，没有固定宿主与同任务人工对照。

首次由操作者核对宿主版本与 Node、专用目录、账号和按需的视频工具。持续核对定时调用、模型与图片资源、状态持久化等；本轮未测现金费用、人工时间或平台拒绝频率。建议先保持外部发言和主动会话关闭并用无敏感数据回读足迹。如果看到了未计划的网络任务、摘要缺源、记忆跨场景或者回执成因无法区分，停止实例调度，保留核查记录，回人工收藏与笔记。卸载释放调度器和路由，已经投给宿主或平台的动作须另行核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:78-98](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L78-L98)

桌面主程序与独立 Node、专用工作目录的区别。

<details>
<summary>查看原文（21行）</summary>

```text
// 2026-10-19：真 node 路径（Electron 的 process.execPath 是 Harness.exe ✗ 跑不了 node 脚本）
const NODE_EXE = (() => {
  const dshHome = DSH_HOME
  try {
    return resolveNodeRuntime(dshHome)
  } catch (e) {
    // 不静默回退：process.execPath 在桌面端是 Electron 主程序，跑不了脚本。
    // 这里只记录，具体失败由各调用点按自身语义报出（设置页体检会显示原因）。
    globalThis.__biliWhaleNodeError = String(e?.message ?? e)
    return null
  }
})()

const HERE = path.dirname(fileURLToPath(import.meta.url))
const CFG_FILE = configPath
const CRED_FILE = credentialsPath
// 2026-10-21 修 Issue #6：她的会话工作目录必须是**专用小目录**，不能用用户主目录 ✗
//   原因：DSH 的 Windows 沙箱会把会话 cwd 当"工作区"，主目录当工作区会让权限/完整性标签
//   影响到主目录下的其它程序（实测有人 DSH / VS Code 起不来）✗
//   放在 ~/.dsh/whale-work 里，范围最小，也不会碰任何别的东西 ✓
const WORK_DIR = path.join(DSH_HOME, 'whale-work')
```

</details>

**依据 2 · 作者声明**：[README.md:118-128](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/README.md#L118-L128)

作者的设置流程及可选监听。

<details>
<summary>查看原文（11行）</summary>

```text

## 第一次配置

1. **扫码登录**：设置页「角色与账号」→ 扫码，登录你要养的那个号
2. **填主人**：填你的 B 站 UID 与昵称（她只认这个号是你的）
3. **填口味**：`明日方舟`、`猫咪`、`Live2D/模型`… 加上你不想看的词
4. **定作息**：一个或多个时间窗（例如 `04:06–04:09`），每窗醒来次数
5. **选分享出口**：私信 or 公开评论 @ 你
6. **开监听**（可选）：评论回复、你的私信
7. **跑一次手工验证**：`node tools/bili.mjs night plan` 看今晚会不会醒

```

</details>

**依据 3 · 源码核查**：[lib/social-worker.js:57-87](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/social-worker.js#L57-L87)

动态选择的来源新鲜度、配额和暂停重放条件。

<details>
<summary>查看原文（31行）</summary>

```text
    const work=()=>withOperationSignal(controller.signal,async()=>{
      check()
      job=await life.tx(s=>{
        const jobs=s.settings.socialJobs??=[]
        // A persisted unfinished task may have reached the network: never auto-replay it.
        for(const j of jobs.filter(j=>['generating','sending','unconfirmed'].includes(j.status))){
          const pending=j.draftId&&Object.values(s.pending).some(p=>p.draftId===j.draftId),sent=j.draftId&&s.drafts.find(d=>d.id===j.draftId)?.status==='sent'
          j.status=sent?'sent':pending?'unconfirmed':'interrupted'
          if(j.kind==='notice'){const q=s.settings.shareReplyInbox?.find(q=>q.id===j.trigger);if(q)q.status=sent?'notified':pending?'unconfirmed':'failed'}
        }
        if(jobs.some(j=>j.status==='unconfirmed'))return null
        const notices=(s.settings.shareReplyInbox??[]).filter(x=>x.status==='queued'&&now()-x.at<86400000)
        let kind,source,trigger
        if(c.shareReply&&!s.affect?.initiativeBlocked&&notices.length&&jobs.filter(j=>j.kind==='notice'&&dayKey(j.at)===dayKey(now())).length<3){kind='notice';source=notices[0];trigger=source.id}
        else if(c.dynamic&&c.dynamicDailyMax>0&&typeof complete==='function'&&(!complete.available||complete.available())){
          // 2026-11-29（P1-B）：自主动态不再绑「唤醒来 2 小时内」。只要有 24 小时内、
          // 还没被用过的 video-read 就能进触发判定；每日上限照旧。
          const usedToday=jobs.filter(j=>j.kind==='dynamic'&&dayKey(j.at)===dayKey(now())).length
          if(usedToday>=c.dynamicDailyMax)return null
          const consumedSources=new Set(jobs.map(j=>j.source?.id).filter(Boolean))
          source=s.events.findLast(e=>e.kind==='video-read'&&(e.origin==='tool'||e.origin==='video')&&e.text?.trim()&&e.at>=now()-24*3600000&&!consumedSources.has(e.id))
          if(!source)return null
          // 概率按「这条素材」抽一次：同一条不会因为每分钟 tick 重抽而抖动。
          const key='dynamic:'+source.id
          if(jobs.some(j=>j.trigger===key))return null
          if(parseInt(hash(key).slice(0,8),16)/0x100000000>=c.dynamicChance)return null
          kind='dynamic';trigger=key
        }
        if(!kind)return null
        const j={id:crypto.randomUUID(),kind,trigger,source,at:now(),status:'generating',ownerAt:s.affect?.lastOwnerAt??0}
        jobs.push(j);s.settings.socialJobs=jobs.filter(x=>now()-x.at<7*86400000||['generating','sending','unconfirmed'].includes(x.status));return j
```

</details>

**依据 4 · 源码核查**：[lib/index.js:679-682](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/index.js#L679-L682)

卸载停止调度并移除注册路由。

```text
    ctx.effect(() => () => {
      try { sched?.stop() } catch(e) { if(e.code!=='ENOENT')diagnose('host-optional-operation',e) }
      for (const d of disposers) { try { d() } catch(e) { if(e.code!=='ENOENT')diagnose('host-optional-operation',e) } }
    })
```

**依据 5 · 源码核查**：[lib/footprints.js:31-45](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/footprints.js#L31-L45)

先使用可核对的足迹摘要检查来源。

<details>
<summary>查看原文（15行）</summary>

```text
  const videos = events.filter(e => e.kind === 'video-read').map(e => ({
    bv: (text(e.target).match(/BV[0-9A-Za-z]{10}/) ?? [])[0] ?? null,
    title: text(e.text).split('\n').find(x => x.trim())?.slice(0, 100) ?? '',
    at: e.at, status: 'read',
  }))
  const comments = events.filter(e => e.kind === 'sent' && e.channel === 'comment').map(e => ({
    text: text(e.text).slice(0, 200), at: e.at, target: e.target ?? null, receipt: e.receipt ?? null,
  }))
  const diaries = events.filter(e => e.kind === 'diary').map(e => ({ at: e.at, scope: e.data?.scope ?? 'public', text: text(e.text).slice(0, 400) }))
  return {
    ok: true, generatedAt: now,
    range: { days: Math.max(1, Number(days) || 7), from, to: now, day: bjDay(now) },
    shelf: { frames, appointments, pockets, haunts },
    videos, comments, diaries, echoes,
    counts: { frames: frames.length, appointments: appointments.length, videos: videos.length, comments: comments.length, diaries: diaries.length, echoes: echoes.length, history: history.length },
```

</details>

#### 缺口

- 没有固定宿主的实际资源账单和用户使用记录。
  **影响**：不能据作者描述宣称节时或持续陪伴价值。
  **进一步探讨**：同一视频集用人工收藏摘要与插件足迹作盲检，分别记录错误、补查时间与资源开销。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样用可验证任务记录区分「提示已投」「动作已做」和「公开可见」？

**研究主题**：新假设与验证、采用判断

#### 完整回答

建议验证一条更小的状态查阅链：将没有实质外部动作的提示受理，与有本地写入或平台响应的动作状态分开，另外保留来源和用户可检查的终态。当前已有宿主 requestId 和单独的 traffic 操作账本，足迹可展示事件 receipt；方案是让使用者能在同一视图沿无敏感摘要追踪这两者，未确认的状态继续可见，不自动转成已发布。若目标只是私人摘要，公开可见无需出现。

在隔离、无真实出站的测试实例使用模拟接收端，把宿主回执迟到、平台返回明确拒绝、平台确认但本地保存失败和回读仍不可见作为独立样本。逐项比较既有分散记录与串联视图，看人工补查次数、错误重投和无证据结案能否下降。如果仍频繁把受理显示成发布，或者为了串联必须额外保存私密正文，假设失败并保留现状。这个方向尚未执行。

#### 证据与依据

**依据 1 · 源码核查**：[lib/session-delivery.js:176-205](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/session-delivery.js#L176-L205)

宿主受理和等待未确认单独保留。

<details>
<summary>查看原文（30行）</summary>

```text
        checkAbort(signal)
        const attempt=crypto.randomUUID()
        const channel=requestId.startsWith('bili-whale-wake:')?'wake':requestId.startsWith('bili-whale-self:')?'self':requestId.startsWith('bili-whale-afterglow:')?'afterglow':requestId.includes('-dm-')?'dm':requestId.includes('-listen-')?'comment':requestId.includes('-activity-')?'activity':'other'
        outcome(requestId,{attempt,channel,sessionRole,taskKind,memoryScene,sessionId:state.id,requestedSessionId,createdSessionId:created?.sessionId??null,promptCharacters:content.filter(c=>c.type==='text').reduce((n,c)=>n+c.text.length,0),behaviorSections:chapters.map(c=>c.id),expressionScenes,status:'dispatching',phase:'prompt',startedAt,retained:retainUntilAck||!!restrictedDraft,error:null})
        const raw=Promise.resolve().then(()=>{
          checkAbort(signal)
          if(contextGeneration&&contextGeneration()!==generation)throw Error('记忆权限已变化，停止旧上下文投递')
          const input={...request,requestId,sessionId:state.id,content}
          return restrictedDraft?restrictedDraft(input,signal):controller.prompt(input,signal)
        })
        const tracked=raw.then(handle=>{
          // Admission can arrive after our timeout. Observe its result even if the caller has stopped waiting.
          if(restrictedDraft)Promise.resolve(handle?.result).catch(()=>{})
          try { outcome(requestId,{status:'accepted',error:null}) }
          catch(e) {log('宿主已接受投递，但保存回执失败：'+e.message)}
          return handle
        },e=>{
          try {outcome(requestId,{status:restrictedDraft||signal?.aborted?'unconfirmed':'failed',error:String(e?.message??e).slice(0,300)})}
          catch(writeError){log('保存投递错误失败：'+writeError.message)}
          throw e
        })
        let handle
        try {handle=await bounded(tracked,signal,true,requestId,deadline)}
        catch(e) {
          if(isUnconfirmedDelivery(e)||signal?.aborted){
            const current=readDeliveries(dshHome).find(r=>r.requestId===requestId)
            if(current?.status!=='accepted')outcome(requestId,{status:'unconfirmed',error:String(e.message).slice(0,300)})
            throw unconfirmed(requestId)
          }
          throw e
```

</details>

**依据 2 · 源码核查**：[tools/lib/traffic.mjs:218-229](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/tools/lib/traffic.mjs#L218-L229)

外部请求记录另一套确认信号，落盘失败不说明没有发送。

<details>
<summary>查看原文（12行）</summary>

```text
        if (manual) { s.manual ??= {}; s.manual[account] = {at:now(),code:Number.isFinite(code)?code:response.status} }
        if (id) {
          if (response.ok && code === 0) s.operations[id].status = 'confirmed'
          else if (payload && Number.isFinite(code) && code !== 0) delete s.operations[id]
          else s.operations[id].status = 'unknown'
        }
        s.last = { at: now(), endpoint: url.pathname, method, http: response.status, code: Number.isFinite(code)?code:null, phase:bodyError?'response-body-error':'complete',...(bodyError?{errorCode:bodyError}:{}),elapsedMs:now()-startedAt,...timing }
      }).catch(() => console.error('[bili-whale] 网络请求已返回，traffic-state 记账失败；请核查，勿重发'))
      return response
    } catch (e) {
      await locked(s => { s.last={at:now(),endpoint:url.pathname,method,phase,elapsedMs:now()-startedAt,...timing,errorCode:String(e.code??e.name??'error').replace(/[^a-zA-Z0-9_-]/g,'').slice(0,60)}; if(s.active?.token===requestToken)delete s.active; if (id) { if (!dispatched) delete s.operations[id]; else if (s.operations[id]) s.operations[id].status='unknown' } })
      if (dispatched && writing) throw new TrafficError(`发送结果不确定，已禁止自动重发。请回读核查；操作 ID：${id}`)
```

</details>

**依据 3 · 源码核查**：[lib/footprints.js:35-45](https://github.com/Alterssss/dsh-bili-whale/blob/e60852b303630764f3b74f9d36a16e825aeed3c3/lib/footprints.js#L35-L45)

读者视图已使用本地事件及回执字段，有可改进的查阅切入点。

<details>
<summary>查看原文（11行）</summary>

```text
  }))
  const comments = events.filter(e => e.kind === 'sent' && e.channel === 'comment').map(e => ({
    text: text(e.text).slice(0, 200), at: e.at, target: e.target ?? null, receipt: e.receipt ?? null,
  }))
  const diaries = events.filter(e => e.kind === 'diary').map(e => ({ at: e.at, scope: e.data?.scope ?? 'public', text: text(e.text).slice(0, 400) }))
  return {
    ok: true, generatedAt: now,
    range: { days: Math.max(1, Number(days) || 7), from, to: now, day: bjDay(now) },
    shelf: { frames, appointments, pockets, haunts },
    videos, comments, diaries, echoes,
    counts: { frames: frames.length, appointments: appointments.length, videos: videos.length, comments: comments.length, diaries: diaries.length, echoes: echoes.length, history: history.length },
```

</details>

#### 缺口

- 未构建或量化串联视图。
  **影响**：改善只是假设，不能计入已实现贡献和采用效果。
  **进一步探讨**：用预设的四种失败类型比较结案误差、回读步骤与数据留存。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
