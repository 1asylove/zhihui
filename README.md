# 「智汇」企业级智能知识中枢（RAG + AI Agent 全栈应用）

一个面向企业内部知识问答场景的**全栈 AI 应用**：**Java 业务后端 + Python AI 服务 + Vue3 前端 + Docker 部署**。支持文档上传解析、RBAC 权限管控、混合检索、RAG 流式问答、LangGraph Agent 编排、数据看板。

> 在线演示：`<部署后填入你的域名或 IP>` （如未部署，请按「快速开始」本地启动）

---

## 一、项目亮点

- **RAG 全链路工程化**：解析 → 切片 → Embedding → 向量库 → 混合检索 → 精排 → 生成 → 引用溯源
- **混合检索**：Milvus 向量召回 + MySQL ngram 全文召回，RRF 融合 + bge-reranker 精排
- **LangGraph Agent 编排**：意图识别 → 工具调用 → 结果生成，工具注册 + JWT 透传
- **SSE 流式问答**：逐 token 输出，体验接近 ChatGPT
- **五表 RBAC + JWT 鉴权**：方法级权限（@PreAuthorize），统一 401/403/404/413
- **Docker Compose 一键部署**：MySQL + Python×2 + Java + Nginx 五容器编排，阿里云 ECS 实测上线

---

## 二、架构图

```mermaid
flowchart LR
    A[Vue3 前端] --> B[Nginx]
    B --> C[Java 后端]
    C --> D[(MySQL)]
    C --> E[(Milvus)]
    C --> F[Python 向量化]
    C --> G[Python Agent]
    G --> C
```

> 如果你的 Markdown 阅读器不支持 mermaid，请看下面的文字版。

**文字版架构：**

```
浏览器 / Vue3
    │
    ▼
Nginx :80
    │
    ▼
Java 后端 :8080
    ├── MySQL 8（业务 + ngram 全文检索）
    ├── Milvus / Zilliz（向量库）
    ├── Python 向量化服务 :8000
    └── Python Agent 服务 :8100 ──► 回调 Java 后端
```

**调用链说明：**

- 前端 → Nginx → Java 后端（业务、权限、SSE 流式）
- Java ↔ Python：通过 HTTP 契约调用（vectorize / agent），JWT 透传
- Java → Milvus：向量写入 / 检索
- Java → MySQL：业务数据 + ngram 全文检索

---

## 三、技术栈

| 分类 | 技术 |
|---|---|
| 后端 | Spring Boot 3.5 + Spring Security + JWT + RBAC + MyBatis-Plus |
| 数据库 | MySQL 8（业务数据 + ngram 全文索引） |
| 向量库 | Milvus（Zilliz Cloud Serverless） |
| AI 服务 | Python FastAPI + LangGraph + httpx |
| 大模型 | 硅基流动 Qwen2.5（OpenAI 兼容）/ bge-m3 / bge-reranker-v2-m3 |
| 前端 | Vue3 + Vite（SSE 流式渲染） |
| 部署 | Docker Compose + Nginx + 阿里云 ECS |
| 工程方法 | SDD 规格驱动开发 + OpenAPI 契约 |

---

## 四、功能清单

| 模块 | 功能 |
|---|---|
| 认证 | 注册、登录、JWT 签发与校验 |
| 权限 | 五表 RBAC（用户/角色/权限/用户角色/角色权限），@PreAuthorize 方法级鉴权 |
| 文档 | 上传（txt/pdf/docx）、解析（策略模式）、切片、向量化、落库 |
| 检索 | 向量 / 全文 / 混合三种模式，RRF 融合 + Rerank 精排 |
| RAG | 非流式 `/qa/ask`、流式 `/qa/stream`（SSE），引用溯源 |
| Agent | LangGraph 三节点（意图 → 工具 → 生成），超时降级回本地 RAG |
| 会话 | 多轮会话、上下文裁剪 |
| 看板 | 文档数 / 分类统计等 |
| 部署 | Docker Compose 五容器 + Nginx 反向代理 |

---

## 五、接口说明

### Java 后端（对外）

