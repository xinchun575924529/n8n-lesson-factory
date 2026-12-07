# 立项报告 · 模板 5035 — Veo3 AI 视频生成 + Blotato 多平台自动发布

- **项目号**: 5035
- **模板名**: Generate & auto-post AI videos to social media with Veo3 and Blotato
- **来源**: https://n8n.io/workflows/5035/ （n8n 官方模板库，fresh 池定选，2026-12-07 12:49 由 ou_505161df2dcf20cbd42e367100f950b2 发起）
- **定选信息**: `state/factory/research-active-5035.json`；模板原文: `state/factory/template-5035.json`
- **节点规模**: 实际 **29 节点**（定选摘要里的 nodeCount=10 是类型去重数）：scheduleTrigger×1 / agent×2 / lmChatOpenAi×2 / toolThink×2 / outputParserStructured×1 / httpRequest×11 / googleSheets×4 / set×1 / wait×1 / stickyNote×3
- **报告人**: 研发·5035 会话 · 2026-12-07

## 一、项目是什么（用途）

一句话：**AI 每日自动"编故事 → 写 Veo3 提示词 → 生成 AI 视频 → 一键铺到 9 个社媒平台"的全自动内容工厂**。

三段式流水线（模板 Sticky Note 原文划分）：

1. **STEP 1 生成脚本创意**：`Trigger: Run Daily Script Generator`（每日定时）→ `AI Agent: Generate Video Concept`（GPT-4.1 + toolThink + 结构化输出解析器，按 system prompt 产出单行 JSON 数组：Caption 带 emoji+12 个 hashtag / Idea ≤13 词 / Environment ≤20 词 / Status="for production"）→ `Google Sheets: Save Script Idea`（append 一行）。示例选题是"雪人 Yeti 拿自拍杆录 Vlog"这类拟人短视频。
2. **STEP 2 Veo3 出片**：`AI Agent: Create Veo3-Compatible Prompt`（第二个 GPT-4.1 Agent，按超长 SYSTEM PROMPT 产出 750–1500 字符单段电影感自拍体提示词，强制含 Time of Day/Lens/Film Stock/Audio/Background 五要素）→ `Call Veo3 API`（**POST https://queue.fal.run/fal-ai/veo3**，注意是 **fal.ai 第三方托管的 Veo3**，不是 Google 官方 API）→ `Wait 5 分钟`（固定时长，非轮询）→ `Retrieve Final Video URL`（GET /requests/{request_id} 取 video.url）→ `Google Sheets: Log Final Video Output`（update production=done, final_output=视频URL）。
3. **STEP 3 Blotato 多平台分发**：`Get my video`（读表）→ `Assign Social Media IDs`（Set 节点硬编码 11 个平台账号 id 占位）→ `Upload Video to Blotato`（POST backend.blotato.com/v2/media 换回 media url）→ **9 个并行 POST /v2/posts**：INSTAGRAM / YOUTUBE（unlisted、可通知订阅）/ TIKTOK（isAiGenerated=true、PUBLIC_TO_EVERYONE）/ FACEBOOK（pageId）/ THREADS / TWETTER（原文拼写如此）/ LINKEDIN / BLUESKY / PINTEREST（boardId）→ `Google Sheets`（update STATUS=Publish 按 row_number 回写）。

教学价值：agent+toolThink+outputParser 组合、fal 异步队列（request_id→轮询）范式、Blotato 统一分发 API 设计、Google Sheet 当内容状态机（for production→done→Publish）——是"AI 内容工厂"教科书样板。

## 二、凭证缺口与替代方案（能免费不付费）

| # | 模板凭证 | 用途 | 缺口 | 替代方案 | 成本 |
|---|---------|------|------|---------|------|
| 1 | `openAiApi` ×2（gpt-4.1） | 选题 Agent + Veo3 提示词 Agent | 无 OpenAI key | **DeepSeek deepseek-chat**（密钥库 `n8n-lesson-crew\state\deepseek-key.json` 运行时读取，禁明文入 JSON——11-19 盗钥教训）| ≈0（余额计费，单条 <0.01 元） |
| 2 | `googleSheetsOAuth2Api` ×4 | 创意表/回写/发布状态 | 无 Google OAuth | **本地 JSON 状态文件**（17522 L2-C 先例：state\5035\{ideas,publish}.json）；课程版可展示飞书多维表格映射 | 0 |
| 3 | `httpHeaderAuth` ×2（fal.ai Veo3） | 文生视频 | fal.ai 按次付费（Veo3 ≈ $0.25–0.75/条，需绑卡） | ①**AutoDL ComfyUI + Wan 2.1 开源视频模型**（080 机现成，电费成本，8270 有 ComfyUI 先例）②kie.ai Veo3 按次（付费兜底）③C 真跑用 mock 视频 URL（零成本验链路） | 0 / 按次 / 0 |
| 4 | Blotato api-key ×10 节点（硬编码 `YOUR_API_HERE`） | 9 平台统一发布 | Blotato 是付费 SaaS（$29+/月，无免费档） | **本厂既有浏览器发布通道**：抖音（creator.douyin.com + dlg-upload 原生对话框）+ B站（投稿页通道），publish-queue/lead-video.py 量产线已验证（lesson-19/90008/12-07 lesson-14 三连发实证）。Blotato 节点在课程里保留为"通用 SaaS 分发范式"讲解 + mock | 0 |

