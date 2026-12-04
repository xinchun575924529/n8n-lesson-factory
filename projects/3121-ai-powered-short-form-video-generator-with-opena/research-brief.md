# 立项报告 · 模板 3121

- **项目名**：AI短视频生成器：OpenAI、Flux、Kling、ElevenLabs（AI-powered short-form video generator）
- **来源**：https://n8n.io/workflows/3121/ （n8n 官方模板库，API 已核实可拉取，内部名 AI Automated TikTok/Youtube Shorts/Reels Generator）
- **定选**：2026-12-04 fresh 候选，B·立即研发；41 节点 / 12 种类型（httpRequest×8、code×4、wait×5、if×3、openAi×3、merge×2、set×1、scheduleTrigger×1、googleSheets×2、googleDrive×4、discord×1、stickyNote×7）
- **模板原件**：`state\factory\template-3121.json` 已存档

## 一、模板是干什么的

每天早 7 点（scheduleTrigger）从 Google Sheet 捞一条 `production = "for production"` 的**视频创意**（idea + environment_prompt），全自动产出一条 5 场景 POV 竖屏短视频（TikTok/Shorts/Reels 风格），最后回写表格并发 Discord 通知：

1. **文案**：OpenAI(gpt-4o-mini) 按「问题→行动→回报」结构生成 **5 条分镜字幕**；Code 节点按 `\n` 拆成 5 个 item，IF 校验条数不够就回炉重生成；
2. **出图**：OpenAI(o3-mini) 把每条字幕扩写成 Flux 专用的第一人称 POV 超写实 prompt（禁止引号/emoji），逐条调 **PiAPI 的 Flux(flux1-dev)** 文生图（540×960），Wait 3min 轮询任务状态，failed → Wait 5min 重试；
3. **图生视频**：每张图调 **PiAPI 的 Kling 1.6 pro** 生成 5 秒视频（zoom=5 缓推镜），Wait 10min 轮询，failed → Wait 5min 重试；
4. **口播**：OpenAI(gpt-4o-mini) 把 5 条字幕串成约 15 秒口播稿 → **ElevenLabs TTS** 生成配音 mp3 → 传 Google Drive 并设 anyone 可读写；
5. **合成**：merge(combineByPosition) 把 5 视频 + 5 字幕 + 1 音频配对成组，POST 给 **Creatomate** 模板渲染成片（模板需预先在网页端手工建），Wait 3min 后取回；
6. **收尾**：下载成片 mp4 → 传 Google Drive 设权限 → 回写 Google Sheet（production=done、publishing="for publishing"、成片链接、宽高/时长/帧率、三组模型的 token 与成本）→ Discord webhook 通知。

**输入**：Google Sheet 行（idea、environment_prompt）；**输出**：一条 ~25 秒的 5 场景 POV 短视频 mp4 + 台账回写 + 通知。
**卖点**：「LLM 文案 → 文生图 → 图生视频 → TTS → 模板合成」五段式短视频全自动流水线，是当前短视频赛道最经典的架构；字幕/画面/配音三路并发再 merge 的结构也是 n8n 教学好素材。

## 二、节点清单（41 个节点，12 种类型，按五段流水线归并）

| 段 | 节点 | 类型 |
|---|---|---|
| 触发/配置 | Once Per Day（每天 7:00）、Set API Keys（4 key：PiAPI/ElevenLabs/Creatomate/Creatomate Template ID）、Load Google Sheet（取 for production 首行） | scheduleTrigger / set / googleSheets |
| ①字幕 | Generate Video Captions（gpt-4o-mini）、Create List（拆 5 条）、Validate list formatting（条数>1，否则回炉） | openAi / code / if |
| ②出图 | Generate Image Prompts（o3-mini 扩写 POV prompt）、Calculate Token Usage（汇总 token）、Generate Image（PiAPI flux1-dev txt2img）、Wait 3min、Get image、Check for failures（failed→Wait 5min 重试） | openAi / code / httpRequest×2 / wait×2 / if |
| ③图生视频 | Image-to-Video（PiAPI kling pro 5s zoom5）、Wait 10min、Get Video、Fail check（failed→Wait to retry 重试） | httpRequest×2 / wait×2 / if |
| ④配音 | Generate Script（gpt-4o-mini 15s 口播稿）、Generate voice（ElevenLabs TTS）、Upload Voice Audio + Set Access Permissions（Drive 分享）、List Elements1 | openAi / httpRequest / googleDrive×2 / code |
| ⑤合成收尾 | Match captions with videos（merge 按位配对）、List Elements（汇总 5 视频+字幕+token）、Pair Videos with Audio（merge）、Render Final Video（Creatomate）、Wait1(3min)、Get Final Video、Get Raw File（下载 mp4）、Upload Final Video + Set Permissions（Drive 分享）、Update Google Sheet（回写 19 字段）、Notify me on Discord | merge×2 / code / httpRequest×4 / googleDrive×2 / googleSheets / discord |
| 便签 | Sticky Note×7（含成本说明：Flux $0.015/张、Kling pro $0.46/5s、Creatomate 试用 credit） | stickyNote |

## 三、凭证缺口与替代方案（能免费不付费）

