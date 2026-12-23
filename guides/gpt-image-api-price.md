# GPT-Image API 多少钱？GPT-Image-2.6、2.5 国内怎么用（2026 年 12 月）

> 按 2026 年 12 月 23 日的价格，极光 AI（vi.91jiguang.com ）上的 GPT-Image 开着压缩，1K、2K 每张 0.03 积分（约 ¥0.03），4K 0.06 积分；原图直出 1K 0.08、2K 0.13、4K 0.26 积分；GIF 动图每次 0.03 积分。GPT-Image 是 OpenAI 的图片模型，2.6、2.5 和 2 都有，接口价与网页同价，出图失败自动退积分。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-20；更新：2026-12-23
- 适合谁看：要批量做商品主图、海报、详情页动图的卖家，以及要在 Agent 或程序里调用 GPT-Image 出图的开发者。
- 实时价格、规格和近 7 天成功率：[GPT-Image-2.6](https://vi.91jiguang.com/models/gpt-image-2-6)、[GPT-Image-2.5](https://vi.91jiguang.com/models/gpt-image-2-5)、[GPT-Image-2](https://vi.91jiguang.com/models/gpt-image-2)
- 网页版：https://www.91jiguang.com/guides/gpt-image-api-price

## 要点

- 四个静态图模型同价：压缩 1K、2K 0.03 积分，原图 4K 0.26 积分
- 改图和文字选 2.6，细节纹理选 2.5-sunburst，批量试创意选 2.5-flare
- GPT-Image-2 一次请求最多出 50 张，积分按张数乘

## 五个模型有什么区别

在极光 AI 的「AI 图片工作台」或「AI智能体」里点模型按钮，搜「GPT-Image」就能看到。五个模型都能传参考图，最多 10 张。

| 模型 | 特点 | 清晰度 | 画面比例 |
| --- | --- | --- | --- |
| GPT-Image-2.6 | OpenAI 新旗舰，改图精准，文字清晰 | 1K / 2K / 4K | 1:1、4:3、3:4、16:9、9:16、3:2、2:3、21:9 |
| GPT-Image-2.6 GIF动图 | 一句话生成循环动图 | 1K | 1:1、16:9、9:16、4:3、3:4 |
| GPT-Image-2.5-sunburst | 高画质版，细节纹理表现强 | 1K / 2K / 4K | 1:1、4:3、3:4、16:9、9:16、3:2、2:3、21:9 |
| GPT-Image-2.5-flare 快速 | 轻快版，适合批量出图、试创意 | 1K / 2K / 4K | 1:1、4:3、3:4、16:9、9:16、3:2、2:3、21:9 |
| GPT-Image-2 | 出图快，指令理解好；按张计费，一次能出多张 | 1K / 2K / 4K | 1:1、3:2、2:3、4:3、3:4、16:9、9:16、21:9 |

## 多少钱

GPT-Image-2.6、2.5-sunburst、2.5-flare 和 GPT-Image-2 四个静态图模型价格一样，默认开着「压缩」，出图更快、积分更少；要原图拿去印刷或放大看细节，就关掉压缩。GIF 动图只有 1K，每次 0.03 积分。GPT-Image-2 按张计费，一次出几张就乘以几。

按这个价，开着压缩出 100 张 1K 图是 3 积分（约 ¥3）。

数据时间：2026-12-23，GPT-Image 各型号的价格取自公开接口 vi.91jiguang.com/api/v1/models，1 积分 = ¥1。最新价格看 vi.91jiguang.com/model-pricing。

| 清晰度 | 压缩（默认） | 原图直出 |
| --- | --- | --- |
| 1K | 0.03 积分（约 ¥0.03） | 0.08 积分（约 ¥0.08） |
| 2K | 0.03 积分（约 ¥0.03） | 0.13 积分（约 ¥0.13） |
| 4K | 0.06 积分（约 ¥0.06） | 0.26 积分（约 ¥0.26） |

## GPT-Image 的 API 模型 ID 和请求参数

5 个型号各一个模型 ID。示例用 GPT-Image-2.6 出一张 2K、1:1 的 T 恤主图，开着压缩扣 0.03 积分。

怎么拿 Key、查结果、接进 Agent，见开放接口和 MCP 接入教程。

| 类型 | API 模型 ID |
| --- | --- |
| GPT-Image-2.6 | gpt-image-2.6 |
| GPT-Image-2.6 GIF动图 | gpt-image-2.6-gif |
| GPT-Image-2.5-sunburst | gpt-image-2.5-sunburst |
| GPT-Image-2.5-flare 快速 | gpt-image-2.5-flare-fast |
| GPT-Image-2 | unified-gpt-image-2 |

POST /api/v1/generations：用 GPT-Image-2.6 出一张 2K 主图

```json
{
  "model": "gpt-image-2.6",
  "input": {"prompt": "白色纯棉圆领 T 恤商品主图，正面平铺，纯白背景，柔和棚拍光，面料纹理清晰，1:1 构图"},
  "parameters": {"resolution": "2K", "aspect_ratio": "1:1", "compress": true}
}
```

- resolution 填 1K、2K 或 4K；GPT-Image-2 不传时按 2K，另外三个静态图型号不传时按 1K
- compress 是压缩开关，不传就是 true；传 false 是原图直出，按价格表多扣积分
- GPT-Image-2.6 GIF动图 固定 1K，只用传 aspect_ratio，有 1:1、16:9、9:16、4:3、3:4
- GPT-Image-2 多两个参数：output_count 是一次出几张（1 到 50，积分按张数乘），quality 填 auto、high、medium 或 low，四档同价
- input.images 放参考图，5 个型号都是最多 10 张
- 让 Agent 做：「用 GPT-Image-2.6 给这件 T 恤出一张 2K 白底主图」

## 能做哪些商品图

下面是电商卖家常用的几种做法。先用 1K 压缩试出满意的构图，再用同一段提示词出 4K 原图，积分花得最少。

- 商品主图、场景图：上传商品图，写清背景、光线和构图，例如「纯白背景，柔和棚拍光，1:1 构图」
- 带文字的海报：把要出现的文字原样写进引号，优先用模型说明写着「文字清晰」的 GPT-Image-2.6
- 改图：上传原图，说清改哪里，再加一句「其余画面完全不变」
- 详情页动图：用 GPT-Image-2.6 GIF动图，一句话出循环 GIF
- 多张参考图：用「图1」「图2」说明每张是什么、要怎么用

## 常见问题

### GPT-Image API 多少钱？

和网页同价。按 2026 年 12 月 23 日的价格，开着压缩 1K、2K 每次 0.03 积分、4K 0.06 积分；原图直出 1K 0.08、2K 0.13、4K 0.26 积分。1 积分约 ¥1，生成失败自动退积分。

### GPT-Image-2.6 和 2.5 怎么选？

要改图准、图上文字清楚，用 GPT-Image-2.6；要细节纹理，用 2.5-sunburst；批量出图、试创意，用 2.5-flare 快速。四个静态图模型价格一样。

### GPT-Image 国内能直接用吗？

能。5 个型号在极光 AI 的「AI 图片工作台」和「AI智能体」里搜「GPT-Image」都能选，不需要自己准备海外账号。

### 能直接生成 GIF 动图吗？

能。选 GPT-Image-2.6 GIF动图，1K，每次 0.03 积分，比例有 1:1、16:9、9:16、4:3、3:4。

## 相关指南

- [Nano Banana 3 国内怎么用？8K 商品图多少钱、能做什么](./nano-banana-3-guide.md)
- [AI生成商品图怎么做？从参考图、提示词到电商场景图的实操指南](./ai-product-image-generator.md)
- [Claude Code、Cursor、Codex 能生成图片和视频吗？极光 AI 接入教程](./claude-code-codex-ecommerce-ai.md)
- [TikTok 带货视频和商品图用什么 AI 做？极光 AI 功能和价格](./jiguang-ai-creation-platform.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/gpt-image-api-price

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
