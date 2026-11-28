# 研发立项报告 · 23263 通过短信预筛求职者（Anthropic + Twilio + Google Calendar）

- **项目名**：Pre-screen job applicants by SMS and book interviews with an AI agent, Twilio and Google Calendar
- **模板来源**：https://n8n.io/workflows/23263/ （API: api.n8n.io/api/workflows/templates/23263，200 活链，已落盘 `state/factory/template-23263.json`）
- **定选方式**：B·立即研发（fresh 候选，2026-11-28 08:46 定选）
- **立项时间**：2026-11-29 07:00 (Asia/Shanghai)

## 一、用途与输入输出

**用途**：AI 招聘助理——用短信对求职者做第一轮预筛，并自动约面试。求职者通过报名表单或直接发短信进入；AI 逐条问筛查问题（每条短信一问），必须项全过才调用日历工具查空档、约面试；AI 永不拒人，必须项不满足/两次答非所问/求职者要求真人 → 邮件转人工招聘官。每早 8 点给招聘官发漏斗晨报。

**输入**：
1. Twilio 短信 webhook（求职者回复）
2. n8n 表单（姓名/手机号/邮箱/短信授权）
3. 定时器×2（每 5 分钟外发首条短信/提醒/催办；每早 8:00 晨报）
4. Agent 工具回调（executeWorkflowTrigger，find_open_slots / book_interview）

**输出**：
1. Twilio 外发短信（筛查提问、面试确认、提醒、催办）
2. Google Sheets 19 列 Applicants 台账（读写）
3. Google Calendar 面试事件（free/busy 查询 + 建/删事件）
4. SMTP 邮件（转人工通知、晨报）

**规模**：72 节点 = 12 便签 + 60 功能节点，5 路触发。⚠️ 本工厂史上最大模板（教案01=32、17522=40、8270=47）。

## 二、节点清单（功能节点 60，按链路分组）

### 链1 短信入口与合规（9）
Receive applicant SMS(webhook) → Answer Twilio right away(respondToWebhook) → Prepare signature check(code) → Compute Twilio signature(crypto HMAC-SHA1) → Validate signature and message(code) → Is it a valid text?(if) → Ignore this request(noOp) / Skip messages already handled(removeDuplicates 按 MessageSid 跨执行去重) → Find the applicant by phone(googleSheets)

### 链2 路由与 AI 筛查（8）
Decide who answers(code, STOP/START/HELP/opted_out/handoff 路由) → Is it a new number?(if) → Add a row for the new number(httpRequest 直调 Sheets append API) → Should the AI answer?(if) → Recruiting agent(LC agent, maxIterations 6, 强约束 JSON 输出) ← Anthropic chat model(claude-haiku-4-5-20251001, temp 0.2) ← 2× toolWorkflow(find_open_slots / book_interview，自指 $workflow.id)

### 链3 回复校验与落库（8）
Read the applicant row again(googleSheets) → Check the agent answer(code 6.4KB，最大单节点) → Text the reply(httpRequest 直调 Twilio REST) → Record the reply result(code，21610→opted_out) → Save the conversation(googleSheets) → Does the recruiter need to know?(if) → Email the recruiter(emailSend)

### 链4 无 AI 回复分支（4）
Keep only sheet columns(set) → Save the text(googleSheets) → Does a recruiter own this chat?(if) → Forward the text to the recruiter(emailSend)

### 链5 表单新申请（6）
Read applicants for the form(googleSheets) → Prepare the new applicant(code，E.164 归一化) → Is it a new phone number?(if) → Add a row for the applicant(httpRequest append) → Back to the applicant(set) → Save the new applicant(googleSheets)

### 链6 定时外发（6）
Read applicants for scheduled texts(googleSheets) → Plan outgoing texts(code 5.7KB，静默时段/提醒/首条/催办，每次≤50条) → Send the scheduled text(httpRequest Twilio) → Record what was sent(code) → Save the scheduled text(googleSheets)

