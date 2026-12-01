# 研发立项报告 · 23460 从Google Sheets用NanoBanana Pro和Veo创建UGC风格产品视频

- **模板 ID**：23460（n8n 官方模板库）
- **来源**：https://n8n.io/workflows/23460/
- **模板原名**：Generate UGC-style AI videos with Google Sheets, NanoBanana Pro and Veo 3.1
- **作者**：Kristian Ekachandra（社区作者）
- **立项时间**：2026-12-01（Asia/Shanghai）
- **选题方式**：B·立即研发（fresh 候选池）

---

## 一、用途与输入输出

**用途**：电商/社媒运营批量生产 UGC（用户原创内容）风格的产品短视频。把「产品图 + 人物参考图 + 场景背景图」三图合一，AI 生成自拍风产品照，再图生 8 秒竖屏口播视频，适用于 TikTok / Instagram Reels / 抖音产品种草。

**输入**（Google Sheets「Task」表，每行一个任务）：

| 列 | 说明 |
|---|---|
| Task ID / Product ID | 任务与产品标识 |
| Product Photo / Character / Background | 三张素材图的公网 URL |
| Product Name / Product Description | 产品名与描述 |
| Target Market | 目标市场（决定口播语言，默认印尼语） |
| Video Scene | 视频场景描述 |
| Status | 状态机：Ready → Edited → Finished / Error |

**输出**：回写同一张表——`Image Prompt` / `Image Result`（合成自拍图 URL）/ `Analyze Image`（图像描述）/ `Video Prompt` / `Video Result`（8 秒视频 URL）/ Status。

**两条子链（各每小时跑一次，每次只处理 1 行）**：
- **链 A 生图**：Schedule(1h) → 读 Status=Ready 的首行 → LLM 写图 prompt → 下载 3 图转 base64 → NanoBanana Pro（Gemini 图像编辑）合成自拍图 → 成功则视觉模型分析图像并回写 Status=Edited，失败回写 Error。
- **链 B 生视频**：Schedule(1h) → 读 Status=Edited 的首行 → LLM 写视频 prompt（含口播台词）→ Veo 3.1 图生视频（atlascloud 中转）→ Wait 10s 轮询 → completed 回写 Finished，failed 回写 Error，processing 继续轮询。

---

## 二、节点清单（29 个，含 3 个便签；类型统计：googleSheets×6、httpRequest×5、code×2、langchain agent×2、openAi×1、lmChat×2、scheduleTrigger×2、if/switch/wait/splitOut/aggregate/extractFromFile/stickyNote×3）

### 链 A · 生图
1. **Schedule Trigger Make Image**（scheduleTrigger，每小时）
2. **Get Ready Task**（googleSheets：Status=Ready 首行）
3. **Image Prompt Agent**（langchain.agent：UGC 图 prompt，≤100 词英文，挂 GPT-5-Mini 主 + GPT-OSS-120b fallback）
4. **Get Image Array**（code：组装 3 图 URL 数组）
5. **Split Out** → 6. **Download Images**（httpRequest GET 图）→ 7. **Extract from File**（binary→base64）→ 8. **Aggregate**（聚合 items）
9. **NanoBanana Pro Edit**（httpRequest POST `generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-image:generateContent`，x-goog-api-key 头，3 图 base64+prompt，responseModalities=IMAGE）
10. **If Image Success**（if：`$json.code == "200"`，宽松比较）
11. **Analyze image**（langchain.openAi 视觉分析，gpt-4o-mini）→ **Update Edit Task [SUCCESS]**（googleSheets：Status=Edited + prompt + 图 URL + 描述）
12. 失败分支 → **Update Edit Task [ERROR]**（Status=Error）

