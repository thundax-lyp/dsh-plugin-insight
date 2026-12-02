# Agent Guard for DSH

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[3f1c5e7](https://github.com/mokuyoaxis/agent-guard/tree/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mokuyoaxis/agent-guard) [![npm 30d 2,711](https://img.shields.io/static/v1?label=npm+30d&message=2%2C711&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mokuyoaxis/agent-guard) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mokuyoaxis/agent-guard)
<!-- END META -->

> **功能**：为受覆盖的 DSH 工具加入破坏性操作防护、审批与恢复入口。

> **亮点**：[Q01](#research-q01) 补可回查的策略结论和隔离恢复。

> **主要限制**：[Q02](#research-q02) 缺守卫时宿主是否仍能执行？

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
  - [Q01 · 守卫给 DSH 的破坏性操作增加什么防护？](#detail-section-11)
  - [Q02 · 启动失败、拒绝与恢复如何区别？](#detail-section-12)
  - [Q03 · 何时值得观察，何时退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 受权工作区需要审查和恢复破坏性操作。

宿主已有审批及人工恢复。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件监听 | 受覆盖动作的防护判断 | 测试授权与覆盖范围需独立核对 |
| 模型工具 | 状态查询与恢复 | 测试授权与覆盖范围需独立核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 适配版本 DSH 与 shell 服务 | 是 | 接宿主事件 | 保留手工审批 |
| Python 策略核心 | 是 | 给出判断与恢复 | 不能启用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用已授权临时文件夹核对审批和恢复 | 与旧路径结果一致 |
| 退出 | 比较已授权有限样本恢复与人工流程 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 测试宿主、Python 与工作区 | 环境核对和对照 | 实际投入未测 |
| 退出 | 本地隔离记录与审计 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 补可回查的策略结论和隔离恢复。 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 缺守卫时宿主是否仍能执行？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 补可回查的策略结论和隔离恢复。

宿主拦截调用独立 Python 策略并暴露恢复工具。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 缺守卫时宿主是否仍能执行？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 比较已授权有限样本恢复与人工流程

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 adapters/dsh/cordis.patch.yml、adapters/dsh/lib/index.js、package.json、skills/delete-guard/scripts/restore.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[mokuyoaxis/agent-guard](https://github.com/mokuyoaxis/agent-guard)
- **版本号**：0.3.4（[固定提交 3f1c5e7](https://github.com/mokuyoaxis/agent-guard/tree/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 受覆盖操作可减少人工恢复时间。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 3 | 212 | 188 | 13 | — |
| .md | source | 102 | 19880 | — | — | 182613 |
| .js | source | 2 | 957 | 827 | 86 | — |
| .mjs | test | 4 | 1012 | 973 | 31 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mokuyoaxis/agent-guard/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/mokuyoaxis/agent-guard/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mokuyoaxis/agent-guard/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 守卫给 DSH 的破坏性操作增加什么防护？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件将受覆盖的宿主动作交给 Python 策略，返回继续、请求人工或拒绝。它还注册隔离区恢复，供操作者复查变更。相较只依靠会话指令，决策在真实宿主入口发生，但适用范围取决于实际装载和受覆盖工具。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:64-70](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/package.json#L64-L70)

根包声明独立 DSH 适配补丁

```text
  "dsh": {
    "engines": {
      "dsh": "0.1.5-rc.1 || 0.2.0-rc.2 || 0.2.1-alpha.4"
    },
    "bundle": {
      "patch": "./adapters/dsh/cordis.patch.yml"
    }
```

**依据 2 · 源码核查**：[adapters/dsh/cordis.patch.yml:22-29](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/cordis.patch.yml#L22-L29)

挂载适配器

```text
- insert:
    - id: agent_guard
      name: '@mokuyoaxis/agent-guard'
      config:
        repoRoot: ''
        defaultCwd: ''
        promptSection: true
        sectionOrder: 105
```

**依据 3 · 源码核查**：[adapters/dsh/lib/index.js:393-408](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L393-L408)

启动检查及未装载边界

<details>
<summary>查看原文（16行）</summary>

```text
export async function apply(ctx, config) {
  function refuseStartup(detail) {
    const code = config.readResultGuard ? "READ_GUARD_STARTUP_REFUSED" : "GUARD_STARTUP_FAILED";
    throw new Error(`[agent-guard] ${code}: ${detail} No guard hook or tools were registered. Other host tools may still run.`);
  }
  const shell = ctx.get ? ctx.get("shell") : undefined;
  if (shell === undefined) {
    refuseStartup("The shell service is unavailable.");
  }
  const systemPrompt = ctx.get ? ctx.get("systemPrompt") : undefined;
  const rt = buildRuntime(ctx, config, shell, systemPrompt);

  if (!fs.existsSync(path.join(rt.scriptsDir, "check.py"))) {
    refuseStartup("check.py was not found. Check the package or repoRoot setting.");
  }

```

</details>

**依据 4 · 源码核查**：[adapters/dsh/lib/index.js:528-551](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L528-L551)

策略结果交宿主继续、请求审批或拒绝

<details>
<summary>查看原文（24行）</summary>

```text
            "Use agent_guard_status for usage and GC commands.");
          return next();
        }
        const reasons = Array.isArray(verdict.reasons)
          ? verdict.reasons.join("; ")
          : "";
        if (verdict.decision === "ASK") {
          return {
            kind: "ask",
            reason:
              "[agent-guard] " +
              verdict.code +
              ": " +
              (verdict.explanation || reasons),
          };
        }
        return {
          kind: "deny",
          reason:
            "[agent-guard] BLOCKED [" +
            verdict.code +
            "] " +
            (verdict.explanation || "") +
            (reasons ? " (" + reasons + ")" : "") +
```

</details>

**依据 5 · 源码核查**：[adapters/dsh/lib/index.js:692-708](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L692-L708)

注册隔离区恢复工具

<details>
<summary>查看原文（17行）</summary>

```text
      ctx.tools.register(
        makeTool(
          "agent_guard_restore",
          "List quarantine transactions, or restore one by txid. Refuses to overwrite an occupied origin path.",
          {
            txid: { type: "string", description: "Omit to list transactions." },
            cwd: CWD_PROP,
          },
          (args) => {
            if (!args.txid)
              return { script: "restore.py", argString: "list --json", workdir: args.cwd };
            return {
              script: "restore.py",
              argString: "restore " + rt.shQuote(args.txid) + " --json",
              workdir: args.cwd,
            };
          }
```

</details>

#### 缺口

- 无法运行真实宿主
  **影响**：保护覆盖与恢复成功率未知
  **进一步探讨**：用已授权临时文件夹核对审批和恢复

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动失败、拒绝与恢复如何区别？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

预检缺 shell 或 Python checker 时适配器拒绝启动，保护钩子不会就绪，宿主其他工具仍可能运行。正常安装后护栏结论交宿主，恢复另需选择记录并核真实文件；审计不能写入时应复查工作区。把运行中守卫与全局隔离区分。

#### 证据与依据

**依据 1 · 源码核查**：[adapters/dsh/lib/index.js:393-408](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L393-L408)

启动检查及未装载边界

<details>
<summary>查看原文（16行）</summary>

```text
export async function apply(ctx, config) {
  function refuseStartup(detail) {
    const code = config.readResultGuard ? "READ_GUARD_STARTUP_REFUSED" : "GUARD_STARTUP_FAILED";
    throw new Error(`[agent-guard] ${code}: ${detail} No guard hook or tools were registered. Other host tools may still run.`);
  }
  const shell = ctx.get ? ctx.get("shell") : undefined;
  if (shell === undefined) {
    refuseStartup("The shell service is unavailable.");
  }
  const systemPrompt = ctx.get ? ctx.get("systemPrompt") : undefined;
  const rt = buildRuntime(ctx, config, shell, systemPrompt);

  if (!fs.existsSync(path.join(rt.scriptsDir, "check.py"))) {
    refuseStartup("check.py was not found. Check the package or repoRoot setting.");
  }

```

</details>

**依据 2 · 源码核查**：[adapters/dsh/lib/index.js:528-551](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L528-L551)

策略结果交宿主继续、请求审批或拒绝

<details>
<summary>查看原文（24行）</summary>

```text
            "Use agent_guard_status for usage and GC commands.");
          return next();
        }
        const reasons = Array.isArray(verdict.reasons)
          ? verdict.reasons.join("; ")
          : "";
        if (verdict.decision === "ASK") {
          return {
            kind: "ask",
            reason:
              "[agent-guard] " +
              verdict.code +
              ": " +
              (verdict.explanation || reasons),
          };
        }
        return {
          kind: "deny",
          reason:
            "[agent-guard] BLOCKED [" +
            verdict.code +
            "] " +
            (verdict.explanation || "") +
            (reasons ? " (" + reasons + ")" : "") +
```

</details>

**依据 3 · 源码核查**：[adapters/dsh/lib/index.js:692-708](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L692-L708)

注册隔离区恢复工具

<details>
<summary>查看原文（17行）</summary>

```text
      ctx.tools.register(
        makeTool(
          "agent_guard_restore",
          "List quarantine transactions, or restore one by txid. Refuses to overwrite an occupied origin path.",
          {
            txid: { type: "string", description: "Omit to list transactions." },
            cwd: CWD_PROP,
          },
          (args) => {
            if (!args.txid)
              return { script: "restore.py", argString: "list --json", workdir: args.cwd };
            return {
              script: "restore.py",
              argString: "restore " + rt.shQuote(args.txid) + " --json",
              workdir: args.cwd,
            };
          }
```

</details>

**依据 4 · 源码核查**：[skills/delete-guard/scripts/restore.py:222-251](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/skills/delete-guard/scripts/restore.py#L222-L251)

预检、恢复及审计结果

<details>
<summary>查看原文（30行）</summary>

```text
        report = engine.preview_restore(args.txid, force=args.force, paths=paths,
                                        cwd=selector_cwd, allow_prefix=not args.exact_txid)
        if args.as_json:
            print(json.dumps(report, ensure_ascii=False, indent=2))
        else:
            print_preview(report)
        if report.get("error_code") == "AMBIGUOUS_TXID":
            return 2
        return 0 if report["ok"] else 1

    report = engine.restore(
        args.txid, force=args.force, cwd=selector_cwd, paths=paths,
        allow_prefix=not getattr(args, "exact_txid", False),
    )
    if report.get("error_code") == "AMBIGUOUS_TXID":
        if args.as_json:
            print(json.dumps({"ok": False, "error": report["error"], "error_code": "AMBIGUOUS_TXID"},
                             ensure_ascii=False, indent=2))
        else:
            print(f"error: {report['error']}", file=sys.stderr)
        return 2
    txid = report.get("txid", args.txid)
    event = restore_audit_event(txid, args.force, report, selective=paths is not None)
    try:
        audit.append(event, os.path.join(engine.trash_root, AUDIT_NAME))
    except OSError:
        report["ok"] = False
        report.setdefault("errors", []).append(
            "restore audit could not be stored; inspect filesystem state")
    report["execution_summary"] = execution_summary("restore", report, reference=txid)
```

</details>

#### 缺口

- 未验完整工具覆盖或审计留存
  **影响**：不能作为部署的唯一副作用约束
  **进一步探讨**：核可见防护状态及实际文件恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得观察，何时退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

需要给已有宿主审批加一层恢复能力的用户可在独立样例工作区观察。相较只依赖人工审批，守卫返回可查策略结论并提供隔离记录恢复。启动缺失、记录不明或文件未恢复时停止，保留原审批和人工恢复。

#### 证据与依据

**依据 1 · 源码核查**：[adapters/dsh/lib/index.js:393-408](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L393-L408)

启动检查及未装载边界

<details>
<summary>查看原文（16行）</summary>

```text
export async function apply(ctx, config) {
  function refuseStartup(detail) {
    const code = config.readResultGuard ? "READ_GUARD_STARTUP_REFUSED" : "GUARD_STARTUP_FAILED";
    throw new Error(`[agent-guard] ${code}: ${detail} No guard hook or tools were registered. Other host tools may still run.`);
  }
  const shell = ctx.get ? ctx.get("shell") : undefined;
  if (shell === undefined) {
    refuseStartup("The shell service is unavailable.");
  }
  const systemPrompt = ctx.get ? ctx.get("systemPrompt") : undefined;
  const rt = buildRuntime(ctx, config, shell, systemPrompt);

  if (!fs.existsSync(path.join(rt.scriptsDir, "check.py"))) {
    refuseStartup("check.py was not found. Check the package or repoRoot setting.");
  }

```

</details>

**依据 2 · 源码核查**：[adapters/dsh/lib/index.js:528-551](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L528-L551)

策略结果交宿主继续、请求审批或拒绝

<details>
<summary>查看原文（24行）</summary>

```text
            "Use agent_guard_status for usage and GC commands.");
          return next();
        }
        const reasons = Array.isArray(verdict.reasons)
          ? verdict.reasons.join("; ")
          : "";
        if (verdict.decision === "ASK") {
          return {
            kind: "ask",
            reason:
              "[agent-guard] " +
              verdict.code +
              ": " +
              (verdict.explanation || reasons),
          };
        }
        return {
          kind: "deny",
          reason:
            "[agent-guard] BLOCKED [" +
            verdict.code +
            "] " +
            (verdict.explanation || "") +
            (reasons ? " (" + reasons + ")" : "") +
```

</details>

**依据 3 · 源码核查**：[adapters/dsh/lib/index.js:692-708](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/adapters/dsh/lib/index.js#L692-L708)

注册隔离区恢复工具

<details>
<summary>查看原文（17行）</summary>

```text
      ctx.tools.register(
        makeTool(
          "agent_guard_restore",
          "List quarantine transactions, or restore one by txid. Refuses to overwrite an occupied origin path.",
          {
            txid: { type: "string", description: "Omit to list transactions." },
            cwd: CWD_PROP,
          },
          (args) => {
            if (!args.txid)
              return { script: "restore.py", argString: "list --json", workdir: args.cwd };
            return {
              script: "restore.py",
              argString: "restore " + rt.shQuote(args.txid) + " --json",
              workdir: args.cwd,
            };
          }
```

</details>

**依据 4 · 源码核查**：[skills/delete-guard/scripts/restore.py:222-251](https://github.com/mokuyoaxis/agent-guard/blob/3f1c5e72d7cfdb73e8684f12901b1a67aca9ec48/skills/delete-guard/scripts/restore.py#L222-L251)

预检、恢复及审计结果

<details>
<summary>查看原文（30行）</summary>

```text
        report = engine.preview_restore(args.txid, force=args.force, paths=paths,
                                        cwd=selector_cwd, allow_prefix=not args.exact_txid)
        if args.as_json:
            print(json.dumps(report, ensure_ascii=False, indent=2))
        else:
            print_preview(report)
        if report.get("error_code") == "AMBIGUOUS_TXID":
            return 2
        return 0 if report["ok"] else 1

    report = engine.restore(
        args.txid, force=args.force, cwd=selector_cwd, paths=paths,
        allow_prefix=not getattr(args, "exact_txid", False),
    )
    if report.get("error_code") == "AMBIGUOUS_TXID":
        if args.as_json:
            print(json.dumps({"ok": False, "error": report["error"], "error_code": "AMBIGUOUS_TXID"},
                             ensure_ascii=False, indent=2))
        else:
            print(f"error: {report['error']}", file=sys.stderr)
        return 2
    txid = report.get("txid", args.txid)
    event = restore_audit_event(txid, args.force, report, selective=paths is not None)
    try:
        audit.append(event, os.path.join(engine.trash_root, AUDIT_NAME))
    except OSError:
        report["ok"] = False
        report.setdefault("errors", []).append(
            "restore audit could not be stored; inspect filesystem state")
    report["execution_summary"] = execution_summary("restore", report, reference=txid)
```

</details>

#### 缺口

- 无海量工具或失败恢复实测
  **影响**：不能估计实际作用
  **进一步探讨**：比较已授权有限样本恢复与人工流程

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
