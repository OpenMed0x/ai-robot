# AI-Robot

一个基于 Embodied AI（具身智能）的 AI Robot Agent MVP。

## 技术栈

- Frontend：Next.js（待开发）
- Backend：Python + FastAPI
- LLM：Ollama
- Model：Qwen2.5:7B
- Robot Simulator：Python
- World Model：Python
- API：FastAPI REST API

---

# 核心流程

```text
用户
 ↓
自然语言任务
 ↓
Ollama + Qwen
 ↓
AI Planner
 ↓
Action Validator
 ↓
Robot Executor
 ↓
Robot Simulator
 ↓
World State