### 链7 晨报（3）
Read applicants for the summary(googleSheets) → Build the morning summary(code) → Email the morning summary(emailSend)

### 链8 日历工具（9）
Work out the time window(code) → Get busy times(googleCalendar freebusy) → Pick slots or confirm the time(code 5.8KB，30分钟步进/每天上下午各1/共≤6个) → Can the interview be booked?(if) → Read the applicant row(googleSheets) → Create the interview event(googleCalendar) → Was there an earlier interview?(if) → Remove the earlier interview event(googleCalendar) → Booking details for the sheet(set) → Save the booking(googleSheets) → Return the booking/answer to the agent(set×2)

### 公共（1）
Set recruiting settings(set，29 项配置：公司/岗位/筛查题/时区/静默时段/表/日历/面试官邮箱等) + Route by trigger(switch 5 路 isExecuted 分流)

## 三、凭证缺口与替代方案（能免费不付费）

| 原凭证 | 用途 | 缺口 | 替代方案（推荐加粗） |
|---|---|---|---|
| anthropicApi | agent 大脑 (claude-haiku-4-5) | 无 key、付费 | **DeepSeek 直连**（lmChatDeepSeek / deepseek-chat，`state/deepseek-key.json` 现成；17522、8270 先例）。风险：agent+toolWorkflow function calling 兼容性需 B 阶段实测 |
| twilioApi + crypto(HMAC) | 短信收发 + 签名 | 无账号、付费、国内不可用 | **B/C 全 mock**：Code 节点模拟 Twilio REST 回包（sid/错误码21610/21211），webhook 自造 POST 入站。Crypto 为内置节点保留，凭证填任意 secret 即可测签名逻辑 |
| googleSheetsOAuth2Api（×10 处） | 19 列台账 | 无 Google 账号、网络受限 | **本地 JSON**（17522 先例：`state/23263-c-data/applicants.json`，按 phone 索引）；备选飞书多维表（tenant token 直连先例，台账 app VAh6b70DjaTQESsCIp8cl6XVnUf） |
| googleCalendarOAuth2Api（×3 处） | free/busy + 建删事件 | 同上 | **mock busy 列表**（本地 JSON 配几个占用时段，覆盖 Pick slots 全部断言）；备选飞书日历 API |
| smtp（×3 处） | 转人工邮件 + 晨报 | 无 SMTP | **飞书机器人**（Slack→飞书先例，`factory-sync.py feishu_send` tenant token 直推教案制作组群 oc_35e82b8f2dac5774ace2961798400ac5） |
| formTrigger / scheduleTrigger / webhook | 触发器 | 无 | **保留**，n8n 内置免费 |

**结论：零付费可完成 L2 全部验证**（参照 8270 L2-C 免费替代版先例）。真实 Twilio 短信仅客户交付（L5）才需要，不进本研发闭环。

## 四、L2 验证计划

### A 路径 · 单元级（Code 节点忠实移植 + 断言）
移植 **11 个 Code 节点**：Prepare signature check / Validate signature and message / Decide who answers / Check the agent answer(6.4KB) / Record the reply result / Prepare the new applicant(E.164) / Plan outgoing texts(5.7KB) / Record what was sent / Build the morning summary / Work out the time window / Pick slots or confirm the time(5.8KB)。
断言面：签名一致/缺失/不匹配、E.164 边界（+/00/去0/非法）、STOP/START/HELP 大小写标点、opted_out/handoff 路由、静默时段跨午夜、提醒 24h 窗、nudge 只 1 次、slot 挑选（步进/缓冲/每天≤2/共≤6/最小提前量）、book 确认仍空闲、agent 输出破 JSON→handoff 兜底、21610→opted_out、晨报漏斗计数。
生成器：`scripts/build-l2-test-23263.py`（沿用 18238/17522/8270 套路）。

