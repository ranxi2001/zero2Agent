---
layout: default
title: 简历项目拷打：面试官追着你的 Agent 项目问到底
description: Agent 面试中最难的环节不是八股，而是面试官针对你简历上的项目穷追猛打。本文覆盖 25 道高频项目拷打题，从部署上线到性能优化，教你怎么从「做过」答到「做深」。适用于淘宝闪购、阿里、字节等大厂 AI Agent 岗位面试准备。
keywords: Agent面试项目拷打,简历项目追问,Agent项目经验,淘宝闪购AI面试,阿里Agent面试,Agent部署上线,知识库构建面试,工具调用面试,意图识别面试,RAG面试实战,Agent框架选型
eyebrow: Agent 面试通关 / 13
---

# 简历项目拷打：面试官追着你的 Agent 项目问到底

八股题考的是你**知不知道**，项目拷打考的是你**做没做过**。

面试官拿着你的简历，从架构选型到线上效果，一层一层往下挖。回答得越泛，追问越狠；回答得越具体，面试官越满意。项目拷打没有标准答案——面试官听的不是“正确答案”，而是**你做决策的过程**：为什么选 A 不选 B？遇到问题怎么排查？效果不好怎么迭代？

本维度覆盖面试官针对 Agent 项目常问的 25 道题。每道题的“新手答”是面试官一听就知道你没做过的典型回答，“高手答”是真正做过项目的人才说得出的深度。

**面试官识别假经验的三个信号**：
1. 只描述架构不描述决策——“我们用了 LangChain”但说不出为什么
2. 只有正面没有踩坑——真正做过的人一定遇到过问题
3. 回答和教程一模一样——真实项目永远比教程复杂

---


## 项目整体与选型

### Q：你的 Agent 项目用了什么框架？为什么选它？

