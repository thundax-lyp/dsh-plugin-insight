# dsh-remote

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[9849b06](https://github.com/xgone/dsh-remote/tree/9849b0643959257b7a2222b235b847116df0ddcb)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xgone/dsh-remote) [![npm 30d 3,989](https://img.shields.io/static/v1?label=npm+30d&message=3%2C989&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xgone/dsh-remote) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xgone/dsh-remote)
<!-- END META -->

> **功能**：为 DSH Web 提供远程登录、多因素认证、账户角色、文件预览和浏览器内目录选择。

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示其把账户、登录和浏览器工作区能力接近宿主。[Q03](#research-q03) 的路由兼容和角色检查提供额外可核对的权限条件。

> **主要限制**：[Q03](#research-q03) 的保护依赖宿主版本、服务形态及管理员例外配置。[Q01](#research-q01) 的多账号仍共享数据，[Q04](#research-q04) 的退出还需重新核对原入口状态。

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
  - [Q01 · 什么远程使用需求可以考虑这个插件？](#detail-section-11)
  - [Q02 · 登录和退出如何影响会话凭据？](#detail-section-12)
  - [Q03 · 角色与宿主路由的防御职责在哪里？](#detail-section-13)
  - [Q04 · 文件查看和卸载带来什么维护负担？](#detail-section-14)
  - [Q05 · 能否让管理员在调整权限时更容易发现配置偏差？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向在受控网络中从其他终端查看同一 DSH 实例，且能够维护账户和宿主权限的管理员。

既有私有网络与宿主认证适用于单实例管理。额外插件能联系宿主路由与账户，但需要维护更多状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 登录及二次认证 | 控制进入宿主 | 依赖账户配置、宿主及网络 |
| 角色检查 | 约束已认证账号的请求 | 多账号共用工作区和数据 |
| 远程文件查看 | 浏览所允许的内容 | 需审核目录及用户权限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 支持相应 Web 路由及核心认证服务的 DSH | 必需 | 对齐访问检查及宿主凭据 | 某些分支可能不可用 |
| 受控网络及可审核的账户配置 | 远程使用必需 | 缩小权限和可达范围 | 保持本机入口 |
| 文件范围策略与本地存储 | 文件面板及账户需要 | 限制目录并保存状态 | 核对实际目录和配置 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 固定部署 | 管理员固定宿主、配置与私有入口 | 配置和访问路径可复核 |
| 核对权限 | 用测试账户检查该读和该拒的操作 | 状态超出意图则保持本机 |
| 确认退出 | 管理员核对连接、原入口和数据留存 | 任一不明时关闭外部访问 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 宿主、私有网络和账户数据资源 | 核对认证、代理、浏览器和目录 | 金额未知 |
| 持续 | 服务流量与存储 | 核查账户、角色和边界 | 频率和耗时未知 |
| 失败恢复 | 备用入口和账户恢复 | 关闭外部访问并重查权限 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 账户会话 | 读取账户、签名及世代检查 | 长连接联动退出 |
| 路由保护 | 多类路由被包装 | 部署与第三方完整覆盖 |
| 文件查看 | 路径范围核对 | 全平台运行及实际范围 |

> **思考**：[Q03](#research-q03) 的保护依赖宿主版本、服务形态及管理员例外配置。[Q01](#research-q01) 的多账号仍共享数据，[Q04](#research-q04) 的退出还需重新核对原入口状态。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示其把账户、登录和浏览器工作区能力接近宿主。[Q03](#research-q03) 的路由兼容和角色检查提供额外可核对的权限条件。

[Q02](#research-q02) 的会话世代和 [Q03](#research-q03) 的历史/新注册接线有维护价值，但不同宿主形态及实际退出必须一起审查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的保护依赖宿主版本、服务形态及管理员例外配置。[Q01](#research-q01) 的多账号仍共享数据，[Q04](#research-q04) 的退出还需重新核对原入口状态。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议在受控部署保持观察，先审核账户、代理和实际覆盖。若不能确认关闭与权限范围，收回外部可达性并继续私有本机访问。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持登录、角色、路由保护及退出接线。上线网络、第三方插件和完整权限隔离未实际验证。

- 已检查：作者 README、包清单、源码路径 package.json、lib/index.js、lib/client.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅静态核查固定代码、包清单及作者说明。未配置公网、认证账户或执行任何目标代码和安全试验。
- 下一步：在授权隔离环境用合成账户验证预期允许和拒绝，核对注销、停用、目录范围及原宿主策略。

**分析版本**

- **仓库**：[xgone/dsh-remote](https://github.com/xgone/dsh-remote)
- **版本号**：0.4.4（[固定提交 9849b06](https://github.com/xgone/dsh-remote/tree/9849b0643959257b7a2222b235b847116df0ddcb)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出可读的权限覆盖清单，比较错配检出与处置成本，尚未验证。

在授权隔离环境用合成账户验证预期允许和拒绝，核对注销、停用、目录范围及原宿主策略。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 1661 | — | — | 22142 |
| .js | source | 7 | 7423 | 5863 | 1306 | — |
| .js | test | 14 | 2997 | 2440 | 334 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/xgone/dsh-remote/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/xgone/dsh-remote/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/xgone/dsh-remote/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在受控网络内访问同一 DSH 实例时，登录、角色及退出能否形成可核对的防御边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么远程使用需求可以考虑这个插件？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

目标对象是已有 DSH Web 实例且希望从受控终端继续查看自己的进度、操作同一工作区的人。合格结果要求登录、媒体资源和事件流工作，并且注销后失去再次访问的权限。只从一个受控终端访问时，既有私有网络和宿主权限可以承担外围访问，人工无需引入新的账户数据库。

本包在 DSH 宿主内注入 Web 路由包装、账户设置和浏览器目录界面；可以把操作接到宿主路径与角色状态上。但作者明确说明多账号共享同一工作区与会话，角色不能代替租户隔离。与前置认证相比，其宿主兼容更贴近实际交互，也增加了对宿主路由形态的依赖。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:56-64](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/package.json#L56-L64)

根包声明宿主和 Web 客户端。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web",
      "immediately": true
    }
```

**依据 2 · 源码核查**：[lib/index.js:3250-3267](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L3250-L3267)

作用于已有 HTTP、资源、升级和 fallback 路由。

<details>
<summary>查看原文（18行）</summary>

```text
	if (cfg.enabled) {
		// Wrap routes registered before this plugin activated. A route may be a
		// node handler (`.handler`) or a Fetch resource (`.resource`) — dsh ≥
		// 0.2.2-alpha introduced the latter (e.g. the /plugins/* bundle prefix).
		const wrapRouteInPlace = (route) => {
			prepareCoreRouteAuth(route);
			if (isResourceRoute(route)) { route.resource = wrapResourceHttp(route.resource, route); return; }
			if (route !== null && typeof route === "object" && typeof route.handler === "function") {
				route.handler = wrapHttp(route.handler, route);
			}
		};
		for (const route of webServer.exact.values()) wrapRouteInPlace(route);
		for (const route of webServer.prefixes.values()) wrapRouteInPlace(route);
		for (const route of webServer.upgrades.values()) {
			prepareCoreRouteAuth(route);
			route.handler = wrapUpgrade(route.handler, route);
		}
		if (webServer.fallback !== undefined) webServer.fallback = wrapFallbackSeat(webServer.fallback);
```

</details>

**依据 3 · 源码核查**：[lib/client.js:2701-2705](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/client.js#L2701-L2705)

账户设置实际挂载。

```text
			ctx.slots.inject("settings.section", () => ctx.slots.register({
				name: "settings.section",
				id: "auth",
				order: 990,
				label: () => IconUserOutline16
```

**依据 4 · 作者声明**：[README.md:205-208](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/README.md#L205-L208)

作者说明需重启并确认单租户边界。

```text
## 已知限制

- 修改配置后必须重启 `dsh web`，Web 表面禁用 HMR。
- 多账号共享同一份工作区与会话数据。DSH 核心是单租户，插件层无法隔离；需要隔离时请为每人运行一个 profile 实例，例如 `dsh --profile alice --port 3081`。
```

#### 缺口

- 固定宿主和远程部署未实际验收
  **影响**：不能据此承诺公开网络安全或全部入口兼容
  **进一步探讨**：仅在受控部署核对私有接入基线和各入口权限

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 登录和退出如何影响会话凭据？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

登录先做限速及密码核对；已验证 TOTP 且 MFA 开启时，密码通过只进入挑战，之后才能发起会话。回读使用签名和有效期限，随后仍查账户存在及会话世代，因此插件侧旧会话在删除或世代变化后失效。部署者还要验证宿主自己的浏览器凭据和长连接行为，因为两套验证各有生命周期，退出插件账户不自动证明已建立的外部连接即时关闭。

启动读取账户、允许文件目录和匿名配置，三个来源分别持久化。入口资格不能从客户端安装或登录页存在推断。需要把可登录、无权访问、注销、账户角色变动与持续连接当成各自的验收项。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1359-1371](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L1359-L1371)

账户、文件根及匿名范围分别读取。

<details>
<summary>查看原文（13行）</summary>

```text
function apply(ctx, config) {
	const cfg = config;
	const store = new AccountStore(config.storePath ?? defaultStorePath());
	store.load();
	// Runtime-editable allowed-file roots (the settings UI's "允许的目录"):
	// layered on top of config `files.roots`. Loosely coupled to the account
	// store — same file-store conventions, separate file.
	const filesRoots = new FilesRootsStore(config.filesRootsPath ?? filesRootsPath());
	filesRoots.load();
	// Administrator-managed path prefixes for plugin endpoints that perform
	// their own authentication (for example a key-authenticated MCP bridge).
	const anonymousPaths = new AnonymousPathsStore(config.anonymousPathsPath ?? anonymousPathsPath());
	anonymousPaths.load();
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1593-1604](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L1593-L1604)

签名会话仍需匹配当前账户及世代。

<details>
<summary>查看原文（12行）</summary>

```text
	const requireAuth = (req) => {
		const token = readCookie(req, cfg.session.cookieName);
		if (!token) return { ok: false };
		const session = verifySession(token);
		if (!session) return { ok: false };
		// A removed account must not keep working through a stale cookie.
		const account = store.find(session.username);
		if (!account) return { ok: false };
		// Logout and password resets bump the epoch, invalidating every older token.
		if ((account.sessionEpoch ?? 0) !== session.ver) return { ok: false };
		return { ok: true, user: { username: account.username, role: account.role ?? "user" } };
	};
```

</details>

**依据 3 · 源码核查**：[lib/index.js:2191-2219](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L2191-L2219)

密码、限速、MFA 挑战和发 Cookie 的顺序。

<details>
<summary>查看原文（29行）</summary>

```text
		const rate = checkRate(key);
		if (!rate.ok) {
			denyJson(res, 429, `too many attempts; retry in ${rate.retryAfter}s`, { retryAfter: rate.retryAfter });
			return;
		}
		const account = store.find(username);
		const ok = await verifyPassword(password, account?.passwordHash ?? decoyPasswordHash);
		if (account === null || !ok) {
			recordFailure(key);
			denyJson(res, 401, "invalid credentials");
			return;
		}
		clearRate(key);
		// Second factor: a verified TOTP setup requires the one-time code before
		// any session is issued. No cookie is set at this step.
		if (cfg.mfa.enabled && account.totp?.verified === true) {
			json(res, 200, {
				ok: false,
				mfaRequired: true,
				mfa: true,
				mfaToken: issueMfaToken(account.username),
				user: { username: account.username, role: account.role ?? "user" }
			});
			return;
		}
		store.markLogin(username);
		store.save();
		setSessionCookie(res, issueSession(account), req);
		await setLoginDshAuthCookies(req, res);
```

</details>

#### 缺口

- 核心会话、插件会话与已建立长连接的整体撤销未验证
  **影响**：无法推断退出立刻覆盖所有连接
  **进一步探讨**：准备无敏感数据的测试账户，核对权限与注销状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 角色与宿主路由的防御职责在哪里？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

当保护开启时，插件为已有的 HTTP、资源及升级处理器接入检查，并包装之后的注册。若宿主核心认证服务到来，还会为现有路由整理核心策略。该实现依赖宿主版本的具体路由形态与生命周期。账户通过后，选配角色检查仍根据当前账户角色决定是否调用后续处理，不能把角色界面视为覆盖每个第三方插件。

匿名规则适用于管理员主动授予的边界，第三方接口需维护各自认证。部署应核对实际服务、装载顺序以及由谁管控每条对外路径。高优先级是支持私有受控网络、减少可见范围并记录角色变化；本次抽读只能陈述防御接线，不支持暴露到未验证的公网环境。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1793-1803](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L1793-L1803)

认证后调用角色策略，并拒绝不符合的普通账户请求。

<details>
<summary>查看原文（11行）</summary>

```text
			const downstreamPeer = peer ?? corePeerForRequest(req);
			if (cfg.enforceRoles && verdict.user.role !== "admin") {
				const gate = await roleGate(req, verdict.user.role);
				if (!gate.allowed) {
					denyRpcEnvelope(outRes, gate.body, "forbidden for role " + verdict.user.role);
					return;
				}
				if (gate.replayed) return handler(replayable(req, gate.body), outRes, downstreamPeer);
			}
			return handler(req, outRes, downstreamPeer);
		};
```

</details>

**依据 2 · 源码核查**：[lib/index.js:3227-3248](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L3227-L3248)

可选核心认证服务和当前路由表的接线。

<details>
<summary>查看原文（22行）</summary>

```text
	const enableCoreRouteAuth = (authCtx) => {
		if (!gateActive) return;
		const authentication = authCtx?.["connection.authentication"];
		if (typeof authentication?.authenticate !== "function") return;
		coreAuthentication = authentication;
		coreRouteAuthAvailable = true;
		for (const route of webServer.exact.values()) prepareCoreRouteAuth(route);
		for (const route of webServer.prefixes.values()) prepareCoreRouteAuth(route);
		for (const route of webServer.upgrades.values()) prepareCoreRouteAuth(route);
		// If the optional service arrives after activation, make an already
		// claimed SPA fallback anonymous at the host layer. Its dsh-remote wrapper
		// still enforces the browser session and renders the login page.
		if (cfg.enabled && webServer.fallback !== undefined) {
			const fallback = wrappedFallbackOriginals.get(webServer.fallback) ?? webServer.fallback;
			webServer.fallback = wrapFallbackSeat(fallback);
		}
	};
	try {
		ctx.inject(["connection.authentication"], enableCoreRouteAuth);
	} catch {
		// dsh before 0.2.3 has no route-auth provider; route auth fields are ignored.
	}
```

</details>

**依据 3 · 源码核查**：[lib/index.js:3250-3267](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L3250-L3267)

已有路由和升级请求的处理器被包装。

<details>
<summary>查看原文（18行）</summary>

```text
	if (cfg.enabled) {
		// Wrap routes registered before this plugin activated. A route may be a
		// node handler (`.handler`) or a Fetch resource (`.resource`) — dsh ≥
		// 0.2.2-alpha introduced the latter (e.g. the /plugins/* bundle prefix).
		const wrapRouteInPlace = (route) => {
			prepareCoreRouteAuth(route);
			if (isResourceRoute(route)) { route.resource = wrapResourceHttp(route.resource, route); return; }
			if (route !== null && typeof route === "object" && typeof route.handler === "function") {
				route.handler = wrapHttp(route.handler, route);
			}
		};
		for (const route of webServer.exact.values()) wrapRouteInPlace(route);
		for (const route of webServer.prefixes.values()) wrapRouteInPlace(route);
		for (const route of webServer.upgrades.values()) {
			prepareCoreRouteAuth(route);
			route.handler = wrapUpgrade(route.handler, route);
		}
		if (webServer.fallback !== undefined) webServer.fallback = wrapFallbackSeat(webServer.fallback);
```

</details>

**依据 4 · 源码核查**：[lib/index.js:3269-3284](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L3269-L3284)

保护后来注册的路由并保留宿主匿名策略语义。

<details>
<summary>查看原文（16行）</summary>

```text
		// Gate every route registered later, preserving the new DSH host's
		// explicit auth: "anonymous" routes for providers that own authentication.
		webServer.register = (route) => {
			const owned = { ...route };
			prepareCoreRouteAuth(owned);
			if (isResourceRoute(owned)) owned.resource = wrapResourceHttp(owned.resource, owned);
			else owned.handler = wrapHttp(owned.handler, owned);
			return originalRegister(owned);
		};
		webServer.registerUpgrade = (route) => {
			const owned = { ...route };
			prepareCoreRouteAuth(owned);
			owned.handler = wrapUpgrade(owned.handler, owned);
			return originalRegisterUpgrade(owned);
		};
		webServer.registerFallback = (fallback) => originalRegisterFallback(wrapFallbackSeat(fallback));
```

</details>

#### 缺口

- 实际代理、核心认证版本及第三方接口均未运行核对
  **影响**：不能保证每个路径都落入同一访问控制
  **进一步探讨**：在独立环境审核完整路由清单及每类凭据的期望拒绝结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 文件查看和卸载带来什么维护负担？

**研究主题**：工程质量与复用、效果与总成本、采用判断

#### 完整回答

文件面板依赖允许目录和工作区上下文，路径判断会核对解析后的目录范围。它方便远程查看内容，也让维护者必须管理范围及有权账户。在退出时，插件的作用域清理恢复底层路由注册函数并撤掉已注册资源。作者说明包移除并重启后门禁消失，账户数据默认留在本机。退出前应限制外部可达性并核对原宿主访问策略，再按照组织留存规则安排账户数据。

首回部署需管理宿主、网络、账户和 MFA。持续需复核代理和版本、角色、可见文件根及匿名例外；恢复可能涉及凭据更新、主机控制台及核对配置。没有实际部署耗时证明比仅用私有接入更省成本。建议具备独立访问控制环境的管理员观察，任何核心权限未确认时先关闭非本机访问。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1288-1295](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L1288-L1295)

文件根以比较边界和规范化路径为基础。

```text
	const roots = fileRootsFor(extraRoots);
	const caseInsensitive = options.caseInsensitive ?? process.platform === "win32";
	const norm = caseInsensitive ? (value) => value.toLowerCase() : (value) => value;
	const sameOrInside = (candidate, root) => norm(candidate) === norm(root) || norm(candidate).startsWith(norm(root) + sep);
	const within = (candidate) => roots.some((root) => sameOrInside(candidate, root));
	// Lexical roots use the CONFIGURED spellings (symlinked spellings like
	// /var vs /private/var must not look "outside" before realpath runs), while
	// the realpath containment check above uses the resolved canonical roots.
```

**依据 2 · 源码核查**：[lib/index.js:1320-1326](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L1320-L1326)

使用解析后路径检查允许范围。

```text
		try {
			real = realpathSync(resolved);
		} catch {
			return { ok: false, reason: "not-found" };
		}
	}
	if (!within(real)) return { ok: false, reason: "outside-roots" };
```

**依据 3 · 源码核查**：[lib/index.js:3287-3296](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L3287-L3296)

退出作用域时撤回注册并恢复原接口。

<details>
<summary>查看原文（10行）</summary>

```text
	ctx.effect(() => () => {
		gateActive = false;
		for (const dispose of disposers) dispose();
		if (cfg.enabled) {
			webServer.register = originalRegister;
			webServer.registerUpgrade = originalRegisterUpgrade;
			webServer.registerFallback = originalRegisterFallback;
			if (wrappedReadResource !== null && webServer.readResource === wrappedReadResource) {
				webServer.readResource = originalReadResource;
			}
```

</details>

**依据 4 · 作者声明**：[README.md:197-208](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/README.md#L197-L208)

作者说明重新启动与账户资料留存。

<details>
<summary>查看原文（12行）</summary>

````text
## 卸载

```sh
dsh plugin --profile web remove @xgone/dsh-remote
```

重启 `dsh web` 后门禁消失；账号数据默认保留在 `$DSH_HOME/auth/store.json`，彻底清除时再手动删除该文件。

## 已知限制

- 修改配置后必须重启 `dsh web`，Web 表面禁用 HMR。
- 多账号共享同一份工作区与会话数据。DSH 核心是单租户，插件层无法隔离；需要隔离时请为每人运行一个 profile 实例，例如 `dsh --profile alice --port 3081`。
````

</details>

#### 缺口

- 不同宿主和代理的退出效果及维护总成本未知
  **影响**：未具备推荐公开采用的条件
  **进一步探讨**：在受控环境核对停止外部入口、原宿主权限和账户留存

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否让管理员在调整权限时更容易发现配置偏差？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

待验证方案是给管理员提供可读的部署清单，逐项显示当前 HTTP、事件流、资源和文件查看的预期凭据及阻断状态，同时说明会话退出是否同步。用只读无敏感实例比较人工检查和带清单时的权限错配检出、误报和处置时间。如果清单掩盖第三方接口，或只是延长维护而无法改善权限核对，仍保留人工审核加私有接入。现有接线的贡献是把宿主路径、账户和角色联系起来，清单和量化收益尚未出现。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1359-1371](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L1359-L1371)

配置来源独立，设定可能需要不同维护者核查。

<details>
<summary>查看原文（13行）</summary>

```text
function apply(ctx, config) {
	const cfg = config;
	const store = new AccountStore(config.storePath ?? defaultStorePath());
	store.load();
	// Runtime-editable allowed-file roots (the settings UI's "允许的目录"):
	// layered on top of config `files.roots`. Loosely coupled to the account
	// store — same file-store conventions, separate file.
	const filesRoots = new FilesRootsStore(config.filesRootsPath ?? filesRootsPath());
	filesRoots.load();
	// Administrator-managed path prefixes for plugin endpoints that perform
	// their own authentication (for example a key-authenticated MCP bridge).
	const anonymousPaths = new AnonymousPathsStore(config.anonymousPathsPath ?? anonymousPathsPath());
	anonymousPaths.load();
```

</details>

**依据 2 · 源码核查**：[lib/index.js:3231-3235](https://github.com/xgone/dsh-remote/blob/9849b0643959257b7a2222b235b847116df0ddcb/lib/index.js#L3231-L3235)

可以按已有路由类型理解覆盖检查的对象。

```text
		coreAuthentication = authentication;
		coreRouteAuthAvailable = true;
		for (const route of webServer.exact.values()) prepareCoreRouteAuth(route);
		for (const route of webServer.prefixes.values()) prepareCoreRouteAuth(route);
		for (const route of webServer.upgrades.values()) prepareCoreRouteAuth(route);
```

#### 缺口

- 没有运营实验或覆盖报告
  **影响**：当前方案属于待验证设计
  **进一步探讨**：在受控网络和合成账户上核对预期权限与实际可见状态

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
