# DSH Hub

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c45a178](https://github.com/dsh-hub-managers/dsh-hub-plugin/tree/c45a178ec37c8c44c9faad05289d34c649af12ff)

<!-- BEGIN META -->
[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-hub-managers/dsh-hub-plugin) [![npm 30d 628](https://img.shields.io/static/v1?label=npm+30d&message=628&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-hub-managers/dsh-hub) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-hub-managers/dsh-hub)
<!-- END META -->

> **功能**：在 DSH Web 设置内查询社区插件目录，并把候选的安装请求发送到当前 DSH 会话。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将浏览和宿主请求排队连接在同一个设置页。

> **主要限制**：[Q02](#research-q02) 发送提示只是交接状态，安装计划来源、许可、实际加载和回执继续由独立宿主任务处理。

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
  - [Q01 · 目录查询和设置入口如何接进宿主？](#detail-section-11)
  - [Q02 · 按钮发送后何时能称插件已经安装？](#detail-section-12)
  - [Q03 · 固定发布镜像能证明哪些构建与兼容？](#detail-section-13)
  - [Q04 · 市场流程何时值得用，怎样确认交付到哪个会话？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：正在使用 DSH 任务的用户希望就地检索社区插件并转交同一个执行环境。

网站或 GitHub 查阅后人工发提示也可进入同样的审核与执行流程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 查询市场 | 浏览和筛选目录 | 浏览器网络和外部目录服务可达 |
| 队列交接 | 将候选发到当前宿主任务 | 需要已打开可绑定任务，不等于安装 |
| 查看详情 | 打开候选的站点详情 | 验收依赖原始材料和宿主实际状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、设置插槽 | 必需 | 加载界面 | 没有市场入口 |
| 可达目录 API | 浏览必需 | 获取目录摘要和状态 | 显示错误 |
| 当前宿主会话绑定 | 发请求必需 | 排队安装提示 | 提示无会话或绑定失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 查阅 | 用户在宿主设置筛选插件 | 确认候选身份 |
| 交接 | 按钮把提示排到当前任务 | 看到 sent 后再查任务 |
| 复核 | 用户核版本授权与宿主结果 | 实际加载及最小功能通过才可判定 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Web 与目录网络 | 唤出市场和确认宿主 | 镜像发布与兼容未验 |
| 持续 | 目录网络及原任务调用 | 审核候选后发送 | 无净节时实测 |
| 失败恢复 | 与任务已执行动作有关 | 查提示、任务及 profile | 市场入口不能代回滚外部安装 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录查找 | 浏览器调用公开 API 与筛选 | 实时覆盖、标签准确性 |
| 交给 DSH | 发送到当前任务 | 安全检查及实际载入是否完成 |

> **思考**：[Q02](#research-q02) 发送提示只是交接状态，安装计划来源、许可、实际加载和回执继续由独立宿主任务处理。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将浏览和宿主请求排队连接在同一个设置页。

[Q02](#research-q02) 将市场查询和实际安装处理分开，错误提示可指向缺会话与网络。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 发送提示只是交接状态，安装计划来源、许可、实际加载和回执继续由独立宿主任务处理。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先浏览并核当前会话和固定候选；来源不清、界面状态与实际结果不一致时，保留原生检查办法。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

镜像运行入口可定位，发布 provenance、远端在线行为与实际安装未获验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/client.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只读固定镜像的包、客户端产物、Host 标记和作者文档；未运行或打包，未拉通私有宿主。
- 下一步：可用获准的有固定版本小样检查 active 会话、排队、独立审批及实际宿主加载状态。

**分析版本**

- **仓库**：[dsh-hub-managers/dsh-hub-plugin](https://github.com/dsh-hub-managers/dsh-hub-plugin)
- **版本号**：0.2.1（[固定提交 c45a178](https://github.com/dsh-hub-managers/dsh-hub-plugin/tree/c45a178ec37c8c44c9faad05289d34c649af12ff)）
- **版本日期**：2026-11-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 设想在提交前可读目标会话和固定候选，减少误投和状态误读。

可用获准的有固定版本小样检查 active 会话、排队、独立审批及实际宿主加载状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 666 | 649 | 57 | — |
| .md | source | 1 | 138 | — | — | 1285 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dsh-hub-managers/dsh-hub-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/dsh-hub-managers/dsh-hub-plugin/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dsh-hub-managers/dsh-hub-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：身处 DSH 的插件使用者如何浏览目录并交给当前任务，哪些审核、安装及确认仍不由市场完成？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 目录查询和设置入口如何接进宿主？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

它适合已经打开 DSH、希望在同一界面查找候选的用户。镜像包的主入口只是空宿主标记，客户端通过导出的 apply 注册设置区。浏览器按范围、分类和已提交的关键词拼接公开目录 URL，不输入搜索词时请求推荐标记，失败显示网络或 HTTP 错误，组件卸载时请求绑定取消。市场把目录状态带入宿主设置；实际范围和清单验证由外部服务数据确定，在固定客户端中没有重新读取仓库对照包身份或安装证明。相比直接在目录网站或 GitHub 打开候选，增量是宿主内搜索筛选与当前会话交接。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1-13](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/index.js#L1-L13)

Host 只是安装标记。

<details>
<summary>查看原文（13行）</summary>

```text
//#region src/index.ts
/** DSH Hub host marker plugin.
*
* The native marketplace runs in the browser client. This host half anchors
* the installable bundle in the Cordis plugin tree so DSH can discover its
* client contribution.
*/
/** Host dependencies required by the marker plugin. */
const inject = [];
/** Mount the marker plugin. */
function apply() {}
//#endregion
export { apply, inject };
```

</details>

**依据 2 · 源码核查**：[lib/client.js:626-648](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L626-L648)

Web 负责注册设置区。

<details>
<summary>查看原文（23行）</summary>

```text
		/** Register the DSH Hub marketplace as its own settings section. */
		function apply(ctx) {
			const install = async (plugin, locale) => {
				const current = ctx.sessions.list.getSnapshot().current;
				if (current === void 0) throw new Error(messages[locale].noTask);
				const binding = ctx.sessions.binding(current);
				if (binding === void 0) throw new Error(messages[locale].unavailableTask);
				await binding.session.prompt([{
					type: "text",
					text: createInstallPrompt(plugin, locale)
				}], "queue");
			};
			ctx.slots.inject("settings.section", () => ctx.slots.register({
				name: "settings.section",
				id: "dsh-hub",
				order: 16,
				label: "DSH HUB 市场"
			}, () => /* @__PURE__ */ (0, react_jsx_runtime.jsx)(Marketplace, { install })));
		}
		//#endregion
		exports.apply = apply;
		exports.createInstallPrompt = createInstallPrompt;
		exports.inject = inject;
```

</details>

**依据 3 · 源码核查**：[lib/client.js:438-467](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L438-L467)

查询携带范围、关键词及分类，取消和显示失败。

<details>
<summary>查看原文（30行）</summary>

```text
					limit: "24",
					sort: "trending",
					scope
				});
				if (submittedQuery) params.set("q", submittedQuery);
				else params.set("recommendation", "true");
				if (category !== "全部") params.set("category", category);
				return `${HUB_URL}/api/v1/plugins?${params}`;
			}, [
				category,
				scope,
				submittedQuery
			]);
			(0, react.useEffect)(() => {
				const controller = new AbortController();
				setState({ status: "loading" });
				fetch(endpoint, { signal: controller.signal }).then(async (response) => {
					if (!response.ok) throw new Error(`HTTP ${response.status}`);
					return response.json();
				}).then((page) => setState({
					status: "ready",
					page
				}), (error) => {
					if (!controller.signal.aborted) setState({
						status: "error",
						message: error instanceof Error ? error.message : String(error)
					});
				});
				return () => controller.abort();
			}, [endpoint]);
```

</details>

**依据 4 · 作者声明**：[README.md:29-37](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/README.md#L29-L37)

作者定义清单验证范围及市场定位。

```text
## 它是什么

DSH Hub 是 [dsh-hub.cc](https://dsh-hub.cc) 的原生 DSH 插件。安装后，设置左侧会出现与“插件”并列的 **DSH HUB 市场**，无需离开 DSH 即可搜索、筛选并发起插件安装。

- **原生界面**：复用 DSH 的颜色、间距和交互语言，支持深浅色主题与移动端布局。
- **清单验证**：默认优先展示根目录 `package.json` 声明了 `dsh.bundle.patch` 的仓库。
- **完整目录**：可切换查看 `dsh-plugin` Topic 下的全部仓库，并明确标记可安装状态。
- **先审核再安装**：安装按钮只把请求交给当前 DSH 任务；仓库、Commit、清单、脚本、校验值和权限仍需审核。
- **中英文界面**：插件内可直接切换中文和 English。
```

#### 缺口

- 目录服务实际新鲜度和验证规则不能从镜像确定
  **影响**：安装状态标签可信度须另核
  **进一步探讨**：对照固定项目和上游安装包的真实清单及提交

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 按钮发送后何时能称插件已经安装？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

当前固定镜像的按钮先检查本条安装状态，在 unsupported 时禁用，其他状态下调用客户端 install。它查当前宿主会话和绑定，找不到任一环节就报错；有绑定时只把以仓库名和站点 URL 生成的一段短安装提示排进会话，成功回调显示 sent。README 描述核对提交、脚本、校验值和权限以及用户确认后安装；固定代码并不自己获取或校验计划内容，也没有回读安装后的宿主清单或等待启动。任务收到提示之后，另需操作者用可信材料检查 Commit、包产物和授权，最终以宿主加载与最小操作回执核实。这个区分防止把送达 UI 当作安装完成。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:405-407](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L405-L407)

静态提示仅含名字及远端安装说明 URL。

```text
		function createInstallPrompt(plugin, locale = "zh") {
			if (locale === "en") return `Install the DSH plugin ${plugin.fullName} by following ${HUB_URL}/install/${plugin.owner}/${plugin.name}.md?lang=en.`;
			return `请按照 ${HUB_URL}/install/${plugin.owner}/${plugin.name}.md 安装 DSH 插件 ${plugin.fullName}。`;
```

**依据 2 · 源码核查**：[lib/client.js:608-617](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L608-L617)

按状态允许发出，显示的反馈是 sent。

<details>
<summary>查看原文（10行）</summary>

```text
									}), /* @__PURE__ */ (0, react_jsx_runtime.jsx)("button", {
										className: "dsh-hub-install",
										type: "button",
										disabled: sending === plugin.id || plugin.installability === "unsupported",
										onClick: () => {
											setSending(plugin.id);
											setFeedback(null);
											install(plugin, locale).then(() => setFeedback(dictionary.sent(plugin.fullName)), (error) => setFeedback(error instanceof Error ? error.message : String(error))).finally(() => setSending(null));
										},
										children: plugin.installability === "unsupported" ? dictionary.unsupported : sending === plugin.id ? dictionary.sending : dictionary.install
```

</details>

**依据 3 · 源码核查**：[lib/client.js:626-643](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L626-L643)

实际查当前会话并 queue prompt，不调用宿主安装。

<details>
<summary>查看原文（18行）</summary>

```text
		/** Register the DSH Hub marketplace as its own settings section. */
		function apply(ctx) {
			const install = async (plugin, locale) => {
				const current = ctx.sessions.list.getSnapshot().current;
				if (current === void 0) throw new Error(messages[locale].noTask);
				const binding = ctx.sessions.binding(current);
				if (binding === void 0) throw new Error(messages[locale].unavailableTask);
				await binding.session.prompt([{
					type: "text",
					text: createInstallPrompt(plugin, locale)
				}], "queue");
			};
			ctx.slots.inject("settings.section", () => ctx.slots.register({
				name: "settings.section",
				id: "dsh-hub",
				order: 16,
				label: "DSH HUB 市场"
			}, () => /* @__PURE__ */ (0, react_jsx_runtime.jsx)(Marketplace, { install })));
```

</details>

**依据 4 · 作者声明**：[README.md:60-71](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/README.md#L60-L71)

作者描述交给当前任务后的预期步骤。

<details>
<summary>查看原文（12行）</summary>

````text
## 安装请求如何流转

```text
选择插件
  → DSH Hub 获取该仓库的安装计划
  → 当前 DSH 任务核对仓库、精确 Commit 和 bundle 清单
  → 检查生命周期脚本、profile 权限与 pnpm store
  → 用户确认后由 DSH 执行安装
  → 最小启动验证并回报结果
```

DSH Hub 不绕过 DSH 的权限系统，也不会在点击按钮时直接运行第三方代码。客户端只读取公开目录 API，并把安装请求排入当前任务。
````

</details>

#### 缺口

- 当前会话如何处理远端计划及是否逐项确认未测试
  **影响**：不能证明移交流程可靠或有固化审批
  **进一步探讨**：用已信任候选和无操作的查看任务检查排队内容及用户确认方式

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 固定发布镜像能证明哪些构建与兼容？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

该项目是发布镜像，仓库提供 JS 产物、补丁和包导出。作者称真正构建来自上游 monorepo；未见本轮镜像和上游特定提交的一一绑定记录，当前只把镜像字节当作已检产物，不从上游说明推断可重现构建。客户端依赖 Web runtime 的会话与设置插槽，也依赖目录网络可达；设置区本身成功出现不代表在线目录正常或外部安装规则固定。现金与资源成本依浏览器和宿主环境；人工要审核候选及时效性、确认会话上下文、核对宿主实际安装结果。遇到服务不可达或描述不一致时，可以关闭市场入口并回到原生插件操作，已排进宿主会话的提示和已执行的动作要在会话及 profile 中分别确认。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:82-100](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/README.md#L82-L100)

作者说明镜像与上游发布关系，没有在此段提供 commit 绑定。

<details>
<summary>查看原文（19行）</summary>

```text
## 仓库结构

源码与构建都在上游 monorepo；公开镜像仓库只保存构建产物。

| 仓库 | 作用 |
| --- | --- |
| [dsh-hub-managers/dsh-hub](https://github.com/dsh-hub-managers/dsh-hub) | 源码、站点、CI 与发布；插件源码位于 `packages/dsh-hub` |
| [dsh-hub-managers/dsh-hub-plugin](https://github.com/dsh-hub-managers/dsh-hub-plugin) | 发布镜像，只保存构建产物 `lib/`，供 `dsh plugin add github:...` 直接安装 |

镜像仓库的 `lib/` 由上游 CI 覆盖，**请勿在那里修改代码**；如需发布到 npm，也请在上游仓库执行。

| 路径（上游） | 用途 |
| --- | --- |
| `packages/dsh-hub/src/client.tsx` | DSH 设置页、目录查询与安装请求交互 |
| `packages/dsh-hub/src/index.ts` | Host 侧插件入口 |
| `packages/dsh-hub/cordis.patch.yml` | 安装到 profile 的 DSH bundle patch |
| `packages/dsh-hub/tests/` | 注册入口与安装 Prompt 测试 |

构建产物 `lib/` 不进入上游版本库，由 CI 构建。
```

</details>

**依据 2 · 源码核查**：[package.json:7-42](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/package.json#L7-L42)

主入口、客户端和 Web 声明在镜像中。

<details>
<summary>查看原文（36行）</summary>

```text
  "types": "lib/index.d.ts",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/dsh-hub-managers/dsh-hub.git",
    "directory": "packages/dsh-hub"
  },
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "publishConfig": {
    "access": "public"
  },
  "files": [
    "lib/index.js",
    "lib/index.d.ts",
    "lib/client.js",
    "lib/client.js.map",
    "cordis.patch.yml",
    "README.md"
  ],
  "scripts": {
    "build": "tsdown && node scripts/write-cordis-patch.mjs",
    "lint": "tsc --noEmit",
    "test": "vitest run",
    "prepack": "pnpm build"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
```

</details>

**依据 3 · 源码核查**：[lib/client.js:451-467](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L451-L467)

目录依赖网络，异常呈可读状态。

<details>
<summary>查看原文（17行）</summary>

```text
			(0, react.useEffect)(() => {
				const controller = new AbortController();
				setState({ status: "loading" });
				fetch(endpoint, { signal: controller.signal }).then(async (response) => {
					if (!response.ok) throw new Error(`HTTP ${response.status}`);
					return response.json();
				}).then((page) => setState({
					status: "ready",
					page
				}), (error) => {
					if (!controller.signal.aborted) setState({
						status: "error",
						message: error instanceof Error ? error.message : String(error)
					});
				});
				return () => controller.abort();
			}, [endpoint]);
```

</details>

**依据 4 · 源码核查**：[lib/client.js:628-636](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L628-L636)

已经入队的请求属于宿主会话。

```text
			const install = async (plugin, locale) => {
				const current = ctx.sessions.list.getSnapshot().current;
				if (current === void 0) throw new Error(messages[locale].noTask);
				const binding = ctx.sessions.binding(current);
				if (binding === void 0) throw new Error(messages[locale].unavailableTask);
				await binding.session.prompt([{
					type: "text",
					text: createInstallPrompt(plugin, locale)
				}], "queue");
```

#### 缺口

- 发布产物来源映射、安装后宿主行为及外部服务可得性未核
  **影响**：无法为非受控环境提供兼容承诺
  **进一步探讨**：如需要安装，先固定候选身份和产物来源再独立验收

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 市场流程何时值得用，怎样确认交付到哪个会话？

**研究主题**：采用判断、新假设与验证

#### 完整回答

适合常找 DSH 插件且已有基本审核办法的使用者观察目录和状态。先在新会话里核对候选身份、外部安装说明所指提交与目标 profile，再决定是否发送。看到提示送达后，仍需查看实际同意步骤、最终加载结果和如何退出。未知仓库或工作会话已含重要待处理要求时，可暂不排队，保留目录详情链接手工核对。设想加入排队前的只读回执预览，显示目标会话、确定的候选版本及当前只是送达还是有宿主验收。用并行两个会话对照目前发送和显式会话回执的误投次数；若操作惯例已足够明确，则不增加表单负担。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:608-617](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L608-L617)

用户只看到发送成功或失败。

<details>
<summary>查看原文（10行）</summary>

```text
									}), /* @__PURE__ */ (0, react_jsx_runtime.jsx)("button", {
										className: "dsh-hub-install",
										type: "button",
										disabled: sending === plugin.id || plugin.installability === "unsupported",
										onClick: () => {
											setSending(plugin.id);
											setFeedback(null);
											install(plugin, locale).then(() => setFeedback(dictionary.sent(plugin.fullName)), (error) => setFeedback(error instanceof Error ? error.message : String(error))).finally(() => setSending(null));
										},
										children: plugin.installability === "unsupported" ? dictionary.unsupported : sending === plugin.id ? dictionary.sending : dictionary.install
```

</details>

**依据 2 · 源码核查**：[lib/client.js:628-636](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/lib/client.js#L628-L636)

提交瞬间取当前会话，任务身份由宿主当时状态决定。

```text
			const install = async (plugin, locale) => {
				const current = ctx.sessions.list.getSnapshot().current;
				if (current === void 0) throw new Error(messages[locale].noTask);
				const binding = ctx.sessions.binding(current);
				if (binding === void 0) throw new Error(messages[locale].unavailableTask);
				await binding.session.prompt([{
					type: "text",
					text: createInstallPrompt(plugin, locale)
				}], "queue");
```

**依据 3 · 作者声明**：[README.md:60-71](https://github.com/dsh-hub-managers/dsh-hub-plugin/blob/c45a178ec37c8c44c9faad05289d34c649af12ff/README.md#L60-L71)

作者给出从交接到加载验证的预期。

<details>
<summary>查看原文（12行）</summary>

````text
## 安装请求如何流转

```text
选择插件
  → DSH Hub 获取该仓库的安装计划
  → 当前 DSH 任务核对仓库、精确 Commit 和 bundle 清单
  → 检查生命周期脚本、profile 权限与 pnpm store
  → 用户确认后由 DSH 执行安装
  → 最小启动验证并回报结果
```

DSH Hub 不绕过 DSH 的权限系统，也不会在点击按钮时直接运行第三方代码。客户端只读取公开目录 API，并把安装请求排入当前任务。
````

</details>

#### 缺口

- 用户是否常发生误投或把送达理解为安装未知
  **影响**：功能改进假设未验证
  **进一步探讨**：分别给两个测试会话排送受控请求，比对误投和完成状态理解

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
