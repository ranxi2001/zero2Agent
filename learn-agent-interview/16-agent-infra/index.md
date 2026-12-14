---
layout: default
title: Agent Infra：Runtime、Sandbox 与可靠执行
description: 拆解 Agent Runtime、状态恢复、沙箱与高并发调度
eyebrow: Agent 面试通关 / 16
---

# Agent Infra：Runtime、Sandbox 与可靠执行

Agent Demo 能完成一次工具调用，不代表它能承受 Worker 重启、网络超时和几十万等待中的任务。Agent Infra 面试真正考察的是：当模型把执行路径变得动态以后，你能否继续用分布式系统方法保证副作用、状态和资源都可控。

这一章不把 `Gateway → Queue → Worker` 当作万能架构图，而是沿着可靠性边界追问：状态写到哪里、超时后能不能重试、Kubernetes 重建 Pod 后谁来恢复业务执行。

> **真实面经信号**：岗位名称不等于只考 Agent 概念。[阿里云 Agent Infra 一面](https://www.nowcoder.com/feed/main/detail/d1fd4cd344bc4d928e708c3e69c8f59c)同时考了 Go/Java、Spring Bean、gRPC、TCP、MySQL、Redis、RAG 和项目源码；另一篇[阿里云 Agent Infra 一面](https://www.nowcoder.com/feed/main/detail/1da22ebd6e8e47f4a775cae00f09ced0)考了缓存系统、并发编程与快速排序。准备这类岗位时，Runtime 设计和传统后端底座缺一不可。

---

## Q：一次 Agent 请求的完整执行链路是什么？

> 来源：[字节跳动 Agent 后端开发业务终面](https://www.nowcoder.com/feed/main/detail/1dd33c4b7bda453a82f7d645bde7f3ff) / [阿里控股 Agent Infra 二面](https://www.nowcoder.com/feed/main/detail/627844d5923149b6ac46a631b2b41d5a) / Agent Runtime 完整管线设计高频题【字节火山引擎 Managed Agent 一面同题】【阿里 Agent Infra 一面题库同题】【[深信服Agent开发实习生一面二面，长时间被吊着，最终被横向掉了](https://www.nowcoder.com/feed/main/detail/14b2c379ae434062a009aefea9fc5df9)追问：处理流程可以讲一下吗？整体链路是怎样的？】【[百度Agent一面](https://www.nowcoder.com/feed/main/detail/72858aade19d443facc870fea8bb134f)追问：如果问某上市公司去年毛利率下降，Agent 收到 Prompt 后的完整流程是什么？】；本轮追问：一个用户请求进入系统后，Skill 的完整诊断流程是什么？（[本轮追问](https://www.nowcoder.com/discuss/926528416512315392)）；[本轮来源](https://www.nowcoder.com/discuss/927597050630270976)；本轮追问：介绍一下 AI 问数平台的整体架构和链路。（[本轮追问](https://www.nowcoder.com/feed/main/detail/14fe3975c0464b02bb58b24be1b63a21)）；[本轮来源](https://www.nowcoder.com/feed/main/detail/77660a0c109d42f89001980a8f94c1a6)；本轮追问：工具执行器这块能不能再展开讲一下？（[本轮追问](https://www.nowcoder.com/feed/main/detail/bb8c28105f364770b57ff5eb5649cc60)）；本轮追问：从用户上传视频到最终拿到分析结果，完整链路是什么？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)）；本轮追问：DeepAgents 的结构是怎么样的？它的主流程和核心部分是什么？（[本轮追问](https://www.nowcoder.com/feed/main/detail/fbd28b541e1b4f498a58e84efb7314cf)）；[淘天AI应用开发二面](https://www.nowcoder.com/feed/main/detail/d5d1f688dae5496abbce783aa28d6731)；[阿里云一面](https://www.nowcoder.com/feed/main/detail/ceade00d742046d0bef6bee7fe7a7aad)；[虾皮agent开发一面](https://www.nowcoder.com/feed/main/detail/4d4b1c6d952942cea43417678fe5ea53)；[美团一面全栈开发日常实习面经](https://www.nowcoder.com/feed/main/detail/95e9fc44397d4118ba3946ef0d33b6da)；[美团Agent一面凉经](https://www.nowcoder.com/feed/main/detail/18fa4134edb14e8c901787ee5cd33ace)；[虾皮秋招 研发工程师](https://www.nowcoder.com/feed/main/detail/dcb2bf1c6b7c4b6a9f4c095ba9329bce)；[字节内部跨转-飞书基建二面](https://www.nowcoder.com/feed/main/detail/7e53073808f94e8790ab0d1dfd1a7841)；[海康威视 9.12 Agent开发 线下一面](https://www.nowcoder.com/feed/main/detail/d9ffae547f2049eca64e49e0085701bf)；[水滴AI全栈一面](https://www.nowcoder.com/feed/main/detail/ae70e9823b9f40cead0f8016b949b7c2)；[携程agent一面](https://www.nowcoder.com/feed/main/detail/9f492f65706f42ed85ecc2d294690638)；[微店ai全栈一面](https://www.nowcoder.com/discuss/940646573107650560)；[网易互娱｜AI应用开发实习一面](https://www.nowcoder.com/feed/main/detail/2d982457b8b94da09fab383e275de93d)；[字节跳动 后端 Agent 一面](https://www.nowcoder.com/feed/main/detail/6f9d862d77ec4284a05d07d3ec3cc92e)；[百度 一面](https://www.nowcoder.com/feed/main/detail/74481a7b176142a188400c93f598aea7)；[华为 后训练与强化学习实习一面](https://www.nowcoder.com/feed/main/detail/bd8dc3f838c541bfbf8c5689f2fc2bac)；[小天才 AI 应用工程师（穿戴）一面](https://www.nowcoder.com/discuss/943115023751053312)；[网易云音乐 全栈开发一面](https://www.nowcoder.com/discuss/944165886930309120)；[快手 AI 全栈开发一面](https://www.nowcoder.com/discuss/942822898094428160)；[新凯来面试](https://www.nowcoder.com/feed/main/detail/6d2f788fc8e04992ad371645235058fa)；[虾皮 SSC 研发实习一面](https://www.nowcoder.com/feed/main/detail/d36f2085c11d4a188fbff35bc89f48d0)；[未注明公司 AI 开发实习面试](https://www.nowcoder.com/feed/main/detail/75553ff2dea9406ab30a5bfc863da213)；[字节跳动飞书一面](https://www.nowcoder.com/feed/main/detail/aa8cc4a7185b48d49ba092932aaa782a)；[字节跳动 Agent 开发一面](https://www.nowcoder.com/feed/main/detail/969f6111a30e477ca30e1823b1a399e7)

**新手答**：“用户请求模型，模型调用工具，拿到结果后继续推理。”

**高手答**：

```text
1. Gateway 完成身份、租户、限流和请求幂等校验
2. Control Plane 创建 Run，持久化初始状态和版本快照
3. Scheduler 发放带 lease 的下一步任务
4. Worker 装配 Context，调用模型并持久化响应或 Tool Call
5. Policy 层校验工具、参数、权限、预算和审批要求
6. Tool Runtime 以 execution_id 执行动作
7. 结果进入 SUCCEEDED、FAILED 或 UNKNOWN，并写入事件日志
8. 状态机决定继续、降级、等待、补偿或结束
9. 全链路记录 Trace、成本、版本和审计信息
```

这里记录的是模型响应和结构化决策，不依赖保存模型私有推理过程。Run 还要有最大步骤、总 Deadline、Token/Cost Budget 和取消传播，防止模型循环无限消耗资源。

**追问补充**：路由先做意图识别、会话状态和权限校验，再从 Skill 注册表按能力、参数 schema、版本和租户策略选择 Skill；执行前校验参数并记录 trace。技术问题进入 RAG 时，先改写 query，做权限过滤和向量、关键词等召回，合并去重后重排，取带来源的片段拼入上下文，模型生成答案并校验引用，最后返回结果和审计信息。

**追问补充**：链路应按任务组合能力，不是把所有组件固定串起来：若 AC 自动机用于精确词表匹配，它与向量语义召回职责不同，不能代替权限校验或语义安全判断；路由器再按任务、预算和能力选模型/Agent。网页生成可将需求、页面方案、代码、沙箱预览和测试作为示例阶段，测试通过后再经发布授权门禁；这些是工程选型，不是所有 Agent 的必经流程。

**追问补充**：区分覆盖整段对话的 Session、一次用户交互的 Turn 和可以重放的一步 Step。例如收到生成日报的消息，先固定过去 24 小时的起止点，再查数、校验、渲染 HTML、发送。每一步用运行 ID、步骤 ID 和工具调用 ID 串起产物与回执，恢复时不重新计算时间窗。

**差距在哪**：新手只描述模型循环，高手能指出接入幂等、租约、策略门禁、状态提交和退出条件。

---

## Q：为什么需要 Checkpoint，恢复时从哪里继续？

> 来源：长任务恢复与状态管理高频题 / [字节数据平台 Agent 一面](https://www.nowcoder.com/feed/main/detail/f5f840632a19417b91b8987762427a6a) / [MINISO Agent 开发实习一面](https://www.nowcoder.com/feed/main/detail/f844a4ac20be44bc9b3f756bd0ebb84c) / [哔哩哔哩秋招一面](https://www.nowcoder.com/feed/main/detail/87eadf9db3b14bb6912064ee79267c30)【阿里 Agent Infra 一面题库同题：状态管理、Checkpoint 与保存时机】【[拼多多 - Agent 开发岗（工程化 + 数据库）](https://www.nowcoder.com/discuss/926273867092430848)追问：断点恢复（服务重启后加载未完成状态）？】【[深圳tuitti视界之外实习一面](https://www.nowcoder.com/feed/main/detail/9b1329caf4b64389a0ab666585bda045)追问：这时候你是怎样恢复图的运行状态的？】；本轮追问：视频级 Checkpoint 和目标级 Checkpoint 为什么要分开？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)）；[恒生电子技术岗ai面](https://www.nowcoder.com/feed/main/detail/49a60657cf63400897542e731c3feae4)；[快手大模型agent研发一面](https://www.nowcoder.com/discuss/932315325276618752)；本轮追问：为什么需要用户授权？中断以后怎样继续任务，保存了哪些状态？Agent 自己有没有记录执行状态？（[度小满 AI 全栈二面](https://www.nowcoder.com/discuss/931952631340077056)）；本轮追问：编码项目的正式文件如何保存？实例销毁后怎样继续使用？（[9.15科大讯飞AI应用一面](https://www.nowcoder.com/feed/main/detail/aece93373f9c47ea95c831aef6471886)）；[快手二面](https://www.nowcoder.com/feed/main/detail/2e044b336930429a9667909a27026382)；[0924恒生电子｜AI 应用开发工程师 ｜AI面](https://www.nowcoder.com/feed/main/detail/5e0a75e9cf4941a9861b1948fb7f4e60)；[虾皮 SSC 研发实习一面](https://www.nowcoder.com/feed/main/detail/d36f2085c11d4a188fbff35bc89f48d0)；[大疆 AI 全栈开发一面](https://www.nowcoder.com/feed/main/detail/3f358c64eb5a4daaab07071e14a91bf1)；[绿盟 AI 研发一、二面](https://www.nowcoder.com/feed/main/detail/02005c06ed934bd293e40eda31517b4b)

**新手答**：“每一步保存消息，Pod 挂了以后读取最后一条继续执行。”

**高手答**：

我会区分三类持久化数据：

| 数据 | 作用 | 典型内容 |
|------|------|---------|
| 事件日志 | 记录已经发生的事实 | 状态转换、模型响应、Tool 执行状态 |
| Checkpoint | 加速恢复 | 当前 Step、Context 引用、Budget、版本 |
| 副作用记录 | 去重和对账 | `execution_id`、下游请求 ID、结果摘要 |

Checkpoint 应围绕一致性边界保存，而不是机械地“每轮保存一次”。模型已经产生 Tool Call、工具即将分发、工具结果提交、进入人工等待，都是重要边界。

恢复时先取得 Run 的新 lease，加载最近 Checkpoint，再重放后续事件，最后检查未决 Tool Call。只有状态明确为未执行且重试安全时才继续；如果外部操作可能成功但结果未落库，应进入 `UNKNOWN`，通过下游幂等查询或对账确认，不能直接重放。

Worker 中断时还要验证 Checkpoint 之后的事件是否完整、Artifact 是否已原子提交、原 Worker 的 lease 是否失效。失败点重试不是从某个函数行号继续，而是从最近的**可验证业务边界**重建输入；过期 Worker 晚到的结果必须被 fencing token 或状态版本拒绝。


恢复前还要校验用户授权、租约和权限是否仍有效，不能仅凭 Checkpoint 自动继续。正式代码、配置和产物应提交到 Git、对象存储或持久化工作区，Checkpoint 只保存版本、路径和校验信息；实例销毁后按这些引用重新挂载或拉取。

**追问补充**：Checkpoint 不应覆盖业务系统的最新事实，而应保存图执行上下文和业务状态版本。恢复时比较版本：若业务状态已被人工或其他流程更新，应以业务源数据为准，重新计算待执行节点；若只是字段兼容问题，则通过迁移或补偿事件恢复，并记录冲突结果，避免旧快照覆盖新状态。

**追问补充**：内存工作集只代表执行中的候选状态。提交时按预期版本写入状态和已完成步骤，再刷新缓存。宕机后以最后已提交版本为准，逐个核对快照之后的工具回执，不能简单选择时间戳更新的副本。

**差距在哪**：新手把 Checkpoint 当消息快照，高手能处理快照之后的事件、并发恢复和不确定副作用。

---

## Q：如果让你设计一个 Agent Runtime，你会怎么拆？

> 来源：Agent Infra / 平台工程系统设计高频题 / [字节中国交易与广告 AI 应用开发一面](https://www.nowcoder.com/feed/main/detail/b34f6902e8544fe2953696ed52e49dba)【阿里 Agent Infra 一面题库追问：Runtime 定义、Framework 边界与无状态 Worker】【[百度 - Agent 研发岗（架构方向）](https://www.nowcoder.com/discuss/926273622006665216)追问：通用 Agent Runtime（兼容多种大模型）如何设计？】；本轮追问：为什么要独立设计一套 runtime，而不是直接以 skill 的形式集成在别人的 agent 上？（[本轮追问](https://www.nowcoder.com/feed/main/detail/77660a0c109d42f89001980a8f94c1a6)）；本轮追问：如果让你设计多个Agent交互完成工作，你怎么设计？（[本轮追问](https://www.nowcoder.com/feed/main/detail/b3ca025c64914a259b878ede711b6aed)）；本轮追问：Agent Runtime是什么？（[本轮追问](https://www.nowcoder.com/feed/main/detail/cd9443129c2a4b05ad4e6b630bf46ad6)）；本轮追问：如果业务方只提供服务目标和流量意图，由 Agent 全面托管后续操作，你会如何设计这套系统？（[9.21 蚂蚁二面](https://www.nowcoder.com/feed/main/detail/52b419448b854e24bbdf41ca9e6ffe06)）；本轮追问：如果让你设计一个通用Agent Runtime，兼容多个模型厂商，怎么抽象？（[百度Agent二面，不看简历不问八股](https://www.nowcoder.com/feed/main/detail/c7f00d0e48aa4017911b46ed928d15f3)）；本轮追问：你如何理解 Agent 运行治理/编排引擎？（[度小满一面](https://www.nowcoder.com/feed/main/detail/41baab8c631647568203ebfaf3898574)）；本轮追问：如果让你设计一个“多屏互动Agent”，协调仪表盘、中控、HUD，你会怎么做？（[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)）；本轮追问：第一个实习中的 Agent Harness 服务什么场景，Runtime、Workflow 和 Node 如何分层？（[9.15科大讯飞AI应用一面](https://www.nowcoder.com/feed/main/detail/aece93373f9c47ea95c831aef6471886)）；本轮追问：Runtime 适配时，事件是怎么适配的？ / 除了事件，Runtime 还需要适配什么？（[快手大模型agent研发一面](https://www.nowcoder.com/discuss/932315325276618752)）；[字节 Agent 日常一面](https://www.nowcoder.com/feed/main/detail/0ee160a2d38f4b5daaf1965cf975a8f0)；[10.21小红书一面面经](https://www.nowcoder.com/feed/main/detail/bab2ccabb366403492901c712278329e)

**新手答**：“接入 LLM，再提供工具、Memory 和日志，最后部署到 Kubernetes。”

**高手答**：

我会先把一次 Agent Run 建模为**可能暂停和恢复的有状态执行**，再拆成管理面、控制面和执行面：

```text
Management Plane：Agent/Tool/Skill 注册、版本、发布与租户配置
Control Plane：状态机、租约、调度、超时、配额与恢复
Execution Plane：LLM Worker、Tool Worker、Sandbox
Data Plane：Run State、事件日志、Checkpoint、Artifact、Memory
Observability：Trace、Metrics、Logs、Eval、Cost、Audit
```

Runtime 不应依赖某个 Worker 的本地内存。每次状态转换都带版本号，Worker 通过 lease 领取任务，提交结果时检查 lease 和状态版本，避免过期 Worker 覆盖新结果。暂停等待人工审批时释放 Worker，审批事件到达后再唤醒任务。

LangChain、LangGraph 等 Framework 主要提供 Agent/Graph 的开发抽象；Runtime 负责租约、持久化、恢复、隔离、配额和跨 Framework 的执行治理。两者可以集成，但不能把“Graph 能表达状态”误认为“平台已经具备生产运行语义”。

生产目标通常是 **at-least-once 调度 + 幂等副作用**，而不是轻易承诺 exactly-once。还要为每个 Run 固定模型、Prompt、Tool 和策略版本，否则恢复后可能在另一套行为定义上继续执行。

取消也是一次并发状态转换，不是发一个中断信号就结束。Runtime 先持久化 `CANCEL_REQUESTED`，停止派发新 Step，再把取消传播到模型、Tool 和 Sandbox。完成结果与取消同时到达时，用状态版本和明确的转换表决定胜者；过期 Worker 的迟到结果只可审计，不能覆盖终态。

对发送消息、付款、写外部系统等不可逆副作用，取消只能阻止尚未发生的动作；已分发但结果未知的进入 `UNKNOWN`，通过幂等查询、对账或补偿收敛。最终给用户的结果应区分“已取消且无副作用”、“部分完成”和“结果待确认”，并保留已完成步骤的证据。


若业务只给目标和流量意图，Runtime需增加意图解析、计划生成、策略审批与可回滚执行；多模型通过统一消息、工具调用和流式事件协议接入，适配器屏蔽厂商差异。编排层用状态机或DAG协调多Agent，按能力路由并校验权限；多屏场景以设备能力注册和事件总线同步仪表盘、中控、HUD，关键动作保留人工确认。


实习中的 Harness 可理解为包住一次模型或工具调用的执行适配层，统一注入上下文、重试、超时、鉴权和追踪。Runtime 管生命周期与恢复，Workflow 表达业务编排和依赖，Node 是可重试的原子步骤。事件适配器把厂商回调映射为统一事件，保留 run/step 标识、顺序、错误和幂等键；还需适配模型协议、工具接口、状态存储、权限、沙箱及观测数据。

**差距在哪**：新手罗列组件，高手先定义执行语义，再说明状态所有权、并发控制和版本边界。

---

## Q：Tool 已成功但 Runtime 在写状态前宕机，如何避免重复副作用？

> 来源：分布式幂等与部分失败高频题【[多益三面](https://www.nowcoder.com/discuss/922801355649974272)同题】【阿里 Agent Infra 一面题库同题：幂等、Exactly Once 与 Tool 部分成功】【[字节agent一面](https://www.nowcoder.com/feed/main/detail/612a1c20eea744a288b142f5b43f57e1)追问：Agent 超时重复下单是高风险问题，你们怎么实现幂等避免重复操作？】【[阿里边缘bu 秋招一面 （已过）](https://www.nowcoder.com/feed/main/detail/bdebbb6088b6405e9eb2bd2c345acb6e)追问：如果工具调用成功，但 Redis Checkpoint 写入失败，系统如何恢复并避免重复执行？】；本轮追问：客户端请求创建 AI 摘要任务发生超时，但服务端实际上已经完成入库；客户端重试后，如何避免重复创建任务或重复扣费？（[9.14小红书 PE（产品工程师/全栈方向--实习）二面 (流程泡到9.21挂)](https://www.nowcoder.com/discuss/929891805049421824)）；[启元机器人 机器人软件平台开发](https://www.nowcoder.com/feed/main/detail/c01e635722d14d30b075667f721e56ff)；[字节跳动 AI 全栈面试](https://www.nowcoder.com/discuss/942897472391684096)；[小厂AI应用开发面试](https://www.nowcoder.com/feed/main/detail/c9dd06bab88247348a5c42fd89646f3b)；[B-up 多模态 Agent 实习一面](https://www.nowcoder.com/feed/main/detail/92181e7f3e35406a90809e52ea8b3004)；[大疆 AI 全栈开发一面](https://www.nowcoder.com/feed/main/detail/3f358c64eb5a4daaab07071e14a91bf1)

**新手答**：“给 Tool Call 加一个唯一 ID，恢复时查数据库。”

**高手答**：

唯一 ID 只有被副作用边界识别才有价值。我会为逻辑动作生成稳定的 `execution_id`，重试时保持不变，并优先把它传给下游作为幂等键：

```text
PENDING → DISPATCHED → RUNNING → SUCCEEDED
                              ├→ FAILED
                              └→ UNKNOWN
```

- 下游支持幂等键：重复请求返回同一业务结果；
- 同一数据库内：用唯一约束、事务或 Transactional Outbox；
- 下游支持查询：按业务键查询并对账；
- 下游既不幂等也不可查询：超时后标记 `UNKNOWN`，交由人工确认或补偿流程。

对支付、发消息、删除资源等操作还应增加审批、操作分级和审计。Saga 补偿也不等于回滚，补偿本身可能失败并且必须幂等。

**差距在哪**：新手只说“去重”，高手知道最危险的是执行结果未知，并能按下游能力选择事务、对账或人工介入。

---

## Q：Agent Sandbox 解决什么问题，为什么容器不一定够？

> 来源：[荣耀 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/60ab2e3a45074b7391199acb9b5c6ca3) / [百度 AI Infra 面经](https://www.nowcoder.com/feed/main/detail/436228d68ccb4ec78d08644bc9227dec) / [互联网金融 Agent 开发三面](https://www.nowcoder.com/feed/main/detail/88c55ee65af04ac98c218b9d17c47a71) / 代码执行与隔离设计高频题【阿里 Agent Infra 一面题库追问：隔离选型、资源约束与委托身份】；本轮追问：一个需求直接由Agent交付有什么问题？（[本轮追问](https://www.nowcoder.com/feed/main/detail/beae35cec366487a918abee5421216f2)）；[9.15科大讯飞AI应用一面](https://www.nowcoder.com/feed/main/detail/aece93373f9c47ea95c831aef6471886)；[快手 AI 全栈开发 面经](https://www.nowcoder.com/feed/main/detail/b65f5ee779b34f1399be9d97bbae3937)；[蚂蚁 Agent 一面](https://www.nowcoder.com/feed/main/detail/3b05460868c7429193e93f8d09f62794)；[小米 技术一面](https://www.nowcoder.com/feed/main/detail/0ab2c08a8f934009b7ff0a958eea0954)；[科大讯飞二面](https://www.nowcoder.com/feed/main/detail/f42d0f8b3a264cb98bd07e55dc1a9e78)

**新手答**：“Docker 有 Namespace 和 Cgroup，可以安全运行模型生成的代码。”

**高手答**：

Sandbox 运行的是不可信代码，目标不只是限制 CPU 和内存，还要控制文件系统、网络、系统调用、凭据、进程树、磁盘和执行时间。容器共享宿主机内核，隔离强度取决于 user namespace、capabilities、seccomp、SELinux/AppArmor 和宿主配置，不能把“用了 Docker”直接等同于安全。

| 场景 | 可选隔离 | 主要代价 |
|------|---------|---------|
| 内部只读工具 | 加固容器 | 隔离较轻，启动快 |
| 多租户代码执行 | gVisor / Kata | 兼容性或启动开销 |
| 高风险不可信代码 | MicroVM | 镜像、池化和运维成本 |

无论采用哪种方案，都应使用短期身份、只读根文件系统、默认拒绝网络、资源上限和硬 Deadline。复用预热 Sandbox 可以降低冷启动，但必须证明租户间文件、进程、缓存和凭据已经清理；高风险任务更适合一次性销毁环境。

当 Agent 代表用户调用外部系统时，Runtime 应把已认证用户映射为短期、限定 audience/scope 的委托凭证，并在受控传输层注入；长期密钥、刷新令牌和授权决策不能进入 Prompt。模型只提出 Tool Call，Runtime 仍要按用户、租户、工具和资源重新做 AuthZ，高风险操作再绑定审批范围与审计记录。

进程地址空间隔离只能阻止普通进程直接读取彼此内存，不等于完整安全边界；容器仍要面对共享内核、错误授权和网络外泄等攻击面。Namespace 负责隔离“看见什么”，Cgroup 负责约束“能用多少”，两者也都不能替代系统调用和身份权限控制。

隔离单元要与信任边界对齐：高风险且不可信的代码通常按 Run 或 Task 创建一次性 Sandbox，不因为属于同一用户就复用全部环境。若为了性能按用户或租户复用预热实例，必须将工作区、进程树、网络、凭证和资源计量继续按 Task 分区，并在复用前执行可验证的清理。

**追问补充**：远程沙箱可统一运行环境、配额、审计与回收，减少客户端必须安装和维护的执行依赖；代价是网络延迟、离线能力下降及数据进入远端的治理要求。它把信任边界移到了远端执行基础设施，并不自动比本地更安全，仍须验证租户隔离、凭证注入和宿主防护。

**差距在哪**：新手只比较容器技术名称，高手从威胁模型、信任等级和清理边界选择隔离方案。

---

## Q：如何让 Agent 执行过程可观测、可调试？

> 来源：[9.7 百度 agent开发日常实习面经](https://www.nowcoder.com/feed/main/detail/bb8c28105f364770b57ff5eb5649cc60)；本轮追问：如何利用可观测链路定位首 Token 延迟、工具调用错误等问题？（[字节 aime 一面 9.10](https://www.nowcoder.com/feed/main/detail/ed5e9d17f26e489da94afbf1241b885e)）；[虾皮agent开发一面](https://www.nowcoder.com/feed/main/detail/4d4b1c6d952942cea43417678fe5ea53)；[模思智能（Moss）多模态voice相关测评](https://www.nowcoder.com/feed/main/detail/f37ffb0525d6404b986e24f97225e909)；[秋招-字节跳动-抖音电商-Agent开发一/二/三面](https://www.nowcoder.com/discuss/937314680270311424)；[小米 技术一面](https://www.nowcoder.com/feed/main/detail/0ab2c08a8f934009b7ff0a958eea0954)；[视源股份 应用开发工程师一面](https://www.nowcoder.com/feed/main/detail/f2233c6940df4b42b818db288d59c232)

**新手答**：展示当前步骤、工具调用、状态和进度，而不是只返回最终答案。

**高手答**：

Runtime 为每次 run 生成 trace/span，记录计划版本、状态迁移、模型请求摘要、工具入参脱敏结果和耗时；通过 SSE/WebSocket 推送进度，前端区分 RUNNING、WAITING、BLOCKED 和 UNKNOWN。支持按 run 回放、日志检索和成本统计，敏感内容做 ACL 与脱敏，避免把内部提示词无条件暴露。


排查时沿 trace 的时间线拆分排队、首字节/首 Token、生成和工具等待等 span，比较模型端与网关时间；工具 span 记录请求/响应摘要、状态码、超时、重试和 trace_id，按错误类型回放入参，区分工具失败、解析失败与模型误用。

**追问补充**：除记录事件外，还要定义进度与错误收敛信号：每次工具调用都更新待办、已验证假设和剩余搜索空间；若候选方案或错误位置持续减少，才算有效推进。任务、调用、输入输出摘要和状态变更需持久化，便于故障恢复、重放审计、跨请求关联及比较不同策略。

**追问补充**：工具调用要设连接/读取超时与总 Deadline，并传播取消；但客户端超时不证明服务端已停止，更不证明写操作未发生。gRPC 也要求服务端自行停止已派生的工作。（[Deadline 官方说明](https://grpc.io/docs/guides/deadlines/)）有副作用的结果不确定时先标 UNKNOWN、按执行ID查状态或对账，再决定重试。并发用有界队列和背压控制，分开监控排队、执行、占用及超时；拥塞变慢不能直接诊断为死锁。

**差距在哪**：考察运行时事件模型、可观测性和信息安全。

---


## Q：如何支撑几十万并发 Agent Task，并把它观测清楚？

> 来源：高并发调度与 Agent Observability 高频题 / [顺极 Agent 开发二面](https://www.nowcoder.com/feed/main/detail/93a26b84a6634558b7228bf350c709b5) / [中国电信风控 Agent 二面](https://www.nowcoder.com/feed/main/detail/22e18a3d20734429aec41b37744beadc) / [互联网金融 Agent 开发三面](https://www.nowcoder.com/feed/main/detail/88c55ee65af04ac98c218b9d17c47a71) / [百度 Agent 一面](https://www.nowcoder.com/feed/main/detail/53542e2dcfd44b1d84b0ae55b4fc1b35)【阿里 Agent Infra 一面题库同题：MQ、背压、多租户、Scheduler 与 Worker 拆分】【[拼多多 - Agent 开发岗（工程化 + 数据库）](https://www.nowcoder.com/discuss/926273867092430848)追问：长耗时 Agent 的资源占用及并发优化？】；[网易互娱 AI应用开发 日常实习](https://www.nowcoder.com/feed/main/detail/683ffea1ead24f8d8539f6bab3b7b361)

**新手答**：“用 MQ 解耦，再水平扩容 Worker，接入日志、指标和链路追踪。”

**高手答**：

我会先澄清“几十万并发”是活跃会话、等待任务还是同时计算，并给出到达率、平均步骤数、各阶段耗时和 SLO。大量 Run 可能在等待 LLM、Tool 或人工事件，不能都占用 Worker。

控制面按租户、优先级和资源类型分队列；用 visibility timeout/lease、ack、DLQ 和毒任务隔离保证消费；用 weighted fair scheduling、并发配额和 admission control 防止大租户挤占资源；对 LLM、GPU 和外部 Tool 分别实施背压，而不是只按 CPU 扩容。

全量开放前还要把模型分层和成本预算放进准入：简单步骤走低成本模型，复杂或高风险步骤才升级；Run、租户和平台分别设置 Token、金额、并发和 Deadline 上限。容量规划用到达率、各资源阶段服务时间和长尾分布估算，不能把“sub-agent 最多开几个”写成固定常数。容器 CPU/内存水位、GPU/KV 容量、模型配额和外部 Tool 限流必须分别观测，哪个先饱和就在哪一层背压。

Sandbox 容量要单独建模：区分冷启动、预热池、活跃执行和回收中实例，按租户与风险等级设并发配额。扩容信号不只看队列长度，还要看队列等待时间、启动耗时、CPU/内存/磁盘水位和回收失败率。预热复用必须先验证文件、进程、缓存和凭证已清理，否则优先牺牲冷启动时延而保持一次性隔离。

一个 Run 是根 Trace，模型、检索、工具、Sandbox 和状态提交是 Span。核心指标包括任务语义成功率、基础设施失败率、队列等待、端到端延迟、步骤数、Token/Cost 和 `UNKNOWN` 副作用数。Prompt、Tool 参数和结果可能包含隐私，必须脱敏、采样、分级存储和审计，不能直接放进高基数 Metrics Label。

**追问补充**：大模型 API 客户端可按租户、模型和供应商设置并发信号量与令牌桶限流，配合请求超时、指数退避加抖动、熔断和配额；仅对可安全重试的请求重试，并记录限流、排队、重试和最终失败原因。

**差距在哪**：新手会画 Queue + Worker，高手先定义负载模型，并同时处理公平性、下游瓶颈和可观测数据治理。

---

## Q：Agent 工作流框架中的节点抽象如何设计？

> 来源：[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/724b6bc0f02b42e58ff7397be51df3b5)；[快手ai全栈一面](https://www.nowcoder.com/discuss/939918937486016512)；[Awaken AI Agent 一面](https://www.nowcoder.com/discuss/943194203725570048)；[OPPO Agent 一面](https://www.nowcoder.com/feed/main/detail/1bee89abbd3d4e3fbf0fe535f0a8ff91)；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)；[米哈游 Agent 方向一面](https://www.nowcoder.com/feed/main/detail/925738d51a77467d9f546aec46de588a)

**新手答**：“节点通常把一个独立步骤封装起来，定义输入、处理逻辑和输出，再由工作流编排节点之间的执行顺序。”

**高手答**：

节点抽象应把“可执行能力”与“编排关系”分开：节点声明输入输出 Schema、配置、依赖和执行入口，运行时接收受控上下文并返回结构化结果、状态与错误；工作流层负责串并行、条件分支、循环、暂停恢复和状态持久化。工程上要明确超时、取消、重试、幂等和副作用边界，外部写操作最好使用幂等键或补偿机制，避免重试造成重复扣款、重复发信等问题。节点还应统一日志、trace、指标和敏感数据脱敏，并在运行前后做 Schema 校验。验证可覆盖单节点契约测试、失败注入、恢复测试和端到端回放。强类型接口提升可观测性与可维护性，但会降低动态探索能力；过度通用的上下文则易产生隐式依赖，因此应限制可写状态并显式声明依赖。

**追问补充**：架构模式可以显式配置为模型决策、工具执行和终止判断的子图，注册新节点时同时注册输入输出和权限契约。以 LangGraph 为例，StateGraph 用 state、node、edge 定义工作流，经 compile 后才能 invoke/stream；条件边、Send 或 Command 可表达不同路由，但不是任意运行中改图的无条件承诺。（[Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)）无匹配模板时应重新构建并校验受控图，或明确返回能力缺口，不能静默放宽权限。

**差距在哪**：浅层回答只描述“输入—处理—输出”，而面试官更关注节点契约、状态与副作用、失败恢复、可观测性，以及灵活性和可维护性之间的取舍。

---

## Q：Kubernetes Pod/Deployment 从提交到就绪经历哪些控制链路？

> 来源：[百度 AI Infra 校招面经](https://www.nowcoder.com/feed/main/detail/436228d68ccb4ec78d08644bc9227dec) / [虾皮 AI Infra 实习一面](https://www.nowcoder.com/feed/main/detail/e610f57cfd3548cd96a27d92e2f8b25e) / [虾皮 AI Infra 实习二面](https://www.nowcoder.com/feed/main/detail/62b9123e4b7f497285e7d6f68844cdd6) / [字节社招一面](https://www.nowcoder.com/feed/main/detail/a385d6cc457d47c99c03cb8ea752ab89)【阿里 Agent Infra 一面题库追问：Kubernetes Scheduler 基本调度流程】

**新手答**：“请求交给 API Server，Scheduler 选节点，Kubelet 拉起容器。”

**高手答**：

客户端请求先经过 API Server 的鉴权、准入和校验，再持久化到 etcd。Deployment Controller 通过 watch/Informer 观察期望状态并创建 ReplicaSet，ReplicaSet 再创建 Pod。Scheduler 为未绑定 Pod 做过滤、评分并写入节点绑定；目标节点上的 Kubelet 调用 CRI 拉镜像和启动容器，按声明协调 CSI 存储与 CNI 网络。探针通过后 Pod 才 Ready，Service 对应的 EndpointSlice 随之更新。

这是一组异步、最终一致的 Reconcile，不是一条同步 RPC。CSI、CNI 的具体调用位置还受运行时、插件和 Kubernetes 版本影响，回答时应说明组件责任，不硬背一条固定时序。

**差距在哪**：新手背组件顺序，高手能讲清对象所有权、watch/reconcile、调度绑定与数据面就绪的边界。

---

## Q：Ray 的核心调度链路是什么，节点 OOM 或上游故障后如何恢复？

> 来源：[虾皮 AI Infra 实习一面](https://www.nowcoder.com/feed/main/detail/e610f57cfd3548cd96a27d92e2f8b25e) / [虾皮 AI Infra 实习二面](https://www.nowcoder.com/feed/main/detail/62b9123e4b7f497285e7d6f68844cdd6)；本轮追问：讲一下 Ray 的节点如何通信的？（[本轮追问](https://www.nowcoder.com/feed/main/detail/945e5869249d4f4b86d4b6460f4486dd)）

**新手答**：“Ray 会把任务调度到其他节点，失败后自动重试。”

**高手答**：

Driver 提交 Task/Actor，Raylet 按资源和放置约束调度 Worker，GCS 保存集群控制元数据，对象通过分布式 Object Store 传递。节点故障后，普通 Task 是否重试取决于 `max_retries` 等配置；丢失对象只有在 lineage 仍可用、生产任务可重放等条件满足时才能重建。Actor、应用状态和外部副作用另有生命周期，不能承诺透明恢复。

节点内存紧张时，Ray 的 Memory Monitor 可能终止 Worker，但选择和重试策略具有版本边界。Agent Tool 写库、发消息等副作用仍需业务幂等，不能把 Ray 重试当成 exactly-once。

**差距在哪**：新手把框架重试等同于恢复，高手会逐一检查任务、对象、Actor 和外部副作用的可重建条件。

---

## Q：Agentic RL 的 Rollout、Training 与推理引擎如何编排？

> 来源：[AI Infra 实习面经](https://www.nowcoder.com/feed/main/detail/166e576d5afa4a298cf9492ed51bed04)；本轮追问：VERL基于什么框架实现？底层训练和推理引擎是什么？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；[StepFun（阶跃星辰） AI 评测算法 一面](https://www.nowcoder.com/feed/main/detail/68924c2475314c068f0bb31dc2b2a732)

**新手答**：“推理引擎生成轨迹，训练器算奖励并更新模型，然后同步权重。”

**高手答**：

系统通常包含 Actor/Learner、Rollout Engine、Reference Policy、Reward，以及算法需要时的 Critic。调度器把 Prompt 分发给 Rollout，轨迹连同模型版本进入奖励与训练阶段；Learner 产出新权重后，通过全量、分片或增量传输到推理侧。切换必须有 `policy_version`、完整性校验和原子激活，避免某条轨迹混用两版参数。

Actor 与 Rollout 共置可降低权重传输成本，却会产生显存和计算争用；分离部署隔离更好，但增加网络和同步开销。具体角色、同步协议和一致性强度取决于框架，回答应先给不变量，再谈实现。


以 verl 为例，其编排通常基于 Ray 的分布式执行；训练侧可对接 PyTorch FSDP 或 Megatron-LM，Rollout 侧可对接 vLLM、SGLang 等推理引擎。Ray 负责角色进程、任务和资源协同，具体后端由配置及版本决定。

**差距在哪**：新手只会画训练循环，高手能说明资源编排、权重版本、轨迹可追溯性和共置取舍。

---

## Q：Agentic RL 采用同步还是异步 Rollout，如何权衡吞吐与稳定性？

> 来源：[美团 AI Infra 实习面经](https://www.nowcoder.com/feed/main/detail/c94734d67c9f461ab950bf1d800c5643) / [百度 AI Infra 实习面经](https://www.nowcoder.com/feed/main/detail/4a848f5616cf4f8783020b3143a68fbc) / [AI Infra 实习面经](https://www.nowcoder.com/feed/main/detail/166e576d5afa4a298cf9492ed51bed04)

**新手答**：“异步能让 GPU 不空闲，所以一定比同步好。”

**高手答**：

同步 Rollout 接近 on-policy、批次边界清楚，但慢请求和阶段屏障容易让 Learner 或推理资源空转。异步可以重叠采样与训练，提高吞吐，却会产生 Policy Lag：轨迹来自旧策略，版本差越大，偏差和训练不稳定风险越高。

工程上要给轨迹标记 `policy_version`，设置最大滞后和有界队列，对过旧样本丢弃、降权或重采；是否使用重要性采样、裁剪等校正必须服从具体算法，不能套一个万能公式。监控应同时看版本滞后分布、队列等待、有效样本量、KL、吞吐和 Reward，而非只看 MFU。

**差距在哪**：新手只看吞吐，高手能把调度产生的数据陈旧性连接到算法偏差，并给出可观测门槛。

---

## Q：Agent Router 应以什么运行形态存在，请求数据流如何设计？

> 来源：[字节 AI Infra 实习一面](https://www.nowcoder.com/feed/main/detail/fcf6cf54ae5f437eb9356b98cc69fd9f)【[月之暗面（Moonshot）- Agent 应用开发岗](https://www.nowcoder.com/discuss/926274239747952640)追问：如何设计路由机制，将请求交给合适的 Agent？】；本轮追问：什么是数据流分析？能补齐 AST 的哪些短板？（[本轮追问](https://www.nowcoder.com/feed/main/detail/c639e7ea920b49b1834839f2a090809e)）；[携程agent一面](https://www.nowcoder.com/feed/main/detail/9f492f65706f42ed85ecc2d294690638)

**新手答**：“用一个模型判断请求应该交给哪个 Agent。”

**高手答**：

Router 可以是进程内库、Workflow 节点或独立服务。低延迟、策略简单时进程内更省开销；多团队共享、策略频繁变化或需要独立扩容审计时，服务化更合适。典型数据流是 Gateway 完成身份和租户解析，Router 提取任务特征、召回候选 Agent/Tool，再结合能力、权限、预算、延迟和健康度打分，最后交给 Runtime 创建带版本快照的 Run。

策略要支持灰度、热更新、回滚和确定性 Fallback，并记录候选集、决策版本与结果反馈。这里讨论的是通用 Router 设计，不把某个项目中的同名组件当成行业标准。

**差距在哪**：新手只谈分类准确率，高手会交代部署边界、权限门禁、策略版本和端到端数据流。

---

## Q：大量本地端 Agent 与云端 Agent 如何协同？身份、状态、离线和任务迁移边界怎么设计？

> 来源：[小红书 Agent 开发二面](https://www.nowcoder.com/feed/main/detail/9f7361c709f4413396988b4f334a0d6f) / [互联网金融 Agent 开发三面](https://www.nowcoder.com/feed/main/detail/88c55ee65af04ac98c218b9d17c47a71)；本轮追问：当前 Agent 在本地运行，如果迁移到云端或服务器，整体架构应该如何设计？可以分成哪些层？还需要补充什么？（[字节剪映AI应用开发一面](https://www.nowcoder.com/feed/main/detail/7211e82c75284d23a89b569cd9dc289d)）；[小鹏二面](https://www.nowcoder.com/feed/main/detail/7c2fa3dd92014d038603ba388fb078f4)

**新手答**：“端侧断网时先缓存，联网后同步到云端；复杂任务都放云上跑。”

**高手答**：

先按数据所有权拆分，不能做一个“双向同步所有状态”的大接口：

| 状态 | 权威方 | 离线策略 |
|------|--------|----------|
| 用户身份、授权和配额 | 云端控制面 | 端侧持有短期、限定 scope 的快照，过期后降权或停止高风险动作 |
| 设备能力、实时传感器和本地文件 | 端侧 | 本地读取，按最小必要原则上传摘要或 Artifact 引用 |
| Run 事件、Checkpoint 和副作用 | 创建该 Run 的控制面 | 用单调序号、幂等键和 lease 同步，不能靠最后写入覆盖 |
| 模型、Prompt、Tool 和策略版本 | 云端发布面 | 端侧缓存已签名版本，离线期间固定版本运行 |

断网时端侧只能执行预先授权、可撤销、风险受限的动作，并把事件写入有界本地队列。恢复连接后先做身份续期和版本协商，再按 `run_id + event_seq + execution_id` 上传；服务端逐条确认，重复事件幂等吸收，冲突进入显式仲裁。KubeEdge 的 [EdgeHub](https://kubeedge.io/docs/architecture/edge/edgehub/)和 [Device Controller](https://kubeedge.io/docs/architecture/cloud/device_controller/)展示了端云连接、上/下行状态和 desired/reported state 分离，但 Agent 的用户授权与副作用语义仍需业务层自己实现。

任务迁移只在语义 Checkpoint 处发生：冻结旧执行者、提交工作区/Artifact 清单、释放 lease，新执行者取得 fencing token 后校验模型与工具版本，再查询未知副作用并继续。没有可迁移状态的本地进程应从可验证步骤重建，而不是复制内存快照后假定外部世界没有变化。

从本地迁到云端前先做能力与数据分类：可携带的是结构化 Run State、已授权 Artifact 和版本化执行契约；设备私钥、本地绝对路径、未授权文件与活进程不直接上传。云端先验证目标 Tool/模型版本和数据驻留约束，不兼容时应停在已验证 Checkpoint 并显式降级，而不是让云端在缺失上下文时猜测继续。


可进一步分层为端侧运行时与设备适配层、端云连接与消息层、云端控制面、任务执行与状态存储层，以及模型工具发布、安全审计和可观测性层。迁移前还应补充协议兼容、密钥管理、租户隔离、断点恢复演练和回滚策略，明确哪些状态可迁移、哪些只能重新获取。

**追问补充**：端侧 Harness 不能直接照搬云端：需面对更小的算力与上下文、功耗和存储上限、网络抖动、系统权限及隐私隔离，长任务还要适配前后台切换和用户中断。应采用分级模型与工具白名单，端侧先做低风险确定性步骤，云端负责重计算；通过可恢复 Checkpoint、离线队列、超时降级和端到端演练验证一致性。

**差距在哪**：新手只有“缓存后同步”，高手能定义权威状态、离线权限、冲突协议和任务唯一执行权。

---

## Q：Agent 平台或 Runtime 出现新框架时，如何评估迁移收益、兼容老旧服务并决定是否淘汰旧方案？

> 来源：[虾皮 Agent 二面](https://www.nowcoder.com/feed/main/detail/345b668e35a9451bb397a9189dfdc943) / [电商 Agent 三面](https://www.nowcoder.com/feed/main/detail/b6b453976c2d4e43a872054d695c2fe2)；本轮追问：线上收益多大？是否显著？实验是否推全？（[本轮追问](https://www.nowcoder.com/discuss/927381090602348544)）；[海尔 Agent 系统工程师一面](https://www.nowcoder.com/feed/main/detail/f05864ee1b43409297abd2610078c790)

**新手答**：“先做 PoC，新框架效果好就逐步迁移，出问题再回滚。”

**高手答**：

先盘点**迁移契约**，再比较框架功能：Run 状态机、Tool ABI、消息格式、Checkpoint schema、Artifact、权限、Trace、取消/超时和错误分类。只比较 Demo 成功率，会在迁移长任务和部分失败时付出代价。

我会分四步推进：

1. **适配**：在旧业务和新 Runtime 之间加防腐层，先统一 Tool/状态/Trace 契约；老服务通过 Adapter 暴露能力，不要求一次性重写。
2. **双轨**：固定模型、Prompt、数据和预算做离线回放，再用 shadow traffic 对比语义成功率、恢复率、P99、成本和可观测缺口。副作用工具只影子验证，不重复执行。
3. **迁移**：新 Run 按租户/任务 canary；在途 Run 默认固定旧 Runtime 到结束，只有 Checkpoint 可转换且经过校验时才迁移。
4. **退出**：预先定义旧平台停止条件、数据导出、回滚窗口和 owner；新框架达不到门槛就终止迁移，而不是形成永久双栈。

框架 API 会演进，版本兼容必须成为发布门禁。Kubernetes 的 [API Deprecation Policy](https://kubernetes.io/docs/reference/using-api/deprecation-policy/)说明了稳定 API 不能在同一版本中随意移除；Agent 平台虽不必复制其时间规则，但应采用相同思路：版本化 schema、明确弃用窗口和转换器。Trace 字段也应基于版本化的 [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)，不要让迁移前后同名指标含义改变。

**差距在哪**：新手把迁移当换 SDK，高手会治理协议、在途状态、双轨证据、旧服务适配和退出成本。

---

## Q：用户点击停止后，系统需要完成哪些清理和收尾？

> 来源：[青岛弯弓 Agent](https://www.nowcoder.com/feed/main/detail/89e9597f580840f5a6e9f740cc6b0b97)；[水滴 AI 全栈一面](https://www.nowcoder.com/discuss/948270457868804096)；[字节跳动 Agent 开发一面](https://www.nowcoder.com/feed/main/detail/969f6111a30e477ca30e1823b1a399e7)；[科大讯飞二面](https://www.nowcoder.com/feed/main/detail/f42d0f8b3a264cb98bd07e55dc1a9e78)

**新手答**：停止调度、取消执行、释放资源，并把最终状态和结果保存下来。

**高手答**：

入口先幂等写入取消请求，Scheduler 不再派发新任务；Worker 取消模型流和子进程，释放 sandbox、锁和临时文件。对已提交的外部副作用执行补偿或记录 UNKNOWN，持久化 checkpoint、取消原因和部分输出，通知前端最终状态；设置超时兜底和孤儿任务回收。

**差距在哪**：考察停止流程是否覆盖状态、资源、副作用和用户反馈。

## Q：Agent Infra 为什么能提升 Agent 的能力上限和任务成功率？

> 来源：[字节跳动 Agent 后端开发业务终面](https://www.nowcoder.com/feed/main/detail/1dd33c4b7bda453a82f7d645bde7f3ff)；[科大讯飞Agent一面](https://www.nowcoder.com/feed/main/detail/c325a58591c44b42919f2a4984ed12b8)

**新手答**：“Infra 更稳定、并发更高，所以 Agent 效果会更好。”

**高手答**：

Infra 不会直接提高基础模型智力，但会扩大模型可可靠利用的能力：Context 组装提高有效信息密度，Tool/Router 把决策连接到可执行动作，Memory 支撑跨步骤延续，Checkpoint 和幂等让长任务能够恢复，Sandbox 与权限门禁允许系统安全放权，Trace/Eval 则把 Badcase 变成可迭代数据。

最难的是模型语义不确定性与分布式部分失败叠加：一次“成功”既要判断基础设施完成，也要判断任务语义正确。证明收益应在同模型、同任务集下做消融，对比任务成功率、步骤数、工具失败率、恢复率、延迟和成本，避免把流量变化误认为能力提升。

**差距在哪**：新手把能力等同于可用性，高手能建立基础设施机制、效果指标与反馈闭环之间的因果关系。

---

## Q：Agent 如何实现主动向用户推送消息？

> 来源：[9.8 小厂 agent开发实习 面经](https://www.nowcoder.com/feed/main/detail/2f4e4cde4e524a16aae5f55a89c49273)；本轮追问：医院里大家排队买药取药，屏幕上轮播患者名字；现在要设计一个 PC 页面实现类似的轮播通知，每个用户看到自己的轮播信息，用户之间的信息相互隔离。后端通过实时数仓的 MQ 接收每秒推送的消息，后端消费后发送给前端，前端轮播展示最近 20 条。这个功能你会如何设计和实现？（[(秋招) 9.16 字节中交广 - 交易与广告业务 - AI全栈开发工程师](https://www.nowcoder.com/discuss/932587389027962880)）

**新手答**：由事件或定时任务触发 Agent，再通过消息通道发送结果。

**高手答**：

事件总线接收业务事件，Scheduler 创建带幂等键的 run，Runtime 执行后把通知投递到 WebSocket、SSE、站内信或短信。消息服务负责模板、偏好、重试和回执；用 outbox 保证状态与消息一致，去重避免重复推送，失败进入死信并支持取消和审计。


按用户或屏幕建立租户/用户隔离的订阅主题，消费 MQ 后按 userId 路由到对应 WebSocket/SSE 连接，服务端校验鉴权，不能广播全量消息。前端维护环形队列，仅保留最近 20 条并按序号去重；后端设置消费组、断线重连补偿、背压和积压告警，验证隔离、顺序、重复与断线恢复。

**差距在哪**：考察事件驱动、异步执行和通知可靠性。

## Q：Agent 文件系统访问边界与工作目录隔离如何设计？

> 来源：[字节剪映AI应用开发一面](https://www.nowcoder.com/feed/main/detail/7211e82c75284d23a89b569cd9dc289d)；[顺丰科技27届AI开发工程师 一面面经](https://www.nowcoder.com/feed/main/detail/463a64c7df7e4efaac8c6ad32648b454)；[科大讯飞 Harness 一面](https://www.nowcoder.com/feed/main/detail/b60a64c3934545c8aa7b7033ea9372a6)

**新手答**：“Agent 是否能读取工作目录外的文件，取决于运行环境的权限和访问控制配置。”

**高手答**：

工作目录只是路径约束，不应被当作安全边界。生产设计应让 Agent 在受限身份、容器或沙箱中运行，并采用默认拒绝的路径策略：仅允许工作目录及明确授权的只读目录，拦截绝对路径、路径穿越、符号链接逃逸和挂载点绕过；对越权读写进行审计，必要时在执行前向用户申请授权。工具层、操作系统权限和宿主机文件系统要多层防护，不能只依赖提示词。验证时应覆盖正常访问、../、软链接、并发任务和异常中断等用例，并检查是否存在缓存、日志泄露。便捷性与隔离强度之间需按任务风险取舍。

**追问补充**：文件与网络应分成两组能力约束，调用须同时通过：路径及读写模式由文件访问边界约束，出网目标由网络层约束，HTTP方法等应用语义由工具网关/代理校验。不要把应用策略直接当底层网络策略；例如 Kubernetes NetworkPolicy 主要描述 L4 连接，而且多条策略按允许集合相加，并非逐条取交集。（[官方网络策略](https://kubernetes.io/docs/concepts/services-networking/network-policies/)）不同平台必须分别验证实际执行层，不能把 Linux eBPF/LSM 与 macOS Seatbelt 当同一种策略后端。

**差距在哪**：浅层回答只讨论当前目录或权限现象，深入回答会把工作目录、工具策略、OS 沙箱、越权绕过和可验证的授权审计区分开，这是面试官考察的安全边界与工程落地能力。

---

## Q：Kubernetes 在 Agent Infra 中负责什么？

> 来源：Kubernetes 调度与 Controller 高频题【阿里 Agent Infra 一面题库同题：单 Agent 单 Pod、冷启动与 Reconcile 幂等】；本轮追问：项目中包含哪些 Agent？每个 Agent 分别负责什么？（[本轮追问](https://www.nowcoder.com/discuss/927597050630270976)）

**新手答**：“负责创建 Pod、自动扩容和故障迁移。”

**高手答**：

Kubernetes 管的是计算实例和资源期望状态，不负责恢复 Agent 的业务状态。Pod 被重建以后，Run 能否继续取决于外部状态、lease、Checkpoint 和工具幂等。

它适合承担 Worker/Sandbox 生命周期、资源请求与限制、节点选择、弹性伸缩、ServiceAccount 和 NetworkPolicy。Controller 的 Reconcile 是 level-triggered：每次都根据 Desired State 和 Actual State 收敛，必须能处理重复事件、缓存陈旧和部分成功。

“一个 Agent 一个 Pod”还会带来 API Server/etcd 对象规模、Scheduler 吞吐、镜像拉取、IP 消耗、资源碎片和回收压力。短任务可以使用 Worker Pool 或预热 Sandbox；强隔离任务可以保留一任务一环境，但要通过池化和容量规划控制冷启动。

**差距在哪**：新手把 Kubernetes 当业务恢复系统，高手明确基础设施重调度与 Agent 状态恢复的责任边界。

---

## Q：Kubernetes 的 Request 与 Limit 分别怎样影响调度和资源隔离？

> 来源：[百度 AI Infra 校招面经](https://www.nowcoder.com/feed/main/detail/436228d68ccb4ec78d08644bc9227dec)

**新手答**：“Request 是申请资源，Limit 是最多能用的资源。”

**高手答**：

Request 主要参与调度容量判断，Scheduler 看节点可分配资源与已承诺 Request，而不是瞬时利用率；它也参与 Pod QoS 分类。Limit 由 Kubelet、容器运行时和内核 Cgroup 落实：CPU 超过 Limit 通常被节流，进程不会因此直接退出；内存限制是反应式的，压力下可能触发 OOM Kill。未配置项、默认值以及 Pod 级资源能力会随集群策略和版本变化，不能假设所有集群行为一致。

Agent 平台还要在 Kubernetes 之外做租户并发和任务预算控制，因为“Pod 能调度”不代表 LLM、GPU 或外部 Tool 有容量。

**差距在哪**：新手只会写 YAML，高手能区分调度承诺、内核执行和业务侧 Admission Control。

---

## Q：Kubernetes Scheduler 的三个队列如何流转？

> 来源：[虾皮 AI Infra 实习二面](https://www.nowcoder.com/feed/main/detail/62b9123e4b7f497285e7d6f68844cdd6)

**新手答**：“Pod 排队，调度失败就过一会儿重试。”

**高手答**：

典型实现中，ActiveQ 保存当前可尝试调度的对象；调度失败且暂时没有合适节点时进入 Unschedulable 集合；需要退避的对象进入 BackoffQ，退避到期后再回 ActiveQ。节点容量、标签等相关集群事件发生时，Queueing Hint 或等价机制可以只激活可能受益的对象，避免无差别重试；对象停留过久也要获得再次尝试的机会。

这些是 kube-scheduler 的内部队列，不是 Agent Runtime 的 MQ。具体类型名和 PodGroup 等能力会随版本、特性门控变化，面试应先讲状态转换和触发条件，再补当前版本实现。

**差距在哪**：新手只说重试，高手能解释失败对象为何沉淀、何时被事件唤醒，以及如何避免热循环。

---

## Q：Agent Worker 或 Sandbox 滚动发布时，如何逐步切流并保护长任务？

> 来源：[虾皮 AI Infra 实习一面](https://www.nowcoder.com/feed/main/detail/e610f57cfd3548cd96a27d92e2f8b25e)

**新手答**：“用 Deployment 滚动更新和 Readiness Probe，新 Pod 好了就切流。”

**高手答**：

Deployment 通过新旧 ReplicaSet 和 `maxSurge`、`maxUnavailable` 控制替换速度；新 Pod 通过 Startup/Readiness Probe 后才应进入 Service Endpoint。旧 Pod 终止前先摘流，执行 `preStop` 和优雅终止。对长生命周期 Agent，仅靠 HTTP 摘流不够：Worker 要停止领取新 lease，等待可完成步骤 drain；超时任务持久化 Checkpoint、释放租约，由新 Worker 幂等恢复。

还要验证客户端重连、重复请求和版本兼容。PDB 主要约束自愿驱逐，并不保存 Agent 业务状态；不同入口控制器和服务网格的切流细节也不能一概而论。

**差距在哪**：新手只讲 Pod 数量，高手同时处理 Kubernetes 发布、任务租约、状态恢复和协议兼容。

---

## Q：Agent 状态放在 Sandbox 内、用户状态放在 Sandbox 外时，边界如何设计？

> 来源：[顺极 Agent 开发二面](https://www.nowcoder.com/feed/main/detail/93a26b84a6634558b7228bf350c709b5)；[蚂蚁 Agent 一面](https://www.nowcoder.com/feed/main/detail/3b05460868c7429193e93f8d09f62794)

**新手答**：“临时状态放沙箱，长期用户信息放数据库，任务结束后销毁沙箱。”

**高手答**：

边界判断不是“临时/长期”两个词，而是**谁是事实源、Sandbox 丢失后能否恢复、数据是否允许进入不可信执行域**。

```text
Sandbox 内：工作区副本、临时文件、进程、编译缓存、本次 Tool 输入、短期日志
Sandbox 外：Run 事件、Checkpoint、用户画像、授权策略、Secret 引用、Artifact 索引、审计与租约
```

Kubernetes [Local Ephemeral Storage](https://kubernetes.io/docs/concepts/storage/ephemeral-storage/)明确提醒节点失败时本地临时数据可能丢失，所以 Sandbox 不是业务状态源。需要跨重启保留的文件先生成 manifest、hash 和 Artifact，再由控制面原子确认；只有确认后的引用才能进入 Checkpoint。

用户状态不能全量复制进 Sandbox。Context Builder 按当前任务和权限生成最小只读视图；敏感值尽量只给 opaque reference，需要调用外部系统时由凭证代理注入短期 token。Kubernetes [ServiceAccount 文档](https://kubernetes.io/docs/concepts/security/service-accounts/)同样推荐 TokenRequest/投射卷等短期、可轮换凭证，而不是长期静态 token。模型和沙箱内代码都不能决定最终 AuthZ。

状态提交采用 `run_id + state_version + execution_id`，Sandbox 只提出增量；控制面校验 lease、schema、权限和副作用后再提交。Sandbox 销毁时清理工作区、进程、挂载和凭据；复用池必须验证租户隔离，否则省下的冷启动会换来数据串扰。

**追问补充**：沙箱位置与 Agent Loop 位置是两个独立部署决策：把 Loop 也放远端便于统一状态、调度和审计，客户端可只承担交互；保留本地 Loop 则可能服务离线、端侧隐私或本地交互延迟需求，但远端工具服务仍要独立认证授权。应明确事实源、断线恢复及两侧协议，再按这些约束选择，不能从“沙箱在远端”推导“Loop必须远端”。

**差距在哪**：新手按保存时长分层，高手按事实所有权、恢复语义和信任边界决定状态位置。

---

## Q：周期性 Agent 任务如何把 Schedule 与每次 Run 分离，并处理时区、漏跑、并发、幂等和失败通知？

> 来源：[淘宝闪购 AI 应用研发二面](https://www.nowcoder.com/feed/main/detail/09ec7c36a2774223a93044a02b2c3ec0)；[百度agent harness一面](https://www.nowcoder.com/discuss/937747584578310144)

**新手答**：“用定时器每隔一段时间触发 Agent，失败就重试和发告警。”

**高手答**：

`Schedule` 是可变更的触发契约，保存调度表达式、时区、有效期、漏跑策略、并发策略、任务模板和通知规则；每个 `Run` 是某个逻辑触发时刻生成的不可变执行实例，固定 `schedule_id + logical_fire_time`、输入、配置版本和执行状态。这样修改 Schedule 不会偷偷改写已经创建的 Run，历史也可以按逻辑触发时刻对账。

时区必须显式存 IANA 标识并定义 DST 重复或跳过时的行为，不依赖服务器本地时区。Scheduler 扫描逻辑时间窗口：对短时漏跑可限定 catch-up 窗口补跑，超窗口则记录 `MISSED` 并通知，避免恢复后瞬间补齐大量过期任务。并发策略至少区分 `ALLOW`、`FORBID` 和 `REPLACE`；`REPLACE` 仍要遵守取消语义，不能假定旧 Run 的外部副作用已撤销。

创建 Run 时以 `schedule_id + logical_fire_time` 建唯一约束，调度器用 lease/fencing 避免多实例重复创建；工具副作用再使用稳定 `execution_id` 做下游幂等。不宣称 exactly-once：失败按错误类型做有界重试，最终进入失败终态或人工队列。通知事件本身也带幂等键，包含最后成功时间、本次失败阶段、重试次数和下次触发时间。

这套语义可参考 Kubernetes [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) 对时区、错过调度和并发策略的处理，但 Agent Runtime 仍需自己定义 Run 状态、Tool 幂等和通知收敛，不把设计绑定到某个调度框架。

**差距在哪**：新手只有“定时器 + 重试”，高手把配置和执行实例分开，并为时间语义、重复触发、重叠执行、副作用幂等和可操作告警定义了可恢复契约。


## Q：Agent 执行过程中如何提供安全停止功能？

> 来源：[青岛弯弓 Agent](https://www.nowcoder.com/feed/main/detail/89e9597f580840f5a6e9f740cc6b0b97)；[字节跳动 Agent 开发一面](https://www.nowcoder.com/feed/main/detail/969f6111a30e477ca30e1823b1a399e7)

**新手答**：提供取消按钮或 API，通知运行时停止后续步骤并回收资源。

**高手答**：

为每个 run 保存 `cancel_requested` 状态和租约；取消 API 校验权限后写入状态并发送 cancellation token，Worker 在工具调用边界和心跳点检查。不可中断的外部操作需补偿或标记 UNKNOWN，最终状态只能从 RUNNING 进入 CANCELLED/FAILED 等终态，所有转换可审计。

**差距在哪**：考察分布式取消语义、权限和不可逆工具边界。

## Q：如何判断一个 Agent 基础设施是否完备？应从哪些能力和质量指标评估？

> 来源：[字节 aime 一面 9.10](https://www.nowcoder.com/feed/main/detail/ed5e9d17f26e489da94afbf1241b885e)；[字节一面和二面汇总面经](https://www.nowcoder.com/discuss/941992971027636224)

**新手答**：“完善的 Agent 基础设施应具备工具调用、状态管理、监控、权限控制、评估和故障恢复能力。”

**高手答**：

Agent 基础设施的角色是让 Agent 能稳定执行而非只完成一次 Demo。能力面应覆盖工作流编排与暂停恢复、版本化提示词和工具注册、结构化状态与长期记忆、超时重试和幂等、权限与密钥隔离、审计追踪、成本限额、人工接管及模型和工具评估。质量指标应同时看任务成功率、关键步骤正确率、工具调用失败率、延迟、成本、恢复率、越权拦截率和可追溯性，不能只看最终文本评分。验证方式包括离线基准、真实任务回放、对抗测试、故障注入、并发压测和灰度回滚；还要按模型、工具、租户和版本切分指标。平台能力越强，抽象和运维成本越高，因此应优先建设可观测、可恢复和安全边界，再扩展自治能力。

**追问补充**：判断企业可用不应只看单次成功率，而要设上线门槛：代表性任务上结果可重复，关键失败可恢复或转人工，权限与审计可追溯，延迟和成本满足业务约束，并支持灰度、回滚和责任定位。具体阈值应由业务风险和服务目标共同确定。

**差距在哪**：浅层只列工具、记忆和监控，深入回答要建立从编排到安全、评估、恢复的能力模型，并用成功率、成本、延迟、越权和故障演练验证完备性。

---

## Q：如何保证同一构建任务在分布式环境中同时只有一个 Worker 执行？

> 来源：[快手大模型agent研发一面](https://www.nowcoder.com/discuss/932315325276618752)；[10.21小红书一面面经](https://www.nowcoder.com/feed/main/detail/bab2ccabb366403492901c712278329e)

**新手答**：“可以使用分布式锁或带过期时间的 Lease，让同一构建任务在同一时刻只被一个 Worker 获取并执行。”

**高手答**：

不能仅靠“先查询再执行”保证唯一性，应为构建任务设置稳定的任务键，并由具备原子操作能力的协调组件执行抢占。Worker 获取 Lease 或锁时同时拿到递增的 fencing token，续租失败、进程暂停或网络分区后，旧 Worker 的写入会被下游拒绝。锁通常只解决当前持有者选择，token 才能防止过期持有者继续提交结果。任务状态更新、产物发布和重试还要具备幂等性，避免重复执行造成脏数据。应通过并发压测、进程暂停、网络隔离、协调服务故障注入，检查是否出现双写、死锁和任务永久卡住。代价是协调、续租和下游校验开销增加，且严格互斥会降低可用性。

**差距在哪**：浅层只会说加分布式锁，深入回答还应覆盖 Lease 失效、fencing、防重复提交、故障注入验证及可用性权衡。

---

## Q：如何根据安全性、性能、故障影响范围和成本选择服务隔离层级？

> 来源：[【面经】字节/AI 应用工程师 一面挂经……](https://www.nowcoder.com/discuss/933023499399024640)

**新手答**：“根据数据敏感度、性能要求、故障影响范围和预算，在进程、容器、虚拟机或物理机之间选择合适的隔离级别。”

**高手答**：

先按威胁模型和故障半径定义目标：同一进程适合低风险、低成本场景，但内存错误或权限漏洞可能互相影响；容器通常隔离文件系统、网络和资源配额，适合多数无强对抗服务；虚拟机或独立节点提供更强的内核与资源边界，适合不可信代码、敏感数据或高爆炸半径业务。再评估延迟、吞吐、启动速度、运维复杂度和成本，不能只看性能基准。工程上应结合最小权限、网络分段、配额、审计、补丁和密钥隔离，并通过故障注入、越权测试、资源争抢测试及恢复演练验证边界。最终按风险分级，而非一律选择最强隔离；对高风险租户可采用分层隔离与独立节点，并为降级、迁移和回滚预留方案。

**差距在哪**：浅层回答只会按成本或性能罗列隔离方式，深入回答还需说明威胁模型、故障半径、资源与权限边界，以及如何用越权和故障注入验证实际隔离效果。


## Q：同一会话的多个任务如何并发？会话锁的粒度和等待时间怎么定？

> 来源：[虾皮 SSC 日常实习二面](https://www.nowcoder.com/feed/main/detail/1bcca5bfb24a484c969b9a2ef6b92fd7)；[未注明公司教育 Agent 实习转正面试](https://www.nowcoder.com/discuss/952586760465207296)

**新手答**：“每个用户加一把锁，固定占用一分钟。”

**高手答**：

先找写冲突：两个任务基于同一版历史改写下一轮状态，后提交的可能覆盖前一个。按租户和会话分区，对同一条写入链串行提交；不同会话并发，独立的只读查询也可以并行。耗时推理放在锁外，提交时比较版本，冲突就重新读取并判断结果是否仍适用。

区分消息合并窗口、排队上限和持锁租约。合并窗口看连续发言间隔与首响损失，排队上限看用户可接受的延迟，租约看临界区耗时和故障接管目标。用历史流量回放比较多组取值，再注入暂停和超时；旧执行者恢复后必须被新版本号挡住。

**差距在哪**：三个计时器解决三个问题。延长锁的时间既不等于防丢写，也不等于改善交互。

---

## Q：Agent 调用 Sandbox 的链路如何容错？Sandbox 运行中崩溃后怎么恢复？

> 来源：[字节 AML / 火山方舟 AI Infra 一面](https://www.nowcoder.com/discuss/921927475611869184)（2026-08-26）

**新手答**：“让 Kubernetes 重启 Pod，再从 Checkpoint 继续执行。”

**高手答**：

先把 Sandbox 执行建模成带 `execution_id`、attempt 和 lease 的状态机：`PENDING → DISPATCHED → RUNNING → SUCCEEDED/FAILED/UNKNOWN`。调度前持久化执行意图，Sandbox 启动后上报心跳，并持续外传 stdout、错误、资源指标和 Artifact；Runtime 设置启动、空闲、单工具和全局 Deadline，不能等 HTTP 连接自然超时才发现崩溃。

Sandbox 退出时区分正常非零码、OOM、硬超时、节点丢失和控制面失联。只读或幂等动作可在新的一次性环境中重试；可能已产生外部副作用但结果未提交时标记 `UNKNOWN`，先按幂等键查询或对账，不能盲目重放。恢复使用不可变镜像、输入 Artifact 和最近 Checkpoint，不复用可能残留进程、文件或凭据的脏环境。

Kubernetes 只负责重建计算实例，Agent Runtime 才负责业务状态恢复。控制面还要回收孤儿 Pod、过期 lease、临时卷和短期凭据；在途取消必须传播到 Sandbox，终止后拒绝过期 Worker 提交结果。观测上分别统计启动失败、OOM、超时、节点故障、UNKNOWN 副作用和恢复成功率。

**差距在哪**：新手把 Pod 重启等同于任务恢复，高手能处理状态提交、未知副作用、环境重建和孤儿资源回收四个故障边界。

---

## Q：Agent Task 适合建模为 Kubernetes CRD 吗？如何权衡声明式管理与高频任务吞吐？

> 来源：阿里 Agent Infra 一面题库

**新手答**：“适合。定义一个 AgentTask CRD，再写 Controller 创建 Pod，Kubernetes 会负责状态管理和失败恢复。”

**高手答**：

先判断对象是否符合 Kubernetes 的资源语义，而不是因为任务跑在集群里就做 CRD。Kubernetes [Custom Resources 官方文档](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)建议在对象适合声明式 API、天然属于集群或 Namespace、需要 `kubectl`/RBAC/审计及 Controller 持续 Reconcile 时使用自定义资源。

因此，长生命周期、数量受控的 `AgentPool`、`SandboxClass`、租户执行环境或需要运维人员声明目标状态的 Agent Run 可以建模为 CRD。`spec` 保存期望状态和不可变版本引用，`status` 保存 Controller 观察到的阶段、Condition 与关联资源；Reconcile 必须幂等，并处理 Finalizer、取消、过期 Worker 回写和孤儿资源回收。

但每个 LLM Step、Tool Call 或几秒钟完成的高频 Task 不适合直接写成 CR。它们会产生大量创建、状态更新、List/Watch 和删除流量，把业务任务吞吐耦合到 API Server、etcd 和 Controller 队列；Prompt、消息、Trace 和 Artifact 也不适合塞进 Kubernetes 对象。此时应把任务事实放进专用数据库、事件日志和 Queue，只让 CRD 管理较粗粒度的执行环境，并在两侧保存稳定引用。

最终要用对象基数、创建峰值、状态更新频率、保留周期、单对象大小和控制面 SLO 压测决定。需要 Watch 时还要正确处理 `resourceVersion`、断线重连和 `410 Gone`，不能把 Watch 当作永久可靠的消息队列。

**差距在哪**：新手把 CRD 当免费数据库，高手会先判断资源语义，再隔离 Kubernetes 控制面与 Agent 高频执行面的容量和一致性边界。

---

## Q：verl AgentLoop 的运行模型、状态与扩展点是什么？

> 来源：[阿里云 AI Infer 一面](https://www.nowcoder.com/discuss/921086976030150656)

**新手答**：“它就是在训练时循环调用模型和工具，生成多轮轨迹给 RL。”

**高手答**：

先固定版本。以下基于 verl 官方 `main` 的 commit [`8df88be746801b6d87c42e15f9a5a0ec1d5eeeae`](https://github.com/verl-project/verl/blob/8df88be746801b6d87c42e15f9a5a0ec1d5eeeae/verl/experimental/agent_loop/agent_loop.py)（核对日期：2026-08-28）。官方 [Agent Loop 文档](https://verl.readthedocs.io/en/latest/advance/agent_loop.html)标明该能力从 v0.4.2 加入、状态为 alpha，API 仍可能变化，因此面试回答必须带版本。

它的定位是**多轮 Rollout 与 Agentic RL 训练之间的接口**：

```text
Trainer 取一个 Prompt Batch
  → AgentLoopManager 分发到 AgentLoopWorker
  → Worker 为每个样本实例化 AgentLoopBase
  → run coroutine 多次请求异步 LLM Server、调用 Tool/环境
  → AgentLoopOutput 返回 token、mask、logprob、turn、reward/metrics
  → Reward 与训练阶段消费轨迹并更新策略
```

这里有三类状态：

- **训练/样本状态**：样本索引、`agent_name`、policy/step 等轨迹元数据；
- **循环内状态**：消息、Tool 上下文、环境对象和终止条件，由具体 `AgentLoopBase.run` 实现管理；
- **训练输出状态**：`prompt_ids`、`response_ids`、`response_mask`、可选 logprobs/reward、多模态数据和指标。

Observation/Tool Result 会进入模型后续上下文，但不应被误当成策略生成 token；token mask 和 chat template 一致性直接影响训练正确性。AgentLoop 也不自动提供生产 Agent Runtime 的持久 Checkpoint、业务幂等或外部副作用恢复，这些是另一层责任。

扩展自定义 Loop 时，按官方 [How to Extend verl](https://verl.readthedocs.io/en/latest/extend_guide.html)继承 `AgentLoopBase` 并实现异步 `run`，通过配置注册；Tool 配置和生命周期是独立扩展面。实现必须保持 token-in/token-out，不能把 token decode 成文本、修改后再 encode，否则 Rollout token 与训练 logprob 对不上。异步 Worker 和多推理 Server 用于隐藏 Tool 等待并做请求级负载均衡，但并发数、最大轮数和 Tool 响应长度仍要设上限。

**差距在哪**：新手只看到 ReAct 循环，高手能说明 Manager/Worker/Base/Output 的责任、训练状态边界、扩展方法和 alpha API 风险。

---

## Q：如何降低 Agent 依赖技术人员逐个配置的成本？

> 来源：[正浩创新 AI应用开发一面](https://www.nowcoder.com/feed/main/detail/14fe3975c0464b02bb58b24be1b63a21)

**新手答**：提供模板、可视化配置和自动校验，让常见 Agent 复用已有能力。

**高手答**：

把 Agent 拆为版本化模板、工具目录、策略参数和业务数据，支持表单/DSL 生成配置；用 schema、权限和沙箱校验，提供复制、继承和批量发布。建立配置评测集与灰度环境，统计创建时长、复用率和失败率；复杂场景保留专家扩展点和审批流。

**差距在哪**：考察平台化、配置治理和安全边界。

## Q：Agent Workbench 解决什么问题？应具备哪些核心能力？

> 来源：[去哪儿ai应用技术面（挂）](https://www.nowcoder.com/feed/main/detail/e79fbb2d602641569079523ef84445fe)

**新手答**：“Agent Workbench 是用于统一开发、调试、评估和部署 Agent 的平台。”

**高手答**：

Agent Workbench 的核心价值是把 Agent 从一次性 Demo 变成可复现、可观测、可治理的工程系统。它应提供提示词、模型、工具、记忆和工作流的配置管理，支持本地调试、版本发布、环境隔离、权限控制与密钥托管；运行层要记录输入输出、工具调用、延迟、成本、错误和人工接管，并对敏感数据脱敏。评估层应支持固定数据集、回放、模型或提示词对比、轨迹检查，以及正确性、安全性、鲁棒性和成本评估。生产上还需沙箱限制工具权限、超时重试、幂等设计、审批和回滚。平台越统一，越可能形成供应商耦合和流程负担，因此应保留开放接口，并通过真实脱敏流量和故障演练验证，而非只看 Demo 成功率。

**差距在哪**：浅层把 Workbench 当作可视化开发工具，深入回答应覆盖全生命周期、可观测与评估、权限隔离、回滚及平台化带来的成本和耦合。

---

## Q：进程崩溃或退出后，分布式 Lease 如何检测、回收并避免资源被错误占用？

> 来源：[快手大模型agent研发一面](https://www.nowcoder.com/discuss/932315325276618752)

**新手答**：“Lease 通常通过租约超时和心跳判断持有者是否存活，进程崩溃后超时即可回收资源。”

**高手答**：

Lease 应由带持久化能力的协调存储记录持有者、过期时间和唯一 fencing token；持有进程定期续租，崩溃或失联后无法续租，其他参与者在确认过期后才能回收。不能只依赖本机退出钩子或客户端时钟，因为进程可能被强杀、网络可能分区，时钟也可能漂移。资源写入方必须校验 fencing token，只接受最新租约，防止旧进程在恢复后继续操作；回收动作还要幂等，并设置合理的续租间隔、过期窗口和权限边界。应通过进程强杀、网络隔离、暂停恢复和存储故障注入验证误占用、重复回收与脑裂场景，同时权衡回收速度和误判风险。

**差距在哪**：浅层回答只知道“心跳超时回收”，深入回答要覆盖持久化协调、fencing token、网络分区、时钟风险、幂等回收及故障注入验证。

---

## Q：同一个 Agent 接入多个消息渠道，分发器、适配器和断线补偿如何分工？

> 来源：[虾皮 SSC 日常实习二面](https://www.nowcoder.com/feed/main/detail/1bcca5bfb24a484c969b9a2ef6b92fd7)

**新手答**：“每个渠道加一个实现类，掉线后自动重连。”

**高手答**：

把进站与出站拆开。适配器负责验收事件、解析线程与附件、回执和发送；分发器按租户、渠道、会话定位任务，按渠道事件 ID 去重，持久化后才确认接收。运行时只处理标准消息，不猜各平台的交互协议。

例如一个渠道支持原地更新卡片，另一个只能追加文本。按能力选择更新或发送一条最终摘要，不能把每个增量都发成新消息。断线后从已提交游标补拉，重复投递走去重；没有补拉能力时明确标出可能缺失的时段。发出后没收到回执，先查发送记录再决定是否重发。

**差距在哪**：重连只恢复连接。完整方案还要解释断线期间的缺口和重复消息。

---

## Q：任务执行中收到新消息，排队追问和立即改向分别怎么实现？

> 来源：[虾皮 SSC 研发实习一面](https://www.nowcoder.com/feed/main/detail/d36f2085c11d4a188fbff35bc89f48d0)

**新手答**：“排队就等上一轮结束，改向就取消上一次请求。”

**高手答**：

用户先说“发出报告”，又补了一句“只发给我”。普通追问可以带序号入队，等当前轮提交后再读最新状态。改变收件人的指令却必须先暂停旧计划派发，登记新版本，在可中断点重新规划；不要直接修改正在使用的消息列表。

逐个核对工具状态：未发出的旧请求作废，只读调用可以取消或丢弃迟到结果；已提交的发送请求不能靠取消模型流撤销。用业务回执查明结果，未知时禁止自动重发，已发送则如实告知并按权限补救。用“改向与发送同时发生”的测试检查旧版本能否再次提交。

**差距在哪**：改向需要改变后续动作的授权边界，还要交代已经发生的事实。

---

## Q：同一条 Issue 短时间追加多条评论，如何避免重复建单和按旧需求执行？

> 来源：[bilibili 数据平台部一面](https://www.nowcoder.com/feed/main/detail/74770f9698074de8a4e806910d9ddcc0)

**新手答**：“按 Issue ID 去重，已经建过单就忽略后续事件。”

**高手答**：

要区分投递、工单和需求版本。按投递 ID 消除重送；仓库与 Issue 标识定位唯一工单；多条有效评论则增加需求版本。[GitHub Webhook 最佳实践](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)说明重新投递沿用原来的投递 ID，但新评论不是原事件的重试。

首次描述缺少验收条件就进入待补充状态。短窗口内合并通知，执行前重新取最新内容并绑定版本。若运行中收到修订，标记旧任务已过时，提交前再次比对；可以复用未受影响的分析，但不能把旧版结果自动发布到新版工单。

**差距在哪**：投递幂等防重复，版本校验防过时，只用一个去重键做不到两者兼顾。

---

## Agent Infra 系统设计答题主线

```text
先定义：负载、SLO、信任边界、任务是否可暂停
再建模：状态机、事件、Checkpoint、lease、执行语义
再执行：Queue、Scheduler、Worker、Sandbox、Kubernetes
再兜底：幂等、UNKNOWN、对账、补偿、审批、恢复
最后治理：多租户、配额、Trace、Eval、Cost、Audit
```

记住一个结论：**Agent 带来了动态执行路径，但没有消灭分布式系统的部分失败；Runtime 必须把不确定性收敛成显式状态。**

下一篇建议继续看：

- [AI Infra：训练、推理与 GPU 平台工程](../17-ai-infra/index.html)
