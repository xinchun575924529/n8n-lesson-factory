# 立项报告 · 模板 23667

- **项目名**：AI 测试用例生成器 – Jira + Xray（Generate Jira and Xray test cases from test plans with OpenAI）
- **来源**：https://n8n.io/workflows/23667/ （n8n 官方模板库，API 已核实可拉取）
- **定选**：2026-12-03 fresh 候选，B·立即研发；节点类型 8 种（httpRequest/if/stopAndError/stickyNote/code/manualTrigger/scheduleTrigger/openAi）

## 一、模板是干什么的

每 30 分钟（或手动触发）从 Jira 取**一个**状态为 Done 的「Test Plan」issue，用 AI 把它转成一份可执行的端到端测试用例：

1. JQL 搜出下一个测试计划（带标签防重：`ai-test-case-created`/`ai-test-case-failed` 不再拾取）；
2. 可选读取计划关联的需求 issue 作为背景；
3. AI（写作模型）输出**严格的 markdown 表格**：`| Step # | Action | Data (optional) | Expected Result | STP Section |`；
4. **Code 节点硬校验**（表头精确匹配、无空步骤、STP section 格式/唯一性、覆盖计划里的全部测试项）；
5. **第二个 AI 调用当 QA 评审**（只拦真问题：漏覆盖、步骤不可执行、编造计划外行为），PASS/FAIL+修改意见；
6. 任一环节不过 → 带着具体反馈回炉重写，最多 `maxAttempts`（默认 4）次；
7. 通过后：创建 Test issue → 与计划建 `Relates` 链接 → **Xray 模式**调 GraphQL 逐条加步骤 / **Jira 模式**把表格写进 issue 描述 → 计划下留言 → 打 `ai-test-case-created` 标签 → 可选流转状态；
8. 全部尝试失败：计划下留言说明原因 → 打 `ai-test-case-failed` 标签 → `stopAndError` 让错误工作流告警。

**卖点**：「写→代码校验→AI 评审→修复」的自愈合回环，是 AI 工作流里少见的工程质量范式；且纯 Jira 模式可零成本跑通。

## 二、节点清单（39 个节点，8 种类型）

| 类型 | 数量 | 节点 |
|---|---|---|
| stickyNote | 5 | 📘 About、Group: Write/check/review/fix、Group: Passed、Group: No attempt passed、⚠️ Xray credential |
| manualTrigger | 1 | ▶ Test run |
| scheduleTrigger | 1 | ⏰ Every 30 min |
| code | 11 | ⚙️ Config、Prepare test plan（ADF→文本）、Add background、Next attempt、Check format（硬校验）、Read review、Retry or give up?、Build test issue（ADF 组装）、One item per step、Check Xray results、Pick transition |
| if | 7 | Has linked issues?、Format OK?、Passed review?、Attempts left?、Use Xray?、Move test? |
| httpRequest | 10 | Get next test plan(JQL)、Get linked issues、Create test issue、Link to test plan、Xray: get token、Xray: add step(GraphQL)、Comment on test plan、Label test plan: done/failed、Get transitions、Move to test status、Explain failure |
| openAi | 2 | Write test case、AI review（模型 `gpt-5.5`，Config 可改） |
| stopAndError | 1 | Mark run as failed |

（if 实际 6 个，httpRequest 实际 11 个；上表按功能归并）

## 三、凭证缺口与替代方案（能免费不付费）

| 缺口 | 模板要求 | 替代方案 | 结论 |
|---|---|---|---|
| **OpenAI API** | openAi 节点 ×2，模型 gpt-5.5 | **DeepSeek**（openAi credential 支持自定义 Base URL → `https://api.deepseek.com/v1`，模型改 `deepseek-chat`；或换 HTTP Request 调 DeepSeek，17522/8270 两课均有先例）。Key 已有：`state/deepseek-key.json`（xinwen2） | ✅ 零新增成本 |
| **Jira Software Cloud API** | jiraSoftwareCloudApi（JQL 搜索/建 issue/链接/评论/标签/流转，共 11 个 HTTP 调用） | 方案一：**Atlassian Jira Cloud Free**（10 用户免费，可建 QA 项目 + 自定义 Test Plan/Test issue 类型，API token 免费）→ 真跑 C 路径；方案二：**本地 mock 服务**（flask 模拟 11 个 REST 端点）→ B 路径 | ✅ 两条都免费 |
| **Xray Cloud API key** | httpCustomAuth（client_id+secret），Xray 是 **Jira 付费插件**（仅 30 天试用） | **模板自带 `testManagement: 'jira'` 开关**：步骤直接以 ADF 表格写进 Jira issue 描述，Xray 分支整体跳过 | ✅ 主推 Jira 模式，Xray 留作拓展讲解 |

