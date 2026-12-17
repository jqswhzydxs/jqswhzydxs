# 只在此山中

长沙理工大学 · 计算机科学与技术本科在读

正在寻找 **Java 后端开发 / Agent 应用开发实习**，可实习 6 个月及以上。我主要做异步任务、故障恢复，以及能追溯答案依据的 Agent 应用。

**联系邮箱** · [15367805870@163.com](mailto:15367805870@163.com)

## 代表项目

### [AI-challenge · 生产与能源协同优化平台](https://github.com/jqswhzydxs/AI-challenge/tree/dev-ai)

**合作项目 · Java 后端与 AI 应用开发**

面向钢铁行业的排产与能源管理竞赛项目。我负责排产任务的可靠投递与故障接管，用 RabbitMQ、事务 Outbox 和幂等处理保证任务重投时结果只入库一次。也参与了工业诊断助手开发，用 Spring AI 实现结构化输出、证据校验和超时降级。

### [MyCoreCoder · 智能编程助手](https://github.com/jqswhzydxs/MyCoreCoder)

**个人项目 · 基于开源 CoreCoder 二次开发**

我用 FTS5 和 Chroma 实现代码库混合检索，让回答能引用具体文件和行号。用 LangGraph 和 SQLite 保存任务进度，让中断后的任务复用已完成的步骤。公开仓库提供离线演示，可以复现文件写入后发生中断的恢复过程。

### [Interview Trainer · 面试训练工具](https://github.com/jqswhzydxs/interview-trainer)

用 FastAPI 和 Vue 3 构建的本地面试训练应用，支持题库来源追溯、学习记录、复习计划和简历题单。仓库自带示例，可在本地体验。

## Java 后端实习

参与多院区医疗质量管理平台开发，做过按院区和年度动态分表、指标依赖评分与明细批量写入。实现了 17 类后台任务的异步执行、进度查询和取消，并修复了任务取消后状态被覆盖的问题。

## 常用技术

- **Java 后端** · Spring Boot、MyBatis-Plus、MySQL、Redis、RabbitMQ
- **Agent 开发** · Python、Spring AI、LangChain、LangGraph、MCP、RAG
