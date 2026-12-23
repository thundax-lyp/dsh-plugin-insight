# 内容生产

[全部分类](INDEX.md) · [返回首页](../../../README.md)

写作、语音、图片与视频内容生产。

<a id="category-index"></a>

**同类比较**

> 比较表与下方短评均按插件名字母顺序排列；点击插件名跳转到本页短评。

| 插件 | 主要用途 | 关键使用条件 |
| --- | --- | --- |
| [@a9i5k4/dsh-ark9canvas](#plugin-1352959121-root) | 提供Harness生图与改图工作台、Agent生图工具、人工审批、多渠道和生成记录。 | 建议观察，先在低余额独立渠道评估审批对象、长提示词、渠道切换和超时查询。 |
| [Adult Tension](#plugin-1339714338-root) | 面向成年人的中文互动叙事 Skill，用本地 Python 运行时管理剧情状态、时间、边界与存档。 | 只用中性合成内容和隔离项目验证存档恢复。 |
| [AI Novel Writer for DeepSeek Harness](#plugin-1275436512-plugins-dsh-ai-novel-writer) | 在 DSH 小说工作台内读取创作项目，提出可由人工决定是否应用的变更。 | [Q04](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md#research-q04) 仍建议观察，已有用户只在独立副本测人审与恢复。 |
| [AI 小说创作助手](#plugin-1283022577-root) | 为 DSH 提供长篇小说规划、角色设定、续写、进度追踪与审稿技能。 | 从副本中选择顺序续写场景，逐一核实来源。 |
| [AIGC Canvas](#plugin-1332164591-root) | DSH Host 通过模型工具得到媒体文件，再把文件和参考节点编排为独立会话的画布。 | 有重复素材小样的人员可先用内置替身核一张图。 |
| [AiToEarn](#plugin-937970237-skills-dsh-plugin-aitoearn) | 在 DeepSeek Harness 中连接 AiToEarn，协助制作图文和短视频素材，并对接多平台发布及渠道任务查询。 | 在目标会话先查 list_channel_platforms，再用 list_channel_accounts 单独核实账号。 |
| [Answer Me With HTML](#plugin-1401476500-root) | 将 Markdown 讲解稿生成可交互的单页 HTML。 | 用两段行号有重叠的示例对照交互版与打印版。 |
| [AnyAudio](#plugin-1436514499-root) | 在 DSH 会话中生成旁白、音乐和音效，用可编辑时间轴审听与改稿，再导出音频或带声视频。 | [Q04](../../plugins/cloudoyx--any-audio/INSIGHT.md#research-q04) 边界内优先小样试用，验收保存工程、导出 WAV 与复改位置，必要时用保留的原始文件迁回已有 DAW。 |
| [Atlas Cloud Skills](#plugin-1175716983-root) | 提供 Atlas Cloud 多媒体生成指南、视频提示技能和示例工作流。 | [Q04](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md#research-q04) 建议先核素材许可、服务政策和预算，使用非敏感小样；任务状态未知时保留 ID 回查，不盲目新提交。 |
| [Awesome GPT-Image2](#plugin-1220744720-root) | 收录 GPT-Image2 画廊案例和工业提示词模板，并提供辅助选择模板与风格的 Skill。 | [Q04](../../plugins/freestylefly--awesome-gpt-image-2/INSIGHT.md#research-q04) 先用一份商品海报简报对比两种写法，再按文案、比例、构图和返工次数决定是否继续参考。 |
| [Bluxe 生图工作台](#plugin-1450152374-root) | 在 DSH 侧栏提供图像生成工作台，支持设置服务、排队生成及管理本地图片。 | 只向你授权的图像服务提交无敏感内容。 |
| [Cheso Design](#plugin-1460846420-root) | 在 DSH 中提交 Cheso 创作任务、答复项目提问，并预览演示稿、海报和视频等产物。 | 以公开素材及短任务为限先看任务回执是否可回读，核对原项目的最终状态。 |
| [Cutline 切线](#plugin-1232876215-zhizhen-cut) | 从 DeepSeek Harness 会话打开浏览器视频编辑台，导入素材、剪辑、制作字幕并导出。 | 仅在隔离 profile 使用可重新取得的公开短样，首次应实际导出后从独立播放器验证。 |
| [DeepBlend Studio Bundle](#plugin-1368481604-packages-deepblend-bundle) | 组合 DSH 中的 Blender runtime、业务 host 与工作台。 | [Q03](../../plugins/pearjelly--deep-blend--packages-deepblend-bundle/INSIGHT.md#research-q03) 固定 DSH、Node、Blender 和视频工具版本，使用独立工作目录与最小场景。 |
| [DeepSeek Design](#plugin-1335095892-packages-deepseek-design) | 把 HTML 设计与演示编辑器接入 DeepSeek Harness 原生面板，支持修改文本、管理版本和标注会话。 | [Q06](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q06) 用非敏感模板副本确认替换、冲突、历史及交付，发现错文件、输出失真或无法判断数据去向时退出该路径。 |
| [DeepSeek Design 分发与贡献入口](#plugin-1335095892-root) | 组织面向 DSH 的 Design、PPT 和 Video 可视化创作插件与上游源码。 | 核对完整许可和具体包版本，先在隔离样例验收，异常时回原设计工具。 |
| [DeepSeek iDesign](#plugin-1335095892-packages-deepseek-idesign) | 在 DSH Web 对话内打开 iPolloWork Design Studio，从模板创建设计、编辑画布并将选区变成对话草稿。 | 在兼容版本上先用无真实数据的 Git 副本测试一个选区。 |
| [deepseek-ivideo](#plugin-1335095892-packages-deepseek-ivideo) | 在 DeepSeek Harness 对话中编辑、预览和导出视频。 | [Q04](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md#research-q04) 确认 peer 范围后在隔离工作区备份并试一段视频；审查成片再使用，失败时手动核对恢复。 |
| [DirectorX视频生产插件](#plugin-1335058602-root) | 将DSH Agent接到分镜/生成提案、外部媒体模型、可重渲染时间线及技术质检与画布交付。 | [Q06](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q06)观察；可丢弃项目先mock+小额代表provider，人工查账/创作验收，企业无人值守需先补授权恢复实证。 |
| [DrawAI](#plugin-1371788896-root) | DSH 画布和剪辑工具共享文档关联的时间线，Web 与 Host 可导入、编辑和生成产物。 | 重复做流程演示的研发可用自制样图验证短片路径。 |
| [DSH Agnes Studio](#plugin-1371849030-root) | 为 DSH 提供影视创作面板，可将一份片源裁成多个规格。 | 先测两种比例并检查所有跳过项。 |
| [DSH Blender Plugin](#plugin-1368569221-root) | 在 DSH 中驱动 Blender，管理会话、操作、观察、渲染作业与场景检查。 | [Q04](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md#research-q04) 用已知网格的副本试一个短作业，核对停止语义及门覆盖后再考虑交付任务。 |
| [DSH ComfyUI](#plugin-1340918386-root) | 从 DSH 调用本地或远程 ComfyUI，管理工作流参数和生成媒体。 | [Q04](../../plugins/fandc520--dsh-comfyui/INSIGHT.md#research-q04) 先同步试一次并检查真实队列。 |
| [DSH Design Studio](#plugin-1425216193-root) | DSH 右侧工作台提供页面预览、模板试用和设计编辑。 | 先用一个自有隔离页面验证开关、当前目标和退出。 |
| [DSH Diagram](#plugin-1334828681-root) | 在会话内从 Agent 生成结构图、交给人编辑，再读回当前画布。 | [Q03](../../plugins/hanzhangzzz--dsh-diagram/INSIGHT.md#research-q03) 比较导出图在目标编辑器中的复用，然后以原有编辑器继续 |
| [DSH Explore](#plugin-1497566839-root) | 在宿主内浏览、预览和改编互动 AI 作品。 | 只用公开样例测试，先检查列表更新提示，再确认新会话内容，缺少原作信息就回网站复制。 |
| [DSH FFmpeg](#plugin-1334517459-root) | DSH Host 把 FFprobe、裁切等子进程封装为结构化工具，核对入参、结果与实际产物。 | 反复剪短片的工程人员可试验合成素材。 |
| [DSH Galgame 生成器](#plugin-1337152948-root) | 从工作区剧本和立绘、背景、音乐等素材生成可预览和导出的分支视觉小说。 | 确认独立文件真实可打开，再按原创短稿回放每个结局、读档与素材。 |
| [DSH Images](#plugin-1462645770-root) | 让对话调用图像服务修改参考图，并将结果写入图库和会话附件。 | 用可公开样图验证二次引用并核算单张支出。 |
| [DSH Infinite Canvas](#plugin-1412882758-root) | 组织短剧的剧本、分镜与生成节点，支持独立预算和供应商定义检查。 | [Q03](../../plugins/ninkch--dsh-infinite_canvas/INSIGHT.md#research-q03) 只观察无实际计费素材。 |
| [DSH MarkText](#plugin-1442716351-root) | 在 DSH 侧栏用 MarkText 内核编辑 Markdown，可查看图表、引用选区并导出 PDF。 | [Q03](../../plugins/roland0511--dsh-marktext/INSIGHT.md#research-q03) 先观察版本和写入策略的修复，在经授权的合成文档上检查往返。 |
| [DSH Media Skills](#plugin-1333696087-root) | 给 DeepSeek Harness 增加图像问答和生图技能，并提供可选择供应方的图像面板。 | 用非敏感素材分别核对读图和生图，记录供应方与产物。 |
| [DSH MuseAI Tavern](#plugin-1333611745-root) | 在 DeepSeek Harness 的会话页管理角色卡和世界设定，并进行伴侣对话与文字冒险。 | 先在可丢弃会话中用非敏感角色卡做一次生成、重启与导出。 |
| [DSH Novel Forge](#plugin-1366449702-root) | 给 DSH 连载写作提供章节约束、版本和人工逐段合并。 | [Q03](../../plugins/huangziyuan-general--dsh-novel-forge/INSIGHT.md#research-q03) 观察一章已知冲突样稿。 |
| [DSH OpenMAIC](#plugin-1333147218-root) | 将完整课堂生成与会话内教学卡片接入 DSH | [Q04](../../plugins/thu-maic--dsh-openmaic/INSIGHT.md#research-q04) 先试无敏卡片，再用模拟服务验证课堂提交。 |
| [DSH OpenPencil](#plugin-1332212466-root) | 把 OpenPencil 的 .op 文档预览、画布检查、编辑与受控草稿生成流程接入 DSH 对话。 | [Q03](../../plugins/zseven-w--dsh-openpencil/INSIGHT.md#research-q03) 用固定版本和独立副本试用，最后亲自看画布、保存稿与需求逐项对应。 |
| [DSH Portable Tavern](#plugin-1333560682-root) | 同一 Web 入口组合角色卡、世界书和模型聊天。 | 遇模型接入、内容外发或角色卡往返不符合预期，就回原编辑器。 |
| [DSH Raw HTML](#plugin-1341430062-root) | 以宿主前端补丁呈现 HTML 卡片并注入视觉设计规范 | [Q04](../../plugins/plolpl789--dsh-raw-html/INSIGHT.md#research-q04) 静态卡起步，在测试 bundle 验证关闭和恢复。 |
| [DSH Remotion](#plugin-1334554520-root) | 在 DeepSeek Harness 中使用 Remotion 技能和视频工作台，管理模板工程、分镜和素材，预览并导出 MP4。 | [Q04](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md#research-q04) 用公开素材试做短样，保留生成 MP4 前同修订的工程包，再比较播放结果。 |
| [DSH Roleplay](#plugin-1334829805-root) | 为 DSH 提供角色创作、角色会话与图像入口。 | 需要重复维护原创角色的创作者可以观察两类预设。 |
| [DSH Short Video Studio](#plugin-1345883186-root) | 在 DSH 会话中连接 ComfyUI，生成、整理和后处理短视频素材。 | 先在一次性工作区做一镜，核查文件、规格及后端状态。 |
| [DSH SlideStudio](#plugin-1397312940-dsh-slidestudio) | 将演示文稿工作台接入 DeepSeek Harness，设计上支持资料生成、页面编辑和可修改的 PPTX 输出。 | 使用目标办公软件打开小样改文字与图表，记录耗时及无法恢复的步骤。 |
| [DSH Tavern](#plugin-1334088310-root) | 为 DeepSeek Harness 提供 SillyTavern 资源、角色周目与对话前端。 | [Q05](../../plugins/player-minepig--dsh-tavern/INSIGHT.md#research-q05) 用可信的无敏感卡在隔离工作区核对成功首轮和权限，遇到悬空周目、未预期调用或重试失配就回原生视图。 |
| [DSH to Figma](#plugin-1424114133-root) | 将本地Figma companion或官方MCP接入DSH，读取设计上下文并编辑原生画布与资源。 | 可丢弃Figma文件受限试用，先明确后端/file/page与能力，再做少量原生节点并核结构变量/截图。 |
| [DSH Video Storyboard](#plugin-1434973188-root) | 将视频按镜头排成分镜图和时间索引，并支持局部放大、字幕与片段定位。 | [Q03](../../plugins/saos-3624--dsh-video-storyboard/INSIGHT.md#research-q03) 只用无敏短合成片段，分镜或放大选择关闭转写或提供合成字幕文件，并记录结果来源。 |
| [DSH Visual Plugin](#plugin-1333759458-root) | 为 DSH 接入视觉设置和图像视频历史。 | 在 DSH 处理公开视觉素材的制作人员可先试一条。 |
| [DSH with Pencil](#plugin-1334666637-root) | 在 DSH 会话连接本地 Pencil 工作区画布和模型工具。 | 只在可回退的测试 .pen 文件试少量样式。 |
| [DSH 图像视频工作室](#plugin-1420747575-root) | 在 DSH 管理图片、画布提案和镜头状态。 | 在 DSH 反复管理素材的设计人员可先用两段公开镜头试用。 |
| [DSH 红头公文工具](#plugin-1341407028-root) | 把当前 DSH 会话生成 Word 2003 XML 公文草稿。 | [Q03](../../plugins/exelectron--dsh-tool-hongtou/INSIGHT.md#research-q03) 只把生成件当作无章草稿，用虚构或明确授权的资料对照实际打开结果和人工套版。 |
| [dsh-blend-preview](#plugin-1427791087-root) | 在DSH侧栏预览Blender文件，展示静态三维几何和场景信息。 | 此旧包建议观察；已有环境仅在隔离范围用已知尺寸静态场景对照验证，先确认改名后的入口，纹理动画交由Blender验收。 |
| [dsh-blender](#plugin-1334049596-root) | 在 DSH 中调用本地 Blender 建模、检查场景、渲染、导出模型并回读验证。 | 建议先观察。 |
| [dsh-brewreel](#plugin-1388372309-integrations-deepseek-harness) | 让 DSH 模型生成分镜 JSON，通过模板渲染竖版宣传片并检查交付。 | [Q03](../../plugins/finderchangchang--brewreel--integrations-deepseek-harness/INSIGHT.md#research-q03) 先核对兼容性并用无敏感样本验证。 |
| [dsh-cosplay](#plugin-1338622432-root) | 在 DeepSeek Harness 中设置和切换角色人格，维护可导入与导出 JSON 的角色卡库。 | 在独立 profile 用自建卡试一次启用、切换与关闭；先导出有价值的卡片。 |
| [dsh-douyin-publish](#plugin-1422396858-root) | 把本地视频交给抖音或B站投稿页并填字段，默认草稿停手，可选配乐和显式发布分支。 | 先观察，仅受控草稿核有效配置/账号与字段，补授权和受理收据后再评估采用。 |
| [dsh-game-material-master](#plugin-1377645668-root) | 在 DSH 中生成和加工游戏素材，提供地图编辑、检查与导出工作台。 | [Q03](../../plugins/universe-st--dsh-game-material-master/INSIGHT.md#research-q03) 先验证本地地图编辑，再单独评估外部生成和素材传输。 |
| [dsh-hyperframes](#plugin-1334554606-root) | 在 DeepSeek Harness 中用 HTML 视频模板编辑和预演工程，整理素材并导出 MP4。 | 先用公开短片建立工程，导出时核对来源修订、画面、声音和字幕。 |
| [dsh-image-gen](#plugin-1336998801-root) | 在 DSH 中生成、编辑图片，提交视频任务并查看结果。 | [Q02](../../plugins/shanliuling--dsh-image-gen/INSIGHT.md#research-q02) 先用授权样图在副本上验证落盘，超时暂停重做，回到渠道核对原任务。 |
| [dsh-image2-plugin](#plugin-1422216012-root) | 通过 OpenAI 兼容中继生成或编辑图片，并把结果保存到会话。 | 可用公开图片和硬性单次预算试用；不要上传客户素材，先验证失败重试只计一次、文件落在会话目录且能完整删除。 |
| [dsh-imagegen](#plugin-1335287012-root) | 把图片生成和素材整理接入 DSH Web 与会话工具。 | 经常在 DSH Web 多轮制图并挑选最终素材的创作者，可在独立配置使用虚构图试做标签和目录整理。 |
| [dsh-LorebookMD](#plugin-1334395883-root) | 将Tavern角色卡与世界书导入DSH，生成本地设定文档和世界书、创作提示词，并按关键词追加设定条目。 | 先观察。 |
| [dsh-markdown-live](#plugin-1426477683-root) | 在 DSH 输入框实时着色/成形 Markdown，并让已发送用户文本复用宿主 Markdown 渲染器。 | 经常写 Markdown 且能接受表格/图片限制的 DSH Desktop 用户可在非关键草稿试用；先复制带中英混排、列表、链接和代码围栏的固定样本，校验发送前后字节与撤销。 |
| [dsh-media-studio](#plugin-1399694663-root) | 在 DSH 会话生成或发送图片与视频，并提供内联预览和后台推送。 | [Q03](../../plugins/1497105876--dsh-media-studio/INSIGHT.md#research-q03) 先用可披露素材和测试模型核对同步，再检查后台是否可追踪。 |
| [dsh-medit](#plugin-1477828057-root) | 在 DSH 内打开 medit 音乐编辑器，配置 MCP 工具及助手模型连接。 | [Q03](../../plugins/8cheh--dsh-medit/INSIGHT.md#research-q03) 先用副本分别测试助手和工具，原连接无法恢复时回到独立编辑器。 |
| [dsh-mimotts](#plugin-1397477851-root) | 为 DSH 助手回复合成语音，提供内联播放器、语音历史和工作区 WAV 工具。 | [Q03](../../plugins/1497105876--dsh-mimotts/INSIGHT.md#research-q03) 先用可披露文本，核对音频、索引和失败再扩大使用。 |
| [dsh-novel-writer](#plugin-1335850864-root) | 在 DeepSeek Harness 中整理小说设定与章节资料、追加草稿，并用风格量化和跨章检查辅助改稿。 | [Q03](../../plugins/siweina--dsh-novel-writer/INSIGHT.md#research-q03) 在小书稿副本观察资料和草稿，保持正文备份。 |
| [dsh-oil-creator](#plugin-1339110580-root) | 为 DSH Desktop 提供本地内容工作台，组织选题脚本、录屏工程、字幕封面、视觉审查与发布状态。 | [Q03](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md#research-q03)复制小库仅核心片库/脚本/自有会话trial，先预览不批量整理。 |
| [dsh-pet 素材制作工程](#plugin-1333652151-root) | 将自动绿幕或手工抠像片段对齐并编码为桌宠动画，另提供 Safari 兼容素材派生。 | [Q04](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md#research-q04) 用隔离样片做第一段，保存旧产物并记录工具和人工成本。 |
| [dsh-plugin-translation](#plugin-1336663562-root) | 为模型翻译提供切段、术语抽取、规则质检、语体指引与工作区翻译/术语记忆。 | 建议单用户明确cwd、有词表备份的辅助试用；不自动放行高风险翻译，高分语义错、覆盖或路径不明时停写库。 |
| [dsh-postiz](#plugin-1157659618-plugins-dsh-postiz) | 连接 Postiz MCP，辅助 DSH 创建、排期和发布社媒内容。 | [Q04](../../plugins/gitroomhq--postiz-agent--plugins-dsh-postiz/INSIGHT.md#research-q04) 优先隔离账号和草稿，提交前核对目标、内容、时间及授权。 |
| [dsh-ppt](#plugin-1335302697-root) | 在 DSH 中从大纲与本地文档生成可放映 HTML、可编辑 PPTX 和工程，并支持模板母版、数据图表与修订。 | 合成四页分别比较 HTML、PowerPoint 母版视图和备注，用另存替代覆盖，解包核对摘录后再分享。 |
| [dsh-redstone-music](#plugin-1401037852-root) | 把 MIDI 与 SoundFont 渲染结果编排成 Minecraft 红石音乐数据包。 | 建议试用，但只限本地世界和测试服。 |
| [dsh-sd-bridge-guard](#plugin-1414555312-root) | 将本机 Stable Diffusion 的图片生成与编辑接入 DSH，并提供文件保存及完整性检查。 | [Q04](../../plugins/savinglighting--dsh-sd-bridge-guard/INSIGHT.md#research-q04) 先观察已管理服务的普通样例与产物回执，不扩大不明确的宿主能力。 |
| [dsh-share](#plugin-1332051085-root) | 在 DSH Web 选择单轮或多轮问答，导出 PNG、Markdown 或 HTML，并支持分页图片打包。 | 先在独立 Web profile 用合成会话验证 Markdown 和 HTML，再试长图分页。 |
| [DSH-Spicy](#plugin-1422133477-root) | 在 DSH 中连接图像、单镜视频和多镜头制作，提供任务回查、素材图库与剪辑审片流程。 | 仅在已有受支持后端时先做单张配图或短镜，按原 ID 对照两端和实际文件。 |
| [dsh-sticker-pack](#plugin-1418769012-root) | 为DSH回复提供远端图册/概率选图、Web链接与微信文件副本；真正显示/发送及总等待需验。 | 观察，先修/验设置/预算/字段与可信图册Web显示，再决定是否值得试用；任何误图、慢回复、误改或停不住下载先查在途后退回简单方式，见[Q06](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md#research-q06)。 |
| [dsh-stl-preview](#plugin-1427978231-root) | 在DSH侧栏查看STL网格，并显示尺寸、面积、体积及边拓扑检查。 | 建议观察旧包入口；已有用户只把小型STL当初筛，先确认新包入口与单位，最终打印验证交给切片器。 |
| [dsh-tavern](#plugin-1335599084-root) | 管理角色卡、世界书和预设，在 DSH 会话中组织角色扮演与故事续写。 | [Q04](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md#research-q04) 先用虚构材料比较原生预设。 |
| [dsh-tongflow](#plugin-1204369117-packages-dsh-tongflow) | 将 TongFlow Studio 的工具、技能和界面接入 DSH 会话。 | 从免费非敏感样例和首消息触发开始，付费前核对实际账单与确认。 |
| [dsh-tool-markdown](#plugin-1327795364-packages-dsh-tool-markdown) | 在 DeepSeek Harness 中转换 HTML 和 Markdown、整理表格并生成目录。 | [Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-markdown/INSIGHT.md#research-q03) 可对公开片段试用，按 [Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-markdown/INSIGHT.md#research-q02) 独立检查链接和目录。 |
| [dsh-video-pipeline](#plugin-1414936636-root) | 以 DSH skill provider 提供 19 个视频制作、核验和多平台发布技能与脚本。 | 先只启用无外部发布的生成/核验技能，用测试素材逐环节验证；不要把真实 ARK_API_KEY 注入技能正文。 |
| [dsh-vision](#plugin-1333755444-root) | 原生视觉透传，文本主模型经云或OCR观察桥接图片。 | [Q03](../../plugins/oil-oil--dsh-vision/INSIGHT.md#research-q03) 固定测试图对照两阶段结果再日用。 |
| [dsh-wsl-media](#plugin-1381725238-root) | 为 DSH 提供本地媒体探测、音轨与缩略图提取、PDF、转写、文档转换、OCR 和元数据工具。 | 优先只读小样本，配置独立根目录，空目标写入；条件不明时回本地工具。 |
| [dsh-zh-ui](#plugin-1427300390-root) | 提供中文UI设计Skill、项目设计规范注入和静态zh_design_lint检查工具。 | 中文界面团队可在源码审查阶段试用，并以真实渲染和可访问性测试复核静态结果。 |
| [EduWork Knowledge Studio](#plugin-1369398336-packages-dsh-knowledge-studio) | 在 DSH 工作区使用资料与模型创建、管理和学习多种内容成果。 | [Q05](../../plugins/ecnu--eduwork--packages-dsh-knowledge-studio/INSIGHT.md#research-q05) 建议先用公开短资料小批试作并逐题核对；来源、答案、权限或成本不符时停止并回人工制卡。 |
| [ff-toolkit](#plugin-1205593265-root) | 将 FFmpeg 媒体处理操作封装为 Python 和模型可调用工具。 | [Q04](../../plugins/inthepond--ff-toolkit/INSIGHT.md#research-q04) 先在隔离副本中关闭覆盖、使用新路径并检查结果；不接受权限或恢复边界时停止。 |
| [gzhflow](#plugin-1339888505-root) | 把公众号素材、写作、去AI味、配图、排版、推草稿和复盘组织为随包Skill，提供七个DSH工具调用本地脚本。 | 先观察。 |
| [HTML Studio](#plugin-1237969184-root) | 独立的本地 HTML 与 Markdown 文档浏览、编辑和版本恢复工作台。 | 仅观察隔离副本上的写范围与恢复，继续用原编辑器管理真实文件。 |
| [humanizer-ru](#plugin-1139128402-root) | 俄语编辑技能，减少模板腔并以事实锚点与可选本地脚本复核数字、名称、条件和语义强弱。 | [Q03](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md#research-q03) 仅俄语、非敏感短文副本，先只分析再定点改，保留原文；核所有数字/归属/模态和checks，失真即回退，不适用语言不自动翻译。 |
| [Jacky Creator](#plugin-1345649791-root) | 在 DSH 内管理本地内容项目和运营工作台，按需接入字幕、封面与发布能力。 | [Q03](../../plugins/jackywxsz--dsh-creator/INSIGHT.md#research-q03) 无真实素材和外部凭据试跑。 |
| [lightroom-py](#plugin-1225248471-root) | 通过 Python、MCP 和 DSH 接口控制 Lightroom Classic 图库及编辑。 | [Q03](../../plugins/drshy-org--lightroom-py/INSIGHT.md#research-q03) 在备份图库副本上先核依赖、选区与单项操作；结果或恢复不明确时停止写入。 |
| [Live VibeCoding](#plugin-1439278972-root) | 让 DSH Agent 主持 B 站直播，响应弹幕、礼物与点播，并提供带角色、字幕和语音的 OBS 舞台。 | [Q03](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md#research-q03) 建议先断开生产账号并关闭推流，用本地模拟确认字幕和媒体回执。 |
| [Memecub](#plugin-1416728757-root) | 在 DSH 中连接远程表情图库，按情绪找图，在文章中插入带来源与署名信息的 Markdown。 | [Q04](../../plugins/liyupi--memecub/INSIGHT.md#research-q04) 用公开短稿比较三张配图的匹配、出处、署名和编辑时间。 |
| [MuseAI](#plugin-1200521020-root) | 本地角色对话、文字冒险与故事世界资料管理应用。 | [Q04](../../plugins/yejiming--museai/INSIGHT.md#research-q04) 仅在可信环境用非敏感资料观察并备份；[Q03](../../plugins/yejiming--museai/INSIGHT.md#research-q03) 的状态暴露未修复核实前不启用 LAN。 |
| [Next AI Draw.io](#plugin-953521037-packages-dsh-plugin) | 在 DSH 侧栏展示实时绘图画布，支持在对话中绘图和人工编辑。 | 在同机用副本试画，若最后修改无法找回就改用独立文件交接。 |
| [NextTavern](#plugin-1366204745-root) | 为 DSH 提供角色扮演工作区，支持角色卡、世界线、记忆和小说导出。 | [Q04](../../plugins/a86582751--dsh-nexttavern/INSIGHT.md#research-q04) 先独立工作区核对原文出稿，再决定是否启用整理。 |
| [No AI Style](#plugin-1418493685-root) | 为学术和专业写作提供检查、润色和起草 Skill，以及 DSH 输入栏模式按钮。 | [Q04](../../plugins/01ngvi-qingyi--no-ai-style/INSIGHT.md#research-q04) 先做只审阅并复核原文。 |
| [Notes](#plugin-1182135360-root) | 提供便签编辑、主题排版与图片、Markdown 和网站导出。 | [Q04](../../plugins/zhaoolee--notes/INSIGHT.md#research-q04) 先以单活动编辑端和非敏感稿件试用，保留源稿并核对导出；多端状态不明时停止云写入并比较副本。 |
| [novel-writer](#plugin-1335828785-root) | 为 DSH 安装小说创作预设，提供专用写作 Agent 能力。 | 在独立 DSH_HOME 做一次短场景试写，先核对两份预设的来源与成对性，再与手工提示比较设定一致性。 |
| [Oh Story](#plugin-1339737707-packages-dsh-plugin) | 面向 DeepSeek Harness 的小说、短剧、互动游戏与视频解说工作台，在会话中查看编辑文件和预览产物。 | [Q04](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md#research-q04) 在独立 profile 用短篇合成素材制作一个小原型，实际完成一条互动后再评价是否扩展；[Q02](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md#research-q02) 派发不明时先读回成果。 |
| [Oh Story DSH](#plugin-1339737707-root) | 在 DSH 原生会话中提供小说、短剧、互动游戏和视频解说的文件创作工作台。 | [Q05](../../plugins/zenstory-ai--oh-story-dsh/INSIGHT.md#research-q05) 先用文本副本检验改稿、保存与冲突恢复，不把付费媒体纳入已支持试用范围；草稿或状态失配就保全文件回原流程。 |
| [OmniMux](#plugin-1456329059-plugins-plugins-omnimux) | 为跨境电商运营提供带商品事实约束的创作工作台。 | 先用独立配置制作样品并对账。 |
| [OmniMux Clip](#plugin-1456329059-plugins-plugins-omnimux-clip) | 在 DSH 画布或侧栏剪辑视频，让 Agent 参与时间轴编辑并核对导出。 | 仅用自有短媒体与独立测试工程。 |
| [Omnimux Workflow](#plugin-1456329059-plugins-plugins-omnimux-workflow) | 在 DeepSeek Harness 中编辑媒体工作流画布、执行节点并回写生成及剪辑结果。 | [Q04](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md#research-q04) 仅在合成媒体及一次性项目中先核图保存、网关模式与成片回写，不能确认退出条件时回手工流程。 |
| [OpenDirector](#plugin-1434365270-plugins-deepseek-harness) | 在 DSH 中连接 OpenDirector，查询剪辑项目和可用命令。 | [Q03](../../plugins/thinkflowlab--opendirector--plugins-deepseek-harness/INSIGHT.md#research-q03) 先建立同名测试副本，切换后重新查询地址和 ID，无法区分就回到画布手改。 |
| [OpenPencil](#plugin-1159938129-packages-op-dsh) | 在 DSH 会话预览多帧设计并通过托管编辑器修改源文件。 | 用副本试用，若降级或冲突就回原编辑器逐帧复核。 |
| [OpenPencil](#plugin-1159938129-root) | 独立桌面与 Web 设计应用，支持通过 MCP 读写可编辑 .op 文档和导出代码。 | [Q05](../../plugins/zseven-w--openpencil/INSIGHT.md#research-q05) 单写者在可销毁文件副本上试一个节点。 |
| [OpenStory](#plugin-1197966970-root) | 基于 Agent-Kernel 的多智能体故事推演框架，含 WorldKernel 世界生成示例 | [Q04](../../plugins/zju-llms--openstory/INSIGHT.md#research-q04) 有Python/Redis/Ray能力者可在独立目录按固定小预算试世界与少量tick；角色失步或语义生成报错时暂停并回手工配置/单模型基线。 |
| [OpenWrite](#plugin-1171186947-root) | 在 DSH 提供长篇创作预设、托管 Core 与原生工作台，支持单章编辑和浏览。 | 先隔离试一章，以文件对账、冲突与退出作为接受条件。 |
| [PicGo](#plugin-113965016-root) | 桌面图片上传与管理工具，支持多图床配置、剪贴板和外部工具接入，并返回可粘贴链接。 | 反复上传文档配图且已有可信图床的创作者可先用非敏感图片试用。 |
| [PicGo-Core](#plugin-149085734-root) | 提供CLI、API和本地服务图片上传流程，支持多图床配置、剪贴板及插件扩展。 | 高频文档图片用户可在测试图床和小批次试用；先核对目标配置、权限与每项URL内容，发生部分失败先对账；若只偶发上传或不能处理远端重名，就继续图床网页。 |
| [PPT Design Skill](#plugin-1294612352-root) | 为演示作者提供需求、视觉方向和主题锁定到 PPTX 生成、逐页 PNG 审阅返工及交付记录的方法，生成依赖外部 pptx-designer。 | 观察优先；熟悉Python/审稿者可隔离repo/venv先核安装schema/库/字体/render，再小样，缺环境/模板冲突/MUST不达停止正式交付，保旧版和源稿修后重渲染。 |
| [Superdesign Skill](#plugin-1139329853-root) | 为编码Agent提供UI、演示稿和图形设计流程，并通过CLI连接Superdesign画布。 | 有设计迭代需求者可先用可公开UI片段试用，核对发送文件、费用和目标草稿后再生成；私密源码或确定性小修优先本地直接修改，不把缓存状态当持续上传许可。 |
| [TavernWeave X DSH](#plugin-1308599537-host-adapters-dsh-plugin) | 把 TavernWeave Skill、角色卡工程预设与世界书管理面板打包接入 DSH。 | [Q04](../../plugins/liarmttt--tavernweave--host-adapters-dsh-plugin/INSIGHT.md#research-q04)非商业独立profile/副本小改，核备份与重开；异常停写回编辑器。 |
| [TongFlow](#plugin-1204369117-root) | 提供跨文本、图像、音频和视频的生成式工作流平台。 | 明确预算并以短样例逐节点验证；未知结果先查询供应商。 |
| [VibeFather](#plugin-1434190323-root) | 在 DSH 内连接 VibeFather 模板服务，并提供选择模板和应用设计规范的本地 Agent Skill。 | 挑有明确用途许可的单页，在副本里只比较设计层。 |
| [Vox Director](#plugin-1296647613-root) | 以主题和 beats 配置编排拼贴视频的图像、运动、旁白、音乐和字幕，并用 ffmpeg 合成。 | 先观察编排和回执边界，付费试验需先有明确预算/逐任务对账；源码检查不授权生成。 |
| [书童 Pagekin](#plugin-1275436512-root) | 本地优先的长篇小说桌面写作工作区，覆盖设定、蓝图、写稿、审稿、修稿和定稿。 | 长篇作者先用非敏感一章及独立备份试用，核候选/合并/定稿待发布/导出完整链。 |
| [催更姬](#plugin-1389035449-root) | 在 DSH 中编辑小说正文、规划情节并管理人物世界设定，支持按需查阅、版本历史与作品数据管理。 | 已有DSH且愿意维护人物和规划资料的长篇作者，可在新建副本库先试修订一章：核对维护ready、作品ID和revision，用唯一patch保存后回读正文及历史，再检查关联资料。 |
| [公众号成稿台](#plugin-1455340527-root) | 在 DSH 中起草公众号文章、按段修改、核对检测报告并预览和复制排版。 | 先在样稿上比较保存前后的预览，确认最终正文与粘贴内容一致。 |
| [千星奇域模拟器](#plugin-1383697697-root) | 在 DSH 会话中编辑 UI 和 Lua 工程、切换教学示例并查看试玩截图。 | 用独立测试工程先核对原标记，再改一处教学控件。 |
| [大肥鱼的小说工坊](#plugin-1337043852-root) | 用阶段门禁、设定注入和版本归档管理连载小说 | [Q04](../../plugins/akira399--dsh-novel-writer/INSIGHT.md#research-q04) 先用虚构三章验证门禁、预算与导出。 |
| [歸藏设计](#plugin-1439854729-root) | 在 DSH 里制作网页演示、图文卡和排版网页，登记作品并生成同风格下一份的提示。 | [Q04](../../plugins/op7418--dsh-guizang-design/INSIGHT.md#research-q04) 用合成副本对照两期，先备份旧草稿，试用不读取真实历史。 |
| [毛颖](#plugin-1426480332-root) | 以本地文件维护连载的章纲、正文和伏笔账本，在 DSH 创作台审稿协作并导出作品。 | [Q04](../../plugins/lifangjin--dsh-maoying/INSIGHT.md#research-q04) 用有权试用的短篇及人工副本检查章节与账本。 |
| [理音 Liyin Studio](#plugin-1232876215-zhizhen-liyin) | 从 DeepSeek Harness 会话打开音乐工作台，编辑音频和 MIDI、混音及导出，并有可选生成服务。 | 仅在隔离 profile 使用可重新取得的公开短样，首次应实际导出后从独立播放器验证。 |
| [禾杨视频工坊](#plugin-1457633769-root) | 在 DSH 组织视频制作模式、工作台、流水线任务和质量检查，可交付成片及本地发布包。 | [Q04](../../plugins/merziller--dsh-video-workbench/INSIGHT.md#research-q04) 建议在隔离 DSH profile 用自有三镜头的本地短片试用，读发布包前先核对产出、质检状态和实际视听。 |
| [自媒体工作台](#plugin-1442519465-root) | 在 DSH 侧栏记录灵感，生成口播脚本、封面配图和分镜，查看排期与复盘。 | [Q03](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md#research-q03) 从无图合成内容开始，把每个文件打开验收，再决定是否增加付费图片。 |
| [角色扮演模式](#plugin-1334706134-root) | 为 DeepSeek 调校的角色扮演 Agent 预设，提供分步引导、演出格式和工作目录文件记忆。 | 建议先观察当前声明格式的迁移。 |
| [论衡长文流水线](#plugin-1336782782-root) | DSH 长文生产技能，以角色分工、证据包和机器检查组织交付。 | [Q03](../../plugins/zuoyunlai--lunheng-article-pipeline-dsh/INSIGHT.md#research-q03) 限定公开主题、独立项目和人工核对，所有服务使用前明确同意；快轨只作为内部稿的辅助，不能按学术投稿承诺采用。 |
| [墨鱼创作工作台](#plugin-1454818961-root) | 在 DSH 侧栏组织公众号选题、稿件、风格、配图及发布记录，同时管理创作技能。 | 计划使用者可先观察固定安装来源。 |

<a id="plugin-1352959121-root"></a>

## [@a9i5k4/dsh-ark9canvas](../../plugins/aik358--dsh-ark9canvas/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aik358/dsh-ark9canvas) [![npm 30d 851](https://img.shields.io/static/v1?label=npm+30d&message=851&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@a9i5k4/dsh-ark9canvas) [![最新发布 2026-09-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@a9i5k4/dsh-ark9canvas)

> **用途**：供需要在Harness里反复生图/改图并人工控制付费请求的内容制作者使用。交付为保存的图片及参数记录；批准是一道调用前门，不是预算核算或图片质量验收。

> **亮点**：把图片生成的Agent意图与实际付费提交拆开，用面板批准再生成，辅以路径式改图和部分成功批次，改变人机交接位置；图片模型与API能力来自外部渠道。参见[Q01](../../plugins/aik358--dsh-ark9canvas/INSIGHT.md#research-q01)、[Q02](../../plugins/aik358--dsh-ark9canvas/INSIGHT.md#research-q02)。

> **思考**：审批不是持久预算账本。prompt在createApproval截到500字符后用截断值生成，批准时startGeneration读取当前渠道而非冻结创建时渠道；任务落盘和审批/通知内存又不对称。源码支持这些状态限制，未复现实际错图或错账。参见[Q03](../../plugins/aik358--dsh-ark9canvas/INSIGHT.md#research-q03)。

> **建议**：可将批准对象改为持久不可变请求摘要，绑定完整prompt、渠道标识、参数及价格上限，输出显式未知账单状态；重启与渠道切换对照中，若批准后实际提交参数不一致或重复计费未减少则否定。会增加状态迁移与上游幂等适配成本，假设未验证。参见[Q05](../../plugins/aik358--dsh-ark9canvas/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/aik358--dsh-ark9canvas/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339714338-root"></a>

## [Adult Tension](../../plugins/daha1216--dsh-adult-tension/INSIGHT.md)

[![GitHub ★ 484](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=484&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/daha1216/dsh-adult-tension)

> **用途**：希望跨会话续写互动故事的成年用户，可以重新读取引擎保存的已提交状态。

> **亮点**：把会话状态从纯文本中分离，在写事务绑定幂等记录和修订检查，令已提交的进度可单独核对。见 [Q01](../../plugins/daha1216--dsh-adult-tension/INSIGHT.md#research-q01)、[Q02](../../plugins/daha1216--dsh-adult-tension/INSIGHT.md#research-q02)。

> **思考**：普通回合会先展示正文后批量落盘；退出时可能只保留已提交状态。诊断日志和模型传输也有独立的数据路径。见 [Q02](../../plugins/daha1216--dsh-adult-tension/INSIGHT.md#research-q02)、[Q03](../../plugins/daha1216--dsh-adult-tension/INSIGHT.md#research-q03)。

> **建议**：分别在提交前后中断同一故事，比较纯摘要与状态引擎能否恢复最后确认的事件。见 [Q04](../../plugins/daha1216--dsh-adult-tension/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/daha1216--dsh-adult-tension/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1275436512-plugins-dsh-ai-novel-writer"></a>

## [AI Novel Writer for DeepSeek Harness](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md)

[![GitHub ★ 3,191](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C191&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/EthanYoQ/Pagekin) [![npm 30d 1,474](https://img.shields.io/static/v1?label=npm+30d&message=1%2C474&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ethanyoq/dsh-ai-novel-writer) [![最新发布 2026-08-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ethanyoq/dsh-ai-novel-writer)

> **用途**：已有兼容 DSH Web，在一部单独小说中让模型协助整理草稿和资产。

> **亮点**：[Q01](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md#research-q01) 与 [Q02](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md#research-q02) 显示将人工决定绑定到可复核的项目变更和提案状态。

> **思考**：[Q03](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md#research-q03) 的部分应用和 [Q04](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md#research-q04) 的冻结、备份恢复仍制约采用。

> **建议**：[Q05](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md#research-q05) 假设更明确的基线差异与叙事约束预览能降低误验收。

[查看完整分析](../../plugins/ethanyoq--ai-novel-writer--plugins-dsh-ai-novel-writer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1283022577-root"></a>

## [AI 小说创作助手](../../plugins/wooooooooood--ai-fiction-writer/INSIGHT.md)

[![GitHub ★ 88](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=88&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wooooooooood/ai-fiction-writer) [![最新发布 2026-12-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ai-fiction-writer)

> **用途**：长篇作者续写时可以集中核对前文片段和人物设定。[Q02](../../plugins/wooooooooood--ai-fiction-writer/INSIGHT.md#research-q02)

> **亮点**：章节材料包标出缺失切片和截断位置，作者可以回查原件再确认细纲。[Q02](../../plugins/wooooooooood--ai-fiction-writer/INSIGHT.md#research-q02)

> **思考**：回修早期章节时，按目录末尾选择的切片可能带入后文信息。合演提示也不能保证角色只看到了该看的材料。[Q03](../../plugins/wooooooooood--ai-fiction-writer/INSIGHT.md#research-q03)

> **建议**：可尝试按目标章号过滤切片，比较早期章节回修时越界与遗漏是否同时减少。[Q04](../../plugins/wooooooooood--ai-fiction-writer/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/wooooooooood--ai-fiction-writer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332164591-root"></a>

## [AIGC Canvas](../../plugins/huanlinoto--dsh-plugin-aigc-canvas/INSIGHT.md)

[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas) [![npm 30d 954](https://img.shields.io/static/v1?label=npm+30d&message=954&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@huanlin/dsh-plugin-aigc-canvas) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@huanlin/dsh-plugin-aigc-canvas)

> **用途**：反复使用素材进行设计小样的人员，需要隔离临时文件、提示和多个版本以便交接。

> **亮点**：当前源码的代表路径先返回供应方响应并保存在会话，再由独立的放置工具读文件、定位现有参考并保存节点，边另外登记。[Q01](../../plugins/huanlinoto--dsh-plugin-aigc-canvas/INSIGHT.md#research-q01)

> **思考**：README 后段称仅 stub，但当前实现另有对已配置供应方的真实调用。[Q02](../../plugins/huanlinoto--dsh-plugin-aigc-canvas/INSIGHT.md#research-q02)

> **建议**：未验证假设：相邻图示和引用可减少版本寻回。[Q03](../../plugins/huanlinoto--dsh-plugin-aigc-canvas/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/huanlinoto--dsh-plugin-aigc-canvas/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-937970237-skills-dsh-plugin-aitoearn"></a>

## [AiToEarn](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md)

[![GitHub ★ 30,803](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30%2C803&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yikart/AiToEarn)

> **用途**：已有渠道的运营人员可在 DSH 准备一件样稿，并把最终素材地址和逐渠道任务状态交给审核人。[Q01](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md#research-q01)

> **亮点**：把按内容任务编排的本地 Skill 与当前站点的 OAuth 工具接到同一 DSH profile。用户可用一套操作约定追踪素材任务与渠道记录，具体工具仍随站点和账号变化。[Q01](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md#research-q01) [Q02](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md#research-q02)

> **思考**：命令行验证只要求发现诊断以外的工具，仍可能无法查询渠道。注册中途失败还会丢失旧工具。即便能创建发布流，排队和人工接力仍需逐渠道确认。[Q02](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md#research-q02) [Q03](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md#research-q03) [Q04](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md#research-q04)

> **建议**：可试验逐渠道证据回执，用现有任务 ID、记录状态及链接区分排队、人工交接和终态，并检查它会不会减少误判或重复提交。这个设计尚未验证。[Q06](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/yikart--aitoearn--skills-dsh-plugin-aitoearn/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1401476500-root"></a>

## [Answer Me With HTML](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md)

[![GitHub ★ 7,073](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C073&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/QingYunA/answer-me-with-html)

> **用途**：需要把逐行解释交给同事复核的作者。[Q01](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md#research-q01)

> **亮点**：行号与讲解步骤绑定，并给静态阅读保留步骤表。[Q01](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md#research-q01)

> **思考**：导出页可能带原稿和图片，页面副本无法证明回复已经送达。[Q02](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md#research-q02)

> **建议**：步骤旁加核对标记或能帮助读者找出错行。[Q03](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/qingyuna--answer-me-with-html/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1436514499-root"></a>

## [AnyAudio](../../plugins/cloudoyx--any-audio/INSIGHT.md)

[![GitHub ★ 90](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=90&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cloudoyx/any-audio) [![npm 30d 6,831](https://img.shields.io/static/v1?label=npm+30d&message=6%2C831&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-any-audio) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-any-audio)

> **用途**：在 DSH 制作短播客、解说或视频配音，需要保留可调整的素材、剪辑位置和导出结果。

> **亮点**：[Q01](../../plugins/cloudoyx--any-audio/INSIGHT.md#research-q01) 与 [Q02](../../plugins/cloudoyx--any-audio/INSIGHT.md#research-q02) 支持的贡献是把音频素材生成后的 Agent 工程操作、人工剪辑和渲染连到同一时间轴。

> **思考**：[Q02](../../plugins/cloudoyx--any-audio/INSIGHT.md#research-q02) 的浏览器草稿和正式项目可导出不同状态，[Q03](../../plugins/cloudoyx--any-audio/INSIGHT.md#research-q03) 显示 TTS、视频及 MP3 存在环境前提。验收依赖导出后试听及版本确认。

> **建议**：[Q05](../../plugins/cloudoyx--any-audio/INSIGHT.md#research-q05) 提出基于起始正式版本在保存时提示冲突，再通过交叉修改测量丢失与误报。

[查看完整分析](../../plugins/cloudoyx--any-audio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1175716983-root"></a>

## [Atlas Cloud Skills](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md)

[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AtlasCloudAI/atlas-cloud-skills)

> **用途**：使用云端生成模型的创作者或开发者可参考多媒体 API、视频规划和提示规范。

> **亮点**：[Q01](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md#research-q01) 与 [Q02](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md#research-q02) 显示项目组合多份技能和可恢复视频任务脚本；模型生成能力来自外部服务，不归因于本集合。

> **思考**：[Q03](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md#research-q03) 的素材和凭据会进入外部路径；[Q02](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md#research-q02) 直接脚本的音轨重试可能产生额外生成，不应将托管连接器报价机制假定适用。

> **建议**：[Q05](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md#research-q05) 提出覆盖直接脚本提交与重试的预算和恢复状态提示；若不能改善决策或代价过高则否定。

[查看完整分析](../../plugins/atlascloudai--atlas-cloud-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1220744720-root"></a>

## [Awesome GPT-Image2](../../plugins/freestylefly--awesome-gpt-image-2/INSIGHT.md)

[![GitHub ★ 35,670](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=35%2C670&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/freestylefly/awesome-gpt-image-2)

> **用途**：经常制作商品海报和活动视觉的编辑可以查找模板、保留案例号并交接一份待审阅的提示词。

> **亮点**：[Q01](../../plugins/freestylefly--awesome-gpt-image-2/INSIGHT.md#research-q01) 将按类别选例、提示词分块和案例号交接连成一条可查路径，便于编辑复用构图与文案约束。

> **思考**：[Q02](../../plugins/freestylefly--awesome-gpt-image-2/INSIGHT.md#research-q02) 专题的复刻只给出单次结果，原图条件和工具返回模型 ID 缺失限制了模型归因。

> **建议**：[Q04](../../plugins/freestylefly--awesome-gpt-image-2/INSIGHT.md#research-q04) 图片旁直接标出未知模型与原图条件，可能减少将复刻误读为版本排名的情况，需用归因题和提示词查找任务验证。

[查看完整分析](../../plugins/freestylefly--awesome-gpt-image-2/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1450152374-root"></a>

## [Bluxe 生图工作台](../../plugins/guohwa--dsh-plugin-image-workbench/INSIGHT.md)

[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/guohwa/dsh-plugin-image-workbench) [![npm 30d 17,898](https://img.shields.io/static/v1?label=npm+30d&message=17%2C898&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-image-workbench) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-image-workbench)

> **用途**：在 DSH 撰写文案、经常需要图片草稿并管理历史的内容作者。[Q01](../../plugins/guohwa--dsh-plugin-image-workbench/INSIGHT.md#research-q01)

> **亮点**：把图像任务和启动诊断接入同一 DSH 界面，可少一次切换窗口并在本地继续核对历史。[Q01](../../plugins/guohwa--dsh-plugin-image-workbench/INSIGHT.md#research-q01)

> **思考**：端口有响应只代表已监听，不能证明后端身份、模型可用或任务结束。失败时须以实际回执和文件确认。[Q02](../../plugins/guohwa--dsh-plugin-image-workbench/INSIGHT.md#research-q02)

> **建议**：待验证：按本机端口、API 识别和上游出图分开显示状态。若不降低误诊或误重试，保留现有信息设计。[Q03](../../plugins/guohwa--dsh-plugin-image-workbench/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/guohwa--dsh-plugin-image-workbench/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1460846420-root"></a>

## [Cheso Design](../../plugins/cheso-ai-platform--dsh-cheso-design/INSIGHT.md)

[![GitHub ★ 50](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=50&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cheso-ai-platform/dsh-cheso-design) [![npm 30d 30,345](https://img.shields.io/static/v1?label=npm+30d&message=30%2C345&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cheso-design) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cheso-design)

> **用途**：已有 Cheso 工作流的内容制作人员，从 DSH 对话提交一项公开素材设计任务并验证产物。

> **亮点**：保留对话上下文中的提交、项目后续问答与可回看的预览，同时保留站点和任务身份。[Q01](../../plugins/cheso-ai-platform--dsh-cheso-design/INSIGHT.md#research-q01)[Q03](../../plugins/cheso-ai-platform--dsh-cheso-design/INSIGHT.md#research-q03)

> **思考**：本地授权之后附件仍进入外部服务，结束当前等待也不会自动停止外部任务。[Q02](../../plugins/cheso-ai-platform--dsh-cheso-design/INSIGHT.md#research-q02)[Q03](../../plugins/cheso-ai-platform--dsh-cheso-design/INSIGHT.md#research-q03)

> **建议**：将等待结束、真正停止与已交付资产按同一任务身份呈现，可能减少误报或重复操作。[Q04](../../plugins/cheso-ai-platform--dsh-cheso-design/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/cheso-ai-platform--dsh-cheso-design/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1232876215-zhizhen-cut"></a>

## [Cutline 切线](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lizzkkafei/my-projects) [![npm 30d 759](https://img.shields.io/static/v1?label=npm+30d&message=759&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-cut) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-cut)

> **用途**：在 DSH 会话旁要合并、删减或排列几段短素材的内容制作者可先试公开短样 见 [Q01](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md#research-q01)。

> **亮点**：把浏览器导入、时间线和可下载视频接在同一窗口的会话入口 见 [Q01](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md#research-q01) 与 [Q02](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md#research-q02)。

> **思考**：素材没有持久工程承诺，导出编码视浏览器支持，不保证所有平台输出 MP4 见 [Q02](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md#research-q02) 与 [Q03](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md#research-q03)。

> **建议**：可以在编辑前展示实际录制能力和目标播放器，验证是否减少交付前的格式返工 见 [Q04](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/lizzkkafei--my-projects--zhizhen-cut/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1368481604-packages-deepblend-bundle"></a>

## [DeepBlend Studio Bundle](../../plugins/pearjelly--deep-blend--packages-deepblend-bundle/INSIGHT.md)

[![GitHub ★ 101](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=101&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/pearjelly/deep-blend) [![npm 30d 6,813](https://img.shields.io/static/v1?label=npm+30d&message=6%2C813&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepblend/dsh-blender-bundle) [![最新发布 2026-10-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepblend/dsh-blender-bundle)

> **用途**：需要 Agent 辅助三维创作的 DSH 用户。

> **亮点**：[Q01](../../plugins/pearjelly--deep-blend--packages-deepblend-bundle/INSIGHT.md#research-q01) 想在 DSH 进行场景编辑与渲染的用户通过 bundle 一次挂载 runtime、host 和 UI。lib 入口转出 UI，patch 明确将模型工具留给 agent preset，避免进程级组合给所有会话注册。相比手配多个插件，bundle 提供统一分发与配置。

> **思考**：[Q02](../../plugins/pearjelly--deep-blend--packages-deepblend-bundle/INSIGHT.md#research-q02) bundle 组合的是直接依赖，审批与任务恢复需核查 host 及实际工具调用。host 渲染门说明批准属于 harness 层，由调用方重发带 grant；patch 的配置覆盖按作者说明为整体替换，因此运营配置遗漏可能改变默认。不能只因配置里有阈值就认定所有入口强制审批。

> **建议**：[Q04](../../plugins/pearjelly--deep-blend--packages-deepblend-bundle/INSIGHT.md#research-q04) 对照当前 host 审批和任务流程，试验用任务 ID、执行代和落盘帧读回确认取消。延迟结果及取消后恢复对照重复帧和误完成，若没有改善则撤回。

[查看完整分析](../../plugins/pearjelly--deep-blend--packages-deepblend-bundle/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335095892-packages-deepseek-design"></a>

## [DeepSeek Design](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md)

[![GitHub ★ 2,215](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C215&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/deepseek-design) [![npm 30d 3,175](https://img.shields.io/static/v1?label=npm+30d&message=3%2C175&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign)

> **用途**：现有 DSH 用户在同一模板上反复改网页或演示，希望审阅者仍可直接打开和修改交付。

> **亮点**：[Q01](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q01) 将原生面板的会话、文件和交付连接起来，[Q02](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q02) 的修订绑定可保留非目标源码，[Q04](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q04) 让标注直接回到现会话。

> **思考**：[Q02](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q02) 的源码区间保留无法保证长文排版和导出。模型与外部发布分别需核对实际处理路径，见 [Q04](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q04) 和 [Q05](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q05)。

> **建议**：[Q06](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md#research-q06) 提出一项待验证假设。原生会话中按修订编辑文本，可能减少改模板时的版式返工，保留确认过的 HTML 作为退路。

[查看完整分析](../../plugins/devin-axis--deepseek-design--packages-deepseek-design/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335095892-root"></a>

## [DeepSeek Design 分发与贡献入口](../../plugins/devin-axis--deepseek-design/INSIGHT.md)

[![GitHub ★ 1,661](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C661&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/deepseek-design)

> **用途**：需要在 DSH 对话和视觉界面之间交接设计文件的创作者及贡献者。[Q01](../../plugins/devin-axis--deepseek-design/INSIGHT.md#research-q01)

> **亮点**：根仓整合三个包的发现、来源和贡献路径；具体交互能力归各子组件，待分别验收。[Q01](../../plugins/devin-axis--deepseek-design/INSIGHT.md#research-q01) [Q02](../../plugins/devin-axis--deepseek-design/INSIGHT.md#research-q02)

> **思考**：作者描述的可编辑与导出流程尚未在子包及宿主验证，source-available 许可也限制部分使用范围。[Q03](../../plugins/devin-axis--deepseek-design/INSIGHT.md#research-q03)

> **建议**：未验证假设：AI 与人工交接时展示受影响文件和基线，可减少覆盖；须对照已有选区与撤销功能验证。[Q05](../../plugins/devin-axis--deepseek-design/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/devin-axis--deepseek-design/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335095892-packages-deepseek-idesign"></a>

## [DeepSeek iDesign](../../plugins/devin-axis--deepseek-design--packages-deepseek-idesign/INSIGHT.md)

[![GitHub ★ 2,238](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C238&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/deepseek-design) [![npm 30d 3,136](https://img.shields.io/static/v1?label=npm+30d&message=3%2C136&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign)

> **用途**：在 DSH Web 对话中反复修订 HTML 原型的设计协作者需要在当前文件中精确定位元素，再把一项改动交给对话。[Q01](../../plugins/devin-axis--deepseek-design--packages-deepseek-idesign/INSIGHT.md#research-q01)

> **亮点**：把同会话的原型预览和可复核的选区草稿接在一起，设计者可继续沿用工作区里的 HTML 和样式文件，交接时少一步手工描述定位。[Q01](../../plugins/devin-axis--deepseek-design--packages-deepseek-idesign/INSIGHT.md#research-q01)

> **思考**：普通保存的修改时间检测有前提，模板成功替换后还会移除旧备份。两个渠道同时写的恢复边界需用副本核对。[Q02](../../plugins/devin-axis--deepseek-design--packages-deepseek-idesign/INSIGHT.md#research-q02)

> **建议**：待验证：在覆盖或换模板前展示文件差异与读取基线，可让人发现外部改动。若对照中误覆盖未降，或更慢且没有减错，停止采用该交互。[Q03](../../plugins/devin-axis--deepseek-design--packages-deepseek-idesign/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/devin-axis--deepseek-design--packages-deepseek-idesign/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335095892-packages-deepseek-ivideo"></a>

## [deepseek-ivideo](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md)

[![GitHub ★ 1,661](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C661&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/deepseek-design) [![npm 30d 1,023](https://img.shields.io/static/v1?label=npm+30d&message=1%2C023&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-ivideo) [![最新发布 2026-08-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-ivideo)

> **用途**：DSH 用户希望在对话和视频时间线之间迭代短视频。

> **亮点**：[Q01](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md#research-q01) 会话中提供视频视图；[Q02](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md#research-q02) 工作区绑定和模型校验为可解释接线，编辑渲染继承打包运行时。

> **思考**：[Q03](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md#research-q03) 失败回滚是尽力操作，[Q04](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md#research-q04) 0.2.x 超出 peer 上界；视频效果未验收。

> **建议**：[Q05](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md#research-q05) 假设将检查范围、项目和成片绑定为收据帮助决定是否审片；尚未验证。

[查看完整分析](../../plugins/devin-axis--deepseek-design--packages-deepseek-ivideo/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335058602-root"></a>

## [DirectorX视频生产插件](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md)

[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LaplaceYoung/dsh-directorx)

> **用途**：DirectorX0.2.0是原生DSH垂直视频生产插件，含模型工具、分镜画布客户端、bundled Skills/知识配方及媒体管线，不是另一个独立Agent runtime。它面向在DSH把brief转脚本/镜头、生成素材、人工审阅并交付视频的创作者；Agent loop/提问审批/会话由宿主提供，生成质量来自外部模型，媒体处理来自FFmpeg。成功是符合brief且素材/剪辑/声音/字幕可核的可用成片和可继续修订的项目，不是命令多/画布有节点。

> **亮点**：[Q01](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q01)视频垂直工具/知识接线；[Q02](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q02)项目/参考/提案与代表生成链；[Q04](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q04)可改时间线、本地编辑和技术QC反馈。

> **思考**：[Q03](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q03)proposal可自批、inBudget常量true/批准非单次能力，cancel仅本地账本；[Q04](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q04)QC不验创作发布质量；[Q05](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q05)数据/资源/费用和恢复仍待验证。

> **建议**：[Q06](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md#research-q06)不可自批单次生成能力/费用任务回执与技术+创作+来源分层签收，故障对照验重复费用和净成本，未实现。

[查看完整分析](../../plugins/laplaceyoung--dsh-directorx/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1371788896-root"></a>

## [DrawAI](../../plugins/fourzkw--dsh-drawai/INSIGHT.md)

[![GitHub ★ 1,005](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C005&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fourzkw/dsh-drawai) [![npm 30d 24,975](https://img.shields.io/static/v1?label=npm+30d&message=24%2C975&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drawai) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drawai)

> **用途**：研发人员反复更新流程图和录屏说明，需要可编辑的原稿及可以复核的短片。

> **亮点**：使用者原先在画布和剪辑软件各存一份素材。[Q01](../../plugins/fourzkw--dsh-drawai/INSIGHT.md#research-q01)

> **思考**：工具执行先判会话只读和编辑 baseRevision，提交后另外写事务历史；记录历史出错可留下已保存时间线，只提示该次不能跨会话撤销。[Q02](../../plugins/fourzkw--dsh-drawai/INSIGHT.md#research-q02)

> **建议**：未验证假设：复用一份画布原稿能减少维护演示素材的来回更新。[Q04](../../plugins/fourzkw--dsh-drawai/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/fourzkw--dsh-drawai/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1371849030-root"></a>

## [DSH Agnes Studio](../../plugins/zmm863-commits--dsh-agnes-studio/INSIGHT.md)

[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zmm863-commits/dsh-agnes-studio) [![npm 30d 5,950](https://img.shields.io/static/v1?label=npm+30d&message=5%2C950&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agnes-studio) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agnes-studio)

> **用途**：短剧作者为不同画幅准备投稿文件。[Q01](../../plugins/zmm863-commits--dsh-agnes-studio/INSIGHT.md#research-q01)

> **亮点**：同一片源可一次指定多种画幅，每项单独返回地址。[Q01](../../plugins/zmm863-commits--dsh-agnes-studio/INSIGHT.md#research-q01)

> **思考**：一份成功就可能显示整批成功，归一化也可能跳过缺失滤镜。[Q02](../../plugins/zmm863-commits--dsh-agnes-studio/INSIGHT.md#research-q02)

> **建议**：按目标逐项确认或能减少漏交。[Q03](../../plugins/zmm863-commits--dsh-agnes-studio/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/zmm863-commits--dsh-agnes-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1368569221-root"></a>

## [DSH Blender Plugin](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md)

[![GitHub ★ 2,449](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C449&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sixtysevenlf/dsh-blender-plugin) [![npm 30d 15,042](https://img.shields.io/static/v1?label=npm+30d&message=15%2C042&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin)

> **用途**：反复核对 Blender 场景预览和交付工件的维护者，要能追查一次作业及其验收覆盖。

> **亮点**：[Q01](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md#research-q01) 将长作业和其他操作分进可调用的 DSH 入口，通过作业标识回查。[Q02](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md#research-q02) 的质量门回执能核对跑了哪些检查。

> **思考**：[Q02](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md#research-q02) 中终态、取消和质量门属于独立证据，导出还会挑选或跳过对象。只有一个文件或一个回执不能完成交付验证。

> **建议**：[Q04](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md#research-q04) 提议用场景版本及导出对象指纹绑定作业和质量门回执。用可控缺陷场景检查误交付与重跑负担，尚未验证。

[查看完整分析](../../plugins/sixtysevenlf--dsh-blender-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340918386-root"></a>

## [DSH ComfyUI](../../plugins/fandc520--dsh-comfyui/INSIGHT.md)

[![GitHub ★ 161](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=161&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fandc520/dsh-comfyui) [![npm 30d 6,235](https://img.shields.io/static/v1?label=npm+30d&message=6%2C235&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-comfyui) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-comfyui)

> **用途**：在 DSH 调用已有 ComfyUI 工作流的创作者可减少操作切换。

> **亮点**：[Q01](../../plugins/fandc520--dsh-comfyui/INSIGHT.md#research-q01) 把参数和媒体结果连到会话。

> **思考**：[Q03](../../plugins/fandc520--dsh-comfyui/INSIGHT.md#research-q03) 背景作业检查可能发生在远端提交之后。

> **建议**：[Q05](../../plugins/fandc520--dsh-comfyui/INSIGHT.md#research-q05) 验证预检能否减少失败重试时的重复。

[查看完整分析](../../plugins/fandc520--dsh-comfyui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425216193-root"></a>

## [DSH Design Studio](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md)

[![GitHub ★ 295](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=295&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/OrderG-X/dsh-design-studio) [![npm 30d 22,677](https://img.shields.io/static/v1?label=npm+30d&message=22%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-studio) [![最新发布 2026-12-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-studio)

> **用途**：开发者与模型协作修改自有页面时，希望更快核对当前屏幕和落盘变更。

> **亮点**：更新新增会话级入口控制和连续模板试用返回，并保留实际源文件编辑入口。[Q01](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md#research-q01) [Q02](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md#research-q02) [Q03](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md#research-q03)

> **思考**：回去看原设计、关闭预览与撤销实际文件变更分别验证。[Q02](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md#research-q02) [Q03](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md#research-q03)

> **建议**：屏幕选择和会话开关可能减少错页及无关交互，真实成本需要对照。[Q04](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/orderg-x--dsh-design-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334828681-root"></a>

## [DSH Diagram](../../plugins/hanzhangzzz--dsh-diagram/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hanzhangzzz/dsh-diagram) [![npm 30d 1,927](https://img.shields.io/static/v1?label=npm+30d&message=1%2C927&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-diagram) [![最新发布 2026-09-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-diagram)

> **用途**：[Q01](../../plugins/hanzhangzzz--dsh-diagram/INSIGHT.md#research-q01) 反复修订架构和流程图

> **亮点**：[Q01](../../plugins/hanzhangzzz--dsh-diagram/INSIGHT.md#research-q01) 同一张可改图在对话和浏览器画布之间流转

> **思考**：[Q02](../../plugins/hanzhangzzz--dsh-diagram/INSIGHT.md#research-q02) 复杂图可读性及冲突恢复待验

> **建议**：[Q03](../../plugins/hanzhangzzz--dsh-diagram/INSIGHT.md#research-q03) 一轮生成、编辑和读回可减少在外部编辑器重贴内容

[查看完整分析](../../plugins/hanzhangzzz--dsh-diagram/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1497566839-root"></a>

## [DSH Explore](../../plugins/beacon-ai-labs--dsh-explore/INSIGHT.md)

[![GitHub ★ 69](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=69&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/beacon-ai-labs/dsh-explore) [![npm 30d 56,981](https://img.shields.io/static/v1?label=npm+30d&message=56%2C981&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@beacon-ai-labs/dsh-explore) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@beacon-ai-labs/dsh-explore)

> **用途**：创作者选中社区作品后，希望带着原作信息进入自己的工作区继续修改。

> **亮点**：选中的作品标识能随建会话请求传入，减少在网站和对话间手动传递的步骤。[Q01](../../plugins/beacon-ai-labs--dsh-explore/INSIGHT.md#research-q01)

> **思考**：为了保持滚动位置，列表可能暂存更新。创作者看到的是准备改编的那一版吗？[Q02](../../plugins/beacon-ai-labs--dsh-explore/INSIGHT.md#research-q02)

> **建议**：在待刷新时对照选中作品的修订标识，或能减少从旧版本起稿的次数。[Q03](../../plugins/beacon-ai-labs--dsh-explore/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/beacon-ai-labs--dsh-explore/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334517459-root"></a>

## [DSH FFmpeg](../../plugins/stardustlc666--dsh-ffmpeg/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-ffmpeg) [![npm 30d 18,436](https://img.shields.io/static/v1?label=npm+30d&message=18%2C436&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ffmpeg) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ffmpeg)

> **用途**：重复剪辑软件验收短片的开发人员要保持原件并得到具有所需时段的输出。

> **亮点**：用户从手工探测和输时间改用工具。[Q01](../../plugins/stardustlc666--dsh-ffmpeg/INSIGHT.md#research-q01)

> **思考**：输出路径总在写前检查源和目标，默认找新文件名；这只解决同名等明确情况，仍要选择临时目录管理并发。[Q02](../../plugins/stardustlc666--dsh-ffmpeg/INSIGHT.md#research-q02)

> **建议**：未验证假设：常规短片裁切可自动给出更多输出核对线索。[Q03](../../plugins/stardustlc666--dsh-ffmpeg/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/stardustlc666--dsh-ffmpeg/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337152948-root"></a>

## [DSH Galgame 生成器](../../plugins/baisama-cloud--dsh-galgame-generator/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/baisama-cloud/dsh-galgame-generator)

> **用途**：适合已有原创短剧本、素材和分支意见，需要交付可打开的低保真试玩的 DSH 用户。

> **亮点**：由同一剧本和素材生成主机预览与独立 HTML，把多个条件线和主要视觉状态折进可试玩原型。[Q01](../../plugins/baisama-cloud--dsh-galgame-generator/INSIGHT.md#research-q01)

> **思考**：宿主构建成功时独立文件仍可能写入失败；作品预览、素材与存档要在目标环境单独核对。[Q02](../../plugins/baisama-cloud--dsh-galgame-generator/INSIGHT.md#research-q02)

> **建议**：在结果中分别核对分支、资源和独立文件，可能减少下载后才发现分支或图像不全。[Q03](../../plugins/baisama-cloud--dsh-galgame-generator/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/baisama-cloud--dsh-galgame-generator/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1462645770-root"></a>

## [DSH Images](../../plugins/kadaliao--dsh-images/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kadaliao/dsh-images) [![npm 30d 8,100](https://img.shields.io/static/v1?label=npm+30d&message=8%2C100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kadaliao/dsh-images) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kadaliao/dsh-images)

> **用途**：创作者在同一会话连续修改获准素材。[Q01](../../plugins/kadaliao--dsh-images/INSIGHT.md#research-q01)

> **亮点**：编辑失败时保留错误，避免悄悄丢弃参考图重新生成。[Q01](../../plugins/kadaliao--dsh-images/INSIGHT.md#research-q01)

> **思考**：图库出现新图后，下一轮能否直接引用？[Q02](../../plugins/kadaliao--dsh-images/INSIGHT.md#research-q02)

> **建议**：连续两轮的上传次数可以检验素材搬运是否减少。[Q04](../../plugins/kadaliao--dsh-images/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/kadaliao--dsh-images/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1412882758-root"></a>

## [DSH Infinite Canvas](../../plugins/ninkch--dsh-infinite_canvas/INSIGHT.md)

[![GitHub ★ 129](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=129&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NINKCH/dsh-infinite_canvas) [![npm 30d 9,997](https://img.shields.io/static/v1?label=npm+30d&message=9%2C997&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ninkch/dsh-infinite-canvas) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ninkch/dsh-infinite-canvas)

> **用途**：[Q01](../../plugins/ninkch--dsh-infinite_canvas/INSIGHT.md#research-q01) 反复管理多场分镜与素材。

> **亮点**：[Q01](../../plugins/ninkch--dsh-infinite_canvas/INSIGHT.md#research-q01) 在同一画布组织素材生成。

> **思考**：[Q02](../../plugins/ninkch--dsh-infinite_canvas/INSIGHT.md#research-q02) 预算指纹与实发段是否一致？

> **建议**：[Q03](../../plugins/ninkch--dsh-infinite_canvas/INSIGHT.md#research-q03) 用同一剩余工作清单可能缩小报价偏差。

[查看完整分析](../../plugins/ninkch--dsh-infinite_canvas/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1442716351-root"></a>

## [DSH MarkText](../../plugins/roland0511--dsh-marktext/INSIGHT.md)

[![GitHub ★ 590](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=590&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Roland0511/dsh-marktext) [![npm 30d 4,131](https://img.shields.io/static/v1?label=npm+30d&message=4%2C131&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-marktext) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-marktext)

> **用途**：持续修订 DSH 会话里的说明文档，用户希望边看渲染边修改并回到同一对话。

> **亮点**：[Q01](../../plugins/roland0511--dsh-marktext/INSIGHT.md#research-q01) 将已有 Muya 渲染编辑接到 DSH 文件与侧栏，减少外部工具切换，同时保留 Markdown 作数据源。

> **思考**：[Q02](../../plugins/roland0511--dsh-marktext/INSIGHT.md#research-q02) 的主保存有版本条件，但替代写入与主路径的授权和版本事务有差异。正式文档需先完成这两项验收。

> **建议**：[Q03](../../plugins/roland0511--dsh-marktext/INSIGHT.md#research-q03) 提出冲突时显式导出当前缓冲区为可追溯的副本，以减少重载时丢编辑。需比较可恢复比例和误发布率。

[查看完整分析](../../plugins/roland0511--dsh-marktext/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333696087-root"></a>

## [DSH Media Skills](../../plugins/mjorgin--dsh-media-skills/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MJorgin/dsh-media-skills) [![npm 30d 6,305](https://img.shields.io/static/v1?label=npm+30d&message=6%2C305&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-skills) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-skills)

> **用途**：文档或内容制作时，用户希望在 DSH 会话内核对图像并生成可复查草图。

> **亮点**：把读图技能、共享生图实现和工作区产物纳入宿主，支持对提供方选择及结果的回查，见 [Q01](../../plugins/mjorgin--dsh-media-skills/INSIGHT.md#research-q01)、[Q02](../../plugins/mjorgin--dsh-media-skills/INSIGHT.md#research-q02)。

> **思考**：读图会随配置向外部供应方发送材料，凭据会落在两种本地配置文件，见 [Q02](../../plugins/mjorgin--dsh-media-skills/INSIGHT.md#research-q02)、[Q03](../../plugins/mjorgin--dsh-media-skills/INSIGHT.md#research-q03)。

> **建议**：执行前展示供应方和发送范围，核对是否减少误配置及未预期的图片外发，见 [Q04](../../plugins/mjorgin--dsh-media-skills/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/mjorgin--dsh-media-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333611745-root"></a>

## [DSH MuseAI Tavern](../../plugins/yejiming--dsh-museai-tavern/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yejiming/dsh-museai-tavern) [![npm 30d 743](https://img.shields.io/static/v1?label=npm+30d&message=743&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yejiming/dsh-museai-tavern) [![最新发布 2026-09-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yejiming/dsh-museai-tavern)

> **用途**：面向常用 DSH 做角色写作、希望维护可复用世界及角色背景的用户。

> **亮点**：在宿主复用模型和会话槽位组织角色互动，同时处理专用流输出及存储，见 [Q01](../../plugins/yejiming--dsh-museai-tavern/INSIGHT.md#research-q01)、[Q02](../../plugins/yejiming--dsh-museai-tavern/INSIGHT.md#research-q02)。

> **思考**：存储域失败会继续用进程内存。模型选择和浏览器镜像各有数据边界，见 [Q02](../../plugins/yejiming--dsh-museai-tavern/INSIGHT.md#research-q02)、[Q03](../../plugins/yejiming--dsh-museai-tavern/INSIGHT.md#research-q03)。

> **建议**：向用户显示当前持久化可用状态和同步失败，验证能否减少重启后对已保存内容的误判，见 [Q04](../../plugins/yejiming--dsh-museai-tavern/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/yejiming--dsh-museai-tavern/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366449702-root"></a>

## [DSH Novel Forge](../../plugins/huangziyuan-general--dsh-novel-forge/INSIGHT.md)

[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/huangziyuan-general/dsh-novel-forge) [![npm 30d 12,193](https://img.shields.io/static/v1?label=npm+30d&message=12%2C193&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-forge) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-forge)

> **用途**：[Q01](../../plugins/huangziyuan-general--dsh-novel-forge/INSIGHT.md#research-q01) 用多版稿件改写一章并复核一致性。

> **亮点**：[Q01](../../plugins/huangziyuan-general--dsh-novel-forge/INSIGHT.md#research-q01) 可回读的写章约束和逐段冲突比较。

> **思考**：[Q02](../../plugins/huangziyuan-general--dsh-novel-forge/INSIGHT.md#research-q02) 正文、索引和持久检查点能否一致恢复？

> **建议**：[Q03](../../plugins/huangziyuan-general--dsh-novel-forge/INSIGHT.md#research-q03) 三路预览可降低拿错底稿的返工。

[查看完整分析](../../plugins/huangziyuan-general--dsh-novel-forge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333147218-root"></a>

## [DSH OpenMAIC](../../plugins/thu-maic--dsh-openmaic/INSIGHT.md)

[![GitHub ★ 113](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=113&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/THU-MAIC/dsh-openmaic)

> **用途**：教师需在 DSH 会话解释抽象概念并让学生操作。

> **亮点**：[Q01](../../plugins/thu-maic--dsh-openmaic/INSIGHT.md#research-q01) 提供课堂链接和会话中可操作的教学材料。

> **思考**：[Q03](../../plugins/thu-maic--dsh-openmaic/INSIGHT.md#research-q03) 外部 API、浏览器资源和教学正确性应分别核对。

> **建议**：[Q05](../../plugins/thu-maic--dsh-openmaic/INSIGHT.md#research-q05) 小型交互演示能减少备课切换并维持可复核性。

[查看完整分析](../../plugins/thu-maic--dsh-openmaic/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332212466-root"></a>

## [DSH OpenPencil](../../plugins/zseven-w--dsh-openpencil/INSIGHT.md)

[![GitHub ★ 204](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=204&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/dsh-openpencil) [![npm 30d 2,827](https://img.shields.io/static/v1?label=npm+30d&message=2%2C827&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-openpencil) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-openpencil)

> **用途**：需要在DSH对话里生成并继续人工修改设计稿的团队，可以交付.op文档及对应预览。

> **亮点**：[Q01](../../plugins/zseven-w--dsh-openpencil/INSIGHT.md#research-q01)、[Q02](../../plugins/zseven-w--dsh-openpencil/INSIGHT.md#research-q02) 将可编辑画布、对话预览和owner隔离草稿串成可核查交付链，版本与预览绑定避免把旧截图当当前结果。尚不能证明设计任务质量或工时改善。

> **思考**：[Q02](../../plugins/zseven-w--dsh-openpencil/INSIGHT.md#research-q02) exact代表渲染/文档一致，不代表设计符合需求；模型自审收到有界结构digest而非该通道的PNG像素，再finish可接受发布。结构gate和受控修正不能等同用户视觉验收。

> **建议**：[Q04](../../plugins/zseven-w--dsh-openpencil/INSIGHT.md#research-q04) 可把brief中的可观察验收项绑定最终图像/节点，经独立审阅与当前digest自审做同预算对照，计误发布和人工修改；这项收益未验证。

[查看完整分析](../../plugins/zseven-w--dsh-openpencil/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333560682-root"></a>

## [DSH Portable Tavern](../../plugins/xcnxnxnx--dsh-portable-tavern/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XCNXNXNX/dsh-portable-tavern) [![npm 30d 791](https://img.shields.io/static/v1?label=npm+30d&message=791&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-portable-tavern) [![最新发布 2026-10-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-portable-tavern)

> **用途**：在 DSH 中制作虚构角色卡和试聊的创作者

> **亮点**：同一 Web 入口组合角色卡、世界书和模型聊天。 [Q01](../../plugins/xcnxnxnx--dsh-portable-tavern/INSIGHT.md#research-q01)

> **思考**：代理身份边界及失败回执未测。[Q02](../../plugins/xcnxnxnx--dsh-portable-tavern/INSIGHT.md#research-q02)

> **建议**：比较两种工作流的实际模型用量及返工。[Q03](../../plugins/xcnxnxnx--dsh-portable-tavern/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/xcnxnxnx--dsh-portable-tavern/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1341430062-root"></a>

## [DSH Raw HTML](../../plugins/plolpl789--dsh-raw-html/INSIGHT.md)

[![GitHub ★ 94](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=94&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/plolpl789/dsh-raw-html)

> **用途**：用户希望会话中的 HTML 成为可阅读卡片。

> **亮点**：[Q01](../../plugins/plolpl789--dsh-raw-html/INSIGHT.md#research-q01) 整合 HTML 图表公式与风格约束。

> **思考**：[Q03](../../plugins/plolpl789--dsh-raw-html/INSIGHT.md#research-q03) 可信模式及宿主 bundle 修改要求独立检验。

> **建议**：[Q05](../../plugins/plolpl789--dsh-raw-html/INSIGHT.md#research-q05) 可减少外部预览切换。

[查看完整分析](../../plugins/plolpl789--dsh-raw-html/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334554520-root"></a>

## [DSH Remotion](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md)

[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-remotion) [![npm 30d 21,551](https://img.shields.io/static/v1?label=npm+30d&message=21%2C551&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remotion) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remotion)

> **用途**：制作短片的 DSH 用户可在同一个工作台保存模板工程、核对分镜，再交付视频和可编辑工程。

> **亮点**：[Q01](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md#research-q01) 把分镜与正式 Studio 预览放到同一条制作流程中；[Q02](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md#research-q02) 把 MP4 绑定到保存修订和工程目录。

> **思考**：[Q01](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md#research-q01) 的本地监看无法替代正式渲染验收；[Q04](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md#research-q04) 的源码包随当前修订变化，不能默认与某个历史成品配对。

> **建议**：[Q04](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md#research-q04) 提议把 MP4 与同修订源码、素材及环境信息作为一次成对交付，价值尚待对照。

[查看完整分析](../../plugins/stardustlc666--dsh-remotion/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334829805-root"></a>

## [DSH Roleplay](../../plugins/chinosk6--dsh-roleplay/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chinosk6/dsh-roleplay) [![npm 30d 2,856](https://img.shields.io/static/v1?label=npm+30d&message=2%2C856&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-roleplay) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-roleplay)

> **用途**：创作者在不同会话中管理角色创作和对话

> **亮点**：bundle 定义角色模式与创作预设，客户端配置会话对话区与设置页，角色会话入口区别于普通工作区。 见 [Q01](../../plugins/chinosk6--dsh-roleplay/INSIGHT.md#research-q01)。

> **思考**：两个会话预设各有局部工具，普通会话额外的图像工具按宿主设置启停。代码检查同名冲突，关闭会释放全局注册。允许附参考图时仍要逐项核对发送范围。 见 [Q02](../../plugins/chinosk6--dsh-roleplay/INSIGHT.md#research-q02)。

> **建议**：检查同角色跨两段对话的延续和退出 见 [Q04](../../plugins/chinosk6--dsh-roleplay/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/chinosk6--dsh-roleplay/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1345883186-root"></a>

## [DSH Short Video Studio](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fengyungithub/dsh-short-video-studio) [![npm 30d 4,437](https://img.shields.io/static/v1?label=npm+30d&message=4%2C437&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-short-video-studio) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-short-video-studio)

> **用途**：适合已维护 ComfyUI 并反复整理短镜头的创作者，见 [Q01](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md#research-q01)。

> **亮点**：用能力与档位组织已安装工作流，并关联会话画布及结果文件，见 [Q01](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md#research-q01) 与 [Q02](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md#research-q02)。

> **思考**：本地中断不能证明远端已停止。工具批准监听异常放行，HTTP 生成也有独立路径，见 [Q02](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md#research-q02) 与 [Q03](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md#research-q03)。

> **建议**：让任务先绑定后端 ID，重开时核对状态，测试能否避免重派生成，见 [Q05](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/fengyungithub--dsh-short-video-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1397312940-dsh-slidestudio"></a>

## [DSH SlideStudio](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/aa2246740/dsh-slidestudio)

> **用途**：反复将需求、调研或课件转成演示稿的 DSH 使用者，可在宿主直接进入项目。[Q01](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md#research-q01)

> **亮点**：把可恢复的工作界面和宿主入口组织在同一个插件载入周期。[Q01](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md#research-q01) [Q02](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md#research-q02)

> **思考**：能否交付可编辑文稿依赖模型、渲染制品、项目数据和 PPTX 打开后的内容。[Q03](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md#research-q03) [Q04](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md#research-q04)

> **建议**：同一用户从资料到可修改文件耗时减少且不损失图表能力，否则保留人工基线。[Q05](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/aa2246740--dsh-slidestudio--dsh-slidestudio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334088310-root"></a>

## [DSH Tavern](../../plugins/player-minepig--dsh-tavern/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Player-MINEPIG/dsh-tavern) [![npm 30d 2,313](https://img.shields.io/static/v1?label=npm+30d&message=2%2C313&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/pmp-dsh-tavern) [![最新发布 2026-10-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/pmp-dsh-tavern)

> **用途**：已有角色卡的 DSH 用户能在选定工作区管理开场和角色对话。[Q01](../../plugins/player-minepig--dsh-tavern/INSIGHT.md#research-q01)

> **亮点**：[Q03](../../plugins/player-minepig--dsh-tavern/INSIGHT.md#research-q03) 将未发出的开场草稿与真实会话历史分开，使用本地 claim 和原生请求标识确认首次发送。

> **思考**：[Q04](../../plugins/player-minepig--dsh-tavern/INSIGHT.md#research-q04) 的导入上下文可被模型看到，工具保护只是宿主策略；[Q02](../../plugins/player-minepig--dsh-tavern/INSIGHT.md#research-q02) 的导入回执也可能包含未解决的恢复。

> **建议**：[Q05](../../plugins/player-minepig--dsh-tavern/INSIGHT.md#research-q05) 可以让用户直接看到归档、首轮接纳和发布的各自证据，再验证是否减少误重发。

[查看完整分析](../../plugins/player-minepig--dsh-tavern/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1424114133-root"></a>

## [DSH to Figma](../../plugins/duoasa--dsh-to-figma/INSIGHT.md)

[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Duoasa/DSH-to-Figma)

> **用途**：dsh-to-figma0.4.0是原生DSH工具/Skill插件，另含CLI与Figma companion。目标是让Agent读取设计上下文并在目标文件产出设计师可继续编辑的原生图层/组件/布局，而非只给静态截图/建议。成功须目标文件与页面正确、结构/变量和视觉符合需求，截图可核且设计师接手成本合理，不是脚本返回节点ID。

> **亮点**：[Q01](../../plugins/duoasa--dsh-to-figma/INSIGHT.md#research-q01)、[Q02](../../plugins/duoasa--dsh-to-figma/INSIGHT.md#research-q02)本地可写原生画布、上下文/截图/资源与Work绑定、三后端分离和串行失败门禁，产物可继续编辑而非只给图。

> **思考**：[Q03](../../plugins/duoasa--dsh-to-figma/INSIGHT.md#research-q03)任意脚本开始后可部分变更、取消不撤执行，读取解除uncertain不等视觉验收；配对副本含token/同信任域，文档对不等页面对。[Q04](../../plugins/duoasa--dsh-to-figma/INSIGHT.md#research-q04)设计质量/平台条件与总成本仍需真实验收。

> **建议**：[Q05](../../plugins/duoasa--dsh-to-figma/INSIGHT.md#research-q05)提出未验证的目标/节点变量变更与视觉结构验收回执，用故障对照测错目标/重复和设计师返工，不把inspect当验收。

[查看完整分析](../../plugins/duoasa--dsh-to-figma/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1434973188-root"></a>

## [DSH Video Storyboard](../../plugins/saos-3624--dsh-video-storyboard/INSIGHT.md)

[![GitHub ★ 631](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=631&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SAOS-3624/dsh-video-storyboard) [![npm 30d 34,649](https://img.shields.io/static/v1?label=npm+30d&message=34%2C649&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-video-storyboard) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-video-storyboard)

> **用途**：剪辑者、讲解作者或复核者希望定位原片时间而少反复拖动进度条。

> **亮点**：[Q01](../../plugins/saos-3624--dsh-video-storyboard/INSIGHT.md#research-q01) 把切点、画面和时间窗关联并输出照片与索引，[Q02](../../plugins/saos-3624--dsh-video-storyboard/INSIGHT.md#research-q02) 提供按局部窗口补证。

> **思考**：[Q02](../../plugins/saos-3624--dsh-video-storyboard/INSIGHT.md#research-q02) 降级后的图像与转写仍可能产生结果，不能把可引用格式等同原片、字幕和细节正确。

> **建议**：[Q03](../../plugins/saos-3624--dsh-video-storyboard/INSIGHT.md#research-q03) 在时间索引提示镜头内快速变化的引用置信度，待用已知动作和相同图像预算检验。

[查看完整分析](../../plugins/saos-3624--dsh-video-storyboard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333759458-root"></a>

## [DSH Visual Plugin](../../plugins/jyh20030112--dsh-visual-plugin/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jyh20030112/dsh-visual-plugin) [![npm 30d 652](https://img.shields.io/static/v1?label=npm+30d&message=652&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-visual-plugin) [![最新发布 2026-10-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-visual-plugin)

> **用途**：希望集中管理模型视觉输出的 DSH 制作人员

> **亮点**：为 DSH 接入视觉设置和图像视频历史。 [Q01](../../plugins/jyh20030112--dsh-visual-plugin/INSIGHT.md#research-q01)

> **思考**：报错后图像和视频可能不同步。[Q02](../../plugins/jyh20030112--dsh-visual-plugin/INSIGHT.md#research-q02)

> **建议**：同一素材对照实际账单与产物。[Q03](../../plugins/jyh20030112--dsh-visual-plugin/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/jyh20030112--dsh-visual-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334666637-root"></a>

## [DSH with Pencil](../../plugins/iwaibaoli--dsh-with-pencil/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/IWAIBAOLI/dsh-with-pencil) [![npm 30d 940](https://img.shields.io/static/v1?label=npm+30d&message=940&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-with-pencil) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-with-pencil)

> **用途**：维护一个现有 .pen 原型，需要把当前选区和设计修改与设计说明放在同一会话。

> **亮点**：活动画布选区可随同会话传到提示，文件仍可在宿主上核查，见 [Q01](../../plugins/iwaibaoli--dsh-with-pencil/INSIGHT.md#research-q01)。

> **思考**：文件归属与保存冲突有检查，实际账户授权、引擎隔离与截图的模型去向仍须核实，见 [Q02](../../plugins/iwaibaoli--dsh-with-pencil/INSIGHT.md#research-q02)、[Q03](../../plugins/iwaibaoli--dsh-with-pencil/INSIGHT.md#research-q03)。

> **建议**：比较同一原型的选区定位成功率、保存形态和视觉核对工时，见 [Q04](../../plugins/iwaibaoli--dsh-with-pencil/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/iwaibaoli--dsh-with-pencil/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1420747575-root"></a>

## [DSH 图像视频工作室](../../plugins/q253595422--dsh-imagegen-video/INSIGHT.md)

[![GitHub ★ 126](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=126&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/q253595422/dsh-imagegen-video) [![npm 30d 11,257](https://img.shields.io/static/v1?label=npm+30d&message=11%2C257&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@q253595422/dsh-imagegen-video) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@q253595422/dsh-imagegen-video)

> **用途**：反复通过 DSH 交付视觉素材的制作人员

> **亮点**：在 DSH 管理图片、画布提案和镜头状态。 [Q01](../../plugins/q253595422--dsh-imagegen-video/INSIGHT.md#research-q01)

> **思考**：本地取消仍可能发生远程使用。[Q02](../../plugins/q253595422--dsh-imagegen-video/INSIGHT.md#research-q02)

> **建议**：以相同素材核耗时与费用及恢复。[Q03](../../plugins/q253595422--dsh-imagegen-video/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/q253595422--dsh-imagegen-video/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1341407028-root"></a>

## [DSH 红头公文工具](../../plugins/exelectron--dsh-tool-hongtou/INSIGHT.md)

[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ExElectron/dsh-tool-hongtou) [![npm 30d 256](https://img.shields.io/static/v1?label=npm+30d&message=256&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-hongtou) [![最新发布 2026-08-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-hongtou)

> **用途**：需要将授权会话内容整理为可人工审校的固定格式文档。

> **亮点**：[Q01](../../plugins/exelectron--dsh-tool-hongtou/INSIGHT.md#research-q01) 聊天到结构提纲和文件走同一命令，[Q02](../../plugins/exelectron--dsh-tool-hongtou/INSIGHT.md#research-q02) 模型失败后仍可呈现草稿来源。

> **思考**：[Q03](../../plugins/exelectron--dsh-tool-hongtou/INSIGHT.md#research-q03) XML 通过只表示若干预期格式标记存在。嵌入图样没有签发授权，仍要独立检查内容、实际版式和发布资格。

> **建议**：[Q03](../../plugins/exelectron--dsh-tool-hongtou/INSIGHT.md#research-q03) 对照人工套版的返修次数和事实错漏。

[查看完整分析](../../plugins/exelectron--dsh-tool-hongtou/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1427791087-root"></a>

## [dsh-blend-preview](../../plugins/439436269-ctrl--dsh-blend-preview/INSIGHT.md)

[![npm 30d 44](https://img.shields.io/static/v1?label=npm+30d&message=44&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blend-preview) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blend-preview)

> **用途**：适合已有Blender环境、在DSH工作区反复检查静态几何和尺寸的人；纹理动画与最终渲染须回到Blender，旧包迁移需先核对。[Q01](../../plugins/439436269-ctrl--dsh-blend-preview/INSIGHT.md#research-q01)

> **亮点**：相对手工导出GLB或切换Blender，增量是工作区文件触发、本地转换缓存与侧栏检查的一体流程；Blender导出和glTF本身不是本项目原创。[Q01](../../plugins/439436269-ctrl--dsh-blend-preview/INSIGHT.md#research-q01)

> **思考**：缓存以大小和mtime识别版本，且查看器省略纹理动画；显示成功不等于当前内容或最终视觉验收成立。认证也不等同项目文件沙箱。[Q02](../../plugins/439436269-ctrl--dsh-blend-preview/INSIGHT.md#research-q02) [Q04](../../plugins/439436269-ctrl--dsh-blend-preview/INSIGHT.md#research-q04)

> **建议**：未验证假设是把内容新鲜度及表示缺口作为预览交付的一部分，以减少旧缓存和视觉误验；对照同元数据改写、纹理模型与Blender直接打开，若误验不降或复核更慢则否定。[Q05](../../plugins/439436269-ctrl--dsh-blend-preview/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/439436269-ctrl--dsh-blend-preview/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334049596-root"></a>

## [dsh-blender](../../plugins/cheshirejcat--blender/INSIGHT.md)

[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/CheshireJCat/blender) [![npm 30d 5,667](https://img.shields.io/static/v1?label=npm+30d&message=5%2C667&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender) [![最新发布 2026-10-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender)

> **用途**：面向已有 Blender 环境的 DSH 用户，将小型三维资产制作、场景检查和模型交接放进对话工具流程，保留可编辑 .blend、便携模型及预览证据。具体流程与合格结果见 [Q01](../../plugins/cheshirejcat--blender/INSIGHT.md#research-q01)。

> **亮点**：插件把Blender操作、结构报告、导出回读和上游领域知识接到DSH，提供可调用的制作与诊断入口，这是宿主集成增量。回读虽独立启动进程，却没有显式清场或默认绑定新增对象，不能将其描述为空场景资产验收；建模算法和知识配方也不归为本插件原创。[Q01](../../plugins/cheshirejcat--blender/INSIGHT.md#research-q01) [Q03](../../plugins/cheshirejcat--blender/INSIGHT.md#research-q03)

> **思考**：最影响当前采用的是报告验证的对象是否真来自目标资产。导入没有清场，回读默认验证整个场景，初始网格在特定条件下可能掩盖资产未增加网格；该后果是源码推断，未复现。passed又仅表示profile没有硬错误，导出不依赖该报告；加上任意Python本机权限，当前不足以凭报告信任完整交付。[Q02](../../plugins/cheshirejcat--blender/INSIGHT.md#research-q02) [Q03](../../plugins/cheshirejcat--blender/INSIGHT.md#research-q03)

> **建议**：优先研究导入来源范围：记录并核对新增对象，验证只作用目标集合，拒绝空集合并绑定输入摘要/profile，避免把启动场景对象当目标资产。用无新增网格、仅非网格、正常网格对照误通过、误拒和人工核对量；若仍借用启动网格或正常资产损失抵消改善，应否定该方向。模型摘要和人工视觉交接应在来源范围明确后再研究，均未验证或实现。[Q05](../../plugins/cheshirejcat--blender/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/cheshirejcat--blender/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1388372309-integrations-deepseek-harness"></a>

## [dsh-brewreel](../../plugins/finderchangchang--brewreel--integrations-deepseek-harness/INSIGHT.md)

[![GitHub ★ 179](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=179&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Finderchangchang/brewreel) [![npm 30d 1,432](https://img.shields.io/static/v1?label=npm+30d&message=1%2C432&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-brewreel) [![最新发布 2026-10-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-brewreel)

> **用途**：需要从固定模板制作短竖版宣传片的开发者和内容人员。

> **亮点**：[Q01](../../plugins/finderchangchang--brewreel--integrations-deepseek-harness/INSIGHT.md#research-q01) 把分镜、渲染和可交付文件回执连接为宿主工具路径。

> **思考**：[Q02](../../plugins/finderchangchang--brewreel--integrations-deepseek-harness/INSIGHT.md#research-q02) 路径、环境和哈希约束有各自范围，成片仍需人审核。[Q03](../../plugins/finderchangchang--brewreel--integrations-deepseek-harness/INSIGHT.md#research-q03) 渲染依赖较重且有明确宿主边界。

> **建议**：[Q04](../../plugins/finderchangchang--brewreel--integrations-deepseek-harness/INSIGHT.md#research-q04) 标记最终产物来自当前渲染还是已有文件复核，检验能否减少错交。

[查看完整分析](../../plugins/finderchangchang--brewreel--integrations-deepseek-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338622432-root"></a>

## [dsh-cosplay](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZelinW1/dsh-cosplay) [![npm 30d 3,711](https://img.shields.io/static/v1?label=npm+30d&message=3%2C711&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cosplay) [![最新发布 2026-10-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cosplay)

> **用途**：适合反复以相同人物设定进行对话创作的 DSH 用户。正确结果是角色设定可复用且普通会话仍可分离。[Q01](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md#research-q01)

> **亮点**：角色库、导入和宿主级 persona 组装连在一起，让重复对话不必逐次粘贴同一个提示。[Q01](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md#research-q01) [Q03](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md#research-q03)

> **思考**：被选角色影响同一 profile 的对话，自由文本会进入系统提示。生成行为与跨应用完整兼容均未验证。[Q01](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md#research-q01) [Q03](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md#research-q03)

> **建议**：将同一角色库与各会话独立开关配合，可能减少普通任务受影响，仍需对照验证。[Q05](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/zelinw1--dsh-cosplay/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422396858-root"></a>

## [dsh-douyin-publish](../../plugins/7gzgn--dsh-douyin-publish/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/7gzgn/dsh-douyin-publish) [![npm 30d 1,677](https://img.shields.io/static/v1?label=npm+30d&message=1%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-douyin-publish) [![最新发布 2026-10-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-douyin-publish)

> **用途**：已有本地视频的创作者减少上传填表劳动，需人工核账号/素材/字段和平台受理。

> **亮点**：把文件递交、页面推进和字段准备接成步骤回执，减少桌面对话框依赖；非新上传/浏览器技术。详见[Q01](../../plugins/7gzgn--dsh-douyin-publish/INSIGHT.md#research-q01)与[Q02](../../plugins/7gzgn--dsh-douyin-publish/INSIGHT.md#research-q02)。

> **思考**：cfg可默认publish，字段warning仍继续；published只证明点击，不核平台受理，固定browser键和取消传播也需明确。详见[Q02](../../plugins/7gzgn--dsh-douyin-publish/INSIGHT.md#research-q02)。

> **建议**：可探讨账号/素材/字段绑定和发布受理收据，逐次授权、页锁及unknown查询恢复，平台维护成本未验证。详见[Q05](../../plugins/7gzgn--dsh-douyin-publish/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/7gzgn--dsh-douyin-publish/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1377645668-root"></a>

## [dsh-game-material-master](../../plugins/universe-st--dsh-game-material-master/INSIGHT.md)

[![GitHub ★ 142](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=142&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/universe-st/dsh-game-material-master) [![npm 30d 5,626](https://img.shields.io/static/v1?label=npm+30d&message=5%2C626&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-game-material-master) [![最新发布 2026-10-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-game-material-master)

> **用途**：小团队从参考图制作可导入游戏项目的资产并检查小地图。

> **亮点**：[Q01](../../plugins/universe-st--dsh-game-material-master/INSIGHT.md#research-q01) 将图像任务、阶段状态与地图检查工具带到同一工作台。

> **思考**：[Q02](../../plugins/universe-st--dsh-game-material-master/INSIGHT.md#research-q02) 外部生成和本地处理须分开看，地图版本检查也不保证并发原子性。

> **建议**：[Q03](../../plugins/universe-st--dsh-game-material-master/INSIGHT.md#research-q03) 强制版本绑定并串行修改，比较协作编辑的丢更新与负担。

[查看完整分析](../../plugins/universe-st--dsh-game-material-master/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334554606-root"></a>

## [dsh-hyperframes](../../plugins/stardustlc666--dsh-hyperframes/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-hyperframes) [![npm 30d 19,451](https://img.shields.io/static/v1?label=npm+30d&message=19%2C451&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hyperframes) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hyperframes)

> **用途**：适合经常制作标题卡、图文轮播或产品短片的作者，目标是交付能播放且来源修订清楚的 MP4，并保留可编辑工程。[Q01](../../plugins/stardustlc666--dsh-hyperframes/INSIGHT.md#research-q01)

> **亮点**：工作台在本地项目、技能和渲染器之间保存输入修订、预演进度和 MP4 记录，支持对话与界面共同处理短视频。[Q01](../../plugins/stardustlc666--dsh-hyperframes/INSIGHT.md#research-q01)

> **思考**：出片只检查大小与 MP4 文件头，工程 ZIP 取当前修订，历史成片可能来自别的修订。[Q03](../../plugins/stardustlc666--dsh-hyperframes/INSIGHT.md#research-q03)

> **建议**：可在已有过期提醒上对照 ZIP 与成片修订，追加可选媒体诊断，用盲评检验是否减少错交。[Q05](../../plugins/stardustlc666--dsh-hyperframes/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/stardustlc666--dsh-hyperframes/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336998801-root"></a>

## [dsh-image-gen](../../plugins/shanliuling--dsh-image-gen/INSIGHT.md)

[![GitHub ★ 2,193](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C193&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shanliuling/dsh-image-gen) [![npm 30d 111,304](https://img.shields.io/static/v1?label=npm+30d&message=111%2C304&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen)

> **用途**：内容编辑既要保住选区外像素，也要交付能重新打开的媒体文件。

> **亮点**：[Q01](../../plugins/shanliuling--dsh-image-gen/INSIGHT.md#research-q01) 本地合成按遮罩保留原像素，编辑者能把修改限制在实际参与混合的区域。

> **思考**：[Q02](../../plugins/shanliuling--dsh-image-gen/INSIGHT.md#research-q02) 聊天里有图，为什么交接目录仍然可能为空？附件保存、文件写入和会话登记各有条件。

> **建议**：[Q03](../../plugins/shanliuling--dsh-image-gen/INSIGHT.md#research-q03) 建议把服务商编号、跟踪记录和文件位置并排显示，检验能否减少超时后的重复提交。

[查看完整分析](../../plugins/shanliuling--dsh-image-gen/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422216012-root"></a>

## [dsh-image2-plugin](../../plugins/544244857--dsh-image2-plugin/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/544244857/dsh-image2-plugin) [![npm 30d 582](https://img.shields.io/static/v1?label=npm+30d&message=582&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image2-tool) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image2-tool)

> **用途**：适合从对话生成草图或编辑非敏感图片并直接预览；已有图像应用时可用其原生历史、费用和内容控制。 详见[Q01](../../plugins/544244857--dsh-image2-plugin/INSIGHT.md#research-q01)。

> **亮点**：工具、文件落盘和内联预览接通了会话交付；竞争力取决于中继模型/价格，而非协议兼容本身。 详见[Q03](../../plugins/544244857--dsh-image2-plugin/INSIGHT.md#research-q03)。

> **思考**：下载 URL 不带 API key 是好边界，但 read_image 检查与重试预算主要靠提示文字，非强制运行时策略；中继隐私与内容政策未知。 详见[Q04](../../plugins/544244857--dsh-image2-plugin/INSIGHT.md#research-q04)。

> **建议**：增加 per-request 预算、下载 allowlist 和结果 manifest（prompt、模型、费用、哈希），可把生成图从临时附件升级为可追溯产物。 详见[Q08](../../plugins/544244857--dsh-image2-plugin/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/544244857--dsh-image2-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335287012-root"></a>

## [dsh-imagegen](../../plugins/dickpy--dsh-imagegen/INSIGHT.md)

[![GitHub ★ 220](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=220&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dickpy/dsh-imagegen) [![npm 30d 15,095](https://img.shields.io/static/v1?label=npm+30d&message=15%2C095&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dickpy/dsh-imagegen) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dickpy/dsh-imagegen)

> **用途**：需要多轮制图并挑图留存的使用者可以在 DSH 内把生成与收藏连起来。见 [Q01](../../plugins/dickpy--dsh-imagegen/INSIGHT.md#research-q01)。

> **亮点**：读索引失败会保留可人工恢复的副本，接口支持目录列表；业务验收还要检查旧版无目录条目在升级后的显示。见 [Q02](../../plugins/dickpy--dsh-imagegen/INSIGHT.md#research-q02)。

> **思考**：不能将删除图库等同远端删除。见 [Q03](../../plugins/dickpy--dsh-imagegen/INSIGHT.md#research-q03)。

> **建议**：用相同样图在原目录和图库中查找。见 [Q04](../../plugins/dickpy--dsh-imagegen/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/dickpy--dsh-imagegen/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334395883-root"></a>

## [dsh-LorebookMD](../../plugins/609476965--dsh-lorebookmd/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/609476965/dsh-LorebookMD) [![npm 30d 631](https://img.shields.io/static/v1?label=npm+30d&message=631&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lorebookmd) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lorebookmd)

> **用途**：面向已有Tavern/SillyTavern角色卡或世界书、希望在DSH中复用设定写小说或互动推演的用户。输入是自己提供的PNG/JSON和场景要求，输出是可查看的设定文档、可激活提示词以及模型生成的正文。插件不自带小说素材，也没有独立生成模型。

> **亮点**：将角色卡和世界书解析接入共享预设管理，生成世界书/创作两种提示词及本地MD，减少手工迁移和重复切换；不是完整Tavern引擎或新生成模型。详见[Q02](../../plugins/609476965--dsh-lorebookmd/INSIGHT.md#research-q02)。

> **思考**：实例共享active可影响其它会话；MD编辑不回流，全文与关键词状态可分叉。固定Git缺声明的host入口，发行包内容仍需核对，未做故障复现。详见[Q03](../../plugins/609476965--dsh-lorebookmd/INSIGHT.md#research-q03)、[Q04](../../plugins/609476965--dsh-lorebookmd/INSIGHT.md#research-q04)。

> **建议**：可探索按会话绑定的版本化权威文档与预算注入收据，比较串用、遗漏、token和编辑传播；未实现。详见[Q06](../../plugins/609476965--dsh-lorebookmd/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/609476965--dsh-lorebookmd/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1426477683-root"></a>

## [dsh-markdown-live](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/9426Haruka/dsh-markdown-live)

> **用途**：经常在 DSH 输入长 Markdown 的作者希望发送前看到标题、列表、引用和行内格式，同时提交原始文本不变；基线是纯文本输入后再看消息渲染。合格结果是输入、粘贴、中文 IME、撤销、光标和发送字节均正确，长草稿不阻塞，禁用后格式与监听清理。 详见[Q01](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md#research-q01)。

> **亮点**：相对纯文本 composer，它在不改变提交字符串的前提下提供接近 WYSIWYG 的输入反馈，并保留 mention/skill等非文本节点。贡献主要是 Lexical 适配与交互细节；表格、图片预览和代码语法高亮未覆盖，且依赖宿主内部节点结构。 详见[Q03](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md#research-q03)。

> **思考**：关键质疑是“显示层不改文本”能否在所有编辑操作成立。节点切分、格式位、软换行归一、IME 与粘贴互相作用可能造成光标跳动、撤销历史异常或隐藏标记误导；覆盖宿主 text renderer 的 priority 约定升级后可能失效。长文暂停也造成体验不一致。 详见[Q04](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md#research-q04)。

> **建议**：未验证假设是把“文本投影恒等”做成基于属性的编辑序列测试，可在宿主升级时自动发现光标/撤销/字节漂移。最小生成1000条含IME、粘贴、列表退格和围栏的操作序列，比较插件前后最终纯文本、selection与undo；任一字节差异即否定安全启用。 详见[Q08](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/9426haruka--dsh-markdown-live/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1399694663-root"></a>

## [dsh-media-studio](../../plugins/1497105876--dsh-media-studio/INSIGHT.md)



> **用途**：内容创作者需要生成媒体并在当前聊天审阅。

> **亮点**：[Q01](../../plugins/1497105876--dsh-media-studio/INSIGHT.md#research-q01) 将生成、保存和查看媒体接到同一会话。

> **思考**：[Q02](../../plugins/1497105876--dsh-media-studio/INSIGHT.md#research-q02) 后台可在无 jobId 时继续，结果送达和远端取消需独立核对，文件读取沿用宿主权限。

> **建议**：[Q03](../../plugins/1497105876--dsh-media-studio/INSIGHT.md#research-q03) 收费请求前要求可追踪任务或明确同步回退，测重复提交。

[查看完整分析](../../plugins/1497105876--dsh-media-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1477828057-root"></a>

## [dsh-medit](../../plugins/8cheh--dsh-medit/INSIGHT.md)

[![GitHub ★ 178](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=178&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/8cheh/dsh-medit) [![npm 30d 300](https://img.shields.io/static/v1?label=npm+30d&message=300&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-medit) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-medit)

> **用途**：音乐制作人希望边编辑工程边向现有模型提问。

> **亮点**：[Q02](../../plugins/8cheh--dsh-medit/INSIGHT.md#research-q02) 编辑器可把对话请求交给 DSH 模型，减少在两个程序里维护供应商连接的工作。

> **思考**：[Q01](../../plugins/8cheh--dsh-medit/INSIGHT.md#research-q01) 已有编辑器能显示时，独立的工具进程仍可能因为解释器路径为空而启动失败。

> **建议**：[Q03](../../plugins/8cheh--dsh-medit/INSIGHT.md#research-q03) 可在变更助手设置时展示实例和原地址，用副本测试退出后能否恢复且不覆盖手工修改。

[查看完整分析](../../plugins/8cheh--dsh-medit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1397477851-root"></a>

## [dsh-mimotts](../../plugins/1497105876--dsh-mimotts/INSIGHT.md)



> **用途**：需要听取助手回复或为后续渠道制作语音文件。

> **亮点**：[Q01](../../plugins/1497105876--dsh-mimotts/INSIGHT.md#research-q01) 将回复朗读、播放与版本回听连接到 DSH 会话。

> **思考**：[Q02](../../plugins/1497105876--dsh-mimotts/INSIGHT.md#research-q02) 请求会传文本和配置的声音样本，历史索引并发写入与失败仍需核对。

> **建议**：[Q03](../../plugins/1497105876--dsh-mimotts/INSIGHT.md#research-q03) 让历史更新可串行提交，并区分上游成功和保存失败。

[查看完整分析](../../plugins/1497105876--dsh-mimotts/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335850864-root"></a>

## [dsh-novel-writer](../../plugins/siweina--dsh-novel-writer/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/siweina/dsh-novel-writer) [![npm 30d 8,366](https://img.shields.io/static/v1?label=npm+30d&message=8%2C366&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-writer) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-writer)

> **用途**：需要续写长篇并手工复核跨章设定、草稿和改稿建议的作者。

> **亮点**：[Q01](../../plugins/siweina--dsh-novel-writer/INSIGHT.md#research-q01) 将参考章节、开写清单和草稿确认带入同一任务。[Q02](../../plugins/siweina--dsh-novel-writer/INSIGHT.md#research-q02) 提供可复看的指标、参照及结构候选。

> **思考**：[Q02](../../plugins/siweina--dsh-novel-writer/INSIGHT.md#research-q02) 测量和候选不能代理审美。[Q01](../../plugins/siweina--dsh-novel-writer/INSIGHT.md#research-q01) 模型实际提交和草稿账本仍需回读。[Q03](../../plugins/siweina--dsh-novel-writer/INSIGHT.md#research-q03) 回收不替代备份。

> **建议**：[Q04](../../plugins/siweina--dsh-novel-writer/INSIGHT.md#research-q04) 把章节证据和作者选择纳入复测，检查是否减少重复查证又保留风格变化。

[查看完整分析](../../plugins/siweina--dsh-novel-writer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339110580-root"></a>

## [dsh-oil-creator](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md)

[![GitHub ★ 207](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=207&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oil-oil/dsh-oil-creator)

> **用途**：重复制作录屏短视频的创作者希望在一内容目录中跟进脚本、视频、字幕、封面与发布状态。原办法普通目录+剪辑软件+独立Skill；合格结果需材料可核、下一步明确且最终表达／发布由人确认。

> **亮点**：[Q01](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md#research-q01) 与 [Q02](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md#research-q02) 把开放本地文件、Desktop自有会话、Harness jobs和三图附件审查放进同一内容上下文，减少跨工具找材料的组织摩擦。上游媒体Skill与宿主会话能力不归插件原创，最终剪辑／视觉／发表仍人工负责。

> **思考**：[Q02](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md#research-q02) 文件存在驱动阶段不等质量，save review不核prepare/真实看图/图片版本，job killed不证进程树停止；[Q03](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md#research-q03) apply确认依赖调用方且整理回退非全事务，目录丢失还有作者明确宿主恢复失败。不能把片库完整性外观当无人值守内容验收。

> **建议**：[Q04](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md#research-q04)由附件与保存脱节推导三图digest+prepare receipt并在重生成后标stale，可能减少旧PASS沿用。四类复制素材对照陈旧通过、误阻断和复核投入；无改善或成本过高即否定，尚未实现不计贡献。

[查看完整分析](../../plugins/oil-oil--dsh-oil-creator/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333652151-root"></a>

## [dsh-pet 素材制作工程](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md)

[![GitHub ★ 5,847](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C847&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PC2005-cloud/dsh-pet)

> **用途**：[Q01](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md#research-q01) 为 DSH 桌宠新角色或新增动作制作片段，需核对连续片段的透明、站姿和脚底。

> **亮点**：[Q01](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md#research-q01) 与 [Q02](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md#research-q02) 把两类输入、可复用站姿归一化与编码串起，减少重复手工步骤的实际人时待测。

> **思考**：[Q03](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md#research-q03) 的抽帧失败会计入 OK，workflow 只取样且打印流信息。发布可用性和目标端透明播放需独立验收。

> **建议**：[Q05](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md#research-q05) 假设对抽帧失败拒绝发布，并结合多帧、对齐和目标播放复核，可降低漏检。对照当前单帧规则，计入误拒和复核成本。

[查看完整分析](../../plugins/pc2005-cloud--dsh-pet/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336663562-root"></a>

## [dsh-plugin-translation](../../plugins/863683348--dsh-plugin-translation/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/863683348/dsh-plugin-translation) [![npm 30d 1,011](https://img.shields.io/static/v1?label=npm+30d&message=1%2C011&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-translation) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-translation)

> **用途**：长文及技术翻译用户需要一致术语和形式核查，合格译文仍以独立语义正确为准。详见[Q01](../../plugins/863683348--dsh-plugin-translation/INSIGHT.md#research-q01)。

> **亮点**：把切段、规则、术语和风格记忆集中成模型可调用翻译辅助流程，减少重复约束交接；不是翻译模型或可靠语义评分器。详见[Q01](../../plugins/863683348--dsh-plugin-translation/INSIGHT.md#research-q01)。

> **思考**：quality从表面规则扣分，严重语义错仍可能高分；无版本条件读改写和缺cwd跳过containment也限制共享记忆可靠性。详见[Q03](../../plugins/863683348--dsh-plugin-translation/INSIGHT.md#research-q03)。

> **建议**：可研究规则命中位置与独立语义验收分层，以及确认译对的来源/失效关系，以否定翻反等固定反例比较错误放行。当前未验证。详见[Q05](../../plugins/863683348--dsh-plugin-translation/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/863683348--dsh-plugin-translation/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1157659618-plugins-dsh-postiz"></a>

## [dsh-postiz](../../plugins/gitroomhq--postiz-agent--plugins-dsh-postiz/INSIGHT.md)

[![GitHub ★ 562](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=562&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gitroomhq/postiz-agent) [![npm 30d 1,009](https://img.shields.io/static/v1?label=npm+30d&message=1%2C009&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-postiz) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-postiz)

> **用途**：需要在 DSH 中准备和排期多渠道内容的社媒运营者。

> **亮点**：[Q02](../../plugins/gitroomhq--postiz-agent--plugins-dsh-postiz/INSIGHT.md#research-q02) 将连接配置和平台工作流整合进 DSH。

> **思考**：[Q03](../../plugins/gitroomhq--postiz-agent--plugins-dsh-postiz/INSIGHT.md#research-q03) skill 中的授权与草稿指示不是插件内强制执行。

> **建议**：[Q05](../../plugins/gitroomhq--postiz-agent--plugins-dsh-postiz/INSIGHT.md#research-q05) 在已有草稿和列表外对照提交前明细，验证误发布和重复率。

[查看完整分析](../../plugins/gitroomhq--postiz-agent--plugins-dsh-postiz/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335302697-root"></a>

## [dsh-ppt](../../plugins/stardustlc666--dsh-ppt/INSIGHT.md)

[![GitHub ★ 76](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=76&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-ppt) [![npm 30d 50,314](https://img.shields.io/static/v1?label=npm+30d&message=50%2C314&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ppt) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ppt)

> **用途**：适合在 DSH 内持续维护周报、方案或答辩文稿，并交付网页放映与 Office 编辑两种成品的团队。

> **亮点**：同一工程生成两套交付物，新版可在模板角色可解析时为 PPTX 保留原生母版部件，同时支持分别检查导入素材和输出。[Q01](../../plugins/stardustlc666--dsh-ppt/INSIGHT.md#research-q01) [Q02](../../plugins/stardustlc666--dsh-ppt/INSIGHT.md#research-q02)

> **思考**：母版会按条件降级，HTML 与 Office 仍需分别验页。工作台修订不能合并外部编辑，分享包也可能含绑定摘录。[Q01](../../plugins/stardustlc666--dsh-ppt/INSIGHT.md#research-q01) [Q03](../../plugins/stardustlc666--dsh-ppt/INSIGHT.md#research-q03)

> **建议**：将模板实际模式、渲染来源与各分享成员的摘录位置一起预览，可能减少错版与误发。[Q04](../../plugins/stardustlc666--dsh-ppt/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/stardustlc666--dsh-ppt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1401037852-root"></a>

## [dsh-redstone-music](../../plugins/19north--dsh-redstone-music/INSIGHT.md)



> **用途**：面向把 MIDI/SoundFont 音乐移植进 Minecraft 的创作者。输入是 MIDI、SF2、速度、采样和世界参数；合格结果是 WAV、事件/车道计划与 mcfunction 数据包在 tick 和声部预算内完整播放。替代是手写命令或分别使用 DAW、脚本和 RCON。

> **亮点**：它把成熟的 MIDI、SoundFont 与 Minecraft 命令收束成带陷阱提示和中间工件的 DSH 流水线。独立增量是领域约束编排，不是新合成器；相对手写命令减少音符到 tick、样本和 lane 的重复转换。 参见[Q03](../../plugins/19north--dsh-redstone-music/INSIGHT.md#research-q03)。

> **思考**：生成成功不等于听感正确：tick 量化、lane 和同 tick 命令预算会改变密集段，SoundFont onset 与游戏衰减会改变音色。RCON 又扩大为服务器写操作，reload 失败可能留下半部署。 参见[Q04](../../plugins/19north--dsh-redstone-music/INSIGHT.md#research-q04)。

> **建议**：增加听感预算门，计算 onset 偏差、丢弃音符、同 tick 峰值和声部覆盖，超阈值拒绝部署。若指标不能预测盲听缺陷则否定。 参见[Q08](../../plugins/19north--dsh-redstone-music/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/19north--dsh-redstone-music/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1414555312-root"></a>

## [dsh-sd-bridge-guard](../../plugins/savinglighting--dsh-sd-bridge-guard/INSIGHT.md)

[![GitHub ★ 282](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=282&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/savinglighting/dsh-sd-bridge-guard) [![npm 30d 1,444](https://img.shields.io/static/v1?label=npm+30d&message=1%2C444&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sd-bridge-guard) [![最新发布 2026-10-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sd-bridge-guard)

> **用途**：适合已管理本机 SD 服务、想核对普通图片在 DSH 会话中交付路径的用户。

> **亮点**：[Q01](../../plugins/savinglighting--dsh-sd-bridge-guard/INSIGHT.md#research-q01) 将已保存图片和附件状态留在会话附近，[Q03](../../plugins/savinglighting--dsh-sd-bridge-guard/INSIGHT.md#research-q03) 可核对随包基线。

> **思考**：[Q02](../../plugins/savinglighting--dsh-sd-bridge-guard/INSIGHT.md#research-q02) 的服务与资源仍由本机维护者控制；组件的其他功能会引入额外的内容安全边界。

> **建议**：[Q04](../../plugins/savinglighting--dsh-sd-bridge-guard/INSIGHT.md#research-q04) 提出核对服务归属、文件和附件的独立回执，验证是否减少误重发。

[查看完整分析](../../plugins/savinglighting--dsh-sd-bridge-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332051085-root"></a>

## [dsh-share](../../plugins/hellodigua--dsh-share/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hellodigua/dsh-share) [![npm 30d 2,310](https://img.shields.io/static/v1?label=npm+30d&message=2%2C310&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-share) [![最新发布 2026-10-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-share)

> **用途**：需要定期向同事转交会话证据的 DSH Web 用户，希望把多轮不连续问答整理成一个可读附件。[Q01](../../plugins/hellodigua--dsh-share/INSIGHT.md#research-q01)

> **亮点**：将可选择的问答快照、顺序、间隔提示和三个文件格式接入宿主界面，减少人工组装。[Q01](../../plugins/hellodigua--dsh-share/INSIGHT.md#research-q01) [Q03](../../plugins/hellodigua--dsh-share/INSIGHT.md#research-q03)

> **思考**：隐藏过程按结构标记过滤。内容和文件名可能含敏感信息，生成 HTML 还可能请求消息图片 URL。导出或转发的副本需要在目的地处理。[Q02](../../plugins/hellodigua--dsh-share/INSIGHT.md#research-q02) [Q04](../../plugins/hellodigua--dsh-share/INSIGHT.md#research-q04)

> **建议**：对比可确认的导出清单与现有操作，测错误披露、误删和人工时间。如果无净改善即放弃。[Q05](../../plugins/hellodigua--dsh-share/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/hellodigua--dsh-share/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422133477-root"></a>

## [DSH-Spicy](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md)

[![GitHub ★ 929](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=929&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kingcharleslzy-ai/DSH-Spicy) [![npm 30d 614](https://img.shields.io/static/v1?label=npm+30d&message=614&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qwen-studio) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qwen-studio)

> **用途**：已有适配推理后端的 DSH 创作者可提交配图或短镜，通过会话与图库取回同一任务的产物。

> **亮点**：在 DSH 内给图片、短镜和长片各保留任务标识与产物记录，视频同 ID 回查时校验文件，逐镜审片绑定具体素材。[Q01](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md#research-q01) [Q03](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md#research-q03) [Q04](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md#research-q04)

> **思考**：本地取消或有完成文件，分别不足以证明远端已停止、会话已收到或母版已审片，应核对对应任务与验收记录。[Q02](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md#research-q02) [Q04](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md#research-q04)

> **建议**：按同一任务同时展示后端接收、媒体完整性、附件和审片结果，可能减少重投及误认完成。若短任务对照没有减少误认或人工核对时间，则收益假设不成立。[Q05](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/kingcharleslzy-ai--dsh-qwen-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1418769012-root"></a>

## [dsh-sticker-pack](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/5V1A-afk/dsh-sticker-pack)

> **用途**：对话中适度用合适表情图的偏好便利，以目标端真实显示/收到和可接受等待验收；图片数、id、路径和Markdown不是交付。见[Q01](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md#research-q01)。

> **亮点**：把远端图册、宿主coin/工具和HTTP/本地路径组合成可用选图入口；具体增量是资源供给与正常caller下的概率门禁，不是硬输出频率、已发送或已验证语义推荐。见[Q02](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md#research-q02)。

> **思考**：非POST查询可写设置且本组件无准入；15秒只清单race不含后续懒图，gif与.gif字段不匹配，.wechat只是原字节副本/发送提示。源更新/撤图也不等缓存同步，源码条件未冒充实机失败，见[Q02](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md#research-q02)、[Q03](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md#research-q03)。

> **建议**：先修准入/字段/总预算与缓存语义，再验证最小可显示主图和目标端结果反馈是否胜过预热/手工图/纯文本；只有真实展示、偏好和延迟净改善才提炼方向，不先建跨渠道平台。未实现/验证，见[Q05](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/5v1a-afk--dsh-sticker-pack/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1427978231-root"></a>

## [dsh-stl-preview](../../plugins/439436269-ctrl--dsh-stl-preview/INSIGHT.md)

[![npm 30d 45](https://img.shields.io/static/v1?label=npm+30d&message=45&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-stl-preview) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-stl-preview)

> **用途**：适合在DSH内做STL打印前几何初筛的人；尺寸依赖明确单位，最终制造与切片仍需专业工具。[Q01](../../plugins/439436269-ctrl--dsh-stl-preview/INSIGHT.md#research-q01)

> **亮点**：相对切片器直开或普通3D查看器，增量是工作区内的STL解析、几何测量与边拓扑初筛；三角网格公式属于标准机制，未证明打印成功率提升。[Q01](../../plugins/439436269-ctrl--dsh-stl-preview/INSIGHT.md#research-q01)

> **思考**：无向边计数及容差焊接不足以排除自交、反向面和制造问题；Host分块传输仍对应浏览器全量缓冲，不能据此承诺大网格低内存。[Q02](../../plugins/439436269-ctrl--dsh-stl-preview/INSIGHT.md#research-q02) [Q03](../../plugins/439436269-ctrl--dsh-stl-preview/INSIGHT.md#research-q03)

> **建议**：未验证假设是显式标注单位与算法覆盖，并将统计移入可取消worker，减少误验及界面阻塞；对照自交/单位错误/大网格任务，若误判或总成本不改善则否定。[Q05](../../plugins/439436269-ctrl--dsh-stl-preview/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/439436269-ctrl--dsh-stl-preview/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335599084-root"></a>

## [dsh-tavern](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chen731215-dev/dsh-tavern) [![npm 30d 10,619](https://img.shields.io/static/v1?label=npm+30d&message=10%2C619&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern)

> **用途**：在 DSH 写连载故事的用户，需要跨会话保持角色设定和世界规则，并可核对历史。

> **亮点**：[Q01](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md#research-q01) 提供按会话装配角色与世界书的入口，并支持关键词条件减少无关词条。[Q02](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md#research-q02) 的总结和关系记录可辅助续写，需另确认会话与外发范围。

> **思考**：[Q02](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md#research-q02) 的自动总结跨异步使用可变会话状态，[Q03](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md#research-q03) 的主动编辑会重写宿主历史且备份失败后仍写入。真实项目采用前应分别验证。

> **建议**：[Q04](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md#research-q04) 提出显示本轮词条、触发词和会话来源，与当前配置比较提示长度、错配和排障成本。

[查看完整分析](../../plugins/chen731215-dev--dsh-tavern/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1204369117-packages-dsh-tongflow"></a>

## [dsh-tongflow](../../plugins/tong-io--tongflow--packages-dsh-tongflow/INSIGHT.md)

[![GitHub ★ 1,049](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C049&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tong-io/tongflow) [![npm 30d 1,981](https://img.shields.io/static/v1?label=npm+30d&message=1%2C981&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tongflow) [![最新发布 2026-10-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tongflow)

> **用途**：在 DSH 中组织多模态项目和生成流程的用户；基线是普通聊天或自行切换 Studio。[Q01](../../plugins/tong-io--tongflow--packages-dsh-tongflow/INSIGHT.md#research-q01)

> **亮点**：为 Studio 注入适配宿主服务、技能与界面，不等同 TongFlow 根执行引擎。[Q01](../../plugins/tong-io--tongflow--packages-dsh-tongflow/INSIGHT.md#research-q01)

> **思考**：异步初始化可能失败；付费确认仅为作者声明，未核验依赖实现。[Q03](../../plugins/tong-io--tongflow--packages-dsh-tongflow/INSIGHT.md#research-q03)

> **建议**：未验证假设：共享 Host 激活状态可降低 UI 和工具状态不一致，需对照恢复与延迟场景。[Q05](../../plugins/tong-io--tongflow--packages-dsh-tongflow/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/tong-io--tongflow--packages-dsh-tongflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-packages-dsh-tool-markdown"></a>

## [dsh-tool-markdown](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-markdown/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：撰写技术笔记的人可把公开页面片段转成可编辑的 Markdown、表格或目录草案。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-markdown/INSIGHT.md#research-q01) 确认四种常用文档动作直接在会话执行，输出可核对的文本。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-markdown/INSIGHT.md#research-q02) 的基址拼接、协议相对链接和围栏状态会改变链接或目录，发布前需要独立复核。

> **建议**：[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-markdown/INSIGHT.md#research-q03) 提出按标准解析基址并分开判定跨站策略，用固定链接样本验证是否减少错误。

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-markdown/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1414936636-root"></a>

## [dsh-video-pipeline](../../plugins/439436269-ctrl--dsh-video-pipeline/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/439436269-ctrl/dsh-video-pipeline)

> **用途**：已有短视频/AI 短剧素材生产需求，希望把多工具环节、质量门与发布回写串成可发现技能。

> **亮点**：把多阶段短视频生产、核验和发布经验包装为可在 DSH 发现的技能目录。详见[Q01](../../plugins/439436269-ctrl--dsh-video-pipeline/INSIGHT.md#research-q01)、[Q02](../../plugins/439436269-ctrl--dsh-video-pipeline/INSIGHT.md#research-q02)。

> **思考**：环境变量 ARK_API_KEY 会替换到 Agent 可见技能正文；脚本占位符不替换、外部依赖和平台账号不随包提供。详见[Q03](../../plugins/439436269-ctrl--dsh-video-pipeline/INSIGHT.md#research-q03)。

> **建议**：采用秘密引用/受控工具而非正文替换，并维护平台版本/费用/发布门端到端回归，可降低迁移风险；现版未实现。详见[Q04](../../plugins/439436269-ctrl--dsh-video-pipeline/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/439436269-ctrl--dsh-video-pipeline/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333755444-root"></a>

## [dsh-vision](../../plugins/oil-oil--dsh-vision/INSIGHT.md)

[![GitHub ★ 91](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=91&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oil-oil/dsh-vision)

> **用途**：希望保留文本主模型同时处理少量图片的DSH用户。

> **亮点**：[Q01](../../plugins/oil-oil--dsh-vision/INSIGHT.md#research-q01) 保留主模型并提供附件观察路径。

> **思考**：[Q02](../../plugins/oil-oil--dsh-vision/INSIGHT.md#research-q02) 观察替代原图有损，pending共享取消及system注入需验。

> **建议**：[Q03](../../plugins/oil-oil--dsh-vision/INSIGHT.md#research-q03) 对照两阶段错误、费用与延迟。

[查看完整分析](../../plugins/oil-oil--dsh-vision/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381725238-root"></a>

## [dsh-wsl-media](../../plugins/173787247--dsh-wsl-media/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-media)

> **用途**：对本地音视频、PDF 和图像执行常见探测或转换。

> **亮点**：把多种本地转换及探测带入同一代理工作流，产物可回指原路径。[Q01](../../plugins/173787247--dsh-wsl-media/INSIGHT.md#research-q01) [Q02](../../plugins/173787247--dsh-wsl-media/INSIGHT.md#research-q02)

> **思考**：默认范围较广，新目标没有解析祖先链接，ffmpeg 允许覆盖；失败也可能留下输出。[Q03](../../plugins/173787247--dsh-wsl-media/INSIGHT.md#research-q03)

> **建议**：窄路径与无覆盖临时交接可降低原件风险，用相同故障夹具验证。尚未验证。[Q04](../../plugins/173787247--dsh-wsl-media/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/173787247--dsh-wsl-media/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1427300390-root"></a>

## [dsh-zh-ui](../../plugins/1186258278--dsh-zh-ui/INSIGHT.md)



> **用途**：使用 DSH 生成或审查中文 Web 界面的设计与前端团队可用它将中文排版设计 Skill、项目 DESIGN.md/token 注入和 HTML/CSS/组件源码静态检查组合到 DSH；合格结果是设计方向与项目 token 被正确带入任务，静态检查定位中文排版和样式问题，并由渲染审查补足视觉结论。详见[Q01](../../plugins/1186258278--dsh-zh-ui/INSIGHT.md#research-q01)。

> **亮点**：把中文设计知识、项目级约束和可执行静态规则连成同一工作流，并明确静态与渲染边界。它相对“单独维护设计提示词、手工加载项目规范，再用通用 lint 与截图人工检查”减少接线或重复操作，但未建立同条件效果优势。详见[Q03](../../plugins/1186258278--dsh-zh-ui/INSIGHT.md#research-q03)。

> **思考**：CSS 解析基于正则且不渲染，无法判断真实对比度、字号、布局、字体加载和交互可用性。这会影响贡献能否转化为端到端收益，需以故障注入和同条件对照改变判断。详见[Q04](../../plugins/1186258278--dsh-zh-ui/INSIGHT.md#research-q04)。

> **建议**：未来可探索：可让静态 finding 生成最小渲染探针和截图检查计划，把规则违规与实际视觉影响分层验证。该方向由现有贡献与限制推导，尚未实现；失败或恢复负担不改善即应否定。详见[Q08](../../plugins/1186258278--dsh-zh-ui/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/1186258278--dsh-zh-ui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1369398336-packages-dsh-knowledge-studio"></a>

## [EduWork Knowledge Studio](../../plugins/ecnu--eduwork--packages-dsh-knowledge-studio/INSIGHT.md)

[![GitHub ★ 285](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=285&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 2,243](https://img.shields.io/static/v1?label=npm+30d&message=2%2C243&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-knowledge-studio) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-knowledge-studio)

> **用途**：教师或培训资料维护者可在兼容 DSH 工作区，用允许发送给模型的资料制作并审核测验或卡片草稿。

> **亮点**：[Q01](../../plugins/ecnu--eduwork--packages-dsh-knowledge-studio/INSIGHT.md#research-q01) 与 [Q02](../../plugins/ecnu--eduwork--packages-dsh-knowledge-studio/INSIGHT.md#research-q02) 显示工作区资料、模型生成、来源快照和学习交互连成同会话的成果流程；共享能力属于配套服务，未证明净节时。

> **思考**：[Q03](../../plugins/ecnu--eduwork--packages-dsh-knowledge-studio/INSIGHT.md#research-q03) 显示题目校验只检查结构和引用 ID，索引型 fresh 不重读文件；用户仍须核对活源与每个答案，不能把标记当事实保证。

> **建议**：[Q06](../../plugins/ecnu--eduwork--packages-dsh-knowledge-studio/INSIGHT.md#research-q06) 提出把实时源比对和教师逐题确认绑定成果版本的未验证假设，需与普通人工审校对照成本与误通过率。

[查看完整分析](../../plugins/ecnu--eduwork--packages-dsh-knowledge-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1205593265-root"></a>

## [ff-toolkit](../../plugins/inthepond--ff-toolkit/INSIGHT.md)

[![GitHub ★ 8](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/inthepond/ff-toolkit)

> **用途**：需要将媒体处理接入 Agent 或 Python 流水线的开发者。

> **亮点**：[Q01](../../plugins/inthepond--ff-toolkit/INSIGHT.md#research-q01) 和 [Q02](../../plugins/inthepond--ff-toolkit/INSIGHT.md#research-q02) 提供统一操作和宿主桥接；编码能力由 FFmpeg 提供。

> **思考**：[Q03](../../plugins/inthepond--ff-toolkit/INSIGHT.md#research-q03) 默认覆盖已存在输出，concat 清单可能残留；[Q04](../../plugins/inthepond--ff-toolkit/INSIGHT.md#research-q04) 取消和恢复未验。

> **建议**：[Q05](../../plugins/inthepond--ff-toolkit/INSIGHT.md#research-q05) 假设显式覆盖确认和清理临时清单能减少损失，需实测。

[查看完整分析](../../plugins/inthepond--ff-toolkit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339888505-root"></a>

## [gzhflow](../../plugins/andiii208--gzhflow/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Andiii208/gzhflow)

> **用途**：面向经常用Agent写微信公众号内容、希望保留素材/文风并减少排版和推草稿重复操作的个人作者。输入为主题、用户真实素材和风格/主题配置，输出从Markdown到排版HTML、图片和公众号草稿，再复盘回写个人知识库。它不是无人值守新闻真实性系统，也不直接完成读者可见的最终发布。

> **亮点**：结合可替换风格/主题、静态脚本门、LLM清单与人工停靠点，并以七工具和一个bundled Skill接入DSH，减少重复流程说明；方法借鉴归属以NOTICE作者说明为界。详见[Q02](../../plugins/andiii208--gzhflow/INSIGHT.md#research-q02)。

> **思考**：reader先trim再用非空首字符判顶层，图生子键无法读入；check_env接受env而publish只读credentials。dry-run不连官方接口，前门/审阅未由发布工具强制，未运行复现。详见[Q03](../../plugins/andiii208--gzhflow/INSIGHT.md#research-q03)。

> **建议**：可探索按产物hash绑定质检/审阅、按attempt保存图生/上传/草稿远端ID收据，比较错版/重复与恢复人工；未实现。详见[Q06](../../plugins/andiii208--gzhflow/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/andiii208--gzhflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1237969184-root"></a>

## [HTML Studio](../../plugins/louisecxqiu-glitch--html-doc-center/INSIGHT.md)

[![GitHub ★ 10](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/louisecxqiu-glitch/html-doc-center)

> **用途**：经常处理多个生成文档的维护者可在一个工作区查看和编辑。

> **亮点**：文件树和版本恢复同处一套入口，可在恢复前创建当前版本备份。见 [Q01](../../plugins/louisecxqiu-glitch--html-doc-center/INSIGHT.md#research-q01)、[Q02](../../plugins/louisecxqiu-glitch--html-doc-center/INSIGHT.md#research-q02)。

> **思考**：另存处理没有普通保存的扫描根检查，备份失败也不总阻止覆盖。见 [Q02](../../plugins/louisecxqiu-glitch--html-doc-center/INSIGHT.md#research-q02)。

> **建议**：用无敏感文档比较恢复哈希、时间和误写，覆盖备份失败。见 [Q04](../../plugins/louisecxqiu-glitch--html-doc-center/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/louisecxqiu-glitch--html-doc-center/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1139128402-root"></a>

## [humanizer-ru](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md)

[![GitHub ★ 139](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=139&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Vladimir-Human/humanizer-ru)

> **用途**：[Q01](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md#research-q01) 能读俄语的作者/编辑希望把生成稿改成符合自身体裁和文风的文字，合格结果须保留事实与作者观点。

> **亮点**：[Q01](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md#research-q01)、[Q02](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md#research-q02) 将俄语文风规则与数字、归属、模态守恒流程结合，提供errors/checks两层复核和可回退粘贴清理，而非仅删模板词。

> **思考**：[Q02](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md#research-q02) exit0只表示未发现规则errors，checks仍需人读；模型提示不保证语义不变，单一bak非历史，作者小样本模型裁判不能外推当前版本真实编辑效果。

> **建议**：[Q03](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md#research-q03) 未验证锚点审阅视图对照已有锚点/checks，测否定、归属与模态漏判和审阅时间；无改善或负担增加即否定。

[查看完整分析](../../plugins/vladimir-human--humanizer-ru/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1345649791-root"></a>

## [Jacky Creator](../../plugins/jackywxsz--dsh-creator/INSIGHT.md)

[![GitHub ★ 125](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=125&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jackywxsz/DSH-Creator) [![npm 30d 1,510](https://img.shields.io/static/v1?label=npm+30d&message=1%2C510&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/jacky-creator) [![最新发布 2026-10-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/jacky-creator)

> **用途**：希望用 Agent 操作本地创作目录的个人创作者。

> **亮点**：[Q01](../../plugins/jackywxsz--dsh-creator/INSIGHT.md#research-q01) 把目录结构和运营操作接到同一 DSH 工作流。

> **思考**：[Q02](../../plugins/jackywxsz--dsh-creator/INSIGHT.md#research-q02) 配置确认和图片预览都需要额外验证宿主权限边界。

> **建议**：[Q04](../../plugins/jackywxsz--dsh-creator/INSIGHT.md#research-q04) 预览按实际路径和短期权限约束可阻止越界读取。

[查看完整分析](../../plugins/jackywxsz--dsh-creator/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1225248471-root"></a>

## [lightroom-py](../../plugins/drshy-org--lightroom-py/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drshy-org/lightroom-py)

> **用途**：希望用 Agent 组织 Lightroom Classic 图库和批处理编辑的摄影用户。

> **亮点**：[Q01](../../plugins/drshy-org--lightroom-py/INSIGHT.md#research-q01) 与 [Q02](../../plugins/drshy-org--lightroom-py/INSIGHT.md#research-q02) 将已有 Lightroom 操作暴露为 MCP 工具，并由 DSH 纯配置挂载。

> **思考**：[Q03](../../plugins/drshy-org--lightroom-py/INSIGHT.md#research-q03) MCP 可选依赖和默认桥接路径须核对，写操作可能修改真实图库。

> **建议**：[Q04](../../plugins/drshy-org--lightroom-py/INSIGHT.md#research-q04) 假设写前绑定目标与确认可减少误改，尚未验证。

[查看完整分析](../../plugins/drshy-org--lightroom-py/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1439278972-root"></a>

## [Live VibeCoding](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md)

[![GitHub ★ 105](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=105&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Deiael/dsh-live-vibeCoding)

> **用途**：希望用 DSH 角色辅助 B 站直播的操作者，可把部分弹幕、礼物、点播和角色播报交给会话和舞台，再从控制台核对状态。

> **亮点**：[Q01](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md#research-q01) 与 [Q02](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md#research-q02) 支持的组合价值是把较重要的观众事件、会话正文字段与节目输出连起来。操作者可在控制台查看会话和媒体阶段，再用本机舞台彩排。

> **思考**：[Q03](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md#research-q03) 与 [Q04](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md#research-q04) 显示真实推流包含房间状态变更，主播工具也能触发账号私信和公开评论。文本清洗和节流能处理部分条件，不能证明每个外发内容都经操作者确认。

> **建议**：[Q05](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md#research-q05) 提出将真实发信和发评绑定到经操作者确认的动作、对象和最终文本。优先检查宿主能否提供等价控制，再用模拟账号评估新增价值。

[查看完整分析](../../plugins/deiael--dsh-live-vibecoding/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1416728757-root"></a>

## [Memecub](../../plugins/liyupi--memecub/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liyupi/memecub) [![npm 30d 508](https://img.shields.io/static/v1?label=npm+30d&message=508&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-memecub) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-memecub)

> **用途**：公开中文稿件的编辑和内容运营。

> **亮点**：[Q01](../../plugins/liyupi--memecub/INSIGHT.md#research-q01) 技能把配图位置、情绪关键词和带署名的 Markdown 联在一套编辑流程中。

> **思考**：[Q02](../../plugins/liyupi--memecub/INSIGHT.md#research-q02) 远端匹配会接收正文，素材来源和授权仍需核对。

> **建议**：[Q04](../../plugins/liyupi--memecub/INSIGHT.md#research-q04) 验证写回前的逐图来源清单能否减少漏查。

[查看完整分析](../../plugins/liyupi--memecub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1200521020-root"></a>

## [MuseAI](../../plugins/yejiming--museai/INSIGHT.md)

[![GitHub ★ 682](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=682&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yejiming/MuseAI)

> **用途**：希望长期整理角色卡、世界观和对话的角色互动与文字冒险用户。

> **亮点**：[Q01](../../plugins/yejiming--museai/INSIGHT.md#research-q01) 和 [Q02](../../plugins/yejiming--museai/INSIGHT.md#research-q02) 显示角色资料与人工确认归档结合；长期质量未对照。

> **思考**：[Q03](../../plugins/yejiming--museai/INSIGHT.md#research-q03) 显示公开 LAN 状态返回含 token 的结构；[Q02](../../plugins/yejiming--museai/INSIGHT.md#research-q02) 归档多步写入无显式回滚。

> **建议**：[Q05](../../plugins/yejiming--museai/INSIGHT.md#research-q05) 提出隐藏公开状态凭据及协调归档恢复，需测试配对与故障。

[查看完整分析](../../plugins/yejiming--museai/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-953521037-packages-dsh-plugin"></a>

## [Next AI Draw.io](../../plugins/dayuanjiang--next-ai-draw-io--packages-dsh-plugin/INSIGHT.md)

[![GitHub ★ 37,610](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37%2C610&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DayuanJiang/next-ai-draw-io) [![npm 30d 6,178](https://img.shields.io/static/v1?label=npm+30d&message=6%2C178&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh)

> **用途**：团队反复改图时需要定位当前会话的图稿。[Q01](../../plugins/dayuanjiang--next-ai-draw-io--packages-dsh-plugin/INSIGHT.md#research-q01)

> **亮点**：侧栏按会话识别画布，新事件可以刷新旧链接，减少手工切换。[Q01](../../plugins/dayuanjiang--next-ai-draw-io--packages-dsh-plugin/INSIGHT.md#research-q01)

> **思考**：链接存在不能证明图稿已保存，服务版本也可能与同仓快照不同。[Q02](../../plugins/dayuanjiang--next-ai-draw-io--packages-dsh-plugin/INSIGHT.md#research-q02)

> **建议**：可把画面和重开结果分别核对，检验交接是否更可靠。[Q04](../../plugins/dayuanjiang--next-ai-draw-io--packages-dsh-plugin/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/dayuanjiang--next-ai-draw-io--packages-dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366204745-root"></a>

## [NextTavern](../../plugins/a86582751--dsh-nexttavern/INSIGHT.md)

[![GitHub ★ 224](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=224&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/a86582751/dsh-nexttavern) [![npm 30d 1,937](https://img.shields.io/static/v1?label=npm+30d&message=1%2C937&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-nexttavern) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-nexttavern)

> **用途**：需要把角色扮演会话整理成可读稿件的玩家可以评估分支导出。

> **亮点**：[Q01](../../plugins/a86582751--dsh-nexttavern/INSIGHT.md#research-q01) 让分支故事可进入原文或模型整理的导出任务，避免逐段搬运。

> **思考**：[Q03](../../plugins/a86582751--dsh-nexttavern/INSIGHT.md#research-q03) 固定树版本与 README 发行线不同，稿件不能替代会话备份。

> **建议**：[Q05](../../plugins/a86582751--dsh-nexttavern/INSIGHT.md#research-q05) 给整理稿增加来源定位，验证作者能否更快核对事实。

[查看完整分析](../../plugins/a86582751--dsh-nexttavern/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1418493685-root"></a>

## [No AI Style](../../plugins/01ngvi-qingyi--no-ai-style/INSIGHT.md)

[![GitHub ★ 7](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/01NGVI-QINGYI/no-ai-style)

> **用途**：要审校学术或专业文字的人可先选择允许的操作模式。

> **亮点**：[Q01](../../plugins/01ngvi-qingyi--no-ai-style/INSIGHT.md#research-q01) 让编辑范围和事实约束更明确。

> **思考**：[Q03](../../plugins/01ngvi-qingyi--no-ai-style/INSIGHT.md#research-q03) 提示词不能强制保证模型保持事实。

> **建议**：[Q05](../../plugins/01ngvi-qingyi--no-ai-style/INSIGHT.md#research-q05) 对照只检查模式的越权改写率。

[查看完整分析](../../plugins/01ngvi-qingyi--no-ai-style/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1182135360-root"></a>

## [Notes](../../plugins/zhaoolee--notes/INSIGHT.md)

[![GitHub ★ 324](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=324&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhaoolee/notes)

> **用途**：个人内容作者用 Markdown 编辑便签并生成分享材料。

> **亮点**：[Q01](../../plugins/zhaoolee--notes/INSIGHT.md#research-q01) 与 [Q03](../../plugins/zhaoolee--notes/INSIGHT.md#research-q03) 将编辑、主题截图和网站包组织在一个应用中；效果未对照。

> **思考**：[Q02](../../plugins/zhaoolee--notes/INSIGHT.md#research-q02) Web 写入未带服务端可选版本，整工作区并发保存可能覆盖。

> **建议**：[Q05](../../plugins/zhaoolee--notes/INSIGHT.md#research-q05) 假设客户端强制前置版本并保留冲突副本能降低无提示丢稿，尚未验证。

[查看完整分析](../../plugins/zhaoolee--notes/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335828785-root"></a>

## [novel-writer](../../plugins/sailoumili--novel-writer/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sailoumili/novel-writer) [![npm 30d 1,512](https://img.shields.io/static/v1?label=npm+30d&message=1%2C512&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/novel-writer) [![最新发布 2026-09-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/novel-writer)

> **用途**：用 DSH 写长篇的作者需要反复维护人物和世界规则。这里把世界、人物、剧情、文笔和复核分给不同子代理，再由主代理结合本地文件汇总成草稿。

> **亮点**：随包预设把角色分工与宿主的子代理工具接好，用户可使用同一组角色和本地交接资料反复起草。加载入口补齐两个缺失文件，保存已有用户修改。[Q01](../../plugins/sailoumili--novel-writer/INSIGHT.md#research-q01) [Q02](../../plugins/sailoumili--novel-writer/INSIGHT.md#research-q02)

> **思考**：独占复制保护同名文件，双方文件可以来自不同版本，失败可只完成一份，停用挂载不会清理目标路径。[Q02](../../plugins/sailoumili--novel-writer/INSIGHT.md#research-q02) [Q03](../../plugins/sailoumili--novel-writer/INSIGHT.md#research-q03)

> **建议**：可以对每个章节的角色交接附上人物表版本和结论出处，比较同一段落的设定冲突与复核时间。已有预设通过工作区文件衔接，此方案仍需对照验证。[Q04](../../plugins/sailoumili--novel-writer/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/sailoumili--novel-writer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339737707-packages-dsh-plugin"></a>

## [Oh Story](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md)

[![GitHub ★ 883](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=883&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zenstory-ai/oh-story-dsh) [![npm 30d 7,970](https://img.shields.io/static/v1?label=npm+30d&message=7%2C970&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@oh-story/dsh) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@oh-story/dsh)

> **用途**：独立创作者要将已有故事素材改成短篇互动原型或解说，并能对照原始素材和阶段结果。

> **亮点**：[Q01](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md#research-q01) 宿主会话里将创作阶段、文件和领域视图结合。[Q02](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md#research-q02) 工件与任务投递在同一会话中可对照，并支持主动载入新的游戏版本。

> **思考**：[Q02](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md#research-q02) 任务投递、发现工件和内容验收是三个不同结果。[Q03](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md#research-q03) 权限与编辑一致性依赖宿主，媒体能力还要单独装配。

> **建议**：[Q04](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md#research-q04) 对照同素材和验收标准，观察同一会话的工件版本、预览和问题定位能否减少返工且保持验收正确率。

[查看完整分析](../../plugins/zenstory-ai--oh-story-dsh--packages-dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339737707-root"></a>

## [Oh Story DSH](../../plugins/zenstory-ai--oh-story-dsh/INSIGHT.md)

[![GitHub ★ 665](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=665&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zenstory-ai/oh-story-dsh)

> **用途**：已有DSH和文件创作习惯的作者，可在会话旁编辑项目、运行随包上游Skill并查看产物。

> **亮点**：[Q01](../../plugins/zenstory-ai--oh-story-dsh/INSIGHT.md#research-q01) 与 [Q02](../../plugins/zenstory-ai--oh-story-dsh/INSIGHT.md#research-q02) 支持把上游资源接入原生服务，并以版本条件保存和冲突交互连接人工/Agent写入；未将上游内容或宿主原子写计作本插件原创。

> **思考**：[Q03](../../plugins/zenstory-ai--oh-story-dsh/INSIGHT.md#research-q03) 核实任务板成功只代表发现关联输出，生产工具不构成付费确认；脚本虽有精确内容闸门和句柄恢复，仍不能独立证明人类授权、供应商状态或最终质量。

> **建议**：[Q05](../../plugins/zenstory-ai--oh-story-dsh/INSIGHT.md#research-q05) 提议把已有run/fingerprint/句柄与任务板投影并列，帮助区分有文件、可收集、输入过时和已验收；先排查同等能力，若错误决策或追查成本不降就否定。

[查看完整分析](../../plugins/zenstory-ai--oh-story-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1456329059-plugins-plugins-omnimux"></a>

## [OmniMux](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux/INSIGHT.md)

[![GitHub ★ 183](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=183&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 941](https://img.shields.io/static/v1?label=npm+30d&message=941&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux)

> **用途**：运营从一张确认过的商品主图扩展轮播图。[Q01](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux/INSIGHT.md#research-q01)

> **亮点**：多张素材共用主图约束，方便逐项检查品牌偏差。[Q01](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux/INSIGHT.md#research-q01)

> **思考**：原有工作区能否接受默认技能和预设变动？[Q02](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux/INSIGHT.md#research-q02)

> **建议**：锁定主图或可减少轮播图返修。[Q04](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1456329059-plugins-plugins-omnimux-clip"></a>

## [OmniMux Clip](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md)

[![GitHub ★ 177](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=177&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 608](https://img.shields.io/static/v1?label=npm+30d&message=608&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-clip) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-clip)

> **用途**：在 OmniMux 画布剪短片，需要交给 Agent 粗编再由人验收的创作者。

> **亮点**：同一个工作区可接入 Agent 批次、工程版本及独立的文件和画布回执，减少跨界面反复说明目标。[Q01](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md#research-q01) [Q02](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md#research-q02) [Q03](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md#research-q03)

> **思考**：本地草稿、Host 确认、MP4 落盘和画布回写是不同结果。版本冲突或部分成功都要按各自回执处理。[Q02](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md#research-q02) [Q03](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md#research-q03)

> **建议**：以同一工程、修订和导出任务标识串接交接检查，可能更快发现交付的是旧成片。用相同素材与独立剪辑器做受控对照。[Q03](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md#research-q03) [Q04](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-clip/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1456329059-plugins-plugins-omnimux-workflow"></a>

## [Omnimux Workflow](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md)

[![GitHub ★ 177](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=177&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 441](https://img.shields.io/static/v1?label=npm+30d&message=441&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-workflow) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-workflow)

> **用途**：经常重复制作媒体素材的 DSH 用户需要保留一张可编辑的工作流，跟踪外部生成任务并得到可用于后续节点的成片。

> **亮点**：[Q01](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md#research-q01) 图、素材及执行入口可以从浏览器与 Agent 共用。[Q03](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md#research-q03) 剪辑成片可以作为独立回执和下游节点共同进入画布。

> **思考**：[Q02](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md#research-q02) 模拟执行、外部任务受理和成片交付不同。[Q03](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md#research-q03) 导出文件可以在画布回写失败时已存在，不能把同一张图的保存视为整个外部流程事务。

> **建议**：[Q04](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md#research-q04) 同屏并列画布版本、上游任务与成片回执可能降低误认为已完成和重复提交，需用故障和冲突样本对照。

[查看完整分析](../../plugins/omnimux-ai--omnimux-client--plugins-plugins-omnimux-workflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1434365270-plugins-deepseek-harness"></a>

## [OpenDirector](../../plugins/thinkflowlab--opendirector--plugins-deepseek-harness/INSIGHT.md)

[![GitHub ★ 1,076](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C076&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ThinkFlowLab/OpenDirector) [![npm 30d 1,932](https://img.shields.io/static/v1?label=npm+30d&message=1%2C932&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opendirector) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opendirector)

> **用途**：在多个剪辑服务间切换的创作者需要让助手找到画布上正在修改的项目。

> **亮点**：[Q02](../../plugins/thinkflowlab--opendirector--plugins-deepseek-harness/INSIGHT.md#research-q02) 查询同时带回目标地址和匹配项目，读取期间发生切换时可以拒绝过期结果。

> **思考**：[Q02](../../plugins/thinkflowlab--opendirector--plugins-deepseek-harness/INSIGHT.md#research-q02) 同名项目可能匹配多条，查询结束后又可能换服务。谁在实际写入前核对目标？

> **建议**：[Q03](../../plugins/thinkflowlab--opendirector--plugins-deepseek-harness/INSIGHT.md#research-q03) 可在执行前再次比较地址和完整项目 ID，记录能拦住多少次错误选择。

[查看完整分析](../../plugins/thinkflowlab--opendirector--plugins-deepseek-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1159938129-packages-op-dsh"></a>

## [OpenPencil](../../plugins/zseven-w--openpencil--packages-op-dsh/INSIGHT.md)

[![GitHub ★ 7,629](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C629&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/openpencil) [![npm 30d 3,120](https://img.shields.io/static/v1?label=npm+30d&message=3%2C120&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-openpencil) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-openpencil)

> **用途**：设计评审者需要把会话里讨论的图片和实际源文件对应起来。[Q01](../../plugins/zseven-w--openpencil--packages-op-dsh/INSIGHT.md#research-q01)

> **亮点**：卡片把多帧预览与源文件接在一起，编辑时还能按原稿摘要拒绝部分过期保存。[Q01](../../plugins/zseven-w--openpencil--packages-op-dsh/INSIGHT.md#research-q01) [Q02](../../plugins/zseven-w--openpencil--packages-op-dsh/INSIGHT.md#research-q02)

> **思考**：看到图片可能只说明降级渲染成功。编辑后的文件还要显式保存并重新打开确认。[Q02](../../plugins/zseven-w--openpencil--packages-op-dsh/INSIGHT.md#research-q02)

> **建议**：可把渲染方式、复核帧数与保存回读合为验收记录，检验是否减少误签。[Q04](../../plugins/zseven-w--openpencil--packages-op-dsh/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/zseven-w--openpencil--packages-op-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1159938129-root"></a>

## [OpenPencil](../../plugins/zseven-w--openpencil/INSIGHT.md)

[![GitHub ★ 7,134](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C134&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/openpencil)

> **用途**：需要将生成的界面稿继续交给设计者修改节点的团队，可在可销毁的 .op 副本里试用本机 MCP。交付要能重新打开、修改并核对所选节点。[Q01](../../plugins/zseven-w--openpencil/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/zseven-w--openpencil/INSIGHT.md#research-q01) [Q02](../../plugins/zseven-w--openpencil/INSIGHT.md#research-q02) 的增量是将 MCP 调用接到编辑器节点命令和可重新打开的 .op 文档。导出代码走独立工具，DSH 配置项指向 HTTP MCP 客户端。

> **思考**：[Q03](../../plugins/zseven-w--openpencil/INSIGHT.md#research-q03) 保存报错前内存可能已修改，单个进程的文档修订记录也无法证明多个进程之间有协调。文件路径参数允许另开文档，启动时选定副本本身不能限制进程可访问的文件范围。

> **建议**：[Q05](../../plugins/zseven-w--openpencil/INSIGHT.md#research-q05) 先在副本应用命令，再用文件协调和预期摘要提交，可能减少失败后的内存与文件分歧和并行覆盖。以有意触发的写入失败和双客户端争用对照验证。

[查看完整分析](../../plugins/zseven-w--openpencil/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1197966970-root"></a>

## [OpenStory](../../plugins/zju-llms--openstory/INSIGHT.md)

[![GitHub ★ 436](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=436&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZJU-LLMs/OpenStory)

> **用途**：面向创作者与多Agent研究者生成并推进角色/地点/规则组成的故事世界；根是独立框架。

> **亮点**：[Q02](../../plugins/zju-llms--openstory/INSIGHT.md#research-q02) 把结构化世界产物与多角色状态循环组合成可继续探索的交互流程，而非只生成一篇文本。

> **思考**：[Q03](../../plugins/zju-llms--openstory/INSIGHT.md#research-q03) 单角色计划异常只记日志，tick完成不等于每个角色成功；schema/生成状态也不证明叙事质量或模拟有效。

> **建议**：[Q04](../../plugins/zju-llms--openstory/INSIGHT.md#research-q04) 推导逐角色回合健康回执与推进门禁的未验证策略；同预算测无声失步、剧情可继续率和修复成本，频繁阻塞却不改善则推翻。

[查看完整分析](../../plugins/zju-llms--openstory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1171186947-root"></a>

## [OpenWrite](../../plugins/lipu-jpg--openwrite/INSIGHT.md)

[![GitHub ★ 1,091](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C091&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LiPu-jpg/Openwrite) [![npm 30d 7,677](https://img.shields.io/static/v1?label=npm+30d&message=7%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openwrite) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openwrite)

> **用途**：长篇作者希望在同一工作区让模型参与章节修订，并核对修改是否落到正确稿件。

> **亮点**：更新补齐精确宿主版本与面板包识别，准备环境可观察，仍按作品及版本核对稿件。[Q01](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q01) [Q02](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q02) [Q03](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q03)

> **思考**：安装、面板出现、运行连接与稿件实际写入各有独立状态，不能由一个 ready 推断。[Q01](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q01) [Q02](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q02) [Q03](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q03)

> **建议**：统一修订入口可能减少手工粘贴，但总收益受工作区配置、冲突回查和模型成本影响。[Q04](../../plugins/lipu-jpg--openwrite/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lipu-jpg--openwrite/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-113965016-root"></a>

## [PicGo](../../plugins/molunerfinn--picgo/INSIGHT.md)

[![GitHub ★ 27,409](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27%2C409&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Molunerfinn/PicGo)

> **用途**：面向写博客、文档和笔记的创作者，将本地或剪贴板图片上传到已配置图床并返回可粘贴链接。该仓库是 Electron 桌面客户端，DSH 插件是 README 另行指向的独立项目，不能把两者的能力或验收合并。

> **亮点**：相对浏览器逐次上传和复制链接，桌面入口把配置复用、上传上下文与链接交接集中到创作流程。源码中每次任务捕获调用窗口和 uploader 配置，再通过 PicGo Core 上传，避免全局配置切换造成相册归属混淆。上传协议和图床扩展主要来自独立 picgo 核心依赖，本仓库贡献是桌面编排与任务隔离。[Q02](../../plugins/molunerfinn--picgo/INSIGHT.md#research-q02)

> **思考**：收到 imgUrl 仅证明核心返回了链接，不证明链接在发布环境可访问、权限合适或长期有效；本层还会过滤没有 imgUrl 的项，不能把非空结果视为整批全部成功。创作交付需要逐项检查实际可读性，失败重试还要考虑重复远端对象。这里未做上传实验，不把边界写成已复现事故。[Q03](../../plugins/molunerfinn--picgo/INSIGHT.md#research-q03)

> **建议**：未验证假设是给每次上传保存本地输入摘要、目标配置 ID、远端返回和独立可读性检查的结果清单，将“已上传”与“发布可读”分开。由配置快照与 URL 过滤边界推导；对10组混合成功/失败图片，对比仅返回 URL 和清单复核的漏图、重复上传、人工修正时间。若多余检查延迟超过节省或错误访问了私密对象，应停止。[Q05](../../plugins/molunerfinn--picgo/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/molunerfinn--picgo/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-149085734-root"></a>

## [PicGo-Core](../../plugins/picgo--picgo-core/INSIGHT.md)

[![GitHub ★ 992](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=992&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PicGo/PicGo-Core) [![npm 30d 3,192](https://img.shields.io/static/v1?label=npm+30d&message=3%2C192&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/picgo) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/picgo)

> **用途**：供持续写文档与Markdown的用户，把本地或剪贴板图片转成可引用URL。

> **亮点**：把路径与剪贴板输入、图床目标配置和URL输出组成可嵌入编辑器与脚本的上传管道，贡献在流程集成而非新存储算法。[Q01](../../plugins/picgo--picgo-core/INSIGHT.md#research-q01)

> **思考**：GitHub uploader把422直接按重名生成链接，未核对远端内容；普通生命周期捕获后返回也不代表整批全部成功，发布调用方必须逐项核验。[Q02](../../plugins/picgo--picgo-core/INSIGHT.md#research-q02)

> **建议**：为每资产绑定内容摘要与远端标识，在重复提交前对账，同摘要复用、不同摘要报冲突；用同名差异与中断批次检验误链接和处理成本，尚未验证。[Q04](../../plugins/picgo--picgo-core/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/picgo--picgo-core/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1294612352-root"></a>

## [PPT Design Skill](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md)

[![GitHub ★ 399](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=399&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sunchaokun/PPT-Design-Skill)

> **用途**：为愿确认方向并验收稿件的演示作者，把brief、逐页规划、生成和PNG返工组织成可交付流程。见[Q01](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md#research-q01)。

> **亮点**：方向/主题/双门返工和清旧渲染/状态记录增强可复核过程，非自动视觉评分或新PPT渲染算法。见[Q02](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md#research-q02)、[Q03](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md#research-q03)。

> **思考**：默认安装把skill内容直接复制，但validator仍repo/skill路径假设，安装后schema找错；pip/import检测不保证render/版本，PASS记录非视觉/用户确认。见[Q02](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md#research-q02)、[Q03](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md#research-q03)。

> **建议**：未验证方向在现trace上绑定当前build/主题/字体/实际产物摘要与验收失效，测陈旧误交付/返工，先修路径；见[Q05](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/sunchaokun--ppt-design-skill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1139329853-root"></a>

## [Superdesign Skill](../../plugins/superdesigndev--superdesign-skill/INSIGHT.md)

[![GitHub ★ 904](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=904&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/superdesigndev/superdesign-skill)

> **用途**：面向在已有代码库持续迭代UI与视觉草稿的开发者和设计者。

> **亮点**：把现状、设计系统、目标草稿和预算化上下文接到可继续的设计流程，贡献在方法与包装，不能算外部设计模型原创。[Q01](../../plugins/superdesigndev--superdesign-skill/INSIGHT.md#research-q01) [Q02](../../plugins/superdesigndev--superdesign-skill/INSIGHT.md#research-q02)

> **思考**：缓存路径检查与上传限制是文本协议，未见本仓库强制验证器；CLI和云端实现不在此处，不能把要求写成已实现隔离或效果保证。[Q02](../../plugins/superdesigndev--superdesign-skill/INSIGHT.md#research-q02)

> **建议**：比较依赖感知的定向刷新与全量发现，检查共享视觉依赖变化时陈旧草稿和人工修正；先核对现有规则，尚未验证。[Q04](../../plugins/superdesigndev--superdesign-skill/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/superdesigndev--superdesign-skill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1308599537-host-adapters-dsh-plugin"></a>

## [TavernWeave X DSH](../../plugins/liarmttt--tavernweave--host-adapters-dsh-plugin/INSIGHT.md)

[![GitHub ★ 201](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=201&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LiarMTTT/TavernWeave)

> **用途**：DSH用户维护SillyTavern角色卡、世界书和前端资料。

> **亮点**：[Q01](../../plugins/liarmttt--tavernweave--host-adapters-dsh-plugin/INSIGHT.md#research-q01)以同包资源基址、前门路由、preset和面板减少多处安装维护。

> **思考**：[Q02](../../plugins/liarmttt--tavernweave--host-adapters-dsh-plugin/INSIGHT.md#research-q02)备份/atomic不防旧读覆盖且根非会话绑定；[Q03](../../plugins/liarmttt--tavernweave--host-adapters-dsh-plugin/INSIGHT.md#research-q03)静态MVU不是运行验证，未挂接函数不算能力。

> **建议**：[Q04](../../plugins/liarmttt--tavernweave--host-adapters-dsh-plugin/INSIGHT.md#research-q04)save绑定读hash/选根generation可探索，对照现有备份/单窗口，误拒负担抵消即否定。

[查看完整分析](../../plugins/liarmttt--tavernweave--host-adapters-dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1204369117-root"></a>

## [TongFlow](../../plugins/tong-io--tongflow/INSIGHT.md)

[![GitHub ★ 1,049](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C049&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tong-io/tongflow)

> **用途**：制作多阶段媒体的创作者；基线是分别调用供应商并手工传递素材。[Q01](../../plugins/tong-io--tongflow/INSIGHT.md#research-q01)

> **亮点**：组织多模态素材与统一执行接口；DSH 接入属于独立子组件。[Q01](../../plugins/tong-io--tongflow/INSIGHT.md#research-q01) [Q02](../../plugins/tong-io--tongflow/INSIGHT.md#research-q02)

> **思考**：slot 可映射不保证外部供应商成功、费用或幂等；未知结果需对账。[Q03](../../plugins/tong-io--tongflow/INSIGHT.md#research-q03)

> **建议**：未验证假设：展示节点供应商、估价和失败补偿边界可减少费用误判；需对照现有元数据。[Q05](../../plugins/tong-io--tongflow/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/tong-io--tongflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1434190323-root"></a>

## [VibeFather](../../plugins/liyupi--vibefather/INSIGHT.md)

[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liyupi/vibefather) [![npm 30d 581](https://img.shields.io/static/v1?label=npm+30d&message=581&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-vibefather) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-vibefather)

> **用途**：为小型页面寻找布局和风格参考，同时保留既有内容与路由的 DSH 用户。[Q01](../../plugins/liyupi--vibefather/INSIGHT.md#research-q01)

> **亮点**：把现有模板服务和随包的采用说明一同纳入 DSH，减少分别配置连接与提示说明的步骤。[Q01](../../plugins/liyupi--vibefather/INSIGHT.md#research-q01)

> **思考**：Skill 可读时并不保证模板可获取或能用于商业。多条获取路径仍可能同属一个外部服务。[Q02](../../plugins/liyupi--vibefather/INSIGHT.md#research-q02)

> **建议**：待验证：在更新现有页面前显示路由、内容与外部资源变更清单，可能减少无关改动；对照无改善则沿用现状。[Q03](../../plugins/liyupi--vibefather/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/liyupi--vibefather/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1296647613-root"></a>

## [Vox Director](../../plugins/alisa0808--vox-director/INSIGHT.md)

[![GitHub ★ 2,469](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C469&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Alisa0808/vox-director)

> **用途**：有媒体制作经验的创作者研究短解说/广告的多阶段拼贴视频流水线。

> **亮点**：以beat/shot身份联接多模态阶段和本地音画组装，减少手工交接；生成模型贡献归服务提供方。见[Q01](../../plugins/alisa0808--vox-director/INSIGHT.md#research-q01)。

> **思考**：底层POST不重试但上层pending超时会submit新ID，且批末才落成品URL；未知任务不能当失败安全重跑。见[Q03](../../plugins/alisa0808--vox-director/INSIGHT.md#research-q03)。

> **建议**：未验证方向是持久shot指纹和预测回执，pending先对账再新建；延迟/中断模拟无重复收益则重新评估。见[Q04](../../plugins/alisa0808--vox-director/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/alisa0808--vox-director/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1275436512-root"></a>

## [书童 Pagekin](../../plugins/ethanyoq--ai-novel-writer/INSIGHT.md)

[![GitHub ★ 2,371](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C371&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/EthanYoQ/Pagekin)

> **用途**：适合愿意维护设定、架构、角色、蓝图和章节版本的长篇作者。原办法是聊天生成后在文档中手工复制、审核修订和整理连续性；这里将草稿、审稿、修稿、差异确认、定稿和版本放进作品上下文。合格交付应是作者接受且能回读/导出的章节与来源版本，不是模型生成长度、UI状态或一篇审稿报告。相对普通编辑器+聊天，增量是作品状态和章节交接；底层LLM、SQLite、编辑器和outbox不是独创。

> **亮点**：[Q01](../../plugins/ethanyoq--ai-novel-writer/INSIGHT.md#research-q01)、[Q02](../../plugins/ethanyoq--ai-novel-writer/INSIGHT.md#research-q02)支持围绕作品组织规划到定稿的状态交接，并以源校验、revision裁决和定稿outbox区分生成与交付。可解释增量是作者掌控版本与恢复，不是已证明文学质量或全球首创。

> **思考**：[Q02](../../plugins/ethanyoq--ai-novel-writer/INSIGHT.md#research-q02)至[Q04](../../plugins/ethanyoq--ai-novel-writer/INSIGHT.md#research-q04)表明数据库已定稿、实体稿待发布、生成候选和未存尾段必须区分；本地优先仍会向配置模型和可选WebDAV外发。未验恢复和人审收益，不能用版本/文件存在当生产验收。

> **建议**：[Q05](../../plugins/ethanyoq--ai-novel-writer/INSIGHT.md#research-q05)推导未验证的章节交付核对视图，围绕权威版本/发布/候选统一可回查行动；同故障对照识别准确率、恢复耗时和维护负担，无改善则放弃，不计已有贡献。

[查看完整分析](../../plugins/ethanyoq--ai-novel-writer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1389035449-root"></a>

## [催更姬](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md)

[![GitHub ★ 69](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=69&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mistnest/dsh-cuigengji-plugin) [![npm 30d 3,725](https://img.shields.io/static/v1?label=npm+30d&message=3%2C725&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cuigengji-plugin) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cuigengji-plugin)

> **用途**：面向持续写长篇的 DSH 用户，在聊天旁维护正文、情节画布和人物世界资料，Agent围绕相同对象读取、续写和修订，保留版本供作者核对。[Q01](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md#research-q01)

> **亮点**：可核查的贡献是把作者工作台和Agent动作接到同一作品对象及版本历史，结合正文来源引用、设定失效标记和恢复日志，形成比聊天记录更明确的写作交接。它整合成熟的版本检查与日志提交方法，不证明文学质量或创作速度提高。[Q01](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md#research-q01) [Q03](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md#research-q03)

> **思考**：资料可查询、修改可落盘，不等于模型已正确落实人物和情节。stale只沿已登记引用传播，正文、规划和设定又分别保存；写入后审计失败或等待超时可能留下已提交正文。作者要回读实际版本并处理关联待办，不能靠一次成功/失败响应判断整章任务完整性。[Q02](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md#research-q02) [Q03](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md#research-q03)

> **建议**：由按需资料读取和分模块提交可推导一种待验证交接回执，记录实际读取的revision及保存后关联待处理对象，而不强制每轮重读全库。可在设定并发变化、后续维护失败等任务中比较漏报、误报、人工修正和上下文量；若不能改善净负担，或把已读误当理解正确，应否定该方向。这不是当前已有能力。[Q05](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/mistnest--dsh-cuigengji-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1455340527-root"></a>

## [公众号成稿台](../../plugins/lqshow--dsh-wechat-studio/INSIGHT.md)

[![GitHub ★ 52](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=52&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lqshow/dsh-wechat-studio) [![npm 30d 4,749](https://img.shields.io/static/v1?label=npm+30d&message=4%2C749&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat-studio) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat-studio)

> **用途**：公众号编辑可在同一工作区核对改稿段落与准备交接的版本。[Q04](../../plugins/lqshow--dsh-wechat-studio/INSIGHT.md#research-q04)

> **亮点**：检测结果映射到段落，稿件发生变化时可以拒绝旧结果，未匹配范围单列。[Q02](../../plugins/lqshow--dsh-wechat-studio/INSIGHT.md#research-q02)

> **思考**：改写状态仍可带旧分数，复制还可能使用上一次保存的正文。交接前需要同时核对版本和实际内容。[Q03](../../plugins/lqshow--dsh-wechat-studio/INSIGHT.md#research-q03)

> **建议**：可把保存、检测和复制时间放在一起，检验能否减少交错版本。[Q04](../../plugins/lqshow--dsh-wechat-studio/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lqshow--dsh-wechat-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1383697697-root"></a>

## [千星奇域模拟器](../../plugins/duduk233--miliastra-beyond-simulator/INSIGHT.md)

[![GitHub ★ 118](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=118&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duduk233/miliastra-beyond-simulator)

> **用途**：创作者在同一会话往返示例与原工程，核对控件和试玩画面。

> **亮点**：同一会话保留教学和原工程两份状态，工具随当前副本切换，减少手工交接。[Q01](../../plugins/duduk233--miliastra-beyond-simulator/INSIGHT.md#research-q01)

> **思考**：内存状态可能清退，截图也依赖附件服务。可切回不等于已经保存。[Q03](../../plugins/duduk233--miliastra-beyond-simulator/INSIGHT.md#research-q03)

> **建议**：把副本归属加到截图说明或能减少串图，需配对对照。[Q05](../../plugins/duduk233--miliastra-beyond-simulator/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/duduk233--miliastra-beyond-simulator/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337043852-root"></a>

## [大肥鱼的小说工坊](../../plugins/akira399--dsh-novel-writer/INSIGHT.md)

[![GitHub ★ 110](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=110&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/akira399/dsh-novel-writer)

> **用途**：连载作者需要维持多章设定和修订历史。

> **亮点**：[Q01](../../plugins/akira399--dsh-novel-writer/INSIGHT.md#research-q01) 把阶段、版本与设定集中到 DSH 创作界面。

> **思考**：[Q03](../../plugins/akira399--dsh-novel-writer/INSIGHT.md#research-q03) 有限裁剪和规则无法保证长文一致性。

> **建议**：[Q05](../../plugins/akira399--dsh-novel-writer/INSIGHT.md#research-q05) 在同一连载样本上可减少查找设定和回退时间。

[查看完整分析](../../plugins/akira399--dsh-novel-writer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1439854729-root"></a>

## [歸藏设计](../../plugins/op7418--dsh-guizang-design/INSIGHT.md)

[![GitHub ★ 1,220](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C220&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/op7418/dsh-guizang-design) [![npm 30d 25,183](https://img.shields.io/static/v1?label=npm+30d&message=25%2C183&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-guizang-design) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-guizang-design)

> **用途**：持续制作同样式栏目和演示的内容作者，希望减少重新寻找版式、主题和旧成品。

> **亮点**：[Q01](../../plugins/op7418--dsh-guizang-design/INSIGHT.md#research-q01) 将独立 Skill 接成宿主工作流，[Q02](../../plugins/op7418--dsh-guizang-design/INSIGHT.md#research-q02) 增加已交付作品和下一期提示的关联。

> **思考**：[Q02](../../plugins/op7418--dsh-guizang-design/INSIGHT.md#research-q02) 的参考是可变化的文件路径，启动有替换草稿的策略；[Q03](../../plugins/op7418--dsh-guizang-design/INSIGHT.md#research-q03) 涉及真实历史时另有语料与模型交接边界。

> **建议**：[Q04](../../plugins/op7418--dsh-guizang-design/INSIGHT.md#research-q04) 以稳定参考材料和显式保留旧草稿帮助做同款，在路径变化场景对照错误及重做成本。

[查看完整分析](../../plugins/op7418--dsh-guizang-design/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1426480332-root"></a>

## [毛颖](../../plugins/lifangjin--dsh-maoying/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lifangjin/dsh-maoying) [![npm 30d 4,911](https://img.shields.io/static/v1?label=npm+30d&message=4%2C911&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-maoying) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-maoying)

> **用途**：使用本地目录创作、需要章纲与伏笔连续性的连载作者。

> **亮点**：[Q01](../../plugins/lifangjin--dsh-maoying/INSIGHT.md#research-q01) 把章节、账本和协作批改放入可审计文件，面板对旧版本提交有防护。

> **思考**：[Q02](../../plugins/lifangjin--dsh-maoying/INSIGHT.md#research-q02) 作者写作归属是工作流约定，面板检查基线也依赖调用者传入指纹。

> **建议**：[Q04](../../plugins/lifangjin--dsh-maoying/INSIGHT.md#research-q04) 验证把账本更新关联到已验收正文章节版本，能否减少下章的设定错误。

[查看完整分析](../../plugins/lifangjin--dsh-maoying/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1232876215-zhizhen-liyin"></a>

## [理音 Liyin Studio](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lizzkkafei/my-projects) [![npm 30d 443](https://img.shields.io/static/v1?label=npm+30d&message=443&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-liyin) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-liyin)

> **用途**：需要从 DSH 侧边快速试写一段公开 MIDI 或混音样件的创作者，可使用此独立工作台 见 [Q01](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md#research-q01)。

> **亮点**：将会话入口接在浏览器编排、试听和离线渲染上 见 [Q01](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md#research-q01) 与 [Q02](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md#research-q02)。

> **思考**：本地保存失败能静默，外部生成会发送歌词与提示，必须把本地试用和外部请求分开 见 [Q02](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md#research-q02) 与 [Q03](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md#research-q03)。

> **建议**：可以为保存状态添加真正存储读回与媒体完整性检查，比较丢工程误认 见 [Q04](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/lizzkkafei--my-projects--zhizhen-liyin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1457633769-root"></a>

## [禾杨视频工坊](../../plugins/merziller--dsh-video-workbench/INSIGHT.md)

[![GitHub ★ 79](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=79&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Merziller/dsh-video-workbench)

> **用途**：需要把短视频脚本、镜头调整、出片和审片串联，并保留可重新打开的工程。

> **亮点**：[Q01](../../plugins/merziller--dsh-video-workbench/INSIGHT.md#research-q01)、[Q02](../../plugins/merziller--dsh-video-workbench/INSIGHT.md#research-q02) 和 [Q04](../../plugins/merziller--dsh-video-workbench/INSIGHT.md#research-q04) 支持的贡献是用同一工程把 Agent 工具、任务状态、成片与本地交付包连在一起。

> **思考**：[Q02](../../plugins/merziller--dsh-video-workbench/INSIGHT.md#research-q02) 与 [Q03](../../plugins/merziller--dsh-video-workbench/INSIGHT.md#research-q03) 显示渲染完成和质检通过属于独立状态，交付时需读取质检并人工审片。

> **建议**：[Q05](../../plugins/merziller--dsh-video-workbench/INSIGHT.md#research-q05) 提出按镜头依赖记录失效范围，并用单镜、转场和母带改动对照完整重渲染。

[查看完整分析](../../plugins/merziller--dsh-video-workbench/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1442519465-root"></a>

## [自媒体工作台](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md)

[![GitHub ★ 1,888](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C888&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/woniuniuniu/dsh-media-desk) [![npm 30d 21,409](https://img.shields.io/static/v1?label=npm+30d&message=21%2C409&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-desk) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-desk)

> **用途**：做短视频的作者要把脚本、标题和分镜作为一份可以人工核对再交接的稿件。

> **亮点**：[Q01](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md#research-q01) 以同一策划案并行组织文字与图片，[Q02](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md#research-q02) 给出每项资产状态。

> **思考**：[Q02](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md#research-q02) 的整份 done 可以包含模板或失败资产。[Q03](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md#research-q03) 的导出也不能省掉逐文件验收。

> **建议**：[Q03](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md#research-q03) 提出冻结同版素材清单并在保存后统一读回，待核其是否减少部分导出的误判。

[查看完整分析](../../plugins/woniuniuniu--dsh-media-desk/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334706134-root"></a>

## [角色扮演模式](../../plugins/oliblue-evan--dsh-roleplay-preset/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oliblue-evan/dsh-roleplay-preset)

> **用途**：角色扮演用户可用此预设源码参考 DSH 的开场引导和文件记忆设计。仓库的安装说明依赖已移除的旧文件系统入口。

> **亮点**：同一个预设将新手引导、已有角色卡直入和后续 Markdown 存档整合进 DSH 会话入口，省去每次重贴引导模板和目录约定。[Q01](../../plugins/oliblue-evan--dsh-roleplay-preset/INSIGHT.md#research-q01) [Q02](../../plugins/oliblue-evan--dsh-roleplay-preset/INSIGHT.md#research-q02)

> **思考**：现有安装步骤针对旧宿主，当前宿主读不到该配置。即使迁移，存档仍由模型完成，文件写不成或索引落后时可能无法续写。[Q01](../../plugins/oliblue-evan--dsh-roleplay-preset/INSIGHT.md#research-q01) [Q02](../../plugins/oliblue-evan--dsh-roleplay-preset/INSIGHT.md#research-q02)

> **建议**：可在章节写入后核对索引与正文是否一致，并让用户看到校验回执。需验证这会减少续写遗漏，且人工复查开销仍可接受。[Q04](../../plugins/oliblue-evan--dsh-roleplay-preset/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/oliblue-evan--dsh-roleplay-preset/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336782782-root"></a>

## [论衡长文流水线](../../plugins/zuoyunlai--lunheng-article-pipeline-dsh/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh) [![npm 30d 12,427](https://img.shields.io/static/v1?label=npm+30d&message=12%2C427&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/lunheng-article-pipeline) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/lunheng-article-pipeline)

> **用途**：需要留下逐条来源、局限性和检查报告的长文作者。

> **亮点**：[Q01](../../plugins/zuoyunlai--lunheng-article-pipeline-dsh/INSIGHT.md#research-q01) 长文编辑可以在 DSH 中装载随包的论衡技能。 可能减少产物漏查，真实断言是否支持及审核总耗时仍依赖人工对照。

> **思考**：[Q02](../../plugins/zuoyunlai--lunheng-article-pipeline-dsh/INSIGHT.md#research-q02) 未按相同主题测过流程花费、引用质量和写入完整。 [Q03](../../plugins/zuoyunlai--lunheng-article-pipeline-dsh/INSIGHT.md#research-q03) 必须以当次外部状态或真实产物单独回查。

> **建议**：[Q03](../../plugins/zuoyunlai--lunheng-article-pipeline-dsh/INSIGHT.md#research-q03) 待验证假设是把 gate 时间、模式和本次输入摘要与人工证据抽查同时呈现，能比手工清单更容易识别缺产物或误引用。用一个公开主题准备完整、缺证据和旧报告三组样本，比对退出码、报告与实际文件，同时比较审核工时和未查出的关键误引。若路径或外部授权不可核对、机械报告与当前文件不一致，或者人工纠正成本更高，则保存原材料并回手工编辑。

[查看完整分析](../../plugins/zuoyunlai--lunheng-article-pipeline-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1454818961-root"></a>

## [墨鱼创作工作台](../../plugins/wm-1688--dsh-workbench/INSIGHT.md)

[![GitHub ★ 233](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=233&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wm-1688/dsh-workbench)

> **用途**：频繁从选题观点、参考素材和既有风格起草公众号稿件的运营人员，可在工作台记录任务并将内容交给写作会话。[Q01](../../plugins/wm-1688--dsh-workbench/INSIGHT.md#research-q01)

> **亮点**：选题配置保留到草稿 ID，写作投递及关联资料由这个 ID 串联；重写分支再建稿保护原稿。[Q01](../../plugins/wm-1688--dsh-workbench/INSIGHT.md#research-q01) [Q02](../../plugins/wm-1688--dsh-workbench/INSIGHT.md#research-q02)

> **思考**：草稿保存与写作投递可能分别失败，其余行业渠道也有独立状态。发布管理读本地记录，远端草稿与正式发布需要分别查外部回执；固定包名还与文档安装名不同。[Q02](../../plugins/wm-1688--dsh-workbench/INSIGHT.md#research-q02) [Q03](../../plugins/wm-1688--dsh-workbench/INSIGHT.md#research-q03)

> **建议**：待验证方向是展示写作及绘图在保存、调度、实际完成之间的可核对凭据，减少操作者误以为有成稿或重跑时丢失位置。[Q04](../../plugins/wm-1688--dsh-workbench/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/wm-1688--dsh-workbench/INSIGHT.md) · [返回表格](#category-index)

[全部分类](INDEX.md) · [返回首页](../../../README.md)

## 更新时间

2026-12-23
