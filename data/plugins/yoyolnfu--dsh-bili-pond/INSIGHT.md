# B 站鱼塘

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5776543](https://github.com/YOYOLnFu/dsh-bili-pond/tree/57765435e33a8697c7f3b3b9f317c6146cd05faa)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YOYOLnFu/dsh-bili-pond) [![npm 30d 3,168](https://img.shields.io/static/v1?label=npm+30d&message=3%2C168&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-pond) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-pond)
<!-- END META -->

> **功能**：DSH Host 将视频检索与字幕能力注册成模型工具，Web 另挂载设置和状态。

> **亮点**：每次维护资料清单时，可先从视频候选提取标识，再由字幕工具获取对应文本。[Q01](#research-q01)

> **主要限制**：字幕工具的描述明确区分有字幕、可选转写、跳过。[Q02](#research-q02)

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
  - [Q01 · 文字候选和原字幕在 DSH 中怎样逐步相连？](#detail-section-11)
  - [Q02 · 没有字幕或可用的本地转写时，哪些能力仍有证据？](#detail-section-12)
  - [Q03 · 值不值得代替手工看字幕？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者定期复习自有或获准视频清单，以字幕定位值得看的片段。

用视频页面逐条查看标题、字幕及其来源，保留人工抽看。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 查询候选和字幕 | 实际访问需授权 |
| 界面 | 配置及状态 | 相应 DSH 客户端 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 将视频检索与字幕能力注册成模型工具，Web 另挂载设置和状态。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 用视频页面逐条查看标题、字幕及其来源，保留人工抽看。 | 确认原状态 |
| 检查代表路径 | 重复维护授权视频清单的人可先用离线样本核对字幕回执。 | 候选标识和字幕两项调用分开。 |
| 对照和恢复 | 以自有合成视频回执对照原文，计时并复核无字幕跳过。 | 无法事先承诺节约时间或自动筛选可靠。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 Host 和自有视频样本 | 记录字幕或缺失 | 未知准备时间 |
| 持续 | 可选转写模型与机器资源 | 核出处与缺失率 | 模型资源未测 |
| 恢复 | 人工观看或跳过 | 保留原判断依据 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 每次维护资料清单时，可先从视频候选提取标识，再由字幕工具获取对应文本。 | 无法事先承诺节约时间或自动筛选可靠。 |
| 假设目标 | 未验证假设：标准化标识和原字幕回执能减少筛选耗时。 | 缺少检索和人工抽样一致性、转写开销的记录。 |

> **思考**：字幕工具的描述明确区分有字幕、可选转写、跳过。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：每次维护资料清单时，可先从视频候选提取标识，再由字幕工具获取对应文本。[Q01](#research-q01)

字幕缺失的示意分支。 字幕工具的描述明确区分有字幕、可选转写、跳过。

<a id="detail-section-5"></a>

### 1.4 主要限制

字幕工具的描述明确区分有字幕、可选转写、跳过。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

重复维护授权视频清单的人可先用离线样本核对字幕回执。相比逐条打开视频，回执能集中显示标识和原字幕。缺字幕或来源不清时跳过并回人工。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码的只读视频筛选链，未执行平台请求、账户操作、评论或消息。
- 下一步：以自有合成视频回执对照原文，计时并复核无字幕跳过。

**分析版本**

- **仓库**：[YOYOLnFu/dsh-bili-pond](https://github.com/YOYOLnFu/dsh-bili-pond)
- **版本号**：1.3.14（[固定提交 5776543](https://github.com/YOYOLnFu/dsh-bili-pond/tree/57765435e33a8697c7f3b3b9f317c6146cd05faa)）
- **版本日期**：2026-10-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：标准化标识和原字幕回执能减少筛选耗时。[Q03](#research-q03)

以自有合成视频回执对照原文，计时并复核无字幕跳过。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 1468 | — | — | 27047 |
| .js | source | 2 | 6637 | 5105 | 1358 | — |
| .mjs | source | 27 | 3587 | 2754 | 587 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/YOYOLnFu/dsh-bili-pond/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/YOYOLnFu/dsh-bili-pond/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/YOYOLnFu/dsh-bili-pond/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：重复筛视频时是否能按字幕原文做选择，并确定当字幕缺失时的退路？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 文字候选和原字幕在 DSH 中怎样逐步相连？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

每次维护资料清单时，可先从视频候选提取标识，再由字幕工具获取对应文本。过去的办法是逐条打开视频页面看文字；可验结果是输出清单每条有对应标识，判断中能对照原字幕，缺字幕样本被标记或跳过。设置和 Web 面板提供状态入口。本轮只核只读链。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:15-18](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/cordis.patch.yml#L15-L18)

补丁实际挂载 bili-pond。

```text
- insert:
    - id: bili-pond
      name: dsh-bili-pond
      config:
```

**依据 2 · 源码核查**：[index.js:839-843](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L839-L843)

DSH Host 模型工具注册。

```text
  const tool = (spec) => ctx.tools.register(defineTool({
    ...spec,
    output: textOutput,
    async execute(args, exec) { return safe(await spec.execute(args, exec)) },
  }))
```

**依据 3 · 源码核查**：[index.js:3750-3761](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L3750-L3761)

Web 路由与 MCP 子进程清理。

<details>
<summary>查看原文（12行）</summary>

```text
    ctx.effect(() => ctx.webServer.register({
      kind: 'prefix',
      path: '/api/bili-pond',
      handler: async (req, res) => {
        try { await handle(req, res, new URL(req.url, 'http://127.0.0.1')) } catch (e) {
          sendJson(res, 500, { ok: false, error: e?.message ?? String(e) })
        }
      },
    }), 'bili-pond: /api/bili-pond 路由')
  } catch (e) { log(`HTTP 路由没挂上：${e?.message ?? e}`) }

  ctx.effect(() => () => { try { mcp?.stop() } catch { /* 收摊 */ } }, 'bili-pond: 收 MCP 子进程')
```

</details>

**依据 4 · 源码核查**：[client.js:2851-2870](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/client.js#L2851-L2870)

设置、侧栏和主面板挂载。

<details>
<summary>查看原文（20行）</summary>

```text
        slots.inject('settings.section', () => slots.register(
          { name: 'settings.section', id: 'bili-pond', order: 30, label: 'B站鱼塘' },
          () => h(Panel, { layout: 'summary' }),
        ))

        /* ⭐ 2026-10-23 整页入口：只保留左上侧栏图标（id 与 main key 相同） */
        openPond = (id) => {
          try {
            const layout = ctx.get('layout')
            if (layout && typeof layout.selectPanel === 'function') layout.selectPanel(id)
          } catch (e) { /* 拿不到 layout 就只留图标入口，不影响页面本身 */ }
        }
        slots.inject('sidebar.panellist', () => slots.register(
          { name: 'sidebar.panellist', id: POND_ID, order: 5, label: 'B站鱼塘' },
          () => h(PondIcon),
        ))
        slots.inject('main', () => slots.register(
          { name: 'main', key: POND_ID },
          () => h(PondPage),
        ))
```

</details>

**依据 5 · 源码核查**：[index.js:858-882](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L858-L882)

候选标识和字幕两项调用分开。

<details>
<summary>查看原文（25行）</summary>

```text
  tool({
    name: 'bili_search',
    description: '搜 B站 视频（可排序）。返回标题 / BV号 / 播放量 / UP / 时长 等。\n'
      + '⚠️ 刷一轮的用法：搜近 7 天的、按播放或最新都行，然后**读字幕原文**再判断（别看摘要下结论）。',
    parameters: {
      keyword: { type: 'string', description: '搜索关键词' },
      num: { type: 'number', description: '返回几条（默认 10，最大 50）' },
      order: { type: 'string', description: 'totalrank=综合（默认）/ click=播放 / pubdate=最新 / dm=弹幕' },
    },
    async execute(args) {
      return call('bili_search', {
        keyword: String(args.keyword ?? ''),
        num: Math.max(1, Math.min(Number(args.num) || 10, 50)),
        order: String(args.order || 'totalrank'),
      })
    },
  })

  tool({
    name: 'bili_subtitle',
    description: '取一个视频的字幕（AI 字幕）全文。**判断内容就靠它** —— 没有字幕时，'
      + '若设置里开了「本地转写」再想别的办法，否则直接跳过这条。',
    parameters: { bvid: { type: 'string', description: 'BV号' } },
    async execute(args) { return call('bili_subtitle', { bvid: String(args.bvid ?? '') }) },
  })
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 没有字幕或可用的本地转写时，哪些能力仍有证据？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

字幕工具的描述明确区分有字幕、可选转写、跳过。安装转写需要本机 Python 环境和模型准备，按日记账是软限制。模型与 Web 路由是独立条件；项目还有对账户和平台状态的写路径，不在文字核查范围，需要独立授权。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:876-882](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L876-L882)

字幕缺失的示意分支。

```text
  tool({
    name: 'bili_subtitle',
    description: '取一个视频的字幕（AI 字幕）全文。**判断内容就靠它** —— 没有字幕时，'
      + '若设置里开了「本地转写」再想别的办法，否则直接跳过这条。',
    parameters: { bvid: { type: 'string', description: 'BV号' } },
    async execute(args) { return call('bili_subtitle', { bvid: String(args.bvid ?? '') }) },
  })
```

**依据 2 · 源码核查**：[index.js:3071-3084](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L3071-L3084)

后台建立独立转写依赖环境。

<details>
<summary>查看原文（14行）</summary>

```text
    if (installingAsr) return { ok: true, busy: true, log: asrLogFile, hint: '正在装转写依赖，别重复起' }
    installingAsr = true
    appendAsr(`\n=== ${new Date().toISOString()} 开始装"本地转写"依赖 ===\n`)
    ;(async () => {
      try {
        const mirror = process.env.BILI_DUTY_PIP_MIRROR || 'https://pypi.tuna.tsinghua.edu.cn/simple'
        const hf = process.env.BILI_DUTY_HF_ENDPOINT || 'https://hf-mirror.com'
        const py = asrPython()
        const uvCmd = await resolveUv()
        if (!existsSync(py)) {
          // --seed：把 pip 也装进去（uv 默认不给）—— 不然出现问题时连 pip 都没有，没法补救 ✗
          if (uvCmd) await spawnTo(uvCmd, ['venv', '--seed', asrDir], { sink: appendAsr })
          else await spawnTo(String(cfg.pythonPath || 'python'), ['-m', 'venv', asrDir], { sink: appendAsr })
        }
```

</details>

**依据 3 · 源码核查**：[index.js:3203-3208](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L3203-L3208)

软计数说明。

```text
  /* ⭐ 转写计数（2026-10-20 熔断用）：按天记今天已经转写了几条。
   *    模型在那一轮里自己调 asr.py，宿主拦不到每一次 —— 所以这里是**软熔断**：
   *    提示词里告诉它今天还剩几次，跑完一轮再按报告里的实际转写记录校准。
   *    真要硬拦就得包 MCP 层，成本高收益低（模型基本会照做）。
   */
  const asrCountFile = join(stateDir, 'asr-count.json')
```

**依据 4 · 源码核查**：[index.js:3750-3761](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L3750-L3761)

Web 和子进程生命周期。

<details>
<summary>查看原文（12行）</summary>

```text
    ctx.effect(() => ctx.webServer.register({
      kind: 'prefix',
      path: '/api/bili-pond',
      handler: async (req, res) => {
        try { await handle(req, res, new URL(req.url, 'http://127.0.0.1')) } catch (e) {
          sendJson(res, 500, { ok: false, error: e?.message ?? String(e) })
        }
      },
    }), 'bili-pond: /api/bili-pond 路由')
  } catch (e) { log(`HTTP 路由没挂上：${e?.message ?? e}`) }

  ctx.effect(() => () => { try { mcp?.stop() } catch { /* 收摊 */ } }, 'bili-pond: 收 MCP 子进程')
```

</details>

#### 缺口

- 字幕可得比例与转写资源需求未在真实环境测。
  **影响**：标题完整不能证明字幕可用，且转写成本可能变化。
  **进一步探讨**：先用本地已授权的带字幕、无字幕样本复查回执。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 值不值得代替手工看字幕？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：标准化标识和原字幕回执能减少筛选耗时。首次核 DSH、插件与合成样本；持续复核字幕质量和原文依据；失败时跳过或人工观看。未测排序误差、转写资源和恢复时间。只核替身返回及成本，不触发平台查询或写操作。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:858-882](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L858-L882)

可对照检索结果与字幕输出。

<details>
<summary>查看原文（25行）</summary>

```text
  tool({
    name: 'bili_search',
    description: '搜 B站 视频（可排序）。返回标题 / BV号 / 播放量 / UP / 时长 等。\n'
      + '⚠️ 刷一轮的用法：搜近 7 天的、按播放或最新都行，然后**读字幕原文**再判断（别看摘要下结论）。',
    parameters: {
      keyword: { type: 'string', description: '搜索关键词' },
      num: { type: 'number', description: '返回几条（默认 10，最大 50）' },
      order: { type: 'string', description: 'totalrank=综合（默认）/ click=播放 / pubdate=最新 / dm=弹幕' },
    },
    async execute(args) {
      return call('bili_search', {
        keyword: String(args.keyword ?? ''),
        num: Math.max(1, Math.min(Number(args.num) || 10, 50)),
        order: String(args.order || 'totalrank'),
      })
    },
  })

  tool({
    name: 'bili_subtitle',
    description: '取一个视频的字幕（AI 字幕）全文。**判断内容就靠它** —— 没有字幕时，'
      + '若设置里开了「本地转写」再想别的办法，否则直接跳过这条。',
    parameters: { bvid: { type: 'string', description: 'BV号' } },
    async execute(args) { return call('bili_subtitle', { bvid: String(args.bvid ?? '') }) },
  })
```

</details>

**依据 2 · 源码核查**：[index.js:3203-3208](https://github.com/YOYOLnFu/dsh-bili-pond/blob/57765435e33a8697c7f3b3b9f317c6146cd05faa/index.js#L3203-L3208)

转写配额只能软约束。

```text
  /* ⭐ 转写计数（2026-10-20 熔断用）：按天记今天已经转写了几条。
   *    模型在那一轮里自己调 asr.py，宿主拦不到每一次 —— 所以这里是**软熔断**：
   *    提示词里告诉它今天还剩几次，跑完一轮再按报告里的实际转写记录校准。
   *    真要硬拦就得包 MCP 层，成本高收益低（模型基本会照做）。
   */
  const asrCountFile = join(stateDir, 'asr-count.json')
```

#### 缺口

- 缺少检索和人工抽样一致性、转写开销的记录。
  **影响**：无法事先承诺节约时间或自动筛选可靠。
  **进一步探讨**：以自有合成视频回执对照原文，计时并复核无字幕跳过。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
