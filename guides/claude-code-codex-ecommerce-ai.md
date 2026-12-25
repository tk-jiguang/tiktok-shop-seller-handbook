# Claude Code、Cursor、Codex 能生成图片和视频吗？极光 AI 接入教程

> 能，接一个带图片和视频模型的 MCP 就行。登录 vi.91jiguang.com/developer，选你在用的 Agent（Claude Code、Cursor、Codex、豆包、Trae 等），把接入指令复制发给它，它会自己配好极光 AI 的 MCP。之后直接说「用 Nano Banana 3 出一张 4K 主图」「做一条 10 秒竖屏视频」，Agent 就会调用模型出图出视频，价格和网页一样按积分扣，生成失败自动退回。写程序的可以直接调 HTTP 接口，下面有请求示例。

- 栏目：运营指南 · AI 模型价格与 API
- 作者：TK极光团队
- 发布：2026-12-11；更新：2026-12-25
- 适合谁看：已经在用 Claude Code、Codex、Cursor 等 AI Agent，想批量出商品图、带货视频的卖家和技术团队。
- 网页版：https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai

## 要点

- Claude Code、Cursor、Codex 都能接：在开发者中心复制指令发过去，配置由 Agent 自己完成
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

在 Agent 的 MCP 配置里加一个服务，名字建议叫 ai-media，地址填 https://vi.91jiguang.com/api/mcp，请求头带 Authorization: Bearer 加你的 API Key（形如 jg_live_...）。不同 Agent 的字段名略有不同，type 可能写作 http 或 streamable-http，地址字段可能叫 url 或 httpUrl。

下面两段里的 <API_KEY> 都要换成你在开发者中心创建的 Key，尖括号一起去掉。

API Key 只放在本机的环境变量或配置文件里，不要写进公开仓库，也不要截图发出去。

Claude Code：一行命令添加，所有项目都能用

```bash
claude mcp add --scope user --transport http ai-media https://vi.91jiguang.com/api/mcp --header "Authorization: Bearer <API_KEY>"
```

Cursor 这类用 JSON 配置的 Agent：加进 MCP 配置文件

```json
{
  "mcpServers": {
    "ai-media": {
      "type": "http",
      "url": "https://vi.91jiguang.com/api/mcp",
      "headers": { "Authorization": "Bearer <API_KEY>" }
    }
  }
}
```

- 加好以后让 Agent 先列一下视频模型。查模型不扣积分，能列出来就是接通了
- 能列出模型、但生成时报 invalid_api_key，是请求头里没带上 Key，检查 Authorization 那一行
- 本地的图片、视频、音频，Agent 会先上传再当参考素材用；网上的图片链接可以直接用

## 自己写程序：提交任务、等结果

不用 Agent，或者 Agent 不支持 MCP，就直接调 HTTP 接口，地址是 https://vi.91jiguang.com/api/v1，完整文档在 vi.91jiguang.com/developers/docs。所有图片和视频模型都是同一个接口、同一种写法，换模型只改 model 和 parameters。

1. 在开发者中心创建 API Key，存进环境变量 AI_MEDIA_API_KEY
2. 用 GET /api/v1/models 查模型 ID、可选参数和价格，这一步不用 Key
3. POST /api/v1/generations 提交任务，返回一个 gen_ 开头的任务 ID；想先知道要扣多少积分，在这个地址后面加 ?validate_only=true 试算，不会真的提交
4. 用 GET /api/v1/generations/{任务 ID} 查状态，变成 succeeded 就到 output.assets 里取图片或视频地址，failed 会自动退回积分

HTTP：用 Nano Banana 3 出一张 2K 商品图

```bash
curl -X POST "https://vi.91jiguang.com/api/v1/generations" \
  -H "Authorization: Bearer $AI_MEDIA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: tee-demo-001" \
  -d '{
    "model": "nano-banana-3",
    "input": { "prompt": "白色纯棉圆领 T 恤，正面平铺，纯白背景，柔和棚拍光，电商主图" },
    "parameters": { "resolution": "2K", "aspect_ratio": "1:1", "compress": true }
  }'
```

Python：图生视频，提交、等结果、拿到视频地址（只用标准库）