> 来源：淘宝闪购 AI应用研发 一面 【CVTE AI应用工程师一面追问：为什么基于 LangGraph 做】；[互联网金融 Agent 开发三面](https://www.nowcoder.com/feed/main/detail/88c55ee65af04ac98c218b9d17c47a71)；[百度 Agent 二面](https://www.nowcoder.com/feed/main/detail/bca7dc14bd654e91b89792608111b211)；[本轮来源](https://www.nowcoder.com/feed/main/detail/2f4e4cde4e524a16aae5f55a89c49273)；本轮追问：第一个Coding Agent项目是基于什么开源项目改的吗？（[本轮追问](https://www.nowcoder.com/feed/main/detail/bb8c28105f364770b57ff5eb5649cc60)）；[淘天AI应用开发二面](https://www.nowcoder.com/feed/main/detail/d5d1f688dae5496abbce783aa28d6731)；[阿里云二面](https://www.nowcoder.com/feed/main/detail/640ec3ff1d7d4e9c8e42f5ededb1e4a6)；本轮追问：如果选择一个开源框架构建 Agent Runtime，会从哪些维度选型？（[字节剪映AI应用开发一面](https://www.nowcoder.com/feed/main/detail/7211e82c75284d23a89b569cd9dc289d)）；本轮追问：为什么选 LangGraph，不选 LangChain 或者其他编排框架？（[恒生电子技术岗ai面](https://www.nowcoder.com/feed/main/detail/49a60657cf63400897542e731c3feae4)）；本轮追问：为什么选 LangGraph？工作流是怎样的？（[字节Agent开发后端 日常实习一面凉面](https://www.nowcoder.com/discuss/932295617999622144)）；[【社招】腾讯一面面经](https://www.nowcoder.com/feed/main/detail/668c7f4007b44fc7b878f55eb01e6e11)；本轮追问：你之前的项目从 Hello Agent 改成 LangGraph，改造做了哪些改动，解决了什么痛点？（[阿里云一面](https://www.nowcoder.com/feed/main/detail/ceade00d742046d0bef6bee7fe7a7aad)）；[虾皮agent开发一面](https://www.nowcoder.com/feed/main/detail/4d4b1c6d952942cea43417678fe5ea53)；[零一万物 知识图谱算法实习生一面](https://www.nowcoder.com/feed/main/detail/de81855bb25447bda52e11fe4d6af61d)；[字节 Agent 日常一面](https://www.nowcoder.com/feed/main/detail/0ee160a2d38f4b5daaf1965cf975a8f0)；[10.15 阶跃星辰 开发者关系技术向实习一面](https://www.nowcoder.com/feed/main/detail/277091082aa9484a96a15d49af4b047a)；[阳光保险AI应用开发一面](https://www.nowcoder.com/feed/main/detail/20a1e12257c441d4804216625f11f8f4)；[滴滴企业级算法实习生 一面](https://www.nowcoder.com/feed/main/detail/ea411234bf9f4e129eb5b8711861d6a3)；[10.13 上海初创小厂面经](https://www.nowcoder.com/discuss/939554787337441280)；[未注明公司 Agent 技术面试](https://www.nowcoder.com/feed/main/detail/34dd692b16c84c059daeb00866533d96)；[深度赋智 Agent 算法 / 开发一面](https://www.nowcoder.com/discuss/947993571775242240)；[海尔 Agent 系统工程师一面](https://www.nowcoder.com/feed/main/detail/f05864ee1b43409297abd2610078c790)；[千问 Agent 社招一面](https://www.nowcoder.com/feed/main/detail/25f0445d66b947bf9f979c6acdbf9fef)；[数字政通 Agent 研发一面](https://www.nowcoder.com/feed/main/detail/8e7596549e1c4ff197f755284a30484e)；[阳光保险 AI 应用开发二面](https://www.nowcoder.com/feed/main/detail/600fa3f292654e02ab227d923206a158)；[快手 AI 应用二面](https://www.nowcoder.com/discuss/944286343738257408)；[小天才 AI 应用工程师（穿戴）一面](https://www.nowcoder.com/discuss/943115023751053312)；[携程 Agent 二面](https://www.nowcoder.com/feed/main/detail/fc1899a553c7462585f18749c4b37bbb)；[Awaken AI Agent 一面](https://www.nowcoder.com/discuss/943194203725570048)；[记忆张量-大模型全栈实习一面](https://www.nowcoder.com/feed/main/detail/2359e337039240e39a7f4acd6c00c29f)；[未注明公司 AI 应用开发一面](https://www.nowcoder.com/feed/main/detail/8e1b513f99054bebbdcfdb4cefd5991c)；[未注明公司 RAG 校招面试官记录](https://www.nowcoder.com/discuss/959131488123994112)；[万兴科技多模态 AI 应用开发实习面试](https://www.nowcoder.com/feed/main/detail/8740a3d8bf8644b7991b87dd7035e23f)；[恒生聚源 AI 应用开发一、二面](https://www.nowcoder.com/discuss/958057148020240384)；[卓尔摄影 AI 全栈社招面试](https://www.nowcoder.com/discuss/957607560478035968)；[蚂蚁集团 Agent 应用一面](https://www.nowcoder.com/feed/main/detail/94b9da3ece204c8396942853fd5b9a33)；[科大讯飞二面](https://www.nowcoder.com/feed/main/detail/0d53d7c1b74744ce9446d91a1fe6ddcf)；[科大讯飞二面](https://www.nowcoder.com/feed/main/detail/f42d0f8b3a264cb98bd07e55dc1a9e78)

**新手答**：“用了 LangChain，因为最流行，社区资源多。”

**高手答**：

我的选择和理由分两种情况讲：

**如果用了 LangChain / LangGraph**：

选 LangChain 是因为项目初期需要快速验证——它的 Tool 抽象和 Memory 模块省了不少 boilerplate。但用到后期发现几个问题：
- **调试困难**：LangChain 的链式抽象层数多，出错时堆栈信息不直观，定位问题要逐层拆解
- **定制化成本高**：默认的 AgentExecutor 行为不完全符合业务需求，改写它比从头写还麻烦
- **版本迭代快**：API 变动频繁，升级要改大量代码

后来项目复杂度上来后，关键模块（工具调度、上下文管理）我们改成了自己实现，LangChain 只保留了 Embedding 和文档加载器。

**如果没用框架**：

没用 LangChain，主要三个原因：
1. **透明度**：Agent 的核心循环（推理→工具调用→结果整合）代码量不大，自己写更可控
2. **调试**：自己实现的代码，每一步的 Prompt 和响应都能直接打日志，不用穿透框架抽象
3. **灵活性**：我们的工具调用逻辑需要自定义的重试策略和错误恢复，框架的默认行为反而是限制

核心模块（Prompt 管理、工具注册、Agent 循环）大概 500-800 行代码，维护成本比依赖一个重框架低。

但“不用框架”不等于只手写一个 `while` 循环。自研至少要补齐消息与状态 Schema、Run 生命周期和终止条件、工具注册/参数校验、超时重试与幂等、Checkpoint/恢复、回调或 Hook、Trace/指标/日志、离线评测、权限审计，以及模型和协议升级的兼容层。每项都要有 owner、测试和迁移策略；缺少其中任何一层，省下的框架依赖会变成隐性平台债务。

选型时先做最小验证：用同一组真实任务分别实现框架版与薄封装版，比较开发速度、关键链路可观测性、定制点数量、恢复能力、升级破坏面和团队维护成本。框架能覆盖大部分需求且扩展点稳定，就复用并把业务逻辑放在框架外；核心状态机、安全边界或性能路径需要频繁绕过框架时，才逐步替换对应模块。结论必须来自约束和原型证据，不能因为“源码看起来简单”就声称自研一定更轻。


若选 LangGraph，核心依据是它把 Agent 表达为可观测的状态图：节点负责模型或工具，边负责条件路由，并能在关键节点暂停、Checkpoint 和恢复；相比 LangChain 的线性链或通用 AgentExecutor，更适合多分支、重试和人工介入。迁移时先把原循环拆成状态、节点和边，再补齐持久化、幂等、超时及回归测试，验证恢复与失败路径。

**追问补充**：拒答和引用校验应作为独立质量门：证据不足、权限不符或触发安全策略时拒答，并记录原因；生成答案前后校验引用与结论的对应关系。选择LangGraph还因为这些分支、重试、人工审核和恢复点能显式落在状态图中；单Agent适合简单线性任务，多Agent只在角色隔离、并行或独立校验带来收益且可接受协调成本时采用。

**追问补充**：以 Eino 为例，可核对组件、流式编排、回调和 Checkpoint 等接口，再用最小原型验证重试、恢复、Trace 与自定义节点是否满足需求，不能只因项目使用 Go 就决定选型。[Eino 文档](https://www.cloudwego.io/docs/eino/)记录了这些模块；具体版本的能力与限制仍应实测，并保留替换模型和执行后端的边界。

**追问补充**：先说具体复用了哪一层。例如 [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) 提供现成执行循环与工具能力，[LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)偏向显式编排有状态的长任务。若只需要单次请求和少量固定步骤，直接写业务代码也应纳入对照。

**差距在哪**：新手选框架没有理由，或者理由是“最流行”。高手能说清楚框架的优缺点、在项目中的实际体验、以及做了哪些取舍。面试官考的不是“你用没用 LangChain”，而是**你有没有能力评估技术选型的 trade-off**。回答“没用框架”不丢分，回答“用了但说不出为什么”才丢分。

**追问：出于安全合规考量，开源方案和闭源 SDK 怎么选？**

> 来源：淘宝闪购 Agent 一面（二面追问）

这道追问的核心是**框架选型的安全维度**，面试官想听到你不只考虑功能，还考虑合规：

| 维度 | 闭源 SDK（如 OpenAI Agents SDK） | 开源框架（如 LangGraph、AutoGen） |
|------|----------------------------------|----------------------------------|
| 工具编排稳定性 | 高，官方维护 | 取决于社区活跃度 |
| 数据合规 | 数据经第三方 API，需评估出域风险 | 私有化部署，数据不出域 |
| 可审计性 | 黑箱，调用链路不透明 | 源码可审计，行为可追溯 |
| 定制灵活度 | 受 SDK 接口限制 | 可深度定制 |

**关键态度**：在企业生产环境中，应**优先评估开源/私有化部署方案**以满足数据不出域要求。用闭源 SDK 做 POC 验证没问题，但上线前必须过合规评审。面试官认可的不是“选了什么”，而是“我知道它的局限在哪”。

---


### Q：你的 Agent 项目有没有真正上线部署？线上效果怎么样？

> 来源：淘宝闪购 AI应用研发 一面【[汇川技术-AI全栈开发工程师 技术一面 8/27 应届实习（含转正）](https://www.nowcoder.com/discuss/925156092424749056)追问：日常有没有将项目上线到云服务器？】；[科大讯飞羚羊 一面](https://www.nowcoder.com/feed/main/detail/e5141a1836ff4e8889edf42dcc85e86a)；[阿里云 AI 评测工程师 MaaS 评测 一面](https://www.nowcoder.com/feed/main/detail/472458811ea24fd9bc22dbd1780dbd9a)；[苏州博世 AI 工程师学员技术面](https://www.nowcoder.com/discuss/961947793298419712)；[蔚森智能 AI 应用开发一、二面](https://www.nowcoder.com/feed/main/detail/9885ed76dc5f46b0aee12f98cb2ea8aa)；[小红书 AI 全栈二面](https://www.nowcoder.com/feed/main/detail/f9d0229e8501404aa71d86e1e8b282e7)；[未注明公司 AI 开发实习面试](https://www.nowcoder.com/feed/main/detail/75553ff2dea9406ab30a5bfc863da213)；[字节跳动飞书一面](https://www.nowcoder.com/feed/main/detail/aa8cc4a7185b48d49ba092932aaa782a)；[科大讯飞二面](https://www.nowcoder.com/feed/main/detail/0d53d7c1b74744ce9446d91a1fe6ddcf)；[未注明名称的半导体公司 Agent 技术面](https://www.nowcoder.com/discuss/952128712667901952)

**新手答**：“做了一个 demo，效果挺好的，能完成基本的对话和工具调用。”

**高手答**：

上线了，部署在公司内部平台 / 云服务上，服务了 X 个用户。我从三个阶段讲：

**1. 部署方案**

后端用 FastAPI 做服务，模型调用走 API（GPT-4 / Claude），部署在容器化环境。核心考虑是**可观测性**——每次 Agent 调用链路都有完整的 trace，包括每步的 Prompt 输入、模型输出、工具调用参数和返回值。

**2. 线上效果**

上线后跟踪了几个核心指标：

| 指标 | 数值 | 说明 |
|------|------|------|
| 端到端任务完成率 | ~75% | 用户给出任务，Agent 不需要人工介入就完成的比例 |
| 平均工具调用次数 | 2.3 次/任务 | 简单任务 1 次，复杂任务可达 5-6 次 |
| 平均响应时间 | 4-8 秒 | 含模型推理 + 工具执行，流式输出让用户感知更快 |
| 用户满意度 | 中等偏上 | 简单任务满意度高，复杂多步任务容易出错 |

**3. 上线后的核心问题和迭代**

上线和 demo 最大的区别是**边界情况暴增**——用户的真实输入远比测试集复杂。我们主要做了三轮迭代：
- 第一轮：加了输入预处理和意图兜底，解决“模型不知道该干什么”的情况
- 第二轮：优化了工具调用的错误恢复，工具失败后 Agent 会尝试换一种方式而不是直接报错
- 第三轮：加了对话历史压缩，解决长对话后期 Agent 表现下降的问题

**追问补充**：分析上先按任务类型、失败环节和耗时拆分线上 trace，再做基线对比、消融实验和小流量 A/B：分别验证意图预处理、工具重试、历史压缩等改动对完成率、延迟、Token 成本和错误率的影响。效果只报告实际样本和统计结果；若没有严谨实验数据，应说明结论仍是观察性结果，不能只说“效果变好”。

**追问补充**：区分模拟数据联调、真实数据离线回放和线上流量，说明观察窗口与分母。检索召回率按标注证据统计，工具选择准确率按有明确正确动作的请求统计，不要把两者混成一个上线成功率。

**差距在哪**：新手的回答停留在“做出来了”——面试官追一句“线上跑了多久？多少用户？遇到什么问题？”就答不上来。高手能说清楚部署方案、线上指标、迭代过程，展示的是**从 demo 到生产的完整工程经验**。面试官通过这道题判断你是“写了个脚本”还是“交付了一个系统”。

---

## 意图识别与工具设计

### Q：意图识别模块具体怎么做的？

> 来源：淘宝闪购 AI应用研发 一面【[快手 - Agent 开发岗（应用落地 + AI 工具）](https://www.nowcoder.com/discuss/926274020192841728)追问：意图识别模块应采用分类模型还是规则引擎？如何提升准确率？】【[作业帮秋招一面](https://www.nowcoder.com/feed/main/detail/c86c7591ba9d47b696774ddb48cdc9cb)追问：意图识别是怎么做的，使用的什么模型，介绍意图识别树结构。】；[本轮来源](https://www.nowcoder.com/discuss/926528416512315392)；本轮追问：用户意图标签是在进入小程序前生成，还是在对话过程中生成？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：你具体改了哪个模块？是否改过第三方框架源码？（[本轮追问](https://www.nowcoder.com/feed/main/detail/31bdec3009dd4557936291038fae6bc0)）；本轮追问：为什么选择 Qwen 2.5 系列，并在意图分类环节使用 0.5B 量级模型？参数规模是如何考虑的？（[本轮追问](https://www.nowcoder.com/feed/main/detail/5f08a2b54559471aac95ea8009d38403)）；[本轮来源](https://www.nowcoder.com/feed/main/detail/77660a0c109d42f89001980a8f94c1a6)；[本轮来源](https://www.nowcoder.com/feed/main/detail/8f0f005a1f7a48958ac5f07bea3c5d88)；本轮追问：AI意图识别依赖模型，选品推品跟模型结合，这里有针对它做什么研发吗？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ca3fd84341004d72a1dc2c9b853fe25a)）；本轮追问：情绪识别准确率怎么保证？（[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)）；本轮追问：为什么抽象化后意图识别的效果更好？（[【社招】腾讯三面面经](https://www.nowcoder.com/feed/main/detail/431b4ca35c7f43909219d31aebba5b56)）；本轮追问：意图识别具体是怎么做的，最终的准确率有多少？（[【社招】腾讯二面面经](https://www.nowcoder.com/feed/main/detail/12b18eae310d4b7eadd896aef7f4a712)）；本轮追问：Agent路由是怎么做的？LLM打分、关键词分类还是规则表？具体怎么做的？（[理想智能体应用开发一面](https://www.nowcoder.com/feed/main/detail/5857f695ca2c4edda99e2befd20afafd)）；[深至科技一面丨全栈开发实习（医疗AI）](https://www.nowcoder.com/feed/main/detail/4dc705fe3d284276a68a86a59b1acb4f)；[快商通一面凉经 丨 大模型Agent全栈](https://www.nowcoder.com/feed/main/detail/36f96f0e0ff249e2b8025cbe9b19927d)；[虾皮agent开发一面](https://www.nowcoder.com/feed/main/detail/4d4b1c6d952942cea43417678fe5ea53)；[经纬恒润ai应用开发一面面经](https://www.nowcoder.com/feed/main/detail/32d60ac358504e86aab2d634a15b996b)；[腾讯 260824 一面面经](https://www.nowcoder.com/feed/main/detail/bf38563e18af48269c0e710993d3f06e)；[海康威视 9.12 Agent开发 线下一面](https://www.nowcoder.com/feed/main/detail/d9ffae547f2049eca64e49e0085701bf)；[10.12京东金融推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/ecc02b93de0643c797cbc516e736fea7)；[理想智能应用研发一面](https://www.nowcoder.com/discuss/941713098040221696)；[水滴AI全栈一面](https://www.nowcoder.com/feed/main/detail/ae70e9823b9f40cead0f8016b949b7c2)；[小厂Agent开发一面](https://www.nowcoder.com/feed/main/detail/51a65e9e02e949dbb52e90b5691a20f4)；[美团二面](https://www.nowcoder.com/feed/main/detail/886316b114144a8da0ef3438ba028588)；[腾讯面经 腾讯大模型算法岗面经-04](https://www.nowcoder.com/discuss/940391665104064512)；[字节跳动 AI 全栈面试](https://www.nowcoder.com/discuss/942897472391684096)；[阿里健康 Agent 算法工程师实习一面](https://www.nowcoder.com/feed/main/detail/4543b76d09404ce7aa4530f448fb7715)；[美团 一面](https://www.nowcoder.com/feed/main/detail/6c551a197dcc4a6e95f5f01c62680744)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)；[未注明公司教育 Agent 实习转正面试](https://www.nowcoder.com/feed/main/detail/0c1ce2157965452aa4298ed6e03b3197)

**新手答**：“用 Prompt 让模型判断用户意图，分成几个类别。”

**高手答**：

意图识别不是一步分类，而是一个多阶段的管线：

```mermaid
flowchart LR
    A[用户输入] --> B[预处理]
    B --> C[粗分类]
    C --> D[实体提取]
    D --> E[细分类+路由]
    E --> F[置信度判断]
    F -->|高置信| G[执行]
    F -->|低置信| H[追问澄清]
```

**1. 预处理**

先做输入规范化——去掉无意义的口语词、修正明显的错别字、提取关键词。这一步不用模型，用规则就行，成本低且稳定。

**2. 粗分类**

把用户意图分成 3-5 个大类（比如：查询类、操作类、闲聊类、投诉类）。粗分类可以用轻量模型或者 few-shot Prompt，目标是**快速缩小范围**而不是精准分类。

**3. 实体提取**

从用户输入中提取关键实体——时间、地点、对象、数量等。实体是后续工具调用的参数来源。我用的是 Prompt + JSON Schema 约束，让模型输出结构化的实体信息。

**4. 细分类 + 路由**

在粗分类的基础上，结合提取到的实体做细粒度分类，决定调用哪个工具或走哪条处理链路。

**5. 置信度判断**

关键设计：当模型对意图分类的置信度低于阈值时，**不硬猜，而是追问用户**。比如用户说“帮我看看那个”，与其猜“那个”是什么，不如问“您是想查看订单还是商品信息？”。

**踩过的坑**：最初没做粗分类，直接让模型做细粒度分类，意图类别多了之后准确率明显下降。加了两级分类后，整体准确率从 ~70% 提升到 ~85%。


情绪识别要单独定义标签和边界，使用覆盖不同语气、场景及否定表达的标注集，按用户或会话划分验证集；用混淆矩阵观察各类 Precision/Recall，并以低置信度转人工或追问兜底。上线后抽样复核和监控分布漂移，持续补充难例，而不是只看总体准确率。


路由可采用规则和关键词处理高确定性请求，轻量分类模型处理常见意图，LLM仅兜底复杂或低频表达，并统一输出意图、实体、置信度和候选路由。抽象成意图树或配置表后，标签边界、示例和路由动作可独立维护，便于回放评测、灰度和新增意图；准确率应按离线标注集及线上抽样分别验证。

**追问补充**：9类不是预设真理，而是由真实请求覆盖率、类间混淆、样本量和路由动作共同决定的折中。可通过混淆矩阵和线上抽样判断是否需要合并或拆分：拆分后若边界更清晰且路由收益稳定就保留，否则回退为上位类。

**追问补充**：若仍采用向量相似度，不直接把最高分当标签：先用标签定义、典型样例和实体约束生成候选，再结合关键词或规则做混合召回，并用交叉编码器重排；训练或评测中加入易混淆意图的难负样本。最终通过候选标签映射、阈值和低置信度澄清完成路由。

**追问补充**：为降低 Token 成本，可先用规则、关键词和轻量分类器做预筛选，只保留必要的历史片段、实体和候选意图，再将压缩后的结构化结果交给语义模型；路由层依据意图、实体、置信度和权限选择工具，低置信度则澄清而非强行调用。

**追问补充**：若采用分层 Beam Search，应说明每层如何扩展候选、是否按父节点概率累计并屏蔽非法子标签，以及 32-32 分别对应哪两层、为何在延迟与召回间取此宽度。调优需按层级和混淆对统计 Recall、端到端准确率及澄清率，回放难例并校准阈值。

**追问补充**：意图结果不仅用于路由，也可作为下游推荐或选品模型的离散特征，并与实体、行为特征拼接；输入通常包含当前话术、必要历史和可脱敏的近期行为，输出为意图、实体、置信度。先以规则或轻量分类器作基线，再用离线准确率、Macro-F1、混淆矩阵及线上澄清率评估大模型收益。

**差距在哪**：新手把意图识别当成“一个 Prompt 搞定”的单步操作。高手展示了多阶段管线——预处理→粗分类→实体提取→细分类→置信度兜底，每个阶段有明确的输入输出。面试官考的是你能不能把一个看似简单的模块拆解成工程化的管线。

---

### Q：你的 Agent 有哪些工具？工具是怎么设计的？

> 来源：淘宝闪购 AI应用研发 一面；[字节 AI 应用开发二面](https://www.nowcoder.com/feed/main/detail/7e8a821479a649fd914e449d312eeb95)；本轮追问：Claude的设计模式是什么？它原有的工具有哪些？（[本轮追问](https://www.nowcoder.com/feed/main/detail/89e9597f580840f5a6e9f740cc6b0b97)）；[本轮来源](https://www.nowcoder.com/feed/main/detail/ac25d49b0692473c8f65654adda82b9b)；[上海联蔚数科agent面经](https://www.nowcoder.com/feed/main/detail/97ee6dec31b14d12a1f800b709e21a4c)；本轮追问：设计一个智能行程规划Agent，用户说“周末去南京玩两天，预算2000”，工具怎么编排？（[美团AI全栈一面，AICoding把我整不会了](https://www.nowcoder.com/discuss/929871920625963008)）；[佰聆数据 助理AI应用开发工程师](https://www.nowcoder.com/feed/main/detail/3e95d47e9d4d40e09b1e5f2e8daf06c9)；[快手 一面](https://www.nowcoder.com/feed/main/detail/ae703fcc0bd34d2797702681ada7f2b0)；[蚂蚁 Agent 一面](https://www.nowcoder.com/feed/main/detail/3b05460868c7429193e93f8d09f62794)；[携程 Agent 二面](https://www.nowcoder.com/feed/main/detail/fc1899a553c7462585f18749c4b37bbb)；[秋招 淘天 AI Agent / 大模型应用研发 一面面经](https://www.nowcoder.com/feed/main/detail/6d45897f57b0484eb9863bc991993866)；[苏州博世 AI 工程师学员技术面](https://www.nowcoder.com/discuss/961947793298419712)；[虾皮 SSC 研发实习一面](https://www.nowcoder.com/feed/main/detail/d36f2085c11d4a188fbff35bc89f48d0)

**新手答**：“有搜索工具、数据库查询工具、计算工具，用 function calling 调用。”

**高手答**：

工具设计不只是“列清单”，更重要的是**设计原则和演进过程**。

**工具清单和分类**：

| 类别 | 工具 | 说明 |
|------|------|------|
| 信息检索 | 知识库搜索、网络搜索 | 从向量数据库或外部搜索引擎获取信息 |
| 数据操作 | 数据库查询、文件读写 | 对结构化数据做 CRUD |
| 计算处理 | 代码执行、数学计算 | 需要精确计算的场景，不让模型心算 |
| 外部集成 | API 调用、消息通知 | 和外部系统交互 |

**设计原则**：

1. **单一职责**：每个工具只做一件事。最初我把“搜索+摘要”放在一个工具里，后来发现模型经常在不需要摘要时也触发摘要逻辑，拆成两个工具后调用准确率明显提升
2. **描述即文档**：工具的 description 是模型选择工具的唯一依据，写得不好模型就选错。我花了大量时间迭代工具描述——不只写“做什么”，还写“什么时候用”和“什么时候不用”
3. **参数最小化**：能从上下文推断的参数不暴露给模型。参数越少，模型填错的概率越低
4. **输出结构化**：工具返回值用统一的 JSON 格式，包含 status、data、error_message 三个字段，方便模型理解执行结果

**演进过程**：

最初只有 3 个工具，后来根据用户真实使用场景逐步扩展到 8 个。每加一个工具都要验证：不会导致已有工具的调用准确率下降。


可先解析出行日期、人数、预算和偏好，调用天气、交通、景点与酒店工具并行检索，再用计算工具核算总价和时间冲突；不满足预算或缺少信息时继续澄清，最终由规划器整合行程，预订类操作需用户确认后执行。

**追问补充**：比较元工具先读取具体契约：Read如何限制路径和范围，Edit使用补丁还是字符串匹配、是否检测多匹配，Shell后端、超时、权限和输出上限是什么。工具同名不表示行为相同，也不能假设Edit天然要求唯一匹配；以重复代码块、过期文件版本、异常退出和权限样例验证。

**追问补充**：Planner 不应凭空规划：Executor 暴露带版本的工具目录、参数契约、前置条件、权限和副作用，Planner 基于该目录生成计划；执行前由 Executor 做 schema、依赖和权限校验，工具不可用或状态变化时返回可恢复错误并触发重规划。

**差距在哪**：新手在列清单——“有搜索、有查询、有计算”。高手在讲设计思考——为什么这样拆分、描述怎么写、参数怎么精简、工具之间怎么不冲突。面试官考的是**工具设计的工程思维**，不是工具数量。

---

### Q：怎么提升工具调用的正确率？

> 来源：淘宝闪购 AI应用研发 一面【[字节跳动9.3 Agent开发一面面经](https://www.nowcoder.com/discuss/925342611194286080)追问：Agent在执行过程中需要调用工具，这些工具都有固定的入参，需要模型结合上下文提供，如何保障工具调用的可靠性？】【[第三次去哪儿旅行一面，AI面试问的是前端吗？](https://www.nowcoder.com/feed/main/detail/2ed12b3fa1d4491f8bb029f99cf9de73)追问：Agent工具调用失败的常见原因有哪些？如何优化工具调用成功率？】；[本轮来源](https://www.nowcoder.com/feed/main/detail/8f0f005a1f7a48958ac5f07bea3c5d88)；本轮追问：Agent 工具调用的边缘 case 有哪些？（[千问AI研发一面凉经](https://www.nowcoder.com/feed/main/detail/ebf0ec03e5ee4fa8a140cc8d247b1e20)）；[拼多多 agent 一面凉经](https://www.nowcoder.com/feed/main/detail/4dd4b979b1f74625aaef3e7b975142ba)；[秋招 蚂蚁 AI 应用方向技术 面经](https://www.nowcoder.com/feed/main/detail/d9d6a1ea1adc41b4a44ca47b535e9994)；[小红书社区互动 PE 全栈实习面试](https://www.nowcoder.com/feed/main/detail/e487c15772684c56b2debec8cd2f33c8)；[蚂蚁集团 Agent 应用一面](https://www.nowcoder.com/feed/main/detail/94b9da3ece204c8396942853fd5b9a33)

**新手答**：“优化 Prompt，让模型更准确地选择工具。”

**高手答**：

工具调用正确率包含两个维度：**选对工具**和**填对参数**。参数准确性前面讲了，这里聚焦“选对工具”：

**1. 工具描述迭代**

工具描述是模型选择工具的重要信号。我的经验是：好的描述不只说“这个工具做什么”，更要说**“什么场景用它”和“什么场景不要用它”**。

比如搜索工具的描述：
```text
✗ "搜索知识库"
✓ "当用户提问涉及产品信息、政策规定等事实性问题时，搜索内部知识库获取准确信息。
   不要用于：闲聊、数学计算、用户明确要求你自己回答的情况"
```

**2. 工具路由层**

相似工具多时，先用混淆集测量误选率。解决方案是加一个路由层——先判断任务类别，再只展示该类别下的 2-3 个候选工具。

**3. 置信度 + 兜底**

让模型在选择工具时输出置信度。低于阈值时不直接调用，而是追问用户或走兜底逻辑（比如直接用模型自身知识回答）。

**4. 评测驱动优化**

建了一个工具调用的评测集——50-100 条标注数据，标注了“用户输入→应该调哪个工具→参数应该是什么”。每次修改工具描述或 Prompt 后跑一遍评测，确保改进不是“按下葫芦浮起瓢”。


边缘 case 还包括：工具选择歧义或参数缺失、上下文过期、权限不足、超时与限流、返回空结果或部分成功，以及重复调用造成副作用。应设置超时、幂等键和重试边界，并记录请求与结果用于回放排查。

**追问补充**：不改原生执行器也能改候选集、描述和参数约束。用同一批历史任务对照原版与改版，拆出未召回、选错和漏调三类变化，并验证最终任务没有变差。只报一个百分比无法说明优化是否有效。

**差距在哪**：新手只有一招“优化 Prompt”。高手从描述迭代、路由分层、置信度兜底、评测闭环四个维度系统提升——这不是一次性优化，而是一个持续迭代的工程体系。面试官考的是你有没有**数据驱动的优化方法论**。

---


### Q：工具调用时怎么保证参数提取准确？

> 来源：淘宝闪购 AI应用研发 一面；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)；[字节跳动 Agent 开发一面](https://www.nowcoder.com/feed/main/detail/969f6111a30e477ca30e1823b1a399e7)

**新手答**：“在 Prompt 里写清楚参数格式，让模型按格式输出。”

**高手答**：

参数提取准确性是工具调用最容易出问题的环节。我从四个层面保障：

**1. Schema 约束（第一道防线）**

用 JSON Schema 定义每个工具的参数类型、必填/选填、枚举值范围。模型通过 function calling 接口输出参数，格式层面由 API 保证。但 Schema 只能约束格式，不能约束语义——模型可能输出一个格式正确但值错误的参数。

**2. 描述 + Few-shot（语义引导）**

每个参数的 description 不只写类型说明，还写**典型值示例**。比如 date 参数不只写“日期”，还写“格式为 YYYY-MM-DD，如 2024-03-15”。关键参数在系统 Prompt 里放 2-3 个 few-shot 示例，让模型看到“用户说X → 参数应该填Y”的映射关系。

**3. 默认值 + 类型转换（容错处理）**

对于非关键参数，设置合理的默认值——模型没提取到就用默认值，避免因为一个可选参数提取失败导致整个工具调用失败。对于类型不匹配的情况（比如模型输出字符串“10”但参数要求整数），在调用层做自动类型转换。

**4. 二次确认（高风险操作）**

对于不可逆操作（删除、支付、发送），即使参数提取成功，也会让 Agent 把关键参数复述给用户确认后再执行。这不只是安全措施，也是参数校验的最后一道防线。

**追问补充**：若统一 Center 不暴露真实工具名和参数 Schema，不能指望模型仅凭自然语言稳定组装参数。应在 Center 提供规范化工具卡或少量领域包装工具，包含别名、必填项、枚举、示例和约束；调用前由网关按工具 ID 做 Schema 校验、类型转换与业务校验，失败则拒绝执行并要求补参，必要时对高风险参数确认。

**差距在哪**：新手只想到 Prompt 层面的约束——这是最弱的防线。高手构建了四层保障体系：Schema 约束→描述引导→容错处理→二次确认，从格式、语义、容错、安全四个层面逐层递进。面试官考的是你有没有把“参数可能出错”当成工程问题系统性解决。

---

## 知识库与检索

### Q：知识库是怎么构建的？

> 来源：淘宝闪购 AI应用研发 一面【[8.26百度二面](https://www.nowcoder.com/feed/main/detail/190c6c68414b491d856091e42aef2386)追问：IM 项目中的 AI 助手和知识检索是怎么做的？】【[拼多多 复活赛 一面](https://www.nowcoder.com/feed/main/detail/2109cf8eb0254507911fbf86bcbf51e4)追问：你们现在知识库具体是怎么做的？】；本轮追问：项目中各模块的具体实现方式是什么？（[本轮追问](https://www.nowcoder.com/discuss/927597050630270976)）；[本轮来源](https://www.nowcoder.com/feed/main/detail/77660a0c109d42f89001980a8f94c1a6)；[本轮来源](https://www.nowcoder.com/feed/main/detail/89e9597f580840f5a6e9f740cc6b0b97)；[本轮来源](https://www.nowcoder.com/feed/main/detail/8aa09d879bfc408fae7442565fd25fbe)；[本轮来源](https://www.nowcoder.com/feed/main/detail/f9e65706c3274fac86b52f27a70bf902)；[8.25 小红书实习 AI全栈开发实习一面挂凉经](https://www.nowcoder.com/feed/main/detail/c712eda7fbf44ba69835b6dd2ff7fc4c)；本轮追问：项目中的 RAG 是怎么做的？存多大的文档？（[9.18 虾皮shopee chatbot研发实习一面凉经](https://www.nowcoder.com/feed/main/detail/9f02a7f8009d4aca9fc730a18b9f96cc)）；本轮追问：知识库如何构建？Markdown、TXT、PDF 分别怎么切块？（[字节Agent开发后端 日常实习一面凉面](https://www.nowcoder.com/discuss/932295617999622144)）；[虾皮agent开发一面](https://www.nowcoder.com/feed/main/detail/4d4b1c6d952942cea43417678fe5ea53)；[10.8号顺丰AI全栈一面](https://www.nowcoder.com/discuss/937690332462927872)；[9.30 binance AI全栈开发实习一面](https://www.nowcoder.com/feed/main/detail/e2194645f6a44f68ab131372025297c1)；[小天才ai应用开发一面10.21](https://www.nowcoder.com/discuss/942444785531473920)；[快手 AI 全栈开发 面经](https://www.nowcoder.com/feed/main/detail/b65f5ee779b34f1399be9d97bbae3937)；[字节一面和二面汇总面经](https://www.nowcoder.com/discuss/941992971027636224)；[顺丰科技27届AI开发工程师 一面面经](https://www.nowcoder.com/feed/main/detail/463a64c7df7e4efaac8c6ad32648b454)；[(秋招) 10.15 - 银泰百货 - 银泰星AI工程师 - 一面](https://www.nowcoder.com/discuss/942055584050733056)；[字节跳动 AI 应用开发一、二面](https://www.nowcoder.com/feed/main/detail/c1fbd2d203714b129e4e09736be5006a)；[科大讯飞 Harness 一面](https://www.nowcoder.com/feed/main/detail/b60a64c3934545c8aa7b7033ea9372a6)；[未注明公司 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/e30ca62858b840ba8d825877611a9bba)；[小厂AI应用开发面试](https://www.nowcoder.com/feed/main/detail/c9dd06bab88247348a5c42fd89646f3b)；[B-up 多模态 Agent 实习一面](https://www.nowcoder.com/feed/main/detail/92181e7f3e35406a90809e52ea8b3004)；[万兴科技多模态 AI 应用开发实习面试](https://www.nowcoder.com/feed/main/detail/8740a3d8bf8644b7991b87dd7035e23f)；[未注明公司教育 Agent 实习转正面试](https://www.nowcoder.com/feed/main/detail/0c1ce2157965452aa4298ed6e03b3197)；[实在智能 Agent 开发二面](https://www.nowcoder.com/feed/main/detail/2d328870cf574f55af48171c297077d3)；[科大讯飞二面](https://www.nowcoder.com/feed/main/detail/0d53d7c1b74744ce9446d91a1fe6ddcf)

**新手答**：“把文档切块，用 Embedding 模型转成向量，存进向量数据库，检索的时候做相似度匹配。”

**高手答**：

知识库构建是一个完整的数据工程管线，不只是“切块+向量化”：

```mermaid
flowchart LR
    A[数据源接入] --> B[格式解析]
    B --> C[清洗+预处理]
    C --> D[分块]
    D --> E[元数据提取]
    E --> F[Embedding+索引]
    F --> G[质量验证]
```

**1. 数据源管理**

知识库的数据来源不止一种——可能有 PDF 文档、内部 Wiki、数据库表、FAQ 列表。每种数据源需要不同的接入方式和更新策略。我做了一个统一的数据接入层，支持增量更新（文档有修改时只更新变更部分，不全量重建索引）。

**2. 格式解析**

不同格式的解析难度差异很大：
- 纯文本 / Markdown：直接处理，最简单
- PDF：需要 layout-aware 解析，保留标题层级和段落结构
- 表格（Excel / CSV）：要把二维表格转成模型能理解的文本描述
- 图片：用多模态模型提取图片内容描述

**3. 清洗 + 预处理**

去除无意义的内容（页眉页脚、重复段落、格式噪声），统一编码和格式。这一步看起来不起眼，但直接影响检索质量——垃圾进去，垃圾出来。

**4. 分块（详见下一题）**

**5. 元数据提取**

每个 chunk 除了内容本身，还标注了来源文档、章节标题、创建时间、文档类型等元数据。检索时可以用元数据做过滤（比如只搜最近一年的文档），也能在回答中标注信息来源。

**6. 质量验证**

构建完成后，用一组预设的测试查询跑一遍检索，验证能否召回预期的文档。这相当于知识库的“单元测试”。


RAG 运行时先做向量与关键词混合召回，再按元数据过滤、重排，截取受上下文预算约束的片段交给生成模型，并返回来源。文档规模应分别说明单文档大小、总文档量和切片数量；若规模变化较大，按类型统计并通过检索耗时和召回效果验证容量设计。


TXT通常按段落或固定长度切分，并保留重叠；Markdown优先按标题层级拆分，过大的章节再按段落递归切分；PDF先识别页眉页脚、标题、段落和表格，按版面顺序重建文本后再分块，避免跨页或跨表格语义断裂。

**追问补充**：LM Wiki可按原始文档、概念、实体、关系/规则和证据层组织：解析后先抽取概念与实体，做实体消歧和标准化，再依据共现、引用或规则生成带来源的边，并保留版本。新增规则先进入增量索引与灰度评测，验证召回、冲突和引用后再发布；旧规则通过版本、时效和优先级处理。

**追问补充**：可为切片分配稳定标识，分别生成向量、关键词和元数据索引，再用固定查询验证关联与过滤语义。增量更新应经过构建、验收和发布切换，读请求绑定已发布版本；版本字段只提供标记，本身不会自动保证跨索引一致可见。

**追问补充**：知识库可以复用已有 Wiki、文档库或业务库，通过连接器接入；自建部分主要负责清洗、统一元数据、权限过滤、切片索引和版本发布。无论来源是否自建，都要保留原文出处、更新时间与访问权限，检索结果带证据，避免把外部内容当作未经核验的事实。

**差距在哪**：新手描述的是最简流程——切块→向量化→存储。高手展示了完整的数据工程管线——数据源管理、格式解析、清洗、分块、元数据、质量验证，每个环节都影响最终检索效果。面试官考的是你有没有**端到端的数据工程思维**。

---

### Q：分块策略是怎么设计的？

> 来源：淘宝闪购 AI应用研发 一面 【腾讯AI应用开发一面追问：分块方案选型理由与指标量化】；[本轮来源](https://www.nowcoder.com/feed/main/detail/767320afaa484643842873c525a2b477)；[本轮来源](https://www.nowcoder.com/feed/main/detail/a8854ce3fa4b45cb8d73ec92c798a63b)；本轮追问：截取策略是什么？如果重要信息在后面怎么办？（[本轮追问](https://www.nowcoder.com/feed/main/detail/fbd28b541e1b4f498a58e84efb7314cf)）；[金蝶 Agent开发 一面](https://www.nowcoder.com/feed/main/detail/0cfe501739834deb90c2a1f741b7b7fe)；[shopee ai基础设施一面](https://www.nowcoder.com/discuss/939225085016031232)；[长鑫存储 AI 全栈开发一面](https://www.nowcoder.com/feed/main/detail/712626e9f6114e6ebdffe11d83d19ff7)；[未注明公司 Agent 技术面试](https://www.nowcoder.com/feed/main/detail/0979eecf57104fd483c8ad5c58e6632c)

**新手答**：“按 512 个 token 固定切分，块之间有 50 token 的重叠。”

**高手答**：

固定长度切分是最基础的方案，但真实文档用单一策略效果很差。我针对不同内容类型设计了不同的分块策略：

**1. 结构化文档（有标题层级的）**

按标题层级切分——每个二级标题下的内容作为一个 chunk。如果某个章节特别长，再按段落拆分。优势是每个 chunk 语义完整，不会把一个概念切成两半。

**2. 纯文本（无明显结构的）**

用滑动窗口切分，但不是固定 token 数，而是**按语义边界**——尽量在句号或段落结束处切分。块大小控制在 300-500 token，重叠 50-100 token。

**3. FAQ / 问答对**

每个 Q&A 对作为一个独立 chunk。这类内容天然就是自包含的，不需要额外切分。

**4. 表格**

表格不切分——每个表格作为整体保留，附带表头信息和所在章节的上下文描述。表格被切分后几乎不可用。

**关键经验**：

chunk 大小不是越小越好，也不是越大越好：
- 太小：语义不完整，检索到了但信息不够用，模型还得“脑补”
- 太大：检索精度下降，且占用上下文窗口

我最终的经验值是 300-500 token，但更重要的是**语义完整性**——宁可多给 50 token 也不要把一个完整论述切成两半。

**追问补充**：调优应建立带标准答案的查询集，分别评估召回率、上下文完整性和最终问答准确率。对 chunk 大小、overlap、切分规则做对照实验，并覆盖跨段落、表格和长文档等边界样本；上线后结合人工反馈和失败案例迭代。

**差距在哪**：新手用一刀切策略。高手针对不同内容类型（结构化文档、纯文本、FAQ、表格）设计了不同的分块方案，且理解 chunk 大小和语义完整性之间的 trade-off。面试官考的是你有没有**因材施策的工程判断力**。

**追问：overlap 参数的核心作用是什么？分片尺寸和上下文完整性怎么权衡？**

> 来源：蚂蚁 AI应用开发 二面

**overlap 的作用**：相邻 chunk 之间重叠一段内容，防止关键信息恰好落在切分边界上。比如一个完整的因果关系“因为A所以B”，如果 A 在 chunk1 末尾、B 在 chunk2 开头，没有 overlap 就会导致两个 chunk 都不包含完整的因果链。

**尺寸权衡的核心矛盾**：
- chunk 太小（<200 token）→ 语义不完整，检索到了但信息不够用
- chunk 太大（>1000 token）→ 检索精度下降（噪声多），且占用更多上下文窗口
- overlap 太大 → 索引膨胀，相似 chunk 过多导致去重困难
- overlap 太小 → 边界信息丢失

**实践经验值**：chunk 300-500 token + overlap 10%-20%（即 30-100 token）是多数场景的平衡点。但更重要的是按语义边界切分而非固定 token 数——宁可 chunk 大一点也不要把一个完整段落切成两半。

---

### Q：构建知识库时如何解析上传的表格或图片文件？

> 来源：淘宝闪购 AI应用研发 一面【[虾皮Agent一面](https://www.nowcoder.com/feed/main/detail/409dc8793a7b450eb51ee32c2b923d49)追问：文档里面存在表格、图片，如何处理？】；[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)；[经纬恒润ai应用开发一面面经](https://www.nowcoder.com/feed/main/detail/32d60ac358504e86aab2d634a15b996b)；[B-up 多模态 Agent 实习一面](https://www.nowcoder.com/feed/main/detail/92181e7f3e35406a90809e52ea8b3004)

**新手答**：“用 OCR 识别文字，然后和普通文本一样处理。”

**高手答**：

表格和图片是知识库构建中最难处理的两类文件，简单 OCR 远远不够。

**表格解析**：

表格的核心难点是**结构信息**——行列关系、合并单元格、表头嵌套。处理流程：

1. **格式识别**：Excel/CSV 直接读取结构化数据；PDF 中的表格需要用表格检测模型（如 Table Transformer）先定位表格区域
2. **结构提取**：识别行列关系，处理合并单元格和多级表头
3. **文本化**：把二维表格转成模型能理解的文本。两种方案：
   - Markdown 表格格式（适合简单表格）
   - 逐行描述，如“产品A的价格是99元，库存500件”（适合复杂表格）
4. **保留上下文**：表格不能脱离上下文——在表格前后附加所在章节的标题和描述

**图片解析**：

1. **分类**：先判断图片类型——流程图、数据图表、截图、照片
2. **多模态理解**：用多模态模型（GPT-4V / Claude Vision）生成图片描述。关键是 Prompt 设计——不是“描述这张图”，而是“提取这张图中的关键信息和数据”
3. **结构化输出**：如果是图表，要求模型提取具体数据点；如果是流程图，要求模型提取节点和边的关系

**实际踩坑**：
- PDF 中的表格是最痛苦的——扫描件里的表格 OCR 识别率低，且行列对齐经常出错
- 图片描述的质量高度依赖 Prompt——同一张图，好 Prompt 和差 Prompt 的输出质量天差地别
- 表格文本化后 token 消耗大，一个复杂表格可能占 500+ token

**差距在哪**：新手一句“用 OCR”就结束了。高手分别讲了表格和图片的完整处理管线，包括结构提取、文本化策略、上下文保留，且提到了实际遇到的问题。面试官考的是你有没有处理过**非纯文本数据**的真实经验。

**追问：跨页表格解析时，怎么保障表格的语义完整性？**

> 来源：蚂蚁 AI应用开发 二面（MinerU 项目深挖）

跨页表格是 PDF 解析中最棘手的问题——物理分页把一个语义完整的表格切成了两半。核心思路：

1. **跨页检测**：当页尾出现表格行但没有表格结束标志（如合计行或分隔线），且下一页开头也是表格行时，判定为跨页表格
2. **表头续接**：下半页通常没有重复表头——需要把上半页的表头信息自动拼接到下半页的数据行前面，恢复完整的行列语义
3. **合并验证**：合并后检查列数是否一致、数据类型是否匹配，防止误合并

MinerU 等工具的做法是先用版面分析模型定位表格区域，再用跨页检测逻辑判断是否需要合并。关键是**版面分析的准确性**——如果表格区域识别错误，后续所有处理都会出错。

---


### Q：知识检索时如何提升模型回答正确率？

> 来源：淘宝闪购 AI应用研发 一面；[度小满 - AI 全栈研发 - 三面](https://www.nowcoder.com/feed/main/detail/e98c29d76e854e2bbd1b40731d6ce715)

**新手答**：“多召回几条相关文档，让模型参考更多信息。”

**高手答**：

“多召回几条”可能反而降低正确率——无关信息越多，模型越容易被干扰。提升回答正确率需要在检索全链路上优化：

```mermaid
flowchart LR
    A[用户查询] --> B[查询改写]
    B --> C[多路召回]
    C --> D[精排/Rerank]
    D --> E[上下文组装]
    E --> F[生成回答]
    F --> G[答案校验]
```

**1. 查询改写**

用户的原始查询往往不适合直接做检索——口语化、信息不完整、或者一句话包含多个意图。改写策略：
- 关键词提取：从口语化表达中抽出核心检索词
- 查询扩展：补充同义词或相关概念
- 多角度改写：一个问题改写成 2-3 个不同表述，并行检索后合并结果

**2. 多路召回**

不只依赖向量检索——同时用 BM25 做关键词检索，两路结果用 RRF（Reciprocal Rank Fusion）合并。向量检索擅长语义匹配，BM25 擅长精确匹配，互补效果明显。

**3. 精排 / Rerank**

召回的 Top-20 结果用 Rerank 模型（如 bge-reranker）重新排序，取 Top-3 到 Top-5 送给生成模型。Rerank 的准确率远高于 Embedding 的初筛。

**4. 上下文组装**

不是把召回结果拼在一起就完了。需要：
- 去重：多路召回可能有重复结果
- 排序：最相关的放最前面（模型对开头信息的注意力更高）
- 截断：控制总上下文长度，避免超出模型有效处理范围

**5. 答案校验**

生成回答后，检查答案是否有检索结果支撑——如果模型说了一个检索结果里没有的“事实”，大概率是幻觉。可以加一个轻量的验证步骤，或者在 Prompt 里要求模型标注信息来源。

**追问补充**：高准确率场景应先建立带标准答案和引用依据的评测集，分别测召回率、精排命中率、答案事实一致性，并按问题类型调阈值。证据不足时让模型拒答或澄清，关键结论要求逐条引用来源，再用人工抽检和回归集验证改动。

**差距在哪**：新手只想到“多召回”——这是最直觉但往往适得其反的策略。高手展示了检索全链路优化——查询改写→多路召回→精排→上下文组装→答案校验，每个环节都有可测量的提升。面试官考的是你对 RAG 系统的**全链路优化能力**。

---

## 架构与性能优化

### Q：开发 Agent 过程中遇到的最大问题是什么？如果重新设计某一模块会怎么做？

> 来源：CVTE/AI应用工程师一面；[阿里云 SOC Agent Infra 一面](https://www.nowcoder.com/feed/main/detail/1bde9ba913d74ca6847962f679865f7e)；本轮追问：在PPT管线生成中遇到了哪些难题？你是如何克服的？（[本轮追问](https://www.nowcoder.com/feed/main/detail/1c1b97aa3ccb4b2a915eeed85d01107a)）；本轮追问：如何理解 Agent，开发中会遇到哪些问题？（[百度 AIGC 多模态智能体算法工程师二面](https://www.nowcoder.com/feed/main/detail/2d033fd6daa04e2aaad2282b75531bbc)）；[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)；[滴滴 java 一面 10.15](https://www.nowcoder.com/feed/main/detail/5b57de7f52e94f3f8985ee51f1f78a43)；[小红书 AI 全栈二面](https://www.nowcoder.com/discuss/945056130978394112)；[快手可灵 Agent Harness 一面](https://www.nowcoder.com/discuss/946891033357381632)；[科大讯飞羚羊 一面](https://www.nowcoder.com/feed/main/detail/e5141a1836ff4e8889edf42dcc85e86a)；[金蝶 软件开发 AI 岗一面](https://www.nowcoder.com/feed/main/detail/96615cf2fa874246b43c68bbc12dcc05)；[字节跳动技术二面](https://www.nowcoder.com/feed/main/detail/8d026c8fcd6f46e887f846231eb5b80a)；[网易云音乐全栈三面，只问项目。。](https://www.nowcoder.com/feed/main/detail/f777113fd1644e55a1b53270dd27d49f)；[Leqee乐其电商（乐其集团）Agent开发工程师 一面](https://www.nowcoder.com/feed/main/detail/d4d71b2d04844652b1ed6bf27d8d5060)；[华为 AI 应用技术面](https://www.nowcoder.com/feed/main/detail/a7dc754c8dda42c6baba7b9d30b4c38c)

**新手答**：“遇到过模型输出不稳定的问题，后来调了 Prompt 就好了。”

**高手答**：

最大的问题是**状态管理的复杂度指数增长**。

初期设计时，我把所有中间状态都放在 LangGraph 的 State 里——用户偏好、工具返回值、历史摘要、待办队列全堆在一起。随着功能迭代，State 字段从 5 个膨胀到 30+，每次加新功能都要改 State schema，节点之间的依赖关系变成蜘蛛网。

**如果重新设计**，我会做三件事：

1. **分层存储**：热状态（当前对话）留 State，温状态（会话级偏好）写 Redis，冷状态（长期记忆）落数据库。State 只保留当前节点执行必需的最小集

2. **事件驱动替代轮询**：原来每个节点都要检查“上一步有没有失败”“用户有没有新输入”，改成事件总线——状态变更发事件，订阅者各取所需

3. **Schema 版本化**：State 加 version 字段，新老节点共存时做兼容迁移，避免一改全改


Agent 是以大模型为决策核心、能根据目标自主规划并调用工具完成任务的系统。开发中还要重点处理规划偏差、工具调用失败、上下文过长、权限与安全、结果不可控及成本延迟等问题，并通过日志、超时重试、降级和人工兜底排查。

**追问补充**：RAG 侧还要重点处理召回不准、长文切分、引用丢失和上下文超限：通过离线评测集对比召回率与答案引用，调整切分、混合检索和重排策略，并限制证据范围。大模型输出不稳定时，用结构化 Schema、校验与重试兜底；AI 可用于生成测试样本、归纳失败案例，但最终以可复现评测验证。

**追问补充**：面试时还应明确自己的实际贡献：负责哪一层、做过哪些方案比较，以及为何取舍。例如在一致性、开发成本与运行性能之间权衡，并用故障案例或评测结果说明重构收益，避免只描述团队方案。

**差距在哪**：新手的回答太轻描淡写——“调了 Prompt 就好了”说明没做过复杂系统。高手描述了一个真实的架构演进痛点（状态膨胀），且给出了具体的重构方案。面试官考的是你对系统复杂度的认知和工程反思能力。

---

### Q：LangGraph 中的 State 怎么定义和流转？节点多了怎么防止状态膨胀？

> 来源：蚂蚁 AI应用开发 二面 【钉学科技 FDE 实习一面追问：State、Node、Edge 的设计优先级】；[本轮来源](https://www.nowcoder.com/feed/main/detail/51ff89e97d4949bd9db8e12a605b7aa9)；[药明康德（AI数据方向-二面）](https://www.nowcoder.com/feed/main/detail/365904cd189149ffb52c36286ab23b37)；本轮追问：如果做电商客服类 Agent，用 LangGraph 怎么设计工作流和节点？状态会怎么设计？（[阿里云一面](https://www.nowcoder.com/feed/main/detail/ceade00d742046d0bef6bee7fe7a7aad)）；本轮追问：讲一下LangGraph原理是什么？（[科大讯飞 Agent开发 一面](https://www.nowcoder.com/feed/main/detail/ec89f399f5e24573a019238282a9b912)）；本轮追问：所有节点都围绕共享state做读写，这种全局共享状态的设计，相比每个节点独立传参的朴素实现，实际带来了哪些额外的代价？（[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/724b6bc0f02b42e58ff7397be51df3b5)）；本轮追问：为什么选用 LangGraph？里面的主要状态节点是怎么样的？有没有设置过 checkpoint？有什么作用？（[携程agent开发一面](https://www.nowcoder.com/feed/main/detail/0d590f82f4f243b180ee923860010b94)）；[美团一面全栈开发日常实习面经](https://www.nowcoder.com/feed/main/detail/95e9fc44397d4118ba3946ef0d33b6da)；[高斯信息技术，ai开发工程师，一面](https://www.nowcoder.com/feed/main/detail/80a2ffb74adf42d9adec69ee3b7c73eb)；[微店ai全栈一面](https://www.nowcoder.com/discuss/940646573107650560)；[百奥算法实习面试](https://www.nowcoder.com/feed/main/detail/82830f3058fb41719350ac0b163f5a95)

**新手答**：“State 就是一个字典，每个节点往里面加数据。”

**高手答**：

设计顺序应当是 **State 契约优先，Node 次之，Edge 最后**。State 先定义跨节点共享的事实、字段所有者、生命周期和合并规则；Node 再围绕单一职责读取必要字段并返回最小更新，能确定性实现的校验、转换和副作用提交就不要交给 LLM；Edge 只表达路由、终止、重试和人工中断条件，不承载隐藏的业务状态。

原因是图画得再漂亮，也救不了坏的 State schema：字段语义不清会让节点互相耦合，多节点写同一字段会产生覆盖或 Reducer 冲突，版本升级时还会造成 Checkpoint 迁移困难。先稳定数据契约，再拆节点和连边，测试边界也会更清楚。

**State 的定义逻辑**：

LangGraph 的 State 是一个 TypedDict（或 Pydantic Model），定义了图执行过程中所有节点共享的状态结构。每个节点接收当前 State 作为输入，输出 State 的更新部分——框架自动做合并。

```text
State = {messages: [], current_step: str, tool_results: {}, user_intent: str}
Node_A(state) → {"current_step": "search", "tool_results": {"query": "..."}}
→ 框架合并后传给下一个节点
```

关键设计：State 的字段用 **Annotated 类型 + Reducer 函数**控制合并策略。比如 `messages` 字段用 `add` reducer（追加），`current_step` 用默认 reducer（覆盖）。

**状态膨胀的防治**：

节点多了之后，State 对象容易膨胀——每个节点都往里塞数据，最终 State 变成一个巨大的字典，内存和序列化成本都很高。

1. **分层 State**：把 State 拆成全局 State 和节点局部 State。全局 State 只存跨节点共享的核心信息（如 messages、current_step），节点内部的中间计算结果用局部变量，不写入全局 State
2. **及时清理**：工具调用的原始返回值处理完后，只保留摘要或结论，不保留原始数据。可以在节点末尾显式清理不再需要的字段
3. **Checkpoint 策略**：LangGraph 内置 Checkpoint 机制。对于长流程，定期保存 Checkpoint 到外部存储，清理内存中的历史 State。需要回溯时从 Checkpoint 恢复

**多轮对话→用户画像的实现路径**：

在 Agent 系统中，多轮对话信息提炼为结构化用户画像是记忆系统的关键能力。实现路径：

1. **实体提取**：每轮对话后，用轻量 Prompt 提取用户提到的偏好、约束、历史行为等结构化信息
2. **画像合并**：新提取的信息与已有画像做合并——新信息覆盖旧信息（如地址变更），偏好类信息做增量追加
3. **入库持久化**：画像存入用户维度的数据库（PostgreSQL / MongoDB），按 user_id 索引，每次会话开始时加载到 State 中


电商客服可按“意图识别→检索商品或订单→调用查询/售后工具→结果校验→回复或人工转接”建图；State 保留会话、用户标识、意图、证据、工具结果和审批信息。共享 State 会增加序列化、字段耦合、并发合并冲突及敏感数据暴露成本。Checkpoint 用于暂停审批、失败重试、回放排障，恢复时需保证工具节点幂等。

**差距在哪**：新手只知道 State 是字典。高手展示了 Reducer 合并策略、状态膨胀防治（分层+清理+Checkpoint）、以及用户画像的完整实现路径。面试官考的是你对有状态 Agent 框架的工程理解深度。

---

### Q：你的 Agent 系统还有哪些未充分优化的地方？你的改进路线图是什么？

> 来源：淘宝闪购 Agent 一面【[viture agent平台开发 一面](https://www.nowcoder.com/feed/main/detail/c4c614b12d564af3b37c30c241072973)追问：AI Agent系统的优化过程如何？】；[本轮来源](https://www.nowcoder.com/discuss/926928449204129792)；[本轮来源](https://www.nowcoder.com/feed/main/detail/46556042061840eca6af69727e72909c)；本轮追问：距离真正上线还有哪些工作要做？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)）；本轮追问：描述一下你的项目中，算子部分你整体做了什么优化工作，实现的原理（[0915 百度二面](https://www.nowcoder.com/feed/main/detail/d4397071257a4ea69735f7f0a8f7dc1e)）；本轮追问：从单体 Agent 升级为职责分离多 Agent 加黑板调度方案，需要放弃哪些优化路线？最终选型的核心原因是什么？（[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/e7981675c7a44b098d97e90a854f9c3c)）；本轮追问：如果项目预算被严格卡死，只允许使用单Agent且不能调用两个模型，如何避免准确率大幅下滑？有哪些优化手段？（[9.20 汇川技术 数字化全栈工程师 一面](https://www.nowcoder.com/feed/main/detail/28032c48a90c4f69827704deb3fae34c)）；[记录最爽，不折腰的一次面试：小红书秋招一面](https://www.nowcoder.com/feed/main/detail/bebc8a5d22d141d09efc4e0a74031365)；[同花顺一面 10.9](https://www.nowcoder.com/feed/main/detail/9bcb709926ff4fbdb522179049d5b6da)；[多点数智 FDE AI 初面](https://www.nowcoder.com/feed/main/detail/4bb1b5e7da1643fcab1884f6abd7c056)

**新手答**：“目前已经比较完善了，主要是一些小bug需要修。”

**高手答**：

这道题面试官考的是**自我认知深度**——你能不能准确识别系统短板，并给出有优先级的改进方案。最忌讳说“没什么大问题”，因为面试官一定比你更清楚哪里有问题。

**常见的未优化方向**（按优先级排序）：

**1. 缺闭环反馈机制（最关键）**

当前大部分 Agent 系统是“开环”的——任务完成后没有量化评估，不知道做得好不好。改进方案：
- 基于任务完成率的自动评分
- 用 DPO/PPO 微调 planner，让规划器从历史成功/失败中学习
- 多版本 Agent 沙盒 ELO 竞争选优

**2. 缺量化评测体系**

离线评测不够，需要：
- 历史任务回测 + 仿真环境双验证
- 分维度评测（规划准确率、工具选择正确率、输出质量）
- 回归测试：每次改动后自动跑 baseline 对比

**3. 缺元认知能力**

Agent 不知道自己“不知道”——对低置信度任务没有主动上报机制。改进：加入自评分模块，置信度低于阈值时主动暂停并请求人工介入。

**回答策略**：先承认 1-2 个真实短板（表明你深入思考过），再给出具体改进方案和优先级排序（表明你有行动力）。坦诚讲一个 60 分但你能说清楚为什么的系统，比吹一个 90 分但经不起追问的系统强得多。


算子优化可围绕性能瓶颈做：用 profiling 定位热点后进行算子融合，减少 kernel 启动和中间张量读写；通过布局转换、内存复用、批处理或异步流水隐藏搬运开销；对高频算子做缓存或专用实现，并以精度、形状兼容性和回归基准验证收益，异常时保留通用算子回退。


若升级为职责分离的多 Agent 加黑板调度，将放弃部分单体链路的低延迟、简单编排和统一上下文优化，换取隔离性与可扩展性；核心依据是任务复杂度、故障边界和并行收益，而非盲目堆组件。预算只允许单 Agent、单模型时，可用任务分类、结构化提示词、少样本示例、工具白名单、检索增强、结果校验与失败重试降低准确率损失，并用离线回测验证。

**追问补充**：观测查询应按时间、run_id、任务和失败类型建立索引，采用列式或预聚合存储，避免默认扫描原始事件，并对高频看板做缓存。优化按影响面分级：先处理安全、数据正确性和高频阻断缺陷，再处理稳定性、延迟和体验问题；每项改动用离线集、线上灰度和回归指标验证，结果沉淀到 Runtime、CLI 与 Skill 的版本迭代。

**差距在哪**：新手要么说“没什么问题”（缺乏自我认知），要么列一堆问题但没有优先级（缺乏判断力）。高手能准确识别核心短板，按影响优先级排序，并给出可落地的改进路线图。面试官考的不是你的系统有多完美，而是你对系统的**反思深度**和**改进能力**。

---

### Q：项目为什么选择 E2B 沙箱？选型理由和优势是什么？

> 来源：CVTE/AI应用工程师一面；[本轮来源](https://www.nowcoder.com/discuss/927597050630270976)；本轮追问：这个沙箱是数据上的沙箱，还是执行上的沙箱？（[本轮追问](https://www.nowcoder.com/feed/main/detail/fbd28b541e1b4f498a58e84efb7314cf)）；[【社招】腾讯一面面经](https://www.nowcoder.com/feed/main/detail/668c7f4007b44fc7b878f55eb01e6e11)；本轮追问：Codex/Claude Code 等工具的本地沙箱如何做？（[9.15科大讯飞AI应用一面](https://www.nowcoder.com/feed/main/detail/aece93373f9c47ea95c831aef6471886)）；[10.8 pdd秋招 agent 一面](https://www.nowcoder.com/feed/main/detail/b7c5a262265f41e6ab95c008f7dd31de)；[科大讯飞 Harness 一面](https://www.nowcoder.com/feed/main/detail/b60a64c3934545c8aa7b7033ea9372a6)；[StepFun（阶跃星辰） AI 评测算法 一面](https://www.nowcoder.com/feed/main/detail/68924c2475314c068f0bb31dc2b2a732)

**新手答**：“E2B 比较方便，可以直接在云端跑代码。”

**高手答**：

选 E2B 的核心决策逻辑是**安全隔离 + 开发效率 + Agent 适配度**三个维度：

**1. 为什么需要沙箱**

Agent 执行代码有两个硬需求：① 不能让 Agent 的代码破坏宿主环境；② 需要一个可重置的干净环境来复现和调试。本地 Docker 虽然也能隔离，但生命周期管理、网络配置、环境预装都需要自己做。

**2. E2B 的核心优势**

- **秒级启动**：沙箱实例 ~300ms 冷启动，适合 Agent 频繁创建/销毁的模式
- **SDK 原生支持 Agent**：提供 `run_code()` 接口，天然适配 tool_use 的输入输出格式
- **文件系统持久化可选**：短期任务用临时沙箱，长周期任务可挂载持久化存储
- **多语言支持**：Python/JS/Shell 都能跑，不用为每种语言维护不同镜像

**3. 对比其他方案**

| 方案 | 优点 | 缺点 |
|------|------|------|
| 本地 Docker | 完全可控、无网络延迟 | 运维成本高、环境漂移 |
| Modal / Fly.io | 算力灵活 | Agent 适配差、启动慢 |
| E2B | Agent 原生、秒级启动 | 依赖外部服务、调试链路长 |

最终选 E2B 是因为我们的场景是**高频短任务**（每次 Agent 调用跑几秒代码就结束），E2B 的快启动 + 自动回收完美匹配。


本地工具通常以独立进程或容器运行：用 namespace/权限隔离文件系统、网络和进程，用 seccomp/白名单限制系统调用，并以 cgroup 限制 CPU、内存和执行时长；工作区按任务临时创建，默认无宿主密钥和外网，危险操作需人工批准。需用越权、网络和资源耗尽用例验证隔离边界。

**追问补充**：一种部署建议是让外部编排服务持有模型凭证和会话控制，沙箱只接收完成任务所需的代码与数据，通过受限通道回传结果。模型 API 是否在沙箱内取决于应用实现，不是 E2B 的统一保证；应验证网络、凭证注入、文件范围与销毁后的状态处理。

**差距在哪**：新手只说“方便”，没有决策维度。高手从需求出发（为什么要沙箱）→ 选型对比（各方案 trade-off）→ 场景匹配（为什么选这个），展示了完整的技术决策过程。

---

### Q：先做自我介绍，然后简单讲一下自己做过的 Agent 项目

> 来源：视频面经汇总【[钉钉二面](https://www.nowcoder.com/discuss/925181638412091392)追问：介绍一下你之前做的 Agent。】；本轮追问：你做过的项目里面哪个挑战最大？讲清楚：业务背景、问题、你的方案、输出结果、最有技术含量的点。（[理想智能体应用开发一面](https://www.nowcoder.com/feed/main/detail/5857f695ca2c4edda99e2befd20afafd)）；[满帮ai全栈](https://www.nowcoder.com/discuss/941738854376087552)；[10.15 阶跃星辰 开发者关系技术向实习一面](https://www.nowcoder.com/feed/main/detail/277091082aa9484a96a15d49af4b047a)；[国药控股广东生物科技AI agent](https://www.nowcoder.com/feed/main/detail/18d271f86bda4d81afb30f02164352f1)；[快手ai全栈一面](https://www.nowcoder.com/discuss/939918937486016512)；[携程 Agent 二面](https://www.nowcoder.com/feed/main/detail/fc1899a553c7462585f18749c4b37bbb)

**新手答**：“我是XX大学XX专业的，做过一个基于 LangChain 的 RAG 项目，用了向量数据库和大模型。”

**高手答**：

自我介绍 + 项目概述是面试的前 3 分钟，决定了后续 40 分钟面试官问什么方向。好的开场需要做到**30 秒定调 + 60 秒讲项目核心亮点**。

**自我介绍框架（30 秒）：**
- 一句话背景（学校/公司 + 方向）
- 一句话定位（“我主要做 Agent 工程化落地”）
- 一句话核心优势（“完整经历了从 Demo 到生产的全流程”）

**项目概述框架（60 秒）：**

```text
① 一句话说项目是什么："一个面向XX场景的智能XX Agent"
② 一句话说核心技术选型："基于 LangGraph 构建，用 ReAct 模式做推理，RAG 做知识增强"
③ 一句话说规模/效果："服务XX用户，日均XX次调用，准确率从XX提升到XX"
④ 一句话说你的核心贡献："我负责了XX模块的设计和实现，解决了XX难题"
```

**高手示例**：
“我之前做了一个企业级知识问答 Agent，面向内部 2000+ 员工。技术上基于 LangGraph 实现 ReAct 推理循环，RAG 管线用混合检索（BM25 + 向量）+ BGE-Reranker 精排。我主要负责工具管理和记忆模块——工具这块落地了动态路由 + Schema 校验，把工具调用正确率从 68% 提到 91%。记忆这块做了三层架构，解决了长对话遗忘问题。”

**关键技巧**：
- 讲项目时主动埋“钩子”——你希望面试官追问的方向就多说一句
- 数字比形容词有力：用“68% → 91%”而非“效果有明显提升”
- 不要试图面面俱到——重点讲 1-2 个深度模块，其他一笔带过


被追问最大挑战时，按“业务背景—核心问题—个人方案—结果验证—技术难点”展开：先说明谁在什么场景受阻，再讲架构取舍、关键链路和失败处理，最后用可核验指标或对比实验说明产出，并明确哪些设计由自己负责。

**追问补充**：可先说明知识问答与工具执行的目标，再介绍模型适配、检索、工具契约、会话状态和失败处理各由谁负责。若采用 LangChain，按当前 `create_agent` 与中间件接口解释组合方式，并指出自研逻辑；以任务回放、测试和调用证据说明框架带来的实际收益。接口见 [LangChain 概览](https://docs.langchain.com/oss/python/langchain/overview)。

**差距在哪**：新手的自我介绍是平铺直叙的简历复述，面试官听完不知道该问什么。高手的开场是精心设计的“引导”——通过数字和技术关键词，把面试官的追问引向你最有准备的方向。

---

### Q：你的 Agent 和别人开发的相比，核心差异是什么？

> 来源：淘宝闪购 Agent 一面；本轮追问：你们的 Agent 开发是全部自主化开发的，还是基于第三方平台改造的？（[本轮追问](https://www.nowcoder.com/feed/main/detail/31bdec3009dd4557936291038fae6bc0)）；本轮追问：我做的这种后台开发的一些 Agent 和他们游戏里的 Agent 有什么不同？（[本轮追问](https://www.nowcoder.com/feed/main/detail/85a64d94c3374a10afa20d7466d24d5d)）；[本轮来源](https://www.nowcoder.com/feed/main/detail/bb8c28105f364770b57ff5eb5649cc60)；[9.21 货拉拉二面](https://www.nowcoder.com/feed/main/detail/ec5dba791f4f457490c373194d2f20c2)；[虾皮 SSC 日常实习二面](https://www.nowcoder.com/feed/main/detail/1bcca5bfb24a484c969b9a2ef6b92fd7)；[虾皮 SSC 研发实习一面](https://www.nowcoder.com/feed/main/detail/d36f2085c11d4a188fbff35bc89f48d0)

**新手答**：“我用了更好的模型，效果更好。”

**高手答**：

当大家用的模型和框架趋同时，差距体现在**工程打磨的细节**：

**1. 严格的 Function Schema 校验**

不依赖模型自觉遵守格式——在工具调用前加一层 schema 校验，格式不合规直接拒绝并要求模型重新生成。用格式错误率和修复后的成功率验证收益。

**2. CLI 封装原子化操作**

把常用的多步操作封装成单条 CLI 命令——模型一次调用完成，而不是分 3-5 步分别调用。比较相同任务下的 Token 消耗和失败恢复次数。

**3. 针对业务裁剪工具集**

不用 MCP 通用协议暴露全量工具，而是按任务类型预筛——每个任务只暴露 5-8 个相关工具，而不是 50+ 个全量工具。同时检查正确工具是否被过滤掉。

**回答框架**：

```text
差异 = 不是"用了什么" × 而是"怎么用"
     = Schema 校验减错误 + CLI 封装降 token + 工具裁剪提准确率
```

**追问补充**：对比编码助手与消息渠道里的业务助手，先选同一个可验收任务。前者可能以代码改动和测试为交付物，后者要处理会话归属、异步通知和业务回执。展示一次故障恢复比引用没有基线的提升比例更可信。

**差距在哪**：新手用模型和框架的选择来回答差异。高手用工程打磨细节来回答——Schema 校验、CLI 封装、工具集裁剪。面试官考的是你有没有超越“调 API”层面的工程能力，以及你能不能用数据量化差异。

---

### Q：你的系统有没有用到 ReAct 模式？怎么用的？

> 来源：淘宝闪购 AI应用研发 一面 【美团食杂后端一面同题：如何基于 ReAct 架构开发的】；[互联网金融 Agent 开发三面](https://www.nowcoder.com/feed/main/detail/88c55ee65af04ac98c218b9d17c47a71)；[中科曙光 AI Agent 一面](https://www.nowcoder.com/feed/main/detail/9ca655a5f5a9472da0c27670c8cc9d8c)；[苏州博世 AI 工程师学员技术面](https://www.nowcoder.com/discuss/961947793298419712)；[未注明公司 AI 应用开发一面](https://www.nowcoder.com/feed/main/detail/8e1b513f99054bebbdcfdb4cefd5991c)

**新手答**：“用了 ReAct，就是让模型先 Thought 再 Action 再 Observation，循环执行。”

**高手答**：

用了，但不是所有模块都用 ReAct，哪里用、哪里不用是有考量的。

**用了 ReAct 的地方——开放性任务处理**：

用户提的需求不确定需要几步、调用哪些工具时，用 ReAct 模式让 Agent 自主决策。具体实现：

```text
循环（最多 N 轮）：
  1. 模型输出 Thought（分析当前状态、决定下一步）
  2. 模型输出 Action（选择工具 + 参数）
  3. 系统执行工具，返回 Observation
  4. 将 Observation 追加到上下文，回到 1
  5. 模型判断任务完成 → 输出最终回答
```

**没用 ReAct 的地方——确定性流程**：

比如“查询订单状态”这种流程固定的任务，直接用硬编码的流程：解析订单号→调数据库→格式化返回。用 ReAct 反而引入不确定性——模型可能先搜索、再查数据库、再搜索一次，白白消耗 token。

**做了哪些改造**：

1. **最大轮次限制**：防止 Agent 陷入循环。超过 N 轮（我设的 5 轮）强制退出，给用户返回“任务太复杂，请拆分”的提示
2. **Thought 压缩**：每轮的 Thought 会累积在上下文里，轮次多了 token 消耗大。我在第 3 轮后对之前的 Thought 做摘要压缩
3. **Observation 截断**：工具返回结果太长时（比如搜索返回 10 条结果），只保留前 3 条最相关的摘要，避免上下文爆炸

**追问补充**：ReAct 描述如何根据观察决定下一步，图描述节点和允许的转移。两者可以同时出现：用图固定权限与验收节点，在允许循环的子图内由模型选工具。见 [LangGraph 图接口](https://docs.langchain.com/oss/python/langgraph/graph-api)。

**差距在哪**：新手能复述 ReAct 的定义——Thought-Action-Observation。高手能说清楚在系统的哪些模块用了 ReAct、哪些没用、为什么这样分、做了哪些工程化改造。面试官考的是你对 ReAct 的理解是**停留在论文层面还是有落地经验**。

---

### Q：你做过的不同 AI 项目之间，核心技术差异是什么？

> 来源：数据智能查询平台面试（通用化：订单售后问答 vs 数据智能查询）；本轮追问：你在电信实习项目中使用了哪些技术栈（如Dify、LangChain）？（[本轮追问](https://www.nowcoder.com/feed/main/detail/1c1b97aa3ccb4b2a915eeed85d01107a)）；本轮追问：研究生阶段几个强化学习项目的整体研究思路是什么？项目之间有关联吗？（[本轮追问](https://www.nowcoder.com/feed/main/detail/46556042061840eca6af69727e72909c)）；本轮追问：Agent 的项目你做了什么？你觉得其中的难点在哪里？（[本轮追问](https://www.nowcoder.com/feed/main/detail/5b7e7cb510914d3baa40af22ce602b4c)）；[字节Agent开发后端 日常实习一面凉面](https://www.nowcoder.com/discuss/932295617999622144)；[美团Agent一面凉经](https://www.nowcoder.com/feed/main/detail/18fa4134edb14e8c901787ee5cd33ace)；[深度赋智 Agent 算法 / 开发一面](https://www.nowcoder.com/discuss/947993571775242240)

**新手答**：“一个用了 RAG，一个用了 Agent。”

**高手答**：

面试官问这个问题，是想看你能不能**抽象出不同 AI 系统的本质差异**，而不只是功能罗列。以“数据查询 Agent”和“知识问答 Agent”为例：

| 维度 | 数据查询（Text2SQL） | 知识问答（RAG） |
|------|---------------------|----------------|
| 输出形式 | 结构化（SQL + 表格结果） | 非结构化（自然语言段落） |
| 正确性验证 | 可自动验证（SQL 能执行 + 结果集对比） | 难自动验证（需人工判断答案质量） |
| 知识来源 | 数据库 Schema + 业务规则 | 文档/FAQ/历史对话 |
| 核心难点 | 业务语义对齐（相同词在不同场景含义不同） | 检索相关性 + 生成忠实度 |
| 架构选型 | 偏 Workflow（DDL→规则→生成→校验，流程确定） | 偏 Agent（需要多轮检索、追问、工具调用） |
| 评测方式 | 精确匹配 + 执行准确率（客观） | RAGAS + 人工评分（主观+客观） |

**高手的表达框架**：
1. 先一句话概括差异本质：数据查询 Agent 是“确定性高但业务规则复杂”，知识问答 Agent 是“灵活性高但质量难保证”
2. 再从 3 个维度展开：输出形式、验证方式、核心瓶颈
3. 最后说迁移经验：“我从 Text2SQL 项目中学到的规则层沉淀方法，后来迁移到知识问答项目的 Prompt 约束设计中”

**差距在哪**：新手按功能罗列（这个用了A技术，那个用了B技术），没有深层对比。高手能抽象出“确定性 vs 灵活性”的本质差异，并从验证方式、评测方式等维度做结构化对比。面试官考的是你的技术视野——同一个人做过多个项目后，有没有形成方法论。

---

### Q：怎么提升模型回答的性能？

> 来源：淘宝闪购 AI应用研发 一面；本轮追问：如果现在用当下性能比较强的模型，你会从哪些角度去优化这个项目？（[苏州科达AI业务开 - 9月15日 - 一面 - 秋招](https://www.nowcoder.com/discuss/929790487429382144)）；[携程agent开发一面](https://www.nowcoder.com/feed/main/detail/0d590f82f4f243b180ee923860010b94)；本轮追问：针对图像依赖比较严重的题目，怎么提高模型表现？（[阿里千问C端一面凉经-7.2](https://www.nowcoder.com/discuss/932006434923958272)）

**新手答**：“用更好的模型，或者加缓存。”

**高手答**：

性能优化分两个维度：**响应速度**和**回答质量**。面试官问的“性能”通常两个都包含。

**响应速度优化**：

| 策略 | 效果 | 适用场景 |
|------|------|---------|
| 流式输出 | 用户感知延迟从 5s 降到 <1s | 所有对话场景 |
| 语义缓存 | 相似问题命中缓存，响应 <100ms | 高频重复查询 |
| 模型路由 | 简单问题用小模型，复杂问题用大模型 | 混合难度场景 |
| 并行工具调用 | 多个独立工具同时执行 | 多工具任务 |
| Prompt 精简 | 缩短系统 Prompt，减少输入 token | 所有场景 |

**语义缓存**是我做的最有效的优化——很多用户的问题本质上是相同的，只是表述不同。用 Embedding 做相似度匹配，相似度超过阈值直接返回缓存的回答，省掉模型调用。

**模型路由**也很关键——简单的打招呼、FAQ 类问题用小模型（成本低、速度快），复杂的多步推理任务才用大模型。路由本身用一个轻量的分类器实现。

**回答质量优化**：

1. **Prompt 迭代**：这是持续的工作。每次发现 bad case，分析是 Prompt 不清晰还是检索不准，针对性调整
2. **检索优化**：回答质量很大程度取决于检索质量（前面几题已详细讲了）
3. **输出格式约束**：对于需要结构化回答的场景（如对比分析、步骤指引），在 Prompt 里要求特定输出格式，避免模型“自由发挥”出不可控的结果


图像依赖强时，应优先优化视觉链路：统一分辨率和裁剪策略，必要时先做 OCR、检测或表格解析，再把结构化结果与原图按需交给多模态模型；同时评估图像压缩、视觉 token 数、检索到的相关区域，并用图像题专项集分别验证识别、定位和最终回答质量。

**差距在哪**：新手只想到一两个点（换模型、加缓存）。高手从响应速度和回答质量两个维度展开，列出了流式输出、语义缓存、模型路由、并行调用、Prompt 精简等具体策略，且能说清楚每个策略的效果和适用场景。面试官考的是你有没有**系统性的性能优化思维**。

---

### Q：新闻交易 Agent 项目管线如何搭建？Agent 响应延迟是多久？新闻到交易完成需要的时间？

> 来源：币安 AI大模型实习一面

**新手答**：“抓新闻然后分析情感，然后交易。延迟几秒吧。”

**高手答**：

新闻交易 Agent 的管线设计核心是**低延迟 + 高置信度的平衡**——速度决定了能不能跑赢市场，准确度决定了会不会亏钱。

**管线架构**：

```mermaid
flowchart LR
    A["新闻源\nRSS/WebSocket/API"] --> B["新闻抓取 Agent"]
    B --> C["情感/事件分析 Agent"]
    C --> D["交易信号生成 Agent"]
    D --> E["风控校验"]
    E --> F["交易执行 Agent"]
```

**延迟拆解**：

| 环节 | 延迟范围 | 关键因素 |
|------|---------|---------|
| 新闻抓取 | <1s（WebSocket） / 5-30s（RSS 轮询） | 数据源接入方式 |
| 情感分析（LLM 推理） | 500ms-2s | 模型大小、Prompt 长度 |
| 信号生成 + 风控校验 | 100-300ms | 规则引擎，非 LLM |
| 交易执行（API 调用） | 50-200ms | 交易所 API 响应 |

**端到端延迟**：最快 2-5s（WebSocket + 轻量模型快速路径），典型场景 10-30s（含 LLM 深度分析）。

**关键工程优化——双通道设计**：

```mermaid
flowchart TB
    N["新闻事件"] --> CL{"分类器\n（规则 + 轻量模型）"}
    CL -->|"高置信度关键词命中\n（如'降息''暴雷'）"| FP["快速路径\n小模型情感分析 + 规则信号"]
    CL -->|"需要深度理解"| SP["慢速路径\n大模型深度分析"]
    FP --> EX["交易执行"]
    SP --> EX
```

不是所有新闻都走完整的 LLM 分析链路。用小模型做快速初筛，只有高置信度信号直接触发交易；模糊信号才走大模型深度分析。这样 80% 的明确信号在 2-3s 内完成，只有 20% 的复杂情况需要 10-30s。

**项目中的关键决策**：

1. **新闻去重**：同一事件多个源报道，用实体+时间窗口去重，防止重复触发交易
2. **置信度阈值**：情感分析结果带置信度，低于阈值不交易——宁可错过也不乱开仓
3. **风控硬限**：单次最大仓位、日亏损上限、同方向连续交易冷却期——Agent 不能绕过这些约束

**差距在哪**：新手只描述了“抓→分析→交易”的流水线，没有延迟量化也没有工程优化。高手给出了每个环节的延迟数据、双通道分流设计、和关键工程决策（去重、阈值、风控）。面试官考的是你对实时系统的工程化理解——不只是“能跑”，而是“能跑得快且不出错”。

---

## Q：视频 AI Agent 项目主要解决什么业务问题？

> 来源：[阿里 Token Foundry AI应用研发三面面经（三面挂）](https://www.nowcoder.com/feed/main/detail/bfd43b5c66784add8fbf5893c164697a)；[阿里 Token Foundry AI应用研发二面面经](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)；本轮追问：请分享一个你做过的最具技术挑战、最值得深入探讨的大模型应用项目，它要解决什么问题，核心难点在哪？你又是如何攻克的？（[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/724b6bc0f02b42e58ff7397be51df3b5)）；[秋招第二挂 小红书](https://www.nowcoder.com/feed/main/detail/90c05c87e0414708976ab28b20a51d36)；[Awaken AI Agent 一面](https://www.nowcoder.com/discuss/943194203725570048)；[字节跳动交易与广告 AI 全栈实习面试](https://www.nowcoder.com/feed/main/detail/406c2c0d878f4e2fb354b63d9a701bb8)
> 来源：[阿里 Token Foundry AI应用研发二面面经](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)；[阿里 Token Foundry AI应用研发三面面经（三面挂）](https://www.nowcoder.com/feed/main/detail/bfd43b5c66784add8fbf5893c164697a)

**新手答**：让用户用自然语言检索、理解和总结长视频，减少人工浏览成本。

**高手答**：

先明确用户任务：按主题找片段、问答、摘要或剪辑建议；管线负责视频切片、ASR/OCR/视觉特征、向量检索和工具调用，Agent 负责规划和证据聚合。输出带时间戳引用，无法确认时拒答；以命中率、答案引用准确率、延迟和单次成本评估，并处理版权和隐私。


回答时应落到一个具体挑战：长视频中跨模态信息和时间戳容易错位，导致召回证据不足或答案幻觉。可说明通过统一时间轴、分层切片、混合召回与引用校验逐步解决，并用离线标注集和线上延迟、引用准确率验证效果。

**差距在哪**：考察项目目标、系统边界和可量化效果。

---


## Q：跨机票、地铁与导航的地图 Agent，如何划定 Agent、数据和工具边界？

> 来源：地图 Agent 二面（2026-08-24）；[快手电商大模型应用开发一面（已offer）](https://www.nowcoder.com/feed/main/detail/acc9c99b46e7489386bab12b47b56c11)

**新手答**：“用一个主 Agent 识别意图，再分别调用机票、地铁和导航 API，最后汇总结果。”

**高手答**：

先按职责而不是页面拆边界。Agent 负责不确定性决策：理解“明早到机场赶航班”这类跨域目标、澄清缺失约束、规划候选行程并在异常时重规划；确定性的时刻计算、路径搜索、票价库存、下单与支付必须由工具或领域服务完成。硬规则如最短换乘时间、支付确认、权限和风控由代码门禁执行，不能交给模型自由判断。

数据层区分三类：静态地图与站点拓扑走版本化空间索引；实时路况、地铁状态、航班与库存带来源、更新时间和 TTL；用户位置、行程与偏好按最小权限隔离。Agent 只消费统一的领域对象和证据引用，不直接拼接各供应商原始响应。跨域实体使用稳定 ID、时区、坐标系和时间语义，避免“北京站”、本地时间或步行入口映射错误。

工具按原子业务能力暴露，如地点解析、路线候选、地铁可达性、航班查询、库存确认和订单提交。查询工具可并行、幂等且可缓存；写工具要求幂等键、明确确认、审计和补偿。编排器根据依赖 DAG 组合：先解析起终点与时间窗，再并行查航班和接驳候选，最后用到达裕量、价格、换乘和可靠性做确定性约束过滤，模型只解释和排序合格方案。任何实时数据过期或库存变化都触发重新确认，不能沿用旧 Observation 下单。

**差距在哪**：新手按三个业务名堆 API，高手把概率决策、权威数据和确定性副作用分开，并处理跨域 ID、时间、实时性、幂等与补偿边界。

---


## Q：视频 Agent 的 VideoContext 数据结构应如何设计？

> 来源：[阿里 Token Foundry AI应用研发二面面经](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)；[阿里 Token Foundry AI应用研发三面面经（三面挂）](https://www.nowcoder.com/feed/main/detail/bfd43b5c66784add8fbf5893c164697a)

**新手答**：保存视频标识、时间范围、片段特征、转写和当前任务状态。

**高手答**：

建议包含 `video_id`、版本、`duration`、`segments[{start,end,asr,ocr,frames,embedding_ref}]`、用户查询、已召回证据、工具轨迹和 token budget；大对象放对象存储，Context 只存引用。定义 schema 版本和校验，时间戳统一单位，支持增量更新、过期和权限过滤，避免把整段视频塞进上下文。

**差距在哪**：考察上下文建模、可追溯性和存储边界。

## Q：表格解析后如何保证结构和数值正确？

> 来源：[上海沐润天海文化科技 agent开发一面](https://www.nowcoder.com/discuss/928253581973553152)

**新手答**：通过格式校验、总计核对和抽样人工检查来验证。

**高手答**：

解析时保留单元格坐标、合并关系和类型；用 schema 校验列数、日期、金额精度及必填项，执行行列总计、跨页连续性和单位检查。对低置信 OCR 标记并复核，和原图做可视化 diff；入库前保存原文件、解析版本和校验结果，失败则阻断下游。

**差距在哪**：考察数据质量证据链，而不是只说“调用 OCR”。


## Q：如何介绍 PPT 自动生成管线的技术栈并说明选型？

> 来源：[9.7传音控股AI测试开发实习生](https://www.nowcoder.com/feed/main/detail/1c1b97aa3ccb4b2a915eeed85d01107a)

**新手答**：按输入解析、内容生成、版式编排、文件渲染和服务部署分层说明。

**高手答**：

解析层处理文档和图片，规划层用 LLM 输出结构化大纲，版式层用模板/约束布局生成 PPTX，渲染层转图片做视觉回归，服务层提供队列、对象存储和任务状态。每层定义 schema 和可替换接口；以生成成功率、版式缺陷率、耗时和成本验证选型，避免把模型直接拼接成文件。

**差距在哪**：考察是否掌握项目全链路和技术取舍。


## 推荐阅读

项目拷打题的知识基础，可以在以下维度文章中深入学习：

- 工具设计相关 → [工具管理：参数校验、工具路由与百级工具库](../02-tool-management/index.html)
- 知识库和检索相关 → [RAG 与检索系统：从 chunk 设计到多路召回](../09-rag-retrieval/index.html)
- 架构选型相关 → [架构选型：ReAct、Plan-and-Execute 与 ToT 怎么选](../01-architecture-design/index.html)
- 工程化问题相关 → [工程化踩坑：死循环、状态丢失与成本控制](../07-engineering-pitfalls/index.html)

## 这类题的答题模式

项目拷打题的核心是**用具体细节证明你做过**：

```text
1. 不要泛泛而谈——给出具体的技术选型、数值、阶段
2. 主动暴露踩坑——真正做过的人不可能一帆风顺
3. 讲演进过程——"最初用了A，发现B问题，改成了C"
4. 量化效果——"准确率从70%提升到85%"比"效果有提升"有力100倍
```

每道项目题都可以用这个框架回答：

```text
方案选型 → 实现细节 → 遇到的问题 → 怎么解决 → 最终效果
```

**关键心态**：项目拷打不是要你证明项目有多完美，而是证明**你在这个项目中有深度思考和真实贡献**。坦诚地讲一个做了 60 分但你能说清楚为什么的项目，比吹一个 90 分但经不起追问的项目强得多。
