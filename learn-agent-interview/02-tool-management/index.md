---
layout: default
title: 工具管理：参数校验、工具路由与百级工具库
description: Agent 工具管理面试题拆解，对比新手答与高手答的深度差距
eyebrow: Agent 面试通关 / 02
---

# 工具管理：参数校验、工具路由与百级工具库

工具调用是 Agent 区别于普通对话模型的核心能力。面试官在这个维度考的不是“你知不知道 function calling”，而是**“模型不听话怎么办”和“工具多了怎么管”**——这两个问题决定了你的 Agent 能不能上生产。

---


## 参数校验与工具路由

### Q：工具描述写得再好，模型也瞎传参数怎么办？

> 来源：腾讯 Agent 岗终面；[去哪儿 AI 全栈 AI 面](https://www.nowcoder.com/feed/main/detail/9cf516b3c2404100baeac52564e40709)；本轮追问：模型生成工具参数出错如何处理？（[千问AI研发一面凉经](https://www.nowcoder.com/feed/main/detail/ebf0ec03e5ee4fa8a140cc8d247b1e20)）；[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/e7981675c7a44b098d97e90a854f9c3c)；[佰聆数据 助理AI应用开发工程师](https://www.nowcoder.com/feed/main/detail/3e95d47e9d4d40e09b1e5f2e8daf06c9)；[科大讯飞一面](https://www.nowcoder.com/feed/main/detail/36f79403b25b4ae8afa08de37625bba5)

**新手答**：“加强 Prompt，让模型输出 JSON。”

**高手答**：

三层防线：

1. **Schema 里写“负面描述”**：比如“城市名参数，请直接使用用户输入文本，切勿从地址中自行解析提取”。告诉模型不该做什么，比告诉它该做什么更有效。
2. **输出后做硬校验**：用 Pydantic 模型校验，类型不对、枚举值不匹配的直接拒掉，让模型重试。
3. **关键参数业务兜底**：比如查询订单的工具，模型传回的 `order_id`，必须先调用一次“订单是否存在”的校验接口。绝不让未经核实的 ID 直接下发给数据库。

对多层 JSON 还要把“语法正确”和“契约正确”拆开：优先使用模型 API 的结构化输出能力约束 Schema；宿主收到结果后只解析一次，再递归校验必填键、类型、枚举、`additionalProperties`、数组元素和跨字段不变量。解析失败或嵌套层级不合法就返回结构化错误并有限重试，不能用正则补括号后直接进入业务链路。需要稳定键名时由 Schema 和版本化 DTO 决定，不能让模型根据自然语言临时发明字段。

**追问补充**：比如开始日期和结束日期都是合法日期，顺序却反了。先按业务规则拒绝调用，指出违反的约束；只有原始输入能确定修正值时才允许有限重试，否则请用户澄清。

**差距在哪**：新手的答案停留在 Prompt 层面——这是最弱的防线，模型不一定听。高手的三层防线是递进的：Prompt 引导 → 格式硬校验 → 业务逻辑兜底。即使模型完全不听话，后两层也能拦住。面试官考的是“你有没有做过需要防御性编程的系统”。

**追问：模型调用工具出现参数幻觉或语法错误时，有哪些自动化修正手段？**

> 来源：蚂蚁 AI应用开发 二面

参数幻觉（模型编造不存在的参数值）和语法错误（JSON 格式错误、类型不匹配）是工具调用最常见的两类失败。自动化修正手段分三个层次：

**1. 格式层自动修复**：JSON 语法错误可以用规则修复——缺少引号、多余逗号、未闭合括号等常见错误有明确的修复规则。不需要模型参与，纯代码处理。

**2. 语义层重试**：参数值不合法时（如枚举值不在范围内、日期格式错误），将错误信息拼接到 Prompt 中让模型重新生成参数。关键是错误信息要具体——不是“参数错误”，而是“city 参数值‘北京市’不在合法列表中，合法值为：beijing, shanghai, ...”。

**3. 降级策略**：重试 1-2 次仍失败时，不继续重试（避免 token 浪费），而是降级处理——用默认参数、跳过该工具、或转人工。降级比无限重试更符合生产需求。

---

### Q：你们工具库有上百个工具，怎么让模型快速选对？

> 来源：腾讯 Agent 岗终面【百度大模型研发二面追问：Agent 如何选择合适工具】【[深信服Agent开发实习生一面二面，长时间被吊着，最终被横向掉了](https://www.nowcoder.com/feed/main/detail/14b2c379ae434062a009aefea9fc5df9)追问：现在有100多个工具，AI想调用的时候能找到自己想要的接口吗？怎么保障？；工具检索是如何做的？】；本轮追问：当前约十个工具时如何识别正确的 Tool？（[百度 AIGC 多模态智能体算法工程师二面](https://www.nowcoder.com/feed/main/detail/2d033fd6daa04e2aaad2282b75531bbc)）；[启元机器人 机器人软件平台开发](https://www.nowcoder.com/feed/main/detail/c01e635722d14d30b075667f721e56ff)；[OPPO Agent 一面](https://www.nowcoder.com/feed/main/detail/1bee89abbd3d4e3fbf0fe535f0a8ff91)；[未注明公司 AI 应用开发一面](https://www.nowcoder.com/feed/main/detail/8e1b513f99054bebbdcfdb4cefd5991c)

**新手答**：“把所有工具描述发给模型让它选。”

**高手答**：

不可能全发，上下文不够，且会干扰。我们做了个**轻量级工具路由层**：

1. 用户请求来时，先用 FastText 之类的小模型快速提取意图关键词
2. 用关键词去工具向量库做语义检索，召回 top 5
3. 最关键的一步：用一个精调过的 7B 小模型，给这 5 个工具的相关性做精排序，只把 **top 2** 工具的完整 schema 交给大模型做最终调用

这个流程让工具选择准确率从 ~70% 提到了 95%+。

**候选工具超过 100 个时的召回偏差问题**：

当工具规模达到百级以上，纯语义检索会出现**召回偏差**——高频工具的描述被模型见过更多次，embedding 和 query 的匹配度天然更高，导致低频但正确的工具被排挤。

| 偏差类型 | 表现 | 解决方案 |
|---------|------|---------|
| 高频偏差 | 常用工具总是排在前面，冷门工具几乎不被召回 | 对工具 embedding 做频率逆加权，降低高频工具的匹配分 |
| 描述偏差 | 描述写得好的工具比描述差的更容易被选中 | 统一工具描述模板，确保描述质量一致 |
| 语义模糊偏差 | 多个工具描述相似，模型分不清选哪个 | 在描述中加“反面说明”——“本工具不用于XX场景” |

更根本的解法是**分层路由**——不让模型在 100 个工具中直接选，而是先分类再选：

```text
第一层：意图分类器 → 5-8 个工具大类（检索/操作/分析/通信...）
第二层：大类内语义检索 → 每类 10-15 个工具中选 top-3
第三层：最终选择 → 模型从 3 个候选中选
```

每层缩小 5-10 倍，三层下来从 100+ 缩到 3，大幅降低选错概率。

**追问补充**：工具被选中后，模型依据工具 schema 生成 JSON 入参，路由层做必填项、类型、枚举、权限和幂等校验，缺参则追问；通过工具名映射到具体服务并记录调用结果。业务规则包括权限隔离、参数范围、审批和失败重试，不能只靠模型判断。

**差距在哪**：新手的方案在工具超过 20 个时就会崩——上下文被工具描述占满，模型反而选不好。高手的回答展示了一个完整的召回-排序管线（和搜索引擎的架构一样），每一层都有明确的职责。面试官考的是“你能不能把 Agent 的子问题抽象成一个工程问题来解决”。

---

### Q：多工具场景下的调度策略？

> 来源：阿里 AI Agent 开发一面；本轮追问：Agent 调用某工具为什么选择串行而不是并行？并行会带来什么问题？（[阿里云一面](https://www.nowcoder.com/feed/main/detail/ceade00d742046d0bef6bee7fe7a7aad)）；本轮追问：模型调用工具时怎么保证不发生冲突？（[拼多多 agent 一面凉经](https://www.nowcoder.com/feed/main/detail/4dd4b979b1f74625aaef3e7b975142ba)）；[视源股份 应用开发工程师一面](https://www.nowcoder.com/feed/main/detail/f2233c6940df4b42b818db288d59c232)

**新手答**：“模型自己选。”

**高手答**：

多工具场景的核心问题是**选哪个、按什么顺序、并行还是串行**。

1. **意图路由前置**：用户请求先经过轻量分类器或规则，判断需要哪类工具，不让大模型在全量工具里大海捞针
2. **依赖分析决定编排**：分析工具之间的输入输出依赖关系——无依赖的并行执行，有依赖的串行编排，减少总耗时
3. **优先级与降级**：多个工具都能用时，按可靠性、延迟、成本排优先级；主工具超时自动降级到备选
4. **结果合并与冲突处理**：多工具返回结果可能矛盾，需要合并策略——取最新的、取置信度最高的、或让模型做最终判断

调度策略不是模型能力问题，是**工程编排问题**——模型负责决策“做什么”，编排层负责“怎么执行”。


串行通常用于存在读写依赖、共享状态或非幂等写操作的工具调用；并行可能造成竞态、重复扣款、覆盖更新和下游限流。执行层应按租户或资源加锁、使用幂等键和事务边界，必要时以版本号校验，冲突则拒绝或重试，并通过并发压测验证。

**追问补充**：“最大 10 并发”应落在编排层的有界 worker pool 或 semaphore 上，按单轮任务设置上限，并结合工具限流、超时、取消和结果收集。若结果需有序，给每个调用分配序号，异步执行后按序号归并；缺失、超时或失败项要显式保留状态，不能用返回先后代替业务顺序。

**差距在哪**：新手把调度交给模型“自己想办法”。高手的回答把多工具调度拆成四个环节：路由、编排、降级、合并——每个环节都有明确策略。面试官考的是你能不能把多工具协作从“模型自己选”变成一个可控的工程流程。

---


## 工具返回与中间层

### Q：工具多导致 token 数过多，怎么解决？

> 来源：字节 Agent 实习二面 【阿里国际一面追问：Skill描述过长导致上下文爆炸】【小红书 Agent 岗一面追问：工具延迟加载的触发时机与具体实现】【[月之暗面（Moonshot）- Agent 应用开发岗](https://www.nowcoder.com/discuss/926274239747952640)追问：工具数量很多时，如何避免 Prompt 过长？】【[深信服Agent开发实习生一面二面，长时间被吊着，最终被横向掉了](https://www.nowcoder.com/feed/main/detail/14b2c379ae434062a009aefea9fc5df9)追问：Agent工具过多时你是怎么处理的？比如接口数量太多怎么解决？】；[上海联蔚数科agent面经](https://www.nowcoder.com/feed/main/detail/97ee6dec31b14d12a1f800b709e21a4c)；[阿里 AI 应用开发二面](https://www.nowcoder.com/discuss/945984937780350976)；[字节中国交易与广告AI全栈实习 一面](https://www.nowcoder.com/feed/main/detail/c1afa60c2b9e4b25a39e27c31fed3d8c)；[B-up 多模态 Agent 实习一面](https://www.nowcoder.com/feed/main/detail/92181e7f3e35406a90809e52ea8b3004)

**新手答**：“减少工具数量。”

**高手答**：

砍工具是下策——工具是 Agent 的能力，砍多了能力就残了。核心思路是**让模型在每次调用时只看到需要的工具，而不是全量工具**。

**1. 动态工具加载**：

- 不把所有工具的 schema 一次性塞进 system prompt
- 根据用户当前意图，只加载相关工具。比如用户在问天气，就只加载天气/地理类工具，不加载数据库/文件操作类工具
- 意图识别可以用轻量分类器或关键词规则，成本极低

**2. 工具描述压缩**：

- 很多工具描述写得太冗长——把 200 字的描述压缩到 50 字以内，只保留“这个工具做什么”和“关键参数”
- 参数的详细约束放在二级描述中，模型选中工具后再加载完整 schema

**3. 分层工具组织**：

```text
第一层：工具大类（5-8 个）
  → 信息查询类 / 数据操作类 / 文件处理类 / 通信类 / ...

第二层：具体工具（每类 5-10 个）
  → 天气查询 / 股票查询 / 地图搜索 / ...
```

模型先选大类，再在大类下选具体工具。两次选择的 token 开销远小于一次展示全量工具。

**4. 工具向量检索**（已有工具百级以上时）：

- 用户 query 做 embedding，和工具描述做语义匹配，只召回 top 3-5 的工具
- 这就是把“工具选择”变成了一个“检索”问题

**什么时候触发延迟加载**：

延迟加载不是等模型已经生成了一个不存在的工具名再补救。更稳的触发点有两级：

1. **模型调用前**：意图路由器根据当前用户请求、任务阶段和已有 plan 召回候选工具，只把候选工具的摘要或 schema 注入本轮请求。
2. **模型选中能力后**：若第一层只披露了工具类别或 Skill 摘要，编排器再加载完整说明、参数 schema、权限和示例，随后重新发起受约束的决策轮。

工具注册表保存名称、版本、能力标签、embedding、schema URI、权限和健康状态；路由结果还要经过租户权限与可用性过滤。缓存可以减少重复加载，但缓存键必须包含工具版本和权限作用域，避免把旧 schema 或其他用户可见的工具带入当前会话。

**追问补充**：[MCP 工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)定义了工具发现与调用。客户端可以缓存目录，先按权限与任务挑出少量候选再展开完整描述。发现和执行是否封装成两个工具是实现选择，不是协议规定的数量。

**差距在哪**：新手只会说“动态加载”，但没有交代加载发生在哪一轮、谁负责路由、完整 schema 从哪里取以及权限如何过滤。高手能把渐进式披露落实为注册表、两级触发、版本化缓存和受控重决策。

---

### Q：如果工具调用是成功的，但返回结果语义不完整，模型很容易误判，你怎么设计中间层？

> 来源：腾讯大模型应用开发二面；本轮追问：模型如何知道文件还没有读完？如何判断是否继续读取？工具应该返回哪些额外信息辅助判断？ / 假设文件有 1 万行，工具每次最多读取 2500 行，调用后返回的具体结果是什么？（[字节剪映AI应用开发一面](https://www.nowcoder.com/feed/main/detail/7211e82c75284d23a89b569cd9dc289d)）；[秋招-字节跳动-抖音电商-Agent开发一/二/三面](https://www.nowcoder.com/discuss/937314680270311424)；[安恒信息一面｜Python Agent开发实习生](https://www.nowcoder.com/feed/main/detail/42ad85eefd20401a8a076203ec850175)；[秋招 淘天 AI Agent / 大模型应用研发 二面](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50)；[未注明公司 AI 应用开发一面](https://www.nowcoder.com/feed/main/detail/8e1b513f99054bebbdcfdb4cefd5991c)

**新手答**：“让模型自己判断返回值是否完整。”

**高手答**：

这个问题非常常见。很多工具从接口层面看是 200 成功，但业务语义上其实不够用——比如只返回了一个 code 没有返回解释信息，或者字段含义不清，模型会自行脑补。

解决方式是加一个 **tool adapter 或 semantic wrapper**，把原始结果转成统一、可解释的中间表示：

1. **字段补全**：缺失字段用默认值或“未知”显式标注，而不是让模型猜
2. **错误翻译**：把错误码转成自然语言描述，比如 `code: 404` → `"未找到对应记录"`
3. **单位归一**：统一数据格式，比如日期统一成 ISO 格式、金额统一带币种
4. **空值处理和置信度标注**：区分“查了没有”和“没查到”，标注数据可信度

核心原则：**不要把外部 API 的脏数据直接回喂给模型**。中间层先清洗，让模型看到的是“可推理对象”，而不是原始接口垃圾。


文件读取工具应返回内容及元数据：文件总行数、起止行号、是否还有后续、下一段起始位置和内容校验信息。模型依据 has_more、当前范围与任务所需证据决定是否继续；1万行文件可依次返回1-2500、2501-5000等区间，直至完整或证据已足够。

**追问补充**：先对工具结果做契约、完整性、范围与一致性校验，再用固定样例和原始证据回归；语义验收可组合独立规则、Verifier、Judge 与必要的人工复核。校验失败应标记不确定并按错误类别处理，不能只凭执行工具成功或模型自称正确就判定任务通过。

**差距在哪**：新手让模型自己判断——模型没有业务语义知识，判断不了。高手在工具和模型之间加了一个 semantic wrapper 层，做字段补全、错误翻译、单位归一和置信度标注。面试官考的是你有没有意识到“工具调用成功 ≠ 结果可用”，以及怎么在中间层做数据治理。

**追问：外部工具返回的数据格式和 Agent 期望的不匹配，怎么做自动映射？**

> 来源：淘天 AI Agent 二面

这在接入第三方 API 时非常常见——天气 API 返回 `temp_f`（华氏度），Agent 期望 `temperature_celsius`（摄氏度）；电商 API 返回嵌套 JSON，Agent 期望扁平 key-value。

**三层映射方案**：

| 层次 | 处理内容 | 实现方式 |
|------|---------|---------|
| 结构映射 | 字段重命名、嵌套展平、数组提取 | JSONPath / JMESPath 表达式 |
| 类型转换 | 单位换算、日期格式、枚举值映射 | 预定义转换函数库 |
| 语义补全 | 补充缺失字段、添加业务含义注释 | 模板填充 + 默认值规则 |

**追问：MCP 接入多个测评工具，同一问题返回格式不统一，怎么处理？**

> 来源：阿里淘天 AI应用开发一面

MCP 接多工具后，同一个“代码质量评测”请求，SonarQube 返回 JSON、ESLint 返回文本列表、Pylint 返回 CSV 格式——格式不统一模型根本无法做交叉对比。

**解决方案是在 MCP Server 内部做标准化输出层**：

| 层级 | 做什么 | 示例 |
|------|--------|------|
| 格式归一 | 所有工具输出统一为同一 JSON Schema | `{tool, severity, message, location}` |
| 语义对齐 | 不同工具的等级/标签映射到统一枚举 | SonarQube “BLOCKER” = ESLint “error” = “严重” |
| 结果聚合 | 多工具结果合并去重后再返回 Agent | 相同位置的相同问题只保留一条 |

核心原则：**格式统一是 MCP Server 的职责，不是模型的职责**——让模型去理解三种不同格式是浪费 token 且不可靠。

**工程实现——Schema 适配器模式**：

```text
工具注册时定义两份 Schema：
  raw_schema：工具实际返回的原始格式
  agent_schema：Agent 期望的标准格式

映射规则（声明式配置，不写代码）：
  {
    “temperature_celsius”: “$.main.temp_f | fahrenheit_to_celsius”,
    “city_name”: “$.name”,
    “wind_speed_mps”: “$.wind.speed | mph_to_mps”,
    “description”: “$.weather[0].description”
  }
```

声明式配置的好处是**新增工具不需要写代码**——只需要写一份映射规则。转换函数（如 `fahrenheit_to_celsius`）是预置的可复用单元。

当映射规则覆盖不了的复杂情况（如返回格式不固定），才降级到用 LLM 做动态格式转换——但这会引入延迟和不确定性，只作为兜底方案。

---

### Q：Mock 是怎么实现的？在自动化生成测试的场景下

> 来源：抖音基础架构 Agent 一面

**新手答**：“用 `unittest.mock` 替换依赖。”

**高手答**：

Mock 的实现分三步：**识别依赖 → 生成 Mock 对象 → 注入测试**。

**第一步：识别需要 Mock 的依赖**

从 AST 和 import 分析中提取外部调用——数据库连接、HTTP 请求、文件 I/O、第三方 SDK 调用。判断标准是：**这个依赖在测试环境里能不能正常运行**。能运行的不 Mock，不能运行的才 Mock。

**第二步：生成 Mock 对象**

根据依赖的接口签名生成 Mock：
- 函数调用：Mock 返回值，类型和实际返回一致
- 类实例：Mock 整个类，保留方法签名，返回值用合理的默认值
- 异步调用：生成 `AsyncMock`，保持 `await` 语义

```python
# 自动生成的 Mock 示例
@patch('module.db_client.query')
def test_get_user(mock_query):
    mock_query.return_value = {"id": 1, "name": "test"}
    result = get_user(1)
    assert result["name"] == "test"
    mock_query.assert_called_once_with(user_id=1)
```

**第三步：注入策略**

不同语言注入方式不同——Python 用 `@patch` 装饰器或 `with` 语句，Java 用依赖注入框架（Mockito），JavaScript 用 `jest.mock`。关键是 Mock 的粒度：Mock 太多会让测试脱离真实行为，Mock 太少会因为环境依赖跑不起来。

**差距在哪**：新手只知道用 Mock 库替换依赖。高手的回答展示了自动化场景下的完整 Mock 生成流程——先识别、再生成、再注入——且点出了 Mock 粒度的核心取舍。面试官考的不是你会不会用 Mock 库，而是你能不能让 Agent 自动决定“Mock 什么、怎么 Mock”。

---

## MCP 与 Function Calling

### Q：MCP 和 Skills 的本质区别是什么？都是工具调用，为什么需要两套机制？

> 来源：蚂蚁集团智能体与大模型应用二面 【蚂蚁AI应用开发二面同题：Skill 与 MCP 核心差异】【[钉钉二面](https://www.nowcoder.com/discuss/925181638412091392)追问：MCP 跟 Skill 有什么区别？】【[字节跳动 - AI Agent 开发岗（工程方向）](https://www.nowcoder.com/discuss/926273296180547584)追问：MCP 与 Skill 的核心区别是什么？迁移的原因是什么？】【[美团 - Agent 开发岗（场景设计方向）](https://www.nowcoder.com/discuss/926273749555376128)追问：MCP vs Skill 选型场景？】【[pdd agent 一面](https://www.nowcoder.com/feed/main/detail/ee971b755cbd475a91ef62cee38cdac8)追问：MCP是什么，为什么项目没有选用MCP而选择自己封装？Skill与MCP的核心区别是什么？】；[上海联蔚数科agent面经](https://www.nowcoder.com/feed/main/detail/97ee6dec31b14d12a1f800b709e21a4c)；本轮追问：Agent、MCP 和 Skill 的区别是什么？（[绿盟科技一晚速通三面已offer](https://www.nowcoder.com/feed/main/detail/39776141d05c462aa212a9adc229052d)）；本轮追问：为什么 Agent 生态开始广泛使用 MCP？（[百度 AIGC 多模态智能体算法工程师二面](https://www.nowcoder.com/feed/main/detail/2d033fd6daa04e2aaad2282b75531bbc)）；[腾讯 260824 一面面经](https://www.nowcoder.com/feed/main/detail/bf38563e18af48269c0e710993d3f06e)；[美团一面全栈开发日常实习面经](https://www.nowcoder.com/feed/main/detail/95e9fc44397d4118ba3946ef0d33b6da)；[高斯信息技术，ai开发工程师，一面](https://www.nowcoder.com/feed/main/detail/80a2ffb74adf42d9adec69ee3b7c73eb)；[字节业务中台AI全栈面经——日常实习](https://www.nowcoder.com/feed/main/detail/6ac5ba31705a4b64a407b087f39d5447)；[9.30 binance AI全栈开发实习一面](https://www.nowcoder.com/feed/main/detail/e2194645f6a44f68ab131372025297c1)；[腾讯面经 腾讯大模型算法岗面经-04](https://www.nowcoder.com/discuss/940391665104064512)；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)；[快手 一面](https://www.nowcoder.com/feed/main/detail/ae703fcc0bd34d2797702681ada7f2b0)；[快手 Agent 开发二面](https://www.nowcoder.com/discuss/944882264687534080)；[快手 AI 全栈开发一面](https://www.nowcoder.com/discuss/942822898094428160)；[未注明公司 AI 应用开发一面](https://www.nowcoder.com/feed/main/detail/8e1b513f99054bebbdcfdb4cefd5991c)

**新手答**：“MCP 是协议，Skills 是能力，不太一样。”

**高手答**：

MCP 和 Skills 解决的是**不同层次的问题**，虽然都和“Agent 如何使用工具”相关，但它们不在同一个抽象层级上：

**MCP（Model Context Protocol）——工具调用的“通信协议”**

MCP 解决的是：Agent 如何**发现、调用、获取结果**。它定义了一套标准的交互格式——工具怎么注册（`tools/list`）、参数怎么传（JSON Schema）、结果怎么返回。类比网络协议：MCP 是 HTTP，定义了请求/响应的格式，不关心你用这个请求做什么。

**Skills——任务执行的“能力单元”**

Skills 解决的是：Agent 面对某类任务时，**怎么思考、用什么工具、按什么流程执行**。一个 Skill 包含触发条件、专用 Prompt、可用工具集、输出约束。类比：Skill 是一个“微型 Agent 配置”，告诉 Agent“遇到这类问题时按这个方案办”。

```mermaid
flowchart TB
    subgraph skill["Skill（能力单元）"]
        direction TB
        S1["触发条件：用户说「整理面经」"]
        S2["专用 Prompt：分类+格式化指令"]
        S3["工具集：文件读写、Grep 搜索"]
        S4["输出约束：Markdown 格式"]
    end

    subgraph mcp["MCP（通信协议）"]
        direction TB
        M1["工具发现：tools/list"]
        M2["参数规范：JSON Schema"]
        M3["调用方式：stdio / HTTP"]
        M4["结果格式：标准化响应"]
    end

    skill -->|"Skill 内部通过 MCP 调用工具"| mcp
```

**核心区别对照**：

| 维度 | MCP | Skills |
|------|-----|--------|
| 抽象层级 | 通信协议层 | 业务能力层 |
| 解决的问题 | “怎么调工具” | “什么场景用什么方案” |
| 包含内容 | 工具描述、参数规范、传输方式 | 触发条件 + Prompt + 工具集 + 输出约束 |
| 类比 | HTTP 协议 | Web 应用的一个 Controller |
| 复用粒度 | 单个工具 | 一套完整方案 |

**为什么需要两套机制**：

只有 MCP 没有 Skills → Agent 知道怎么调工具，但不知道什么时候该调哪个，需要每次都靠模型自己推理，不稳定。

只有 Skills 没有 MCP → Agent 知道该怎么办，但每个工具要单独写适配代码，不可扩展。

两者结合：Skills 定义“策略”，MCP 提供“基础设施”。Skill 里的工具调用通过 MCP 协议完成——这样新增工具只需要写 MCP Server，不需要改 Skill 逻辑；新增能力只需要写 Skill，不需要改工具接口。


Agent 是运行时的智能体或编排层，负责理解目标、维护上下文、规划并调用 Skill 或 MCP 工具；Skill 是面向任务的流程与约束，MCP 是连接外部工具和资源的标准协议。三者分别对应执行主体、能力封装和通信接口。


生态广泛采用 MCP，主要因为它统一了工具发现、Schema 描述、调用和结果格式，使不同 Agent 客户端能复用同一批服务端工具，降低逐个适配成本；同时便于工具独立部署、替换和集中治理。

**追问补充**：CLI 适合已有命令行程序、脚本化运维和本地自动化，直接封装即可；plugin 适合宿主平台内的扩展点，需要遵循宿主生命周期、权限和界面约束。通常由 Skill 编排任务，按部署边界选择 MCP、CLI 或 plugin，并统一做参数校验与权限治理。

**追问补充**：Skill 通常按触发条件按需加载任务提示、流程和约束，调用工具时仍可能走 CLI、插件或 MCP；MCP 则需发现工具 Schema，并在每次调用中传入参数、接收结果。配置文本等长不代表消耗相同，还取决于加载频率、工具数量、Schema 与结果大小、历史上下文、重试次数及序列化开销。判断 Skill 是否有效，应看触发准确率、任务完成率、工具成功率、Token/延迟成本和回归结果。

**差距在哪**：新手把 MCP 和 Skills 当成两个并列的概念。高手看到的是**分层架构**——MCP 在协议层解决“怎么调”，Skills 在业务层解决“怎么用”，两者是上下层关系而非替代关系。面试官考的是你能不能把 Agent 架构按层次拆清楚。

---

### Q：大模型的 Function Call 是什么？Tool Use 一般怎么用？

> 来源：蚂蚁集团智能体与大模型应用一面 【字节实习Agent开发一面追问：工具注册/解析/调用/回传全链路】【小红书 Agent 岗一面追问：`tool_use` 捕获、执行与非标准命令请求】；[BIGO 音频算法工程师一面](https://www.nowcoder.com/discuss/924359576990781440)；[百度 Agent 一面](https://www.nowcoder.com/feed/main/detail/53542e2dcfd44b1d84b0ae55b4fc1b35)【[启云方AI Agent一面凉经](https://www.nowcoder.com/feed/main/detail/fea2d18bd59a421da7d16fe16223d38c)追问：“语言调用工具”中的“语言”和真正的 tool call / function call 到底是什么关系？】；[本轮来源](https://www.nowcoder.com/feed/main/detail/89e9597f580840f5a6e9f740cc6b0b97)；本轮追问：模型这种结构化输出、工具调用的能力叫什么？（[斑头雁（Agent实习生面试一面）](https://www.nowcoder.com/discuss/930139676764102656)）；[字节跳动Agent开发1面凉经](https://www.nowcoder.com/discuss/929406267141914624)；本轮追问：完整的工具调用链路是怎样的？模型生成工具调用 JSON 之后代码层做什么？（[千问AI研发一面凉经](https://www.nowcoder.com/feed/main/detail/ebf0ec03e5ee4fa8a140cc8d247b1e20)）；本轮追问：Skill 怎么让大模型知道什么时候用、怎么用？（[度小满一面](https://www.nowcoder.com/feed/main/detail/41baab8c631647568203ebfaf3898574)）；[字节剪映AI应用开发一面](https://www.nowcoder.com/feed/main/detail/7211e82c75284d23a89b569cd9dc289d)；[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/e7981675c7a44b098d97e90a854f9c3c)；[宏图智能一面](https://www.nowcoder.com/discuss/934206754898866176)；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)；[未注明公司 AI 全栈开发实习转正面试](https://www.nowcoder.com/feed/main/detail/facaecedc70e4fffbc4e556ba7b7998d)；[超聚变 AI 软件工程师（AI 大模型）一面](https://www.nowcoder.com/discuss/948249299312242688)；[OPPO Agent 一面](https://www.nowcoder.com/feed/main/detail/1bee89abbd3d4e3fbf0fe535f0a8ff91)；[快手 Agent 开发二面](https://www.nowcoder.com/discuss/944882264687534080)；[实在智能 Agent 开发二面](https://www.nowcoder.com/feed/main/detail/2d328870cf574f55af48171c297077d3)；[实在智能 Agent 开发一面](https://www.nowcoder.com/feed/main/detail/e998622b234540228866a0432ec1bee0)

**新手答**：“就是让模型调用函数。”

**高手答**：

Function Call（Tool Use）是让大模型**不只生成文本，还能结构化地调用外部工具**的核心机制。

**工作原理**：

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as 大模型
    participant T as 工具/API
    U->>M: "帮我查北京明天天气"
    M->>M: 分析意图，决定调用 weather_query 工具
    M-->>T: {"name": "weather_query", "arguments": {"city": "北京", "date": "明天"}}
    T-->>M: {"temp": "22°C", "weather": "晴"}
    M->>U: "北京明天晴，气温 22°C，适合出行"
```

模型不是直接执行代码——它输出的是**结构化的调用意图**（工具名 + 参数 JSON），由外部编排层执行实际调用，再把结果回传给模型做最终整合。

**和普通 Prompt 的关键区别**：

| 维度 | 普通 Prompt | Function Call |
|------|-----------|---------------|
| 输出 | 自由文本 | 结构化 JSON（工具名 + 参数） |
| 能力边界 | 只能用训练数据 | 可接入实时数据和外部系统 |
| 可控性 | 低（自由发挥） | 高（Schema 约束参数类型和取值） |
| 典型场景 | 问答、创作 | 查天气、操作数据库、发消息、执行代码 |

**在 Agent 项目中的典型 Function Call**：

1. **信息查询类**：知识库检索、数据库查询、API 调用——Agent 不靠记忆回答，而是实时查
2. **操作执行类**：创建工单、发送通知、修改配置——Agent 不只回答问题，还能执行动作
3. **代码执行类**：运行 Python 代码做计算、执行 SQL 查询——把模型的“推理”变成“验证”

**工程上的关键设计**：

- **Schema 定义要精准**：工具描述写给模型看，参数 Schema 约束类型和枚举值。描述越精确，模型选错工具和瞎传参的概率越低
- **返回值要结构化**：工具返回不要是一大段文本，而是 JSON——模型解析结构化数据比理解自然语言更稳定
- **错误处理要前置**：工具调用可能失败，返回值里必须带状态码和错误信息，让模型能根据错误类型决定下一步

当 Tool Use 由 Skill 驱动时，完整链路是：先按任务发现并加载 Skill，Skill 提供流程、约束和可用工具说明；模型据此生成工具调用意图；宿主按 Tool Schema、权限和业务不变量校验参数，执行真实工具，再把带 `tool_call_id` 的 Observation 回写给模型继续推理。Skill 只是指导模型“应该怎样做”，实际执行、授权和校验仍由确定性宿主负责，不能把 Skill 文本当成安全边界。

**追问补充**：工具名、参数与调用 ID 的位置由具体 API 契约规定，不能把 `choices[].message.tool_calls` 套到所有接口。宿主负责校验、授权、执行和回传结果；ReAct 描述推理、行动与观察的组织方式，结构化 Tool Calling 是调用接口，两者可组合。并发、重试和审批能力也须逐项核对框架配置，不能因接入框架就默认具备。

**差距在哪**：新手把 Function Call 等同于“调函数”。高手理解它是模型从“文本生成器”升级为“行动执行器”的关键机制，且清楚 Schema 设计、返回值规范和错误处理这些工程细节决定了 Tool Use 的稳定性。面试官考的是你对 Agent 核心能力的理解深度。

**追问：如果不做训练（不 SFT），怎么让 Agent 知道怎么调用工具？调用格式是什么？**

> 来源：小红书 AI应用开发

这道题的关键在于理解：**应用开发者不需要自己训练模型的 tool use 能力，但模型的 tool use 能力不是凭空出现的**。

**两种实现路径**：

| 路径 | 原理 | 适用场景 |
|------|------|---------|
| **API 原生 Function Calling** | 模型厂商（OpenAI/Anthropic）在训练阶段已做了 tool use 的 SFT + RLHF，开发者只需传 tool schema | 使用商业 API 的主流方案 |
| **Prompt-based（ReAct）** | 通过提示词教模型按固定格式输出工具调用，再由代码解析执行 | 没有原生 FC 能力的开源模型 |

**API 原生 FC 的工作方式**——开发者只做三件事：

1. **定义 Tool Schema**：用 JSON Schema 描述工具的名称、功能、参数类型和约束
2. **传给 API**：在请求的 `tools` 参数中传入 schema 列表
3. **解析响应**：模型返回结构化的 `tool_calls`（工具名 + 参数 JSON），编排层执行后回传结果

```text
开发者定义：
  tools: [{
    name: “search_order”,
    description: “根据订单号查询订单状态”,
    parameters: {
      order_id: { type: “string”, description: “订单编号” }
    }
  }]

模型输出：
  tool_calls: [{
    name: “search_order”,
    arguments: { “order_id”: “2024050312345” }
  }]
```

模型“知道”怎么调用，是因为**厂商在训练阶段已经用大量 tool use 数据做了对齐**——开发者不需要训练，但不代表没有训练。

**Prompt-based 方案**——当模型没有原生 FC 时：

在 System Prompt 中定义 ReAct 格式，让模型按固定模式输出，再用正则/JSON 解析提取调用意图：

```text
System Prompt:
  你可以使用以下工具：
  - search_order(order_id: str): 查询订单状态

  使用工具时，严格按以下格式输出：
  Thought: 我需要查询订单
  Action: search_order
  Action Input: {“order_id”: “2024050312345”}

  等待工具返回后继续推理。
```

**两种方案的工程差异**：

- **可靠性**：原生 FC 远高于 Prompt-based——前者有专门的训练和 Schema 约束，后者依赖模型遵循格式的能力
- **并行调用**：原生 FC 支持一次返回多个 tool_calls；Prompt-based 通常只能单步
- **错误率**：Prompt-based 容易输出格式不规范（多一个逗号、少一个引号），需要额外的输出修复逻辑

核心认知：**“不做训练”不等于“没有训练”——应用开发者不需要训练，是因为模型厂商已经做了。真正需要开发者做的是写好 Tool Schema，这是 tool use 准确率最大的杠杆。**

---

### Q：MCP Server 是怎么构建的？

> 来源：字节 Agent 实习二面；[OPPO IT 开发一面](https://www.nowcoder.com/discuss/923561467092160512)【[钉钉二面](https://www.nowcoder.com/discuss/925181638412091392)追问：自己有去搭建过 MCP Server 吗？】；[本轮来源](https://www.nowcoder.com/feed/main/detail/ac25d49b0692473c8f65654adda82b9b)；[迅雷 Agent一面](https://www.nowcoder.com/discuss/932392798559432704)；[9.24 普通の快手一面（发券）](https://www.nowcoder.com/feed/main/detail/02dac811205448be9c3b0f146dd68f8b)；[华宇信息 Agent 开发社招面试](https://www.nowcoder.com/feed/main/detail/cdf15b93310e40f6936168a93db504c7)；[小红书社区互动 PE 全栈实习面试](https://www.nowcoder.com/feed/main/detail/e487c15772684c56b2debec8cd2f33c8)

**新手答**：“就是写个 API 接口。”

**高手答**：

MCP（Model Context Protocol）是 Anthropic 提出的**模型与外部工具/数据源的标准化通信协议**，目标是让 Agent 以统一的方式调用不同工具，不需要为每个工具写专门的适配代码。

**MCP Server 的核心职责**是：把外部能力（API、数据库、文件系统等）封装成符合 MCP 协议的标准工具，供 Agent 调用。

**构建一个 MCP Server 的关键步骤**：

1. **定义 Tool Schema**：
   - 每个工具需要声明名称、描述、输入参数（JSON Schema）和输出格式
   - 描述要写给模型看——清晰说明“什么时候该用这个工具”和“参数怎么填”

2. **实现 Handler**：
   - 每个工具对应一个 handler 函数，接收标准化的参数，执行实际操作，返回标准化的结果
   - Handler 内部做参数校验、错误处理、超时控制

3. **选择传输方式**：
   - **stdio**：通过标准输入输出通信，适合本地工具（如文件操作、命令行工具）
   - **Streamable HTTP**：通过 HTTP POST/GET 通信，可选 SSE 承载服务端消息，适合远程服务
   - 本地单 Host 工具可用 stdio，独立部署和扩缩容使用 Streamable HTTP；旧 HTTP+SSE 仅用于兼容旧协议 Server

4. **注册与发现**：
   - Client 端（Agent）通过配置或服务发现机制找到 MCP Server
   - Server 启动时声明自己提供的工具列表，Client 按需选择

如果设计高德这类地图 MCP Server，不应暴露一个参数巨大的 `map_everything`。按稳定业务能力拆成地点搜索、地理编码、路线规划、路况查询等 Tool，把底图说明、行政区划或结果详情建模为 Resource；每个 Tool 明确坐标系、区域、出行方式、时间语义、配额和错误契约。实时结果携带数据时间与有效期，写操作或会产生费用的能力单独授权；Server 从传输层身份解析租户与 scope，不能信任模型在参数里自报用户身份。评测要覆盖同名地点消歧、无路线、跨城、实时数据过期、限流和部分结果，而不只验证 happy path。

**和直接写 API 的区别**：

- 普通 API：每个工具一套接口定义、一套调用方式、一套错误处理
- MCP：所有工具统一协议，Agent 不需要知道底层是 REST 还是 gRPC 还是本地调用——只需要知道 tool name 和参数

**追问补充**：当多个宿主需要复用同一能力、动态发现工具且维护多套适配成本较高时，可考虑封装 MCP Server；单应用的稳定内部调用也可直接使用函数、SDK 或 API。[MCP 架构文档](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)描述 Host、Client 与 Server 的职责，但协议接入并不自动完成权限治理。

**差距在哪**：新手把 MCP 等同于“写 API”。高手理解 MCP 是一个协议层抽象——统一了工具发现、参数定义、调用方式和错误处理，让 Agent 能以即插即用的方式扩展能力。面试官考的是你对 Agent 工具生态标准化趋势的理解。

---

### Q：大厂开源的 CLI 工具（如 lark-cli）和 MCP 有什么区别？它们跟直接调 API 又有什么不同？

> 来源：大厂 Agent 面试高频题；[百度 AIGC 多模态智能体算法工程师二面](https://www.nowcoder.com/feed/main/detail/2d033fd6daa04e2aaad2282b75531bbc)；[宏图智能一面](https://www.nowcoder.com/discuss/934206754898866176)；[秋招-字节跳动-抖音电商-Agent开发一/二/三面](https://www.nowcoder.com/discuss/937314680270311424)；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)；[小天才 AI 应用工程师（穿戴）一面](https://www.nowcoder.com/discuss/943115023751053312)；[多益 AI 应用开发工程师一面](https://www.nowcoder.com/discuss/954797826817458176)；[科大讯飞一面](https://www.nowcoder.com/feed/main/detail/36f79403b25b4ae8afa08de37625bba5)

**新手答**：“CLI 就是命令行工具，MCP 就是协议，API 就是接口，三个不同的东西。”

**高手答**：

这三者解决的问题不同，服务的“用户”也不同：

**1. API——给程序用的原始接口**

API 是最底层的能力暴露方式。比如飞书开放平台的 REST API，你要自己处理鉴权、拼参数、解析响应、处理错误码。它的“用户”是开发者写的代码。

```text
开发者代码 → HTTP 请求 → 飞书 API → 响应 JSON
```

**2. CLI 工具——大厂跟进 Agent 生态的抢位之作**

关键背景：lark-cli、coze-cli 这批大厂 CLI 工具集中涌现，不是偶然——它们是 MCP 和 Agent 生态爆火之后，各平台为了**抢占 Agent 工具生态入口**而快速推出的。

CLI 本质上是 **machine-friendly** 的接口形态。和 GUI（人类友好）不同，CLI 天然适合被程序和 Agent 调用——结构化的输入输出、可脚本化、可管道组合。大厂推 CLI 而不是只提供 API，是因为 CLI 降低了 Agent 接入的门槛：不用写 SDK 集成代码，直接 `lark-cli send --chat "xxx" --text "hello"` 就能调用。

```text
Agent / 脚本 → lark-cli send --chat "xxx" --text "hello"
                    ↓ 内部封装鉴权、参数、错误处理
               飞书 API 调用 → 结构化输出
```

但 CLI 的局限很明显：**每个平台一套 CLI，Agent 需要为每个平台学一套命令**。

**3. MCP——Agent 工具调用的统一协议**

MCP 解决的是 CLI 解决不了的问题：**标准化**。它不是封装某一个平台的 API，而是定义了 Agent 发现和调用任意工具的统一协议。不管底层是飞书 API、数据库还是本地文件系统，Agent 只需要按 MCP 协议交互。

```text
Agent → MCP 协议 → MCP Server A（封装飞书能力）
                  → MCP Server B（封装数据库）
                  → MCP Server C（封装本地文件系统）
```

MCP 的价值在于：Agent 不需要知道底层是 REST、gRPC 还是 CLI——**一套协议打通所有工具**。

**那大厂为什么不直接做 MCP Server，还要出 CLI？**

因为 CLI 是**更低成本的试水方式**：不需要实现完整的 MCP 协议栈，先用 CLI 把平台能力暴露给 Agent 生态，抢个身位。而且 CLI 可以被 MCP Server 二次封装——社区已经有大量“CLI → MCP Server”的适配层了。

**核心区别总结**：

| 维度 | API | CLI 工具 | MCP |
|------|-----|----------|-----|
| 服务对象 | 程序代码 | Agent / 脚本（machine-friendly） | AI Agent（协议级） |
| 设计动机 | 开放平台能力 | 抢占 Agent 工具生态入口 | 统一 Agent 工具标准 |
| 抽象层级 | 原始接口 | 平台级封装 | 协议级抽象 |
| 覆盖范围 | 单一平台 | 单一平台 | 跨平台统一 |
| 工具发现 | 查文档 | `--help` | 协议内置 `tools/list` |
| 典型场景 | 后端集成 | Agent 快速接入单一平台 | Agent 统一工具管理 |

**它们的关系是递进的**：API 是原始能力 → CLI 是大厂面向 Agent 生态的快速封装 → MCP 是最终的协议层标准。一个 MCP Server 内部可以调 API，也可以调 CLI，它们不互斥。

**追问补充**：MCP 不是把结果简单落进 SQL，而是把查询能力封装成受控工具，统一处理参数校验、权限、审计、超时和错误语义，避免 Agent 直接拼接 SQL。业务 API 适合稳定的在线契约，固定脚本适合遗留流程或运维批处理，两条链路可由 MCP 适配层统一暴露并分别治理。

**差距在哪**：新手把三者当成并列的“不同的东西”。高手看到的是 Agent 工具生态的演进脉络——API 一直在，CLI 是大厂看到 MCP/Agent 趋势后的抢位动作，MCP 是最终统一标准。面试官考的是你能不能看到这波 CLI 扎堆出现背后的产业逻辑，以及理解为什么 Agent 时代的终局是协议层标准化而不是各家出各家的 CLI。

---

### Q：Function Calling 的本质价值是什么？它解决的是“模型能力问题”还是“系统约束问题”？

> 来源：Agent 开发面试 30 题；[阿里 AI 应用开发二面](https://www.nowcoder.com/discuss/945984937780350976)

**新手答**：“让模型能调工具，解决的是能力问题。”

**高手答**：

Function Calling 解决的**主要是系统约束问题**，不是模型能力问题。

没有 Function Calling 的时候，模型也能“调工具”——你在 Prompt 里告诉模型“如果需要查天气，请输出 `{"tool": "weather", "city": "北京"}`”，模型大概率能输出正确的 JSON。但这个方案有三个致命问题：

1. **输出格式不可靠**：模型可能在 JSON 前面加一句“好的，我来查一下”，或者少一个引号，导致解析失败
2. **调用时机不可控**：你不知道模型这次输出是“要调工具”还是“在正常回复”，必须靠正则或关键词猜
3. **参数类型无约束**：price 字段可能传成字符串“一百”，而不是数字 100

Function Calling 的本质价值是**把“模型想调工具”这件事从自由文本变成了结构化协议**：

```text
没有 FC：模型生成文本 → 你用正则猜它要不要调工具 → 手动解析参数 → 祈祷格式正确
有了 FC：模型明确返回 tool_call 结构 → 系统确定性地知道要调工具 → 参数有 schema 约束
```

这不是让模型“更聪明”了，而是**给模型和系统之间建立了一个明确的通信协议**——模型的意图（调什么工具、传什么参数）不再是需要“猜”的自由文本，而是有格式保证的结构化消息。

**追问补充**：终止不能只交给模型判断，应由编排器控制：根据是否仍有待执行工具、工具结果是否满足任务、最大轮数与预算决定继续或收敛；对重复调用、非法参数和异常结果设置校验、重试上限与强制转人工或返回错误，最终再允许生成自然语言答案。

**差距在哪**：新手觉得 FC 是一种“新能力”。高手理解 FC 本质是模型和系统之间的**接口协议**——解决的是“怎么可靠地把模型意图传递给系统”这个工程问题。面试官考的是你对 FC 的理解停留在“会用”还是“理解设计动机”。

**追问：有了 Function Calling，是不是可以没有 MCP？**

> 来源：蚂蚁 Agent 开发一面

技术上可以——FC 完全能实现 MCP 做的事。但 MCP 的价值不在技术能力，而在**标准化带来的生态效应**。

没有 MCP 时，每接入一个新工具都要：定义 FC schema → 写调用适配 → 处理鉴权 → 维护版本。10 个工具写 10 套适配代码。

有了 MCP，工具提供方按协议实现一次 Server，所有支持 MCP 的 Agent 都能直接用——**工具侧一次实现，Agent 侧零适配**。

类比：HTTP 出现之前，两个系统也能通信（自定义 TCP 协议）。HTTP 的价值不是「让通信变得可能」，而是「让通信有了通用标准，生态可以爆发」。MCP 之于 FC，就是 HTTP 之于 TCP。

---


## 工具设计与实现

### Q：你会如何设计工具 schema，才能降低模型传错参数、漏参数、乱调用的问题？

> 来源：Agent 开发面试 30 题；[美团一面全栈开发日常实习面经](https://www.nowcoder.com/feed/main/detail/95e9fc44397d4118ba3946ef0d33b6da)；[字节跳动 AI 全栈面试](https://www.nowcoder.com/discuss/942897472391684096)；[携程 Agent 二面](https://www.nowcoder.com/feed/main/detail/fc1899a553c7462585f18749c4b37bbb)；[秋招 淘天 AI Agent / 大模型应用研发 一面面经](https://www.nowcoder.com/feed/main/detail/6d45897f57b0484eb9863bc991993866)

**新手答**：“写清楚参数说明就行。”

**高手答**：

工具 schema 设计的核心原则是**降低模型的决策负担**——参数越少、约束越紧、描述越具体，出错概率越低。

**1. 参数设计——越少越好，越受限越好**：

- **合并冗余参数**：不要同时暴露 `start_date` 和 `start_timestamp`，选一种格式，内部转换
- **用枚举代替自由文本**：`sort_by` 不要让模型自由填，用 `enum: ["price_asc", "price_desc", "rating"]`
- **必填和选填分清楚**：`required` 字段必须标明，可选参数给合理的 `default` 值，减少模型需要做的决定

**2. 描述设计——说“别做什么”比“该做什么”更重要**：

```json
{
  "name": "search_hotel",
  "parameters": {
    "city": {
      "type": "string",
      "description": "城市名，直接使用用户原文（如'北京'），不要从地址中自行提取城市"
    },
    "check_in": {
      "type": "string",
      "description": "入住日期，格式 YYYY-MM-DD。如果用户说'下周五'，请转换为具体日期"
    }
  }
}
```

**3. 命名设计——名字要自解释**：

- `get_weather` 比 `fetch_data` 好——名字越具体，模型越不容易误调
- 相似工具要通过命名区分清楚：`search_hotel_by_city` vs `search_hotel_by_id`，而不是一个 `search_hotel` 靠参数区分

**4. 工具粒度——一个工具做一件事**：

一个“大而全”的工具（既能搜索、又能预订、还能取消）会让模型在参数选择上出错。拆成 `search_hotel`、`book_hotel`、`cancel_booking` 三个工具，每个的参数空间小而确定。

**追问补充**：权限不能只写在提示词或 Schema 中：工具注册时绑定允许的主体、资源范围和操作级权限，服务端执行鉴权与参数校验；写操作、敏感数据访问需二次确认或审批，并记录调用者、参数摘要、结果和审计日志。

**追问补充**：执行前应将 JSON 解析后按 schema 校验必填项、类型、枚举、格式、范围及额外字段，失败时返回结构化错误并禁止调用。封装外部 API 还需处理鉴权、超时、重试、幂等、限流、字段映射和错误归一化，避免把供应商细节直接暴露给模型。

**追问补充**：JSON Schema 能约束字段类型、必填、枚举和部分组合关系；本体可补充实体类型、关系和业务术语。二者表达力和推理假设不同，都不能自动证明真实业务状态或权限合法，执行侧仍须根据权威数据与当前授权核验。

**差距在哪**：新手觉得“描述写清楚”就够了。高手从参数设计、描述技巧、命名规范、工具粒度四个角度系统性地降低出错率。面试官考的是你有没有做过“把模型对接到真实工具”的工程经验——只有踩过坑的人才知道 schema 设计有这么多讲究。

---

### Q：手撕一个 ReAct 架构的 Agent，实现文件操作（找文件、删除文件）

> 来源：AI 工程师面试（手撕代码，可借助 AI）；[小厂Agent开发一面](https://www.nowcoder.com/feed/main/detail/51a65e9e02e949dbb52e90b5691a20f4)；[小红书 增长方向一、二面](https://www.nowcoder.com/feed/main/detail/b9761e83c4c142c2a3bba57b545df113)

**新手答**：写了个 while 循环拼 Prompt，没有工具抽象，逻辑和 I/O 混在一起。

**高手答**：

这道题考的是**能不能用 ReAct 范式把“工具定义 → Agent 编排 → 多轮交互”串起来**。用 LangGraph 的 `create_react_agent` 实现最清晰：

**第一步：定义工具集**

每个文件操作封装成独立工具，用 `@tool` 装饰器标注名称和描述（模型通过描述选择工具）：

```python
import os
import glob
from langchain_core.tools import tool

@tool
def list_py_files(directory: str) -> list[str]:
    “””列出指定目录下所有 .py 文件的路径”””
    return glob.glob(os.path.join(directory, “**/*.py”), recursive=True)

@tool
def check_has_main(file_path: str) -> bool:
    “””检查指定 Python 文件中是否包含 main 函数定义”””
    with open(file_path, “r”) as f:
        content = f.read()
    return “def main” in content or 'if __name__' in content

@tool
def count_lines(file_path: str) -> int:
    “””统计指定文件的行数”””
    with open(file_path, “r”) as f:
        return len(f.readlines())

@tool
def delete_file(file_path: str) -> str:
    “””删除指定文件，返回操作结果”””
    os.remove(file_path)
    return f”已删除: {file_path}”
```

**第二步：创建 ReAct Agent**

```python
from langgraph.prebuilt import create_react_agent
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model=”gpt-4o”)
tools = [list_py_files, check_has_main, count_lines, delete_file]

agent = create_react_agent(llm, tools)
```

`create_react_agent` 内部实现的就是 ReAct 循环：**思考（选工具 + 定参数）→ 执行（调工具）→ 观察（读返回）→ 思考 → ...**，直到模型认为任务完成。

**第三步：执行任务**

```python
# 任务 1：找包含 main 的 py 文件
result = agent.invoke({
    “messages”: [{“role”: “user”, “content”: “找出 /workspace 目录下所有包含 main 函数的 .py 文件”}]
}, config={“configurable”: {“thread_id”: “task-1”}})

# 任务 2：删除行数最短的 py 文件
result = agent.invoke({
    “messages”: [{“role”: “user”, “content”: “找出 /workspace 下行数最短的 .py 文件并删除它”}]
}, config={“configurable”: {“thread_id”: “task-2”}})
```

**Agent 的实际执行链路（任务 2 为例）**：

```text
思考：要找行数最短的 py 文件，先列出所有 py 文件
  ↓
行动：list_py_files('/workspace')
  ↓
观察：返回 5 个文件路径
  ↓
思考：逐个统计行数
  ↓
行动：count_lines 逐个调用
  ↓
观察：a.py=10, b.py=3, c.py=25...
  ↓
思考：b.py 行数最短，删除它
  ↓
行动：delete_file('b.py')
  ↓
观察：已删除
  ↓
思考：任务完成，输出结果
```

**面试官可能追问的细节**：

1. **为什么要用 `@tool` 装饰器而不是直接写函数**：`@tool` 会自动从类型注解和 docstring 生成 JSON Schema，这是模型做 function calling 时需要的工具描述
2. **thread_id 的作用**：支持多轮对话，同一个 thread_id 下的对话共享记忆，Agent 能引用之前的执行结果
3. **如果要加安全限制怎么办**：对 `delete_file` 加权限检查——限制只能删除特定目录下的文件、删除前要求用户确认（`interrupt_before`）
4. **和直接写 Python 脚本的区别**：脚本是写死的流程。ReAct Agent 能根据中间结果动态调整——比如文件读不出来时自动换一种方式查找，不需要提前枚举所有异常路径

**差距在哪**：新手写一堆 if-else 硬编码。高手用标准的 ReAct 框架——工具定义（@tool）、Agent 创建（create_react_agent）、任务执行（invoke），代码简洁且可扩展。面试官考的是你能不能用 Agent 范式（而非脚本思维）解决问题，且理解 ReAct 循环的执行机制。

---


### Q：同一个能力是做成“一个大而全工具”还是“多个小工具”，怎么权衡？

> 来源：Agent 开发面试 30 题；[携程 AI 应用开发一面（已oc）](https://www.nowcoder.com/feed/main/detail/2b1c35eace4a4bb3bd88ee669f163793)；本轮追问：模型调用工具是单个还是多个？多个工具调用时是并行还是串行？（[拼多多 agent 一面凉经](https://www.nowcoder.com/feed/main/detail/4dd4b979b1f74625aaef3e7b975142ba)）；[虾皮 SSC 研发实习一面](https://www.nowcoder.com/feed/main/detail/d36f2085c11d4a188fbff35bc89f48d0)

**新手答**：“拆小一点好，职责单一。”

**高手答**：

不能一刀切。**拆不拆、怎么拆，取决于模型的工具选择负担和参数填充难度**：

| 维度 | 大而全工具 | 多个小工具 |
|------|----------|----------|
| 模型选择负担 | 低（只需选一个工具） | 高（需从多个里选对的） |
| 参数复杂度 | 高（参数多、组合多） | 低（每个工具参数少） |
| 错误定位 | 难（哪步出错不好查） | 易（哪个工具失败一目了然） |
| 编排灵活性 | 低（绑定了固定流程） | 高（可以自由组合） |

**什么时候用大工具**：
- 操作有强事务性——查库存 + 锁库存 + 扣款必须原子执行，拆开会有一致性风险
- 用户感知是一个动作——“帮我订机票”不应该让用户看到拆成了五步

**什么时候拆小工具**：
- 子步骤可以独立使用——搜索酒店和预订酒店是两个独立需求
- 需要灵活编排——“先搜再比再订”的顺序可能因用户需求变化
- 参数空间差异大——搜索只需要城市和日期，预订还需要用户信息和支付方式

**实际工程中的折中方案**：对外给模型暴露小工具（降低选择和参数负担），对内用**编排层把小工具组合成事务**（保证一致性）。模型只需要说“我要订这个酒店”，编排层自动执行“校验 → 锁房 → 扣款 → 确认”的事务流程。


工具调用应按依赖关系编排：彼此独立且无副作用的查询可并行，以降低总延迟；存在数据依赖、事务顺序或资源竞争时应串行。实际可用 DAG 编排，设置超时、失败重试和部分结果策略，并结合限流与一致性要求决定并发度。

**追问补充**：以发送消息为例，发文本需要正文，发文件需要已准备好的文件引用。可以分别暴露两种能力，或用消息类型约束互斥参数。只有一句“把报告发给我”时，应先确认要摘要还是附件。

**差距在哪**：新手只记住了“职责单一”的教条。高手从模型负担、参数复杂度、事务性、编排灵活性四个维度做权衡，且给出了“对外小工具 + 对内事务编排”的折中方案。面试官考的是你在工具设计时有没有系统性的权衡框架。

---

## 高级工具调度

### Q：MCP 协议的完整调用过程是怎样的？

> 来源：高德 AI 应用开发实习一面 【腾讯AI应用开发一面追问：领域MCP工具（慢SQL诊断）与Agent系统串联】【唯品会大模型算法实习追问：Tool Schema 以 MCP JSON 注册后，Host、Client 与 Server 背后发生了什么】；[OPPO IT 开发一面](https://www.nowcoder.com/discuss/923561467092160512)【[百度后端一面](https://www.nowcoder.com/discuss/924730985210458112)追问：一次 MCP 调用到底是谁发起、谁执行？；详细讲解一次 MCP 调用背后有哪些步骤。】【[去哪儿AI面试](https://www.nowcoder.com/discuss/924765100441903104)追问：MCP 的客户端和服务端交互的完整流程是怎么样的？中间的具体内容是什么？】【[拼多多 复活赛 一面](https://www.nowcoder.com/feed/main/detail/2109cf8eb0254507911fbf86bcbf51e4)追问：MCP 用过吗？Agent 和 MCP 的交互方式是怎样的？】；[小米--后端--二面](https://www.nowcoder.com/discuss/929769764719775744)；本轮追问：框架如何接入 MCP？（[字节 aime 一面 9.10](https://www.nowcoder.com/feed/main/detail/ed5e9d17f26e489da94afbf1241b885e)）；[合肥某头部企业软件开发实习生面试问题汇总（时长1个小时）](https://www.nowcoder.com/feed/main/detail/d2c3a96201704d98b060db827c0ca808)；[0924恒生电子｜AI 应用开发工程师 ｜AI面](https://www.nowcoder.com/feed/main/detail/5e0a75e9cf4941a9861b1948fb7f4e60)；[10.8 pdd秋招 agent 一面](https://www.nowcoder.com/feed/main/detail/b7c5a262265f41e6ab95c008f7dd31de)；[美团一面全栈开发日常实习面经](https://www.nowcoder.com/feed/main/detail/95e9fc44397d4118ba3946ef0d33b6da)；[百度 一面](https://www.nowcoder.com/feed/main/detail/74481a7b176142a188400c93f598aea7)；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)；[阳光保险 AI 应用开发二面](https://www.nowcoder.com/feed/main/detail/600fa3f292654e02ab227d923206a158)；[B-up 多模态 Agent 实习一面](https://www.nowcoder.com/feed/main/detail/92181e7f3e35406a90809e52ea8b3004)

**新手答**：“就是调 API。”

**高手答**：

MCP（Model Context Protocol）不是简单的 API 调用——它是一个**三角色架构 + 能力协商 + 标准化通信**的完整协议。

**三个核心角色**：

| 角色 | 职责 | 典型实例 |
|------|------|---------|
| Host | 发起任务的宿主环境，内含 LLM | IDE（如 Cursor）、Agent 框架 |
| Client | 协议客户端，管理与 Server 的连接生命周期 | SDK 内置的 MCP Client |
| Server | 能力提供方，暴露工具/资源/Prompt | 文件系统 Server、数据库 Server |

**完整调用流程**：

```mermaid
sequenceDiagram
    participant H as Host（IDE/Agent）
    participant C as MCP Client
    participant S as MCP Server

    Note over C,S: 阶段一：初始化
    C->>S: initialize 请求（协议版本、客户端能力）
    S-->>C: 响应（服务端能力：支持的工具/资源/Prompt）
    C->>S: initialized 通知（握手完成）

    Note over C,S: 阶段二：工具发现
    C->>S: tools/list 请求
    S-->>C: 返回工具列表（name + description + inputSchema）

    Note over H,S: 阶段三：工具调用
    H->>H: LLM 分析用户意图，决定调用某工具
    H->>C: 请求调用工具（name + arguments）
    C->>S: tools/call 请求（JSON-RPC 2.0 格式）
    S->>S: 执行工具逻辑
    S-->>C: 返回执行结果
    C-->>H: 回传结果

    Note over H: 阶段四：结果回传
    H->>H: LLM 将工具结果纳入上下文，继续推理
```

**每个阶段的关键细节**：

1. **初始化（Handshake）**：Client 和 Server 交换能力声明——Client 告诉 Server 自己支持什么功能，Server 告诉 Client 自己提供哪些能力（工具、资源、Prompt 模板）。这一步是**能力协商**，双方对齐后才开始正式通信。

2. **工具发现（Discovery）**：Client 调用 `tools/list`，Server 返回所有可用工具的 Schema，包括名称、描述和参数定义（JSON Schema 格式）。这些 Schema 会被注入到 LLM 的上下文中，供模型选择工具。

3. **工具调用（Invocation）**：Host 中的 LLM 根据用户意图和工具 Schema，生成结构化的调用请求（工具名 + 参数 JSON）。Client 将请求以 JSON-RPC 2.0 格式发送给 Server，Server 执行后返回结果。

4. **结果回传（Feedback）**：Client 将工具执行结果回传给 Host，LLM 将结果纳入上下文，决定是继续调用其他工具，还是生成最终回答。

**传输层的两种模式**：

| 传输方式 | 通信机制 | 适用场景 |
|---------|---------|---------|
| stdio | Client 启动 Server 子进程，经该进程的 stdin/stdout 交换 JSON-RPC；stderr 可承载日志 | 单 Host 管理的本地工具，生命周期和凭证继承边界清晰 |
| Streamable HTTP | 独立 Server 进程提供单一 MCP HTTP 端点，通过 POST/GET 通信，可选 SSE 传递多条服务端消息 | 远程、多客户端或需要独立部署和扩缩容的服务 |

[MCP 2025-11-25 Transport 规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)只定义 stdio 和 Streamable HTTP 两种标准传输；后者替代旧版 HTTP+SSE，SSE 是可选的流式承载方式，不应再把“HTTP/SSE”当成并列的新传输。stdio 的 Server 随 Client 以子进程启动，适合把文件和本地 CLI 权限限制在单一 Host；Streamable HTTP 的 Server 是可处理多个连接的独立服务，更适合放在网关、负载均衡和多副本之后。

远程化不只是换 URL：Streamable HTTP Server 必须校验 `Origin` 防 DNS rebinding，本地部署应只绑定 localhost，并对所有连接做适当认证。生产系统还要在网关完成 TLS、身份到租户/scope 的映射、限流和审计；有状态会话需要共享或粘性路由、会话过期和安全的 `MCP-Session-Id`，无状态实现才能任意横向扩容。断线不等于取消，请求重放、SSE 恢复和副作用幂等也必须分别设计。

**协议设计的核心原则**：
- **状态由实现显式声明**：Server 可以无状态，也可以使用协议会话；是否可重放和幂等仍由具体 Tool 契约决定
- **Server 声明能力**：Client 不需要提前知道 Server 有什么工具，通过协议动态发现
- **Client 管理生命周期**：连接的建立、维护和关闭都由 Client 负责
- **JSON-RPC 2.0**：所有消息采用统一的 JSON-RPC 2.0 格式，请求和响应结构清晰


框架接入时由 MCP Client 负责初始化、能力协商和工具发现，再将工具 Schema 适配为框架的统一 Tool 注册表；执行时按工具标识路由回 Client 调用，并统一处理超时、取消、错误和结果格式。运行中的编排应使用已缓存的能力快照，工具变更在下一轮生效。

**追问补充**：同时请求 tools、resources、prompts 等能力时，协议本身不规定响应顺序；Client 用 JSON-RPC 请求 ID 匹配响应，Host 根据依赖关系决定并行或串行。Server 可按资源锁、优先级和并发额度调度，独立请求可并行，依赖请求需等待前置结果，并分别处理超时、取消和错误。 JSON-RPC 请求 ID 的对应规则见 [JSON-RPC 2.0 规范](https://www.jsonrpc.org/specification)。

**追问补充**：query 中的 MCP name 只是路由线索，Host 仍须完成服务选择、连接与能力发现，再把受控工具定义提供给模型。协议区分 `tools/list` 与 `tools/call`，工具列表可分页；不能把某个 MCP Center 的缓存或二次请求路径当成协议保证，见 [MCP 工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)。后续是否访问 Server 取决于实际调用、缓存失效与宿主编排。

**差距在哪**：新手把 MCP 等同于调 API——完全忽略了三角色架构、初始化握手、能力协商这些协议层设计。高手能完整描述从初始化到工具发现到调用到结果回传的全链路，且清楚 stdio 和 Streamable HTTP（可选 SSE）两种标准传输的适用场景。面试官考的是你对 MCP 协议的理解是停留在“听说过”还是“真的看过协议规范”。

---

### Q：LLM 是怎么从用户意图匹配到具体工具参数的？

> 来源：高德 AI 应用开发实习一面【[启云方AI Agent一面凉经](https://www.nowcoder.com/feed/main/detail/fea2d18bd59a421da7d16fe16223d38c)追问：你提到“通过语言调用工具”，具体是怎么理解的？；以“查询天气工具”为例，用户说一句自然语言后，工具是怎么被触发的？】；本轮追问：你做过一个带多个检索分支的业务 Agent，它的意图理解和路由是怎样实现的？（[本轮追问](https://www.nowcoder.com/discuss/926528416512315392)）；[斑头雁（Agent实习生面试一面）](https://www.nowcoder.com/discuss/930139676764102656)；本轮追问：如果用户说“打开空调并把温度调到24度”，Agent怎么理解复合指令？（[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)）；[国药控股广东生物科技AI agent](https://www.nowcoder.com/feed/main/detail/18d271f86bda4d81afb30f02164352f1)；[启元机器人 机器人软件平台开发](https://www.nowcoder.com/feed/main/detail/c01e635722d14d30b075667f721e56ff)

**新手答**：“模型自己就能理解。”

**高手答**：

这不是“模型自己理解”——而是一个**Schema 注入 + 模型微调 + 参数校验**的工程化管线。

**核心机制：Schema 注入 + 结构化输出**

LLM 并不是凭空猜出工具参数的。实际流程是：

1. **Schema 注入**：工具的 JSON Schema（名称、描述、参数类型、枚举值等）被注入到系统 Prompt 中，作为模型的上下文信息
2. **意图识别**：模型对用户自然语言做隐式 NLU（自然语言理解），提取关键实体和意图
3. **参数生成**：模型根据 Schema 约束，生成符合格式的 JSON 参数输出
4. **模型微调基础**：模型在训练阶段经过 SFT（有监督微调）和 RLHF（人类反馈强化学习），学会了在特定格式约束下生成结构化输出

**参数匹配的四大难题**：

| 难题类型 | 用户输入示例 | 模型需要做的事 | 出错风险 |
|---------|------------|--------------|---------|
| 意图模糊 | “帮我订明天的机票” | 缺出发城市、到达城市、舱位 → 需要追问 | 模型可能自行脑补参数 |
| 类型转换 | “三百块以下” | 提取数字 300 + 运算符 ≤ | 可能传成字符串而非数值 |
| 必填缺失 | “查一下航班” | 缺航班号或日期 → 必须追问 | 模型可能编造一个航班号 |
| 枚举映射 | “头等舱” | 映射到枚举值 `first_class` | 可能传中文而非枚举值 |

**工程解决方案**：

**1. Schema 设计优化**：
- 在参数描述中加入示例值和格式说明
- 枚举值列表写全，减少模型猜测空间
- 用“负面描述”说明不该怎么填

**2. 参数校验层**：
- 模型输出的 JSON 必须经过 Schema 校验（如 Pydantic / JSON Schema Validator）
- 类型不对、必填缺失、枚举不匹配的直接拒绝，不执行

**3. 多轮纠错机制**：
- 校验失败时，把错误信息回传给模型，让模型修正参数
- 比如“city 字段是必填的，请向用户询问出发城市”

**4. 默认值与上下文推理**：
- 可选参数用合理的默认值填充
- 利用对话历史和用户画像推断缺失信息（如用户常用出发城市）

**三种参数获取策略对比**：

| 策略 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| 直接提取 | 用户意图明确、参数齐全 | 一轮完成，体验好 | 信息不全时会瞎猜 |
| 多轮追问 | 关键参数缺失、意图模糊 | 参数准确，不会瞎编 | 交互轮次多，体验差 |
| 画像推理 | 可选参数、用户有历史偏好 | 减少追问，体验流畅 | 依赖画像数据，冷启动难 |

实际系统中三种策略**混合使用**：必填参数缺失 → 追问；可选参数缺失 → 用默认值或画像推理；所有参数齐全 → 直接提取。


复合指令先拆成带依赖关系的子任务，例如先执行打开空调，再设置温度；无依赖的工具可并行调用。每一步都要继承会话状态，校验工具返回结果，失败时停止后续动作或补偿重试；涉及车控等有风险操作还应确认、鉴权，并保证调用幂等。

**追问补充**：以“汇一万块给上一次转账的人”为例，先从转账历史解析并确认唯一收款人，再提取金额；若历史对象不唯一、金额或账户不明确，应追问，不能靠模型猜测。语义解析负责生成结构化草稿，转账金额、收款账户等高风险字段应展示确认页，由用户确认后才调用接口，并做鉴权、限额和幂等校验。

**差距在哪**：新手把参数匹配当成模型的“魔法”。高手清楚这背后是 Schema 注入提供约束、模型微调提供能力、校验层提供兜底的三层机制，且知道意图模糊、类型转换、必填缺失、枚举映射这四类难题各自的解法。面试官考的是你有没有在真实项目中处理过“模型传错参数”的问题。

---

### Q：如何在多智能体环境中实现动态发现并注册跨协议工具？

> 来源：淘天 AI Agent 一面；本轮追问：MCP 工具具有动态发现能力，如何保证编排执行时能力稳定？（[字节 aime 一面 9.10](https://www.nowcoder.com/feed/main/detail/ed5e9d17f26e489da94afbf1241b885e)）；[秋招 淘天 AI Agent / 大模型应用研发 二面](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50)

**新手答**：“在配置文件里列出所有工具。”

**高手答**：

多智能体系统中，每个 Agent 可能需要来自不同来源的工具——MCP Server、REST API、甚至其他 Agent 暴露的能力。**静态配置无法扩展**：新工具上线要改配置重启，Agent 之间的能力共享需要人工同步，协议不同还要分别适配。

解决方案是构建**动态工具发现与注册机制**：

**1. 工具注册中心（Tool Registry Service）**

所有工具向中心化的注册中心注册自己的能力描述、Schema、端点地址和鉴权要求。注册中心就像一个“工具市场”：

```text
注册信息示例：
{
  "tool_id": "product_search_v2",
  "capability": "按关键词搜索商品，支持价格、品类筛选",
  "schema": { ... },          // 输入输出的 JSON Schema
  "endpoint": "mcp://product-server:8080",
  "protocol": "MCP",
  "auth": "bearer_token",
  "owner_agent": "product-agent"
}
```

**2. 基于能力的发现（Capability-based Discovery）**

Agent 不需要知道工具名，只需描述自己需要什么能力：

```text
Agent 请求："我需要一个能搜索商品的工具"
注册中心：语义匹配 → 返回 product_search_v2（MCP）、catalog_api（REST）两个候选
Agent：根据协议偏好和延迟选择最优工具
```

这比按名字查找更灵活——新工具上线后，只要能力描述匹配，就能被自动发现。

**3. 运行时注册（Runtime Registration）**

新的 MCP Server 或 Agent 上线后，无需重启系统即可注册新工具：

```text
新 MCP Server 启动 → 向注册中心发送注册请求 → 注册中心更新索引
→ 其他 Agent 下次查询时自动发现新工具
```

**4. 跨协议适配层（Cross-Protocol Adaptation）**

不同来源的工具协议各异，但调用方 Agent 不应关心底层细节。通过**统一工具接口层 + 协议适配器**解耦：

```mermaid
flowchart LR
    A["调用方 Agent"] -->|"统一 Tool Schema"| R["工具注册中心"]
    R --> PA["MCP 适配器"]
    R --> PB["REST 适配器"]
    R --> PC["A2A 适配器"]
    PA --> T1["MCP Server\n（商品搜索）"]
    PB --> T2["REST API\n（支付接口）"]
    PC --> T3["其他 Agent\n（数据分析能力）"]
```

每个适配器负责将统一的调用格式转换为目标协议的原生格式：
- **MCP 适配器**：直接透传，协议天然兼容
- **REST 适配器**：将 Tool Schema 参数映射为 HTTP 请求参数/body
- **A2A 适配器**：将工具调用转化为对目标 Agent 的任务请求

**5. 安全与权限控制**

- 工具注册需要身份认证——防止恶意工具注入
- Agent 只能发现自己有权限使用的工具——注册中心按角色过滤
- 跨 Agent 能力共享需要双向授权——提供方授权暴露，使用方授权访问


编排启动时应获取并固定工具能力快照，记录工具版本、Schema 和权限，执行期间不因动态刷新改变参数契约；注册中心需做健康检查和兼容校验。调用失败时按超时、重试、熔断及候选工具降级处理，变更只影响后续编排并保留审计记录。

**追问补充**：新建 Action 可按“定义—校验—注册—发布—调用”执行：先声明名称、输入输出 Schema、协议端点、权限和版本；校验 Schema、鉴权与健康状态后写入注册中心，生成不可变版本并发布。编排时只绑定已审核版本，调用前再次校验参数和权限，记录请求、结果及版本，失败则按幂等键重试或回滚。

**差距在哪**：新手用静态配置列出所有工具——工具少时能用，工具多了或跨团队协作时根本管不过来。高手设计了一套完整的动态发现机制：注册中心提供工具目录、能力描述实现语义发现、运行时注册支持热扩展、协议适配层屏蔽底层差异。面试官考的是你对多智能体工具生态的架构设计能力。

---

### Q：Agent 做多轮工具调用和单轮调用相比，会面临哪些额外挑战？

> 来源：阿里国际大模型算法一面；本轮追问：用户需求需要连续调用多个不同工具时，模型在多轮工具调用过程中具体承担什么核心工作？（[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/e7981675c7a44b098d97e90a854f9c3c)）；[中科曙光 AI Agent 一面](https://www.nowcoder.com/feed/main/detail/9ca655a5f5a9472da0c27670c8cc9d8c)；[字节 AI Agent 开发一面](https://www.nowcoder.com/feed/main/detail/9cd459d87a754e07a490ba7f1c03b495)

**新手答**：“多调几次工具而已，没什么区别。”

**高手答**：

区别非常大。单轮工具调用的链路是“LLM → 调一次工具 → 拿结果 → 回复”，流程短、风险可控。但多轮工具调用的链路是“LLM → 工具 1 → 结果 1 → LLM 再推理 → 工具 2 → 结果 2 → ... → 最终回复”，**每多一轮，系统复杂度都在指数级增长**。

具体来说，多轮工具调用面临**五个单轮不存在的额外挑战**：

**1. 错误累积（Error Propagation）**

单轮调用即使工具返回了不完美的结果，模型直接用就行。但多轮场景下，工具 1 返回的微小偏差会被工具 2 放大——比如第一步查到的商品 ID 有误，后续所有基于这个 ID 的操作（查价格、查库存、下单）全部错误。**错误不是加法，是乘法**。

**2. 上下文膨胀**

每次工具调用都会往上下文里塞入请求参数和返回结果。5-6 轮调用之后，上下文的 50% 以上可能都是工具的中间结果，真正关键的用户意图和任务目标被淹没了，模型的推理质量随之下降。

**3. 规划与依赖管理**

多轮调用意味着工具之间存在依赖关系——工具 B 需要工具 A 的输出作为输入。模型必须正确规划执行顺序，理解哪些工具可以并行、哪些必须串行。单轮调用完全没有这个问题。

**4. 状态一致性**

中间状态可能在调用间隙发生变化。经典场景：第一步查库存显示“有货”，第二步处理支付，第三步准备发货时发现库存已经被别人抢走了。多轮调用需要**类似事务的语义**来保证状态一致。

**5. 延迟叠加**

N 次工具调用 = N ×（网络延迟 + 工具执行时间 + 模型推理时间）。单轮调用可能 2 秒完成，5 轮调用可能要 15-20 秒，用户体验急剧恶化。

**单轮 vs 多轮的系统性对比**：

| 维度 | 单轮工具调用 | 多轮工具调用 |
|------|------------|------------|
| 错误传播 | 无——一次调用，错了就错了 | 逐步累积放大，后续步骤全部受影响 |
| 上下文压力 | 低——只有一组工具输入输出 | 高——N 组中间结果挤占上下文 |
| 依赖管理 | 无——没有工具间依赖 | 必须正确规划执行顺序和依赖图 |
| 状态一致性 | 无风险——单次调用无时间窗口 | 调用间隙状态可能变化 |
| 延迟 | 可控——单次往返 | 线性叠加，用户感知明显 |

**每个挑战对应的工程解法**：

```mermaid
flowchart LR
    E1["错误累积"] --> S1["中间结果校验 +\n失败回滚机制"]
    E2["上下文膨胀"] --> S2["工具结果摘要化 +\n选择性上下文注入"]
    E3["依赖管理"] --> S3["显式依赖图 /\nDAG 编排引擎"]
    E4["状态一致性"] --> S4["幂等操作 +\n乐观锁"]
    E5["延迟叠加"] --> S5["无依赖调用并行化 +\n中间结果流式返回"]
```

- **错误累积** → 每步工具返回后做中间结果校验，不合理的立即重试或回滚，不让脏数据流入下一步
- **上下文膨胀** → 对工具返回结果做摘要压缩（只保留下游需要的字段），或用选择性上下文注入，只把当前步骤需要的历史结果放进去
- **依赖管理** → 构建显式的工具依赖图（DAG），由编排引擎而非模型来决定执行顺序和并行策略
- **状态一致性** → 关键操作设计为幂等的（重复调用不会产生副作用），配合乐观锁或预留/确认机制处理并发冲突
- **延迟叠加** → 分析依赖图，把无依赖关系的工具调用并行执行；同时对用户做中间结果的流式返回，降低等待感

**追问补充**：execute 可实现为带状态的循环：维护消息历史和轮次预算，解析模型返回的一个或多个工具调用；无依赖调用并行执行，结果校验后追加为 tool 消息再次推理，直到无调用或达到轮数、超时、失败重试和取消条件，并用调用 ID、幂等键避免重复副作用。

**差距在哪**：新手觉得多轮和单轮就是“多调几次”的区别。高手能准确识别出错误累积、上下文膨胀、依赖管理、状态一致性、延迟叠加这五个多轮特有的系统性挑战，且每个挑战都有对应的工程解法。面试官考的是你对多轮工具调用的系统复杂度有没有真实的认知——只有做过多步 Agent 的人才会踩到这些坑。

---

### Q：为什么将 Agent 工具注册到微服务注册中心（如 Nacos）而不是用 MCP？工具的自动注入怎么实现？

> 来源：遥望科技 Agent开发一面【[深信服Agent开发实习生一面二面，长时间被吊着，最终被横向掉了](https://www.nowcoder.com/feed/main/detail/14b2c379ae434062a009aefea9fc5df9)追问：动态工具注册中心是怎么做的？动态注入是怎么去注入的？；工具注册中心的构建过程中有什么难点吗？】；[滴滴 java 一面 10.15](https://www.nowcoder.com/feed/main/detail/5b57de7f52e94f3f8985ee51f1f78a43)；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)

**新手答**：“MCP 是标准协议，应该统一用 MCP 就好了。”

**高手答**：

这两种方案解决的是不同层面的问题，选型取决于你的系统架构和工具的生命周期管理需求。

**MCP 的定位**：标准化的模型-工具通信协议。它定义了 Host/Client/Server 三层架构，解决的是“模型如何发现和调用一个工具”的接口标准化问题。适合：工具相对固定、单机或小规模部署、对接多个不同的 LLM。

**注册中心（Nacos/Consul）的定位**：分布式服务治理。它解决的是“工具作为微服务如何动态上下线、负载均衡、灰度发布”的运维问题。适合：工具本身是后端微服务、需要弹性伸缩、多实例负载均衡、灰度切流。

**选 Nacos 不选 MCP 的典型场景**：

1. **工具就是已有的后端接口** — 团队已经有成熟的微服务体系（Spring Cloud + Nacos），工具只是在已有接口上包一层 Tool Description，没必要再引入一套 MCP Server
2. **动态上下线** — 工具服务需要根据负载弹性扩缩容，Nacos 天然支持健康检查和实例摘除，MCP 没有这个能力
3. **灰度和版本管理** — 同一个工具的 v1 和 v2 可以通过 Nacos 的 metadata 做流量切分，无需改 Agent 代码

**工具自动注入的实现**：

```text
1. 每个工具服务启动时向 Nacos 注册，metadata 中携带 Tool Schema（名称、描述、参数 JSON Schema）
2. Agent Gateway 订阅 Nacos 的服务变更事件
3. 有新工具上线 → Gateway 自动拉取其 Schema → 注入到 Agent 的可用工具列表
4. 工具下线 → Gateway 自动移除，Agent 不再调用
```

这样实现了**零代码热插拔**：新工具上线不需要重启 Agent，不需要改 Prompt，不需要重新部署。

**两者不矛盾**：在更大规模的系统里，MCP 管协议标准（模型怎么调工具），Nacos 管服务治理（工具实例怎么管理）。可以在 MCP Server 内部用 Nacos 做服务发现。

**追问补充**：外部接口可由适配器封装成受控工具，明确工具输入输出契约、鉴权、超时与错误语义；数据库或搜索数据源则通过查询工具暴露必要能力。注册时校验工具 Schema、权限和健康状态，调用时按租户隔离凭证，不能把数据源结构直接等同于工具参数 Schema。

**追问补充**：通过 MCP 获取信息的价值在于把 Agent 与具体数据源解耦：统一工具发现、参数/结果契约和调用边界，避免每个 Agent 维护一套适配代码。MCP Center 可作为控制面，负责 Server 注册、能力目录、权限筛选、健康状态与审计；调用面仍直连具体服务，并按租户返回可用工具，避免把全量数据源暴露给模型。

**差距在哪**：新手把工具管理等同于“协议选型”。高手区分了协议层（MCP）和治理层（注册中心）的职责差异，且能根据团队已有基础设施做务实选型。面试官考的是你有没有在真实微服务环境中做过工具集成——纯 Demo 项目不会遇到动态上下线和灰度切流的问题。

---

### Q：多工具场景下怎么定工具调用的优先级？

> 来源：字节AI产品（智能体方向）

**新手答**：“按用户说的顺序来呗。”

**高手答**：

工具调用优先级决策是 Agent 规划能力的核心体现，策略包括：

1. **依赖关系优先**：有些工具的输入依赖另一个工具的输出（如“查航班”必须在“确认目的地”之后），形成 DAG 拓扑排序
2. **时效性约束**：有时间窗口的操作优先（如“订票”有库存变化风险，“约饭”时间灵活），越容易失效的越先做
3. **不可逆性排序**：可撤销的操作可以先做试试，不可逆操作（如支付、发送消息）放最后并加人工确认
4. **资源锁定**：需要锁定外部资源的操作（如预订座位）优先执行，避免并发竞争导致失败
5. **Prompt 引导**：在 system prompt 中给出优先级规则（“涉及资源锁定的操作优先于信息查询类操作”），让模型在规划时遵循
6. **动态调整**：执行过程中根据前序工具的返回结果动态调整后续工具的优先级（如航班取消→优先改签而非继续订酒店）

**差距在哪**：面试官考的是你对“Agent 不是简单串行执行”的理解——优先级涉及依赖分析、风险评估、资源约束多个维度。

---

### Q：推理模型（如 o1/DeepSeek-R1）为什么不支持工具调用？技术原因是什么？

> 来源：秋招AI面经问题汇总

**新手答**：“可能还没开发完吧，以后会支持的。”

**高手答**：

推理模型不支持（或难以支持）工具调用有几个技术原因：

1. **训练目标冲突**：推理模型（如 o1）在训练时强化的是“长链思维推理”——鼓励模型在内部 CoT 中持续思考。而工具调用要求模型在推理中途“暂停思考、输出结构化调用、等待外部结果”，这两种行为模式在 RL 训练中互相干扰
2. **输出格式约束**：推理模型的 CoT 是自由文本流，插入结构化的 JSON tool_call 会破坏思维链的连贯性，导致推理质量下降
3. **延迟敏感**：推理模型的 thinking token 是连续生成的，中途插入工具调用意味着要暂停生成→等待外部响应→恢复生成，这打断了 KV Cache 的连续性
4. **训练数据稀缺**：推理模型的 RL 训练数据主要是数学/代码/逻辑题，很少包含“边推理边调工具”的轨迹数据
5. **变通方案**：在推理模型外包一层 orchestrator——先用推理模型做规划，再用普通模型执行工具调用

**差距在哪**：面试官要看你对“不同模型有不同能力边界”的理解——不是所有模型都适合做 Agent 的执行引擎，选型很重要。

---

## Q：开源模型的 Function Calling 能力较弱，如何通过微调或 Prompt Engineering 提升？

> 来源：Agent开发八股合集（南京大学）

**新手答**：“换更大的模型就好了，或者加几个 few-shot 示例。”

**高手答**：

开源模型（如 Qwen、Llama、Mistral）的 FC 能力弱主要表现在三个层面：**工具选择错误、参数格式错误、幻觉调用不存在的工具**。优化手段分 Prompt 侧和训练侧两条路：

**Prompt 侧（零成本，立即生效）：**

1. **Schema 精简**：工具描述越短越好，去掉冗余字段；参数用 enum 约束可选值而非自由文本
2. **格式强约束**：在 system prompt 中用 JSON Schema + 严格示例约束输出格式，加 `"你只能使用以下工具，不可编造工具名"` 的硬约束
3. **Few-shot 对齐**：给 2-3 个“用户意图 → 正确工具调用”的示例，尤其覆盖参数边界情况
4. **ReAct 格式引导**：让模型先输出 Thought（思考为什么选这个工具），再输出 Action，推理链降低盲目调用概率
5. **结构化输出**：用 `response_format: json_object` 或 Outlines/Guidance 等约束解码库强制格式合法

**训练侧（效果更稳，需要数据和算力）：**

1. **FC-SFT 数据构造**：
   - 从业务日志中提取“用户 query → 正确工具调用”对
   - 用强模型（如 GPT-4/Claude）生成 FC 标注数据，覆盖正例 + 负例（不该调用的场景也要标注为“不调用”）
   - 数据格式要和推理时的 Prompt 格式完全一致

2. **LoRA 微调**：
   - 在基座模型上用 LoRA r=16-32 微调，只训 FC 相关能力
   - 训练集要覆盖：工具选择、参数提取、多工具串联、拒绝调用四类场景
   - 加入 “none” 类样本，防止模型对所有 query 都硬调工具

3. **Constrained Decoding（约束解码）**：
   - 不改模型权重，在解码阶段用 Grammar/FSM 约束只能输出合法的工具名和参数结构
   - 工具：Outlines、llama.cpp 的 GBNF grammar、vLLM 的 guided decoding

**工程组合拳（实际生产推荐）：**

Prompt 强约束 + Few-shot → 解决 80% 的格式和选择问题
LoRA 微调 → 解决模型“理解不了复杂意图”的根本能力问题
约束解码 → 兜底，保证输出格式 100% 合法

**差距在哪**：面试官考的是你对“FC 能力不足”的拆解能力——不是一句“换大模型”，而是能区分格式问题、选择问题、能力问题，分别用 Prompt/约束解码/微调三层手段组合解决。

---


## Skill 边界模糊时的工具披露

### Q：对于边界不好定义的场景，Skill 形式不能很好区分场景披露工具，怎么办？

> 来源：阿里暑期Agent算法二面；[视源股份 应用开发工程师一面](https://www.nowcoder.com/feed/main/detail/f2233c6940df4b42b818db288d59c232)

**新手答**：“那就把所有工具都给模型看呗。”

**高手答**：

当场景边界模糊时，静态的 Skill → 工具映射会失效。解决思路是从“硬规则匹配”转向“动态推理 + 渐进披露”。

**问题本质**：Skill 的核心假设是“场景可以被清晰划分”——每个 Skill 对应一组明确的工具。但真实对话中，用户意图经常在多个 Skill 的边界上（比如“帮我查一下上周的销售数据，然后画个图发给老板”——涉及数据查询、可视化、通信三个 Skill）。

**分层解决方案：**

| 层级 | 策略 | 适用场景 |
|------|------|---------|
| **意图预分类** | LLM 先判断属于哪几个 Skill，按置信度披露 | 意图基本可判但有交叉 |
| **渐进式披露** | 先给核心工具，执行中发现需要就动态追加 | 意图需要多步才能明确 |
| **工具描述自带触发条件** | 在 tool description 中写明“当用户需要 XX 时使用”，让 LLM 自主判断 | 工具间无强耦合 |
| **Fallback 全局工具池** | 设置一批“全场景可用”的通用工具（如搜索、计算） | 兜底 |

**工程实践：**
1. **两阶段路由**：第一阶段用轻量分类器（或规则）粗筛 Top 3 Skill；第二阶段把这些 Skill 的工具合并后送给 LLM 选择
2. **动态工具注册**：Agent 执行中途发现当前工具不够，主动请求“追加工具”——类似人类在做事时发现需要新权限
3. **相似度兜底**：当分类器置信度低于阈值时，用 query 和所有工具描述做 embedding 相似度，取 Top K 直接送给模型

**差距在哪**：面试官考的是你对“Skill 系统设计假设”的理解——Skill 本质是静态场景划分，但现实是模糊的。能说出多阶段路由 + 渐进披露 + 动态追加的组合方案，说明你在生产中遇到过这个问题并做了系统性解决。

---


## 多 Skill 串行嵌套的容错设计

### Q：工具返回了非常大的数据超出了大模型的上下文窗口，怎么办？

> 来源：唯品会一面【[字节跳动 - AI Agent 开发岗（工程方向）](https://www.nowcoder.com/discuss/926273296180547584)追问：工具返回数据量过大时，如何进行分块或流式处理？】【[月之暗面（Moonshot）- Agent 应用开发岗](https://www.nowcoder.com/discuss/926274239747952640)追问：工具返回数据量过大时，如何处理？】【[8.26百度二面](https://www.nowcoder.com/feed/main/detail/190c6c68414b491d856091e42aef2386)追问：查询日志接口是现有的，怎么保证不会一次拉取过多日志导致上下文爆掉？】；[4399-agent开发面经](https://www.nowcoder.com/feed/main/detail/b040e00a505344deac8f0d2b4968b171)；[字节 aime 一面 9.10](https://www.nowcoder.com/feed/main/detail/ed5e9d17f26e489da94afbf1241b885e)；本轮追问：上一轮 Tool 返回特别长怎么办？原始结果会保留吗？（[9.15科大讯飞AI应用一面](https://www.nowcoder.com/feed/main/detail/aece93373f9c47ea95c831aef6471886)）；本轮追问：金融场景工具返回五六千只 A 股，用户要求全量输出，压缩的信息损失怎么办？（[9.15秋招东方财富AI应用一面](https://www.nowcoder.com/feed/main/detail/d406314e733c4fc8945637ce5d06cdcf)）；本轮追问：以读文件工具为例，文件不存在或文件非常大时，分别返回什么结果？（[字节剪映AI应用开发一面](https://www.nowcoder.com/feed/main/detail/7211e82c75284d23a89b569cd9dc289d)）；本轮追问：日志文件规模通常达到数百万行，模型上下文装不下时，工程上如何做高效检索过滤？（[9.20 汇川技术 数字化全栈工程师 一面](https://www.nowcoder.com/feed/main/detail/28032c48a90c4f69827704deb3fae34c)）；[小厂智能体凉经](https://www.nowcoder.com/feed/main/detail/d78471d0602c46d89795594f12a8995d)；[美团二面](https://www.nowcoder.com/feed/main/detail/886316b114144a8da0ef3438ba028588)；[蚂蚁 Agent 一面](https://www.nowcoder.com/feed/main/detail/3b05460868c7429193e93f8d09f62794)；[秋招 淘天 AI Agent / 大模型应用研发 一面面经](https://www.nowcoder.com/feed/main/detail/6d45897f57b0484eb9863bc991993866)；[虾皮 SSC 日常实习二面](https://www.nowcoder.com/feed/main/detail/1bcca5bfb24a484c969b9a2ef6b92fd7)；[米哈游 Agent 方向一面](https://www.nowcoder.com/feed/main/detail/925738d51a77467d9f546aec46de588a)；[科大讯飞一面](https://www.nowcoder.com/feed/main/detail/36f79403b25b4ae8afa08de37625bba5)

**新手答**：“截断数据，只取前面一部分给模型。”

**高手答**：

这是工具返回层的上下文管理问题，需要分层处理：

**第一层——工具侧约束（源头治理）**：
- 工具 schema 里声明 `max_results` 参数，让模型主动限制请求量
- 工具内部做分页或摘要，返回的不是原始数据而是经过处理的摘要版本
- 对于数据库查询类工具，强制 LIMIT + 只返回关键字段

**第二层——中间层压缩（返回后处理）**：
- 对工具返回做结构化摘要：保留统计信息（总数、分布）+ 典型样本
- 大表格转为“前 5 行 + schema 描述 + 统计特征”
- 大段文本用 Map-Reduce 模式压缩：先分块摘要再合并

**第三层——多轮渐进（架构设计）**：
- 第一轮只返回元信息（有多少条、大概什么分布）
- 模型根据任务需要决定要不要深入查看某个子集
- 本质上是把“一次性全量返回”变成“按需渐进获取”


原始结果应保存在工具层或外部对象存储，向模型只传摘要、游标和可回查引用；要求金融数据全量输出时，用分页或可下载文件保留完整性，并明确压缩会损失哪些字段。读文件需区分不存在、无权限和过大：分别返回可识别错误或元信息加分段读取接口。海量日志应在服务端按时间、关键词、级别和 trace_id 过滤，结合索引、分页和采样后再交给模型。

**追问补充**：如果单次返回就超过压缩模型的窗口，换个小模型直接总结仍会失败。先在工具端分页，或按记录边界分片；逐片抽取带位置的事实，再分层合并。通用运行时负责预算与引用，哪些字段可舍弃交给领域适配器。

**差距在哪**：新手只想到截断，但截断会丢失关键信息且模型无法判断丢了什么。高手的思路是从源头控制返回量、中间层做智能压缩、架构上支持多轮按需获取——三层递进，核心是“让模型看到足够决策的信息，而不是全量原始数据”。

---

### Q：你们有没有用 MCP？为什么要把 OAuth2.1 接到 MCP 里？

> 来源：视频面经汇总；本轮追问：MCP权限如何控制？（[九方智投 一面凉经](https://www.nowcoder.com/feed/main/detail/92efed84eb68493d82132e03b7e43ae0)）

**新手答**：“用了 MCP，OAuth 是做认证的。”

**高手答**：

MCP（Model Context Protocol）本身只解决“模型如何发现和调用工具”的问题，但在企业级 Agent 系统中，**工具背后的服务往往有权限管控**——调用 Slack 发消息需要 OAuth token，查 Google Drive 需要用户授权，操作 GitHub 需要 Personal Access Token。

**为什么 OAuth2.1 要接到 MCP 里：**

1. **代替静态 token**：早期 MCP Server 配置里直接写死 API Key，安全风险极高。OAuth2.1 提供动态令牌 + 自动续期，token 泄漏后可以吊销
2. **用户级权限隔离**：Agent 代替用户操作时，必须用该用户的 OAuth token 而非全局 service account。否则“帮用户 A 查邮件”可能读到用户 B 的数据
3. **最小权限原则**：OAuth2.1 的 scope 机制天然适合限制工具权限——MCP Server 声明需要哪些 scope，用户授权时看到明确的权限列表
4. **标准化**：不同 SaaS 服务（Google、Microsoft、Slack）都走 OAuth 协议，MCP Server 不需要为每个服务写不同的认证逻辑

**典型架构：**

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant MCP Server
    participant OAuth Provider
    participant API Service

    User->>Agent: "帮我查上周的邮件"
    Agent->>MCP Server: 调用 gmail.search 工具
    MCP Server->>MCP Server: 检查本地是否有有效 token
    MCP Server->>OAuth Provider: token 过期，用 refresh_token 续期
    OAuth Provider-->>MCP Server: 新 access_token
    MCP Server->>API Service: 带 token 调用 Gmail API
    API Service-->>MCP Server: 邮件列表
    MCP Server-->>Agent: 格式化结果
```


权限控制应分层实施：Host 先按用户、租户和场景筛选可见工具，MCP Server 再校验 OAuth scope、资源归属和参数策略；高风险写操作增加审批或二次确认，并记录调用者、工具、参数摘要和结果，不能只依赖模型传入的身份字段。

**差距在哪**：新手只知道 OAuth 是“登录用的”。高手理解 MCP + OAuth2.1 组合解决的是 Agent 场景下“代用户操作第三方服务”的授权链路问题——这是 Agent 从 Demo 走向生产的关键安全基础设施。

---


### Q：多 Skill 串行/嵌套时，依赖冲突、参数不兼容怎么做容错？有无编排优先级调度？

> 来源：百度 AI Agent前端研发实习生一面

**新手答**：“按顺序执行就行了，失败就报错。”

**高手答**：

多 Skill 编排的核心挑战是**上游 Skill 输出不一定能被下游 Skill 消费**——格式不匹配、字段缺失、语义偏移都可能发生。

**容错机制设计：**

```mermaid
flowchart TD
    A[Skill A 输出] --> V{输出校验}
    V -->|格式合法| B[参数适配层]
    V -->|格式异常| R1[重试 Skill A / 换 Prompt]
    B -->|兼容| C[Skill B 执行]
    B -->|不兼容| R2[降级：用默认参数 / 跳过 Skill B]
    C -->|成功| D[继续下游]
    C -->|失败| R3[Skill B 内部重试 / Fallback Skill]
```

**关键设计点：**

1. **参数适配层**：Skill 之间插入一个 adapter，做格式转换和字段映射。不让 Skill 直接互相传参——解耦后每个 Skill 独立演化
2. **Schema 契约**：每个 Skill 声明输入/输出 Schema（JSON Schema），编排引擎在运行前做静态校验——能提前发现不兼容而非运行时崩溃
3. **优先级调度**：当多个 Skill 可以并行时，按紧急程度和依赖关系排序。有硬依赖的串行（A→B），无依赖的并行（A∥C），部分依赖的条件触发（B 完成后看结果决定是否触发 D）
4. **幂等保证**：同一个 Skill 重复执行不产生副作用。这样任何一步失败后可以安全重试整条链
5. **部分成功语义**：链条中 Skill B 失败不应让整个任务失败——返回“A 已完成，B 因 XX 原因失败，C 跳过”

**差距在哪**：面试官考的是你对“工具编排是一个分布式系统问题”的认知。只说“顺序执行”说明你没处理过多工具协作的复杂性。能说出适配层 + Schema 契约 + 幂等 + 部分成功，说明你有生产级的编排设计经验。

---

## Q：没有 MCP 之前大模型调用工具走的是什么流程？MCP 本身有什么缺点或者挑战？

> 来源：淘天/AI Agent一面 【小得盈满一面追问：上下文膨胀、Secret 隔离与工具投毒】；本轮追问：MCP原理是什么？（[九方智投 一面凉经](https://www.nowcoder.com/feed/main/detail/92efed84eb68493d82132e03b7e43ae0)）；[宏图智能一面](https://www.nowcoder.com/discuss/934206754898866176)；[移动卓望AI面10.17](https://www.nowcoder.com/feed/main/detail/2dcc16b1678d42beac2c7f5270f6ff0c)；[字节 AI Agent 开发一面](https://www.nowcoder.com/feed/main/detail/9cd459d87a754e07a490ba7f1c03b495)

**新手答**：“就是 Function Calling，模型输出 JSON 然后调用工具。”

**高手答**：

**Pre-MCP 时代的工具调用流程**：

每个工具需要手写完整的适配层，链路如下：

```mermaid
flowchart LR
    A["定义 JSON Schema\n（手写工具描述）"] --> B["模型输出结构化 JSON\n（工具名 + 参数）"]
    B --> C["后端解析调用\n（写适配代码执行）"]
    C --> D["结果拼回上下文\n（格式化后喂给模型）"]
```

关键痛点：**不同模型的 FC 格式不同**——OpenAI 用 `tool_calls`、Claude 用 `tool_use`、Qwen 有自己的格式。同一个工具跨模型迁移要重写适配代码，维护成本随模型数量线性增长。

**MCP 解决了什么**：

| 维度 | Pre-MCP | MCP |
|------|---------|-----|
| 工具定义 | 每个模型一套 Schema 格式 | 统一 JSON Schema |
| 工具发现 | 硬编码在配置里 | `tools/list` 动态发现 |
| 传输方式 | 自己选 HTTP/gRPC/本地调用 | 标准化（stdio/SSE） |
| 权限模型 | 自行实现 | 协议内置（OAuth2.1） |
| 跨模型复用 | 每换一个模型重写适配 | 一次实现，所有 Agent 复用 |

**MCP 的缺点/挑战（批判性视角）**：

1. **上下文膨胀与选择干扰**：每次连接都要走 `initialize → tools/list`。如果把工具名、说明、参数 schema 和示例全量暴露给模型，100 个工具 × 200 token/工具 = 20K token，还没开始干活就已经消耗大量上下文；候选工具越多，误选和参数混淆也越容易发生。生产环境应先按租户、权限和任务召回工具，再按需披露完整 schema
2. **无状态设计的代价**：工具之间数据传递只能靠上下文中转——工具 A 的输出要传给工具 B，必须先回到模型再传出去，不能工具间直接通信
3. **鉴权边界容易被用错**：协议支持认证，不代表密钥可以交给模型。CLI 或 Host 进程应持有凭证，并在传输层注入授权信息；密钥不能出现在模型上下文、工具参数、日志或工具返回中。Server 端还要按用户和租户做最小权限鉴权，不能只相信模型传入的身份字段
4. **中间层与工具投毒**：社区 MCP Server、代理层或被篡改的工具描述和返回值都可能夹带提示注入，诱导模型调用高危工具或泄露数据。需要 Server 白名单、schema 版本锁定、结果净化、来源追踪和高危操作审批，不能把工具输出当成可信指令
5. **流式返回不完善**：工具结果是一次性返回的，不支持 partial result，长耗时工具的用户体验差

**追问补充**：Host 或适配层需把工具描述映射为目标模型支持的契约，将返回的工具调用校验后交给 MCP 客户端。按 [MCP 2026-07-28 传输规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)，标准绑定为 stdio 与 Streamable HTTP；后者可用请求级 SSE 返回消息。不能将旧的独立 HTTP+SSE 方案与现行绑定混为一谈。

**差距在哪**：新手只能说出“Function Calling”三个字但说不清完整链路。高手能完整对比 Pre-MCP 和 Post-MCP 的差异，且能批判性地指出 MCP 的五个现实挑战。面试官考的是对工具调用演进历史的理解深度，以及对 MCP 局限性的独立思考能力。

---

## Q：CLI、Skill 和 sub-agent 应该如何划分职责？CLI 直接调用 LLM 与 Skill 拉起 sub-agent 有什么差异？

> 来源：小得盈满 / AI 相关岗位 / 一面；本轮追问：你们的 Skill、CLI 和 Agent Runtime 分别承担什么职责？一次工具调用是如何执行的？（[9.22 阿里千问二面](https://www.nowcoder.com/feed/main/detail/5ff7b7fde8bc49eb960d5badde3ac623)）；[美团Agent一面凉经](https://www.nowcoder.com/feed/main/detail/18fa4134edb14e8c901787ee5cd33ace)；[秋招-字节跳动-抖音电商-Agent开发一/二/三面](https://www.nowcoder.com/discuss/937314680270311424)

**新手答**：“CLI 负责执行命令，Skill 写提示词，复杂任务就多拉几个 sub-agent。”

**高手答**：

先区分三者的职责，而不是把它们都当成“调用模型的入口”：

| 组件 | 核心职责 | 不应该承担的职责 |
|------|---------|----------------|
| CLI / Host | 接收确定参数、鉴权、调用模型或外部程序、校验结果、重试与记录 trace | 不把密钥交给模型，也不让自然语言直接绕过参数和权限校验 |
| Skill | 固化可复用的任务规范，包括步骤、输入输出契约、工具选择规则和质量门禁 | 不持有凭证，不充当长期运行的调度器，也不因为步骤多就默认拆 Agent |
| sub-agent | 在独立上下文中完成可独立验收的推理子任务，并返回结构化结果 | 不共享无限权限，不自行扩大任务范围，也不直接提交不可逆副作用 |

CLI 直接调用 LLM 和 Skill 拉起 sub-agent 的取舍，要从五个维度判断：

| 维度 | CLI 直接调用 LLM | Skill 拉起 sub-agent |
|------|------------------|---------------------|
| 确定性 | 调用链短，参数、模型、提示词、超时和输出 schema 都能固定，结果更容易复现 | 多一次任务转述和自主规划，路由、上下文裁剪及工具选择都会引入随机性 |
| 稳定性 | 失败面少，适合门禁、格式转换、单次评测等固定流程 | 适合探索性强、上下文需隔离的任务，但要处理子 Agent 超时、跑偏、重试和部分失败 |
| 安全与密钥隔离 | CLI 进程持有短期凭证，在模型调用或传输层注入授权；模型上下文、参数、日志和返回值都不出现密钥 | 每个 sub-agent 只拿任务所需工具和最小权限，不能继承父 Agent 的全部凭证；有副作用的操作仍回到受控执行层审批 |
| 可观测性 | 一条 trace 就能关联输入、模型版本、工具调用、退出码和产物 | 必须传播 `trace_id`、`task_id` 和父子关系，并记录委派理由、上下文版本、工具调用与合并结果 |
| 成本 | 少一次规划和上下文复制，token、延迟与失败重试成本更低 | 并行可以缩短墙钟时间，但会增加提示词复制、协调、汇总和冲突处理成本 |

我的默认决策是：**固定步骤、强约束、需要凭证或会产生副作用的流程放在 CLI / Host；可复用的方法论写进 Skill；只有子任务能独立验收、确实受益于上下文隔离或并行、且值得额外成本时才启动 sub-agent。** 即使由 Skill 发起 sub-agent，也要让 CLI / Host 保留权限校验、预算、超时、审计和最终提交权。


一次工具调用通常由 Runtime 先解析 Skill 产出的结构化意图，再校验参数、用户权限、预算和幂等键；通过受控适配器执行工具，记录输入摘要、耗时、结果与 trace，失败按错误类型重试或返回可恢复状态，最后将脱敏结果交回 Agent 继续推理。

**追问补充**：若重点追求低延迟，固定流程优先在 Runtime 内直接调用或使用轻量 CLI，减少进程、序列化和网络往返；需要跨语言、跨进程互操作时再选 MCP，并通过连接复用、批量调用和并行执行降低开销。Skill 只负责流程与约束，不应成为额外的传输层。

**差距在哪**：新手按“命令、提示词、多个模型”给组件贴标签。高手按控制面、知识规范和推理执行单元划边界，并能从确定性、稳定性、安全、可观测性和成本解释为什么门禁类任务通常偏向 CLI 直调，而开放式评审才可能值得委派给 sub-agent。


## Q：Tool Result 回写模型时，消息契约应该包含哪些字段？

> 来源：[Newegg 一面](https://www.nowcoder.com/discuss/920719616005898240)（2026-08-22）【字节火山引擎 Managed Agent 一面追问：Function Call 与 Tool Result 回到上下文】；[字节中国交易与广告 AI 应用开发一面](https://www.nowcoder.com/feed/main/detail/b34f6902e8544fe2953696ed52e49dba)；[模思智能（Moss）多模态voice相关测评](https://www.nowcoder.com/feed/main/detail/f37ffb0525d6404b986e24f97225e909)；[字节跳动 Agent 开发一面](https://www.nowcoder.com/feed/main/detail/969f6111a30e477ca30e1823b1a399e7)；[米哈游 Agent 方向一面](https://www.nowcoder.com/feed/main/detail/925738d51a77467d9f546aec46de588a)

**新手答**：“返回 call_id 和工具执行结果。”

**高手答**：至少包含稳定 `call_id`、工具/版本、状态、结构化 payload、错误分类、是否可重试、副作用状态、证据引用、截断/分页信息和耗时。结果与原调用一一对应，并区分“执行成功但业务失败”“状态未知”和“部分完成”。大结果落对象存储，只回摘要与受权引用；模型可见错误不得泄露内部堆栈和秘密。

模型消息通常至少区分 System、User、Assistant 和 Tool：System 放宿主规则，User 表达任务，Assistant 可以携带文本或 `tool_calls`，Tool 消息只回写对应调用的执行结果。并行调用时每个 Tool Result 必须用协议字段与原始 `tool_call_id` 精确配对，不能靠消息顺序猜。进度、审批、重试调度和审计记录属于宿主运行事件；只有模型下一步确实需要的投影才进入对话消息，避免把内部事件流伪装成 User/Tool 消息污染上下文。

**追问补充**：直接塞入数字会丢失单位、时间、来源、精度和业务状态，模型还可能把过期或不可信值当成事实。应保留带类型和证据的结构化结果，仅投影必要摘要；用固定任务做原始数字与结构化回写的A/B，比较事实准确率、误用率、Token和延迟。

**追问补充**：[Chat Completions](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create) 的工具调用在消息的 `tool_calls` 中；[Responses](https://developers.openai.com/api/docs/guides/function-calling) 则要遍历输出项，按 `call_id` 回送 `function_call_output`。不要仅凭文本非空或业务自定义的完成标记结束循环，先检查是否还有待处理的调用。

**差距在哪**：新手能串起协议，高手让结果可恢复、可审计且语义无歧义。

---

## Q：如何评测 MCP Server / Tool 自身的契约、可用性和效果，并用轨迹 Badcase 持续迭代？

> 来源：阿里控股 Agent Infra 暑期一面【[未知公司 Agent 二面](https://www.nowcoder.com/feed/main/detail/16675d793c0c42e8a6b46d42fb561561)追问：如何判断 CLI/MCP 是否 AI-Friendly】；本轮追问：如何判断工具是否可信，并允许它在 Sandbox 中直接执行？（[字节 aime 一面 9.10](https://www.nowcoder.com/feed/main/detail/ed5e9d17f26e489da94afbf1241b885e)）；[美团Agent一面凉经](https://www.nowcoder.com/feed/main/detail/18fa4134edb14e8c901787ee5cd33ace)；[秋招 淘天 AI Agent / 大模型应用研发 二面](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50)；[科大讯飞一面](https://www.nowcoder.com/feed/main/detail/36f79403b25b4ae8afa08de37625bba5)

**新手答**：“用 MCP Inspector 调通工具，再统计调用成功率和延迟；失败样本拿来改 Tool Description。”

**高手答**：

先把“工具是否合格”和“模型是否会用工具”拆开。Server/Tool 单体评测使用固定请求或确定性调用器，避免把模型选错工具归咎于实现；端到端评测再让 Agent 参与，验证描述、选择和结果利用。两层共享同一工具版本和 trace，才能定位首个失败点。

单体评测建立分层门禁：

| 层级 | 测试内容 | 关键指标 |
|------|----------|----------|
| 协议契约 | 初始化与能力发现、`tools/list`、输入/输出 schema、错误对象、可选取消能力及竞态、版本兼容 | schema 通过率、兼容性失败数 |
| 功能语义 | 黄金输入、边界值、非法参数、权限不足、幂等重放、部分失败和副作用对账 | 结果正确率、错误分类准确率、重复副作用数 |
| 可用性 | 冷启动、并发、超时、断连、重连、限流、依赖故障和资源泄漏 | 成功率、P50/P95/P99、超时率、容量和恢复时间 |
| 安全治理 | 身份与 scope、跨租户、Secret 泄漏、恶意参数、工具结果提示注入和审计完整性 | 越权率、泄漏数、审计覆盖率 |
| Agent 效果 | 正/负/歧义请求、多工具相似候选、返回结果能否支撑最终答案 | Tool Precision/Recall、参数正确率、任务成功率和效用增量 |

对 CLI 还要增加一组**机器可用性契约**：`--help` 能否稳定发现能力；是否支持非交互模式和结构化输出；stdout 是否只放结果、stderr 是否承载诊断；退出码和错误类型是否稳定；是否支持 `--dry-run`、幂等键、超时、取消和可恢复的进度。一个“人能用”的 CLI 如果只能读彩色终端文本、遇错就交互询问、成功失败都返回 0，就不是 AI-Friendly。

对 MCP 则按当前官方 [Tools 规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) 验证 `tools/list`、`tools/call`、输入/输出 schema、错误对象和工具列表变更通知。协议合规只是底线；工具是否真正 AI-Friendly，仍要由困难负例、参数修复、取消恢复和端到端任务效用证明。

取消不能被当成所有实现都必须完成的强保证。MCP 的 [Cancellation 规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/cancellation)将通知定义为可选能力，接收方可能忽略，且取消通知与原请求完成会发生竞态；评测应分别覆盖支持取消、不支持取消、迟到结果和重复通知。对于使用 Tasks 扩展的长任务，还要验证 `tasks/cancel` 的状态收敛，而不是只检查客户端是否发出了通知。

“效果”要做对照实验：固定任务分别运行无该 Tool、旧版本和候选版本；不仅看调用率，还看它是否提升最终成功率、证据质量，并控制延迟、Token、外部费用和副作用风险。对随机或实时结果使用不变量、范围和 metamorphic test，而不是要求字面完全一致；会写数据的 Tool 在隔离环境中测试，并以业务状态对账作为 oracle。

轨迹回流先做首错点归因：能力发现失败、描述误导、选错 Tool、参数构造、Server 执行、结果契约、Observation 未被模型使用，还是下游推理错误。Badcase 脱敏后保留输入、候选工具、schema/Server/模型版本、调用参数、结果摘要、时序和人工标签；聚类后转成最小可复现用例，分别进入契约集、语义回归集或 Agent 路由集。修复应对症：改 schema/实现、Tool Description、路由样本或恢复策略，而不是所有失败都靠改 Prompt。

发布时对旧版和候选版跑同一不可变回归集，再做 shadow 和按租户灰度；严重越权、重复副作用和契约破坏是一票否决，质量、延迟与成本采用分层阈值。每个 Badcase 绑定修复版本与回归用例，持续监控线上分布漂移和长尾工具覆盖率，防止只把热门工具越测越好。


可信工具应具备可追溯来源、固定版本或内容哈希、最小权限声明，并通过静态检查、隔离动态测试和恶意输入回归。允许 Sandbox 直执行前，限制文件系统、网络、凭据和资源配额，默认无副作用；高风险操作需审批，保留审计、回滚与熔断开关。

**追问补充**：线上可建立自动回流闭环：按成功率、超时、重试、用户负反馈和越权风险触发采样，脱敏后由规则与模型初筛、人工抽检确认并聚类归因；自动生成最小复现用例，进入契约或端到端回归集。修复后先离线对比，再灰度验证，只有通过门禁的样本和版本才更新基准，避免错误标签自我强化。

**追问补充**：修改描述前冻结历史任务和可见工具集，分别统计选错、漏调、误调和最终完成率。回放写操作时用录制回执或隔离环境，避免把重复执行当作回归测试。

**差距在哪**：新手把“能调通”当成“工具可用”，高手分离协议、功能、SLO、安全和 Agent 效用，用首错点归因把轨迹 Badcase 变成可复现回归门禁。面试官考的是能否把 MCP 工具生态做成持续交付的基础设施。

---

## Q：Agent 调用启动较慢的外部工具时，如何设计异步任务和结果回调？

> 来源：途游 Agent 二面（2026-08-18）【[月之暗面（Moonshot）- Agent 应用开发岗](https://www.nowcoder.com/discuss/926274239747952640)追问：异步任务如何处理？】；本轮追问：模型调用 RPC 耗时长是怎么办？同步/异步链路怎么设计？异步用啥框架？（[本轮追问](https://www.nowcoder.com/feed/main/detail/a11a3a9e0d824969b44db5bb2149ef9f)）；[美团一面全栈开发日常实习面经](https://www.nowcoder.com/feed/main/detail/95e9fc44397d4118ba3946ef0d33b6da)；[9.30 binance AI全栈开发实习一面](https://www.nowcoder.com/feed/main/detail/e2194645f6a44f68ab131372025297c1)

**新手答**：“开一个异步线程等待工具完成，完成后通知 Agent。”

**高手答**：

先把工具调用建模为持久任务，而不是占住模型请求或 Web 线程等待。提交阶段生成 `task_id` 和幂等键，记录租户、调用参数摘要、deadline、回调地址与状态版本；工具服务异步启动并执行，状态通过消息队列、Webhook 或事件流回传。编排器收到事件后用 `task_id + event_id` 去重，校验任务版本和剩余预算，再恢复对应 checkpoint。

客户端可以先收到“已受理 + 进度事件”，不必保持原始请求。超时后应取消或隔离迟到结果；工具不支持取消时，至少用 fencing token 防止旧任务回写覆盖新状态。重试只用于幂等、可恢复错误，并设置退避、上限和死信队列。模型负责根据结构化结果决定下一步，任务可靠性由编排器保证。

**差距在哪**：新手把异步等同于线程，高手给出了任务账本、事件协议、幂等、超时和恢复边界。面试官考的是能否把慢工具接入可恢复的分布式工作流。

---

## Q：Tool-use SFT 的训练目标是什么？基座模型已经具备工具调用能力时，SFT 还需要学习什么？

> 来源：唯品会/NLP算法实习一面；[虾皮agent开发一面](https://www.nowcoder.com/feed/main/detail/4d4b1c6d952942cea43417678fe5ea53)

**新手答**：“让模型学会调用工具。”

**高手答**：

**训练目标的精确定义**：

Tool-use SFT 的训练目标不是笼统的“学会调工具”，而是让模型学会在**正确时机**输出**正确格式**的工具调用指令——包括三个子能力：

1. **选对工具**：从候选工具集中选择最匹配当前意图的工具
2. **填对参数**：从用户自然语言中精确提取参数并转换为目标格式
3. **判断时机**：知道什么时候该调工具、什么时候不该调（直接回答更好）

**基座已有 FC 能力时，SFT 还要学什么**：

“能调工具”和“调好工具”是两回事。基座模型的 FC 能力是通用的，SFT 要学的是**业务特化**：

| 学习目标 | 基座模型的现状 | SFT 需要补的 |
|---------|-------------|-------------|
| 领域适配 | 认识通用工具名（search、get） | 学习你的业务工具语义（`get_order_status` 不是 `search`） |
| 调用策略 | 倾向于逐个串行调用 | 学习何时该并行调用、何时不调用直接回答 |
| 参数推理 | 用户说“查昨天的单”可能不会转换日期 | 从模糊表述中精确提取参数（date=2026-07-21） |
| 格式对齐 | 训练时学的是 OpenAI 格式 | 对齐你的系统要求的 JSON Schema 格式 |
| 错误处理 | 工具报错时可能重复调用 | 学习错误时的应对模式（重试、换工具、问用户） |
| 拒绝调用 | 对所有 query 都倾向调工具 | 学习“这个问题不需要工具，直接回答” |

**SFT 数据构造的关键**：

```text
训练数据必须覆盖四类场景：
  1. 正常调用：用户意图明确 → 选对工具 + 填对参数
  2. 拒绝调用：用户问题不需要工具 → 直接回答
  3. 多工具串联：复杂任务 → 正确的调用顺序和依赖关系
  4. 错误恢复：工具返回错误 → 修正参数重试 or 换工具 or 告知用户
```

**追问补充**：SFT主要监督模型可观察的决策产物：是否调用、调用哪个工具、参数如何构造、如何处理返回结果及最终回复；它不等于强制模型复现唯一的隐含推理链，也不能单靠训练保证工具实际执行成功。执行结果应通过工具反馈、轨迹评测和端到端任务指标验证。

**差距在哪**：新手把 SFT 目标简化为“学会调工具”——这只对完全没有 FC 能力的模型成立。高手理解当基座已有通用 FC 能力时，SFT 的真正价值在于领域适配、策略优化和边界学习。面试官考的是对 SFT 和 base model 能力边界的理解——“能调工具”和“调好工具”是两回事。

---

## Q：一个 Agent 如何同时连接多个 MCP Server，并保证用户与会话隔离？

> 来源：百度/秋招后端一面【补充：AI 面经中的 MCP 用户身份追问】；本轮追问：如果把该个人助理Agent部署在Web端，做成多用户、多session（一个用户多个会话）的在线平台，如何实现？（[斑头雁（Agent实习生面试一面）](https://www.nowcoder.com/discuss/930139676764102656)）

**新手答**：“配置多个 MCP 地址，模型需要哪个工具就调用哪个。”

**高手答**：

Host 启动时为每个 MCP Server 建立独立 Client 会话，完成能力发现后，把工具规范化为带命名空间的注册表，例如 `calendar.create_event`、`crm.create_lead`，避免同名冲突。路由器先按租户、权限和任务召回允许暴露的工具子集，再交给模型选择。

用户身份不能靠 IP 推断。Host 应把已认证用户映射为短期、最小权限的凭证，通过 MCP transport 的认证头或受控上下文传递；Server 端仍要独立鉴权，不能相信模型参数里的 `user_id`。会话状态按 `tenant_id + user_id + session_id + server_id` 隔离，并设置过期与撤销机制。

还要处理四类工程问题：Server 健康检查与熔断、工具 schema 版本漂移、跨 Server 调用的超时预算，以及敏感工具的人工审批。多个 MCP 是能力联合，不等于把所有工具无条件塞进上下文。


Web 层可由认证中间件解析用户身份，将请求路由到对应的 session_id；会话元数据和消息历史存入按租户、用户、会话分区的存储，MCP 凭证由服务端按请求注入，不能由前端或模型传入。用 SSE/WebSocket 推送流式结果，并通过分布式锁或版本号避免同一会话并发写乱。

**差距在哪**：新手只会“多配几个地址”，高手能讲清命名空间、能力发现、动态披露、身份传递和 Server 端二次鉴权。面试官考的是多 MCP 场景的协议与安全边界。

---

## Q：Agent 中 Skill 与 Tool 的职责边界和选型标准是什么？

> 来源：[字节数据中台Agent全栈面经](https://www.nowcoder.com/feed/main/detail/fe77496948f74b4091ab4bb6e8156c8b)；[百度 AIGC 多模态智能体算法工程师二面](https://www.nowcoder.com/feed/main/detail/2d033fd6daa04e2aaad2282b75531bbc)；[海康威视 9.12 Agent开发 线下一面](https://www.nowcoder.com/feed/main/detail/d9ffae547f2049eca64e49e0085701bf)；[字节跳动 后端 Agent 一面](https://www.nowcoder.com/feed/main/detail/6f9d862d77ec4284a05d07d3ec3cc92e)

**新手答**：“Skill 更适合描述可复用的流程和知识，Tool 更适合执行具体动作或调用外部系统。”

**高手答**：

Skill 是可组合、可复用的行为规范或流程，通常包含目标、步骤、提示模板、领域知识和判断规则，本身不一定直接产生外部副作用；Tool 是模型可调用的明确接口，负责查询数据、写文件、发请求或执行计算，并应定义参数、返回值、权限和错误。选型时看能力是否需要实时数据、确定性执行和外部副作用：偏知识与流程编排用 Skill，必须访问系统或完成动作则用 Tool。工程上要限制权限、校验参数、设置超时，处理重试、幂等和部分失败；用离线用例、工具调用日志、成功率与人工抽检验证效果。Skill 过大难维护，Tool 过多会增加选择歧义和攻击面。

**追问补充**：业务 Harness 可理解为包裹 Agent 运行的工程化外壳，统一提供上下文注入、流程编排、权限隔离、观测、评测、重试和人工接管；Skill 是其中可复用的行为能力，Tool 是被调用的执行接口。判断是否使用过时，应说明接入了哪些治理能力，并用调用日志、失败回放和权限测试验证。

**差距在哪**：浅层回答只给出“流程对 Skill、动作对 Tool”的定义，面试官还会考察接口边界、权限与副作用、失败重试、幂等性及如何通过调用评测验证选型。

---

## Q：MCP 返回结果支不支持流式？

> 来源：淘天/AI Agent一面

**新手答**：“应该支持吧，MCP 用了 SSE。”

**高手答**：

需要区分**传输层的流式**和**工具结果的流式**——这是两件不同的事。

**传输层**：MCP 支持 SSE（Server-Sent Events）作为传输方式，通信管道本身是流式的。

**工具调用结果（tool result）**：在当前 MCP 规范中，`tools/call` 的返回是**一次性返回完整结果**，不支持 partial result 流式推送。

**为什么这么设计**：

模型需要完整的工具返回结果才能继续推理。如果工具结果是流式的（比如只返回了前半段），模型可能“看到一半就开始生成”，导致基于不完整信息做出错误判断。这是一个**正确性 vs 体验**的设计取舍——MCP 选择了正确性。

**长耗时工具的变通方案**：

| 方案 | 原理 | 适用场景 |
|------|------|---------|
| 分阶段工具调用 | 把一个大任务拆成多个独立 tool call，每个阶段独立返回 | 可拆分的多步骤任务 |
| Progress Notification | MCP 的 `notifications/progress` 通知前端执行进度（百分比/状态） | 用户需要知道“还在跑” |
| 异步模式 | 工具立即返回 `task_id`，后续轮次用另一个工具查询结果 | 执行时间 >30s 的任务 |
| Streamable HTTP | 2025 年新增的传输方式，支持更灵活的流式通信 | 远程服务场景 |

**差距在哪**：新手把“传输层支持 SSE”等同于“工具结果支持流式”——混淆了两个层次。高手能区分传输层流式和应用层流式，理解 MCP 为什么选择一次性返回，以及实际项目中如何用变通方案解决长耗时问题。面试官想看你是否真正用过 MCP、理解协议设计背后的取舍。

---

## Q：跨平台工具授权即将过期时，Agent 如何调整调用顺序并安全续权？

> 来源：TikTok Agent 工程师面试（2026-08-18）；本轮追问：TikTok账号的私信/评论如何做托管？（[本轮追问](https://www.nowcoder.com/discuss/926539013991796736)）；本轮追问：Lease 过期后怎么办？（[快手大模型agent研发一面](https://www.nowcoder.com/discuss/932315325276618752)）

**新手答**：“Token 快过期就刷新，然后继续调用。”

**高手答**：规划器要把授权有效期、scope、刷新能力和副作用纳入工具元数据。先执行强依赖且耗时可控的授权步骤；不足以覆盖剩余链路时，在调用前续权或暂停请求用户确认。刷新凭据只由工具网关持有，模型不接触秘密；续权失败后不得重放已完成副作用，需根据 checkpoint 查询状态、换只读方案或转人工。


Lease 已过期时立即禁止领取新步骤和新的有副作用调用，保留当前状态并尝试由授权网关续租；续租成功后用新 fencing token 恢复。续租失败则标记任务暂停，查询在途调用结果，确认未产生副作用后再重试或转人工，避免旧租约继续执行。

**差距在哪**：新手只处理 HTTP 401，高手把授权生命周期放进任务规划和恢复协议。

---

## Q：MCP 工具治理为什么需要审计？应该审计哪些证据？

> 来源：拓竹 AI Agent 算法一面（2026-08-18）；本轮追问：你的治理SOP是什么形式的？里面有哪些内容？（[本轮追问](https://www.nowcoder.com/feed/main/detail/595a0cb450cf45e9a47a0d32084b9099)）；本轮追问：这类 Skill 和 MCP 有哪些安全规范？如何保证安全并避免漏洞？（[快手AI全栈三面](https://www.nowcoder.com/discuss/929747739645136896)）

**新手答**：“记录谁调用了哪个 MCP 工具和参数。”

**高手答**：审计链应关联真实用户、Agent/run、Server 身份与版本、工具 schema、授权 scope、规范化参数、策略判定、结果摘要、外部副作用和审批证据。敏感内容脱敏但保留哈希与可验证引用；读写、高风险和跨租户调用使用不同保留期与告警。审计日志写入不可由模型修改的存储，并支持从业务对象反查调用链。


Skill 和 MCP 应遵循最小权限、服务端白名单、版本或签名校验及密钥隔离；对参数做 schema 校验和资源范围限制，防 SSRF、路径穿越与注入，工具运行置于沙箱，高风险写操作需人工审批，并支持审计、撤权和快速回滚。

**差距在哪**：新手做访问日志，高手建立责任归属、供应链版本和副作用证据链。

---

## Q：MCP 有哪些接入方式？分别适用于什么场景？

> 来源：[迅雷 Agent一面](https://www.nowcoder.com/discuss/932392798559432704)；[秋招-字节跳动-抖音电商-Agent开发一/二/三面](https://www.nowcoder.com/discuss/937314680270311424)；[网易互娱 AI应用开发 日常实习](https://www.nowcoder.com/feed/main/detail/683ffea1ead24f8d8539f6bab3b7b361)

**新手答**：“MCP 常见接入方式有本地 stdio 和远程 HTTP，前者适合本机工具，后者适合跨网络服务。”

**高手答**：

主要可按传输边界分为本地 stdio 与远程 Streamable HTTP。stdio 由客户端启动本地 MCP Server，通过标准输入输出传递协议消息，适合桌面应用、开发工具和需要本机文件或命令访问的场景；HTTP 适合集中部署、跨进程或跨网络调用，但必须额外处理认证、授权、超时、取消、并发、限流和网络失败。传输层负责消息分帧与请求关联，不能把它误当成业务安全边界；具体绑定、元数据和取消语义应以[Model Context Protocol 2026-07-28 Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)为准。接入验收要覆盖能力发现、参数校验、超时取消、重试幂等、断线恢复和恶意工具输入；stdio 隔离简单但扩展性有限，HTTP 更易共享运维，却扩大了暴露面。

**追问补充**：MCP 适合以标准协议暴露可发现、可调用的外部工具；CLI 适合开发机或受控环境中的一次性命令、脚本和流水线操作；Skill 更适合封装稳定的领域流程、提示词、工具编排与验收规则。可按复用性、权限边界、交互复杂度和运维成本选择，三者也可组合。

**追问补充**：MCP 的消息语义与传输绑定应分开理解：stdio 使用客户端启动进程的标准流，Streamable HTTP 向单一端点 POST 消息，响应可为 JSON 或请求级 SSE 流，也允许自定义绑定。具体消息方向与元数据规则须按协议版本实现，参见 [2026-07-28 规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)。

**差距在哪**：浅层回答只罗列 stdio 和 HTTP；深入回答还应比较进程与网络边界、消息生命周期、安全运维、失败恢复、幂等性及适用场景。


## Q：如何不用多智能体方案让 1000 个 Tools 正常工作？

> 来源：AI应用开发进阶面

**新手答**：“分层加载，只加载需要的工具。”

**高手答**：

方向对了，但“分层加载”只是一个概念，关键是**怎么实现精准的工具路由，让 1000 个工具在单 Agent 下高效工作**。

**完整分层方案**：

```mermaid
flowchart TB
    A["用户 Query"] --> B["工具索引层\n1000 个工具 × 20 token\n= 20K token 的轻量索引"]
    B --> C["意图路由层\nEmbedding 相似度 + 规则\n选出 Top-5 候选"]
    C --> D["Schema 按需加载\n只把 Top-5 的完整 Schema\n注入上下文（5×400=2K token）"]
    D --> E["模型决策\n从 5 个工具中选择\n并填充参数"]
```

**六层工程设计**：

1. **工具索引层**：所有工具只保留 `name + 一句话描述`（每个约 20 token），1000 个共 20K token，能塞进上下文作为“工具目录”

2. **意图路由**：用户 query → 轻量分类器（可以是 embedding 相似度 + 规则）→ 选出 Top-5 候选工具。这步不用大模型，延迟 <50ms

3. **Schema 按需加载**：只把 Top-5 的完整 JSON Schema 注入上下文（5 × 400 = 2000 token），而非全量 1000 个工具的 Schema

4. **工具分域**：按业务领域（订单/支付/物流/用户）建索引，路由先确定领域再在域内选工具，两级漏斗大幅缩小搜索空间

5. **工具别名 + 语义增强**：给每个工具补充 synonyms 和 example queries（“查快递” → 物流查询工具），提升路由命中率

6. **缓存热点工具**：统计调用频次，Top-20 热点工具常驻 system prompt，覆盖 80% 的日常请求

**关键指标**：

| 指标 | 目标值 | 意义 |
|------|--------|------|
| 路由准确率 | > 95% | Top-5 中包含正确工具的比例 |
| 上下文节省 | > 90% | 相比全量加载节省的 token |
| 路由延迟 | < 100ms | 不能让路由成为瓶颈 |
| 冷门工具召回率 | > 85% | 低频工具不能被热门工具挤掉 |

**差距在哪**：新手只说了“分层加载”的概念。高手给出了从索引层、路由层、加载层、分域策略、语义增强到热点缓存的完整六层方案，且有量化指标。面试官考的是在单 Agent 限制下如何用工程手段解决规模问题——不是所有问题都需要 multi-agent。

---

## Q：当治理规则需要修改服务代码时，如何安全落地？

> 来源：[9.10 虾皮二面](https://www.nowcoder.com/feed/main/detail/595a0cb450cf45e9a47a0d32084b9099)

**新手答**：先定位受影响代码，再自动生成补丁并经过测试和人工审核，最后灰度发布。

**高手答**：

把规则执行拆成扫描、修复建议、补丁生成、验证、审批和发布。AST 或类型分析用于精确定位；补丁必须在隔离 worktree 编译、单测和静态检查，生成 diff 与风险说明。高风险变更默认只给建议，低风险可自动合并；用 feature flag 灰度，记录规则版本、责任人和回滚点。

**差距在哪**：考察自动修复的权限边界、验证闭环和可回滚性。

---


## Q：工具调用结果如何在 Agent 工作流中直接传递？什么情况下需要 LLM 参与中转？

> 来源：[字节 aime 一面 9.10](https://www.nowcoder.com/feed/main/detail/ed5e9d17f26e489da94afbf1241b885e)

**新手答**：“如果工具输出格式明确且下一个工具能直接消费，就应在工作流中传递，只有需要理解或决策时才让 LLM 介入。”

**高手答**：

工具直传适用于确定性的工作流：上游返回带版本的结构化结果，下游按 schema 读取字段，编排器负责校验、路由、重试和错误传播。这样可减少延迟、成本和模型幻觉，也更容易审计与重放。LLM 介入的场景是需要语义判断、规划下一步、从非结构化文本提取信息，或在多个工具能力间做不确定选择；但其输出必须经过 schema、权限和业务规则校验，不能直接成为高风险写操作。工程上要限制载荷大小，避免把密钥和无关数据传递给模型，保留来源、版本和关联 ID，并设计超时、幂等、部分失败与人工接管。验证可用固定工作流回放、契约测试和故障注入；确定性优先，灵活性只在有收益处引入。

**差距在哪**：浅层只把 LLM 当作工具链中转，深入回答会区分确定性数据流与语义决策，进一步覆盖 schema、权限、幂等、失败恢复、可审计性和成本延迟权衡。

---


## Q：Agent 的云端工具和本地工具有什么区别？分别适用于什么场景？

> 来源：[深度赋智 Agent 算法 / 开发二面](https://www.nowcoder.com/discuss/948319558106968064)

**新手答**：“本地工具直接访问当前设备，云端工具通过服务提供能力，选择时要看数据、权限和运行成本。”

**高手答**：

先区分部署位置、调用协议和信任边界，三者不能混为一谈。本地工具通常运行在用户机器或工作区附近，适合编辑仓库、访问设备及离线任务，但也更靠近本地凭证和文件；云端工具便于集中部署、弹性资源和协作，却增加网络、租户隔离及数据出域要求。[MCP传输规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)同时定义子进程stdio与Streamable HTTP，但协议形态本身不自动证明工具安全或部署位置。

我的工程选择是先列工具所需数据、网络、算力、身份和副作用，再决定在哪里执行。可采用本地薄代理访问受限文件，云端承担长任务，但每次传输都要裁剪数据、限定授权，并处理断网、取消和结果回写。统一接口保留实际执行后端、超时、错误和幂等信息，不抹平能力差异。验收应测试凭证过期、网络中断、跨租户与本地路径越界；本地不天然私密，云端也不必然不安全，关键是实际权限与证据。

**差距在哪**：不能仅比较“速度和成本”，还要区分位置、协议与信任域，并说明访问控制、断网和副作用恢复。

---

## Q：如何为 macOS、Windows 和 Linux 设计显式选择执行环境的 Shell 工具？

> 来源：[蚂蚁 Agent 一面](https://www.nowcoder.com/feed/main/detail/3b05460868c7429193e93f8d09f62794)

**新手答**：“按操作系统改命令和路径，Windows 上换成 PowerShell。”

**高手答**：

先探测 OS、原生或 WSL 环境、可用 Shell 和可执行文件，再显式绑定后端、cwd 与编码。Windows 可能用 PowerShell、Git Bash 或 WSL，不能假设都有 Bash；这些环境也不能混用路径和权限语义（[官方 Windows 环境说明](https://code.claude.com/docs/en/setup#set-up-on-windows)）。

普通命令优先用 program 与 argv 列表直接启动，避免拼接 Shell 字符串；需要管道、重定向或变量展开时，才显式选择 Shell 并按其规则转义。这与官方区分的 [exec form / shell form](https://code.claude.com/docs/en/hooks#exec-form-and-shell-form) 一致，但该文档的具体字段只属于 Hook 契约。PowerShell 管道可传对象，不能当作 Bash 文本管道直接移植（[管道说明](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines)）。

适配层统一返回退出码、stdout、stderr，并区分启动失败、超时和取消；管道各段失败也要可见。回归覆盖中文与空格路径、参数特殊字符、编码换行、失败退出和取消；同时校验路径作用域、权限与副作用，不能把退出码为零当作任务验收。

**差距在哪**：新手只替换命令语法，高手把执行环境、输入输出契约和验证矩阵说清，并保留各后端的权限与安全边界。

---

## Q：Codex 的 apply_patch 与字符串编辑工具在输入契约、上下文匹配和失败处理上有什么区别？

> 来源：[深度赋智 Agent 算法 / 开发二面](https://www.nowcoder.com/discuss/948319558106968064)

**新手答**：“apply_patch 按补丁修改文件，edit 替换字符串；修改多时用补丁。”

**高手答**：

先明确 edit 的具体接口。字符串编辑通常接收 old_text/new_text，是否要求唯一、只换首处或允许全量替换，必须查工具契约。Codex CLI 的 apply_patch 接收带文件操作、上下文和增删行的补丁文本，可描述多文件修改，属于文本编辑机制（[官方工具定义](https://github.com/openai/codex/blob/0768988e5563dd78a6802be5bdffc9cc3eceee09/codex-rs/core/src/tools/handlers/apply_patch_spec.rs#L9)）。

补丁也有匹配歧义：所核验 CLI 实现从精确到宽松分层匹配，每层可取搜索起点后的首处命中，没有全文件唯一性检查（[匹配实现](https://github.com/openai/codex/blob/0768988e5563dd78a6802be5bdffc9cc3eceee09/codex-rs/apply-patch/src/seek_sequence.rs#L35)）。这一行为不能推广到所有客户端。

定位明确的小替换可用字符串编辑；多处修改可用补丁。执行前重读文件，把上下文扩到函数名和相邻代码，区分重复块；自建工具可校验预期匹配数。不匹配就重新读取并生成，不能盲目全量替换。执行后检查位置、diff 和相关回归，工具成功不等于改对了。

**差距在哪**：新手只区分输入形式，高手会说明匹配歧义、实现边界，以及如何验证文件改到了预期位置。

## 这类题的答题模式

工具管理题的核心是**防御性思维**：

```text
1. 不信任模型的输出——总会有瞎传参数的时候
2. 分层防御——Prompt 引导 + 格式校验 + 业务兜底
3. 大规模工具管理用检索思路——召回 + 排序，不要全塞给模型
4. 每一层都要有明确的兜底策略
```

面试官听到“加强 Prompt”就知道你只在 Demo 层面做过。听到 Pydantic 校验、业务接口校验、工具向量库检索，才会觉得你做过真实系统。

下一篇建议继续看：

- [容错与鲁棒性：超时、报错、误操作的工程化处理](../03-fault-tolerance/index.html)
