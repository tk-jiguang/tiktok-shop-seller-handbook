# Veo 3.1 Fast 下线后用什么？Omni 1.2 和 Veo 3.1 Lite 怎么选

> 谷歌 Flow 公告 Veo 3.1 Fast 在 2026 年 12 月 5 日停用，现在只列 Omni Flash 1.2 和 Veo 3.1 Lite。带货视频优先换 Gemini Omni 1.2：在极光 AI 上能做 4–15 秒、720P，最多带 7 张参考图，10 秒 1 积分（约 ¥1）。只要 8 秒的首帧或首尾帧镜头，也可以用 Veo 3.1 Lite，0.9 积分。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-23；更新：2026-12-23
- 适合谁看：一直用 Veo 3.1 Fast 做带货镜头、现在要换模型的卖家和剪辑，以及程序里还写着 Veo 3.1 预览版型号的开发者。
- 实时价格、规格和近 7 天成功率：[Gemini Omni 1.2](https://vi.91jiguang.com/models/gemini-omni-1-2)、[Veo 3.1](https://vi.91jiguang.com/models/veo-3-1)
- 网页版：https://www.91jiguang.com/guides/veo-3-1-fast-retired-omni-1-2-or-veo-3-1-lite

## 要点

- 超过 8 秒、要带商品图和模特图、要照着一段视频拍，都用 Gemini Omni 1.2
- 8 秒单镜头两个模型都是 0.9 积分，可以用同一段提示词各出一条再挑
- Omni 1.2 的有水印版和无水印版标价相同，测脚本用前者，发布投放用后者

## Veo 3.1 Fast 现在还能用吗？

看你原来从哪里用。Flow 和 Gemini API 是两件事，停的日期不一样，谷歌云的企业平台上还有正式版。

| 入口 | Veo 3.1 Fast 的状态 | 谷歌给的替代 |
| --- | --- | --- |
| 谷歌 Flow | 公告 2026 年 12 月 5 日停用，同一天停的还有 Veo 3.1 Quality 和 Omni Flash 1.1 | Omni Flash 1.2 或 Veo 3.1 Lite |
| Gemini API | Fast、Lite 和标准版的预览型号都在 2026 年 10 月 22 日关闭 | gemini-omni-1.2-flash |
| 谷歌云企业平台 | veo-3.1-fast-generate-001 仍在列，退役日期写的是 2027 年 5 月 4 日或之后 | 还在服务期内，页面没有要求更换 |

- Flow 里给视频续拍的 Veo Extend 更早，11 月 5 日就停了，续拍改由 Omni Flash 1.2 做
- 程序里还写着 veo-3.1-fast-generate-preview 的，要改型号才能继续跑
- 极光 AI 上在售的是 Gemini Omni 1.2（有水印、无水印两个版本）和 Veo 3.1 Lite，没有 Veo 3.1 Fast 和 Quality

## Gemini Omni 1.2 和 Veo 3.1 Lite 哪个好？

清晰度和画面比例一样，差别在时长和能带的素材。下面是极光 AI 上的规格，和 Flow 里的不完全一样，下单按这张表来。

| 项目 | Gemini Omni 1.2 | Veo 3.1 Lite |
| --- | --- | --- |
| 时长 | 4 / 6 / 8 / 10 / 12 / 15 秒 | 固定 8 秒 |
| 清晰度 | 720P | 720P |
| 画面比例 | 16:9、9:16 | 16:9、9:16 |
| 只写提示词 | 可以 | 可以 |
| 首帧、首尾帧 | 可以，这两种方式最长 10 秒 | 可以 |
| 参考图（商品、模特、场景） | 最多 7 张 | 不支持 |
| 参考视频 | 1 段 MP4，成片最长 10 秒 | 不支持 |

- 手里有商品图、模特图、场景图，想让它们出现在同一条片子里：选 Omni 1.2 的参考图方式
- 想照着一段视频的动作和节奏拍：选 Omni 1.2，带参考视频时参考图最多 5 张，成片不能比参考视频长
- 只有一张做好的首帧图，要它动 8 秒：两个都行，各出一条对比最快

## 两个模型分别多少钱？

做 8 秒时两个模型标价一样。Omni 1.2 每多 2 秒只加 0.1 积分，时长越长折合每秒越便宜。

数据时间：2026-12-23（北京时间），取自极光 AI 公开接口，按标价算，没有计入限时折扣，1 积分约 ¥1。实时价格看 vi.91jiguang.com/model-pricing。

| 时长 | Gemini Omni 1.2 | 折合每秒 | Veo 3.1 Lite |
| --- | --- | --- | --- |
| 4 秒 | 0.7 积分 | ¥0.18 | 不支持 |
| 6 秒 | 0.8 积分 | ¥0.13 | 不支持 |
| 8 秒 | 0.9 积分 | ¥0.11 | 0.9 积分 |
| 10 秒 | 1 积分 | ¥0.10 | 不支持 |
| 12 秒 | 1.1 积分 | ¥0.09 | 不支持 |
| 15 秒 | 1.25 积分 | ¥0.08 | 不支持 |

## Omni 1.2 的有水印版和无水印版怎么选？

两个版本标价相同，时长、比例和参考图数量也相同。其中一个版本有限时折扣时，实际扣的积分会不一样，以价格页和生成前显示的为准。有水印版出片更快，适合一次铺很多条脚本看效果；定下来的那一条再用无水印版出，画面上没有可见水印，可以直接剪辑发布。

| 项目 | 有水印版 | 无水印版 |
| --- | --- | --- |
| 近 7 天成功率 | 99%（3,453 单） | 97.8%（5,121 单） |
| 出片时间中位数 | 约 78 秒 | 约 2 分钟 |
| 参考视频最长 | 60 秒 | 10 秒 |
| API 模型 ID | gemini-omni-1.2 | gemini-omni-1.2-2 |

- 成功率和出片时间是 2026 年 12 月 23 日 19:44（北京时间）的快照，按近 7 天全部订单统计，不含内容审核未通过、素材或参数不合要求、用户自己撤回的单
- 谷歌文档写明，Omni 生成的视频都带 SynthID 隐形标记，肉眼看不到，程序能检测出来；发到 TikTok 时照平台要求标注 AI 生成内容就好

## 原来用 Veo 3.1 Fast 的活，现在怎么换？

Veo 3.1 Fast 一条 8 秒，很多脚本是按 8 秒一个镜头拆的。换到 Omni 1.2 以后，可以把两个短镜头合进一条，少剪一刀。

| 原来的做法 | 换成 | 怎么改 |
| --- | --- | --- |
| 8 秒首帧镜头 | Veo 3.1 Lite 或 Omni 1.2 | 提示词和首帧图不用动，选首帧方式 |
| 开箱前后、使用前后的首尾帧 | Veo 3.1 Lite 或 Omni 1.2 | 两张图按开头、结尾的顺序传 |
| 两条 8 秒拼成一条 | Omni 1.2 做 15 秒 | 用文生视频或参考图方式（首帧方式最长 10 秒），提示词里写清「0–7 秒」「7–15 秒」各拍什么 |
| 多张商品图保持一致 | Omni 1.2 参考图方式 | 用「图1」「图2」在提示词里点名 |
| 一条超过 15 秒 | Muse 2.0 或 Seedance 2.6 | 两个都能做到 30 秒 |

## 在极光 AI 上怎么开始？

网页上选模型就能用，生成前会显示这一单扣多少积分，生成失败自动退回。

1. 打开 vi.91jiguang.com/video-studio，点模型按钮，搜「Omni」或「Veo」
2. 选生成方式：文生视频、首帧、首尾帧，Omni 1.2 还能选参考图
3. 上传素材，选时长和比例，TikTok 选 9:16
4. 先出一条看效果，满意了再改数量批量出

- 用 API 或 MCP 调用时，Omni 1.2 填上面表里的模型 ID，Veo 3.1 Lite 填 unified-veo-3.1-lite，价格和网页一样
- 参数 mode 对应生成方式：text-to-video、first-frame、first-last-frame，参考图方式是 reference，只有 Omni 1.2 有

## 常见问题

### Flow 里的 Omni 和 Veo 哪个好？

Flow 里两个模型都能带参考图。要超过 8 秒、要改已有视频，或者要续拍（需要订阅 Google AI），用 Omni Flash 1.2。4、6、8 秒的镜头用 Veo 3.1 Lite 就够，帮助页把它定位成低成本的 720P 基础款，带参考图时只能做 8 秒。极光 AI 上的规格不一样，看上面的对比表。

### Gemini Omni 1.2 怎么收费？

在极光 AI 上按条扣积分，4 秒 0.7、8 秒 0.9、10 秒 1、15 秒 1.25 积分，1 积分约 ¥1（2026 年 12 月 23 日价格）。有水印版和无水印版标价相同，限时折扣看模型价格页。

### Gemini Omni 1.2 Flash 和 Gemini Omni 1.2 是同一个吗？

是。谷歌的接口型号叫 gemini-omni-1.2-flash，Flow 里写作 Omni Flash 1.2，极光 AI 上显示为 Gemini Omni 1.2。

### Veo 3.1 Quality 停了，要高清晰度怎么办？

Omni 1.2 和 Veo 3.1 Lite 在极光 AI 上都是 720P。要 1080P 成片，可以选 Seedance 2.5、可灵 4.5 或 HappyWan。

### Omni 1.2 生成的视频有声音吗？

有，画面和声音一起生成。人物台词写进提示词的引号里，不想要背景音乐也直接写明。

## 官方出处

以下是本文引用的官方页面，日期是核对时页面显示的更新时间。型号上下线和规格以原文最新版本为准。

- [Learn about Google Flow models & supported features](https://support.google.com/flow/answer/16352836?hl=en)（谷歌 Flow 帮助中心，现在的模型列表）
- [Learn about Google Flow models & supported features（2026-11-21 存档）](https://web.archive.org/web/20261121103744/https://support.google.com/flow/answer/16352836?hl=en)（同一页的存档，写有 12 月 5 日的停用公告）
- [Video generation in the Gemini API](https://ai.google.dev/gemini-api/docs/video)（谷歌 Gemini API 文档，Veo 3.1 预览版的关闭说明）
- [Gemini deprecations](https://ai.google.dev/gemini-api/docs/deprecations)（谷歌 Gemini API 弃用列表和官方建议的替代型号）
- [Generate and edit videos with Gemini Omni Flash](https://ai.google.dev/gemini-api/docs/omni)（谷歌 Gemini API 文档，SynthID 隐形标记的说明）
- [Veo 3.1](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate)（谷歌云 Gemini Enterprise Agent Platform 模型页）

## 相关指南

- [Veo 3.1 国内怎么用？Veo 3.1 Lite API 多少钱（2026 年 12 月）](./veo-3-1-api-price.md)
- [Muse 2.0（Meta Muse Video 2）国内怎么用？10 秒带台词的视频 1 积分](./muse-video-model-guide.md)
- [Seedance 2.6 API 多少钱？标准版、Flash 按秒和按次怎么选（2026 年 12 月）](./seedance-2-6-api-price.md)
- [TikTok带货短视频制作：用 AI 完成商品素材到视频的实操流程](./ai-tiktok-short-video-generator.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/veo-3-1-fast-retired-omni-1-2-or-veo-3-1-lite

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