### B 路径 · mock 全链（保留模板全名全连线，外部节点换 mock）
场景建议（7 个）：
- S1 表单新申请→归一化→建行→5 分钟链出首条短信
- S2 短信回复→agent 逐问筛查→必须项全过→find_open_slots→book_interview→确认短信
- S3 STOP→opted_out 静默；START→恢复 screening；HELP→静默
- S4 已约面试者要求改期→删旧事件→重新约
- S5 静默时段全禁发 + 24h 未回复 nudge + 面试前 24h 提醒
- S6 晨报（handoff/review 名单 + 今明面试 + 状态漏斗）→飞书群
- E1 签名错误/重复 MessageSid/空消息/非法号码 → 全部忽略
mock 面：Twilio 出入站、Sheets×10、Calendar×3、SMTP×3、Anthropic（B 阶段可 DeepSeek mock 也可真调）。
生成器 `build-l2-mock-23263.py` + 驱动 `run-l2-mock-23263.py`（每场景独立 state 子目录隔离，17522 先例）。

### C 路径 · 真跑
**推荐：免费替代版**（8270 先例 10/10）——DeepSeek 真调（agent 筛查对话真生成）+ 本地 JSON 台账 + mock 日历 + 飞书真推群。Twilio 真发短信付费，不进 C。

### 推荐路径
**A + B + C（免费替代版）三关全做**，与 17522/8270 标准对齐。若时间紧可先 A+B，C 随教案制作并行。

## 五、风险点与模板坑预判

1. **规模风险**：72 节点史上最大，60 功能节点/52 条连线，B 阶段 mock 面 17+ 外部节点，工作量约为 17522 的 1.5 倍。
2. **Agent 自指工具**：2 个 toolWorkflow 以 `$workflow.id` 自调本工作流（executeWorkflowTrigger 链8）。CLI 执行含 executeWorkflowTrigger 的流必须 typeVersion=1 + settings={}，否则假错「No active execution found」（8270 实踩坑）。
3. **DeepSeek function calling**：agent 节点 + 工具调用在 DeepSeek 上的兼容性未在本工厂验证过（17522 是链式 LLM 非 agent）。B 阶段若 tool calling 不稳，降级方案=拆链（筛查问答 DeepSeek 直调 + slot/book 走确定性分支），教案会记录此差异。
4. **Check the agent answer 6.4KB / Pick slots 5.8KB**：两个超大 Code 节点，断言设计量大；agent 输出解析用 indexOf/lastIndexOf 提 JSON（无 m[1] 坑）。
5. **DateTime (luxon)**：11 个 Code 节点全用 DateTime，n8n 沙箱内置（17522 已验证），但移植单测时要保引用方式一致。
6. **removeDuplicates 跨执行去重**：依赖工作流激活态 + 历史执行数据，B mock 需按场景预置执行历史或改场景内两次投递验证。
7. **Sheets append 走 httpRequest + 正则提 spreadsheet id**：替换本地 JSON 后该两处整体重写为读改写 JSON。
8. **respondToWebhook**：memory 记载 responseCode=403 不生效（只 200），本模板用默认 200+空 TwiML，无坑。
9. **时区**：模板配置 America/Chicago → 教学/验证统一改 **Asia/Shanghai**；Plan outgoing texts 静默时段跨午夜分支必须覆盖。
10. **短信合规卖点**：STOP/START/HELP、静默时段、授权门控、AI 永不拒人——这是本模板最大教学亮点，B 场景 S3/S5 必须全绿。

## 六、建议下一步

1. **用户拍板①：L2 路径**——推荐 A+B+C（免费替代版）三关全做。
2. **用户拍板②：台账选型**——推荐本地 JSON（教学可复现、零依赖）；若想做飞书多维表联动教学则选多维表。
3. 拍板后进入 L2-A：建生成器 build-l2-test-23263.py，移植 11 Code 节点 + 断言，产出 `state/l2-report-23263-01-A路径单测.md` 推群审核。