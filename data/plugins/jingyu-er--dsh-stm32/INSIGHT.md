# DSH STM32 固件工具

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d5e3d03](https://github.com/JingYu-er/dsh-stm32/tree/d5e3d0305bb606a444a924f2e548a01e5a99cee4)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JingYu-er/dsh-stm32) [![npm 30d 2,935](https://img.shields.io/static/v1?label=npm+30d&message=2%2C935&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-stm32) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-stm32)
<!-- END META -->

> **功能**：把 STM32 设备信息、工程生成、配置修改、构建和硬件调试接入 DSH。

> **亮点**：把单文件配置变更绑定到固定计划，从同一宿主报出构建与设备相关检查结果。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：配置回滚不涵盖生成代码和设备状态，后台任务提交和硬件写入各需补核最终结果。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 从 DSH 怎样进入建工程与编译，何时拒绝？](#detail-section-11)
  - [Q02 · 配置更新怎样保护现有工程？](#detail-section-12)
  - [Q03 · 试用范围、成本和硬件验收如何取舍？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在普通 STM32 开发板项目中反复配置、生成和编译的固件开发者，可用宿主工具处理前置检查与配置。

使用厂商配置工具、本地工程脚本及独立构建和探针工具。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工程准备 | 为支持的目标整理固件工程 | 依赖设备资产和路线工具 |
| 配置事务 | 核对与写入 .ioc | 只恢复配置文件 |
| 构建报告 | 查看编译状态与产物 | 后台提交需再读结果 |
| 硬件状态 | 检查烧录与验证回执 | 需匹配探针并独立验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 注入与本机工具链 | 构建必需 | 工具执行与编译 | 报告不可执行或被门禁拦截 |
| 设备资产 | 建工程必需 | 目标信息和模板 | 提前拒绝 |
| 真实开发板与探针 | 硬件验证必需 | 校验设备状态 | 无法形成设备运行结论 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认环境 | 开发者指定工程副本和 MCU | 设备信息及目标匹配 |
| 修改与构建 | 开发者审查计划并查最终构建输出 | 摘要、产物与任务状态一致 |
| 复核 | 开发者独立核对真实板卡 | 未确认时回到厂商工具 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 资产下载和设备成本未知 | 配置并运行同芯片探测 | 区分 HAL 与寄存器 |
| 持续使用 | 实际编译资源未知 | 审查计划与产物 | 未知节时 |
| 失败恢复 | 板卡恢复代价未知 | 回滚单文件并验证工程 | 设备状态需独立处理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 防止错版本配置 | 校验计划、备份和回读 | 多进程协作的一致性 |
| 构建 | 预检和最终状态分开 | 实际平台覆盖 |

> **思考**：配置回滚不涵盖生成代码和设备状态，后台任务提交和硬件写入各需补核最终结果。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把单文件配置变更绑定到固定计划，从同一宿主报出构建与设备相关检查结果。[Q01](#research-q01) [Q02](#research-q02)

配置计划绑定源与候选摘要，编译调用则通过独立门禁区分进入宿主后台和真实完成。

<a id="detail-section-5"></a>

### 1.4 主要限制

配置回滚不涵盖生成代码和设备状态，后台任务提交和硬件写入各需补核最终结果。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先对工程副本做配置和纯离线构建，核对最终报告再决定是否使用后续设备能力。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认目标预检、门禁与配置校验。尚未针对目标芯片运行构建或设备验证。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/tools/project-create.ts、src/tools/build.ts、src/tools/ioc-apply.ts、src/engine/ioc-plan.ts、src/tools/flash.ts、src/engine/flash.ts、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态核对宿主注册、配置、编译及普通开发板设备回执，未运行插件及硬件。
- 下一步：使用隔离项目复查过期计划、回滚和构建产物，比较手工路径。

**分析版本**

- **仓库**：[JingYu-er/dsh-stm32](https://github.com/JingYu-er/dsh-stm32)
- **版本号**：0.1.11（[固定提交 d5e3d03](https://github.com/JingYu-er/dsh-stm32/tree/d5e3d0305bb606a444a924f2e548a01e5a99cee4)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在配置和构建证据间加入目标和产物绑定，可能降低把旧固件当成本轮输出的错误。[Q03](#research-q03)

使用隔离项目复查过期计划、回滚和构建产物，比较手工路径。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 9 | 11971 | — | — | 271478 |
| .mjs | source | 12 | 2550 | 1911 | 514 | — |
| .js | source | 226 | 82089 | 73226 | 8544 | — |
| .ts | source | 165 | 62762 | 50459 | 8683 | — |
| .mjs | test | 108 | 27338 | 23699 | 1459 | — |
| .md | example | 1 | 25 | — | — | 459 |
| .mjs | example | 1 | 178 | 147 | 18 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/JingYu-er/dsh-stm32/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/JingYu-er/dsh-stm32/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/JingYu-er/dsh-stm32/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：面向 STM32 普通开发板的固件开发者能否把 .ioc 变更与构建验收交给 DSH 工具，同时保留回滚与硬件验证边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从 DSH 怎样进入建工程与编译，何时拒绝？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

对在 STM32 开发板上反复调整配置和编译的固件开发者，合格的第一阶段是得到正确目标芯片的工程与可核对构建回执。DSH apply 注册工程、配置、构建及调试工具，并记录工具事件。建工程先做目标目录预检，随后加载设备事实。HAL 分支依赖本机固件资产，初建工程和进一步生成代码是两步；寄存器分支使用模板与设备资产，可以进入普通构建。编译前工具解析项目路径和 subprocess，按默认门禁确认编译工具链，缺件可直接报告阻塞。宿主没有后台任务服务时采用直接构建；有后台任务且未选择前台时返回任务引用，需再读最终状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:98-127](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/index.ts#L98-L127)

活动记录与工作流工具注册。

<details>
<summary>查看原文（30行）</summary>

```text
export function apply(ctx: DshContext): void {
  // 工具注册走一层代理：每次调用记 start / ok / fail，调试台的事件流由此而来。
  const toolsCtx = instrumentContext(ctx);
  // 被环形缓冲挤出的事件按批落进证据目录（每会话一个目录）。
  const stopEventLog = startEventLog();
  const stopLog = (): void => {
    emitEvent({
      source: "system",
      kind: "lifecycle",
      status: "info",
      summary: "插件卸载，事件日志停止",
    });
    void stopEventLog();
  };

  registerEnvInstall(toolsCtx);
  registerDownload(toolsCtx);
  registerFirmwareInstall(toolsCtx);
  registerProjectCreate(toolsCtx);
  registerProjectExport(toolsCtx);
  registerCodePatch(toolsCtx);
  registerGenerate(toolsCtx);
  registerIocInspect(toolsCtx);
  registerIocPlan(toolsCtx);
  registerIocApply(toolsCtx);
  registerIocVerify(toolsCtx);
  registerBuild(toolsCtx);
  registerFlash(toolsCtx);
  registerDebugRun(toolsCtx);
  registerDebugSession(toolsCtx);
```

</details>

**依据 2 · 源码核查**：[src/tools/project-create.ts:200-220](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/tools/project-create.ts#L200-L220)

工具定义区分 HAL 和寄存器路线。

<details>
<summary>查看原文（21行）</summary>

```text
export function registerProjectCreate(ctx: DshContext): void {
  ctx.tools.register({
    name: PROJECT_CREATE_TOOL,
    description:
      "空目录 → 可编译的 STM32 工程骨架。route=hal（默认）：拷 CMake 工程文件、链接脚本、.ioc 与 .vscode，并从本机 CubeMX 固件包复制 Drivers/、startup、system（Core/ 的 C 源还要 stm32_generate 生成，要 CubeMX）。route=register：不用 CubeMX、不用固件包，CMSIS 设备头与启动文件从下载缓存取（第一次联网、之后复用），直接给出寄存器版 main.c，建完即可编译（需要 gcc/cmake/ninja）。寄存器版按内置资源 chips.json 覆盖 21 族：C0/F0/F1/F2/F3/F4/F7/G0/G4/H5/H7/L0/L1/L4/L4+/L5/U0/U3/U5/WBA/WL（时钟留复位默认，按族生成 GPIO；其余族会明确拒绝而不是猜文件名）。目标目录非空时默认拒绝。",
    parameters: {
      type: "object",
      additionalProperties: false,
      properties: {
        targetDir: { type: "string", description: "新工程目录（可以是还不存在的路径）。" },
        route: { type: "string", enum: ["hal", "register"], description: "hal（默认，要 CubeMX 固件包）或 register（寄存器版，不要 CubeMX）" },
        projectName: { type: "string", description: "工程名（C 标识符）；缺省取目录名。" },
        mcu: {
          type: "string",
          description:
            "芯片型号，例如 STM32F103C8T6 / STM32F401CBU6 / STM32G431CBT6（两条路线都吃）。route=hal：决定启动文件、设备宏与链接脚本（按 <DeviceId>_FLASH.ld 命名），缺省 STM32F103C8T6；route=register：从内置资源 chips.json 取这颗芯片的启动文件、设备头与设备宏，缺省 STM32F103C8T6。",
        },
        family: { type: "string", description: "只给族时写这里，例如 F1。route=register 需要芯片级启动文件名，所以只给族且不给 mcu 时会拒绝（同一族不同 line 的启动文件不同）；route=hal 给族即可。" },
        firmwarePackage: { type: "string", description: "CubeMX 固件包目录名，默认 STM32Cube_FW_F1_V1.8.7（只 route=hal 用）。" },
        cubeMxRoots: { type: "array", items: { type: "string" }, description: "STM32CubeMX 安装根目录候选（固件包在 <root>/Repository 下）；缺省用默认值/环境变量（只 route=hal 用）。" },
        envCheck: ENV_CHECK_SCHEMA,
```

</details>

**依据 3 · 源码核查**：[src/tools/project-create.ts:276-325](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/tools/project-create.ts#L276-L325)

目录预检优先，设备事实缺失时退出。

<details>
<summary>查看原文（50行）</summary>

```text
      // 先判目标目录能不能写，再谈"要不要装工具"：顺序反过来的话，用户会先被要求装 CubeMX，
      // 装完才发现目录非空（HAL 路线还可能发现里面有份 .ioc）——白折腾一趟。
      // 判定逻辑与引擎共用同一份（preflightTarget），不在这里另写一套。
      const refusal = preflightTarget({
        targetDir: args.targetDir,
        route,
        ...(args.projectName === undefined ? {} : { projectName: args.projectName }),
        ...(args.overwrite === undefined ? {} : { overwrite: args.overwrite }),
      });
      if (refusal !== null) {
        return {
          message: refusal,
          report: {
            ok: false,
            route,
            targetDir: args.targetDir,
            projectName: args.projectName ?? "",
            message: refusal,
            templateFiles: 0,
            driverFiles: 0,
            durationMs: 0,
            warnings: [refusal],
          },
        };
      }

      // 设备事实（型号 → 启动文件/设备宏/Flash/RAM）只从内置资源读：插件不再内置芯片表，
      // 第一次用在这里自动装一次（缓存命中时最坏只是几次 stat，不发网络请求）。
      const assets = await ensureAssets({ signal: exec.signal });
      if (!assets.ok) {
        const message =
          "设备事实还没就绪，型号 → 启动文件/设备宏/容量都算不出来：插件不再内置芯片表，这些事实只从内置资源读。" +
          assets.message;
        const blocked: ProjectReport = {
          ok: false,
          route,
          targetDir: args.targetDir,
          projectName: args.projectName ?? "",
          message,
          templateFiles: 0,
          driverFiles: 0,
          durationMs: 0,
          warnings: [message],
        };
        return { message, report: blocked };
      }

      // 门禁：两条路线要的东西不一样。
      //   register（寄存器版）建完就能编译 → 按 build 能力查 gcc/cmake/ninja。
      //   hal（默认）这一步**只拷文件**（CMake 工程文件 / 链接脚本 / Drivers），既不需要
```

</details>

**依据 4 · 源码核查**：[src/tools/build.ts:178-211](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/tools/build.ts#L178-L211)

构建依赖、前置门禁和前台报告。

<details>
<summary>查看原文（34行）</summary>

```text
      if (subprocess === undefined) return { mode: "report", jobId: "", message: "宿主缺少 subprocess 服务，无法编译" };
      const resolution = await resolveFirmwareDir(ctx, args.projectDir, exec);
      const projectDir = resolution.projectDir;
      // 门禁：编译前先确认这台机器有 gcc / CMake / Ninja。缺件且 envCheck=block 时连 cmake 都不起，
      // 免得用户在一屏 CMake 报错里找原因；warn 档只带一句警告继续。
      const gate = await ensureToolchain(ctx, {
        capability: "build",
        ...(args.binDirs === undefined ? {} : { binDirs: args.binDirs }),
        envCheck: args.envCheck,
        signal: exec.signal,
      });
      if (!gate.ok && gate.mode === "block") {
        const blocked = blockedReport(projectDir, gate);
        return { mode: "report", jobId: "", message: blocked.message, report: blocked };
      }
      const gateNote = gate.ok ? null : gate.message;
      // 编译本身不碰探针，但 openocd 常驻会让 ninja 的进程环境变复杂；先让会话让出来更稳。
      const released = await releaseProbeFor("stm32_build");
      const jobs = ctx.get<JobsService>("jobs");
      if (args.foreground === true || jobs === undefined) {
        const report = await runBuild(subprocess, {
          projectDir,
          ...(args.buildDir === undefined ? {} : { buildDir: args.buildDir }),
          ...(args.target === undefined ? {} : { target: args.target }),
          ...(args.clean === undefined ? {} : { clean: args.clean }),
          ...(args.reconfigure === undefined ? {} : { reconfigure: args.reconfigure }),
    ...(args.artifacts === undefined ? {} : { artifacts: args.artifacts }),
          ...(args.binDirs === undefined ? {} : { binDirs: args.binDirs }),
          ...(args.timeoutMs === undefined ? {} : { timeoutMs: args.timeoutMs }),
          signal: exec.signal,
        });
        if (gateNote !== null) report.notes.unshift(gateNote);
        if (released !== null) report.notes.push(released);
        if (resolution.note !== null) report.notes.push(resolution.note);
```

</details>

**依据 5 · 源码核查**：[src/tools/build.ts:218-248](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/tools/build.ts#L218-L248)

后台提交与最终状态。

<details>
<summary>查看原文（31行）</summary>

```text
        ...(exec.agent === undefined ? {} : { owner: exec.agent.id }),
        run: (handle: JobHandleForRun) => {
          if (gateNote !== null) handle.append(gateNote + "\n");
          // A35：后台模式也要看得到探针让出的说明。
          if (released !== null) handle.append(released + "\n");
          handle.append("开始编译：" + projectDir + "\n" + (resolution.note === null ? "" : resolution.note + "\n"));
          const done = runBuild(subprocess, {
            projectDir,
            ...(args.buildDir === undefined ? {} : { buildDir: args.buildDir }),
            ...(args.target === undefined ? {} : { target: args.target }),
            ...(args.clean === undefined ? {} : { clean: args.clean }),
            ...(args.reconfigure === undefined ? {} : { reconfigure: args.reconfigure }),
    ...(args.artifacts === undefined ? {} : { artifacts: args.artifacts }),
            ...(args.binDirs === undefined ? {} : { binDirs: args.binDirs }),
            ...(args.timeoutMs === undefined ? {} : { timeoutMs: args.timeoutMs }),
            signal: controller.signal,
            onProgress: (line) => handle.append(line + "\n"),
          }).then((report) => {
            handle.append("\n" + formatReport(report).join("\n") + "\n");
            return { status: report.ok ? ("completed" as const) : ("failed" as const), detail: report.message };
          });
          return {
            done,
            cancel: (reason?: string) => {
              handle.append("\n被取消：" + (reason ?? "用户停止") + "\n");
              controller.abort();
            },
          };
        },
      });
      return { mode: "job", jobId, message: "已在后台开始编译 " + projectDir + (resolution.note === null ? "" : "（" + resolution.note + "）") };
```

</details>

#### 缺口

- 宿主版本、平台和芯片组合未验证
  **影响**：可见注册不保证本机具备目标工具链
  **进一步探讨**：先在隔离目录运行同型号无硬件构建并检查最终日志和产物路径

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 配置更新怎样保护现有工程？

**研究主题**：贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

相较直接手改 .ioc 或重复点 CubeMX 配置，该组件先保存候选内容及计划。应用要求显式 planId，匹配现有内容和候选内容的摘要后备份，将候选通过临时文件替换并回读，校验异常时工具会尝试恢复。应用成功后补记新的配置基线，若写基线失败仍可返回配置已写入并带提示。手工回滚保存更新前文件，之后仍需重新生成依赖配置的代码。这个事务覆盖单个配置文件的校验与恢复，证据未显示同步控制 IDE 正在编辑的缓存或整个工程。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine/ioc-plan.ts:1791-1802](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/engine/ioc-plan.ts#L1791-L1802)

候选内容和源摘要生成计划标识。

<details>
<summary>查看原文（12行）</summary>

```text
  const candidateSha256 = sha256Hex(candidateText);
  const planId = sha256Hex(sourceSha256 + "\n" + candidateSha256).slice(0, 16);
  const paths = planPaths(projectDir, planId);
  mkdirSync(join(projectDir, STATE_DIR, "plans"), { recursive: true });
  writeFileSync(paths.candidatePath, candidateText, "utf8");

  const plan: IocPlan = {
    planId, createdAt: new Date().toISOString(), projectDir, iocPath,
    sourceSha256, candidateSha256, changes, warnings, notes,
    candidatePath: paths.candidatePath, planPath: paths.planPath,
  };
  writeFileSync(paths.planPath, JSON.stringify(plan, null, 1), "utf8");
```

</details>

**依据 2 · 源码核查**：[src/engine/ioc-plan.ts:1854-1916](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/engine/ioc-plan.ts#L1854-L1916)

摘要绑定、备份、改名和回读校验。

<details>
<summary>查看原文（63行）</summary>

```text
  writeFileSync(tmp, text, "utf8");
  renameSync(tmp, target);
}

export function applyIocPlan(request: { projectDir: string; planId: string }): IocApplyReport {
  const projectDir = resolve(request.projectDir);
  const empty: IocApplyReport = {
    ok: false, projectDir, iocPath: "", planId: request.planId, appliedChanges: 0,
    shaBefore: "", shaAfter: "", backupPath: "", warnings: [], notes: [], message: "",
  };
  const plan = loadPlan(projectDir, request.planId);
  if (plan === null) {
    return { ...empty, message: "没写入：找不到计划 " + request.planId + "（可能已被清理，请重新 plan）" };
  }
  const iocPath = resolve(plan.iocPath);
  if (!existsSync(iocPath)) return { ...empty, iocPath, message: "没写入：.ioc 不存在了：" + iocPath };

  const current = readFileSync(iocPath, "utf8");
  const currentSha = sha256Hex(current);
  if (currentSha !== plan.sourceSha256) {
    return {
      ...empty, iocPath, shaBefore: currentSha,
      message:
        "没写入：.ioc 在 plan 之后被改过（当前 SHA-256=" + currentSha.slice(0, 16) + "，plan 时=" + plan.sourceSha256.slice(0, 16) +
        "）。这是故意的保护——请重新 plan 确认新内容。",
    };
  }
  if (!existsSync(plan.candidatePath)) {
    return { ...empty, iocPath, shaBefore: currentSha, message: "没写入：候选文件不在了（" + plan.candidatePath + "），请重新 plan" };
  }
  const candidate = readFileSync(plan.candidatePath, "utf8");
  const candidateSha = sha256Hex(candidate);
  if (candidateSha !== plan.candidateSha256) {
    return { ...empty, iocPath, shaBefore: currentSha, message: "没写入：候选文件的 SHA-256 与 plan 时不一致（可能被手改），请重新 plan" };
  }

  // 第二道闸：候选内容也必须满足安全约束。
  const summary = summarizeIoc(candidate, iocPath);
  if (!summary.debug.serialWire || !summary.settings.keepUserCode) {
    return { ...empty, iocPath, shaBefore: currentSha, message: "没写入：候选 .ioc 不满足安全约束（Serial Wire 或 KeepUserCode），请重新 plan" };
  }

  const backupPath = backupIoc(projectDir, iocPath);
  writeFileAtomic(iocPath, candidate);
  const writtenSha = sha256Hex(readFileSync(iocPath, "utf8"));
  if (writtenSha !== plan.candidateSha256) {
    // 极端情况：写盘后哈希不一致 → 立刻回滚，别留半成品。
    writeFileAtomic(iocPath, current);
    return { ...empty, iocPath, shaBefore: currentSha, shaAfter: writtenSha, backupPath, message: "写入后校验失败，已自动回滚" };
  }

  const warnings: string[] = [...plan.warnings];
  const notes: string[] = [
    "备份：" + backupPath,
    "回滚：stm32_ioc_apply({ rollbackFrom: \"" + backupPath + "\" })",
  ];
  if (summary.warnings.length > 0) notes.push("改完后的 .ioc 仍有 " + String(summary.warnings.length) + " 条告警，可用 stm32_ioc_inspect 查看");
  notes.push("下一步：stm32_generate（CubeMX 会按新 .ioc 重写非 USER CODE 区，USER CODE 保活）");

  return {
    ok: true, projectDir, iocPath, planId: plan.planId, appliedChanges: plan.changes.length,
    shaBefore: currentSha, shaAfter: writtenSha, backupPath, warnings, notes,
    message: "已写入 " + String(plan.changes.length) + " 个键变化（备份在 " + backupPath + "）",
```

</details>

**依据 3 · 源码核查**：[src/tools/ioc-apply.ts:93-125](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/tools/ioc-apply.ts#L93-L125)

显式回滚与应用，以及额外的基线写入。

<details>
<summary>查看原文（33行）</summary>

```text
      if (args.rollbackFrom !== undefined && args.rollbackFrom !== "") {
        const rollback = rollbackIoc({ projectDir, backupFrom: args.rollbackFrom });
        return {
          message: rollback.message,
          mode: "rollback",
          ok: rollback.ok,
          projectDir: rollback.projectDir,
          iocPath: rollback.iocPath,
          planId: "",
          // 回滚没有"应用变更"这回事：原来记 rollback.ok ? 1 : 0 是拿数字编事实（审计 A18）。
          appliedChanges: 0,
          rolledBack: rollback.ok,
          shaBefore: rollback.shaBefore,
          shaAfter: rollback.shaAfter,
          backupPath: rollback.backupPath,
          warnings: [],
          notes: [...(rollback.ok ? ["回滚后建议 stm32_generate 重新生成，让代码与 .ioc 一致"] : []), ...extraNotes],
        };
      }
      const planId = args.planId ?? "";
      if (planId === "") {
        return {
          message: "没写入：必须带 planId（先 stm32_ioc_plan 拿到计划 ID）；要回滚请用 rollbackFrom。",
          mode: "apply", ok: false, projectDir, iocPath: "", planId: "", appliedChanges: 0, rolledBack: false,
          shaBefore: "", shaAfter: "", backupPath: "", warnings: [], notes: extraNotes,
        };
      }
      const applied = applyIocPlan({ projectDir, planId });
      // 写入成功后自动记一次基线：变更页的「基线」就是上一次写入的结果，不必人手点「记下当前配置」。
      if (applied.ok) {
        const snapshot = saveIocSnapshot(projectDir);
        if (snapshot.ok) extraNotes.push("已把写入后的 .ioc 记成新基线：" + snapshot.report.iocPath);
        else extraNotes.push("基线未更新：" + snapshot.error);
```

</details>

#### 缺口

- 未验证编辑器并发保存和恢复中断
  **影响**：不能保证并发与整个工程的一致性
  **进一步探讨**：在副本中人工改变文件后再次申请应用，核对拒绝；再验证回滚及重新生成

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 试用范围、成本和硬件验收如何取舍？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

有相匹配工具链的开发者可先用普通开发板的副本做离线配置与编译。首次需区分工程路线、主机工具及设备资产，持续维护要核对工作目录、目标和构建产物。烧录涉及真实设备，命令回执内分开给出 programmed 与 verified；某些后端的 ok 综合进程、写入及错误，源码不宜据此替代设备读回。设备配不上就退到厂商工具确认探针和配置。可比较将计划、应用、编译产物和目标信息绑定成一条证据后，是否减少拿旧产物继续调试的错误，与各手动工具的原流程对照；如果检测不到更多不一致或额外复核步骤太多，就没有采用依据。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/flash.ts:157-192](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/tools/flash.ts#L157-L192)

缺 subprocess、工具链和设备事实触发拒绝。

<details>
<summary>查看原文（36行）</summary>

```text
      if (subprocess === undefined) {
        const report = emptyReport("宿主缺少 subprocess 服务，无法烧录");
        return { message: report.message, report: flashReportForHost(report) };
      }
      const resolution = await resolveFirmwareDir(ctx, args.projectDir, exec);
      // 门禁：烧录只需要 openocd。缺件且 envCheck=block 时连 openocd 都不起，
      // 免得"探针被占 / 连不上"这类假象盖住真正的原因。
      const gate = await ensureToolchain(ctx, {
        capability: "flash",
        ...(args.binDirs === undefined ? {} : { binDirs: args.binDirs }),
        envCheck: args.backend === "cubeprogrammer" ? "off" : args.envCheck,
        signal: exec.signal,
      });
      if (!gate.ok && gate.mode === "block") {
        const blocked = blockedReport(resolution.projectDir, gate);
        return { message: blocked.message, report: flashReportForHost(blocked) };
      }
      let flashFactsNote = "";
      // 事实层门禁（2026-11-07 用户决定改成三态）：先自愈补书，再按「这颗芯片有没有
      // rm-topics 主题清单」判——有清单必须机检过（verified）才烧；没清单直接放行，
      // 载体照下、路径照报（族级判据过粗：已知问题是芯片级的，用户遇到问题即为该芯片建立 spec）。
      const mcu = mcuFromIoc(resolution.projectDir);
      const ensured = mcu === null ? null : await ensureFacts(mcu, process.env, { timeoutMs: 150_000, signal: exec.signal });
      const facts = ensured === null ? null : ensured.summary;
      if (ensured !== null && ensured.built.attempted) {
        flashFactsNote = (ensured.built.ok ? "facts 已自动补齐" : "facts 自动补齐没成功（不拦烧录，除非这颗芯片有主题清单）：" + ensured.built.message);
      }
      if (facts !== null && facts.hasSpec && !facts.verified && args.allowUnknownFacts !== true) {
        const blocked = emptyReport(
          "没烧：" + facts.line + " 有 rm-topics 主题清单但机检没过——这颗芯片的 RM 结论没被逐字核实，烧录后出现已知问题无人回退。修清单/重跑 build-facts，或传 allowUnknownFacts=true 强制烧。",
        );
        blocked.notes.push(...describeFacts(facts));
        return { message: blocked.message, report: flashReportForHost(blocked) };
      }
      // 探针只有一块：门禁通过后才让调试会话让出来（B16：缺件时不该把别人的探针收走）。
      const released = await releaseProbeFor("stm32_flash");
```

</details>

**依据 2 · 源码核查**：[src/engine/flash.ts:474-499](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/engine/flash.ts#L474-L499)

后端进程回执及写入和校验的判断。

<details>
<summary>查看原文（26行）</summary>

```text
  const outcome = await runStreaming(subprocess, {
    argv: args,
    cwd: projectDir,
    timeoutMs: request.timeoutMs ?? 120_000,
    ...(request.signal === undefined ? {} : { signal: request.signal }),
    onOutput: (stream, text) => {
      for (const line of text.split(/\r?\n/u)) {
        if (line.trim() !== "") request.onProgress?.(line.trim());
      }
    },
  });

  const log = outcome.stdout + "\n" + outcome.stderr;
  const verdict = parseFlashLog(log);
  const errors = [...verdict.errors];
  if (outcome.spawnError !== null) errors.push("openocd 启动失败：" + outcome.spawnError);
  if (outcome.timedOut) errors.push("超时（" + String(request.timeoutMs ?? 120_000) + " ms）：烧录没跑完");

  if (verdict.noise.length > 0) {
    notes.push(
      "openocd 成功路径上的 " + String(verdict.noise.length) + " 条 Error: 行按噪声处理（首条：" +
        (verdict.noise[0] ?? "") + "）",
    );
  }
  const ok = outcome.exitCode === 0 && outcome.spawnError === null && !outcome.timedOut && verdict.programmed && errors.length === 0;
  if (!ok && verdict.programmed && !verdict.verified) notes.push("写入成功但校验没过，建议重试或降低 adapter speed");
```

</details>

**依据 3 · 源码核查**：[src/engine/flash.ts:523-538](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/engine/flash.ts#L523-L538)

最终报告分别保存写入和校验状态。

<details>
<summary>查看原文（16行）</summary>

```text
    const usb = await usbDiagnosis(subprocess, request.signal);
    const extra = usbNoteFor(usb.kind, usb.detail);
    if (extra !== null) notes.push(extra);
  }

  const message = ok
    ? "烧录成功（" + ((Date.now() - startedAt) / 1000).toFixed(1) + " s" + (verdict.verified ? "，已校验" : "") + "）"
    : "烧录失败：" + (errors[0] ?? "openocd 退出码 " + String(outcome.exitCode));

  return {
    ok, projectDir, elfPath, elfSize, command, args, configs,
    durationMs: Date.now() - startedAt,
    ...(outcome.exitCode === null ? {} : { exitCode: outcome.exitCode }),
    programmed: verdict.programmed, verified: verdict.verified,
    probeError,
    errors, message, logTail: log.split(/\r?\n/u).slice(-25).join("\n"), notes,
```

</details>

**依据 4 · 源码核查**：[src/tools/build.ts:218-248](https://github.com/JingYu-er/dsh-stm32/blob/d5e3d0305bb606a444a924f2e548a01e5a99cee4/src/tools/build.ts#L218-L248)

后台排队和实际结果是两阶段。

<details>
<summary>查看原文（31行）</summary>

```text
        ...(exec.agent === undefined ? {} : { owner: exec.agent.id }),
        run: (handle: JobHandleForRun) => {
          if (gateNote !== null) handle.append(gateNote + "\n");
          // A35：后台模式也要看得到探针让出的说明。
          if (released !== null) handle.append(released + "\n");
          handle.append("开始编译：" + projectDir + "\n" + (resolution.note === null ? "" : resolution.note + "\n"));
          const done = runBuild(subprocess, {
            projectDir,
            ...(args.buildDir === undefined ? {} : { buildDir: args.buildDir }),
            ...(args.target === undefined ? {} : { target: args.target }),
            ...(args.clean === undefined ? {} : { clean: args.clean }),
            ...(args.reconfigure === undefined ? {} : { reconfigure: args.reconfigure }),
    ...(args.artifacts === undefined ? {} : { artifacts: args.artifacts }),
            ...(args.binDirs === undefined ? {} : { binDirs: args.binDirs }),
            ...(args.timeoutMs === undefined ? {} : { timeoutMs: args.timeoutMs }),
            signal: controller.signal,
            onProgress: (line) => handle.append(line + "\n"),
          }).then((report) => {
            handle.append("\n" + formatReport(report).join("\n") + "\n");
            return { status: report.ok ? ("completed" as const) : ("failed" as const), detail: report.message };
          });
          return {
            done,
            cancel: (reason?: string) => {
              handle.append("\n被取消：" + (reason ?? "用户停止") + "\n");
              controller.abort();
            },
          };
        },
      });
      return { mode: "job", jobId, message: "已在后台开始编译 " + projectDir + (resolution.note === null ? "" : "（" + resolution.note + "）") };
```

</details>

#### 缺口

- 固件工程的真实兼容性与返工时间未知
  **影响**：只支持对离线副本的有限试用
  **进一步探讨**：同板同项目比较手工和插件流程，先核对离线产物，再独立做受控硬件验收

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
