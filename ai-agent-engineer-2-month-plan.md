# AI Agent 应用开发工程师两个月学习计划

计划周期：2026-05-30 至 2026-07-30  
目标：系统学习 AI Agent 应用开发工程师需要的核心知识，并完成一个可以写进简历、可以演示、可以讲清架构取舍的 Agent 项目。

## 1. 岗位能力地图

AI Agent 应用开发工程师不是只会调大模型接口的人，而是能把 LLM 接入真实业务流程的人。核心能力可以拆成 8 块：

| 能力 | 你需要能做到什么 | 简历表达关键词 |
|---|---|---|
| LLM API 与提示词 | 会使用文本、结构化输出、流式响应、多轮上下文 | OpenAI API, Structured Output, Streaming |
| Tool Calling | 让模型调用函数、数据库、搜索、文件、业务 API | Function Calling, Tools, API Integration |
| Agent Loop | 理解规划、行动、观察、终止条件、失败重试 | ReAct, Agent Runtime, Iteration Limit |
| RAG | 文档切分、向量检索、重排、引用来源、答案校验 | RAG, Embedding, Vector DB, Retrieval |
| 工作流编排 | 把 Agent 任务拆成图、状态机或多阶段流程 | LangGraph, OpenAI Agents SDK, Workflow |
| 记忆与状态 | 管理会话记忆、用户偏好、任务状态、长期记忆 | Session, Memory, State Management |
| 评测与观测 | 做离线测试、答案质量评估、工具调用日志、成本监控 | Evals, Tracing, Observability |
| 工程化部署 | 封装后端 API、前端交互、鉴权、限流、Docker 部署 | FastAPI, Docker, CI, Deployment |

## 2. 推荐主线项目

项目名称：Agentic KnowledgeOps Assistant，企业知识库运营助手。

一句话介绍：  
一个面向企业内部知识库的 Agent 系统，用户可以上传文档、提问、生成摘要、创建待办、查询历史任务；Agent 会基于 RAG 检索资料，必要时调用工具完成任务，并通过工作流、结构化输出和评测机制保证结果可控。

### 为什么适合写进简历

- 有明确业务场景：企业知识库、工单、内部文档问答。
- 覆盖 Agent 核心技术：RAG、工具调用、工作流、记忆、结构化输出、评测、观测。
- 比单纯聊天机器人更像真实工程项目。
- 容易演示：上传文档，提出复杂问题，展示引用、工具调用日志和最终行动结果。

### MVP 功能

1. 文档上传与解析：支持 Markdown、TXT、PDF。
2. 知识库问答：回答时返回引用来源。
3. Agent 工具调用：实现搜索知识库、创建任务、查询任务、生成摘要等工具。
4. 工作流编排：问题分类、检索、推理、工具执行、答案校验。
5. 会话记忆：保存用户历史问题和偏好。
6. 结果评测：准备 30-50 条测试问题，评估准确率、引用命中率、幻觉率。
7. 可视化界面：展示聊天、引用、工具调用轨迹、成本统计。
8. 部署：Docker Compose 一键启动。

### 推荐技术栈

| 模块 | 推荐选择 |
|---|---|
| 语言 | Python 3.11+ |
| 后端 | FastAPI |
| Agent 框架 | OpenAI Agents SDK 或 LangGraph，二选一深入 |
| RAG | LlamaIndex 或自写轻量 RAG 流程 |
| 向量库 | Chroma、Qdrant 或 pgvector |
| 数据库 | SQLite 起步，后期可换 PostgreSQL |
| 前端 | Streamlit 起步，进阶可用 Next.js |
| 评测 | pytest + 自定义 eval 脚本 |
| 部署 | Docker Compose |
| 日志观测 | 结构化日志 + trace_id + token/cost 统计 |

建议：主框架选一个深入即可。为了简历表达，优先选择 OpenAI Agents SDK 或 LangGraph。LlamaIndex 可以主要用于 RAG，CrewAI 了解多 Agent 协作思想即可。

