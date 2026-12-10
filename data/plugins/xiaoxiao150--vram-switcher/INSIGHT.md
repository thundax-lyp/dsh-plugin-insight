# VRAM Switcher

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[25effac](https://github.com/xiaoxiao150/vram-switcher/tree/25effaccc98f8e33ad16bce2242bb802db0e4555)

<!-- BEGIN META -->
[![GitHub ★ 76](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=76&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaoxiao150/vram-switcher)
<!-- END META -->

> **功能**：在 DSH 用本地租约协调 LLM、ComfyUI 和 TTS 的进程切换，并在作业结束后尝试恢复服务。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的增量是把停止、启用和恢复封装到 DSH 可观察的协调流程。

> **主要限制**：[Q02](#research-q02) 的自定义租期与 watchdog 时间不一致，[Q03](#research-q03) 的端口探测不能证明显存释放或模型可工作。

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
  - [Q01 · 单张共享 GPU 上怎样从 DSH 切换到本地图像或语音服务？](#detail-section-11)
  - [Q02 · 租约时间和切回具体怎样处理？](#detail-section-12)
  - [Q03 · 进程启动或端口打开可以证明显存安全可用吗？](#detail-section-13)
  - [Q04 · 什么条件下值得比手动切换多一层协调？](#detail-section-14)
  - [Q05 · 将租约 ID 纳入释放和健康回执能否减少误用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：显存受限，LLM、语音与图像工作负载不能一起驻留，需要按任务调度且保留独立控制端。

本人按任务手工停止当前模型、启动目标服务并在处理结束后重启原服务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| GPU 状态 | 读取租期及服务状态 | 以进程和端口推断 |
| 按任务切换 | 释放原任务资源并起目标 | 配置负责匹配、就绪为近似 |
| 恢复 | 结束后重启 LLM 或补语音服务 | 独立验证时限和模型真正可用 |

**流程与依赖**

#### 启动与依赖

| 条件 | 用途 | 缺失时 |
| --- | --- | --- |
| Cordis DSH、Python 和本地 profile | 加载工具与 daemon | 不能运行协调服务 |
| 独立控制模型 | 停本地 LLM 后仍可发释放 | 当前对话可能失去执行方 |
| 三个可分别运行的服务及准确匹配项 | 控制进程与探测状态 | 启动失败、误匹配或假就绪 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 隔离服务、控制模型及 profile | 命令、端口与进程范围可核对 |
| 作业 | 查询状态后申请并执行小任务 | 真实首次作业成功 |
| 归还 | 显式释放并检查 LLM 请求 | 模型和预期服务恢复 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 初设 | 模型已独立跑通的本机 | 配置进程和恢复测试 |
| 持续 | 冷启动、等待、GPU 独占 | 检查运行状态及清理 |
| 退出 | 保留原有启动方式 | 逐项确认没有未归还的服务 |

#### 效果

| 结果 | 已有依据 | 未知 |
| --- | --- | --- |
| 跨服务协调 | 同一租约和恢复逻辑 | 并行对话下的归属 |
| 过程可查 | 状态与警告 | 真实显存、恢复和任务成功 |
| 降低手工操作 | 能从 DSH 调用 | 相对手工的耗时降低 |

> **思考**：[Q02](#research-q02) 的自定义租期与 watchdog 时间不一致，[Q03](#research-q03) 的端口探测不能证明显存释放或模型可工作。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的增量是把停止、启用和恢复封装到 DSH 可观察的协调流程。

[Q02](#research-q02) 通过租约与锁维持切换边界，但自定义时限没有传入 watchdog。关闭、到期、手工释放均需独立核验。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的自定义租期与 watchdog 时间不一致，[Q03](#research-q03) 的端口探测不能证明显存释放或模型可工作。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 推荐先观察隔离替身结果，再决定生产性试用。特别核对 [Q02](#research-q02) 的过期、恢复，以及 [Q03](#research-q03) 的实测就绪。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查原生工具到进程协调的固定源码。未执行本地进程停止、真实 GPU 切换或供应商兼容验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、dsh-plugin/index.js、dsh-plugin/daemon.py、vram_switcher/service.py、vram_switcher/orchestrator.py、vram_switcher/system.py、pyproject.toml、docs/gpu-support.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码审阅覆盖原生 DSH 工具、daemon、编排及就绪检测，未安装或执行服务停止，未实测 GPU 或 AstrBot/MCP。
- 下一步：用隔离替身核对租期、恢复、并发和进程归属，再在目标硬件用小作业测实际模型端点及显存。

**分析版本**

- **仓库**：[xiaoxiao150/vram-switcher](https://github.com/xiaoxiao150/vram-switcher)
- **版本号**：2.0.5（[固定提交 25effac](https://github.com/xiaoxiao150/vram-switcher/tree/25effaccc98f8e33ad16bce2242bb802db0e4555)）
- **版本日期**：2026-10-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出按租约 ID 和模式约束释放，并用两个控制方做误释放和结果健康试验。

用隔离替身核对租期、恢复、并发和进程归属，再在目标硬件用小作业测实际模型端点及显存。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 1725 | — | — | 14323 |
| .js | source | 1 | 253 | 229 | 11 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/xiaoxiao150/vram-switcher/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/xiaoxiao150/vram-switcher/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xiaoxiao150/vram-switcher/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查在 DSH 发起的单卡任务如何切换进程、租约和恢复，以及什么时候需要隔离试用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 单张共享 GPU 上怎样从 DSH 切换到本地图像或语音服务？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面向显存装不下聊天、图像和语音服务的本机操作者。手工基线要停当前模型、起目标服务、结束后自行恢复；插件经 Cordis 注册状态、申请和释放，调用交给 Python daemon，以逐行 JSON 序列处理。申请持有编排锁并准备图像或语音服务，实际生成仍由独立的图像或语音工具。工具文档要求当前轮不要使用准备被停掉的本地 LLM，调度发起方要能在切换后继续发出释放调用。成功交付包含可用目标服务及任务完成后的本地 LLM 恢复。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:4-12](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/cordis.patch.yml#L4-L12)

加载原生 DSH 入口。

```text
- insert:
    - id: vram-switcher
      name: './dsh-plugin/index.js'
      config:
        enabled: true
        profilePath: ''
        dataDir: ''
        pythonPath: ''
        leaseSeconds: 900
```

**依据 2 · 源码核查**：[dsh-plugin/index.js:195-240](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/dsh-plugin/index.js#L195-L240)

三个工具与同一 LLM 限制。

<details>
<summary>查看原文（46行）</summary>

```text
  const disposers = [
    register(ctx, client, {
      name: 'vram_status',
      description:
        'Show the local GPU coordinator status for this machine. Use before deciding '
        + 'whether to acquire the GPU for a local ComfyUI/image or TTS task.',
      parameters: { type: 'object', properties: {}, additionalProperties: false },
      isConcurrencySafe: () => true,
      execute: () => client.request('status'),
    }),
    register(ctx, client, {
      name: 'vram_acquire',
      description:
        'Acquire the GPU coordinator lease before a local ComfyUI/image or TTS job. '
        + 'May stop the local LLM and start the requested service; cold ComfyUI can take '
        + 'minutes. The lease is held until vram_release or the timeout. Do not call while '
        + 'the current turn is using the same local LLM provider.',
      parameters: {
        type: 'object',
        properties: {
          mode: { type: 'string', enum: ['image', 'tts'] },
          reason: { type: 'string' },
          lease_seconds: { type: 'number' },
        },
        required: ['mode'],
        additionalProperties: false,
      },
      execute: args => client.request('acquire', {
        mode: String(args?.mode ?? ''),
        reason: String(args?.reason ?? ''),
        lease_seconds: args?.lease_seconds,
      }),
    }),
    register(ctx, client, {
      name: 'vram_release',
      description:
        'Release a vram_acquire lease, stop leftover image/TTS services as configured, '
        + 'and restore the local LLM. Call this after the GPU job, including on failure.',
      parameters: {
        type: 'object',
        properties: { reason: { type: 'string' } },
        additionalProperties: false,
      },
      execute: args => client.request('release', {
        reason: String(args?.reason ?? 'adapter_release'),
      }),
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/daemon.py:78-98](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/dsh-plugin/daemon.py#L78-L98)

daemon 串行收发并在退出时停止服务。

<details>
<summary>查看原文（21行）</summary>

```text
    service = VramService(config, lease_seconds=args.lease_seconds, logger=logger)
    await service.start()
    try:
        while True:
            line = await asyncio.to_thread(sys.stdin.readline)
            if not line:
                break
            line = line.strip()
            if not line:
                continue
            try:
                message = json.loads(line)
            except json.JSONDecodeError as exc:
                send({"id": None, "ok": False, "error": f"Invalid JSON: {exc}"})
                continue
            response = await handle(service, message)
            send(response)
            if str(message.get("op") or "") == "shutdown":
                break
    finally:
        await service.stop()
```

</details>

**依据 4 · 源码核查**：[vram_switcher/service.py:93-104](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/service.py#L93-L104)

申请取得锁并准备任务。

<details>
<summary>查看原文（12行）</summary>

```text
        prefix = "tool:adapter" if mode == "image" else "tts:adapter"
        task_reason = f"{prefix}:{reason or 'gpu_task'}"
        acquired = await self.orchestrator.acquire_lease()
        if not acquired:
            raise RuntimeError("Timed out waiting for another AstrBot/DSH GPU task")
        try:
            prepared = await self.orchestrator.prepare(task_reason, hold_lock=True)
            if not prepared:
                raise RuntimeError("Coordinator could not prepare the GPU task")
        except Exception:
            self.orchestrator.release_lease()
            raise
```

</details>

#### 缺口

- 未进行实际 DSH 调用与模型切换。
  **影响**：同机只能在调用方仍可继续执行时维持完整工作流。
  **进一步探讨**：先使用与待停服务独立的控制端和隔离进程，观察申请与释放。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 租约时间和切回具体怎样处理？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

申请成功后服务记录租约 ID 与每次申请的到期时间，状态按该时间显示剩余秒数。然而 watchdog 固定睡眠默认租期，未读取本次请求的覆盖值，实际自动释放与显示可出现提前或滞后。释放会触发恢复并在 finally 解锁，恢复时先按配置等图像队列并停服务，再选择语音常驻、夜间静默和 LLM 重启。关闭 daemon 会尝试恢复，但 JS 关闭等待只有 2.5 秒，恢复本身可耗时更久；不能依赖强制终止后仍然恢复。

#### 证据与依据

**依据 1 · 源码核查**：[vram_switcher/service.py:106-146](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/service.py#L106-L146)

每租约到期值和实际 watchdog 时钟不同。

<details>
<summary>查看原文（41行）</summary>

```text
        timeout = self.lease_seconds
        if lease_seconds is not None:
            timeout = min(7200.0, max(30.0, float(lease_seconds)))
        lease_id = uuid.uuid4().hex[:12]
        now = time.time()
        self.lease = {
            "lease_id": lease_id,
            "mode": mode,
            "reason": reason or "gpu_task",
            "started_at": now,
            "expires_at": now + timeout,
            "timeout_seconds": timeout,
        }
        self._lease_task = asyncio.create_task(self._lease_watchdog(lease_id))
        self.logger.info(
            "lease acquired id=%s mode=%s reason=%s timeout=%.0fs",
            lease_id,
            mode,
            reason or "gpu_task",
            timeout,
        )
        return {
            "ok": True,
            "already_acquired": False,
            "lease": self.status()["lease"],
            "message": (
                "GPU lease acquired. Run the local task now, then call "
                "vram_release even on failure."
            ),
        }

    async def _lease_watchdog(self, lease_id: str) -> None:
        try:
            await asyncio.sleep(self.lease_seconds)
            if self.lease and self.lease.get("lease_id") == lease_id:
                self.logger.warning("lease %s timed out; releasing", lease_id)
                await self.release("lease_timeout")
        except asyncio.CancelledError:
            raise
        except Exception as exc:
            self.logger.error("lease watchdog failed: %s", exc)
```

</details>

**依据 2 · 源码核查**：[vram_switcher/service.py:148-171](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/service.py#L148-L171)

取消计时器、恢复和解锁。

<details>
<summary>查看原文（24行）</summary>

```text
    async def release(self, reason: str = "adapter_release") -> dict[str, Any]:
        if not self.lease:
            return {"ok": True, "released": False, "message": "No active lease"}
        lease = self.lease
        self.lease = None
        task = self._lease_task
        self._lease_task = None
        if task and not task.done() and task is not asyncio.current_task():
            task.cancel()
            try:
                await task
            except (asyncio.CancelledError, Exception):
                pass
        try:
            await self.orchestrator.recover(f"adapter:{reason}", hold_lock=True)
        finally:
            self.orchestrator.release_lease()
        self.logger.info("lease released id=%s reason=%s", lease["lease_id"], reason)
        return {
            "ok": True,
            "released": True,
            "lease_id": lease["lease_id"],
            "status": self.status(),
        }
```

</details>

**依据 3 · 源码核查**：[vram_switcher/orchestrator.py:421-471](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/orchestrator.py#L421-L471)

图像队列、TTS 及 LLM 恢复策略。

<details>
<summary>查看原文（51行）</summary>

```text
                version = self._tts_version_for_recovery()
                image = self.config.service("image")
                if self.config.service_enabled("image") and (
                    self.system.service_running(image)
                    or self.system.service_process_running(image)
                ):
                    self._log("info", "恢复：等待图像队列后停止图像服务")
                    await asyncio.to_thread(self.system.drain_queue, image)
                    self._stop_image()
                self._image_active = False

                keep_tts = bool(self.config.policy_value("keep_tts_resident", True))
                if self.config.service_enabled("tts") and not keep_tts:
                    self._log("info", "恢复：停止 TTS（keep_resident=false）")
                    self._stop_tts()
                    await asyncio.sleep(3)

                if (
                    self.config.service_enabled("tts")
                    and keep_tts
                    and not self.is_tts_running()
                ):
                    self._start_tts(version)

                if self.config.service_enabled("llm"):
                    if self._night_quiet():
                        self._log("info", "夜间静默：不启动本地 LLM")
                        self._llm_deferred = True
                        try:
                            await self.provider.llm_deferred()
                        except Exception:
                            pass
                    else:
                        self._log("info", "恢复：启动本地 LLM")
                        self._start_llm()
                        raw_wait = self.config.service("llm").get("recovery_wait_seconds")
                        wait = 45.0 if raw_wait is None else max(0.0, float(raw_wait))
                        if wait > 0:
                            await asyncio.sleep(wait)
                        if self.is_llm_running():
                            self._log("info", "本地 LLM 已恢复")
                            self._llm_deferred = False
                            try:
                                await self.provider.llm_ready()
                            except Exception:
                                pass
                        else:
                            self._log("warning", "本地 LLM 恢复失败，保持当前 provider（下次请求自愈）")
                            self._llm_deferred = True
                            try:
                                await self.provider.llm_deferred()
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/index.js:141-157](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/dsh-plugin/index.js#L141-L157)

daemon 收尾的固定时限。

<details>
<summary>查看原文（17行）</summary>

```text
  async stop() {
    this.stopped = true
    const child = this.child
    if (!child) return
    try {
      child.stdin.write(JSON.stringify({ id: this.nextId++, op: 'shutdown' }) + '\n')
    } catch {
      // ignore
    }
    await new Promise(resolveStop => {
      const timer = setTimeout(() => {
        try { child.kill() } catch { /* ignore */ }
        resolveStop()
      }, 2500)
      child.once('close', () => { clearTimeout(timer); resolveStop() })
    })
    this.child = null
```

</details>

#### 缺口

- 未复现超时不一致及宿主关闭中断恢复。
  **影响**：必须显式释放并确认真实服务状态，超时与卸载不可作为唯一恢复手段。
  **进一步探讨**：在进程替身下比对两种租期、计时回执与 2.5 秒关闭。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 进程启动或端口打开可以证明显存安全可用吗？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

就绪通常用指定端口监听或进程匹配判断，作者说明调度层不采集显存数。LLM 停不下时会记警告后继续，图像服务等待就绪超时时也只是警告，因此申请成功仍须确认模型可接收新作业。进程匹配与可选端口停止可覆盖多个 PID，配置偏宽时停止范围可能扩大。Python 项目声明 3.10+ 和 psutil；显卡能否用则取决于 LLM、语音和图像后端。作者说明其已验证环境为 Windows 12 GB NVIDIA，本轮未证实其他组合。

#### 证据与依据

**依据 1 · 源码核查**：[vram_switcher/system.py:238-267](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/system.py#L238-L267)

停止范围由匹配到的进程和可选端口确定。

<details>
<summary>查看原文（30行）</summary>

```text
    def stop_service(self, key: str, spec: dict[str, Any]) -> bool:
        if not isinstance(spec, dict):
            return True
        stop = spec.get("stop") if isinstance(spec.get("stop"), dict) else {}
        if stop.get("enabled", True) is False:
            return True
        timeout = float(stop.get("timeout_seconds") or 15)
        tree = bool(stop.get("tree", False))

        specs = self._specs_for_stop(spec)
        pids: set[int] = set()
        for item in specs:
            pids |= self.find_pids(item)
        if spec.get("stop_by_port") and spec.get("port"):
            pids |= self.pids_on_port(int(spec["port"]), spec.get("host"))
        pids.discard(os.getpid())
        pids.discard(os.getppid())

        if not pids:
            if spec.get("stop_by_port") and spec.get("port") and self.is_port_listening(
                spec.get("port"), spec.get("host", "127.0.0.1")
            ):
                self._log("warning", f"{key}: 端口仍被占用但找不到可安全停止的 PID")
                return False
            self._log("debug", f"{key}: 没有匹配的进程需要停止")
            return True

        self._log("info", f"{key}: 停止进程 {sorted(pids)}")
        for pid in sorted(pids):
            self._kill_pid(pid, tree=tree, timeout=timeout)
```

</details>

**依据 2 · 源码核查**：[vram_switcher/system.py:371-392](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/system.py#L371-L392)

运行及就绪的探测定义。

<details>
<summary>查看原文（22行）</summary>

```text
    def wait_ready(self, spec: dict[str, Any], timeout: float | None = None) -> bool:
        ready = spec.get("ready") if isinstance(spec.get("ready"), dict) else {}
        kind = str(ready.get("type") or ("port" if spec.get("port") else "process"))
        if timeout is None:
            timeout = float(ready.get("timeout_seconds") or spec.get("ready_timeout_seconds") or 60)
        deadline = time.monotonic() + max(1.0, timeout)
        while time.monotonic() < deadline:
            if kind == "port":
                if self.is_port_listening(spec.get("port"), spec.get("host", "127.0.0.1")):
                    return True
            elif self.service_process_running(spec):
                return True
            time.sleep(0.5)
        return False

    def service_process_running(self, spec: dict[str, Any]) -> bool:
        return bool(self.find_pids(spec))

    def service_running(self, spec: dict[str, Any]) -> bool:
        if spec.get("port"):
            return self.is_port_listening(spec.get("port"), spec.get("host", "127.0.0.1"))
        return self.service_process_running(spec)
```

</details>

**依据 3 · 源码核查**：[vram_switcher/orchestrator.py:321-362](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/orchestrator.py#L321-L362)

停止超时及图像就绪超时均可继续。

<details>
<summary>查看原文（42行）</summary>

```text
            if self.is_llm_running():
                self._log("info", "停止本地 LLM 释放显存")
                if not self._stop_llm():
                    self._log("warning", "LLM 停止超时，继续执行（可能 OOM）")
                else:
                    self._log("info", "LLM 已停，显存已释放")

            self._stop_aux()

            if kind == "tts" and self.is_image_running():
                self._log("warning", "TTS 准备时图像服务仍在运行，先等待队列并停止它")
                await asyncio.to_thread(self.system.drain_queue, self.config.service("image"))
                self._stop_image()
                self._image_active = False

            if kind == "tts" and self._image_active:
                self._log("warning", "图像任务进行中，拒绝 TTS 预切换以免三方抢显存")
                return False
            if kind == "image":
                self._image_active = True
                if (
                    bool(self.config.policy_value("free_tts_before_image", True))
                    and self.is_tts_running()
                ):
                    self._log("info", "生图前停止 TTS，释放驻留显存")
                    if self._stop_tts():
                        self._tts_stopped_for_image = True
                image = self.config.service("image")
                if self.config.service_enabled("image"):
                    image_up = (
                        self.system.service_running(image)
                        or self.system.service_process_running(image)
                    )
                    if not image_up:
                        self._log("info", "生图触发，启动图像服务")
                        self._start_image()
                    if not self.system.service_running(image):
                        ready = await asyncio.to_thread(self.system.wait_ready, image)
                        if ready:
                            self._log("info", "图像服务已就绪")
                        else:
                            self._log("warning", "图像服务在超时前未就绪，生图可能失败")
```

</details>

**依据 4 · 源码核查**：[pyproject.toml:5-12](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/pyproject.toml#L5-L12)

Python 包环境声明。

```text
[project]
name = "vram-switcher"
version = "2.0.5"
description = "Configurable local-GPU task coordinator for AstrBot"
readme = "README.md"
requires-python = ">=3.10"
license = { file = "LICENSE" }
dependencies = ["psutil>=5.9"]
```

**依据 5 · 源码核查**：[docs/gpu-support.md:22-45](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/docs/gpu-support.md#L22-L45)

显存探测限制和作者报告的验证环境。

<details>
<summary>查看原文（24行）</summary>

```text
## 1. 为什么调度器不挑卡

`vram_switcher` 只做四件事：

- 按进程名 + 命令行 + 可选端口找到服务；
- 停掉/启动 profile 里的命令；
- 等端口 listen 或进程存在；
- 读写 `tts_busy.flag` / `tts_ready.flag`。

代码里没有 CUDA、ROCm、`nvidia-smi`、厂商 SDK 调用。Windows 用 psutil 或 PowerShell 列进程，Linux 用 `ps` / `kill`。所以：

- A 卡、I 卡、甚至多台机器，只要服务能被进程/端口描述，调度层就能工作；
- 它不会读取显存数值，也不会因为“不是 NVIDIA”而拒绝启动；
- 代价是它无法确认“显存真的释放了”，只能靠进程退出 + 端口/flag 推断。A 卡驱动有时会比进程晚一点回收显存，见下面的调参。

## 2. NVIDIA（已验证路径）

作者的生产环境：12 GB 笔记本 N 卡，Windows，llama.cpp CUDA + IndexTTS + ComfyUI。

- **llama.cpp**：CUDA 后端，最省心；`llama-server.exe`。
- **ComfyUI**：CUDA，自定义节点和加速算子兼容性最好。
- **IndexTTS**：PyTorch CUDA，官方路径。
- **就绪判断**：profile 里给 `port` 就会按端口判断；这是推荐做法。
- **显存回收**：进程退出后通常很快释放；仍建议 `recovery_wait_seconds` 给 30–60 秒，别设 0。
```

</details>

#### 缺口

- 未验证显存数值、匹配边界和首次作业的成功。
  **影响**：可能在目标进程就绪前或显存紧张时返回成功，也可能停到无关任务。
  **进一步探讨**：给隔离设备单独配置进程条件，分别检查端口、最小真实请求和独立显存观测。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么条件下值得比手动切换多一层协调？

**研究主题**：效果与总成本、采用判断

#### 完整回答

仅当三个作业确实需要轮流占用单卡、冷启动时间可接受且控制模型独立时才有明显收益。按本机为服务准备专用 profile 及端口，先用不会影响其他任务的替身验证；再比较手工来回切换的耗时、租约结束后一次 LLM 短请求、未完成任务数和失败恢复时间。若频繁申请的等待成本超过节约，继续手工按用途启动或保持一项服务常驻。关闭插件前先检查租约与服务，卸载并不能代替人工核对进程。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/index.js:180-193](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/dsh-plugin/index.js#L180-L193)

本地 profile、数据目录和 Python 命令。

<details>
<summary>查看原文（14行）</summary>

```text
export function apply(ctx, settings = {}) {
  if (settings.enabled === false) {
    log(ctx, 'info', 'vram-switcher disabled by settings')
    return
  }
  const rawProfile = settings.profilePath
    || process.env.DSH_VRAM_PROFILE
    || join(PACKAGE_ROOT, 'profile.local.json')
  const profilePath = isAbsolute(rawProfile) ? rawProfile : resolve(PACKAGE_ROOT, rawProfile)
  const rawDataDir = settings.dataDir || process.env.DSH_VRAM_DATA_DIR || dirname(profilePath)
  const dataDir = isAbsolute(rawDataDir) ? rawDataDir : resolve(PACKAGE_ROOT, rawDataDir)
  const pythonPath = settings.pythonPath || process.env.DSH_VRAM_PYTHON || 'python'
  const leaseSeconds = Number(settings.leaseSeconds ?? 900)
  const client = new DaemonClient({ ctx, profilePath, dataDir, pythonPath, leaseSeconds })
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/index.js:205-240](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/dsh-plugin/index.js#L205-L240)

冷启动及释放要求。

<details>
<summary>查看原文（36行）</summary>

```text
    register(ctx, client, {
      name: 'vram_acquire',
      description:
        'Acquire the GPU coordinator lease before a local ComfyUI/image or TTS job. '
        + 'May stop the local LLM and start the requested service; cold ComfyUI can take '
        + 'minutes. The lease is held until vram_release or the timeout. Do not call while '
        + 'the current turn is using the same local LLM provider.',
      parameters: {
        type: 'object',
        properties: {
          mode: { type: 'string', enum: ['image', 'tts'] },
          reason: { type: 'string' },
          lease_seconds: { type: 'number' },
        },
        required: ['mode'],
        additionalProperties: false,
      },
      execute: args => client.request('acquire', {
        mode: String(args?.mode ?? ''),
        reason: String(args?.reason ?? ''),
        lease_seconds: args?.lease_seconds,
      }),
    }),
    register(ctx, client, {
      name: 'vram_release',
      description:
        'Release a vram_acquire lease, stop leftover image/TTS services as configured, '
        + 'and restore the local LLM. Call this after the GPU job, including on failure.',
      parameters: {
        type: 'object',
        properties: { reason: { type: 'string' } },
        additionalProperties: false,
      },
      execute: args => client.request('release', {
        reason: String(args?.reason ?? 'adapter_release'),
      }),
```

</details>

**依据 3 · 源码核查**：[vram_switcher/orchestrator.py:445-471](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/orchestrator.py#L445-L471)

实际恢复需要等待并检查。

<details>
<summary>查看原文（27行）</summary>

```text
                if self.config.service_enabled("llm"):
                    if self._night_quiet():
                        self._log("info", "夜间静默：不启动本地 LLM")
                        self._llm_deferred = True
                        try:
                            await self.provider.llm_deferred()
                        except Exception:
                            pass
                    else:
                        self._log("info", "恢复：启动本地 LLM")
                        self._start_llm()
                        raw_wait = self.config.service("llm").get("recovery_wait_seconds")
                        wait = 45.0 if raw_wait is None else max(0.0, float(raw_wait))
                        if wait > 0:
                            await asyncio.sleep(wait)
                        if self.is_llm_running():
                            self._log("info", "本地 LLM 已恢复")
                            self._llm_deferred = False
                            try:
                                await self.provider.llm_ready()
                            except Exception:
                                pass
                        else:
                            self._log("warning", "本地 LLM 恢复失败，保持当前 provider（下次请求自愈）")
                            self._llm_deferred = True
                            try:
                                await self.provider.llm_deferred()
```

</details>

**依据 4 · 源码核查**：[vram_switcher/service.py:58-71](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/service.py#L58-L71)

状态 API 提供租约信息。

<details>
<summary>查看原文（14行）</summary>

```text
    def status(self) -> dict[str, Any]:
        result = self.orchestrator.status()
        result["config"] = self.config.summary()
        if self.lease:
            remaining = max(0.0, self.lease["expires_at"] - time.time())
            result["lease"] = {
                "lease_id": self.lease["lease_id"],
                "mode": self.lease["mode"],
                "reason": self.lease["reason"],
                "remaining_seconds": round(remaining, 1),
            }
        else:
            result["lease"] = None
        return result
```

</details>

#### 缺口

- 未测真实冷启动、停留时间和节省的显存。
  **影响**：能否显著节省人工时取决于使用频率、任务时长与失败处理。
  **进一步探讨**：以一组短作业测试手工和协调器的切换时延、误停和恢复成功率。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 将租约 ID 纳入释放和健康回执能否减少误用？

**研究主题**：新假设与验证

#### 完整回答

已有租约时申请会返回当前租约及 already_acquired，包括请求模式不同的情况。DSH 发布的释放工具只传理由，服务没有比较请求持有者与租约 ID。候选改进是要求调用者核对模式和租约 ID 才能释放，并在回执里区分释放、还在恢复和模型请求已验证。用两个不同调用方顺序申请图像与 TTS，测试重复请求、提前释放和到期后调用。若现有对话层能稳定区分占用且引入身份后没有减少误释放或反而阻挡正常恢复，则不支持假设。

#### 证据与依据

**依据 1 · 源码核查**：[vram_switcher/service.py:73-104](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/service.py#L73-L104)

任何已有租约走同一返回分支。

<details>
<summary>查看原文（32行）</summary>

```text
    async def acquire(
        self,
        mode: str,
        reason: str = "",
        lease_seconds: float | None = None,
    ) -> dict[str, Any]:
        if not self.config.enabled:
            raise RuntimeError(
                "VRAM coordinator is disabled or profile invalid: "
                + "; ".join(self.config.errors or ["enabled=false"])
            )
        if mode not in {"image", "tts"}:
            raise ValueError("mode must be 'image' or 'tts'")
        if self.lease:
            return {
                "ok": True,
                "already_acquired": True,
                "lease": self.status()["lease"],
            }

        prefix = "tool:adapter" if mode == "image" else "tts:adapter"
        task_reason = f"{prefix}:{reason or 'gpu_task'}"
        acquired = await self.orchestrator.acquire_lease()
        if not acquired:
            raise RuntimeError("Timed out waiting for another AstrBot/DSH GPU task")
        try:
            prepared = await self.orchestrator.prepare(task_reason, hold_lock=True)
            if not prepared:
                raise RuntimeError("Coordinator could not prepare the GPU task")
        except Exception:
            self.orchestrator.release_lease()
            raise
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/index.js:228-240](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/dsh-plugin/index.js#L228-L240)

释放工具只传理由。

<details>
<summary>查看原文（13行）</summary>

```text
    register(ctx, client, {
      name: 'vram_release',
      description:
        'Release a vram_acquire lease, stop leftover image/TTS services as configured, '
        + 'and restore the local LLM. Call this after the GPU job, including on failure.',
      parameters: {
        type: 'object',
        properties: { reason: { type: 'string' } },
        additionalProperties: false,
      },
      execute: args => client.request('release', {
        reason: String(args?.reason ?? 'adapter_release'),
      }),
```

</details>

**依据 3 · 源码核查**：[vram_switcher/service.py:148-171](https://github.com/xiaoxiao150/vram-switcher/blob/25effaccc98f8e33ad16bce2242bb802db0e4555/vram_switcher/service.py#L148-L171)

服务释放当前租约并给状态。

<details>
<summary>查看原文（24行）</summary>

```text
    async def release(self, reason: str = "adapter_release") -> dict[str, Any]:
        if not self.lease:
            return {"ok": True, "released": False, "message": "No active lease"}
        lease = self.lease
        self.lease = None
        task = self._lease_task
        self._lease_task = None
        if task and not task.done() and task is not asyncio.current_task():
            task.cancel()
            try:
                await task
            except (asyncio.CancelledError, Exception):
                pass
        try:
            await self.orchestrator.recover(f"adapter:{reason}", hold_lock=True)
        finally:
            self.orchestrator.release_lease()
        self.logger.info("lease released id=%s reason=%s", lease["lease_id"], reason)
        return {
            "ok": True,
            "released": True,
            "lease_id": lease["lease_id"],
            "status": self.status(),
        }
```

</details>

#### 缺口

- 未复现两个会话操作同一 daemon。
  **影响**：调用方可见状态与是否误释放需要受控验证。
  **进一步探讨**：以不同调用者在同一测试环境进行正反例对照。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