### 链 B · 生视频
13. **Schedule Trigger Make Videos**（每小时）
14. **Get Edited Task**（Status=Edited 首行）
15. **Video Prompt Agent**（langchain.agent：Veo prompt，9:16 自拍口播、8s、含印尼语台词，同一对 LLM 主备）
16. **Veo 3.1**（httpRequest POST `api.atlascloud.ai/api/v1/model/generateVideo`，google/veo3.1 image-to-video，9:16、8s、1080p、带音频，Bearer 凭证）
17. **Wait**（10s）→ 18. **Get a Video**（GET prediction/{id}）→ 19. **Switch**（completed/failed/processing 三分支，processing 回 Wait 轮询）
20. **Update Video Task [SUCCESS]**（Status=Finished + Video Prompt + Video URL）/ **Update Video Task [ERROR]**（Status=Error + 错误信息）

### 其他
21. **GPT-5-Mini**（lmChatOpenAi，模型值实为 `gemini/gemini-3.5-flash`，OpenAI 兼容端点）· **GPT-OSS-120b**（lmChatGroq fallback）
22. **Get Temp Url / Get Clean Data**（tmpfiles.org 上传 + 数据清洗的**遗留分支**，详见风险点）
23. Sticky Note ×3（搭建说明 + 两段标题）

---

## 三、凭证缺口与替代方案（能免费不付费）

| 模板需要 | 用途 | 替代方案 | 成本 |
|---|---|---|---|
| Google Sheets OAuth2 ×6 节点 | 任务表读写 | **本地 JSON 任务表**（state\23460-c-data\tasks.json，教案 02/03 同款做法）；或飞书多维表（台账已有 tenant token 直连经验） | 免费 |
| OpenAI（Agent LLM，实为 OpenAI 兼容端点挂 gemini 模型） | 图/视频 prompt 写作 | **DeepSeek 直连**（deepseek-chat，state/deepseek-key.json 现成） | 免费额度内 |
| Groq（fallback LLM） | 备用 | 直接砍掉，DeepSeek 单路 | 免费 |
| OpenAI gpt-4o-mini 视觉（Analyze image） | 分析合成图内容，喂给视频 prompt | **方案一（推荐）**：降级为规则模板——用已知的 Product/Scene 字段拼固定描述（Analyze Image 只是参考信息）；**方案二**：mock 固定描述 | 免费 |
| Google Gemini gemini-2.5-flash-image（NanoBanana Pro 生图） | 三图合成自拍图 | B 路径 mock；C 免费版可用 **AutoDL ComfyUI** 出图（教案 01/03 已有管线）或沿用模板直连 Gemini（需外网+自有 key，用户可选） | mock 免费 / ComfyUI 按时租 |
| Atlas Cloud Veo 3.1（Bearer） | 图生 8s 视频 | B 路径 mock；C 免费版 mock 或 ffmpeg 静态图+Ken Burns 假装片（教案 03 的 ffmpeg 真工作经验）；**真·Veo 需 atlascloud 充值，按次付费，列为用户可选升级项** | mock 免费 / 真跑付费 |
| tmpfiles.org 上传（遗留分支） | 图床 | 不需要，本地 base64 直传 | — |

> ⚠️ 模板 NanoBanana Pro Edit 节点 header 内嵌了一串 x-goog-api-key 样例串（今晨入库 template.json 正是因此被 GitHub 秘密扫描拦下）。**本报告与后续所有产出均不复制该串**；L2 导入前必须先把该值替换为占位符。

---

## 四、L2 验证计划

### A · 单元级（必做）
忠实移植 + 断言：
- `Get Image Array`（3 图数组组装）
- `Get Clean Data`（URL 修正、prompt 兜底、80 词截断、3 图校验 throw）
- `If Image Success` 的 `code=="200"` 宽松比较语义
- `Switch` 三分支（completed/failed/processing）路由
- 模板两个 LLM systemMessage 的 prompt 结构冻结存档（图 prompt ≤100 词规则、视频 prompt 9:16/8s/台词语言规则）

