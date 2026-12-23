# Veo 3.1 国内怎么用？Veo 3.1 Lite API 多少钱（2026 年 12 月）

> Veo 3.1 是谷歌的视频生成模型。极光 AI（vi.91jiguang.com ）在售的是 Veo 3.1 Lite：固定 8 秒、720P，16:9 或 9:16，能只写提示词生成，也能传 1 张图做首帧、2 张图做首尾帧。每条 0.9 积分（约 ¥0.9），折合每秒约 ¥0.11（2026 年 12 月 23 日价格），网页、API、MCP 同价，出片失败会自动退回积分。国内登录极光 AI 网页就能用。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-20；更新：2026-12-23
- 适合谁看：想在国内用上谷歌 Veo 做带货短视频镜头的卖家，以及要用 API、MCP 批量调用 Veo 3.1 的开发者。
- 实时价格、规格和近 7 天成功率：[Veo 3.1](https://vi.91jiguang.com/models/veo-3-1)
- 网页版：https://www.91jiguang.com/guides/veo-3-1-api-price

## 要点

- 在售的是 Veo 3.1 Lite：8 秒、720P，每条 0.9 积分
- 三种生成方式：只写提示词、首帧、首尾帧
- 谷歌 Flow 帮助页现在列出的 Veo 型号也只有 Veo 3.1 Lite

## 规格

在极光 AI 的「AI智能体」里点模型按钮，搜「Veo」就能选中。极光 AI 目前上架的 Veo 3.1 只有 Lite 这一个版本，时长和清晰度是固定的，能选的是生成方式和画面比例。

| 项目 | Veo 3.1 Lite |
| --- | --- |
| 时长 | 固定 8 秒 |
| 清晰度 | 720P |
| 画面比例 | 16:9、9:16 |
| 生成方式 | 文生视频、首帧（1 张图）、首尾帧（2 张图） |
| 价格 | 0.9 积分/条（约 ¥0.9，折合每秒约 ¥0.11） |

## 多少钱

每条 0.9 积分，不分生成方式和画面比例，折合每秒约 ¥0.11。网页上一次生成多条时，按条数乘。

数据时间：2026-12-23，Veo 3.1 Lite 的价格取自公开接口 vi.91jiguang.com/api/v1/models，1 积分 = ¥1。最新价格看 vi.91jiguang.com/model-pricing。

| 条数 | 积分 | 约合人民币 |
| --- | --- | --- |
| 1 条 | 0.9 积分 | ¥0.9 |
| 10 条 | 9 积分 | ¥9 |
| 50 条 | 45 积分 | ¥45 |

## Veo 3.1 Lite 的 API 模型 ID 和请求参数

Veo 3.1 Lite 只有一个模型 ID，生成方式用 mode 选。示例把一张香水瓶的照片当首帧做 8 秒竖屏视频，扣 0.9 积分；只写提示词时把 mode 换成 text-to-video、去掉 images。

怎么拿 Key、查结果、接进 Agent，见开放接口和 MCP 接入教程。

| 类型 | API 模型 ID |
| --- | --- |
| Veo 3.1 Lite | unified-veo-3.1-lite |

POST /api/v1/generations：用 Veo 3.1 Lite 做一条 8 秒首帧视频

```json
{
  "model": "unified-veo-3.1-lite",
  "input": {"prompt": "图1的香水瓶放在大理石台面上，阳光从窗外照进来，镜头缓慢环绕瓶身", "images": ["https://example.com/product.jpg"]},
  "parameters": {"mode": "first-frame", "aspect_ratio": "9:16", "resolution": "720p"}
}
```

- mode 填 text-to-video（只写提示词，不带图）、first-frame（首帧，正好 1 张图）或 first-last-frame（首尾帧，正好 2 张图），不传时按 first-frame
- 时长固定 8 秒，不用传 duration；resolution 只有 720p，aspect_ratio 填 16:9 或 9:16
- input.images 里的图每张不超过 10MB；Veo 3.1 Lite 不收参考视频和参考音频
- 让 Agent 做：「用 Veo 3.1 Lite 把这张商品图做成 8 秒竖屏视频」

## 三种生成方式怎么用

8 秒适合做带货短视频里的单个镜头，可以先用商品图出几条首帧镜头，再剪在一起。要一条出更长的片子，可以看 Seedance 2.6（最长 30 秒）或可灵 4.5（最长 45 秒）。

- 文生视频：只写提示词，适合做空镜、氛围镜头
- 首帧：传 1 张商品图或场景图，视频从这张图开始动
- 首尾帧：传 2 张图，第 1 张是开头、第 2 张是结尾，适合开箱前后、使用前后这类对比镜头
- 提示词写清楚动作和运镜，例如「镜头缓慢推近」「手持跟拍」

## 谷歌 Flow 上的 Veo 3.1 现在是什么情况

谷歌 Flow 帮助中心的模型说明页（Learn about Google Flow models & supported features，2026 年 12 月 23 日查看）写的是：Flow 的视频功能由 Omni Flash 1.2 和 Veo 3.1 Lite 提供，页面上列出的 Veo 型号只有 Veo 3.1 Lite。官方把它定位成 720p 的低成本基础款：文生视频、首帧、首尾帧可以选 4、6、8 秒，用素材参考（Ingredients）时只能做 8 秒，不支持视频改视频和延长视频。

极光 AI 上架的同样是 Veo 3.1 Lite，目前只有 8 秒一档，有文生视频、首帧、首尾帧三种方式，按条扣 0.9 积分。Flow 上的 4 秒、6 秒和素材参考，在极光 AI 的 Veo 3.1 Lite 里还选不了。

| 项目 | 谷歌 Flow 帮助页的 Veo 3.1 Lite | 极光 AI 的 Veo 3.1 Lite |
| --- | --- | --- |
| 清晰度 | 720p | 720P |
| 时长 | 文生视频、首帧、首尾帧 4 / 6 / 8 秒；素材参考 8 秒 | 固定 8 秒 |
| 生成方式 | 文生视频、首帧、首尾帧、素材参考 | 文生视频、首帧、首尾帧 |
| 画面比例 | 两种画面比例都支持 | 16:9、9:16 |
| 不支持 | 视频改视频、延长视频 | 参考视频、参考音频 |

## 常见问题

### Veo 3.1 国内能用吗？

能。极光 AI 上架的是 Veo 3.1 Lite，在「AI智能体」里搜「Veo」就能选，不需要自己准备海外账号。

### Veo 3.1 API 多少钱？

和网页同价，Veo 3.1 Lite 每条 0.9 积分（约 ¥0.9），8 秒 720P（2026 年 12 月 23 日价格）。生成失败自动退积分。

### 能选 1080P 或更长的时长吗？

目前不能。极光 AI 上的 Veo 3.1 Lite 固定 8 秒、720P。要更长的片子可以用 Seedance 2.6（最长 30 秒）或可灵 4.5（最长 45 秒）。

### 谷歌 Flow 里现在有哪些 Veo 型号？

按 Flow 帮助中心 2026 年 12 月 23 日的模型说明页，Veo 只有 Veo 3.1 Lite 一个，另一个视频模型是 Omni Flash 1.2。

## 官方出处

以下是本文引用的官方页面，日期是核对时页面显示的更新时间。型号上下线和规格以原文最新版本为准。

- [Learn about Google Flow models & supported features](https://support.google.com/flow/answer/16352836?hl=en)（Google Flow 帮助中心，2026-12-23 查看）

## 相关指南

- [可灵 API 多少钱？可灵 4.5 和 4.0 Flash 国内怎么用（2026 年 12 月）](./kling-api-price.md)
- [Veo 3.1 Fast 下线后用什么？Omni 1.2 和 Veo 3.1 Lite 怎么选](./veo-3-1-fast-retired-omni-1-2-or-veo-3-1-lite.md)
- [Seedance 2.6 API 多少钱？标准版、Flash 按秒和按次怎么选（2026 年 12 月）](./seedance-2-6-api-price.md)
- [Claude Code、Cursor、Codex 能生成图片和视频吗？极光 AI 接入教程](./claude-code-codex-ecommerce-ai.md)
- [TikTok 带货视频和商品图用什么 AI 做？极光 AI 功能和价格](./jiguang-ai-creation-platform.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/veo-3-1-api-price

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