**结论：全链可 100% 免费栈跑通**（DeepSeek + 本地 JSON + ComfyUI/mock 视频 + 抖音/B站浏览器通道），无必须付费项；fal.ai/Blotato 作为课程"原版对照"讲解。

## 三、模板真实缺陷（B 路径已预判，教学点）

1. **BLUESKY / PINTEREST 的 mediaUrls 写死成一张推特图片 URL**（`https://pbs.twimg.com/media/GE8MgIiWEAAfsK3.jpg`），没用 `$json.url`——复制粘贴 bug，发出去的是别人的图。
2. **`Get my video` 读全表无任何 filter**，且下游按 item 循环发布：第二天跑时会把**历史所有行重新发布一遍**（重复铺稿），模板只靠 `STATUS=Publish` 回写但从不按它过滤——真实生产必炸的坑。
3. **Wait 固定 5 分钟**而非轮询：fal 队列高峰期视频未就绪，`Retrieve` 拿不到 video.url 直接断链（无错误网）。
4. **TikTok/Facebook 节点的 api-key 值带 `=YOUR_API_HERE` 前导等号**（被当表达式解析），与其他节点写法不一致；`TWETTER` 拼写错误；`"id": "==ROW()-1"` 双等号——细节粗糙。
5. Sheets 列名混杂法语 `Titre`（YouTube 标题取它），与其余英文列不统一（8270 同类坑）。
6. `Assign Social Media IDs` 全部占位 `1111`，无任何注释指向 Blotato 账号绑定流程——新手第一步就会卡死。

## 四、L2 验证计划（A 单元 / B mock / C 真跑）

沿用 17522（32 单测+42 场景）与 8270 已验证的三段路径：

- **L2-A 单元级（推荐起步，零成本）**：忠实移植 4 段核心逻辑为 Code 节点断言——①选题 Agent 的结构化输出解析（喂样例 JSON，断言 Caption/Idea/Environment/Status 提取）②Veo3 prompt 组装（750–1500 字符校验）③fal 异步请求体/URL 拼接（request_id 传递）④9 平台 posts JSON body 构造（含对缺陷 1/4 的显式复现断言）。目标 25–35 断言。
- **L2-B mock 全链（推荐主战场，零成本）**：保留 29 节点全名全连线，外部调用全 mock——Sheets→本地 JSON、GPT-4.1→DeepSeek 真调或 mock、fal Veo3→返回假 request_id/假 video.url（本地 mp4）、Blotato→假 media url + 发布回执。**重点场景**：跨天二跑验坑 2（重复发布行为实录）、fal 未就绪时断链实录（坑 3）、BLUESKY 发错图实录（坑 1）→ 每条坑给出修复版节点代码（课程核心卖点）。
- **L2-C 真跑（免费栈，需拍板）**：DeepSeek 真选题 + **AutoDL ComfyUI Wan2.1 生成 1 条真视频**（或老板认可 mock 视频即止）+ 抖音/B站浏览器通道真发布 1 条测试稿。涉及 AutoDL 开机（倒计时 11-25 已过期待刷新状态）与发布动作，**开工前单独请示**。

**推荐：A → B 全做（纯免费、零外部依赖），C 先做到"mock 视频 + 真 DeepSeek"，真视频/真发布等老板单独点头。**

## 五、风险点

1. **DeepSeek 成本红线**：本会话只做 A/B；任何 DS 调用走密钥库文件，禁明文；D 级消耗由 ds-balance-watch 哨兵照常盯。当前余额未见异常告警（最近值 9.92，11-12 充值后教案线恢复运行）。
2. **fal.ai/Gemini 官方 Veo3 均需付费**，若老板要"课程演示必须是真 Veo3 效果"则有一笔小额实付（1–2 条 ≈ ¥4–12），需明确拍板；ComfyUI Wan2.1 免费但画质/提示词遵循度与 Veo3 有差距，教案话术要如实区分。
3. **n8n 版本分裂**（本地守护 2.33.3 / CLI tool_cache 2.37.10）：langchain agent 2.2 + toolThink 节点两端可用性需 L2 首跑确认（8270 已用过 langchain 系，风险低）。
4. **发布通道占用**：本机 Chrome 多会话共用（抖音产线抢 tab 已知坑），C 真跑发布时段要避让。
5. 模板 nodeCount 摘要与实节点数差异（10 vs 29）已在本报告更正，后续台账按 29 记。

## 六、待拍板决策（等老板/用户回复）

1. L2 路径确认：**A→B 免费栈起步，C 到"真 DS+mock 视频"为止**（默认推荐）？还是要一步到 ComfyUI 真视频？
2. 课程卖点取向：是否把模板 6 大坑（重复发布/写死图片/固定等待等）作为本课"修复版对照"主打（8270 同款路线，推荐 ✅）？
3. 获客视频（L4）与本模板内容的排期关系——进入 L3 时由本会话自动取 lesson 号，无需占用决策。