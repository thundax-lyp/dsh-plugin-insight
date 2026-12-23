# Enikk

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[9354675](https://github.com/gtt116/enikk/tree/935467501211924f320fabd1df60fd5f38f9fdfa)

<!-- BEGIN META -->
[![GitHub ★ 79](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=79&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gtt116/enikk)
<!-- END META -->

> **功能**：将 Windows 桌面自动化服务接入 DSH，提供列窗、观察和输入工具。

> **亮点**：[Q01](#research-q01) 把本地程序位置和超时策略装进配置包，免去逐项填写连接参数，沿用 Enikk 的窗口操作能力。

> **主要限制**：[Q03](#research-q03) 点击后连接断开，按钮可能已经生效。重新发送前，用户能从界面确认上一次结果吗？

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
  - [Q01 · 已经能用 Enikk 时，加载补丁省掉哪一步？](#detail-section-11)
  - [Q02 · 工具请求如何命中目标窗口？](#detail-section-12)
  - [Q03 · 超时是否意味着可以安全重试？](#detail-section-13)
  - [Q04 · 什么任务值得保留人工复核？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：Windows 用户希望在对话里操作只能通过图形界面访问的程序。

直接在桌面操作，或自行配置同一 MCP 服务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|窗口枚举|选择目标|需同会话|
|观察|检查画面|截图可能含隐私|
|点击|操作窗口|丢失响应后需核对|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|Windows 和同一交互会话|是|定位窗口|跨会话拒绝|
|DSH ^0.3.0-rc.4 与 MCP 客户端|声明要求|加载补丁|其他版本兼容未知|
|Enikk 可执行文件和运行中服务|是|提供桌面工具|启动或请求失败|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|用户开启桌面服务|确认程序路径|
|加载|维护者向当前配置添加包|检查能否列窗|
|执行|智能体观察测试窗口后点击|核对画面|
|验收|用户对照按钮计数|不确定即停止|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|本地安装占用未测|部署并核对程序|耗时未知|
|持续使用|截图和模型费用未知|逐次检查目标|取决于任务|
|失败恢复|重查资源未测|重新列窗和核对|撤回能力依赖应用|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|连接|预置命令|实际服务可用性|
|输入|检查窗口身份|目标控件是否正确|

> **思考**：[Q03](#research-q03) 点击后连接断开，按钮可能已经生效。重新发送前，用户能从界面确认上一次结果吗？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把本地程序位置和超时策略装进配置包，免去逐项填写连接参数，沿用 Enikk 的窗口操作能力。

串行请求和实例变更检测可减少过期句柄复用，但不验证应用内部业务状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 点击后连接断开，按钮可能已经生效。重新发送前，用户能从界面确认上一次结果吗？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅在演示桌面做单次点击，保留人工接管，避免处理真实订单。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实配置和本地请求代码。复核步骤的收益未经测试。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、pyinstaller_entry.py、enikk/__main__.py、enikk/mcp_server.py、enikk/automation_client.py、enikk/automation.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅静态核查适配器与部分桌面操作路径，未校验分发二进制。
- 下一步：比较正常连接和中断后的按钮增量，记录误点与接管次数。

**分析版本**

- **仓库**：[gtt116/enikk](https://github.com/gtt116/enikk)
- **版本号**：0.18.0（[固定提交 9354675](https://github.com/gtt116/enikk/tree/935467501211924f320fabd1df60fd5f38f9fdfa)）
- **版本日期**：2026-12-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可为结果未定的点击增加复核步骤，用可计数按钮比较重复操作和等待时间。

比较正常连接和中断后的按钮增量，记录误点与接管次数。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 10 | 889 | — | — | 6759 |
| .js | source | 5 | 2558 | 2293 | 118 | — |
| .md | test | 2 | 178 | — | — | 3482 |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/gtt116/enikk/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/gtt116/enikk/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 Windows 上让 DSH 操作窗口，如何确认输入确实落到了预期位置？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已经能用 Enikk 时，加载补丁省掉哪一步？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

Windows 用户反复在 DSH 中操作本地窗口时，可省去手写 MCP 客户端配置。补丁按环境变量或 Program Files 查找可执行文件，设置启动失败即报错，启动和调用超时分别为 30 秒、120 秒。安装清单只带补丁和展示资料，外部程序与桌面服务仍须另备。若已有同样 stdio 接线，新增价值主要是随配置分发，窗口能力来自 Enikk。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:178-186](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/README.md#L178-L186)

说明安装目标和常驻服务要求。

````text
### Use from DeepSeek Harness

This repository is also a [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) bundle. Add it to the profile that runs your agent (use `desktop` in place of `web` for the desktop app):

```powershell
dsh plugin --profile web add github:gtt116/enikk
```

The bundle connects Enikk's MCP server as `enikk`, so its tools appear as `mcp__enikk__windows_list`, `mcp__enikk__observe`, and so on. Start Enikk and keep the desktop service running first. The bundle starts `enikk.exe mcp` from `%ProgramFiles%\Enikk`; set `ENIKK_MCP_EXECUTABLE` to another `enikk.exe` path before starting DSH if Enikk is installed elsewhere.
````

**依据 2 · 源码核查**：[package.json:31-47](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/package.json#L31-L47)

发布范围和宿主版本约束。

<details>
<summary>查看原文（17行）</summary>

```text
  "files": [
    "cordis.patch.yml",
    "locale/*.json",
    "icon.png",
    "docs/DETAIL.md",
    "docs/DETAIL.zh.md",
    "docs/images/enikk-home-page.jpg",
    "screenshots.json"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "engines": {
    "dsh": "^0.3.0-rc.4"
  }
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:1-11](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/cordis.patch.yml#L1-L11)

本地命令与超时策略。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
    - id: enikk
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: enikk
        transport: stdio
        command: !!js "process.env.ENIKK_MCP_EXECUTABLE || (process.env.ProgramFiles || 'C:/Program Files') + '/Enikk/enikk.exe'"
        args: ['mcp']
        failOnStartupError: true
        startupTimeoutMs: 30000
        toolCallTimeoutMs: 120000
```

</details>

**依据 4 · 源码核查**：[pyinstaller_entry.py:30-32](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/pyinstaller_entry.py#L30-L32)

打包入口调用 main。

```text
from enikk.__main__ import main  # noqa: E402

sys.exit(main())
```

**依据 5 · 源码核查**：[enikk/__main__.py:192-202](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/__main__.py#L192-L202)

mcp 分支启动异步服务。

<details>
<summary>查看原文（11行）</summary>

```text
    if args.group == "mcp":
        try:
            from .mcp_server import serve

            asyncio.run(serve(args.home_dir))
        except KeyboardInterrupt:
            return 130
        except Exception:
            print("Enikk MCP server stopped unexpectedly.", file=sys.stderr)
            return 1
        return 0
```

</details>

**依据 6 · 源码核查**：[enikk/mcp_server.py:150-154](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/mcp_server.py#L150-L154)

标准流连接服务。

```text
async def serve(home_dir: str | None = None) -> None:
    with closing(AutomationClient(home_dir)) as client:
        server = create_server(client)
        async with stdio_server() as (read_stream, write_stream):
            await server.run(read_stream, write_stream, server.create_initialization_options())
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具请求如何命中目标窗口？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

先按标题或程序名列出可见窗口，智能体选择句柄并检查画面，再发起点击。服务端校验工具参数，串行交给本地客户端。客户端发现当前实例，核对 Windows 会话，实例变化后要求重新列窗。点击路由进入输入锁，激活目标并在动作前检查窗口和期限，再调用归一化点击。锁可避免同一控制器并发输入，但窗口区域未变时内部按钮仍可能换位，句柄正确不足以证明选中了正确控件。

#### 证据与依据

**依据 1 · 源码核查**：[enikk/mcp_server.py:99-111](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/mcp_server.py#L99-L111)

工具列表和参数校验。

<details>
<summary>查看原文（13行）</summary>

```text
    async def list_tools(ctx: ServerRequestContext, params: PaginatedRequestParams | None) -> ListToolsResult:
        return ListToolsResult(tools=tools)

    async def call_tool(ctx: ServerRequestContext, params: CallToolRequestParams) -> CallToolResult:
        started = monotonic()
        name = params.name
        if name not in _TOOLS:
            raise MCPError(code=INVALID_PARAMS, message="Unknown Enikk tool.")
        model, _ = _TOOLS[name]
        try:
            values = model.model_validate(params.arguments or {}).model_dump()
        except ValidationError:
            return _tool_result(AutomationError("INVALID_ARGUMENT", "Invalid tool arguments.").response())
```

</details>

**依据 2 · 源码核查**：[enikk/mcp_server.py:113-138](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/mcp_server.py#L113-L138)

映射操作并串行请求。

<details>
<summary>查看原文（26行）</summary>

```text
        include_image = False
        if name == "windows_list":
            group, command = "windows", "list"
        elif name == "observe":
            group = "observe"
            analyze = values.pop("analyze")
            include_image = values["include_image"]
            if not (analyze or include_image):
                return _tool_result(
                    AutomationError("INVALID_ARGUMENT", "Enable analysis or include an image.").response(),
                )
            command = "analyze" if analyze else "capture"
        else:
            group, command = "action", name.replace("_", "-")

        try:
            # Keep the socket exclusively owned until a dispatched exchange finishes.
            # Cancellation while waiting for the lock prevents dispatch.
            async with lock:
                response = await anyio.to_thread.run_sync(
                    partial(client.request, group, command, values, started=started,
                            before_send=anyio.from_thread.check_cancelled),
                )
        except AutomationError as exc:
            response = exc.response()
        return _tool_result(response, include_image=include_image)
```

</details>

**依据 3 · 源码核查**：[enikk/automation_client.py:36-39](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation_client.py#L36-L39)

构造请求。

```text
def http_request(group: str, command: str, params: dict) -> tuple[str, str, dict | None]:
    if group == "windows":
        return "GET", "/api/windows?" + urlencode(params), None
    return "POST", f"/api/{group}/{command}", params
```

**依据 4 · 源码核查**：[enikk/automation_client.py:100-122](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation_client.py#L100-L122)

检查实例与会话。

<details>
<summary>查看原文（23行）</summary>

```text
        deadline = started + request_timeout(command, params)
        runtime = discover(self._runtime_path)
        instance = (runtime["pid"], runtime["started"], runtime["port"], runtime["token"])
        if self._instance != instance:
            self.close()
            self._needs_window_list = self._instance is not None
            self._instance = instance
        protocol = _select_protocol(runtime)
        # Legacy daemons require their own published build identifier in this header.
        version = __version__
        if "protocols" not in runtime:
            legacy_version = runtime["version"]
            if legacy_version.isascii() and legacy_version.isprintable() and legacy_version.strip():
                version = legacy_version
        session = require_interactive_desktop()
        try:
            server_session = session_id(runtime["pid"])
        except Exception:
            raise AutomationError("ENIKK_UNAVAILABLE", "The Enikk process is unavailable.") from None
        if server_session != session:
            raise AutomationError("SESSION_UNAVAILABLE", "The client and Enikk must share a Windows session.")
        if self._needs_window_list and group != "windows":
            raise AutomationError("ENIKK_UNAVAILABLE", "Enikk restarted. List windows again before using a handle.")
```

</details>

**依据 5 · 源码核查**：[enikk/automation.py:53-59](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation.py#L53-L59)

枚举筛选。

```text
    def list_windows(self, filters: WindowFilters) -> dict:
        windows = self.controller.window_picker.enum_visible_windows(include_all=True)
        return {"windows": [
            window for window in windows
            if filters.title.casefold() in window["title"].casefold()
            and (not filters.exe or filters.exe.casefold() == window["exe"].casefold())
        ]}
```

**依据 6 · 源码核查**：[enikk/automation.py:333-347](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation.py#L333-L347)

请求映射至观察和点击。

<details>
<summary>查看原文（15行）</summary>

```text
    def list_windows(filters: Annotated[WindowFilters, Query()],
                     deadline: float = Depends(authenticate)) -> dict:
        return {"ok": True, "result": automation.list_windows(filters)}

    @router.post("/observe/capture")
    def capture(body: CaptureRequest, deadline: float = Depends(authenticate)) -> dict:
        return {"ok": True, "result": automation.observe("capture", body, deadline)}

    @router.post("/observe/analyze")
    def analyze(body: ObservationRequest, deadline: float = Depends(authenticate)) -> dict:
        return {"ok": True, "result": automation.observe("analyze", body, deadline)}

    @router.post("/action/click")
    def click(body: ClickRequest, deadline: float = Depends(authenticate)) -> dict:
        return {"ok": True, "result": automation.action("click", body, deadline)}
```

</details>

**依据 7 · 源码核查**：[enikk/automation.py:145-164](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation.py#L145-L164)

锁内检查和点击。

<details>
<summary>查看原文（20行）</summary>

```text
        inputs = self.controller.input
        hwnd = request.hwnd  # type: ignore[attr-defined]
        with self.controller.input_lock:
            if self.stopping.is_set() or monotonic() >= deadline:
                raise AutomationError("ACTION_FAILED", "Input expired while waiting for the controller.")
            target = self._target(hwnd, "ACTION_FAILED", activate=True)
            region, _ = target

            def guard() -> None:
                if (self.stopping.is_set() or monotonic() >= deadline
                        or self._target(hwnd, "ACTION_FAILED") != target):
                    raise AutomationError("ACTION_FAILED", "The target changed or the input expired.")

            guard()
            try:
                if name == "click":
                    result = inputs.click_normalized(
                        hwnd, request.x, request.y, activate=False, clicks=request.clicks,  # type: ignore[attr-defined]
                        backend=request.backend, duration_ms=request.duration_ms, guard=guard,  # type: ignore[attr-defined]
                    )
```

</details>

#### 缺口

- 窗口内部布局变化时的实际命中率未知。
  **影响**：可能点到其他操作。
  **进一步探讨**：在隔离演示窗口交换两个无副作用按钮，记录误点。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 超时是否意味着可以安全重试？

**研究主题**：缺陷与关键质疑、新假设与验证

#### 完整回答

不能仅凭超时重试。请求发出前已过期会直接返回；发出后响应丢失，客户端把输入标记为结果未定，不能排除动作已经生效。可在上层加入待核对状态，要求观察可见变化再放行下一次点击。用带计数的测试按钮分别模拟发送前过期与发送后丢包，比较重复点击和人工等待。若重试次数未降或延迟不可接受，就放弃自动放行。

#### 证据与依据

**依据 1 · 源码核查**：[enikk/automation_client.py:124-139](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation_client.py#L124-L139)

派发前两次检查剩余时间。

<details>
<summary>查看原文（16行）</summary>

```text
        expiry_code = {"action": "ACTION_FAILED", "observe": "CAPTURE_FAILED"}.get(group, "ENIKK_UNAVAILABLE")
        remaining = deadline - monotonic()
        if remaining <= 0:
            raise AutomationError(expiry_code, "The request expired before dispatch.")
        connection = self._connect(runtime["port"], remaining)
        remaining = deadline - monotonic()
        if remaining <= 0:
            raise AutomationError(expiry_code, "The request expired before dispatch.")
        assert connection.sock is not None
        method, endpoint, body = http_request(group, command, params)
        if before_send is not None:
            before_send()
        try:
            connection.sock.settimeout(remaining)
            connection.request(
                method, endpoint, body=json.dumps(body) if body is not None else None,
```

</details>

**依据 2 · 源码核查**：[enikk/automation_client.py:164-170](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation_client.py#L164-L170)

区分动作和查询失败。

```text
        except (OSError, http.client.HTTPException, ValueError):
            self.close()
            if group == "action":
                raise AutomationError(
                    "ACTION_UNCERTAIN", "Enikk's input response was lost. Observe before recovering.",
                ) from None
            raise AutomationError("ENIKK_UNAVAILABLE", "Could not read Enikk's response.") from None
```

**依据 3 · 源码核查**：[enikk/mcp_server.py:140-146](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/mcp_server.py#L140-L146)

指令要求先观察，不保证执行。

```text
    return Server(
        "enikk", version=__version__, on_list_tools=list_tools, on_call_tool=call_tool,
        instructions=(
            "List windows to discover handles, observe the intended window, act, and verify the result. "
            "Rediscover handles after reconnecting. Treat a cancelled or lost input response as uncertain. "
            "Observe the target and determine what happened before issuing another input."
        ),
```

#### 缺口

- 尚无待核对策略的对照结果。
  **影响**：无法估计阻塞代价。
  **进一步探讨**：记录单次正确增量的等待时间和重复次数。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么任务值得保留人工复核？

**研究主题**：效果与总成本、采用判断

#### 完整回答

已有本地服务、窗口内容可公开给模型且操作可撤回时，可用模拟表单观察。截图会进入工具响应，涉及敏感内容时应退出。以一次核对无误的表单操作为单位，计入启动程序、反复观察、图像处理和异常手查；若原来手工只需一次点击，复核可能更费时。无法确认结果就交回用户，重连先刷新句柄，不对不可逆提交放行。

#### 证据与依据

**依据 1 · 源码核查**：[enikk/mcp_server.py:68-82](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/mcp_server.py#L68-L82)

图像随响应输出，缺图会报错。

<details>
<summary>查看原文（15行）</summary>

```text
def _tool_result(response: dict, *, include_image: bool = False) -> CallToolResult:
    image = None
    if response["ok"] and (include_image or "jpeg" in response["result"]):
        result = response["result"].copy()
        jpeg = result.pop("jpeg", None)
        if include_image and (not isinstance(jpeg, str) or not jpeg):
            response = AutomationError("CAPTURE_FAILED", "The capture response had no JPEG.").response()
        else:
            response = {**response, "result": result}
            if include_image:
                image = ImageContent(type="image", data=jpeg, mime_type="image/jpeg")
    content: list[ContentBlock] = [TextContent(type="text", text=json.dumps(response, ensure_ascii=False))]
    if image is not None:
        content.append(image)
    return CallToolResult(content=content, structured_content=response, is_error=not response["ok"])
```

</details>

**依据 2 · 源码核查**：[enikk/automation_client.py:114-122](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation_client.py#L114-L122)

需共享交互桌面并处理重启。

```text
        session = require_interactive_desktop()
        try:
            server_session = session_id(runtime["pid"])
        except Exception:
            raise AutomationError("ENIKK_UNAVAILABLE", "The Enikk process is unavailable.") from None
        if server_session != session:
            raise AutomationError("SESSION_UNAVAILABLE", "The client and Enikk must share a Windows session.")
        if self._needs_window_list and group != "windows":
            raise AutomationError("ENIKK_UNAVAILABLE", "Enikk restarted. List windows again before using a handle.")
```

**依据 3 · 源码核查**：[enikk/automation_client.py:171-173](https://github.com/gtt116/enikk/blob/935467501211924f320fabd1df60fd5f38f9fdfa/enikk/automation_client.py#L171-L173)

成功列窗后解除重启限制。

```text
        if group == "windows" and response["ok"]:
            self._needs_window_list = False
        return response
```

#### 缺口

- 缺少与人工操作的耗时和模型支出对照。
  **影响**：无法主张节省。
  **进一步探讨**：对同一批测试表单分别记录用时和图像费用。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
