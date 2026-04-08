# Enterprise AI Agent Service

面向企业内部知识管理场景的 AI Agent 智能问答后端服务。

## 项目简介

针对企业内部知识分散、员工查询效率低与多轮对话上下文丢失的问题，设计并实现集 Agent 编排、RAG 检索增强生成、多级记忆与工具调用于一体的智能问答服务，构建了从文档 ETL 入库、意图识别、混合检索、多模式 Agent 推理到质量审查的全链路闭环。

## 核心能力

- **Agent 双模式编排**：ReAct 循环推理 + Plan-and-Execute 任务分解，意图驱动动态路由，Plan 失败自动降级 ReAct，末端 Reflection Agent 做质量评分与幻觉检测
- **混合检索 + 重排**：Milvus 向量检索与自研 BM25 内存索引并行执行，RRF 融合 + CrossEncoder 重排，生成端自动引用标注
- **双层记忆系统**：Redis 滑动窗口短期记忆 + Milvus 向量长期记忆，超阈值自动 LLM 摘要压缩
- **语义缓存**：向量余弦相似度匹配 + 零依赖 n-gram 哈希回退方案，重复问题命中时跳过 LLM 调用
- **多模型路由 + 三态熔断**：优先级调度与加权随机路由，独立熔断器保障故障自动降级
- **意图识别与工具体系**：树形意图分类 + 澄清引导，热插拔工具注册中心（计算器 / 搜索 / 数据库查询）
- **文档 ETL**：PDF/TXT 多格式解析，递归语义分块
- **全链路追踪**：TraceId 贯穿全路径，Span 树结构支持耗时归因

## 技术栈

| 类别 | 技术 |
|------|------|
| Web 框架 | FastAPI、Uvicorn |
| LLM 调用 | OpenAI Python SDK（兼容 API） |
| 向量数据库 | Milvus（pymilvus） |
| 缓存 | Redis |
| 关系数据库 | PostgreSQL、SQLAlchemy 2.0 Async |
| 文档处理 | pypdf、tiktoken |
| 重排序 | sentence-transformers CrossEncoder |
| 配置 | pydantic-settings |
| 日志 | loguru |
| 部署 | Docker、Docker Compose |

## 架构

```
用户请求
  │
  ▼
FastAPI (接入层)
  │
  ├─ 意图识别 → 置信度判断 → 澄清引导 / 模式选择
  │
  ├─ Agent 编排器
  │   ├─ ReAct Agent (Thought → Action → Observation)
  │   ├─ Planner Agent (Plan → Execute → Replan)
  │   └─ Reflection Agent (质量审查 + 幻觉检测)
  │
  ├─ RAG 管道
  │   ├─ 向量检索 (Milvus)  ─┐
  │   ├─ BM25 检索 (自研)    ─┤─ RRF 融合 → CrossEncoder 重排
  │   └─ 生成 + 引用标注
  │
  ├─ 记忆系统
  │   ├─ 短期 (Redis 滑动窗口 + LLM 摘要压缩)
  │   └─ 长期 (Milvus 向量召回)
  │
  ├─ 工具系统
  │   ├─ 计算器 (AST 安全求值)
  │   ├─ 网络搜索
  │   └─ 数据库查询 (只读)
  │
  └─ 基础设施
      ├─ LLM 路由 + 三态熔断
      ├─ 语义缓存 (Redis)
      └─ 全链路追踪 (Span 树)
```

## 目录结构

```
├── app/
│   ├── main.py                     # FastAPI 入口
│   ├── config.py                   # pydantic-settings 配置
│   ├── api/routes/                 # 路由：chat / document / health
│   ├── core/
│   │   ├── agent/                  # 编排器、ReAct、Planner、Reflection
│   │   ├── rag/                    # 检索、重排、生成
│   │   ├── memory/                 # 短期/长期记忆 + 管理器
│   │   ├── intent/                 # 意图识别
│   │   └── tools/                  # 基类、注册中心、路由器、内置工具
│   ├── infrastructure/
│   │   ├── llm/                    # 模型路由 + 熔断器
│   │   ├── cache/                  # Redis + 语义缓存
│   │   ├── database/               # ORM 模型 + 异步会话
│   │   ├── vectordb/               # Milvus 管理器
│   │   └── trace/                  # 全链路追踪
│   ├── etl/                        # 解析、分块、流水线
│   └── models/                     # schemas + enums
├── requirements.txt
├── pyproject.toml
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

## 快速开始

### 本地开发

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
cp .env.example .env  # 编辑填写 OPENAI_API_KEY
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up -d --build
# 包含：app / postgres / redis / milvus / etcd / minio
```

## API

| 端点 | 方法 | 说明 |
|------|------|------|
| `/api/v1/health` | GET | 存活探针 |
| `/api/v1/health/ready` | GET | 就绪探针 |
| `/api/v1/chat` | POST | 非流式对话 |
| `/api/v1/chat/stream` | POST | SSE 流式对话 |
| `/api/v1/documents/upload` | POST | 文档上传 + ETL |
| `/api/v1/documents` | GET | 文档列表 |

## License

MIT