### B · mock 全链（必做）
保留模板全名全连线，外部节点全 mock（Sheets→本地 JSON、Gemini/atlascloud/OpenAI→mock 响应），场景：
- S1 正常全链：Ready → 生图成功(200) → Edited → 视频 completed → Finished
- S2 生图失败（非 200）→ Status=Error
- S3 Veo processing ×N 轮 → completed（验证 Wait/Switch 轮询环）
- S4 Veo failed → Status=Error + Error Message
- S5 无 Ready/Edited 任务 → 空跑不炸（教案 02「空表断链」坑回归）

### C · 真跑（推荐做「免费替代版」，付费真跑列可选）
- **C-免费版（推荐）**：DeepSeek 真调 ×2 个 Agent + 本地 JSON 任务表 + 生图/视频 mock（或 ffmpeg 假片），全链真跑通。
- **C-付费升级版（用户拍板）**：Gemini 真生图（需外网+key）+ atlascloud Veo 真渲染（需充值，按次约 $0.x/次）；或 AutoDL ComfyUI 生图真跑。
- Analyze image 节点在 C-免费版用规则模板替代，不引入视觉模型费用。

**推荐路径：A + B 全做，C 做免费替代版；真·NanoBanana/Veo 付费真跑留给用户作为可选项单独拍板。**

---

## 五、风险点（模板坑预判，按踩坑严重程度排序）

1. **【高】响应结构不匹配，模板发布版疑似跑不通**：NanoBanana Pro Edit 直连的是 Google 官方 Gemini 端点，返回结构是 `candidates[0].content.parts[].inlineData`（base64）；但下游 `If Image Success` 判 `$json.code=="200"`、Update 取 `$json.data.outputs.first()`——这是 **Atlas Cloud 的响应结构**。便签也说「在 NanoBanana Pro Edit 和 Veo 3.1 节点填 Atlas Cloud API key」，说明作者本意两节点都走 atlascloud，但 NanoBanana 节点 URL 留成了 Google 官方端点，且 header 内嵌了样例 key。**L2 需按「统一走 atlascloud」或「统一走 Gemini 官方并改解析」二选一修复，修复决策进教案。**
2. **【高】遗留分支断链**：`Get Temp Url`（tmpfiles 上传）没有任何入度，却连向 `Get Image Array` 和 `Get Clean Data`；而两个 Update 节点的表达式引用 `$('Get Clean Data')`——主链执行时该节点从未运行，n8n 会报「referenced node is unexecuted」。疑似作者旧版（图床 URL 方案）残留。**L2-A 复现确认，修复方案：Update 表达式改引主链节点或把 Get Clean Data 接入主链。**
3. **【中】每小时每条链只处理 1 行**（returnFirstMatch），吞吐极低；教案中说明并给出批量化改造练习。
4. **【中】Gemini 生图需外网**；atlascloud 为国内可访问的中转但按次付费——成本项必须提前告知用户。
5. **【中】素材 URL 需公网可访问**（Download Images 直接 GET）；本地/私有素材需先传图床。
6. **【低】tmpfiles.org 外链 1 小时过期**（若启用遗留分支）；UGC 人物参考图涉及肖像权，教案需加合规提示。
7. **【低】Wait 仅 10s 但有 Switch→Wait 轮询环兜底**（比 8270 模板的死等 20s 设计好，可作为教学亮点对比）。
8. **【低】Sheets documentId 用表达式 URL 形式**、sheet 需从作者模板复制；中文本地化时整表换本地 JSON 规避。

---

## 六、建议下一步

1. **用户拍板 L2 验证范围**：建议 A+B+C免费版（全部零费用）；如要真·NanoBanana/Veo 出片效果验证，需用户决定是否充值 atlascloud 或开 AutoDL。
2. 拍板后按 SOP 建 L2Test234600001（A 单测）→ L2Mock234600001（B 场景）→ L2Cstm23460001（C 免费版），逐环节汇报。
3. 风险点 1/2 的修复决策将直接成为本课教案的核心卖点（「官方模板也会踩的坑」系列）。

---

*研发车间 · 23460 专项会话 · 2026-12-01*