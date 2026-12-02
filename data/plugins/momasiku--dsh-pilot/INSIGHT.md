# DSH Pilot 桌面助手

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[5408a37](https://github.com/momasiku/dsh-pilot/tree/5408a37226e8a71da23542ad02996f3fcc8afc3b)

<!-- BEGIN META -->
[![GitHub ★ 226](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=226&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/momasiku/dsh-pilot) [![npm 30d 12,149](https://img.shields.io/static/v1?label=npm+30d&message=12%2C149&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@momasiku/dsh-pilot) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@momasiku/dsh-pilot)
<!-- END META -->

> **功能**：在 DSH 查看桌面并在受控场景观察批量回执。

> **亮点**：从同一会话获取截图与批次回执。[Q01](#research-q01)

> **主要限制**：批次中止不撤回先前步骤。[Q02](#research-q02)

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
  - [Q01 · 桌面批量工具为何需要独立验收？](#detail-section-11)
  - [Q02 · 批量取消与失败能证明什么？](#detail-section-12)
  - [Q03 · 怎样观察新版桌面接入并退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在自己的桌面反复运行可预测 UI 任务的 DSH 用户

手工打开桌面界面逐步执行和复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 截图 | 观察窗口 | 须桌面授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 已有 DSH 与受控桌面 | 必需 | 启动入口 | 回手工 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试验 | 可丢弃窗口 | 会话回执和真实界面一致 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本地桌面资源 | 权限及截图复核 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 观察 | 截图与逐步回执 | 熟练度未测 |

> **思考**：批次中止不撤回先前步骤。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从同一会话获取截图与批次回执。[Q01](#research-q01)

宿主以工具装配桌面工作进程，截图有只读后援，批次有逐步记录。

<a id="detail-section-5"></a>

### 1.4 主要限制

批次中止不撤回先前步骤。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在自己桌面反复操作的 DSH 用户，可以先用可丢弃窗口观察。相比手工在多个步骤之间往返，插件在同一会话提供截图和逐步记录。若取消、状态或退出不符预期，就停用并回手工流程。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：单独试用配置中核对受控窗口截图和批次预览，记录中央工作进程是否卸载、截图和资源是否留存。比较手工操作与预览的耗时和误识别。若停用后进程仍在，或窗口状态和回执不符，即回手工操作。

**分析版本**

- **仓库**：[momasiku/dsh-pilot](https://github.com/momasiku/dsh-pilot)
- **版本号**：0.7.7（[固定提交 5408a37](https://github.com/momasiku/dsh-pilot/tree/5408a37226e8a71da23542ad02996f3fcc8afc3b)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照手工操作与预览，比较状态误认及清理成本。[Q03](#research-q03)

单独试用配置中核对受控窗口截图和批次预览，记录中央工作进程是否卸载、截图和资源是否留存。比较手工操作与预览的耗时和误识别。若停用后进程仍在，或窗口状态和回执不符，即回手工操作。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 918 | — | — | 13645 |
| .js | source | 1 | 2023 | 1503 | 426 | — |
| .mjs | source | 8 | 1343 | 999 | 225 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/momasiku/dsh-pilot/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/momasiku/dsh-pilot/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)

暂未获取：近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 查看桌面并在受控场景观察批量回执。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 桌面批量工具为何需要独立验收？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护者可在 DSH 中将多次局部目标选择和结果观察放入同一批次。固定宿主实际挂载截屏和序列工具，新版截屏执行失败时可尝试只读后援，用户取消仍向上返回。适合自己的可丢弃窗口，用截图和应用状态复查，桌面输入不经过业务系统的事务保护。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:13-19](https://github.com/momasiku/dsh-pilot/blob/5408a37226e8a71da23542ad02996f3fcc8afc3b/cordis.patch.yml#L13-L19)

宿主声明和等待参数。

```text
- insert:
    - id: pilot
      name: '@momasiku/dsh-pilot'
      config:
        captureRetention: 30
        timeoutMs: 20000
        settleMs: 750
```

**依据 2 · 源码核查**：[lib/index.js:1523-1534](https://github.com/momasiku/dsh-pilot/blob/5408a37226e8a71da23542ad02996f3fcc8afc3b/lib/index.js#L1523-L1534)

加载实际工具。

<details>
<summary>查看原文（12行）</summary>

```text
function apply(ctx, config) {
	for (const key of ['captureRetention', 'timeoutMs', 'settleMs', 'stepSettleMs', 'maxSequenceSteps']) {
		const value = config[key];
		if (typeof value !== 'number' || !Number.isFinite(value) || value <= 0) throw new Error(`pilot: config ${key} must be a positive number`);
	}

	ctx.tools.register(defineTool({
		name: 'screen_view',
		description: [
			'See the live desktop: capture the screen and return the actual image, so you can read what is on it instead of guessing.',
			'Use this before any desktop_control action, and again after acting, to confirm the result.',
			'The frame is per-monitor DPI aware: one image pixel equals one real screen pixel, so coordinates you read off the image are exactly the x/y that desktop_control consumes.',
```

</details>

**依据 3 · 源码核查**：[lib/index.js:708-723](https://github.com/momasiku/dsh-pilot/blob/5408a37226e8a71da23542ad02996f3fcc8afc3b/lib/index.js#L708-L723)

只读截图后援与取消。

<details>
<summary>查看原文（16行）</summary>

```text
async function runCapture(params, config, options) {
	// Every capture in the plugin goes through here, so this is the one place the
	// overlay has to step aside - see muteOverlayForCapture.
	const restore = await muteOverlayForCapture(config);
	try {
		if (config.useWorker === false || !actionWorker.usable()) {
			return await runHelper(probeScript(), params, options.signal, options.timeoutMs);
		}
		try {
			return await actionWorker.request({ ...params, kind: 'capture' }, options);
		} catch (error) {
			if (error?.cancelled === true) throw error;
			return runHelper(probeScript(), params, options.signal, options.timeoutMs);
		}
	} finally {
		await restore();
```

</details>

#### 缺口

- 跨系统截屏延迟与展示未运行
  **影响**：同一工具可能根据宿主走不同路径
  **进一步探讨**：用普通窗口对照截图时间、失败和下一次视图

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 批量取消与失败能证明什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

循环在每步前检查取消，并记录每步单独回执。有失败时可按策略停止，但先前步骤可能已经改变窗口状态；取消也无法等价回滚。旧稿关注声明风险与确认的区别仍在：宿主根据传入风险参数判断提示，不知道用户交互的实际业务后果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1890-1921](https://github.com/momasiku/dsh-pilot/blob/5408a37226e8a71da23542ad02996f3fcc8afc3b/lib/index.js#L1890-L1921)

取消、逐步记录和早停。

<details>
<summary>查看原文（32行）</summary>

```text
			let cancelledByEsc = false;
			try {
				for (const [offset, step] of steps.entries()) {
					if (exec?.signal?.aborted) throw new Error('desktop_sequence: the batch was cancelled');
					if (stopRequested(batchCancel)) {
						cancelledByEsc = true;
						break;
					}
					const stepStarted = Date.now();
					try {
						const entry = await runSequenceStep(step, config, options, batchCancel);
						results.push({ index: offset + 1, ...entry, ...(step.risk === undefined ? {} : { risk: step.risk }) });
					} catch (error) {
						failed += 1;
						results.push({
							index: offset + 1,
							action: step.action,
							ok: false,
							ms: Date.now() - stepStarted,
							note: error instanceof Error ? error.message : String(error),
							...(step.risk === undefined ? {} : { risk: step.risk })
						});
						if (error?.cancelled === true) {
							cancelledByEsc = true;
							break;
						}
						if (stopOnError) break;
					}
				}
			} finally {
				cancelledByEsc = cancelledByEsc || tookEsc(batchDir, batchStarted);
				endTakeover(batchDir);
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1855-1858](https://github.com/momasiku/dsh-pilot/blob/5408a37226e8a71da23542ad02996f3fcc8afc3b/lib/index.js#L1855-L1858)

风险判定在批次执行前。

```text
			const steps = normalizeSequence(args, config);
			const risk = sequenceRisk(steps, args.risk, args.confirm);
			const confirmed = args.confirm === true;

```

#### 缺口

- 中途取消及已有应用动作是否保留未试
  **影响**：一次失败可能留下部分结果
  **进一步探讨**：以可丢弃窗口核逐步回执和最终状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样观察新版桌面接入并退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

单独试用配置中核对受控窗口截图和批次预览，记录中央工作进程是否卸载、截图和资源是否留存。比较手工操作与预览的耗时和误识别。若停用后进程仍在，或窗口状态和回执不符，即回手工操作。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2013-2020](https://github.com/momasiku/dsh-pilot/blob/5408a37226e8a71da23542ad02996f3fcc8afc3b/lib/index.js#L2013-L2020)

工作进程停止与兼容回落。

```text
	// The warm worker lives exactly as long as the plugin does.
	try {
		ctx.effect(() => () => {
			void actionWorker.stop();
		});
	} catch {
		// A host without an effect surface keeps the worker until the process exits.
	}
```

**依据 2 · 源码核查**：[lib/index.js:741-762](https://github.com/momasiku/dsh-pilot/blob/5408a37226e8a71da23542ad02996f3fcc8afc3b/lib/index.js#L741-L762)

截图留存清理逻辑。

<details>
<summary>查看原文（22行）</summary>

```text
 * Delete the oldest frames beyond the retention limit. Attachments are stored
 * content-addressed elsewhere, so pruning a frame never breaks an image the
 * conversation already carries.
 * @param dir - capture directory.
 * @param retention - maximum frames to keep.
 */
function pruneCaptures(dir, retention) {
	if (!Number.isFinite(retention) || retention < 1) return;
	try {
		const entries = readdirSync(dir)
			.filter((entry) => entry.toLowerCase().endsWith('.png'))
			.map((entry) => {
				const full = join(dir, entry);
				try {
					return { full, mtime: statSync(full).mtimeMs };
				} catch {
					return undefined;
				}
			})
			.filter((entry) => entry !== undefined)
			.sort((left, right) => right.mtime - left.mtime);
		for (const entry of entries.slice(retention)) {
```

</details>

#### 缺口

- 实际宿主权限与过程清理未测
  **影响**：关闭插件不一定同步清除旧截图
  **进一步探讨**：对照可丢弃窗口启停和文件留存

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
