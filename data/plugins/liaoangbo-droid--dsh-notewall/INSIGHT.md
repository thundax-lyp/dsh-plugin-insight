# NoteWall 便签墙

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[322d346](https://github.com/liaoangbo-droid/dsh-notewall/tree/322d3460f902932da873750b4f68ef7107ea6852)

<!-- BEGIN META -->
[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liaoangbo-droid/dsh-notewall)
<!-- END META -->

> **功能**：在 DSH Web 中收集富文本便签，支持会话草稿与定时投递。

> **亮点**：把便签收集、阅读和会话选择放在 DSH 一处，定时入口由现有调度器执行。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：草稿、排程和完成呈现不同状态。若调度取消失败，便签卡片上的状态仍可能被清除。[Q02](#research-q02)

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
  - [Q01 · 便签墙怎样载入及保存笔记？](#detail-section-11)
  - [Q02 · 便签进入会话的操作会产生什么状态？](#detail-section-12)
  - [Q03 · 什么用法值得试，怎样退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在多个 DSH Web 会话间恢复待办的本地用户，可以在宿主界面收集和查阅便签。

先记在普通笔记，再打开目标会话手工查找和复制。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 便签墙 | 保存及回读待办 | 需加载 Web 客户端 |
| 会话草稿 | 把笔记带回当前工作 | 优先目标会话，存在回退 |
| 定时与取消 | 安排后续提醒 | 需宿主调度，以宿主回执为准 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 客户端与 webServer | 界面必需 | 连接面板与本地路径 | 只加载宿主时看不到便签界面 |
| 宿主调度服务 | 定时必需 | 创建和取消计划 | 不能执行排程 |
| 宿主 connection | 授权依赖 | 请求入口校验 | 需重新核实访问边界 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 用户核对 profile 和数据根 | 界面打开且可保存 |
| 投递 | 用户选中测试会话并检查草稿 | 目标匹配，定时回执另行核对 |
| 退出 | 用户先检查待执行计划，再备份 | 无遗留计划并回人工流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 空间与时间未测 | 确认挂载和数据位置 | 媒体写本机 |
| 持续使用 | 本地用量未知 | 整理备份并核对目标 | 多 profile 未验 |
| 失败恢复 | 未知 | 检查计划和卡片状态 | 缺跨系统事务 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 连续记录 | 槽位连接本地便签 | 节省时间未测 |
| 跨会话恢复 | 宿主草稿和定时接口 | 所有会话最终投递结果 |

> **思考**：草稿、排程和完成呈现不同状态。若调度取消失败，便签卡片上的状态仍可能被清除。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把便签收集、阅读和会话选择放在 DSH 一处，定时入口由现有调度器执行。[Q01](#research-q01) [Q02](#research-q02)

进程队列可避免同实例交错写同一主文件。便签和主机调度是两个独立状态源，恢复需核对实际计划。

<a id="detail-section-5"></a>

### 1.4 主要限制

草稿、排程和完成呈现不同状态。若调度取消失败，便签卡片上的状态仍可能被清除。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用本地 profile 的合成便签确认草稿和退路，再决定是否试用定时功能。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定提交的宿主和客户端挂载、落盘与调度调用。跨进程部署及真实宿主回执待验。

- 已检查：作者 README、包清单、源码路径 package.json、client/index.js、lib/index.js、lib/store.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：Web 插槽、Host 路由和文件存储，未实际加载宿主或执行笔记投递。
- 下一步：准备两个隔离会话，分别核对正常草稿、错误目标、排程与取消失败路径。

**分析版本**

- **仓库**：[liaoangbo-droid/dsh-notewall](https://github.com/liaoangbo-droid/dsh-notewall)
- **版本号**：0.3.0（[固定提交 322d346](https://github.com/liaoangbo-droid/dsh-notewall/tree/322d3460f902932da873750b4f68ef7107ea6852)）
- **版本日期**：2026-11-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将草稿和计划回执分开显示，并保持失败的取消标记，可能减少误判和重复操作。[Q03](#research-q03)

准备两个隔离会话，分别核对正常草稿、错误目标、排程与取消失败路径。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 19 | 16435 | 14143 | 1926 | — |
| .md | source | 3 | 292 | — | — | 2621 |
| .mjs | source | 1 | 124 | 78 | 36 | — |
| .mjs | test | 5 | 883 | 656 | 119 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liaoangbo-droid/dsh-notewall/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/liaoangbo-droid/dsh-notewall/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liaoangbo-droid/dsh-notewall/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：需要保留待续事项的 DSH Web 用户怎样用 NoteWall 把笔记接回原会话，并确认草稿、定时和取消的实际结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 便签墙怎样载入及保存笔记？

**研究主题**：场景与需求、依赖、兼容与流程、工程质量与复用

#### 完整回答

面向已经把 DSH Web 作为日常入口、任务中途常记下待办的用户，便签墙把记录放进当前宿主界面。包清单将宿主与浏览器模块分开导出，浏览器的默认导出由 DSH 加载，注册左侧主界面。Host 创建便签存储和模型工具；数据根可显式指定，否则取 DSH home 下的 sticky-wall。更新经进程内队列串行，事先写临时文件再改名，源码支持单次文件替换。部署时还应确认宿主 connection 请求校验已生效，路由在该服务缺失时继续注册。单机使用与经代理访问时的隔离条件应从实际部署核对。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:6-23](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/package.json#L6-L23)

包同时声明 Web 客户端和 Host。

<details>
<summary>查看原文（18行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots"
      ],
      "platform": "web"
    }
  },
```

</details>

**依据 2 · 源码核查**：[client/index.js:596-619](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/client/index.js#L596-L619)

注册主面板与侧栏界面。

<details>
<summary>查看原文（24行）</summary>

```text
      ctx.slots.register({ name: 'main', key: PANEL_ID }, StickyWallPage),
    ),
  );

  // 左侧栏入口：与「插件 / 自动化任务 / 上下文洞察」同一排。
  safeSlot('sidebar.panellist', () =>
    ctx.slots.inject('sidebar.panellist', () =>
      ctx.slots.register(
        { name: 'sidebar.panellist', id: PANEL_ID, order: PANEL_ORDER, label: () => t('wall.title') },
        StickyWallIcon,
      ),
    ),
  );

  // 会话头部草稿按钮：挂在会话标题栏右侧工具区，点开就是内核右栏里的草稿 tab。
  // 走 ctx.sidebarRight.openTab 而不是自绘浮层 —— 只有真占进右栏，正文才会被推挤让位。
  // openTab/服务不可用时抛错，按钮组件自己 catch 掉并退回自绘抽屉。
  // 草稿按钮与墙面板同 bundle，用模块级桥接把投递能力送过去。
  bindDeliver(actions);

  safeSlot('header.quick-draft', () =>
    ctx.slots.inject('conversation.session.header.utilities', () =>
      ctx.slots.register(
        {
```

</details>

**依据 3 · 源码核查**：[lib/index.js:837-849](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L837-L849)

数据根和 store 接线。

<details>
<summary>查看原文（13行）</summary>

```text
export function apply(ctx, config) {
  traceBoot({ type: 'plugin-apply' });
  const cfg = config && typeof config === 'object' ? config : {};
  const root = typeof cfg.dataDir === 'string' && cfg.dataDir
    ? cfg.dataDir
    : resolveDataRoot();
  const store = createStore({ root });

  // Surface the data directory once so operators can back it up.
  try {
    process.stderr.write(`[dsh-notewall] data root: ${root}\n`);
  } catch {
    // ignore
```

</details>

**依据 4 · 源码核查**：[lib/index.js:874-909](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L874-L909)

工具、调度及 webServer 注册，动态查找 connection。

<details>
<summary>查看原文（36行）</summary>

```text
  for (const tool of createTools(store)) {
    ctx.effect(() => ctx.tools.register(tool), `sticky-wall.tool.${tool.name}`);
  }

  // 定时投递所需的内核服务。它属于「可选增强」：minimal 一类的 profile 不挂
  // dsh-schedule，此时只降级「定时发送」这一条路径，便签墙其余功能照常。
  let scheduler = null;
  ctx.inject(['schedule'], (scheduleCtx) => {
    scheduler = scheduleCtx.schedule ?? null;
    scheduleCtx.effect(() => () => {
      scheduler = null;
    }, 'sticky-wall.schedule-detach');
  });

  // Non-Web surfaces (tui/headless) keep loading: routes are additive.
  ctx.inject(['webServer'], (webCtx) => {
    const handler = createHandler(store, {
      allowLocalOnly: cfg.localOnly !== false,
      getScheduler: () => scheduler,
      ctx,
      // 信任栅栏服务。用 get 惰性取而不是写进 ctx.inject 依赖：connection 是宿主
      // 核心服务，正常情况下一定在；万一某个裁剪过的组合没有它，我们退化成
      // 「不设栅栏」的旧行为，而不是因为依赖缺失连路由都不注册（那样插件会整个消失）。
      getConnection: () => {
        try {
          return webCtx.get('connection') ?? null;
        } catch {
          return null;
        }
      },
    });
    webCtx.effect(
      () => webCtx.webServer.register({ kind: 'prefix', path: API_PREFIX, handler }),
      'sticky-wall.routes',
    );
  });
```

</details>

**依据 5 · 源码核查**：[lib/store.js:349-370](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/store.js#L349-L370)

同目录临时文件替换及进程内任务串行。

<details>
<summary>查看原文（22行）</summary>

```text
  /** Atomic commit: write a sibling temp file, then rename over the target. */
  async function commit(current) {
    current.rev += 1;
    current.updatedAt = Date.now();
    await mkdir(dirname(dataFile), { recursive: true });
    const tmp = join(dataDir, `.data.${process.pid}.${randomUUID()}.tmp`);
    await writeFile(tmp, JSON.stringify(current, null, 2), 'utf8');
    await rename(tmp, dataFile);
    doc = current;
    return current;
  }

  /** Serialized read-modify-write. The mutator returns whether it changed anything. */
  function mutate(mutator) {
    return serialize(async () => {
      const current = await readDoc();
      const outcome = await mutator(current);
      if (outcome === false) return current;
      return commit(current);
    });
  }

```

</details>

#### 缺口

- 没有跨进程写入同一目录和代理部署的验证
  **影响**：无法确认并发与访问范围安全
  **进一步探讨**：在既定本地 profile 对比重启前后便签保存，使用隔离环境核验请求授权

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 便签进入会话的操作会产生什么状态？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

手工笔记需要复制、返回正确会话和粘贴。这个插件能从便签选择目标会话，宿主优先找该会话的写草稿服务。定位失败可回退到当前会话并返回提醒；再缺草稿能力时可能创建短延时调度任务。草稿、排程成功和模型已经收到内容是不同结果。明确的定时提交先校验未来时间、目标和文本，调用宿主调度创建，再把调度标识回写便签。两步之间没有跨服务事务。取消接口即使宿主删除失败也能清空便签侧状态，客户端应独立确认调度器回执。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:404-450](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L404-L450)

定时请求校验、创建及便签回写顺序。

<details>
<summary>查看原文（47行）</summary>

```text
        const at = Number(body.at);
        const prompt = String(body.prompt ?? '');
        if (!noteId || !sessionId) {
          sendJson(res, 400, { ok: false, error: '需要 noteId 与 sessionId', code: 'missingTarget' });
          return;
        }
        if (!Number.isFinite(at) || at <= Date.now()) {
          sendJson(res, 400, { ok: false, error: 'at 必须是未来的时间戳', code: 'pastTime' });
          return;
        }
        if (prompt.trim() === '') {
          sendJson(res, 400, { ok: false, error: '缺少投递内容 prompt', code: 'missingPrompt' });
          return;
        }
        const scheduler = typeof options.getScheduler === 'function' ? options.getScheduler() : null;
        if (!scheduler || typeof scheduler.create !== 'function') {
          sendJson(res, 503, {
            ok: false,
            error: '当前 profile 没有加载 dsh-schedule，无法定时投递（立即发送仍然可用）',
            code: 'schedulerUnavailable',
          });
          return;
        }
        const title = String(body.title ?? '便签提醒').slice(0, 120) || '便签提醒';
        // 内核 0.2.2 起 create 的签名是 create(request, actorSessionId, signal)：
        //   request = { title, prompt, timing, target }
        //   timing 必须**恰好**是 { kind, <该 kind 对应的 selector> } —— 多一个键都会抛
        //   「timing must contain exactly kind and its matching selector.」
        // 老写法 create(sessionId, {title, prompt, at}) 在 0.2.2 上必然报错：
        // 第一个参数被当成 request，request.timing 为 undefined。
        const record = await scheduler.create({
          title,
          prompt,
          timing: { kind: 'at', at: new Date(Math.round(at)).toISOString() },
          target: { kind: 'session', sessionId },
        });
        await store.updateNote(noteId, {
          delivery: {
            sessionId,
            sessionTitle: String(body.sessionTitle ?? ''),
            at: Math.round(at),
            scheduleId: String(record?.id ?? ''),
          },
        });
        sendJson(res, 200, {
          ok: true,
          scheduleId: record?.id ?? null,
```

</details>

**依据 2 · 源码核查**：[lib/index.js:488-520](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L488-L520)

优先尝试指定会话的宿主草稿接口。

<details>
<summary>查看原文（33行）</summary>

```text
        const sessionsSvc = svc('sessions');
        const conversationSvc = svc('conversation');

        // 候选 1：sessions.scope(id) → conversation.input.for(actx).setDraft
        try {
          const actx = sessionsSvc?.scope?.(sessionId);
          if (!actx) {
            attempts.push('sessions.scope() 无返回');
          } else {
            const input = conversationSvc?.input?.for?.(actx);
            if (input && typeof input.setDraft === 'function') {
              await input.setDraft(text);
              sendJson(res, 200, { ok: true, via: 'sessions.scope + conversation.input.setDraft' });
              return;
            }
            attempts.push('conversation.input.for(actx).setDraft 不可用');
            attempts.push(conversationSvc
              ? 'conversation keys=' + safeKeys(conversationSvc)
              : 'ctx.get(conversation) 为空');
          }
        } catch (error) {
          attempts.push('候选1 抛错:' + (error?.message ?? String(error)));
        }

        // 候选 2：actx 自己带 conversation
        try {
          const actx = sessionsSvc?.scope?.(sessionId);
          const inner = actx?.get?.('conversation');
          const input2 = inner?.input?.for?.(actx);
          if (input2 && typeof input2.setDraft === 'function') {
            await input2.setDraft(text);
            sendJson(res, 200, { ok: true, via: 'actx.conversation.input.setDraft' });
            return;
```

</details>

**依据 3 · 源码核查**：[lib/index.js:527-552](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L527-L552)

对当前会话或短时调度的回退。

<details>
<summary>查看原文（26行）</summary>

```text
        // 候选 3：不指定会话，直接写当前会话 draft（最后兜底）
        try {
          const input3 = conversationSvc?.input;
          if (input3 && typeof input3.setDraft === 'function') {
            await input3.setDraft(text);
            sendJson(res, 200, { ok: true, via: 'conversation.input.setDraft（当前会话）', warning: '未能定位目标会话，已写入当前会话' });
            return;
          }
          attempts.push('conversation.input.setDraft 不存在');
        } catch (error) {
          attempts.push('候选3 抛错:' + (error?.message ?? String(error)));
        }

        // host 侧没有 draft 写入能力（conversation 是前端 UI 状态，宿主无此服务），
        // 退而求其次：用内核调度通道做一次「5 秒后投递」，把内容真正送到目标会话。
        const scheduler = typeof options.getScheduler === 'function' ? options.getScheduler() : null;
        if (scheduler && typeof scheduler.create === 'function') {
          try {
            // 尽量短：给调度器留 1.5s 余量，避免创建瞬间就过期
            const at = new Date(Date.now() + 1500);
            await scheduler.create({
              title: '便签投递',
              prompt: text,
              timing: { kind: 'at', at: at.toISOString() },
              target: { kind: 'session', sessionId },
            });
```

</details>

**依据 4 · 源码核查**：[lib/index.js:605-637](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L605-L637)

取消读取便签记录，分开返回调用成功和调度删除结果。

<details>
<summary>查看原文（33行）</summary>

```text
        const note = (await store.snapshot()).notes.find((item) => item.id === noteId) ?? null;
        const scheduleId = note?.delivery?.scheduleId ?? '';
        const cancelSessionId = note?.delivery?.sessionId ?? '';
        const scheduler = typeof options.getScheduler === 'function' ? options.getScheduler() : null;
        let removed = false;
        if (scheduleId && scheduler) {
          for (const verb of ['delete', 'remove', 'cancel']) {
            if (typeof scheduler[verb] === 'function') {
              try {
                // 内核签名是 delete(request, signal)，request 必须是 { id, sessionId }。
                // 传字符串时 request.id 为 undefined，内核**不抛错**而是返回
                // { deleted: false, code: 'schedule_not_found' } —— 所以必须看返回值，
                // 不能只看有没有抛异常（上一版就是这么假报成功的）。
                const result = await scheduler[verb]({ id: scheduleId, sessionId: cancelSessionId });
                removed = Boolean(
                  result && (result.deleted === true || result.removed === true || result.ok === true),
                );
                if (!removed && result?.code) {
                  process.stderr.write(
                    `[dsh-notewall] cancel returned ${result.code} for ${scheduleId}\n`,
                  );
                }
              } catch (error) {
                process.stderr.write(
                  `[dsh-notewall] cancel threw: ${String(error?.message ?? error)}\n`,
                );
              }
              break;
            }
          }
        }
        await store.updateNote(noteId, { delivery: null });
        sendJson(res, 200, { ok: true, removed, rev: await store.rev() });
```

</details>

#### 缺口

- 缺同版本客户端及调度器的完整操作轨迹
  **影响**：不能以便签卡片判断准时执行或撤销
  **进一步探讨**：使用宿主调度记录与目标会话的实际消息核对成功、重试、取消的不一致行为

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么用法值得试，怎样退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

个人本地 profile 可把产品当待办收集入口。先验证卡片刷新及目标会话的草稿，敏感内容和定时发送需要额外核对数据目录、访问服务和调度状态。首次成本包括装载两个入口和选择数据目录，持续成本包括确认目标、整理媒体和备份。计划已创建后便签回写失败时，重新操作前应到宿主检查计划，避免重复安排。退出时先处理剩余计划、备份本机文件，再改用普通笔记手动复制。可验证一个改进方案是把草稿和调度分别显示为不同结果，并在取消时等待宿主确认才清空标记。若与现版相比不能减少演练中的重复投递和误取消判断，就没有必要引入额外状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:134-138](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L134-L138)

默认数据目录。

```text
export function resolveDataRoot({ env = process.env, home = homedir() } = {}) {
  if (env.STICKY_WALL_HOME) return env.STICKY_WALL_HOME;
  const dshHome = env.DSH_HOME || join(home, '.dsh');
  return join(dshHome, 'sticky-wall');
}
```

**依据 2 · 源码核查**：[lib/index.js:553-581](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L553-L581)

调度已提交后局部写回失败仍可返回成功。

<details>
<summary>查看原文（29行）</summary>

```text
            // 投递已排进内核：把状态写回便签，卡片变灰并显示实际发送时间。
            // 立即发送的 at 就是「此时此刻 + 1.5s」，所以这里直接记预期送达时间。
            if (insertNoteId) {
              try {
                await store.updateNote(insertNoteId, {
                  delivery: {
                    sessionId,
                    sessionTitle: String(body.sessionTitle ?? ''),
                    at: Math.round(at.getTime()),
                    scheduleId: '',
                  },
                });
              } catch (writeError) {
                // 回写失败不能让「已经发出去」变成 500，只记一笔。
                try {
                  process.stderr.write(
                    `[dsh-notewall] delivery write-back failed: ${String(writeError?.message ?? writeError)}\n`,
                  );
                } catch {
                  /* stderr closed */
                }
              }
            }
            sendJson(res, 200, {
              ok: true,
              via: 'scheduled',
              fallback: true,
              deliveredAt: Math.round(at.getTime()),
              hint: '宿主不提供输入框直写，已改为约 2 秒后投递到该会话',
```

</details>

**依据 3 · 源码核查**：[lib/index.js:618-637](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L618-L637)

删除回执和状态清除可以不同步。

<details>
<summary>查看原文（20行）</summary>

```text
                const result = await scheduler[verb]({ id: scheduleId, sessionId: cancelSessionId });
                removed = Boolean(
                  result && (result.deleted === true || result.removed === true || result.ok === true),
                );
                if (!removed && result?.code) {
                  process.stderr.write(
                    `[dsh-notewall] cancel returned ${result.code} for ${scheduleId}\n`,
                  );
                }
              } catch (error) {
                process.stderr.write(
                  `[dsh-notewall] cancel threw: ${String(error?.message ?? error)}\n`,
                );
              }
              break;
            }
          }
        }
        await store.updateNote(noteId, { delivery: null });
        sendJson(res, 200, { ok: true, removed, rev: await store.rev() });
```

</details>

**依据 4 · 源码核查**：[lib/index.js:878-907](https://github.com/liaoangbo-droid/dsh-notewall/blob/322d3460f902932da873750b4f68ef7107ea6852/lib/index.js#L878-L907)

可选调度与 Web 依赖。

<details>
<summary>查看原文（30行）</summary>

```text
  // 定时投递所需的内核服务。它属于「可选增强」：minimal 一类的 profile 不挂
  // dsh-schedule，此时只降级「定时发送」这一条路径，便签墙其余功能照常。
  let scheduler = null;
  ctx.inject(['schedule'], (scheduleCtx) => {
    scheduler = scheduleCtx.schedule ?? null;
    scheduleCtx.effect(() => () => {
      scheduler = null;
    }, 'sticky-wall.schedule-detach');
  });

  // Non-Web surfaces (tui/headless) keep loading: routes are additive.
  ctx.inject(['webServer'], (webCtx) => {
    const handler = createHandler(store, {
      allowLocalOnly: cfg.localOnly !== false,
      getScheduler: () => scheduler,
      ctx,
      // 信任栅栏服务。用 get 惰性取而不是写进 ctx.inject 依赖：connection 是宿主
      // 核心服务，正常情况下一定在；万一某个裁剪过的组合没有它，我们退化成
      // 「不设栅栏」的旧行为，而不是因为依赖缺失连路由都不注册（那样插件会整个消失）。
      getConnection: () => {
        try {
          return webCtx.get('connection') ?? null;
        } catch {
          return null;
        }
      },
    });
    webCtx.effect(
      () => webCtx.webServer.register({ kind: 'prefix', path: API_PREFIX, handler }),
      'sticky-wall.routes',
```

</details>

#### 缺口

- 缺实际接入工时和故障恢复时间
  **影响**：无法计算单条笔记的净节省
  **进一步探讨**：对照手工笔记和插件路线，记录步骤及选择错误和恢复耗时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
