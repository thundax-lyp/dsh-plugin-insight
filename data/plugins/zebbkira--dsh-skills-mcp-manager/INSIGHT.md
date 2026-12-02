# DSH Skills MCP Manager

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[ab57b1c](https://github.com/zebbkira/dsh-skills-mcp-manager/tree/ab57b1c4265e13008b108de460a71680f3366223)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zebbkira/dsh-skills-mcp-manager) [![npm 30d 968](https://img.shields.io/static/v1?label=npm+30d&message=968&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zebbkira/dsh-skills-mcp-manager) [![最新发布 2026-08-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zebbkira/dsh-skills-mcp-manager)
<!-- END META -->

> **功能**：在 DSH Web 设置中管理技能与已授权 MCP 服务，并反映存储和连接状态。

> **亮点**：[Q01](#research-q01) 设置可观察连接，并释放停用服务。

> **主要限制**：[Q02](#research-q02) 管理路由、文件和持久配置怎样治理？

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
  - [Q01 · 管理界面怎样改变手工维护技能和 MCP 的流程？](#detail-section-11)
  - [Q02 · 管理员使用会产生哪些文件和连接副作用？](#detail-section-12)
  - [Q03 · 怎样判断集中管理节省维护且可恢复？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 本机维护多项已审查技能与 MCP。

人工维护技能目录及 MCP 配置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能管理 | 整理可用技能 | 验证目录与权限 |
| MCP 管理 | 使连接状态可见 | 检查远端和本地配置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 设置、路由及 MCP 客户端 | 是 | 显示并管理连接 | 手工维护 |
| 已审核的技能和端点 | 是 | 控制本机与出站范围 | 停止试用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 操作者比较同一允许的服务 | 登记与状态一致 |
| 退出 | 停用并核配置 | 移除连接与残留变更 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 启动 | 本机工具与网络 | 核权限和状态 | 未实测 |
| 维护 | 配置和文件 | 核对退出与恢复 | 共享影响未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| MCP 可用 | 真实连接过程 | 实际成功率 |
| 管理效率 | 统一设置 | 实际节省 |

> **思考**：[Q02](#research-q02) 管理路由、文件和持久配置怎样治理？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 设置可观察连接，并释放停用服务。

配置、文件与连接生命周期分别核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 管理路由、文件和持久配置怎样治理？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 可丢弃环境对照。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，宿主权限和退出未验。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、src/client/index.ts、src/index.ts、src/mcp.ts、src/routes.ts、src/skills.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定插件及普通授权使用。
- 下一步：源码静读。

**分析版本**

- **仓库**：[zebbkira/dsh-skills-mcp-manager](https://github.com/zebbkira/dsh-skills-mcp-manager)
- **版本号**：0.2.0（[固定提交 ab57b1c](https://github.com/zebbkira/dsh-skills-mcp-manager/tree/ab57b1c4265e13008b108de460a71680f3366223)）
- **版本日期**：2026-08-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 同一设置可缩短配置后核对。

源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 759 | 705 | 6 | — |
| .md | source | 2 | 113 | — | — | 1070 |
| .mjs | source | 1 | 58 | 39 | 13 | — |
| .ts | source | 9 | 1171 | 891 | 172 | — |
| .tsx | source | 2 | 482 | 419 | 23 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/zebbkira/dsh-skills-mcp-manager/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/zebbkira/dsh-skills-mcp-manager/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/zebbkira/dsh-skills-mcp-manager/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：首次研究固定 ab57b1c4265e13008b108de460a71680f3366223 的设置、真实连接、技能文件边界与退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理界面怎样改变手工维护技能和 MCP 的流程？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Web 设置集中查看技能和配置 MCP。切换已获授权 MCP 服务时宿主保留配置并对连接集收敛，停用、移除或配置变化时释放对应旧连接。新连接通过宿主 MCP 客户端启动，并异步记运行或失败；配置保存只代表设置更新。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:13-38](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/package.json#L13-L38)

Host 与 Web 入口和补丁

<details>
<summary>查看原文（26行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./src/*": "./src/*",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-ui-settings"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:45-56](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/client/index.ts#L45-L56)

设置服务注册组件

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'skills-mcp-manager: dictionaries')

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'skills-mcp',
    order: 20,
    label: () => ctx.locale.bind(NS)('title'),
    locale: NS,
    inject: () => ({ pickDirectory: () => ctx.workspaces.pickDirectory() }),
  }, SkillsMcpSection))
}
```

</details>

**依据 3 · 源码核查**：[src/index.ts:98-118](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/index.ts#L98-L118)

Host 路由、配置与生命周期

<details>
<summary>查看原文（21行）</summary>

```text
    disposeRoutes = ctx.effect(
      () => {
        const disposers = routes.map((route) => ctx.webServer.register(route))
        return () => { for (const dispose of disposers) dispose() }
      },
      'skills-mcp-manager: routes',
    )
    // Connect enabled servers from the persisted document.
    void mcp.reload()
  }

  installSettingsSection(ctx, SKILLS_MCP_NAMESPACE, Config, config ?? {}, {
    setSource: (source) => {
      current = source
      sync()
    },
    onChange: sync,
  })

  // Teardown every MCP connection when the plugin unloads.
  ctx.effect(() => () => { void mcp.dispose() }, 'skills-mcp-manager: mcp')
```

</details>

**依据 4 · 源码核查**：[src/mcp.ts:131-169](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/mcp.ts#L131-L169)

停用或修改断开旧连接，启用发起真实握手

<details>
<summary>查看原文（39行）</summary>

```text
   * Converge the live fiber set onto the given enabled server list: dispose
   * removed/changed/disabled servers, then connect newly-enabled ones.
   * @param servers - the complete next server list (enabled flag respected).
   */
  async sync(servers: McpServerConfig[]): Promise<void> {
    const next = new Map<string, McpServerConfig>()
    for (const s of servers) {
      if (s.enabled !== false) next.set(s.name, s)
    }
    // Tear down anything removed, disabled, or changed.
    for (const [name, entry] of [...this.live]) {
      const target = next.get(name)
      if (target === undefined || configChanged(entry.config, target)) {
        this.live.delete(name)
        this.statuses.delete(name)
        try { await entry.fiber.dispose() } catch { /* already gone */ }
      }
    }
    // Bring up newly-enabled servers (or ones whose config just changed).
    for (const [name, cfg] of next) {
      if (this.live.has(name)) continue
      this.statuses.set(name, { status: 'connecting' })
      let fiber: Fiber & PromiseLike<Fiber>
      try {
        fiber = this.ctx.plugin(mcpClient, toMcpClientConfig(cfg))
      } catch (e) {
        this.statuses.set(name, { status: 'failed', error: String((e as Error)?.message ?? e) })
        continue
      }
      this.live.set(name, { config: normalizeMcpServer(cfg), fiber })
      fiber.then(
        () => { this.statuses.set(name, { status: 'running' }) },
        (e) => {
          // failOnStartupError surfaced the initial connect failure; the fiber
          // already rolled itself back, so drop it and remember the reason.
          this.live.delete(name)
          this.statuses.set(name, { status: 'failed', error: String((e as Error)?.message ?? e) })
        },
      )
```

</details>

**依据 5 · 源码核查**：[README.md:12-27](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/README.md#L12-L27)

技能文件操作及两种 MCP 传输为作者描述

<details>
<summary>查看原文（16行）</summary>

```text
### Skills 技能

- 区分项目级 / 用户级，按来源分组（.dsh/skills、.agents/skills、~/.dsh/skills、~/.agents/skills）。
- 启用 / 禁用：改写 SKILL.md 前言的 disable-model-invocation + user-invocable，可逆。
- 删除：两步确认，物理删除技能目录（bundle）或平铺 .md 文件。
- 详情：查看 description、whenToUse 与完整正文。
- 导入：指定目录 → 扫描技能 → 勾选导入到 ~/.dsh/skills。支持系统原生目录选择器与手写路径两种方式。
- 搜索 / 过滤：按名称模糊搜索，按「已启用 / 未启用」过滤。

### MCP 服务

- 表单或 JSON 两种方式新建服务器（stdio 的 command/args/env/cwd，或 streamable-http 的 url/headers）。
- 测试连接：一键真实连接探测。
- 启用 / 禁用：真正连接 / 断开，状态实时显示（连接中 / 运行中 / 失败 / 已停止）。
- 名称搜索、编辑、删除（两步确认）。
- 配置持久化到 ~/.dsh/mcp.json。
```

</details>

#### 缺口

- 无宿主运行记录
  **影响**：不能确认界面即时反映实际工具可用
  **进一步探讨**：受控端点核对启用、失败与停用

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 管理员使用会产生哪些文件和连接副作用？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

技能启停会写回文档前言。导入把内容复制到用户级 DSH 技能根，同名跳过，单项异常返回失败。删除入口调用宿主物理删除，文件与 bundle 的删除范围不同。列表按项目及用户根归类；固定写入和删除实现中没有对应的受管根复核，因此应在这一环境信任和授权整个管理界面，不以列表归类和回环作为文件级隔离。MCP 设置写本地完整配置，考虑其中可能含敏感环境或请求头。管理路由自己的可见保护包括回环和方法，部署还要核宿主访问治理；正常授权使用应限受信操作者和已审查来源。安装在测试配置也需核对其用户级数据目录，不应假设隔离。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:74-96](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/routes.ts#L74-L96)

设置入口自有回环和方法检查

<details>
<summary>查看原文（23行）</summary>

```text
  const guard = (req: IncomingMessage, res: ServerResponse, method: string): boolean => {
    if (!isLoopbackRequest(req)) {
      writeJson(res, 403, { ok: false, error: 'forbidden: loopback-only' })
      return false
    }
    if (req.method !== method) {
      writeJson(res, 405, { ok: false, error: 'method not allowed' })
      return false
    }
    return true
  }

  const handle = (method: string, path: string, fn: (req: IncomingMessage, res: ServerResponse, body: Record<string, unknown>, url: URL) => Promise<void>): WebRoute => ({
    kind: 'exact',
    path,
    handler: async (req, res) => {
      if (!guard(req, res, method)) return
      let body: Record<string, unknown> = {}
      if (method === 'POST') {
        const parsed = await readJsonBody(req)
        if (parsed === undefined) { writeJson(res, 400, { ok: false, error: 'invalid or oversized JSON body' }); return }
        body = parsed
      }
```

</details>

**依据 2 · 源码核查**：[src/mcp.ts:42-47](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/mcp.ts#L42-L47)

保存本地 MCP 配置

```text
export function writeMcpConfig(data: { servers: McpServerConfig[] }): void {
  const target = mcpConfigPath()
  mkdirSync(dirname(target), { recursive: true })
  writeFileSync(target, JSON.stringify(data, null, 2), 'utf8')
}

```

**依据 3 · 源码核查**：[README.md:12-27](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/README.md#L12-L27)

技能文件操作及两种 MCP 传输为作者描述

<details>
<summary>查看原文（16行）</summary>

```text
### Skills 技能

- 区分项目级 / 用户级，按来源分组（.dsh/skills、.agents/skills、~/.dsh/skills、~/.agents/skills）。
- 启用 / 禁用：改写 SKILL.md 前言的 disable-model-invocation + user-invocable，可逆。
- 删除：两步确认，物理删除技能目录（bundle）或平铺 .md 文件。
- 详情：查看 description、whenToUse 与完整正文。
- 导入：指定目录 → 扫描技能 → 勾选导入到 ~/.dsh/skills。支持系统原生目录选择器与手写路径两种方式。
- 搜索 / 过滤：按名称模糊搜索，按「已启用 / 未启用」过滤。

### MCP 服务

- 表单或 JSON 两种方式新建服务器（stdio 的 command/args/env/cwd，或 streamable-http 的 url/headers）。
- 测试连接：一键真实连接探测。
- 启用 / 禁用：真正连接 / 断开，状态实时显示（连接中 / 运行中 / 失败 / 已停止）。
- 名称搜索、编辑、删除（两步确认）。
- 配置持久化到 ~/.dsh/mcp.json。
```

</details>

**依据 4 · 源码核查**：[src/mcp.ts:131-169](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/mcp.ts#L131-L169)

停用或修改断开旧连接，启用发起真实握手

<details>
<summary>查看原文（39行）</summary>

```text
   * Converge the live fiber set onto the given enabled server list: dispose
   * removed/changed/disabled servers, then connect newly-enabled ones.
   * @param servers - the complete next server list (enabled flag respected).
   */
  async sync(servers: McpServerConfig[]): Promise<void> {
    const next = new Map<string, McpServerConfig>()
    for (const s of servers) {
      if (s.enabled !== false) next.set(s.name, s)
    }
    // Tear down anything removed, disabled, or changed.
    for (const [name, entry] of [...this.live]) {
      const target = next.get(name)
      if (target === undefined || configChanged(entry.config, target)) {
        this.live.delete(name)
        this.statuses.delete(name)
        try { await entry.fiber.dispose() } catch { /* already gone */ }
      }
    }
    // Bring up newly-enabled servers (or ones whose config just changed).
    for (const [name, cfg] of next) {
      if (this.live.has(name)) continue
      this.statuses.set(name, { status: 'connecting' })
      let fiber: Fiber & PromiseLike<Fiber>
      try {
        fiber = this.ctx.plugin(mcpClient, toMcpClientConfig(cfg))
      } catch (e) {
        this.statuses.set(name, { status: 'failed', error: String((e as Error)?.message ?? e) })
        continue
      }
      this.live.set(name, { config: normalizeMcpServer(cfg), fiber })
      fiber.then(
        () => { this.statuses.set(name, { status: 'running' }) },
        (e) => {
          // failOnStartupError surfaced the initial connect failure; the fiber
          // already rolled itself back, so drop it and remember the reason.
          this.live.delete(name)
          this.statuses.set(name, { status: 'failed', error: String((e as Error)?.message ?? e) })
        },
      )
```

</details>

**依据 5 · 源码核查**：[src/skills.ts:168-177](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/skills.ts#L168-L177)

列表解析项目及用户级技能根

<details>
<summary>查看原文（10行）</summary>

```text
  /** List skills across project and/or user roots, de-duplicated by path. */
  listSkills(cwd?: string): SkillSummary[] {
    const roots = getRoots()
    const scans: Array<{ path: string; source: SkillSource }> = []
    if (cwd) {
      const projectRoot = findProjectRoot(cwd)
      scans.push(
        { path: join(projectRoot, '.dsh', 'skills'), source: 'project-dsh' },
        { path: join(projectRoot, '.agents', 'skills'), source: 'project-agents' },
        { path: roots.userSkillsDir, source: 'user-dsh' },
```

</details>

**依据 6 · 源码核查**：[src/skills.ts:211-216](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/skills.ts#L211-L216)

启停写回技能前言

```text
  /** Enable/disable a skill by rewriting its frontmatter invocation flags. */
  setSkillEnabled(path: string, enabled: boolean): void {
    const raw = readFileSync(path, 'utf8')
    const next = toggleInvocation(raw, enabled)
    writeFileSync(path, next, 'utf8')
  }
```

**依据 7 · 源码核查**：[src/routes.ts:130-136](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/routes.ts#L130-L136)

删除请求委托文件管理器

```text
      handle('POST', SKILLS_MCP_API.skillDelete, async (_req, res, body, _url) => {
        const path = typeof body?.path === 'string' ? body.path : ''
        if (!path) { writeJson(res, 400, { ok: false, error: 'path required' }); return }
        const kind = body.kind === 'bundle' ? 'bundle' : 'file'
        const removed = skills.deleteSkill(path, kind)
        writeJson(res, 200, ok({ path, removed }))
      }),
```

**依据 8 · 源码核查**：[src/skills.ts:218-223](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/skills.ts#L218-L223)

文件和技能包删除范围

```text
  /** Delete a skill (the whole bundle directory, or the flat .md file). */
  deleteSkill(path: string, kind: 'bundle' | 'file'): string {
    const target = kind === 'bundle' ? dirname(path) : path
    rmSync(target, { recursive: true, force: true })
    return target
  }
```

**依据 9 · 源码核查**：[src/skills.ts:250-269](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/skills.ts#L250-L269)

用户目录导入、同名跳过及单项失败

<details>
<summary>查看原文（20行）</summary>

```text
  /** Import selected skills into ~/.dsh/skills (skip names that already exist). */
  importSkills(items: ImportItem[]): ImportResult[] {
    const destDir = getRoots().userSkillsDir
    mkdirSync(destDir, { recursive: true })
    const results: ImportResult[] = []
    for (const it of items) {
      const base = join(destDir, it.sourcePath.split(/[\\/]/).pop() || '')
      if (existsSync(base)) {
        results.push({ name: base, ok: false, reason: 'already exists' })
        continue
      }
      try {
        if (it.kind === 'bundle') cpSync(it.sourcePath, base, { recursive: true })
        else copyFileSync(it.sourcePath, base)
        results.push({ name: base, ok: true })
      } catch (e) {
        results.push({ name: base, ok: false, reason: String((e as Error)?.message ?? e) })
      }
    }
    return results
```

</details>

#### 缺口

- 无多账号权限、路径治理、配置模式实测
  **影响**：共享环境中的隔离和撤回成本未知
  **进一步探讨**：使用可丢弃的用户环境核授权、文件变更以及服务连接

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断集中管理节省维护且可恢复？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

单人维护数项已审查技能与 MCP 的操作者可观察。相比手工编辑配置，界面能展示连接状态并在停用时释放服务。退出先确认测试连接与工具已撤销，再恢复测试技能和配置；确认范围超预期或保存状态与实际连接失配时回手工流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:45-56](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/client/index.ts#L45-L56)

设置服务注册组件

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'skills-mcp-manager: dictionaries')

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'skills-mcp',
    order: 20,
    label: () => ctx.locale.bind(NS)('title'),
    locale: NS,
    inject: () => ({ pickDirectory: () => ctx.workspaces.pickDirectory() }),
  }, SkillsMcpSection))
}
```

</details>

**依据 2 · 源码核查**：[src/mcp.ts:131-169](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/mcp.ts#L131-L169)

停用或修改断开旧连接，启用发起真实握手

<details>
<summary>查看原文（39行）</summary>

```text
   * Converge the live fiber set onto the given enabled server list: dispose
   * removed/changed/disabled servers, then connect newly-enabled ones.
   * @param servers - the complete next server list (enabled flag respected).
   */
  async sync(servers: McpServerConfig[]): Promise<void> {
    const next = new Map<string, McpServerConfig>()
    for (const s of servers) {
      if (s.enabled !== false) next.set(s.name, s)
    }
    // Tear down anything removed, disabled, or changed.
    for (const [name, entry] of [...this.live]) {
      const target = next.get(name)
      if (target === undefined || configChanged(entry.config, target)) {
        this.live.delete(name)
        this.statuses.delete(name)
        try { await entry.fiber.dispose() } catch { /* already gone */ }
      }
    }
    // Bring up newly-enabled servers (or ones whose config just changed).
    for (const [name, cfg] of next) {
      if (this.live.has(name)) continue
      this.statuses.set(name, { status: 'connecting' })
      let fiber: Fiber & PromiseLike<Fiber>
      try {
        fiber = this.ctx.plugin(mcpClient, toMcpClientConfig(cfg))
      } catch (e) {
        this.statuses.set(name, { status: 'failed', error: String((e as Error)?.message ?? e) })
        continue
      }
      this.live.set(name, { config: normalizeMcpServer(cfg), fiber })
      fiber.then(
        () => { this.statuses.set(name, { status: 'running' }) },
        (e) => {
          // failOnStartupError surfaced the initial connect failure; the fiber
          // already rolled itself back, so drop it and remember the reason.
          this.live.delete(name)
          this.statuses.set(name, { status: 'failed', error: String((e as Error)?.message ?? e) })
        },
      )
```

</details>

**依据 3 · 源码核查**：[src/mcp.ts:173-179](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/mcp.ts#L173-L179)

关闭清理连接

```text
  /** Stop and dispose every live connection (plugin teardown). */
  async dispose(): Promise<void> {
    for (const [name, entry] of [...this.live]) {
      this.live.delete(name)
      this.statuses.delete(name)
      try { await entry.fiber.dispose() } catch { /* already gone */ }
    }
```

**依据 4 · 源码核查**：[src/mcp.ts:42-47](https://github.com/zebbkira/dsh-skills-mcp-manager/blob/ab57b1c4265e13008b108de460a71680f3366223/src/mcp.ts#L42-L47)

保存本地 MCP 配置

```text
export function writeMcpConfig(data: { servers: McpServerConfig[] }): void {
  const target = mcpConfigPath()
  mkdirSync(dirname(target), { recursive: true })
  writeFileSync(target, JSON.stringify(data, null, 2), 'utf8')
}

```

#### 缺口

- 无真实维护时长和断开验收
  **影响**：不能评估团队迁移或共享使用
  **进一步探讨**：比一次相同变更的用时、恢复和残留

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
