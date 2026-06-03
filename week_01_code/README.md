# Week 1 Code Exercises

本目录用于保存第一周 LLM 应用开发基础练习。

## 准备环境

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

然后在 `.env` 中填入 `OPENAI_API_KEY`。

## 练习文件

| 文件 | 目标 |
|---|---|
| `chat_demo.py` | 最小聊天调用 |
| `extract_jd.py` | 结构化岗位 JD 抽取 |
| `stream_demo.py` | 流式输出 |
| `api.py` | FastAPI `/chat` 接口 |

## 本周原则

先保证每个 demo 小而可运行，再逐步增加错误处理、日志和结构化输出。