| 方法 | 路径 | 是否需要登录 | 说明 |
|---|---|---|---|
| POST | `/auth/register` | 否 | 注册 |
| POST | `/auth/login` | 否 | 登录，返回 JWT |
| GET | `/hello` | 否 | 健康检查 |
| POST | `/documents/upload` | 是 | 上传文档（txt/pdf/docx） |
| GET | `/documents` | 是 | 文档列表（分页） |
| POST | `/documents/{id}/vectorize` | 是 | 触发向量化 |
| POST | `/search` | 是 | 检索（vector / keyword / hybrid） |
| POST | `/qa/ask` | 是 | RAG 问答（非流式） |
| POST | `/qa/stream` | 是 | RAG 问答（SSE 流式） |
| POST | `/agent/chat` | 是 | Agent 对话 |
| GET | `/sessions` | 是 | 会话列表 |
| GET | `/charts/overview` | 是 | 数据看板 |

### Python 内部服务

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/internal/health` | 健康检查 |
| POST | `/internal/vectorize` | 文本 → 向量（bge-m3，单批 ≤32 条） |
| POST | `/internal/agent/chat` | LangGraph Agent 执行（Bearer 鉴权） |

---

## 六、快速开始（本地）

### 环境

- JDK 17、Maven 3.6.3+
- Node 18+、Vue3 + Vite
- Python 3.12
- MySQL 8.x
- 可选：Docker / Docker Compose

### 1. 初始化数据库

```sql
CREATE DATABASE IF NOT EXISTS ai_kb DEFAULT CHARACTER SET utf8mb4;
-- 执行 deploy/mysql/init.sql 建表
```

### 2. 配置环境变量

复制 `application.example.properties` 为 `application.properties`，并在 IDE 环境变量中配置：

```
SILICONFLOW_API_KEY=sk-...
SPRING_DATASOURCE_PASSWORD=...
JWT_SECRET=...
MILVUS_TOKEN=...
```

> 请勿把真实密钥写进代码或提交到 Git。

### 3. 启动

```bash
# Python 向量化服务（:8000）
cd python && python -m uvicorn app.main:app --port 8000

# Python Agent 服务（:8100）
PORT=8100 python -m uvicorn app.main:app --port 8100

# Java 后端（:8080）
# 运行 AiApplication

# 前端
cd web && npm install && npm run dev
```

### 4. Docker 一键部署

```bash
cp .env.example .env   # 填入真实密钥
docker compose up -d --build
# 访问 http://localhost
```

---

## 七、项目结构

```
ai/
├── src/main/java/com/xiaohu/ai/   # Java 后端
│   ├── controller/                 # 接口层
│   ├── service/                    # 业务（parser / vector / chunk 等）
│   ├── config/                     # Security / JWT / MyBatis 配置
│   └── entity/ mapper/ dto/
├── python/app/                     # Python AI 服务
│   ├── main.py                     # 向量化 + Agent 入口
│   └── agent/                      # LangGraph 图 / 工具 / 状态
├── web/                            # Vue3 前端
├── specs/                          # SDD 规格文档
├── contracts/                      # OpenAPI 契约
├── deploy/                         # 部署相关（MySQL 初始化等）
├── docker-compose.yml
└── web/nginx.conf
```

---

## 八、关键设计

- **契约先行**：先写 OpenAPI 契约再编码，Java ↔ Python 以契约解耦、mock 先行并行开发
- **降级兜底**：Agent 超时 → 回落本地 RAG；Rerank 故障 → 回落纯 RRF
- **权限收口**：权限判定统一在 Java，Python 只透传 JWT
- **幂等写入**：向量以确定性主键 upsert，避免重复写入

---

## 九、截图 / 演示

### 智能问答（Agent 模式）

![智能问答（Agent 模式）](docs/screenshots/chat.jpg)

> 更多截图（登录、数据看板）可放在 `docs/screenshots/` 下继续补充。

---

## 十、后续规划

- [ ] 多租户支持
- [ ] 监控告警（Prometheus + Grafana）
- [ ] 评测集与回归测试
- [ ] 文档版本管理

---

## 十一、安全说明

- API Key / JWT 密钥 / DB 密码 / Milvus Token 全部通过**环境变量**注入，仓库不含真实密钥
- `.env`、`application-local.*`、`target/`、`uploads/`、`.idea/`、`web/node_modules/`、`python/.venv/` 均被 `.gitignore` 忽略