**凭证替代总论**：OpenAI→DeepSeek、Xray→Jira 模式内置开关、Jira→免费 Cloud 或本地 mock，**全链零付费**可跑通。

## 四、L2 验证计划

### A · 单元级（无凭证，先做）
忠实移植 11 个 Code 节点为本地单测工作流 `L2Test236670001`，重点断言：
1. `adfToText`：ADF 全类型（text/link/heading/list/tableRow/codeBlock/mention/emoji/media）→ 纯文本；
2. `Prepare test plan`：从 Jira search 响应提取 key/summary/planText，识别「Test Name」覆盖表行数（expectedSections），空计划返回 [] 断链；
3. `Check format`：表头精确校验、5 列校验、空 action/result、`Assumption:` 拦截、STP section 格式/重复/缺号/超界校验；
4. `Read review`：PASS/FAIL 解析、FAIL 提取修复清单；
5. `Retry or give up?`/`Next attempt`：attempt 计数与 giveUp 逻辑；
6. `Build test issue`：Jira 模式下 ADF 表格组装、summary 前缀剥离与 254 截断；
7. `One item per step`/`Check Xray results`/`Pick transition`：token 提取、errors 汇总抛错、transition 匹配与不可达报错。
预期 ≥30 条断言。

### B · mock 集成级
mock Jira REST（flask 本地服务，11 端点）+ **真 DeepSeek** 替换 openAi 节点 + `testManagement='jira'` 跳过 Xray，全链路跑 3 个场景：
- S1 正常：一次通过 → 建 Test issue、链接、评论、done 标签；
- S2 修复环：首次输出格式错（缺列）→ 反馈回炉 → 第 2 次通过（验证 feedback 回路）；
- S3 放弃：maxAttempts 次全 FAIL → 评论说明 + failed 标签 + stopAndError。

### C · 真跑
注册 **Jira Cloud Free**（老板/赵姐邮箱即可），建 QA 项目 + Test Plan/Test issue 类型 + API token，`jira` 模式真跑一个真实测试计划。Xray 分支用 30 天试用可选演示，或不演示（课程里讲清楚即可）。

### 推荐路径
**A → B → C 全做**（沿用 17522/21826 成熟路径，C 用免费 Jira Cloud，零成本；Xray 不进 C）。

## 五、风险点

1. **openAi 节点换 DeepSeek 的兼容性**：openAi credential 的 Base URL 覆盖对 `modelId` resourceLocator 的影响需验证（备选=换 HTTP Request 调 DeepSeek，教案组已有成熟改法）；
2. **模型 gpt-5.5 → deepseek-chat**：长系统提示 + 严格表格输出，DeepSeek 已在此类任务（21826 分类/20558 简报）验证可用，但表格纪律需实测，可能在 S2/S3 场景暴露重试率偏高；
3. **ADF 双向转换**：读（adfToText）与写（Build test issue 组装 ADF）是 bug 高发区，A 级重点覆盖；
4. **Jira Free 的 issue 类型**：Test Plan/Test 非内置类型，需手工建（C 的一次性配置，写进课程文档）；
5. **Xray 分支不进验证主线**：课程需明确「付费插件，给出 mock 演示/讲解」，避免学员卡在购买环节；
6. **stopAndError 会触发 n8n 错误工作流**：本地无错误工作流时仅标记执行失败，属预期；
7. **JQL/标签防重依赖 Jira 语义**：mock 服务需忠实模拟 labels 过滤，否则 S1 重复拾取计划测不出来。

## 六、等拍板决策

1. L2 按 **A→B→C** 推进（推荐），还是只做 A+B 留 C 给学员？
2. C 阶段用谁的邮箱注册 Jira Cloud Free（建议老板指定，注册过程可能需人机验证）？
3. Xray 分支：课程里「mock 演示 + 讲解」即可（推荐），还是需要 30 天试用真实演示？