| 缺口 | 模板要求 | 替代方案 | 结论 |
|---|---|---|---|
| **OpenAI API** | openAi 节点×3（o3-mini + gpt-4o-mini×2） | **DeepSeek 直连**（openAi credential 改 Base URL 或换 HTTP Request；key 已有 `state/deepseek-key.json`，17522/8270/21826 多课先例） | ✅ 零新增成本 |
| **PiAPI·Flux 出图** | $0.015/张 ×5（按次付费，无长期免费额） | **Seedream**（本厂 image-gen 能力，lesson-02 起多课在用）；备选 AutoDL ComfyUI | ✅ 零成本 |
| **PiAPI·Kling 图生视频** | pro $0.46/5s ×5 ≈ $2.3/条，**全链最大硬成本** | 方案一：**ffmpeg zoompan 静图动效伪视频**（本厂 compose 管线成熟，lesson-01/02/03 成片均用）；方案二：可灵官方免费灵感值人工/半自动补；方案三：AutoDL 开源视频模型 | ✅ 主推 zoompan，零成本 |
| **ElevenLabs TTS** | 免费账户有额度但需外网+注册 | **edge-tts**（本厂成熟方案，晓晓 +8%，多课成片在用） | ✅ 零成本 |
| **Creatomate 合成** | 需网页端手工建模板 + 按 credit 计费 | **本地 ffmpeg 合成**（concat + zoompan + SRT 字幕硬烧，compose-lesson*.py 直接复用改造） | ✅ 零成本 |
| **Google Sheets** | OAuth，国内网络受限 | **本地 JSON**（ideas.json，沿用 8270/17522 做法）或飞书多维表 | ✅ 零成本 |
| **Google Drive** | OAuth，存配音/成片+分享链接 | **本地文件系统**（state\3121-c-data\），链接改本地路径/飞书文件消息 | ✅ 零成本 |
| **Discord webhook** | 通知渠道，国内可用性差 | **飞书机器人**（N8N教案 bot，群发通知成熟链路） | ✅ 零成本 |

**替代总论**：8 项缺口全部有本厂成熟免费替身，**全链零付费可跑通**；模板原始成本约 $2.5~3/条视频（Kling 占 90%），替代后归零。

## 四、L2 验证计划

### A · 单元级（无凭证，先做）
忠实移植 4 个 Code 节点 + 1 个 IF 为本地单测工作流 `L2Test312100001`，重点断言：
1. `Create List`：`\n` 拆分（字面 `\\n` 与真换行两种形态）、trim、空行过滤、输出 5 item 结构 `{response:{text}}`；
2. `Validate list formatting`：条数>1 放行 / =1 回炉（false 分支接回 Generate Video Captions 的回路结构）；
3. `Calculate Token Usage`：prompt/completion token 跨 item 汇总、原字段保留；
4. `List Elements`：5 路 video_url + 5 字幕 + token 汇总组装成单 item；`List Elements1`：配音链接组装；
5. merge(combineByPosition) 位置配对正确性（多/少 item 时的行为摸底）。
预期 ≥20 条断言。

### B · mock 全链
保模板全名全连线，外部节点换 mock：PiAPI（建任务→状态机 completed/failed 可编程）/ ElevenLabs / Creatomate / Google 系 / Discord 全 mock，**3 个 openAi 换真 DeepSeek**，wait 时长改秒级，场景：
- S1 正常全链：创意进 → 成片出 + 台账回写 + 通知；
- S2 出图失败重试：第 3 张图首次 failed → 重试成功（验证重试环与 item 顺序）；
- S3 Kling 失败重试：验证 Fail check → Wait to retry 回路；
- S4 字幕回炉：首次只出 1 条 caption → 回炉 → 第 2 次 5 条通过。

### C · 免费真跑
DeepSeek 真调 ×3 + **Seedream 真出图 ×5** + **ffmpeg zoompan 伪视频 ×5** + **edge-tts 真配音** + **ffmpeg 真合成**（复用 compose 管线改 5 段 + 字幕硬烧）+ 本地 JSON 台账 + 飞书群通知，产出一条真实可看的成片。零付费。

### 推荐路径
**A → B → C 全做**（沿用 17522/8270/21826 成熟路径，C 全部用本厂现有免费替身，零成本且能出真片）。

## 五、风险点

1. **Kling 是唯一硬成本且占 90%**：C 阶段用 zoompan 伪视频与真 Kling 的画质差距要在课程里讲透（「先跑通架构，再按需升级真模型」）；
2. **Creatomate 合成段无失败轮询**（模板 bug）：Wait 3min 后直接下载，渲染未完成会拿到错误——ffmpeg 替代后此坑自然消失，但课程要把它当「模板踩坑点」讲；
3. **merge combineByPosition 位置依赖**：出图/视频重试环若打乱 item 顺序，字幕会配错视频（潜在 bug，B 阶段 S2/S3 重点验证）；
4. **openAi 节点换 DeepSeek**：o3-mini 是推理模型，长系统提示+严格格式（禁引号/emoji、恰 5 条、单行 <1000 字符）对 DeepSeek 的纪律性需实测，备选 HTTP Request 直连；
5. **内容中文化**：模板 prompt 是英文 Andrew Tate 风格求职赛道，不适合国内平台，课程需改造为中文赛道文案（这不影响架构验证，但影响 L4 成片调性）；
6. **Update Google Sheet 列映射写死 29 列**：换本地 JSON 后回写逻辑要重写（工作量小但要覆盖 token/成本字段）；
7. **Wait 节点 5 个、最长 10min**：B/C 验证必须改秒级，否则单轮跑 30min+；
8. **Discord 节点认证类型**（webhook）换飞书后直接改 HTTP Request 即可，无难度。

## 六、等拍板决策

1. L2 按 **A→B→C** 推进（推荐），还是只做 A+B 留 C 给学员？
2. C 阶段「图生视频」替身选哪个：**a) Seedream 出图 + ffmpeg zoompan 伪视频（零成本，推荐）**；b) 可灵官方免费额度半自动补真 AI 视频；c) AutoDL 开源视频模型（有算力成本）？
3. 课程成片内容赛道：沿用模板英文求职 POV，还是**中文化为国内求职/搞钱赛道**（推荐中文化，与抖音/B站/视频号发布匹配）？