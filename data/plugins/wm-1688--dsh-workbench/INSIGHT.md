# 墨鱼创作工作台

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[c07534a](https://github.com/wm-1688/dsh-workbench/tree/c07534ab4d66735c31f81c47fd740415e43682a3)

<!-- BEGIN META -->
[![GitHub ★ 233](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=233&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wm-1688/dsh-workbench)
<!-- END META -->

> **功能**：在 DSH 侧栏组织公众号选题、稿件、风格、配图及发布记录，同时管理创作技能。

> **亮点**：选题配置保留到草稿 ID，写作投递及关联资料由这个 ID 串联；重写分支再建稿保护原稿。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：草稿保存与写作投递可能分别失败，其余行业渠道也有独立状态。发布管理读本地记录，远端草稿与正式发布需要分别查外部回执；固定包名还与文档安装名不同。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 把已选素材交给写作时，侧栏具体承接了什么？](#detail-section-11)
  - [Q02 · 本地排队、重写和绘图有哪些状态可能只完成一半？](#detail-section-12)
  - [Q03 · 本地发布页、微信草稿箱和对外发布如何区分？](#detail-section-13)
  - [Q04 · 怎样保留退出路径并检验草稿交接收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁从选题观点、参考素材和既有风格起草公众号稿件的运营人员，可在工作台记录任务并将内容交给写作会话。[Q01](#research-q01)

原生聊天窗口加文件夹可留档，手工表格可整理选题。本包把标题、角度、风格和任务联系留在固定草稿记录中。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 创作及选题面板 | 使用选题预填并创建稿件 | 主旨与来源需人工复核 |
| 本地稿件记录 | 关联材料、写作输入与重写来源 | 已创建不代表正文生成 |
| 绘图后台 | 领取图片任务并归档 | 已启动不代表有可用资产 |
| 发布记录与技能 | 查看本地记录，单独处理入远程草稿箱 | 对外流程需有效账号授权与远端回读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 插件能力与 connection | 是 | 客户端槽位与数据路由 | 界面或数据能力无法挂载 |
| Python 与工作区可写 | 对数据层必需 | 任务、草稿和资产的本地处理 | 命令失败或不可落盘 |
| 公众号账号、网络与授权 | 仅外部渠道 | 上传并在需要时发布 | 本地稿件仍可单独评估 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 运营者在隔离环境核对固定源码包身份和宿主接入 | 侧栏与选题载入 |
| 写稿 | 使用虚构素材创建一次草稿并启动写作 | 可关联实际文件，失败保留草稿及记录 |
| 停止或移交 | 核对文本和来源后人工导出 | 试稿不要求进入外部流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 环境、模型及空间未量化 | 核对包、运行时、工作区 | 发行包名待核实 |
| 持续使用 | 第三方与模型费用未实测 | 审稿、状态和内容核对 | 本地与外部是不同账 |
| 失败恢复 | 重复生成可能消耗模型 | 检查当前任务与现存稿件 | 并发和异常恢复未运行 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 选题交接 | 预填与草稿关联 | 净节时和质量 |
| 重写保护 | 另建条目关联原稿 | 实际任务恢复时长 |
| 外部发布 | 单独发布脚本处理模式 | 具体账号和远端状态 |

> **思考**：草稿保存与写作投递可能分别失败，其余行业渠道也有独立状态。发布管理读本地记录，远端草稿与正式发布需要分别查外部回执；固定包名还与文档安装名不同。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：选题配置保留到草稿 ID，写作投递及关联资料由这个 ID 串联；重写分支再建稿保护原稿。[Q01](#research-q01) [Q02](#research-q02)

客户端在写作投递失败时保留新建草稿。重写另产生 ID 并保存重写来源，为后续追踪提供具体关联。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

草稿保存与写作投递可能分别失败，其余行业渠道也有独立状态。发布管理读本地记录，远端草稿与正式发布需要分别查外部回执；固定包名还与文档安装名不同。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

计划使用者可先观察固定安装来源。环境核对后只用一条虚构选题测试可复查文本，保留原稿和资料，完成前不把任务排队或草稿创建视为发稿。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查宿主路由、创作、绘图和发布边界。完成效果、真实渠道、安装发行和并发恢复均无本轮执行证据。

- 已检查：作者 README、包清单、源码路径 lib/client.js、lib/index.js、tools/workbench-db.py、package.json、README.md、skills/aws-wechat-article-publish/SKILL.md、skills/aws-wechat-article-publish/scripts/publish.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：针对一条选题到草稿、后台绘图和发布边界做源码抽读；未核实全部榜单、绘图供应商、微信权限或真实运行。
- 下一步：用同一份虚构选题对照手工模板和工作台，比较重复输入、草稿丢失、状态误判、等待和返工，不触发任何外部发布。[Q04](#research-q04)

**分析版本**

- **仓库**：[wm-1688/dsh-workbench](https://github.com/wm-1688/dsh-workbench)
- **版本号**：0.2.7（[固定提交 c07534a](https://github.com/wm-1688/dsh-workbench/tree/c07534ab4d66735c31f81c47fd740415e43682a3)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证方向是展示写作及绘图在保存、调度、实际完成之间的可核对凭据，减少操作者误以为有成稿或重跑时丢失位置。[Q04](#research-q04)

用同一份虚构选题对照手工模板和工作台，比较重复输入、草稿丢失、状态误判、等待和返工，不触发任何外部发布。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 529 | 50827 | — | — | 737814 |
| .js | source | 4 | 23668 | 15865 | 7187 | — |
| .md | example | 10 | 357 | — | — | 3376 |
| .cjs | source | 1 | 53 | 52 | 1 | — |
| .md | test | 1 | 37 | — | — | 629 |

</details>

**活跃度**

[![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/wm-1688/dsh-workbench/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/wm-1688/dsh-workbench/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：公众号编辑能否在 DSH 工作台将已选材料交接为可复核初稿，并区分本地任务与外部结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 把已选素材交给写作时，侧栏具体承接了什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

目标是每周反复写公众号稿件、需从备选选题带着观点和材料开始的编辑。原流程可在文档中保存选题，另开对话并重填参数；这一包先在宿主侧栏注册一个入口，把标题、材料、观点、角度和技能装进同一个创作配置。创建草稿时，后端把原内容和技能输入交给数据层，客户端读回草稿 ID 及技能后再向会话投递写作提示。本地草稿记录、写作投递和实际文章生成是不同阶段。关联字段能减少重复填表；只以文章文件、草稿记录与必要来源一致作为交付。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:10894-10915](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/client.js#L10894-L10915)

主区按工作台注册子页面，侧栏只有一个入口。

<details>
<summary>查看原文（22行）</summary>

```text
		// layout：切换子工作台要用 ctx.layout.selectPanel(id)。
		// 它是 @deepseek-ai/dsh-client-ui-layout 提供的服务，
		// 不写进 inject 就拿不到（插件管理器的 inject 里也有它）。
		const inject = ['slots', 'remote', 'remote.session', 'layout']

		function apply(ctx) {
			// main 槽位：每个子工作台注册自己的面板（切标签时用到）。
			APPS.forEach((app) => {
				ctx.slots.inject('main', () => ctx.slots.register(
					{ name: 'main', key: app.key, label: app.label }, makeApp(app, ctx)))
			})
			// 侧边栏：**只注册一个入口**。
			// DSH 的 sidebar.panellist 是平级列表，没有父子层级字段，
			// 注册三个图标就是三个并列项。要「一个工作台、三个子面板」，
			// 只能在这里收成一个，内部用顶部标签切。
			// id 用 gzh —— 那是默认落地的子应用，点图标先进公众号台。
			ctx.slots.inject('sidebar.panellist', () => ctx.slots.register(
				{ name: 'sidebar.panellist', id: 'gzh', label: APP_GROUP.label, order: 100 },
				Icon(APP_GROUP)))
		}

		return { name: 'dsh-workbench', inject, apply }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:10190-10211](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/client.js#L10190-L10211)

选题带入主题、主张、角度和技能。

<details>
<summary>查看原文（22行）</summary>

```text
						theme: topic.best_title || topic.title || '',
						materials: parts.join('\n\n'),
						// 核心角度：2026-11-10 改回以 viewpoint（作者观点）为主。
						// 原来的顺序是 public_theme 优先，理由是「viewpoint 全空」——
						// 但那是在绕 bug：提示词根本没问 viewpoint。
						// public_theme 是命题（属于哪个话题），不是主张（作者站哪边）。
						// 用命题顶替主张，写出来就是资讯整理，必然发散。
						requirement: topic.viewpoint || topic.public_theme || '',
						// 主论点：2026-11-10 新增，独立于「核心角度」。
						// 核心角度是「从哪看」，主论点是「要说什么」——两件事。
						// 只有主论点会被当成全文唯一方向标：每节为它服务、结尾回扣它。
						thesis: topic.viewpoint || '',
						// 切入角度独立取值，不再用 public_theme 顶替
						angle: topic.angle || '',
						// 带上赛道与技能，创作台要回显
						skill: topic.skill || '',
						// 结构类型带进配置，写作时 structureRulesText 会把它标成「本篇选它」
						structureType: topic.structure_type || '',
						topicRole: topic.topic_role || ''
					})
					// 直接切到创作台，让人看到左侧配置 + 右侧预览
					setMod('创作台')
```

</details>

**依据 3 · 源码核查**：[lib/index.js:933-971](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/index.js#L933-L971)

草稿路由写入来源、配置和材料等字段。

<details>
<summary>查看原文（39行）</summary>

```text
  // 创作库：GET 列表；POST 建草稿 / 回写（状态推进、字数、封面、审稿结果…）
  connection.fetch.register({
    path: '/api/workbench/drafts',
    methods: ['GET', 'POST'],
    requestBody: 'buffered',
    fetch: async (request) => {
      const bad = rejected(request)
      if (bad !== undefined) return json({ ok: false, error: 'unauthorized' }, bad)
      try {
        if (request.method === 'GET') {
          const url = new URL(request.url, 'http://x')
          const status = url.searchParams.get('status') || undefined
          return json(await callDb({ op: 'list-drafts', status }))
        }
        const body = await request.json()
        if (body.action === 'delete') {
          return json(await callDb({ op: 'delete-draft', id: body.id }))
        }
        if (body.action === 'create') {
          // 建草稿：skill 可以前端手工指定（创作配置里选），也可以留空由数据层按赛道自动路由。
          // theme / materials / requirement 是创作配置的三段原文，必须原样透传——
          // 数据层会把它们存进 drafts 表，写作 skill 从表里读，不经过任何摘要改写。
          return json(await callDb({
            op: 'create-draft',
            topicId: body.topicId,
            title: body.title,
            digest: body.digest,
            viewpoint: body.viewpoint,
            track: body.track,
            skill: body.skill,
            skillClass: body.skillClass,
            theme: body.theme,
            materials: body.materials,
            requirement: body.requirement,
            config: body.config
          }))
        }
        // 其余按回写处理（status / words / path / cover / digest / reviewIssues…）
        return json(await callDb(Object.assign({ op: 'set-draft' }, body)))
```

</details>

**依据 4 · 源码核查**：[lib/client.js:10278-10305](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/client.js#L10278-L10305)

保存后触发写作；投递失败明确保留草稿。

<details>
<summary>查看原文（28行）</summary>

```text
						await Promise.all([reloadTopics(), reloadDrafts()])
						setDraftCfg(null)
						try {
							await triggerAgent(ctx.remote, null, writingPrompt({
								id: res.id, title: res.title,
								theme: cfg.theme, requirement: cfg.requirement,
								// 新建草稿这条路径也要传，否则新稿永远是「没有主论点」的老样子
								thesis: cfg.thesis, topicId: cfg.topicId,
								materials: cfg.materials,
								structureType: cfg.structureType,
								skill: res.skill, skillClass: res.skillClass,
								words: cfg.config && cfg.config.words,
								styleCode: cfg.config && cfg.config.styleCode,
								styleName: cfg.config && cfg.config.styleName,
								styleBody: cfg.config && cfg.config.styleBody,
								skeleton: cfg.config && cfg.config.skeleton
							}))
							flash('已开始创作：' + res.skill + '（' + res.skillClass + ' 类）' +
								(cfg.config && cfg.config.styleName ? '｜风格 ' + cfg.config.styleName : ''))
						} catch (terr) {
							const msg = String((terr && terr.message) || terr)
							flash(msg.startsWith('COOLDOWN')
								? ('草稿已建：会话正在跑，' + (msg.split(':')[1] || '稍') + ' 秒后再点，或先停止那一轮')
								: '草稿已建，但触发写作失败：' + msg)
						}
						return res        // 返回新建结果（含 id），创作台靠它启动轮询
					} catch (err) {
						flash('建草稿失败：' + String((err && err.message) || err))
```

</details>

#### 缺口

- 没有编辑实务对照，也未加载真实宿主
  **影响**：不能从预填推断节省时间或写作质量
  **进一步探讨**：用同一虚构素材从选题到草稿核对独立文件和填写次数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地排队、重写和绘图有哪些状态可能只完成一半？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主 connection 路由用子进程 stdin 储送 JSON 到 Python CLI，再取 stdout 的最后非空行作结果；SQLite 放在工作区。主题队列支持指定任务或最早待办，取出后标 running。其固定分支先查再按 ID 更新，不能据此认定不同进程并发领取只会发生一次。前端观察任务忙时不再启动一轮；写作重试的重写分支创建新草稿并保存原 ID 关联，旧稿避免被提前清空。绘图在标记领取后启动 detached 生成器，响应中的 PID 表示请求发出，后续需从轮询与资产列表取出真正结果。缺解释器、投递失败或图像进程提前退出应先核查现存状态，不能只把按钮再点一次。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:208-229](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/index.js#L208-L229)

Python 候选及 stdin、JSON 解析和失败路径。

<details>
<summary>查看原文（22行）</summary>

```text
async function callDb(request) {
  let lastError
  for (const python of PY_CANDIDATES) {
    try {
      const { stdout } = await execFileStdin(
        python,
        ['-X', 'utf8', DB_SCRIPT, 'api'],
        { timeout: 20000, windowsHide: true, maxBuffer: 16 * 1024 * 1024 },
        JSON.stringify(request)
      )
      const line = stdout.trim().split('\n').filter(Boolean).pop() ?? '{}'
      return JSON.parse(line)
    } catch (error) {
      lastError = error
      if (error && typeof error.stdout === 'string' && error.stdout.trim()) {
        try {
          return JSON.parse(error.stdout.trim().split('\n').filter(Boolean).pop())
        } catch { /* 继续换候选 */ }
      }
    }
  }
  throw lastError ?? new Error('workbench: no python interpreter found')
```

</details>

**依据 2 · 源码核查**：[tools/workbench-db.py:29-42](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/tools/workbench-db.py#L29-L42)

工作区数据库位置和 WAL。

<details>
<summary>查看原文（14行）</summary>

```text
HERE = os.path.dirname(os.path.abspath(__file__))
PLUGIN = os.path.dirname(HERE)
import ws_path as _ws
# 工作区解析：开发环境用 PLUGIN/..，安装环境用 PLUGIN 自己。
# 详见 ws_path.py 顶部说明（2026-11-08 打包验证时修）。
WORKSPACE = _ws.ensure_workspace(PLUGIN)
DATA_DIR = os.path.join(WORKSPACE, "workbench")
DB_PATH = os.path.join(DATA_DIR, "workbench.db")
EXPORT_PATH = os.path.join(PLUGIN, "lib", "db.snapshot.json")
MATERIALS_PATH = os.path.join(PLUGIN, "lib", "materials.snapshot.json")

SCHEMA = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
```

</details>

**依据 3 · 源码核查**：[tools/workbench-db.py:1643-1663](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/tools/workbench-db.py#L1643-L1663)

查询 pending 与更新 running 的两步操作。

<details>
<summary>查看原文（21行）</summary>

```text
        elif op == "take-job":
            # 取一条待分析任务。给 id 就精确取那条（用户在界面上点的那条），否则 FIFO。
            jid = req.get("id")
            if jid:
                row = conn.execute(
                    "SELECT * FROM topic_jobs WHERE id=? AND status='pending'", (jid,)).fetchone()
            else:
                row = conn.execute(
                    "SELECT * FROM topic_jobs WHERE status='pending' ORDER BY id LIMIT 1").fetchone()
            if row is None:
                out = {"ok": True, "job": None}
            else:
                conn.execute("UPDATE topic_jobs SET status='running', updated_at=? WHERE id=?",
                             (now(), row["id"]))
                conn.commit()
                out = {"ok": True, "job": dict(row)}
        elif op == "fail-job":
            conn.execute("UPDATE topic_jobs SET status='failed', error=?, updated_at=? WHERE id=?",
                         (req.get("error") or "", now(), req.get("id")))
            conn.commit()
            out = {"ok": True}
```

</details>

**依据 4 · 源码核查**：[lib/client.js:10217-10249](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/client.js#L10217-L10249)

重写新建草稿并保留原稿关联。

<details>
<summary>查看原文（33行）</summary>

```text
				const startDraft = async (cfg) => {
					setPending((p) => Object.assign({}, p, { draft: true, draftId: cfg.draftId || 'new' }))
					try {
						// 重新生成 = 新建一篇（2026-11-13 改）。
						//
						// 原来这里是「原地回写 + 清产出 + 让 Agent 重写」，
						// 但 Agent 写回是异步的，任何失败都留下空稿，
						// 加了备份和回滚也只是兜底，治不了根。
						//
						// 现在老稿一字不动，新稿另起一条，标题后缀「· 重写」。
						// 最坏情况只是新稿没生成，不影响已有内容。
						let res = null
						if (cfg.draftId) {
							const baseTitle = String(cfg.title || cfg.theme || '未命名').trim()
							res = await apiPost('/api/workbench/drafts', {
								action: 'create',
								topicId: cfg.topicId || null,
								// 标题加后缀，列表里能一眼分清哪篇是哪篇
								title: baseTitle + ' · 重写',
								theme: cfg.theme,
								materials: cfg.materials,
								requirement: cfg.requirement,
								viewpoint: cfg.thesis || cfg.requirement,
								track: cfg.genre,
								skill: cfg.skill,
								skillClass: cfg.skillClass,
								config: Object.assign({}, cfg.config || {}, {
									structureType: cfg.structureType || '',
									topicRole: cfg.topicRole || '',
									// 记下它是从哪一篇重写来的，方便对照
									rewriteOf: cfg.draftId
								})
							})
```

</details>

**依据 5 · 源码核查**：[lib/index.js:1544-1564](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/index.js#L1544-L1564)

绘图领取后才启动，返回任务标识和 PID。

<details>
<summary>查看原文（21行）</summary>

```text
  // 4) 真正出图。**这一步是异步的**：单张 30–70 秒，不能挂在请求里等。
  //    起一个后台进程，界面靠轮询 image-jobs 看状态。
  connection.fetch.register({
    path: '/api/workbench/image-run',
    methods: ['POST'],
    requestBody: 'buffered',
    fetch: async (request) => {
      const bad = rejected(request)
      if (bad !== undefined) return json({ ok: false, error: 'unauthorized' }, bad)
      try {
        const body = await request.json()
        const jobId = Number(body.jobId || 0)
        if (!jobId) return json({ ok: false, error: 'jobId required' }, 400)
        const taken = await callImageDb({ op: 'image-take', jobId })
        if (!taken.ok) return json(taken, 400)
        const pid = spawnImageGenerator(jobId)
        return json({ ok: true, jobId, pid })
      } catch (error) {
        return json({ ok: false, error: String((error && error.message) || error) }, 500)
      }
    }
```

</details>

**依据 6 · 源码核查**：[lib/index.js:1393-1403](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/index.js#L1393-L1403)

读取绘图任务、资产与可选用量。

<details>
<summary>查看原文（11行）</summary>

```text
        if (request.method === 'GET') {
          const u = new URL(request.url, 'http://x')
          const jobId = u.searchParams.get('id')
          const reaped = await reapStaleImageJobs()
          const jr = await callImageDb({ op: 'image-list-jobs', limit: 60 })
          const ar = await callImageDb(jobId
            ? { op: 'image-list-assets', jobId: Number(jobId), limit: 40 }
            : { op: 'image-list-assets', limit: 120 })
          let usage = null
          try { usage = await callImageDb({ op: 'image-usage' }) } catch { /* 用量拿不到不算失败 */ }
          return json({ ok: true, jobs: jr.jobs || [], assets: ar.assets || [], usage, reaped })
```

</details>

#### 缺口

- 未实测同时领取与后台进程终止后的恢复
  **影响**：不能证明状态更新、生成和资产归档恰好一次
  **进一步探讨**：在隔离数据目录模拟重复开始/途中退出，核对队列、文件和资产三方记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地发布页、微信草稿箱和对外发布如何区分？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

固定清单包名为 dsh-workbench 且 private，README 所述 npm 名为 dsh-moyu-workbench。源码只支持确认工作区组件身份，不能把文档名当作已核实的这个固定包分发。数据层需要宿主 connection 与 Python，连接服务不存在时不注册。Web 发布管理路由只读取本地记录；随包发布技能另用微信接口上传 HTML 与图片。脚本把发布模式缺省为入外部草稿箱，另有禁用外发和异步提交发布两个路径。账号、网络、内容与图片授权属于外发流程。只想本地试稿的人应在这个阶段结束，而不根据本地草稿标记推断外部成功。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-15](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/package.json#L1-L15)

固定包名、private 与 Web/宿主导出。

<details>
<summary>查看原文（15行）</summary>

```text
{
  "name": "dsh-workbench",
  "version": "0.2.7",
  "private": true,
  "description": "墨鱼创作工作台 · 公众号选题→写稿→审稿→排版→配图→发布，加绘图工作台",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": {
      "default": "./lib/index.js"
    },
    "./client": {
      "default": "./lib/client.js"
    },
    "./locale/*.json": "./locale/*.json",
```

</details>

**依据 2 · 作者声明**：[README.md:1-8](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/README.md#L1-L8)

文档展示另一 npm 包名和公众号场景。

```text
# dsh-moyu-workbench · 墨鱼创作工作台

**当前版本：`0.2.7`**　[![npm](https://img.shields.io/npm/v/dsh-moyu-workbench.svg)](https://www.npmjs.com/package/dsh-moyu-workbench)

DeepSeek Harness（DSH）桌面端插件，给公众号作者用：从找选题到发进草稿箱，一条龙。

装上之后，DSH 左边会多出一个「墨鱼创作工作台」。点进去就能一路做下来，
不用在对话框里反复贴素材、来回改。
```

**依据 3 · 源码核查**：[lib/index.js:729-747](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/index.js#L729-L747)

宿主 connection 缺失会退出；直接依赖连接层承载请求。

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(ctx) {
  const connection = ctx.get('connection')
  if (connection?.fetch?.register === undefined) {
    ctx.logger?.warn?.('dsh-workbench: connection.fetch 不可用，数据层路由未挂载')
    return
  }

  /** 准入校验：连接层已鉴权，这里再查一次作为防御（签名不匹配时不阻断）。
   *  这个函数被下面 21 条路由的第一行调用，删掉它会让所有路由抛 ReferenceError，
   *  表现为整站 400。2026-11-16 就因为清理无用代码时误删了它，导致生图台和热榜全部 400。
   */
  const rejected = (request) => {
    try {
      const verdict = connection.admit(request)
      return verdict && verdict.rejection !== undefined ? verdict.rejection : undefined
    } catch {
      return undefined
    }
  }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:978-991](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/index.js#L978-L991)

发布管理端点只读本地数据库。

<details>
<summary>查看原文（14行）</summary>

```text
  // 发布管理：先只读
  connection.fetch.register({
    path: '/api/workbench/publishes',
    methods: ['GET'],
    requestBody: 'buffered',
    fetch: async (request) => {
      const bad = rejected(request)
      if (bad !== undefined) return json({ ok: false, error: 'unauthorized' }, bad)
      try {
        return json(await callDb({ op: 'list-publishes' }))
      } catch (error) {
        return json({ ok: false, error: String(error?.message ?? error) }, 500)
      }
    }
```

</details>

**依据 5 · 作者声明**：[skills/aws-wechat-article-publish/SKILL.md:23-31](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/skills/aws-wechat-article-publish/SKILL.md#L23-L31)

作者声明账号依赖与远端材料上传。

```text
## 能力披露（Capabilities）

本 skill 调 `publish.py` **直连微信公众号官方 API** 发布图文。**会把本篇 `article.html` 与 `imgs/*` 文件作为 POST body 上传到微信服务器。**

- **凭证读取**：`aws.env` 的 `WECHAT_{N}_APPID` / `WECHAT_{N}_APPSECRET`（多槽位，N≥1）
- **凭证外发**：`APPID` / `APPSECRET` 以 query string 发给 `api.weixin.qq.com/cgi-bin/token` 换 `access_token`；后续请求带 `access_token`。微信返回的 token 只在进程内存短期缓存，**不落盘**
- **内容外发**：封面与正文插图以 multipart 发给 `material/add_material`；`article.html` 正文与标题/摘要以 JSON POST 发给 `draft/add`、`freepublish/submit`
- **网络目标**：默认 `api.weixin.qq.com`；可用 `WECHAT_{N}_API_BASE` / `config.yaml.wechat_api_base` 自配反代
- **文件读**：`.aws-article/config.yaml`、`aws.env`、本篇 `article.yaml`、`article.html`、`imgs/*`
```

**依据 6 · 源码核查**：[skills/aws-wechat-article-publish/scripts/publish.py:1055-1076](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/skills/aws-wechat-article-publish/scripts/publish.py#L1055-L1076)

本地不调用外部服务、默认草稿、异步发布分支的入口。

<details>
<summary>查看原文（22行）</summary>

```text
        _draft_wechat_slot = None
        cfg = load_repo_config()
        pe = errors_for_publish_method(cfg)
        if pe:
            for line in pe:
                print(f"[ERROR] {line}", file=sys.stderr)
            return 1
        pm = str(cfg.get("publish_method") or "draft").strip().lower() or "draft"
        if pm == "none":
            if args.publish:
                _info("已忽略 --publish：config.yaml 中 publish_method 为 none。")
            _info("publish_method: none — 不调用微信 API，不执行发布或草稿上传。")
            _ok("已按配置跳过 publish.py full（可继续本地写稿/排版等）")
            return 0
        if pm not in ("draft", "published"):
            print(
                f"[ERROR] config.yaml 中 publish_method 须为 draft、published 或 none，当前: {pm!r}",
                file=sys.stderr,
            )
            return 1
        do_publish = bool(args.publish) or (pm == "published")
        ws = cfg.get("wechat_publish_slot")
```

</details>

#### 缺口

- 未核实 npm 对应版本和微信账号范围
  **影响**：安装可达性或外发成功不应由文档推断
  **进一步探讨**：先核对实际来源与宿主，单独获得账号授权后才做外部渠道验收

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样保留退出路径并检验草稿交接收益？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

成本集中在先准备可用的 DSH profile 和 Python、本地持久化及持续人工核验；脚本启动时间、占用与模型费用没有本轮记录。初次只比较一条不含客户信息的选题，从创建稿件到本地核对；不要把绘图或外部发稿当作该样本的一部分。退路是照常使用普通文档和编辑器，停用工作台前以草稿文件、工作区数据库和关联配置检查是否已留档。由同一任务中保存成功但发起写作失败、生成器领走但未有资产的边界推导一个待验证办法：给运营人看到已保存、已调度、已落地的分段记录。用虚构素材、会话不可接单和图像任务失败等场景对照，若误判或额外人工时间不减少就不保留。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:10278-10308](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/client.js#L10278-L10308)

草稿留存与写作投递的独立结果。

<details>
<summary>查看原文（31行）</summary>

```text
						await Promise.all([reloadTopics(), reloadDrafts()])
						setDraftCfg(null)
						try {
							await triggerAgent(ctx.remote, null, writingPrompt({
								id: res.id, title: res.title,
								theme: cfg.theme, requirement: cfg.requirement,
								// 新建草稿这条路径也要传，否则新稿永远是「没有主论点」的老样子
								thesis: cfg.thesis, topicId: cfg.topicId,
								materials: cfg.materials,
								structureType: cfg.structureType,
								skill: res.skill, skillClass: res.skillClass,
								words: cfg.config && cfg.config.words,
								styleCode: cfg.config && cfg.config.styleCode,
								styleName: cfg.config && cfg.config.styleName,
								styleBody: cfg.config && cfg.config.styleBody,
								skeleton: cfg.config && cfg.config.skeleton
							}))
							flash('已开始创作：' + res.skill + '（' + res.skillClass + ' 类）' +
								(cfg.config && cfg.config.styleName ? '｜风格 ' + cfg.config.styleName : ''))
						} catch (terr) {
							const msg = String((terr && terr.message) || terr)
							flash(msg.startsWith('COOLDOWN')
								? ('草稿已建：会话正在跑，' + (msg.split(':')[1] || '稍') + ' 秒后再点，或先停止那一轮')
								: '草稿已建，但触发写作失败：' + msg)
						}
						return res        // 返回新建结果（含 id），创作台靠它启动轮询
					} catch (err) {
						flash('建草稿失败：' + String((err && err.message) || err))
						return null
					} finally {
						setPending((p) => { const n = Object.assign({}, p); delete n.draft; delete n.draftId; return n })
```

</details>

**依据 2 · 源码核查**：[tools/workbench-db.py:29-42](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/tools/workbench-db.py#L29-L42)

退路需单独保存文件与工作区数据库。

<details>
<summary>查看原文（14行）</summary>

```text
HERE = os.path.dirname(os.path.abspath(__file__))
PLUGIN = os.path.dirname(HERE)
import ws_path as _ws
# 工作区解析：开发环境用 PLUGIN/..，安装环境用 PLUGIN 自己。
# 详见 ws_path.py 顶部说明（2026-11-08 打包验证时修）。
WORKSPACE = _ws.ensure_workspace(PLUGIN)
DATA_DIR = os.path.join(WORKSPACE, "workbench")
DB_PATH = os.path.join(DATA_DIR, "workbench.db")
EXPORT_PATH = os.path.join(PLUGIN, "lib", "db.snapshot.json")
MATERIALS_PATH = os.path.join(PLUGIN, "lib", "materials.snapshot.json")

SCHEMA = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1544-1564](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/lib/index.js#L1544-L1564)

后台成功响应未必产生资产。

<details>
<summary>查看原文（21行）</summary>

```text
  // 4) 真正出图。**这一步是异步的**：单张 30–70 秒，不能挂在请求里等。
  //    起一个后台进程，界面靠轮询 image-jobs 看状态。
  connection.fetch.register({
    path: '/api/workbench/image-run',
    methods: ['POST'],
    requestBody: 'buffered',
    fetch: async (request) => {
      const bad = rejected(request)
      if (bad !== undefined) return json({ ok: false, error: 'unauthorized' }, bad)
      try {
        const body = await request.json()
        const jobId = Number(body.jobId || 0)
        if (!jobId) return json({ ok: false, error: 'jobId required' }, 400)
        const taken = await callImageDb({ op: 'image-take', jobId })
        if (!taken.ok) return json(taken, 400)
        const pid = spawnImageGenerator(jobId)
        return json({ ok: true, jobId, pid })
      } catch (error) {
        return json({ ok: false, error: String((error && error.message) || error) }, 500)
      }
    }
```

</details>

**依据 4 · 作者声明**：[README.md:204-211](https://github.com/wm-1688/dsh-workbench/blob/c07534ab4d66735c31f81c47fd740415e43682a3/README.md#L204-L211)

文档的本地运行与网络前提。

```text

|项|要求|
|-|-|
|系统|Windows / macOS / Linux|
|Python|3.9 或更高（安装器会自检）|
|DSH|桌面端已安装并至少启动过一次（自带 Node，无需另装）|
|磁盘|约 120 MB（含技能库）|
|网络|安装阶段不需要；使用抓数、配图功能时需要|
```

#### 缺口

- 没有真实恢复演练或用户成本数据
  **影响**：阶段提示的节省属于待测假设
  **进一步探讨**：比较同任务的重复输入、缺稿判断、排障时间与导出一致性

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