## 3. 两个月路线总览

| 阶段 | 时间 | 目标 | 产出 |
|---|---|---|---|
| 第 1 阶段 | 2026-05-30 至 2026-06-12 | LLM API、Prompt、结构化输出、工具调用基础 | 3-5 个小 demo |
| 第 2 阶段 | 2026-06-13 至 2026-06-26 | RAG、向量检索、引用来源、知识库问答 | 可用的知识库问答服务 |
| 第 3 阶段 | 2026-06-27 至 2026-07-10 | Agent 工作流、工具调用、状态管理 | Agent MVP |
| 第 4 阶段 | 2026-07-11 至 2026-07-24 | 评测、观测、前端、部署 | 可演示完整项目 |
| 收尾阶段 | 2026-07-25 至 2026-07-30 | 简历、README、演示视频、复盘 | 简历项目描述与面试话术 |

## 4. 每周学习计划

### Week 1：LLM 应用开发基础

时间：2026-05-30 至 2026-06-05

学习重点：

- LLM 基本调用方式：普通文本、JSON 结构化输出、流式输出。
- Prompt 基础：角色、任务、约束、示例、输出格式。
- 模型参数：temperature、max tokens、top_p、reasoning effort。
- API 错误处理：超时、重试、限流、异常兜底。
- FastAPI 基础：封装一个 `/chat` 接口。

实践任务：

- 写一个命令行聊天 demo。
- 写一个结构化信息抽取 demo，例如从职位 JD 中抽取技能、年限、职责。
- 写一个 FastAPI 接口，前端或 curl 可以调用。

记忆卡片：

- LLM 应用开发的第一原则：不要只追求回答能出来，要追求输出可控、可复现、可评估。
- 结构化输出适合用于后续程序处理，纯文本适合给人阅读。
- temperature 越高越发散，越低越稳定。

### Week 2：工具调用与 Agent 基础

时间：2026-06-06 至 2026-06-12

学习重点：

- Tool Calling / Function Calling 的思想。
- 工具 schema 设计：参数名、类型、描述、必填项。
- Agent 基本循环：用户输入 -> 模型判断 -> 调工具 -> 观察结果 -> 继续推理 -> 最终回答。
- 终止条件：最大轮数、工具失败、用户确认、置信度不足。
- Guardrails：输入检查、输出检查、敏感操作确认。

实践任务：

- 写 3 个工具：`search_docs`、`create_task`、`get_task_status`。
- 让 Agent 根据问题自动选择工具。
- 为工具调用增加日志：时间、参数、返回值、是否成功。

记忆卡片：

- Agent 的关键不是“像人一样思考”，而是能在模型和外部工具之间稳定闭环。
- 工具描述越清楚，模型越容易正确调用。
- 所有会改变外部状态的工具，都应该有人类确认或权限控制。

### Week 3：RAG 入门与文档处理

时间：2026-06-13 至 2026-06-19

学习重点：

- RAG 基本流程：加载文档 -> 切分 -> embedding -> 入库 -> 检索 -> 拼接上下文 -> 生成答案。
- 文档切分策略：按标题、段落、token 长度、重叠窗口。
- 向量检索：相似度、top_k、召回率。
- 引用来源：chunk_id、文件名、页码、段落位置。
- 幻觉控制：只基于资料回答，不足时明确说不知道。

实践任务：

- 支持上传 Markdown/TXT 文档。
- 建立本地向量库。
- 实现带引用的知识库问答。
- 准备 10 条测试问题，记录命中情况。

记忆卡片：

- RAG 不是为了让模型更聪明，而是为了让模型有依据。
- 文档切分质量经常比模型选择更影响答案质量。
- 没有引用的知识库问答，很难被信任。

### Week 4：RAG 进阶与质量优化

时间：2026-06-20 至 2026-06-26

学习重点：

