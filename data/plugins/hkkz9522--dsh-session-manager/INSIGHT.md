# dsh-session-manager

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a38272a](https://github.com/hkkz9522/dsh-session-manager/tree/a38272a009658e97bbc020ddd7b88a6e5bb50217)

<!-- BEGIN META -->
[![GitHub ★ 147](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=147&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hkkz9522/dsh-session-manager) [![npm 30d 19,540](https://img.shields.io/static/v1?label=npm+30d&message=19%2C540&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-manager) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-manager)
<!-- END META -->

> **功能**：管理 DSH 会话及工作区，支持会话迁移、标注、归档恢复与批量整理。

> **亮点**：迁移保留会话身份、历史和可见归属，冷会话会保留原格式，新版还为删除和启动缓存修复补齐边界。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：移动会在无法安全判断工作树关联时停止。删除还要排空持久 writer，缓存清理失败能留下独立告警。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 迁移会话相比新建会话保留了什么，何时会拒绝？](#detail-section-11)
  - [Q02 · 删除预览缺数据时会怎样，批量删除靠什么约束？](#detail-section-12)
  - [Q03 · 缓存补折叠怎样判断落后，哪些部署条件会让修复停下？](#detail-section-13)
  - [Q04 · 使用者怎样把试用范围控制在可恢复的操作？](#detail-section-14)
  - [Q05 · 迁移前做结构化差异预览能否减少误迁移？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要重组工作区、归档项目或延用既有长会话的人，可在同一入口找到会话并整理历史。[Q01](#research-q01)

直接用宿主打开旧会话、归档，或在新工作区创建会话后人工重述背景。不搬运已有事件流时，人工流程避免改写原工件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 会话迁移 | 保留上下文并更新归属 | 宿主持久服务、有效目标和安全锁条件 |
| 批量整理 | 更新标签与归档 | 保留各项结果 |
| 删除预览 | 检查目标与子会话范围 | 一次性短时确认 |
| 启动修复 | 尝试更新过期投影缓存 | 受预算、大小和状态信号限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Web 插槽 | 使用 UI 必需 | 打开管理器 | 入口或显示不可用 |
| sessionPersistence 及 locate | 跨工作区移动必需 | 定位源和目的工件 | 移动拒绝 |
| workspaceRegistry | 写归属必需 | 确认目标工作区 | 无法归类或恢复归属 |
| 日志／缓存状态服务 | 启动修复需要 | 比较日志进度和缓存 | 触发回退或跳过 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户进入会话管理并确认工作区 | 目标 ID 和来源会话对应 |
| 2 | 先备份，再迁移冷会话 | 源／目标状态及下一步 cwd 符合预期 |
| 3 | 重开检查事件历史与后续使用 | 失败时停下，查看回滚或部分响应 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 金额未知 | 选验证版本，备份测试会话 | 依赖持久化服务版本 |
| 持续 | 缓存预算和磁盘成本未知 | 核对状态及目标路径 | 较大工件可能跳过 |
| 失败恢复 | 金额与停机成本未知 | 检查原工件、备份、归属与消息 | 需结合真实状态 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 保留旧上下文 | 迁移保留编号和事件工件 | 活跃 writer 与重开是否正常 |
| 限制删除 | 确认范围约束，部分结果可见 | 不同宿主复现场景效果 |
| 回填缓存 | 按序列和启发式重新折叠 | 大目录性能和覆盖 |

> **思考**：移动会在无法安全判断工作树关联时停止。删除还要排空持久 writer，缓存清理失败能留下独立告警。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：迁移保留会话身份、历史和可见归属，冷会话会保留原格式，新版还为删除和启动缓存修复补齐边界。[Q01](#research-q01) [Q02](#research-q02)

迁移优先宿主持久化定位，冷态保留工件代数。删除预览约束确认内容，启动缓存修复对普遍健康项走轻量路径。三个流程具有不同的事务与失败边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

移动会在无法安全判断工作树关联时停止。删除还要排空持久 writer，缓存清理失败能留下独立告警。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先保全无关键数据的冷会话做迁移，核对历史与 cwd。跳过重要活跃会话和批量删除，遇到回滚提示时用备份与宿主状态定位。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持持久移动、预览确认及启动修复。未运行宿主，活跃迁移和失败恢复效果待核。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、CHANGELOG.md、lib/index.js、lib/compat/worktree-safety.js、lib/compat/session-lifecycle.js、lib/compat/projection-cache-delete.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：已读 GitHub 两版本实际 compare 并以固定新提交核查移动、删除生命周期和投影缓存回退。未运行宿主或扩大到视觉回归。
- 下一步：隔离备份数据，先验冷会话，再用活跃 writer、跨进程锁、正常与陈旧缓存及部分回滚检验。

**分析版本**

- **仓库**：[hkkz9522/dsh-session-manager](https://github.com/hkkz9522/dsh-session-manager)
- **版本号**：0.7.13（[固定提交 a38272a](https://github.com/hkkz9522/dsh-session-manager/tree/a38272a009658e97bbc020ddd7b88a6e5bb50217)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

迁移前的差异预览可能帮助用户发现路径风险，可通过同组会话作可推翻的对照。[Q05](#research-q05)

隔离备份数据，先验冷会话，再用活跃 writer、跨进程锁、正常与陈旧缓存及部分回滚检验。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 934 | — | — | 14454 |
| .js | source | 13 | 14459 | 12743 | 1236 | — |
| .mjs | source | 4 | 273 | 207 | 46 | — |
| .mjs | test | 55 | 19592 | 15574 | 1669 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/hkkz9522/dsh-session-manager/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在工作区重组时，用户如何保留会话上下文，并确认迁移、批量删除以及启动修复各自的完成和退出边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 迁移会话相比新建会话保留了什么，何时会拒绝？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要把既有研究或长项目移入另一个工作区的人可以保留会话 ID 和历史数据，不需要复述上下文重新开始。移动首先找持久化后端和目标工作区，找不到成员会拒绝；旧布局的孤立工件还会走磁盘回退。发布时验证原工件头 ID，改写 cwd，冷会话沿用原工件生成版本，活跃会话需按当前 writer 绑定发布。工作树检查或可疑 sidecar/锁会阻止继续。回滚尝试恢复 workspace registry 和原工件，回滚本身完成不了会报告源、备份与目标位置。测试意义是会话能重开、历史存在、下一步 cwd 正确；此前的相对文件引用不因此移植，插件也不移动工作区里的源码文件。 新增兼容模块先核原日志里的 worktree 与 cwd 事件；宿主有 worktrees 服务且未识别关联时，尝试从实时会话或只读 query 获得宿主投影。缺投影同时遇到打包物理事件时，无法凭原文件判定，拒绝移动；没有事件关联时再核对当前 cwd 的 Git 目录类型。检查在实际改写前调用，异常退出保留源会话。这个判断并未依赖插件新建或修改 worktree。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:19-32](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/README.md#L19-L32)

作者描述会话迁移和管理。

<details>
<summary>查看原文（14行）</summary>

```text
### 1.1 Session lifecycle management

- **Delete** is irreversible and always asks for confirmation. Deleting a parent session also deletes its descendant subagent sessions. You can delete saved sessions, including imported conversations, without opening them first.
- Deletion cancels Agent work and waits for idle completion and pending session writes, while the host owns Agent scope teardown. A failure or timeout stops further deletion and reports any partial completion.
- **Projection cache cleanup**: session deletion also removes its checkpoint and retained legacy cache entry, including cascaded subagents and batch deletion. Delayed writes from the deleted lifecycle are blocked. Cleanup failures are reported as warnings; they do not undo session deletion. The configured DSH home may be a junction or symbolic link; links inside cache paths remain restricted.
- **Archive / Unarchive** moves a session in and out of the active list while retaining its conversation history. Associated Git worktrees may be cleaned up according to DSH's settings.
- **Move to workspace** keeps history, title, archive state and derived-session relationships intact, rewrites the session's `cwd` to the target workspace, synchronizes the runtime `workingDirectory` projection for active agents, and updates the live writer's header in place so any pending tool calls keep landing on the new path. When the session's `cwd` already equals the target workspace path but its membership was never recorded, only the missing membership is repaired: no `cwd` rewrite, no artifact rewrite or move, and no session restart.
- **Migrate Agent preset** rewrites the latest `agent-preset/selected` event (or the session header if no such event exists) so a session whose preset was renamed or removed can resume. Message history is never altered.
- The preset dialog opens with its choices ready. The action button indicates preparation; click it again to cancel. Preparation failures appear in the panel and can be retried.
- Presets can be switched only while the session is idle. Stop the task or wait for the current turn to finish before switching; no change is queued for a later turn.
- **Git Worktree**: cross-workspace moves are refused when a session has a recorded Worktree association or uses a Git indirection directory. Archiving follows DSH's Worktree cleanup settings. Deleting a session does not remove project directories, Git worktrees, or branches. [DSH worktree archive guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/upgrade-guide/v0.2.2-rc.1/archive-worktrees/guide.md)

Single and batch moves use a workspace tree. Preset migration uses a dropdown list.

```

</details>

**依据 2 · 源码核查**：[lib/index.js:1226-1264](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L1226-L1264)

宿主持久服务与查询回退。

<details>
<summary>查看原文（39行）</summary>

```text
    const moveSession = async (sessionId, targetWorkspaceId) => {
      assertSessionId(sessionId);
      const registry = ctx.workspaceRegistry;
      const persistence = adapter.persistence;
      const dshHomePath = adapter.homePath;
      if (persistence === void 0) throw new Error(hostMessage("sessionPersistence 服务不可用"));
      if (typeof persistence.locate !== "function") {
        throw new Error(hostMessage("当前持久化后端无法定位会话工件，无法跨工作区移动"));
      }

      const target = registry.list().find((entity) => entity.id === targetWorkspaceId);
      if (target === void 0) {
        const error = new Error(`${hostMessage("目标工作区不存在: ")}${targetWorkspaceId}`);
        error.code = "workspace-not-found";
        throw error;
      }
      const targetPath = target.path;

      // Fast path: the common case -- the session is already in the
      // persistence index -- costs one .list() + .find(). The previous
      // code called listSessionHeaders() unconditionally, which (before
      // the issue #6 fix) re-read every file in the session library even
      // when the index already had the answer. We still fall through to
      // the disk fallback for raw-id orphans persistence.list() cannot
      // surface (older DSH builds wrote plain-id directories that the
      // index may not know about).
      let storedHeader;
      if (persistence !== void 0 && typeof persistence.list === "function") {
        try {
          const headers = (await persistence.list()).map(normalizeSessionHeader);
          storedHeader = headers.find((header) =>
            header !== void 0 && typeof header.id === "string" && header.id === sessionId
          );
        } catch { /* fall through to disk fallback below */ }
      }
      if (storedHeader === void 0) {
        const storedHeaders = await listSessionHeaders(persistence, dshHomePath);
        storedHeader = storedHeaders.find((header) => header !== void 0 && header.id === sessionId);
      }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1321-1353](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L1321-L1353)

会话头、格式版本、工作树/附属文件核查。

<details>
<summary>查看原文（33行）</summary>

```text
      const moveArtifact = async (raw, sourceLock) => {
        await assertWorktreeMoveSafe(ctx, sessionId, raw.meta, raw.content);
        const newlineAt = raw.content.indexOf("\n");
        if (newlineAt === -1) throw new Error(hostMessage("会话工件缺少头行，数据可能损坏"));
        const rest = raw.content.slice(newlineAt + 1);
        let oldHeader;
        try { oldHeader = JSON.parse(raw.content.slice(0, newlineAt)); }
        catch (error) { throw new Error(`${hostMessage("会话工件头行无法解析: ")}${String(error)}`); }
        if (oldHeader.id !== sessionId) throw new Error(hostMessage("会话工件头行 id 与请求不符，拒绝移动"));

        // Keep the stored generation in sync with the filename selected by
        // persistence.locate(). Rewriting a v2 header to v0 while locating it
        // through the same v2 backend creates a v2 filename with v0 content,
        // which makes DSH reject the session on the next startup.
        const newHeader = { ...oldHeader, cwd: targetPath };
        const oldPath = raw.path ?? persistence.locate(raw.meta)?.path;
        const newLocation = persistence.locate(newHeader);
        if (typeof oldPath !== "string" || newLocation === void 0) {
          throw new Error(hostMessage("持久化后端无法定位会话工件路径"));
        }
        // For live sessions, the active writer targets the latest generation returned by persistence.locate().
        // For cold sessions, preserve the source artifact's filename and generation to avoid producing an
        // artifact claiming a newer format version without its event contents being migrated. (Issue #32)
        const targetFilename = liveSession !== void 0 ? basename(newLocation.path) : (raw.filename ?? basename(oldPath));
        const targetDir = dirname(newLocation.path);
        const newPath = join(targetDir, targetFilename);
        const expectedVersion = parseSessionGenerationFromFilename(targetFilename);
        if (typeof expectedVersion === "number") newHeader.version = expectedVersion;
        const root = typeof dshHomePath === "function" ? dshHomePath("sessions") : undefined;
        await assertSessionDirectory(root, dirname(oldPath), sessionId);
        const siblings = (await readdir(dirname(oldPath), { withFileTypes: true }))
          .filter(entry => entry.name !== basename(oldPath) && !(sourceLock && entry.name === "session.lock" && entry.isFile()))
          .map(entry => entry.name);
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1480-1526](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L1480-L1526)

补偿、writer 更新反馈及文件类型/锁检查。

<details>
<summary>查看原文（47行）</summary>

```text
              const entity = registry.list().find(candidate => candidate.id === id);
              if (!entity) throw new Error(hostMessage("无法恢复工作区归属：") + id);
              await entity.attachSession(sessionId);
            }
          }));
          if (rollbackErrors.length) {
            throw new AggregateError([error, ...rollbackErrors], hostMessage("移动失败且回滚不完整，请检查源文件 ") + oldPath
              + hostMessage("、备份 ") + oldHidden + hostMessage(" 与目标 ") + newPath + "：" + rollbackErrors.map(safeErrorMessage).join("；"));
          }
          throw error;
        }

        // rebindLiveWriter() above retargeted the existing writer before
        // cleanup, so subsequent routed events use the target cwd without
        // replacing the handle retained by the live agent.
        try { await rm(oldHidden, { force: true }); } catch { /* best-effort */ }
        try {
          await assertSessionDirectory(root, dirname(oldPath), sessionId);
          if (!sourceLock) await rmdir(dirname(oldPath));
        } catch (error) { ctx.logger.warn(`session-manager: old directory retained: ${String(error)}`); }

        movedArtifact = { header: newHeader, rest: bodyRehome.rest, workingDirectory: bodyRehome.status };

        return {
          ok: true,
          sessionId,
          moved: true,
          fromWorkspaceIds: detachedFrom,
          toWorkspaceId: target.id,
          toWorkspaceTitle: target.title || target.id,
          artifactFrom: oldPath,
          artifactTo: newPath,
          wasLive: liveSession !== void 0 || liveAgent !== void 0
        };
      };
      const result = await serialize(async () => {
        const source = await readSessionArtifact(sessionId, undefined, { storedHeader, headerOnly: true });
        if (!source) throw new Error(hostMessage("读取会话工件失败：未找到会话文件"));
        const dir = dirname(source.path);
        const lockPath = join(dir, "session.lock");
        const lock = await lstat(lockPath, { bigint: true }).catch(error => {
          if (error.code !== "ENOENT") throw error;
          return undefined;
        });
        if (lock && !lock.isFile()) throw new Error(hostMessage("源会话目录含额外文件：session.lock 必须是普通文件"));
        if (lock && lock.size !== 0n) throw new Error(hostMessage("源 session.lock 含有未知数据，已停止移动"));
        if (liveSession && process.platform !== "win32" && (lock || typeof persistence.acquireLease === "function")) {
```

</details>

**依据 5 · 源码核查**：[lib/compat/worktree-safety.js:11-38](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/compat/worktree-safety.js#L11-L38)

原日志与宿主投影分支，缺证据时停止。

<details>
<summary>查看原文（28行）</summary>

```text
export async function assertWorktreeMoveSafe(ctx, id, header, content) {
  let cwd = header.cwd;
  let linked = false;
  let packed = false;
  for (const line of content.split("\n").slice(1)) {
    if (!line) continue;
    let event;
    try { event = JSON.parse(line); } catch { continue; } // mutator validates the log separately
    if (event?.type === "plugin:worktree/created") linked = true;
    if (event?.type === "working-directory/change" && typeof event.data?.cwd === "string") cwd = event.data.cwd;
    if (!Number.isInteger(event?.seq)) packed = true;
  }
  if (getService(ctx, "worktrees") && !linked) {
    const projections = getService(ctx, "sessionProjections");
    const query = getService(ctx, "sessionQuery");
    const live = getService(ctx, "sessions")?.get?.(id);
    let snapshot;
    if (typeof projections?.snapshot === "function") {
      if (live) snapshot = projections.snapshot(live, ["worktree", "workingDirectory"]);
      else if (typeof query?.inspectSession === "function") snapshot = await query.inspectSession(id, session => projections.snapshot(session, ["worktree", "workingDirectory"]));
    }
    if (snapshot) {
      const creations = snapshot.values?.worktree;
      if (!Array.isArray(creations)) refuse(hostMessage("无法确认会话的 Git Worktree 关联，未移动会话"), "worktree-state-unavailable");
      linked = creations.length > 0;
      if (typeof snapshot.values?.workingDirectory === "string") cwd = snapshot.values.workingDirectory;
    } else if (packed) refuse(hostMessage("无法安全解析会话的 Git Worktree 关联，未移动会话"), "worktree-state-unavailable");
  }
```

</details>

**依据 6 · 源码核查**：[lib/compat/worktree-safety.js:39-47](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/compat/worktree-safety.js#L39-L47)

在实际写入前核查工作树关联。

```text
  if (!linked && typeof cwd === "string" && isAbsolute(cwd)) {
    try {
      const git = await lstat(join(cwd, ".git"));
      // Linked worktrees and submodules both use a .git indirection file.
      linked = git.isFile() || git.isSymbolicLink();
    } catch (error) { if (error.code !== "ENOENT" && error.code !== "ENOTDIR") throw error; }
  }
  if (linked) refuse(hostMessage("会话关联 Git Worktree 或独立 Git 目录，无法安全跨工作区重绑定；会话和工作树均未移动"));
}
```

#### 缺口

- 没有同宿主活跃迁移和中断验证
  **影响**：真实对话和 writer 行为尚无法保证
  **进一步探讨**：先以无重要数据冷会话检查历史及 cwd，再验证活跃 writer 和失败恢复。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 删除预览缺数据时会怎样，批量删除靠什么约束？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

宿主在预览时生成 120 秒的一次性确认，绑定当前 peer、路由、目标序列和已出现的子会话。提交重新确认相同范围，错误给出部分完成与剩余会话，不把批量处理当跨文件原子事务。新版扫描允许忽略没有会话或恢复工件的普通子目录、空目录，避免图片缓存干扰；只要目录内容像工件但无法读齐就保留失败。预览保护重点是让用户知道当前将删除哪些会话，不能替代宿主权限边界。 确认状态只存在当前进程，容量 256；生成时清理过期并在满额时淘汰旧记录。匹配 peer、路由、目标顺序且未过期才会消费；消费发生在调用 mutate 前，因此后续失败也不复用。删除实际再次读取子会话，出现预览之外的子项会要求重开；批量请求只消费一次，再逐项处理及记录已由级联删除的目标。活动停止与数据文件处理也有准备动作：取消 agent、flush、detach 前后分别收集活动 writer 与已开始退休的句柄；无法关闭、等待超时或 owner 未退休会先停止，避免边写边删。关闭后重新定位以覆盖刚 flush 出来的首份工件，再删除文件。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:173-206](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L173-L206)

扫描在可明确识别非会话目录时略过，其他错误保留。

<details>
<summary>查看原文（34行）</summary>

```text
      for (const filename of ARTIFACT_NAMES) {
        try {
          const header = await readSessionHeader(join(root, proj.name, entry.name, filename));
          if (!candidateSessionDirs(header.id).includes(entry.name)) {
            throw new Error(hostMessage("会话目录与 header id 不一致"));
          }
          if (!seen.has(header.id)) { seen.add(header.id); headers.push(header); }
          found = true;
          break;
        } catch (error) {
          if (error.code !== "ENOENT") { errors.push(error); break; }
        }
      }
      if (!found) {
        const dir = join(root, proj.name, entry.name);
        try {
          const entries = await readdir(dir, { withFileTypes: true });
          // A project sub-directory is a session only when it holds a canonical
          // session artifact or session recovery/temp artifact. Empty directories,
          // lone session.lock remnants (#71), and non-session working directories
          // (images, caches, models) under sessions/<project> are not sessions (#75):
          // skip them instead of marking the sweep incomplete and blocking delete
          // previews or boot reconciliation. Directories with a canonical, future,
          // corrupt, or recovery session artifact still fail closed below.
          const hasSessionArtifact = entries.some(
            e => !e.isDirectory() && isSessionArtifactLikeFilename(e.name)
          );
          if (!hasSessionArtifact) continue;
          errors.push(new Error(hostMessage("无法完整读取会话目录: ") + dir));
        } catch (error) { errors.push(error); }
      }
    }
  }
  return result();
```

</details>

**依据 2 · 源码核查**：[lib/index.js:452-477](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L452-L477)

一次性预览确认约束与操作日志。

<details>
<summary>查看原文（26行）</summary>

```text
  const deletePreviews = new Map();
  const issueDeletePreview = (peer, route, ids, descendants) => {
    const now = Date.now();
    for (const [token, preview] of deletePreviews) {
      if (preview.expiresAt <= now) deletePreviews.delete(token);
    }
    if (deletePreviews.size >= 256) deletePreviews.delete(deletePreviews.keys().next().value);
    const token = randomBytes(32).toString("hex");
    deletePreviews.set(token, {
      peerId: peer.id, route, targets: JSON.stringify(ids), expiresAt: now + 120_000,
      allowed: new Set([...ids, ...descendants.map(child => child.id)])
    });
    return token;
  };
  const consumeDeletePreview = (token, peer, route, ids) => {
    const preview = deletePreviews.get(token);
    if (!preview || preview.peerId !== peer.id || preview.route !== route ||
        preview.targets !== JSON.stringify(ids) || preview.expiresAt <= Date.now()) {
      throw Object.assign(new Error(hostMessage("请重新打开删除预览，再确认删除")), { code: "delete-preview-required" });
    }
    deletePreviews.delete(token);
    ctx.logger?.info?.("session-manager: " + JSON.stringify({
      at: new Date().toISOString(), event: "delete-confirmed", route, sessionIds: ids
    }));
    return preview.allowed;
  };
```

</details>

**依据 3 · 源码核查**：[lib/index.js:2800-2815](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2800-L2815)

确认与调用，发回部分失败状态。

<details>
<summary>查看原文（16行）</summary>

```text
          assertSessionId(sessionId);
          let result;
          if (path === "/delete") {
            const allowed = consumeDeletePreview(body.previewToken, auth.peer, path, [sessionId]);
            try {
              result = await mutate(sessionId, () => deleteSession(sessionId, { allowed }));
            } catch (delErr) {
              const status = delErr?.code === "bad-request" ? 400 : delErr?.code === "delete-preview-required" ? 409 : 500;
              return send(res, status, {
                ok: false,
                error: safeErrorMessage(delErr),
                ...(typeof delErr?.code === "string" ? { code: delErr.code } : {}),
                deletedSubagents: Array.isArray(delErr?.deletedSubagentIds) ? delErr.deletedSubagentIds : [],
                remainingSessions: Array.isArray(delErr?.remainingSessionIds) ? delErr.remainingSessionIds : [sessionId],
                partialFailure: Boolean(delErr?.partialFailure)
              });
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:6-22](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/CHANGELOG.md#L6-L22)

作者说明会话目录过滤及确认机制增量。

<details>
<summary>查看原文（17行）</summary>

```text

- Align the expanded sidebar footer button (`sm-footerBtn-wide`) with official DSH sidebar rows by consuming `--dsh-sidebar-row-padding`, `--dsh-sidebar-paint-inset`, and `--dsh-sidebar-label-gap` (`width: 100%`, `margin: 4px 0`, `background-clip: padding-box`) and rendering its expanded icon at 16px. [#76](https://github.com/hkkz9522/dsh-session-manager/issues/76)
- Skip non-session subdirectories under `sessions/` (working folders without canonical, future, temporary, or recovery session artifacts) during header scans so unrelated project files do not block delete previews or boot reconciliation, while keeping fail-closed errors for unreadable, corrupt, symlinked, or recovery session directories. [#75](https://github.com/hkkz9522/dsh-session-manager/issues/75)
- Detect stale or frozen projection cache records on boot (via `eventCount`, lightweight tail-frame `seq` probing without full-decompressing healthy sessions, and `blank`/mtime fallback) and rebuild them automatically. Raise the default single-artifact refold cap from 5 MB to 32 MB, allow overriding via plugin config (`maxSingleArtifactBytes` / `maxRefoldArtifactBytes`) or `DSH_SESSION_MANAGER_MAX_REFOLD_BYTES`, and log record/log sequence numbers and byte sizes when skipping. [#74](https://github.com/hkkz9522/dsh-session-manager/issues/74)
- Add Russian UI and documentation localization (`ru` client dictionary, `README.ru.md`, `locale/en.json`, `locale/zh.json`, `locale/ru.json`) and host-side message localization (`en` and `ru` dictionaries in `lib/host-locale.js`) with per-request `X-SM-Locale` scoping, `POST /language`, and live `locale/change` synchronization while keeping Chinese as the default fallback. [#73](https://github.com/hkkz9522/dsh-session-manager/pull/73)

## 0.7.12 — 2026-11-26

- Allow single and batch delete previews when DSH leaves empty session directories. Unreadable directories and unrecognized contents still block an incomplete scan. [#71](https://github.com/hkkz9522/dsh-session-manager/issues/71)
- Restore macOS window dragging after the session manager closes. [#69](https://github.com/hkkz9522/dsh-session-manager/issues/69)
- Keep the session manager open when resetting filters in batch mode. [#72](https://github.com/hkkz9522/dsh-session-manager/issues/72)
- Group workspace destinations by path in a collapsible dropdown tree for single and batch moves. Show paths for workspaces with the same name. [#68](https://github.com/hkkz9522/dsh-session-manager/pull/68)
- Start move, preset migration, and batch priority dialogs with **Select workspace**, **Select preset**, or **Select priority**. Enter selects an option, and the dialog's confirmation button applies the change.

## 0.7.11 — 2026-11-20

- Fix a regression in 0.7.10 that blocked cross-workspace moves on macOS when DSH 0.2.2-rc.5 retained its POSIX `session.lock` in the source directory. Moves preserve the lock inode across paths and continue to refuse unexpected sidecars and conflicting locks. [#67](https://github.com/hkkz9522/dsh-session-manager/issues/67)
```

</details>

**依据 5 · 源码核查**：[lib/index.js:2130-2145](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2130-L2145)

在消耗确认之后重新枚举子项，并验证没有扩张范围。

<details>
<summary>查看原文（16行）</summary>

```text
    assertSessionId(sessionId);
    const initialWriters = options.writers ?? sessionWriters(adapter.persistence, sessionId);

    let deletedSubagentIds = [];
    const cleanupWarnings = [];

    if (!options.skipSubagents) {
      // 1. Discover all descendant subagents (verifying scan completeness)
      const descendants = await findDescendantSubagents([sessionId]);
      if (descendants.some(child => !options.allowed.has(child.id))) {
        throw Object.assign(new Error(hostMessage("子会话范围已变化，请重新预览")), { code: "delete-preview-required" });
      }
      const descendantWriters = new Map(descendants.map(sub => [sub.id, sessionWriters(adapter.persistence, sub.id)]));

      // 2. Pre-delete validation for BOTH main session and all descendants BEFORE any deletion
      // 2.1 Identity validation
```

</details>

**依据 6 · 源码核查**：[lib/index.js:2885-2911](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2885-L2911)

批量只消费一次，随后逐个处理。

<details>
<summary>查看原文（27行）</summary>

```text
          const BATCH_ACTIONS = new Set(["archive", "unarchive", "delete", "move", "preset-migrate", "favorite", "unfavorite", "review", "unreview", "set-priority", "add-tags", "remove-tags"]);
          if (!BATCH_ACTIONS.has(rawAction)) return send(res, 400, { ok: false, error: hostMessage("action 不支持: ") + rawAction, code: "bad-request" });
          const items = [];
          let success = 0, failed = 0, skipped = 0;
          if (rawAction === "delete") {
            const allowed = consumeDeletePreview(body.previewToken, auth.peer, path, ids);
            const deletedSet = new Set();
            for (const sessionId of ids) {
              if (deletedSet.has(sessionId)) {
                items.push({ sessionId, status: "success", cascaded: true, subagentCount: 0 });
                success++;
                continue;
              }
              try {
                const res = await mutate(sessionId, () => deleteSession(sessionId, { allowed }));
                deletedSet.add(sessionId);
                if (Array.isArray(res?.deletedSubagents)) {
                  for (const subId of res.deletedSubagents) {
                    deletedSet.add(subId);
                  }
                }
                items.push({
                  sessionId,
                  status: "success",
                  deletedSubagents: res?.deletedSubagents || [],
                  subagentCount: res?.subagentCount || 0,
                  warnings: res?.warnings || (res?.warning ? [res.warning] : [])
```

</details>

**依据 7 · 源码核查**：[lib/index.js:2231-2262](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2231-L2262)

flush，捕获 writer，detach 再关闭后才能移除磁盘文件。

<details>
<summary>查看原文（32行）</summary>

```text
      let detached = false;
      if (session !== void 0) {
        // Flush buffered events to disk first so the retirement drain is a no-op.
        if (typeof ctx.sessions?.flush === "function") await awaitSessionStep(ctx.sessions.flush(session), `${hostMessage("刷新会话 '")}${sessionId}'`);
        writers.push(...sessionWriters(adapter.persistence, sessionId));
        // Detach the session store entry: emits session/disposed, which the
        // persistence write-path answers with a final drain, and the API proxy
        // relays as host/session-removed so every connected client drops the row.
        try {
          const entry = ctx.sessions?.store?.get?.(sessionId);
          if (entry !== void 0 && typeof entry.detach === "function") {
            await awaitSessionStep(entry.detach(), `${hostMessage("分离会话 '")}${sessionId}'`);
            detached = true;
          }
        } catch (error) { throw new Error(`${hostMessage("无法安全分离会话 '")}${sessionId}': ${safeErrorMessage(error)}`, { cause: error }); }
      }
      await closeSessionWriters(adapter.persistence, sessionId, writers);

      // A blank live session may have materialized its first artifact during
      // flush/retirement. Re-resolve after teardown rather than leaking that file.
      dir = await sessionDirOf(sessionId);

      // Workspace accounting + archive-set membership.
      await detachFromWorkspaces(sessionId);
      await unarchiveSession(sessionId);

      // Physical artifact (session.jsonl / session.jsonl.zstd) + any extras.
      if (dir !== void 0) {
        await assertSessionDirectory(adapter.homePath("sessions"), dir, sessionId);
        await rm(dir, { recursive: true, force: true });
      }
      artifactsDeleted = true;
```

</details>

**依据 8 · 源码核查**：[lib/compat/session-lifecycle.js:3-18](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/compat/session-lifecycle.js#L3-L18)

等待有超时结果。

<details>
<summary>查看原文（16行）</summary>

```text
export function awaitSessionStep(operation, label, timeoutMs = 3000) {
  return awaitWithTimeout(operation, timeoutMs, Object.assign(
    new Error(`${label}${hostMessage("超时，已停止后续删除")}`), { code: "session-teardown-timeout" }
  ));
}

export async function awaitWithTimeout(operation, timeoutMs, timeoutError) {
  let timer;
  try {
    return await Promise.race([
      operation,
      new Promise((_, reject) => {
        timer = setTimeout(() => reject(timeoutError), timeoutMs);
      })
    ]);
  } finally { clearTimeout(timer); }
```

</details>

**依据 9 · 源码核查**：[lib/compat/session-lifecycle.js:21-45](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/compat/session-lifecycle.js#L21-L45)

兼容 writer 跟踪和退休状态，缺接口或仍被拥有即中止。

<details>
<summary>查看原文（25行）</summary>

```text
/** Snapshot before detach: disposed starts asynchronous close, but does not await it.
 * openHandles also contains writers whose retirement has already started.
 */
export function sessionWriters(persistence, id) {
  const writers = new Set();
  const direct = persistence?.tracker?.writers?.get?.(id);
  if (direct) writers.add(direct);
  const handles = persistence?.tracker?.openHandles;
  if (handles && typeof handles[Symbol.iterator] === "function") {
    for (const handle of handles) if (handle.id === id && handle.access === "write") writers.add(handle);
  }
  return [...writers];
}

export async function closeSessionWriters(persistence, id, writers) {
  for (const writer of new Set(writers)) {
    if (typeof writer.close !== "function") throw Object.assign(new Error(hostMessage("宿主未提供可等待的会话写入关闭接口，会话文件未删除")), { code: "session-writer-close-unavailable" });
    await awaitSessionStep(writer.close(), `${hostMessage("关闭会话 '")}${id}${hostMessage("' 写入")}`);
  }
  const retirement = persistence?.coordinator?.retirements?.get?.(id);
  if (retirement) await awaitSessionStep(retirement, `${hostMessage("等待会话 '")}${id}${hostMessage("' 持久化退休")}`);
  if (persistence?.coordinator?.states?.get?.(id)?.owner !== undefined) {
    throw Object.assign(new Error(`${hostMessage("会话 '")}${id}${hostMessage("' 仍有持久化写入 owner，未删除文件")}`), { code: "session-writer-still-owned" });
  }
}
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 缓存补折叠怎样判断落后，哪些部署条件会让修复停下？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

启动修复使用会话日志的事件数或尾部序列与缓存 asOfSeq 比较，缓存记录不落后会跳过。如果序列不可用，部分 blank、大小及 mtime 信号做保守探测；既无记录序列又非 blank 的缓存提前跳过。预算以次数和墙钟限制，单工件大小也会限制，预期在旧缓存中逐步发现可修复项。只读取源日志并更新派生缓存的目标与迁移时改写工件不同，不能据此宣称会话所有字段一致。俄语请求范围和侧栏的视觉接入由变更记录描述，本次未复核实机视觉。 删除分支也有独立缓存兼容。宿主提供表接口时，会在文件删除前登记当前会话生命周期并拦截之后同一标识的晚到写，在旧工件仍存在而失败时撤回该期间的拦截。清理后调用宿主表删除，对旧格式仅在表明其由分片方案保留时尝试带锁删除旧记录。表接口或安全状态判断不足时报告未清理，避免直接改未知格式。因而用户可能收到“会话已刪除，但缓存仍待清理”。这与 boot 修复尝试恢复当前有效会话投影不同。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2491-2539](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2491-L2539)

每次启动的处理预算与尾部探测。

<details>
<summary>查看原文（49行）</summary>

```text
      let upToDateSkipped = 0;
      let oversizedSkipped = 0;
      let staleDetectedCount = 0;

      for (const header of candidates) {
        if (attemptedCount >= MAX_BOOT_REFOLD_COUNT || Date.now() - startTime > MAX_BOOT_REFOLD_MS) {
          ctx.logger.info(`session-manager: boot projection cache refold budget reached (${attemptedCount} attempted, ${refoldCount} refolded, ${upToDateSkipped} up-to-date skipped, ${oversizedSkipped} oversized skipped, ${candidates.length - processedCount} remaining deferred, limit=${MAX_SINGLE_ARTIFACT_BYTES} bytes)`);
          break;
        }
        processedCount++;

        try {
          const snapshot = typeof cache.cachedSnapshot === "function" ? cache.cachedSnapshot(header) : undefined;
          const recordSeq = typeof snapshot?.asOfSeq === "number" ? snapshot.asOfSeq : undefined;
          const isCachedBlank = snapshot?.values?.sessionListMetadata?.blank === true;
          let size;
          let logSeq;

          if (snapshot !== undefined) {
            if (recordSeq === undefined && !isCachedBlank) {
              upToDateSkipped++;
              continue;
            }
            probeCount++;
            if (probeCount % 10 === 0) {
              await new Promise(resolve => setImmediate(resolve));
            }
            const stat = typeof adapter.statSession === "function"
              ? await adapter.statSession(header.id).catch(() => undefined)
              : undefined;
            size = stat?.sizeBytes ?? stat?.size;
            if (typeof stat?.eventCount === "number" && Number.isSafeInteger(stat.eventCount)) {
              logSeq = stat.eventCount - 1;
            }
            let artifactPath = stat?.location?.path;
            if (logSeq === undefined || size === undefined) {
              if (typeof artifactPath !== "string") {
                artifactPath = await adapter.resolveSessionPath?.(header.id).catch(() => undefined);
              }
              if (typeof artifactPath === "string") {
                if (logSeq === undefined) {
                  logSeq = await readSessionLastEventSeq(artifactPath).catch(() => undefined);
                }
                if (size === undefined) {
                  try {
                    const fileStat = await lstat(artifactPath);
                    if (!fileStat.isSymbolicLink() && fileStat.isFile()) size = fileStat.size;
                  } catch { /* proceed */ }
                }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2543-2567](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2543-L2567)

序列比较的肯定与启发式回退。

<details>
<summary>查看原文（25行）</summary>

```text
            let stale = false;
            let staleReason = "";
            if (typeof recordSeq === "number" && typeof logSeq === "number") {
              if (recordSeq >= logSeq) {
                upToDateSkipped++;
                continue;
              }
              stale = true;
              staleReason = `recordSeq=${recordSeq} < logSeq=${logSeq}`;
            } else {
              if (isCachedBlank && (size === undefined || size > 1024)) {
                stale = true;
                staleReason = `blank=true with artifactSize=${size ?? "unknown"}`;
              } else if (typeof artifactPath === "string" && typeof adapter.homePath === "function") {
                try {
                  const cacheFilePath = join(adapter.homePath("storages"), "session_projcache", "sessions", `${header.id}.json`);
                  const [artStat, cacheStat] = await Promise.all([lstat(artifactPath), lstat(cacheFilePath)]);
                  if (!artStat.isSymbolicLink() && !cacheStat.isSymbolicLink() && artStat.mtimeMs > cacheStat.mtimeMs + 1000) {
                    stale = true;
                    staleReason = `artifactMtimeMs=${Math.round(artStat.mtimeMs)} > cacheMtimeMs=${Math.round(cacheStat.mtimeMs)}`;
                  }
                } catch { /* proceed */ }
              }
              if (!stale) {
                upToDateSkipped++;
```

</details>

**依据 3 · 源码核查**：[lib/index.js:803-820](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L803-L820)

工件大小限制。

<details>
<summary>查看原文（18行）</summary>

```text

      // Check file size budget across all reconstruction paths before any decoding/reading
      let artifactSize = knownArtifactSize ?? await getSessionSizeBytes(sessionId);
      if (typeof movedArtifactRest === "string") {
        const restBytes = Buffer.byteLength(movedArtifactRest);
        artifactSize = artifactSize !== undefined ? Math.max(artifactSize, restBytes) : restBytes;
      }
      if (artifactSize !== undefined && artifactSize > MAX_SINGLE_ARTIFACT_BYTES) {
        ctx.logger.info(`session-manager: skipping ${caller === "post-move" ? "post-move cache refresh" : "cache refold"} for large artifact "${sessionId}" (${artifactSize} bytes > limit ${MAX_SINGLE_ARTIFACT_BYTES} bytes)`);
        return false;
      }

      let events = null;
      let inheritedEventCount = undefined;
      let effectiveHeader = header;

      // Priority 1: Official persistence handle via adapter.openSessionRead
      const hasOfficialReader = typeof adapter.persistence?.open === "function";
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:5-9](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/CHANGELOG.md#L5-L9)

作者列明缓存、俄语和侧栏发布增量。

```text
## 0.7.13 — 2026-12-02

- Align the expanded sidebar footer button (`sm-footerBtn-wide`) with official DSH sidebar rows by consuming `--dsh-sidebar-row-padding`, `--dsh-sidebar-paint-inset`, and `--dsh-sidebar-label-gap` (`width: 100%`, `margin: 4px 0`, `background-clip: padding-box`) and rendering its expanded icon at 16px. [#76](https://github.com/hkkz9522/dsh-session-manager/issues/76)
- Skip non-session subdirectories under `sessions/` (working folders without canonical, future, temporary, or recovery session artifacts) during header scans so unrelated project files do not block delete previews or boot reconciliation, while keeping fail-closed errors for unreadable, corrupt, symlinked, or recovery session directories. [#75](https://github.com/hkkz9522/dsh-session-manager/issues/75)
- Detect stale or frozen projection cache records on boot (via `eventCount`, lightweight tail-frame `seq` probing without full-decompressing healthy sessions, and `blank`/mtime fallback) and rebuild them automatically. Raise the default single-artifact refold cap from 5 MB to 32 MB, allow overriding via plugin config (`maxSingleArtifactBytes` / `maxRefoldArtifactBytes`) or `DSH_SESSION_MANAGER_MAX_REFOLD_BYTES`, and log record/log sequence numbers and byte sizes when skipping. [#74](https://github.com/hkkz9522/dsh-session-manager/issues/74)
```

**依据 5 · 源码核查**：[lib/index.js:2207-2214](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2207-L2214)

删除前尝试登记回写防护，失败以警告记录。

```text
      const writers = [...initialWriters, ...sessionWriters(adapter.persistence, sessionId)];
      try {
        await assertProjectionCachePath(dirname(adapter.homePath("storages")), sessionId);
        const artifact = await readSessionArtifact(sessionId, undefined, { headerOnly: true });
        projectionDeletion = beginProjectionCacheDeletion(adapter.projectionCache, sessionId, session?.header ?? artifact?.meta);
      } catch (error) {
        cleanupWarnings.push(hostMessage("投影缓存回写防护不可用: ") + safeErrorMessage(error));
      }
```

**依据 6 · 源码核查**：[lib/index.js:2264-2283](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2264-L2283)

宿主缓存删除及旧格式清理不足只回警告。

<details>
<summary>查看原文（20行）</summary>

```text
      // Use the host queue to remove both its in-memory row and durable record.
      // Tombstones installed before disposal also stop writes still awaiting flush.
      try {
        await assertProjectionCachePath(dirname(adapter.homePath("storages")), sessionId);
        if (projectionDeletion) await projectionDeletion.remove();
        else {
          const file = adapter.homePath("storages", "session_projcache", "sessions", `${sessionId}.json`);
          if (existsSync(file)) throw new Error(hostMessage("宿主投影缓存删除接口不可用，缓存尚未清理"));
        }
      } catch (error) {
        cleanupWarnings.push(hostMessage("会话已删除，但投影缓存清理失败: ") + safeErrorMessage(error));
      }
      try {
        if (projectionDeletion?.legacyRetained) await removeLegacyProjectionCache(dirname(adapter.homePath("storages")), sessionId);
        else if (!projectionDeletion?.legacyManaged && existsSync(adapter.homePath("storages", "session_projcache.json"))) {
          throw new Error(hostMessage("无法确认旧版缓存已停止写入，未修改文件"));
        }
      }
      catch (error) {
        cleanupWarnings.push(hostMessage("会话已删除，但旧版投影缓存清理失败: ") + safeErrorMessage(error));
```

</details>

**依据 7 · 源码核查**：[lib/compat/projection-cache-delete.js:8-46](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/compat/projection-cache-delete.js#L8-L46)

宿主表拦截同生命周期晚到记录，并提供回滚。

<details>
<summary>查看原文（39行）</summary>

```text
// rc.1 cache.write() may await sessions.flush() before reaching table.put().
// A queue barrier alone cannot drain such a delayed writer. Keep a lifecycle
// tombstone at the table entry point: queued puts precede delete(), later puts
// of the deleted lifecycle are ignored. A recreated id with a new identity is
// independent. The guard lives with the table (including across plugin reloads).
const guards = new WeakMap();
const lifecycleKey = identity => Number.isSafeInteger(identity?.createdAt)
  ? JSON.stringify([identity.createdAt, identity.cwd ?? null, identity.isSeeded ?? false])
  : undefined;
export function beginProjectionCacheDeletion(cache, id, header) {
  assertSessionId(id);
  const table = typeof cache?.requireTable === "function" ? cache.requireTable() : cache?.table;
  if (!table || !["get", "put", "delete"].every(key => typeof table[key] === "function")) return undefined;
  let guard = guards.get(table);
  if (!guard) {
    const removed = new Map();
    const put = table.put;
    table.put = function(key, record) {
      if (removed.get(key)?.has(lifecycleKey(record?.identity))) return Promise.resolve();
      return put.call(this, key, record);
    };
    guard = { removed };
    guards.set(table, guard);
  }
  const identity = table.get(id)?.identity;
  const stamps = [header, identity].map(lifecycleKey).filter(key => key !== undefined);
  if (!stamps.length && (header || identity)) throw new Error(hostMessage("无法确认投影缓存的会话生命周期"));
  const previous = guard.removed.get(id);
  const blocked = new Set([...(previous ?? []), ...stamps]);
  guard.removed.set(id, blocked);
  return {
    remove: () => table.delete(id),
    legacyRetained: table.host?.unit?.descriptor?.layout === "per-record",
    legacyManaged: Boolean(table.host?.unit?.descriptor) && table.host.unit.descriptor.layout !== "per-record",
    rollback() {
      if (guard.removed.get(id) !== blocked) return;
      if (previous) guard.removed.set(id, previous); else guard.removed.delete(id);
    }
  };
```

</details>

**依据 8 · 源码核查**：[lib/compat/projection-cache-delete.js:79-111](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/compat/projection-cache-delete.js#L79-L111)

旧格式限制及持锁读取。

<details>
<summary>查看原文（33行）</summary>

```text
export async function removeLegacyProjectionCache(home, id) {
  assertSessionId(id);
  home = await canonicalHome(home);
  const root = join(home, "storages");
  const path = join(root, "session_projcache.json");
  try {
    await regular(home, true);
    await regular(root, true);
    await regular(path);
  } catch (error) { if (error.code === "ENOENT") return; throw error; }
  const lockPath = join(root, "session_projcache.session-manager.lock");
  const token = randomBytes(16).toString("hex");
  const deadline = Date.now() + 3000;
  let lock;
  while (!lock) {
    try { lock = await fs.open(lockPath, "wx", 0o600); }
    catch (error) {
      if (error.code !== "EEXIST") throw error;
      if (Date.now() >= deadline) throw new Error(hostMessage("投影缓存清理锁正被占用: ") + lockPath);
      await delay(25);
    }
  }
  let stamped = false;
  try {
    await lock.writeFile(token);
    stamped = true;
    await regular(root, true);
    await regular(path);
    const document = JSON.parse(await fs.readFile(path, "utf8"));
    const records = document?.tables?.sessions;
    if (document?.unit?.name !== "session_projcache" || ![3, 4, 5, 6, 7].includes(document.unit.version)
      || !records || typeof records !== "object" || Array.isArray(records)) {
      throw new Error(hostMessage("未知的旧版投影缓存格式，未修改文件"));
```

</details>

#### 缺口

- 宿主兼容和实际较大目录未试验
  **影响**：修复是否覆盖预期工作区及启动延迟未知
  **进一步探讨**：在受控快照中引入过时缓存，与正常缓存和超限样例对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 使用者怎样把试用范围控制在可恢复的操作？

**研究主题**：效果与总成本、采用判断

#### 完整回答

低频用户可以先使用宿主已有归档入口；需要批量找回旧上下文、调整工作区或分类时，才值得测试插件。首次应备份独立的小会话并识别宿主插件版本和支持的持久化服务。持续成本在于后端版本衔接与迁移前核对目标路径。失败时查看返回的源、备份、目标及部分处理结果，从已备份的会话核对后再操作。可先只试非关键冷会话，避免直接删除或迁移重要活跃会话。现金与工时未知。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:87-110](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/README.md#L87-L110)

作者提供安装与版本入口。

<details>
<summary>查看原文（24行）</summary>

````text
## 3 Installation

### 3.1 Install from Plugins

In DSH, open **Plugins**, add a plugin, search for `dsh-session-manager`, and install it. This method is supported by both the official Web UI and Desktop app.

### 3.2 Install from Third-Party Plugin Markets

This plugin is listed in [dsh-market](https://github.com/dsh-market/dsh-market) and [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin).

### 3.3 Install to the Web profile via CLI

Install from npm:

```powershell
dsh plugin --profile web add npm:dsh-session-manager
```

Install from GitHub:

```powershell
dsh plugin --profile web add github:hkkz9522/dsh-session-manager
```

````

</details>

**依据 2 · 源码核查**：[lib/index.js:1480-1502](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L1480-L1502)

回滚失败有定位，清理不是成功前提。

<details>
<summary>查看原文（23行）</summary>

```text
              const entity = registry.list().find(candidate => candidate.id === id);
              if (!entity) throw new Error(hostMessage("无法恢复工作区归属：") + id);
              await entity.attachSession(sessionId);
            }
          }));
          if (rollbackErrors.length) {
            throw new AggregateError([error, ...rollbackErrors], hostMessage("移动失败且回滚不完整，请检查源文件 ") + oldPath
              + hostMessage("、备份 ") + oldHidden + hostMessage(" 与目标 ") + newPath + "：" + rollbackErrors.map(safeErrorMessage).join("；"));
          }
          throw error;
        }

        // rebindLiveWriter() above retargeted the existing writer before
        // cleanup, so subsequent routed events use the target cwd without
        // replacing the handle retained by the live agent.
        try { await rm(oldHidden, { force: true }); } catch { /* best-effort */ }
        try {
          await assertSessionDirectory(root, dirname(oldPath), sessionId);
          if (!sourceLock) await rmdir(dirname(oldPath));
        } catch (error) { ctx.logger.warn(`session-manager: old directory retained: ${String(error)}`); }

        movedArtifact = { header: newHeader, rest: bodyRehome.rest, workingDirectory: bodyRehome.status };

```

</details>

**依据 3 · 源码核查**：[lib/index.js:2800-2815](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2800-L2815)

删除响应区分部分结果。

<details>
<summary>查看原文（16行）</summary>

```text
          assertSessionId(sessionId);
          let result;
          if (path === "/delete") {
            const allowed = consumeDeletePreview(body.previewToken, auth.peer, path, [sessionId]);
            try {
              result = await mutate(sessionId, () => deleteSession(sessionId, { allowed }));
            } catch (delErr) {
              const status = delErr?.code === "bad-request" ? 400 : delErr?.code === "delete-preview-required" ? 409 : 500;
              return send(res, status, {
                ok: false,
                error: safeErrorMessage(delErr),
                ...(typeof delErr?.code === "string" ? { code: delErr.code } : {}),
                deletedSubagents: Array.isArray(delErr?.deletedSubagentIds) ? delErr.deletedSubagentIds : [],
                remainingSessions: Array.isArray(delErr?.remainingSessionIds) ? delErr.remainingSessionIds : [sessionId],
                partialFailure: Boolean(delErr?.partialFailure)
              });
```

</details>

#### 缺口

- 缺少异常恢复测量
  **影响**：不能判断大规模迁移排障负担
  **进一步探讨**：在隔离数据上比较打开、迁移、回滚和重启后的时间及结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 迁移前做结构化差异预览能否减少误迁移？

**研究主题**：新假设与验证

#### 完整回答

有条件的改进是迁移前并列源、目标、持久版本、活跃 writer 和可能需要人工检查的路径引用，并提前标注计划是否只改 cwd 与归属。删除的预览约束提供现有交互对照，当前移动入口只收目标工作区并执行检查。本轮未检验这种预览。用同一组含绝对路径、相对路径与活跃状态的样例，对照当前确认与扩展预览，比较错误目标、历史可重开、操作等待及失败回滚时间；若用户无法利用信息减少错误，或大幅增加正常等待，保留精简的目标确认。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:452-477](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L452-L477)

删除已有范围受限确认作为可借鉴对照。

<details>
<summary>查看原文（26行）</summary>

```text
  const deletePreviews = new Map();
  const issueDeletePreview = (peer, route, ids, descendants) => {
    const now = Date.now();
    for (const [token, preview] of deletePreviews) {
      if (preview.expiresAt <= now) deletePreviews.delete(token);
    }
    if (deletePreviews.size >= 256) deletePreviews.delete(deletePreviews.keys().next().value);
    const token = randomBytes(32).toString("hex");
    deletePreviews.set(token, {
      peerId: peer.id, route, targets: JSON.stringify(ids), expiresAt: now + 120_000,
      allowed: new Set([...ids, ...descendants.map(child => child.id)])
    });
    return token;
  };
  const consumeDeletePreview = (token, peer, route, ids) => {
    const preview = deletePreviews.get(token);
    if (!preview || preview.peerId !== peer.id || preview.route !== route ||
        preview.targets !== JSON.stringify(ids) || preview.expiresAt <= Date.now()) {
      throw Object.assign(new Error(hostMessage("请重新打开删除预览，再确认删除")), { code: "delete-preview-required" });
    }
    deletePreviews.delete(token);
    ctx.logger?.info?.("session-manager: " + JSON.stringify({
      at: new Date().toISOString(), event: "delete-confirmed", route, sessionIds: ids
    }));
    return preview.allowed;
  };
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2820-2826](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L2820-L2826)

现有移动入口以工作区 ID 触发。

```text
          } else if (path === "/move") {
            const targetWorkspaceId = typeof body.targetWorkspaceId === "string" ? body.targetWorkspaceId.trim() : "";
            if (!targetWorkspaceId) return send(res, 400, { ok: false, error: hostMessage("targetWorkspaceId 必填") });
            result = await mutate(sessionId, () => moveSession(sessionId, targetWorkspaceId));
          } else {
            const toPreset = typeof body.toPreset === "string" ? body.toPreset.trim() : "";
            if (!toPreset) return send(res, 400, { ok: false, error: hostMessage("toPreset 必填") });
```

**依据 3 · 源码核查**：[lib/index.js:1321-1350](https://github.com/hkkz9522/dsh-session-manager/blob/a38272a009658e97bbc020ddd7b88a6e5bb50217/lib/index.js#L1321-L1350)

移动要处理工作目录、格式和后端定位。

<details>
<summary>查看原文（30行）</summary>

```text
      const moveArtifact = async (raw, sourceLock) => {
        await assertWorktreeMoveSafe(ctx, sessionId, raw.meta, raw.content);
        const newlineAt = raw.content.indexOf("\n");
        if (newlineAt === -1) throw new Error(hostMessage("会话工件缺少头行，数据可能损坏"));
        const rest = raw.content.slice(newlineAt + 1);
        let oldHeader;
        try { oldHeader = JSON.parse(raw.content.slice(0, newlineAt)); }
        catch (error) { throw new Error(`${hostMessage("会话工件头行无法解析: ")}${String(error)}`); }
        if (oldHeader.id !== sessionId) throw new Error(hostMessage("会话工件头行 id 与请求不符，拒绝移动"));

        // Keep the stored generation in sync with the filename selected by
        // persistence.locate(). Rewriting a v2 header to v0 while locating it
        // through the same v2 backend creates a v2 filename with v0 content,
        // which makes DSH reject the session on the next startup.
        const newHeader = { ...oldHeader, cwd: targetPath };
        const oldPath = raw.path ?? persistence.locate(raw.meta)?.path;
        const newLocation = persistence.locate(newHeader);
        if (typeof oldPath !== "string" || newLocation === void 0) {
          throw new Error(hostMessage("持久化后端无法定位会话工件路径"));
        }
        // For live sessions, the active writer targets the latest generation returned by persistence.locate().
        // For cold sessions, preserve the source artifact's filename and generation to avoid producing an
        // artifact claiming a newer format version without its event contents being migrated. (Issue #32)
        const targetFilename = liveSession !== void 0 ? basename(newLocation.path) : (raw.filename ?? basename(oldPath));
        const targetDir = dirname(newLocation.path);
        const newPath = join(targetDir, targetFilename);
        const expectedVersion = parseSessionGenerationFromFilename(targetFilename);
        if (typeof expectedVersion === "number") newHeader.version = expectedVersion;
        const root = typeof dshHomePath === "function" ? dshHomePath("sessions") : undefined;
        await assertSessionDirectory(root, dirname(oldPath), sessionId);
```

</details>

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
