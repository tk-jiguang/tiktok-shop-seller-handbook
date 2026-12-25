# Sora API 停用后用什么？替代模型和参数对照（2026 年 12 月）

> OpenAI 已在 2026 年 9 月 24 日停用 Sora 视频接口，sora-2 和 sora-2-pro 都不能再调用，官方没有一对一的替代。原来做 12 秒以内 720P 的，在极光 AI 上换 Gemini Omni 1.2，12 秒 1.1 积分（约 ¥1.1）；做 16、20 秒的换 Muse 2.0；出 1080P 的换可灵 4.5 或 Seedance 2.5。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-23；更新：2026-12-23
- 适合谁看：程序里还在调用 sora-2 或 sora-2-pro、需要尽快换接口的开发者，以及以前用 Sora 出片、现在要找新模型的内容团队。
- 按实时价格排的榜单：[一次能出最长视频的 AI 模型](https://vi.91jiguang.com/models/top/longest-ai-video-models)、[支持参考视频的 AI 视频模型](https://vi.91jiguang.com/models/top/reference-video-models)
- 网页版：https://www.91jiguang.com/guides/sora-api-shutdown-alternatives

## 要点

- 网页和 App 在 4 月 26 日停用，接口在 9 月 24 日停用
- 换模型时先对时长和清晰度，再对首帧图、多镜头这些用法
- 两边都是先创建任务再查结果，程序的流程不用重写，主要改地址和参数名

## Sora 哪些型号停了，什么时候停的？

OpenAI 在 2026 年 3 月 24 日发出弃用通知，留了半年时间。到期后整个 Videos API 一起关闭，带日期的快照型号也不例外。

| 停用的东西 | 停用日期 | OpenAI 给的替代 |
| --- | --- | --- |
| Sora 网页和 App | 2026 年 4 月 26 日 | 帮助页没有给出 |
| Videos API（v1/videos） | 2026 年 9 月 24 日 | 没有一对一的替代 |
| sora-2、sora-2-2025-10-06、sora-2-2025-12-08 | 2026 年 9 月 24 日 | 没有一对一的替代 |
| sora-2-pro、sora-2-pro-2025-10-06 | 2026 年 9 月 24 日 | 没有一对一的替代 |

- 以前的作品还没存下来的，OpenAI 帮助页写的导出入口是 sora.chatgpt.com/sunset，点 Export 后等邮件，尽早处理
- 接口文档还能打开，但官方标明只作历史参考，照着请求不会成功

## 原来用 Sora 做的片子，现在换哪个模型？

按时长和清晰度对应最不容易出错。下面是极光 AI 上的在售型号，都能生成带声音的视频。

数据时间：2026-12-23（北京时间），取自极光 AI 公开接口，按标价算，没有计入限时折扣，1 积分约 ¥1。实时价格看 vi.91jiguang.com/model-pricing。

| 原来的用法 | 可以换成 | 规格 | 价格 |
| --- | --- | --- | --- |
| sora-2，12 秒以内，720P | Gemini Omni 1.2（无水印） | 4–15 秒，720P；首帧方式最长 10 秒 | 4 秒 0.7、8 秒 0.9、12 秒 1.1 积分 |
| sora-2，16 或 20 秒，720P | Muse 2.0 | 5–30 秒，720P | 16 秒 1.8、20 秒 2.2 积分 |
| sora-2-pro，1080P，用首帧图 | 可灵 4.5 | 10–45 秒，480P / 1080P | 1080P 10 秒 7.5、12 秒 9 积分 |
| sora-2-pro，1080P，要多张参考图 | Seedance 2.5 | 5–30 秒，最高 1080P | 1080P 8 秒 10、12 秒 14.5 积分 |
| 多个镜头连着讲一个故事 | HappyWan | 4–45 秒，最高 1080P | 720P 12 秒 4.3、20 秒 7.25 积分 |

- Sora 2 停用前官方标价是 720P 每秒 0.1 美元，sora-2-pro 的 1080P 每秒 0.7 美元，做新预算时可以拿来对照
- 拿不准时，用原来的一段提示词在两三个型号上各出一条，挑接近原来效果的那个

## 请求参数怎么改？

极光 AI 的开放接口也是先创建任务，再按任务 ID 查结果，和 Sora 的流程一致。改动集中在地址、鉴权和参数名。

| Sora Videos API | 极光 AI 开放接口 | 要注意 |
| --- | --- | --- |
| POST /v1/videos | POST /api/v1/generations | 请求体改成 JSON，每个新任务带一个不同的 Idempotency-Key |
| model: sora-2 | model: gemini-omni-1.2-2 | 模型 ID 以 GET /api/v1/models 返回为准 |
| prompt | input.prompt | 原来的提示词可以先原样用 |
| seconds: "8" | parameters.duration: 8 | 数字，只能填这个型号支持的秒数 |
| size: 720x1280 | aspect_ratio: 9:16 加 resolution: 720p | 一个参数拆成两个 |
| input_reference | input.images，mode 填 first-frame | 传公开可访问的图片链接；Omni 1.2 首帧方式最长 10 秒，要 12 秒改用 reference，图片只作画面参考 |
| GET /v1/videos/{id} | GET /api/v1/generations/{id} | 完成状态从 completed 变成 succeeded |
| GET /v1/videos/{id}/content | 读 output.assets 里的 url | 拿到后及时转存 |
| video.completed 事件 | generation.succeeded 事件 | Webhook 在开发者中心设置 |

HTTP：把一条 8 秒竖屏的 sora-2 首帧请求改成 Gemini Omni 1.2

```bash
curl -X POST "https://vi.91jiguang.com/api/v1/generations" \
  -H "Authorization: Bearer $AI_MEDIA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: sora-migrate-001" \
  -d '{
    "model": "gemini-omni-1.2-2",
    "input": {
      "prompt": "清晨的厨房，手冲壶缓缓往滤杯里注水，热气升起，镜头从侧面慢慢推近",
      "images": ["https://example.com/first-frame.jpg"]
    },
    "parameters": { "mode": "first-frame", "duration": 8, "aspect_ratio": "9:16", "resolution": "720p" }
  }'
```

## 延长、编辑、角色复用这些功能怎么办？

这几项没有同名接口，要换一种做法。Sora 能把一条视频最多延长到 120 秒，极光 AI 上单条最长是 45 秒，更长的片子分段出再剪。

| Sora 的功能 | 现在的做法 |
| --- | --- |
| 延长已完成的视频 | 截下上一段的最后一帧，当作下一段的首帧；45 秒以内可以直接用可灵 4.5 或 HappyWan 一条做完 |
| 编辑已有视频 | 把原片当参考视频上传，用 Gemini Omni 1.2 按新提示词重出，成片最长 10 秒 |
| 角色复用 | 准备一张清楚的角色图，每一条都作为参考图传进去，并在提示词里用「图1」点名 |
| Batch 批量渲染 | 循环创建任务，同一账号未完成的任务默认最多 1000 个 |

## 换过去之前要检查哪几件事？

把下面几步走完再切正式流量，可以少返工。

1. 在代码里搜 sora-2 和 v1/videos，把所有调用点列出来，包括定时任务和重试队列
2. 在 vi.91jiguang.com/developer 创建 API Key，放进服务器的环境变量
3. 先带 ?validate_only=true 试算一单，确认参数能通过、扣多少积分，这一步不扣费
4. 用原来的 5 段提示词各出一条，和旧片放在一起看
5. 把轮询间隔和超时时间改长一些：Gemini Omni 1.2 近 7 天约 2 分钟出片，Muse 2.0 约 7 分钟
6. 处理任务失败：积分会自动退回，查询结果里 error.retryable 为 true 时，换一个新的 Idempotency-Key 再提交；为 false 时先按 error.message 修改
7. 处理请求超时或没收到回复：用原来的 Idempotency-Key 和完全相同的请求重发，不会重复建任务，也不会重复扣积分

## 常见问题

### Sora 2 关停了吗？

关停了。OpenAI 帮助页写的是网页和 App 在 2026 年 4 月 26 日停用，接口在 2026 年 9 月 24 日停用。

### Sora 平替有哪些？

720P 短片用 Gemini Omni 1.2，16 秒以上用 Muse 2.0，1080P 用可灵 4.5 或 Seedance 2.5，多镜头的长片用 HappyWan。

### 原来的提示词还能用吗？

能，先原样试一条。Sora 官方建议写清景别、主体、动作、场景和光线，这个写法换到其他视频模型也适用。

### 充值的 Sora 额度还能用吗？

OpenAI 帮助页说，买过的 ChatGPT / Sora 额度还可以用在 Codex 上，退款按 ChatGPT 订阅的退款流程申请。

### 不会写代码，能直接在网页上用这些模型吗？

能。登录 vi.91jiguang.com/video-studio 选模型就行，价格和接口一样，生成失败自动退积分。

## 官方出处

以下是本文引用的官方页面，日期是核对时页面显示的更新时间。型号上下线和规格以原文最新版本为准。

- [Deprecations](https://developers.openai.com/api/docs/deprecations)（OpenAI 开发者文档，停用日期和型号列表）
- [What to know about the Sora discontinuation](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)（OpenAI 帮助中心，网页、App、接口的停用日期和导出方法）
- [Video generation with Sora](https://developers.openai.com/api/docs/guides/video-generation)（OpenAI 开发者文档，接口参数存档）
- [Sora 2](https://developers.openai.com/api/docs/models/sora-2)（OpenAI 开发者文档，sora-2 的规格和原价）

## 相关指南

- [可灵 API 多少钱？可灵 4.5 和 4.0 Flash 国内怎么用（2026 年 12 月）](./kling-api-price.md)
- [Muse API 多少钱？Meta Muse Video 2 和 Muse Image 2 怎么收费（2026 年 12 月）](./muse-api-price.md)
- [Seedance 2.5 API 多少钱？按秒、按次、Flash、特价版怎么算（2026 年 12 月）](./seedance-2-5-api-price.md)
- [Claude Code、Cursor、Codex 能生成图片和视频吗？极光 AI 接入教程](./claude-code-codex-ecommerce-ai.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/sora-api-shutdown-alternatives

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
