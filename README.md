# 狐文（Huwen / Content Workbench）

**微信公众号 AI 写作、逐节去 AI 味、智能排版与小红书图文桌面工作台**

*Local-first desktop workbench for AI writing, WeChat Official Account editing, and Xiaohongshu content on macOS and Windows.*

[![最新版本](https://img.shields.io/github/v/release/wendaoai/wendao-content-workbench?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=flat-square&color=167D8D)](https://github.com/wendaoai/wendao-content-workbench/releases/latest) [![下载量](https://img.shields.io/github/downloads/wendaoai/wendao-content-workbench/total?label=%E4%B8%8B%E8%BD%BD%E9%87%8F&style=flat-square&color=07C160)](https://github.com/wendaoai/wendao-content-workbench/releases) [![收藏](https://img.shields.io/github/stars/wendaoai/wendao-content-workbench?label=%E6%94%B6%E8%97%8F&style=flat-square&color=D99428)](https://github.com/wendaoai/wendao-content-workbench/stargazers)

[![微信公众号 AI 写作](https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7-AI%20%E5%86%99%E4%BD%9C-07C160?style=flat-square)](https://www.asfop.top/features/ai-writing/) [![去 AI 味逐节改写](https://img.shields.io/badge/%E5%8E%BB%20AI%20%E5%91%B3-%E9%80%90%E8%8A%82%E6%94%B9%E5%86%99-8B5CF6?style=flat-square)](https://www.asfop.top/features/article-rewrite/) [![腾讯朱雀 AI 检测](https://img.shields.io/badge/%E8%85%BE%E8%AE%AF%E6%9C%B1%E9%9B%80-AI%20%E6%A3%80%E6%B5%8B-2563EB?style=flat-square)](https://www.asfop.top/features/ai-detection/) [![公众号智能排版](https://img.shields.io/badge/%E5%85%AC%E4%BC%97%E5%8F%B7-%E6%99%BA%E8%83%BD%E6%8E%92%E7%89%88-C8553D?style=flat-square)](https://www.asfop.top/features/wechat-layout/) [![AI 自动配图](https://img.shields.io/badge/AI-%E8%87%AA%E5%8A%A8%E9%85%8D%E5%9B%BE-D97706?style=flat-square)](https://www.asfop.top/features/image-studio/) [![小红书图文笔记](https://img.shields.io/badge/%E5%B0%8F%E7%BA%A2%E4%B9%A6-%E5%9B%BE%E6%96%87%E7%AC%94%E8%AE%B0-FF2442?style=flat-square)](https://www.asfop.top/features/xiaohongshu/) [![多账号运营管理](https://img.shields.io/badge/%E5%A4%9A%E8%B4%A6%E5%8F%B7-%E8%BF%90%E8%90%A5%E7%AE%A1%E7%90%86-0F766E?style=flat-square)](https://www.asfop.top/features/account-operations/) [![定时文章创作](https://img.shields.io/badge/%E5%AE%9A%E6%97%B6-%E6%96%87%E7%AB%A0%E5%88%9B%E4%BD%9C-475569?style=flat-square)](https://www.asfop.top/features/scheduled-writing/)

[![GoFrame v2](https://img.shields.io/badge/GoFrame-v2-00ADD8?style=flat-square&logo=go&logoColor=white)](https://goframe.org/) [![Wails v2](https://img.shields.io/badge/Wails-v2-DF0000?style=flat-square)](https://wails.io/) [![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)](https://react.dev/) [![SQLite](https://img.shields.io/badge/SQLite-%E6%9C%AC%E5%9C%B0%E5%AD%98%E5%82%A8-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

[官网下载](https://www.asfop.top/#download) · [GitCode 下载](https://gitcode.com/wendao-ai/wendao-ai-updates/releases) · [GitHub 下载](https://github.com/wendaoai/wendao-content-workbench/releases/latest) · [Gitee 仓库](https://gitee.com/wendaoai/wendao-content-workbench) · [全部功能](https://www.asfop.top/features/) · [使用反馈](https://github.com/wendaoai/wendao-content-workbench/issues)

狐文是一款面向自媒体创作者的本地桌面创作工坊，支持微信公众号写作与排版、小红书图文、多页海报、图片生成、图层动效和影音制作。从主题与资料开始写文章，再把内容制作成可编辑图文或带字幕、配音的视频，在同一个工作台继续加工。

小助手可以搜索资料、创建草稿、改稿、生图和制作视频。创作工具还包括可视化工作流、角色与音色管理、剪辑字幕、3D 导演台、资源市场，以及多账号运营与收入查看。稿件、工程和创作记录在本机管理，AI 服务按需要配置。

![狐文 v0.0.236 创作首页，展示平台与账号选择、写作技能和实时热榜](https://www.asfop.top/assets/screens/v236-zh-home.webp)

首页和正文编辑截图来自 v0.0.236，其余标有 v204 的图片来自 v0.0.204。新版官网可以按步骤查看热点发现、起稿、技能选择、排版、画布和账号管理。

[中文创作流程](https://www.asfop.top/#workflow) · [Workflow in English](https://www.asfop.top/en/#workflow)

## 按你的创作任务开始

| 创作任务 | 可用功能 |
| --- | --- |
| 今天写什么 | 用热点雷达和营销日历整理选题。 |
| 把初稿改到可以发布 | 写稿后逐节处理 AI 腔，按需查看腾讯朱雀 AI 检测或独立审稿结果。 |
| 检查并推送公众号草稿 | 查看违禁词检查与智能排版预览。连接公众号后，推送至草稿箱。 |
| 同一个题目做成多种内容 | 用原稿制作小红书图文、知识卡片、多页可编辑海报或视频内容。 |
| 长期维护多个公众号 | 管理账号定位与稿件，安排定时创作，在公众号后台确认发布。 |

## 下载与开始使用

公开安装包已在 [GitCode Releases](https://gitcode.com/wendao-ai/wendao-ai-updates/releases) 和 [GitHub Releases](https://github.com/wendaoai/wendao-content-workbench/releases/latest) 提供。也可查看 [Gitee Releases](https://gitee.com/wendaoai/wendao-content-workbench/releases)。前往[官网下载页](https://www.asfop.top/#download)，按系统和芯片选择对应安装包；具体平台与格式以当前附件为准。

安装后，在设置中配置 AI 服务，也可以按应用提供的体验额度开始创作。模型、图片、语音、音乐、视频、联网搜索和外部检测等服务的额度与费用，按实际配置及服务商规则计算。

## 配置自己的 AI 服务

| 模型服务 | 开始前准备 |
| --- | --- |
| DeepSeek | 在官方控制台或所用兼容服务获取地址、模型 ID 和 API Key。 |
| OpenAI、Claude、Gemini | 按供应商支持的接口或兼容接入方式填写模型连接，并在设置里测试。 |

稿件、工程与创作记录可保存在本机。模型生成、联网搜索和第三方检测按所用服务连接外部接口。不同模型的能力与费用取决于实际配置。

[查看 AI 服务设置](https://www.asfop.top/features/model-settings/) · [使用帮助](https://ccnczqdy0ar6.feishu.cn/wiki/KcBAwnmFJiugFtkgIqlcccr3nPg)

## 平台热点、订阅资讯与 AI 选题

浏览平台热点、热点雷达和营销日历，结合账号定位整理选题，把临时灵感留下来。选定主题后进入写作，让热点发现和文章创作接在一起。

订阅资讯支持 RSS/Atom 来源管理、采集、链接去重与多来源整理，阅读后可讨论或加入选题。账号分析用于研究公众号和已有内容。各平台在线采集能力以应用当前入口为准。

[了解选题与热点功能](https://www.asfop.top/features/topic-planning/)

![选题工作台：整理选题、查看策划并进入创作](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-topic-library.webp)

## 公众号 AI 写作与联网搜索：从主题和资料开始起稿

输入主题，加入参考正文、链接、图片或知识资料，生成文章初稿。需要查找网上资料时开启联网搜索，也可以在文章助手中手动补充搜索，保留结果与来源，继续修改正文。

写作模板和技能用于指定场景与表达方法，文章生成后可以继续对话修改、扩写、精简和调整结构。

[了解 AI 文章写作](https://www.asfop.top/features/ai-writing/) · [创作模板与写作技能](https://www.asfop.top/features/creation-templates/)

![狐文 v0.0.236 正文编辑与实时排版预览](https://www.asfop.top/assets/screens/v236-zh-editor.webp)

## 小助手：查资料、写稿、生图与制作视频

在独立对话中梳理选题、搜索公开网页、阅读文章，查找工作台资料并创建真实草稿。选择写作技能后，可以继续改稿，也可以用对话中的图片与素材生成新图，打开图层编辑器修改封面文字。

小助手支持按文章、主题或图片创建原生动效工程与 MP4，也能调用已配置的云端视频服务。对话保留关联资料、任务和作品入口，刷新后可继续查看和处理。

## 专业写作赛道与短视频口播文案

按需选择专业文本赛道与文案场景，确定写作方向、结构、语气和输出格式。场景覆盖视频解说、短视频口播、电商营销、社交笔记、私域运营等用途，也能单独生成标题、摘要、大纲，或执行改写、润色与内容复盘。

专业资源还提供生图赛道、卡片与长图、系列案例，按需要安装和复用。

[创作模板与写作技能](https://www.asfop.top/features/creation-templates/) · [系列内容创作](https://www.asfop.top/features/series-writing/)

## 去 AI 味与文章润色：逐节改写，查看修改差异

围绕文章上下文逐节处理表达，减少套话、重复和机械句式。改完后查看各节修改与版本差异，再决定采用哪些内容；也可以选择需要修改的范围继续处理。

[了解去 AI 味与逐节改写](https://www.asfop.top/features/article-rewrite/)

## 腾讯朱雀 AI 检测与文章质量评分

在文章工作区按需运行朱雀 AI 内容检测，查看人工、疑似 AI 和 AI 分类及对应段落。也可以打开独立检测工作区，粘贴文字或导入 TXT、Markdown，保存检测记录。

文章质量评分另行提供维度依据、原文引文和编辑建议。评分用于判断怎么改稿，朱雀用于查看 AI 分类，两种结果分别呈现。去 AI 味与检测均不承诺固定人工率。

[朱雀 AI 内容检测](https://www.asfop.top/features/ai-detection/) · [文章质量评分](https://www.asfop.top/features/quality-review/)

## 违禁词检测与修订

公众号文章和小红书文案均可运行本地违禁词检测，定位问题，逐处预览替换、删除或手动修改，采用后可以撤销。支持维护个人词库，并按配置选择句无忧或 Chinaz 第三方复检。

词面检查用于提示需要处理的内容，最终发布按平台审核流程完成。

[内容规则与违禁词检查](https://www.asfop.top/features/content-checks/)

## 微信公众号智能排版：模板预览、图文编辑与草稿交接

在文章工作区编辑 Markdown、插入图片、应用公众号排版模板，预览标题、章节和正文样式。完成后复制图文、导出带图 HTML，或交接到公众号草稿流程。

草稿推送需要相应账号权限，最终公开发布由作者在目标平台确认。

[公众号智能排版](https://www.asfop.top/features/wechat-layout/) · [公众号草稿与发布交接](https://www.asfop.top/features/publishing/)

![公众号排版效果：月白朱红模板与数字章节，右侧提供导出入口](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-vermilion-layout.webp)

## AI 自动配图与图片工作台

为文章准备 AI 配图，结合提示词和参考图生成图片，在图片工作台管理生成任务、历史结果与重试。图片可以继续用于正文、产品营销图和画布作品。

[了解 AI 图片工作台](https://www.asfop.top/features/image-studio/)

![图片素材库：分类查看配图与已有图片资源](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-image-gallery.webp)

图片创作还覆盖 [AI 表情包制作](https://www.asfop.top/features/stickers/)与[壁纸生成](https://www.asfop.top/features/wallpaper/)，可以结合参考素材生成、调整并导出。

## 小红书图文笔记与多页可编辑海报

把已有文章整理为小红书笔记，准备标题、正文、封面和多页配图。海报支持多个画板，文字、图片与图层可以继续编辑，再导出整组作品。

也可以用卡片工坊制作知识卡片和观点摘录。小红书相关功能覆盖内容制作与导出，最终发布按平台流程完成。

[小红书图文笔记](https://www.asfop.top/features/xiaohongshu/) · [多页可编辑海报](https://www.asfop.top/features/multi-page-posters/) · [图文卡片工坊](https://www.asfop.top/features/card-maker/)

![小红书成品预览：同时查看笔记文案、封面与多页配图](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-xhs-preview.webp)

![多页海报成品组：在创作画布管理、预览与编辑整组作品](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-poster-group.webp)

## 统一图层编辑器：从整页设计到逐项修改

卡片工坊、海报与图文设计共用多页图层编辑能力。支持原文直接排版、全文 AI 设计、长文转小红书和相册编排，生成后继续修改文字、图片、图表、表格、二维码与页面布局。

使用页面与图层管理、参考线、吸附、格式刷和撤销重做整理作品，保留原图和版本，再按用途导出 PNG、JPG、PDF、长图或九宫格。

## 产品营销套图与 AI 视频分镜

导入产品资料和视觉素材，在创作画布连接策划、镜头、图片与成品。制作产品介绍、种草图文与营销套图，也可以组织视频分镜，接入支持视频生成的模型继续制作。

[产品营销套图](https://www.asfop.top/features/product-images/) · [可视化创作画布](https://www.asfop.top/features/canvas/)

![可视化创作画布：从内容策划连接到图片与成品](https://cdn.jsdelivr.net/gh/wendaoai/wendao-content-workbench@f4bf23153860d7dfd22528133a1b0c27a15654c3/assets/screens/v204-canvas-plan.webp)

## 图层动效与文章一键生成视频

把文章转成分镜、画面文字、字幕与可选配音、背景音乐，生成可继续编辑的动效工程。支持钢笔手绘讲解、模块拼贴宣传、数字城市光场、人文纪录片和角色歌词 MV 等模板方向，也可以保存个人视觉风格供后续文章复用。

在图层动效工作区调整场景、文字、图片、关键帧、音轨与字幕，导入 Lottie JSON 或 dotLottie 动画，保存自己的动效预设。工程可保存、恢复与导入导出，成片通过后台任务导出 MP4。

## 影音工作室：剧本、分镜、剪辑与字幕

在同一项目中组织文字、图片、语音、音乐和视频，连接剧本、镜头、素材与时间线。支持参考图生图、视频生成、媒体处理、AI 超分，以及持久素材库和本机 Eagle 素材检索与导入。

剪辑工作台支持片段编排、音轨与字幕编辑、关键词高亮和 SRT 字幕重分段。可以让文本模型提出局部剪辑方案，预览后采用，再导出成片；任务中心保留进度、取消、失败重试和原任务恢复入口。

## 固定角色、系统音色与声音克隆

为项目保存角色参考和画风，生成图片与镜头时复用相应设定。配音可选择服务提供的系统音色，或接入支持的声音克隆服务，上传自己的授权样本后创建音色，再按角色与台词生成配音。

音频支持试听、下载与加入作品，生成记录保留模型、音色、台词及任务关联。具体音色、克隆、表演指令和费用由所选服务提供，使用样本前需取得相应授权。

## 可视化工作流、Agent 与专家批改

在图片画布与影音工作室连接生成、处理和素材节点，把已完成的步骤或选中子图保存为固定版本工作流模板。支持结构化分镜、角色输入，以及图片、音视频处理结果的继续采用。

原生 Agent 可准备制作计划、辅助剪辑与专家批改，先查看方案，再确认相应调用与采用结果。HTTP、CLI 和 MCP 提供相关能力入口，调用范围以实际授权为准，任务回执支持中断后的查询与恢复。

## 3D 导演台与图解系列

在 3D 导演台组织场景、模型、灯光、机位、姿态与关键帧，预演镜头并通过后台任务渲染视频。支持骨骼映射、姿态调整、撤销重做和工程保存，渲染任务可查看进度与恢复。

图解系列用于制作可编辑的对比、流程、清单与数值图表，安排配音、字幕和横竖布局，批量渲染后继续管理成片与源工程。

## 多账号管理、定时创作与公众号收入查看

按账号管理选题、系列和文章，保留各自的创作定位。为重复写作任务设置定时计划，到时生成文章，回到内容库继续编辑和排版。

公众号运营还提供收入趋势、日报设置与文章收益指南。定时创作需要应用与服务保持可用；收入查看依赖授权数据。

[多账号运营与收入查看](https://www.asfop.top/features/account-operations/) · [定时创作计划](https://www.asfop.top/features/scheduled-writing/)

## 本地知识库、内容管理与离线导出

全部作品目录汇总文章、图文设计、画布、HTML、图片、视频与平台文案，支持搜索、筛选、媒体预览和返回原编辑器。产品资料、图片和知识文档可继续用于后续创作，文章保留系列与版本。

文章支持 Markdown、带图 HTML 和压缩 HTML 导出；影音作品可导出包含编辑结构、配方与素材的作品包，迁入后继续编辑。下载中心统一查看进度、历史与保存位置。

稿件保存在本地，调用 AI、搜索、检测和发布服务时会按任务与配置提交所需内容。

[产品资产与知识库](https://www.asfop.top/features/assets-knowledge/) · [内容库与版本管理](https://www.asfop.top/features/content-library/) · [离线导出与下载中心](https://www.asfop.top/features/export-download/)

## 资源市场、资源包与本地工具

资源市场提供提示词、写作技能与风格、排版和图片模板、字体、视觉素材，以及音乐、音效、Lottie 动画和视频素材。按需预览与安装，也可到资源包页面下载独立 ZIP，保存到其他设备导入；各类资源遵循各自授权。

应用默认使用系统字体，额外字体通过市场下载或本地导入。已用于作品的素材随作品保存，便于继续编辑和导出。智能压缩支持本地批量图片压缩，并提供 ZIP、RAR、7z 解压入口。

## 问题反馈

如果狐文对你的工作有帮助，欢迎在 [GitHub](https://github.com/wendaoai/wendao-content-workbench) 点个 Star。

欢迎在 [Issues](https://github.com/wendaoai/wendao-content-workbench/issues) 反馈问题和建议。请附上系统、应用版本与复现步骤，不要上传 API Key、账号凭据或私人稿件。

狐文为闭源桌面软件，本仓库用于产品介绍、公开资料和版本发布，不提供业务源码。文字、图片与品牌素材保留全部权利。

Copyright (c) 2026 Content Workbench. All rights reserved.

---

<!-- resource-repository-details -->

## 本仓库：狐文提示词与配置市场

维护提示词、风格与公共 AI 服务配置，同时承载四类资源的统一索引。字体、视觉素材、模板在各自仓库维护；个人服务配置不会被公共配置覆盖。

### 获取本类资源

在狐文资源中心选择对应分类，可单项安装，也可通过“离线资源包”下载并安装、保存 ZIP 或导入本地 ZIP。资源包与上方应用安装包分别提供；每个 ZIP 都能单独导入，继续导入其他分包会保留已经导入的资源。

离线包 v1.1.0：784 项资源，3 个独立 ZIP，每包严格小于90,000,000字节。镜像仓库的 Git 文件同步与 Release 附件同步分别进行，下表只列已确认的下载来源；最新清单见[统一离线索引](https://gitcode.com/wendao-ai/wendao-ai-prompt-market/blob/master/data/offline-packs.json)。

| 独立包 | 资源数 | GitCode | Gitee |
| --- | ---: | --- | --- |
| 提示词案例 1/2 | 246 | [下载 ZIP](https://gitcode.com/wendao-ai/wendao-ai-prompt-market/releases/download/offline-v1.1.0/wendao-prompts-cases-1-1.1.0.zip) | [下载 ZIP](https://gitee.com/wendaoai/wendao-ai-prompt-market/releases/download/offline-v1.1.0/wendao-prompts-cases-1-1.1.0.zip) |
| 提示词案例 2/2 | 295 | [下载 ZIP](https://gitcode.com/wendao-ai/wendao-ai-prompt-market/releases/download/offline-v1.1.0/wendao-prompts-cases-2-1.1.0.zip) | [下载 ZIP](https://gitee.com/wendaoai/wendao-ai-prompt-market/releases/download/offline-v1.1.0/wendao-prompts-cases-2-1.1.0.zip) |
| 风格与公共配置 | 243 | [下载 ZIP](https://gitcode.com/wendao-ai/wendao-ai-prompt-market/releases/download/offline-v1.1.0/wendao-prompts-styles-config-1.1.0.zip) | [下载 ZIP](https://gitee.com/wendaoai/wendao-ai-prompt-market/releases/download/offline-v1.1.0/wendao-prompts-styles-config-1.1.0.zip) |

### 仓库说明与维护

本仓库维护提示词、风格与公共 AI 服务配置，并提供四类资源的统一索引。字体在 `wendao-ai-font-market`、视觉素材在 `wendao-ai-material-market`、模板在 `wendao-ai-template-market` 独立维护；本仓库保留的旧字体与素材文件仅为只读兼容快照，不再新增内容。应用更新使用独立的 `wendao-ai-updates` 仓库，由 `cw-updater` 处理；资源市场下载失败不会触发或阻塞应用更新。

项目共五个仓库：本仓库、字体、视觉素材、模板、应用更新。四个资源仓库在三平台使用同名镜像；应用更新在 GitHub/Gitee 使用 `wendaoai/wendao-content-workbench`。原有资源总仓复用为本仓库，不再另设一个资源总仓。

### 目录

前端引擎组件（PDF、画布自动布局、Mermaid 和 3D 导演台）另见 [components/web-engines](components/web-engines/README.md)。组件 ZIP 使用独立版本目录与 tag，通过公开下载地址安装，不进入提示词离线包。

```text
data/manifest.json            # schema v2 唯一入口
data/catalogs/*.json          # 各类资源目录
data/taxonomy/zh-CN.json      # 中文分类、风格和场景
assets/prompts/               # 提示词预览图
assets/fonts/                 # 历史字体只读快照；新增字体到独立字体仓库
assets/materials/             # 历史素材只读快照；新增素材到独立素材仓库
assets/models/                # 历史模特只读快照
assets/scenes/                # 历史场景只读快照
licenses/fonts/               # 字体许可证
schemas/                      # JSON Schema
scripts/validate-market.mjs   # 完整性与安全校验
```

### 新增资源

1. 本仓库只新增提示词、风格和公共配置；文件放入对应目录。字体、视觉素材和模板到各自仓库更新，随后同步本仓库统一索引。
2. 在对应 `data/catalogs/*.json` 增加条目，使用全局唯一的稳定字符串 ID。
3. 填写真实 `byteSize` 和 SHA-256；macOS 可运行 `stat -f %z FILE` 与 `shasum -a 256 FILE`。
4. 填写 MIME、授权、来源及字体或图片专属 `details`。授权不明确的文件禁止发布。
5. 更新目录版本、`marketVersion`、`generatedAt` 和 `sourceRevision`。
6. 运行 `npm run validate`，必须零错误后才能发布。

字体仅接受 WOFF2，不设置固定文件大小上限，安装时按目录声明大小下载并校验 SHA-256。超过 16 MiB 的字体需要使用已取消字体大小上限的客户端。图片仅接受 JPEG、PNG 和 WebP；校验器会检查文件头、可解码尺寸、哈希、引用和孤立文件。资源目录不得包含脚本、HTML、CSS、可执行文件或压缩包。

视觉素材仓库的官方模特和场景条目分别使用 `type: model`、`type: scene`，原图放在 `assets/models/` 或 `assets/scenes/`，并同时声明 `assetPath`、`previewPath`、MIME、尺寸、大小和哈希。`details` 至少填写 `width`、`height`；人物特征或场景描述可继续放入自定义字段。只有授权范围明确、允许随应用分发和用于内容生成的图片才能进入目录。模特和场景目录允许暂存尚未登记的候选图片，但只有写入对应 catalog 的资源才会对客户端可见。

### 发布顺序

这是不兼容的 schema v2。先发布本仓库并确认 GitCode raw API 可访问，再发布只读取 v2 的 Content Workbench 新版本。旧版客户端不在本次兼容范围；用户已收藏的提示词和作品保存在本地，不依赖本仓库协议。

应用把目录和预览缓存写入 `cache/resource-market`，把用户明确安装的文件写入 `resources/fonts`、`resources/materials` 或 `resources/models`。这些目录不进入发布 ZIP，应用升级也不会清理它们。

### 专业创作预览图库

专业创作的 12 张生图赛道和 5 张卡片预览位于 `previews/expert-resources/`，由狐文配置的图片服务（gpt-image-2）生成。全部使用渐进式 JPEG，长边 1024 像素；本批总计 2,271,376 字节。

索引：[previews/expert-resources/manifest.json](previews/expert-resources/manifest.json)。索引包含稳定资源 ID、名称、图片路径、尺寸、字节数和 SHA-256，可按资源 ID 对应桌面端的效果预览。这是专业创作预览文件集，使用独立索引；安装配方由桌面端的专业创作目录管理。

### 许可

提示词案例源自 `freestylefly/awesome-gpt-image-2`，遵循 MIT 许可并保留来源字段。字体遵循各自 `licenses/fonts/` 中的许可证。Content Workbench 素材的归属见条目及 `NOTICE.md`；新增素材必须先确认再分发权。

大字体兼容：超过旧版 16 MiB 上限的字体单独放在可选 `fonts-extended` catalog，资源类型仍为 `font`。新版合并展示；旧版忽略该未知目录，继续读取 `fonts` 和其他资源。


### 分类仓库与三个平台镜像

提示词、风格、AI 服务配置在本仓库维护；字体在 `wendao-ai-font-market`，视觉素材在 `wendao-ai-material-market`，模板在 `wendao-ai-template-market` 维护。
每类均由 GitCode 主仓库原生 Push 镜像同步到 GitHub/Gitee 的 `wendaoai` 组织同名仓库。

统一索引的 `source` 是固定来源别名（`fonts`、`materials`），目录同时声明 `sha256` 和 `count`。客户端按分类读取，未变化目录复用缓存，并在镜像限流或内容不一致时切换来源。

本仓库原有字体和视觉素材路径暂留只读快照，避免新客户端发布前破坏现有入口；新资源只在独立仓库维护。运行 `npm run sync-metadata` 不会改写这些旧快照。

将四个资源主仓库克隆到同一个父目录后，先在资源仓库执行元数据同步和校验，推送并确认镜像一致；再在本仓库执行 `npm run sync-index`、`npm run validate`，提交统一索引。索引工具会自动递增市场补丁版本，资源 ID 不变。

### 离线资源包

支持离线包的狐文客户端可在资源中心选择“离线资源包”，按分类下载并安装，或先保存 ZIP，再通过“导入资源包”用于其他设备。原有单项浏览与安装继续可用；这些 ZIP 独立分发，不进入应用安装包。

清单位于 [`data/offline-packs.json`](data/offline-packs.json)，记录分类、独立分包、数量、版本、实际字节数、SHA-256 和已确认发布的下载来源。v1.1.0 共 9 个独立 ZIP，每包小于 90,000,000 字节：

| 分类 | 资源数 | 独立 ZIP |
| --- | ---: | --- |
| 提示词与配置 | 784 | 案例 1/2、案例 2/2、风格与公共配置 |
| 字体 | 29 | 基础字体 1/2、基础字体 2/2、扩展字体 |
| 视觉素材 | 18 | 视觉素材 |
| 模板 | 279 | 排版模板、图片模板 |

每个 ZIP 均可单独导入；不需要收齐文件、拼接或额外解压。各分包共享同一完整目录，仅安装本包负责的资源，继续导入其他分包不会丢失已导入资源。所有分包成功后才显示该分类已完整导入。资源 ID 不变；模板包含仅供预览的未适配条目，配置包不会覆盖个人服务配置。专业创作配方与其独立预览图库不属于提示词包。

全部 9 个 ZIP 已发布至各自 GitCode、Gitee 仓库的 `offline-v1.1.0` Release。Git Push 镜像只同步代码与清单，不能同步 Release 附件；其他平台只有在附件上传并核对元信息后才加入清单。1.1.0 发布时 GitHub 连接在 TLS 握手阶段中断，附件未确认；具体可用来源以离线清单为准。

原 `offline-v1.0.0` 四个大包及其地址继续保留，新版客户端仍可导入；分包需要支持离线包 schema v2 的新版客户端。未升级客户端仍可使用原有单项浏览和安装。

### 产品与资源授权范围

上方产品介绍中的闭源与品牌权利声明针对狐文应用及其原创产品资料。本仓库中的第三方字体、图片、提示词和模板遵循各自的授权；以资源条目、许可证与署名文件为准，产品介绍不会改变这些资源已有的许可证。
