# MCP Manager Plus

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ca4c48f](https://github.com/appthin/dsh-mcp-manager-plus/tree/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0)

<!-- BEGIN META -->
[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/appthin/dsh-mcp-manager-plus) [![npm 30d 4,313](https://img.shields.io/static/v1?label=npm+30d&message=4%2C313&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-manager-plus) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-manager-plus)
<!-- END META -->

> **功能**：在 DSH 设置页查看、添加和配置 MCP 服务，将改动保存到用户补丁层。

> **亮点**：编辑沿用原行标识，提交前验证文本，保存后重读列表。 [Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：服务已保存不代表已挂载，缺工作目录时绑定守卫无法判定范围。 [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 修改名称会覆盖其他配置吗？](#detail-section-11)
  - [Q02 · 保存后能直接使用吗？](#detail-section-12)
  - [Q03 · 项目绑定能保证隔离吗？](#detail-section-13)
  - [Q04 · 如何判断管理页值得长期使用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多个 MCP 服务时，用户希望修改名称又保留已有覆盖关系。

直接编辑补丁容易漏掉关联标识，仍能通过版本差异逐行复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 编辑 MCP 服务 | 需要设置插槽 |
| Host 路由 | 保存配置和重启实例 | 管理请求需来自回环地址 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与网页服务 | 必需 | 处理请求 | 缺失则保留人工编辑 |
| 可写补丁目录 | 保存需要 | 替换配置 | 失败先核对原文件 |
| 已挂载实例 | 重启需要 | 重新加载服务 | 未挂载时检查加载器 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者备份补丁与绑定 | 确认目标配置 |
| 编辑 | 提交改名并查标识 | 重新读取文件 |
| 验收 | 核对项目及工具响应 | 失败时恢复两处配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 副本占盘 | 核对环境和工具 | 迁移时间未知 |
| 日常 | 工具调用费未知 | 验证响应 | 按合格变更记录 |
| 恢复 | 重启资源未测 | 比对配置与绑定 | 外部改动须另核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 改名 | 保留行标识 | 实际加载状态 |
| 绑定 | 可依据工作目录检查 | 目录未知时无法保证隔离 |

> **思考**：服务已保存不代表已挂载，缺工作目录时绑定守卫无法判定范围。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：编辑沿用原行标识，提交前验证文本，保存后重读列表。 [Q01](#research-q01) [Q02](#research-q02)

写队列与临时文件便于控制本进程提交，外部编辑仍需协调。

<a id="detail-section-5"></a>

### 1.4 主要限制

服务已保存不代表已挂载，缺工作目录时绑定守卫无法判定范围。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离配置保留补丁及绑定副本，先验证改名和只读调用，再考虑日常使用。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核实了配置写入及运行状态检查。双重回执的效果待验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/client.js、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查普通编辑、重启和项目绑定，未验证导入器和实际服务。
- 下一步：比较已保存但未挂载样例的误判率与复核时间。

**分析版本**

- **仓库**：[appthin/dsh-mcp-manager-plus](https://github.com/appthin/dsh-mcp-manager-plus)
- **版本号**：0.5.3（[固定提交 ca4c48f](https://github.com/appthin/dsh-mcp-manager-plus/tree/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分开显示写入回执和工具响应，可能减少误判。 [Q04](#research-q04)

比较已保存但未挂载样例的误判率与复核时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 1091 | — | — | 13437 |
| .js | source | 5 | 5418 | 3744 | 1412 | — |
| .mjs | test | 10 | 3979 | 3239 | 477 | — |
| .mjs | source | 12 | 1729 | 1378 | 222 | — |
| .cjs | source | 3 | 282 | 223 | 37 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/appthin/dsh-mcp-manager-plus/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/appthin/dsh-mcp-manager-plus/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/appthin/dsh-mcp-manager-plus/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在设置页修改 MCP 服务，怎样确认写入、运行和项目范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 修改名称会覆盖其他配置吗？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

维护多个 MCP 服务的本机用户可在设置页编辑服务。客户端缺插槽时不会注册页面，管理接口拒绝非回环请求。保存会排队，进入队列后重读补丁。用原名找到的编辑保留行标识，原名找不到会报错。新增遇到同名行或标识已被覆盖项占用会拒绝。相较手改 YAML 可减少误增重复行，但不能据此保证与外部编辑器并发写入时不丢改动。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:46-48](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/package.json#L46-L48)

宿主范围

```text
  "engines": {
    "dsh": ">=0.2.0-0 <0.4.0-0"
  },
```

**依据 2 · 源码核查**：[cordis.patch.yml:6-8](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/cordis.patch.yml#L6-L8)

插入插件

```text
- insert:
    - id: mcp-manager-plus
      name: dsh-mcp-manager-plus
```

**依据 3 · 源码核查**：[lib/client.js:1418-1432](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/client.js#L1418-L1432)

发起保存

<details>
<summary>查看原文（15行）</summary>

```text
        // `originalName` is sent only for an edit: it is what distinguishes
        // updating an existing row from creating one, and an accidental value
        // on a create would be rejected as an unknown server.
        api('save', {
          serverName: form.serverName,
          originalName: editing ? server.serverName : undefined,
          transport: form.transport,
          command: http ? '' : form.command,
          args: http ? [] : linesToArray(form.args),
          env: http ? {} : linesToMap(form.env),
          cwd: http ? '' : form.cwd,
          url: http ? form.url : '',
          headers: http ? linesToMap(form.headers) : {},
        })
          .then(function (result) {
```

</details>

**依据 4 · 源码核查**：[lib/client.js:2026-2047](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/client.js#L2026-L2047)

注册设置页

<details>
<summary>查看原文（22行）</summary>

```text
      // not have.
      var slots = ctx.slots;
      if (slots === undefined) {
        throw new Error(
          '[dsh-mcp-manager-plus] the slots service is unavailable, so the settings page cannot be registered',
        );
      }
      ctx.effect(function () {
        return slots.inject('settings.section', function () {
          return slots.register(
            {
              name: 'settings.section',
              id: 'mcp',
              order: 35,
              label: function () {
                return makeT(localeRef.current)('nav');
              },
            },
            McpManagerPage,
          );
        });
      }, 'dsh-mcp-manager-plus: settings section');
```

</details>

**依据 5 · 源码核查**：[lib/index.js:1900-1910](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1900-L1910)

管理路由

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.effect(
    () =>
      ctx.webServer.register({
        kind: 'prefix',
        path: API_PREFIX,
        handler,
      }),
    'dsh-mcp-manager-plus: management API',
  );

  applyProjectBindings(ctx);
```

</details>

**依据 6 · 源码核查**：[lib/index.js:1839-1865](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1839-L1865)

回环检查与保存

<details>
<summary>查看原文（27行）</summary>

```text
  const handler = async (req, res) => {
    const url = new URL(req.url ?? '/', 'http://127.0.0.1');
    const lang = requestLang(url);
    if (!isLoopback(req)) {
      sendJson(res, 403, { error: tr(lang, 'loopbackOnly') });
      return;
    }
    const route = url.pathname.slice(API_PREFIX.length);

    try {
      if (route === '/servers' && req.method === 'GET') {
        sendJson(res, 200, await listServers(lang));
        return;
      }
      if (route === '/refresh' && req.method === 'POST') {
        cache = null;
        sendJson(res, 200, await listServers(lang));
        return;
      }
      if (route === '/save' && req.method === 'POST') {
        const result = await saveServer(ctx, await readJsonBody(req, lang), lang);
        cache = null;
        sendJson(res, 200, { ok: true, ...result, state: await listServers(lang) });
        return;
      }
      if (route === '/toggle' && req.method === 'POST') {
        const result = await toggleServer(ctx, await readJsonBody(req, lang), lang);
```

</details>

**依据 7 · 源码核查**：[lib/index.js:1386-1439](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1386-L1439)

区分编辑与新增

<details>
<summary>查看原文（54行）</summary>

```text
async function saveServer(ctx, input, lang = 'zh') {
  const serverName = typeof input.serverName === 'string' ? input.serverName.trim() : '';
  const invalid = validateServerName(serverName, lang);
  if (invalid !== null) throw new Error(invalid);
  const { patchPath } = resolvePatchPath(ctx);
  const { yaml, schema } = await loadYaml(ctx);

  return queuedWrite(async () => {
    let document = readDocument(readPatchText(patchPath), yaml, schema);
    // `originalName` is what makes this an EDIT: it names the row being
    // changed, which is how a rename keeps its row id and its overrides. With
    // no `originalName` this is a CREATE, and a name already in use is an
    // error rather than a silent overwrite of someone else's server.
    const originalName = typeof input.originalName === 'string' ? input.originalName.trim() : '';
    const editing = originalName !== '';
    const existing = editing
      ? document.rows.find((row) => row.config.serverName === originalName)
      : undefined;
    if (editing && existing === undefined) {
      throw new Error(tr(lang, 'editTargetMissing', { name: originalName }));
    }
    if (!editing && document.rows.some((row) => row.config.serverName === serverName)) {
      throw new Error(tr(lang, 'nameTaken', { name: serverName }));
    }
    const config = normalizeConfig({ ...input, serverName }, existing?.config ?? null);

    if (existing !== undefined) {
      // Rewriting through the block helper keeps every sibling row in the same
      // `- insert:` block, and keeps this row's id.
      const text = updateRowInBlock(
        document.parts,
        existing,
        { id: existing.id, name: MCP_CLIENT_PACKAGE, config },
        yaml,
        schema,
      );
      commit(patchPath, text, yaml, schema, lang);
      return { action: 'updated', id: existing.id, serverName };
    }

    const id = `${ROW_ID_PREFIX}${serverName}`;
    const taken = insertedIds(document.parts, yaml, schema);
    // A name that already appears as an override target is taken too: writing
    // an insert under it would produce two rows sharing one id.
    for (const overrideId of document.overrides.items.keys()) taken.add(overrideId);
    if (taken.has(id)) throw new Error(tr(lang, 'idTaken', { id }));
    const text = appendBlock(
      document.parts,
      emitInsertBlock([{ id, name: MCP_CLIENT_PACKAGE, config }]),
    );
    commit(patchPath, text, yaml, schema, lang);
    return { action: 'created', id, serverName };
  });
}
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 保存后能直接使用吗？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

提交前会验证补丁文本，通过后写临时文件并重命名。保存接口会清除缓存再读列表，列表读回失败也可能发生在文件已替换之后，先查磁盘再重试。重启另走运行实例接口，服务未启用、未挂载或宿主没有重启方法都会失败。即使重启返回仍需检查目标工具是否能在指定项目响应。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1370-1377](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1370-L1377)

提交顺序

```text
function commit(patchPath, text, yaml, schema, lang = 'zh') {
  const invalid = validateDocument(text, yaml, schema);
  if (invalid !== null) throw new Error(tr(lang, 'writeCancelled', { reason: invalid }));
  mkdirSync(dirname(patchPath), { recursive: true });
  const temp = `${patchPath}.tmp-${process.pid}-${Date.now()}`;
  writeFileSync(temp, text);
  renameSync(temp, patchPath);
}
```

**依据 2 · 源码核查**：[lib/index.js:1858-1864](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1858-L1864)

读回

```text
      if (route === '/save' && req.method === 'POST') {
        const result = await saveServer(ctx, await readJsonBody(req, lang), lang);
        cache = null;
        sendJson(res, 200, { ok: true, ...result, state: await listServers(lang) });
        return;
      }
      if (route === '/toggle' && req.method === 'POST') {
```

**依据 3 · 源码核查**：[lib/index.js:1531-1541](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1531-L1541)

重启接口检查

<details>
<summary>查看原文（11行）</summary>

```text
    return;
  }
  const fiber = entry.fiber;
  if (fiber === undefined || fiber.state === FIBER_DISPOSED) {
    throw new Error(tr(lang, 'restartUnmounted', { name: serverName }));
  }
  if (typeof fiber.restart !== 'function') {
    throw new Error(tr(lang, 'restartUnsupported'));
  }
  await fiber.restart();
}
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1553-1568](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1553-L1568)

重启条件

<details>
<summary>查看原文（16行）</summary>

```text
async function restartServer(ctx, input, lang = 'zh') {
  const id = typeof input.id === 'string' ? input.id : '';
  if (id === '') throw new Error(tr(lang, 'rowMissingId'));
  const { patchPath, profileDir } = resolvePatchPath(ctx);
  const { yaml, schema } = await loadYaml(ctx);
  const document = readDocument(readPatchText(patchPath), yaml, schema);
  const statusReaders = await prepareStatusReaders(ctx, profileDir);
  const inventory = buildInventory(ctx, document, lang, statusReaders);
  const server = inventory.servers.find((entry) => entry.id === id);
  if (server === undefined) throw new Error(tr(lang, 'restartTargetMissing', { id }));
  if (!server.enabled) throw new Error(tr(lang, 'restartDisabled', { name: server.serverName }));
  const entry = findEntry(ctx, server.serverName);
  if (entry === undefined) throw new Error(tr(lang, 'restartUnmounted', { name: server.serverName }));
  await remountEntry(entry, server.serverName, lang);
  return tr(lang, 'restarted', { name: server.serverName });
}
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 项目绑定能保证隔离吗？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

绑定用独立的表，先确认服务已知，再检查路径并去重，空路径列表会清除绑定。写入后触发 Agent 同步。有工具守卫且可识别服务和当前目录时，超出范围的调用可被拒绝。拿不到当前目录时该守卫直接返回，不能将绑定作为强制隔离保证。回退补丁也要另外核对绑定表。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1586-1626](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1586-L1626)

校验与绑定表

<details>
<summary>查看原文（41行）</summary>

```text
async function bindServer(ctx, input, lang = 'zh') {
  const serverName = typeof input.serverName === 'string' ? input.serverName.trim() : '';
  const invalid = validateServerName(serverName, lang);
  if (invalid !== null) throw new Error(invalid);

  const { patchPath, profileDir } = resolvePatchPath(ctx);
  const { yaml, schema } = await loadYaml(ctx);
  const document = readDocument(readPatchText(patchPath), yaml, schema);
  const statusReaders = await prepareStatusReaders(ctx, profileDir);
  const known = buildInventory(ctx, document, lang, statusReaders).servers.some(
    (server) => server.serverName === serverName,
  );
  if (!known) throw new Error(tr(lang, 'bindUnknownServer', { name: serverName }));

  const submitted = Array.isArray(input.paths) ? input.paths : [];
  const paths = [];
  for (const item of submitted) {
    if (typeof item !== 'string' || item.trim() === '') continue;
    const accepted = normalizeBindingPath(item);
    if (accepted === null) {
      throw new Error(tr(lang, 'bindPathsAbsolute', { path: item.trim() }));
    }
    if (paths.some((existing) => pathKey(existing) === pathKey(accepted))) continue;
    paths.push(accepted);
  }

  const table = readBindings(ctx);
  const servers = { ...table.servers };
  if (paths.length === 0) delete servers[serverName];
  else servers[serverName] = { paths };
  writeBindings(ctx, servers);
  syncAllAgents(ctx);

  return {
    action: paths.length === 0 ? 'cleared' : 'bound',
    serverName,
    paths,
    message:
      paths.length === 0
        ? tr(lang, 'bindCleared', { name: serverName })
        : tr(lang, 'bindSaved', { name: serverName }),
```

</details>

**依据 2 · 源码核查**：[lib/index.js:688-710](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L688-L710)

工具守卫及缺失目录

<details>
<summary>查看原文（23行）</summary>

```text
function applyProjectBindings(ctx) {
  let tools;
  try {
    tools = ctx.get('tools');
  } catch {
    tools = undefined;
  }
  if (tools !== undefined && typeof tools.guard === 'function') {
    ctx.effect(
      () =>
        tools.guard((exec) => {
          const serverName = serverOfToolName(exec?.name);
          if (serverName === undefined) return undefined;
          const binding = bindingOf(readBindings(ctx), serverName);
          if (binding === null) return undefined;
          const cwd = cwdOfAgent(ctx, exec.agent);
          if (cwd === undefined || cwd === '') return undefined;
          if (binding.paths.some((root) => isWithin(cwd, root))) return undefined;
          return bindingDenial(exec.name, serverName, cwd, binding.paths);
        }),
      'dsh-mcp-manager-plus: project binding guard',
    );
  }
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断管理页值得长期使用？

**研究主题**：贡献与相对优势、效果与总成本、采用判断、新假设与验证

#### 完整回答

频繁改名并需要检查项目范围的人，可在隔离配置用无副作用的测试服务对比手工补丁和设置页。核对行号标识、覆盖关系、运行工具和项目绑定，一次全部符合才算合格。若把补丁已存与工具已响应并列展示，记录误以为保存即生效的次数及核对分钟数。错误没减少或复核更慢则回到人工清单。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1412-1425](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1412-L1425)

保留行标识

<details>
<summary>查看原文（14行）</summary>

```text
    if (existing !== undefined) {
      // Rewriting through the block helper keeps every sibling row in the same
      // `- insert:` block, and keeps this row's id.
      const text = updateRowInBlock(
        document.parts,
        existing,
        { id: existing.id, name: MCP_CLIENT_PACKAGE, config },
        yaml,
        schema,
      );
      commit(patchPath, text, yaml, schema, lang);
      return { action: 'updated', id: existing.id, serverName };
    }

```

</details>

**依据 2 · 源码核查**：[lib/index.js:1562-1567](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1562-L1567)

运行检查

```text
  if (server === undefined) throw new Error(tr(lang, 'restartTargetMissing', { id }));
  if (!server.enabled) throw new Error(tr(lang, 'restartDisabled', { name: server.serverName }));
  const entry = findEntry(ctx, server.serverName);
  if (entry === undefined) throw new Error(tr(lang, 'restartUnmounted', { name: server.serverName }));
  await remountEntry(entry, server.serverName, lang);
  return tr(lang, 'restarted', { name: server.serverName });
```

**依据 3 · 源码核查**：[lib/index.js:1612-1621](https://github.com/appthin/dsh-mcp-manager-plus/blob/ca4c48f69ebf2bc956bee0906ff48f8de2a4b3d0/lib/index.js#L1612-L1621)

独立绑定表

<details>
<summary>查看原文（10行）</summary>

```text
  const table = readBindings(ctx);
  const servers = { ...table.servers };
  if (paths.length === 0) delete servers[serverName];
  else servers[serverName] = { paths };
  writeBindings(ctx, servers);
  syncAllAgents(ctx);

  return {
    action: paths.length === 0 ? 'cleared' : 'bound',
    serverName,
```

</details>

#### 缺口

- 缺真实工具响应和跨进程并发测试。
  **影响**：无法保证运行状态或并发编辑安全。
  **进一步探讨**：在隔离配置核对变更前后文件及只读工具输出。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
