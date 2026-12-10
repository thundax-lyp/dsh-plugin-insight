# 鱼

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[61bd468](https://github.com/Britneycode/dsh-fish-soul/tree/61bd468b60aa9422c9cca7dd6c1539180c1d48e6)

<!-- BEGIN META -->
[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Britneycode/dsh-fish-soul) [![npm 30d 43,292](https://img.shields.io/static/v1?label=npm+30d&message=43%2C292&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-soul) [![最新发布 2026-12-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-soul)
<!-- END META -->

> **功能**：为 DSH 添加可持续对话的角色、按人整理的记忆、原文核查和社交通道。

> **亮点**：把按人记忆、自动整理及原文核查接入角色会话，并给外部发送提供待查状态。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：回复准入与资料存留是不同判断，跨会话特权与默认原文归档需要分别核实。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 聊天为何能持续沿用每个人的不同背景？](#detail-section-11)
  - [Q02 · 哪些消息会抵达代理，对外行为边界是什么？](#detail-section-12)
  - [Q03 · 记忆、模型和本地资料如何治理？](#detail-section-13)
  - [Q04 · 怎样测试连续性而避免影响真实关系？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护对话角色的个人用户希望减少跨轮重述，能查到错误记忆并纠正。

普通会话每次重述相关背景，或手工维护按人的笔记。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 按人记忆 | 回用背景及协助更正 | 模型摘要需核查归属 |
| 原文存档与检索 | 复核当时说法 | 按保存范围和访问权限 |
| QQ 回复 | 在通道中维持角色对话 | 回复过滤与资料留存分别检查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH、Node 与本地存储 | 必需 | 启动角色及保存资料 | 相应能力无法使用 |
| 可用模型 | 自动整理和对话需要 | 生成回复及提取记忆 | 退回人工记录与会话 |
| 已授权 QQ 通道 | 外部收发需要 | 收发平台消息 | 使用本地会话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 建立对照 | 用户设置虚构身份偏好 | 各身份资料可单独核对 |
| 纠错 | 更改一人的旧事实并重开对话 | 确认引用归属和新值 |
| 回收 | 用户核对记忆和归档状态 | 不清楚时保持人工流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH、Node、模型 | 检查存留与角色设定 | 初始化成本未知 |
| 持续 | 模型及本地文本存储 | 改错和核对渠道 | 长程准确率及费用未知 |
| 停用 | 可能仍有本地记录 | 核查权限和文件资料 | 真实退出未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 人物记忆 | 归属筛选与候选纠错 | 跨会话准确率 |
| 原文核查 | 按会话检索并有权限门槛 | 实际保留范围 |
| 外部行为 | QQ 回复选择与发送账本 | 实际误触发和送达 |

> **思考**：回复准入与资料存留是不同判断，跨会话特权与默认原文归档需要分别核实。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把按人记忆、自动整理及原文核查接入角色会话，并给外部发送提供待查状态。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

归档、模型整理和发送各有独立条件。权限检查作用于各自入口，状态需按路径解释。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

回复准入与资料存留是不同判断，跨会话特权与默认原文归档需要分别核实。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在本地虚构会话验证人物纠错及留存范围，再评估是否有理由打开任何外部通道。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持记忆候选筛选、原文搜索及 QQ 分支的准入；真实归属、外部送达和实际劳务收益未验证。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/retrieval.js、lib/gateway.js、lib/outbox.js、lib/config-schema.js、lib/chat-archive.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，代表路径为角色记忆、原文归档、QQ 回复和通用队列。B站、抖音、语音与主动日程未深入，未运行源码。
- 下一步：在本地以两位虚构人物验证保留、修改、误归属与清理，同普通会话对照。

**分析版本**

- **仓库**：[Britneycode/dsh-fish-soul](https://github.com/Britneycode/dsh-fish-soul)
- **版本号**：0.19.46（[固定提交 61bd468](https://github.com/Britneycode/dsh-fish-soul/tree/61bd468b60aa9422c9cca7dd6c1539180c1d48e6)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

人物级纠错和原文回查可能减少跨日重述，须检查误归属与存留成本。[Q04](#research-q04)

在本地以两位虚构人物验证保留、修改、误归属与清理，同普通会话对照。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 2017 | — | — | 102410 |
| .js | source | 115 | 47084 | 35709 | 9755 | — |
| .mjs | source | 15 | 2401 | 1582 | 682 | — |
| .mjs | test | 342 | 58841 | 46423 | 8414 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/Britneycode/dsh-fish-soul/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 80](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=80&color=737b86&logo=github)](https://github.com/Britneycode/dsh-fish-soul/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 75](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=75&color=737b86&logo=github)](https://github.com/Britneycode/dsh-fish-soul/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查人格代理的对话连续性、资料和外部行为边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 聊天为何能持续沿用每个人的不同背景？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

常与一个角色对话的用户，可由摘要记忆减少重复交代。空闲后自动整理调用提取模型，寻找同人的相关或近期活动记录，允许后续对旧事实更新。检索资料的过滤涵盖自己、当前归属人及与此人相关且可见的记录，不能简化成分人数据库。另有原文检索工具，默认当前会话，有特权会话例外。模型摘要可能记错，原文没有命中也可能是保存范围或时限造成。相较手贴历史，该功能用持久摘要与来源复核换取连续性。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1174-1189](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/index.js#L1174-L1189)

空闲整理按功能调用模型和同人相关资料。

<details>
<summary>查看原文（16行）</summary>

```text
	// ── v0.8 聊完自动记：一段聊天空下来就整理（事实 / 她自己说过的话 / 小结 / 好感和情绪）──
	const digester = new ChatDigester({
		db, clock, journal, worker, log,
		callLlm: llmRouter.bound('extract'),
		getConfig: () => { const m = currentConfig.memory ?? {}; return { enabled: m.autoExtract, idleMinutes: m.idleMinutes, maxLines: m.maxLines }; },
		// 相关的 + 最近更新的（这样"不学吉他了"能找到旧的那条去替换）
		related: async (ownerId, text) => {
			const hit = (await recall({ db, embedder, clock, config: { topK: 12 }, characterId: 'feiyu', ownerId, query: text.slice(-1500), embeddingCfg: embeddingCfg() })).filter((m) => m.owner_id === ownerId);
			const seen = new Set(hit.map((m) => m.id));
			return [...hit, ...db.prepare(`SELECT * FROM memory WHERE character_id = 'feiyu' AND owner_id = ? AND status = 'active' AND valid_to IS NULL AND kind NOT IN ('episode', 'weekly')
				ORDER BY updated_at DESC LIMIT 10`).all(ownerId).filter((m) => !seen.has(m.id))];
		},
		findOwnerByName: ownerByName,
		personaName: () => persona.name,
		growth: () => growthConfig(currentConfig.growth),
		titleOf: (c) => gateway?.titleOf?.(c) ?? c,
```

</details>

**依据 2 · 源码核查**：[lib/retrieval.js:185-200](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/retrieval.js#L185-L200)

召回候选按归属、相关人和可见性过滤。

<details>
<summary>查看原文（16行）</summary>

```text
/**
 * 有效候选集（召回过滤，审查 #07）：角色自身 + 当前说话人 + 别人说的关于当前说话人的事（不含私密的）。
 * excludePrivate：群里不拿私聊里说的私密记忆。
 */
function loadCandidates(db, characterId, ownerId, { excludePrivate = false } = {}) {
	return db.prepare(`
		SELECT id, owner_id, channel, channel_id, kind, content, keywords, importance, emotion,
		       created_at, updated_at, visibility, about, recall_count, last_recalled_at, evidence
		FROM memory
		WHERE character_id = ? AND status = 'active' AND valid_to IS NULL
		  AND (owner_id IN ('self', ?) OR (about = ? AND visibility = 'normal'))
		  AND (? = 0 OR visibility = 'normal')
	`).all(characterId, ownerId, ownerId, excludePrivate ? 1 : 0);
}

/**
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1316-1341](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/index.js#L1316-L1341)

原文搜索能力及跨会话准入。

<details>
<summary>查看原文（26行）</summary>

```text
	ctx.effect(() => ctx.tools.register(defineTool({
		name: 'chat_search',
		description: '按关键词翻原始聊天记录（不是总结记忆），核对某人到底说过什么。',
		parameters: objectSchema({
			query: { type: 'string', required: true, description: '要翻的词，多个词用空格隔开' },
			channel: { type: 'string', description: '不填查当前会话，填会话 id 查指定会话' },
			limit: { type: 'number', description: '最多几条（默认 8，上限 20）' }
		}),
		output: textOutput,
		async execute(args, toolCtx) {
			const query = String(args.query ?? '').trim();
			if (query === '') return '要给个检索词。';
			// 隐私：默认只查当前说话人所在的会话，仅主人或 DSH 桌面端可跨会话查
			const session = sessionForTool(toolCtx, undefined);
			const requestedChannel = String(args.channel ?? '').trim();
			const canCrossChannel = session.channel === 'dsh'
				|| (session.channelId !== '' && gateway !== null && typeof gateway.isMasterChannel === 'function' && gateway.isMasterChannel(session.channelId));
			if (requestedChannel !== '' && requestedChannel !== session.channelId && !canCrossChannel) {
				return '只能在当前聊天里翻记录，不能翻别人的私聊。';
			}
			const channel = requestedChannel || session.channelId || '';
			if (channel === '' && !canCrossChannel) return '不知道现在是在哪个聊天里，没法翻聊天记录。';
			const res = chatArchive.search(query, { channel, limit: Math.min(20, Math.max(1, Number(args.limit) || 8)) });
			if (!res.ok) return `翻了聊天记录但失败了：${res.error ?? '原因不明'}。别据此断定没说过。`;
			if (res.rows.length === 0) return '聊天记录里没找到对得上的原话（也可能超出保留天数了）。';
			return formatChatSearchRows(res.rows);
```

</details>

#### 缺口

- 同名和跨渠道的真实身份映射、改正表现未测。
  **影响**：误归属可能被多轮重复引用。
  **进一步探讨**：本地用两名虚构人物对照事实更新和串人情况。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些消息会抵达代理，对外行为边界是什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

QQ 私聊可由显式名单、所有好友或主人条件决定是否回复，同时还判好友。拦住回复的分支仍可选择记忆。群里只回点名时跳过继续听与主动插话，限制的是该分支的回复选择。发送队列准备发送前先保存状态；如果发送结果可能已经对外出现，失败时停止自动重发并留判断空间。发送标记和真实对方可见性需分别验证，也应分别检查谁能触发和谁的消息会留存。

#### 证据与依据

**依据 1 · 源码核查**：[lib/gateway.js:611-625](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/gateway.js#L611-L625)

私聊同时判断好友与准入名单；未通过可走记忆。

<details>
<summary>查看原文（15行）</summary>

```text
		if (m.chatType === 'private') {
			const friend = m.subType === 'friend' || this.channel.isFriend(m.userId) || m.userId === this.masterQq();
			/**
			 * 私聊白名单（`qq.privateAllowList` / `qq.allFriends`）。
			 *
			 * 为什么要这个开关：群的准入靠 `groupAllowList` 管，私聊这一支原来只判「是不是好友」，
			 * 好友申请一通过就等于放进来一个能一直触发她的人，没有任何按人收口的地方。
			 * 语义跟群对齐：名单空 = 谁都不放行（主人永远放行），要放开所有好友得显式开 `qq.allFriends`
			 * （等价于旧的默认行为，升级的人照着打开即可）。被挡下的照存记忆，日志能看出被挡的是谁。
			 */
			const listed = cfg.allFriends === true || (cfg.privateAllowList ?? []).includes(String(m.userId)) || String(m.userId) === this.masterQq();
			decision = friend && listed ? 'reply' : 'memorize';
			if (!friend) reason = '不是好友';
			else if (!listed) reason = '不在私聊白名单';
		} else {
```

</details>

**依据 2 · 源码核查**：[lib/gateway.js:637-657](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/gateway.js#L637-L657)

点名模式约束接听与主动插话。

<details>
<summary>查看原文（21行）</summary>

```text
			const mentionOnly = cfg.mentionOnly === true;
			const gate = 该收这条({
				全听: false, 点名: m.mentioned || called,
				接听: mentionOnly ? null : this.follow.get(m.channelId) ?? null,
				条: mentionOnly ? 0 : cfg.followUpCount, 秒: cfg.followUpSeconds, 现在: Date.now()
			});
			if (!stale && !paused) {
				if (gate.接听 === null) this.follow.delete(m.channelId);
				else this.follow.set(m.channelId, gate.接听);
			}
			if (gate.收) {
				decision = 'reply';
				reason = m.mentioned ? '点名' : called ? '叫了她的名字' : '接着听';
				if (called) m.mentioned = true;
			} else {
				decision = 'ignore';
				if (!stale && !paused && !mentionOnly) {
					const score = this.interjectChance(m, person, cfg);
					if (score > 0 && this.random() < score) {
						this.interjects.get(m.channelId)?.push(Date.now());
						decision = 'reply';
```

</details>

**依据 3 · 源码核查**：[lib/outbox.js:217-247](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/outbox.js#L217-L247)

先持久记录发送中，再决定重试或放弃。

<details>
<summary>查看原文（31行）</summary>

```text
			if (now - row.created_at > this.windowMs()) {
				if (!markSafe('expired', row.attempts, row.next_at, row.last_error, row.id)) { blocked.add(row.channel_id); continue; }
				this.onGiveUp(item, '超过回复时限，不再重发');
				continue;
			}
			if (!force && row.next_at > now) { blocked.add(row.channel_id); continue; }
			if (this.channel.connected === false) { blocked.add(row.channel_id); continue; }
			// 先持久化发送中，重启后将其视为未知，不作自动重发。
			// 这一步写不进去就别发了：发了之后记不住「可能已发出」，重启就会重发刷屏。
			if (!markSafe('sending', row.attempts, row.next_at, '', row.id)) { blocked.add(row.channel_id); continue; }
			let id;
			try {
				// conv_id 一路带到驱动层：抖音重发前要用它校验「打开的还是那个会话」。
				id = await this.channel.send(row.channel_id, item.segs, row.conv_id ?? '');
			} catch (error) {
				const attempts = row.attempts + 1;
				const msg = String(error instanceof Error ? error.message : error);
				if (classifySendError(error) !== 'retry' || attempts >= BACKOFF_MS.length) {
					markSafe('gave_up', attempts, row.next_at, msg, row.id);
					this.onGiveUp(item, attempts >= BACKOFF_MS.length ? `重发 ${attempts} 次都没成功：${msg}` : `重发时${msg}，可能已经发出去了，不再重发`);
					continue;
				}
				markSafe('queued', attempts, now + BACKOFF_MS[attempts], msg, row.id);
				blocked.add(row.channel_id);
				continue;
			}
			// 消息已经真的发出去了。这里写失败只影响记账（重启后会被当成 unknown 请人核实），
			// 绝不能让异常冒出去 —— 那等于「发成功了一条，宿主却崩了」。
			markSafe('sent', row.attempts + 1, row.next_at, '', row.id);
			try { this.onSent(id, item); }
			catch (error) { this.log('warn', `[fish-soul] 重发成功通知失败：${error}`); }
```

</details>

#### 缺口

- 没有连外部平台验证实际可达与误触发。
  **影响**：难以判断接收、存留和展示是否符合参与者预期。
  **进一步探讨**：先用本地会话和受控的虚构消息验证。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 记忆、模型和本地资料如何治理？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

原文归档 schema 默认开启、默认保存 30 天，空会话清单表示符合写入条件的会话均可入档。写入保存文本、会话、发言标识与时间，SQLite 文件权限和清理有专门处理。归档仍需核查保留范围以及停用后本地文件的状态。记忆自动提取依赖选定模型；归档原文可被授权检索，配置中原文参与记忆复核是另一项开关，默认关闭。启动、模型可达性、账号权限与数据保留属于不同成本。

#### 证据与依据

**依据 1 · 源码核查**：[lib/config-schema.js:149-168](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/config-schema.js#L149-L168)

原文归档默认规则以及复核开关。

<details>
<summary>查看原文（20行）</summary>

```text
		// 聊天原文存档（本地 SQLite，0600 权限）。
		// ⚠️ 默认开：它是记忆体系的「原始记录层」—— 睡前整理（Dream）要靠它核对记忆有没有记错
		//    （原来默认关 + 要显式列会话 = 这一层一直是空的，Dream 只能拿结论校验结论）。
		// channels 留空 = **所有会话**都记；填了就只记这些。
		chatArchive: z.object({ enabled: z.boolean().default(true), channels: z.array(z.string()).default([]), days: z.number().default(30) }).default({}),
		memory: z.object({ // v0.8 聊完自动记：一段聊天空下来 idleMinutes 分钟（或攒够 maxLines 句）就整理一次
			autoExtract: z.boolean().default(true),
			weeklyAuto: z.boolean().default(false),
			idleMinutes: z.number().default(10),
			maxLines: z.number().default(40),
			// Dream 复核时要不要拿「聊天原文」当参照（默认关）。
			// 关着就只看她已经记下的结论 —— 结论本身错了她发现不了。
			// 开了要配合 chatArchive（原文存在那）。取不到原文就自动退回只看记忆。
			transcriptReview: z.boolean().default(false),
			transcriptMaxLines: z.number().default(40), // 一次最多给多少条原文（夹到 1~200）
			// #252 ①：只对主人这一个 owner 开原文对照（其余人继续只看记忆）。
			// 为什么要这个：默认值是全员生效还是只对主人生效，是两件完全不同的事 ——
			// 想「先在主人身上试一轮，看 dream.log 的 transcriptLines 是不是非零」时，
			// 只有这个开关能做到，不然一开就是所有人。默认 false ⇒ 与以前完全一致。
			transcriptMasterOnly: z.boolean().default(false)
```

</details>

**依据 2 · 源码核查**：[lib/chat-archive.js:8-16](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/chat-archive.js#L8-L16)

本地归档、会话过滤、保存权限与清除过期记录。

```text
export class ChatArchive {
 constructor({getConfig,log=()=>{}}){this.getConfig=getConfig;this.log=log;this.db=null;this.error='';this.failures=0;this.ftsChecked=false;}
 config(){const c=this.getConfig()?.chatArchive ?? {};return {enabled:c.enabled===true,channels:Array.isArray(c.channels)?c.channels.filter(x=>typeof x==='string'&&x.length>0):[],days:Math.max(1,Math.min(3650,Math.floor(Number(c.days)||30)))};}
 open(create=false){if(this.db)return this.db;const path=join(fishSoulDir(),'chat-archive.db');if(!create&&!existsSync(path))return null;mkdirSync(fishSoulDir(),{recursive:true,mode:0o700});if(!existsSync(path)){try {closeSync(openSync(path,'wx',0o600));}catch(e){if(e.code!=='EEXIST')throw e;}}chmodSync(path,0o600);const db=new DatabaseSync(path);db.exec('PRAGMA journal_mode=WAL; PRAGMA secure_delete=ON; PRAGMA busy_timeout=5000; CREATE TABLE IF NOT EXISTS chat_text(id INTEGER PRIMARY KEY, channel_id TEXT NOT NULL, who TEXT NOT NULL, self INTEGER NOT NULL, content TEXT NOT NULL, at INTEGER NOT NULL); CREATE INDEX IF NOT EXISTS chat_text_channel_at ON chat_text(channel_id,at DESC); CREATE INDEX IF NOT EXISTS chat_text_at ON chat_text(at);');ensureFts(db);this.db=db;return db;}
 add(channel,line){const cfg=this.config();if(!cfg.enabled)return;
 // channels 留空 = 全记（默认）；填了才按白名单过滤
 if(cfg.channels.length>0&&!cfg.channels.includes(channel))return;try {const text=String(line?.text??'').trim();if(!text)return;if(Buffer.byteLength(text,'utf8')>2*1024*1024)throw new Error('文本过长');const db=this.open(true);db.exec('BEGIN');try {const res=db.prepare('INSERT INTO chat_text(channel_id,who,self,content,at) VALUES(?,?,?,?,?)').run(channel,String(line.who??''),line.self===true?1:0,text,Date.now());indexRow(db,Number(res.lastInsertRowid),text);db.exec('COMMIT');}catch(e){try{db.exec('ROLLBACK');}catch{/* 回滚失败也无所谓：原异常 e 会继续抛，调用方看得到真正的失败原因 */}throw e;}this.error='';}catch {this.failures++;this.error='聊天存档写入失败';this.log('warn','[fish-soul] 聊天存档写入失败，聊天继续');}}
 prune(){try{const db=this.open();if(!db)return;const res=db.prepare('DELETE FROM chat_text WHERE at < ?').run(Date.now()-this.config().days*DAY);if(Number(res?.changes??0)>0)db.exec('PRAGMA wal_checkpoint(TRUNCATE)');}catch{this.error='聊天存档清理失败';}}
 state(){let count=0, stored=[];try{const db=this.open();count=Number(db?.prepare('SELECT COUNT(*) n FROM chat_text').get()?.n??0);stored=db?db.prepare('SELECT channel_id AS channel, COUNT(*) AS count FROM chat_text GROUP BY channel_id ORDER BY max(at) DESC LIMIT 100').all():[];}catch{this.error='聊天存档读取失败';}return {ok:true,...this.config(),count,stored,error:this.error,failures:this.failures};}
```

**依据 3 · 源码核查**：[lib/index.js:1174-1184](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/index.js#L1174-L1184)

自动提取把相关候选记忆和聊天关联到模型调用。

<details>
<summary>查看原文（11行）</summary>

```text
	// ── v0.8 聊完自动记：一段聊天空下来就整理（事实 / 她自己说过的话 / 小结 / 好感和情绪）──
	const digester = new ChatDigester({
		db, clock, journal, worker, log,
		callLlm: llmRouter.bound('extract'),
		getConfig: () => { const m = currentConfig.memory ?? {}; return { enabled: m.autoExtract, idleMinutes: m.idleMinutes, maxLines: m.maxLines }; },
		// 相关的 + 最近更新的（这样"不学吉他了"能找到旧的那条去替换）
		related: async (ownerId, text) => {
			const hit = (await recall({ db, embedder, clock, config: { topK: 12 }, characterId: 'feiyu', ownerId, query: text.slice(-1500), embeddingCfg: embeddingCfg() })).filter((m) => m.owner_id === ownerId);
			const seen = new Set(hit.map((m) => m.id));
			return [...hit, ...db.prepare(`SELECT * FROM memory WHERE character_id = 'feiyu' AND owner_id = ? AND status = 'active' AND valid_to IS NULL AND kind NOT IN ('episode', 'weekly')
				ORDER BY updated_at DESC LIMIT 10`).all(ownerId).filter((m) => !seen.has(m.id))];
```

</details>

#### 缺口

- 未实测升级保留规则、关闭后数据以及模型请求内容。
  **影响**：可能增加数据治理和模型费用。
  **进一步探讨**：用虚构资料确认归档、清理和模型调用边界。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样测试连续性而避免影响真实关系？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先对比普通 DSH 会话和本地角色会话，手动给两位虚构人物不同偏好，其中一人下轮明确更正。比较重述次数、正确归属、旧事实残留和原文检索的资料范围。会话模型、摘要提取、清理与人工确认都可能产生时间或资源成本。若归档范围不可接受、误归属频繁或退出后的资料状态说不清，应继续用普通会话与手工笔记。对外平台效果需独立验证，并获得参与者同意后再试。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1325-1341](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/index.js#L1325-L1341)

原文搜索规则可作为权限验证目标。

<details>
<summary>查看原文（17行）</summary>

```text
		async execute(args, toolCtx) {
			const query = String(args.query ?? '').trim();
			if (query === '') return '要给个检索词。';
			// 隐私：默认只查当前说话人所在的会话，仅主人或 DSH 桌面端可跨会话查
			const session = sessionForTool(toolCtx, undefined);
			const requestedChannel = String(args.channel ?? '').trim();
			const canCrossChannel = session.channel === 'dsh'
				|| (session.channelId !== '' && gateway !== null && typeof gateway.isMasterChannel === 'function' && gateway.isMasterChannel(session.channelId));
			if (requestedChannel !== '' && requestedChannel !== session.channelId && !canCrossChannel) {
				return '只能在当前聊天里翻记录，不能翻别人的私聊。';
			}
			const channel = requestedChannel || session.channelId || '';
			if (channel === '' && !canCrossChannel) return '不知道现在是在哪个聊天里，没法翻聊天记录。';
			const res = chatArchive.search(query, { channel, limit: Math.min(20, Math.max(1, Number(args.limit) || 8)) });
			if (!res.ok) return `翻了聊天记录但失败了：${res.error ?? '原因不明'}。别据此断定没说过。`;
			if (res.rows.length === 0) return '聊天记录里没找到对得上的原话（也可能超出保留天数了）。';
			return formatChatSearchRows(res.rows);
```

</details>

**依据 2 · 源码核查**：[lib/chat-archive.js:10-16](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/chat-archive.js#L10-L16)

归档范围和本地保留可作为退出核查目标。

```text
 config(){const c=this.getConfig()?.chatArchive ?? {};return {enabled:c.enabled===true,channels:Array.isArray(c.channels)?c.channels.filter(x=>typeof x==='string'&&x.length>0):[],days:Math.max(1,Math.min(3650,Math.floor(Number(c.days)||30)))};}
 open(create=false){if(this.db)return this.db;const path=join(fishSoulDir(),'chat-archive.db');if(!create&&!existsSync(path))return null;mkdirSync(fishSoulDir(),{recursive:true,mode:0o700});if(!existsSync(path)){try {closeSync(openSync(path,'wx',0o600));}catch(e){if(e.code!=='EEXIST')throw e;}}chmodSync(path,0o600);const db=new DatabaseSync(path);db.exec('PRAGMA journal_mode=WAL; PRAGMA secure_delete=ON; PRAGMA busy_timeout=5000; CREATE TABLE IF NOT EXISTS chat_text(id INTEGER PRIMARY KEY, channel_id TEXT NOT NULL, who TEXT NOT NULL, self INTEGER NOT NULL, content TEXT NOT NULL, at INTEGER NOT NULL); CREATE INDEX IF NOT EXISTS chat_text_channel_at ON chat_text(channel_id,at DESC); CREATE INDEX IF NOT EXISTS chat_text_at ON chat_text(at);');ensureFts(db);this.db=db;return db;}
 add(channel,line){const cfg=this.config();if(!cfg.enabled)return;
 // channels 留空 = 全记（默认）；填了才按白名单过滤
 if(cfg.channels.length>0&&!cfg.channels.includes(channel))return;try {const text=String(line?.text??'').trim();if(!text)return;if(Buffer.byteLength(text,'utf8')>2*1024*1024)throw new Error('文本过长');const db=this.open(true);db.exec('BEGIN');try {const res=db.prepare('INSERT INTO chat_text(channel_id,who,self,content,at) VALUES(?,?,?,?,?)').run(channel,String(line.who??''),line.self===true?1:0,text,Date.now());indexRow(db,Number(res.lastInsertRowid),text);db.exec('COMMIT');}catch(e){try{db.exec('ROLLBACK');}catch{/* 回滚失败也无所谓：原异常 e 会继续抛，调用方看得到真正的失败原因 */}throw e;}this.error='';}catch {this.failures++;this.error='聊天存档写入失败';this.log('warn','[fish-soul] 聊天存档写入失败，聊天继续');}}
 prune(){try{const db=this.open();if(!db)return;const res=db.prepare('DELETE FROM chat_text WHERE at < ?').run(Date.now()-this.config().days*DAY);if(Number(res?.changes??0)>0)db.exec('PRAGMA wal_checkpoint(TRUNCATE)');}catch{this.error='聊天存档清理失败';}}
 state(){let count=0, stored=[];try{const db=this.open();count=Number(db?.prepare('SELECT COUNT(*) n FROM chat_text').get()?.n??0);stored=db?db.prepare('SELECT channel_id AS channel, COUNT(*) AS count FROM chat_text GROUP BY channel_id ORDER BY max(at) DESC LIMIT 100').all():[];}catch{this.error='聊天存档读取失败';}return {ok:true,...this.config(),count,stored,error:this.error,failures:this.failures};}
```

**依据 3 · 源码核查**：[lib/index.js:1174-1186](https://github.com/Britneycode/dsh-fish-soul/blob/61bd468b60aa9422c9cca7dd6c1539180c1d48e6/lib/index.js#L1174-L1186)

人物更新的候选逻辑可作为纠错对照。

<details>
<summary>查看原文（13行）</summary>

```text
	// ── v0.8 聊完自动记：一段聊天空下来就整理（事实 / 她自己说过的话 / 小结 / 好感和情绪）──
	const digester = new ChatDigester({
		db, clock, journal, worker, log,
		callLlm: llmRouter.bound('extract'),
		getConfig: () => { const m = currentConfig.memory ?? {}; return { enabled: m.autoExtract, idleMinutes: m.idleMinutes, maxLines: m.maxLines }; },
		// 相关的 + 最近更新的（这样"不学吉他了"能找到旧的那条去替换）
		related: async (ownerId, text) => {
			const hit = (await recall({ db, embedder, clock, config: { topK: 12 }, characterId: 'feiyu', ownerId, query: text.slice(-1500), embeddingCfg: embeddingCfg() })).filter((m) => m.owner_id === ownerId);
			const seen = new Set(hit.map((m) => m.id));
			return [...hit, ...db.prepare(`SELECT * FROM memory WHERE character_id = 'feiyu' AND owner_id = ? AND status = 'active' AND valid_to IS NULL AND kind NOT IN ('episode', 'weekly')
				ORDER BY updated_at DESC LIMIT 10`).all(ownerId).filter((m) => !seen.has(m.id))];
		},
		findOwnerByName: ownerByName,
```

</details>

#### 缺口

- 没有人工对照或角色使用数据。
  **影响**：不清楚省去重述能否抵过纠错和运维。
  **进一步探讨**：先做仅含合成事实的本地双人物对照。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
