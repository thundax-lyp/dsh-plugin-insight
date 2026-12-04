# dsh-wechat

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6036787](https://github.com/pan17/dsh-wechat/tree/603678761ab29eb752cc0f395d364dc9f0565657)

<!-- BEGIN META -->
[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/pan17/dsh-wechat) [![npm 30d 17,092](https://img.shields.io/static/v1?label=npm+30d&message=17%2C092&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat)
<!-- END META -->

> **功能**：将个人微信接入同一 DeepSeek Harness 会话，可收发消息、处理审批和问答并接收结果文件。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 表明，插件能在手机和桌面间保留同一个 Agent 会话，并区分绑定不可用时的新建回退。

> **主要限制**：[Q02](#research-q02) 与 [Q04](#research-q04) 表明，游标、宿主执行与手机收到是三个阶段；队列在压力或文件不再可访问时会回退或丢弃。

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
  - [Q01 · 微信第二客户端如何接入，设置页能否在子路径下使用？](#detail-section-11)
  - [Q02 · 绑定、游标和模型路由分别能保证什么？](#detail-section-12)
  - [Q03 · 同一权限或提问卡由谁结束，远程答复能证明什么？](#detail-section-13)
  - [Q04 · 返回结果怎样受发送窗口与路径限制，什么时候退回 GUI？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要离桌接续 DSH 的个人，可以从手机接收公开样例的模型回复与宿主状态。

已有远程 Web 入口时可在那里直接检查完整会话，纯通知也可由人工转发完成。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 手机接续会话 | 离桌时继续同一 DSH 对话 | 需明确绑定同伴与目标会话 |
| 卡片镜像 | 显示并答复权限与提问 | 与 GUI 竞速结算，执行结果另核对 |
| 推送文件 | 向同伴交付允许路径内的文件 | 受发送窗口、缓存和存储限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与兼容 Web 客户端 | 是 | 会话服务、Agent 及设置 | 先回 GUI 核对 |
| 微信 iLink 与确认身份 | 是 | 手机收发 | 暂停远端接入 |
| 同源网关前缀 | 子路径时 | 浏览器设置接口 | 校验当前请求实际返回 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 检查 | 操作者核对绑定与目标会话 | GUI 可找到且未归档 |
| 试发 | 发送公开样例，不经手机批准真实动作 | Host 与手机均有对应可确认结果 |
| 退出 | 有归档、错会话或漏件时回 GUI | 查证结果，不重复触发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和网关资源 | 身份绑定与配置 | 部署场景复杂度未知 |
| 持续 | 会话模型与传输资源 | 准确确认卡片及消息 | 请求与人工支出未知 |
| 失败恢复 | 重新请求可能重复占用资源 | 从 GUI 核对结果 | 无量化样例 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 双端接续 | 映射和回退分支存在 | 实际跨网关成功率 |
| 主动提醒 | 会话事件和推送状态分离 | 手机上的送达与真实副作用 |
| 归档恢复 | 识别已归档并提示 | 任一部署的并发状态表现 |

> **思考**：[Q02](#research-q02) 与 [Q04](#research-q04) 表明，游标、宿主执行与手机收到是三个阶段；队列在压力或文件不再可访问时会回退或丢弃。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 表明，插件能在手机和桌面间保留同一个 Agent 会话，并区分绑定不可用时的新建回退。

浏览器接口选择不写宿主全局配置，宿主按实际能力选择模型路径并给会话替换原因。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 与 [Q04](#research-q04) 表明，游标、宿主执行与手机收到是三个阶段；队列在压力或文件不再可访问时会回退或丢弃。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用公开文本在同一会话来回核对，界面或消息不一致时退回 GUI，暂缓手机端处理真实权限。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持消息路线、替换会话和审批镜像。宿主、网关与手机实测未进行。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、cordis.patch.yml、src/index.ts、src/client.js、src/weixin/monitor.ts、src/bridge/bridge.ts、src/dsh/sessions.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对固定版本源码和旧档案；未连接微信、未审批或执行目标。
- 下一步：将模拟消息逐阶段对照宿主入箱、运行、发件与用户侧可见，检查归档、不可读和跨会话情况。

**分析版本**

- **仓库**：[pan17/dsh-wechat](https://github.com/pan17/dsh-wechat)
- **版本号**：0.17.1（[固定提交 6036787](https://github.com/pan17/dsh-wechat/tree/603678761ab29eb752cc0f395d364dc9f0565657)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议增加宿主到手机的分段回执，验证能否减少重复提交。

将模拟消息逐阶段对照宿主入箱、运行、发件与用户侧可见，检查归档、不可读和跨会话情况。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 1686 | — | — | 54744 |
| .mjs | source | 3 | 276 | 166 | 76 | — |
| .ts | source | 32 | 19921 | 12758 | 5986 | — |
| .js | source | 1 | 1473 | 1144 | 273 | — |
| .cjs | source | 1 | 738 | 513 | 180 | — |
| .ts | test | 67 | 24559 | 19684 | 2672 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/pan17/dsh-wechat/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/pan17/dsh-wechat/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/pan17/dsh-wechat/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同一 DSH 会话如何跨微信与 GUI 接续，在哪些边界需要人核实实际结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 微信第二客户端如何接入，设置页能否在子路径下使用？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

已有个人微信和 DSH 的操作者，可以在离桌时从手机接续公开样例会话，之后在 GUI 核对原会话及结果。合格任务要求手机消息进入预期会话、宿主有结果且手机能看到预期内容。原可用 GUI、网页远程访问或人工转发；插件把微信会话映射到现有 Agent 并回收其事件，模型和权限仍属于 DSH。根包的 Cordis 补丁挂载宿主和浏览器设置，浏览器可从插件脚本地址推导同源前缀，显式手动值优先、回落站点根。前缀只反映浏览器的路由，不能修复服务器是否实际挂载或网关转发，路径页显示不代表手机渠道已通。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-6](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/cordis.patch.yml#L1-L6)

组合层挂载根包。

```text
# dsh bundle layer: mount the dsh-wechat bridge plugin (dsh/index.js via the
# package root export). The profile's cordis.patch.yml stays the user's own
# patch layer; this file ships with the package and is applied as a bundle.
- insert:
    - id: dsh-wechat
      name: 'dsh-wechat'
```

**依据 2 · 源码核查**：[src/index.ts:58-89](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/index.ts#L58-L89)

宿主桥接接入 DSH 会话事件。

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(ctx: unknown, rawConfig: PluginConfig = {}): () => Promise<void> {
  // Migrate the removed silent/finalOnly keys on a copy so the caller's
  // composition object is never mutated. A valid workSteps wins.
  const raw = { ...rawConfig } as Record<string, unknown>;
  normalizeWorkStepsConfig(raw);
  const baseConfig: WeChatDSHConfig = {
    ...defaultConfig(),
    ...pickDefined(raw as PluginConfig),
  };
  const configStore = new ConfigStore(baseConfig.storageDir);
  const config = configStore.resolve(baseConfig);
  const context = ctx as {
    get<T = unknown>(name: string): T | undefined;
    on(
      event: string,
      listener: (...args: unknown[]) => unknown,
      options?: boolean | { prepend?: boolean; global?: boolean },
    ): () => void;
    inject?: (deps: string[], callback: (ctx: unknown) => unknown) => unknown;
    /**
     * Cordis lifecycle effect. A disposer returned from the body is run in
     * reverse order when the owning fiber unloads. Optional in the declared
     * shape so a host that predates it degrades to the `ctx.inject` fiber
     * disposer instead of failing to apply.
     */
    effect?: (body: () => unknown) => unknown;
  };

  const bridge = new WeChatDSHBridge(context, config, undefined, configStore);

  // ─── Session event feed: assistant output → WeChat ───
  context.on("session/event", (session, event) => {
```

</details>

**依据 3 · 源码核查**：[src/client.js:232-280](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/client.js#L232-L280)

设置页按脚本地址、手动前缀和站点根决定同源路径。

<details>
<summary>查看原文（49行）</summary>

```text
		function normalizeApiBase(raw) {
			let text = String(raw == null ? "" : raw).trim();
			if (text === "") return "";
			if (/^[A-Za-z][A-Za-z0-9+.-]*:\/\//.test(text)) {
				try {
					text = new URL(text).pathname;
				} catch (e) {
					return "";
				}
			}
			text = text.split("?")[0].split("#")[0];
			text = text.replace(/\/{2,}/g, "/");
			if (text.charAt(0) !== "/") text = "/" + text;
			text = text.replace(/\/+$/, "");
			return text === "" || text === "/" ? "" : text;
		}

		/**
		 * The mount prefix a bundle URL is served under: everything before
		 * `/plugins/`. Both loader URL shapes carry it — the one-resource
		 * `/plugins/dsh-wechat/client.js?rev=…` and the batch
		 * `/plugins/??a/client.js&b/client.js&rev=…`.
		 */
		function apiBaseFromBundleUrl(url) {
			const text = String(url == null ? "" : url);
			if (text === "") return "";
			let pathname;
			try {
				pathname = new URL(text, "http://localhost/").pathname;
			} catch (e) {
				pathname = text.split("?")[0].split("#")[0];
			}
			const at = pathname.lastIndexOf("/plugins/");
			if (at < 0) return "";
			return normalizeApiBase(pathname.slice(0, at));
		}

		/**
		 * Decide the prefix once. An explicit manual value wins — it is the only
		 * thing that can rescue a deployment whose bundle URL is unreadable (a
		 * gateway that rewrites the script URL to somewhere else) — otherwise
		 * the bundle URL decides, otherwise the origin root.
		 */
		function pickApiBase(stored, bundleUrl) {
			const manual = normalizeApiBase(stored);
			if (manual !== "") return { base: manual, source: "manual" };
			const detected = apiBaseFromBundleUrl(bundleUrl);
			if (detected !== "") return { base: detected, source: "auto" };
			return { base: "", source: "root" };
```

</details>

#### 缺口

- 未在该版真实网关和微信侧验证双向消息
  **影响**：实际行为和使用负担需要限定在本次源码可支持的范围
  **进一步探讨**：用无敏感模拟数据分别核对设置响应类型、Agent 入箱和回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 绑定、游标和模型路由分别能保证什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

长轮询返回后先检查仍在当前生命周期，写游标后进入派发。游标与宿主 Agent 的处理不组成一个事务，因此中断区间仍需从会话核对真实落点。预期单人使用的首次同伴识别会自动播种允许列表，操作者应核查确为预期身份。会话恢复先识别归档，允许替换时清除旧绑定；若恢复不可读，或冷恢复挂接后识别到工作目录冲突，也可建立新会话。已在内存的 Agent 走现有会话返回，因此源码不支持所有路径冲突都得到自动修复。实际创建把 cwd 与默认 preset 写入新头，并返回已替换原因。宿主能原生记录模型时补写缺失的选择，较旧只有请求瀑布的形态需从当前投影补路由。被宿主拦下的回合另发提示，避免无回复被误当作仍在运行。

#### 证据与依据

**依据 1 · 源码核查**：[src/weixin/monitor.ts:249-270](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/weixin/monitor.ts#L249-L270)

游标先落盘，再遍历派发。

<details>
<summary>查看原文（22行）</summary>

```text
      }

      consecutiveFailures = 0;
      resetRecoveryState();
      onSessionRecovered?.();

      if (resp.get_updates_buf != null && resp.get_updates_buf !== "") {
        saveSyncBuf(storageDir, resp.get_updates_buf);
        getUpdatesBuf = resp.get_updates_buf;
      }

      for (const msg of resp.msgs ?? []) {
        if (abortSignal?.aborted) return;
        onMessage(msg);
      }
    } catch (err) {
      if (abortSignal?.aborted) return;

      if (isSessionTimeoutError(err)) {
        // Parseable JSON `-14` now throws SessionTimeoutError from apiPost
        // (HTTP 200 + body). The iLink gateway can also return HTTP 200
        // with a malformed Content-Length so undici throws before we read
```

</details>

**依据 2 · 源码核查**：[src/bridge/bridge.ts:859-884](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L859-L884)

初次绑定允许名单的机制。

<details>
<summary>查看原文（26行）</summary>

```text
   * S3 — seed the inbound allowlist from the peer this install already
   * belongs to.
   *
   * `allowedUsers` is empty by default, which means "the first inbound user
   * becomes the peer". That is right for a fresh install and WRONG for an
   * install that already has a bound peer: after the upgrade, the first
   * stranger to message the bot would take it over. So when the list has
   * never been configured (`config.json` carries no `allowedUsers` key) and
   * `state.json` already names a peer, the peer is written into the list.
   *
   * Deliberately gated on "never configured": an explicitly stored `[]` is a
   * decision (open to everyone) and is never overwritten. A brand-new install
   * has no peer at all, so it keeps first-contact-wins and can never lock its
   * owner out.
   */
  private seedAllowlistFromPeer(): void {
    if (!this.configStore) return;
    if (this.config.allowedUsers.length > 0) return;
    if (this.configStore.stored().allowedUsers !== undefined) return;
    const peer = this.boundPeerFromState();
    if (!peer) return;
    this.config.allowedUsers = [peer];
    this.persistEditable({ allowedUsers: [peer] });
    this.allowlistSeededPeer = peer;
    this.log(
      `seeded allowedUsers with the already bound peer ${maskUserId(peer)}`
```

</details>

**依据 3 · 源码核查**：[src/dsh/sessions.ts:149-223](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/dsh/sessions.ts#L149-L223)

归档、不可读、冷恢复目录冲突与新建回退。

<details>
<summary>查看原文（75行）</summary>

```text

    let replacedSessionId: string | undefined;
    let replacedReason: SessionReplaceReason | undefined;

    // The GUI archive set is invisible to `agents.get()` / `agents.resume()`:
    // an archived session whose agent is still in memory is reused as if
    // nothing happened, and after a restart it resumes just as happily. The
    // user, though, has told DSH "this conversation is over" — and on 0.2.2+
    // every turn of it is ended as `blocked` before the first step. Retire the
    // binding instead of feeding a session nothing will ever answer from.
    if (user.sessionId && this.sessionArchived(user.sessionId)) {
      if (!options?.replaceOnResumeFailure) return { agent: undefined };
      console.error(`[dsh-wechat] bound session ${user.sessionId} is archived; minting a replacement`);
      replacedSessionId = user.sessionId;
      replacedReason = "archived";
      user.sessionId = "";
    }

    if (user.sessionId) {
      const live = agents.get(user.sessionId);
      if (live) return { agent: live };
      let handle: AgentHandle | undefined;
      try {
        handle = await agents.resume({
          resumeSessionId: user.sessionId,
          setup: agentSetup,
        });
      } catch (err) {
        console.error(`[dsh-wechat] resume session ${user.sessionId} failed: ${String(err)}`);
        if (!options?.replaceOnResumeFailure) return { agent: undefined };
        replacedSessionId = user.sessionId;
        replacedReason = "unreadable";
        user.sessionId = "";
      }
      if (handle) {
        const attachError = await this.attachToWorkspace(user.cwd, user.sessionId);
        if (attachError && WORKSPACE_CWD_MISMATCH.test(attachError) && options?.replaceOnResumeFailure) {
          // The binding and the session disagree about where this conversation
          // lives (`/workspace switch` before this check existed, or a session
          // moved in the GUI). The host refused the attach; measured behavior
          // on 0.2.1 was an agent loop that never consumed the inbox — a
          // silent black hole. Treat it exactly like an unreadable log.
          console.error(
            `[dsh-wechat] bound session ${user.sessionId} does not belong to ${user.cwd}: ${attachError}`,
          );
          replacedSessionId = user.sessionId;
          replacedReason = "cwd-mismatch";
          user.sessionId = "";
        } else {
          return { agent: handle.agent };
        }
      }
    }

    try {
      // The preset this session will actually run: the deployment default
      // (settings document first — the same one the GUI edits and /preset
      // switch writes). Recording it in the header (like the GUI's
      // composeAgent does) keeps /session list's Preset column populated and
      // makes a later resume mount the same composition.
      const rosterDefault = this.ctx.get<{ defaultId?: string }>("agentPresets")?.defaultId;
      const presetForSession = rosterDefault;
      const sessionId = mintSessionId();
      const handle = await agents.create({
        sessionId,
        meta: {
          cwd: user.cwd,
          ...(presetForSession ? { agentPreset: presetForSession } : {}),
        },
        setup: agentSetup,
      });
      // Persist the binding so a later restart resumes this session.
      user.sessionId = sessionId;
      await this.attachToWorkspace(user.cwd, sessionId);
      return { agent: handle.agent, replacedSessionId, replacedReason };
```

</details>

**依据 4 · 源码核查**：[src/dsh/sessions.ts:435-467](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/dsh/sessions.ts#L435-L467)

按模型 accessor 能力选接线。

<details>
<summary>查看原文（33行）</summary>

```text
  // Both newer host lines own per-Session model selection, but the route
  // reaches the request through two different doors, and the bridge must pick
  // by capability — not by "does sessionController exist":
  //
  // - DSH 0.2.2+ (`agent.model` present) records the choice on the Session
  //   (`model/selection`) and refuses to start a step without one — BEFORE
  //   any waterfall — then rejects an `agent/request` that disagrees with the
  //   fixed route. There the bridge may only seed the record and publish
  //   prompt variables.
  // - DSH 0.2.1 (sessionController present, no `agent.model`) has no durable
  //   accessor: a fresh session's route can only come from the `agent/request`
  //   waterfall (its emptiness check runs AFTER it), so the bridge has to keep
  //   filling it in. Dropping that listener (dsh-wechat 0.16.1) broke every
  //   WeChat-created session there with "has no provider/model".
  //
  // Both branches read the live `modelSelection` projection rather than a
  // setup-time snapshot, so a GUI switch reaches WeChat immediately.
  const controller = ctx.get?.<{ selectModel?: unknown }>("sessionController");
  const hostOwnsSelection = typeof controller?.selectModel === "function";
  const modelAccessor = (
    live as unknown as { model?: { select?: unknown } } | undefined
  )?.model;
  const hostRecordsSelection = typeof modelAccessor?.select === "function";

  // 0.2.2 refuses to start a step for a route-less Agent, before any
  // waterfall runs; a WeChat-minted session has neither AgentOptions nor a
  // recorded selection. Record one up front (no-op when the session already
  // has a route). See `seedModelSelection`.
  if (hostRecordsSelection) seedModelSelection(ctx, live);

  if (!hostOwnsSelection) {
    const logged = live?.session?.requestHeader?.()?.config;
    const defaults = ctx.get?.<{ currentSelection(): ModelSelectionView }>(
```

</details>

**依据 5 · 源码核查**：[src/bridge/bridge.ts:3226-3245](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L3226-L3245)

宿主拦截后提示及审计。

<details>
<summary>查看原文（20行）</summary>

```text
  private async reportBlockedTurn(user: UserState, sessionId: string): Promise<void> {
    const archived = this.ops.isSessionArchived(sessionId);
    console.warn(
      `[dsh-wechat] turn blocked by host: ${sessionId}${archived ? " (archived session)" : ""}`,
    );
    this.audit.record({
      event: "turn-blocked",
      user: maskUserId(user.userId),
      session: sessionId,
      ...(archived ? { archived: true } : {}),
    });
    const body = archived
      ? `⚠️ 会话 ${sessionId.slice(0, 12)} 已在 GUI 归档，这一轮被 DSH 拒绝，没有产生回复。\n`
        + "发 /s new 新建会话（直接发消息也会自动新建），或在 GUI 取消归档后继续。"
      : "⚠️ 这一轮被 DSH 拦下了（turn/end blocked），没有产生回复。\n"
        + "发 /s new 新建会话试试，或查看 DSH 日志。";
    try {
      await this.sendReply(user.userId, body);
    } catch (err) {
      this.log(`blocked-turn notice failed for ${user.userId}: ${String(err)}`);
```

</details>

#### 缺口

- 无真实跨宿主的停机重放和归档迁移结果
  **影响**：实际行为和使用负担需要限定在本次源码可支持的范围
  **进一步探讨**：分别对照冷恢复、仍存活和工作区更名，查看实际消息与宿主运行状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 同一权限或提问卡由谁结束，远程答复能证明什么？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

宿主权限请求带会话和调用标识进入桥接，有合格同伴才建卡，可能经微信推送，也同时等待 GUI。两个异步结果先结算者决定返回值，随后撤下待处理卡并结束 GUI 卡片信号。代码不再为微信卡设置独立的自动到期，交互与宿主回合是否仍存活关联；卡片显示时间长并不确认宿主状态仍一致。用户问题采用同样思路。微信端的许可可直接成为宿主允许返回值，所以它与仅通知的渠道不同；仍需要从宿主记录确认操作是否执行。停止应理解成请求结束当前回合，已经产生的外部副作用不能靠停用卡片回滚。

#### 证据与依据

**依据 1 · 源码核查**：[src/bridge/bridge.ts:3612-3655](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L3612-L3655)

卡片仅在有会话同伴时建立并条件推送。

<details>
<summary>查看原文（44行）</summary>

```text
   * → immediately `next()`. The pushed card never expires by itself, so it
   * mirrors the GUI card: it is withdrawn only when one side settles or the
   * turn aborts.
   */
  async answerApprovalRequest(
    req: ApprovalRequestLike,
    next: () => Promise<ApprovalOutcome>,
  ): Promise<ApprovalOutcome> {
    if (this.interactionStopped) return next();
    if (req.signal?.aborted) return next();
    const sessionId = this.sessionIdOfRequest(req);
    const toolName = typeof req.toolName === "string" && req.toolName ? req.toolName : "?";
    if (!sessionId) return next();
    const userId = this.recipientForSession(sessionId);
    if (!userId) {
      this.log(`approval/request ignored (no WeChat peer for session ${sessionId})`);
      return next();
    }
    const guiAbort = this.forkGuiCardSignal(req);

    const rpcId = `wx-appr-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`;
    const approvalId =
      typeof req.callId === "string" && req.callId ? req.callId : rpcId;
    let settleWechat: ((outcome: "allowed-once" | "rejected") => void) | null = null;
    const wechat = new Promise<"allowed-once" | "rejected">((resolve) => {
      settleWechat = resolve;
    });
    const card: PendingApproval = {
      rpcId,
      sessionId,
      approvalId,
      userId,
      toolName,
      reason: typeof req.reason === "string" ? req.reason : undefined,
      askedAt: Date.now(),
      settled: false,
      settleWechat,
    };
    const list = this.pendingApprovals.get(userId) ?? [];
    list.push(card);
    this.pendingApprovals.set(userId, list);
    const userState = this.state.getUser(userId);
    if (userState?.sessionId === sessionId || this.shouldNotifyCrossSession(userId)) {
      this.pushCardOnce(userId, rpcId, () => this.sendApprovalCard(userId, card));
```

</details>

**依据 2 · 源码核查**：[src/bridge/bridge.ts:3658-3689](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L3658-L3689)

GUI 与微信先决定者返回，问题卡使用同类生命周期。

<details>
<summary>查看原文（32行）</summary>

```text
    const gui = Promise.resolve()
      .then(() => next())
      .then((outcome) => ({ source: "gui" as const, outcome }))
      .catch((err) => {
        this.log(`approval next() failed: ${String(err)}`);
        return { source: "gui" as const, outcome: "unavailable" as ApprovalOutcome };
      });
    const wechatWrapped = wechat.then((outcome) => ({ source: "wechat" as const, outcome }));

    const winner = await Promise.race([gui, wechatWrapped]);
    void gui.then(() => undefined, () => undefined);
    void wechatWrapped.then(() => undefined, () => undefined);
    this.removeApprovalCard(userId, rpcId);
    this.abortGuiCard(guiAbort);
    if (winner.source === "gui") {
      if (this.shouldNotifyCrossSession(userId)) {
        const label =
          winner.outcome === "allowed-once"
            ? "✅ 已允许"
            : winner.outcome === "rejected"
              ? "⛔ 已拒绝"
              : "🚫 已取消";
        void this.sendReply(userId, `🔒 权限请求结果：${label}（${toolName}）`).catch(() => {});
      }
    }
    return winner.outcome;
  }

  /**
   * Host `user-questions/request` waterfall answerer. Same race as
   * approvals: WeChat vs GUI, first settle wins. The card never expires by
   * itself — as in the GUI it waits until answered, closed, or aborted.
```

</details>

#### 缺口

- 未验证真实并发点按及消息延迟后的交互体验
  **影响**：实际行为和使用负担需要限定在本次源码可支持的范围
  **进一步探讨**：使用宿主模拟答复和取消信号核查只会选一个结果，且结果与副作用分开记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 返回结果怎样受发送窗口与路径限制，什么时候退回 GUI？

**研究主题**：效果与总成本、依赖、兼容与流程、采用判断、新假设与验证

#### 完整回答

微信消息窗口与队列决定输出节奏。助手和工具共享预算；窗口已满可能把结果暂存，队列硬上限可丢弃旧件，因此不能用接受、入队或请求成功断言手机收到。文件发送要从宿主许可路径内读取，检查包含已注册工作区的路径集合，文件还可能超限或在稍后发送前消失。首次需验证同伴、Profile、网关和会话目标，持续成本包括回复时间、人工检查及模型服务，费用未知。对低风险公开样例可小范围试用，遇到回合被拒绝、无结果或可疑卡片先停在 GUI 核对，不让移动审批成为唯一确认。一个待验证改进是让同一任务在宿主接收、回合结束、发件及手机可见各阶段分别显示回执，在高负载预案中核对是否减少重复提交。

#### 证据与依据

**依据 1 · 源码核查**：[src/bridge/bridge.ts:7639-7653](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L7639-L7653)

输出路径来源包含工作区池和会话目录。

<details>
<summary>查看原文（15行）</summary>

```text
  private async outgoingFileRoots(senderAgentId: string): Promise<string[]> {
    const roots = new Set<string>();
    if (senderAgentId) {
      try {
        const live = this.ctx.get<{ get(id: string): Agent | undefined }>("agents")?.get(senderAgentId);
        const liveCwd = live?.session?.header?.cwd;
        if (typeof liveCwd === "string" && liveCwd) roots.add(liveCwd);
      } catch {
        // A host without the live header simply falls through to the roster.
      }
      const record = await this.ops.findSessionRecord(senderAgentId);
      if (record?.header.cwd) roots.add(record.header.cwd);
      const bound = this.userForAgent(senderAgentId);
      if (bound?.cwd) roots.add(bound.cwd);
    }
```

</details>

**依据 2 · 源码核查**：[src/bridge/bridge.ts:7823-7859](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L7823-L7859)

助手消息与工具共用窗口，并对成功情形记录计数。

<details>
<summary>查看原文（37行）</summary>

```text
  // Assistant replies and send_wechat tool pushes share ONE window budget
  // and ONE FIFO queue because this bridge intentionally serves one peer.

  /** Deliver one item, serialized with all other outbound sends and flushes. */
  private deliverOutbound(
    userId: string,
    item: CachedMessage,
    opts?: { parkOnError?: boolean },
  ): Promise<"sent" | "cached" | "failed"> {
    const generation = this.outboundGeneration;
    return this.serializeOutbound(() => generation !== this.outboundGeneration
      ? Promise.resolve("failed" as const)
      : this.deliverOutboundLocked(userId, item, opts));
  }

  /**
   * One outbound attempt, audited. Split from the body so EVERY caller —
   * `deliverOutbound`, `sendReply`'s batch and `flushPendingLocked` — records
   * exactly one line per attempt without sprinkling audit calls over a dozen
   * early returns. Body contents are never recorded: kind, size and outcome
   * only.
   */
  private async deliverOutboundLocked(
    userId: string,
    item: CachedMessage,
    opts?: { parkOnError?: boolean },
  ): Promise<"sent" | "cached" | "failed"> {
    const outcome = await this.deliverOutboundLockedBody(userId, item, opts);
    this.audit.record({
      event: "outbound",
      user: maskUserId(userId),
      kind: item.kind,
      ...(item.kind === "text" ? { chars: item.text.length } : { file: item.fileName }),
      result: outcome,
      ...(outcome === "sent" ? { windowCount: this.wechatMsgCount } : {}),
      ...(outcome === "cached" ? { queueLength: this.outboundCache.length } : {}),
    });
```

</details>

**依据 3 · 源码核查**：[src/bridge/bridge.ts:7979-8033](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L7979-L8033)

发送缓存压力和硬上限淘汰行为。

<details>
<summary>查看原文（55行）</summary>

```text
   * FORCE-SENT instead of dropped; at the hard ceiling it is dropped with a
   * loud log, because that ceiling is what actually bounds memory.
   *
   * The cap exists to bound memory, but the queue's contents are exactly
   * what must not vanish: notifications, task conclusions, tool pushes. So
   * reaching the cap means "try harder", not "discard": one item leaves the
   * queue by being delivered. The only way it is still lost is if that send
   * itself fails, and `deliverOutboundLocked` then appends it again (there
   * is room, one slot was just freed) so nothing is destroyed silently.
   *
   * A force-send that keeps failing, however, frees nothing: the queue would
   * otherwise grow for the whole outage, taking `state.json` with it. The
   * hard ceiling is where the oldest item is sacrificed instead, so the
   * "never silently drop" promise degrades to "never *silently* drop" rather
   * than to an unbounded process.
   */
  private async parkOutbound(userId: string, item: CachedMessage): Promise<void> {
    // `capFlushActive` breaks the reentrancy: a failed force-send parks its
    // item again, and without the flag that park would ask for another
    // force-send, which fails again — an unbounded loop that never returns
    // to the caller waiting on `deliverOutbound`.
    if (this.outboundCache.length >= MAX_OUTBOUND_QUEUE && !this.capFlushActive) {
      const oldest = this.outboundCache[0];
      const label = oldest === undefined
        ? "(none)"
        : oldest.kind === "text" ? oldest.text.slice(0, 60) : oldest.fileName;
      // One line per force-send would flood the log when the queue sits at
      // the cap for a long time; report first entry and then every 50th.
      if (this.capFlushes === 0 || this.capFlushes % 50 === 0) {
        this.log(`outbound cache cap (${MAX_OUTBOUND_QUEUE}) reached; force-sending oldest instead of dropping it: ${label}${this.capFlushes > 0 ? ` (${this.capFlushes} force-sent so far)` : ""}`);
      }
      this.capFlushes++;
      this.capFlushActive = true;
      try {
        // MUST be the locked variant: `parkOutbound` only ever runs inside
        // `deliverOutboundLocked`, which already holds the `serializeOutbound`
        // slot. Calling the public `flushPending` here would queue this work
        // behind the operation that is awaiting it — a self-deadlock that
        // wedges the whole outbound chain (every later send, unrelated ones
        // included, never settles).
        await this.flushPendingLocked(userId, { silent: true, force: true });
      } finally {
        this.capFlushActive = false;
      }
    }
    // Hard ceiling: the force-send above could not free a slot (the outage is
    // still in effect), so drop the oldest — explicitly, not silently.
    while (this.outboundCache.length >= MAX_OUTBOUND_QUEUE_HARD) {
      const evicted = this.outboundCache.shift();
      if (evicted === undefined) break;
      this.log(`outbound cache hard ceiling (${MAX_OUTBOUND_QUEUE_HARD}) reached; dropping oldest to bound memory: ${evicted.kind === "text" ? evicted.text.slice(0, 60) : evicted.fileName}`);
    }
    this.outboundCache.push({ ...item });
    this.persistOutboundState(userId);
  }
```

</details>

**依据 4 · 源码核查**：[src/bridge/bridge.ts:8130-8166](https://github.com/pan17/dsh-wechat/blob/603678761ab29eb752cc0f395d364dc9f0565657/src/bridge/bridge.ts#L8130-L8166)

延迟处理时文件或条目还可能丢弃。

<details>
<summary>查看原文（37行）</summary>

```text
        } else {
          let buffer: Buffer;
          const size = await this.outgoingFileSize(msg.filePath);
          const max = this.maxOutgoingFileBytes();
          if (size !== undefined && size > max) {
            this.log(`flush dropping oversized cached file (${size} bytes > ${max} limit): ${msg.fileName}`);
            dropped++;
            this.outboundCache.shift();
            this.persistOutboundState(userId);
            continue;
          }
          try {
            buffer = await fs.promises.readFile(msg.filePath);
          } catch (err) {
            this.log(`flush dropping unreadable cached file ${msg.filePath}: ${String(err)}`);
            dropped++;
            this.outboundCache.shift();
            this.persistOutboundState(userId);
            continue;
          }
          await sendMediaMessage(userId, mediaTypeForFile(msg.fileName), buffer, {
            baseUrl: token.baseUrl,
            token: token.token,
            contextToken: this.wireContextToken ?? undefined,
            cdnBaseUrl: this.config.cdnBaseUrl,
            fileName: msg.fileName,
          });
        }
        sentCount++;
        this.outboundCache.shift();
        this.persistOutboundState(userId);
      } catch (err) {
        this.log(`flush send error: ${String(err)}`);
        if (isInvalidRequestError(err)) {
          this.log(`flush dropping invalid cached ${msg.kind === "text" ? "text" : msg.fileName}`);
          dropped++;
          this.outboundCache.shift();
```

</details>

#### 缺口

- 没有用户端可见确认或单位合格会话成本
  **影响**：实际行为和使用负担需要限定在本次源码可支持的范围
  **进一步探讨**：以公开文本和附件分别核对宿主、微信请求与手机界面，观察线程中断及文件不可读

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
