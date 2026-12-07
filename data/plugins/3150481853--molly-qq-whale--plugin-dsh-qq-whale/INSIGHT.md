# QQ Whale

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[732e41f](https://github.com/3150481853/molly-qq-whale/tree/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/3150481853/molly-qq-whale)
<!-- END META -->

> **功能**：在 DSH 接入 QQ 个人对话，提供会话状态、本地记忆和回复诊断。

> **亮点**：[Q01](#research-q01) 区分群聊、私聊和群成员关系，并留下分阶段回复记录。

> **主要限制**：[Q02](#research-q02) 启动挂载、开始生成和真正收到回复各有边界。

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
  - [Q01 · 私聊与测试群为何不能混用历史？](#detail-section-11)
  - [Q02 · 启动、计划回复与实际收到怎样区分？](#detail-section-12)
  - [Q03 · 记忆和依赖落在什么范围？](#detail-section-13)
  - [Q04 · 怎样判断需要安装还是沿用普通对话？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想理解个人对话上下文与实际回复状态的维护者。

使用 QQ 手工对话和本人保留的笔记。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 会话 | 分组保留消息状态 | 非独立权限证明 |
| 诊断 | 启动和回复阶段 | 需要接收端回执 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与已授权通道 | 实际使用必要 | 加载和接收 | 继续普通对话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 观察 | 维护者核对合成日志 | 阶段各自对应 |
| 回读 | 核对会话范围 | 错误时保持原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 宿主与通道 | 授权及存储检查 | 未测 |
| 持续 | 模型与本地记忆 | 检查访问权限 | 费用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 回复状态 | 可辨识日志阶段 | 真实收件准确性 |

> **思考**：[Q02](#research-q02) 启动挂载、开始生成和真正收到回复各有边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 区分群聊、私聊和群成员关系，并留下分阶段回复记录。

[Q02](#research-q02) 实现加载失败时可回查健康记录。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 启动挂载、开始生成和真正收到回复各有边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 优先读本地合成记录，并遵守接收者同意。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持会话、存储及日志，未跑真实账号。

- 已检查：作者 README、包清单、源码路径 plugin/dsh-qq-whale/README.md、plugin/dsh-qq-whale/cordis.patch.yml、plugin/dsh-qq-whale/lib/boot.js、plugin/dsh-qq-whale/lib/engine.js、plugin/dsh-qq-whale/lib/memory.js、plugin/dsh-qq-whale/package.json 及固定范围 inventory；组件：plugin/dsh-qq-whale。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 plugin/dsh-qq-whale v1.2.0 的会话键、启动健康、记忆路径与本地回复日志。未接任何 QQ 账号或实际发消息。
- 下一步：确认启动、授权接收范围和回执。

**分析版本**

- **仓库**：[3150481853/molly-qq-whale](https://github.com/3150481853/molly-qq-whale)
- **版本号**：1.2.0（[固定提交 732e41f](https://github.com/3150481853/molly-qq-whale/tree/732e41fe6fa26f89ccf329d72a90b54cf4b17b23)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证显示会话范围和最后确认回执是否减少误判断。

确认启动、授权接收范围和回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 60 | 41668 | 27057 | 12497 | — |
| .md | source | 3 | 309 | — | — | 4275 |
| .mjs | source | 1 | 132 | 86 | 36 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/3150481853/molly-qq-whale/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/3150481853/molly-qq-whale/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/3150481853/molly-qq-whale/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已获同意的个人 QQ 测试对话中，怎样确认会话、记忆与实际回复各自属于正确对象？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 私聊与测试群为何不能混用历史？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同一联系人在私聊由用户标识索引，群聊历史则由群标识索引。群成员关系单独加人标识。这比依赖模型反复重读全量聊天有清楚的状态分工，但群历史与个人关系的区分不能当账号安全。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-qq-whale/lib/engine.js:1251-1271](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/lib/engine.js#L1251-L1271)

会话与关系键不同。

<details>
<summary>查看原文（21行）</summary>

```text
  conversationKey(ev) {
    if (ev.message_type === 'group') return `group:${ev.group_id}`
    return `private:${ev.user_id}`
  }

  getConversation(key) {
    let c = this.conversations.get(key)
    if (!c) {
      c = { key, history: [], lastUserAt: 0, lastSelfAt: 0, lastProactiveAt: 0 }
      this.conversations.set(key, c)
    }
    return c
  }

  /**
   * 关系记录的键：跟会话 key 不同——群里是"我 vs 这个群员"一条关系，
   * 不是整个群共用一条。同一个人在私聊和群里就是两条关系，这也符合真人。
   */
  relationKey(ev) {
    if (ev.message_type === 'group') return `group:${ev.group_id}:${ev.user_id}`
    return `private:${ev.user_id}`
```

</details>

**依据 2 · 作者声明**：[plugin/dsh-qq-whale/README.md:3-16](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/README.md#L3-L16)

作者说明通道、记忆、控制台。

<details>
<summary>查看原文（14行）</summary>

```text
**A personable QQ channel for DeepSeek Harness.** One fixed persona across sessions, the built-in Jasmine memory system, sticker fights, optional voice, and a local web console that shows what she is doing right now.

`dsh-qq-whale`（中文名「蓝色大肥鱼」）把一只有人设的 QQ 机器人挂进 DeepSeek Harness。人设由你自己写，记忆与表情包存在你自己机器上，长期记忆由内置的「茉莉花记忆系统」负责。

---

## What it actually does

- **QQ I/O over OneBot 11, on SnowLuma.** Connects to SnowLuma's OneBot 11 WebSocket (forward or reverse WS) and speaks in both group and private chats.
- **One persona, held across sessions.** The persona is plain text at `persona/core.md` (shipped as `core.example.md`; the plugin falls back to a built-in default when the file is absent). No fine-tuning, no prompt spaghetti — you write the character sheet.
- **Jasmine memory system（茉莉花记忆系统）.** A built-in long-term memory stack: seven memory shards, RRF recall, a memory graph with two-hop diffusion, weekly letters and a token ledger. Conversations and facts stay under your data directory (`memory/`), encrypted at rest when a key file is supplied. Nothing is uploaded anywhere by this plugin itself.
- **Stickers.** Learns and re-uses images from a local sticker directory; matching is local.
- **Voice (optional).** Sends voice messages when a TTS/ASR endpoint is configured; silently disabled otherwise.
- **Local web console.** A small HTTP panel (default `127.0.0.1:19392`) showing recent messages, memory state, sticker library and runtime health.
```

</details>

#### 缺口

- 未触发真实私聊或群聊。
  **影响**：无法核对实际模型输入有无串用。
  **进一步探讨**：只用合成事件或双方同意的授权样例。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动、计划回复与实际收到怎样区分？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

启动材料无法生成时抛错；实现导入失败会尝试登记健康状态，可能留下装入但不工作的插件。运行时回复日志区分开始、提交、取消和空输出，内存计数重启会清，实际收到仍应由授权接收端核对。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-qq-whale/lib/boot.js:155-171](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/lib/boot.js#L155-L171)

装配和导入实现。

<details>
<summary>查看原文（17行）</summary>

```text
export async function apply(root, rawConfig = {}) {
  const rev = `${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`

  let genDir
  try {
    genDir = materialize(rev)
  } catch (err) {
    throw new Error(`dsh-qq-whale: 生成实现副本失败（rev=${rev}）：${err?.stack || err}`)
  }

  const entry = path.join(genDir, 'main.js')
  const url = new URL(`file://${entry.replace(/\\/g, '/')}`).href

  let mod
  try {
    mod = await import(url)
  } catch (err) {
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-qq-whale/lib/boot.js:175-196](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/lib/boot.js#L175-L196)

实现失败登记且可能未启用能力。

<details>
<summary>查看原文（22行）</summary>

```text
     * 这里是「实现层整体加载失败」——一个模块的错误都不许让宿主把整个插件
     * 静默跳过。做法：把失败登记进这一代的 module-health（materialize 已经
     * 把 module-health.js 一起复制过来了），写死一条错误日志，然后把状态挂到
     * root 上供同进程排查，**不再往外抛**（抛了宿主会记 fiber._error，
     * 但整个插件也不激活，连 /state 都看不到）。
     *
     * 代价要说清：main.js 挂了的话，插件会「挂载但什么也不做」。这仍然比
     * 「静默跳过 + 没有任何登记」可查——root.get('qqWhaleHealth') 能看到
     * failed 里的完整堆栈。要拆分阶段真正的固定做法是把 main 的装配拆成
     * 多个独立模块，届时这里只剩下薄薄一层。
     */
    let health = null
    try {
      health = await import(new URL(`file://${path.join(genDir, 'module-health.js').replace(/\\/g, '/')}`).href)
    } catch {
      health = null
    }
    try {
      health?.registerFailed?.({ name: 'main', error: String(err?.stack || err) })
      const snap = health?.snapshot?.() || { expected: ['main'], loaded: [], missing: ['main'], failed: [{ name: 'main', error: String(err?.stack || err) }], reloadAt: Date.now(), build: null }
      root?.set?.('qqWhaleHealth', snap)
      root?.logger?.('qq-whale')?.error?.(`dsh-qq-whale 实现层加载失败（${url}）：${err?.stack || err}`)
```

</details>

**依据 3 · 源码核查**：[plugin/dsh-qq-whale/lib/engine.js:1441-1463](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/lib/engine.js#L1441-L1463)

保存并计数不同回复阶段。

<details>
<summary>查看原文（23行）</summary>

```text
  traceReply(convKey, stage, extra = null) {
    try {
      if (!Array.isArray(this.replyTrace)) this.replyTrace = []
      const rec = {
        at: new Date(this.now()).toLocaleString('sv-SE', { hour12: false }),
        key: String(convKey || ''),
        stage,
        ...(extra && typeof extra === 'object' ? extra : {}),
      }
      this.replyTrace.push(rec)
      if (this.replyTrace.length > 30) this.replyTrace.splice(0, this.replyTrace.length - 30)
      // 计数（重启会清零，长期看 jsonl）
      try {
        if (this.stats) {
          if (stage === 'start') this.stats.replyStarts = (this.stats.replyStarts || 0) + 1
          else if (stage === 'delivered') this.stats.replyDelivered = (this.stats.replyDelivered || 0) + 1
          else if (stage === 'aborted') this.stats.replyAborted = (this.stats.replyAborted || 0) + 1
          else if (stage === 'model-null') this.stats.modelNull = (this.stats.modelNull || 0) + 1
          else if (stage === 'skip-echo') this.stats.skipEcho = (this.stats.skipEcho || 0) + 1
        }
      } catch {}
      this.persistTrace(rec)
    } catch {}
```

</details>

#### 缺口

- 未验证接收端与日志一致性。
  **影响**：任何一侧的状态不能代替收件。
  **进一步探讨**：用无外部发送的合成回执对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 记忆和依赖落在什么范围？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

作者说明需要独立 OneBot 11 账号桥。本地记忆保存于账号命名的目录，索引、归档和主资料文件分别组织；文件按账号分组仍需要核对访问及保留规则。对于人际上下文，只在本人授权范围内比较，不把本地目录说成端到端保密。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-qq-whale/lib/memory.js:447-465](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/lib/memory.js#L447-L465)

记忆文件按账号分组。

<details>
<summary>查看原文（19行）</summary>

```text
    this.shardDir = path.join(dir, this.account)
    this.indexFile = path.join(this.shardDir, 'index.json')
    /*
     * P1-3 归档簿：prune 挤出去的、以及烂到底的老 event/meme 都写这里，
     * **不物理删除**（出事要能人工复原）。它跟分片放同一个账号目录下，
     * 这样换号也不会串库；加密开着就跟分片一样走密文信封。
     */
    this.archiveFile = path.join(this.shardDir, '_archive.json')
    this.archiveCount = 0
    this._archiveList = []
    this._archiveIds = new Set()
    this._archiveOk = true
    // 老的单文件布局：只在「首次迁移」和「迁移后存档」时用到，正常读写全在分片里
    this.file = path.join(dir, 'memory.json')
    this.legacyFile = path.join(dir, '_legacy-memory.json')
    this.mdFile = path.join(this.shardDir, 'memory.md')
    this.mdEncFile = path.join(this.shardDir, 'memory.md.enc')
    this.poolFile = poolFile || path.join(this.shardDir, 'memory-pool.json')
    this.entries = []
```

</details>

**依据 2 · 作者声明**：[plugin/dsh-qq-whale/README.md:68-82](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/README.md#L68-L82)

作者说明通道和本机文件。

<details>
<summary>查看原文（15行）</summary>

````text
- DeepSeek Harness with the plugin host (`@deepseek-ai/dsh-*` 0.2.x is what this release was tested against).
- Node.js 20+ (the host's own runtime is fine).
- A QQ account driven by [SnowLuma](https://github.com/snowluma/snowluma)'s OneBot 11 backend — this plugin does not log into QQ by itself.
- **Optional** for the vector + reranker upgrade: Python 3.10+ with `torch` and `transformers`, plus two local models (`bge-small-zh-v1.5` ≈92MB, `bge-reranker-base` ≈1.1GB). Without them recall falls back to keyword-only and nothing breaks.
  ```bash
  python tools/embed-server.py --port 8791 --models /path/to/models   # 需要 <models>/bge-small-zh-v1.5 与 <models>/bge-reranker-base
  ```
  The plugin tries to start this service itself; `MOLLY_EMBED_OFF=1` disables it entirely.
- **Memory tuning notes:** see [`docs/MEMORY-OPTIMIZATION.md`](docs/MEMORY-OPTIMIZATION.md) — every lesson there came from a real failure (relative-date normalization at 0–5 a.m., "plan vs happened", why a reranker can't rescue a candidate that never entered the pool, why two processes writing the same shards silently overwrite each other, and so on).

**No npm dependencies.** This package uses Node built-ins only, deliberately: a plugin installed into someone's host should not drag a dependency tree into it.

## Not included

The repository ships sample configuration and an example persona only. Real memory databases, sticker libraries, persona files and credentials stay on the operator's machine and are gitignored.
````

</details>

#### 缺口

- 未核对实际格式回收、权限和模型传输。
  **影响**：无法确定保留时间或所有模型可见数据。
  **进一步探讨**：用无隐私内容的隔离目录读写。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断需要安装还是沿用普通对话？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先以合成输入比较手工记录和本地日志，确认私聊上下文、是否实际生成及收件结果。授权、记忆归属或送达无法审查时沿用普通对话。可验证在记录旁显示会话作用域和已确认回执，能否降低错发判断。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-qq-whale/lib/engine.js:1251-1271](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/lib/engine.js#L1251-L1271)

可回查会话范围。

<details>
<summary>查看原文（21行）</summary>

```text
  conversationKey(ev) {
    if (ev.message_type === 'group') return `group:${ev.group_id}`
    return `private:${ev.user_id}`
  }

  getConversation(key) {
    let c = this.conversations.get(key)
    if (!c) {
      c = { key, history: [], lastUserAt: 0, lastSelfAt: 0, lastProactiveAt: 0 }
      this.conversations.set(key, c)
    }
    return c
  }

  /**
   * 关系记录的键：跟会话 key 不同——群里是"我 vs 这个群员"一条关系，
   * 不是整个群共用一条。同一个人在私聊和群里就是两条关系，这也符合真人。
   */
  relationKey(ev) {
    if (ev.message_type === 'group') return `group:${ev.group_id}:${ev.user_id}`
    return `private:${ev.user_id}`
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-qq-whale/lib/engine.js:1441-1463](https://github.com/3150481853/molly-qq-whale/blob/732e41fe6fa26f89ccf329d72a90b54cf4b17b23/plugin/dsh-qq-whale/lib/engine.js#L1441-L1463)

可独立核查阶段。

<details>
<summary>查看原文（23行）</summary>

```text
  traceReply(convKey, stage, extra = null) {
    try {
      if (!Array.isArray(this.replyTrace)) this.replyTrace = []
      const rec = {
        at: new Date(this.now()).toLocaleString('sv-SE', { hour12: false }),
        key: String(convKey || ''),
        stage,
        ...(extra && typeof extra === 'object' ? extra : {}),
      }
      this.replyTrace.push(rec)
      if (this.replyTrace.length > 30) this.replyTrace.splice(0, this.replyTrace.length - 30)
      // 计数（重启会清零，长期看 jsonl）
      try {
        if (this.stats) {
          if (stage === 'start') this.stats.replyStarts = (this.stats.replyStarts || 0) + 1
          else if (stage === 'delivered') this.stats.replyDelivered = (this.stats.replyDelivered || 0) + 1
          else if (stage === 'aborted') this.stats.replyAborted = (this.stats.replyAborted || 0) + 1
          else if (stage === 'model-null') this.stats.modelNull = (this.stats.modelNull || 0) + 1
          else if (stage === 'skip-echo') this.stats.skipEcho = (this.stats.skipEcho || 0) + 1
        }
      } catch {}
      this.persistTrace(rec)
    } catch {}
```

</details>

#### 缺口

- 无真实消息准确率和恢复结果。
  **影响**：采用只建议观察。
  **进一步探讨**：人工确认两个合成对话的同一事件。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
