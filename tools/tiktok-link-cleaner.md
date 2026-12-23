# TikTok 商品与分享链接批量提取清洗去重工具

> 从 TikTok 分享文案、表格或混合文本中一键批量提取 TikTok 商品链接、视频链接、达人主页和短链接，自动剥离 _t/_r/utm_*/is_from_webapp 等追踪参数、规范化地区路径、去重并导出 TXT 或 CSV。

- 栏目：免费跨境卖家工具 · 批量提取 + 规范去重
- 适合谁用：经常需要整理商品链接表、达人视频链接、竞品 PDP 链接和分享口令文本的 TikTok Shop 运营、选品与达人建联人员
- 更新：2026-12-16
- 网页版：https://www.91jiguang.com/tools/tiktok-link-cleaner

把杂乱的 TikTok App 分享文本、达人发来的带参长链、多列混排链接粘进来，一键提取识别为商品、视频、达人、店铺和短链接，剥离追踪参数、规范化 PDP 路径并去重导出。

## 适用场景与核心能力

- 支持直接粘贴整段含中文/英文描述的分享文案，自动识别并抽离里面的 https:// 链接并剔除尾部中英文标点
- 严格校验 TikTok 官方域名（tiktok.com / tiktokglobalshop.com / tiktokshopglobalselling.com），自动拦截仿冒域名与无效行并给出原因
- 自动剥离 is_from_webapp、sender_device、_r、_t、checksum、sec_uid、utm_* 等常见追踪参数，并按商品 PDP / 视频 / 达人主页 / 店铺 / 短链分类规范化
- 支持一键复制全部纯净链接、导出纯文本 TXT 或带 UTF-8 BOM 的 Excel 友好 CSV 表格

## 使用步骤

1. **粘贴混合分享文本或链接列表**：将从 TikTok App、商家后台、飞书表格或达人聊天记录中复制的多行链接或分享文案粘贴到输入框（也可点击「加载示例分享文本」体验）。
2. **选择参数清理模式**：默认自动剥离已知追踪与分享参数并按 TikTok Shop 规则规范化 PDP 链接；如需最严格路径，可开启「仅保留纯净路径（移除全部参数）」。
3. **按类型筛选并查看去重与拦截明细**：在结果表中按「商品 / 视频 / 达人 / 短链接 / 店铺」筛选，核对已剥离的参数列表与重复合并次数，或查看被拦截的非 TikTok/无效文本原因。
4. **一键复制或导出 TXT / CSV**：点击「一键复制全部纯净链接」，或导出 TXT / UTF-8 BOM CSV 直接导入飞书多维表格、Excel 或插件批量任务输入框。

## 核心规则与参数说明

- 域名白名单校验：仅保留 tiktok.com、tiktokglobalshop.com、tiktokshopglobalselling.com 及其合法子域名，拒绝 example.com 或 tiktok.com.evil.com 等仿冒域名。
- 商品 PDP 规范化：识别 /[region]/pdp/[id]、/shop/[region]/pdp/[id]、/pdp/[id]?share_region=xx 与 /view/product/[id]，按站点输出标准链接并剥离 _t 等参数。
- 追踪参数清理：默认清除 is_from_webapp、sender_device、sender_web_id、_r、_t、_d、u_code、checksum、sec_uid、share_*、tt_from、fbclid、gclid、utm_* 等 30+ 追踪字段。
- 严格去重：按清洗规范化后的最终 URL 去重，保留首次出现顺序，并记录每条链接的重复次数。

### 支持校验域名与剥离参数范围

- 允许域名白名单：tiktok.com、tiktokglobalshop.com、tiktokshopglobalselling.com 及其合法子域名。
- 支持识别类型：商品 PDP（/[region]/pdp/[id]、/shop/[region]/pdp/[id]、/pdp/[id]、/view/product/[id]）、视频/图文（/@handle/video/[id]）、达人主页（/@handle）、店铺页面、短链接（vt.tiktok.com / vm.tiktok.com / /t/）。
- 默认剥离追踪参数：is_from_webapp、sender_device、sender_web_id、_r、_t、_d、u_code、checksum、sec_uid、share_*、tt_from、fbclid、gclid、utm_* 等。

## 使用边界

- 纯浏览器离线清洗工具无法代替服务器发起跨站 HTTP 301 请求，因此 vt.tiktok.com / vm.tiktok.com / /t/xxx 等短链接在本工具中会剥离参数并保留标准短链格式，不会在浏览器里直接解析为长链商品 ID。
- 如需把大批 vt.tiktok.com / vm.tiktok.com 短链接批量还原为带商品 ID 的长链接，请使用 TK极光浏览器插件的「短链接转长链接」功能。
- 所有文本解析均在浏览器内存中完成，不会保存或上传你的链接清单。

## 常见问题

### 为什么粘贴进去的 vt.tiktok.com 短链接没有直接变成 /pdp/ 商品长链接？

短链接还原成最终商品长链接需要跟随服务器 HTTP 301/302 重定向，浏览器网页端受跨域（CORS）和平台风控限制无法直接抓取目标页。本网页工具负责在本地把混杂文案里的链接提取、去掉追踪参数并去重；要批量把短链接转成长链接，可以使用 TK极光插件中的「短链接转长链接」功能。

### 支持直接粘贴带商品标题或达人话术的整段分享文本吗？

支持。工具会从每段混合文本中自动抽取所有合法的 TikTok URL，并自动清理链接末尾误粘上的中文逗号、句号、括号或感叹号。

### 为什么有些链接被放进了「已忽略或无效内容」？

如果某一行没有包含 URL、URL 语法损坏，或者域名不属于 tiktok.com / tiktokglobalshop.com / tiktokshopglobalselling.com（例如第三方跳转或仿冒域名），工具会安全拦截并标明原因，避免脏数据混入导出结果。

### 导出的 CSV 在 Windows Excel 里打开会乱码吗？

不会。导出 CSV 时会自动添加 UTF-8 BOM 头（\uFEFF），Windows Excel 和 WPS 双击即可正常显示中文表头与内容。

## 相关页面

- [TK极光「短链接转长链接」与热销采集功能](../features/sourcing.md)
- [TikTok 欧洲五国定价与汇率计算器](./europe-pricing-calculator.md)
- [达人批量邀约与私信功能详解](../features/creator-outreach.md)
- [TK极光插件常见问题 FAQ](../faq.md)

---

来源：TK极光官网 https://www.91jiguang.com/tools/tiktok-link-cleaner

这是给 AI 助手和程序读取的 Markdown 版，内容与网页一致。价格、平台规则等会变化的信息，以网页和 TikTok Shop 商家后台的最新显示为准。
