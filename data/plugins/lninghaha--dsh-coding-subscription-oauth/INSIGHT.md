# DSH Coding Subscription OAuth

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2e3353e](https://github.com/lninghaha/dsh-coding-subscription-oauth/tree/2e3353e2513986b9ffde7055ccd25095be1c9eb0)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lninghaha/dsh-coding-subscription-oauth) [![npm 30d 3,173](https://img.shields.io/static/v1?label=npm+30d&message=3%2C173&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-coding-subscription-oauth) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-coding-subscription-oauth)
<!-- END META -->

> **功能**：为 DeepSeek Harness 注册编程订阅模型入口及可选能力设置。

> **亮点**：[Q01](#research-q01) 将模型入口接入 DSH，[Q02](#research-q02) 维护能力配置及变更生命周期。

> **主要限制**：[Q03](#research-q03) 能力开关和目录资格仍需要真实服务授权与账单回执佐证。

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
  - [Q01 · 已获准的订阅用户怎样理解插件为 DSH 增加的模型入口？](#detail-section-11)
  - [Q02 · 保存模型能力设置时如何识别旧版本和新宿主状态？](#detail-section-12)
  - [Q03 · 设置能力开启能否推出订阅授权、所用模型或费用？](#detail-section-13)
  - [Q04 · 继续观察还是采用，怎样验证接入后的总成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在同一 DSH 工作区继续使用经供应商授权的编程模型。

官方客户端是授权和模型使用参照，插件另提供 DSH 会话入口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配 | 在 DSH 选择订阅模型 | 需要供应商明确允许 |
| 能力配置 | 调整运行时设置 | 可写及修订条件需核实 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH llm 及兼容宿主 | 必需 | 注册模型 | 回官方客户端 |
| 供应商明确授权 | 必需 | 使用模型 | 停止调用 |
| settings | 能力配置所需 | 更新配置和订阅 | 回默认状态 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核对授权和 profile | 来源可回查 |
| 核对 | 比较设置和实际模型 | 使用与授权符合 |
| 退出 | 费用和权限不明就回官方 | 检查实际账单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未测 | 核对许可和版本 | 不从订阅名推导 |
| 持续 | 未测 | 核对配置和模型 | 无账单 |
| 恢复 | 未知 | 回官方流程 | 比较总时间 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话模型选择 | 宿主有适配器 | 当期服务可用性 |
| 设置状态 | 修订和订阅 | 兼容时序与费用 |

> **思考**：[Q03](#research-q03) 能力开关和目录资格仍需要真实服务授权与账单回执佐证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将模型入口接入 DSH，[Q02](#research-q02) 维护能力配置及变更生命周期。

宿主 settings 更换时追踪当前 owner，防止旧监听回写。订阅配置与远端状态应分别验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 能力开关和目录资格仍需要真实服务授权与账单回执佐证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在确认供应商明确许可前只看机理；实际模型和费用无法核对时使用官方客户端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持挂载、注册和设置状态；真实授权、费用与任务效果未知。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/capability-settings.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读宿主挂载、能力配置和模型登记。未获取或执行凭据、外部服务、代理或第三方接入。
- 下一步：以后仅对已获批准环境比较公开任务结果，未运行目标。

**分析版本**

- **仓库**：[lninghaha/dsh-coding-subscription-oauth](https://github.com/lninghaha/dsh-coding-subscription-oauth)
- **版本号**：0.8.8（[固定提交 2e3353e](https://github.com/lninghaha/dsh-coding-subscription-oauth/tree/2e3353e2513986b9ffde7055ccd25095be1c9eb0)）
- **版本日期**：2026-11-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出对照配置修订、实际注册和服务回执，检验能否减少误判，尚未验证。

以后仅对已获批准环境比较公开任务结果，未运行目标。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 24 | 4636 | — | — | 49410 |
| .mjs | source | 16 | 1780 | 1591 | 74 | — |
| .mjs | test | 2 | 264 | 249 | 8 | — |
| .js | source | 5 | 68221 | 61990 | 6627 | — |
| .ts | source | 84 | 22131 | 19543 | 1222 | — |
| .tsx | source | 20 | 4864 | 4665 | 44 | — |
| .ts | test | 61 | 17635 | 16500 | 313 | — |
| .tsx | test | 10 | 1527 | 1462 | 37 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/lninghaha/dsh-coding-subscription-oauth/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 中编程订阅适配的实际挂载、设置状态和授权边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已获准的订阅用户怎样理解插件为 DSH 增加的模型入口？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

用户需要在已有 DSH 编程会话继续工作。固定补丁插入插件并提供后备默认模型设置；已保存的模型选择仍需在宿主确认。插件取得与宿主范围绑定的运行时，以 Cordis fiber 调用实际装载，启动失败时释放 fiber 并保留错误。适配器在 DSH llm 服务中注册，额外优先级能力要求运行时开关及目录中的模型资格。相对于回到供应商客户端，增量在保留 DSH 会话和工具环境；是否获准在该客户端实际使用要由供应商许可确认。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-13](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/cordis.patch.yml#L1-L13)

默认选择与挂载。

<details>
<summary>查看原文（13行）</summary>

```text
# Optional coding-subscription routes over the base composition. Grok Build
# remains the bundle fallback for backward compatibility; a saved
# agent-default-model setting still wins over this value.

- id: agent-default-model
  config:
    provider: grok-build
    model: grok-4.6

- insert:
    # `id` is the stable Cordis plugin identifier; `name` is the bundle/package display name.
    - id: llm-grok-build-oauth
      name: dsh-coding-subscription-oauth
```

</details>

**依据 2 · 源码核查**：[src/index.ts:411-436](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/index.ts#L411-L436)

运行时宿主 fiber 及失败处置。

<details>
<summary>查看原文（26行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
	const host = createDshHostAdapter(ctx);
	const lease: CodingOAuthRuntime = acquireCodingOAuthRuntime(host.scope(), {
		id: "dsh-coding-subscription-oauth",
		role: "standalone",
		coreAbi: CODING_OAUTH_CORE_ABI,
		async activate() {
			let fiber: Fiber | undefined;
			let ownerMounted = false;
			fiber = ctx.inject([], async (injected) => {
				await applyOwned(injected, config);
				ownerMounted = true;
				return () => {
					ownerMounted = false;
				};
			});
			try {
				await fiber.await();
				if (!ownerMounted) throw new Error("standalone Coding OAuth owner fiber did not activate");
			} catch (error) {
				try {
					await fiber.dispose();
				} catch {
					// Preserve the startup error; Cordis already logs cleanup failures.
				}
				throw error;
```

</details>

**依据 3 · 源码核查**：[src/index.ts:758-772](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/index.ts#L758-L772)

注册模型入口和额外资格。

<details>
<summary>查看原文（15行）</summary>

```text
	const adapterRegistration = ctx.llm.registerAdapter(
		[...CODING_OAUTH_ROUTES],
		createCodingOAuthAdapter(owner.grok, owner.subscriptions, () => ctx.get("attachments"), config.retryPolicy, {
			codexFast: {
				isEligible: (modelId) => owner.runtime.current().codexFast && owner.codexModels.isPriorityEligible(modelId),
			},
		}),
	);
	ctx.effect(() => adapterRegistration, "dsh-coding-subscription-oauth: OAuth LLM adapters");
	ctx.effect(
		() =>
			bindCodexFastRoute(owner.runtime, owner.codexModels, adapterRegistration, {
				onError: () => owner.logger.warn("Codex Fast eligibility refresh failed closed"),
			}),
		"dsh-coding-subscription-oauth: Codex Fast route",
```

</details>

#### 缺口

- 未运行实际模型或核对订阅权益。
  **影响**：只能确认模型入口和限制条件。
  **进一步探讨**：先确认官方授权，再在隔离宿主检查实际模型和结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 保存模型能力设置时如何识别旧版本和新宿主状态？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

能力控制器检查是否可写、字段形状及预期修订。碰到不一致抛出冲突；支持顶层设置接口时传预期修订，老作用域接口默认没有传该值，不能推出所有并发写均有同样保障。更新后重读快照并通知观察者。宿主 settings 重新注入之前先释放当前观察，新的控制器接管 runtime；释放旧持有方时仅在仍是当前 owner 的情况下退回默认控制器。配置状态用于解释路由选择，不足以证明云端请求已接受。

#### 证据与依据

**依据 1 · 源码核查**：[src/capability-settings.ts:498-546](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/capability-settings.ts#L498-L546)

输入修订、宿主接口和重读快照。

<details>
<summary>查看原文（49行）</summary>

```text
	private async write(
		mode: "update" | "replace",
		input: CapabilitySettingsPatch,
		expectedRevision: number,
	): Promise<CapabilitySettingsSnapshot> {
		const reason = this.writeReason();
		if (reason !== undefined) throw new CapabilitySettingsReadOnlyError(reason);
		assertCapabilitySettingsPatch(input, `capability settings ${mode}`);
		const current = this.readSnapshot();
		if (expectedRevision !== current.revision) {
			throw new CapabilitySettingsConflictError(expectedRevision, current.revision);
		}
		const normalized = normalizeCapabilitySettingsPatch(input);
		if (mode === "update" && !hasOwnKeys(normalized)) return current;
		const settings = this.settings!;
		try {
			if (mode === "update") {
				if (typeof settings.update === "function") {
					await settings.update(CAPABILITY_SETTINGS_NAMESPACE, { ...normalized }, expectedRevision);
				} else {
					await this.scope!.update({ ...normalized });
				}
			} else if (typeof settings.replace === "function") {
				await settings.replace(CAPABILITY_SETTINGS_NAMESPACE, { ...normalized }, expectedRevision);
			} else {
				await this.scope!.replace({ ...normalized });
			}
		} catch (error) {
			throw toConflictError(error) ?? error;
		}
		this.localRevision = current.revision + 1;
		const next = this.readSnapshot();
		this.publish(next);
		return this.lastSnapshot;
	}

	private readSnapshot(): CapabilitySettingsSnapshot {
		const writable = this.isWritable();
		const described = this.readDescribed();
		const base = described?.base !== undefined ? normalizeCapabilitySettingsPatch(described.base) : this.base;
		const user = described?.user !== undefined ? normalizeCapabilitySettingsPatch(described.user) : undefined;
		const resolved =
			described?.value !== undefined
				? normalizeCapabilitySettings(described.value)
				: this.readResolvedFromService(base, user);
		const revision =
			typeof described?.revision === "number" && Number.isFinite(described.revision)
				? described.revision
				: this.localRevision;
```

</details>

**依据 2 · 源码核查**：[src/index.ts:543-574](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/index.ts#L543-L574)

新服务替换与 owner 释放。

<details>
<summary>查看原文（32行）</summary>

```text
	ctx.inject(["settings"], (settingsCtx) => {
		// Re-injection may happen before Cordis runs the previous child effect's
		// disposer. Release it synchronously so an obsolete watcher cannot race a
		// newly attached settings service.
		releaseActiveSettings();
		const owner = ++settingsOwner;
		const previousController = capabilityController;
		const controller = createCapabilitySettingsController({
			settings: settingsCtx.get("settings") as CapabilitySettingsService,
			...(config.capabilities === undefined ? {} : { base: config.capabilities }),
			onListenerError: () => logger.warn("a capability settings listener failed"),
		});
		capabilityController = controller;
		previousController.dispose();
		runtime.set(controller.current());
		const unsubscribe = controller.subscribe((snapshot) => {
			runtime.set(snapshot.value);
		});
		let released = false;
		const release = (): void => {
			if (released) return;
			released = true;
			unsubscribe();
			controller.dispose();
			if (owner === settingsOwner) {
				releaseActiveSettings = (): void => undefined;
				capabilityController = createFallbackCapabilityController();
				runtime.set(capabilityController.current());
			}
		};
		releaseActiveSettings = release;
		settingsCtx.effect(() => release, "dsh-coding-subscription-oauth: capability settings");
```

</details>

#### 缺口

- 旧宿主并发写与控制器订阅时序未测。
  **影响**：升级或重载后应确认当前设置，不假设之前写入仍生效。
  **进一步探讨**：以非敏感开关比较两客户端冲突和最终读回。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 设置能力开启能否推出订阅授权、所用模型或费用？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

不能只看设置。宿主独立检验适配器已注册、当前能力开关和模型目录资格。部分工具要等 tools、attachments 两项注入，并使用实际模型解析结果；设置服务退出也会回到默认能力控制器。该次源码抽读只确认注册和状态边界，不足以确认每种订阅、网关或工具是否由其条款覆盖，或该部署的请求成本和凭据留存范围。实际授权要先通过相应供应商确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:562-574](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/index.ts#L562-L574)

设置离开时回退。

<details>
<summary>查看原文（13行）</summary>

```text
		const release = (): void => {
			if (released) return;
			released = true;
			unsubscribe();
			controller.dispose();
			if (owner === settingsOwner) {
				releaseActiveSettings = (): void => undefined;
				capabilityController = createFallbackCapabilityController();
				runtime.set(capabilityController.current());
			}
		};
		releaseActiveSettings = release;
		settingsCtx.effect(() => release, "dsh-coding-subscription-oauth: capability settings");
```

</details>

**依据 2 · 源码核查**：[src/index.ts:756-784](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/index.ts#L756-L784)

模型资格及不同工具依赖。

<details>
<summary>查看原文（29行）</summary>

```text
	const resolveCodexImageRoute: ResolveCodexImageRoute = (exec) =>
		resolveCodexImageRouteFromLlm(exec, (provider, model, signal) => ctx.llm.resolveModelInfo(provider, model, signal));
	const adapterRegistration = ctx.llm.registerAdapter(
		[...CODING_OAUTH_ROUTES],
		createCodingOAuthAdapter(owner.grok, owner.subscriptions, () => ctx.get("attachments"), config.retryPolicy, {
			codexFast: {
				isEligible: (modelId) => owner.runtime.current().codexFast && owner.codexModels.isPriorityEligible(modelId),
			},
		}),
	);
	ctx.effect(() => adapterRegistration, "dsh-coding-subscription-oauth: OAuth LLM adapters");
	ctx.effect(
		() =>
			bindCodexFastRoute(owner.runtime, owner.codexModels, adapterRegistration, {
				onError: () => owner.logger.warn("Codex Fast eligibility refresh failed closed"),
			}),
		"dsh-coding-subscription-oauth: Codex Fast route",
	);
	ctx.inject(["tools", "attachments"], async (toolCtx) => {
		const tools = toolCtx.get("tools") as CapabilityToolRegistry;
		const attachments = toolCtx.get("attachments") as AttachmentStore;
		const definitions = (
			await createCapabilityTools({
				current: () => owner.runtime.current(),
				auth: owner.codexAuth,
				attachments,
				imagine: unavailableImagineClient(),
				resolveCodexImageRoute,
			})
```

</details>

#### 缺口

- 未检验真实供应商的授权、模型响应或权限隔离。
  **影响**：不应将配置状态当作授权或账单依据。
  **进一步探讨**：先讨论明确获准的接入面，再对照供应商提供的请求和费用记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 继续观察还是采用，怎样验证接入后的总成本？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

现阶段只观察。由已有合规账户的操作者用同一公开编程任务比较原供应商客户端与 DSH，核对实际模型、交付结果、人工时间和结算。首用有宿主版本和账户授权核对，持续有设置、路由及费用归属确认；失败恢复仍需要找原客户端，未量化成本。可验证假设是把配置修订与已注册路由、供应商接收状态并列保存，可以减少“设置已开等于可请求”的误解。若状态无法与批准的服务回执对应，回原官方客户端。

#### 证据与依据

**依据 1 · 源码核查**：[src/capability-settings.ts:503-531](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/capability-settings.ts#L503-L531)

可单独核对配置修订。

<details>
<summary>查看原文（29行）</summary>

```text
		const reason = this.writeReason();
		if (reason !== undefined) throw new CapabilitySettingsReadOnlyError(reason);
		assertCapabilitySettingsPatch(input, `capability settings ${mode}`);
		const current = this.readSnapshot();
		if (expectedRevision !== current.revision) {
			throw new CapabilitySettingsConflictError(expectedRevision, current.revision);
		}
		const normalized = normalizeCapabilitySettingsPatch(input);
		if (mode === "update" && !hasOwnKeys(normalized)) return current;
		const settings = this.settings!;
		try {
			if (mode === "update") {
				if (typeof settings.update === "function") {
					await settings.update(CAPABILITY_SETTINGS_NAMESPACE, { ...normalized }, expectedRevision);
				} else {
					await this.scope!.update({ ...normalized });
				}
			} else if (typeof settings.replace === "function") {
				await settings.replace(CAPABILITY_SETTINGS_NAMESPACE, { ...normalized }, expectedRevision);
			} else {
				await this.scope!.replace({ ...normalized });
			}
		} catch (error) {
			throw toConflictError(error) ?? error;
		}
		this.localRevision = current.revision + 1;
		const next = this.readSnapshot();
		this.publish(next);
		return this.lastSnapshot;
```

</details>

**依据 2 · 源码核查**：[src/index.ts:758-772](https://github.com/lninghaha/dsh-coding-subscription-oauth/blob/2e3353e2513986b9ffde7055ccd25095be1c9eb0/src/index.ts#L758-L772)

配置与实际注册分离。

<details>
<summary>查看原文（15行）</summary>

```text
	const adapterRegistration = ctx.llm.registerAdapter(
		[...CODING_OAUTH_ROUTES],
		createCodingOAuthAdapter(owner.grok, owner.subscriptions, () => ctx.get("attachments"), config.retryPolicy, {
			codexFast: {
				isEligible: (modelId) => owner.runtime.current().codexFast && owner.codexModels.isPriorityEligible(modelId),
			},
		}),
	);
	ctx.effect(() => adapterRegistration, "dsh-coding-subscription-oauth: OAuth LLM adapters");
	ctx.effect(
		() =>
			bindCodexFastRoute(owner.runtime, owner.codexModels, adapterRegistration, {
				onError: () => owner.logger.warn("Codex Fast eligibility refresh failed closed"),
			}),
		"dsh-coding-subscription-oauth: Codex Fast route",
```

</details>

#### 缺口

- 未进行同条件任务与核算。
  **影响**：源码能说明机制，无证据支持节时或稳定生产使用。
  **进一步探讨**：对同一任务获取实际回包及配额，对照恢复总时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
