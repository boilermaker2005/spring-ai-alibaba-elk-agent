ELK AI Agent 是构建在 Elasticsearch + Logstash + Kibana 可观测性或日志检索体系之上的运维  Agent。

## 核心目标

User 不再需要手写复杂的 Elasticsearch Query DSL，而是：

1. 通过自然语言交互
2. 告警自动触发，

然后 Agent 自主：**查日志 → 关联上下文 → 分析原因 → 给出排查结论**。

## 能力

1. **Text-to-DSL**
   - 用户输入自然语言，Agent 自动探测相关索引的 `_mapping`，生成安全的 ES 查询语句。
2. **RAG**
    - ReAct 只能查到客观发生的事，但日志本身不会告诉它这代表什么。
    - 必须结合企业内部的：错误码表、标准处理流程、历史工单、故障复盘、近期变更记录等等。
3. **自动化告警分诊与根因分析（AIOps / Incident Triage）**
   - 当监控触发告警时，Agent 自动拉取告警前后时间窗口的错误日志、关联 `trace_id` 的上下游调用链日志。

## 基本实现思路

基于 Elasticsearch MCP Server 或自定义 Tool Calling。结合 Spring AI Alibaba 框架（ReAct），把 `list_indices`、`get_mapping`、`search`、`aggregate` 以及公司内部知识库封装成工具供大模型编排。

## 参考

- Elastic AI Assistant（Elastic Observability）
    - RAG + Tool Use（Function Calling） 架构，内部 Runbook 和历史工单准确注入上下文。
    - AI Assistant 受 Kibana 和 Elasticsearch 的角色权限体系（RBAC）管控，管理员可以在后台统一开关特定功能、限制哪些团队有权限使用或可以连接哪些模型。
- [腾讯蓝鲸智云](https://github.com/TencentBlueKing/bk-lite)
- 他人 blog 参考：
	- https://developer.aliyun.com/article/1745193
	- https://developer.aliyun.com/article/1745194
	- https://developer.aliyun.com/article/1745195
	- https://developer.aliyun.com/article/1745198
	- https://developer.aliyun.com/article/1745202
- ELK AI Agent 旧实现（`/Users/boilermaker/projects/elk-ai-agent`）

## 实现难点

1. 对于中大型微服务架构或日志体量较大的企业，线上出现故障时，往往涉及几十个微服务的日志。级联故障会产生大量告警与噪音。几百个索引、几千个字段，且命名极度混乱。Agent 如何在这其中精准定位错误？
2. 一条异常堆栈动辄几千字，一次查询返回上千条日志，若直接喂 LLM 会瞬间超上下文限制，必须预处理。如何降低 Token 成本？
3. **查询护栏（关键）**：如果 Agent 生成不带时间范围限制的全索引扫描、前导通配符模糊查询（`*error*`）或超大基数的聚合（`terms` 聚合高基数字段），可能直接把生产 ES 打到 OOM 或 CPU 100%。必须有**只读权限、强制时间窗、查询复杂度校验**机制。
4. 数据安全：业务日志里往往混杂手机号、身份证、Token、订单敏感信息。一些公司可能不想把原始日志直接传给外部云模型，往往需要前置脱敏网关或私有化部署模型。（这一条并不是该项目重点）



