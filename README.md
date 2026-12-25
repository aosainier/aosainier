<div align="center">

# Hi, I'm aosainier

**Backend & AI Engineering · 专注高可靠后端架构与可评测 AI Agent 应用落地**

![Java](https://img.shields.io/badge/Java-Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI_·_LangGraph-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue_3-TypeScript-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Redis_·_RabbitMQ-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose_·_CI-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## Featured Projects

### 1. [TalkMate](https://github.com/aosainier/talkmate) · AI 沟通教练与模拟面试平台
> `Python 3.12` · `FastAPI` · `LangGraph 1.2` · `Vue 3.5` · `PostgreSQL 17 + pgvector` · `MCP` · `SSE`

- **双 LangGraph 工作流编排**：支持多意图对话教练与三路并行扇出的模拟面试 `StateGraph`（实时模式切换、追问上限/Token 预算硬闸门、自研 PostgreSQL Checkpointer 跨进程断点恢复）。
- **混合检索 RAG 与评测闭环**：6 类 53 篇父子切片（`1:3.00`），`pgvector` HNSW + GIN Okapi BM25 + RRF（`k=60`）+ BGE-Reranker；60 样本实测 **Recall@5 `95.83%` / MRR@5 `0.9153`（较纯向量 +0.1447）**。
- **防幻觉校验与记忆治理**：评分原话引用精确/滑动窗口模糊校验剔除虚构证据；长期记忆支持编辑/删除、`revision` 乐观锁防覆盖（`409`）、互斥槽位冲突覆盖与 30 天指数半衰期衰减排序。
- **文档与代码仓深挖**：PDF/DOCX 魔数校验解析、GitHub 域名白名单防 SSRF 抓仓追问、低分错题本自动归档与纯 SVG 得分趋势图。
- **链接**：[在线演示（零依赖免 Key）](https://talkmate-demo.lustrousbatch16.chatgpt.site/) · [技术难点与解决方案](https://github.com/aosainier/talkmate/blob/main/docs/technical-deep-dive.md)

### 2. [music-player](https://github.com/aosainier/music-player) · 多角色音乐流媒体与 AI 同步歌词平台
> `Java 17` · `Spring Boot 3.4` · `MySQL 8` · `Redis 7` · `RabbitMQ 4.1` · `MinIO` · `Vue 3` · `WebSocket`

- **有效播放统计与多维榜单**：事件幂等 + 5 分钟去重防刷，更新 Redis ZSet 日/周/月/新歌/飙升榜与降级重建；k6 实测 100 并发下角色缓存将 SELECT SQL/请求从约 `1.98` 降至 `0.99`。
- **可靠 AI 歌词调度与版本管理**：保留 MySQL 租约 + `Execution Token` 防覆盖基线，可选接入 MySQL Outbox + RabbitMQ 并发驱动 Python Worker 并支持阶段历史追踪、人工校对与版本回滚。
- **对象存储隔离与风控闭环**：MinIO 预签名直传 + `statObject`/魔数/`jaudiotagger` 校验 + 临时键隔离与 15 分钟预签名续播；审核/主动上下架/违规封禁解耦并同事务写入 `audit_log`。
- **推荐检索与实时协同**：融合规则加权、ItemCF 与本地 BGE 语义检索（支持自然语言生成私有主题歌单）；WebSocket + Redis Pub/Sub 一起听歌房间支持心跳 RTT 校准、断线恢复与房主顺延转移。
- **链接**：[技术难点与解决方案](https://github.com/aosainier/music-player/blob/main/docs/technical-deep-dive.md) · [压测脚本与基准](https://github.com/aosainier/music-player/blob/main/docs/benchmark/README.md)

---

## Tech Stack

| 领域 | 技术 |
| --- | --- |
| **后端服务** | Java (Spring Boot 3) · Python (FastAPI) · REST / SSE / WebSocket |
| **AI 工程** | LangGraph · RAG（pgvector + BM25 + RRF + BGE-Reranker） · MCP · 评测体系 |
| **数据与中间件** | PostgreSQL · MySQL · Redis · RabbitMQ · MinIO |
| **前端与工程化** | Vue 3 · TypeScript · Vite · Docker Compose · Nginx · GitHub Actions · k6 |
