# Muse API 多少钱？Meta Muse Video 2 和 Muse Image 2 怎么收费（2026 年 12 月）

> 按 2026 年 12 月 23 日的价格，Muse 2.0 视频 10 秒以内 1 积分（约 ¥1），15 秒 1.65 积分，30 秒 3.3 积分；Muse Image 2.0 图片开着压缩每张 0.13 积分，原图直出 0.23 积分。这两个就是 Meta 的 Muse Video 2 和 Muse Image 2，在极光 AI（vi.91jiguang.com ）的网页、API、MCP 里同价，生成失败自动退积分。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-23；更新：2026-12-23
- 适合谁看：要批量做口播、街头采访、测评类带货短视频和封面海报的卖家，以及要用 API、MCP 调用 Muse 的开发者。
- 实时价格、规格和近 7 天成功率：[Muse 2.0](https://vi.91jiguang.com/models/muse-video-2)、[Muse Image 2.0](https://vi.91jiguang.com/models/muse-image-2)
- 网页版：https://www.91jiguang.com/guides/muse-api-price

## 要点

- Muse 2.0 视频 5–10 秒同一个价，直接做满 10 秒
- 视频自带台词和环境音，不用另外配音
- Muse Image 2.0 出 2K 图，压缩 0.13 积分一张

## 两个 Muse 分别做什么

名字像，用途不一样：一个出视频，一个出图片，模型 ID 和价格都是分开的。

Meta 在 2026 年 12 月 16 日的新闻稿里把这两个模型叫作 Muse Video 2 和 Muse Image 2，写的是 Muse Video 2 单个片段最长 30 秒，声音和画面同步生成。别处说的 Meta Muse Video 2，在极光 AI 里选 Muse 2.0 就是；Muse Image 2 对应 Muse Image 2.0。

| 项目 | Muse 2.0（视频） | Muse Image 2.0（图片） |
| --- | --- | --- |
| Meta 官方叫法 | Muse Video 2 | Muse Image 2 |
| 输出 | 5–30 秒，每一秒都能选 | 每次 1 张 |
| 清晰度 | 720P | 2K |
| 画面比例 | 16:9、9:16、1:1、4:3、3:4 | 1:1、4:3、3:4、16:9、9:16、3:2、2:3、5:4、4:5、21:9 |
| 参考素材 | 图片 20 张、视频 5 段（合计 30 秒内）、音频 5 段 | 图片 10 张 |
| 适合做 | 口播、街头采访、真实测评 | 封面、海报这类带排版的图 |

## Muse 2.0 视频多少钱（折合每秒）

5 到 10 秒都是 1 积分，11 秒起逐秒增加。做 5 秒和做 10 秒花的一样，短镜头也可以先做满 10 秒再剪。

数据时间：2026-12-23，Muse 2.0 和 Muse Image 2.0 的价格取自公开接口 vi.91jiguang.com/api/v1/models，1 积分 = ¥1。最新价格看 vi.91jiguang.com/model-pricing。

| 时长 | Muse 2.0 720P |
| --- | --- |
| 5 秒 | 1 积分（约 ¥0.2/秒） |
| 10 秒 | 1 积分（约 ¥0.1/秒） |
| 12 秒 | 1.35 积分（约 ¥0.11/秒） |
| 15 秒 | 1.65 积分（约 ¥0.11/秒） |
| 20 秒 | 2.2 积分（约 ¥0.11/秒） |
| 25 秒 | 2.75 积分（约 ¥0.11/秒） |
| 30 秒 | 3.3 积分（约 ¥0.11/秒） |

## Muse 的 API 模型 ID 和请求参数

视频和图片是两个模型 ID。示例用 Muse 2.0 照一张迷你风扇的照片做 10 秒会说话的竖屏视频，扣 1 积分；台词直接写进提示词的引号里。

怎么拿 Key、查结果、接进 Agent，见开放接口和 MCP 接入教程。

| 类型 | API 模型 ID |
| --- | --- |
| Muse 2.0（视频） | muse |
| Muse Image 2.0（图片） | muse-image-2.0 |

POST /api/v1/generations：用 Muse 2.0 做一条 10 秒口播视频

```json
{
  "model": "muse",
  "input": {"prompt": "傍晚步行街，路人女生从包里拿出图1的迷你风扇举到镜头前，笑着用中文说：“这个夏天全靠它。”手持拍摄，只有人声和环境音", "images": ["https://example.com/product.jpg"]},
  "parameters": {"mode": "reference", "duration": 10, "aspect_ratio": "9:16", "resolution": "720p"}
}
```

- Muse 2.0 的 mode 只有两个值：带参考素材用 reference，只写提示词用 text-to-video，不传时按 reference
- Muse 2.0 的 duration 填 5 到 30 的整数，不传时按 10 秒；resolution 只有 720p；aspect_ratio 不传时按 16:9，做竖屏要写 9:16
- Muse 2.0 的 input.images 最多 20 张，每张不超过 10MB；input.videos 最多 5 段、合计不超过 30 秒，并在 input.video_durations 里按顺序写每段的秒数；input.audios 最多 5 段，填上传后的素材 ID，能指定人物说话的声音
- Muse Image 2.0 的 resolution 只有 2K；compress 不传就是 true，传 false 是原图直出，每张 0.23 积分；参考图最多 10 张
- 让 Agent 做：「用 Muse 2.0 照这张商品图做一条 10 秒口播视频，台词用英文」

## Muse Image 2.0 图片多少钱

只有 2K 一档，价格看「压缩」开关。压缩默认打开：每张 0.13 积分（约 ¥0.13）；关掉压缩原图直出，每张 0.23 积分（约 ¥0.23）。

- 封面、海报这类要排版的图，把文字原样写进提示词的引号里
- 要 1K 小图或 4K、8K 大图，换 GPT-Image 或 Nano Banana 3，Muse Image 2.0 只出 2K

## 批量做要多少钱

下面把 Muse 2.0 的三种时长和 Muse Image 2.0 的封面各按 100 份算一遍，旗舰档一列按约 ¥0.91/积分折算。

| 做法 | 总积分 | 体验档 | 旗舰档 |
| --- | --- | --- | --- |
| 100 条 10 秒口播 | 100 积分 | 约 ¥100 | 约 ¥91 |
| 100 条 15 秒测评 | 165 积分 | 约 ¥165 | 约 ¥150 |
| 100 条 30 秒街头采访 | 330 积分 | 约 ¥330 | 约 ¥300 |
| 100 张 2K 封面（压缩） | 13 积分 | 约 ¥13 | 约 ¥12 |

## 常见问题

### Muse API 多少钱？

和网页同价。按 2026 年 12 月 23 日的价格，Muse 2.0 视频 5–10 秒 1 积分、15 秒 1.65 积分、30 秒 3.3 积分；Muse Image 2.0 图片压缩 0.13 积分、原图 0.23 积分。1 积分约 ¥1，生成失败自动退积分。

### Muse 2.0 和 Meta 的 Muse Video 2 是同一个吗？

是。Muse Video 2 是 Meta 2026 年 12 月 16 日发布时用的名字，极光 AI 的模型列表里写作 Muse 2.0，接口里的模型 ID 是 muse。

### Muse 2.0 生成的视频有声音吗？

有。人物会说提示词里写的台词，还有环境音，不另外收费。

### Muse Image 2.0 能出 4K 吗？

不能，只有 2K。要 4K 可以用 GPT-Image-2.6 或 Nano Banana 3，要 8K 用 Nano Banana 3。

### Muse 2.0 的提示词怎么写？

按时间段写画面、动作和台词效果更好，具体例子见「Muse 2.0 视频模型国内怎么用」那篇指南。

## 官方出处

以下是本文引用的官方页面，日期是核对时页面显示的更新时间。型号上下线和规格以原文最新版本为准。

- [Tell Your Story With New Muse Image and Video Features](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)（Meta Newsroom，2026-12-23 查看，2026-12-16）

## 相关指南

- [Muse 2.0（Meta Muse Video 2）国内怎么用？10 秒带台词的视频 1 积分](./muse-video-model-guide.md)
- [Sora API 停用后用什么？替代模型和参数对照（2026 年 12 月）](./sora-api-shutdown-alternatives.md)
- [Grok 视频 API 多少钱？Grok 1.5 Pro 和标准版国内怎么用（2026 年 12 月）](./grok-video-api-price.md)
- [GPT-Image API 多少钱？GPT-Image-2.6、2.5 国内怎么用（2026 年 12 月）](./gpt-image-api-price.md)
- [Claude Code、Cursor、Codex 能生成图片和视频吗？极光 AI 接入教程](./claude-code-codex-ecommerce-ai.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/muse-api-price

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
