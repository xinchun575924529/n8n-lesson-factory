# 研发立项报告：1951 - Scrape and summarize webpages with AI

## 基本信息

| 项目 | 内容 |
|------|------|
| 项目名 | Scrape and summarize webpages with AI（用AI抓取并总结网页） |
| 来源 | n8n 官方模板库 https://n8n.io/workflows/1951/ |
| 模板 ID | 1951 |
| 节点数 | 12 功能节点 + 2 Sticky Note = 16 |
| 定选时间 | 2026-11-30 09:06 |
| 定选人 | ou_505161df2dcf20cbd42e367100f950b2 |
| 定选来源 | fresh 候选池 |

## 用途与输入输出

**用途**：自动抓取 Paul Graham 博客最新文章列表，逐篇抓取正文，用 AI（GPT-4o-mini）生成摘要，输出结构化的标题+摘要+URL。

**输入**：无（手动触发，目标网站硬编码 paulgraham.com）
**输出**：每篇文章一条 `{ title, summary, url }` 记录

## 节点清单与数据流

```
manualTrigger
  → Fetch Essay List (HTTP GET paulgraham.com/articles.html)
  → Extract essay names (HTML提取 CSS: table table a → href数组)
  → Split out into items (拆分数组为逐条item)
  → Limit to first 3 (只取前3篇)
  → Fetch essay texts (HTTP GET 逐篇抓取正文页)
  → ┬ Extract title (HTML提取 <title>)
    └ Extract Text Only (HTML提取 body, 跳过img/nav)
      → Summarization Chain (LangChain摘要链)
        ← OpenAI Chat Model (gpt-4o-mini)
        ← Default Data Loader (文档加载器)
        ← Recursive Character Text Splitter (chunkSize=6000)
  → Merge (按位置合并 title + summary)
  → Clean up (Set: title, summary, url)
```

| # | 节点名 | 类型 | 功能 |
|---|--------|------|------|
| 1 | When clicking "Execute Workflow" | manualTrigger | 手动触发 |
| 2 | Fetch Essay List | httpRequest | 抓取文章列表页 |
| 3 | Extract essay names | html | CSS选择器提取文章链接 |
| 4 | Split out into items | splitOut | 数组拆分为独立item |
| 5 | Limit to first 3 | limit | 限制只处理前3篇 |
| 6 | Fetch essay texts | httpRequest | 逐篇抓取文章正文 |
| 7 | Extract title | html | 提取页面标题 |
| 8 | Extract Text Only | html | 提取正文文本 |
| 9 | OpenAI Chat Model | lmChatOpenAi | GPT-4o-mini 模型 |
| 10 | Summarization Chain | chainSummarization | LangChain摘要链 |
| 11 | Default Data Loader | documentDefaultDataLoader | 文档加载器 |
| 12 | Recursive Character Text Splitter | textSplitter | 文本分块(6000字符) |
| 13 | Merge | merge | 按位置合并两路数据 |
| 14 | Clean up | set | 输出结构化字段 |

## 凭证缺口与替代方案

| 原凭证 | 用途 | 替代方案 | 可行性 |
|--------|------|----------|--------|
| OpenAI API Key | gpt-4o-mini 摘要 | **DeepSeek 直连**（lmChatOpenAi 节点改 baseURL → https://api.deepseek.com/v1，模型改 deepseek-chat） | ✅ 高 — DeepSeek API 兼容 OpenAI 格式，节点只需改两个参数 |
| 无其他外部服务 | — | 本模板无 Slack / Google Sheets / Telegram，比 18238/17522 简单 | — |

**已有资源**：DeepSeek API Key（`state/deepseek-key.json`，L1A/L1B 翻译已验证可用）

## L2 验证计划

### 路径 A：单元级测试（推荐先做）
- 将 14 个功能节点忠实移植到测试工作流
- 用 pinData / mock 数据验证每个节点逻辑
- 重点验证：HTML CSS 选择器提取、splitOut 拆分、Merge 位置合并、Set 字段映射
- **预估工作量**：~1h，无需外部凭证

### 路径 B：Mock 全链路
- Mock paulgraham.com HTTP 响应（用本地 HTML fixture）
- Mock OpenAI 摘要响应（固定文本）
- 验证完整数据流连通性
- **预估工作量**：~1.5h

### 路径 C：真跑
- 真实抓取 paulgraham.com（公开静态站，无反爬）
- DeepSeek API 真调（key 已有）
- **预估工作量**：~30min（依赖 A/B 先过）

### 推荐路径
**A + C**：单元测试先过逻辑，然后直接真跑。本模板无复杂外部集成，B 的 mock 价值有限。

## 风险点

| 风险 | 等级 | 说明 |
|------|------|------|
| LangChain 节点兼容性 | 🟡 中 | chainSummarization + documentDefaultDataLoader + textSplitter 是 LangChain 生态节点，需确认本地 n8n 2.37.10 已内置 |
| lmChatOpenAi 改 baseURL | 🟡 中 | DeepSeek 兼容 OpenAI API 格式，但需验证 n8n 节点是否允许自定义 baseURL（2.37.x 应该支持 options.baseURL） |
| paulgraham.com HTML 结构 | 🟢 低 | 老牌静态站，多年未变；若变了调 CSS 选择器即可 |
| 文本长度 | 🟢 低 | chunkSize=6000 + 递归分割，DeepSeek 上下文 128K 足够 |

## 建议下一步

1. **用户拍板 L2 验证路径**（推荐 A+C）
2. 若拍板：构建单元测试工作流 → 跑通 → 导入模板改 DeepSeek → 真跑验证
3. L2 通过后进 L3（GitHub 教案仓库 + 教案生成）

## 教学价值评估

| 维度 | 评价 |
|------|------|
| 入门友好度 | ⭐⭐⭐⭐⭐ 手动触发+线性流程，非常适合新手 |
| 核心知识点 | HTTP 抓取、HTML CSS 选择器、数组拆分、LangChain 摘要链、Merge 合并 |
| 实用性 | ⭐⭐⭐⭐ 改目标 URL 即可抓取任意文章列表站 |
| 凭证门槛 | ⭐⭐⭐⭐⭐ 只需一个 LLM API Key（DeepSeek 免费额度可用） |
| 与已有教案差异 | 教案01=Google Maps 数据采集，教案02=Telegram 客服，本课=网页抓取+AI 摘要，互补不重复 |