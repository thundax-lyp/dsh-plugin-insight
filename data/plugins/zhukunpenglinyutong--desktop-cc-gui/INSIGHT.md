# Desktop CC GUI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c2e0415](https://github.com/zhukunpenglinyutong/desktop-cc-gui/tree/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96)

<!-- BEGIN META -->
[![GitHub ★ 4,669](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C669&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhukunpenglinyutong/desktop-cc-gui)
<!-- END META -->

> **功能**：通过桌面引擎接入 DSH 工作区和原生会话。

> **亮点**：已有会话沿用原生编号，减少人工重建上下文。[Q01](#research-q01)

> **主要限制**：普通审批会自动允许一次，计划状态不能证明只读。[Q02](#research-q02)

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
  - [Q01 · 桌面如何续接原任务？](#detail-section-11)
  - [Q02 · 计划确认限制普通工具吗？](#detail-section-12)
  - [Q03 · 退出客户端怎样核实宿主状态？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要恢复项目对话的桌面开发者。[Q01](#research-q01)

重建对话需要另行转交历史。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 续接 | 恢复对话 | 需有效编号 |
| 计划 | 核对激活 | 不保证只读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 桌面应用 | 必需 | 界面 | 无桌面入口 |
| DSH 宿主 | 必需 | 执行轮次 | 无法续接 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户检查项目权限 | 允许自动审批 |
| 续接 | 核对会话 | 查历史 |
| 停止 | 确认进程归属 | 外接另管 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装空间 | 配置宿主 | 平台差异未知 |
| 持续使用 | 推理费用 | 核对授权 | 随模型变化 |
| 失败恢复 | 运行资源 | 核实残留 | 时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 续接 | 传入原编号 | 实际恢复率 |
| 退出 | 区分归属 | 跨平台结果 |

> **思考**：普通审批会自动允许一次，计划状态不能证明只读。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：已有会话沿用原生编号，减少人工重建上下文。[Q01](#research-q01)

停止后仍会探测服务状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

普通审批会自动允许一次，计划状态不能证明只读。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用样例核对会话与宿主归属。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 src-tauri/src/engine/dsh.rs、src/features/settings/DshConnectionCard.tsx、src-tauri/src/engine/dsh_session.rs、src-tauri/src/dsh_host.rs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：分别统计自启和外接宿主的状态判断。

**分析版本**

- **仓库**：[zhukunpenglinyutong/desktop-cc-gui](https://github.com/zhukunpenglinyutong/desktop-cc-gui)
- **版本号**：1.3.1（[固定提交 c2e0415](https://github.com/zhukunpenglinyutong/desktop-cc-gui/tree/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分开标出计划、审批和进程归属或能减少误判。[Q03](#research-q03)

分别统计自启和外接宿主的状态判断。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 292 | 71807 | — | — | 621268 |
| .mjs | source | 7 | 739 | 627 | 60 | — |
| .js | source | 10 | 2966 | 2608 | 184 | — |
| .jsx | source | 1 | 137 | 127 | 3 | — |
| .ts | source | 365 | 67947 | 54127 | 10058 | — |
| .tsx | source | 269 | 64058 | 55205 | 6245 | — |
| .ts | test | 201 | 35157 | 30453 | 1410 | — |
| .tsx | test | 201 | 44739 | 38433 | 2043 | — |
| .md | test | 1 | 576 | — | — | 6267 |
| .jsx | test | 1 | 53 | 52 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 369](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=369&color=737b86&logo=github)](https://github.com/zhukunpenglinyutong/desktop-cc-gui/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 35](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=35&color=737b86&logo=github)](https://github.com/zhukunpenglinyutong/desktop-cc-gui/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/zhukunpenglinyutong/desktop-cc-gui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：桌面接续 DSH 会话时能否依赖计划评审限制执行？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 桌面如何续接原任务？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

需要从桌面回到已有项目时，用户可指定宿主连接。DSH 引擎自管通信，按路径请求工作区编号，已保存的会话直接复用原生编号，再把输入发给宿主。比另开对话重新说明背景少一次上下文搬运，仍依赖原路径、可访问的宿主和有效会话。

#### 证据与依据

**依据 1 · 源码核查**：[src-tauri/src/engine/dsh.rs:14-21](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/engine/dsh.rs#L14-L21)

独立传输。

```text
impl Engine for DshEngine {
    fn id(&self) -> &'static str {
        "dsh"
    }

    fn drives_own_transport(&self) -> bool {
        true
    }
```

**依据 2 · 源码核查**：[src/features/settings/DshConnectionCard.tsx:23-40](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src/features/settings/DshConnectionCard.tsx#L23-L40)

连接设置。

<details>
<summary>查看原文（18行）</summary>

```text
 * Connection settings (collapsible): custom bin path, host/port, auto-start.
 * Closed/open state starts undecided (null) until the first status snapshot
 * picks the default — open when the host is down or auto-start is off.
 */
export function DshConnectionCard({ dsh }: { dsh: DshHostSectionState }) {
  const {
    t,
    connOpen,
    setConnOpen,
    host,
    port,
    autoStart,
    dshBin,
    hostDraft,
    setHostDraft,
    portDraft,
    setPortDraft,
    commitHost,
```

</details>

**依据 3 · 源码核查**：[src-tauri/src/engine/dsh_session.rs:303-338](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/engine/dsh_session.rs#L303-L338)

路径与续接。

<details>
<summary>查看原文（36行）</summary>

```text
    // Workspace: registered by path so resumed sessions keep their identity.
    let workspace = host_call(
        &origin,
        "workspace/create",
        json!({ "request": { "path": req.workspace.to_string_lossy() } }),
    )
    .await?
    .pointer("/workspace/workspaceId")
    .and_then(Value::as_str)
    .map(str::to_string)
    .ok_or("workspace/create 未返回 workspaceId")?;

    // Session continuity: codemoss passes back the native id it received via
    // the "session" event. DSH's `session/create` is a new-conversation API:
    // it reuses a named Session only while it is still blank, then mints a
    // replacement once a turn has started. `session/prompt` already resolves
    // (and resumes) an existing id, so calling create here would silently
    // switch conversations on every follow-up turn.
    let mut start = session_start(req.session_id.as_deref());
    if let SessionStart::Resume(session_id) = start {
        if session_missing(&origin, session_id).await {
            // 宿主已没有这个会话（数据被清、换了 host 地址）：prompt 会回
            // session/not-found，这段对话此后每轮都会失败。改开新会话并明说
            // 上下文没带过去，而不是让用户卡在报错里。
            core.dispatch_event(
                state,
                EngineEvent::Warn(
                    "DSH 中已找不到这段对话的原会话，已开启新会话，之前的上下文不会带入"
                        .to_string(),
                ),
            );
            start = SessionStart::Create;
        }
    }
    let session_id = match start {
        SessionStart::Resume(session_id) => session_id.to_string(),
```

</details>

**依据 4 · 源码核查**：[src-tauri/src/engine/dsh_session.rs:455-465](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/engine/dsh_session.rs#L455-L465)

发送输入。

<details>
<summary>查看原文（11行）</summary>

```text
    }
    let prompt = crate::dsh_host::host_call_rpc(
        &origin,
        "session/prompt",
        json!({ "request": prompt_request }),
    )
    .await;
    if let Err(error) = prompt {
        let _ = ws.close(None).await;
        return Err(format!(
            "任务下发失败：{}",
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 计划确认限制普通工具吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

计划模式最多等待十秒核对宿主事件中的激活标志，计划评审另有挂起处理。普通审批请求会自动答复单次允许。即使界面显示已进入计划，也不能据此推断文件只读或每次操作都有人工确认。需要逐次批准时应保留满足要求的原入口。

#### 证据与依据

**依据 1 · 源码核查**：[src-tauri/src/engine/dsh_session.rs:93-95](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/engine/dsh_session.rs#L93-L95)

等待上限。

```text
/// plan 权限下等待 host 回读 plan/mode{active:true} 的上限：无 open turn
/// 时 /plan 立即 committed 并追加该日志事件，超时即 host 未确认。
const PLAN_MODE_CONFIRM_TIMEOUT: Duration = Duration::from_secs(10);
```

**依据 2 · 源码核查**：[src-tauri/src/engine/dsh_session.rs:662-678](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/engine/dsh_session.rs#L662-L678)

核对激活。

<details>
<summary>查看原文（17行）</summary>

```text
    while started.elapsed() < PLAN_MODE_CONFIRM_TIMEOUT {
        let remaining = PLAN_MODE_CONFIRM_TIMEOUT - started.elapsed();
        match tokio::time::timeout(remaining, ws.next()).await {
            Ok(Some(Ok(Message::Text(text)))) => {
                let Ok(value) = serde_json::from_str::<Value>(text.as_str()) else {
                    continue;
                };
                if value.get("type").and_then(Value::as_str) != Some("item")
                    || value.get("streamId").and_then(Value::as_str) != Some(STREAM_FOLLOW)
                {
                    continue;
                }
                if value.pointer("/value/event/type").and_then(Value::as_str)
                    == Some("plan/mode")
                    && value.pointer("/value/event/data/active").and_then(Value::as_bool)
                        == Some(true)
                {
```

</details>

**依据 3 · 源码核查**：[src-tauri/src/engine/dsh_session.rs:900-906](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/engine/dsh_session.rs#L900-L906)

普通审批处理。

```text
            // v1 policy: approvals auto-allow — API-created sessions already
            // run tools without a permission flow (the headless engine had
            // the same implicit behavior), and codemoss has no approval UI
            // for host sessions yet.
            let (outcome, notice) = if kind == "approval/request" {
                (json!({ "kind": "result", "value": "allowed-once" }), None)
            } else {
```

**依据 4 · 源码核查**：[src-tauri/src/engine/dsh_session.rs:961-968](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/engine/dsh_session.rs#L961-L968)

计划评审。

```text
    event_id: &str,
) {
    let request = value.get("request").cloned().unwrap_or(Value::Null);
    // plan-review presentation intent（PRD §5-DSH.6：仅以 intent.kind 识别
    // 计划）走类型化审批主干，不再折叠进普通问题卡。
    if let Some(question) = plan_review_question(&request) {
        park_plan_review(core, state, view, &question, origin, client_id, event_id).await;
        return;
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 退出客户端怎样核实宿主状态？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先用隔离样例项目记录原会话与宿主归属。停止操作只收回客户端启动的子进程，还会再次确认监听状态。外接宿主由原管理方处理。可比较普通状态栏与分别标示计划、审批和进程归属的方案，记录错误判断次数和核对用时。若无改善，保留人工检查和原客户端。

#### 证据与依据

**依据 1 · 源码核查**：[src-tauri/src/dsh_host.rs:118-125](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/dsh_host.rs#L118-L125)

跟踪范围。

```text
    /// Kill only the host child we spawned (window Destroyed, stop, restart).
    /// Adopted hosts are never tracked, so they survive us by construction.
    /// Returns whether there was a child to kill.
    pub fn kill_spawned(&self) -> bool {
        let mut guard = lock(&self.spawned);
        // Drop of Spawned kills the process group.
        guard.take().is_some()
    }
```

**依据 2 · 源码核查**：[src-tauri/src/dsh_host.rs:1227-1239](https://github.com/zhukunpenglinyutong/desktop-cc-gui/blob/c2e0415a2d1a0089dc6356e1533ac10a5ecf7f96/src-tauri/src/dsh_host.rs#L1227-L1239)

停止后复查。

<details>
<summary>查看原文（13行）</summary>

```text
pub async fn dsh_host_stop(state: tauri::State<'_, crate::AppState>) -> Result<OkResult, String> {
    let settings = crate::settings::read_settings().unwrap_or_default();
    let cfg = HostConfig::from(&settings);
    // Only our own child is ever stopped. Whatever else answers on the port
    // (a host the user started, another app) is reported, never killed.
    let had_child = state.dsh_host.kill_spawned();
    for _ in 0..STOP_SETTLE_ATTEMPTS {
        if matches!(probe_describe(&cfg.origin).await, ProbeOutcome::Down(_)) {
            return Ok(OkResult { ok: true });
        }
        sleep(STOP_SETTLE_INTERVAL).await;
    }
    Err(if had_child {
```

</details>

#### 缺口

- 未跨系统验证。
  **影响**：不确定退出耗时和误判率。
  **进一步探讨**：分别统计自启和外接宿主的状态判断。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