- Query rewrite：把用户问题改写成更适合检索的查询。
- Hybrid search：关键词检索 + 向量检索。
- Rerank：对召回结果重新排序。
- Context compression：压缩上下文，减少无关内容。
- 答案校验：检查答案是否有引用支撑。

实践任务：

- 为知识库问答增加 query rewrite。
- 增加答案引用检查。
- 做一个 eval 表格：问题、期望答案、召回 chunk、最终答案、是否正确。
- 输出第一版 RAG 质量报告。

记忆卡片：

- RAG 优化优先级：数据质量 > 切分策略 > 检索策略 > prompt > 模型。
- 检索不到正确上下文时，模型再强也容易编。
- 评测集越早建立，后续优化越有方向。

### Week 5：Agent 工作流编排

时间：2026-06-27 至 2026-07-03

学习重点：

- 单 Agent 与多 Agent 的区别。
- 工作流图：节点、边、状态、条件分支。
- 常见 Agent 模式：Planner-Executor、Router、Reflection、Human-in-the-loop。
- OpenAI Agents SDK / LangGraph 的核心概念。
- 如何避免无限循环和无意义工具调用。

实践任务：

- 把知识库问答升级成工作流：
  1. 问题分类。
  2. 判断是否需要检索。
  3. 检索文档。
  4. 必要时调用任务工具。
  5. 生成结构化结果。
  6. 做引用与安全检查。
- 为每个节点记录 trace。

记忆卡片：

- 工作流是把 Agent 的不确定性放进可控边界里。
- 多 Agent 不是越多越好，只有职责真的不同才拆分。
- Agent 系统必须有最大步数、失败路径和可观测日志。

### Week 6：记忆、状态与权限控制

时间：2026-07-04 至 2026-07-10

学习重点：

- 短期记忆：当前会话上下文。
- 长期记忆：用户偏好、历史任务、常用资料。
- 状态管理：任务状态、工作流状态、工具执行结果。
- 权限控制：哪些工具可直接执行，哪些需要确认。
- Prompt injection 防护：不要让文档内容覆盖系统指令。

实践任务：

- 增加用户会话表、消息表、任务表。
- 支持“继续上次的问题”。
- 对 `create_task` 等写操作增加确认机制。
- 增加基础 prompt injection 检查。

记忆卡片：

- 记忆不是把所有历史塞进 prompt，而是选择性保存、检索和使用。
- 文档内容是不可信输入，不能让它修改系统规则。
- 会改数据库或调用外部 API 的工具，都要考虑权限和审计。

### Week 7：评测、观测与工程化

时间：2026-07-11 至 2026-07-17

学习重点：

- Agent 评测指标：任务完成率、工具调用正确率、引用准确率、幻觉率、成本、延迟。
- 离线评测：固定问题集、固定文档集、自动打分。
- 在线观测：trace_id、日志、token 用量、工具调用链。
- 错误处理：降级回答、重试、人工确认。
- Docker 基础部署。

实践任务：

- 准备 30-50 条 eval case。
- 写 `python eval.py` 自动跑测试集。
- 输出评测报告：准确率、失败样例、优化建议。
- 加 Dockerfile 和 docker-compose.yml。

记忆卡片：

- 没有评测的 Agent 项目，很难证明自己真的变好了。
- Agent 的线上问题通常不是“模型不会”，而是工具、状态、权限、数据和边界没管好。
- 成本、延迟和质量是 Agent 工程里的三角关系。

### Week 8：前端演示、部署与简历包装

时间：2026-07-18 至 2026-07-24

学习重点：

- 演示型前端设计：聊天区、引用区、工具轨迹区、评测面板。
- README 写法：背景、架构图、功能、技术栈、运行方式、效果截图、评测结果。
- 简历项目描述：业务问题、技术方案、量化结果、个人贡献。
- 面试讲解：为什么这么设计，遇到什么问题，如何优化。

实践任务：

