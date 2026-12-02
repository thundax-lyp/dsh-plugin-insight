# DSH 会话导航

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[84f98fb](https://github.com/gjj-star/dsh-conversation-navigator/tree/84f98fbda28c310b800c0453d8f87035bbc5bfda)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gjj-star/dsh-conversation-navigator) [![npm 30d 1,780](https://img.shields.io/static/v1?label=npm+30d&message=1%2C780&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-conversation-navigator) [![最新发布 2026-09-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-conversation-navigator)
<!-- END META -->

> **功能**：为当前长会话提供目录及关键词跳转。

> **亮点**：标题区域插入开关并向 shell overlay 装配独立面板，使用宿主会话及会话布局服务。它给当前工作界面的长消息一个导航入口。 见 [Q01](#research-q01)。

> **主要限制**：插件得先找到消息锚点和关键词范围，再用会话视口定位。高亮失效时仍可尝试回到消息顶部；没有当前锚点则返回失败。 见 [Q02](#research-q02)。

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
  - [Q01 · 用户如何从会话进导航？](#detail-section-11)
  - [Q02 · 能否跳到词而不只到消息？](#detail-section-12)
  - [Q03 · 安装与清理影响哪些本地状态？](#detail-section-13)
  - [Q04 · 什么时候比浏览器内查找有用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要重定位长会话中的原文和用户轮次

浏览器查找并人工上下滚动

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 界面 | 会话标题控制项、导航及页内定位。 | 卸载是否保留浏览器偏好未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 匹配的 DSH Web 会话投影、浏览器滚动及高亮接口 | 回浏览器查找并人工上下滚动 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 需要重定位长会话中的原文和用户轮次 | 固定插件载入 | 
 | 对照 | 对照同一个长会话的查回耗时和退出 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 匹配的 DSH Web 会话投影、浏览器滚动及高亮接口 | 验收入口 | 实际时间未知 | 
 | 持续 | 插件得先找到消息锚点和关键词范围，再用会话视口定位。高亮失效时仍可尝试回到消息顶部；没有当前锚点则返回失败。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 浏览器查找并人工上下滚动 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | Web 插槽组织消息导航并定位当前渲染正文 | 频次和实际省时未测 |

> **思考**：插件得先找到消息锚点和关键词范围，再用会话视口定位。高亮失效时仍可尝试回到消息顶部；没有当前锚点则返回失败。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：标题区域插入开关并向 shell overlay 装配独立面板，使用宿主会话及会话布局服务。它给当前工作界面的长消息一个导航入口。 见 [Q01](#research-q01)。

主体是 Web 客户端，浏览器保存界面参数；代码中有停止观察、移除监听器的清理。宿主升级如改动锚点或会话布局，实际定位需重新核对。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

插件得先找到消息锚点和关键词范围，再用会话视口定位。高亮失效时仍可尝试回到消息顶部；没有当前锚点则返回失败。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

反复从长会话找原文的 DSH 用户可以观察导航面板。比浏览器查找多结合会话轮次和已呈现锚点定位。找不到目标、错位或影响原页面时继续用宿主滚动及浏览器查找。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：对照同一个长会话的查回耗时和退出

**分析版本**

- **仓库**：[gjj-star/dsh-conversation-navigator](https://github.com/gjj-star/dsh-conversation-navigator)
- **版本号**：0.2.11（[固定提交 84f98fb](https://github.com/gjj-star/dsh-conversation-navigator/tree/84f98fbda28c310b800c0453d8f87035bbc5bfda)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照同一个长会话的查回耗时和退出 见 [Q04](#research-q04)。

对照同一个长会话的查回耗时和退出

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 513 | — | — | 7900 |
| .mjs | source | 3 | 827 | 672 | 108 | — |
| .js | source | 2 | 2117 | 1953 | 161 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/gjj-star/dsh-conversation-navigator/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/gjj-star/dsh-conversation-navigator/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/gjj-star/dsh-conversation-navigator/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：需要重定位长会话中的原文和用户轮次能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户如何从会话进导航？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

标题区域插入开关并向 shell overlay 装配独立面板，使用宿主会话及会话布局服务。它给当前工作界面的长消息一个导航入口。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2097-2110](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L2097-L2110)

实际客户端注册。

<details>
<summary>查看原文（14行）</summary>

```text
			/* ---------- register ---------- */
			slots.inject("conversation.session.header.utilities", () => slots.register(
				{ name: "conversation.session.header.utilities", id: "conversation-navigator-toggle", order: 20, label: () => "会话导航" },
				(props) => React.createElement(ToggleButton, props),
			));
			slots.inject("shell.overlay", () => slots.register(
				{ name: "shell.overlay", id: "conversation-navigator-panel", order: 10, label: () => "会话导航" },
				() => React.createElement(Panel),
			));
		}

		const inject = ["slots", "sessions", "uiConversation"];
		exports.apply = apply;
		exports.inject = inject;
```

</details>

#### 缺口

- 长会话性能未知
  **影响**：原生消息滚动
  **进一步探讨**：同一长会话比较人工定位

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 能否跳到词而不只到消息？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

插件得先找到消息锚点和关键词范围，再用会话视口定位。高亮失效时仍可尝试回到消息顶部；没有当前锚点则返回失败。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:1120-1156](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L1120-L1156)

范围定位及失败返回。

<details>
<summary>查看原文（37行）</summary>

```text
			/* 把首个命中滚到视口偏上处(而不是消息顶部) */
			function scrollRangeIntoView(range) {
				try {
					const rect = range.getBoundingClientRect();
					const scrollport = document.querySelector("[data-conversation-scroll]");
					if (scrollport !== null && scrollport !== undefined) {
						const box = scrollport.getBoundingClientRect();
						const delta = rect.top - box.top - Math.max(72, box.height * 0.32);
						if (typeof scrollport.scrollBy === "function") scrollport.scrollBy({ top: delta, behavior: "smooth" });
						else scrollport.scrollTop += delta;
						return;
					}
					const host = range.startContainer;
					const el = host.nodeType === 1 ? host : host.parentElement;
					if (el !== null && el !== undefined && typeof el.scrollIntoView === "function") el.scrollIntoView({ behavior: "smooth", block: "center" });
				} catch (err) { console.error(err); }
			}
			/* 正文内定位并高亮: 先最亮, 再 easeOut 逐帧变淡到常驻淡色; 返回是否成功 */
			function locateInConversation(row, kw) {
				clearFindHighlight();
				try {
					const store = highlightApi();
					const Ctor = highlightCtor();
					if (store === null || typeof Ctor !== "function") return false;
					const needle = findNeedle(kw);
					const ranges = findKeywordRanges(row, needle);
					if (ranges.length === 0) return false;
					findMark = new Ctor(...ranges);
					showFindStep(0);
					startFindFade();
					scrollRangeIntoView(ranges[0]);
					return true;
				} catch (err) {
					console.error(err);
					clearFindHighlight();
					return false;
				}
```

</details>

**依据 2 · 源码核查**：[lib/client.js:1158-1172](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L1158-L1172)

消息锚点及退路。

<details>
<summary>查看原文（15行）</summary>

```text
			function jumpTo(key, kw) {
				try {
					const el = findAnchor(key);
					if (el === null) return false;
					lastActive = key;
					setState({ activeKey: key });
					/* 搜索命中: 直接定位到关键词所在处并在正文里高亮; 其余情况退回消息顶部 */
					if (typeof kw === "string" && kw !== "" && locateInConversation(el, kw)) return true;
					clearFindHighlight();
					el.scrollIntoView({ behavior: "smooth", block: "start" });
					return true;
				} catch (err) {
					console.error(err);
					return false;
				}
```

</details>

#### 缺口

- 未验证不同渲染体及未挂载消息
  **影响**：保留浏览器查找
  **进一步探讨**：对照几个已显示和未呈现的消息

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 安装与清理影响哪些本地状态？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

主体是 Web 客户端，浏览器保存界面参数；代码中有停止观察、移除监听器的清理。宿主升级如改动锚点或会话布局，实际定位需重新核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:423-454](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L423-L454)

浏览器保存界面配置。

<details>
<summary>查看原文（32行）</summary>

```text
					const raw = window.localStorage.getItem(UI_KEY);
					if (!raw) return {};
					const o = JSON.parse(raw);
					const out = {};
					if (VIEW_MODES.indexOf(o.viewMode) !== -1) out.viewMode = o.viewMode;
					if (o.docked === true || o.docked === false) out.docked = o.docked;
					/* open 不持久化: 新宿主每次启动都从默认(关闭)开始,
					   避免重启/正常启动时面板被旧状态默认展开 */
					if (typeof o.panelWidth === "number" && o.panelWidth >= 240 && o.panelWidth <= 560) out.panelWidth = o.panelWidth;
					if (typeof o.panelHeight === "number" && o.panelHeight >= 90 && o.panelHeight <= 2000) out.panelHeight = o.panelHeight;
					if (o.userPos && typeof o.userPos.left === "number" && typeof o.userPos.top === "number"
						&& Number.isFinite(o.userPos.left) && Number.isFinite(o.userPos.top)) {
						out.userPos = { left: o.userPos.left, top: o.userPos.top };
					}
					return out;
				} catch (err) {
					return {};
				}
			}
			function persistUi() {
				try {
					window.localStorage.setItem(UI_KEY, JSON.stringify({
						viewMode: state.viewMode, docked: state.docked, userPos: state.userPos, panelWidth: state.panelWidth, panelHeight: state.panelHeight, open: state.open,
					}));
				} catch (err) { /* 隐私模式等场景忽略 */ }
			}
			const savedUi = readUi();
			let state = Object.assign({
				/* 双形态默认值:旧宿主保持全功能导航器(默认展开);
				   新宿主(官方内置 TurnNavigator 常显)默认关闭 + 极简·左,
				   与官方右侧 rail 零重叠,由用户主动呼出。 */
				open: NEW_HOST ? false : true, sessionId: null, outline: null, activeKey: null, expanded: {},
```

</details>

**依据 2 · 源码核查**：[lib/client.js:1596-1624](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L1596-L1624)

观察及清理。

<details>
<summary>查看原文（29行）</summary>

```text
					if (typeof ResizeObserver === "function" && roTarget !== null) {
						ro = new ResizeObserver(() => { place(); });
						ro.observe(roTarget);
					}
					return () => {
						clearInterval(id);
						window.removeEventListener("resize", place);
						if (ro !== null) ro.disconnect();
					};
				}, [snap.open, snap.sessionId, viewMode, state.docked, state.userPos, state.panelWidth, state.panelHeight]);

				React.useEffect(() => {
					if (!snap.open) return;
					const run = () => {
						const key = computeActiveKey();
						if (key !== lastActive) {
							lastActive = key;
							setState({ activeKey: key });
						}
					};
					const update = timer !== undefined ? timer.throttle(run, 120) : run;
					document.addEventListener("scroll", update, true);
					window.addEventListener("resize", update);
					run();
					return () => {
						document.removeEventListener("scroll", update, true);
						window.removeEventListener("resize", update);
						if (timer !== undefined && typeof update.dispose === "function") update.dispose();
					};
```

</details>

**依据 3 · 源码核查**：[lib/client.js:2097-2110](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L2097-L2110)

宿主服务。

<details>
<summary>查看原文（14行）</summary>

```text
			/* ---------- register ---------- */
			slots.inject("conversation.session.header.utilities", () => slots.register(
				{ name: "conversation.session.header.utilities", id: "conversation-navigator-toggle", order: 20, label: () => "会话导航" },
				(props) => React.createElement(ToggleButton, props),
			));
			slots.inject("shell.overlay", () => slots.register(
				{ name: "shell.overlay", id: "conversation-navigator-panel", order: 10, label: () => "会话导航" },
				() => React.createElement(Panel),
			));
		}

		const inject = ["slots", "sessions", "uiConversation"];
		exports.apply = apply;
		exports.inject = inject;
```

</details>

#### 缺口

- 卸载是否保留浏览器偏好未知
  **影响**：原生视图
  **进一步探讨**：记录关闭前后面板及滚动状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候比浏览器内查找有用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

对照浏览器查找和人工计划三个已知轮次，记录定位正确、是否重复找词、不可见目标怎样提示。因宿主布局变化找不到锚点就关闭面板。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:1158-1172](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L1158-L1172)

命中、回退及定位失败。

<details>
<summary>查看原文（15行）</summary>

```text
			function jumpTo(key, kw) {
				try {
					const el = findAnchor(key);
					if (el === null) return false;
					lastActive = key;
					setState({ activeKey: key });
					/* 搜索命中: 直接定位到关键词所在处并在正文里高亮; 其余情况退回消息顶部 */
					if (typeof kw === "string" && kw !== "" && locateInConversation(el, kw)) return true;
					clearFindHighlight();
					el.scrollIntoView({ behavior: "smooth", block: "start" });
					return true;
				} catch (err) {
					console.error(err);
					return false;
				}
```

</details>

**依据 2 · 源码核查**：[lib/client.js:2097-2105](https://github.com/gjj-star/dsh-conversation-navigator/blob/84f98fbda28c310b800c0453d8f87035bbc5bfda/lib/client.js#L2097-L2105)

面板入口。

```text
			/* ---------- register ---------- */
			slots.inject("conversation.session.header.utilities", () => slots.register(
				{ name: "conversation.session.header.utilities", id: "conversation-navigator-toggle", order: 20, label: () => "会话导航" },
				(props) => React.createElement(ToggleButton, props),
			));
			slots.inject("shell.overlay", () => slots.register(
				{ name: "shell.overlay", id: "conversation-navigator-panel", order: 10, label: () => "会话导航" },
				() => React.createElement(Panel),
			));
```

#### 缺口

- 频次和实际省时未测
  **影响**：用浏览器查找
  **进一步探讨**：对照同一个长会话的查回耗时和退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
