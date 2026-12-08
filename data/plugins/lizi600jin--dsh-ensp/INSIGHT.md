# DSH eNSP

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[b632f9f](https://github.com/lizi600jin/dsh-ensp/tree/b632f9f366dd319d0b3ff351ec222cf1a31585de)

<!-- BEGIN META -->
[![GitHub ★ 308](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=308&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lizi600jin/dsh-ensp) [![npm 30d 5,798](https://img.shields.io/static/v1?label=npm+30d&message=5%2C798&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ensp) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ensp)
<!-- END META -->

> **功能**：为 DSH 提供 eNSP 模拟拓扑生成、设备启动、配置记录和实验验收报告。

> **亮点**：把拓扑、设备准备和有断言的验收接成有中间回执的任务，在重复课堂实验里更易查找失败阶段。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：配置可能部分生效，已开模拟器或已生成报告不代表实验通过。运行需要预先确认教育环境隔离与授权。[Q02](#research-q02)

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
  - [Q01 · 教学模拟需要反复重建拓扑时，插件交付的中间结果是什么？](#detail-section-11)
  - [Q02 · 能否把脚本下发成功或模拟器窗口已打开视为教学验收通过？](#detail-section-12)
  - [Q03 · 什么样的课堂实验值得小范围试用，怎样判断报告能降低复核负担？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合在已授权的 Windows eNSP 教学模拟环境重复建设拓扑和检查实验结果。

教师或学员在模拟器中手工重建拓扑和记录结果，再整理报告。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 拓扑生成与读取 | 复用教学样例 | 使用授权隔离环境 |
| 模拟设备状态记录 | 查看逐台启动和配置 | 失败后核对可能已应用的部分 |
| 实验验收 | 检查教学条件并报告 | 无断言仍未验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Windows DSH 与工具服务 | 是 | 挂载模型工具 | 不会进入有效运行 |
| 隔离 eNSP 教学环境 | 是 | 启动和核对合法模拟 | 只看拓扑材料，不做更改 |
| 可恢复快照与明确断言 | 试用前提 | 核对目标和结果 | 不把未验证当通过 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 教师确认授权、快照及样例 | 隔离环境可重建 |
| 复核 | 查看阶段状态和设备匹配 | 发现未知设备时停止 |
| 验收 | 对照全部必需断言 | 未验证不计通过 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Windows 与模拟设备资源 | 准备合法镜像与课例 | 时间未知 |
| 持续 | 模拟设备与文件存储 | 核对目标及实验结果 | 资源与成本未测 |
| 失败恢复 | 可能需还原快照 | 检查部分应用和异常报告 | 实机恢复未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可重复实验 | 阶段记录与设备状态 | 固定宿主兼容 |
| 验收闭环 | 记录有断言、失败与未验证 | 实际课堂效率 |

> **思考**：配置可能部分生效，已开模拟器或已生成报告不代表实验通过。运行需要预先确认教育环境隔离与授权。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把拓扑、设备准备和有断言的验收接成有中间回执的任务，在重复课堂实验里更易查找失败阶段。[Q01](#research-q01) [Q02](#research-q02)

编排层对开放、启动、应用和验证形成独立回执，保留失败之前的结果；流程失败不是可逆事务。

<a id="detail-section-5"></a>

### 1.4 主要限制

配置可能部分生效，已开模拟器或已生成报告不代表实验通过。运行需要预先确认教育环境隔离与授权。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在已核实授权、隔离且可还原的教学模拟内试用。复杂设备状态无法对应时先手工核对，不继续自动改动。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持阶段与断言模型。没有执行模拟或确认宿主兼容，教学收益未实测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/dsh/index.mjs、src/core/workflow.mjs、src/core/provision.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对合法隔离教学模拟，未运行 Windows、设备或正常网络实验，不评估其他部署目标。
- 下一步：在授权离线实验快照比对设备就绪、部分配置失败和无断言三种判断，保留原始报告。

**分析版本**

- **仓库**：[lizi600jin/dsh-ensp](https://github.com/lizi600jin/dsh-ensp)
- **版本号**：1.0.0（[固定提交 b632f9f](https://github.com/lizi600jin/dsh-ensp/tree/b632f9f366dd319d0b3ff351ec222cf1a31585de)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在报告中并列实际结果、教学预期和未验证状态，可能减少老师反查实验步骤的时间。[Q03](#research-q03)

在授权离线实验快照比对设备就绪、部分配置失败和无断言三种判断，保留原始报告。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3829 | — | — | 35891 |
| .mjs | source | 38 | 19710 | 15248 | 3238 | — |
| .mjs | test | 4 | 3527 | 2859 | 359 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/lizi600jin/dsh-ensp/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lizi600jin/dsh-ensp/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在授权隔离的 Windows 教学模拟中，插件能否把拓扑、就绪、配置结果和验收连成可复核的流程？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 教学模拟需要反复重建拓扑时，插件交付的中间结果是什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面向已有合法 eNSP 实验环境、反复恢复两台主机与交换设备拓扑的学员和教师。原流程手工排布设备、记录连接，在模拟器里验证并写实验报告。插件按包的 Windows 约束挂载模型工具，并让工作流可以从已授权的拓扑输入生成或重新读取文件，再执行环境检查、打开模拟器并查看设备就绪。每一阶段返回结构状态，包括拓扑摘要、机型支持与就绪设备；环境不满足时明确失败。价值是让多次同实验有可比较的阶段数据，不是替代学习者对于地址、拓扑与验收目标的判断。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:16-18](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/README.md#L16-L18)

作者定位是模拟拓扑到验收报告。

```text
# dsh-ensp

面向华为 **eNSP** 与 **eNSP Pro** 的全自动化工具。生成/部署拓扑、启动设备、按顺序下发配置、自动收敛验收并输出 Word 交付报告。
```

**依据 2 · 源码核查**：[package.json:74-80](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/package.json#L74-L80)

DSH bundle 声明 Windows。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml",
      "platforms": [
        "win32"
      ]
    }
```

**依据 3 · 源码核查**：[src/dsh/index.mjs:1400-1417](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/dsh/index.mjs#L1400-L1417)

宿主工具实际注册，缺少工具服务则停止。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx) {
  const tools = ctx.tools
  if (!tools?.register) {
    console.warn('[dsh-ensp] tools service unavailable; plugin inactive')
    return
  }

  for (const spec of TOOL_SPECS) {
    add(tools, {
      name: spec.name,
      description: spec.description,
      // A private copy per front end: `add()` and the schema helpers walk these
      // nodes, so the two tables must never share one object graph.
      parameters: structuredClone(spec.params),
      output: OUTPUTS[spec.name],
      execute: EXEC[spec.name],
    })
  }
```

</details>

**依据 4 · 源码核查**：[src/core/workflow.mjs:398-435](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L398-L435)

写入或读取拓扑，记录支持性和环境失败。

<details>
<summary>查看原文（38行）</summary>

```text
      await writeTopology(topoPath, topo)
      const support = fn.checkTopologySupport(topo)
      phases.topology = {
        action: 'built',
        path: topoPath,
        ...summarise(topo),
        ...(scenario && hasLab(scenario) ? { scenario, addressing: labAddressing(scenario), deviceSpecs: labDevices(scenario) } : {}),
        ...(support.ok ? {} : { unsupportedDevices: support.blocked }),
      }
    } else {
      topo = await readTopology(topoPath)
      const support = fn.checkTopologySupport(topo)
      phases.topology = {
        action: 'loaded',
        path: topoPath,
        ...summarise(topo),
        ...(support.ok ? {} : { unsupportedDevices: support.blocked }),
      }
    }
  } catch (error) {
    return fail('topology', error)
  }

  // Phase 2: Pre-flight doctor check
  if (!skipDoctor) {
    const doc = fn.doctor({ models: modelsOf(topo), deep: false })
    phases.doctor = {
      ok: doc.ok,
      failed: doc.failed,
      warned: doc.warned,
      checks: doc.checks,
    }
    if (!doc.ok) {
      const fixes = doc.checks
        .filter((c) => c.status === 'fail')
        .map((c) => `${c.id}: ${c.detail}${c.fix ? ` (${c.fix})` : ''}`)
        .join('; ')
      return fail('doctor', `environment preflight failed: ${fixes}`)
```

</details>

**依据 5 · 源码核查**：[src/core/workflow.mjs:450-474](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L450-L474)

设备就绪结果逐台记录，未就绪直接失败。

<details>
<summary>查看原文（25行）</summary>

```text
    try {
      const started = await fn.startAllDevices({
        devices: topo.devices,
        hwnd,
        perDeviceTimeoutMs,
        minimise: !keepWindow,
      })
      phases.start = {
        allReady: started.allReady,
        ready: started.ready,
        total: started.total,
        devices: started.devices.map((d) => ({
          name: d.name,
          port: d.port,
          ready: d.ready,
          prompt: d.prompt,
          waitedMs: d.waitedMs,
        })),
      }
      if (!started.allReady) {
        const down = started.devices.filter((d) => !d.ready).map((d) => d.name)
        return fail('start', `devices did not become ready: ${down.join(', ')}`)
      }
    } catch (error) {
      return fail('start', error)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 能否把脚本下发成功或模拟器窗口已打开视为教学验收通过？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

不行。设备需先可见且就绪，模拟器与控制台访问由本机环境和权限提供。发送的授权配置映射到本轮拓扑中已识别设备，逐条记录结果。设备中途报错时可能已有前序命令生效，工作流带失败行退出，没有据此统一回滚整个实验。后续验证是独立阶段：运行了检查但没有匹配判据时会保存未验证状态，失败另计。打开窗口、提交部分配置、生成文档都不表示检查通过。命令与文件会实质修改模拟状态，因此环境必须由用户预先确认隔离、授权和可恢复。固定源码没有在本轮证明真实宿主与任意镜像的兼容。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/workflow.mjs:479-513](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L479-L513)

配置按当前拓扑和已知模拟设备进行映射。

<details>
<summary>查看原文（35行）</summary>

```text
  const consoles = new Map(topo.devices.filter((d) => d.comPort).map((d) => [d.name, d.comPort]))
  const targets = []

  if (usePresetConfig && scenario && hasLabConfig(scenario)) {
    for (const entry of labConfigs(scenario)) {
      const port = consoles.get(entry.device)
      if (port) targets.push({ device: entry.device, port, script: entry.script })
    }
  }

  if (configDir) {
    const dir = path.resolve(configDir)
    const files = (await readdir(dir)).filter((f) => /\.(cfg|txt)$/i.test(f))
    for (const file of files) {
      const device = file.replace(/\.(cfg|txt)$/i, '')
      const port = consoles.get(device)
      if (!port) continue
      const script = await readFile(path.join(dir, file), 'utf8')
      mergeTarget(targets, { device, port, script })
    }
  }

  if (Array.isArray(configs)) {
    for (const entry of configs) {
      if (!entry?.device) return fail('apply', 'each entry in configs array must include device and script')
      const port = consoles.get(entry.device)
      if (!port) return fail('apply', `no console port in topology for device "${entry.device}"`)
      mergeTarget(targets, { device: entry.device, port, script: String(entry.script ?? '') })
    }
  } else if (configs && typeof configs === 'object') {
    for (const [device, script] of Object.entries(configs)) {
      const port = consoles.get(device)
      if (!port) return fail('apply', `no console port in topology for device "${device}"`)
      mergeTarget(targets, { device, port, script: String(script) })
    }
```

</details>

**依据 2 · 源码核查**：[src/core/provision.mjs:179-220](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/provision.mjs#L179-L220)

每条记录输出和错误，部分成功后可能提前退出。

<details>
<summary>查看原文（42行）</summary>

```text
      const result = await session.exec(command, { timeoutMs: commandTimeoutMs })
      transcript.push({
        line,
        command,
        ok: result.ok,
        view: result.view,
        prompt: result.prompt,
        error: result.error,
        output: result.output.slice(-2000),
      })
      report({ phase: 'command', device, line, command, ok: result.ok, view: result.view })

      if (!result.ok && isIdempotentError(result.error)) {
        // Already in the requested state. Count it so the totals stay meaningful,
        // and keep the transcript honest about what the device actually said.
        applied += 1
        transcript[transcript.length - 1].skipped = 'already in the requested state'
        report({ phase: 'command', device, line, command, ok: true, skipped: true, view: result.view })
        continue
      }

      if (!result.ok) {
        if (stopOnError) {
          return {
            device,
            ok: false,
            applied,
            total: commands.length,
            failedAt: {
              line,
              command,
              error: result.error ?? 'command failed',
              output: result.output,
            },
            saved: false,
            transcript,
            durationMs: Date.now() - started,
          }
        }
      } else {
        applied += 1
      }
```

</details>

**依据 3 · 源码核查**：[src/core/workflow.mjs:516-539](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L516-L539)

记录逐设备结果并在失败时终止流程。

<details>
<summary>查看原文（24行）</summary>

```text
  if (targets.length) {
    const results = await fn.pushConfigMany({
      targets,
      concurrency,
      save: Boolean(save),
    })
    const okCount = results.filter((r) => r.ok).length
    phases.apply = {
      ok: okCount === results.length,
      configured: okCount,
      total: results.length,
      results: results.map((r) => ({
        device: r.device,
        ok: r.ok,
        applied: r.applied,
        total: r.total,
        saved: Boolean(r.saved),
        failedAt: r.failedAt,
      })),
    }
    if (okCount !== results.length) {
      const bad = results.filter((r) => !r.ok).map((r) => `${r.device} (line ${r.failedAt?.line}: ${r.failedAt?.error})`)
      return fail('apply', `configuration failed on: ${bad.join('; ')}`)
    }
```

</details>

**依据 4 · 源码核查**：[src/core/workflow.mjs:542-572](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L542-L572)

实际断言的通过、失败和未验证分别计。

<details>
<summary>查看原文（31行）</summary>

```text
  // Phase 5: Acceptance verification
  if (!skipVerify && (scenario || (checks && checks.length))) {
    try {
      const report = await fn.runAcceptance({
        id: scenario,
        checks,
        topology: topoPath,
        waitMs: verifyWaitMs,
      })
      phases.verify = {
        ok: report.ok,
        verified: report.ok !== null,
        source: report.source,
        passed: report.passed,
        failed: report.failed,
        unverified: report.unverified,
        total: report.total,
        results: report.results.map((r) => ({
          id: r.id,
          device: r.device,
          command: r.command,
          pass: r.pass,
          why: r.why,
          waitedMs: r.waitedMs,
        })),
      }
      if (report.ok === false) {
        return fail('verify', `${report.failed}/${report.total} acceptance checks failed`)
      }
    } catch (error) {
      return fail('verify', error)
```

</details>

**依据 5 · 源码核查**：[src/core/workflow.mjs:576-594](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L576-L594)

报告生成独立于配置和断言验证。

<details>
<summary>查看原文（19行）</summary>

```text
  // Phase 6: Optional Word report
  if (reportOut) {
    if (!scenario) {
      return fail('report', 'reportOut requires scenario id')
    }
    try {
      const rep = await fn.writeReport({
        id: scenario,
        topology: topoPath,
        out: path.resolve(reportOut),
        waitMs: verifyWaitMs,
      })
      phases.report = {
        path: rep.path,
        bytes: rep.bytes,
        verdict: rep.evidence.verdict,
      }
    } catch (error) {
      return fail('report', error)
```

</details>

#### 缺口

- 未见本轮固定 Windows 环境、宿主和镜像的真实模拟结果。
  **影响**：不能声明安全隔离、端接兼容性或断线恢复已成立。
  **进一步探讨**：使用受控离线模拟和独立快照，核对模拟器文件、窗口与授权设备。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么样的课堂实验值得小范围试用，怎样判断报告能降低复核负担？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

面向能重建相同隔离拓扑的教师，先让人工和插件分别在同一教学样例收集设备就绪、配置错误和预设检查的结果。应使用无外联、无生产连线和可恢复的实验快照，只比较完全一致的验收目标。可试验在报告中按每项结果保留对照预期与实际观察，独立提示未验证：若老师在同一失败样例能更早找到问题且学生仍需理解实验原理，才有复核收益。设备、窗口和拓扑对不上时停止，保留原始状态并手工确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/workflow.mjs:450-474](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L450-L474)

设备等待与失败经过独立判定。

<details>
<summary>查看原文（25行）</summary>

```text
    try {
      const started = await fn.startAllDevices({
        devices: topo.devices,
        hwnd,
        perDeviceTimeoutMs,
        minimise: !keepWindow,
      })
      phases.start = {
        allReady: started.allReady,
        ready: started.ready,
        total: started.total,
        devices: started.devices.map((d) => ({
          name: d.name,
          port: d.port,
          ready: d.ready,
          prompt: d.prompt,
          waitedMs: d.waitedMs,
        })),
      }
      if (!started.allReady) {
        const down = started.devices.filter((d) => !d.ready).map((d) => d.name)
        return fail('start', `devices did not become ready: ${down.join(', ')}`)
      }
    } catch (error) {
      return fail('start', error)
```

</details>

**依据 2 · 源码核查**：[src/core/workflow.mjs:551-565](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L551-L565)

可区分真通过与没有断言。

<details>
<summary>查看原文（15行）</summary>

```text
      phases.verify = {
        ok: report.ok,
        verified: report.ok !== null,
        source: report.source,
        passed: report.passed,
        failed: report.failed,
        unverified: report.unverified,
        total: report.total,
        results: report.results.map((r) => ({
          id: r.id,
          device: r.device,
          command: r.command,
          pass: r.pass,
          why: r.why,
          waitedMs: r.waitedMs,
```

</details>

**依据 3 · 源码核查**：[src/core/workflow.mjs:577-592](https://github.com/lizi600jin/dsh-ensp/blob/b632f9f366dd319d0b3ff351ec222cf1a31585de/src/core/workflow.mjs#L577-L592)

报告含固定输出路径与验收判断。

<details>
<summary>查看原文（16行）</summary>

```text
  if (reportOut) {
    if (!scenario) {
      return fail('report', 'reportOut requires scenario id')
    }
    try {
      const rep = await fn.writeReport({
        id: scenario,
        topology: topoPath,
        out: path.resolve(reportOut),
        waitMs: verifyWaitMs,
      })
      phases.report = {
        path: rep.path,
        bytes: rep.bytes,
        verdict: rep.evidence.verdict,
      }
```

</details>

#### 缺口

- 没有与人工教学相比的时间、耗用及失败恢复数据。
  **影响**：不能从代码推断课程效率或自动化验收质量。
  **进一步探讨**：同一授权拓扑采集一份通过样例与一份无断言样例，比较报告能否准确指出差异。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
