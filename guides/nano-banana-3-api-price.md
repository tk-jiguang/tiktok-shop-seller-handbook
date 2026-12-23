# Nano Banana 3 API 多少钱？1K 到 8K 每张价格和批量成本（2026 年 12 月）

> Nano Banana 3 是谷歌的 Gemini 生图模型，极光 AI（vi.91jiguang.com ）上最高能出 8K。API 按张计费，按 2026 年 12 月 23 日的价格：开着压缩 1K 0.17、2K 0.2、4K 0.22、8K 0.3 积分；关掉压缩原图直出，1K 0.22、2K 0.3、4K 0.42、8K 0.8 积分。1 积分约 ¥1，Nano Banana 3 用 API、MCP 出图与网页同价，出图失败自动退积分。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-23；更新：2026-12-23
- 适合谁看：要批量出商品图、需要先算清每张成本的开发者和电商团队。
- 实时价格、规格和近 7 天成功率：[Nano Banana 3](https://vi.91jiguang.com/models/nano-banana-3)
- 网页版：https://www.91jiguang.com/guides/nano-banana-3-api-price

## 要点

- 4K 压缩和 1K 原图直出都是 0.22 积分，多数时候选 4K 压缩
- 极光 AI 在售的图片模型里，8K 只有 Nano Banana 3 有
- Nano Banana Pro 在 2026 年 12 月 22 日从谷歌 Flow 退役，谷歌的 Pro 接口还在

## 每张多少钱

价格由清晰度和「压缩」开关决定，和画面比例、参考图张数无关。压缩默认打开，出图更快、积分更少；原图直出适合印刷、大幅裁切。

数据时间：2026-12-23，Nano Banana 3 的价格取自公开接口 vi.91jiguang.com/api/v1/models，1 积分 = ¥1。最新价格看 vi.91jiguang.com/model-pricing。

| 清晰度 | 压缩（默认） | 原图直出 | 原图比压缩多 |
| --- | --- | --- | --- |
| 1K | 0.17 积分（约 ¥0.17） | 0.22 积分（约 ¥0.22） | 0.05 积分 |
| 2K | 0.2 积分（约 ¥0.2） | 0.3 积分（约 ¥0.3） | 0.1 积分 |
| 4K | 0.22 积分（约 ¥0.22） | 0.42 积分（约 ¥0.42） | 0.2 积分 |
| 8K | 0.3 积分（约 ¥0.3） | 0.8 积分（约 ¥0.8） | 0.5 积分 |

## 出 1000 张要多少钱

批量做商品图时，清晰度每升一档，压缩模式只多几分钱，原图直出差得就多了。下表按 Nano Banana 3 出 1000 张算，旗舰档一列是含赠送积分后的约 ¥0.91/积分。

| 做法 | 总积分 | 体验档 | 旗舰档 |
| --- | --- | --- | --- |
| 1K 压缩，试构图 | 170 积分 | 约 ¥170 | 约 ¥155 |
| 2K 压缩，商品主图和详情图 | 200 积分 | 约 ¥200 | 约 ¥182 |
| 4K 压缩，海报和大图 | 220 积分 | 约 ¥220 | 约 ¥200 |
| 4K 原图直出，印刷 | 420 积分 | 约 ¥420 | 约 ¥382 |

- 先用 1K 压缩定下构图和提示词，再用同一段提示词出 4K，返工的钱花得少
- 图片任务同一账号默认能同时出 50 张，多提交的会自动排队，不用自己控制节奏

## Nano Banana 3 的 API 模型 ID 和请求参数

Nano Banana 3 只有一个模型 ID。示例把一张香薰蜡烛的照片换到新场景里，出 4K 压缩图，扣 0.22 积分；不传 images 就是只用提示词生成。

怎么拿 Key、查结果、接进 Agent，见开放接口和 MCP 接入教程。

| 类型 | API 模型 ID |
| --- | --- |
| Nano Banana 3 | nano-banana-3 |

POST /api/v1/generations：用 Nano Banana 3 出一张 4K 场景图

```json
{
  "model": "nano-banana-3",
  "input": {"prompt": "把图1的香薰蜡烛放到木质床头柜上，旁边有一本翻开的书，傍晚暖光，商品的形状、颜色、文字保持不变", "images": ["https://example.com/product.jpg"]},
  "parameters": {"resolution": "4K", "aspect_ratio": "1:1", "compress": true}
}
```

- resolution 填 1K、2K、4K 或 8K，不传时按 1K
- compress 不传就是 true；要原图直出传 false，按上面的价格表多扣积分
- aspect_ratio 有 1:1、16:9、9:16、4:3、3:4、3:2、2:3、21:9 八种，选哪种价格都一样
- input.images 最多 8 张参考图，每张不超过 10MB，用「图1」「图2」在提示词里点名；带不带参考图同价
- 让 Agent 做：「用 Nano Banana 3 把这张商品图换成床头柜场景，出 4K」

## 和其他图片模型比价格

下面都是极光 AI 在售图片模型的单张价格，斜杠前是压缩，斜杠后是原图直出。量大、对画质要求一般的图可以先用 GPT-Image 试，要 8K 就用 Nano Banana 3。

| 模型 | 1K | 2K | 4K | 8K |
| --- | --- | --- | --- | --- |
| Nano Banana 3 | 0.17 / 0.22 积分 | 0.2 / 0.3 积分 | 0.22 / 0.42 积分 | 0.3 / 0.8 积分 |
| Nano Banana 2.1 | 0.07 / 0.12 积分 | 0.09 / 0.19 积分 | 0.12 / 0.32 积分 | — |
| GPT-Image-2.6 | 0.03 / 0.08 积分 | 0.03 / 0.13 积分 | 0.06 / 0.26 积分 | — |
| Seedream 5.5 | — | 0.12 / 0.22 积分 | — | — |
| Muse Image 2.0 | — | 0.13 / 0.23 积分 | — | — |

## Nano Banana Pro 从 Flow 退役后用什么

谷歌 Flow 帮助中心的模型说明页（2026 年 12 月 23 日查看）写明：Nano Banana Pro 于 2026 年 12 月 22 日从 Flow 退役，退役前在 Flow 里只对 Google AI Ultra 订阅用户开放。官方对它的定位是做复杂设计、细节要准、需要专业级控制的图。

退役的只是 Flow 里的入口。谷歌的 Gemini API 文档 2026 年 12 月 23 日仍把 Nano Banana Pro（gemini-3-pro-image）列为稳定版，下线日期一栏写的是还没有公布，直接调谷歌接口的程序不受这次影响。

Flow 的说明页没有写由哪个模型接替 Pro。页面上列出的其他图片模型有三个：Nano Banana 3、Nano Banana 2.1 和 Nano Banana 2 Lite，其中 Nano Banana 3 被称为新一代模型，在 Flow 里原生出 1K、2K，最多带 14 张参考图。

极光 AI 在售的同系列模型是 Nano Banana 3 和 Nano Banana 2.1，规格和 Flow 里不完全一样，见下表。原来交给 Pro 的细节图、复杂排版，可以先用 Nano Banana 3 试；量大的日常图用 Nano Banana 2.1 更省。

| 极光 AI 上的模型 | 清晰度 | 参考图 | 1K 压缩 | 4K 压缩 |
| --- | --- | --- | --- | --- |
| Nano Banana 3 | 1K / 2K / 4K / 8K | 最多 8 张 | 0.17 积分 | 0.22 积分 |
| Nano Banana 2.1 | 1K / 2K / 4K | 最多 8 张 | 0.07 积分 | 0.12 积分 |

## 常见问题

### Nano Banana 3 API 一张图多少钱？

按 2026 年 12 月 23 日的价格，开着压缩 1K 0.17、2K 0.2、4K 0.22、8K 0.3 积分，原图直出 1K 0.22、2K 0.3、4K 0.42、8K 0.8 积分，1 积分约 ¥1。

### Nano Banana 3 传参考图会多收钱吗？

不会。价格只看清晰度和压缩开关，传 1 张和传 8 张参考图一样。

### Nano Banana 3 和 2.1 差多少钱？

开着压缩，1K 差 0.1 积分，2K 差 0.11 积分，4K 差 0.1 积分。8K 只有 Nano Banana 3 有。

### Flow 里用不了 Nano Banana Pro 了，换哪个？

Nano Banana Pro 在 2026 年 12 月 22 日从谷歌 Flow 退役，官方没有指定接替的模型，谷歌的 API 里还能用。在极光 AI 上，细节要求高的图用 Nano Banana 3（最高 8K），量大的日常图用 Nano Banana 2.1。

### 有实际出图案例吗？

有，见「Nano Banana 3 国内怎么用」那篇指南，有 8K 商品图、换场景、改海报价格和抠图的例子。

## 官方出处

以下是本文引用的官方页面，日期是核对时页面显示的更新时间。型号上下线和规格以原文最新版本为准。

- [Learn about Google Flow models & supported features](https://support.google.com/flow/answer/16352836?hl=en)（Google Flow 帮助中心，2026-12-23 查看）
- [Gemini deprecations](https://ai.google.dev/gemini-api/docs/deprecations?hl=en)（谷歌 Gemini API 开发者文档，2026-12-23 查看）

## 相关指南

- [Nano Banana 3 国内怎么用？8K 商品图多少钱、能做什么](./nano-banana-3-guide.md)
- [GPT-Image API 多少钱？GPT-Image-2.6、2.5 国内怎么用（2026 年 12 月）](./gpt-image-api-price.md)
- [Muse API 多少钱？Meta Muse Video 2 和 Muse Image 2 怎么收费（2026 年 12 月）](./muse-api-price.md)
- [Claude Code、Cursor、Codex 能生成图片和视频吗？极光 AI 接入教程](./claude-code-codex-ecommerce-ai.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/nano-banana-3-api-price

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
