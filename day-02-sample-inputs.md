# Day 2 练习样例输入

这个文件用于补充 `day-02-prompt-templates.md` 中模板 3 和模板 5 需要的练习数据。

## 模板 3：信息抽取样例 JD

把下面这段文本粘贴到模板 3 的 `{粘贴文本}` 位置。

```text
岗位名称：AI Agent 应用开发工程师

岗位职责：
1. 负责基于大语言模型的 AI Agent 应用设计与开发，包括需求分析、Prompt 设计、工具调用、RAG 检索和工作流编排。
2. 将企业知识库、业务 API、数据库等外部系统接入 Agent，实现问答、信息抽取、任务创建和自动化处理。
3. 设计 Agent 的评测方案，跟踪回答准确率、工具调用成功率、响应延迟和 token 成本。
4. 与产品、后端和算法团队协作，推动 Agent 功能从 demo 落地到可上线系统。

任职要求：
1. 熟悉 Python，了解 FastAPI 或其他 Web 后端框架。
2. 理解 LLM API 调用、Prompt Engineering、Function Calling / Tool Calling 等基础能力。
3. 了解 RAG 基本流程，包括文档切分、Embedding、向量检索和答案引用。
4. 熟悉至少一种 Agent 或 RAG 框架，如 LangGraph、OpenAI Agents SDK、LlamaIndex。
5. 具备良好的工程习惯，能够编写清晰代码、日志、测试和技术文档。

加分项：
1. 有向量数据库使用经验，如 Chroma、Qdrant、Milvus 或 pgvector。
2. 有 Docker 部署经验。
3. 有 Agent 评测、Tracing、Observability 相关实践。
4. 有企业知识库、智能客服、自动化办公类项目经验。

经验要求：1-3 年开发经验，优秀应届生也可。
```

你需要做的事情：

```text
把上面的 JD 放进模板 3，让模型输出 JSON。
```

你可以期待的输出大概长这样：

```json
{
  "job_title": "AI Agent 应用开发工程师",
  "required_skills": ["Python", "FastAPI", "LLM API 调用", "Prompt Engineering", "Tool Calling", "RAG"],
  "bonus_skills": ["Chroma", "Qdrant", "Milvus", "pgvector", "Docker", "Tracing", "Observability"],
  "responsibilities": ["AI Agent 应用设计与开发", "接入企业知识库和业务 API", "设计 Agent 评测方案"],
  "years_of_experience": "1-3 年开发经验，优秀应届生也可",
  "tools_or_frameworks": ["FastAPI", "LangGraph", "OpenAI Agents SDK", "LlamaIndex", "Chroma", "Qdrant", "Milvus", "pgvector", "Docker"]
}
```

## 模板 5：Agent 决策样例问题

模板 5 不是让你准备数据库，也不是让你真的调用工具。它只是训练 Agent 的“路由判断”：

```text
用户这句话来了，下一步应该直接回答、检索文档、追问，还是创建任务？
```

### 样例 1

用户问题：

```text
帮我从公司知识库里找一下上季度项目复盘，并总结三个风险点。
```

合理输出：

```json
{
  "action": "search_docs",
  "confidence": 0.92,
  "reason": "用户要求从公司知识库查找项目复盘，需要先检索文档。"
}
```

### 样例 2

用户问题：

```text
AI Agent 和普通 Chatbot 有什么区别？
```

合理输出：

```json
{
  "action": "answer_directly",
  "confidence": 0.9,
  "reason": "这是通用概念解释问题，不需要检索知识库或创建任务。"
}
```

### 样例 3

用户问题：

```text
帮我创建一个任务。
```

合理输出：

```json
{
  "action": "ask_clarification",
  "confidence": 0.85,
  "reason": "用户没有说明任务标题、内容或截止时间，需要追问关键信息。"
}
```

### 样例 4

用户问题：

```text
帮我创建一个任务：周五前整理 AI Agent 项目 README。
```

合理输出：

```json
{
  "action": "create_task",
  "confidence": 0.88,
  "reason": "用户明确要求创建任务，并提供了任务内容和截止时间。"
}
```
