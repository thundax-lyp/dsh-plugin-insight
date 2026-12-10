# 星汐

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e404444](https://github.com/Yuuyuko-uu/dsh-xingxi/tree/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc)

<!-- BEGIN META -->
[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-xingxi) [![npm 30d 19,061](https://img.shields.io/static/v1?label=npm+30d&message=19%2C061&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xingxi) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xingxi)
<!-- END META -->

> **功能**：把 DSH 会话的记忆卡和日记呈现为时间星图，支持按关键词找原话，并可按批整理历史对话。

> **亮点**：[Q01](#research-q01) 将档案结构和显式检索接入 DSH。[Q02](#research-q02) 历史整理另外保存按日原文。

> **主要限制**：[Q02](#research-q02) 今日已发不能证明日记写成。[Q03](#research-q03) 编辑和模型调用有各自的资料边界。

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
  - [Q01 · 怎样从长会话里找回某一天的原话？](#detail-section-11)
  - [Q02 · 拾星、日记和定时的状态分别记录了什么？](#detail-section-12)
  - [Q03 · 档案编辑和跨会话边界能依赖什么？](#detail-section-13)
  - [Q04 · 如何判断星图和检索是否减少了资料核对负担？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 DSH 长会话并已留有档案的用户，需要找到日期、原话与来源。

在归档目录按日期及关键词手工检索，再查原始转录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 档案可视化 | 按会话及日期查看 | 需兼容文件和会话 |
| 检索 | 工具读取文字 | 需要会话身份 |
| 整理 | 生成记忆卡或日记 | 可选模型和定时 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、Node 与档案 | 是 | 查看绑定文稿 | 用文件目录 |
| 代理与模型 | 整理需要 | 生成日记和记忆卡 | 只读核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 绑定合成档案 | 核对目录 |
| 核对 | 找一条实际原话 | 文件、内容与日期一致 |
| 整理 | 比较来源、原话与输出 | 失败回手工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机存储 | 确认档案格式 | 未知 |
| 持续 | 模型和存储 | 校读并清理副本 | 费用未测 |
| 恢复 | 备份占用 | 核对版本后退回本地 | 卸载效果未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 找原话 | 图和检索代码存在 | 省时与正确率 |
| 定时 | 有按日和会话去重路径 | 实际送达与写成 |

> **思考**：[Q02](#research-q02) 今日已发不能证明日记写成。[Q03](#research-q03) 编辑和模型调用有各自的资料边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将档案结构和显式检索接入 DSH。[Q02](#research-q02) 历史整理另外保存按日原文。

[Q02](#research-q02) 保存原话、调度与生成之间存在独立状态。[Q03](#research-q03) 修改和文件解析分别控制。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 今日已发不能证明日记写成。[Q03](#research-q03) 编辑和模型调用有各自的资料边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用少量虚构档案做检索确认来源，暂不开定时。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主、视图、检索和定时；档案边界、模型生成与用户耗时未运行核查。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、client.js、index.js、lib/星的操作.mjs、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包与档案视图、读写、合成原文、定时及代表性限制，未运行目标。
- 下一步：[Q04](#research-q04) 检查所选日期、原话、编辑位置与人工用时。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-xingxi](https://github.com/Yuuyuko-uu/dsh-xingxi)
- **版本号**：0.4.9（[固定提交 e404444](https://github.com/Yuuyuko-uu/dsh-xingxi/tree/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同样资料对照图和文本搜索，核对时间和来源准确度。

[Q04](#research-q04) 检查所选日期、原话、编辑位置与人工用时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 1137 | — | — | 17807 |
| .js | source | 2 | 8309 | 6955 | 1080 | — |
| .mjs | source | 2 | 349 | 235 | 86 | — |
| .mjs | test | 16 | 2003 | 1517 | 248 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-xingxi/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-xingxi/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-xingxi/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 DSH 长会话和档案的用户能否按时间与原话核对回忆，并可控地整理新资料？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样从长会话里找回某一天的原话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合已经维护 DSH 会话和档案、需要复核日期与原话的个人。原方法用目录和全文搜索找文件，再自己核对日期。合格结果是找到实际来源并能回读，不把相关连线当作发生过的事实。

实际 bundle 加载 Host 路由与 Web 侧栏、主视图。按会话选择档案后，图端从记忆卡和日记拆分条目，在缓存可用时按文件签名复用。工具 xingxi 读取完整记忆卡，xingxi_read 按日期、关键词或文件名检索，缺少会话身份主动拒绝。工具结果与界面截断的长度不同。图和检索让个人主动找证据，未证明模型会在每一轮自动引用它。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-51](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/package.json#L24-L51)

实际宿主、客户端和补丁。

<details>
<summary>查看原文（28行）</summary>

```text
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "files": [
    "index.js",
    "client.js",
    "lib",
    "cordis.patch.yml",
    "README.md",
    "LICENSE"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "slots"
      ],
      "external": [
        "react"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/cordis.patch.yml#L1-L3)

根包挂载。

```text
- insert:
    - id: xingxi
      name: dsh-xingxi
```

**依据 3 · 源码核查**：[client.js:2536-2544](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/client.js#L2536-L2544)

侧栏注册。

```text
      inject: ['slots', 'remote.directoryPicker'],
      apply(ctx) {
        客户端 = ctx
        ctx.slots.inject('sidebar.panellist', () =>
          ctx.slots.register(
            { name: 'sidebar.panellist', id: 'xingxi', order: 20, label: () => '星汐' },
            图标,
          ),
        )
```

**依据 4 · 源码核查**：[index.js:2881-2921](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L2881-L2921)

选档案并先查文件签名缓存。

<details>
<summary>查看原文（41行）</summary>

```text
export function 出图(会话id, 活们 = []) {
  const 存的 = 读存配置()
  // ⭐ 0.2.2：**先算签名、先查缓存**。
  //   以前缓存比对放在「扫档案、造线、造桥」后面 —— 命中也要把重活白做一遍（实测 ~200ms，
  //   而且这段是同步的，会把宿主线程卡住）。现在命中就直接返回，一点都不算。
  let 快键 = ''
  try {
    if (会话id === '__本机__') {
      快键 = '__本机__|' + (存的.记忆卡 || '') + '|' + (存的.日记 || '') + '|' + 本机签名(存的)
    } else if (会话id) {
      const 夹 = String((存的.绑定 || {})[会话id] || join(档案根, 会话id))
      快键 = String(会话id) + '|' + 文件签名们(夹)
    }
  } catch (e) {
    快键 = ''
  }
  const 快旧 = 缓存.get(会话id)
  if (快键 && 快旧 && (快旧.快键 === 快键 || 快旧.键 === 快键) && Date.now() - 快旧.时 < 缓存毫秒) {
    return 快旧.图
  }
  const 列表 = 列会话(活们)
  // ⚠ 找不到就**别退回第一个**：那样会拿别人的图冒充，问题被藏起来（她看到「有星」其实不是这个会话）
  const 这项 = 列表.find((x) => x.id === 会话id) || null
  // 直接问「本机」时，本机可能已经并进某个会话了 → 造一个临时的本机项
  const 当本机 = 会话id === '__本机__' && !这项

  let 键 = ''
  let 结果 = { 星: [], 缺: [], 文件数: 0 }
  let 中心 = ''
  if ((这项 && (这项.本机 || 这项.id === '__本机__')) || 当本机) {
    中心 = 这项 && 这项.本机 && 这项.id !== '__本机__' ? 这项.名 : 存的.中心 || (这项 && 这项.名) || '本机档案'
    键 = '__本机__' + '|' + (存的.记忆卡 || '') + '|' + (存的.日记 || '') + '|' + 本机签名(存的)
    const 星 = []
    let 文件数 = 0
    // 记忆卡：一本（八章按 ### 拆成星）
    if (存的.记忆卡 && existsSync(存的.记忆卡)) {
      星.push(...解析并记路(存的.记忆卡, '记忆卡'))
      文件数++
    }
    // 日记：**可能是一个文件夹**（一天一个文件），也可能还是老的单文件
    if (存的.日记 && existsSync(存的.日记)) {
```

</details>

**依据 5 · 源码核查**：[index.js:3705-3723](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L3705-L3723)

通读工具按会话取得记忆卡。

<details>
<summary>查看原文（19行）</summary>

```text
        async execute(_a, exec) {
          const sid = 取会话id(exec)
          // ⚠ 拿不到当前会话 id 时**不许去读本机那两份** —— 那可能是另一个人的档案
          if (!sid) return { ok: false, text: '拿不到当前会话的 id，所以不知道该读哪一份档案。请先重载一次星汐；还这样的话，把这条原话告诉作者。' }
          const 档 = 本会话的档案(sid)
          const 有卡 = 档.卡路 && existsSync(档.卡路)
          if (!有卡) {
            记一笔('xingxi 取不到记忆卡：sid=' + sid + ' 夹=' + (档.夹 || '无') + ' 卡=' + (档.卡路 || '无'))
            return {
              ok: false,
              text: 档.夹
                ? '文件夹里没找到记忆卡：' + 档.夹 + '（看根下有没有文件名带「记忆卡」的 .md）'
                : '这个会话还没指定文件夹（星坊 → 现在这个会话 → 选…）',
            }
          }
          const 全文 = readFileSync(档.卡路, 'utf8')
          return { ok: true, text: 查重章(全文) + 全文 }
        },
      })
```

</details>

**依据 6 · 源码核查**：[index.js:3765-3798](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L3765-L3798)

检索身份、筛选维度和边界。

<details>
<summary>查看原文（34行）</summary>

```text
        async execute(args, exec) {
          try {
            const sid = 取会话id(exec)
            if (!sid) return { ok: false, text: '拿不到当前会话的 id，所以不知道该读哪一份档案。请先重载一次星汐；还这样的话，把这条原话告诉作者。' }
            const 档 = 所有档案(sid)
            // ⚠ 参数名认中英文两套。schema 里写的是中文键（关键词 / 日期 / 文件），
            //   但模型常常自己把它们翻成 keyword / date / file 递上来 ——
            //   只认中文就会「参数明明传了，却当没传」，于是永远只回一份索引，什么都查不到。
            const 取 = (...名们) => {
              for (const 键 of 名们) {
                const v = args && args[键]
                if (v !== undefined && v !== null && v !== '') return v
              }
              return ''
            }
            const 限 = Math.max(600, Math.min(20000, Number(取('最多字', 'limit', 'maxChars') || 4000)))
            const 词 = String(取('关键词', 'keyword', 'q', 'query')).trim()
            const 日 = String(取('日期', 'date', 'day')).trim()
            const 名 = String(取('文件', 'file', 'name', 'filename')).trim()

            if (!档.length) {
              const 夹 = 会话文件夹(sid)
              if (!夹) {
                return { ok: false, text: '这个会话还没指定文件夹（星坊 → 现在这个会话 → 选…）。没绑定也读不到本机档案。' }
              }
              return { ok: false, text: '文件夹已绑定（' + 夹 + '），但里面没找到能读的 .md / .txt 文件' }
            }

            // 把文件按「一类一份」归拢，方便说清楚有什么
            const 分组 = { 记忆卡: [], 日记: [], 原始对话: [], 其他: [] }
            for (const f of 档) {
              if (/^日记\//.test(f.名)) 分组.日记.push(f)
              else if (/^原始对话\//.test(f.名)) 分组.原始对话.push(f)
              else if (/记忆卡/.test(f.名)) 分组.记忆卡.push(f)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 拾星、日记和定时的状态分别记录了什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

拾星从会话按天拆文本，已存在达到启发式长度的日记一般跳过，指定重拾区间例外。分批写临时材料，并在原始对话目录形成长期副本。历史整理的一条补写分支用包含测试防重，日常归档另一条按公共前缀处理，来源冲突时记录后不追加。原始对话与模型从它提炼的记忆卡、日记要分别核对。

定时以分钟检查，记录会话和日期去重。日记提醒需要现存代理，实际通过 followup 启动。提醒函数在代理未打开或投递异常时会记录并返回，外层仍将正常返回标作派发成功。该分支的今日已发不能当成确已执行或写成文件的证据。自动整理分支看派批结果并为失败安排后续时点，具体持续运行、重开和错过窗口仍需观测。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1724-1755](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L1724-L1755)

批次、启发式跳过和重拾。

<details>
<summary>查看原文（32行）</summary>

```text
  // ⭐ 一次只切前面几天（批天数）：一个会话塞太多天，它读到第三天就不干了
  const 全天 = 切.料.map(([日]) => 日)
  // ⚠ 已经有真日记的那天直接跳过：进度账不准（老版本没写账本、手改过文件）时也不会重做
  const 真日记 = (日) => {
    try {
      const 文 = String(readFileSync(join(文件夹, '日记', 日 + '.md'), 'utf8') || '')
        .replace(/^#.*$/gm, '')
        .replace(/[\s\-*_`>#（）()]/g, '')
      return 文.length >= 40
    } catch (e) {
      return false
    }
  }
  // ⭐ 0.2.5：补当天尾巴的那一天**不许按真日记跳过**（那天的日记本来就该已经在了）。
  // ⭐ 0.2.6：只放行「尾巴那一天」，不是所有天 —— 以前按「带水位就全放行」，
  //   多天回填时会把做完的日子整片重做。
  // ⭐ 0.4.6：`尾巴日` 允许是**一段**（重拾一段的时候，那几天都算「允许重做」）
  const 尾巴们 = (Array.isArray(尾巴日) ? 尾巴日 : [尾巴日 || (已到 ? 毫秒转日(已到) : '')])
    .map((x) => String(x || ''))
    .filter(Boolean)
  const 可做 = 切.料.filter(([日]) => 尾巴们.includes(日) || !真日记(日))
  if (!可做.length) {
    // ⭐ 0.3.3：把「这些天都已经有真日记」这个事实带出去 —— 调用方据此把进度跟上，
    //   而不是当成「没东西可做」原地打转。
    const 有天 = 最晚有日记天(切.料, 真日记)
    return { ok: false, 空: true, 全有日记: true, 有天, 原因: '这些天都已经写过日记了，没有要重做的' }
  }
  const 用 = 最多天 > 0 ? 可做.slice(0, 最多天) : 可做
  const 料目录 = join(文件夹, '.拾星', '料')
  try {
    mkdirSync(料目录, { recursive: true })
  } catch (e) {
```

</details>

**依据 2 · 源码核查**：[index.js:1769-1791](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L1769-L1791)

另存原文及上述分支的追加。

<details>
<summary>查看原文（23行）</summary>

```text
  for (const [日, 列] of 用) {
    const 文 = 那天成文(日, 列)
    try {
      writeFileSync(join(料目录, 日 + '.txt'), 文, 'utf8')
      // ⭐ 原始对话**永久留一份**（按天），别跟工作目录一起被清掉：
      //   日记是提炼过的，原文才是「那天她到底怎么说的」。以后要回看就靠它。
      const 原文夹 = join(文件夹, '原始对话')
      mkdirSync(原文夹, { recursive: true })
      const 原路 = join(原文夹, 日 + '.txt')
      if (!existsSync(原路)) writeFileSync(原路, 文, 'utf8')
      // ⭐ 0.2.2：同一天后来又聊了（补星）→ **追加**，不覆盖前面已经留好的原文
      // ⭐ 0.3.2（issue #2）：追加前先看一眼是不是已经有了 —— 上一批写完原文、
      //   账本水位还没落盘就断了的话，下一批会把同一段再追一遍（实测重复 2394 字）。
      else if (已到 || 尾巴们.length) {
        try {
          const 旧文 = readFileSync(原路, 'utf8')
          if (!旧文.includes(文.trim())) {
            appendFileSync(原路, String.fromCharCode(10) + '── 之后 ──' + String.fromCharCode(10) + 文, 'utf8')
          }
        } catch (e) {}
      }
    } catch (e) {
      return { ok: false, 原因: '写不了料：' + String((e && e.message) || e) }
```

</details>

**依据 3 · 源码核查**：[index.js:3209-3258](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L3209-L3258)

日常归档、未开代理和未送达的返回。

<details>
<summary>查看原文（50行）</summary>

```text
  /** 把某一天的原始对话落到 原始对话/<日>.txt（有就追加）—— 两种拾星都要留这一份 */
  const 存原始对话 = (文件夹, 会话id, 日) => {
    try {
      const 源 = 找源会话(文件夹) || 会话id
      if (!源 || !日) return 0
      const 切 = 按天切(源, 昨天串(日))
      const 段 = (切.料 || []).find((x) => x[0] === 日)
      if (!段 || !段[1] || !段[1].length) return 0
      const 文 = 那天成文(日, 段[1])
      const 夹 = join(文件夹, '原始对话')
      mkdirSync(夹, { recursive: true })
      const 路 = join(夹, 日 + '.txt')
      if (!existsSync(路)) writeFileSync(路, 文, 'utf8')
      else {
        // ⭐ 0.3.3：以前拿「前 200 字在不在文件里」判断「这天的存过了」——
        //   同一天第二次生成的开头和第一次一模一样，而文件早就 ≥200 字，
        //   于是恒判定「存过了」，后面新聊的一条都进不去（用户实报：文件三天没动）。
        //   现在按**最长公共前缀**只追加差的那一段；中途对不上就不动，记一笔。
        const 判 = 算该追加(readFileSync(路, 'utf8'), 文)
        if (判.冲突) 记一笔('存原始对话：' + 日 + ' 和已有内容对不上（第 ' + 判.公 + ' 个字开始不同），没敢追加')
        else if (判.追加) appendFileSync(路, 判.追加, 'utf8')
      }
      记一笔('存原始对话：' + 日 + '（' + 段[1].length + ' 条）')
      return 段[1].length
    } catch (e) {
      记一笔('存原始对话失败：' + String((e && e.message) || e))
      return 0
    }
  }

  /** 到点后：派话 + 看它的日志把文件块收下来 */
  const 跑日记 = async (文件夹, 会话id, 日) => {
    const agent = 代理服务 && 代理服务.get && 代理服务.get(会话id)
    if (!agent || typeof agent.followup !== 'function') {
      记一笔('写日记：会话没醒着（' + 会话id.slice(0, 20) + '），今天跳过')
      return
    }
    const 条数 = 存原始对话(文件夹, 会话id, 日)
    记一笔('写日记：往会话递话 ' + 会话id.slice(0, 20) + (条数 ? '（归档存了 ' + 条数 + ' 条，但不告诉她）' : ''))
    try {
      await agent.followup({
        id: randomUUID(),
        role: 'user',
        // ⚠ 不传条数：她自己凭记忆写，不该被告知「原始对话已经存了一份」
        content: [{ type: 'text', text: 造日记提示词(文件夹, 日) }],
        source: { kind: 'plugin:xingxi-diary' },
      })
    } catch (e) {
      记一笔('写日记：递话失败 ' + String((e && e.message) || e))
      return
```

</details>

**依据 4 · 源码核查**：[index.js:3354-3405](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L3354-L3405)

提醒的外层标记、调度与释放。

<details>
<summary>查看原文（52行）</summary>

```text
      let 成了 = false
      let 原因 = ''
      if (设.星汐) {
        // 让拾星去做（只卡 / 卡+日记），跟手动点「拾星」走同一条路
        try {
          const r = await 派一批({ id: 会话id, 目录: 文件夹, 名: 名们.get(会话id) || '' }, { 只今天: true, 写日记: true })
          成了 = Boolean(r && r.ok)
          原因 = String((r && r.原因) || '')
        } catch (e) {
          原因 = String((e && e.message) || e)
        }
      } else if (设.自己) {
        // 只提醒它自己写日记（不是代写）
        try {
          await 跑日记(文件夹, 会话id, 日)
          成了 = true
        } catch (e) {
          原因 = String((e && e.message) || e)
        }
      }

      if (成了) {
        进度.完 = true
        日记已跑.add(键)
        // ⭐ 只有**真派成**才写「今天已发」—— 以前先写后派，一次没派成当天就废了
        写定时已发(会话id, 日)
        本轮派过++
        记一笔('定时：' + 会话id.slice(0, 12) + ' 今天派成了')
        continue
      }

      const 下一跳 = 定时下一步({ 原因, 空料次数: 进度.空料, 现在分钟: 现在 })
      进度.空料 = 下一跳.空料次数
      进度.下次 = Date.now() + 下一跳.等毫秒
      if (下一跳.完) 进度.完 = true
      记一笔('定时：' + 会话id.slice(0, 12) + ' ' + 下一跳.说)
    }
  }

  // 每分钟看一次（跟刷B站那套一样，别指望整点）
  try {
    const 定时服务 = typeof ctx.get === 'function' ? ctx.get('timer') : undefined
    if (定时服务 && typeof 定时服务.repeat === 'function') {
      ctx.effect(() => 定时服务.repeat(查定时, 60 * 1000))
    } else {
      const t = setInterval(查定时, 60 * 1000)
      ctx.effect(() => () => clearInterval(t))
    }
    记一笔('定时已挂（每分钟查一次：提醒写日记 / 拾星）')
  } catch (e) {
    记一笔('日记定时挂不上：' + String((e && e.message) || e))
  }
```

</details>

#### 缺口

- 尚未执行重启与无代理的定时对照。
  **影响**：日期账本不能证明日记已写到预期文件。
  **进一步探讨**：用两个合成会话核对派发、原话、账本和日记四项。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 档案编辑和跨会话边界能依赖什么？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

星图本身是阅读视图，但确有修改与删除记忆卡条目、编辑日记的写入入口。默认只在唯一匹配时修改；日记可以编辑，拒绝从这个入口删除。当前路径由 UI 直接带回时，代码检查整个配置的档案目录集合；没有显式路径才按会话的绑定目录解析。因此多会话目录隔离需要独立核对，不能仅以页面选中会话作为授权证据。

Host 路由在能取得连接判定时使用宿主请求拒绝规则，欠缺该服务时对应判断无返回拒绝。条件和实际宿主环境有关。模型和会话是整理需要的依赖，原文落本机，发到 DSH 模型调用的内容取决于选定会话和模型提供方。卸载后作者说明档案仍留磁盘，整理可能增加一份原话与备份，恢复与删除时应分别确认。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:5142-5155](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L5142-L5155)

宿主连接判定的条件。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.effect(() =>

    ctx.webServer.register({
      kind: 'prefix',


      path: '/dsh-xingxi',
      handler: async (req, res) => {
        const 拒 = 连接 && typeof 连接.requestRejection === 'function' ? 连接.requestRejection(req) : undefined
        if (拒 !== undefined) {
          res.writeHead(拒)
          res.end(拒 === 401 ? 'unauthorized' : 'forbidden')
          return
        }
```

</details>

**依据 2 · 源码核查**：[index.js:5186-5236](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/index.js#L5186-L5236)

图与编辑分支，以及路径判定来源。

<details>
<summary>查看原文（51行）</summary>

```text
          if (径 === '/dsh-xingxi/graph') {
            const sid = 地址.searchParams.get('sid') || ''
            return 回JSON(res, 出图(sid, 活会话们()))
          }
          // ⭐ 0.4.3：星图里改 / 删一颗星。
          //   ⚠ 只动「匹配到的那几行」，改前先备份，写前先在纯函数里核对唯一性 ——
          //     定位不唯一就不动（宁可报错，绝不猜）。
          //   ⚠ 日记**只给改不给删**：删了就是凭空少一天，那不行。
          if ((径 === '/dsh-xingxi/星/改' || 径 === '/dsh-xingxi/星/删') && req.method === 'POST') {
            const 要删 = 径.endsWith('/删')
            let 体 = ''
            for await (const 块 of req) 体 += 块
            let 入 = {}
            try {
              入 = JSON.parse(体 || '{}') || {}
            } catch {
              return 回JSON(res, { ok: false, 原因: '收不到内容' }, 400)
            }
            // ⚠ 界面那边一开始把**整个会话对象**递过来了（String(obj) = '[object Object]'），
            //   于是永远匹配不上绑定表 —— 这里两种都收：字符串直接用，对象就取 .id。
            const sid原样 = 入.sid
            const sid = typeof sid原样 === 'string' ? sid原样 : String((sid原样 && sid原样.id) || '')
            const doc = String(入.doc || '')
            const kind = String(入.kind || '')
            const 星文 = String(入.星文 || '')
            const 新文 = String(入.新文 || '')
            if (!doc) return 回JSON(res, { ok: false, 原因: '没说是哪个文件' }, 400)
            if (要删 && (kind === 'diary' || /^\d{4}-\d{2}-\d{2}$/.test(doc))) {
              return 回JSON(res, { ok: false, 原因: '日记只给改、不给删 —— 真要删请直接在文件里删' }, 400)
            }
            const 存的 = 读存配置()
            // ⚠ 2026-11-21：**界面直接把星图来源的那个文件路径递回来**（星.出），
            //   不再靠 doc 猜文件名 —— 猜错过一次，把别的档案里同名的那篇覆盖了。
            //   这里只补一道安全检查：这个路径必须落在某个档案目录里。
            let 文件 = ''
            const 入路 = String(入.文件 || '').trim()
            if (入路) {
              if (!文件在档案里(存的, 档案根, 入路)) {
                记一笔('星图：路径不在档案里 ' + 入路)
                return 回JSON(res, { ok: false, 原因: '这个文件不在任何档案目录里，不动它' }, 400)
              }
              文件 = 入路
            } else {
              const 定 = 定位档案文件(存的, sid, doc, 档案根)
              if (!定.ok) {
                记一笔('星图：定位失败 doc=' + doc + ' sid=' + sid + ' —— ' + 定.原因)
                const 是拒绝 = /不安全|同名|还没绑|还没有档案/.test(定.原因)
                return 回JSON(res, { ok: false, 原因: 定.原因 }, 是拒绝 ? 400 : 404)
              }
              文件 = 定.文件
            }
```

</details>

**依据 3 · 源码核查**：[lib/星的操作.mjs:1-23](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/lib/%E6%98%9F%E7%9A%84%E6%93%8D%E4%BD%9C.mjs#L1-L23)

只修改匹配位置的纯函数约定。

<details>
<summary>查看原文（23行）</summary>

```text
// 星汐 · 星的操作（改 / 删）
//
// 这是**纯函数**模块：给一段文件全文 + 一颗星，返回改完之后的全文。
// 不读盘、不写盘、不碰任何状态 —— 好测、好回滚，也方便将来做撤销。
//
// 两种格式，切法不一样：
//   日记   一天一条/几条：`- **08-16**：正文…`（一行一条，同一天多行合成一颗星）
//   记忆卡 八章 + 条目：`- 一条…`（拆条之后一颗星基本就是一条，text 里**带着**行首的 `- `）
//
// ⚠ 三条铁律：
//   1. **只动匹配到的那几行**，其余一个字节不碰（绝不整篇重写）
//   2. **定位不唯一就不动** —— 宁可报错，不许猜
//   3. 日记**只给改，不给删**（删了就是凭空少一天，那不行）

/**
 * 整篇替换（**一天一个文件**的日记就是这样：星图显示的就是那一整个 md）。
 * 保留原文件的换行符和 BOM；新内容就是新的全文。
 */
export function 改整篇(全文, 新文) {
  const 装 = 拆文(全文)
  const 新段 = String(新文 == null ? '' : 新文).replace(/\r\n/g, '\n').trim()
  if (!新段) return { ok: false, 原因: '新内容是空的 —— 要清空请直接在文件里删' }
  const 行们 = 新段.split('\n')
```

</details>

**依据 4 · 作者声明**：[README.md:83-95](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/README.md#L83-L95)

作者说明卸载和落盘。

<details>
<summary>查看原文（13行）</summary>

```text
### 卸载

用 `dsh plugin remove dsh-xingxi`（或在插件管理里移除）卸载，重开 DSH。

**卸载不会删档案**：记忆卡和日记还在你绑的文件夹里。
插件自己的配置、日志和默认档案在 `~/.dsh/xingxi/`，要清就手动删；删了就找不回设置和默认档案。

### 数据放在哪

- `~/.dsh/xingxi/config.json` —— 配置
- `~/.dsh/xingxi/pick.log` —— 运行日志（出问题先看这个）
- `~/.dsh/xingxi/会话/<会话id>/` —— 没绑文件夹的会话，档案默认在这里

```

</details>

#### 缺口

- 未运行权限、编辑与真实恢复。
  **影响**：不能确认所有 Host 部署的编辑、调用者与资料边界。
  **进一步探讨**：独立 profile 内用虚构档案检查写入与备份，避免实际私密历史。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断星图和检索是否减少了资料核对负担？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

首次要核对 Node 22 与 DSH 0.2.1-rc.2 起的声明范围、档案格式和绑定。已有 Markdown 档案可先做浏览，整理要另算模型 token、同步扫描、原话副本与人工校读。起先仅观察只读检索，找到原文后才考虑模型整理或定时。作者说明可卸载后保留档案，完整清理副本和日志的时间未测。

以两份合成日期档案做对照，普通文件搜索和星图分别找出同名人物的三件事，记录耗时、来源与日期是否一致。另做一次模型整理，判交付时比原始对话、日记和条目。如果星图经常漏合法格式，关联误导或摘要校对抵消节省，就回文件搜索并暂停自动整理。源码支持比较的机制，收益尚未验证。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-9](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/package.json#L2-L9)

固定版本与兼容声明。

```text
  "name": "dsh-xingxi",
  "version": "0.4.9",
  "description": "星汐：把整理好的记忆档案连成一张看得见的星图。八章散成星群，日记排成时间星带，点一颗星看见原话。",
  "license": "SEE LICENSE IN LICENSE",
  "type": "module",
  "engines": {
    "node": ">=22",
    "dsh": ">=0.2.1-rc.2"
```

**依据 2 · 作者声明**：[README.md:98-108](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/README.md#L98-L108)

作者说明档案绑定。

<details>
<summary>查看原文（11行）</summary>

```text
## 三步上手

### 第一步：给它一个文件夹

星汐按**会话**管理档案：每个会话绑一个文件夹，星图、星册、星历画的都是那个文件夹里的东西。

打开星汐 → 底部「星坊」→「现在这个会话」→ 点 **选…**，选一个文件夹（比如 `D:\档案\某某`；
第一次用建议选空文件夹，里面已有的 `记忆卡.md` / `日记\` 会被直接认出来）。

> **想给所有会话共用一份「本机档案」？** 目前没有设置界面，要手改 `~/.dsh/xingxi/config.json`，
> 填 `记忆卡` 和 `日记` 两个路径（写法见「配置」）。没绑文件夹的会话，工具和 `/xingxi` 会读这两项。
```

</details>

**依据 3 · 作者声明**：[README.md:300-339](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/README.md#L300-L339)

作者说明存档、定时与备份。

<details>
<summary>查看原文（40行）</summary>

```text
- `原始对话\YYYY-MM-DD.txt` —— 那天的原话，拾星时按天写入，之后只追加不覆盖
- `.xingxi.json` —— 账本，记「已整理到哪天」和毫秒水位；手改会让进度错乱
- `.拾星\任务.json` —— 当前任务的进度、暂停状态、工作会话
- `记忆卡.md.bak-*` —— 整章替换前的自动备份，最多 20 份

## 拾星是怎么跑的

- **按天分批**：一批只给 **1 天**，上下文一直是小的，不会因为太长被压缩
- **点击就锁定范围**：点「拾星 / 补星」那一刻记下截止时间，之后的新消息不算这一批
- **交一批落一批**：一天一个日记文件 + 按章追加记忆卡，不攒到最后
- **插件自己派下一批**：进度写进任务文件，断了能从断点继续
- **到今天就收手**：进度追上今天自动停；今天后半截用「补星」
- **原始对话留底**：每天的原话永久存一份在 `原始对话\`；同一天再补时只追加新内容
- **自动暂停**：连续 3 次没进展会自己停下并写日志；点「接着拾」恢复
- **有备份**：整章替换记忆卡前自动存 `.bak-*`，最多 20 份
- **不删工作会话**：拾星开的工作会话会留着，你可以点进去看它做了什么

## 定时整理（可选）

星坊里的「定时」卡是**每个会话一份**的：到点自动整理这个会话的记忆卡和日记。

- 默认 **23:30**；点「几点」改时间
- 两个开关只能开一个：
  - **让会话自己拾星**：到点给这个会话发一句「今天的档案自己整理一下」，由它自己写。
    **这个会话得醒着**；DSH 关了或会话睡了就跳过，日志会写「会话没醒着，今天跳过」。
  - **让星汐拾星**：星汐另开一个工作会话，把今天的记忆卡和日记写掉。
- **DSH 得开着**：调度器在 DSH 进程里，关了就不会跑，也不会补跑。
- 到点没派成（没料 / 失败）会重试：没料隔 10 分钟再看，其他失败 5 分钟后重试，
  **23:59 之后今天不再试**。
- 只有时间或模式真的改了，今天才会允许重跑一次；只点一下、没改设置不会重复发。

> 旧版本的「写日记」卡已经换成这张「定时」卡；老字段（只卡 / 提醒日记 / 连日记）读的时候会自动迁移。

## 备份与恢复

- 整章替换记忆卡之前，插件会自动在记忆卡同目录存一份 `.bak-<时间戳>`，**最多留 20 份**。
- 星坊 →「备份」→「看备份」，列出最近的备份（面板里显示 12 条，更早的还在磁盘上）；
  点「恢复」用旧文件盖回来。
- 恢复前会先把当前文件再另存一份，恢复错了还能退。
- 只有发生过整章替换才会有备份，第一次拾星之前是空的。
```

</details>

**依据 4 · 作者声明**：[README.md:461-490](https://github.com/Yuuyuko-uu/dsh-xingxi/blob/e404444a5cf7e6e2862d42bd44d4b69c2c509cdc/README.md#L461-L490)

作者区分模型与本地运行成本。

<details>
<summary>查看原文（30行）</summary>

```text
  `/xingxi` 指令，跑定时调度和拾星派批。
- **客户端** `client.js`：注册 Web 侧栏面板，四个页签；星图用 canvas 画。
- **星和线**：记忆卡 `###` 一条一颗、`##` 一章一颗；日记一天一颗。
  线 = 同章相邻 + 二字组相似 + 共享罕见词；越新越亮按内容日期算。
- **读写范围**：读绑定文件夹里的档案，拾星时还会读当前工作区的会话记录；
  写只发生在绑定文件夹里 —— `记忆卡.md`、`日记\`、`原始对话\`、`.xingxi.json`、`.拾星\`。
- **不联网**：星汐自己不发网络请求；拾星时是 DSH 在跟模型服务通信。

## 和「鱼的记忆」怎么分工

- **鱼的记忆**：管会淡忘的记忆、权重、每轮注入。
- **星汐**：把已经整理好的档案摊开给你看，并把历史对话整理成档案。
- 两个都装不冲突；星汐不替代鱼的记忆，也不做遗忘 / 衰减。

搭配使用效果更好：[dsh-fish-memory](https://github.com/Yuuyuko-uu/dsh-fish-memory)

## 已知边界

- **只有深色**：没有浅色主题；星点的光晕依赖深色底
- **相似度是「两字一组」的重叠率**：中文够用，但不懂语义
- **星数到几千颗会开始卡**
- **只理解两种结构**：记忆卡（`##` / `###` 分节）和日记（一天一个 `.md`）；
  其他 `.md` 会被当成一颗整体星
- **会话列表跟 DSH 侧栏对齐**：只列当前工作区、没归档、有档案的会话
- **拾星靠模型按格式交块**：模型不听话时会漏写 / 写错章；看 `pick.log` 和备份
- **一批只做 1 天**：历史很长时会开很多工作会话
- **一次只切一个源会话**：同一个档案可以绑多个会话，但拾星一次只从其中一个切料。
  **建议一天最多换一次会话** —— 同一天的消息散在几个会话里，就会只吃到其中一段，剩下的漏掉；
  换得太勤，丢得越多
- **定时依赖 DSH 开着**：关机那趟会漏（开机后会补最近一次）
```

</details>

#### 缺口

- 没有这个固定版本的资料核对、账单和档案恢复测量。
  **影响**：无法量化普通压力下的净节省。
  **进一步探讨**：同素材比较命中、人工复核和模型开销。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
