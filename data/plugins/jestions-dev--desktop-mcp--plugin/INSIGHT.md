# Desktop MCP

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a2233d1](https://github.com/Jestions-dev/Desktop-MCP/tree/a2233d112a275b565112a42b1af667cf29fc33e0/plugin)

<!-- BEGIN META -->
[![GitHub ★ 85](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=85&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jestions-dev/Desktop-MCP) [![npm 30d 687](https://img.shields.io/static/v1?label=npm+30d&message=687&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-mcp) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-mcp)
<!-- END META -->

> **功能**：DSH 子包将 Windows 桌面 MCP 配置成 profile 可管理的本机服务。

> **亮点**：将外部服务接线与重连参数做成可复用 DSH 子包。[Q01](#research-q01)

> **主要限制**：宿主启动与服务连通各有状态；截图和 UIA 进入工具回执会影响保密范围。[Q02](#research-q02)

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
  - [Q01 · 安装子包后，Windows 测试人员从哪得到截图与窗口数据？](#detail-section-11)
  - [Q02 · 配置已载入时，怎样区分桌面服务可用和宿主仍然可用？](#detail-section-12)
  - [Q03 · 如何比较手配 MCP、人工截图与插件接入的实际价值？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：Windows 测试人员需要在 DSH 会话观察自有临时应用的截图和控件结构。

偶发观察用 Windows 人工截图与控件核对，熟悉 MCP 的人员可手工为各 profile 配同一 Python 服务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 截图和可访问性树 | Windows 测试桌面、服务可用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| Windows 和 Python 3.10+ | 是 | 本机服务与 Win32/UIA | 工具无法使用 |
| DSH MCP 客户端 | 是 | 加载补丁与 stdio 通信 | 回人工观察 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 测试人员使用隔离机器及合成内容 | 无真实账户和私密窗口 |
| 确认 | 对照工具列表和位图内容 | 与人工截图一致 |
| 恢复 | 检查服务不可用时宿主状态 | 退出临时 profile 后回人工观察 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Windows 测试机和 Python | 准备依赖及合成窗口 | 部署时间未测 |
| 持续 | 版本兼容与桌面数据审查 | 重复核验工具输出 | 成功率及维护工时未测 |
| 恢复 | 等待有限重连 | 退回人工观察并复核 | 恢复耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 重复接线 | 补丁可复用 | 配置耗时尚未测 |
| 本机观察 | 工具返回文本和 PNG | 模型辨识准确率未知 |

> **思考**：宿主启动与服务连通各有状态；截图和 UIA 进入工具回执会影响保密范围。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将外部服务接线与重连参数做成可复用 DSH 子包。[Q01](#research-q01)

MCP 工具表及调用分发由仓库根 Python 承担；DSH 补丁配置 UTF-8、超时和有限重连。

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主启动与服务连通各有状态；截图和 UIA 进入工具回执会影响保密范围。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅对离线合成窗口做观察对照，结果未核实前保留人工检查。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 Cordis 接线及工具协议；尚未安装或验证真实 Windows 运行。

- 已检查：作者 README、包清单、源码路径 plugin/package.json、plugin/cordis.patch.yml、desktop_mcp/server.py、desktop_mcp/tools.py、pyproject.toml 及固定范围 inventory；组件：plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子目录 plugin 与它显式引用的 Python 服务。Windows 原生输入、外部业务应用与实际模型使用未在本轮验证。
- 下一步：隔离 Windows 对照测试、确认错误回执与模型收到的内容。

**分析版本**

- **仓库**：[Jestions-dev/Desktop-MCP](https://github.com/Jestions-dev/Desktop-MCP)
- **版本号**：1.2.1（[固定提交 a2233d1](https://github.com/Jestions-dev/Desktop-MCP/tree/a2233d112a275b565112a42b1af667cf29fc33e0)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：统一解释器后，多 profile 采用补丁可减少重复配置。[Q03](#research-q03)

隔离 Windows 对照测试、确认错误回执与模型收到的内容。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 127 | — | — | 821 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Jestions-dev/Desktop-MCP/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Jestions-dev/Desktop-MCP/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Jestions-dev/Desktop-MCP/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Windows 测试人员能否在 DSH 工具表找到本机桌面观察入口，并确认启动异常时原工作流仍可用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装子包后，Windows 测试人员从哪得到截图与窗口数据？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护多套 Windows 隔离测试 profile 的开发者，每次验收会重复核对临时自有应用的窗口内容和控件命名。原先可人工截图、查看可访问性报告，或为每套 profile 手配同一 MCP 进程。通过补丁安装，DSH MCP 客户端按约定运行本机服务。服务的工具表与调用分发支持文本、可选 PNG。合格结果是在 DSH 工具表看到预期来源，从仅显示合成标识的自有窗口取得相同文字与图片，并能辨认工具异常时宿主仍在运行。Python 目录用于核对实际依赖，工程统计限 plugin。实际对照未执行。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/package.json:26-33](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/plugin/package.json#L26-L33)

子包声明 Cordis 补丁和分发名。

```text
  "engines": {
    "node": ">=22"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

**依据 2 · 源码核查**：[plugin/cordis.patch.yml:26-48](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/plugin/cordis.patch.yml#L26-L48)

补丁实际插入官方 MCP 客户端，绑定本机子进程和恢复策略。

<details>
<summary>查看原文（23行）</summary>

```text
- insert:
    - id: desktop-mcp-bridge
      name: "@deepseek-ai/dsh-mcp-client"
      config:
        # 工具名前缀：desktop_screenshot / desktop_uia_snapshot / …
        serverName: desktop
        transport: stdio
        command: python
        args:
          - "-m"
          - "desktop_mcp.server"
        env:
          PYTHONIOENCODING: "utf-8"
        # 截屏、UIA 树遍历、拖动这类操作本来就慢，给足时间
        toolCallTimeoutMs: 120000
        # 缺 Python / 缺依赖时不要让整个 profile 起不来：
        # 界面上只会显示这个服务器连不上，DSH 本身照常启动
        failOnStartupError: false
        reconnect:
          enabled: true
          initialDelayMs: 500
          maxDelayMs: 30000
          maxAttempts: 10
```

</details>

**依据 3 · 源码核查**：[desktop_mcp/server.py:127-144](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/desktop_mcp/server.py#L127-L144)

本机服务实际调用分发并生成 MCP 图片内容。

<details>
<summary>查看原文（18行）</summary>

```text
            elif method == "tools/list":
                ok(rid, {"tools": T.list_tools()})

            elif method == "tools/call":
                name = params.get("name", "")
                targs = params.get("arguments") or {}
                text, is_err, images = T.call_tool_ex(name, targs)
                content: list[dict] = [{"type": "text", "text": text}]
                for png in images:
                    content.append({
                        "type": "image",
                        "data": base64.b64encode(png).decode("ascii"),
                        "mimeType": "image/png",
                    })
                result = {"content": content}
                if is_err:
                    result["isError"] = True
                ok(rid, result)
```

</details>

**依据 4 · 源码核查**：[desktop_mcp/tools.py:1016-1037](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/desktop_mcp/tools.py#L1016-L1037)

工具名映射到服务器处理函数。

<details>
<summary>查看原文（22行）</summary>

```text
_DISPATCH = {
    "desktop_screenshot": t_screenshot,
    "desktop_click": t_click,
    "desktop_type": t_type,
    "desktop_press": t_press_keys,
    "desktop_move": t_move,
    "desktop_drag": t_drag,
    "desktop_scroll": t_scroll,
    "desktop_list_windows": t_list_windows,
    "desktop_foreground_window": t_get_foreground,
    "desktop_focus_window": t_focus_window,
    "desktop_measure_window": t_measure_window,
    "desktop_wait": t_wait,
    "desktop_highlight": t_highlight,
    "desktop_click_human": t_click_human,
    "desktop_frame_start": t_frame_start,
    "desktop_frame_stop": t_frame_stop,
    "desktop_frame_status": t_frame_status,
    "desktop_uia_snapshot": t_snapshot,
    "desktop_uia_click": t_click_node,
    "desktop_uia_set_value": t_set_value,
    "desktop_uia_focus": t_focus_node,
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 配置已载入时，怎样区分桌面服务可用和宿主仍然可用？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

项目要求 Windows 与 Python 3.10+，当前解释器还必须实际能导入服务及依赖。补丁将启动错误设成不阻断宿主并安排有限重连，客户端的实际错误显示与恢复时延要通过宿主验证。stdio 响应可承载 PNG，截图与窗口信息会进入模型工具结果，需确认模型可见性与保留范围。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/cordis.patch.yml:29-48](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/plugin/cordis.patch.yml#L29-L48)

设置解析、超时、非阻断启动及重连参数。

<details>
<summary>查看原文（20行）</summary>

```text
      config:
        # 工具名前缀：desktop_screenshot / desktop_uia_snapshot / …
        serverName: desktop
        transport: stdio
        command: python
        args:
          - "-m"
          - "desktop_mcp.server"
        env:
          PYTHONIOENCODING: "utf-8"
        # 截屏、UIA 树遍历、拖动这类操作本来就慢，给足时间
        toolCallTimeoutMs: 120000
        # 缺 Python / 缺依赖时不要让整个 profile 起不来：
        # 界面上只会显示这个服务器连不上，DSH 本身照常启动
        failOnStartupError: false
        reconnect:
          enabled: true
          initialDelayMs: 500
          maxDelayMs: 30000
          maxAttempts: 10
```

</details>

**依据 2 · 源码核查**：[pyproject.toml:8-29](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/pyproject.toml#L8-L29)

服务平台与 Python 依赖。

<details>
<summary>查看原文（22行）</summary>

```text
description = "给 agent 用的桌面操作 MCP 服务器（Windows）：看屏幕、点鼠标、敲键盘、管窗口"
readme = "README.md"
requires-python = ">=3.10"
license = { text = "MIT" }
keywords = ["mcp", "desktop", "automation", "windows", "agent"]
classifiers = [
    "Development Status :: 4 - Beta",
    "Environment :: Win32 (MS Windows)",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Operating System :: Microsoft :: Windows",
    "Programming Language :: Python :: 3",
    "Topic :: Software Development :: User Interfaces",
]

# 运行时只依赖两个纯 Python 库：
#   mss    —— 全屏截图（比 PIL.ImageGrab 快，支持多显示器）
#   Pillow —— 图像缩放与编码成 PNG
# win32_input / win32_window 是 ctypes 直接调 user32，零依赖。
# 观察框的 Electron 运行时另算（见 README「便携版」一节）。
dependencies = [
    "mss>=9.0",
```

</details>

**依据 3 · 源码核查**：[desktop_mcp/server.py:130-144](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/desktop_mcp/server.py#L130-L144)

文本及 PNG 工具回执。

<details>
<summary>查看原文（15行）</summary>

```text
            elif method == "tools/call":
                name = params.get("name", "")
                targs = params.get("arguments") or {}
                text, is_err, images = T.call_tool_ex(name, targs)
                content: list[dict] = [{"type": "text", "text": text}]
                for png in images:
                    content.append({
                        "type": "image",
                        "data": base64.b64encode(png).decode("ascii"),
                        "mimeType": "image/png",
                    })
                result = {"content": content}
                if is_err:
                    result["isError"] = True
                ok(rid, result)
```

</details>

#### 缺口

- DSH 目标版本中的工具可见性和故障回执尚未运行确认。
  **影响**：仅能确认补丁语义与服务返回格式，无法承诺用户可观察恢复。
  **进一步探讨**：用缺失服务的临时 profile 验证启动页和工具表，再恢复干净解释器对比。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何比较手配 MCP、人工截图与插件接入的实际价值？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：统一的解释器准备好以后，补丁可减少多 profile 抄写配置的时间。首次准备仍需 Windows 环境、Python 与依赖、DSH 兼容性和合成标识页面。持续成本是解释器升级、DSH 兼容和桌面输出的隐私复核；失败恢复开销包括等待重连、检查工具列表及回人工观察。隔离机由同一人员分别执行人工截图、手配同一 MCP、加载插件三条路径，测首个正确回执时间、下一次重复交付时间和服务不可用时的恢复时间。统计周期、成功率、图片附带信息及维护工时均未测；一旦回执包含额外桌面信息立即停止。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/cordis.patch.yml:26-48](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/plugin/cordis.patch.yml#L26-L48)

可复用的绑定和失败策略。

<details>
<summary>查看原文（23行）</summary>

```text
- insert:
    - id: desktop-mcp-bridge
      name: "@deepseek-ai/dsh-mcp-client"
      config:
        # 工具名前缀：desktop_screenshot / desktop_uia_snapshot / …
        serverName: desktop
        transport: stdio
        command: python
        args:
          - "-m"
          - "desktop_mcp.server"
        env:
          PYTHONIOENCODING: "utf-8"
        # 截屏、UIA 树遍历、拖动这类操作本来就慢，给足时间
        toolCallTimeoutMs: 120000
        # 缺 Python / 缺依赖时不要让整个 profile 起不来：
        # 界面上只会显示这个服务器连不上，DSH 本身照常启动
        failOnStartupError: false
        reconnect:
          enabled: true
          initialDelayMs: 500
          maxDelayMs: 30000
          maxAttempts: 10
```

</details>

**依据 2 · 源码核查**：[desktop_mcp/tools.py:930-941](https://github.com/Jestions-dev/Desktop-MCP/blob/a2233d112a275b565112a42b1af667cf29fc33e0/desktop_mcp/tools.py#L930-L941)

服务声明 UIA 可读范围及局限。

<details>
<summary>查看原文（12行）</summary>

```text
    {
        "name": "desktop_uia_snapshot",
        "description": "【UIA 那一腿】抓无障碍树，把窗口里的控件列成**纯文本**：类型、名字、位置，"
                       "以及能不能点/写/勾。**比截图省 token 且不用猜坐标** —— "
                       "原生程序（资源管理器、设置、对话框）树很全，优先用它；"
                       "Electron/Chromium（DSH 自己、VSCode、浏览器）常常只给窗框那几个按钮，"
                       "那种窗口继续用 desktop_screenshot。\n"
                       "window：标题关键词 / hwnd / 不传=前台窗口。max_depth 默认 6，max_nodes 默认 300。",
        "inputSchema": {"type": "object", "properties": {
            "window": {"type": ["string", "integer"], "description": "标题关键词或 hwnd；不传=前台窗口"},
            "max_depth": {"type": "number", "description": "最大深度，默认 6，上限 16"},
            "max_nodes": {"type": "number", "description": "最多几个节点，默认 300，上限 2000"},
```

</details>

#### 缺口

- 安装与核对耗时及误入回执的桌面信息尚缺实测。
  **影响**：无法证明日常使用优于人工观察，真实桌面信息可能扩大数据范围。
  **进一步探讨**：以离线合成窗口重复对照并同时记录收到的 PNG 与文本内容。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