- 完成前端页面。
- 部署到云服务器或本地 Docker 演示。
- 录制 1-2 分钟演示视频。
- 写项目 README。
- 准备简历项目描述。

记忆卡片：

- 简历项目要讲业务价值、技术难点和可验证结果。
- 面试时不要只说“用了 RAG”，要说如何切分、如何检索、如何评测、如何防幻觉。
- 一个可演示、可复现、可评测的项目，比十个只停在 README 的项目更有说服力。

### 收尾：简历与面试准备

时间：2026-07-25 至 2026-07-30

任务清单：

- 精简代码结构，删除无用 demo。
- 完善 README 和架构图。
- 补充 `.env.example`。
- 检查一键启动是否可用。
- 准备 5 个面试故事：
  1. 为什么做这个项目。
  2. Agent 工作流如何设计。
  3. RAG 准确率如何提升。
  4. 如何做评测和观测。
  5. 如何处理安全与权限问题。

## 5. 每天学习节奏

如果每天有 2 小时：

| 时间 | 内容 |
|---|---|
| 20 分钟 | 复习昨天笔记和记忆卡片 |
| 40 分钟 | 学习文档、教程或源码 |
| 50 分钟 | 写代码实现当天小功能 |
| 10 分钟 | 记录问题、提交 git、更新 TODO |

如果周末有 4-6 小时：

- 上午：集中补理论和官方文档。
- 下午：完成一个可运行功能。
- 晚上：写复盘，整理 README 或 eval case。

## 6. 最小可行项目结构

```text
agentic-knowledgeops-assistant/
  README.md
  docker-compose.yml
  .env.example
  backend/
    app/
      main.py
      agents/
        workflow.py
        prompts.py
        tools.py
        guards.py
      rag/
        loader.py
        splitter.py
        embedder.py
        retriever.py
      db/
        models.py
        session.py
      evals/
        cases.yaml
        eval.py
    tests/
  frontend/
    streamlit_app.py
  docs/
    architecture.md
    eval_report.md
```

## 7. 核心面试题清单

### Agent 基础

1. 什么是 AI Agent？和普通 Chatbot 有什么区别？
2. Agent Loop 通常包括哪些步骤？
3. ReAct 思想是什么？
4. Tool Calling 的 schema 为什么重要？
5. 如何避免 Agent 无限循环？
6. 单 Agent 和多 Agent 如何取舍？

### RAG

1. RAG 的完整流程是什么？
2. chunk size 和 overlap 怎么选？
3. 向量检索和关键词检索有什么区别？
4. 为什么需要 rerank？
5. 如何降低 RAG 幻觉？
6. 如何评估 RAG 效果？

### 工程化

1. 如何设计 Agent 的日志和 trace？
2. 如何统计 token 成本？
3. 如何做失败重试和降级？
4. 哪些工具调用必须加人工确认？
5. 如何防 prompt injection？
6. 如何把 Agent 项目部署上线？

### 项目讲解

1. 你的项目解决了什么问题？
2. 架构图怎么画？
3. 用户请求经过哪些模块？
4. 你如何证明答案质量提升了？
5. 你遇到的最大问题是什么？
6. 如果再做一个版本，你会优化什么？

## 8. 简历项目描述模板

项目名称：Agentic KnowledgeOps Assistant，企业知识库运营助手

项目描述：

- 基于 FastAPI、向量数据库和 Agent 工作流框架，开发企业知识库运营助手，支持文档上传、语义检索、引用问答、任务创建和多轮会话。
- 设计 RAG 流程，包括文档切分、embedding 入库、query rewrite、top-k 检索、引用生成和答案校验，提升知识库问答的可追溯性。
- 实现工具调用机制，将 `search_docs`、`create_task`、`get_task_status` 等业务能力封装为 Agent tools，并记录完整工具调用链路。
- 引入工作流编排、会话状态和基础 guardrails，对写操作增加人工确认，对检索不足场景进行拒答或澄清。
- 构建 30-50 条离线评测集，统计答案准确率、引用命中率、工具调用成功率、平均延迟和 token 成本，并根据失败样例迭代优化。
- 使用 Docker Compose 封装运行环境，提供 README、架构图、演示截图和一键启动脚本。