```python
import json, os, time, urllib.request, uuid

BASE = "https://vi.91jiguang.com/api/v1"
KEY = os.environ["AI_MEDIA_API_KEY"]

def call(method, path, body=None, idem=None):
    headers = {"Authorization": f"Bearer {KEY}", "Content-Type": "application/json"}
    if idem:
        headers["Idempotency-Key"] = idem
    data = json.dumps(body).encode() if body is not None else None
    req = urllib.request.Request(BASE + path, data=data, method=method, headers=headers)
    with urllib.request.urlopen(req, timeout=60) as resp:
        return json.load(resp)["data"]

body = {
    "model": "seedance-2.5-flash",
    "input": {
        "prompt": "手拿起桌上的折叠收纳箱，展开后放进衣服，镜头缓慢推近",
        "images": ["https://你的图片地址/box.jpg"],  # 文生视频就删掉这一行
    },
    "parameters": {"duration": 10, "resolution": "480p", "aspect_ratio": "9:16"},
}

print(call("POST", "/generations?validate_only=true", body))  # 先试算，不扣积分

task = call("POST", "/generations", body, idem=str(uuid.uuid4()))
while task["status"] not in ("succeeded", "failed", "canceled"):
    time.sleep(10)
    task = call("GET", f"/generations/{task['id']}")

if task["status"] == "succeeded":
    print([asset["url"] for asset in task["output"]["assets"]])
else:
    print(task["status"], task.get("error"))  # 失败会自动退回积分
```

- 图片一般 1 分钟左右，视频一般 3–10 分钟，忙的时候会更久。没到结束状态前不要重新提交，接着查原来的任务 ID
- 网络断了要重试，就用同一个 Idempotency-Key 和同样的请求内容，不会重复扣积分
- Python 示例换成 Veo 3.1 Lite：model 写 unified-veo-3.1-lite，parameters 去掉 duration（固定 8 秒），resolution 写 720p，再加上 mode：首帧图生视频写 first-frame，文生视频写 text-to-video
- 参考图放在 input.images，可以直接写公开的图片链接；参考视频和参考音频要先用 POST /api/v1/uploads 上传，再把素材 ID 放进 input.videos、input.audios
- 不是每个模型都收参考视频和音频，看 /api/v1/models 里这个模型的 input，没有的字段传了会被拒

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

### Claude Code 能生成图片吗？能做视频吗？

接上极光 AI 的 MCP 后都能。Agent 负责写提示词、选模型和提交，图片和视频由 Nano Banana 3、GPT-Image、Seedance、可灵这些模型生成，结果地址会直接回到对话里。Cursor 和 Codex 一样。

### 需要会写代码吗？

不需要。在开发者中心复制指令发给 Agent，剩下的配置 Agent 自己完成。

### 通过 Agent 调用和在网页上用，价格一样吗？

一样，都按积分扣，生成失败都会退回。

### 哪些 Agent 能用？

支持 MCP 或者能发 HTTP 请求的 Agent 都能用。开发者中心列出了 Claude Code、Codex、Cursor、Trae、豆包、WorkBuddy 等十几个常用的。

### Skills 收费吗？

Skills 仓库本身免费开源，用它出图出视频时按极光 AI 的积分扣费。

### 哪个 MCP 最适合用来生成图片和视频？

看你要用几个模型。只用一家的模型，装这家官方的 MCP 就行。图片、视频都要做，还想换模型比效果，选能一个 Key 调多个模型的，再看提交前能不能查价、失败退不退费。极光 AI 的 MCP 属于后一种：在售的图片和视频模型都能调，查模型和价格不扣积分，生成失败自动退回。

## 相关指南

- [Nano Banana 3 国内怎么用？8K 商品图多少钱、能做什么](./nano-banana-3-guide.md)
- [最便宜的 AI 视频生成 API 是哪个？28 款在售型号按每秒价格排（2026 年 12 月）](./cheapest-ai-video-generation-api.md)
- [Seedance 2.5 国内怎么用？30 秒带货视频多少钱，版本怎么选](./seedance-2-5-guide.md)
- [TikTok 带货视频和商品图用什么 AI 做？极光 AI 功能和价格](./jiguang-ai-creation-platform.md)
- [AI生成商品图怎么做？从参考图、提示词到电商场景图的实操指南](./ai-product-image-generator.md)

---

来源：TK极光官网 https://www.91jiguang.com/guides/claude-code-codex-ecommerce-ai

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
