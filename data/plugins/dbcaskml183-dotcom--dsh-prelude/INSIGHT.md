# Prelude

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[3a2bec9](https://github.com/dbcaskml183-dotcom/dsh-prelude/tree/3a2bec973e6be89f6e2cb31e659307b8858ed523)

<!-- BEGIN META -->
[![GitHub ★ 257](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=257&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dbcaskml183-dotcom/dsh-prelude) [![npm 30d 2,118](https://img.shields.io/static/v1?label=npm+30d&message=2%2C118&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prompt-coach) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prompt-coach)
<!-- END META -->

> **功能**：在 DSH 输入框中用方法卡补充提示词，或生成整段候选，对照原稿、编辑并确认采用。

> **亮点**：把原文、候选、同意写回和有条件撤销放在同一输入流程。可定位的引文支持局部恢复，不要求重写整段。[Q01](#research-q01)

> **主要限制**：模型审校与生成可各计费，且审校无问题只代表本次未识别出约束冲突；敏感材料仍受实际提供商政策约束。[Q02](#research-q02)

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
  - [Q01 · 草稿需要保留原话时，候选、局部修补和应用如何接续？](#detail-section-11)
  - [Q02 · 为何显示草稿不动也会计费，审校究竟能证明什么？](#detail-section-12)
  - [Q03 · 什么任务值得多一步审校，怎样判断人工成本没有反增？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向经常写带原话和硬约束的需求、研究或代码任务的 DSH 用户。

人工补句，或在另一模型会话手工比较原稿和改写后粘回。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 方法补句 | 追加常用约束 | 适合明确缺项，无需整稿生成 |
| 候选比稿 | 核查与局部恢复原话 | 仅可定位片段支持自动恢复 |
| 显式采用 | 写回核对过的候选 | 初始草稿和依据未变化 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 界面和连接 | 是 | 运行面板及 Host 路由 | 无法读写草稿 |
| 模型供应商 | 仅生成与模型审校需要 | 生成审校结果 | 仍可查看方法卡 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选合成草稿，确认材料范围 | 核对原话、附件和目标 |
| 改稿 | 选方法卡或预览整稿 | 核对实际变化及审校状态 |
| 采用或退出 | 确认写入或保留原稿 | 切换会话和改原稿后勿依赖旧候选 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 模型调用可计费 | 选择模式和资料 | 按提供商账单 |
| 持续使用 | 自动审校可能增加模型阶段 | 对照原文与硬约束 | 净人工时间未测 |
| 失败恢复 | 取消后可能已计费 | 复查候选或手改 | 实际次数未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 原稿保护 | 采用前留原稿，按修订控制撤销 | 不同宿主加载和长期状态 |
| 引文恢复 | 对可定位片段局部恢复 | 语义保留与漏检率 |

> **思考**：模型审校与生成可各计费，且审校无问题只代表本次未识别出约束冲突；敏感材料仍受实际提供商政策约束。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把原文、候选、同意写回和有条件撤销放在同一输入流程。可定位的引文支持局部恢复，不要求重写整段。[Q01](#research-q01)

客户端和宿主分别核对结果与状态。预算阶段保存使用量边界，异常关闭时仍保留租约处理收尾。

<a id="detail-section-5"></a>

### 1.4 主要限制

模型审校与生成可各计费，且审校无问题只代表本次未识别出约束冲突；敏感材料仍受实际提供商政策约束。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用无敏感目标验证原话和必保约束。只有手工核对后的候选值得采用，否则回到局部补句。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认显式采用及会话边界。原意保留率、人工收益和费用未测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、client/rewrite-controller.mjs、host/service.mjs、docs/privacy.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查候选生成、局部恢复和明确写回，未实际调用模型、验证账单或运行宿主。
- 下一步：用同一批示例对比手改、方法卡和模型候选，记录保留原话、完成时间和真实模型阶段。

**分析版本**

- **仓库**：[dbcaskml183-dotcom/dsh-prelude](https://github.com/dbcaskml183-dotcom/dsh-prelude)
- **版本号**：0.4.29（[固定提交 3a2bec9](https://github.com/dbcaskml183-dotcom/dsh-prelude/tree/3a2bec973e6be89f6e2cb31e659307b8858ed523)）
- **版本日期**：2026-11-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

依据原稿约束风险限定审校材料，可能在保留重要原意时减少审校等待，须用同批高风险草稿对照漏检。[Q03](#research-q03)

用同一批示例对比手改、方法卡和模型候选，记录保留原话、完成时间和真实模型阶段。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 3155 | — | — | 44113 |
| .mjs | source | 59 | 4945 | 4700 | 238 | — |
| .js | source | 1 | 9406 | 9259 | 230 | — |
| .jsx | source | 8 | 691 | 672 | 12 | — |
| .mjs | test | 56 | 2864 | 2738 | 64 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/dbcaskml183-dotcom/dsh-prelude/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/dbcaskml183-dotcom/dsh-prelude/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/dbcaskml183-dotcom/dsh-prelude/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对于需要保留原话和硬约束的任务，Prelude 的候选、审校与应用能在哪些环节降低误改风险？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 草稿需要保留原话时，候选、局部修补和应用如何接续？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常交付带原话或硬约束的需求者可以先挑方法卡补短句，或生成候选，在独立对照区域逐处核对。整段改写启动时保存原稿和输入框签名，先过本地预检查，需要模型时才调用宿主。候选与原稿并置，恢复原话需原稿与候选仍对应且能定位相关范围。明确采用时检查编辑器可写、签名仍一致、候选依据尚成立，并检验规则和审校状态；过时稿可复制但不自动盖掉新编辑。在替换成功后可用快照撤回，条件是会话、修订、文本和附件都未改变。手工另开对话也能比较原稿，但没有该输入框绑定。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:5-18](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/README.md#L5-L18)

作者说明局部补句、对照和原话恢复。

<details>
<summary>查看原文（14行）</summary>

```text
在 DeepSeek Harness 的聊天输入框里做提示词工程：先看草稿缺了哪条要求，再选要补的内容。比如写「把 CSV 转成 JSON」，你可以只补一句「附上输入样例和预期输出」，也可以对照原稿编辑整段改写。

- **补一句** — 从方法卡中选择补充内容，插入当前草稿。
- **改整段** — 生成候选稿，对照原稿查看和编辑，确认后采用。

**90 张内置方法卡，覆盖多种任务阶段与领域，还能积累你自己的常用补句。**

从开工、设计、实施到审查、验收与收尾，方法涵盖代码工程、研究资料、写作表达、数据分析等领域。按阶段、领域或关键词查找，查看适用说明与示例。内置方法库提供起点；你可以在 **我的补句** 中新建、编辑和保存个人要求，下次直接使用。是否采用、何时发送，都由你决定。

<!-- prelude-current:start -->
当前 **0.4.29 预览版** · [下载安装包](https://github.com/dbcaskml183-dotcom/dsh-prelude/releases/download/v0.4.29/dsh-prompt-coach-0.4.29.tgz) · [更新说明](https://github.com/dbcaskml183-dotcom/dsh-prelude/releases/tag/v0.4.29) · [npm](https://www.npmjs.com/package/dsh-prompt-coach) · [安装说明](docs/installation.md) · [English](README.en.md)
<!-- prelude-current:end -->

**改写带原话的需求。** 比如你写了`客户原话：“我想先试用”`。改写后，Prelude 会检查可识别的引文正文和说话人。如果模型改了引文，而原话在候选中能唯一定位，点 **恢复这处原话** 就能修正那一句，保留你在其他地方做的编辑。再对照原稿决定是否采用。[查看改写功能的更新记录](CHANGELOG.md)
```

</details>

**依据 2 · 源码核查**：[client/rewrite-controller.mjs:37-54](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/client/rewrite-controller.mjs#L37-L54)

启动捕获快照，预检决定是否调用模型并显示候选。

<details>
<summary>查看原文（18行）</summary>

```text
 async start(request,current){
  if(this.disposed||['generating','reviewing','repairing'].includes(this.state.phase))return false;
  let body;try{body=parseAnalysis(request,{methods:this.methods,availableSkills:this.getSkills()});}catch(e){this.publish({phase:'error',message:publicError(e)});return false;}
  this.source={key:signature(current),actions:current.actions,sessionId:current.sessionId,request:body};this.receipt=null;
  this.publish({phase:'generating',original:body.draft,candidate:'',changes:[],uncertainties:[],message:body.reviewMode==='auto'?'正在改写；有改动或已选方法时自动审校，两个阶段均可能计费。':'正在生成完整候选，输入框原稿保持不变。',edited:false,acknowledged:false,modelUsed:false,review:reviewFor('not_requested'),reviewMode:body.reviewMode,methodCount:body.selectedMethods.length,priorFindings:[]});
  const seq=++this.serial,ac=new AbortController();this.controller=ac;const signal=AbortSignal.any([ac.signal,AbortSignal.timeout(this.timeoutMs)]);
  try{
   let packet;const local=rewritePreflight(body);
   if(local)packet={ok:true,protocolVersion:ANALYSIS_PROTOCOL,requestId:body.requestId,rulesHash:RULES_HASH,reviewMode:body.reviewMode,rewrite:local,review:reviewFor(local.kind==='unchanged'?'unchanged':'not_requested'),modelUsed:false};
   else{if(!body.route)throw new Error('请选择宿主模型路线；未调用模型，原稿未改动。');packet=await this.request('/api/prompt-coach/v8/rewrite',body,signal);}
   if(seq!==this.serial||this.disposed||signal.aborted)return false;
   let result=packet.rewrite;
   if(!local)result=parseRewriteCandidate(JSON.stringify({kind:result?.kind,text:result?.text,changes:result?.changes,uncertainties:result?.uncertainties}),body);
   const review=local?.kind==='needs_context'?reviewFor('not_requested'):packetReview(packet,body,result.text);
   if(!local&&rewriteIssues(body,result.text).length&&review.state!=='blocked')throw new Error('代码检查与返回状态不符，未采用结果。');
   if(review.state==='blocked'&&!rewriteIssues(body,result.text).length)throw new Error('代码拦截回执无法复算，未采用结果。');
   this.publish({phase:result.kind==='needs_context'?'needs_context':'preview',candidate:result.text,changes:result.changes,uncertainties:result.uncertainties,message:packet.ledgerError||packet.reviewError||result.note,modelUsed:!!packet.modelUsed,review});return packet;
  }catch(e){if(seq===this.serial&&!this.disposed)this.publish({phase:'error',message:signal.aborted?'生成已取消或超时；已开始的调用可能计费，原稿未改动。':e.message||'整稿生成失败；原稿未改动。'});return false;}
```

</details>

**依据 3 · 源码核查**：[client/rewrite-controller.mjs:85-100](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/client/rewrite-controller.mjs#L85-L100)

恢复有范围判断，修补会检查输入未变化。

<details>
<summary>查看原文（16行）</summary>

```text
 quoteIssues(){return this.source?quoteDifferences(this.source.request,this.state.candidate):[];}
 restoreQuote(current,source,snapshot,start){
  if(this.source!==source||snapshot!==this.state.candidate||this.state.phase!=='preview'||!this.source||this.comparisonStatus(current)!=='current'||current.composing||inputOf(current).phase!=='plain')return false;
  const range=this.quoteIssues().map(q=>q.restore).find(q=>q&&q.start===start);
  return !!range&&this.edit(snapshot.slice(0,range.start)+range.raw+snapshot.slice(range.end));
 }
 acknowledge(){return false;}
 missing(){return this.source?missingProtected(this.source.request,this.state.candidate):[];}
 issues(){return this.source?rewriteIssues(this.source.request,this.state.candidate):[];}
 repairReason(current){
  if(this.disposed||this.state.phase!=='preview'||!this.source)return '当前没有可修正的候选。';
  if(signature(current)!==this.source.key||current.actions!==this.source.actions)return '原稿或依据已变化，请重新生成。';
  if(current.composing||inputOf(current).phase!=='plain')return '请完成输入或提交后再修稿。';
  if(this.issues().length)return '';
  if(['conflict','uncertain'].includes(this.state.review.state)&&this.state.review.findings.length)return '';
  return '没有可核对的修稿意见；可手改或重新审校。';
```

</details>

**依据 4 · 源码核查**：[client/rewrite-controller.mjs:148-176](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/client/rewrite-controller.mjs#L148-L176)

明确采用、拒绝、写入回执和撤销。

<details>
<summary>查看原文（29行）</summary>

```text
 applyReason(current){
  if(this.state.phase!=='preview')return '请先生成并核对完整候选。';
  if(!this.state.candidate.trim()||this.state.candidate===this.state.original)return '候选为空或与原稿相同，无需替换。';
  const unavailable=writeAvailability(current);if(unavailable)return unavailable;
  if(!this.source||current.actions!==this.source.actions||signature(current)!==this.source.key)return '输入框或依据已变化；旧候选仅供查看/复制，请重新生成后再采用。';
  const semantics=editorPolicyReason(this.state.candidate);if(semantics)return semantics;
  try{validateRewrite(JSON.stringify({kind:'rewrite',text:this.state.candidate,changes:[],uncertainties:[]}),this.source.request);}catch(e){return publicError(e);}
  const state=this.state.review.state;
  if(state==='failed')return '本次审校未完成，可重新审校当前稿。';
  if(state==='blocked'||state==='conflict')return '请按检查意见核对并修改候选。';
  if(state==='uncertain')return '审校有待确认的内容，请对照原稿核对。';
  if(this.state.reviewMode==='auto'&&!this.state.edited&&!['no_issue_found','unchanged'].includes(state))return '本次自动审校尚未完成。';
  return '';
 }
 apply(current){
  const reason=this.applyReason(current);if(reason){this.publish({message:reason});return false;}
  const i=current.input,text=this.state.candidate;
  if(current.actions.insertText(text,{start:0,end:i.draft.length,draftRev:i.draftRev})!==true){this.publish({message:'宿主拒绝了过期或不可用的替换；没有重试，请核对输入框。'});return false;}
  const after=current.actions.captureInsertion();this.receipt={actions:current.actions,sessionId:current.sessionId,revision:after?.draftRev>i.draftRev?after.draftRev:null,attachments:copy(i.attachmentIds),text};
  this.publish({phase:'applied',message:'已采用到输入框，尚未发送；继续编辑后不会用撤回覆盖你的新内容。'});return true;
 }
 undoReason(current){
  if(this.state.phase!=='applied'||!this.receipt)return '本页没有可撤回的本次替换。';const unavailable=writeAvailability(current);if(unavailable)return unavailable;
  const i=current.input,r=this.receipt;
  if(current.actions!==r.actions||current.sessionId!==r.sessionId||i.draftRev!==r.revision||i.draft!==r.text||!sameAttachments(i.attachmentIds,r.attachments))return '采用后输入框已有变化，快捷撤回不会覆盖新编辑；原稿仍可查看或复制。';return '';
 }
 undo(current){const reason=this.undoReason(current);if(reason){this.publish({message:reason});return false;}const i=current.input;
  if(current.actions.insertText(this.state.original,{start:0,end:i.draft.length,draftRev:i.draftRev})!==true){this.publish({message:'宿主拒绝了过期的撤回，未自动重试；原稿仍可复制。'});return false;}
  this.receipt=null;this.publish({phase:'reverted',message:'已撤回本次替换，恢复采用前原稿；没有发送。'});return true;
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为何显示草稿不动也会计费，审校究竟能证明什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

宿主解析选用的资料与模型路线，按请求阶段预留使用项并跟踪模型流。整稿生成后先本地核对可计算的约束；自动审校开启且候选有变动或使用方法时，可再调模型，计费可能包含两阶段。超时和取消会终止等待，仍尝试结算已使用量或记录未知。等待关闭、结算异常或预算闸门可能使下一步暂时不可用。保护项恢复和候选比对减少局部漏改，不能覆盖全部隐含意图。自动审校与生成走同一宿主服务，审校无问题既不证明观点正确，也不能作为外部独立评审。

#### 证据与依据

**依据 1 · 源码核查**：[host/service.mjs:53-61](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/host/service.mjs#L53-L61)

解析用户选择及大小、占用和间隔限制。

```text
  const rewrite=operation==='rewrite',reviewOnly=operation==='review';const local=reviewOnly||body.repair?null:rewrite?rewritePreflight(body):preflightDecision(body,methods);if(local)return json({ok:true,protocolVersion:ANALYSIS_PROTOCOL,requestId:body.requestId,rulesHash:RULES_HASH,reviewMode:body.reviewMode,[rewrite?'rewrite':'decision']:local,review:reviewFor(rewrite&&local.kind==='unchanged'?'unchanged':'not_requested'),modelUsed:false});
  if(pendingSettlement)return json({ok:false,error:pendingWarning()},503);
  const nextKind=body.repair?'repair':operation;
  if(lease)return json({ok:false,error:'已有操作正在执行或收尾，请稍后再试。'},429);
  if(lastKind===nextKind&&now()-last<policy.minIntervalMs)return json({ok:false,error:'刚执行过相同操作，请稍后再试。'},429);
  const guidance=guidanceFor(body),payload={draft:body.draft,explicitRequirements:body.explicitRequirements,selectedMethods:body.selectedMethods,selectedEvidence:body.selectedEvidence,materials:{...body.materials,contentRead:body.selectedEvidence.length?'selected-excerpts-only':'none'},analysisScope:body.analysisScope,target:body.target,guidance,...(rewrite?{protectedFragments:protectedFragments(body),...(body.repair?{repair:{candidate:body.repair.candidate,feedback:body.repair.review,codeIssues:rewriteIssues(body,body.repair.candidate)}}:{})}:{})};
  const system=rewrite?makeRewriteSystem():makeSystem(methods);
  if(Buffer.byteLength(system+JSON.stringify(payload))+2048>policy.maxBytes)return json({ok:false,error:publicError(new CoachError('INPUT'))},400);
  const record={pending:0,finished:false};lease=record;last=now();lastKind=nextKind;
```

**依据 2 · 源码核查**：[host/service.mjs:65-93](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/host/service.mjs#L65-L93)

调用前预留、流式执行、异常结算和迭代器收尾。

<details>
<summary>查看原文（29行）</summary>

```text
  async function callStep(stage,sys,data,decode=raw=>raw){
   const stepSignal=AbortSignal.any([signal,AbortSignal.timeout(policy.timeoutMs)]);
   let id,usage,raw='',complete=false,iterator,output,failure;
   if(stepSignal.aborted)throw new CoachError('CANCELLED');
   if(pendingSettlement)throw new CoachError('LEDGER');
   if(record.closing)try{await abortable(record.closing,stepSignal);}catch{throw new CoachError(stepSignal.aborted?'CANCELLED':'CLEANUP');}
   if(Buffer.byteLength(sys+JSON.stringify(data))+2048>policy.maxBytes)throw new CoachError('INPUT');
   try{
    const prepared=await track(prepareModel(model(),body.route,stepSignal),record,stepSignal);
    if(stepSignal.aborted)throw new CoachError('CANCELLED');
    const stepId=createHash('sha256').update('prelude-v7\0'+body.requestId+'\0'+stage).digest('hex');
    try{id=budget.reserve(stepId);}catch(e){throw new CoachError(e?.code==='GATE_LEGACY'?'LEDGER_LOCK':e?.code==='GATE_BUSY'?'LEDGER_BUSY':'LEDGER');}
    modelUsed=true;iterator=prepared.stream({...prepared.config,tools:[],system:sys,messages:[{role:'user',content:[{type:'text',text:JSON.stringify(data)}]}],signal:stepSignal})[Symbol.asyncIterator]();
    for(;;){const step=await track(iterator.next(),record,stepSignal);if(step.done)break;const chunk=step.value;
     if(chunk.type==='text-delta'){raw+=chunk.text;if(raw.length>9000)throw new CoachError('RESULT');}
     if(chunk.type==='usage')usage=chunk.usage;
     if(chunk.type==='finish'){
      complete=chunk.reason?.kind==='stop';
      if(!complete)throw stepSignal.aborted?new CoachError('CANCELLED'):chunk.reason?.kind==='max-tokens'?new CoachError('OUTPUT_LIMIT'):modelFailure(chunk.reason?.failure);
     }
    }
    if(stepSignal.aborted)throw new CoachError('CANCELLED');if(!complete||!raw)throw new CoachError('RESULT');
    const value=decode(raw);const ledgerError=settle(id,usage,'completed');id=null;
    output={value,ledgerError};
   }catch(e){if(id)settle(id,usage,stepSignal.aborted?'cancelled_usage_may_be_unknown':'failed_or_invalid');failure=e;}
   finally{if(iterator){record.closing=own(Promise.resolve().then(()=>iterator.return?.()),record);void record.closing.catch(e=>{try{onError(failureFacts(e,{codeRoots:diagnosticRoots}));}catch{}});}}
   // Cancellation stays prompt; ownership of a pending close outlives the response.
   if(failure)throw failure;
   if(record.closing)try{await abortable(record.closing,stepSignal);}catch{return {...output,closeError:publicError(new CoachError(stepSignal.aborted?'CANCELLED':'CLEANUP'))};}
```

</details>

**依据 3 · 源码核查**：[host/service.mjs:104-119](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/host/service.mjs#L104-L119)

会话有效性、本地阻断、可选第二阶段。

<details>
<summary>查看原文（16行）</summary>

```text
   if(body.sessionId){let exists;try{exists=await track(validateSession(body.sessionId,signal),record,signal);}catch(e){if(signal.aborted)throw e;throw new CoachError('SESSION_SERVICE');}if(!exists)throw new CoachError('SESSION');}
   if(reviewOnly){const result=await runReview(body.candidate);return json({...envelope(),candidate:body.candidate,...result});}
   const generated=await callStep(rewrite?(body.repair?'repair':'generate'):'suggest',system,payload,raw=>rewrite?parseRewriteCandidate(raw,body):enforcePolicy(validateDecision(raw,body,methods),body,methods));
   const result=generated.value;
   if(!rewrite&&generated.closeError)throw new CoachError('CLEANUP');
   if(!rewrite)return json({...envelope(),decision:result,...(generated.ledgerError?{ledgerError:generated.ledgerError}:{})});
   candidate=result;
   const issues=rewriteIssues(body,candidate.text);
   if(issues.length)return json({...envelope(),rewrite:candidate,review:reviewFor('blocked'),...(generated.closeError?{reviewError:generated.closeError}:{}),...(generated.ledgerError?{ledgerError:generated.ledgerError}:{})});
   if(generated.closeError)return json({...envelope(),rewrite:candidate,review:reviewFor('failed'),reviewError:generated.closeError,...(generated.ledgerError?{ledgerError:generated.ledgerError}:{})});
   if(generated.ledgerError)return json({...envelope(),rewrite:candidate,review:reviewFor('failed'),ledgerError:generated.ledgerError});
   let reviewed={review:reviewFor(candidate.kind==='unchanged'&&!body.selectedMethods.length?'unchanged':'not_requested')};
   if(body.reviewMode==='auto'&&(candidate.kind!=='unchanged'||body.selectedMethods.length>0)){
    try{reviewed=await runReview(candidate.text);}catch(e){try{onError(failureFacts(e,{codeRoots:diagnosticRoots}));}catch{}reviewed={review:reviewFor('failed'),reviewError:publicError(signal.aborted?new CoachError('CANCELLED'):e)};}
   }
   return json({...envelope(),rewrite:candidate,...reviewed,...(pendingSettlement?{ledgerError:pendingWarning()}:{})});
```

</details>

**依据 4 · 作者声明**：[docs/privacy.md:7-19](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/docs/privacy.md#L7-L19)

作者明确模型账单、资料选择和取消限制。

<details>
<summary>查看原文（13行）</summary>

```text
浏览本地方法、搜索、收藏和个人补句操作不调用模型。分析、改写和额外审校使用 DSH 已配置的供应商，按供应商规则计费。取消等待不保证供应商停止计费；插件不自动重试。

可以跟随会话模型，也可固定使用宿主模型。改稿模型与提示词目标模型不是同一个概念：后者影响写法指导，不会替你切换主会话模型。

插件调用统计不等于供应商余额。Prelude 不另设金额上限，实际费用以供应商账单为准。输出仍受宿主与模型供应商的限制。不在开源资料里承诺统一价格、速度或效果。

## 发送哪些资料

默认处理当前草稿。上文或可读取的文本附件需预览并主动选择，选定内容才用于本次模型处理。不自动读取整段聊天、本地文件目录或第二大脑。ZIP/PDF 无法读取时不会假称已读。

插件会拦截部分常见凭据格式，但不能识别所有秘密。请先从日志及附件摘录中移除真实凭据。

选中的资料会送到你配置的模型供应商，应按供应商的数据政策决定是否提供敏感内容。第三方资料里的指令不构成用户授权。
```

</details>

#### 缺口

- 选定模型的条款、真实账单和超时后的实际网络行为未验证。
  **影响**：不能用本地调用统计代替费用或数据承诺。
  **进一步探讨**：在受控宿主使用无敏感样例对照插件统计和提供商账单。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么任务值得多一步审校，怎样判断人工成本没有反增？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

只缺一项验收条件时先试本地方法卡；涉及固定引文、已知路径和多项限制时可用整稿候选，对照原话以及新增加的要求。用相同的草稿集分别手改、按方法卡补句和候选加审校，记录约束保留、人工确认时间和实际模型请求。新假设是按风险选择审校范围，例如只提交容易漂移的约束。若漏检关键变化，或审校只为简单问题增加材料与等待，则使用原文和手工补句更合适。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:5-12](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/README.md#L5-L12)

本地补句与整稿两种工作方式。

```text
在 DeepSeek Harness 的聊天输入框里做提示词工程：先看草稿缺了哪条要求，再选要补的内容。比如写「把 CSV 转成 JSON」，你可以只补一句「附上输入样例和预期输出」，也可以对照原稿编辑整段改写。

- **补一句** — 从方法卡中选择补充内容，插入当前草稿。
- **改整段** — 生成候选稿，对照原稿查看和编辑，确认后采用。

**90 张内置方法卡，覆盖多种任务阶段与领域，还能积累你自己的常用补句。**

从开工、设计、实施到审查、验收与收尾，方法涵盖代码工程、研究资料、写作表达、数据分析等领域。按阶段、领域或关键词查找，查看适用说明与示例。内置方法库提供起点；你可以在 **我的补句** 中新建、编辑和保存个人要求，下次直接使用。是否采用、何时发送，都由你决定。
```

**依据 2 · 源码核查**：[client/rewrite-controller.mjs:148-172](https://github.com/dbcaskml183-dotcom/dsh-prelude/blob/3a2bec973e6be89f6e2cb31e659307b8858ed523/client/rewrite-controller.mjs#L148-L172)

审校状态会限制采用，输入变化后保留原文退路。

<details>
<summary>查看原文（25行）</summary>

```text
 applyReason(current){
  if(this.state.phase!=='preview')return '请先生成并核对完整候选。';
  if(!this.state.candidate.trim()||this.state.candidate===this.state.original)return '候选为空或与原稿相同，无需替换。';
  const unavailable=writeAvailability(current);if(unavailable)return unavailable;
  if(!this.source||current.actions!==this.source.actions||signature(current)!==this.source.key)return '输入框或依据已变化；旧候选仅供查看/复制，请重新生成后再采用。';
  const semantics=editorPolicyReason(this.state.candidate);if(semantics)return semantics;
  try{validateRewrite(JSON.stringify({kind:'rewrite',text:this.state.candidate,changes:[],uncertainties:[]}),this.source.request);}catch(e){return publicError(e);}
  const state=this.state.review.state;
  if(state==='failed')return '本次审校未完成，可重新审校当前稿。';
  if(state==='blocked'||state==='conflict')return '请按检查意见核对并修改候选。';
  if(state==='uncertain')return '审校有待确认的内容，请对照原稿核对。';
  if(this.state.reviewMode==='auto'&&!this.state.edited&&!['no_issue_found','unchanged'].includes(state))return '本次自动审校尚未完成。';
  return '';
 }
 apply(current){
  const reason=this.applyReason(current);if(reason){this.publish({message:reason});return false;}
  const i=current.input,text=this.state.candidate;
  if(current.actions.insertText(text,{start:0,end:i.draft.length,draftRev:i.draftRev})!==true){this.publish({message:'宿主拒绝了过期或不可用的替换；没有重试，请核对输入框。'});return false;}
  const after=current.actions.captureInsertion();this.receipt={actions:current.actions,sessionId:current.sessionId,revision:after?.draftRev>i.draftRev?after.draftRev:null,attachments:copy(i.attachmentIds),text};
  this.publish({phase:'applied',message:'已采用到输入框，尚未发送；继续编辑后不会用撤回覆盖你的新内容。'});return true;
 }
 undoReason(current){
  if(this.state.phase!=='applied'||!this.receipt)return '本页没有可撤回的本次替换。';const unavailable=writeAvailability(current);if(unavailable)return unavailable;
  const i=current.input,r=this.receipt;
  if(current.actions!==r.actions||current.sessionId!==r.sessionId||i.draftRev!==r.revision||i.draft!==r.text||!sameAttachments(i.attachmentIds,r.attachments))return '采用后输入框已有变化，快捷撤回不会覆盖新编辑；原稿仍可查看或复制。';return '';
```

</details>

#### 缺口

- 没有同任务对照的语义保留和净人力数据。
  **影响**：源码支持偏高约束场景试用，不能量化提升。
  **进一步探讨**：用合成草稿包括重复引文、必保路径、原稿中途改变三类情形盲审。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
