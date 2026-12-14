# 在 Claude Code、Codex 里批量出商品图和带货视频：极光 AI 接入教程（2026 年 12 月）

> 登录 vi.91jiguang.com/developer，选你在用的 Agent（Claude Code、Codex、Cursor、豆包、Trae 等）复制接入指令发给它，Agent 会自己配好极光 AI 的 MCP（https://vi.91jiguang.com/api/mcp）。之后网页上能用的图片和视频模型 Agent 都能调，按积分扣费，价格和网页一样。开源仓库 tk-jiguang/jiguang-ai-skills 有 23 个电商 Skills，用 npx skills add tk-jiguang/jiguang-ai-skills 安装。

- 栏目：TikTok Shop 运营指南 · AI 接入
- 作者：TK极光团队
- 发布：2026-12-11；更新：2026-12-11
- 适合谁看：已经在用 Claude Code、Codex、Cursor 等 AI Agent，想批量出商品图、带货视频的卖家和技术团队。
- 网页版：https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai

## 要点

- 在开发者中心选 Agent、复制指令发过去，配置由 Agent 自己完成
- 出图出视频、放进画布、爆款复刻、只读店铺数据都能在对话里做
- 查模型和报价不扣积分，网络断了重试不会重复扣费

## 接上以后能做什么

每个任务在开发者中心的「调用记录」里都能看到。

- 出图出视频：网页上能用的模型都能调，比如 nano-banana-3、seedance-2.5、happywan、muse
- 放进画布：生成的图片和视频一键放进极光 AI 的创作画布，在网页上接着改
- 爆款复刻：先拆解爆款的钩子、节奏和镜头，再照着结构给你的商品写镜头表和出片提示词
- 读店铺数据：只读查看 TK运营中心的数据大盘、违规、侵权风险商品、保证金和回款，不扣积分

![AI Agent 接入极光 AI 的流程](https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai/flow.webp)

## 最快的接法：在开发者中心复制指令

指令里带着你的 API Key 和一份接入指南的链接。Agent 读完指南会自己完成配置，跑通后会记住调用方式，以后你说「出图」「做视频」它就直接调用。

1. 登录极光 AI，打开 vi.91jiguang.com/developer
2. 选你在用的 Agent：WorkBuddy、豆包、Codex、DeepSeek Harness、OpenClaw、Claude Code、Cursor、Trae、Hermes Agent、CodeBuddy、Qoder、Manus、OpenCode、GitHub Copilot，不在里面的选「其他 Agent」
3. 点复制，把接入指令发给 Agent。Codex 和 Claude Code 桌面版会直接新建对话并填好内容，确认发送就行

![开发者中心支持的 Agent](https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai/agents.webp)

## 手动配置 MCP

在 Agent 的 MCP 配置里加一个服务，名字建议叫 ai-media，地址填 https://vi.91jiguang.com/api/mcp，请求头带 Authorization: Bearer 加你的 API Key（形如 jg_live_...）。不同 Agent 的字段名略有不同，type 可能写作 http 或 streamable-http。

不支持 MCP 的 Agent，也可以直接调 HTTP 接口，地址是 https://vi.91jiguang.com/api/v1，完整文档在 vi.91jiguang.com/developers/docs。API Key 只放在本机的环境变量或配置文件里，不要写进公开仓库，也不要截图发出去。

## 23 个开源电商 Skills

GitHub 仓库 tk-jiguang/jiguang-ai-skills（MIT 许可）把电商卖家常做的图和视频拆成了 23 个 Skill：先策划，再出图出视频，最后检查和导出。入口 Skill jiguang-ai 负责配置 Key、查价格、出图出视频、放进画布，其他 Skill 都通过它调用极光 AI。

一行命令装全部：npx skills add tk-jiguang/jiguang-ai-skills。Claude Code 里也可以用 /plugin marketplace add tk-jiguang/jiguang-ai-skills 再 /plugin install jiguang-ai-skills@jiguang-ai-skills。Codex 和 Cursor 把仓库里 skills/ 下的文件夹复制到各自的 skills 目录即可。

- 视频 11 个：对标账号与爆款选题、爆款拆解、爆款复刻出片、3 秒钩子、视频提示词写法、卖点分镜、主图转视频、UGC 风格带货视频、本地成片、直播带货、平台导出与封面
- 图片 11 个：品牌视觉规范、竞品主图对标、白底主图、主图套图、场景图、模特上身、详情页与 A+、促销海报、批量改图、投放素材裂变测试、上架前质检

![23 个开源电商 Skills](https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai/skills.webp)

## 效果和说法

仓库里的示例：输入只有一张手机随手拍风格的榨汁杯照片，用极光 AI 一次批量生成了白底主图、场景图、卖点图和促销海报。装好以后直接用中文说需求就行。

- 用 jiguang-main-image-set 按 ./cup.jpg 做一套 TikTok Shop 主图：1 张白底加 5 张副图
- 用 jiguang-viral-breakdown 拆这条爆款 ./viral.mp4，告诉我它为什么能爆
- 用 jiguang-ugc-video-ad 给这款筋膜枪做 3 条 UGC 风格开箱视频，先报总价
- 上架前用 jiguang-listing-qa 按 TikTok Shop 规则检查 ./out 里的图

![一张随手拍生成的主图套图](https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai/demo.webp)

## 怎么计费

和网页一样按积分扣，价格也一样。查模型、查任务、报价不扣积分，创建生成任务才扣，失败自动退回。每个账号同时最多有 1000 个没完成的任务。

- Agent 在扣费前会先说用哪个模型、大约多少积分，批量生成会先确认数量
- 每个任务带一个幂等键，网络断了重试不会重复扣费
- Skills 里的扣费命令不加确认参数时只预览价格，不会真的提交

## 常见问题

### 需要会写代码吗？

不需要。在开发者中心复制指令发给 Agent，剩下的配置 Agent 自己完成。

### 通过 Agent 调用和在网页上用，价格一样吗？

一样，都按积分扣，生成失败都会退回。

### 哪些 Agent 能用？

支持 MCP 或者能发 HTTP 请求的 Agent 都能用。开发者中心列出了 Claude Code、Codex、Cursor、Trae、豆包、WorkBuddy 等十几个常用的。

### Skills 收费吗？

Skills 仓库本身免费开源，用它出图出视频时按极光 AI 的积分扣费。

## 相关指南

- [Nano Banana 3 国内怎么用？8K 商品图多少钱、能做什么（2026 年 12 月）](./nano-banana-3-guide.md)
- [Seedance 2.5 国内怎么用？30 秒带货视频多少钱，三个版本怎么选（2026 年 12 月）](./seedance-2-5-guide.md)
- [TikTok 带货视频和商品图用什么 AI 做？极光 AI 创作平台功能和价格（2026 年 12 月）](./jiguang-ai-creation-platform.md)
- [AI生成商品图怎么做？从参考图、提示词到电商场景图的实操指南](./ai-product-image-generator.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
