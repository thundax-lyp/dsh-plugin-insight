# DSH MCP Manager

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[1ab07b8](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/tree/1ab07b89ffb22d298e541f767e346121a1e4ad2e)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager) [![npm 30d 2,516](https://img.shields.io/static/v1?label=npm+30d&message=2%2C516&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xxxyz/dsh-mcp-manager) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xxxyz/dsh-mcp-manager)
<!-- END META -->

> **功能**：在当前 DSH profile 查看 MCP 服务状态，管理归属当前层的条目。

> **亮点**：工具列出当前 profile 和只读配置层，把来源、启用状态、loader 及工具数量收在同一读数。异步运行状态和静态配置是两类信息。 见 [Q01](#research-q01)。

> **主要限制**：修改前再次检查归属，其他层或只读条目会返回错误。重启有单独操作，返回文本可附带警告。持久配置和服务健康需要分别回查。 见 [Q02](#research-q02)。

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
  - [Q01 · 维护者能看到哪些状态？](#detail-section-11)
  - [Q02 · 切换和重启受什么层级限制？](#detail-section-12)
  - [Q03 · 设置界面的入口怎样受保护？](#detail-section-13)
  - [Q04 · 可以先只测读取场景吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：宿主维护者排查已获准的 MCP 服务配置和状态

人工核对配置层、宿主日志和工具列表

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 模型工具 | 列出与管理部分 MCP 设置。 | 现场身份、审计和隔离未知 | 
 | 界面 | 宿主设置页。 | 现场身份、审计和隔离未知 | 
 | Host 路由 | 设置的宿主操作。 | 现场身份、审计和隔离未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容 DSH 的配置、loader、tools 和 Web 服务 | 回人工核对配置层、宿主日志和工具列表 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 宿主维护者排查已获准的 MCP 服务配置和状态 | 固定插件载入 | 
 | 对照 | 记录一项授权条目在两侧的来源和健康状态 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容 DSH 的配置、loader、tools 和 Web 服务 | 验收入口 | 实际时间未知 | 
 | 持续 | 修改前再次检查归属，其他层或只读条目会返回错误。重启有单独操作，返回文本可附带警告。持久配置和服务健康需要分别回查。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 人工核对配置层、宿主日志和工具列表 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 设置、宿主接口及模型工具合并配置和运行反馈 | 实际维护成本未知 |

> **思考**：修改前再次检查归属，其他层或只读条目会返回错误。重启有单独操作，返回文本可附带警告。持久配置和服务健康需要分别回查。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：工具列出当前 profile 和只读配置层，把来源、启用状态、loader 及工具数量收在同一读数。异步运行状态和静态配置是两类信息。 见 [Q01](#research-q01)。

WebServer 存在时才加载路由，可见方法和浏览器来源的条件检查。请求元数据检查并不能单独证明宿主用户权限，也不能证明模型的修改都需逐次人工批准。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

修改前再次检查归属，其他层或只读条目会返回错误。重启有单独操作，返回文本可附带警告。持久配置和服务健康需要分别回查。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

需要排查现有 MCP 条目的维护者可先看合并列表。比逐个翻配置和 loader 记录多同屏对照来源、启用与注册工具数。宿主权限、状态或恢复未验证时沿用人工流程。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：记录一项授权条目在两侧的来源和健康状态

**分析版本**

- **仓库**：[xxxyz/DeepSeekHarness-MCP-Manager](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager)
- **版本号**：3.0.1（[固定提交 1ab07b8](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/tree/1ab07b89ffb22d298e541f767e346121a1e4ad2e)）
- **版本日期**：2026-11-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

记录一项授权条目在两侧的来源和健康状态 见 [Q04](#research-q04)。

记录一项授权条目在两侧的来源和健康状态

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 766 | — | — | 9786 |
| .js | source | 2 | 2730 | 2553 | 126 | — |
| .ts | source | 1 | 1806 | 1575 | 99 | — |
| .mjs | test | 5 | 923 | 811 | 45 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：宿主维护者排查已获准的 MCP 服务配置和状态能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 维护者能看到哪些状态？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

工具列出当前 profile 和只读配置层，把来源、启用状态、loader 及工具数量收在同一读数。异步运行状态和静态配置是两类信息。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1511-1525](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1511-L1525)

真实状态收集和工具。

<details>
<summary>查看原文（15行）</summary>

```text
    ctx.effect(() => tools.register(defineTool({
        name: 'mcp_manager_list',
        description: 'List MCP servers in the current profile and the read-only home layer, with enabled state, live loader phase, and registered tool count.',
        parameters: {},
        output: { schema: { type: 'string' }, render: (_a, value) => text(value) },
        async execute() {
            const result = await mcpmList();
            if (!result.ok)
                throw new Error(result.errors.join('; ') || 'failed to list MCP servers');
            const summary = result.rows.map((row) => (`${row.id} | ${row.serverName} | ${row.level}${row.readOnly ? '(read-only)' : ''} | ${row.disabled ? 'disabled' : 'enabled'}` +
                (row.live ? ` | loader:${row.live.enabled ? 'on' : 'off'}${row.live.phase ? ':' + row.live.phase : ''}` : '') +
                (typeof row.toolCount === 'number' ? ` | tools:${row.toolCount}` : '')));
            return 'MCP servers:\n' + (summary.join('\n') || '(none)');
        },
    })));
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1062-1079](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1062-L1079)

只读条件及 loader 状态。

<details>
<summary>查看原文（18行）</summary>

```text
            const entryReadOnly = row.level === 'profile' && entry?.patchId === undefined && entry?.readOnlyReason !== undefined;
            const readOnly = row.readOnly === true || entryReadOnly;
            return {
                ...row,
                config,
                serverName,
                toolCount: toolCounts[serverName] || 0,
                live: entry
                    ? {
                        enabled: entry.enabled,
                        phase: entry.fiberPhase,
                        entryId: entry.entryId,
                        addressable: !!entry.patchId,
                        ...(entry.readOnlyReason ? { readOnlyReason: entry.readOnlyReason } : {}),
                    }
                    : undefined,
                readOnly,
                readOnlyReason: row.readOnlyReason || (entryReadOnly ? entry?.readOnlyReason : undefined),
```

</details>

#### 缺口

- 现场状态是否完整未知
  **影响**：人工核对同一 profile
  **进一步探讨**：比对一项本机获准服务的读数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 切换和重启受什么层级限制？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

修改前再次检查归属，其他层或只读条目会返回错误。重启有单独操作，返回文本可附带警告。持久配置和服务健康需要分别回查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1243-1277](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1243-L1277)

启停归属检查及配置路径。

<details>
<summary>查看原文（35行）</summary>

```text
    async function mcpmSetEnabled(args) {
        const id = String(args.id || '');
        const enabled = args.enabled === true;
        if (!id)
            return { ok: false, error: 'id is required' };
        if (typeof args.enabled !== 'boolean')
            return { ok: false, error: 'enabled must be a boolean' };
        const collected = await collectRows();
        const row = collected.rows.find((r) => r.id === id);
        if (!row)
            return { ok: false, error: `row not found: ${id}` };
        if (row.level !== 'profile' || row.readOnly) {
            return { ok: false, error: row.readOnlyReason === 'overridden-by-home' ? 'this row is overridden by the home patch and cannot be changed here' : 'this server is not managed in the current profile' };
        }
        const manager = optional('pluginManager');
        const entry = await liveEntryFor(id);
        if (manager?.setPluginEnabled && entry?.patchId) {
            const result = await manager.setPluginEnabled(entry.entryId, enabled);
            if (result.application === 'failed')
                return { ok: false, error: result.error?.diagnostic || 'plugin manager rejected the change' };
            const applied = result.application === 'applied';
            return {
                ok: true,
                ...(applied ? {} : { warning: result.application === 'overridden' ? 'a higher-priority layer overrides this row' : 'restart required for this change' }),
            };
        }
        const abs = await profilePatch();
        return withWriteLock(async () => {
            const before = await readPatch(abs);
            const doc = loadDoc(before);
            setDisabledInDoc(doc, id, !enabled);
            await writePatch(abs, String(doc));
            return { ok: true };
        });
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1278-1295](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1278-L1295)

重启时拒绝只读。

<details>
<summary>查看原文（18行）</summary>

```text
    async function mcpmRestart(args) {
        const id = String(args.id || '');
        if (!id)
            return { ok: false, error: 'id is required' };
        const collected = await collectRows();
        const row = collected.rows.find((r) => r.id === id);
        if (!row)
            return { ok: false, error: `row not found: ${id}` };
        if (row.level !== 'profile' || row.readOnly) {
            return { ok: false, error: row.readOnlyReason === 'overridden-by-home' ? 'this row is overridden by the home patch and cannot be restarted here' : 'this server is not managed in the current profile' };
        }
        const manager = optional('pluginManager');
        const entry = await liveEntryFor(id);
        if (manager?.setPluginEnabled && entry?.patchId) {
            if (entry.enabled) {
                const off = await manager.setPluginEnabled(entry.entryId, false);
                if (off.application === 'failed')
                    return { ok: false, error: off.error?.diagnostic || 'plugin manager rejected the restart' };
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1541-1554](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1541-L1554)

工具回执。

<details>
<summary>查看原文（14行）</summary>

```text
    ctx.effect(() => tools.register(defineTool({
        name: 'mcp_manager_restart',
        description: 'Restart one MCP server managed in the current profile (disconnect and reconnect, then re-sync its tools). Home-layer rows are read-only.',
        parameters: {
            id: { type: 'string', required: true, description: 'Entry id of the MCP server.' },
        },
        output: { schema: { type: 'string' }, render: (_a, value) => text(value) },
        async execute(args) {
            const result = await mcpmRestart({ id: args.id });
            if (!result.ok)
                throw new Error(result.error);
            return 'OK: ' + args.id + ' restarted' + (result.warning ? ' (' + result.warning + ')' : '');
        },
    })));
```

</details>

#### 缺口

- 服务恢复未验
  **影响**：保持只读诊断
  **进一步探讨**：与宿主已有健康记录对照

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 设置界面的入口怎样受保护？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

WebServer 存在时才加载路由，可见方法和浏览器来源的条件检查。请求元数据检查并不能单独证明宿主用户权限，也不能证明模型的修改都需逐次人工批准。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1579-1594](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1579-L1594)

宿主依赖及方法检查。

<details>
<summary>查看原文（16行）</summary>

```text
    ctx.inject(['webServer'], (child) => {
        const server = child.get('webServer');
        if (!server)
            return;
        child.effect(() => server.register({
            kind: 'exact',
            path: '/dsh-mcp-manager/api',
            handler: async (req, res) => {
                const header = (key) => {
                    const value = req.headers?.[key];
                    return Array.isArray(value) ? value[0] ?? '' : value ?? '';
                };
                if (String(req.method || 'POST').toUpperCase() !== 'POST') {
                    res.writeHead(405, { 'content-type': 'application/json' });
                    res.end(JSON.stringify({ ok: false, error: 'method not allowed' }));
                    return;
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1620-1636](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1620-L1636)

拒绝及请求容量。

<details>
<summary>查看原文（17行）</summary>

```text
                    if (!sameOrigin) {
                        res.writeHead(403, { 'content-type': 'application/json' });
                        res.end(JSON.stringify({ ok: false, error: 'cross-origin request rejected' }));
                        return;
                    }
                }
                const readBody = () => new Promise((resolve, reject) => {
                    const chunks = [];
                    let size = 0;
                    req.on('data', (chunk) => {
                        const value = String(chunk ?? '');
                        size += Buffer.byteLength(value, 'utf8');
                        if (size > MAX_BODY) {
                            reject(new Error('request body too large'));
                            return;
                        }
                        chunks.push(value);
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1526-1539](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1526-L1539)

模型写入口。

<details>
<summary>查看原文（14行）</summary>

```text
    ctx.effect(() => tools.register(defineTool({
        name: 'mcp_manager_set_enabled',
        description: 'Enable or disable one MCP server managed in the current profile. Rows owned by the home layer or another bundle are read-only.',
        parameters: {
            id: { type: 'string', required: true, description: 'Entry id of the MCP server, e.g. mcp-stepfun-web-search.' },
            enabled: { type: 'boolean', required: true, description: 'true to enable, false to disable.' },
        },
        output: { schema: { type: 'string' }, render: (_a, value) => text(value) },
        async execute(args) {
            const result = await mcpmSetEnabled({ id: args.id, enabled: args.enabled });
            if (!result.ok)
                throw new Error(result.error);
            return 'OK: ' + args.id + ' now ' + (args.enabled ? 'enabled' : 'disabled');
        },
```

</details>

#### 缺口

- 现场身份、审计和隔离未知
  **影响**：只用已有宿主控制
  **进一步探讨**：授权维护者验证脱敏读数

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 可以先只测读取场景吗？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在独立 profile 比较列表、来源和实际工具数，写入与重启并入独立的授权验收。配置和现场工具数不一致时回人工确认，不扩大到业务实例。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1511-1524](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1511-L1524)

读取路径。

<details>
<summary>查看原文（14行）</summary>

```text
    ctx.effect(() => tools.register(defineTool({
        name: 'mcp_manager_list',
        description: 'List MCP servers in the current profile and the read-only home layer, with enabled state, live loader phase, and registered tool count.',
        parameters: {},
        output: { schema: { type: 'string' }, render: (_a, value) => text(value) },
        async execute() {
            const result = await mcpmList();
            if (!result.ok)
                throw new Error(result.errors.join('; ') || 'failed to list MCP servers');
            const summary = result.rows.map((row) => (`${row.id} | ${row.serverName} | ${row.level}${row.readOnly ? '(read-only)' : ''} | ${row.disabled ? 'disabled' : 'enabled'}` +
                (row.live ? ` | loader:${row.live.enabled ? 'on' : 'off'}${row.live.phase ? ':' + row.live.phase : ''}` : '') +
                (typeof row.toolCount === 'number' ? ` | tools:${row.toolCount}` : '')));
            return 'MCP servers:\n' + (summary.join('\n') || '(none)');
        },
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1243-1257](https://github.com/xxxyz/DeepSeekHarness-MCP-Manager/blob/1ab07b89ffb22d298e541f767e346121a1e4ad2e/lib/index.js#L1243-L1257)

配置层边界。

<details>
<summary>查看原文（15行）</summary>

```text
    async function mcpmSetEnabled(args) {
        const id = String(args.id || '');
        const enabled = args.enabled === true;
        if (!id)
            return { ok: false, error: 'id is required' };
        if (typeof args.enabled !== 'boolean')
            return { ok: false, error: 'enabled must be a boolean' };
        const collected = await collectRows();
        const row = collected.rows.find((r) => r.id === id);
        if (!row)
            return { ok: false, error: `row not found: ${id}` };
        if (row.level !== 'profile' || row.readOnly) {
            return { ok: false, error: row.readOnlyReason === 'overridden-by-home' ? 'this row is overridden by the home patch and cannot be changed here' : 'this server is not managed in the current profile' };
        }
        const manager = optional('pluginManager');
```

</details>

#### 缺口

- 实际维护成本未知
  **影响**：回日志及人工配置核对
  **进一步探讨**：记录一项授权条目在两侧的来源和健康状态

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
