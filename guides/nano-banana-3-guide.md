# Nano Banana 3 国内怎么用？8K 商品图多少钱、能做什么

> Nano Banana 3 是谷歌 2026 年 12 月发布的 Gemini 生图模型，最高出 8K。极光 AI（vi.91jiguang.com ）12 月 9 日上线，国内登录网页就能用，在 AI 图片工作台选「Nano Banana 3」即可。按张计费，1K 压缩 0.17 积分（约 ¥0.17），8K 原图直出 0.8 积分（约 ¥0.8），生成失败自动退积分。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-11；更新：2026-12-23
- 适合谁看：要做商品主图、详情页大图、海报改价和抠图的 TikTok Shop 与跨境电商卖家。
- 实时价格、规格和近 7 天成功率：[Nano Banana 3](https://vi.91jiguang.com/models/nano-banana-3)
- 网页版：https://www.91jiguang.com/guides/nano-banana-3-guide

## 要点

- 在极光 AI 图片工作台搜「Nano Banana 3」就能选，一般半分钟左右出一张
- 1K 到 8K 四档清晰度，默认压缩更快更省，原图直出适合印刷和放大
- 换场景、只改海报价格、抠透明底都能一句话完成

## 在哪里用

登录极光 AI，进「AI图片工作台」，点输入框下方的模型按钮，搜「Nano Banana 3」就能选中。选中后输入栏里会显示这次要花多少积分，一般半分钟左右出一张。

选好以后，上传商品图或者直接写提示词，再选清晰度和比例，点发送就开始生成。图片工作台的「拆图层」也固定用 Nano Banana 3；开放接口和 MCP 里的模型 ID 是 nano-banana-3。

![选好 Nano Banana 3 的输入栏](https://www.91jiguang.com/guides/nano-banana-3-guide/picker.webp)

## 多少钱

按张计费。默认开着「压缩」，出图更快、积分更少；需要原图拿去印刷或放大看细节，就关掉压缩，选原图直出。

批量出 1000 张的总价、和其他图片模型的价格对比、接口示例，见 Nano Banana 3 API 价格。

按「体验档」¥30 = 30 积分算，1 积分就是 1 元。下表是 2026 年 12 月 23 日的价格，最新以 vi.91jiguang.com/model-pricing 为准。

| 清晰度 | 压缩（默认） | 原图直出 |
| --- | --- | --- |
| 1K | 0.17 积分（约 ¥0.17） | 0.22 积分（约 ¥0.22） |
| 2K | 0.2 积分（约 ¥0.2） | 0.3 积分（约 ¥0.3） |
| 4K | 0.22 积分（约 ¥0.22） | 0.42 积分（约 ¥0.42） |
| 8K | 0.3 积分（约 ¥0.3） | 0.8 积分（约 ¥0.8） |

- 比例 1:1、16:9、9:16、4:3、3:4、3:2、2:3、21:9，共 8 种
- 参考图最多 8 张，PNG、JPG、WebP 都行，每张不超过 10MB
- 提示词最长 1 万字

## 直接出一张 8K 商品图

不传参考图，只写一句英文提示词「A glass perfume bottle on a marble pedestal, soft window light, luxury」，选 1:1、8K、原图直出，出来的图是 8192×8192 像素。玻璃瓶的反光、大理石纹路和窗光放大看都很清楚，适合做详情页大图或者需要裁切的海报底图。

![Nano Banana 3 生成的 8K 香水图](https://www.91jiguang.com/guides/nano-banana-3-guide/case-8k.webp)

## 给商品换场景

上传一张商品图，写「Place this bottle on a beach at sunset, product photo」。瓶子的形状、瓶盖和标签都保留下来了，背景换成了日落海滩，光线也跟着变成暖色。做主图套图、节日图时，同一个商品换几种场景，用这个办法最快。

![同一瓶香水换到海滩场景](https://www.91jiguang.com/guides/nano-banana-3-guide/case-scene.webp)

## 只改海报上的一个价格

上传海报，写「把右下角的价格 ¥20 改成 ¥28，其余画面完全不变。」出来的图只有价格变了，海报上的文字、奶茶杯和背景都没动。

写改图指令有两个习惯：说清楚改哪个位置，再加一句「其余画面完全不变」。要改的地方不好描述，可以先在图上用红笔圈出来再上传，写「去掉圈出来的字」。

![海报价格从 ¥20 改成 ¥28](https://www.91jiguang.com/guides/nano-banana-3-guide/case-price.webp)

## 抠出商品，做透明底

上传一张带背景的海报，写「只保留图片里的奶茶杯这一个元素，其余全部去掉。输出透明背景的 PNG」，拿到的是带透明通道的 PNG，可以直接拖进别的设计稿。

要把整张图里的文字、价格、商品分别拆开，用图片工作台的「拆图层」更省事，一次拿到底图和多个透明图层，导出 PSD 继续改。

![从海报里抠出奶茶杯，透明背景](https://www.91jiguang.com/guides/nano-banana-3-guide/case-cutout.webp)

## 以前在 Flow 里用 Nano Banana Pro 的，换过来要注意什么

谷歌 Flow 帮助中心写明 Nano Banana Pro 在 2026 年 12 月 22 日从 Flow 退役，退役前在 Flow 里只对 Google AI Ultra 订阅用户开放。谷歌的接口没有跟着停：Gemini API 文档 2026 年 12 月 23 日仍把 gemini-3-pro-image 列为稳定版，还没有公布下线日期。

手里还有 Pro 时期的提示词，可以原样拿到 Nano Banana 3 里再跑一遍，先用 1K 压缩看构图，满意了再出 4K 或 8K。

- 参考图：极光 AI 上的 Nano Banana 3 一次最多 8 张，先放商品正面、细节、模特这几张最要紧的
- 清晰度：Flow 帮助页写的 Nano Banana 3 是原生 1K、2K，极光 AI 上能选到 4K 和 8K
- 每张成本怎么算、和 Nano Banana 2.1 差多少，见 Nano Banana 3 API 价格

## 写提示词的几个建议

中文、英文都能写。下面几条是我们自己出图时常用的写法。

- 要出英文海报，把英文文案原样写进提示词里，用引号括起来
- 传了多张参考图，用「图1」「图2」说明每张是做什么的
- 商品细节要保留的，写一句「商品的形状、颜色、文字保持不变」
- 先用 1K 压缩试出满意的构图，再用同一段提示词出 4K 或 8K

## 常见问题

### 原来在谷歌 Flow 里用 Nano Banana Pro，现在换哪个？

Nano Banana Pro 在 2026 年 12 月 22 日从谷歌 Flow 退役，Flow 帮助中心没有写由哪个模型接替；谷歌的 API 里还能用。商品细节多、要大图的，在极光 AI 上改用 Nano Banana 3；日常批量图用 Nano Banana 2.1，1K 压缩 0.07 积分一张。

### Nano Banana 3 在国内能直接用吗？

能。在极光 AI 网页上登录就能用，不需要自己准备海外账号。

### 一张图多少钱？

1K 压缩 0.17 积分（约 ¥0.17），8K 原图直出最贵，0.8 积分（约 ¥0.8）。生成失败会自动退回积分。

### 8K 和 4K 怎么选？

日常主图、详情图用 2K 或 4K 就够了。需要大幅裁切、印刷或者做大尺寸海报，再用 8K。

### 能用 API 批量调用吗？

能。开放接口和 MCP 里都能用，模型 ID 是 nano-banana-3，价格和网页一样按积分扣。

## 官方出处

以下是本文引用的官方页面，日期是核对时页面显示的更新时间。型号上下线和规格以原文最新版本为准。

- [Learn about Google Flow models & supported features](https://support.google.com/flow/answer/16352836?hl=en)（Google Flow 帮助中心，2026-12-23 查看）
- [Gemini deprecations](https://ai.google.dev/gemini-api/docs/deprecations?hl=en)（谷歌 Gemini API 开发者文档，2026-12-23 查看）

## 相关指南

- [Nano Banana 3 API 多少钱？1K 到 8K 每张价格和批量成本（2026 年 12 月）](./nano-banana-3-api-price.md)
- [一张商品图怎么拆成能改的 PSD？极光 AI「拆图层」用法和价格](./image-layer-split-psd.md)
- [AI生成商品图怎么做？从参考图、提示词到电商场景图的实操指南](./ai-product-image-generator.md)
- [Claude Code、Cursor、Codex 能生成图片和视频吗？极光 AI 接入教程](./claude-code-codex-ecommerce-ai.md)
- [TikTok 带货视频和商品图用什么 AI 做？极光 AI 功能和价格](./jiguang-ai-creation-platform.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/nano-banana-3-guide

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