可以量化的指标占位：

- 文档问答引用命中率：`__%`
- 工具调用成功率：`__%`
- 平均响应延迟：`__s`
- 评测集问题数：`__`
- 支持文档数量：`__`

## 9. 需要反复背的核心概念

### 一句话定义

- LLM：根据上下文预测和生成文本/结构化内容的模型。
- Prompt Engineering：通过指令、上下文、示例和约束控制模型输出。
- Tool Calling：模型选择并调用外部函数，把 LLM 和真实系统连接起来。
- Agent：能基于目标进行多步推理、调用工具、观察结果并继续行动的系统。
- RAG：先从外部知识库检索相关资料，再让模型基于资料回答。
- Embedding：把文本转换成向量，用于语义相似度计算。
- Vector DB：存储和检索 embedding 的数据库。
- Rerank：对初步召回结果重新排序，提高上下文质量。
- Memory：保存和检索对任务有用的历史状态或用户偏好。
- Guardrails：限制输入、输出和工具行为的安全边界。
- Observability：让系统运行过程可追踪、可分析、可优化。
- Eval：用固定标准衡量 Agent 的输出质量和任务完成情况。

### 高频对比

| 概念 A | 概念 B | 区别 |
|---|---|---|
| Chatbot | Agent | Chatbot 主要回答，Agent 可以多步行动和调用工具 |
| Prompt | Workflow | Prompt 控制一次模型行为，Workflow 控制整个任务路径 |
| RAG | Fine-tuning | RAG 接入外部知识，Fine-tuning 改变模型行为风格或能力倾向 |
| Vector Search | Keyword Search | 前者看语义相似，后者看词面匹配 |
| Memory | Context | Memory 是可持久化的信息，Context 是本次调用传给模型的内容 |
| Guardrail | Eval | Guardrail 是运行时防线，Eval 是离线或在线质量衡量 |

## 10. 学习资源

优先看官方文档，少刷零散文章。

- OpenAI Agents SDK：Agent、Runner、Tools、Guardrails、Sessions、Tracing。
- LangGraph：图结构 Agent、状态管理、条件分支、持久化。
- LlamaIndex：RAG、FunctionAgent、AgentWorkflow、文档索引。
- CrewAI：多 Agent 角色协作、任务拆分、流程编排。
- FastAPI：接口开发、依赖注入、错误处理、异步。
- Docker：镜像、容器、compose、本地部署。

官方参考链接：

- OpenAI Agents SDK Agents: https://openai.github.io/openai-agents-python/agents/
- OpenAI Agents SDK Quickstart: https://openai.github.io/openai-agents-python/quickstart/
- LangGraph Agents: https://langchain-ai.github.io/langgraph/how-tos/react-agent-structured-output/
- LlamaIndex Building an Agent: https://docs.llamaindex.ai/en/stable/understanding/agent/
- CrewAI Agents: https://docs.crewai.com/en/concepts/agents

## 11. 每周复盘模板

```markdown
## Week __ 复盘

### 本周完成
- 

### 学到的核心概念
- 

### 写出的代码/功能
- 

### 遇到的问题
- 

### 下周要改进
- 

### 可以写进简历的点
- 
```

## 12. 最终验收标准

到 2026-07-30，你应该拥有：

- 一个 GitHub 仓库。
- 一个可运行 Agent 项目。
- 一个清晰 README。
- 一个架构图。
- 一个 eval 报告。
- 一段 1-2 分钟演示视频。
- 一段简历项目描述。
- 一套能讲 10 分钟的项目面试话术。

最终目标不是“学完所有框架”，而是能清楚证明：你知道 Agent 应用如何从 demo 变成可控、可评估、可部署的工程系统。
