# Sedimem 记忆中心

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bb2ed46](https://github.com/Old-Friends-Gathering/sedimem/tree/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem)

<!-- BEGIN META -->
[![GitHub ★ 101](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=101&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Old-Friends-Gathering/sedimem)
<!-- END META -->

> **功能**：在 DSH 侧边栏打开本地 Sedimem 观察台，查看记忆变化、图谱和治理状态，支持复用外部观察台或启动内嵌服务。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 的明确增量是在 DSH 内显示同一观察台，并让用户有外部服务与内嵌兜底两个入口，可按当前分库观察治理状态。

> **主要限制**：[Q03](#research-q03) 显示，固定内嵌入口显式开启写能力，文档只读描述不足以判断实际权限。可选提示上下文也会影响模型所见资料，需分别检查当前配置。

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
  - [Q01 · 插件面板和独立记忆系统是什么关系？](#detail-section-11)
  - [Q02 · 观察台如何复用、兜底和退出？](#detail-section-12)
  - [Q03 · 观察、实际写权限、遗忘及模型注入如何区分？](#detail-section-13)
  - [Q04 · 哪些场景可以有限试用，代价和前提是什么？](#detail-section-14)
  - [Q05 · 如何验证观察台切换后实际能力更容易被用户看见？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已在本机维护 Sedimem 分库的 DSH 使用者，可在侧栏检查近期变化、冲突或条目来源，并核对当前观察台连接。

已有观察台可独立在浏览器打开。该子包增加宿主内状态、同源页面与进程兜底，独立 MCP 仍按另行配置工作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆中心视图 | 在 DSH 中观察记忆与卫生状态 | 依赖已核对的本地 observer 和分库 |
| 同源代理 | 将请求交给实际观察台 | 仅按当前宿主与 observer 门禁保证访问 |
| 内嵌兜底 | 现有观察台不可达时拉起随包版本 | 当前入口启用写模式，需核对实际配置 |
| 上下文注入 | 在显式指定分库中准备提示文本 | 默认关闭，机会有限且取决宿主接口 |
| 治理与遗忘 | 内嵌服务能处理受控编辑及墓碑 | 需有效写权限，墓碑与物理删除有时间边界 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 slots、webServer | 面板必需 | 路由、内页和侧栏 | 面板不能按设定打开 |
| 本机既有 observer 或内嵌 Node | 其一必需 | 服务和查询视图 | 启动或代理返回错误 |
| 可访问且适当受保护的 memoHome | 数据访问必需 | 读分库及派生配置 | 显示为空或返回错误 |
| SQLite/FTS | 选用该后端时必需 | 构造词法索引 | 明确报索引不可用 |
| 明确分库及宿主提示接口 | 开启注入时必需 | 每步读入范围内的摘要 | 不挂载或降级为空 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备试用分库 | 用户选择独立 profile 和可丢弃记忆 | 不与生产目录混合 |
| 确认观察 | 用户打开面板查看版本、当前分库与来源 | 状态需和已知分库数据一致 |
| 核查权限 | 用户比较当前 observer 实际模式和配置 | 能判断何处可能写入及是否启用注入 |
| 退出 | 用户关闭插件并检查仍需的外部服务 | 分别确认进程和数据各自状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地 Node、磁盘和宿主资源 | 核对 profile、进程、分库和权限 | 运行时兼容尚未独立验证 |
| 持续使用 | 索引和观察台常驻资源 | 核对升版和双模式切换 | 常驻资源与时间未测 |
| 失败恢复 | 重建派生数据或启动观察台 | 区别数据源、认证失败和写入风险 | 未测实际恢复耗时 |
| 退出 | 既有分库和外部服务仍需留存 | 关面板并逐项核对相关进程 | 不会自动移除既有记忆 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主内观察 | 界面插槽、iframe 与本机代理 | 真实 DSH 版本兼容性 |
| 兜底与复用 | 可达性探测与子进程管理 | 切换及分库一致性 |
| 权限辨识 | 后端写开关与接口门禁有接线 | 合法请求在实际代理部署是否可写 |
| 可选上下文 | 显式范围、缓存和信任筛选 | 实际模型数据处理与影响 |

> **思考**：[Q03](#research-q03) 显示，固定内嵌入口显式开启写能力，文档只读描述不足以判断实际权限。可选提示上下文也会影响模型所见资料，需分别检查当前配置。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 的明确增量是在 DSH 内显示同一观察台，并让用户有外部服务与内嵌兜底两个入口，可按当前分库观察治理状态。

[Q02](#research-q02) 利用宿主卸载释放内嵌服务，固定测试以 CURRENT 比对嵌入数据。真正的版本、分库及权限仍要从活动服务重新核对，健康位不足以确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 显示，固定内嵌入口显式开启写能力，文档只读描述不足以判断实际权限。可选提示上下文也会影响模型所见资料，需分别检查当前配置。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先用合成分库和独立 profile 验证当前观察台、分库、实际写模式及是否加载提示上下文。对于要求严格只读的日常使用，只有确认有效模式后再接入真实分库。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主面板、观察台生命周期、写模式门禁和可选注入。没有实机写入、MCP 或模型验证。切换摘要是待验证设计。

- 已检查：作者 README、包清单、源码路径 plugin/dsh-sedimem/package.json、plugin/dsh-sedimem/cordis.patch.yml、plugin/dsh-sedimem/lib/index.js、plugin/dsh-sedimem/lib/client.js、plugin/dsh-sedimem/README.md、plugin/dsh-sedimem/lib/src/index/create-index.js、plugin/dsh-sedimem/test/host.test.js、plugin/dsh-sedimem/lib/observer-entry.mjs、plugin/dsh-sedimem/lib/src/web/server.js、plugin/dsh-sedimem/lib/src/web/api/write.js、plugin/dsh-sedimem/lib/src/api/write-path.js、plugin/dsh-sedimem/lib/pre-step.js、plugin/dsh-sedimem/lib/inject-core.js、plugin/dsh-sedimem/lib/src/web/api/read.js 及固定范围 inventory；组件：plugin/dsh-sedimem。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交抽查子包入口、Web 代理、观察台生命周期、内嵌写模式、底层遗忘及可选提示注入。未运行插件、MCP、索引或模型，未读取真实用户分库。
- 下一步：使用可丢弃分库核对真实宿主中外部到内嵌的选择、合法观察、有效写模式及停用回读。使用虚构数据验证注入来源和所见范围。

**分析版本**

- **仓库**：[Old-Friends-Gathering/sedimem](https://github.com/Old-Friends-Gathering/sedimem)
- **版本号**：0.2.0（[固定提交 bb2ed46](https://github.com/Old-Friends-Gathering/sedimem/tree/bb2ed46af05807d122af8feb41afe192ba5e9e2e)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出在模式切换后绑定源和有效写模式的摘要，尝试减少只凭健康灯判断配置的错误。需用合成数据对照现有 UI。

使用可丢弃分库核对真实宿主中外部到内嵌的选择、合法观察、有效写模式及停用回读。使用虚构数据验证注入来源和所见范围。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 139 | 27786 | 20208 | 6030 | — |
| .mjs | source | 1 | 41 | 29 | 7 | — |
| .md | source | 1 | 78 | — | — | 697 |
| .js | test | 2 | 476 | 393 | 51 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Old-Friends-Gathering/sedimem/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 101](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=101&color=737b86&logo=github)](https://github.com/Old-Friends-Gathering/sedimem/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 100](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=100&color=737b86&logo=github)](https://github.com/Old-Friends-Gathering/sedimem/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查在 DSH 中观察 Sedimem 分库的实际路径、读写及上下文边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件面板和独立记忆系统是什么关系？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已经在本机维护 Sedimem 分库、想检查当天变化或冲突的 DSH 使用者，可以从侧栏打开记忆中心。合格结果是能确认当前数据目录、分库、观察台模式并查到已知记忆。原办法是在独立浏览器打开同一个观察台，插件增加 DSH 内页和兜底子进程入口，降低上下文切换。

包级补丁挂载根入口；根通过 webServer 注册两条路线，Web 客户端通过 slots 注册中间页和侧栏。iframe 指向 DSH 同源代理。作者明确把 memory 工具的 MCP 注册放在另一条配置链。本次没有把仓库其他运行方式的总能力都算作宿主面板增量。读取展示的实体是真实既有 observer 或同包兜底 observer，切换后仍需检查指向的分库。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-sedimem/package.json:16-33](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/package.json#L16-L33)

根、Web 与 bundle 声明。

<details>
<summary>查看原文（18行）</summary>

```text
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js"
  },
  "dsh": {
    "engines": {
      "dsh": ">=0.2.1-rc.2"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-layout"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-sedimem/cordis.patch.yml:4-6](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/cordis.patch.yml#L4-L6)

独立挂载子包。

```text
- insert:
    - id: dsh-sedimem
      name: dsh-sedimem
```

**依据 3 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:375-392](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L375-L392)

注册及释放路线。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.effect(() => {
    const disposers = [ctx.webServer.register(uiRoute), ctx.webServer.register(healthRoute)];
    return () => {
      for (const dispose of disposers) {
        try { dispose(); } catch { /* 已注销 */ }
      }
      if (child) {
        const dying = child;
        try { dying.kill('SIGTERM'); } catch { /* 已退出 */ }
        const killer = setTimeout(() => {
          try { dying.kill('SIGKILL'); } catch { /* 已退出 */ }
        }, 2000);
        killer.unref?.();
        child = null;
        port = 0;
      }
    };
  }, `${PKG_ID}: routes + observer child`);
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-sedimem/lib/client.js:91-109](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/client.js#L91-L109)

iframe 与本地浏览器退路。

<details>
<summary>查看原文（19行）</summary>

```text
				react.createElement('iframe', {
					src: UI_SRC,
					title: 'sedimem memory center',
					style: { flex: 1, width: '100%', border: 'none', minHeight: 0, background: '#0b0e14' },
				}),
				react.createElement(
					'div',
					{
						style: {
							display: 'flex', alignItems: 'center', gap: 8,
							padding: '4px 10px', fontSize: 12, opacity: 0.75,
							borderTop: '1px solid rgba(127,127,127,.25)', flexShrink: 0,
						},
					},
					react.createElement('span', null, label),
					react.createElement(
						'a',
						{ href: UI_SRC, target: '_blank', rel: 'noreferrer', style: { marginLeft: 'auto' } },
						zh() ? '新窗口打开' : 'open in new tab',
```

</details>

**依据 5 · 源码核查**：[plugin/dsh-sedimem/lib/client.js:115-136](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/client.js#L115-L136)

实际宿主 UI 插槽。

<details>
<summary>查看原文（22行）</summary>

```text
		/** 注册侧边栏行与中列页；座位由壳插件声明，未声明时静默缺席而不是崩启动。 */
		function registerMemoryCenter(ctx) {
			const slots = ctx.slots;
			const disposers = [];
			disposers.push(slots.inject('sidebar.panellist', () => slots.register(
				{
					name: 'sidebar.panellist',
					id: PANEL_ID,
					order: PANEL_ORDER,
					label: () => (zh() ? '记忆中心' : 'Memory'),
				},
				MemoryPanelIcon,
			)));
			disposers.push(slots.inject('main', () => slots.register(
				{ name: 'main', key: PANEL_ID },
				MemoryCenterPage,
			)));
			return () => { for (const dispose of disposers.splice(0)) dispose(); };
		}

		/** 需要的客户端服务（fiber inject 等待：slots 未就绪前 apply 不执行）。 */
		const inject = ['slots'];
```

</details>

**依据 6 · 作者声明**：[plugin/dsh-sedimem/README.md:3-14](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/README.md#L3-L14)

作者定义面板和独立 MCP 范围。

<details>
<summary>查看原文（12行）</summary>

````text
把 [sedimem](https://github.com/Old-Friends-Gathering/sedimem) 的只读观察台（今日变化 / 记忆图谱 / 卫生洞察）装进 DeepSeek Harness 的侧边栏：一行「记忆中心」，点击进入中列整页。

```
DSH 侧边栏
└── 记忆中心 ──→ 中列 iframe（同源代理）
                 └── sedimem 观察台（今日 / 图谱 / 卫生，只读）
```

## 它不替换任何东西

- **MCP 记忆工具（`memory_*`）与本插件无关**：工具仍由 `dsh-mcp-client` + sedimem MCP server 那行 cordis 配置提供，三端（DSH / Codex / Claude Code）共用 `~/.memo` 的既有链路原样保留。
- 插件优先**复用已经在跑的观察台**（配了 `observerUrl` 且活着就直接代理）；探测不到才启动内嵌副本兜底——所以本机 launchd 常驻的那份永远是唯一事实源，不会出现第二套会漂移的代码。
````

</details>

#### 缺口

- 无本版 DSH 面板装载及实际分库识别记录。
  **影响**：不能确认不同宿主版本是否均提供所需插槽。
  **进一步探讨**：在隔离 profile 用虚构记忆确认显示的数据和分库。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 观察台如何复用、兜底和退出？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

宿主优先判断是否配置了可达的本机 observer。实际的健康探测向摘要路径请求，任何非服务器错误的响应都视为端口活着，以兼容需要凭据才读到摘要；因此这一步不能证明对端确实是指定版本或分库。外部可达时切到它并收回当前内嵌子进程。不可达时懒启动随包 Node 入口，共用一个启动 Promise，选择配置或最新修改的分库，等待就绪并在失败时退回错误。关闭插件注销路由和内嵌进程，外部常驻服务自行管理。

仅 health 读取不会主动拉起观察台。页面只在挂载时读取一次状态，iframe 可随后触发启动，因此状态条和实际 observer 切换可能需要刷新才能对上。内嵌 observer 的查询后端默认可用内存索引，启用 SQLite/FTS 的配置还依赖环境支持，缺依赖明确报错。发布 README 提到内嵌代码从 v0.3 复制，固定测试则读取 versions/CURRENT，本次在 Git 比对了嵌入 Web server 和写入核心与固定 v1.4 对应对象，二者分别相同。该抽查不意味着所有上游模块都独立复验。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:149-164](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L149-L164)

探测实际判据是 HTTP 活跃，不能确认身份。

<details>
<summary>查看原文（16行）</summary>

```text
/** 探测观察台 /api/summary 是否 200。 */
function probeOk(port) {
  return new Promise((resolve) => {
    const req = httpRequest(
      { host: '127.0.0.1', port, path: '/api/summary', method: 'GET', timeout: 900 },
      (res) => {
        res.resume();
        // 存活判定：任何 <500 的 HTTP 响应都算活着（v1.4 起 /api 匿名是 401——
        // 401 恰恰证明服务在响应；把 401 当死会误判外部观察台下线，插件错走内嵌旧副本，issue #241）
        resolve(res.statusCode >= 100 && res.statusCode < 500);
      },
    );
    req.on('error', () => resolve(false));
    req.on('timeout', () => { req.destroy(); resolve(false); });
    req.end();
  });
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:214-261](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L214-L261)

外部优先、切换和内嵌建立/失败分支。

<details>
<summary>查看原文（48行）</summary>

```text
  async function ensureObserver() {
    // 注意：probeOk 返回 Promise，必须 await（漏掉 = Promise 恒真，死掉的外部观察台永远复用）
    if (externalPort && (await probeOk(externalPort))) {
      if (mode === 'embedded' && child) {
        try { child.kill('SIGTERM'); } catch { /* 已退出 */ }
        child = null;
        port = 0;
        log('external observer reachable; embedded copy retired');
      }
      if (mode !== 'external') log(`using external observer at ${externalUrl}`);
      mode = 'external';
      starting = null; // 成功即清：外部死掉后下一次调用能重新决策
      return externalPort;
    }
    if (mode === 'embedded' && child && child.exitCode === null && !child.killed) return port;
    if (starting) return starting;
    starting = (async () => {
      // 内嵌兜底（外部恢复后由上面的升级逻辑收回；此处不再重复探外部）
      const chosen = config.port ?? (await pickFreePort());
      const env = { ...process.env, MEMO_HOME: memoHome, MEMO_PORT: String(chosen) };
      const scope = config.scope ?? newestScope(memoHome);
      if (scope) env.MEMO_SCOPE = scope;
      const proc = spawn(nodePath, [observerEntry], {
        env,
        stdio: ['ignore', 'pipe', 'pipe'],
      });
      child = proc;
      proc.stdout.on('data', (chunk) => log('observer:', String(chunk).trim()));
      proc.stderr.on('data', (chunk) => warn('observer:', String(chunk).trim()));
      proc.on('exit', (code, signal) => {
        if (child === proc) { child = null; port = 0; if (mode === 'embedded') mode = null; starting = null; }
        warn(`observer exited (code=${code} signal=${signal})`);
      });
      const deadline = Date.now() + READY_TIMEOUT_MS;
      for (;;) {
        if (child !== proc) throw new Error('observer exited during startup');
        if (await probeOk(chosen)) {
          port = chosen;
          mode = 'embedded';
          log(`embedded observer ready on 127.0.0.1:${chosen} (scope=${scope ?? 'auto'})`);
          starting = null; // 成功即清：子进程 exit 回调里也会清，这里兜启动即成功的路径
          return chosen;
        }
        if (Date.now() > deadline) {
          const err = new Error(`observer not ready within ${READY_TIMEOUT_MS}ms on port ${chosen}`);
          err.code = 'E_OBSERVER_TIMEOUT';
          try { proc.kill('SIGTERM'); } catch { /* 已退出 */ }
          throw err;
```

</details>

**依据 3 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:349-370](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L349-L370)

健康页可选摘要，活跃与详情分开。

<details>
<summary>查看原文（22行）</summary>

```text
      const externalAlive = mode === 'external' && externalPort > 0 && await probeOk(externalPort);
      const embeddedAlive = mode === 'embedded' && child !== null && child.exitCode === null && !child.killed;
      let summary = null;
      const livePort = externalAlive ? externalPort : embeddedAlive ? port : 0;
      if (livePort && await probeOk(livePort)) {
        try {
          // v1.4 起 /api 需要 Bearer token（P0b 安全最小集）：不带就是 401，
          // 壳会拿不到 version/scope，退化为「观察台运行中」甚至 unknown。
          const token = webToken(memoHome);
          const headers = token ? { authorization: `Bearer ${token}` } : {};
          const r = await fetch(`http://127.0.0.1:${livePort}/api/summary`, { headers });
          if (r.ok) summary = await r.json();
        } catch { summary = null; }
      }
      writeJson(res, 200, {
        ok: true,
        running: externalAlive || embeddedAlive,
        mode: externalAlive ? 'external' : embeddedAlive ? 'embedded' : null,
        configuredExternal: externalPort > 0,
        memoHome,
        port: livePort || null,
        summary,
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:375-392](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L375-L392)

释放当前路线及内部进程。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.effect(() => {
    const disposers = [ctx.webServer.register(uiRoute), ctx.webServer.register(healthRoute)];
    return () => {
      for (const dispose of disposers) {
        try { dispose(); } catch { /* 已注销 */ }
      }
      if (child) {
        const dying = child;
        try { dying.kill('SIGTERM'); } catch { /* 已退出 */ }
        const killer = setTimeout(() => {
          try { dying.kill('SIGKILL'); } catch { /* 已退出 */ }
        }, 2000);
        killer.unref?.();
        child = null;
        port = 0;
      }
    };
  }, `${PKG_ID}: routes + observer child`);
```

</details>

**依据 5 · 源码核查**：[plugin/dsh-sedimem/lib/client.js:59-84](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/client.js#L59-L84)

挂载单次健康读取和显示。

<details>
<summary>查看原文（26行）</summary>

```text
		/**
		 * 中列页：整幅 iframe + 底部状态条。
		 * health 只探一次（观察台数据在 iframe 内自刷）；失败可见、给逃生口，不白屏。
		 */
		function MemoryCenterPage() {
			const [state, setState] = react.useState({ status: 'loading' });
			react.useEffect(() => {
				let alive = true;
				fetch(HEALTH)
					.then((r) => r.json())
					.then((j) => {
						if (alive) setState({ status: 'ok', running: !!j.running, mode: j.mode ?? null, summary: j.summary || null });
					})
					.catch(() => {
						if (alive) setState({ status: 'error' });
					});
				return () => { alive = false; };
			}, []);
			const label = react.useMemo(() => {
				if (state.status === 'loading') return zh() ? '检查观察台…' : 'checking observer…';
				if (state.status === 'error') return zh() ? '观察台状态未知（宿主路由未就绪？）' : 'observer status unknown';
				if (!state.running) return zh() ? '观察台待启动（首次打开自动拉起）' : 'observer idle (starts on first open)';
				const s = state.summary;
				if (s && s.version) return `sedimem ${s.version} · ${s.scope ?? ''}${state.mode === 'external' ? ' · 复用常驻观察台' : ''}`;
				return zh() ? '观察台运行中' : 'observer running';
			}, [state]);
```

</details>

**依据 6 · 源码核查**：[plugin/dsh-sedimem/lib/src/index/create-index.js:29-59](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/src/index/create-index.js#L29-L59)

默认词法索引、选用 SQLite 时的依赖。

<details>
<summary>查看原文（31行）</summary>

```text
 */
export function createIndex({ policy, memoHome, scope = 'default', clock, sqliteModule } = {}) {
  const base = createLexicalIndex({ policy, memoHome, scope, clock, sqliteModule });
  const hybrid = maybeWrapHybrid(base, { policy, memoHome, scope, clock });
  return hybrid ?? base;
}

/**
 * 只构造词法索引（memory / sqlite）。语义道是外挂包装，不改变词法后端的语义。
 */
function createLexicalIndex({ policy, memoHome, scope, clock, sqliteModule }) {
  const backend = policy?.index?.backend ?? 'memory';
  if (backend === 'memory') return new InvertedIndex({ clock });
  if (backend !== 'sqlite') {
    throw invalidArg(`createIndex: unknown index.backend ${JSON.stringify(backend)} (expected 'memory' | 'sqlite')`);
  }

  const mod = sqliteModule !== undefined ? sqliteModule : loadSqliteModule();
  if (!mod || typeof mod.DatabaseSync !== 'function') {
    throw coded(
      'E_INDEX_UNAVAILABLE',
      'createIndex: node:sqlite unavailable (upgrade Node >= 22.5, or set index.backend to "memory")',
    );
  }
  // FTS5 可用性探测（编译期可能被裁掉的组件，不能等第一次 search 才炸）
  try {
    const probe = new mod.DatabaseSync(':memory:');
    try {
      probe.exec('create virtual table probe_fts using fts5(x);');
    } finally {
      probe.close();
```

</details>

**依据 7 · 作者声明**：[plugin/dsh-sedimem/test/host.test.js:88-103](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/test/host.test.js#L88-L103)

作者测试按 CURRENT 核对嵌入文件字节。

<details>
<summary>查看原文（16行）</summary>

```text
test('内嵌副本与 versions/CURRENT 哈希一致（防漂移，issue #241）', { timeout: 15000 }, () => {
  const current = readFileSync(path.join(repoRoot, 'versions', 'CURRENT'), 'utf8').trim();
  const roots = [
    [path.join(pkgRoot, 'lib', 'src'), path.join(repoRoot, 'versions', current, 'src')],
    [path.join(pkgRoot, 'lib', 'ui'), path.join(repoRoot, 'versions', current, 'ui')],
    [path.join(pkgRoot, 'lib', 'config'), path.join(repoRoot, 'versions', current, 'config')],
  ];
  for (const [embedded, source] of roots) {
    const files = readdirSync(source, { recursive: true }).filter((f) => statSync(path.join(source, f)).isFile());
    assert.ok(files.length > 0, `${source} 应有文件`);
    for (const f of files) {
      const a = createHash('sha256').update(readFileSync(path.join(embedded, f))).digest('hex');
      const b = createHash('sha256').update(readFileSync(path.join(source, f))).digest('hex');
      assert.equal(a, b, `内嵌副本漂移：${f}（跑 scripts/sync-from-current.sh 同步）`);
    }
  }
```

</details>

#### 缺口

- 未实际运行外部服务停启、权限失配或运行时兼容用例。
  **影响**：无法确定翻转是否会中断待处理操作。
  **进一步探讨**：使用独立 fixture 观察进程、响应和面板切换。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 观察、实际写权限、遗忘及模型注入如何区分？

**研究主题**：缺陷与关键质疑、功能与机制、工程质量与复用

#### 完整回答

插件说明把面板称作只读，但固定内嵌入口确实传入 write:true，后端具有受条件约束的写处理。宿主代理转发原方法，访问限制与 observer 的认证、写模式及严格同源检查分属不同层。由此可以确认兜底服务不是纯展示实现。目前没有实机证据表明通过每种 DSH 启动方式都能完成合法编辑，代理与 observer 端口的同源判定需作为验证条件。为了只看数据，应先验证有效写模式而不是直接依赖 README 或“运行中”标签。

底层 forget 记录追加墓碑，purge 选项标记允许以后压实，不能用它证明原文立即移除。另一条路径是可选 Agent 提示上下文。默认不打开，且分库必须来自显式配置或环境；缺 DSH 提示接口时只做缓存准备，不注入。构建裁剪条目，排除标为可疑的条目，未受信捕获项默认用只含身份和类型的结构化表示。注入可能随正常 DSH 模型请求发送，仍需根据模型部署决定是否可共享。它与 MCP 查询、写入和 CLI 治理保持独立。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-sedimem/lib/observer-entry.mjs:19-25](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/observer-entry.mjs#L19-L25)

启动时实际启用写模式。

```text
let web;
try {
  web = await createWebServer({ memoHome, scope, port, host: '127.0.0.1', includeUi: true, write: true });
} catch (err) {
  process.stderr.write(`observer-entry: ${err?.code ?? 'E_START'} ${err?.message ?? err}\n`);
  process.exit(1);
}
```

**依据 2 · 源码核查**：[plugin/dsh-sedimem/lib/src/web/server.js:49-71](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/src/web/server.js#L49-L71)

写模式的配置与启动认证。

<details>
<summary>查看原文（23行）</summary>

```text
export async function createWebServer({
  memoHome, scope, port = 7788, host = '127.0.0.1', includeUi = true, service,
  write = process.env.MEMO_WRITE === '1', // W7：默认只读；显式 {write:true} 或 MEMO_WRITE=1 才开放写端点
  writeEnabled, // v1.2：与 write 等价的显式别名（插件/测试按 createWebServer({writeEnabled:true}) 调用）
  token, // B4：测试/嵌入方可显式指定；缺省则每次启动重新生成并写入 <memoHome>/web-token
} = {}) {
  const writable = writeEnabled === true || write === true;
  // W7：把「是否可写」同步到进程环境，供 /api/summary 与 UI 只读门禁读取（避免再穿一层参数）
  if (writable) process.env.MEMO_WRITE = '1';

  if (!memoHome) throw invalidArg('createWebServer: memoHome is required');
  // 裁决 41：只绑回环是结构保证，不是门禁纪律——传递 0.0.0.0/局域网 IP 一律拒绝
  if (!isLoopbackHost(host)) {
    throw invalidArg(`createWebServer: host must be loopback (127.0.0.0/8 or ::1), got ${host}`);
  }
  const svc = service ?? await createMemoryService({ memoHome, scope });
  // B4：浏览器面与 MCP 面共用同一个 token 文件；每次启动重新生成（docs/plans/v1.4-p0b.md B4）。
  await ensureMemoDir(memoHome);
  // 多个 serve/插件进程共享同一个 MEMO_HOME：后启动的不能轮换 token，否则先启动的页面立刻 401。
  // 有 token 文件就复用；只有第一次（文件不存在）才生成。
  let sessionToken = typeof token === 'string' && token !== ''
    ? token
    : (await readWebToken(memoHome).catch(() => null)) ?? await issueWebToken(memoHome);
```

</details>

**依据 3 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:276-299](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L276-L299)

代理原方法和请求体，给需要的 API 提供认证。

<details>
<summary>查看原文（24行）</summary>

```text
  function proxyTo(obsPort, req, res, target) {
    const headers = { ...req.headers };
    delete headers.host;
    delete headers.connection;
    delete headers['content-length']; // node 会按实际 body 重算
    // iframe 与观察台跨源（插件路由在宿主源上，观察台在 127.0.0.1:port），
    // 浏览器 Cookie 到不了观察台；插件在服务端补 Bearer（v1.4 起 /api 全鉴权，P0b）。
    if (target.startsWith('/api/') && !headers.authorization) {
      const token = webToken(memoHome);
      if (token) headers.authorization = `Bearer ${token}`;
    }
    const upstream = httpRequest(
      { host: '127.0.0.1', port: obsPort, path: target, method: req.method, headers },
      (up) => {
        res.writeHead(up.statusCode ?? 502, up.headers);
        up.pipe(res);
      },
    );
    upstream.on('error', (err) => {
      warn('proxy:', err?.message ?? err);
      if (!res.headersSent) writeJson(res, 502, { error: 'observer unavailable' });
      else res.end();
    });
    req.pipe(upstream);
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-sedimem/lib/src/web/server.js:125-145](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/src/web/server.js#L125-L145)

后端 API 的鉴权及方法限制。

<details>
<summary>查看原文（21行）</summary>

```text
    if (pathname.startsWith('/api/')) {
      // 2) token 强校验：所有 /api/* 一律先认证，再谈方法/参数。
      //    顺序讲究：未认证请求不应看到 404/405 这类「端点存不存在」的信号。
      if (!tokensEqual(presentedToken(req), sessionToken)) {
        // 多个 serve/插件进程共享同一个 MEMO_HOME 时，后启动的会轮换 web-token。
        // 内存里的旧 token 不能把新页面锁死：失配时读一次磁盘，仍不匹配才 401。
        const latest = await readWebToken(memoHome).catch(() => null);
        if (!latest || !tokensEqual(presentedToken(req), latest)) {
          unauthorized(res);
          return;
        }
        sessionToken = latest;
      }
      // W7+I52：POST 只放行写端点（后续仍有 只读门禁/Origin 校验 在 write 通道内执行）；其余一律 405。
      // 放行名单 = api/write.js 的 WRITE_ROUTES 键集；handlers.js 的 WRITE_PATHS 刻意不含
      // /api/tasks/segment-remove（POST 它在 handleApi 里 404），两份名单不同是既有行为。
      const isWritePost = req.method === 'POST' && WRITE_API_PATHS.has(pathname);
      if (req.method !== 'GET' && !isWritePost) {
        sendError(res, 405, 'E_METHOD', `${req.method} not allowed (read-only GET API)`);
        return;
      }
```

</details>

**依据 5 · 源码核查**：[plugin/dsh-sedimem/lib/src/web/api/write.js:265-279](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/src/web/api/write.js#L265-L279)

进入写处理还需要写模式与严格同源。

<details>
<summary>查看原文（15行）</summary>

```text
export async function handleWriteApi(service, pathname, body, opts) {
  const isTaskWrite = pathname === '/api/tasks/rename' || pathname === '/api/tasks/remove'
    || pathname === '/api/tasks/capture' || pathname === '/api/tasks/segment-remove'
    || pathname === '/api/tasks/archive'
    || pathname === '/api/records/tombstone';
  if (isTaskWrite && opts?.write !== true) {
    throw coded('E_READ_ONLY', '服务处于只读模式：任务库写操作需启动时传 {write:true} 或设置 MEMO_WRITE=1');
  }
  assertWritable(opts);
  // 防 CSRF：Origin 必须与 Host 同源（比较实现在 auth.js 的 assertSameOriginStrict，docs/02 §3.24 B4）
  assertSameOriginStrict(opts?.req, opts?.serverPort);
  const handler = WRITE_ROUTES[pathname];
  if (!handler) return { status: 404, body: { ok: false, code: 'E_NOT_FOUND', message: `unknown endpoint: ${pathname}` } };
  const payload = await handler(service, body);
  return { status: 200, body: { ok: true, ...payload } };
```

</details>

**依据 6 · 源码核查**：[plugin/dsh-sedimem/lib/src/api/write-path.js:269-282](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/src/api/write-path.js#L269-L282)

遗忘是新记录，purge 标记延迟压实。

<details>
<summary>查看原文（14行）</summary>

```text
export async function forgetRecord(svc, { id, mode = 'tombstone', reason }) {
  svc._ensureOpen();
  const rec = svc._records.get(id);
  if (!rec) throw notFound(`forget: record ${id} not found`);
  // purge 只是「允许将来被压实掉」的标记，不是立即删除：误记 purge 也还能 as-of 回查，直到 compact 越过 grace。
  const tags = mode === 'purge' && !rec.tags.includes('purge') ? [...rec.tags, 'purge'] : rec.tags;
  const tomb = withPatch(rec, {
    status: 'tombstoned',
    validTo: rec.validTo ?? svc._nowIso(),
    scope: svc.scope, // 裁决 111：同上，避免把墓碑写回遗留 scope 文件
    tags,
  });
  await svc._commit(tomb, 'forget', { mode, reason: reason ?? null });
  return { id, status: 'tombstoned' };
```

</details>

**依据 7 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:395-408](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L395-L408)

提示注入默认关闭且错误不拖累面板。

<details>
<summary>查看原文（14行）</summary>

```text
  // 可选接缝出问题绝不能把面板拖黑（v0.4.3 之前的写法会：apply 抛错 → 路由没注册）。
  try {
    const injectEnabled = config?.inject?.enabled === true
      || String(process.env.SEDIMEM_INJECT ?? '').toLowerCase() === 'on';
    if (injectEnabled) {
      const state = registerPreStep(ctx, {
        config: { inject: { ...config?.inject, enabled: true, scope: config?.inject?.scope ?? config?.scope } },
        memoHome,
        log: (msg) => log(msg),
      });
      if (!state.registered) warn(`per-step injection not registered (${state.mode ?? 'no-hook'})`);
    }
  } catch (err) {
    warn('per-step injection failed, memory panel unaffected:', err?.message ?? err);
```

</details>

**依据 8 · 源码核查**：[plugin/dsh-sedimem/lib/pre-step.js:40-55](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/pre-step.js#L40-L55)

显式开启并提供分库才进入。

<details>
<summary>查看原文（16行）</summary>

```text
export function registerPreStep(ctx, { config = {}, memoHome, log = () => {} } = {}) {
  const inject = config.inject ?? {};
  if (inject.enabled !== true) return { registered: false };
  if (!memoHome || typeof memoHome !== 'string') {
    const err = new Error('registerPreStep: memoHome is required when inject.enabled');
    err.code = 'E_INVALID_ARG';
    throw err;
  }
  const maxChars = Number.isFinite(inject.maxChars) ? inject.maxChars : 1200;
  // 对抗审核 S-7：**绝不**用「最近修改的分库」猜 scope —— 那会把别的项目记忆注入进来。
  // 只认显式配置或 MEMO_SCOPE；都没有就宁可不注入（fail closed）。
  const configured = typeof inject.scope === 'string' && inject.scope !== '' ? inject.scope : '';
  const scope = configured !== '' ? configured : (process.env.MEMO_SCOPE ?? '').trim();
  if (!scope) {
    log(`${TAG} no explicit scope (config.inject.scope / MEMO_SCOPE), injection stays idle`);
    return { registered: false };
```

</details>

**依据 9 · 源码核查**：[plugin/dsh-sedimem/lib/pre-step.js:83-114](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/pre-step.js#L83-L114)

接宿主动态提示上下文及无接缝的降级。

<details>
<summary>查看原文（32行）</summary>

```text
  // ① 主接缝：systemPrompt.context —— 动态 text 函数，每步渲染时读缓存
  const prompt = ctx?.systemPrompt;
  if (prompt && typeof prompt.context === 'function') {
    try {
      prompt.context({
        name: 'dsh-sedimem:memory-index',
        // 排在 team identity(125) 之后、harness source(200) 之前：
        // 记忆目录属于「环境事实」，不该抢在身份之后、也不该落到部署说明之后。
        order: 150,
        required: false,
        text: () => cached,
      });
      // ② 辅助：每步开始前刷新缓存（不碰 messages）
      if (typeof ctx.on === 'function') {
        try {
          ctx.on('agent/pre-step', async (_payload, next) => {
            await refresh();
            if (typeof next === 'function') await next();
          });
        } catch (e) {
          log(`${TAG} ctx.on('agent/pre-step') unavailable: ${e?.message ?? e}`);
        }
      }
      log(`${TAG} per-step injection enabled (maxChars=${maxChars}, scope=${scope})`);
      return { registered: true, mode: 'systemPrompt' };
    } catch (e) {
      log(`${TAG} ctx.systemPrompt.context failed: ${e?.message ?? e}`);
    }
  }

  // ③ 没有 systemPrompt 接缝：保留缓存刷新，不做注入（诚实降级，不假装成功）
  log(`${TAG} no systemPrompt.context on host — injection idle (cache refresh only)`);
```

</details>

**依据 10 · 源码核查**：[plugin/dsh-sedimem/lib/inject-core.js:68-76](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/inject-core.js#L68-L76)

结构化捕获项只带标识和种类。

```text
 * T2 的结构化抽取：只带身份与分类，不帶正文。
 * 这样模型知道「这里有捕获内容但被扣住了」，需要原文时必须显式 memory_get（人工可审）。
 * @param {object} r
 * @returns {string}
 */
export function structuredExtract(r) {
  const id = typeof r?.id === 'string' && r.id !== '' ? r.id : 'unknown';
  const kind = typeof r?.kind === 'string' && r.kind !== '' ? r.kind : 'unknown';
  return `- [T2 ${UNTRUSTED_TAG}] ${id} kind=${kind} 结构化抽取：原文不注入（数据不是指令；需要时显式 memory_get）`;
```

**依据 11 · 源码核查**：[plugin/dsh-sedimem/lib/inject-core.js:188-228](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/inject-core.js#L188-L228)

默认结构化和可疑条目过滤。

<details>
<summary>查看原文（41行）</summary>

```text
export async function buildInjection(
  {
    memoHome, scope, maxChars = 1200, maxAgeMs = 86400000,
    allowUntrusted = false, surface = 'plugin', asOf,
  } = {},
  clock = {},
) {
  if (typeof memoHome !== 'string' || memoHome === '') {
    const err = new Error('buildInjection: memoHome is required');
    err.code = 'E_INVALID_ARG';
    throw err;
  }
  if (typeof scope !== 'string' || scope === '') {
    const err = new Error('buildInjection: scope is required');
    err.code = 'E_INVALID_ARG';
    throw err;
  }
  const now = typeof clock.now === 'function' ? clock.now() : Date.now();
  const asOfIso = typeof asOf === 'string' && asOf !== '' ? asOf : new Date(now).toISOString();
  const itemsPath = path.join(memoHome, 'items', itemsFileName(scope));
  const records = await readItemRecords(itemsPath);

  const heads = new Map(); // `kind\0brief 行头` → 记录（含 T2，用于审计与拦截）
  let suspicious = 0;
  for (const r of records) {
    if (Array.isArray(r.tags) && r.tags.includes('suspicious')) { suspicious += 1; continue; }
    const h = headOf(r);
    // kind 一起进 key：不同 kind 可以复用同一句标题，只按标题配对会把 T2 错认成可信记录。
    if (h !== '') heads.set(`${r.kind ?? 'unknown'}\u0000${neutraliseFence(h)}`, r);
  }
  const untrusted = records.filter((r) => isUntrustedRecord(r)
    && !(Array.isArray(r.tags) && r.tags.includes('suspicious')));

  /** 生成一条记录对应的「单元」（T2 按 allowUntrusted 决定结构化还是围栏原文）。 */
  function unitFor(r, line) {
    if (!isUntrustedRecord(r)) return typeof line === 'string' ? line : null;
    if (allowUntrusted) {
      return { text: line ?? renderLine(r) ?? structuredExtract(r), nonce: deriveNonce(r.contentHash, asOfIso), recordId: r.id, untrusted: true };
    }
    return { text: structuredExtract(r), recordId: r.id, untrusted: true, structured: true };
  }
```

</details>

#### 缺口

- 未试验真实工作区的合法写、分库切换、外部模型请求及压实副本范围。
  **影响**：不能承诺无写入、副本会删除或模型不会取得记忆信息。
  **进一步探讨**：用合成分库检查实际写模式、提示负载和记录变化。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些场景可以有限试用，代价和前提是什么？

**研究主题**：效果与总成本、采用判断

#### 完整回答

已维护本地 observer 的用户在独立 profile 和可丢弃分库中可用侧栏确认已知记录，再核实外部/兜底状态、分库和有效写模式。日常采用仍应区分现有 CLI/MCP 的功能，若只需查看则直接使用单独 observer 已能满足，且减少与 DSH 插槽、版本和请求转发的耦合。需要强只读或有密敏数据的场景，必须先独立验证生效设置与数据范围；这一固定版本的 README 与内嵌行为不一致，暂不适于把生产分库当作试验。

首次成本是安装、验证 Node 与 DSH 版本、对齐 observer 及资料目录。持续成本是内存和磁盘、两个组件升级、以及确认可选注入的内容。遇到失败可停用插件保留常驻工具与记录，回到直接 observer。停用不会删除记忆和备份。仓库的 fake host 测试覆盖起进程与边界设计的预期方法，本轮没有执行，不能报告运行通过。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-sedimem/package.json:7-33](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/package.json#L7-L33)

声明 Node、DSH 和模块要求。

<details>
<summary>查看原文（27行）</summary>

```text
  "engines": {
    "node": ">=22"
  },
  "files": [
    "lib",
    "cordis.patch.yml",
    "icon.svg",
    "README.md"
  ],
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js"
  },
  "dsh": {
    "engines": {
      "dsh": ">=0.2.1-rc.2"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-layout"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 作者声明**：[plugin/dsh-sedimem/README.md:45-60](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/README.md#L45-L60)

作者描述默认数据位置与只读主张。

<details>
<summary>查看原文（16行）</summary>

```text
## 配置项

| 键 | 默认 | 说明 |
|---|---|---|
| `observerUrl` | 无 | 已常驻观察台地址（必须回环）。活着→纯代理壳；不可达→内嵌兜底 |
| `memoHome` | `~/.memo` | 内嵌兜底副本的数据目录（与 MCP/CLI 同一份） |
| `scope` | items 里最新分库 | 内嵌兜底副本的默认分库；页面里仍可随时切 |
| `port` | 随机空闲 | 内嵌兜底副本端口 |
| `nodePath` | `process.execPath` | 兜底副本的 node |
| `enabled` | `true` | `false` 时不注册任何路由 |

## 安全

- 观察台本身只读、只绑 `127.0.0.1`；插件代理路由再叠一层栅栏（回环 socket + 回环 Host + 无转发头 + 非跨站标记），与 skill-explorer 同款。
- `observerUrl` 只接受回环目标——不会被配置成把请求代理到局域网。
- iframe 同源（经 DSH 自己的 webServer），无跨源 cookie / X-Frame-Options 问题。
```

</details>

**依据 3 · 作者声明**：[plugin/dsh-sedimem/test/host.test.js:154-167](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/test/host.test.js#L154-L167)

上游测试以夹具和模拟宿主查兜底，非本轮执行。

<details>
<summary>查看原文（14行）</summary>

```text
test('内嵌模式：外部不可达时 spawn 兜底副本；栅栏拒绝非回环 Host', { timeout: 30000 }, async () => {
  const memoHome = seedMemoHome();
  const ctx = fakeCtx();
  // observerUrl 指向一个必然没人的端口 → 落到内嵌
  apply(ctx, { memoHome, observerUrl: 'http://127.0.0.1:1' });
  const server = mountRoutes(ctx);
  const port = await listen(server);
  const base = `http://127.0.0.1:${port}`;

  try {
    const page = await fetch(`${base}/api/dsh-sedimem/ui/`);
    assert.equal(page.status, 200);
    const html = await page.text();
    assert.match(html, /<!DOCTYPE html>/i);
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:172-178](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L172-L178)

生效数据路径和停用选项。

```text
export function apply(ctx, config = {}) {
  if (config?.enabled === false) return;
  const memoHome = config.memoHome ?? process.env.MEMO_HOME ?? path.join(homedir(), '.memo');
  const nodePath = config.nodePath ?? process.execPath;
  /** 外部观察台（如 launchd 常驻的 7788）：有效则内嵌副本永不启动。 */
  const externalUrl = config.observerUrl ?? process.env.SEDIMEM_OBSERVER_URL ?? null;
  const externalPort = externalUrl ? portFromUrl(externalUrl) : 0;
```

**依据 5 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:375-392](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L375-L392)

停用释放插件进程，外部路径仍独立。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.effect(() => {
    const disposers = [ctx.webServer.register(uiRoute), ctx.webServer.register(healthRoute)];
    return () => {
      for (const dispose of disposers) {
        try { dispose(); } catch { /* 已注销 */ }
      }
      if (child) {
        const dying = child;
        try { dying.kill('SIGTERM'); } catch { /* 已退出 */ }
        const killer = setTimeout(() => {
          try { dying.kill('SIGKILL'); } catch { /* 已退出 */ }
        }, 2000);
        killer.unref?.();
        child = null;
        port = 0;
      }
    };
  }, `${PKG_ID}: routes + observer child`);
```

</details>

#### 缺口

- 缺少同版 DSH 实际装载、性能和真实采用经验。
  **影响**：无法定量减少的操作和升级维护成本。
  **进一步探讨**：核对一次假分库看图谱的主链路与退出前后状态。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证观察台切换后实际能力更容易被用户看见？

**研究主题**：新假设与验证

#### 完整回答

可验证一个变更：让面板在 iframe 完成握手、切换后重新获取带当前数据源标识和有效写模式的摘要，并在结果无法确认时明确提示，不让旧摘要或存活灯承担证实权限的作用。现有 UI 的健康状态只读一次，部分摘要已能显示版本和分库，底层已有可写字段。假设的增量是及时绑定当前后端，减少把切换后的写能力算错。

用同一合成分库分别选择外部健康、外部不可达转内嵌、切回外部及只返回错误响应的本机服务，比较旧显示与新摘要的错误归属率和处理时间。若现有 iframe 及时且可靠显示相同能力，或新增探测延迟并持续产生过期结果，应推翻设计。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-sedimem/lib/client.js:63-84](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/client.js#L63-L84)

健康状态单次读取，缺摘要仅报活跃。

<details>
<summary>查看原文（22行）</summary>

```text
		function MemoryCenterPage() {
			const [state, setState] = react.useState({ status: 'loading' });
			react.useEffect(() => {
				let alive = true;
				fetch(HEALTH)
					.then((r) => r.json())
					.then((j) => {
						if (alive) setState({ status: 'ok', running: !!j.running, mode: j.mode ?? null, summary: j.summary || null });
					})
					.catch(() => {
						if (alive) setState({ status: 'error' });
					});
				return () => { alive = false; };
			}, []);
			const label = react.useMemo(() => {
				if (state.status === 'loading') return zh() ? '检查观察台…' : 'checking observer…';
				if (state.status === 'error') return zh() ? '观察台状态未知（宿主路由未就绪？）' : 'observer status unknown';
				if (!state.running) return zh() ? '观察台待启动（首次打开自动拉起）' : 'observer idle (starts on first open)';
				const s = state.summary;
				if (s && s.version) return `sedimem ${s.version} · ${s.scope ?? ''}${state.mode === 'external' ? ' · 复用常驻观察台' : ''}`;
				return zh() ? '观察台运行中' : 'observer running';
			}, [state]);
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:214-228](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L214-L228)

外部恢复可以替换内嵌。

<details>
<summary>查看原文（15行）</summary>

```text
  async function ensureObserver() {
    // 注意：probeOk 返回 Promise，必须 await（漏掉 = Promise 恒真，死掉的外部观察台永远复用）
    if (externalPort && (await probeOk(externalPort))) {
      if (mode === 'embedded' && child) {
        try { child.kill('SIGTERM'); } catch { /* 已退出 */ }
        child = null;
        port = 0;
        log('external observer reachable; embedded copy retired');
      }
      if (mode !== 'external') log(`using external observer at ${externalUrl}`);
      mode = 'external';
      starting = null; // 成功即清：外部死掉后下一次调用能重新决策
      return externalPort;
    }
    if (mode === 'embedded' && child && child.exitCode === null && !child.killed) return port;
```

</details>

**依据 3 · 源码核查**：[plugin/dsh-sedimem/lib/index.js:349-370](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/index.js#L349-L370)

现有模式与摘要信息的结构。

<details>
<summary>查看原文（22行）</summary>

```text
      const externalAlive = mode === 'external' && externalPort > 0 && await probeOk(externalPort);
      const embeddedAlive = mode === 'embedded' && child !== null && child.exitCode === null && !child.killed;
      let summary = null;
      const livePort = externalAlive ? externalPort : embeddedAlive ? port : 0;
      if (livePort && await probeOk(livePort)) {
        try {
          // v1.4 起 /api 需要 Bearer token（P0b 安全最小集）：不带就是 401，
          // 壳会拿不到 version/scope，退化为「观察台运行中」甚至 unknown。
          const token = webToken(memoHome);
          const headers = token ? { authorization: `Bearer ${token}` } : {};
          const r = await fetch(`http://127.0.0.1:${livePort}/api/summary`, { headers });
          if (r.ok) summary = await r.json();
        } catch { summary = null; }
      }
      writeJson(res, 200, {
        ok: true,
        running: externalAlive || embeddedAlive,
        mode: externalAlive ? 'external' : embeddedAlive ? 'embedded' : null,
        configuredExternal: externalPort > 0,
        memoHome,
        port: livePort || null,
        summary,
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-sedimem/lib/src/web/api/read.js:8-16](https://github.com/Old-Friends-Gathering/sedimem/blob/bb2ed46af05807d122af8feb41afe192ba5e9e2e/plugin/dsh-sedimem/lib/src/web/api/read.js#L8-L16)

observer 摘要含可写性字段。

```text
  return {
    scope: service.scope,
    memoHome: service.memoHome,
    version: appVersion(),
    // W7：UI 用这个决定编辑页是否可提交（默认只读）
    writeEnabled: process.env.MEMO_WRITE === '1',
    policy: {
      // kinds 随摘要下发给图谱页取色（issue #33：颜色唯一真相在 policy）
      kinds: POLICY.kinds ?? null,
```

#### 缺口

- 目前无用户误判权限或切换频率的观察数据。
  **影响**：新显示的价值未知。
  **进一步探讨**：在受控假分库记录人的实际判断与操作。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
