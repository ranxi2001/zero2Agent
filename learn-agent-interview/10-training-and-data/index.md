---
layout: default
title: 训练、数据与模型优化：从数据清洗到 LoRA
description: Agent 训练数据、微调方法、对齐算法与底层优化的面试题拆解
eyebrow: Agent 面试通关 / 10
---

# 训练、数据与模型优化：从数据清洗到 LoRA

Agent 岗位面试不只考“会不会用 Agent”，还考**“Agent 背后的模型是怎么训出来的”**。数据怎么洗、训练集怎么构造、微调用什么方法、对齐算法怎么选——这些问题考的是你对 Agent 全链路的理解深度。

---


## 数据工程与清洗

### Q：预训练数据清洗方法？

> 来源：阿里 AI Agent 开发一面【[MiniMax - 大模型算法岗（后训练 / SFT / RL 方向，独角兽）](https://www.nowcoder.com/discuss/925527528259743744)追问：数据清洗时，你如何筛选低质量样本？用过哪些启发式规则或模型过滤？】【[MiniMax - 大模型算法岗（后训练 / SFT / RL）](https://www.nowcoder.com/discuss/926272883872075776)追问：低质数据筛选的启发式规则或模型过滤方法？】；[本轮来源](https://www.nowcoder.com/discuss/928253581973553152)；本轮追问：ASR 清洗主要解决什么问题？具体有哪些清洗方式？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：在RAG数据清洗中，为什么选择使用SimHash + 汉明距离，为什么这么设置数值？（[本轮追问](https://www.nowcoder.com/feed/main/detail/1c1b97aa3ccb4b2a915eeed85d01107a)）；[本轮来源](https://www.nowcoder.com/feed/main/detail/2981f94b70954a38bd30804a7a3071af)；本轮追问：大模型数据清洗和数据集构建是如何进行的？（[华为 一面 车BU 多模态大模型 AI算法工程师](https://www.nowcoder.com/feed/main/detail/3f64d287fcab43979808e9441d130ef0)）；本轮追问：来源链接如何筛选，是否做聚类？（[快手电商大模型应用开发一面（已offer）](https://www.nowcoder.com/feed/main/detail/acc9c99b46e7489386bab12b47b56c11)）；本轮追问：数据漏斗是怎么做的？数据存储介质用的是什么？筛选过滤方案是什么？（[(秋招) 9.16 字节中交广 - 交易与广告业务 - AI全栈开发工程师](https://www.nowcoder.com/discuss/932587389027962880)）；[合肥某头部企业软件开发实习生面试问题汇总（时长1个小时）](https://www.nowcoder.com/feed/main/detail/d2c3a96201704d98b060db827c0ca808)；[美团 正式批 二面 自动驾驶算法工程师](https://www.nowcoder.com/feed/main/detail/e8d80550c54142998826415f0de258a0)；[10.12字节推荐算法实习](https://www.nowcoder.com/feed/main/detail/b1c21204dc174dab82206bb3a2f94902)；[蚂蚁 智能体一面](https://www.nowcoder.com/feed/main/detail/9348f95402fc4d598b076417a994df0f)；[秋招 淘天 AI Agent / 大模型应用研发 二面](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50)

**新手答**：“去重，过滤脏数据。”

**高手答**：

预训练数据清洗要解决三类问题：

| 类型 | 典型表现 |
|------|---------|
| 脏数据 | 乱码、HTML 残留、脚本片段、异常符号、错误编码 |
| 重复数据 | 完全重复、近重复 |
| 低质量数据 | 广告、灌水、模板文、机器翻译残片、拼接错乱文本 |

处理流程分三步递进：

1. **规则清洗**：去标签、过滤控制字符、长度约束、语言检测
2. **质量过滤**：困惑度过滤、分类器识别垃圾文本、关键词规则
3. **去重**：MinHash、SimHash、LSH 做近重复检测

真正影响模型上限的，很多时候不是模型结构，而是预训练数据质量。


数据集构建还需补充：先按来源采集并统一格式，保留文档元数据；再按质量、语言、领域和任务类型分层抽样，划分训练、验证、测试集，避免同源近重复跨集合泄漏；最后通过人工抽检、质量分布和下游评测闭环校验，迭代清洗规则与采样比例。


来源筛选先看授权与合规、来源信誉、更新频率、语言领域覆盖和可追溯元数据，再按域名、文档或段落聚类，控制单一来源占比并发现近重复。数据漏斗可分为原始层、清洗层、去重质检层和发布层：原文及元数据存对象存储，清洗结果存列式文件或数据表，索引与统计信息入数据库。每层记录过滤原因、保留率和抽样复核结果。

**追问补充**：PB 级数据应以清单和元数据驱动分布式批处理：音频校验时长、采样率和静音，视频检查码率、帧损坏，图像检查分辨率、模糊和重复；对人名、人脸、声纹等做脱敏或删除。用感知哈希、ASR 文本和向量近重去重，并按质量、来源和领域统计。将真实数据与样本比较字段分布、长度、类别占比及嵌入空间距离，再用覆盖率和下游评测验证接近程度。

**追问补充**：ASR 文本清洗若采用编辑标签，要先把识别结果与经核验文本对齐，明确保留、删除、替换及插入的表示方式。人工金标可结合规则或教师模型生成候选标签，但伪标签必须抽检，不能假定某个规模的数据全部来自某种途径。数据按来源划分，避免相同音频或近重复文本进入训练与评测两侧。

**追问补充**：清洗 Agent 轨迹时还要按会话解析消息、工具调用、观察结果和最终答案，校验 JSON、参数与调用顺序，过滤超时、重复、截断、无效工具结果及未解决任务；按任务去重并隔离同源轨迹，保留失败原因和质量标签，抽检后再用于训练。

**差距在哪**：新手只说了两个词。高手按“规则→统计→算法”的层次把清洗逻辑讲清楚了。面试官考的是你有没有处理过大规模数据的经验。

---

### Q：自动标注系统的主要难点是什么？如何设计模型预标注、置信度分流和人工复核闭环？

> 来源：[字节 Seed 具身数据一面](https://www.nowcoder.com/feed/main/detail/657dfac8ca5c49f28492a1110b95f7cd)【[百度具身研发一面](https://www.nowcoder.com/feed/main/detail/258695ecdfbb464790fc8ae55c9f1661)追问：标注相关，有做过自动化标注吗？】；本轮追问：为什么把置信度阈值设为 0.8？（[本轮追问](https://www.nowcoder.com/feed/main/detail/14fe3975c0464b02bb58b24be1b63a21)）；本轮追问：整个训练是开环还是闭环？（[本轮追问](https://www.nowcoder.com/feed/main/detail/2981f94b70954a38bd30804a7a3071af)）；本轮追问：置信度低会进行重试，如果重试后置信度还是很低，有没有做什么方案解决这个问题？（[本轮追问](https://www.nowcoder.com/feed/main/detail/8f0f005a1f7a48958ac5f07bea3c5d88)）；本轮追问：如何降低自动化扫描产生的误报？安全场景中漏报和误报哪个更严重？（[本轮追问](https://www.nowcoder.com/feed/main/detail/c639e7ea920b49b1834839f2a090809e)）；[经纬恒润ai应用开发一面面经](https://www.nowcoder.com/feed/main/detail/32d60ac358504e86aab2d634a15b996b)；[秋招-字节跳动-抖音电商-Agent开发一/二/三面](https://www.nowcoder.com/discuss/937314680270311424)；[10.21小红书一面面经](https://www.nowcoder.com/feed/main/detail/bab2ccabb366403492901c712278329e)

**新手答**：“让大模型先标，低置信度的交给人工。”

**高手答**：

难点不只是准确率，而是**置信度未校准、错误具有相关性、分布持续变化**。模型可能对系统性错误非常自信，只审低置信样本会把最危险的错误直接放行。

生产闭环应这样拆：

1. 先按版本化 schema 做规则校验和模型预标注，保存模型、Prompt、输入和候选标签版本。
2. 用校准集把分数转成可解释风险；高风险或高业务成本样本强制人工，中间区间多人复核，低风险区也保留随机抽检。
3. 植入金标样本和重叠样本，区分模型错误、标注员漂移和规范歧义；分歧进入仲裁队列，不能用多数票静默覆盖。
4. 人工修正回流时保留原预测与原因码，按错误簇选下一轮主动学习样本，避免只重复采最容易的数据。
5. 上线后监控输入分布、分标签通过率、抽检错误率和下游任务指标；漂移后先降级到人工，不自动放宽阈值。

关键原则是“模型提速，人工定义事实边界”。自动标注输出是候选，不是天然 ground truth。

**追问补充**：正确答案应由领域专家或业务负责人定义标签边界、标注规范和仲裁规则；经过培训的标注员按规范独立标注，关键样本设置双人或多人重叠标注，并用金标样本检查质量。分歧进入专家仲裁，记录修改原因和规范版本，持续根据一致性与抽检结果修订指南。

**差距在哪**：新手只有一个阈值，高手能设计带版本、校准、随机审计、仲裁和漂移回退的质量系统。

---


### Q：构造数据集遇到过什么难点，怎么解决？

> 来源：腾讯AI应用开发【CVTE AI应用工程师一面追问：合成数据集质量达不到预期怎么办】【[字节 Seed 具身数据一面](https://www.nowcoder.com/feed/main/detail/657dfac8ca5c49f28492a1110b95f7cd)追问：标注一致性与自动质检】【[Momenta 大模型算法工程师一面](https://www.nowcoder.com/feed/main/detail/f7518c865e07491cb1518d288698813c)追问：长尾样本对齐】；本轮追问：微调任务的训练数据集如何筛选、构造和扩充生成？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；本轮追问：如果让你做“自动驾驶数据挖掘”，怎么用大模型？（[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)）

**新手答**：“数据不够，就多标一些。”

**高手答**：

最大的问题不是数据不够，而是**数据不真实**。

人工构造的数据常常太标准——用户表达很整齐，参数给得很全，工具永远成功。结果上线之后用户一句话没说全，模型就不会了。

三个核心难点和解法：

**难点一：数据不真实**
→ 把真实线上 query 引进来，按意图、复杂度、缺参情况、歧义情况分桶，然后做针对性补齐

**难点二：标注不一致**
→ 同一种问题不同人可能给出不同工具路径，所以需要**先统一 schema 和决策标准**，再开始标注

不要只用一个总一致率掩盖问题。先按标签、任务阶段和难度切片，在一部分样本上做多人重叠标注；把“口径不清”“确有多解”“标注错误”分开，再用金标样本、仲裁记录和规则版本回写标注规范。Kappa 一类指标可以辅助观察，但类别极不均衡时必须同时看分标签混淆和原始分歧样本。

**难点三：长尾样本太少**
→ 靠模板改写、对抗生成和人工补充边界案例，把最容易出事故的地方优先补上

长尾治理要先定义业务切片，而不是把所有低频样本简单过采样。对每个 tail slice 记录覆盖率、错误成本和来源，结合真实失败、受约束合成和人工补标扩充；训练时再比较重采样、样本权重和课程顺序。验收必须同时看整体指标与 tail-slice 指标，防止平均分上升但高风险长尾退化。


自动驾驶数据挖掘可让大模型对日志、文本或多模态片段做场景摘要、事件分类、相似聚类和异常初筛，重点发现长尾与冲突样本；再用规则、传感器信号和人工抽检复核，沉淀为可追溯标签，避免直接把模型输出当金标。

**差距在哪**：新手以为问题是“量不够”。高手知道问题是“质不真”。面试官想听的是你真实踩过的坑。

---

### Q：SFT 数据字段如何映射？instruction 与 input 重叠时如何定义清洗和拼接契约？

> 来源：[大方云图研发实习一面](https://www.nowcoder.com/feed/main/detail/a9a40feb4e1e4d0ca7c3f8c3ba67d487)【[阶跃星辰（Stepfun）- 大模型算法岗（Post-train）](https://www.nowcoder.com/discuss/926273007276814336)追问：SFT 数据中指令与输入字段重叠的处理？】

**新手答**：“把 instruction、input 和 output 拼成一段文本；重复内容去掉即可。”

**高手答**：

先定义一种**规范样本**，再适配外部字段。内部可以统一为 `messages`，也可以统一为 `prompt/completion`，但必须保留 `sample_id`、来源、数据版本和任务类型。字段映射是确定性 ETL，不能让训练脚本现场猜语义。

`instruction` 与 `input` 重叠时先判断角色：

- `instruction` 是稳定任务要求，`input` 是本次实例数据：即使词面重复，也应保留角色边界；
- `instruction` 已经完整内嵌实例数据：规范化后清空 `input`，避免重复喂两遍；
- 两者局部冲突：进入隔离/人工规则，不按“后字段覆盖前字段”处理；
- 多轮数据：转为带 `role` 的消息，不能把历史轮次压成一个无结构字符串。

[TRL 当前 SFTTrainer 文档](https://huggingface.co/docs/trl/sft_trainer)区分 standard/conversational、language-modeling/prompt-completion 数据，并分别支持 completion-only 与 assistant-only loss。工程上应先用目标模型的 chat template 渲染，再检查 BOS/EOS、角色标记、截断和 loss mask；`assistant_only_loss` 还依赖 chat template 正确提供 generation 标记。

Packing 不是天然的样本隔离保证。应结合 TRL 的[内存优化说明](https://huggingface.co/docs/trl/reducing_memory_usage)验证 packing strategy、样本边界和 attention/loss mask：`wrapped` 会把无关样本拼入同一序列，padding-free 模式也需要兼容的注意力实现；若边界或 mask 配错，后一个样本就可能读取前一个样本或继承错误标签区域。

发布前对固定样本做渲染快照、token 级 decode 回放和 hash 归档。否则同一份 JSONL 换 Tokenizer 或模板后，实际训练目标已经变了却无法追踪。

**差距在哪**：新手把字段映射当字符串拼接，高手把它当版本化的数据契约，并能解释角色、模板、截断和 loss 区域。

---

### Q：训练数据标注粒度应该越细越好还是按任务适配？如何权衡成本、信息量和泛化？

> 来源：[字节 Seed 具身数据一面](https://www.nowcoder.com/feed/main/detail/657dfac8ca5c49f28492a1110b95f7cd)

**新手答**：“越细越好，细粒度标签包含的信息更多。”

**高手答**：

粒度不是越细越好，而要与**模型的决策单元和评测单元**对齐。具身数据可以按 Episode、子任务、动作段或 Frame 标；客服数据可以按会话、Turn、意图或槽位标。粒度过粗会把多个决策混成一个标签，定位不了失败步骤；粒度过细则增加成本和歧义，还可能让模型只学局部动作，丢失长程目标。

我会先定义分层 schema：

```text
任务层：目标、成功条件、风险等级
阶段层：子任务、开始/结束边界、依赖关系
动作层：动作、参数、Observation、结果
帧层：时间戳、传感器状态、质量标记
```

然后用小规模试标比较三件事：标注员一致性、下游指标增益、单位样本成本。只有更细标签能稳定提升错误归因、策略学习或关键切片指标时才保留；否则让细粒度数据作为派生视图，而不是主事实源。[LeRobotDataset v3](https://huggingface.co/docs/lerobot/lerobot-dataset-v3)把多模态时序数据、Episode 边界和检索元数据分开，正好说明“存储粒度”和“训练采样粒度”可以解耦，但这只是公开格式示例，不是通用最优答案。

**差距在哪**：新手把标签数量当信息量，高手会从学习目标、边界歧义、标注成本和分层复用判断粒度。

---

### Q：Agent 工具调用怎么训练？训练集该包含什么？数据怎么来？

> 来源：阿里 AI Agent 开发一面

**新手答**：“找一些工具调用的例子做微调。”

**高手答**：

训练集至少要覆盖**三类样本**：

1. **该调用工具的**——正样本
2. **不该调用工具的**——只教“会调用”不够，还得教“什么时候不要调”
3. **多工具串并联调用的**——复杂场景下的编排能力

数据来源一般有**四种**：

| 来源 | 做法 | 特点 |
|------|------|------|
| 人工标注轨迹 | 问题 → 思考 → 工具选择 → 参数 → 结果，整合成监督样本 | 质量高，成本大 |
| 线上日志回放 | 从高质量人工操作或已有系统中抽取工具调用链 | 真实，但需清洗 |
| 规则合成数据 | 用模板生成标准调用样本 | 量大，但多样性差 |
| 模型自举 | 用强模型生成轨迹，再人工检验修正 | 扩量快，需质检 |

真正关键的是**负样本和边界样本**——参数缺失、工具返回空、多个工具都可用但优先级不一……这些不补，模型上线很容易乱调。

**差距在哪**：新手只想到了正样本。高手覆盖了正/负/复杂三类样本和四种数据来源。面试官考的是你理不理解模型是怎么学会使用工具的。

---

## 微调与对齐训练

### Q：DPO、PPO、GRPO 的区别和优缺点？

> 来源：阿里 AI Agent 开发一面 / 腾讯 AI 应用开发 / 字节 Agent 实习二面 【阿里国际一面追问：重要性采样在策略差异大时失效 + GRPO vs PPO KL散度区别】；[快手广告大模型一面](https://www.nowcoder.com/discuss/923996140154953728)【[MiniMax - 大模型算法岗（后训练 / SFT / RL 方向，独角兽）](https://www.nowcoder.com/discuss/925527528259743744)追问：GRPO 和 DPO 在代码实现上的区别是什么？】【[阶跃星辰（Stepfun）- 大模型算法岗（Post-train）](https://www.nowcoder.com/discuss/926273007276814336)追问：PPO vs GRPO 优劣势？】【[8.13 百度一面挂 百度多模态算法工程师-北京](https://www.nowcoder.com/discuss/926467109717118976)追问：PPO 和 GRPO 的区别是什么？】；本轮追问：DPO、PPO、GRPO和RLHF之间有什么区别？（[本轮追问](https://www.nowcoder.com/discuss/926463586325495808)）；本轮追问：从强化学习中的 reward 最大化，到 DPO 中的 chosen / rejected 偏好对，中间进行了什么转换？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：PPO、GRPO、DAPO有什么区别？各自的优缺点是什么？ / DPO损失函数是什么？ / PPO中的四个模型分别是什么？ / DAPO和GSPO是什么？它们属于GRPO的哪些变体？ / PPO里value model或critic的作用是什么？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；本轮追问：你在大模型项目中为何选择或舍弃强化学习？PPO、DPO、GRPO分别适用什么场景？（[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)）；本轮追问：DPO 为什么可以不使用显式 Reward Model？ / DPO 为什么通常被称为离线偏好优化？ / PPO 为什么属于 on-policy 方法？ / GRPO 与 PPO 相比省去了什么，又增加了什么成本？ / 你能写出 DPO 的损失函数吗？ / 你能写出 PPO 的目标函数或 clipping 公式吗？（[字节算法（Agent）凉经](https://www.nowcoder.com/feed/main/detail/6d80836574e647d39eb9842dc4131ace)）；本轮追问：SAPO和DPO的区别是什么？（[9.14日美团多模态生成大模型二面](https://www.nowcoder.com/discuss/930520072370606080)）；本轮追问：PPO、GRPO、DPO算法的原理是什么？（[华为 一面 车BU 多模态大模型 AI算法工程师](https://www.nowcoder.com/feed/main/detail/3f64d287fcab43979808e9441d130ef0)）；[9.18快手可灵策略梯度岗一面](https://www.nowcoder.com/discuss/933402920173699072)；[小红书广告交易算法日常实习面经](https://www.nowcoder.com/feed/main/detail/e91bea35822a44cda5192ea9c5efea0d)；本轮追问：RLHF和DPO是什么? / DPO的loss是什么? / 项目在RLHF层面的优化方向（[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)）；[9.18号合合信息多模态大模型算法研究员-一面](https://www.nowcoder.com/discuss/933406132259868672)；[海底捞AI工程师实习生一面](https://www.nowcoder.com/feed/main/detail/17ac832a4f644705a52b007f351bd485)；[10.20日快手多模态大模型算法工程师一面](https://www.nowcoder.com/discuss/942532364704534528)；[零一万物 知识图谱算法实习生一面](https://www.nowcoder.com/feed/main/detail/de81855bb25447bda52e11fe4d6af61d)；[滴滴企业级算法实习生 一面](https://www.nowcoder.com/feed/main/detail/ea411234bf9f4e129eb5b8711861d6a3)；[华为 线下技术面试](https://www.nowcoder.com/feed/main/detail/db120ae0156249078ffd635bd66f3772)；[深度赋智 Agent 算法 / 开发一面](https://www.nowcoder.com/discuss/947993571775242240)；[字节跳动 Data 广告部门一面](https://www.nowcoder.com/discuss/944237470399332352)；[海尔 Agent 系统工程师 一面](https://www.nowcoder.com/discuss/949356321336205312)；[秋招 淘天 AI Agent / 大模型应用研发 二面](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50)；[面壁智能大模型评测算法实习二面](https://www.nowcoder.com/feed/main/detail/1cee5bf1915d42f091054916b4022650)；[面壁智能大模型评测算法实习一面](https://www.nowcoder.com/discuss/954395043299590144)；[天娱数科算法工程师一面](https://www.nowcoder.com/feed/main/detail/f2c669157ef04a088d4b384798106a4f)

**新手答**：“都是对齐方法，PPO 用 RL，DPO 不用。”

**高手答**：

先说大背景：强化学习在大模型中的核心应用是**对齐（Alignment）**——让模型从“能生成”变成“生成得好”。经典路线是 RLHF（Reinforcement Learning from Human Feedback），即先用人类偏好数据训练一个 Reward Model，再用 RL 算法（如 PPO）优化策略模型。后来 DPO、GRPO 分别从不同角度简化了这条路线。

三者都是大模型对齐的训练方法，核心区别在于**奖励信号的来源、数据形态和工程复杂度**：

| 维度 | PPO | DPO | GRPO |
|------|-----|-----|------|
| 训练范式 | 在线强化学习 | 离线偏好优化 | 在线组相对优化 |
| 是否需要 Reward Model | 是（单独训练） | 否（隐式从偏好中学） | 否（组内相对奖励） |
| 是否需要 Critic | 是（Actor-Critic） | 否 | 否 |
| 数据需求 | 实时采样 | 离线偏好对数据 | 实时采样 |
| 训练复杂度 | 高（4 个模型） | 低（1 个模型） | 中（无 Critic） |

**PPO（Proximal Policy Optimization）**：
- 经典在线 RL 方法。训练时模型实时生成回答，Reward Model 打分，用打分信号更新策略
- 需要同时维护 Actor、Critic、Reward Model、Reference Model 四个模型，显存和计算开销大
- 用 clip 机制限制策略更新幅度，防止训练不稳定
- 优点：在线采样能持续探索，效果天花板高；缺点：训练复杂度高，调参困难

**DPO（Direct Preference Optimization）**：
- 核心洞察：把 Reward Model 的训练和策略优化合并成一步，直接从人类偏好对（chosen vs rejected）中学习
- 数学上证明了 DPO 的最优解和 RLHF（PPO）的最优解等价，但绕过了显式的奖励建模
- 优点：训练简单，只需要一个模型，像做 SFT 一样简单；缺点：离线方法，依赖静态偏好数据，无法在线探索

**GRPO（Group Relative Policy Optimization）**：
- DeepSeek 提出。每个 prompt 采样一组回答（比如 8 个），用组内相对排名作为奖励信号——不需要外部 Reward Model，也不需要 Critic
- 比 PPO 轻量（去掉了 Critic），比 DPO 灵活（在线采样）
- 特别适合数学、代码等有明确对错判断的场景——组内相对奖励天然支持“有标准答案”的任务

```text
PPO:  query → model → output → reward model → policy update（4 个模型）
DPO:  query → chosen/rejected pair → 直接优化（1 个模型）
GRPO: query → N 个候选 → 组内相对排序 → 优化（无 Critic）
```

**PPO vs GRPO 深度对比（高频追问）**：

以下是算法面试中围绕 PPO 和 GRPO 最常见的深度追问：

**1. 重要性采样（Importance Sampling）为什么需要？**

PPO 和 GRPO 都用旧策略 π_old 采样，用新策略 π_θ 更新。如果不做修正，旧策略的采样分布和新策略的目标分布不匹配，梯度估计有偏。重要性采样通过比率 r(θ) = π_θ(a|s) / π_old(a|s) 来修正这个偏差。

**追问：新旧策略差别很大时，重要性采样还有用吗？**

不行。当 π_θ 和 π_old 差别过大时，重要性权重 r(θ) 的方差会爆炸——个别样本的权重极大，梯度估计变得不稳定。这正是 PPO 引入 clip 机制的原因：

```text
L_clip = min(r(θ) · A, clip(r(θ), 1-ε, 1+ε) · A)
```

把 r(θ) 截断在 [1-ε, 1+ε] 范围内（通常 ε=0.2），防止单步更新跨度过大。GRPO 同样使用 clip，并额外加 KL 惩罚作为双重保险。

**2. GRPO 的 KL 散度和 PPO 的 KL 散度一样吗？**

不完全一样。

| 对比 | PPO | GRPO |
|------|-----|------|
| KL 约束方式 | 主要靠 clip 隐式约束，部分实现加 KL penalty | 显式 KL 惩罚项，直接加入 loss |
| KL 参考分布 | KL(π_θ ∥ π_old) | KL(π_θ ∥ π_ref)，π_ref 通常是 SFT 后的初始策略 |
| 作用 | 防止策略更新过快 | 防止策略偏离 SFT 基线太远（防止“忘记”对齐能力） |

关键区别：PPO 的 KL 是相邻迭代之间的约束（π_θ vs π_old），GRPO 的 KL 是和固定参考策略的约束（π_θ vs π_ref）。GRPO 的 KL 更像一个“锚”，始终拉着模型不要偏离初始对齐状态太远。

**3. On-policy vs Off-policy**

| 方法 | 类型 | 原因 |
|------|------|------|
| PPO | On-policy（但有 off-policy 近似） | 用当前策略采样，重要性采样修正后可复用少量旧数据 |
| GRPO | On-policy | 每次用当前策略 π_θ 采样 G 个响应，计算组内相对奖励 |
| DPO | Off-policy | 直接用离线偏好数据训练，不需要在线采样 |

PPO 和 GRPO 本质都是 on-policy（需要当前策略的采样），但 PPO 通过重要性采样可以在一批数据上做多个 epoch 的更新，这是一种“温和的 off-policy 近似”。GRPO 也类似。纯 off-policy 方法是 DPO——直接用预先收集的偏好数据。

**4. PPO 中 Advantages 是怎么得到的？（GAE）**

PPO 用 **GAE（Generalized Advantage Estimation）** 计算 Advantages：

```text
δ_t = r_t + γ · V(s_{t+1}) - V(s_t)          // TD 误差
A_t^GAE = Σ_{l=0}^{T-t} (γλ)^l · δ_{t+l}     // 加权求和

γ：折扣因子（通常 0.99）
λ：GAE 系数（通常 0.95），控制偏差-方差权衡
```

GAE 需要一个**价值函数 V(s)** 来计算 TD 误差——这就是 PPO 需要训练 Critic 网络的原因。GRPO 的核心创新正是**去掉了 Critic**，用组内相对排名代替，从而避免了训练一个和 Policy 同等规模的 Value Model 的巨大开销。


选型上，离线且有高质量偏好对优先 DPO；需要在线探索、可验证奖励再考虑 GRPO，PPO 适合需要独立价值估计的复杂回报但成本最高。Critic 用于估计 V(s) 并计算优势。DAPO、GSPO 都是 GRPO 变体：前者通过解耦裁剪、动态采样等改造训练，后者将重要性比率和裁剪提升到序列级；SAPO采用软自适应权重，仍需在线组采样，与离线偏好优化的 DPO 不同。


项目优化可从三方面展开：改进偏好数据覆盖和难例采样，降低标注噪声；优化奖励设计与 KL、长度等约束，监控 reward hacking；通过在线评测、人工偏好胜率、拒答率和安全性回归比较 DPO、GRPO、PPO，按成本与收益选择方案。

**追问补充**：[DPO 论文](https://arxiv.org/abs/2305.18290)从偏好对学习相对策略偏好，不意味着 DPO 会自动修复数据筛选不稳定。工程上固定筛选器版本，复核 chosen/rejected、近重复与长度偏差，对不同采样种子和数据子集做敏感性实验；与 GRPO 的比较还应控制模型、任务、数据与推理预算，不宣布普遍赢家。

**追问补充**：SFT 通常用目标回答做逐 Token 监督；DPO 使用同一输入的偏好对，优化相对参考策略的回答偏好，不能直接等同于普通 SFT。偏好数据要检查同输入可比性、排序一致性、长度偏差和数据泄漏，保留独立评测。目标定义见 [DPO 论文](https://arxiv.org/abs/2305.18290)。

**追问补充**：先确认 OPD 的具体含义。若指 On-Policy Distillation，可参照 [Thinking Machines 的实现](https://thinkingmachines.ai/blog/on-policy-distillation/)：在学生当前生成的轨迹上，利用教师逐Token对数概率提供反向KL信号。它不等同于离线偏好对DPO，也不能把任意在线偏好学习都称为OPD；监督粒度、采样与更新目标须按具体算法说明。

**追问补充**：两条轨迹必须先确认最终答案质量和任务成功条件等价；若都成功且工具结果一致，可将调用三次者作为 chosen、十二次者作为 rejected，学习减少冗余调用的偏好。但不能仅按调用次数排序，还应检查工具调用是否必要、是否因重试或复杂任务导致，并避免把质量更差的短轨迹当正例。

**差距在哪**：新手只记了“用不用 RL”这一个区别。高手从训练范式、数据形态、工程复杂度三个角度做了完整对比，且说清了每种方法的设计动机和适用场景。面试官想看的是你理解了本质差异，而不只是记了名字。

**追问：DPO 不需要在线采样的核心原因是什么？标准 DPO 训练数据长什么样？**

> 来源：阿里淘天 AI应用开发一面

**为什么 DPO 不需要在线采样**：

PPO 的训练循环是：模型生成回答 → 奖励模型打分 → 用打分信号更新策略。这个「模型生成回答」就是在线采样——每一步都要用当前策略跑一遍推理，成本极高。

DPO 的核心洞察：**奖励函数可以被隐式地表示为策略的函数**。Bradley-Terry 偏好模型告诉我们，如果已知人类偏好数据（哪个回答好、哪个差），可以直接优化策略使其对齐偏好，**绕过显式奖励模型**。数学上，DPO 把奖励建模和策略优化压缩成了一个 loss：

```text
L_DPO = -log σ(β × (log π(y_w|x)/π_ref(y_w|x) - log π(y_l|x)/π_ref(y_l|x)))
```

不需要奖励模型，不需要在线采样，只需要离线的偏好对数据。

**标准 DPO 训练数据格式**：

| 字段 | 说明 | 示例 |
|------|------|------|
| prompt | 用户输入 | 「解释量子计算的基本原理」 |
| chosen (y_w) | 人类偏好的好回答 | （准确、清晰的回答） |
| rejected (y_l) | 人类不偏好的差回答 | （含幻觉或啰嗦的回答） |

每条数据是一个三元组 (prompt, chosen, rejected)。数据质量的关键不是数量，而是 **chosen 和 rejected 之间的差距要有意义**——如果两个回答质量差不多，模型学不到有效信号。

**追问：DPO 的 chosen/rejected 数据实际怎么生成？常见的坑？**

> 来源：美团Keeta Agent开发一面

**三种生成 chosen/rejected 对的方法**：

| 方法 | 流程 | 优点 | 缺点 |
|------|------|------|------|
| 人工标注 | 标注员对同一 prompt 的多个回答排序 | 质量最高 | 成本极高，标注一致性难保证 |
| 模型自生成 + 打分 | 用模型生成 N 个回答，用奖励模型或规则打分选最好/最差 | 可大规模生产 | 打分器本身可能有偏差 |
| 拒绝采样（Rejection Sampling） | 用强模型生成 chosen，用弱模型/未对齐模型生成 rejected | 差距明确 | 强弱差距太大时，模型学到的信号太浅 |

**常见的坑**：

1. **chosen 和 rejected 差距太小**：两个回答都还行，只是措辞不同——模型学不到有意义的偏好信号，训练 loss 不下降
2. **chosen 和 rejected 差距太大**：一个完美一个胡说——模型只学会了「不要胡说」这种过于简单的信号，对细粒度质量提升没帮助
3. **标注不一致**：不同标注员对同一对数据的偏好判断不同，导致训练信号矛盾
4. **领域偏移**：通用偏好数据训练的 DPO 模型在垂直领域（如医疗）表现差——领域内「什么算好回答」的标准和通用场景不同

**最佳实践**：控制 chosen/rejected 的**质量梯度**——理想状态是 chosen 比 rejected 好一个明确的档次（如事实正确 vs 含一个事实错误），而非好太多或差不多。

---

### Q：微调方法有哪些？LoRA 和全参数微调的区别？怎么选？

> 来源：阿里 AI Agent 开发一面 / 字节 Agent 实习一面【[百度正式批：一面结束第二天就约二面了](https://www.nowcoder.com/discuss/925108144831725568)追问：你微调具体微调哪一部分，不太可能是全量微调吧？】；本轮追问：LoRA微调的原理是什么？（[华为 一面 车BU 多模态大模型 AI算法工程师](https://www.nowcoder.com/feed/main/detail/3f64d287fcab43979808e9441d130ef0)）；[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)；[零一万物 知识图谱算法实习生一面](https://www.nowcoder.com/feed/main/detail/de81855bb25447bda52e11fe4d6af61d)；[微店ai全栈一面](https://www.nowcoder.com/discuss/940646573107650560)；[滴滴企业级算法实习生 一面](https://www.nowcoder.com/feed/main/detail/ea411234bf9f4e129eb5b8711861d6a3)；[卓望 人工智能工程师 AI 面试](https://www.nowcoder.com/discuss/948185029677477888)；[快手 二面](https://www.nowcoder.com/feed/main/detail/44030be23c2e436bbdb5c21ae3eba037)；[未注明公司 AI 应用开发实习面试](https://www.nowcoder.com/feed/main/detail/637283f5b2ef4767b8458b10b930e568)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)

**新手答**：“LoRA 省显存，全参数效果好。”

**高手答**：

主流微调方法按参数更新范围分三类：

| 方法 | 原理 | 参数量 | 显存 | 适用场景 |
|------|------|--------|------|---------|
| 全参数微调 | 直接更新所有参数 | 100% | 大，需要多卡 | 需要深度改变模型行为 |
| LoRA | 在原始权重旁插入低秩矩阵，只训练新增参数 | 0.1%–1% | 小 | 领域适配、指令跟随、工具调用格式对齐 |
| QLoRA | LoRA + 4-bit 量化基座模型 | 同 LoRA | 更小（单卡 24GB 可微调 65B） | 资源受限时的首选 |
| Prefix Tuning | 在每层 Attention 前插入可训练的虚拟 token | <0.1% | 极小 | 轻量级任务适配、多租户场景 |
| Adapter | 在 FFN 层后插入小型瓶颈网络 | 1%–5% | 较小 | 多任务共享基座 |

**LoRA vs 全参数微调的核心对比**：

| 维度 | LoRA | 全参数微调 |
|------|------|-----------|
| 原理 | 在原始权重旁插入低秩矩阵，只训练新增参数 | 直接更新所有参数 |
| 参数量 | 通常只有原模型的 0.1%–1% | 100% |
| 显存 | 小，适合消费级 GPU | 大，需要多卡 |
| 训练速度 | 快 | 慢 |
| 任务切换 | 方便，换 adapter 即可 | 每个任务一个完整模型 |
| 适用场景 | 领域适配、指令跟随、工具调用格式对齐 | 需要深度改变模型行为的场景 |

LoRA 的核心优势不只是“省显存”，而是**方便任务切换和多租户部署**——同一个基座模型挂不同 adapter，就能服务不同场景。

**怎么选**：
- 数据量大（万级以上）+ 要深度改变模型行为 → 全参数微调
- 数据量中等 + 领域适配 / 格式对齐 → LoRA（当前最主流）
- 资源极度受限（单卡消费级 GPU）→ QLoRA
- 需要多任务快速切换 → LoRA / Adapter（换 adapter 不换基座）
- 只做轻量提示适配 → Prefix Tuning

**面试官追问：“你自己做过微调吗？”**

这类追问不是问“会不会写训练脚本”，而是考察你对微调全流程的工程认知。回答结构：**数据 → 方法选型 → 训练细节 → 评估**。即使没亲手做过大规模微调，也应该说清楚：用什么数据（多少条、什么格式、怎么清洗）、为什么选这个方法（LoRA vs 全参数）、训练时关注什么指标（loss 曲线、过拟合检测）、怎么评估效果（离线评测 + 在线 A/B）。

**追问补充**：实际流程通常是收集真实任务、人工高质量问答、工具调用轨迹和纠错样本，统一为指令—输入—输出格式，清洗脱敏、去重并剔除低质与评测泄漏数据，再按场景分层划分训练、验证和测试集。训练时监控损失与过拟合，最终用独立任务集评估正确性、格式遵循、拒答和泛化，而不是只看训练 loss。

**追问补充**：LoRA 冻结基座权重并训练低秩增量，但梯度仍需经过相关基座计算；它减少可训练参数及优化器开销，不会消除激活与反向计算，[LoRA 原论文](https://arxiv.org/abs/2106.09685)对此作了定义。QLoRA 在冻结的量化基座上训练适配器，见 [QLoRA 论文](https://arxiv.org/abs/2305.14314)。CPU/GPU可承担哪些环节取决于实现、规模与预算，不能把“LoRA”本身等同于必须GPU或无需显存。

**差距在哪**：新手只知道两种方法且只说了一个维度。高手把主流微调方法按参数效率做了系统对比，并给出了场景化的选型建议。面试官考的是“你理不理解微调方法的设计动机，能不能根据资源和需求做选型”。

**追问：LoRA 的 A、B 两个矩阵分别怎么初始化？逻辑推理任务的秩该偏大还是偏小？训推一体时权重 Merge 怎么做？**

> 来源：阿里淘天 AI应用开发一面（三连追问）

这三个问题串起来考的是 LoRA 从训练到部署的完整认知：

**矩阵初始化**：
- **A 矩阵**（降维矩阵）：随机高斯初始化（均值 0，方差小）
- **B 矩阵**（升维矩阵）：**零初始化**
- 为什么 B 用零初始化？因为 ΔW = BA，B=0 意味着训练开始时 ΔW=0，模型从原始预训练权重出发——保证微调初期不破坏已有能力

**秩（rank）选择**：

| 任务类型 | 推荐秩 | 原因 |
|---------|--------|------|
| 简单对话/格式调整 | r = 4~8 | 输出模式变化小，低秩足以捕获 |
| 领域知识注入 | r = 16~32 | 需要学习新知识，更新量更大 |
| 逻辑推理/数学 | r = 32~64（偏大） | 推理能力依赖多层复杂交互，低秩会欠拟合 |

逻辑推理任务秩偏大的核心原因：推理链的正确性依赖于注意力头之间精细的协作模式，这种模式的参数空间维度高，低秩近似会丢失关键信息。

**权重 Merge**：
部署时把 LoRA 分支合并回主权重：W_merged = W_original + α × B × A。合并后推理路径和原始模型完全相同——**零额外延迟**，因为不再有旁路分支。α 是 LoRA 的 scaling factor（通常 α/r）。合并是不可逆的——如果需要切换多个 LoRA 适配器，保留未合并版本。

---

### Q：给定时间序列，如何用 ML 筛选特征，再基于规则建模？

> 来源：字节一面【[OPPO 大模型算法面经](https://www.nowcoder.com/feed/main/detail/685479ec75b542bebf1156c47f1d4e88)追问：组合特征盲点】；本轮追问：特征好坏怎么判断？（[敦煌网推荐算法](https://www.nowcoder.com/feed/main/detail/915613d6a3274e87b815a85ca8002a45)）

**新手答**：“提取特征，训练模型，看 feature importance。”

**高手答**：

先把原始序列变成可学习的特征：

```text
统计特征：均值、方差、最大最小值
趋势特征：移动平均、环比
波动特征：标准差、变异系数
周期特征：傅里叶分量、周期自相关
滞后特征：lag 值、rolling lag
```

然后用 XGBoost / LightGBM / 随机森林训练，输出的关键因子整理成多条规则做线上解释。

好处是**既保留了 ML 筛特征的能力，也兼顾了规则系统的稳定和可解释**——线上跑的是规则，但因子是 ML 选出来的。

**追问：XGBoost 做特征筛选会不会漏掉组合特征？**

会。树能在后续层通过不同分裂表达交互，但单特征 importance 只是对“这个特征被怎样用于分裂”的汇总，不等于它单独有因果贡献。XGBoost [官方 API](https://xgboost.readthedocs.io/en/stable/python/python_api.html)也区分 `weight`、`gain`、`cover`、`total_gain`、`total_cover` 等口径；口径不同，排名会变，未用于分裂的特征还可能直接显示为零。

所以不能按一次 importance 排名硬删特征。我会结合领域假设构造交叉/比值/窗口组合，在按时间切分的验证集上做分组消融；再比较单特征、组合特征和原始特征组的稳定性。若某个组合只在随机切分中有效、换时间段就失效，应优先怀疑泄漏或偶然相关，而不是继续调树深。


特征好坏不能只看重要性，还要看加入后对时间外验证集的增量效果、稳定性和业务可用性。应检查是否存在未来信息泄漏、线上是否能按时获得、缺失和漂移是否可控，并通过分组消融确认贡献；若效果提升不稳定或成本过高，即使排名靠前也不应保留。

**差距在哪**：新手只说了思路没说具体特征。高手列出了五类特征且说清了 ML 和规则如何衔接。面试官考的是你能不能把 ML 和规则系统结合起来满足可解释性要求。

---

### Q：kernel 级别的优化，比如用 CUTE DSL 或手写 CUDA 做 fusion？

> 来源：阿里 AI Agent 开发一面；[1114 中信银行一面（金融科技岗-人工智能）](https://www.nowcoder.com/feed/main/detail/a14fc690213b4628b05d054765d032f3)

**新手答**：“就是把多个算子合成一个，减少开销。”

**高手答**：

kernel 级别优化的核心目标是**减少访存开销、减少 kernel launch 次数、提高并行利用率**。很多模型推理慢，不一定是算力不够，更多是 memory bound。

算子融合的思路：

1. **纵向融合**：把连续的 elementwise 操作（如 LayerNorm + Dropout + Add）合成一个 kernel，减少中间结果写回显存
2. **横向融合**：把多个独立但可以并行的小 kernel 合并，减少 launch overhead
3. **访存优化**：利用 shared memory、寄存器缓存，减少 global memory 访问

工具链选择：手写 CUDA 最灵活但成本高；Triton 降低门槛但灵活性有限；CUTE DSL 在特定场景下能兼顾性能和开发效率。选哪个取决于**场景对性能的极致要求程度和团队的工程能力**。

**追问补充**：常见融合包括逐元素 bias 与激活、归一化与残差，以及 Attention 内部对缩放、Mask 和 Softmax 的联合实现。是否可融合取决于依赖、形状和内存布局，并非把名称相邻的算子直接合并；还要测寄存器、共享内存和占用率，确认没有抵消访存与启动开销的收益。[PyTorch 性能指南](https://docs.pytorch.org/tutorials/recipes/recipes/tuning_guide.html)

**差距在哪**：新手只说了“合成一个”。高手区分了纵向/横向/访存三个优化方向。面试官考的是底层技术深度。

---


### Q：XGBoost 相比单棵决策树，在目标函数、正则和集成机制上做了什么改进？

> 来源：[OPPO 大模型算法面经](https://www.nowcoder.com/feed/main/detail/685479ec75b542bebf1156c47f1d4e88)

**新手答**：“XGBoost 是很多棵树，效果比一棵树好，也不容易过拟合。”

**高手答**：

单棵 CART 通过贪心分裂拟合一个分段常数函数，结构直观、推理快，但很容易高方差。XGBoost 不是“把树堆多”这么简单，而是做**加法式梯度提升**：固定已有模型，每一轮新增一棵树去优化当前目标，最终预测是多棵树分数之和。

XGBoost [官方 Boosted Trees 教程](https://xgboost.readthedocs.io/en/latest/tutorials/model.html)把目标写成：

```text
Objective = Training Loss + Model Complexity
Prediction = Σ tree_k(x)
```

核心改进可以分四层：

1. **集成**：后续树针对当前误差继续修正，降低单树的偏差。
2. **目标**：对损失做二阶近似，用一阶梯度和二阶信息评估候选分裂，不只看标签纯度。
3. **正则**：对叶子数和叶子权重施加复杂度约束，并通过最小增益、最小样本权重等条件停止无价值分裂。
4. **随机化与收缩**：学习率、行/列采样降低每轮更新幅度和树之间相关性，配合早停控制过拟合。

但单树并非总是更差：规则需要人工审计、样本极少、延迟极严或必须给出单路径解释时，浅树可能更合适。比较时要在同一时间切分、同一特征和同一成本约束下验证，而不是只看训练集 AUC。

**差距在哪**：新手只知道“多棵树”，高手能从加法训练、二阶目标、复杂度正则和工程边界解释为什么会更强。

---

## Transformer 基础

### Q：手撕 Multi-Head Attention

> 来源：腾讯 AI 应用开发【[0907 百度一面 （AI Infra）](https://www.nowcoder.com/feed/main/detail/91f5187146864de5878349a2ecf497ce)追问：你对 AI 算法或模型架构有一定了解吗？Transformer、Attention 如何计算？】；本轮追问：Attention 运算中为什么要除以根号 dk？（[本轮追问](https://www.nowcoder.com/discuss/926677767104532480)）；本轮追问：Transformer 的 attention 公式是什么？大模型是否仍然使用这种 attention？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：Transformer 结构简单介绍，文本生成大模型用哪一部分？Attention、FFN 作用是什么？（[本轮追问](https://www.nowcoder.com/feed/main/detail/439125efe93b460baea2f71a5d454650)）；本轮追问：大模型都基于那篇Transformer架构论文，你听过吗？解释一下那是什么？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ca3fd84341004d72a1dc2c9b853fe25a)）；本轮追问：Attention 中的 Q、K、V 分别表示什么，底层是如何计算的？（[9.22 阿里千问二面](https://www.nowcoder.com/feed/main/detail/5ff7b7fde8bc49eb960d5badde3ac623)）；[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)；[得物 推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/a5a5c4100c4b42b1898c6284ab544f56)；[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)

**新手答**：写了个 `softmax(QK^T)V` 但没处理 mask 和多头。

**高手答**：

```python
import torch
import torch.nn as nn
import math
import torch.nn.functional as F


def scaled_dot_product_attention(query, key, value, mask=None):
    """
    query/key/value: [batch, n_heads, seq_len, head_dim]
    mask: [batch, 1, 1, seq_len] or [batch, 1, seq_len, seq_len]
    """
    d_k = query.size(-1)
    scores = torch.matmul(query, key.transpose(-2, -1)) / math.sqrt(d_k)
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float('-inf'))
    attention_weights = F.softmax(scores, dim=-1)
    output = torch.matmul(attention_weights, value)
    return output, attention_weights


class MultiHeadAttention(nn.Module):
    def __init__(self, d_model, n_heads):
        super().__init__()
        assert d_model % n_heads == 0
        self.d_model = d_model
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads
        self.W_q = nn.Linear(d_model, d_model)
        self.W_k = nn.Linear(d_model, d_model)
        self.W_v = nn.Linear(d_model, d_model)
        self.W_o = nn.Linear(d_model, d_model)

    def forward(self, query, key, value, mask=None):
        batch_size = query.size(0)
        # 线性投影
        Q = self.W_q(query)
        K = self.W_k(key)
        V = self.W_v(value)
        # 拆多头: [batch, seq, d_model] -> [batch, n_heads, seq, head_dim]
        Q = Q.view(batch_size, -1, self.n_heads, self.head_dim).transpose(1, 2)
        K = K.view(batch_size, -1, self.n_heads, self.head_dim).transpose(1, 2)
        V = V.view(batch_size, -1, self.n_heads, self.head_dim).transpose(1, 2)
        # Attention
        output, attn_weights = scaled_dot_product_attention(Q, K, V, mask)
        # 合并多头: [batch, n_heads, seq, head_dim] -> [batch, seq, d_model]
        output = output.transpose(1, 2).contiguous().view(batch_size, -1, self.d_model)
        return self.W_o(output), attn_weights
```

**面试官可能追问的细节**：

1. **为什么除以 √d_k**：d_k 越大，QK^T 点积的方差越大，softmax 输出越接近 one-hot，梯度消失。除以 √d_k 做缩放保持梯度健康
2. **多头的意义**：不同头在不同子空间学不同的 attention pattern（语法关系、语义关系、位置关系）
3. **mask 的两种用途**：padding mask（忽略填充位置）和 causal mask（自回归时防止看到未来 token）
4. **contiguous() 的作用**：transpose 后内存不连续，view 前需要 contiguous 保证内存布局正确


Q 是当前位置发出的查询，K 用于与 Q 匹配以决定关注权重，V 携带被聚合的内容。输入先分别经过三个线性投影得到 Q、K、V，计算 QKᵀ 后缩放、加 Mask、做 softmax，再按权重加权 V；多头在不同子空间重复该过程后拼接。

**差距在哪**：新手只写了核心公式。高手写出完整的多头实现（含 mask、拆头、合并、输出投影），且能解释每一步的设计动机。手撕 Attention 是 AI 岗基本功。

---


### Q：常用解决过拟合的方法？

> 来源：腾讯 AI 应用开发；本轮追问：大模型SFT阶段，过拟合和欠拟合分别有什么表现？怎么调优？（[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)）；[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)；[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)

**新手答**：“Dropout 和正则化。”

**高手答**：

过拟合的本质是模型学到了训练集中的噪声模式。解决方法分三个层面：

**数据层面**：
1. **数据增强**：NLP 中用同义词替换、回译、随机删除；CV 中用翻转、裁剪、颜色抖动
2. **增加数据量**：最直接有效——数据量够大，模型没机会记住噪声

**训练层面**：
3. **Early Stopping**：监控验证集 loss，连续 N 个 epoch 不下降就停止。简单但有效，几乎是标配
4. **L1/L2 正则化**：loss 中加权重范数惩罚。L2（权重衰减）让权重趋小；L1 产生稀疏权重，起特征选择作用
5. **Dropout**：训练时随机丢弃一定比例神经元输出（0.1-0.5），迫使网络不依赖单一神经元。推理时关闭，权重乘以保留概率
6. **归一化**：BatchNorm / LayerNorm 本身有轻微正则化效果

**架构层面**：
7. **降低模型复杂度**：减少层数、隐藏维度、参数量
8. **交叉验证**：K-Fold 评估泛化能力，选择多个 fold 上表现稳定的超参数

实际工程中通常组合使用——Early Stopping + Dropout + 权重衰减是最常见的三件套。


SFT 过拟合常表现为训练集 loss 持续下降，但验证集 loss 回升，生成结果过度复述训练样本、泛化变差；欠拟合则训练和验证 loss 都较高，输出能力不足。调优可通过数据清洗与扩充、降低或增加训练轮数、调整学习率和 LoRA 规模，并结合验证集早停、权重衰减及训练/验证指标监控判断。

**差距在哪**：新手只背了两个方法名。高手按数据/训练/架构三层分类，每种方法说清了原理。面试官考的是你对过拟合的理解是否系统。

---

### Q：位置编码的作用是什么？

> 来源：腾讯 AI 应用开发 【字节二面同题：QKV 机制 + 为什么引入位置编码和多头注意力】；本轮追问：介绍 Qwen-VL 系列的位置编码。（[pdd 9.19 线下面试](https://www.nowcoder.com/feed/main/detail/7c13db0617cd41f49ed495cebfe04482)）

**新手答**：“告诉模型 token 的位置。”

**高手答**：

Transformer 的 Self-Attention 本质上是**置换不变的（permutation invariant）**——把输入 token 打乱顺序，Attention 的计算结果完全一样。这意味着没有位置编码的 Transformer 无法区分“我喜欢你”和“你喜欢我”。

位置编码的作用是**把序列顺序信息注入到模型中**，让每个 token 不仅知道“我是什么”，还知道“我在哪”。

为什么 Attention 是置换不变的：Attention 计算 `softmax(QK^T/√d)V`，Q、K、V 都是 token embedding 的线性变换。点积只关心向量本身的值，不关心向量在序列中的位置。

注入方式有两种：
1. **加法注入**：把位置向量加到 token embedding 上（GPT、BERT 的做法）
2. **注意力偏置**：不改 embedding，在 Attention score 上加一个位置相关的偏置项（ALiBi 的做法）


Qwen-VL 系列需区分版本：早期 Qwen-VL 主要为视觉 token 注入二维空间位置信息；Qwen2-VL 起采用多模态 RoPE（M-RoPE），将时间、高度、宽度位置轴分开编码，以适配不同分辨率图片和视频。回答时应注明具体版本。

**差距在哪**：新手只说了“告诉位置”四个字。高手从 Attention 的置换不变性出发，解释了为什么需要位置编码、怎么注入。面试官考的是你理不理解这个设计的动机。

---

### Q：LayerNorm 和 BatchNorm 的区别？应用场景？

> 来源：腾讯 AI 应用开发；本轮追问：transformer和llama的LN有什么区别（[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)）；[南方基金 AI应用大模型方向 笔面试梳理](https://www.nowcoder.com/feed/main/detail/0d707380326e4d8cbd3fa310c3f6f441)

**新手答**：“LayerNorm 用在 Transformer，BatchNorm 用在 CNN。”

**高手答**：

两者都是归一化技术，核心区别在于**归一化的维度不同**：

```text
输入张量形状：[batch_size, seq_len, hidden_dim]

BatchNorm：对同一个特征，在 batch 维度上归一化
LayerNorm：对同一个样本，在特征维度上归一化
```

**BatchNorm**：
- 训练时用 mini-batch 统计量，推理时用 running mean/variance
- 优点：加速收敛、允许更高学习率
- 局限：依赖 batch size（太小统计量不准）；对变长序列不友好（同一位置在不同样本中语义不同）

**LayerNorm**：
- 对每个样本独立归一化，不依赖 batch 内其他样本
- 训练和推理行为一致，batch size 为 1 也正常
- 几乎所有 Transformer 都用 LayerNorm

**为什么 Transformer 用 LayerNorm**：
1. NLP 输入是变长序列，不同样本同一位置语义完全不同——BatchNorm 在这个维度上求统计量没有意义
2. 推理时可能 batch size = 1，BatchNorm 的 running statistics 不可靠
3. LayerNorm 和序列长度、batch size 都无关

补充：RMSNorm（LLaMA 使用）去掉了均值中心化，只做方差归一化，计算更快。


“Transformer 的 LN”需区分结构：原始 Transformer 常见 Post-LN，现代实现也常用 Pre-LN；LLaMA 使用 RMSNorm，并放在注意力和 FFN 子层前，保留缩放但不做均值中心化。因此比较时应同时看归一化公式与放置位置，不能只按模型名称判断。

**差距在哪**：新手死记了结论。高手从归一化维度的本质差异出发，推导出各自的适用场景。面试官考的是你能不能从原理推出应用。

---

### Q：绝对位置编码和相对位置编码的区别？应用场景有什么不同？

> 来源：腾讯 AI 应用开发；[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)

**新手答**：“绝对编码给每个位置一个固定向量，相对编码看距离。”

**高手答**：

| 维度 | 绝对位置编码 | 相对位置编码 |
|------|-----------|-----------|
| 编码内容 | 每个位置的绝对索引（第 1 个、第 2 个…） | 两个 token 之间的相对距离 |
| 长度泛化 | 差，超过训练长度性能急剧下降 | 好，天然支持外推到更长序列 |
| 代表方法 | Sinusoidal（原始 Transformer）、Learned（BERT/GPT） | RoPE（LLaMA）、ALiBi（BLOOM） |

**绝对位置编码**：
- **Sinusoidal**：用不同频率的正弦/余弦函数生成位置向量，不需要学习。理论上可推广到任意长度，但实际效果在超出训练长度后衰减明显
- **Learned**：每个位置训练一个可学习的 embedding（BERT 512、GPT-2 1024）。效果好但长度固定

**相对位置编码**：
- **RoPE（Rotary Position Embedding）**：通过旋转矩阵把位置信息编码到 Q、K 向量中，两个 token 做 Attention 时旋转角度的差值反映相对距离。LLaMA、Qwen、DeepSeek 系列都用 RoPE
- **ALiBi**：不修改 embedding，在 Attention score 上减去与距离成正比的惩罚项，天然支持长度外推

**场景选择**：短序列固定长度用绝对编码够用；LLM 长文本生成用 RoPE（当前主流）；极长序列且推理效率优先用 ALiBi。当前大模型几乎都用 RoPE，配合 NTK-aware scaling 或 YaRN 可进一步扩展上下文。

**差距在哪**：新手只说了区别没说应用。高手从原理到代表方法到场景选择做了完整对比。面试官考的是你能不能根据需求选择合适的位置编码方案。

---

## 模型能力与部署

### Q：大模型推理加速技术有哪些？

> 来源：字节 Agent 实习一面；本轮追问：用 8 张 A100 的机器做 7B VL 模型的 GRPO 训练，如何进行训练加速和推理加速？（[本轮追问](https://www.nowcoder.com/discuss/926467109717118976)）；本轮追问：Self-Attention有哪些优化可以提升训练效率或推理效率？（[本轮追问](https://www.nowcoder.com/discuss/927969546672046080)）；[本轮来源](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)；本轮追问：讲讲大模型推理的并行方案，你了解哪些？（[本轮追问](https://www.nowcoder.com/feed/main/detail/64868531af8d424b8aa55f46e313b478)）；本轮追问：多模态模型在移动端部署，怎么优化推理速度？ / 如果让你优化多模态模型的推理成本，你会从哪些层面入手？（[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)）；[云鼎科技 nlp/机器学习面经](https://www.nowcoder.com/feed/main/detail/2dc11570227c4a90b70b996469b0b6c1)；[腾讯 260824 一面面经](https://www.nowcoder.com/feed/main/detail/bf38563e18af48269c0e710993d3f06e)；[满帮ai全栈](https://www.nowcoder.com/discuss/941738854376087552)；[10.12字节推荐算法实习](https://www.nowcoder.com/feed/main/detail/b1c21204dc174dab82206bb3a2f94902)；[腾讯面经 腾讯大模型算法岗面经-04](https://www.nowcoder.com/discuss/940391665104064512)；[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)

**新手答**：“用量化压缩模型。”

**高手答**：

推理加速从四个层面入手：

**1. 模型压缩**：

| 方法 | 原理 | 代表方案 | 精度损失 |
|------|------|---------|---------|
| 量化 | 降低权重/激活的数值精度 | GPTQ（训练后量化）、AWQ（激活感知量化）、GGUF（llama.cpp 格式） | INT4 约 1-3% |
| 剪枝 | 去除冗余连接或注意力头 | 结构化剪枝（去整层/头）、非结构化剪枝 | 视剪枝比例 |
| 蒸馏 | 用大模型教小模型 | DistilBERT、TinyLLaMA | 取决于师生模型差距 |

量化是当前性价比最高的方案——AWQ 在 INT4 下几乎不掉点，且推理速度提升 2-3 倍。

**2. 服务化框架**：

| 框架 | 核心技术 | 适用场景 |
|------|---------|---------|
| vLLM | PagedAttention（KV Cache 分页管理）+ 连续批处理 | 高并发在线服务 |
| TensorRT-LLM | 算子融合 + CUDA kernel 优化 | NVIDIA GPU 极致性能 |
| llama.cpp | CPU/Metal 推理 + GGUF 量化 | 端侧/低资源部署 |
| SGLang | RadixAttention + 前缀缓存 | 多轮对话/共享前缀场景 |

**3. 解码优化**：

- **推测解码（Speculative Decoding）**：用小模型快速生成候选 token，大模型只做验证。速度提升 2-3 倍，输出质量不变
- **连续批处理（Continuous Batching）**：不等一批请求全完成再处理下一批，有请求完成就立即填入新请求，GPU 利用率大幅提升

**4. KV Cache 优化**：

- **PagedAttention**：把 KV Cache 分页存储（类似操作系统虚拟内存），避免预分配大块连续显存
- **GQA/MQA**：Grouped Query Attention / Multi-Query Attention，用更少的 KV Head 减少缓存量
- **KV Cache 量化**：对缓存做 INT8 量化，显存占用减半

实际部署一般是**组合方案**：AWQ 量化 + vLLM 服务 + 推测解码，综合提速 5-10 倍。

**面试官追问：“有没有自己部署过推理服务？做过哪些优化？”**

如果做过，重点讲：用的什么框架（vLLM/TensorRT-LLM/SGLang）、部署在什么硬件上、做了哪些针对性优化。如果没做过，也要能说清楚关键优化方向：

- **算子融合（Operator Fusion）**：将多个小算子合并为一个大 kernel，减少 GPU 内存读写和 kernel launch 开销。典型案例：FlashAttention 把 QKV 计算和 Softmax 融合在一个 kernel 里
- **IO 瓶颈优化**：推理的主要瓶颈往往不是计算而是内存带宽（Memory-bound）。优化方向：减少 KV Cache 的内存占用（PagedAttention）、用量化降低数据搬运量、用 tensor parallelism 分摊内存压力
- **批处理优化**：continuous batching（请求到达即拼入当前 batch）比 static batching 吞吐高 2-5 倍


移动端多模态还要单独压缩视觉链路：降低输入分辨率和视觉 Token，采用轻量视觉编码器或蒸馏，并按设备 NPU/GPU 支持选择量化与算子；通过端到端 profile 区分预填充、解码、内存和传输瓶颈。成本优化同时看模型、路由、缓存、批处理及 Token，按准确率、时延、峰值内存和单请求成本回归验证。

**追问补充**：若从 Python 调用迁移到 Java 加 ONNX Runtime，应固定模型、输入、预处理和硬件，分别比较加载、预处理、推理、序列化与并发开销，并核验输出误差。可复用模型实例和缓冲区，但不能仅凭换语言认定推理会更快；最终以端到端吞吐和尾延迟判断收益。

**差距在哪**：新手只知道量化。高手从模型压缩、服务化框架、解码策略、KV Cache 四个层面做了系统梳理，且给出了组合方案。面试官考的是你对推理优化全栈的理解。

---

### Q：多模态是怎么实现的？图片怎么编码？消耗很大怎么缩减 token 使用？

> 来源：蚂蚁集团一面【[美团 - Agent 开发岗（场景设计方向）](https://www.nowcoder.com/discuss/926273749555376128)追问：多模态（图片）输入与文本的融合方案？】；本轮追问：多模态和单模态是什么？（[TCL-电商ai实习生（疑似kpi）](https://www.nowcoder.com/feed/main/detail/63273044664e4e988d99181ce820a049)）；本轮追问：多模态大模型中，视觉编码器和LLM之间的连接方式有哪些？各有什么优劣？ / 如果让你做小红书笔记的图文内容理解，怎么设计模型架构？ / 你做的多模态项目中，视觉编码器用的是什么？为什么选它？ / 如果一篇笔记包含多张图片，怎么融合多图信息？注意力机制怎么设计？ / 小红书的笔记有很多短文本+图片，怎么设计模型？（[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)）；本轮追问：多模态在自动驾驶中怎么用？视觉、雷达、语音怎么融合？（[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)）；本轮追问：多模态是如何训练的?（[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)）；[阿里云 AI 评测工程师 MaaS 评测 二面](https://www.nowcoder.com/feed/main/detail/2cce296790c846ef8ddf4a1e657045fc)

**新手答**：“把图片转成向量，和文本一起输入模型。”

**高手答**：

多模态大模型的核心架构是**视觉编码器 + 投影层 + 语言模型**，关键在于“怎么把图片变成 LLM 能理解的 token 序列”。

**图片编码流程**：

```mermaid
flowchart LR
    A["原始图片"] --> B["Vision Encoder\n（ViT）"]
    B --> C["Patch Embedding\n切块 → 向量序列"]
    C --> D["投影层\n（MLP/Cross-Attention）"]
    D --> E["视觉 Token 序列"]
    E --> F["和文本 Token\n拼接输入 LLM"]
```

1. **图片切块（Patch Embedding）**：把图片按固定大小（通常 14×14 或 16×16 像素）切成 patch，每个 patch 经过线性投影变成一个向量——一个 patch 就是一个“视觉 token”
2. **Vision Encoder 提取特征**：用预训练的 ViT（Vision Transformer）对 patch 序列做 self-attention，提取视觉语义特征
3. **投影对齐**：视觉特征的维度和 LLM 的 embedding 维度不同，需要投影层（MLP 或 Cross-Attention）做对齐，让 LLM 能“读懂”视觉 token
4. **拼接输入**：视觉 token 和文本 token 拼在一起，送入 LLM 做联合推理

**为什么图片消耗 token 多**：

一张 224×224 的图片，按 14×14 切块，产生 (224/14)² = 256 个视觉 token。如果是高分辨率图片（如 1344×1344），可能产生上千个视觉 token——这直接吃掉大量上下文窗口。

**缩减 token 的方案**：

| 方案 | 原理 | 效果 | 代表模型 |
|------|------|------|---------|
| **动态分辨率** | 根据图片内容自动选择分辨率，简单图片用低分辨率 | token 数随内容复杂度弹性调整 | Qwen2.5-VL |
| **视觉 Token 压缩** | 在投影层用 Perceiver/Q-Former 把数百个视觉 token 压缩成几十个 | 4-8 倍压缩 | BLIP-2、InternVL |
| **自适应 Pooling** | 对视觉特征做空间池化，合并相邻的相似 patch | 2-4 倍压缩，信息损失可控 | LLaVA-1.6 |
| **稀疏注意力** | 视觉 token 之间不做全连接 attention，只关注关键区域 | 计算量降低，token 数不变但推理更快 | — |
| **早期退出** | 简单图片不需要 ViT 跑完所有层，中间层特征就够用 | 编码阶段省算力 | — |

**工程实践中的组合策略**：

```text
输入预处理：判断图片复杂度 → 选择分辨率
编码阶段：ViT + Q-Former 压缩视觉 token 到 64-128 个
缓存优化：相同图片多轮对话中复用视觉 token，不重复编码
提示优化：如果用户只问图片的局部信息，裁剪 ROI 区域再编码
```


连接方式可选：直接拼接视觉 token，简单高效但上下文开销大；Q-Former/Perceiver 压缩后接入，成本低但可能损失细节；Cross-Attention 让 LLM 按需读取视觉特征，灵活但计算和训练更复杂。小红书可用文本编码器、视觉编码器分别建模，再做跨模态注意力与多图注意力聚合，保留图片顺序及笔记级摘要。自动驾驶则按时间同步视觉、雷达、语音等特征，先分别编码，再用跨模态融合和时序模块输出决策。


训练通常分阶段进行：先用图文对或图文交错数据做视觉语言对齐，再进行指令微调，使模型学习按文本任务理解和生成；数据需覆盖图像描述、问答及复杂推理，并清洗错配样本。可先冻结视觉编码器训练投影层，再按验证集效果决定是否联合微调，结合生成损失或对比对齐损失评估。

**差距在哪**：新手只有“转向量”三个字。高手从 patch embedding → ViT → 投影对齐完整说清了图片编码流程，且给出了五种 token 缩减方案和工程组合策略。面试官考的是你对多模态模型实现细节的理解深度——不是“知道能处理图片”，而是“知道图片怎么变成模型输入、成本怎么控制”。

---

### Q：有没有了解过端侧部署的模型？

> 来源：腾讯 Agent 应用开发一面；本轮追问：使用什么工具部署本地模型？（[本轮追问](https://www.nowcoder.com/feed/main/detail/767320afaa484643842873c525a2b477)）；本轮追问：DeepSeek最新的模型是什么？（[本轮追问](https://www.nowcoder.com/feed/main/detail/89e9597f580840f5a6e9f740cc6b0b97)）；本轮追问：座舱场景的Agent环境，模型部署在端侧还是云端？为什么？ / 如果端侧算力有限，怎么设计模型选型？（[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)）

**新手答**：“手机上跑不了大模型吧。”

**高手答**：

端侧部署已经是可行的工程实践，关键是**模型够小 + 量化够狠 + 推理框架够优化**。

**端侧可部署的模型**：
- **Qwen2.5-0.5B/1.5B/3B**：阿里小参数模型，INT4 量化后可在手机/边缘设备运行
- **Phi-3-mini（3.8B）**：微软小模型，专为端侧优化，ONNX Runtime 支持
- **Gemma 2B**：Google 开源小模型，TensorFlow Lite 部署
- **LLaMA 3.2 1B/3B**：Meta 专为移动端发布的小模型

**端侧推理框架**：
- **llama.cpp**：C++ 实现，支持 GGUF 格式量化，跨平台（Mac/Linux/Android/iOS）
- **MLC-LLM**：基于 TVM 编译优化，支持 GPU 加速
- **MediaPipe LLM**：Google 出品，Android/iOS 原生支持
- **ONNX Runtime Mobile**：微软出品，支持多种硬件后端

**量化是端侧部署的关键**：3B 模型 FP16 约 6GB，INT4 量化后约 1.5GB——手机内存可以承受。精度损失通常在 1-3% 以内，对大部分应用场景可接受。

端侧部署的价值不只是“省钱”，更重要的是**隐私保护**（数据不出设备）和**离线可用**（无需网络）。


座舱通常采用端云协同：唤醒、基础指令和隐私数据优先端侧，复杂推理或知识查询再上云，并以断网可用为兜底。算力有限时按时延、内存、功耗和准确率选型，采用小模型分层路由、量化和硬件加速，并用真实设备压测首 token 延迟、持续功耗与任务成功率。

**差距在哪**：新手认为端侧不可行。高手列出了具体可部署的模型、推理框架和量化方案。面试官考的是你对模型部署的工程认知广度。

---

### Q：OCR、多模态模型、YOLO 与 ONNX 分别处于任务、模型和运行时哪个层次？如何组合？

> 来源：[北京金蝶二面](https://www.nowcoder.com/feed/main/detail/6edec13bc5f34f0ca137b4a4911dcb10)；本轮追问：ASR、OCR 你选型有想过吗？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)）；本轮追问：截图是否会进一步做 OCR 或视觉分析？（[携程 AI 应用开发二面（已oc）](https://www.nowcoder.com/feed/main/detail/781cfc04e3bc4697acf0a5c913543a28)）；[拼多多 agent 一面凉经](https://www.nowcoder.com/feed/main/detail/4dd4b979b1f74625aaef3e7b975142ba)

**新手答**：“它们都是视觉模型，YOLO 做检测，OCR 识别文字，最后可以转成 ONNX。”

**高手答**：

这四个词不在同一抽象层：

| 名称 | 层次 | 解决的问题 |
|------|------|------------|
| OCR | 任务/系统 | 从图像或文档中定位并识别文字，常包含检测、识别、版面与后处理 |
| YOLO | 模型家族 | 典型能力是目标检测，也可扩展到分割、分类、姿态等；它可以检测文本区域，但不是完整 OCR |
| 多模态模型 | 模型/应用 | 联合处理图像、文本、音频等输入，做理解、生成或跨模态推理 |
| ONNX | 交换表示 | 用版本化计算图、数据类型和算子描述模型；它不是模型类型，也不是推理引擎 |

ONNX [官方规范](https://onnx.ai/onnx/repo-docs/IR.html)把它定义为可扩展计算图 IR，具体执行仍由 ONNX Runtime、TensorRT 等 Runtime 完成。Ultralytics 的 [YOLO 导出文档](https://docs.ultralytics.com/modes/export/)也展示了同一个检测模型可以导出为 ONNX，再交给相应 Runtime 部署。这说明“YOLO”和“ONNX”分别回答**模型做什么**与**模型怎样跨工具链交付**。

一个文档理解系统可以这样组合：

```text
图像/PDF
  → 版面或文字区域检测（可选 YOLO/专用 Detector）
  → 文字识别与表格/阅读顺序恢复（OCR）
  → 结构化文本、坐标与置信度
  → 多模态模型结合原图和 OCR 证据推理
  → 将可部署的子模型导出为 ONNX，并在目标 Runtime 验证
```

部署验收还要锁定预处理、动态 Shape、opset、Tokenizer/词表、后处理和数值误差。导出成功只证明图能序列化，不证明目标硬件支持全部算子，也不证明端到端结果一致。

**差距在哪**：新手把四个名词并列背诵，高手能区分任务、模型、IR 和 Runtime，并画出可验证的组合链路。

---


### Q：RLHF 中奖励模型（RM）的训练数据如何构建？

> 来源：字节 Agent 实习一面；[华为 线下技术面试](https://www.nowcoder.com/feed/main/detail/db120ae0156249078ffd635bd66f3772)；[昆仑万维 多模态算法面试](https://www.nowcoder.com/feed/main/detail/2b41f626926d4284bf98a5973eabc1ca)

**新手答**：“找人标注好坏就行。”

**高手答**：

RM 的训练数据核心是**偏好对（preference pairs）**——同一个 prompt，两条不同回答，人类标注哪条更好。

**数据构建流程**：

1. **采样候选回答**：对同一个 prompt，用 SFT 模型采样多条回答（通常 4-8 条），用不同的 temperature 和 top-p 增加多样性
2. **人工偏好标注**：标注员对每对回答标注偏好（A 优于 B / B 优于 A / 平局）。标注维度通常包括有用性（helpfulness）、无害性（harmlessness）、诚实性（honesty）
3. **质量控制**：
   - 多人标注同一对，用 Fleiss' Kappa 衡量一致性，低一致性的样本审核或丢弃
   - 设置金标准题（标注员已知的正确答案），筛除不合格标注员
   - 对争议样本做多轮仲裁
4. **数据增强**：用强模型（如 GPT-4）批量生成候选回答并做初步排序，再交人工校验，降低标注成本

**训练数据的关键设计**：

- **难度分层**：不能只有“好 vs 很差”的简单对比，需要大量“好 vs 稍好”的难样本，否则 RM 学不到细粒度区分
- **场景覆盖**：代码、数学、创意写作、事实性问答等不同场景需要分别覆盖
- **负样本多样性**：不只是“错的回答”，还要包含“部分正确但有瑕疵”、“正确但啰嗦”、“正确但不安全”等边界样本

**追问补充**：SFT通常包含输入上下文与目标回答，实际loss掩码随训练任务而定，不能一律说只对回答计算损失。偏好RM与DPO常使用同输入的chosen/rejected回答对，但RM也有其他标注形式；DPO数据需检查配对上下文一致、偏好质量、重复与泄漏、长度偏差，并留独立评测，目标定义见 [DPO论文](https://arxiv.org/abs/2305.18290)。

**差距在哪**：新手以为标注就是“标好坏”。高手的回答覆盖了从采样、标注、质量控制到数据增强的完整流程，且强调了难样本和场景覆盖的重要性。面试官考的是你对 RLHF 数据管线的理解深度。

**追问：奖励函数/奖励模型的打分逻辑具体怎么设计？规则 vs 模型怎么选？**

> 来源：快手大模型推荐算法一面 / 荣耀大模型算法实习一面

奖励函数的设计直接决定 RL 训练的天花板——**奖励信号错了，模型越训越歪**。

**两种奖励方案对比**：

| 维度 | 规则奖励（Rule-based） | 模型奖励（Reward Model） |
|------|---------------------|----------------------|
| 打分逻辑 | 人工定义评分规则，确定性输出 | 训练一个模型学习人类偏好 |
| 适用场景 | 有客观正确答案（数学、代码、格式遵循） | 无唯一正确答案（创意写作、对话质量） |
| 优点 | 零噪声、可解释、无需训练、迭代快 | 能捕捉人类偏好中的微妙差异 |
| 缺点 | 难以覆盖开放式任务 | 有偏差、可被 hack、需要持续校准 |
| Reward hacking 风险 | 低（规则明确） | 高（模型可能学到捷径） |

**规则奖励的设计模式**：

```text
数学/代码任务的典型评分规则：
  结果正确性：answer == ground_truth → +1.0，否则 0.0
  格式遵循：输出包含指定格式标签 → +0.1
  推理完整性：包含中间步骤 → +0.1
  长度惩罚：超过 max_tokens → -0.1

组合公式：R = w1·正确性 + w2·格式 + w3·步骤 + w4·长度惩罚
```

关键原则：**正确性权重必须远大于其他项**，否则模型会通过格式分和步骤分刷分而忽略正确性。

**模型奖励的校准问题**：

RM 最大的风险是 **reward hacking**——模型找到 RM 的评分漏洞来刷高分，比如输出更长的回答（RM 偏好长回答）、堆砌关键词。校准手段：

1. **多维度打分**：不给一个总分，分维度（有用性/安全性/格式）独立打分再加权
2. **对抗评估**：定期用 RM 给已知差回答打分，检查是否有高分异常
3. **RM 版本迭代**：随着 Policy 变强，RM 也要重新训练——用新 Policy 的输出做标注

**实际选型建议**：

```text
有客观答案 → 规则奖励（数学/代码/SQL/格式遵循）
无客观答案但有标注数据 → Reward Model（对话/写作/摘要）
混合任务 → 规则 + 模型组合（正确性用规则，质量用模型）
```

DeepSeek-R1 的成功经验：数学和代码任务**纯用规则奖励**就够了，不需要训练 RM，大幅降低了 RL 训练的工程复杂度。

---

### Q：你了解哪些多模态大模型？各自的特点？

> 来源：腾讯 Agent 应用开发一面；[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)

**新手答**：“GPT-4V 可以看图。”

**高手答**：

多模态大模型按架构和能力分几类：

| 模型 | 架构特点 | 擅长场景 |
|------|---------|---------|
| GPT-4o | 原生多模态，文本/图像/音频统一处理 | 通用多模态理解和生成 |
| Claude 3.5 Sonnet | 视觉理解 + 长文本，图表和文档分析强 | 复杂文档理解、代码截图分析 |
| Qwen2.5-VL / Qwen3-VL | 开源，支持动态分辨率和视频理解 | 中文场景、本地部署 |
| LLaVA 系列 | 开源，visual encoder + LLM 两阶段训练 | 学术研究、定制微调 |
| InternVL | 开源，ViT + LLM，多分辨率策略 | 细粒度视觉理解 |
| Gemini | 原生多模态，长上下文（100 万 token） | 长视频理解、大规模文档处理 |

选型关键：不是“哪个最强”，而是**场景匹配**——
- 需要部署到本地 → Qwen-VL、InternVL（开源可控）
- 需要文档理解 → Claude（长文本 + 图表理解）
- 需要视频分析 → Gemini（长上下文）、Qwen-VL（视频理解）
- 需要微调 → LLaVA、Qwen-VL（开源 + 社区活跃）

**差距在哪**：新手只知道一两个。高手按架构和场景做了系统对比。面试官考的是你对多模态模型生态的广度认知。

---

### Q：如何优化大模型在长文本生成中的显存占用？

> 来源：字节 Agent 实习一面；[未注明公司 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/e30ca62858b840ba8d825877611a9bba)

**新手答**：“用更大显存的 GPU。”

**高手答**：

长文本生成的显存瓶颈主要在 **KV Cache**——它随序列长度线性增长。一个 7B 模型生成 32K token 时，KV Cache 可能占到 16GB+。优化分四个方向：

**1. KV Cache 管理**：

- **PagedAttention**（vLLM）：把 KV Cache 分成固定大小的 page，按需分配，避免预留大块连续显存。显存浪费从 60-80% 降到 <4%
- **滑动窗口注意力**（Mistral）：只保留最近 N 个 token 的 KV Cache，超出窗口的丢弃。适合不需要完整长距离依赖的场景
- **KV Cache 量化**：对 KV 缓存做 FP8/INT8 量化，显存占用减半，精度损失微小

**2. 注意力机制优化**：

- **Flash Attention**：优化 attention 计算的内存访问模式，不把完整的 attention matrix 写入 HBM，而是用 tiling 技术在 SRAM 上分块计算。显存从 O(N²) 降到 O(N)
- **GQA（Grouped Query Attention）**：多个 query head 共享一组 KV head。LLaMA 3 用 8 组 GQA，KV Cache 直接缩减到 1/4

**3. 模型级优化**：

- **量化部署**：INT4/INT8 量化让模型参数本身占用缩小 2-4 倍
- **梯度检查点**（训练时）：不保留所有层的中间激活值，需要时重新计算。以时间换空间，显存降 60%+

**4. 系统级优化**：

- **Offloading**：把不活跃的 KV Cache 或模型层卸载到 CPU 内存/NVMe，需要时再加载回 GPU
- **Tensor Parallel**：把模型参数和 KV Cache 分布到多卡上，单卡显存压力线性下降

**追问补充**：KV可按层或请求卸载到主机内存，在需要计算时回迁；更冷的数据也可放入具备明确一致性与回迁协议的磁盘层。具体引擎能力须核对，例如 [Transformers缓存指南](https://huggingface.co/docs/transformers/kv_cache)说明了其offloaded cache机制。锁页、预取、分层粒度并非所有实现都相同，应比较迁移字节、回迁等待、吞吐、尾延迟与正确性。

**差距在哪**：新手只想到换硬件。高手从 KV Cache 管理、注意力优化、模型压缩、系统调度四个层面给出了具体方案，且说清了每个方案的原理和效果。面试官考的是你对 Transformer 推理过程中显存消耗细节的理解。

---

### Q：Transformer 中梯度消失/爆炸是怎么解决的？

> 来源：字节 Agent 实习一面

**新手答**：“用 BatchNorm。”

**高手答**：

Transformer 架构本身就包含了多种防止梯度消失/爆炸的设计，这些不是“加上去的补丁”，而是**架构内建的稳定性保障**：

**1. 残差连接（Residual Connection）**：

- 每个子层（Attention、FFN）的输出都加上输入：`output = LayerNorm(x + SubLayer(x))`
- 梯度可以通过残差通道直接回传，不经过非线性变换，避免深层网络梯度消失
- 这是最关键的设计——没有残差连接，Transformer 深到 6 层就很难训练

**2. Layer Normalization**：

- 对每个样本的特征维度做归一化，稳定每层输入的分布
- **Pre-Norm**（GPT 系列）vs **Post-Norm**（原始 Transformer）：Pre-Norm 把 LayerNorm 放在子层之前，训练更稳定，但理论上限略低；Post-Norm 理论上限高但训练不稳定。当前大模型几乎都用 Pre-Norm
- RMSNorm（LLaMA）进一步简化，去掉均值中心化，只做方差归一化

**3. 缩放点积注意力**：

- `softmax(QK^T / √d_k)` 中的 `√d_k` 就是为了防止梯度消失——d_k 越大，点积值越大，softmax 输出越接近 one-hot，梯度趋近于零

**4. 权重初始化**：

- Xavier / He 初始化确保前向传播和反向传播时每层的方差稳定
- GPT 系列对残差分支做特殊缩放：`1/√(2N)`（N 是层数），防止深层模型的残差累积导致梯度爆炸

**5. 梯度裁剪（Gradient Clipping）**：

- 训练时设置梯度范数上限（通常 1.0），超过就按比例缩小。这是防止梯度爆炸的最后一道防线
- 大模型训练几乎必用，否则 loss spike 可能直接导致训练崩溃

**6. 学习率 Warmup**：

- 训练初期用很小的学习率逐步增大，避免随机初始化阶段梯度方向不稳定时做大步更新引发爆炸

**差距在哪**：新手只知道 BatchNorm（且 Transformer 不用 BatchNorm）。高手从残差连接、归一化、缩放注意力、初始化、梯度裁剪、Warmup 六个层面系统梳理了 Transformer 的梯度稳定机制，且说清了每个设计的动机。面试官考的是你对 Transformer 架构设计“为什么这么设计”的理解深度。

---

## 注意力机制与复杂度

### Q：在 Agent 多轮对话任务中，标准 Attention 机制的平方复杂度在工程落地上主要引发了哪些问题？

> 来源：淘天 AI Agent 一面；本轮追问：大模型中常见的 attention 机制有哪些？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：自注意力的时间复杂度和空间复杂度是多少？ / 自注意力存在什么问题？有什么优化方案？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；[10.12字节推荐算法实习](https://www.nowcoder.com/feed/main/detail/b1c21204dc174dab82206bb3a2f94902)；[后摩智能 大模型量化技术面试](https://www.nowcoder.com/feed/main/detail/f80f421b5bcf4dc08cc51e99f129c3ce)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)

**新手答**：“用更大的 GPU。”

**高手答**：

标准 Self-Attention 的计算和内存复杂度都是 **O(N²)**，其中 N 是序列长度。这个平方关系在 Agent 多轮对话场景下会被急剧放大，因为 Agent 的上下文增长速度远快于普通对话。

**平方复杂度的来源**：

```text
Attention 矩阵 = Q × K^T → 形状 [N, N]

内存占用：N × N × 2 bytes（FP16）
  -   4K tokens：  4K ×   4K × 2 = 32 MB     ✅ 轻松
  -  32K tokens： 32K ×  32K × 2 = 2 GB      ⚠️ 开始吃力
  - 128K tokens：128K × 128K × 2 = 32 GB     ❌ 超出单卡显存

计算量：2 × N² × d（d 为 head 维度）
  - N 翻倍 → 计算量翻 4 倍
```

**Agent 场景为什么特别痛**：

普通对话可能 5-10 轮结束，但 Agent 任务的上下文增长有其特殊性：

```mermaid
flowchart TD
    A[“第 1 轮\n用户指令 + 系统提示\n~1K tokens”] --> B[“第 2 轮\n+ 模型思考 + 工具调用\n~3K tokens”]
    B --> C[“第 3 轮\n+ 工具返回结果（可能很大）\n~8K tokens”]
    C --> D[“第 5 轮\n+ 多次工具调用结果\n~20K tokens”]
    D --> E[“第 10 轮\n累计上下文\n~50K+ tokens”]

    style A fill:#6f6,stroke:#333
    style C fill:#ffa,stroke:#333
    style E fill:#f66,stroke:#333,color:#fff
```

| Agent 特有的问题 | 具体表现 | 影响 |
|-----------------|---------|------|
| **上下文逐轮膨胀** | 每轮新增模型推理 + 工具调用 + 工具结果，上下文线性增长 | 第 N 轮的 Attention 计算量是第 1 轮的 N² 倍增长 |
| **工具结果尺寸不可控** | 数据库查询返回几百行、网页抓取返回整页 HTML | 单次工具调用就可能让上下文暴涨数千 token |
| **延迟逐步恶化** | 每生成一个新 token 都要对全量上下文做 Attention | 用户等待时间随对话轮次越来越长 |
| **成本不可预测** | token 用量呈超线性增长，实际花费难以提前估算 | 一个复杂任务可能烧掉远超预算的费用 |

**工程解决方案对比**：

| 方案 | 原理 | 内存复杂度 | 计算复杂度 | 质量损失 | 适用场景 |
|------|------|-----------|-----------|---------|---------|
| **Flash Attention** | 分块计算 Attention，避免完整 N×N 矩阵写入显存 | O(N) | O(N²)（但常数小很多） | 无损 | 通用，所有场景首选 |
| **KV Cache** | 缓存已计算的 K、V，新 token 只算增量 Attention | O(N) | 单 token 生成 O(N) | 无损 | 自回归生成必备 |
| **GQA / MQA** | 多个 Query Head 共享 KV Head，减少 KV Cache 大小 | O(N/G) | O(N²/G) | 极小 | LLaMA 3、Gemma 等主流模型已内置 |
| **滑动窗口注意力** | 每个 token 只关注最近 W 个 token | O(N×W) | O(N×W) | 丢失远距离依赖 | Mistral、对长距离依赖要求低的场景 |
| **上下文压缩** | 用模型总结历史对话，只保留摘要 | `O(N')` | `O(N'^2)`，`N' ≪ N` | 信息有损 | 超长多轮对话 |
| **分层注意力** | 局部用全注意力，全局用稀疏注意力 | O(N√N) | O(N√N) | 略有损失 | 超长文档处理 |

**实际工程中的组合方案**：

```text
基础层：Flash Attention + KV Cache（零损失提速，必选）
模型层：GQA（选用内置 GQA 的模型，如 LLaMA 3）
应用层：上下文管理策略
  ├─ 工具结果截断：限制每次工具返回的最大 token 数
  ├─ 历史压缩：每 5 轮对历史消息做摘要压缩
  └─ 关键信息外置：核心状态存数据库，不占上下文空间
```

**追问补充**：推荐系统通常先用时间窗、行为类型和候选召回做分层筛选，再用当前 Target Item 与历史行为做匹配打分，只保留 Top-K 相关行为。超长序列还会采用分桶聚合、兴趣向量或层次化建模，避免对全部历史做全量 Attention；需通过召回率、延迟和线上效果验证截断策略。

**追问补充**：以 [线性注意力论文](https://arxiv.org/abs/2006.16236)为例，可用核特征映射与结合律把序列间显式两两计算改写为可累计状态；序列维度的复杂度收益不表示维度、状态内存和精度成本消失，也不等于精确softmax注意力。KV量化、潜变量压缩及混合注意力属于不同路线，应固定任务比较显存、延迟与检索质量。

**差距在哪**：新手只想到堆硬件——这是最贵且最不可扩展的方案。高手理解 O(N²) 的算法根因，知道 Agent 场景下上下文增长有“工具结果不可控”等特殊性，并从算法层（Flash Attention）、模型层（GQA）、应用层（上下文管理）三个层面给出了组合方案。面试官考的是你对 Attention 复杂度问题的工程化思考——不是“知道 N² 很大”，而是“知道在 Agent 场景下具体大在哪、怎么在不同层级上逐个击破”。

---



### Q：Token 过长导致的 Attention 稀释现象为什么会导致 Agent 的指令遵循能力下降？

> 来源：淘天 AI Agent 一面

**新手答**：“上下文太长模型就处理不好。”

**高手答**：

这个问题的核心在于 **Softmax 注意力的概率质量守恒**——注意力分数经过 softmax 后总和恒为 1，当序列长度从 N 增长到 10N，每个 token 能分到的平均注意力权重就从 1/N 缩小到 1/10N。这就是 **Attention 稀释（Attention Dilution）**。

**Softmax 稀释的数学直觉**：

```text
Attention(Q, K, V) = softmax(QK^T / √d_k) · V

softmax 输出是概率分布，总和 = 1
  - 4K 上下文：每个 token 平均注意力 ≈ 1/4000 = 0.025%
  - 100K 上下文：每个 token 平均注意力 ≈ 1/100000 = 0.001%

系统指令通常在序列开头，占比固定（比如 200 token）：
  - 4K 上下文：系统指令占比 200/4000 = 5%
  - 32K 上下文：系统指令占比 200/32000 = 0.625%
  - 100K 上下文：系统指令占比 200/100000 = 0.2%
```

**为什么系统指令最先“被遗忘”**：

```mermaid
flowchart LR
    A[“系统指令\n（序列开头）”] --> B[“大量中间对话\n工具返回结果”]
    B --> C[“最新用户输入\n（序列末尾）”]

    style A fill:#f66,stroke:#333,color:#fff
    style B fill:#ffa,stroke:#333
    style C fill:#6f6,stroke:#333
```

这涉及 **Lost in the Middle** 现象——研究表明模型对序列开头和末尾的关注度最高，中间部分的信息检索准确率可以下降 20% 以上。但当序列极长时，即使是开头的系统指令也会被稀释：

1. **位置编码衰减**：RoPE 等位置编码在长距离上的区分度下降，模型难以精确定位远处的指令 token
2. **KV Cache 中的竞争**：后续对话和工具结果不断注入新 token，这些新 token 在语义上与当前查询更相关，进一步抢占了系统指令的注意力份额
3. **训练分布偏移**：多数模型在中短上下文上训练更充分，超长上下文下的注意力分配模式偏离训练时的分布

**对 Agent 的具体影响**：

| 影响 | 表现 | 示例 |
|------|------|------|
| 指令遵循退化 | 忘记角色设定和输出约束 | 系统指令要求用 JSON 输出，10 轮后开始输出自然语言 |
| 工具选择混乱 | 不再按指令优先级选工具 | 应该先查数据库，却随机调了搜索引擎 |
| 格式约束失效 | 输出格式逐渐偏离模板 | 前几轮严格遵循格式，后面越来越随意 |
| 安全护栏松动 | 安全约束被稀释后更容易被绕过 | 前 3 轮拒绝越狱提示，20 轮后被攻破 |

**工程缓解策略**：

| 策略 | 原理 | 实现成本 |
|------|------|---------|
| **末尾重复注入** | 在每轮输入末尾重复关键指令，利用 recency bias | 低——改 prompt 模板即可 |
| **结构化标记** | 用 `<SYSTEM_INSTRUCTION>` 等特殊标记包裹关键指令，增强显著性 | 低 |
| **上下文压缩** | 定期用模型总结历史对话，只保留关键信息，缩短序列长度 | 中——需要额外一次模型调用 |
| **关键约束外置** | 把核心约束（预算、角色、格式）写入独立状态存储，每轮强制注入 | 中 |
| **滑动窗口 + 锚点** | 历史消息用滑动窗口截断，但系统指令作为锚点始终保留在窗口内 | 中 |

**差距在哪**：新手只说“处理不好”三个字——连症状都没描述清楚。高手从 softmax 的概率守恒出发，解释了注意力稀释的数学机制，再到 Lost in the Middle、位置编码衰减等具体成因，最后给出五种工程缓解策略。面试官考的是你对 Attention 机制的量化理解——不是“知道长了不好”，而是“知道为什么不好、不好到什么程度、怎么缓解”。

---

## 训练策略与实践

### Q：SFT、蒸馏、GRPO 的技术选型——什么时候用什么？

> 来源：阿里国际大模型算法一面 【腾讯金融科技一面追问：蒸馏时如何防止小模型学到大模型的错误推理链】；本轮追问：为什么不直接将蒸馏后的模型用于实时链路？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：这个弱网预测适合用什么模型？千问？LSTM？Transformer？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ac25d49b0692473c8f65654adda82b9b)）；[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；本轮追问：如果让你做多模态模型的蒸馏，你会怎么做？（[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)）；本轮追问：SFT和GRPO的区别是什么？ / OCR为什么一定要做RL？做RL的必要性是什么？（[9.14日美团多模态生成大模型二面](https://www.nowcoder.com/discuss/930520072370606080)）；[海尔 Agent 系统工程师 一面](https://www.nowcoder.com/discuss/949356321336205312)；[百度推荐算法日常实习面试](https://www.nowcoder.com/discuss/953259010898079744)；[科大讯飞后训练强化学习一面](https://www.nowcoder.com/discuss/952962325076635648)

**新手答**：“数据多就 SFT，数据少就蒸馏。”

**高手答**：

这三种方法解决的是**不同层次的问题**，不是简单的“数据多少”能决定的：

| 方法 | 核心作用 | 最适合的场景 |
|------|---------|------------|
| **SFT（监督微调）** | 教模型特定格式、领域知识或行为模式 | 有高质量（输入, 输出）标注对，需要格式遵循或领域适配 |
| **蒸馏（Distillation）** | 把大模型的能力迁移到小模型 | 有强大的教师模型，需要低成本部署 |
| **GRPO/RLHF** | 对齐人类偏好，提升推理质量 | SFT 到瓶颈后，需要超越监督学习上限 |

**决策框架**：

| 条件 | 推荐方法 | 原因 |
|------|---------|------|
| 有高质量标注数据 + 格式/领域适配 | SFT | 直接学习目标分布 |
| 有大模型但需要部署到小模型 | 蒸馏 | 保留能力，降低成本 |
| SFT 后效果到瓶颈 + 有奖励信号 | GRPO | 超越监督学习上限 |
| 需要提升推理/数学能力 | GRPO > SFT | RL 探索能发现 SFT 数据中没有的推理路径 |
| 数据量少但质量高 | SFT + 蒸馏 | 先 SFT 对齐格式，再蒸馏压缩 |

**为什么推理任务 GRPO 优于 SFT？**

SFT 学的是**模仿**——训练数据里有什么解法，模型就学什么解法，天花板就是数据质量。GRPO 学的是**探索**——模型自己尝试多种解法，通过奖励信号强化成功路径。对于数学和代码任务，GRPO 能发现训练数据中不存在的新推理路径，这是 SFT 做不到的。

**实际工程中的标准流水线**：

```mermaid
flowchart LR
    A["SFT\n建立基线"] --> B["GRPO\n突破 SFT 天花板"]
    B --> C["蒸馏\n压缩部署"]

    style A fill:#6f6,stroke:#333
    style B fill:#ffa,stroke:#333
    style C fill:#69f,stroke:#333
```

先 SFT 建立格式和领域基线 → 再 GRPO 推动能力突破 → 最后蒸馏压缩到部署可用的小模型。三者不是互斥的，而是流水线上的不同阶段。

**GRPO 训练过程中的关键监控指标**：

| 指标 | 健康信号 | 异常信号 |
|------|---------|---------|
| Reward 均值/标准差 | 均值上升，标准差下降（收敛） | 均值不涨或标准差持续很大 |
| KL 散度 | 保持在可控范围内 | 持续发散，说明偏离参考策略太远 |
| 响应长度 | 稳定或缓慢增长 | 长度暴涨——可能是 reward hacking（模型通过拉长回答来刷分） |
| Pass@k（代码/数学） | 稳步提升 | 停滞说明 reward 信号不够好 |
| 组内 Advantage 方差 | 适中 | 太低说明组大小 G 可能太小，区分度不够 |


多模态蒸馏可同时蒸馏教师的文本输出、视觉表征、跨模态对齐和中间层，在图文对、OCR或视频片段上按任务加权，并用真实标注与教师错误过滤验证。OCR不必一定做RL；只有当阅读顺序、字符序列或版面一致性可计算奖励且SFT仍不稳定时，才用RL优化，奖励需防止漏字和版面投机。

**差距在哪**：新手只考虑数据量这一个维度。高手有系统的决策框架——按任务类型、能力差距和部署约束选择方法，清楚 SFT→GRPO→蒸馏的标准流水线，且知道 GRPO 训练过程中该监控什么。面试官考的是你能不能根据实际场景做技术选型，而不是背方法名。

**追问：SFT 为什么不够？什么时候必须上 RL？**

> 来源：快手推荐算法二面

SFT 和 RL 的核心区别是**模仿 vs 探索**：

| 维度 | SFT | RL（GRPO/PPO） |
|------|-----|---------------|
| 学习方式 | 模仿标注数据中的解法 | 自己探索，奖励信号引导 |
| 天花板 | 训练数据的质量上限 | 可以超越训练数据 |
| 适合任务 | 格式对齐、领域适配、知识注入 | 推理、创造性问题解决、偏好对齐 |

**SFT 不够的三个典型场景**：

1. **训练数据中没有最优解法**：数学题的标准答案只有一种解法，但可能存在更优雅的推理路径——SFT 永远学不到数据里没有的东西，RL 能通过探索发现
2. **需要对齐人类偏好，而偏好难以显式标注**：“哪个回答更好”比“写一个完美回答”容易标注得多——这正是 RL 从偏好对中学习的优势
3. **模型已经“会”但不够“精”**：SFT 后模型能做对 60% 的题，但剩下 40% 不是“不知道”而是“推理不够严谨”——RL 通过反复尝试和奖励反馈来强化严谨推理

**判断是否需要上 RL 的决策标准**：

```text
SFT 后评估 → pass@1 和 pass@k 的差距大吗？

差距大（如 pass@1=40%, pass@k=80%）：
  → 模型"会"但不稳定，RL 能稳定输出质量 ✅ 上 RL

差距小（如 pass@1=40%, pass@k=45%）：
  → 模型根本不会，RL 也救不了 ❌ 先加数据/换模型

pass@1 已经很高（>90%）：
  → SFT 已经够了 ❌ 不需要 RL
```

核心洞察：**pass@1 和 pass@k 的差距是 RL 价值的最好预测指标**——差距大说明模型有潜力但不稳定，RL 的作用就是把 pass@k 的能力稳定到 pass@1。

---

### Q：GRPO 的 Loss 函数、Advantages 计算与信用分配机制

> 来源：阿里国际大模型算法一面 【阿里国际一面追问：GRPO训练中观测什么指标】；本轮追问：为什么用一个头？loss 和 reward 怎么设计？（[本轮追问](https://www.nowcoder.com/feed/main/detail/2981f94b70954a38bd30804a7a3071af)）；本轮追问：GRPO训练过程中要看什么指标？ / DAPO的loss计算方式和GRPO有什么区别？ / GRPO为什么不需要value model？ / trajectory-level reward和token-level optimization之间有什么gap？ / Token级训练里credit assignment不精确的问题如何解决？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；本轮追问：写一下DPO和GRPO的损失函数。（[9.14日美团多模态生成大模型二面](https://www.nowcoder.com/discuss/930520072370606080)）；本轮追问：GRPO 跟 PPO 在奖励归因上有什么差异？为什么 GRPO 不需要 critic？（[字节 AI Agent 开发 一面（抖音电商 · 一面掉池子里面了）](https://www.nowcoder.com/discuss/932407145864130560)）；[字节跳动 Data 广告部门一面](https://www.nowcoder.com/discuss/944237470399332352)；[海尔 Agent 系统工程师 一面](https://www.nowcoder.com/discuss/949356321336205312)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)；[百度推荐算法日常实习面试](https://www.nowcoder.com/discuss/953259010898079744)

**新手答**：“就是 RLHF 的 loss。”

**高手答**：

GRPO 的 Loss 函数看起来和 PPO 类似，但每一项的计算方式都不同：

```text
L_GRPO = -E[min(r(θ)·A, clip(r(θ), 1-ε, 1+ε)·A)] + β·KL(π_θ ∥ π_ref)
```

其中 r(θ) = π_θ(o|q) / π_old(o|q) 是重要性采样比率。

**Advantages 的计算——“Group Relative”的含义**：

GRPO 名字中的“Group Relative”指的就是 Advantages 的计算方式：

1. 对每个 query q，用当前策略采样 G 个响应 {o_1, ..., o_G}
2. 用奖励模型（或规则）得到每个响应的奖励 {r_1, ..., r_G}
3. **组内标准化**：A_i = (r_i - mean(r)) / std(r)

```text
举例：query = "求解 x² - 5x + 6 = 0"
采样 5 个响应，奖励分别为 [1.0, 0.0, 1.0, 0.5, 0.0]

mean = 0.5, std = 0.447
A = [1.12, -1.12, 1.12, 0, -1.12]

正 Advantage → 强化（比组内平均好）
负 Advantage → 抑制（比组内平均差）
零 Advantage → 不变（刚好等于平均）
```

**为什么用 Advantages 而不是原始奖励？**

| 问题 | 原始奖励 | 组内相对 Advantages |
|------|---------|-------------------|
| 方差 | 高——简单题高分，难题低分，梯度波动大 | 低——每组内标准化，消除题目难度差异 |
| 基线 | 无——所有正奖励都强化，即使是组内最差的 | 组均值自动充当基线，只强化组内较好的 |
| 方向信号 | 模糊——奖励 0.6 是好是差取决于任务难度 | 清晰——正值就是比同组平均好，负值就是差 |

组内均值本质上等价于 PPO 中 Critic 提供的基线，但**不需要训练额外的 Value Model**——这正是 GRPO 去掉 Critic 的关键。

**信用分配——从序列级奖励到 token 级学习**：

GRPO 对整个响应只给一个奖励 R，但梯度更新是 token 级别的。这中间的映射是怎么做的？

通过自回归分解，序列级的 log 概率等于每个 token 的 log 概率之和：

```text
log π_θ(o|q) = Σ_{t=1}^{T} log π_θ(o_t | q, o_{<t})
```

序列级的 Advantage A_i **均匀地乘到每个 token 的 log 概率上**。这意味着：

- 高奖励序列 → 序列中**所有** token 都被强化
- 低奖励序列 → 序列中**所有** token 都被抑制

**这是一个粗粒度的信用分配**。一个正确的解题过程中可能有几步冗余推理（幸运的错误），一个错误的解题过程中可能有几步是对的——但 GRPO 无法区分。

**信用分配粗糙的缓解方式**：

| 缓解策略 | 原理 |
|---------|------|
| 大组 G + 大量训练步 | 统计上，好 token 被强化的频率始终高于坏 token，长期收敛到正确方向 |
| Token 级 KL 惩罚 | KL 项是逐 token 计算的，对偏离参考策略过大的 token 提供细粒度的纠偏信号 |
| 过程奖励模型（PRM） | 不只给最终结果打分，给每一步推理打分——将信用分配从序列级细化到步骤级（前沿研究方向） |

**PPO vs GRPO 信用分配对比**：

| 维度 | PPO | GRPO |
|------|-----|------|
| Advantage 粒度 | Token 级（GAE 逐步计算） | 序列级（整个响应一个 Advantage） |
| 是否需要 Critic | 是——Critic 提供每步的 V(s) | 否——用组内均值替代 |
| 信用分配精度 | 高——每个 token 有独立的 Advantage | 低——所有 token 共享同一个 Advantage |
| 训练成本 | 高——需要训练和 Policy 同等规模的 Value Model | 低——不需要额外模型 |

GRPO 用信用分配的精度换取了工程上的简洁性——去掉 Critic 后训练成本大幅降低，且实验证明在数学和代码任务上效果不逊于 PPO。


训练监控有效组比例、奖励/通过率、优势方差、KL、熵、clip比例、梯度及长度分布。DPO为-log sigmoid(β[(logπθ(y+)-logπref(y+))-(logπθ(y-)-logπref(y-))])；DAPO通常在GRPO上做动态采样、非对称裁剪和token级归一化，具体以实现为准。

**追问补充**：奖励可拆为可验证的正确性、格式、效率与安全约束，但不能把任意加权总分当作真实任务价值。按成功与失败样本回放，检查各分量尺度、投机行为和组内方差；复杂任务中保留必要的恢复调用，避免只奖励短轨迹而牺牲结果质量。

**差距在哪**：新手把 GRPO 当黑箱，只知道“是 RLHF 的一种”。高手能写出完整的 Loss 函数，解释为什么组内相对 Advantages 能在去掉 Critic 的同时保持方差可控，并清楚 GRPO 信用分配的核心局限（序列级奖励均匀分配到所有 token）以及缓解方法。面试官考的是你对 GRPO 数学细节的理解深度——不是“知道 GRPO 不需要 Critic”，而是“知道为什么不需要、代价是什么”。

**追问：GRPO 训练时奖励全 0 或全 1 怎么办？单步就能判对错的题目还需要 GRPO 吗？**

> 来源：快手大模型推荐算法一面 / 美团大模型应用算法一面

**全 0 / 全 1 奖励问题——Advantages 退化**：

当同一组 G 个采样的奖励全部相同时，std(r) = 0，组内标准化公式 A_i = (r_i - mean) / std 会除零或全部为 0——梯度信号消失，这组样本对训练完全无贡献。

| 情况 | 根因 | 对训练的影响 | 解决方案 |
|------|------|------------|---------|
| 全 0（全错） | 题目太难，当前策略无法生成正确答案 | Advantages 全 0，无学习信号 | 课程学习：先用简单题热身，逐步增加难度 |
| 全 1（全对） | 题目太简单，任何采样都能做对 | Advantages 全 0，无区分信号 | 移除已“学会”的简单题，动态调整训练集 |
| 同质化 | 组大小 G 太小或 temperature 太低 | 采样多样性不够，容易全同 | 增大 G（如 16→64）+ 提高采样 temperature |

**工程上的标准做法**：

```text
1. 动态题目过滤：每个 epoch 前预跑一轮评估，移除 pass rate > 0.95 和 < 0.05 的题目
2. 分桶采样：按题目难度分桶，训练时从中等难度桶多采样
3. std 兜底：当 std(r) < ε 时，跳过该组不计算梯度，避免数值不稳定
4. 混合奖励：不只看最终结果对错（0/1），加入格式分、步骤分等连续奖励，增加区分度
```

**单步问题是否需要 GRPO？**

对于“查 x 的值”这类**单步就能判对错**的题目，GRPO 仍然有价值，但价值来源不同：

- **SFT 只学一条路径**：训练数据里怎么解，模型就怎么解。如果数据里的解法对当前模型来说很难模仿，SFT 效率低
- **GRPO 探索多条路径**：采样 G 个解法，奖励高的强化、低的抑制。即使是单步问题，模型可能有多种表述/格式/中间推理方式，GRPO 能找到当前模型最容易复现的那条

但如果题目真的简单到所有采样都对（全 1 问题），那确实不需要 GRPO——这类题 SFT 就能搞定，用 GRPO 反而浪费算力。判断标准是**当前模型在该题上的 pass rate 是否在 0.1-0.9 之间**——只有在这个区间内，GRPO 的组内对比才有区分度。

---

### Q：DP、DDP、TP、PP——分布式训练并行策略的区别与选型？

> 来源：荣耀大模型算法实习一面【[0907 百度一面 （AI Infra）](https://www.nowcoder.com/feed/main/detail/91f5187146864de5878349a2ecf497ce)追问：大模型中的大矩阵乘法，例如流水线并行或张量并行，你了解吗？】；[字节算法（Agent）凉经](https://www.nowcoder.com/feed/main/detail/6d80836574e647d39eb9842dc4131ace)；[腾讯混元 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/848f8b4430be4385ba403732f3a64cd0)；[华为 后训练与强化学习实习一面](https://www.nowcoder.com/feed/main/detail/bd8dc3f838c541bfbf8c5689f2fc2bac)；[曦望 AI Platform 二面](https://www.nowcoder.com/feed/main/detail/b46f3f7761a04a3ea9070c60116f75db)；[科大讯飞高性能算子开发二面](https://www.nowcoder.com/feed/main/detail/90eae09ffb204b7fac78de49c68c29df)

**新手答**：“多卡就用数据并行。”

**高手答**：

分布式训练的四种并行策略解决的是**不同瓶颈**，不是“多卡就行”：

| 并行策略 | 全称 | 切分什么 | 解决什么瓶颈 |
|---------|------|---------|------------|
| **DP** | Data Parallelism | 数据 | 训练速度（单卡吞吐不够） |
| **DDP** | Distributed Data Parallelism | 数据 | DP 的通信效率（AllReduce 替代 PS） |
| **TP** | Tensor Parallelism | 模型层内的权重矩阵 | 单层参数太大，一张卡放不下 |
| **PP** | Pipeline Parallelism | 模型的层（跨层切分） | 总参数太多，一张卡放不下 |

**DP vs DDP——数据并行的两代方案**：

```text
DP（PyTorch DataParallel）：
  主卡聚合梯度 → 主卡更新参数 → 广播到其他卡
  问题：主卡成为通信瓶颈，GPU 利用率不均衡

DDP（DistributedDataParallel）：
  每张卡独立前向+反向 → AllReduce 同步梯度 → 各卡独立更新
  优势：无主卡瓶颈，通信与计算可重叠（bucket gradient AllReduce）
```

生产环境**只用 DDP，不用 DP**——DP 的主卡瓶颈在多卡场景下严重拖慢训练速度。

**TP vs PP——模型并行的两种切法**：

```text
TP（层内切分）：
  一个 Attention 层的 Q/K/V 权重矩阵按列切分到多张卡
  → 每张卡算一部分，再 AllReduce 合并
  → 通信频繁（每层都要通信），但延迟低（层内并行）

PP（层间切分）：
  前 N 层放卡 0，后 N 层放卡 1
  → micro-batch 流水线调度，减少 bubble（空闲等待）
  → 通信少（只在层间边界传激活值），但有 pipeline bubble
```

**选型决策框架**：

```mermaid
flowchart TB
    Q["模型放得下单卡吗？"] -->|"是"| A["DDP\n（数据并行加速训练）"]
    Q -->|"否"| Q2["单层放得下单卡吗？"]
    Q2 -->|"是"| B["PP + DDP\n（层间切分 + 数据并行）"]
    Q2 -->|"否"| C["TP + PP + DDP\n（三维并行）"]
```

**实际大模型训练的三维并行**：

训练 70B+ 的大模型时，通常三种并行同时使用：

| 维度 | 策略 | 范围 |
|------|------|------|
| 节点内（同机多卡） | TP | 利用 NVLink 高带宽，适合频繁通信 |
| 节点间（跨机） | PP | 跨机带宽低，PP 通信量小 |
| 全局 | DDP | 在 TP+PP 分组上再做数据并行 |

Megatron-LM 和 DeepSpeed 的 3D 并行就是这个思路：TP 在机内、PP 在机间、DDP 在全局。

**追问补充**：按 Megatron 常见布局，线性层可沿输出特征做 Column Parallel、沿输入特征做 Row Parallel；后者把局部结果归约，前者是否 gather 取决于下游是否消费分片。QKV/FFN 第一层常列切，输出投影/FFN 第二层常行切。增加 TP 会缩小本地矩阵，也会放大通信占比。还要区分 Sequence Parallel 与 Context Parallel：前者常分摊 LayerNorm、Dropout 等激活，后者把注意力序列分布到多卡，需要交换跨卡 K/V；不能把所有序列切分都叫同一种机制。具体边界见 [Megatron 并行策略文档](https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/parallelism-guide.html)。

**差距在哪**：新手只知道“多卡数据并行”。高手区分了四种并行策略的适用场景——DP/DDP 解决速度问题，TP/PP 解决显存问题，且知道生产环境的三维并行组合方案。面试官考的是你对大模型训练基础设施的系统性理解。

---

### Q：设计一个训练集构建方案——500 条样本覆盖 200+ 查询模式，如何设计数据生产流？

> 来源：淘天 AI Agent 一面（场景题）；本轮追问：设计一个给大模型提供训练数据的数据流动链路，要求数据需要被归一化，并且任何服务的 CPU 和 GPU 资源都稀缺、随时可能宕机。（[奇怪の字节二面面经（大概率凉经）](https://www.nowcoder.com/feed/main/detail/bcf0b8497fcb4982b2292cafbcb08d69)）；本轮追问：数据主要由 AI 生成，如何保证数据集质量和覆盖度？（[字节Agent开发后端 日常实习一面凉面](https://www.nowcoder.com/discuss/932295617999622144)）；本轮追问：图文数据怎么构建？（[阿里千问C端一面凉经-7.2](https://www.nowcoder.com/discuss/932006434923958272)）；[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)；[小米预测算法一面](https://www.nowcoder.com/feed/main/detail/f4e8f2bb1f254bc29b2e22d2b9dfadaa)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)；[阿里云 AI 评测工程师 MaaS 评测 一面](https://www.nowcoder.com/feed/main/detail/472458811ea24fd9bc22dbd1780dbd9a)

**新手答**：“让标注团队写 500 条 SQL。”

**高手答**：

500 条真实标注覆盖 200+ 模式，意味着**每个模式平均不到 2.5 条样本**——纯靠人工标注不可能覆盖所有模式的变体。必须用**真实标注 + 合成数据 + 质量控制**的三阶段生产流。

**整体数据生产流**：

```mermaid
flowchart TB
    subgraph stage1["阶段一：种子数据分析"]
        A1["500 条真实标注"] --> A2["按查询模式分类\n（单表/多表/聚合/嵌套/...）"]
        A2 --> A3["统计每个模式的覆盖量\n找出覆盖不足的模式"]
    end

    subgraph stage2["阶段二：数据合成"]
        B1["模板化合成\n基于 SQL 模板 + 槽位替换"]
        B2["LLM 改写合成\n基于种子样本做多样化改写"]
        B3["Schema 驱动合成\n根据表结构自动生成合理 query"]
    end

    subgraph stage3["阶段三：质量控制"]
        C1["SQL 可执行性校验\n在真实数据库上运行"]
        C2["语义一致性校验\nNL-SQL 对是否语义匹配"]
        C3["难度标签标注\n简单/中等/困难"]
    end

    stage1 --> stage2 --> stage3
    C3 --> D["最终训练集\n~2000-3000 条"]
```

**阶段一：种子数据分析**

先对 500 条真实标注做分类，理清覆盖现状：

| 查询模式 | 示例 | 真实标注量 | 需合成量 |
|---------|------|----------|---------|
| 单表简单查询 | `SELECT name FROM users WHERE age > 30` | 80 条 | 少量 |
| 多表 JOIN | `SELECT ... FROM orders JOIN products ON ...` | 60 条 | 中等 |
| 聚合 + GROUP BY | `SELECT dept, COUNT(*) FROM ... GROUP BY dept HAVING ...` | 40 条 | 中等 |
| 嵌套子查询 | `SELECT ... WHERE id IN (SELECT ...)` | 20 条 | 大量 |
| 窗口函数 | `SELECT ..., ROW_NUMBER() OVER (PARTITION BY ...)` | 5 条 | 大量 |
| 多条件组合 | `WHERE A AND (B OR C) AND D BETWEEN ...` | 30 条 | 中等 |

**阶段二：合成策略（三种互补）**

**策略一：模板化合成（覆盖率优先）**

```text
模板："查询 {表名} 中 {条件列} {比较符} {值} 的 {目标列}"
→ SQL：SELECT {目标列} FROM {表名} WHERE {条件列} {比较符} {值}

通过枚举表名、列名、比较符、值的组合，快速生成大量基础样本
优点：100% SQL 合法，生成快
缺点：自然语言表述单一，不够多样
```

**策略二：LLM 改写合成（多样性优先）**

```text
输入：种子样本 (NL, SQL) + 指令"用 5 种不同的自然语言表述描述同一个查询意图"
输出：5 条不同表述的 NL，对应同一个 SQL

例：
  原始："查询年龄大于 30 的用户姓名"
  改写1："帮我找出超过 30 岁的用户叫什么"
  改写2："30 岁以上的人的名字有哪些"
  改写3："列出年纪在 30 以上的用户"
```

**策略三：Schema 驱动合成（复杂模式优先）**

```text
输入：数据库 Schema（表结构 + 外键关系）
过程：
  1. 随机选择 2-3 张表，根据外键关系确定 JOIN 条件
  2. 随机选择聚合函数、WHERE 条件、ORDER BY
  3. 组装成合法 SQL
  4. 用 LLM 为这条 SQL 生成自然语言描述

优点：能自动覆盖复杂模式（多表 JOIN + 聚合 + 嵌套）
缺点：生成的 NL 需要人工审核
```

**阶段三：质量控制**

```text
三重校验：
1. SQL 可执行性 → 在真实数据库上 RUN，报错的丢弃
2. 结果合理性 → 查询结果不为空且不是全表（太宽泛的 query 无意义）
3. NL-SQL 一致性 → 用另一个 LLM 做 back-translation：SQL → NL'，
   比较 NL' 和原始 NL 的语义一致性，不一致的标记人工审核
```

**迭代优化闭环**：

训练集不是做完就结束——训完模型后还要做**错误分析驱动的迭代**：

```text
训练模型 → 在验证集上评估 → 收集错误预测
→ 分析错误集中在哪些模式（如 HAVING 子句、嵌套子查询）
→ 针对性合成这些模式的更多样本 → 重新训练 → 验证改进
```


补充可落地的数据链路：原始数据入不可变存储，随后按统一字段、编码、尺寸和标签规范归一化，生成带版本的样本；队列、检查点、幂等写入、超时重试和死信队列保证服务宕机可恢复，并用配额调度稀缺 CPU/GPU。AI 生成数据需去重、去泄漏、规则校验加分层抽样人工复核，按模式和难例看覆盖；图文样本同时保存图片、文本、关联 ID、OCR/描述及对齐校验。

**追问补充**：数据来源应包括线上真实查询日志、业务数据库 Schema、历史 SQL、人工编写样本和失败案例；先脱敏并去重，再按模式分层抽样。标注需制定意图、约束、SQL 和结果正确性规范，由熟悉业务的标注者执行，双人复核分歧并抽检回流，保留来源与版本信息。

**追问补充**：标注应明确意图、槽位、SQL 或结果的判定规则，使用双人校准与一致性抽检。样本按查询模式、难度和真实频率分层，先测现有种子覆盖与错因，再决定扩增规模；近重复及同源变体必须留在同一划分，冻结独立长尾测试集，不能混入训练。

**差距在哪**：新手想到的是“找人标 500 条”。高手设计了三阶段生产流——种子分析定方向、三种合成策略互补、三重质量校验兜底——且有迭代优化闭环。面试官用这个场景题考的是你面对“数据不够”时的工程化思维——不是“多标点数据”，而是“用最少的真实数据撬动最大的覆盖”。

---

### Q：vLLM 的 PagedAttention 原理是什么？解决了什么问题？

> 来源：快手AI应用开发一面【[华为 - 大模型算法岗（AI Infra / 训练优化）](https://www.nowcoder.com/discuss/926272625410674688)追问：vLLM PagedAttention 如何解决碎片？】【[阿里巴巴（阿里云）- Agent Infra](https://www.nowcoder.com/discuss/926273487512113152)追问：vLLM 的 PagedAttention 如何解决显存碎片问题？】；本轮追问：KV Cache 解决了什么问题？有哪些常见优化方法？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：vLLM 的主要优化点是什么？（[pdd ai infra 提前批 一面面经](https://www.nowcoder.com/discuss/930808011218571264)）；[科大讯飞 推理工程部 AI Infra 一面](https://www.nowcoder.com/discuss/944283905056665600)

**新手答**：“vLLM 速度快，用了一些优化。”

**高手答**：

PagedAttention 解决的核心问题是：**KV Cache 的内存碎片化和浪费**。

**背景问题**：LLM 推理时，每个请求需要一块连续内存存储 KV Cache（Key-Value 缓存），长度等于序列长度。传统方案预分配最大长度的连续内存块——但实际请求长度不一，导致大量内存碎片和浪费（浪费率可达 60-80%）。

**PagedAttention 的核心思想**：借鉴操作系统的虚拟内存分页机制——把 KV Cache 拆成固定大小的“页”（block），按需分配，不要求物理连续。

```text
传统方案：每个请求预分配 max_seq_len 的连续内存
          → 短请求浪费大量空间，无法服务更多并发

PagedAttention：KV Cache 分成固定大小的 block（如 16 tokens/block）
          → 按需分配 block，用页表映射逻辑地址到物理地址
          → 不同请求的 block 可以交错存储在 GPU 显存中
```

**具体机制**：

| 组件 | 作用 |
|------|------|
| Block | 固定大小的 KV Cache 存储单元（如 16 tokens 的 K 和 V） |
| Block Table | 每个序列维护一个页表，记录逻辑 block → 物理 block 的映射 |
| Block Allocator | 管理空闲 block 池，按需分配和回收 |
| Copy-on-Write | 多个序列共享相同前缀时（beam search），共享 block 直到分叉 |

**解决的三个关键问题**：

1. **内存碎片**：block 固定大小，无碎片；分配回收都是整 block 操作
2. **内存浪费**：按需分配，序列结束立即回收；不预分配最大长度
3. **并发吞吐**：同样的 GPU 显存能服务 2-4 倍的并发请求（因为浪费减少了）

**和操作系统虚拟内存的类比**：

| OS 概念 | PagedAttention 对应 |
|---------|-------------------|
| 虚拟页 | 逻辑 block（序列中的第 i 个 block） |
| 物理页帧 | 物理 block（GPU 显存中的实际存储位置） |
| 页表 | Block Table |
| 缺页中断 | 序列生成新 token 时分配新 block |


vLLM 的优化不止 PagedAttention：调度器采用连续批处理，让完成请求释放出的槽位立即被新请求利用；同时通过高效 CUDA 算子、CUDA Graph、前缀缓存和量化等减少调度、访存或计算开销。实际收益需结合并发度、输入输出长度和硬件 Profile 验证，不能只归因于分页。

**追问补充**：PagedAttention主要优化 KV Cache 的物理分配、碎片和共享；Continuous Batching 主要优化调度，把不同请求的 Prefill/Decode 动态编入批次，减少等待和空槽。两者可叠加：前者提高显存利用率与并发上限，后者提高 GPU 执行效率，需分别通过显存占用、批次利用率和吞吐验证。

**差距在哪**：新手只知道“vLLM 快”——没有触及原理。高手从 KV Cache 内存问题出发，讲清了分页思想和具体机制，且用 OS 虚拟内存做类比让面试官秒懂。面试官考的是你对推理优化底层原理的理解——不是调参，是理解为什么这个设计能提升吞吐。

---

### Q：GQA 和 MLA 的原理是什么？各自解决什么问题？

> 来源：阿里国际AI算法一面；本轮追问：Transformer的原理是什么？（[本轮追问](https://www.nowcoder.com/discuss/927969546672046080)）；本轮追问：GQA 主要解决什么问题？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；[小鹏二面](https://www.nowcoder.com/feed/main/detail/7c2fa3dd92014d038603ba388fb078f4)；[淘天 AI应用研发 一面](https://www.nowcoder.com/discuss/942091198347345920)

**新手答**：“都是注意力机制的变体，用来加速推理。”

**高手答**：

GQA 和 MLA 解决的核心问题相同——**KV Cache 的显存开销**，但思路完全不同：

**GQA（Grouped Query Attention）**

标准 MHA 中每个 Query Head 有独立的 KV Head（如 32 个 Q Head → 32 对 KV Head）。GQA 的做法是**多个 Q Head 共享一组 KV Head**：

```text
MHA:  32 Q Heads → 32 KV Heads（全独立）
GQA:  32 Q Heads → 8 KV Groups（每 4 个 Q 共享 1 对 KV）
MQA:  32 Q Heads → 1 KV Head（极端共享）
```

效果：KV Cache 缩小到 1/4（8 组 vs 32 组），推理时显存占用和带宽压力大幅降低。GQA 是 MHA 和 MQA 的折中——MQA 太激进导致质量下降，GQA 在速度和质量间找到平衡。Llama 2/3、Mistral 都用 GQA。

**MLA（Multi-head Latent Attention）**

DeepSeek-V2 提出的方案，思路更激进：不是共享 KV Head，而是把 KV **压缩到低维隐空间**再缓存：

```text
标准 MHA: 缓存完整的 K, V 矩阵 → 显存 O(n * d_model)
MLA: KV → 低秩投影 → 缓存压缩后的 latent → 推理时再解压还原
```

等价于对 KV Cache 做了一次有损压缩，压缩比可达 10x+。而且 MLA 兼容长上下文——即使序列很长，缓存的 latent 体积也远小于完整 KV。

**对比选型**：

| 维度 | GQA | MLA |
|------|-----|-----|
| 核心思想 | 共享 KV Head | 压缩 KV 到低维 latent |
| KV Cache 压缩比 | 4-8x | 10x+ |
| 实现复杂度 | 低（改分组即可） | 高（需要额外投影层） |
| 代表模型 | Llama 3, Mistral | DeepSeek-V2/V3 |
| 适合场景 | 通用、工程简单 | 超长上下文、极限显存优化 |

**追问补充**：还可沿两个轴区分注意力变种：MHA、GQA、MQA 改变 Query 头共享 KV 头的方式；局部、稀疏或线性注意力改变连接范围或计算方法。在相同头维度和精度下，MQA 比标准 MHA 使用更少的 KV 缓存，但质量变化需要实测，不能推断它比所有压缩方案都省。参见 [GQA 论文](https://arxiv.org/abs/2305.13245)。

**差距在哪**：新手只知道“GQA 比 MHA 快”。高手能清晰区分两种方案的压缩思路（共享 vs 低秩投影）、压缩比差异、以及各自的工程取舍。面试官考的是你对注意力机制显存优化的理解深度。

---

### Q：什么是灾难性遗忘？微调时如何缓解？

> 来源：字节春招大模型测开一面【[阶跃星辰（Stepfun）- 大模型算法岗（Post-train）](https://www.nowcoder.com/discuss/926273007276814336)追问：后训练中避免灾难性遗忘的方法？】；[本轮来源](https://www.nowcoder.com/discuss/926463586325495808)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)

**新手答**：“就是模型学了新东西忘了旧东西。”

**高手答**：

灾难性遗忘（Catastrophic Forgetting）是神经网络的固有问题：当模型在新任务/新数据上训练时，权重更新会覆盖掉之前学到的知识，导致旧任务性能急剧下降。

**为什么会发生**：

神经网络的知识存储在权重中，且是**分布式存储**——同一组权重同时承载多个任务的知识。当新任务的梯度更新这些权重时，旧任务的“记忆”就被破坏了。这不像数据库可以增量写入，更像是在同一块画布上反复覆盖绘画。

**大模型微调中的典型表现**：

- 垂直领域 SFT 后，模型在通用 benchmark 上分数暴跌
- 学会了新格式/新任务，但之前能做的基础任务（数学、代码、常识问答）退化
- 多轮 RLHF 后模型变得过度安全、回避性强，丧失有用性

**缓解方案（按成本从低到高）**：

1. **LoRA/QLoRA** — 冻结原始权重，只训练低秩增量。原始知识完整保留在冻结参数中，新知识存储在 LoRA adapter 中
2. **数据混合（Replay）** — 微调数据中混入一定比例的通用数据（如 5-10% 的 pretraining 数据），防止通用能力退化
3. **学习率控制** — 用极小的学习率（1e-5 量级）做 SFT，限制权重偏移幅度
4. **EWC（弹性权重巩固）** — 计算每个参数对旧任务的重要性，重要参数的更新幅度受约束
5. **模型合并（Model Merging）** — 分别微调多个 adapter，最后用 TIES/DARE 等方法合并权重，保留各任务能力

**实际工程中最常用的组合**：LoRA + 数据混合 + 小学习率。三者叠加基本能解决 90% 的遗忘问题。

**追问补充**：过拟合要对比训练集与独立验证集的 loss 和任务指标，并监控旧能力回归；可清洗去重训练数据、调整轮数与学习率、早停或正则化。若回放旧任务，应使用独立的训练回放数据，不能将验证集混入训练；LoRA 也不自动消除过拟合或遗忘。

**差距在哪**：新手只知道现象。高手能解释底层原因（权重分布式存储 + 梯度覆盖），并给出分层的缓解方案，且知道实际工程中用哪几招组合最有效。面试官考的是你对微调风险的认知和工程应对。

---

### Q：BF16 与 FP32 精度差异及训练推理选型？

> 来源：爱奇艺大模型算法岗二面；本轮追问：BF16 和 FP 类型小数点位数有什么差异？什么场景下差异会被放大？（[本轮追问](https://www.nowcoder.com/feed/main/detail/64868531af8d424b8aa55f46e313b478)）；本轮追问：你使用 Tensor Core 时用的实际精度（[0915 百度二面](https://www.nowcoder.com/feed/main/detail/d4397071257a4ea69735f7f0a8f7dc1e)）；[后摩智能 大模型量化技术面试](https://www.nowcoder.com/feed/main/detail/f80f421b5bcf4dc08cc51e99f129c3ce)；[清微智能 高性能方向一面](https://www.nowcoder.com/feed/main/detail/d1a72fe70eb74446b8947a4648c7337a)

**新手答**：“BF16 精度低但快，FP32 精度高但慢。”

**高手答**：

BF16（Brain Float 16）和 FP32 的核心区别在于**位数分配**：

```text
FP32: 1 bit 符号 + 8 bit 指数 + 23 bit 尾数 → 高精度，大动态范围
FP16: 1 bit 符号 + 5 bit 指数 + 10 bit 尾数 → 动态范围小，容易溢出
BF16: 1 bit 符号 + 8 bit 指数 + 7 bit 尾数  → 动态范围=FP32，精度有损
```

**BF16 的设计哲学**：牺牲尾数精度（7 bit vs FP32 的 23 bit），保留完整的指数范围（8 bit）。这意味着：
- 能表示和 FP32 一样大/小的数（不会溢出）
- 但每个数的精度只有 FP32 的 1/65000

**为什么大模型训练优先选 BF16 而非 FP16**：

FP16 的指数只有 5 bit，动态范围是 [6e-8, 65504]。大模型训练中梯度经常超出这个范围（梯度爆炸/消失），需要额外做 Loss Scaling。BF16 的动态范围和 FP32 相同，**无需 Loss Scaling**，训练稳定性大幅提升。

**选型决策**：

| 场景 | 推荐精度 | 原因 |
|------|---------|------|
| 预训练 | BF16 混合精度 | 稳定、显存减半、速度翻倍 |
| SFT 微调 | BF16 | 同上，且 LoRA 的小参数量对精度不敏感 |
| 推理服务 | FP16 或 INT8/INT4 | 追求极致速度，量化后精度损失可接受 |
| 科学计算/小模型 | FP32 | 精度要求高，显存不是瓶颈 |
| 梯度累积的 master weights | FP32 | 确保梯度累加不丢精度 |

**混合精度训练的标准做法**：

```text
前向计算：BF16（快、省显存）
反向计算：BF16（快）
梯度累积：FP32（防精度丢失）
权重更新：FP32 master copy → 转回 BF16 给下一轮
```


实际使用 Tensor Core 时，通常以 BF16 作为输入和矩阵乘精度，并采用 FP32 累加；具体由硬件、算子和自动混合精度配置决定。可通过算子日志、计算图或 profiler 核验，不能只看模型的参数 dtype。

**差距在哪**：新手只知道“低精度快高精度准”。高手能从位数分配角度解释 BF16 vs FP16 的本质区别（指数位相同/不同 → 动态范围差异），且知道混合精度训练中不同阶段用不同精度的原因。面试官考的是你对训练工程细节的掌握程度。

---

### Q：Token 和字符有什么区别？

> 来源：淘宝闪购 AI应用研发 一面；本轮追问：Token 化和 Embedding 有什么区别？（[本轮追问](https://www.nowcoder.com/discuss/927381090602348544)）；[淘天 AI应用研发 一面](https://www.nowcoder.com/discuss/942091198347345920)

**新手答**：“Token 就是模型切分文字的最小单位，一个词就是一个 token。”

**高手答**：

Token 和字符是两个不同层次的概念，理解它们的关系对 Agent 开发中的成本估算、上下文管理、Prompt 设计都有直接影响。

**字符（Character）**：人类可读的最小文本单位。一个中文字是一个字符，一个英文字母也是一个字符。

**Token**：模型处理文本的最小单位。模型不直接处理字符，而是先用 **Tokenizer** 把文本切分成 token 序列，再转成数字 ID 输入模型。

**Tokenizer 的工作原理（BPE 算法）**：

主流的 Tokenizer 使用 BPE（Byte Pair Encoding）算法——从字符级别开始，统计训练语料中频繁相邻出现的字符对，逐步合并成更大的子词单元。最终形成一个词表（通常 3-10 万个 token）。

```text
英文示例："unhappiness"
→ ["un", "happiness"]  (常见前缀单独成 token)
→ 2 个 token

中文示例："人工智能"
→ ["人工", "智能"] 或 ["人", "工", "智", "能"]
→ 2-4 个 token（取决于 tokenizer）
```

**中英文的关键差异**：

| 语言 | 粗略换算 | 原因 |
|------|---------|------|
| 英文 | 1 个词 ≈ 1-1.5 个 token | 常见词通常是完整 token |
| 中文 | 1 个字 ≈ 1-2 个 token | 中文字在训练语料中出现频率较低，拆分更细 |

这意味着**同样语义的内容，中文消耗的 token 数通常比英文多 30%-50%**。

**对 Agent 开发的实际影响**：

1. **成本估算**：API 按 token 计费，中文项目成本要比英文项目预估高一些
2. **上下文窗口**：模型的上下文限制是 token 数而非字数。4K token 对英文是 ~3000 词，对中文是 ~2000-2500 字
3. **Prompt 设计**：同样的 Prompt 中文版比英文版消耗更多 token，需要更注意精简
4. **Embedding 质量**：不同 Tokenizer 对中文的切分粒度不同，影响语义表达的精度

**追问补充**：节省 token 可从输入和输出两侧做：裁剪或摘要历史对话，只检索与当前问题相关的上下文，压缩工具返回结果，去掉重复指令和无效字段，并限制模型输出长度；上线前用目标 tokenizer 统计 token 数，按场景评估效果与成本。

**差距在哪**：新手停留在“token 是最小单位”的定义。高手从 BPE 编码机制、中英文差异、到对 Agent 开发的实际影响（成本、上下文、Prompt 设计）做了完整的链路分析。面试官考的是你对模型基础设施的理解深度——这直接影响你做 Agent 时的工程决策。

---

### Q：深度学习网络中的「残差连接」解决了什么问题？其物理含义是什么？

> 来源：字节后端 Agent 开发二面 【淘天Agent开发同题：传统 CNN 痛点 + ResNet 核心思想】

**新手答**：“解决梯度消失问题。”

**高手答**：

残差连接（Residual Connection）解决的核心问题是**网络退化问题**（degradation problem），而不仅仅是梯度消失：

**网络退化 ≠ 梯度消失**

| 问题 | 表现 | 残差连接怎么解决 |
|------|------|-----------------|
| 梯度消失 | 深层梯度趋近于 0，参数无法更新 | 提供梯度直通通道，跳过非线性层 |
| 网络退化 | 网络越深，训练误差反而越高（不是过拟合） | 让网络学习「残差」而非「完整映射」 |

**物理含义——从「学整体」变成「学偏差」**

```text
传统网络：  输出 = F(x)           # 直接学习目标映射
残差网络：  输出 = x + F(x)       # 学习与输入的差异（残差）
```

为什么学残差更容易？如果最优解接近恒等映射（输出 ≈ 输入），传统网络需要让 F(x) ≈ x，这对非线性网络来说很难学；而残差网络只需要让 F(x) ≈ 0，把参数推向零比拟合一个恒等变换容易得多。

**在 Transformer 中的关键作用**：

Transformer 的每一层都是 `LayerNorm(x + Attention(x))` 或 `LayerNorm(x + FFN(x))`，残差连接贯穿始终。没有残差连接，Transformer 深到 6 层就难以训练。具体作用：

1. **梯度高速公路**：反向传播时梯度可以通过残差连接直接回传到浅层，不经过注意力层的非线性变换
2. **特征保持**：每一层在原始特征的基础上「增量修改」，浅层学到的有用特征不会被深层覆盖
3. **训练稳定性**：即使某一层的学习效果差，残差连接保证输出不会比输入更差（最差情况 F(x) = 0，输出 = 输入）

**差距在哪**：新手只记住了「解决梯度消失」这个标准答案。高手区分了梯度消失和网络退化两个不同问题，且从「学残差比学完整映射更容易」的角度解释了物理含义。面试官考的是你对深度网络核心设计的理解深度。

---

### Q：现有的大模型性能为什么这么好？

> 来源：字节后端 Agent 开发二面；[超聚变 AI 实习面试](https://www.nowcoder.com/feed/main/detail/19861a677f314407a006b13e2df011ca)

**新手答**：“参数量大、数据多。”

**高手答**：

「参数大 + 数据多」是必要条件，但不是充分条件——同样规模的模型性能差异巨大。大模型性能好是**多个关键技术突破的叠加效应**：

**第一层：架构层面的突破**

| 设计 | 贡献 |
|------|------|
| **Transformer 自注意力** | 彻底解决了序列建模中的长距离依赖问题，任意两个 token 之间的信息传递不需要逐步传递 |
| **残差连接 + LayerNorm** | 使超深网络（100+ 层）的训练成为可能 |
| **Decoder-only 架构** | GPT 系列证明了自回归预训练的强大泛化能力 |
| **位置编码演进** | RoPE 等旋转位置编码让模型能外推到训练时未见过的序列长度 |

**第二层：规模效应（Scaling Laws）**

Kaplan 等人（2020）和 Chinchilla（2022）的研究揭示了**幂律关系**：

```text
损失 ∝ 1/N^α + 1/D^β + 1/C^γ
（N=参数量，D=数据量，C=计算量）
```

关键发现不是「越大越好」，而是**三者需要同步增长**——单独增大参数量但数据量不够，性能提升会饱和。Chinchilla 证明了同等计算预算下，中等模型 + 更多数据 > 超大模型 + 少数据。

**第三层：训练方法的演进**

| 阶段 | 方法 | 作用 |
|------|------|------|
| 预训练 | 自回归语言建模（next token prediction） | 学习语言的统计规律和世界知识 |
| SFT | 监督微调（指令遵循数据） | 让模型学会「按指令办事」 |
| RLHF/DPO | 对齐人类偏好 | 让输出更安全、更有帮助、更符合人类期望 |

这三阶段的贡献不对等：预训练提供了 90% 的能力基础，SFT 把能力「激活」，RLHF 做「精修」。

**第四层：工程层面的突破**

- **混合精度训练（BF16/FP16）**：在精度损失极小的情况下，显存和计算量减半
- **FlashAttention**：将 Attention 的显存复杂度从 O(N²) 降到 O(N)，使长序列训练成为可能
- **3D 并行（DP + TP + PP）**：数据并行 + 张量并行 + 流水线并行，支撑万卡规模训练
- **高质量数据清洗**：去重、去毒、质量过滤——数据质量比数量更重要

**核心认知**：大模型的性能不是单一因素的结果，而是架构设计、规模效应、训练方法、工程优化四个维度**同时到位**的产物。缺少任何一环，同等参数量的模型性能都会大幅下降。

**差距在哪**：新手只提到参数和数据两个维度。高手从架构、规模定律、训练三阶段、工程优化四个层面系统解释，且点出了各因素的贡献不对等和协同效应。面试官考的是你对大模型技术栈的全局理解。

---

### Q：MoE 架构下为什么参数量大但单 Token 推理成本不一定高？

> 来源：字节春招大模型测开一面；[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)

**新手答**：“因为 MoE 不是所有参数都用到。”

**高手答**：

MoE（Mixture of Experts）的核心设计是**稀疏激活**——模型总参数量很大，但每个 Token 只激活其中一小部分专家。

**具体机制**：

```text
传统 Dense 模型（如 Llama 70B）：
  每个 Token → 经过全部 70B 参数 → 计算量 = 70B FLOPs

MoE 模型（如 Mixtral 8x7B，总参 47B）：
  每个 Token → Router 选择 2/8 个专家 → 只经过 ~14B 参数 → 计算量 ≈ 14B FLOPs
```

所以 Mixtral 虽然总参数 47B，但推理时每个 Token 的计算量只相当于一个 14B 的 Dense 模型。这就是“参数大但推理成本不高”的原因。

**Router 的工作方式**：

1. 每个 Token 的隐藏状态经过一个轻量的 Gate Network（通常是一个线性层 + Softmax）
2. Gate 输出每个专家的权重分数
3. 取 Top-K（通常 K=2）个分数最高的专家
4. 只将 Token 送入这 K 个专家计算，其余专家不参与

**为什么不是“完全免费”**：

- **显存占用仍然大** — 所有专家的参数都要加载到显存（47B 参数都要放进去），只是计算时不全用
- **通信开销** — 分布式部署时，Token 路由到不同 GPU 上的专家需要 All-to-All 通信
- **负载不均衡** — 热门专家过载、冷门专家空闲，需要辅助 Loss 做负载均衡

**一句话总结**：MoE 用“空间换时间”的思路——花更多显存存储全部专家参数，但每次推理只激活一小部分，从而在保持模型容量大的同时控制单 Token 计算成本。

**差距在哪**：新手只说“不是所有参数都用”。高手能解释 Router 机制、Top-K 稀疏激活的具体过程，以及显存大但计算小的本质原因。还能指出 MoE 并非没有代价——显存仍然大、通信有开销。面试官考的是你对模型架构的理解是停留在结论层还是机制层。

---

### Q：模型推理慢，排查思路是什么？

> 来源：阿里国际AI算法一面；本轮追问：每张图片都需要进行一次模型推理，是否会导致文档保存、入库的耗时过长？（[字节 Agent 秋招二面](https://www.nowcoder.com/discuss/932657562825027584)）

**新手答**：“加显卡，或者换小模型。”

**高手答**：

推理慢的排查需要分层定位瓶颈，不能上来就加硬件。排查顺序从最常见的原因开始：

**第一步：确认瓶颈是 compute-bound 还是 memory-bound**

- **Prefill 阶段**（处理输入）：compute-bound，瓶颈在算力。输入越长，QKV 计算量越大
- **Decode 阶段**（逐 token 生成）：memory-bound，瓶颈在显存带宽。每生成一个 token 都要加载全部 KV Cache

大部分推理慢的问题出在 Decode 阶段——模型生成很长的输出时特别明显。

**第二步：逐项排查优化项是否开启**

| 检查项 | 未开启的影响 | 解决方案 |
|--------|-------------|---------|
| KV Cache | 每个 token 重复计算历史 | 确认框架默认开启 |
| FlashAttention | Attention 显存 O(N^2)，速度慢 | 升级到 FA2/FA3 |
| 量化（INT8/INT4） | 权重读取带宽翻倍 | AWQ/GPTQ 量化后部署 |
| Batching | 每个请求独占 GPU | 开启 Continuous Batching（vLLM） |
| Tensor Parallel | 单卡算力不够 | 多卡 TP 切分 |

**第三步：检查系统层面**

- **序列长度过长** — 输入 + 输出超过 4K 后 Attention 计算量急剧增长。截断或摘要化输入
- **Batch 太大** — 单 batch 占满显存，导致 OOM 降速。调整 max_batch_size
- **CPU offload** — 显存不足时 KV Cache 被卸载到 CPU，带宽断崖式下降。加显存或减序列长度
- **网络瓶颈** — 多卡 TP 时 All-Reduce 通信慢。检查 NVLink/PCIe 带宽

**第四步：Profile 定位热点**

```text
PyTorch Profiler / nsys → 哪个 kernel 耗时最长？
常见热点：Attention kernel > MLP > 通信 > 采样
```

**一句话总结**：先判断 compute 还是 memory bound → 再查优化项是否全开 → 再看系统配置 → 最后 profile 定位具体算子。


图片解析不应在同步入库链路中逐张阻塞。可将 OCR/视觉模型任务放入异步队列，按尺寸或模型批量推理，并以图片哈希缓存结果；入库先保存文本和待处理状态，结果回写后更新索引，同时监控队列积压、失败重试和端到端延迟。

**差距在哪**：新手直接说“换更好的 GPU”。高手有系统化的排查链路，从瓶颈类型判断开始，逐层检查优化开关、系统配置、算子热点。面试官考的是你有没有真正部署过推理服务——只用 API 的人不会碰到这些问题。

---

### Q：QLoRA 的核心设计思想是什么？和标准 LoRA 有什么区别？

> 来源：阿里淘天 AI应用开发一面；本轮追问：LoRA和QLoRA有什么区别？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）

**新手答**：「就是量化版的 LoRA。」

**高手答**：

QLoRA 不是简单地「量化 + LoRA」，而是三项创新协同工作，让单卡消费级 GPU 也能微调 65B 大模型：

**三大核心创新**：

**1. 4-bit NormalFloat（NF4）量化**：
- 这是一种**信息论最优**的 4-bit 数据类型。正态分布的数据（预训练权重近似正态分布），用 NF4 量化比普通 INT4 精度损失更小
- 核心思路：量化区间的划分不是均匀的，而是按正态分布的分位数划分——让数据密集区域获得更高的量化精度

**2. 双重量化（Double Quantization）**：
- 量化需要存储量化常数（scaling factor），每 64 个参数一个常数。65B 模型的量化常数本身占 ~0.5GB
- 双重量化：对量化常数**再做一次 8-bit 量化**，额外存储开销从 0.5GB 降到 ~0.125GB
- 看起来省的不多，但在显存极度紧张的场景下，每一点都很关键

**3. 分页优化器（Paged Optimizers）**：
- 训练时优化器状态（如 Adam 的一阶/二阶矩）会产生显存峰值
- 分页优化器利用 NVIDIA 统一内存（Unified Memory）机制，当 GPU 显存不足时自动把优化器状态页迁移到 CPU 内存，峰值过后再迁回
- 类似操作系统的虚拟内存分页，对用户透明

**核心思想**：基础模型权重冻结并压缩到 4-bit 存储，只训练 LoRA 的低秩适配器（仍用 BF16 精度）。前向传播时将 4-bit 权重反量化回 BF16 参与计算，反向传播只更新 LoRA 参数。

**QLoRA vs 标准 LoRA 对比**：

| 维度 | 标准 LoRA | QLoRA |
|------|----------|-------|
| 基座权重精度 | FP16/BF16 | NF4（4-bit） |
| LoRA 适配器精度 | FP16/BF16 | BF16（不量化） |
| 65B 模型微调显存 | ~130GB（需多卡） | ~48GB（单卡 A100） |
| 训练速度 | 较快 | 略慢（需反量化计算） |
| 精度损失 | 无 | 极小（NF4 信息论最优） |
| 适用场景 | 有多卡资源的团队 | 资源受限、单卡微调大模型 |

**效果**：QLoRA 在 65B 模型上只需 ~48GB 显存就能微调，且在多个 benchmark 上效果接近全参数 16-bit 微调——这意味着一张 A100 就能微调最大的开源模型。

**差距在哪**：新手只知道「量化+LoRA」。高手讲清楚了 NF4 量化的信息论依据、双重量化的存储优化、分页优化器的显存管理三大创新。面试官考的是你对显存优化技术的系统理解。

---

### Q：垂直领域指令微调后，模型通用能力出现退化，怎么解决？

> 来源：阿里淘天 AI应用开发一面；本轮追问：你认为微调会从根本上改变大模型的哪些固有能力边界？（[27秋招-恒生电子AI面试-AI应用开发岗-26.9.23](https://www.nowcoder.com/feed/main/detail/724b6bc0f02b42e58ff7397be51df3b5)）

**新手答**：「多加点通用数据混着训。」

**高手答**：

这个问题叫**灾难性遗忘（Catastrophic Forgetting）**，是微调的经典难题——模型在学习新领域知识时，覆盖了原有的通用能力权重。

**五种解决方案**：

| 方案 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **数据混合（Data Mixing）** | 领域数据 + 通用数据按比例混合训练 | 简单有效，工程成本低 | 需要高质量通用数据集，比例需调参 |
| **LoRA 而非全参数微调** | 只更新少量参数，对原始能力的破坏更小 | 天然保留大部分原始能力 | 领域适配深度可能不够 |
| **正则化约束（KL 散度）** | 在 loss 中加 KL 散度项，约束微调后的模型不要偏离原始模型太远 | 理论优雅，DPO/PPO 中的 reference model 就是这个作用 | 超参数敏感，约束太强会限制学习 |
| **渐进式微调（Progressive Fine-tuning）** | 先通用后领域，逐步收窄训练范围 | 平滑过渡，遗忘较少 | 训练流程复杂，耗时更长 |
| **模型合并（Model Merging）** | 分别训练领域模型和通用模型，用 TIES-Merging / DARE 等方法合并权重 | 各模型独立训练，灵活组合 | 合并效果不稳定，需要实验调参 |

**数据混合的经验比例**：领域数据占 70%-80%，通用数据占 20%-30%。通用数据的来源通常是开源的高质量指令数据集（如 OpenHermes、SlimOrca 等）。比例不是固定的——领域和通用的差距越大，通用数据占比应该越高。

**正则化约束的具体做法**：

```text
L_total = L_SFT(领域数据) + λ · KL(π_θ ∥ π_ref)

π_θ：当前微调中的模型
π_ref：微调前的原始模型（冻结）
λ：约束强度，越大越保守
```

这正是 DPO 和 PPO 中 reference model 的设计动机——不仅是对齐用的，也是防遗忘用的。

**模型合并的前沿方法**：
- **TIES-Merging**：只保留变化最大的参数（trim），解决符号冲突（elect sign），再合并。比简单平均效果好很多
- **DARE**：随机丢弃大部分参数变化（类似 Dropout），只保留少量关键变化做合并。适合合并多个 LoRA 适配器

**实际工程选择**：大多数团队用「LoRA + 数据混合」组合，性价比最高——LoRA 天然限制参数更新范围，数据混合进一步补充通用能力。只有在需要极深度的领域适配时，才考虑全参数微调 + 正则化约束。


微调主要改变参数中的行为倾向、任务模式、表达风格和领域映射，不能从根本上突破基座的知识容量、上下文长度、推理能力或工具访问边界；它也不能保证事实永远正确或自动获得最新信息。若训练数据缺失关键能力，继续微调通常只能拟合表象，仍需更强基座、RAG、工具调用或改造任务流程。

**差距在哪**：新手只知道混数据。高手给出了五种系统性方案且理解各自 trade-off。面试官考的是你对微调工程全链路的掌控力。

---

## Q：超长上下文是怎么实现的？（如 Kimi 这类模型）

> 来源：百度大模型实习；[华宇信息 Agent 开发社招面试](https://www.nowcoder.com/feed/main/detail/cdf15b93310e40f6936168a93db504c7)

**新手答**：“就是把窗口开大呗，训练的时候用长文本。”

**高手答**：

实现超长上下文（128K/200K+）涉及多个技术层面：
1. **位置编码外推**：标准位置编码在超出训练长度后失效。解决方案包括：ALiBi（线性注意力偏置，天然支持外推）、RoPE + NTK-Aware Scaling（对旋转频率进行插值）、YaRN（分段缩放不同频率）
2. **注意力机制优化**：标准 Attention O(n²) 在超长序列下不可行。方案：FlashAttention（IO-aware 算法减少显存搬运）、Ring Attention（分布式环形通信）、稀疏注意力（只关注局部+全局锚点）
3. **训练策略**：先短后长的渐进式训练——预训练用 4K，逐步扩展到 32K→128K，每阶段微调适应新长度
4. **推理优化**：KV Cache 分页管理（PagedAttention）、KV Cache 量化压缩、前缀缓存复用
5. **工程实现**：序列并行（Sequence Parallelism）将超长序列切分到多卡处理

**追问补充**：先明确选股任务的可核验目标、数据时间与风险约束，再按公司、公告和时间检索证据、抽取统一指标，避免超预算截断丢掉关键数据。分块摘要不应直接产生“最合适股票”的承诺；候选、假设和缺失信息分开展示，用固定历史回放检验召回及事实一致性，实际收益不能由文本流畅度证明。

**差距在哪**：面试官要看你对“长上下文不是简单开大窗口”的理解——它是位置编码、注意力机制、训练策略、推理工程四方面协同的结果。

---

## Q：Agent 在细分场景（比如法律、医疗）落地时，微调策略和通用场景有什么不同？

> 来源：字节TikTok AI应用开发一面；本轮追问：我能理解是因为你们这个场景复杂度不够高？利用模型本身加一些人工微调就能达到九十以上的准确率？（[本轮追问](https://www.nowcoder.com/feed/main/detail/ca3fd84341004d72a1dc2c9b853fe25a)）

**新手答**：“收集领域数据做 SFT 就行了。”

**高手答**：
垂直领域微调和通用场景的核心差异在于“数据稀缺 + 风险更高 + 合规约束”三重挑战叠加。

**数据层面的差异**：

1. **数据来源受限**：法律/医疗数据有隐私法规约束（HIPAA、数据本地化），不能直接用公开爬取的数据，需要合规脱敏或使用合成数据
2. **标注成本极高**：需要领域专家（律师、医生）标注，而非众包平台。10 条高质量专家标注的数据往往比 1000 条普通标注更有价值
3. **负样本同样重要**：需要收集“模型错误输出”作为 DPO 的 rejected 样本——领域错误往往有特定模式（比如引用错法条、混淆药物剂量），需要专门构造

**训练策略差异**：

1. **优先 RAG + Prompt，慎用 SFT**：垂直领域知识更新快（新判例、新药审批），SFT 难以频繁更新，RAG 更灵活
2. **SFT 聚焦格式和推理链，而非知识注入**：让模型学会“如何推理法律条文”而不是“记住哪些法条”，后者用 RAG 解决
3. **RLHF/DPO 的 reward 设计更复杂**：通用场景用“有帮助/无害”二分，医疗场景需要“临床准确性 + 安全性 + 合规性”多维度奖励
4. **安全对齐要求更高**：需要额外的拒绝训练（模型应该说“请咨询专业医生”而不是直接给诊断）

**部署差异**：
- 垂直领域更依赖混合策略：小参数专用模型（领域微调 7B/13B）+ RAG + 规则过滤，而非单一大模型
- 需要“置信度输出”——让模型在不确定时明确说“我不确定，建议核实”，通用模型往往不需要这个

**差距在哪**：面试官考的是你对“微调不是万能的”的理解——垂直领域的核心挑战不是模型能力不够，而是数据稀缺、合规约束和高风险容错。高手会在 RAG vs 微调的选择上有清晰的判断标准。

---

## 微调 vs Prompt 做代码生成

### Q：为什么要通过微调模型来做代码生成？为什么不用纯 Prompt 或 Spec Coding？

> 来源：小米 AI Agent 一面（暑期）【字节Agent开发实习生一面追问：“spec coding/SDD 也能拆 task，为什么达不到你项目里的效果？”】

**新手答**：“微调效果更好呗。”

**高手答**：

Prompt 和 Spec Coding 解决的是**推理时约束**——告诉模型“这次按什么规则做”。微调解决的是**行为分布**——让模型的默认行为就符合你的工程规范。

**为什么 Prompt 不够：**

| 场景 | Prompt 的局限 |
|------|--------------|
| 代码风格 | 每次都要在 Prompt 里塞完整的 style guide，占大量 token |
| 内部框架 API | 模型不认识私有 API，Prompt 描述容易被长上下文稀释 |
| 工程动作序列 | “先读测试→定位调用链→改最小范围→补回归测试”这种习惯，Prompt 能说但模型不一定遵循 |
| 长任务持续性 | 多步任务中 Prompt 的约束力随上下文增长而衰减 |

**为什么 Spec Coding / SDD 不够：**

Spec Coding 本质是“把需求写清楚让模型按规格实现”——适合需求边界明确、上下文稳定的场景。但真实缺陷修复中：
1. 需求本身不完整（只有一个报错日志）
2. 修复路径不可预知（需要动态探索依赖关系）
3. 需要根据测试反馈持续修正（静态 spec 覆盖不了动态反馈循环）

**微调的真正价值：**

不是让模型“记住业务代码”，而是让它学会稳定的**工程动作模式**：
- 看到 bug 描述 → 先定位而不是直接改
- 改完代码 → 自动补测试而不是只提交 patch
- 遇到不确定 → 用工具验证而不是猜测

微调让这些行为变成模型的默认倾向，不需要每次在 Prompt 里强调。

**差距在哪**：面试官考的是你对“Prompt vs 微调”边界的理解。不是“哪个好”的问题，而是它们解决不同层面——Prompt 管单次任务约束，微调管行为分布塑造。能说清 Spec Coding 的适用边界（静态任务 OK，动态反馈循环不行），说明你做过真实的代码生成系统。

---


## 模型参数大小与 Agent 能力

### Q：外部模型参数更大，14B 在 Agent 层面会不会不够？

> 来源：小米 AI Agent 一面（暑期）；本轮追问：你项目用的是什么模型？V4 Flash 和千问哪个参数量更大？千问 Plus 是多少参数？（[本轮追问](https://www.nowcoder.com/feed/main/detail/fbd28b541e1b4f498a58e84efb7314cf)）；本轮追问：模型微调时选择基座模型参数量和模型版本的核心判断依据是什么？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；[滴滴企业级算法实习生 一面](https://www.nowcoder.com/feed/main/detail/ea411234bf9f4e129eb5b8711861d6a3)

**新手答**：“参数越大越好，14B 肯定不如 70B。”

**高手答**：

模型参数大小只是 Agent 系统能力的一个因素，不是唯一瓶颈。Agent 系统的最终效果 = 模型能力 × 工程补偿。

**14B 在 Agent 场景的实际表现：**
- 简单工具调用、格式化输出、遵循固定 SOP：完全够用
- 复杂推理链（5+ 步逻辑推导）：能力边界明显，容易出现指令遵循漂移
- 开放式规划（给定模糊目标自行拆解）：和大模型差距最大的地方

**工程手段补偿模型能力不足：**

| 瓶颈 | 工程方案 |
|------|---------|
| 推理能力弱 | 任务拆解为状态机，每步只需简单决策 |
| 指令遵循差 | 约束解码（JSON Schema 强制格式） |
| 上下文不够 | 检索+压缩，只送最相关的信息 |
| 知识不足 | RAG + 工具调用获取实时信息 |
| 不稳定 | 测试反馈回灌，多次重试+验证 |

**什么时候 14B 真的不够：**
- 需要一次性理解超长代码文件（>10K token）并给出全局重构方案
- 需要在单轮中做复杂数学/逻辑推导
- 需要理解多层嵌套的隐含意图

**选型策略：**
- 不是“全用大的”或“全用小的”——而是按任务风险分级路由
- 简单任务走本地 14B（低延迟低成本），复杂/高风险任务走大模型审核


基座与版本应按目标任务实测选择：重点比较指令遵循、推理和工具调用能力、上下文长度、训练数据与领域匹配度，以及微调稳定性、推理成本、部署许可和量化支持；先用代表性验证集和线上约束评测，再决定参数规模。

**追问补充**：若尝试更大模型，应在固定数据、提示词、工具和预算下做对照实验，分别统计任务成功率、工具调用正确率、长尾错误、延迟与成本；再按任务难度判断增益是否足以抵消资源开销，而不是只比较参数量。

**差距在哪**：面试官不是在问“14B 好不好”——而是考你对“Agent 系统能力不等于模型能力”的理解。能说出工程补偿手段 + 分级路由策略，说明你知道怎么在成本约束下做出可用的系统。

---


## Rerank 模型蒸馏

### Q：对 Rerank 模型进行了蒸馏，蒸馏的数据是什么样的？训练数据大概有多少条？

> 来源：同程Agent开发实习一面；[昆仑万维 多模态算法面试](https://www.nowcoder.com/feed/main/detail/2b41f626926d4284bf98a5973eabc1ca)

**新手答**：“用大模型打标签，然后训练小模型。”

**高手答**：

Rerank 蒸馏的核心是把大 Cross-Encoder（如 bge-reranker-v2-m3）的排序能力迁移到更快的小模型，兼顾精度和推理速度。

**蒸馏数据构造：**

1. **Query 收集**：从真实用户 query 日志中采样 + 人工构造的边界 case（同义改写、否定表达、多意图混合）
2. **候选文档生成**：对每个 query，用检索系统（BM25 + 向量）召回 Top 50 候选
3. **教师模型打分**：用大 Reranker 对 (query, doc) 对打相关性分数（0-1 连续分或 0/1/2 三档）
4. **构造训练对**：
   - Pointwise：每条 (query, doc, score)
   - Pairwise：同一 query 下，高分 doc vs 低分 doc 的 pair
   - Listwise：同一 query 下完整排序列表

**数据规模参考：**
- 通用场景：5K-10K query × 每个 query 20-50 候选 = 10W-50W 训练对
- 垂直领域：2K-5K query 通常足够（领域术语覆盖比数量重要）
- 关键：正负样本比例控制在 1:3 到 1:5，避免模型学到“全判正”

**学生模型选择：**
- 常用 bge-reranker-base（~100M 参数）或 Qwen2.5-0.5B 加 classification head
- 推理速度需要比教师模型快 5-10x 才有蒸馏的意义

**训练技巧：**
- Loss 用 KL 散度（对齐教师模型的 logits 分布）而非硬标签 CE
- 困难负样本（教师模型打分在 0.4-0.6 的模糊区间）权重加大
- 在目标领域 eval set 上用 NDCG@5 和 MRR 监控

**差距在哪**：面试官问蒸馏数据，考的是你对“数据驱动的模型优化”的实操理解。能说出数据构造流程（query来源 → 候选召回 → 教师打分 → 对构造）和规模量级，说明你做过训练而不只是调 API。

---


## BERT 与 GPT 架构对比

### Q：BERT 和 GPT 架构的区别是什么？

> 来源：同程Agent开发实习一面；本轮追问：这个任务有什么难点？为什么从 BERT 换成大模型？（[本轮追问](https://www.nowcoder.com/feed/main/detail/46556042061840eca6af69727e72909c)）；[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)；[shopee ai基础设施一面](https://www.nowcoder.com/discuss/939225085016031232)

**新手答**：“BERT 是双向的，GPT 是单向的。”

**高手答**：

核心区别不只是“方向”，而是**预训练目标不同导致能力偏好不同**。

| 维度 | BERT | GPT |
|------|------|-----|
| 架构 | Transformer Encoder（双向注意力） | Transformer Decoder（因果注意力/单向遮蔽） |
| 预训练目标 | MLM（完形填空）+ NSP | 自回归（预测下一个 token） |
| 核心能力 | 理解、分类、匹配 | 生成、推理、续写 |
| 注意力模式 | 每个 token 能看到前后所有 token | 每个 token 只能看到前面的 token |
| 典型应用 | 文本分类、NER、语义相似度、Rerank | 对话生成、代码生成、Agent 推理 |
| 推理方式 | 一次前向得到所有位置的表示 | 逐 token 自回归生成 |

**在 Agent/RAG 系统中的角色分工：**

- **BERT 系列**（包括 RoBERTa、DeBERTa）→ 做 Embedding、Rerank、意图分类。因为双向注意力对“理解文本含义”更强
- **GPT 系列**（包括 LLaMA、Qwen）→ 做生成、推理、规划。因为自回归天然适合“产出新内容”

**常见误区澄清：**
1. “BERT 比 GPT 弱”——不对。在分类和匹配任务上 BERT 类模型通常比同参数 GPT 更好
2. “GPT 不能做理解”——不对。足够大的 GPT 在理解任务上也很强，但用 Decoder 做 Embedding 效率更低
3. “BERT 过时了”——不对。2026 年的 Rerank 模型、Cross-Encoder、Embedding 模型大量基于 BERT 架构

**差距在哪**：面试官问这个基础题是为了看你对 Transformer 的理解是否扎实。只说“双向/单向”是背书，能说出预训练目标的差异如何决定能力偏好，以及在实际 Agent/RAG 系统中的角色分工，说明你理解的是架构设计的“为什么”而非“是什么”。

---


## 为什么大模型都是 Decoder-only

### Q：为什么现在的大模型都是 Decoder-only 架构？

> 来源：淘天 AI Agent 暑期实习一面；本轮追问：Qwen 或同类大模型通常采用什么样的整体架构？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）

**新手答**：“因为 GPT 用的就是 Decoder。”

**高手答**：

Decoder-only 成为主流不是巧合，而是在**生成任务上效率、扩展性和通用性的最优解**。

**三种架构对比：**

| 架构 | 代表 | 核心特点 | 局限 |
|------|------|---------|------|
| Encoder-only | BERT | 双向注意力，擅长理解 | 不能生成，只能做分类/匹配 |
| Encoder-Decoder | T5, BART | 理解+生成分离 | 参数效率低（两套注意力），预训练目标复杂 |
| Decoder-only | GPT, LLaMA, Qwen | 因果注意力，自回归生成 | 单向，理解任务需要更多参数弥补 |

**Decoder-only 胜出的核心原因：**

1. **统一的训练目标**：只需“预测下一个 token”，所有任务（问答、翻译、推理、代码）都能统一为自回归生成。训练简单、数据利用率高
2. **扩展性最好**：同样的参数预算下，Decoder-only 的有效参数全部用于生成，不需要分给 Encoder。Scaling Law 实验表明它在大参数量级上收益最明显
3. **KV Cache 高效**：因果注意力天然支持 KV Cache——生成新 token 时，前面的 KV 不需要重算。Encoder-Decoder 的 cross-attention 需要额外维护 Encoder 输出
4. **In-Context Learning 能力**：Decoder-only 通过超长上下文自然涌现出 few-shot 能力，不需要额外训练。这是 Encoder 架构做不到的
5. **工程简洁性**：只有一种注意力机制、一种前向计算路径，推理框架（vLLM、TGI）优化更简单

**为什么 BERT 类模型没消失？**

在特定任务上（Embedding、Rerank、分类），Encoder 架构仍然更高效——同样参数量下双向注意力对理解任务更强。所以 Agent 系统中通常是“Decoder 做生成 + Encoder 做理解”的组合。

**差距在哪**：面试官考的是你对架构选择背后的 trade-off 理解。只说“因为 GPT 用了”是循环论证。能从训练目标统一性、扩展性、KV Cache 效率三个角度解释，说明你理解架构设计的动机而非只记结论。

---


## 训练 AI Coding Agent 的策略

### Q：如果训练一个 AI Coding Agent，是端到端训练还是分阶段训练？

> 来源：淘天 AI Agent 暑期实习一面

**新手答**：“端到端简单，直接训就行。”

**高手答**：

这是一个开放性设计题，没有标准答案，但需要展示清晰的决策框架。

**两种策略对比：**

| 维度 | 端到端训练 | 分阶段训练 |
|------|-----------|-----------|
| 思路 | 一次性学会“看需求→写代码→跑测试→修bug”的完整链路 | 先学理解代码，再学生成代码，最后学交互修复 |
| 数据需求 | 需要大量完整轨迹数据（从需求到最终通过 CI 的全过程） | 每阶段用针对性数据，总量可以更少 |
| 优点 | 模型学到的是整体协作模式，各步骤自然衔接 | 每阶段目标明确，调试容易，中间产物可复用 |
| 缺点 | 轨迹数据稀缺且昂贵，中间步骤出错难以定位 | 阶段衔接处可能有 gap，前阶段错误会级联 |

**我的选择：分阶段训练，理由：**

1. **阶段一：代码理解 SFT**——教模型读懂代码结构、定位依赖关系。用代码问答数据
2. **阶段二：代码生成 SFT**——教模型按规范生成代码。用 instruction → code 数据
3. **阶段三：交互修复 RL（GRPO）**——让模型学会根据测试反馈修正代码。用 Agent 轨迹数据 + 测试通过率作为 reward

**为什么不全端到端：**
- 完整的“需求→最终代码”轨迹数据极其稀缺（需要真实的 CI 环境 + 人工标注每步决策）
- 端到端训练中一个中间步骤的错误会“淹没”在整体 loss 里，定位困难
- 分阶段可以在每个阶段独立评测，快速定位瓶颈在“理解不行”还是“生成不行”还是“修复不行”

**什么时候适合端到端：**
- 有大量高质量的完整轨迹数据（如从 Claude Code 的使用日志中提取）
- 模型已经有了分阶段预训练的基础，端到端只做最后的 fine-tuning

**差距在哪**：开放题考的是决策框架而非固定答案。面试官想看你能否分析 trade-off、给出选择理由、并说出什么条件下会改变选择。

---


## Agent 奖励函数设计

### Q：客服 Agent 的奖励函数有 Reward Hacking、稀疏、区分度太大（只有完全正确和错误）三个问题，请设计新的 reward 解决至少两个。

> 来源：阿里暑期Agent算法二面【[百度正式批：一面结束第二天就约二面了](https://www.nowcoder.com/discuss/925108144831725568)追问：reward是如何设计的呢？；奖励函数怎么写的？；你的奖励函数具体设计是比较稀疏还是稠密的？】【[MiniMax - 大模型算法岗（后训练 / SFT / RL）](https://www.nowcoder.com/discuss/926272883872075776)追问：RL reward 曲线上升但效果变差的原因是什么？】【[阶跃星辰（Stepfun）- 大模型算法岗（Post-train）](https://www.nowcoder.com/discuss/926273007276814336)追问：Reward Hacking 的检测与纠正？】【[百度 正式批 二面 端到端决策规划控制算法工程师](https://www.nowcoder.com/feed/main/detail/af692c37e31d437292d4881b58b24e56)追问：对于DDPG项目的reward，你是如何设计的？】；[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；[9.18号合合信息多模态大模型算法研究员-一面](https://www.nowcoder.com/discuss/933406132259868672)；[10.20日快手多模态大模型算法工程师一面](https://www.nowcoder.com/discuss/942532364704534528)；[天娱数科算法工程师一面](https://www.nowcoder.com/feed/main/detail/f2c669157ef04a088d4b384798106a4f)

**新手答**：“给正确的 1 分，错误的 0 分。”

**高手答**：

这道题考的是**从单一 reward 到多维度、连续化、防作弊 reward 的设计能力**。

**三个问题的本质：**
- **Reward Hacking**：模型找到了得高分但不满足真实目标的捷径（如客服 Agent 学会一味道歉来获取高满意度评分，但没解决问题）
- **稀疏性**：只有完成整个对话后才有反馈，中间步骤没有信号，学习效率极低
- **区分度差**：0/1 二值奖励，成功的好回答和勉强正确的差回答得分相同

**新的 Reward 设计：**

```text
R_total = w1 × R_task + w2 × R_process + w3 × R_quality - w4 × R_penalty

R_task    = 任务完成度（0-1连续）：是否解决了用户问题
R_process = 过程奖励：每步是否推进了问题解决（稀疏→密集）
R_quality = 回答质量：信息完整度 + 专业度 + 简洁度
R_penalty = 作弊惩罚：套路化回复 + 过度道歉 + 无实质内容
```

**解决稀疏问题：**
- 引入过程奖励模型（PRM）：对每个中间步骤打分，而不只是最终结果
- 具体信号：是否正确识别了用户意图（+0.2）、是否调用了正确工具（+0.2）、是否获取到了关键信息（+0.3）、最终是否解决（+0.3）

**解决 Reward Hacking：**
- **多维度分解**：不用单一满意度分数，拆成“问题是否解决”+“信息是否准确”+“有无胡编”三个独立维度，每个维度独立打分
- **对抗样本注入**：训练时加入“看起来流畅但答非所问”的样本作为负例
- **红线惩罚**：发现套路化回复（连续三句包含“抱歉”但无实质操作）直接 R = -1

**解决区分度问题：**
- 从 0/1 → 连续分数：按解决问题的步骤完成度给分（完成 3/5 步 = 0.6 分）
- 引入偏好对比：同一 query 生成多个回答，用 pairwise 排序替代绝对打分

**追问补充**：输出变长不一定代表推理变强：奖励模型的详细度偏好、停止行为及目标归一化都可能引入偏置。[Dr. GRPO 研究](https://arxiv.org/abs/2503.20783)分析了 GRPO 的长度偏置。先分正确与错误样本观察长度和收益，再做长度受控评测及目标函数消融；不能一律按 Token 平均奖励或加惩罚，以免把必要推理一起削掉。

**差距在哪**：面试官期望你从“单一 binary reward”升级到“多维度 + 过程化 + 防作弊”的系统设计。能画出 reward 公式结构并解释每项如何对应解决一个问题，说明你理解 RL 训练中 reward 工程的实操难度。

---

### Q：多轮 Agent 的 RL reward 怎么设计？Turn 级信用分配怎么做？

> 来源：海底捞大模型面经；[字节算法（Agent）凉经](https://www.nowcoder.com/feed/main/detail/6d80836574e647d39eb9842dc4131ace)；[阿里千问C端一面凉经-7.2](https://www.nowcoder.com/discuss/932006434923958272)

**新手答**：“每轮给一个分数，好的回复给正 reward，差的给负 reward。”

**高手答**：

多轮 Agent 的 RL 比单轮难十倍——因为最终结果好坏是整个对话链的联合效果，单独某一轮很难判断贡献度。

**Reward 设计原则——全部用 Verifiable Reward**：

避免训 reward model（容易 reward hacking），直接用可验证的业务指标：
- 最终结果符合目标 → +100（如点餐金额在合理区间）
- 命中用户特殊需求（过敏忌口、偏好） → +120
- 推荐分量合理（荤素配比、人数匹配） → +80
- 对话轮次合理（不啰嗦也不遗漏） → +60

**Turn 级信用分配**：

整体 reward 只在对话结束时可观测，但需要分配到每一轮。常用方法：
- **Shapley Value 近似**：随机剔除某一轮，看最终 reward 变化多少 → 作为该轮的贡献度
- **Temporal Discount**：越靠近结束的轮次权重越高（因为越接近最终决策）
- **阶段性 reward**：在关键检查点（锅底确认、荤素确认、结算确认）给即时 reward

**User 模拟器**：
- 多轮 RL 没法找真人跑几万局 → 需要训一个 User 模拟器
- 输入：用户 profile（等级、偏好、过敏、消费习惯）
- 输出：根据 Agent 回复生成用户反应
- 关键：profile 里塞“结束点餐” token，控制对话自然终止

**差距在哪**：新手不理解多轮 reward 的“信用分配”难题——最终结果好不代表每一轮都好。高手用 verifiable reward 避免 reward hacking，用 Shapley/阶段性 reward 做 turn 级分配，用 user 模拟器解决“没人陪跑几万局”的 rollout 问题。

---


### Q：多轮对话 Agent 没有现成对话数据，如何从 UI 操作流合成 SFT 训练语料？

> 来源：海底捞大模型面经

**新手答**：“找标注团队人工写对话数据。”

**高手答**：

很多业务场景（点餐、客服、表单填写）的历史数据形态是**用户行为轨迹（trajectory）**，不是对话——用户点击菜品、选规格、改数量，这些操作流需要翻译成自然语言多轮对话才能做 SFT。

**合成流水线**：

1. **行为序列提取**：从日志中抽取用户的操作序列（选锅底 → 加菜 → 改备注 → 结算）
2. **模板化对话生成**：用 LLM 把操作序列翻译成多轮对话
   - 输入：`[选番茄锅底, 选牛油锅底, 加脆毛肚, 麻度1]`
   - 输出：Agent引导式点单的多轮对话
3. **多样性增强**：同一操作序列用不同 profile（新客/老客/过敏用户）生成不同风格的对话
4. **质量过滤**：用规则（轮次合理性、信息完整性）+ 模型打分过滤低质量样本

**SFT 关键细节**：
- 只计算 Agent 回复侧的 loss——User 轮次全 mask，防止模型学会模仿用户
- 对话中的隐式反馈（翻页停留 = 犹豫）转化为 Agent 主动推荐的触发条件
- 合成几十万条后做去重 + 难度分层，确保训练集覆盖各种用户类型

**差距在哪**：新手想到人工标注，成本高且难以覆盖长尾场景。高手的思路是“把已有业务数据转化为训练数据”——从行为轨迹到对话的自动化合成流水线，兼顾规模和质量。

---

## Q：Transformer 的整体架构、核心模块与实现流程是什么？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；[华为 一面 车BU 多模态大模型 AI算法工程师](https://www.nowcoder.com/feed/main/detail/3f64d287fcab43979808e9441d130ef0)；[迅雷 Agent一面](https://www.nowcoder.com/discuss/932392798559432704)；本轮追问：transformer前馈神经网络的结构，为什么会先提升维度后缩小维度（[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)）；本轮追问：Transformer 的底层原理是什么？为什么以前的卷积神经网络难以实现现在大模型的能力？（[9.22 阿里千问二面](https://www.nowcoder.com/feed/main/detail/5ff7b7fde8bc49eb960d5badde3ac623)）；[小鹏二面](https://www.nowcoder.com/feed/main/detail/7c2fa3dd92014d038603ba388fb078f4)；[高斯信息技术，ai开发工程师，一面](https://www.nowcoder.com/feed/main/detail/80a2ffb74adf42d9adec69ee3b7c73eb)；[腾讯混元 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/848f8b4430be4385ba403732f3a64cd0)；[小米预测算法一面](https://www.nowcoder.com/feed/main/detail/f4e8f2bb1f254bc29b2e22d2b9dfadaa)；[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)；[滴滴企业级算法实习生 一面](https://www.nowcoder.com/feed/main/detail/ea411234bf9f4e129eb5b8711861d6a3)；[未注明公司 AI 应用开发实习面试](https://www.nowcoder.com/feed/main/detail/637283f5b2ef4767b8458b10b930e568)；[得物 推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/a5a5c4100c4b42b1898c6284ab544f56)；[字节跳动 AI 应用开发一、二面](https://www.nowcoder.com/feed/main/detail/c1fbd2d203714b129e4e09736be5006a)；[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)；[海尔 Agent 系统工程师一面](https://www.nowcoder.com/feed/main/detail/f05864ee1b43409297abd2610078c790)；[思必驰 训推平台一面](https://www.nowcoder.com/feed/main/detail/d0213ef1a15c4ed7bf175f6b326ca597)；[华为 AI 应用技术面](https://www.nowcoder.com/feed/main/detail/a7dc754c8dda42c6baba7b9d30b4c38c)

**新手答**：“Transformer主要由嵌入、位置编码、多头注意力、前馈网络和残差归一化组成，通过注意力机制处理序列信息。”

**高手答**：

Transformer通常由编码器、解码器或仅解码器堆叠构成：输入先映射为向量并加入位置表示，再经过多头自注意力、前馈网络、残差连接与归一化；解码器还需用因果掩码阻止读取未来 token，并可通过交叉注意力读取编码器输出。实现时要处理张量形状、padding mask、因果 mask、训练时的 teacher forcing，以及显存和序列长度带来的二次复杂度。工程验证应分别检查 mask、位置编码、梯度和 loss 是否正常，并用小数据过拟合测试模块正确性，再评估吞吐、长文本效果与泛化。更深层或更宽的模型通常表达力更强，但成本、训练稳定性和过拟合风险也会上升。


前馈网络通常是两层线性变换夹非线性激活，先升维可扩大中间表示空间、增强每个 token 的特征组合能力，再降回残差通道维度以便相加并控制计算量。CNN 依赖局部感受野和固定卷积核，建模长距离依赖需堆叠很多层；注意力可动态建立全局 token 关系，更适合规模化扩展。

**追问补充**：对输入表示 X 做线性映射得到 Q=XWq、K=XWk、V=XWv，再计算 `softmax(QK^T / sqrt(d_k) + mask)V`。多头使用不同投影并行计算、拼接后再投影；交叉注意力的 Q 与 K/V 来自不同序列。参见 [Transformer 原论文](https://arxiv.org/html/1706.03762v7)。

**追问补充**：在 LLM 中，Transformer 最后一层通常接线性语言模型头，将隐藏状态映射到词表，训练时 logits 形状为 [batch, seq_len, vocab_size]。自回归推理只取最后一个位置；KV Cache 保存历史 token 的 K、V，后续只计算新 token 的 Q、K、V，避免重复计算，但会随上下文长度增长并占用显存。

**追问补充**：Transformer 是一种网络架构，不等于已经训练好的大模型。选择它主要因为注意力能动态建模长距离依赖，并支持较高效的并行训练；可以直接使用预训练模型，也可以保留其结构自行预训练或微调。大模型通常指参数规模更大、经过海量数据预训练并配套推理与对齐流程的模型，Transformer 只是其常见骨干。

**差距在哪**：浅答只会罗列模块，深答需要说明注意力与 mask 的数据流、训练实现、复杂度约束及如何用小规模实验验证正确性。

---

## Q：预训练与 SFT 在数据、目标函数、计算形态和基础设施上有什么区别？

> 来源：[AI Infra 小厂实习面经](https://www.nowcoder.com/feed/main/detail/166e576d5afa4a298cf9492ed51bed04)；本轮追问：BERT 的预训练任务和下游任务通常分别使用什么 loss？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：后训练数据形态是怎样的？（[本轮追问](https://www.nowcoder.com/feed/main/detail/c478feeef29340caac7b8c44d5a6c5e4)）；本轮追问：大模型是如何训练的？为什么能够进行 Next Token Prediction？（[9.22 阿里千问二面](https://www.nowcoder.com/feed/main/detail/5ff7b7fde8bc49eb960d5badde3ac623)）；[阿里云 Agent开发 一二面](https://www.nowcoder.com/feed/main/detail/fee780e1140147fbbad0f23a74e265c6)；[联宝科技秋招AI应用开发AI面面经](https://www.nowcoder.com/feed/main/detail/15a413ed04ef43e0a3061a82bd5ff6bb)；[ai面试](https://www.nowcoder.com/feed/main/detail/9042487b33c54921982d86614598d7ae)；[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)；[小红书产品工程师agent开发一面](https://www.nowcoder.com/feed/main/detail/f0950469136e47b0828373cfeefd82ce)；[超聚变 AI 软件工程师（AI 大模型）一面](https://www.nowcoder.com/discuss/948249299312242688)；[阿里健康 Agent 算法工程师实习一面](https://www.nowcoder.com/feed/main/detail/4543b76d09404ce7aa4530f448fb7715)；[小红书 AI 全栈二面](https://www.nowcoder.com/feed/main/detail/f9d0229e8501404aa71d86e1e8b282e7)

**新手答**：“预训练用海量无标注数据学习通用能力，SFT 用问答数据让模型学会对话。”

**高手答**：

两者都常使用下一个 Token 预测，但数据分布和 Loss Mask 不同。预训练面对大规模连续语料，通常对绝大多数有效 Token 计算 Loss，重点是数据去重、混合比例、长序列装箱和稳定扩展；SFT 使用指令、对话或 Agent 轨迹，通常只监督 Assistant 动作，System/User/Tool Observation 作为条件输入并 Mask，重点是任务覆盖、格式正确、边界样本和防止能力遗忘。

计算侧，预训练规模大、周期长，主要追求集群 MFU、并行效率、Checkpoint 和故障恢复；SFT 数据更小、实验更频繁，常用 LoRA/QLoRA 或较小学习率，关注多版本评测、快速回滚和数据配方可追溯。SFT 也可能全参训练，预训练也不一定只有纯文本，不能用“是否微调参数”定义两者。

验收目标也不同：预训练看 Loss、Scaling 趋势和通用能力，SFT 看指令遵循、领域任务、工具调用、安全以及基础能力回归。生产中应固定基座、Tokenizer、模板、Mask 规则和数据版本，否则无法判断提升来自训练目标还是协议变化。


训练时将序列右移构造监督信号：用前面的 Token 经过 Transformer 得到每个位置的隐藏状态，再预测下一个 Token，并对真实下一个 Token 的概率计算交叉熵。因果 Mask 保证当前位置看不到未来；海量文本提供了可并行计算的自监督标签，参数通过反向传播更新。

**追问补充**：经典的 InstructGPT 式 RLHF 流程先用示范数据做 SFT，再收集人类偏好比较训练奖励模型，最后以奖励信号优化策略并限制其偏离参考策略；其他对齐路线不必完全沿用此链路。需用独立偏好集和任务评测防范奖励投机。参见 [InstructGPT 论文](https://arxiv.org/abs/2203.02155)。

**追问补充**：学习率不能仅按预训练或 SFT 给出通用数值，应说明模型规模、初始化、优化器、可训练参数、有效批量与调度策略，再在预算内做小范围试验。传统任务模型与 LLM 的差异也不能仅归结为规模，要比较预训练目标、任务接口、上下文学习与适配方式，并在同一任务验证效果。

**追问补充**：需先明确 Decision Model 的接口：若是判别式模型，则按层预测标签而非生成文本，可对各层使用交叉熵，屏蔽非法子标签并按层级权重合并损失；若基于开源模型微调，应记录基座、监督标签、初始化和数据版本，不能把“微调”与“自研训练”混为一谈。

**差距在哪**：新手只按数据量区分，高手能连接 Loss Mask、数据管线、并行与实验迭代方式，以及两阶段不同的验收目标。

---

## Q：训练后量化的完整流程是什么？粒度、校准方法和离群值如何共同影响精度？

> 来源：[摩尔线程 AI Infra 二面](https://www.nowcoder.com/feed/main/detail/e1ac5e7fccf243c5898394d80911b3c0)、[智谱 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/846a09e34fea4fe9a7e14da2a88e3f72)、[百度 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/e7b7f56f4f0e4752a08c6b78566324f0)；本轮追问：模型量化是怎么做的？（[本轮追问](https://www.nowcoder.com/feed/main/detail/64868531af8d424b8aa55f46e313b478)）；[中兴 GPU 算子开发技术面试](https://www.nowcoder.com/feed/main/detail/634456784b3347c395dfac00bc24c0a5)；[未注明公司 AI 应用开发实习面试](https://www.nowcoder.com/feed/main/detail/637283f5b2ef4767b8458b10b930e568)；[阿里千问事业部 推理技术面试](https://www.nowcoder.com/feed/main/detail/f80f421b5bcf4dc08cc51e99f129c3ce)；[联芸科技二面](https://www.nowcoder.com/feed/main/detail/28c529a309df4662afd07393dc13aa3a)

**新手答**：“准备一批校准数据，统计最大最小值，再把 FP16 权重转成 INT8 或 INT4。”

**高手答**：

先确定量化对象和部署约束：只量化权重，还是同时量化激活、KV Cache；目标后端是否有对应 Kernel；允许多大精度回退。然后使用与线上分布一致、覆盖长短输入和困难样本的校准集采集张量统计，按 Per-Tensor、Per-Channel 或 Per-Group 选择缩放粒度，再决定对称/非对称量化、数据格式和舍入策略。

MinMax 实现简单，但单个离群值会拉大范围；Percentile 通过裁剪尾部换取主体分辨率；KL、MSE 等方法直接搜索量化前后分布或误差的折中。激活离群明显时，可采用通道级缩放、离群通道保留高精度或权重与激活重参数化。粒度越细通常误差越小，但 Scale 元数据、反量化和 Kernel 复杂度越高。

验收不能只看权重重构误差：需要逐层定位敏感模块，对困惑度、下游任务、安全集和长上下文分层回归，同时实测 TTFT、TPOT、吞吐、显存和成本。若后端没有高效低精度 Kernel，模型虽然更小，也可能因反量化或 Shape 不合适而更慢。

**追问补充**：先区分浮点精度转换、低比特权重量化与激活量化。FP16不等同INT8/INT4；PTQ通常在训练后确定表示或校准参数，QAT在训练中模拟相关量化误差，但不同方案是否需要校准、额外训练及支持哪些算子，须核对实现。以同一任务比较精度、显存、端到端延迟和兼容性，不能承诺低位宽必然更快。

**追问补充**：以 [TensorRT 量化说明](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/work-with-quantized-types.html)中的显式量化为例，导出后核对量化与反量化节点、尺度及输入形状。依次对照原模型、导出模型与目标设备上的引擎，定位首次明显偏离的层，再试更有代表性的校准数据或让敏感层保留高精度。

**差距在哪**：新手把 PTQ 当类型转换，高手把校准分布、粒度、离群值、Kernel 支持和端到端验收串成一条决策链。

---

## Q：Transformer 自注意力机制的原理、计算过程与作用是什么？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)；[小鹏二面](https://www.nowcoder.com/feed/main/detail/7c2fa3dd92014d038603ba388fb078f4)；[美团 正式批 一面 自动驾驶算法工程师](https://www.nowcoder.com/feed/main/detail/4065102c270e40758437b32297f58836)；[高斯信息技术，ai开发工程师，一面](https://www.nowcoder.com/feed/main/detail/80a2ffb74adf42d9adec69ee3b7c73eb)；[腾讯混元 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/848f8b4430be4385ba403732f3a64cd0)；[小红书产品工程师agent开发一面](https://www.nowcoder.com/feed/main/detail/f0950469136e47b0828373cfeefd82ce)；[得物 推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/a5a5c4100c4b42b1898c6284ab544f56)；[未注明公司 Agent 技术面试](https://www.nowcoder.com/feed/main/detail/0979eecf57104fd483c8ad5c58e6632c)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)；[面壁智能大模型评测算法实习一面](https://www.nowcoder.com/discuss/954395043299590144)

**新手答**：“自注意力会根据序列中不同 token 的相关性计算权重，让每个 token 聚合其他 token 的信息。”

**高手答**：

自注意力把输入表示分别线性映射为 Query、Key、Value，先计算 QKᵀ，再除以√d_k 稳定数值，经过 mask 和 softmax 得到权重，最后对 V 加权求和；多头机制让模型在不同子空间学习不同关系，再拼接并投影。它能直接建立远距离依赖，但标准实现的时间和显存开销随序列长度平方增长，padding 和未来信息泄漏也会造成明显问题。实现时需核对 batch、head、sequence、head_dim 的形状，区分 padding mask 与 causal mask，并处理数值精度和全屏蔽行。验证可用手算小矩阵、检查权重和为一、做因果遮挡测试，再通过小数据过拟合确认反向传播正确。稀疏或线性注意力可降成本，但可能牺牲表达能力或引入实现复杂度。

**追问补充**：Self-Attention的Q/K/V来自同一输入序列，Cross-Attention通常让Q来自目标侧、K/V来自源侧；编码器—解码器场景见 [Transformer原论文](https://arxiv.org/abs/1706.03762)。比较时说明信息流、两侧长度、投影后维度与mask语义；不能只说换一种attention必然更准。

**差距在哪**：浅答只描述相关性加权，深答必须写出 QKV 计算、mask、复杂度、张量形状、数值稳定性与可验证的实现边界。

---

## Q：GPTQ、AWQ、SmoothQuant 与 AdaQuant 的核心思路有什么不同？

> 来源：[智谱 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/846a09e34fea4fe9a7e14da2a88e3f72)、[后摩智能 AI Infra 一面](https://www.nowcoder.com/feed/main/detail/9b2e184532094836bfeb0658f3c0f22a)、[AI Infra 小厂面经](https://www.nowcoder.com/feed/main/detail/c7eee5b04fb8424aa4847f0e21fab875)；本轮追问：了解哪些模型量化方法？（[云鼎科技 nlp/机器学习面经](https://www.nowcoder.com/feed/main/detail/2dc11570227c4a90b70b996469b0b6c1)）；[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)

**新手答**：“它们都是低比特量化方法，GPTQ 和 AWQ 量权重，SmoothQuant 量激活。”

**高手答**：

这些方法处理的困难不同。GPTQ 用校准数据近似二阶信息，按块逐步量化权重并补偿误差，重点是 Weight-only PTQ 的重构质量；AWQ 根据激活统计识别对输出更敏感的权重通道，通过缩放保护显著权重，再做低比特权重量化；SmoothQuant 把激活中的离群难度通过等价缩放迁移到更容易量化的权重侧，主要服务 W8A8 一类权重和激活同时量化场景。

AdaQuant 这一名称在不同论文或实现中可能指不同的自适应量化方案，不能只背缩写。回答时应先锁定具体论文或库，再说明它优化 Scale、舍入还是逐层重构。方法可以组合，但组合后的格式必须被 Serving 后端支持，否则离线误差更低也不等于线上收益更高。

选型要看模型结构、目标位宽、是否量化激活、校准数据、允许的校准成本和硬件 Kernel。最终用同一基线比较质量、模型大小、预处理时间、端到端时延和吞吐，不能引用脱离模型与硬件的固定加速倍数。

**差距在哪**：新手记方法标签，高手说清每种方法在解决哪类误差、依赖什么统计，以及算法收益如何受部署后端约束。

---

## Q：为什么 Step-level SFT 之后再进行 GRPO，通常比直接从基座模型开始做 GRPO 稳定？

> 来源：唯品会/NLP算法实习一面【[百度正式批：一面结束第二天就约二面了](https://www.nowcoder.com/discuss/925108144831725568)追问：SFT和GRPO是分两阶段的吗？】【[MiniMax - 大模型算法岗（后训练 / SFT / RL 方向，独角兽）](https://www.nowcoder.com/discuss/925527528259743744)追问：SFT 的作用是什么？为什么通常先做 SFT 再做强化学习？】【[MiniMax - 大模型算法岗（后训练 / SFT / RL）](https://www.nowcoder.com/discuss/926272883872075776)追问：SFT 的作用及为何先 SFT 后 RL？】；[9.18号合合信息多模态大模型算法研究员-一面](https://www.nowcoder.com/discuss/933406132259868672)

**新手答**：“SFT先打个基础，GRPO在上面调效果更好。”

**高手答**：

**根本原因**：GRPO 需要模型能生成“有区分度”的样本来计算相对奖励。

**直接从基座做GRPO的问题**：

1. **采样质量差**：基座模型在tool-use任务上几乎随机输出，生成的多个样本之间质量无明显差异 → 相对奖励方差接近0 → 梯度信号极弱
2. **格式不对齐**：基座不会输出正确的工具调用格式，所有样本的reward都是0 → GRPO的advantage全为0，等于没训练
3. **探索空间太大**：基座的策略空间极其分散，GRPO的exploration效率极低

**SFT先做的价值**：

1. **格式对齐**：模型学会了输出正确格式的工具调用 → GRPO采样时至少格式对了
2. **缩小策略空间**：模型已经大致知道“该做什么”，GRPO只需优化“怎么做得更好”
3. **提供reward区分度**：SFT后的模型能生成“质量有高有低”的轨迹 → GRPO的相对奖励有意义

```mermaid
flowchart LR
    subgraph bad["直接 GRPO（不稳定）"]
        direction LR
        B1["基座模型"] --> B2["采样：格式全错\nreward 全为 0"]
        B2 --> B3["advantage = 0\n无学习信号"]
    end

    subgraph good["SFT → GRPO（稳定）"]
        direction LR
        G1["基座模型"] --> G2["SFT：学会格式\n缩小策略空间"]
        G2 --> G3["GRPO：采样质量有区分\n相对奖励有意义"]
    end
```

**类比**：先教人走路（SFT），再教人跑得快（GRPO）。直接教婴儿跑步，反馈信号全是负的。

**工程经验**：SFT阶段用 200-500 条高质量轨迹就够，关键是覆盖常见工具组合模式。

**追问补充**：判断可以进入RL，不看单一训练损失，而用未参与训练的任务集验证：格式和工具调用成功率稳定，基础任务正确率达到可用水平，奖励能区分不同轨迹且采样不是几乎全成功或全失败；同时检查多次评估方差、异常轨迹和策略是否明显偏离SFT基线。达到稳定基线后再逐步放大RL范围。

**差距在哪**：面试官考的是对“SFT+RL”两阶段训练范式背后信息论原理的理解——为什么是两步不是一步。能说出“基座模型采样无区分度导致GRPO梯度信号消失”这个核心原因，说明你理解了GRPO的工作前提。

---

## Q：GRPO 中相对奖励是如何计算的？同一组奖励方差接近零时如何处理？

> 来源：唯品会/NLP算法实习一面；本轮追问：DeepSeek-R1模型具体是如何训练的？（[本轮追问](https://www.nowcoder.com/discuss/926463586325495808)）；本轮追问：group里reward全为0或全为1会有什么问题？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；[字节算法（Agent）凉经](https://www.nowcoder.com/feed/main/detail/6d80836574e647d39eb9842dc4131ace)；[10.20日快手多模态大模型算法工程师一面](https://www.nowcoder.com/discuss/942532364704534528)；[字节跳动 Data 广告部门一面](https://www.nowcoder.com/discuss/944237470399332352)

**新手答**：“奖励减去均值再除以标准差。”

**高手答**：

**GRPO 相对奖励计算**：

- 对同一个 prompt，采样 K 条 response（如 K=8）
- 计算每条的 reward：r_1, r_2, ..., r_K
- 相对奖励（advantage）：A_i = (r_i - mean(r)) / std(r)
- 本质：在这组样本内做 z-score 标准化——“相对同组其他样本好多少”

**方差接近零的场景**：

- 全部正确（全0/全1 reward）：所有样本质量一样，无法区分好坏
- 任务太简单/太难：简单任务所有样本都对了，难任务所有样本都错了

**处理方案**：

| 方案 | 做法 | 原理 |
|------|------|------|
| 跳过该 batch | 方差 < ε（如0.01）时不计算loss | 避免用噪声梯度污染模型 |
| 增大采样数K | K=8改为K=16 | 增加出现质量差异的概率 |
| 温度调高 | 采样时用更高temperature（如1.0→1.2） | 增加输出多样性 |
| 混合难度prompt | batch内包含不同难度的prompt | 避免整个batch方差为0 |
| 细粒度reward | 不只是0/1，用连续分数（工具选对+0.3，参数对+0.3，最终答案对+0.4） | 增加区分度 |

```mermaid
flowchart TB
    A["采样 K 条 response"] --> B["计算 rewards"]
    B --> C{"std(rewards) < ε？"}
    C -->|"是"| D["跳过该组\n不计算梯度"]
    C -->|"否"| E["正常计算 advantage\nA_i = (r_i - mean) / std"]
    E --> F["更新策略"]
    D --> G["诊断原因"]
    G --> H1["太简单 → 移除该 prompt"]
    G --> H2["太难 → 降低难度/增大 K"]
    G --> H3["多样性不够 → 提高 temperature"]
```

**工程经验**：实际训练中约5-10%的batch会遇到方差为0的情况，直接skip不会显著影响收敛。

**差距在哪**：面试官考的是对GRPO训练细节的工程经验——论文里不会写“方差为0怎么办”，但实际训练必须处理。能给出五种具体方案并说出“5-10%的batch会遇到”这样的经验数据，说明你做过RL训练而非只读过论文。

---

## Q：Agentic CPT、SFT、RL 三阶段分别训练什么能力？

> 来源：字节跳动/AI Agent 秋招一面【[阶跃星辰（Stepfun）- 大模型算法岗（Post-train）](https://www.nowcoder.com/discuss/926273007276814336)追问：后训练全链路（数据→SFT→RL）详细介绍？】；本轮追问：请介绍一下目前的大模型训练流程。（[本轮追问](https://www.nowcoder.com/discuss/927984221740630016)）；本轮追问：SFT 流程是什么？（[敦煌网推荐算法](https://www.nowcoder.com/feed/main/detail/915613d6a3274e87b815a85ca8002a45)）；[科大讯飞后训练强化学习一面](https://www.nowcoder.com/discuss/952962325076635648)；[百度大模型算法二面](https://www.nowcoder.com/discuss/952267085965533184)

**新手答**：“CPT 学领域知识，SFT 学格式，RL 提升效果。”

**高手答**：

三阶段解决的问题不同：

| 阶段 | 主要数据 | 核心目标 |
|------|----------|----------|
| Agentic CPT | 领域文档、代码、工具说明、交互日志 | 建立领域表征和环境先验 |
| SFT | 高质量示范轨迹 | 学会协议、工具格式、规划和恢复范式 |
| RL | 可执行环境中的在线采样轨迹 | 超越示范，优化任务成功率、成本和安全 |

CPT 不能替代 RAG，它适合稳定、通用的领域模式，不适合频繁变化的事实；SFT 要覆盖成功、澄清和失败恢复轨迹，避免模型只会“顺风局”；RL 的奖励应包含任务完成、工具正确性、效率和安全，并通过 KL 约束防止破坏已有能力。

工程上不是固定三段全做：基座已懂领域且示范足够时可跳过 CPT；没有可靠可验证环境时不要贸然上 RL。每阶段都要用同一套端到端基准验收，避免局部 loss 下降却任务成功率变差。


SFT 流程通常是：收集并脱敏示范数据，清洗去重、统一对话和工具调用格式，按任务划分训练集、验证集和测试集；设置监督目标训练并监控验证指标，保存候选检查点，再用端到端任务、格式正确率和安全边界评测，抽查 bad case 后迭代数据。

**追问补充**：先问清团队对 mid-training 的定义。若指通用预训练与指令微调之间的专项继续训练，用固定预算对比目标域留出损失、下游任务收益与通用能力回退；不要把训练损失下降当成指令遵循已经改善。

**差距在哪**：新手只背训练名词，高手能说明每阶段的数据、能力边界、可跳过条件和统一验收标准。面试官考的是 Agent 后训练方案设计。

---

## Q：LoRA 应该挂在哪些层？rank、alpha 和 dropout 如何共同影响效果？

> 来源：Shopee 大模型一面（2026-08-22）【[阶跃星辰（Stepfun）- 大模型算法岗（Post-train）](https://www.nowcoder.com/discuss/926273007276814336)追问：LoRA 的 rank 值越大越好吗？为什么？】；本轮追问：LoRA如何初始化？A、B为什么不能全0？A、B矩阵哪一个初始化为0？（[本轮追问](https://www.nowcoder.com/discuss/926468630819213312)）；本轮追问：LoRA 是什么？（[本轮追问](https://www.nowcoder.com/discuss/926677767104532480)）；[pdd 9.19 线下面试](https://www.nowcoder.com/feed/main/detail/7c13db0617cd41f49ed495cebfe04482)；[小鹏二面](https://www.nowcoder.com/feed/main/detail/7c2fa3dd92014d038603ba388fb078f4)

**新手答**：“通常挂 Q、V，rank 越大能力越强，dropout 防过拟合。”

**高手答**：

挂载层取决于任务需要改变什么能力。只挂注意力 Q/V 参数少，适合轻量适配；需要明显改变表达、领域风格或生成能力时，常同时评估 K/O 与 MLP 的 up/down/gate 投影。不能只按经验固定层，应通过目标模块消融比较质量、显存、吞吐和合并成本。

`rank` 决定增量矩阵容量，过小欠拟合、过大增加显存并可能记忆噪声；缩放通常是 `alpha / rank`，改变 rank 时要同步理解有效更新幅度；dropout 对小数据可正则化，但过高会削弱有限的适配信号。最终按验证集与能力回归集联合选参，并记录基座、目标模块和量化配置，否则 LoRA 参数不可复现。

**追问补充**：[LoRA 原论文](https://arxiv.org/html/2106.09685v2)冻结原权重，以低秩矩阵表示增量，常见形式为 `W = W0 + (alpha/r)BA`。A 随机、B 为零时初始增量为零，B 可先获得梯度；若两者都为零，这条双线性更新路径的梯度也为零。实现中还应核对缩放规则及实际训练参数。

**差距在哪**：新手背默认配置，高手从能力目标、容量、缩放和消融实验解释选层与超参数。

---

## Q：Agentic RL 与普通 LLM RL 的核心差异是什么？

> 来源：腾讯大模型算法岗一二面（2026-08-22）【[腾讯（WXG）- 大模型算法岗（一面）](https://www.nowcoder.com/discuss/925163074921709568)追问：智能体强化学习（Agentic RL）与传统 RL 在训练范式和信用分配上的核心差异是什么？】【[字节跳动 - 大模型算法岗（强化学习方向）](https://www.nowcoder.com/discuss/925523582761857024)追问：智能体强化学习（Agentic RL）与传统 RL 在训练范式和信用分配上的核心差异是什么？】【[腾讯（CSIG）- 大模型算法岗（RLHF 与多模态）](https://www.nowcoder.com/discuss/925526785003909120)追问：智能体强化学习（Agentic RL）与传统 RL 在训练范式和信用分配上的核心差异是什么？】【[字节跳动 - 大模型算法岗（RL/后训练方向）](https://www.nowcoder.com/discuss/926272098744438784)追问：智能体强化学习（Agentic RL）与传统 RL 在训练范式和信用分配上的核心差异？】；[面壁智能大模型评测算法实习二面](https://www.nowcoder.com/feed/main/detail/1cee5bf1915d42f091054916b4022650)

**新手答**：“Agentic RL 的轨迹更长，还包含工具调用。”

**高手答**：Agentic RL 优化的是部分可观测环境中的多步状态转移，动作包含语言、工具和等待，奖励常来自外部终态且延迟稀疏；策略还受权限、成本和不可逆副作用约束。训练需可重置沙箱、工具版本、用户模拟器和轨迹级信用分配，并保留恢复/澄清动作。普通文本 RL 更接近单次响应偏好，环境和副作用更弱。

**差距在哪**：新手只看到长度，高手看到环境、动作空间、信用分配和安全约束都改变了。

---

## Q：SFT 训练数据如何获取、构造与清洗？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；[淘天集团 Agent算法 一面](https://www.nowcoder.com/discuss/931957859154132992)；[美团 正式批 二面 自动驾驶算法工程师](https://www.nowcoder.com/feed/main/detail/e8d80550c54142998826415f0de258a0)；[美团 正式批 一面 自动驾驶算法工程师](https://www.nowcoder.com/feed/main/detail/4065102c270e40758437b32297f58836)；[高斯信息技术，ai开发工程师，一面](https://www.nowcoder.com/feed/main/detail/80a2ffb74adf42d9adec69ee3b7c73eb)；[华为 后训练与强化学习实习一面](https://www.nowcoder.com/feed/main/detail/bd8dc3f838c541bfbf8c5689f2fc2bac)

**新手答**：“SFT 数据通常来自人工标注、业务日志和公开数据，经过脱敏、去重、清洗后用于监督微调。”

**高手答**：

SFT 数据的作用是把通用模型调整到特定任务的输入输出格式、领域知识和行为规范。来源可包括人工编写或标注、经过授权的业务样本、合成数据和公开数据；构造时应明确任务定义、统一对话模板，并保留高质量正例及必要的拒答、安全样本。清洗需要做去重、格式校验、隐私与敏感信息处理、错误答案筛除、长度和分布控制，避免数据泄漏、模板污染与单一来源偏差。生产上要记录来源、版本和授权边界，按训练集、验证集、测试集隔离，并检查近重复样本。验证不能只看训练损失，还应做人工盲评、任务指标、鲁棒性、安全性和切片评估。人工质量高但成本高，合成数据便宜却可能放大模型错误，业务日志真实但需严格脱敏和权限治理。

**追问补充**：“专家经验思考监督数据”是把专家在真实任务中的可复用决策过程结构化记录下来，例如问题拆解、约束识别、方案取舍、工具选择、结果校验及拒答边界，并以输入—判断依据—输出—验证结果形成样本。重点监督可验证的决策依据，不等同于无约束披露隐性思维链。

**追问补充**：验证集通常从与生产目标一致、但未参与训练的数据来源中留出，可按任务、领域和难度分层，并对近重复样本做隔离；数据量较小时可采用时间切分或交叉验证，确保验证集不含训练泄漏，能代表上线分布。

**追问补充**：端到端流程可概括为：明确多路标签定义，构造统一指令输入与结构化输出，按用户、时间及近重复样本隔离训练/验证/测试集，完成模板化、微调、离线评估和人工抽检。分层预测先分别识别中间层级再组合，便于定位错误但误差会传递；端到端直接预测最终标签，链路更简单但需要更多覆盖数据，并应按各层级及整体指标对比验证。

**差距在哪**：浅层回答只列举数据来源；面试官更关注数据授权与脱敏、构造规范、质量验证、数据泄漏及人工与合成数据的权衡。

---

## Q：Agent 交互轨迹与普通语言模型语料有什么区别？如何仿真高质量轨迹？

> 来源：字节/Agent 算法实习一面；本轮追问：仿真中具体看哪些指标？（[本轮追问](https://www.nowcoder.com/feed/main/detail/46556042061840eca6af69727e72909c)）；本轮追问：什么是“高质量数据”？（[本轮追问](https://www.nowcoder.com/feed/main/detail/c478feeef29340caac7b8c44d5a6c5e4)）；[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)

**新手答**：“Agent 数据多了工具调用和多轮对话，可以让强模型生成。”

**高手答**：

普通语料主要学习下一个 token；Agent 轨迹还包含环境状态、计划、动作、工具参数、observation、奖励和终止原因。质量不仅看文本自然度，还看动作是否合法、状态是否连续、工具结果是否真实、失败恢复是否合理。

仿真流程应基于可执行环境：先从真实任务分布采样目标和约束，再让用户模拟器产生澄清、改口和中断；Agent 在沙箱中调用真实或高保真工具，记录成功与失败轨迹；验证器检查最终结果和每一步状态转移。数据集同时保留最优轨迹、可恢复失败轨迹和不可恢复负例，并按任务难度、工具依赖深度和异常类型分层采样。

强模型自举只能生成候选，不能把虚构 observation 当真值。工具结果、权限和最终状态必须由环境或规则验证，抽样再由人工审计。

**差距在哪**：新手把轨迹当“带工具标签的对话”，高手理解它是状态转移数据，并用可执行环境、用户模拟器和验证器保证真实性。

---

## Q：Agentic RL 数据筛选为什么会排除部分学生错误轨迹？哪些可恢复错误反而值得保留？

> 来源：[阿里云 AI Infer 一面](https://www.nowcoder.com/discuss/921086976030150656)；本轮追问：按照Agentic RL的数据采集逻辑会有什么问题，怎么解决？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）；本轮追问：有一些模型的badcase数据和一个很大的数据池，怎么提高模型在这方面的表现？采样过程是怎样的？（[阿里千问C端一面凉经-7.2](https://www.nowcoder.com/discuss/932006434923958272)）；[秋招 淘天 AI Agent / 大模型应用研发 二面](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50)

**新手答**：“错误轨迹会教坏模型，所以全部过滤，只保留成功轨迹。”

**高手答**：

先挑战前提：**没有“错误轨迹一律排除”的通用规则**。要区分它在训练中扮演什么角色。

- 作为 SFT/蒸馏目标：如果把学生的错误 Action 当成 target，确实会强化错误；环境损坏、奖励错标、工具协议解析失败等脏轨迹也应隔离。
- 作为 on-policy RL 样本：失败正是当前策略分布的一部分，直接删掉会造成选择偏差，还可能让训练看不到最需要修复的状态。
- 作为恢复能力数据：`错误动作 → 真实 Observation → 识别错误 → 改计划 → 成功` 很有价值，但 loss 应监督纠正动作，不能把错误动作伪装成专家示范。

我会给轨迹记录 `policy_version`、环境/工具版本、Action 合法性、奖励可信度、首错步骤、是否可恢复和终态。筛选顺序是：先去掉环境/标签损坏数据，再把有效成功轨迹、可恢复失败和不可恢复失败分桶；SFT、偏好学习和 RL 分别消费适合自己的视图。还要保留失败率和过滤率监控，防止只训练“顺风局”。

没有主流算法规定“失败轨迹必须全部过滤”，这是数据视图和训练目标共同决定的工程选择。近期 [SENTINEL failure-driven Agent RL 论文](https://arxiv.org/abs/2606.12908)还会从失败轨迹归纳错误模式并生成针对性任务，进一步说明失败不是天然废料；但这项研究的具体收益不能外推成所有任务的通用结论。


面对已有 badcase，先按错误类型、首错位置、难度和可恢复性聚类，再从大池中检索相似状态做分层采样：提高高价值 badcase 和边界样本比例，同时保留随机样本防止分布偏移。可用成功修复率、同类错误下降和线上回归集验证采样是否有效。

**差距在哪**：新手按成功/失败二分数据，高手会区分错误示范、有效探索和恢复轨迹，并防止筛选改变 on-policy 分布。

---

## Q：长时序任务中的 Agent RL 为什么容易训练失稳？如何缓解？

> 来源：[字节大模型算法岗](https://www.nowcoder.com/discuss/926272098744438784)、[腾讯 CSIG 大模型算法岗](https://www.nowcoder.com/discuss/925526785003909120)、[腾讯 WXG 大模型算法岗](https://www.nowcoder.com/discuss/925163074921709568)；本轮追问：RL训练前期学不动应该怎么处理？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）

**新手答**：“轨迹太长导致奖励稀疏，可以加过程奖励和增大 Batch。”

**高手答**：长轨迹会同时放大信用分配、方差和分布漂移：终局奖励难判断哪一步有效，少数早期动作会改变后续全部状态；工具延迟、环境随机性和无效长轨迹造成回报重尾；一次 Policy 更新后，旧 Rollout 与新策略的比率在多步连乘下更容易偏离；截断还会把未完成任务误标成失败。只增大 Batch 不能修复错误奖励或环境不可复现。

治理从数据与环境开始：固定工具/环境版本并记录完整轨迹，区分超时、环境故障和策略失败；从短任务、小动作空间和可靠初始策略做 curriculum，再逐步延长 horizon。训练侧使用可验证的阶段里程碑、价值基线或分段 Advantage 降方差，对异常长轨迹和极端重要性权重做诊断性裁剪，并控制每次更新幅度与 Rollout 新鲜度；过程奖励必须做防作弊测试，不能鼓励模型刷步骤。

评测按轨迹长度切片，观察成功率、首错步骤、有效动作率、奖励方差、KL/策略漂移、工具错误、恢复率和单位成功成本。若短任务改善而长任务退化，应先检查信用分配和状态覆盖，不要用总体平均值掩盖 horizon collapse。


训练前期学不动时，先核对奖励是否可达、动作是否被环境正确执行、终止与截断标记是否正确，并用短任务和可视化轨迹定位首个错误。若探索不足，可用示范或离线数据预热策略、降低任务难度，再逐步放开探索；同时以成功率和有效动作率验证是否真正改善。

**差距在哪**：新手只看到奖励稀疏，高手把环境噪声、策略滞后、长尾方差、截断偏差和课程学习连成稳定训练闭环。

---

## Q：DAPO 为什么可以不使用额外 KL 惩罚？它如何维持策略更新稳定？

> 来源：[字节大模型算法岗](https://www.nowcoder.com/discuss/926272098744438784)、[字节强化学习岗](https://www.nowcoder.com/discuss/925523582761857024)；本轮追问：强化学习的核心目标是什么？（[本轮追问](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)）；本轮追问：动态采样的原理和具体流程是什么？（[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)）

**新手答**：“DAPO 用 Clip 就能限制更新，所以不需要 KL。”

**高手答**：先限定论文语境。[DAPO 论文](https://arxiv.org/abs/2503.14476)是在长链推理 RL 设置中报告移除 KL 项，并不是证明所有策略优化都不需要参考约束。它通过 asymmetric clipping 的 Clip-Higher 给低概率探索 Token 更大的上升空间，同时仍限制概率比率；Dynamic Sampling 移除组内奖励全相同、没有有效梯度的样本；Token-Level Policy Gradient、长度相关处理与稳定的数据/训练系统共同控制更新质量。

Clip 约束单样本概率比率，KL 衡量策略分布整体偏移，两者不等价。没有显式 KL 时仍要监控实际 KL、熵、Clip Fraction、重要性比率、响应长度、奖励方差和验证集能力；出现策略坍缩、语言漂移或 Reward Hacking 时，可以收紧学习率/Clip、改采样与奖励，必要时重新引入 KL 或参考模型约束。

因此正确回答是“在该算法和实验条件下，显式 KL 不是稳定性的唯一来源”，而不是“DAPO 证明 KL 无用”。复现还要核对代码版本、模型、数据、Reward 和采样配置，不能只抄论文中的一个开关。


动态采样通常先为每个问题采样一组回答并计算可验证奖励，再按组内奖励是否有效筛掉全同或无区分度的组；不足时继续采样或补充批次，最后仅将有效组计算优势并进入梯度更新，同时记录保留率、采样成本和奖励分布，防止过滤造成偏差。

**差距在哪**：新手把 Clip 当 KL 的替代公式，高手能区分局部更新约束与全局分布漂移，并说明 DAPO 的稳定性来自一组机制。

---

## Q：决策任务的 label 如何定义？预测任务如何设计监督信号？

> 来源：[本轮面经（文章 30）](https://www.nowcoder.com/feed/main/detail/2981f94b70954a38bd30804a7a3071af)；[高斯信息技术，ai开发工程师，一面](https://www.nowcoder.com/feed/main/detail/80a2ffb74adf42d9adec69ee3b7c73eb)；[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)；[腾讯面经 腾讯大模型算法岗面经-04](https://www.nowcoder.com/discuss/940391665104064512)；[华为 后训练与强化学习实习一面](https://www.nowcoder.com/feed/main/detail/bd8dc3f838c541bfbf8c5689f2fc2bac)

**新手答**：“决策标签是动作，预测标签是未来轨迹。”

**高手答**：先定义决策粒度、时间范围和成功条件。离散决策可用动作类别与 mask，连续控制要标注目标速度、加速度或轨迹，并明确不可行动作和安全约束。预测监督要记录未来轨迹、置信度、有效时长及遮挡/失效标记，按时间对齐输入与标签，避免把未来信息泄漏进特征。多模态未来可用集合或分布监督，损失组合位置误差、终点误差和碰撞/可行性约束；评测按场景和长尾切片报告，不能只看平均 L2。

**追问补充**：标签如何对齐取决于训练目标。若完整语料有序列 1、2、3、4、5，下一 Token 训练可用前四项预测 2、3、4、5；若只给出了前四项，则不能凭空造出第五项标签，应按数据窗口和掩码规则处理边界。整段预测一个目标又是不同的数据契约。

先定义标签本体和判定窗口，把描述拆成主体、动作、时间、结果及上下文约束，再依据标注规范映射到标签；无法确定或信息冲突时标为待复核而非猜测。通过双人标注、抽样仲裁和混淆矩阵检查映射一致性，并保留原文与证据片段。

**追问补充**：一个样本允许多个标签时，可使用逐标签logit与二元目标，而互斥类别才常用Softmax。实现可参考 [PyTorch BCEWithLogitsLoss](https://docs.pytorch.org/docs/stable/generated/torch.nn.BCEWithLogitsLoss.html)，它已结合Sigmoid与BCE以改善数值稳定性，不能在输入前再重复Sigmoid。阈值、类别不平衡处理和micro/macro指标须在独立验证集校准。

**差距在哪**：新手只说标签名称，高手能说明标签 schema、对齐、mask、损失和评测如何闭环。

---

## Q：为什么选择 AC 自动机、TextCNN、FastText 和 TinyBERT，而不是更深的模型？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)；[快商通一面凉经 丨 大模型Agent全栈](https://www.nowcoder.com/feed/main/detail/36f96f0e0ff249e2b8025cbe9b19927d)；[10.12字节推荐算法实习](https://www.nowcoder.com/feed/main/detail/b1c21204dc174dab82206bb3a2f94902)；[华为 后训练与强化学习实习一面](https://www.nowcoder.com/feed/main/detail/bd8dc3f838c541bfbf8c5689f2fc2bac)；[未注明公司 AI 应用开发实习面试](https://www.nowcoder.com/feed/main/detail/637283f5b2ef4767b8458b10b930e568)

**新手答**：“这些模型轻量，线上速度快。”

**高手答**：按任务拆分模型职责：AC 自动机适合高精度词面规则，TextCNN/FastText 适合低延迟局部模式或基线，TinyBERT 在需要上下文语义时提供更强表达。更深模型可能提升复杂语义召回，却增加参数、延迟、蒸馏和维护成本。应以业务误报/漏报代价、长尾覆盖、CPU/GPU 预算和可解释性做分层级联，并通过统一数据、阈值和切片评测决定是否升级，而不是把“更深”当作必然更好。

**追问补充**：已明确的禁止词或格式约束可先用确定性规则快速拦截，便于审计和回归；但关键词无法覆盖同义改写、上下文和隐含语义，也可能误伤引用场景。工程上把规则、语义分类、权限控制和人工复核组合使用，分别测误报与漏报；不要把命中词表或一条 Prompt 当成完整保障。

**追问补充**：三个模型可采用并行打分或分层级联，统一输出标签概率，再按验证集为各标签设阈值并处理冲突。TinyBERT依赖上下文语义和注意力建模，适合同义改写、长距离依赖明显的类别；样本少、词面模式强或领域分布偏移的类别，TextCNN/FastText可能更稳，应按标签切片比较混淆矩阵与召回率。

**差距在哪**：新手只讲轻量，高手能把模型放入级联链路并说明效果与成本证据。

---

## Q：OPD（On-Policy Distillation）是什么？与强化学习有什么关系，对教师模型有什么要求？

> 来源：[9.14日美团多模态生成大模型二面](https://www.nowcoder.com/discuss/930520072370606080)；[字节算法（Agent）凉经](https://www.nowcoder.com/feed/main/detail/6d80836574e647d39eb9842dc4131ace)；[10.20日快手多模态大模型算法工程师一面](https://www.nowcoder.com/discuss/942532364704534528)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)；[科大讯飞后训练强化学习一面](https://www.nowcoder.com/discuss/952962325076635648)

**新手答**：“OPD 是让学生模型在自己的生成分布上学习教师模型的概率分布，可看作结合了模仿学习和强化学习思想的训练方法。”

**高手答**：

OPD让学生先按自身策略采样，再用教师对这些轨迹的逐 token 概率与学生概率形成似然比或奖励，优化学生策略，因此属于策略优化式蒸馏，而不是单纯对固定教师样本做监督学习。[Scaling Reasoning Efficiently via Relaxed On-Policy Distillation](https://arxiv.org/abs/2603.11137)指出其核心收益是减少分布错配，但比普通交叉熵更易因奖励尖峰、长链累积和教师不确定性而不稳定；可用裁剪、掩码、KL约束和可靠区域过滤缓解。[Trust Region On-Policy Distillation](https://arxiv.org/abs/2606.01249)进一步强调信任域。它与RL共享采样、奖励和策略更新框架，但奖励主要来自教师而非环境；与DPO不同，DPO通常用偏好对做离线相对优化。教师应更强、概率输出可靠、覆盖学生探索区域且推理成本可承受。应验证任务成功率、校准度、KL、长度偏差、崩溃率和不同采样温度下的鲁棒性。

**追问补充**：需先明确使用哪一种 OPD 目标。例如 [Thinking Machines 的实现](https://thinkingmachines.ai/blog/on-policy-distillation/)在学生生成轨迹上使用教师与学生的逐 Token 对数概率构造反向 KL 学习信号。监督粒度、掩码和更新方式必须与算法一致，不能把额外 KL、熵项或 PPO clipping 当作所有 OPD 的固定组成；训练稳定性仍需独立评估。

**差距在哪**：浅层回答只把OPD说成“教师教学生”，深入回答要辨析其on-policy分布、教师概率奖励、稳定性控制，以及与RL和DPO的边界。

---

## Q：Tool-use 轨迹长度与任务复杂度有什么关系？训练数据应如何分布？

> 来源：唯品会/大模型算法实习；本轮追问：序列长度怎么确定的？（[本轮追问](https://www.nowcoder.com/discuss/927381090602348544)）；[秋招 淘天 AI Agent / 大模型应用研发 二面](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50)

**新手答**：“简单任务轨迹短，复杂任务轨迹长，训练时都放一些。”

**高手答**：

轨迹长度不是目标，而是任务复杂度、工具依赖深度和失败恢复次数的结果。最短轨迹通常是一次工具调用：识别意图、填参数、调用、回答；最长轨迹可能包含规划、多个有依赖的工具、观察结果、重规划和失败恢复。

数据集不能按 token 长度机械配比，应按能力分桶：

| 分桶 | 典型轨迹 | 训练目标 |
|------|----------|----------|
| 单工具短轨迹 | 1 次调用 | Schema 遵循、参数填充 |
| 多工具并行 | 多个无依赖调用 | 工具选择、结果聚合 |
| 多工具串行 | A 的输出作为 B 的输入 | 依赖推理、状态传递 |
| 长程恢复轨迹 | 调用失败后重试或换工具 | 错误诊断、重规划 |

工程上先统计生产任务的步骤数、工具数、依赖深度和失败率，再分层采样。训练时使用长度分桶和 token-budget batch，避免少量超长样本吞掉显存；评测则按桶分别报告成功率，不能只看总体平均值。

**差距在哪**：新手只看到“长短”，高手会把轨迹长度还原为工具依赖、规划和恢复能力，并说明如何分桶采样与分层评测。面试官考的是训练数据是否真实覆盖线上任务分布。

---

## Q：Tool-use 强化学习中的内容奖励应如何设计？

> 来源：唯品会/大模型算法实习（ToolRL 追问）；本轮追问：在内容审核场景中应该使用什么强化学习算法？（[本轮追问](https://www.nowcoder.com/discuss/926463586325495808)）；本轮追问：在 AI 编程、大模型或前沿技术方面，你做过哪些学习或了解？（[本轮追问](https://www.nowcoder.com/feed/main/detail/26eac83de56c4e6daf6fa79a5addb01a)）

**新手答**：“用另一个大模型判断最终回答好不好。”

**高手答**：

内容奖励衡量的不是“调用格式正确”，而是工具结果是否被正确理解并用于完成任务。应拆成可归因的多个信号：

1. **事实一致性**：回答中的关键事实能否在工具 observation 中找到依据。
2. **任务完成度**：用户要求的约束和字段是否全部满足。
3. **答案相关性**：是否直接回答问题，避免堆砌无关工具输出。
4. **引用与计算正确性**：来源绑定是否正确，基于工具结果的计算是否可复验。
5. **安全与拒答**：工具无结果或权限不足时，不编造内容。

可验证任务优先用规则、单元测试或执行器奖励；开放问答再用校准过的 LLM-as-Judge。总奖励可写成 `R = w_f R_format + w_t R_tool + w_c R_content + w_s R_safety`，并单独监控各分量，防止模型靠冗长回答骗取内容分。

**差距在哪**：新手把内容奖励当一个主观总分，高手会把它拆成可验证、可归因的信号，并处理奖励投机。面试官考的是 reward 能否真正驱动目标行为。

---

## Q：KV Cache Block 的哈希和逻辑到物理映射应该怎么设计？

> 来源：智象未来 AI Infra 一面（2026-08-20）；[pdd ai infra 提前批 一面面经](https://www.nowcoder.com/discuss/930808011218571264)；本轮追问：如果 skill 折叠、移除了 skill，会导致 KV Cache 被破坏吗？（[【社招】腾讯一面面经](https://www.nowcoder.com/feed/main/detail/668c7f4007b44fc7b878f55eb01e6e11)）

**新手答**：“对 Token 前缀做 Hash，命中后复用对应 KV Cache。”

**高手答**：

哈希键不能只有 Token 内容，还应包含模型与权重版本、Tokenizer、位置编码配置、adapter/LoRA、模态输入摘要及影响 KV 的前缀配置。通常按固定 Token Block 递归计算前缀哈希，逻辑块表记录序列的第几个块，物理块由全局分配器管理引用计数、空闲表和设备位置；请求命中最长共享前缀后，只为剩余 Token 分配新块。

写时采用 copy-on-write，避免共享块被后续生成修改。释放、换出和抢占必须更新引用计数与块表；哈希碰撞需要二次校验。模型或 Prompt 配置变化时应使用命名空间版本自然失效，不能跨不兼容请求复用。监控命中率、碎片率、复制量、换入换出和错误共享校验。


Skill 折叠或移除不会直接破坏已分配的 KV 物理块；若折叠后的 Token 前缀完全一致，可继续复用对应块。只要内容、顺序或影响 KV 的配置变化，后续前缀哈希就不同，应从变化处停止命中并生成新块；旧块通过引用计数回收，必要时用 skill 版本命名空间隔离。

**差距在哪**：新手只有哈希表，高手说明了缓存正确性所依赖的版本键、块表、引用计数和写时复制。

---

## Q：GRPO 训练如何优化并提升稳定性？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；本轮追问：GRPO 算法具体有什么问题？（[9.18快手可灵策略梯度岗一面](https://www.nowcoder.com/discuss/933402920173699072)）；[华为 线下技术面试](https://www.nowcoder.com/feed/main/detail/db120ae0156249078ffd635bd66f3772)

**新手答**：“GRPO通过对同一问题采样多个答案并比较相对奖励来更新策略，可通过调整采样数量、学习率和奖励函数提升稳定性。”

**高手答**：

GRPO的核心是对同一提示采样一组回答，用组内奖励的均值和方差构造相对优势，通常不依赖单独的价值模型，再结合策略比率裁剪和KL约束更新策略。优化时应先校准奖励：检查奖励模型偏差、长度偏置、奖励尺度和异常值，必要时做截断或归一化；同时控制组大小、学习率、clip范围、KL系数、熵正则和生成长度，避免策略骤变、模式坍塌或只追逐奖励漏洞。工程上要保证提示与回答的记录可追溯、奖励计算幂等，并过滤无效样本。验证不能只看训练奖励，应分离固定集、人工或规则质量、格式通过率、长度分布、KL、熵和拒答率，并与基线及不同随机种子比较。增大采样组通常降低估计噪声但提高成本；强KL更稳却可能限制学习，最终需按任务质量与训练稳定性折中。

**差距在哪**：浅层回答只会罗列超参数，深入回答还应说明组内相对优势、奖励与长度偏置、KL和裁剪的稳定机制，以及用多指标和多随机种子验证是否真正提升。

---

## Q：推荐系统中的意向筛选与多目标精排如何分工？

> 来源：[10.12京东金融推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/ecc02b93de0643c797cbc516e736fea7)；[阿里健康 Agent 算法工程师实习一面](https://www.nowcoder.com/feed/main/detail/4543b76d09404ce7aa4530f448fb7715)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)；[快手直播推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/6c4d7f109682426cb0372c6de154bf0c)

**新手答**：“意向筛选先从大规模物品中筛出用户可能感兴趣的候选，精排再综合点击、转化等目标决定最终展示顺序。”

**高手答**：

意向筛选解决“从海量内容中留下哪些候选”的效率和召回问题，通常更重视覆盖率、相关性与延迟；多目标精排解决“候选如何排序”，在点击、转化、留存、收益或体验之间做约束下的权衡。两者不能简单理解为前后两个任意打分器：筛选过严会造成不可逆的召回损失，精排权重失衡则可能放大偏置或伤害长期指标。工程上要分别建立标注、特征和评估集，校准不同任务的输出，按用户、场景和流量分群验证，并用线上实验观察延迟、业务指标及安全约束。多任务建模可参考 [TensorFlow 多任务推荐示例](https://www.tensorflow.org/recommenders/examples/multitask)，但离线提升不等于线上收益。

**追问补充**：这里的特征贡献度既可用于打标模型学习意向，也可用于后续排序，但两者目标和训练数据应分开。toC 通常先多路召回，再由精排模型联合点击、转化、留存等目标排序，并校准权重、处理曝光偏差后用线上实验验证。

**追问补充**：DIN中用候选物品作为注意力查询，对用户历史行为按相关性加权聚合，再与候选及用户特征交互。多目标建模可采用共享底层加多任务塔或MMoE，各任务分别预测点击、转化等并组合损失；权重需校准，并按目标分布和线上指标验证。

**追问补充**：请求级选一个结果和逐候选估计多种行为概率不是同一个目标。后者允许按业务目标调整融合权重、处理库存等硬约束并解释排序。直接选优时要另外验证候选集变化、缺失反馈和目标切换后的稳定性。

**差距在哪**：浅层回答只描述“先过滤、后排序”，深入回答还要说明召回损失、多目标校准、分群评估以及离线与线上指标的差异。

---

## Q：Tool-use SFT 训练时，长轨迹采用截断、切分还是掩码？如何避免破坏工具依赖关系？

> 来源：唯品会/NLP算法实习一面

**新手答**：“按最大长度截断。”

**高手答**：

**三种方案对比**：

| 方案 | 做法 | 核心问题 |
|------|------|---------|
| 截断（truncation） | 直接在 max_length 处截断 | 可能在工具调用和工具返回之间截断，导致模型学到“调了工具但看不到结果”的坏模式 |
| 切分（chunking） | 按工具调用边界切分为多个训练样本 | 后续chunk丢失了前面的上下文，模型不知道为什么要做这一步 |
| 掩码（masking） | 保留完整轨迹，但只对关键token计算loss | 对工具选择、参数填充、最终答案计算loss，中间的工具返回结果设为-100不计算loss |

**最佳实践（组合方案）**：

- 按“完整工具调用对”（call + result）为原子单位做切分
- 每个chunk保留摘要前缀（summary of previous steps）作为上下文
- 对工具返回的长文本做掩码（不让模型学习复述工具结果）

**避免破坏依赖关系的具体做法**：

1. 定义“不可分割单元”：`[tool_call, tool_result, model_reasoning]` 三元组不能跨chunk分割
2. 在不可分割单元内部做 padding 到固定长度，而非跨单元截断
3. 如果轨迹太长装不下，优先丢弃中间的重复步骤（如多次相似检索），保留首尾

```mermaid
flowchart LR
    A["长轨迹"] --> B["识别原子单元\ntool_call + result + reasoning"]
    B --> C{"总长度超限？"}
    C -->|"否"| D["整条轨迹训练\n工具返回做掩码"]
    C -->|"是"| E["按原子单元边界切分\n每段加摘要前缀"]
    E --> F["丢弃中间重复步骤\n保留首尾关键步骤"]
```

**差距在哪**：面试官考的是对 SFT 数据工程细节的掌握——如何在有限窗口内保持轨迹完整性是核心挑战。能说出“不可分割单元”的概念和具体做法，说明你做过工具调用模型的训练数据工程。

---

## Q：多工具调用存在依赖关系时，Reward 应如何做信用分配？

> 来源：唯品会/大模型算法实习

**新手答**：“最后成功就给 1 分，失败就给 0 分。”

**高手答**：

只给终局 0/1 奖励会产生严重的稀疏奖励问题：模型不知道是工具选错、参数错、顺序错，还是某一步结果没有正确传递。应把工具链表示为依赖 DAG，并同时设计过程奖励和终局奖励：

```mermaid
flowchart LR
    A[选择正确工具] --> B[参数与依赖满足]
    B --> C[调用顺序合法]
    C --> D[正确消费 observation]
    D --> E[任务完成]
```

- 节点奖励：工具选择、参数合法、调用成功。
- 边奖励：下游参数是否正确引用上游输出，依赖顺序是否满足。
- 终局奖励：完整任务是否完成、最终答案是否正确。
- 效率惩罚：重复调用、无效分支、过多 token 和超时。

为避免“每一步都对但整体失败”仍拿高分，过程奖励只能占较小权重，并设置终局门控：任务未完成时过程分封顶。若有步骤级标注，可训练 PRM；没有标注时可用执行日志和依赖校验器自动产生大部分奖励。

**差距在哪**：新手只有终局奖励，高手能对 DAG 的节点和边做信用分配，同时用终局门控防止局部最优。面试官考的是多步 Tool-use RL 的稀疏奖励与奖励投机问题。

---

## Q：训练实验如何对 YAML 配置做规范化哈希，并保证单变量变化可复现？

> 来源：[大方云图研发实习一面](https://www.nowcoder.com/feed/main/detail/a9a40feb4e1e4d0ca7c3f8c3ba67d487)（2026-08-24）；本轮追问：说一下你记得的其他所有规范内容（[本轮追问](https://www.nowcoder.com/feed/main/detail/595a0cb450cf45e9a47a0d32084b9099)）

**新手答**：“对 YAML 文件做 SHA-256；每次只改一个字段并保存 Git commit。”

**高手答**：

不能直接哈希原始文本：键顺序、注释、空白、`1` 与 `1.0`、环境变量和默认值都可能造成假差异或漏差异。正确流程是先用安全解析器读成 typed object，展开继承与默认值，解析环境变量和路径，按 Schema 规范化类型与单位，递归排序 key，再用稳定序列化生成 canonical bytes 并计算 SHA-256。运行时间、输出目录等非语义字段应明确排除，但排除清单也要版本化。

实验身份不能只有配置哈希，还应绑定代码 commit 与 dirty diff、数据集清单/切分哈希、容器或依赖 lock、基座权重与 Tokenizer 摘要、随机种子和硬件/算子确定性设置。启动器输出一份不可变的 resolved config，训练日志、checkpoint 和指标都记录同一 experiment ID。

“单变量”由机器校验：基准实验与候选实验对规范化对象做结构化 diff，除声明的实验因子外必须零差异；多 seed 重复并报告均值和方差。复跑时从 resolved config 重建环境，并校验所有摘要。即便如此，GPU 非确定性算子仍可能导致细微差异，因此要声明可复现等级：位级一致、指标容差一致，或仅统计结论一致。

**差距在哪**：新手哈希文件字节，高手哈希解析后的实验语义，并把配置、代码、数据、环境和随机性一起纳入可追溯实验身份。

---

## Q：如何训练模型做高精度抽取式摘要？数据、目标、Loss 和评测如何设计？

> 来源：百度大模型实习 Agent 面经（2026-03-11）；本轮追问：你说预测结果不解码，只用高维特征，那怎么监督预测精度？（[本轮追问](https://www.nowcoder.com/feed/main/detail/2981f94b70954a38bd30804a7a3071af)）；本轮追问：怎么理解数据、模型和评测之间的关系？（[本轮追问](https://www.nowcoder.com/feed/main/detail/46556042061840eca6af69727e72909c)）

**新手答**：“把文档中的重要句子标成 1，其他句子标成 0，用二分类 Loss 训练，再用 ROUGE 评测。”

**高手答**：

先固定任务口径：抽取式摘要是选择原文句子，还是抽取连续证据 span；输出预算按句数、字数或压缩率控制；“高精度”是要求选出的内容尽量都关键，允许低置信度时少选或拒答。三种口径对应不同标签和解码方式，不能拿生成式摘要直接当逐句真值。

数据要来自目标领域并按文档长度、结构、主题、噪声和压缩率分层。标注员先写摘要要覆盖的事实单元，再勾选最小支持句/span；多人标注并保留分歧，区分核心、可选和冗余证据。训练集加入标题党句、位置偏置、同义重复、局部相关但结论错误的困难负例；长文档按完整文档切分 train/dev/test，防止同一文档的相邻 chunk 泄漏。机器生成标签只能做弱监督，必须用人工金标集校准。

模型可用层级 Encoder：先编码 Token 和句子，再做跨句上下文建模，输出句子分数；连续 span 则用 start/end pointer 或 token tagging。Loss 不只是一项 BCE：

| 目标 | 可选 Loss / 约束 | 解决的问题 |
|------|-----------------|------------|
| 句子相关性 | 加权 BCE 或 focal loss | 正负样本严重不平衡 |
| 排序质量 | pairwise / listwise ranking loss | 核心句应排在次要句前 |
| span 边界 | start/end cross-entropy 或 CRF loss | 抽取边界不精确 |
| 覆盖与去冗余 | coverage reward + redundancy penalty | 重复选相似句、漏掉关键事实 |

若目标优先高精度，应在验证集上校准概率阈值，并允许 `abstain`；再在满足长度预算的候选中做去冗余选择，而不是固定 Top-K。类别权重、负采样和阈值要联合调，避免模型靠“什么都不选”获得虚假的高精度。

评测至少分四层：句/span 的 Precision、Recall、F1 和边界 Exact Match；固定预算下的 Precision@K、Recall@K 与 PR-AUC；摘要层的 ROUGE、事实单元覆盖率和重复率；人工评审关键信息、可读性、上下文完整性及是否因断章取义改变含义。结果按领域、长度、压缩率和首尾位置切片，并在真实 Agent 下游任务中 A/B 测试答案正确率、证据命中率和成本。抽取自原文不等于事实可靠，选错上下文同样会误导下游。

**差距在哪**：新手把任务简化成句子二分类，高手先明确句级/span 级目标，再把标注一致性、不平衡、排序、覆盖、阈值校准和下游效果串成闭环。面试官考的是能否真正把“高精度”变成可训练、可验收的指标。

---

## Q：LSTM 的核心设计原理是什么？

> 来源：[本轮面经（文章 40）](https://www.nowcoder.com/feed/main/detail/ac25d49b0692473c8f65654adda82b9b)；本轮追问：简单讲讲LSTM和具体的效果。（[云鼎科技 nlp/机器学习面经](https://www.nowcoder.com/feed/main/detail/2dc11570227c4a90b70b996469b0b6c1)）

**新手答**：“有遗忘门、输入门和输出门，可以记住长期信息。”

**高手答**：LSTM 维护细胞状态 `c_t` 与隐状态 `h_t`，用遗忘门决定保留多少旧状态，用输入门控制候选信息写入，用输出门决定暴露多少状态。细胞状态的加法路径改善长序列梯度传播，但仍可能受序列长度、门饱和和计算串行限制。工程上要处理 padding/mask、初始状态、截断反向传播和隐藏状态泄漏；与 Transformer 比较时应结合序列长度、并行度、数据量和延迟，而不是笼统说谁更强。


具体效果上，LSTM通常能比普通RNN更稳定地学习较长依赖，缓解梯度消失，但不保证所有任务指标都提升；应通过固定数据集对比准确率、收敛速度、推理延迟和显存占用，并结合序列长度分析收益边界。

**差距在哪**：新手会背三个门，高手能解释状态更新、梯度路径和部署约束。

---

## Q：使用大模型生成标签时，会遇到哪些问题？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)；[10.12字节推荐算法实习](https://www.nowcoder.com/feed/main/detail/b1c21204dc174dab82206bb3a2f94902)；[阿里健康 Agent 算法工程师实习一面](https://www.nowcoder.com/feed/main/detail/4543b76d09404ce7aa4530f448fb7715)

**新手答**：“可能有幻觉，所以人工抽查。”

**高手答**：风险包括标签定义歧义、格式错误、类别偏置、跨样本不一致、模型自信但错误，以及隐私和数据泄漏。先把标签 schema、示例、拒答条件和版本固化，使用结构化输出校验；对高风险类别采用金标、双人复核和仲裁，对低风险区保留随机抽检。按模型版本、Prompt、数据切片记录一致率、混淆矩阵、校准和人工修正率，失败样本回流主动学习。LLM 标签是候选标注，不能未经抽检直接当 ground truth。

**追问补充**：实时链路侧重即时响应，异步链路则适合批量处理历史行为、长上下文和低时效任务，能重试、人工复核并沉淀画像。回答时应如实划分自己负责的数据清洗、工作流编排、提示词或评测环节，并说明选闭源 API 还是开源模型 SFT 是基于隐私、成本、时延和可控性的权衡。

**追问补充**：负向标签需识别否定词及其作用范围，并规范化为约束或偏好强度；下游可用于过滤、降权和解释，不能把“不要”当正向兴趣。多轮标签按来源、时间和置信度合并，冲突消解并限量保留。判别式模型通常更稳定、可校准，生成式模型更灵活但易漂移；应按业务设定精确率、召回率和人工复核阈值，商品可按标签定义支持单标签或多标签。

**差距在哪**：新手只想到“抽查”，高手覆盖规范、校验、偏差监控、人工闭环和可追溯性。

---

## Q：业界通常如何处理长视频理解？

> 来源：[本轮面经（文章 159）](https://www.nowcoder.com/feed/main/detail/bfd43b5c66784add8fbf5893c164697a)；本轮追问：如果让你做“视频内容理解”，和多图理解有什么不同？（[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)）

**新手答**：“抽帧后把所有帧输入多模态大模型。”

**高手答**：长视频通常分层处理：先按镜头/时间或音频事件切段，提取低成本视觉、ASR、OCR 和元数据；再对片段做摘要、检索或关键帧选择，最后只把相关片段送入跨模态模型。需要维护时间戳、模态质量、片段边界和摘要来源，避免摘要丢失关键证据。按视频长度、事件密度和查询类型动态分配 token 预算，评估检索召回、时间定位、答案准确率、延迟和成本；全量抽帧可能受上下文上限与冗余拖累。


与多图理解相比，视频还要建模时间顺序、运动变化、镜头边界和音频事件，不能只聚合独立图片；采样需兼顾关键帧与连续片段，并保留时间戳，最后用事件召回率、时间定位误差和跨模态一致性验证。

**差距在哪**：新手只想到抽帧，高手能拆分切片、摘要、检索和证据回溯链路。

---

## Q：OCR 系统的主要技术难点有哪些？如何分别解决？

> 来源：[9.14日美团多模态生成大模型二面](https://www.nowcoder.com/discuss/930520072370606080)；[9.18号合合信息多模态大模型算法研究员-一面](https://www.nowcoder.com/discuss/933406132259868672)；[海康威视 9.12 Agent开发 线下一面](https://www.nowcoder.com/feed/main/detail/d9ffae547f2049eca64e49e0085701bf)

**新手答**：“OCR 难点主要在于文字检测识别、复杂版面理解、低资源语言数据不足以及端侧算力和延迟限制，需要结合更好的数据、模型和部署优化来解决。”

**高手答**：

OCR不只是“识字”：低资源语言缺少标注和词表，复杂版面涉及阅读顺序、表格、公式与图文关系，图表问答还需要结构化解析和视觉推理；端侧则受模型大小、内存、功耗与延迟约束。可分别采用合成数据、迁移学习和主动学习补数据，检测—识别—版面分析联合建模，并把表格转为可校验的结构表示；部署侧使用量化、剪枝、蒸馏和硬件加速。评估不能只看字符准确率，还应按语言、版式、字段、端到端问答和设备延迟分层测试，关注漏检、顺序错误、幻觉结构及隐私数据风险。轻量化通常会牺牲复杂场景精度，需按业务阈值选型。

**追问补充**：工程上应区分检测—识别流水线与端到端图像转文字模型。[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)提供识别与文档解析路线；[TrOCR](https://arxiv.org/abs/2109.10282)采用图像编码器和自回归文本解码器。流水线方便分别定位检测、裁剪和识别错误，端到端方法减少手工接口但需重视生成错误。CTC 训练使用序列标签而不要求逐帧字符对齐；自回归识别通常以文本序列监督训练，按字符错误率、漏检和延迟实测取舍。

**追问补充**：印刷体通常按字体、字号和版式变化训练检测识别模型，重点处理噪声、倾斜和复杂背景；手写体需针对连笔、字形差异、行间粘连与书写风格，使用更多真实或合成手写数据、增强和语言模型纠错，并分别按字符、词和整行准确率验证。

**差距在哪**：浅层回答只列举识别和部署难点，深入回答还应说明数据、版面结构、图表推理、端侧约束及分层评估之间的取舍。

---

## Q：Semantic ID 在内容表示与推荐系统中的作用是什么？

> 来源：[字节算法（Agent）凉经](https://www.nowcoder.com/feed/main/detail/6d80836574e647d39eb9842dc4131ace)；[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)；[百度推荐算法日常实习面试](https://www.nowcoder.com/discuss/953259010898079744)

**新手答**：“Semantic ID 是把内容转换成离散、具有语义信息的编号，便于模型统一表示、检索和推荐。”

**高手答**：

Semantic ID（SID）通常把文本、画面、音频或多模态内容经过编码器与量化器，映射为一组离散代码，作为推荐模型或生成模型的输入、输出或检索键。它比原始高维向量更适合序列建模，也可能帮助相似内容共享表示、缓解部分冷启动。工程上要关注码本覆盖、碰撞、热门内容偏置、内容更新导致的ID漂移，以及SID是否被误当成稳定业务主键；业务主键、版本和原始特征仍需保留。验证应做离线召回率、排序指标、覆盖率、长尾与冷启动分桶，并通过消融实验和线上灰度观察延迟、点击质量及分布漂移。离散化带来压缩和可生成性，但会损失细粒度信息，码本维护也增加训练与发布复杂度。

**追问补充**：[生成式检索论文](https://arxiv.org/abs/2305.05065)用语义编码表示物品。实践中可分别统计发生冲突的编码占比和落入冲突组的物品占比。若多个物品共享前三段编码，可在组内分配唯一尾码；尾码只用于区分身份，不能把尾码差异解释成语义距离。

**差距在哪**：浅层回答只说明“把内容编号”，深层回答还要讲离散化机制、碰撞与漂移边界，以及离线消融和线上灰度如何验证收益。

---

## Q：大模型温度参数的作用是什么？实际使用时如何选择？

> 来源：[乐言科技一面](https://www.nowcoder.com/feed/main/detail/70faa87a0e1046a68c864a2a7c4c6789)；[上海代码一行科技公司 - 9月10日- 一面-秋招](https://www.nowcoder.com/discuss/929791548588294144)；[佰聆数据 助理AI应用开发工程师](https://www.nowcoder.com/feed/main/detail/3e95d47e9d4d40e09b1e5f2e8daf06c9)

**新手答**：“temperature 控制生成结果的随机性，值越高通常越多样，值越低通常越稳定。”

**高手答**：

Temperature 是解码阶段的采样参数：对模型输出的 logits 按温度缩放后再计算概率，温度低会放大高概率 token，结果更确定；温度高会拉平分布，增加多样性，也增加跑题、格式错误和幻觉风险。它不等于训练强度，也不能单独提升模型能力。工程上应结合任务选择：代码、结构化输出和事实问答偏低，并配合约束解码、校验和重试；创意生成可适当提高，但要用人工偏好、重复率、格式通过率和任务成功率评估，而不是凭感觉。部分产品隐藏该参数，可能是因为后训练已把输出稳定性、推理策略和采样策略封装起来，并不代表 temperature 在所有模型中失效；具体变化通常涉及后训练与服务侧解码策略，而非某个统一训练阶段。

**差距在哪**：浅层只会说“温度越高越随机”，深入回答还要说明 logits 变换、解码边界、任务选择、评估指标，以及模型将采样策略封装后的工程原因。

---

## Q：传统推荐系统的完整链路是什么？

> 来源：[敦煌网推荐算法](https://www.nowcoder.com/feed/main/detail/915613d6a3274e87b815a85ca8002a45)；[快手直播推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/6c4d7f109682426cb0372c6de154bf0c)；[百度推荐算法日常实习面试](https://www.nowcoder.com/discuss/953259010898079744)

**新手答**：“传统推荐通常经过用户画像、召回、排序和重排，最后把结果展示给用户并根据反馈更新模型。”

**高手答**：

传统推荐链路通常是数据采集与清洗、特征和用户画像、候选召回、粗排、精排、重排、策略过滤与曝光，再把点击、停留、转化和负反馈回流训练。召回强调覆盖率和低延迟，可用协同过滤、内容匹配、热门或规则多路合并；排序利用特征模型估计点击或转化，重排处理多样性、去重、库存、业务约束和探索。工程上要关注特征时效、训练服务一致性、冷启动、反馈偏差、延迟预算和降级兜底。验证不能只看离线 AUC，还需分层离线评估、线上 A/B 测试，观察 CTR、转化、留存、覆盖和长期生态；相关性、收益、公平性与探索成本需要权衡。

**追问补充**：不能从“生成式少了一个检索阶段”推出训练更便宜。对齐候选库、刷新频率和最终质量后，比较物品编码、训练、索引更新、约束解码和重排的总开销；还要测新物品从上线到可被推荐的延迟。

**差距在哪**：浅层只罗列画像、召回、排序，深入回答还要说明数据回流、各阶段目标、冷启动与约束，以及离线指标和线上实验的验证边界。

---

## Q：训练大模型时最困难的环节是什么？如何识别数据、优化和工程瓶颈？

> 来源：[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)；[阿里千问C端一面凉经-7.2](https://www.nowcoder.com/discuss/932006434923958272)；[未注明公司 AI 应用开发实习面试](https://www.nowcoder.com/feed/main/detail/637283f5b2ef4767b8458b10b930e568)

**新手答**：“训练大模型最难的是高质量数据、稳定优化和大规模分布式工程同时满足，需要用损失曲线、评测集和资源监控定位问题。”

**高手答**：

最大的困难通常不是把模型跑起来，而是让数据、优化目标与分布式工程同时可靠。数据侧要检查来源质量、重复污染、隐私风险、语言和任务分布，并用去重、过滤、分层抽样及固定评测集验证；训练侧观察损失、梯度、学习率、吞吐和显存，区分欠拟合、过拟合、数据异常与优化不稳定。工程侧重点排查通信、IO、checkpoint、故障恢复和资源利用率。改动应采用小规模消融实验，一次只改变关键变量，比较训练曲线、离线能力和安全评测。更大模型或更多数据未必更好，成本、时延、可复现性和数据合规都是约束。

**追问补充**：结果异常时先固定数据、代码和评测集复现，并按任务、长度、来源等切片定位；再检查标签噪声、数据污染、分布偏移及训练目标是否匹配。除调参外，可清洗或重采样数据、修正目标与损失、调整训练样本构造或回滚检查点，并用消融实验验证改动。

**差距在哪**：浅层回答只会罗列数据和算力问题，深入回答应能建立数据—优化—系统的诊断链路，并说明实验验证、成本与合规权衡。

---

## Q：监督学习、无监督学习与强化学习分别以什么作为训练信号？

> 来源：[CVTE 一面](https://www.nowcoder.com/discuss/932319671578030080)；[联宝科技秋招AI应用开发AI面面经](https://www.nowcoder.com/feed/main/detail/15a413ed04ef43e0a3061a82bd5ff6bb)；[百度大模型算法二面](https://www.nowcoder.com/discuss/952267085965533184)

**新手答**：“有监督学习依赖带标签数据，无监督学习从无标签数据中发现结构，强化学习则通过环境反馈的奖励或惩罚来学习。”

**高手答**：

三者的核心差异在训练信号来源：有监督学习使用输入与目标标签计算损失，信号明确但依赖标注质量，需防止标签泄漏和分布偏移；无监督学习没有人工目标，通常依据重构、对比、聚类或密度等自定义目标，从数据内部结构产生信号，评估更困难；强化学习以环境状态、动作和奖励序列为信号，优化长期回报，存在延迟奖励、探索风险和样本效率问题。工程上应分别验证离线指标、泛化能力和在线安全性，不能把无监督相关性或短期奖励直接等同于业务目标。

**追问补充**：情感分析通常已有明确类别和业务标签，监督学习可直接学习评论文本到正面、负面等目标的映射，并用准确率、召回率等指标验证。无监督聚类得到的簇未必对应情感类别，还需人工解释和命名，难以直接满足分类目标。

**差距在哪**：浅层回答只会背诵“标签、无标签、奖励”，深入回答还应说明损失或回报机制、数据与探索约束，以及如何评估泛化和长期效果。

---

## Q：大模型从用户输入到生成回答经历哪些推理步骤？

> 来源：[小天才ai应用开发一面10.21](https://www.nowcoder.com/discuss/942444785531473920)；[未注明公司 Agent 面试问题整理](https://www.nowcoder.com/feed/main/detail/feeede5d38f341f791c665bb7585adf7)；[1114 中信银行一面（金融科技岗-人工智能）](https://www.nowcoder.com/feed/main/detail/a14fc690213b4628b05d054765d032f3)

**新手答**：“用户输入问题后，模型会理解文字、结合上下文预测下一个词，逐步生成答案并返回给用户。”

**高手答**：

宿主先按模型契约组装系统约束、用户消息、历史及必要证据，检查预算与权限，再用适用的聊天模板和 tokenizer 转为 Token 序列；超预算应按明确策略压缩、裁剪或拒绝，不能默认静默丢掉关键信息。自回归模型先处理输入得到下一个 Token 的分布，再按解码策略逐步生成，直至停止条件；可用 KV Cache 复用历史中间结果，最后解码并返回文本或流式片段。流程可参考 [Transformers 文本生成文档](https://huggingface.co/docs/transformers/llm_tutorial)。工程上分别观测首 Token、后续生成延迟和有效上下文，检查输出事实与任务验收；流畅输出与高概率 Token 都不是事实正确的证明。

**追问补充**：Agent 与 LLM 通常通过消息协议或 API 交互：Agent 编排器把系统提示、用户消息、历史和工具定义序列化后发给模型；模型只生成文本或结构化的工具调用，不直接执行工具。编排器校验调用参数、执行工具，再把结果作为新消息回传，循环至最终答案或预算耗尽。LLM 内部仍是 token 化、Transformer 前向计算和按解码策略逐 token 生成。

**追问补充**：资源层面还需说明：网关与编排服务消耗 CPU、内存和网络；推理服务占用 GPU 显存与计算资源，KV Cache 随并发和上下文增长；请求还经过队列、批处理与流式连接。应分别监控排队、首 Token、生成吞吐、显存和带宽，定位瓶颈。

**差距在哪**：浅层回答只描述“预测下一个词”，深层回答还应覆盖 token 化、上下文构造、解码策略、停止条件、风险控制与可重复评估。

---

## Q：用户行为序列如何构建、截断或补齐，并处理不同长度的输入？

> 来源：[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)；[快手直播推荐算法实习一面](https://www.nowcoder.com/feed/main/detail/6c4d7f109682426cb0372c6de154bf0c)

**新手答**：“按时间组织用户行为，限制最大长度，短序列补齐并用mask避免填充值参与学习。”

**高手答**：

先定义行为事件、去重规则、时间戳与训练预测时点，再按当时可见历史构建序列；点击、购买、停留等事件应保留类型与时间信息，不能把预测目标之后的交互泄漏进输入。最大长度要按历史分布、时效价值、模型预算和任务指标选择，不能脱离数据固定说越长越好。[SASRec作者实现](https://github.com/kang205/SASRec/blob/master/sampler.py)展示保留最近交互、右对齐并补零的具体例子，不代表所有推荐模型都必须同样处理。

短序列需padding mask，因果预测还要防止看到未来；[对应注意力实现](https://github.com/kang205/SASRec/blob/master/modules.py)分别处理padding与因果遮挡。长序列可截取近期窗口、按会话切分或保留关键行为，但取舍应做消融。验证按冷启动、短/长历史、活跃度和时间跨度分桶，同时观察召回、排序、延迟和内存；训练与服务的排序、截断方向、ID版本与mask必须一致，否则离线效果可能无法复现。

**追问补充**：生成式模型通常以用户历史序列、候选物品及上下文作为输入，输出下一个物品、排序列表或文本化推荐结果。训练样本按时间切分，用历史预测未来行为，正样本取真实后续交互，负样本随机或按曝光候选采样；训练与推理必须保持同样的序列截断、padding和候选构造规则。

**追问补充**：个人序列按用户和事件时间组织，群体序列可概括同一时段同类用户的兴趣变化。统一建模时明确标记来源和时间，只允许使用预测时刻之前的统计，避免群体特征提前泄露未来点击。

**差距在哪**：输入契约、时间泄漏、截断与mask比报一个长度更重要，还要验证长短历史和冷启动的不同影响。

---

## Q：Agentic CFT 与 SFT、RL 的目标有何不同？为什么训练时要 Mask Observation Token？

> 来源：[Shopee Agent 开发一面](https://www.nowcoder.com/feed/main/detail/79fe3fc8f8cb4c4d9beca478f4279e3a)（2026-08-24）；[腾讯一面微调 Mask 追问](https://www.nowcoder.com/discuss/924026569318727680)

**新手答**：“CFT 让模型持续学习 Agent 数据，SFT 学示范，RL 用奖励优化；Observation 不是模型生成的，所以不算 loss。”

**高手答**：

这里先确认 CFT 的口径：若指 Agentic Continual Fine-Tuning，它关注的是模型在持续到来的新工具、新任务和新环境上增量吸收能力，同时控制灾难性遗忘；SFT 主要最大化固定专家示范中目标动作的似然；RL 则让策略在可交互环境中探索，直接优化任务成功、成本与安全等序列级回报。CFT 是数据和生命周期范式，不等于一种独立 loss，实践中可以使用 SFT、偏好优化或 replay/正则化组合实现。

Agent 轨迹通常交错出现 `assistant action -> environment observation -> assistant action`。Observation 是环境给定的条件，不是策略要预测的动作，因此应保留在 attention 上下文中，但将其 label 设为 ignore，只对 Assistant 的推理、工具调用和最终回答计算 loss。否则模型会花容量背诵工具返回，甚至学会“伪造环境结果”；较长 Observation 还会主导 token 平均 loss，稀释真正动作 token 的梯度。

“是否 Mask User、System、Tool”不能脱离数据契约回答。prompt-completion 目标通常只对 completion 计 loss；assistant-only 的多轮 SFT 通常只监督 Assistant span；全序列语言建模则可能对所有 token 计算 next-token loss。即使消息角色叫 Tool，也要区分 Assistant 生成的工具名/参数与环境回传的 Tool Result：前者是策略动作，通常需要监督；后者是条件信息，通常只参与 attention。User/System 是否 Mask 同样取决于要训练的是回复策略还是全序列建模，不能把“外部信息”当作无条件忽略规则。

但不能机械地按文本标签 Mask：需要可靠的 role/span 边界，工具调用参数若由模型生成必须计入 loss，工具返回和系统注入才 Mask；多模态环境 token、错误反馈也要按生产协议确定归属。训练后分别评测动作选择、参数正确率、Observation 利用率和最终任务成功率，避免模型虽然不预测 Observation，却也不读取它。

**差距在哪**：新手只记住“Observation 不算 loss”，高手能区分条件 token 与策略动作，说明错误 Mask 的训练后果，并指出 CFT 是持续适配目标而不是另一种神秘损失函数。

---

## Q：TTS 音频如何被离散化为 Token，语义与音色信息如何取舍？

> 来源：[MiniMax 大模型算法岗一面](https://www.nowcoder.com/discuss/926272883872075776)；[昆仑万维 多模态算法面试](https://www.nowcoder.com/feed/main/detail/2b41f626926d4284bf98a5973eabc1ca)

**新手答**：“把波形切帧后做向量量化，每个码本索引就是一个 Token。”

**高手答**：典型神经音频 Codec 先把波形编码为低帧率连续表示，再用单级 VQ 或 Residual Vector Quantization 映射为离散码本索引，Decoder 从索引重建波形。码率约由“每秒帧数 × 每帧码本数 × 每个索引位数”决定；码本更多、帧率更高通常提高重建质量，但会拉长序列并增加语言模型成本。[EnCodec 官方实现](https://github.com/facebookresearch/encodec)展示了这种编码器、RVQ 和解码器路线。

通用 Codec Token 优先保真，可能把说话人、背景和语义混在一起；面向 Speech LLM 时还希望上层 Token 更偏语义、下层 Token 补音色和声学细节。[SpeechTokenizer 论文](https://arxiv.org/abs/2308.16692)采用分层 RVQ 并用语义蒸馏约束第一层，但这是一种具体实现，不代表所有 TTS Tokenizer 都按同样层次解耦。训练时还要防止码本塌缩，监控 codebook perplexity、利用率和死码。

端到端验收同时看重建质量/可懂度、说话人相似度、韵律、码率、Token 序列长度和生成延迟。只优化波形重建可能得到“声音像但语义建模难”的 Token；只优化语义又可能丢失音色，因此要按 TTS、理解或通用语音交互的目标选择表示。

**差距在哪**：新手只知道 VQ，高手能解释码率、层级语义、码本塌缩和下游生成成本之间的权衡。

---

## Q：如何处理训练数据中的类别不平衡？

> 来源：[本轮面经（文章 27）](https://www.nowcoder.com/feed/main/detail/46556042061840eca6af69727e72909c)；[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)

**新手答**：“过采样少数类，或者给少数类更高权重。”

**高手答**：先确认不平衡发生在标签、时间切片还是线上流量，并以业务代价选择指标。可组合分层采样、类别权重、focal loss、阈值移动和难例挖掘；验证集必须保持真实分布，不能把过采样后的分布当线上效果。过采样可能放大重复噪声，权重过大也会损害概率校准，因此要同时看分标签 precision/recall、PR-AUC、校准和关键少数类的成本。时间相关任务还要按时间切分，避免同一实体泄漏。

**差距在哪**：新手只会报一种技巧，高手先定义分布和代价，再选择采样、损失与阈值并验证副作用。

---

## Q：交叉熵损失的数学形式和含义是什么？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)；[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)

**新手答**：“真实标签和预测概率越接近，交叉熵越小。”

**高手答**：多分类单样本交叉熵为 `L=-Σ_i y_i log q_i`，其中 `y` 是目标分布、`q` 是模型预测分布；one-hot 时等于 `-log q_y`。它衡量目标分布对预测分布的对数损失，错得越自信惩罚越大。实现时要使用 logits 版 `log_softmax`/`cross_entropy` 避免数值下溢，并明确 label smoothing、类别权重、ignore index 和 reduction 对梯度与指标的影响。

**追问补充**：预训练时通常按自回归方式，对每个有效位置计算真实的下一个 token（目标分布）与模型在词表上的预测概率分布之间的交叉熵；最小化它等价于最大化真实文本的似然，并可通过 ignore index 排除 padding 等位置。

**差距在哪**：新手只讲“接近”，高手能写出公式、解释惩罚形状并指出实现细节。

---

## Q：若真实标签分布为 P、预测分布为 Q，KL 散度如何表示？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)；[字节跳动 Data 广告部门一面](https://www.nowcoder.com/discuss/944237470399332352)

**新手答**：“KL 是 P 和 Q 的差异，写成 `Σ P log(P/Q)`。”

**高手答**：`D_KL(P‖Q)=Σ_x P(x) log[P(x)/Q(x)]`，连续变量对应积分。它是用 Q 近似 P 时的额外编码代价，非负但不对称，且当 P>0、Q=0 时发散。交叉熵满足 `H(P,Q)=H(P)+D_KL(P‖Q)`；蒸馏或策略约束中必须说明方向，因为 `D_KL(P‖Q)` 更关注覆盖 P 的质量，反向 KL 的偏好不同。实际训练还要处理零概率、温度和 mask，不能只报一个无方向的“KL”。

**追问补充**：先区分理论KL方向、采样分布与代码里的估计器。[DeepSeekMath的GRPO目标](https://arxiv.org/abs/2402.03300)包含当前策略相对参考策略的约束，但实际按轨迹采样并计算近似项，不能只凭函数参数顺序判断方向。调换两分布会改变期望与惩罚重点，需同时核对公式、采样和梯度路径。

**差距在哪**：新手记住公式，高手能解释方向、性质和训练中的数值边界。

---

## Q：为什么在排序链路中同时使用 LightGBM 和 LambdaRank？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)；[百度推荐算法日常实习面试](https://www.nowcoder.com/discuss/953259010898079744)

**新手答**：“LightGBM 是模型，LambdaRank 是排序算法，组合起来效果好。”

**高手答**：LightGBM 是梯度提升树框架，LambdaRank 是按交换对排序指标收益构造梯度的目标思想，二者可以组合成树模型排序器。Lambda 梯度把 NDCG 等位置权重纳入训练，适合有 query 分组和相对偏好的排序数据；训练前要保证 group 边界、曝光偏差、缺失反馈和负样本策略正确。选型时比较 pointwise/pairwise/listwise 目标的离线排序指标、线上延迟与稳定性，避免把框架名称误当成两个独立模型叠加。

**差距在哪**：新手只会背名词，高手能说明目标函数、分组数据和曝光偏差。

---

## Q：GRPO 训练数据如何构建与筛选？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；[海尔 Agent 系统工程师 一面](https://www.nowcoder.com/discuss/949356321336205312)

**新手答**：“GRPO通常为每个提示采样多条回答，用奖励函数比较同组结果，再筛选高质量、可验证且覆盖不同难度的数据。”

**高手答**：

GRPO 数据的核心单位是“提示、同组多条采样轨迹、可计算奖励及必要的参考信息”。先按任务目标构造或收集提示，覆盖难度、领域和边界案例；再为每个提示采样多条回答，用规则、单元测试、模型裁判或人工标注计算奖励，并检查格式、重复、空答案和异常长度。筛选时要防止奖励投机、提示泄漏、训练集与评测集污染，以及隐私和不安全内容；对高分样本不能盲信，应抽样人工复核并保留难例。按来源、难度和任务类型分层切分验证集，固定采样与评测配置，比较奖励分布、通过率、泛化和失败类型。组大小、奖励噪声与数据规模存在权衡：组越大比较信息更多但成本更高，规则越严格可验证性越强却可能牺牲开放任务覆盖。

**差距在哪**：浅层回答只说“同题多采样并按奖励筛选”，深层回答还应覆盖奖励设计、质量与安全过滤、数据污染、分层评测及成本和偏差权衡。

---

## Q：图文对比学习如何训练？InfoNCE 损失与温度系数如何设计和调节？

> 来源：[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)；[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)

**新手答**：“把图像和文本编码到同一向量空间，让匹配图文相似度高、不匹配样本相似度低，温度系数控制分布的尖锐程度。”

**高手答**：

图文对比学习通常用两个编码器得到归一化向量，计算批内相似度矩阵，并对图到文、文到图分别做交叉熵；以图到文为例，损失是−log exp(s(i,i)/τ)除以批内所有文本 exp(s(i,j)/τ)之和，再与反向损失求平均。τ越小，logit差异被放大、梯度更集中，区分性可能增强但易受噪声、假负样本和小批次影响；τ越大则更平滑但可能欠分离。可设为可学习参数并限制范围，或用验证集搜索，结合批大小、难负样本和数据质量调节。验证应看检索Recall、分组/长尾表现、温度敏感性及训练稳定性，而非只看训练损失。

**差距在哪**：浅层回答只说明“映射到同一空间”，深入回答必须写清双向InfoNCE、温度对梯度和假负样本的影响，以及批次、数据和检索指标的联动。

---

## Q：深度学习中的正向传播、反向传播与参数更新是如何工作的？

> 来源：[华为 一面 车BU 多模态大模型 AI算法工程师](https://www.nowcoder.com/feed/main/detail/3f64d287fcab43979808e9441d130ef0)；[华为 线下技术面试](https://www.nowcoder.com/feed/main/detail/db120ae0156249078ffd635bd66f3772)

**新手答**：“正向传播计算预测结果，反向传播根据损失函数计算各参数的梯度，再用优化器按梯度更新参数。”

**高手答**：

正向传播把输入依次经过网络层，得到预测值；将预测值与标签代入损失函数，反向传播利用链式法则从输出层向前计算每个参数的梯度。参数更新通常由 SGD、Adam 等优化器完成，例如按学习率沿负梯度方向调整，并在多个样本组成的 mini-batch 上迭代。工程上要区分训练与推理模式，处理学习率、归一化、梯度累积、混合精度和显存限制；还要防止梯度爆炸或消失。可用数值梯度检查小模型，并通过训练损失、验证指标和过拟合对比验证实现是否正确。

**差距在哪**：浅层回答只描述“前向算结果、反向算梯度、优化器更新”，深入考点在链式法则、mini-batch、训练工程约束及数值与验证方法。

---

## Q：VLA 和 ViT 的原理分别是什么？二者在视觉语言动作模型中的关系是什么？

> 来源：[华为 一面 车BU 多模态大模型 AI算法工程师](https://www.nowcoder.com/feed/main/detail/3f64d287fcab43979808e9441d130ef0)；[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“ViT把图像切成小块并用 Transformer 建模，VLA则把视觉和语言信息结合起来，进一步预测机器人动作。”

**高手答**：

ViT（Vision Transformer）把图像切成固定大小的 patch，将每个 patch 映射为 token，并加入位置编码，通过自注意力与前馈网络建模全局视觉关系，输出分类或视觉表征。VLA（Vision-Language-Action）是面向交互或机器人控制的模型范式：输入视觉观测和语言指令，经过视觉编码、跨模态融合与动作解码，输出离散或连续动作，形成“感知—理解—控制”链路。ViT常作为VLA的视觉编码器，但不是VLA本身；VLA还要处理语言对齐、时序状态、动作空间、控制频率和安全约束。验证不能只看离线损失，还应评估任务成功率、泛化、延迟、仿真与真实环境差异。

**差距在哪**：浅层回答只区分“ViT看图、VLA做动作”，深入考点在patch与注意力机制、视觉语言对齐、时序动作解码以及真实控制的安全和评估闭环。

---

## Q：一条完整的 Agent trajectory 数据结构应包含哪些字段？

> 来源：[字节算法（Agent）凉经](https://www.nowcoder.com/feed/main/detail/6d80836574e647d39eb9842dc4131ace)；[千问 Agent 社招一面](https://www.nowcoder.com/feed/main/detail/25f0445d66b947bf9f979c6acdbf9fef)

**新手答**：“一条完整的 Agent trajectory 应记录任务输入、每一步观察、模型决策、工具调用及结果、最终输出和奖励或评价。”

**高手答**：

完整 trajectory 不只是消息列表，还应包含任务与会话ID、时间戳、环境或用户上下文、初始目标和约束；逐步记录 observation、模型输入、提示版本、思考过程的可审计摘要、action、工具参数、返回值、状态变化、重试和异常。结尾记录最终答案、终止原因、人工或自动评价、奖励，以及延迟、token、费用等成本信息。还要标注模型、工具、数据和策略版本，便于复现、回放和归因；敏感字段应脱敏、分级访问并设置保留周期。生产采集需保证事件顺序、唯一事件ID和幂等写入，处理流式中断与工具结果缺失。验证可用回放一致性、字段完整率、轨迹有效性和离线评估检查；保留越多越利于诊断，但会增加隐私、存储和泄露风险。

**差距在哪**：浅层回答只列出输入、动作和结果，深层回答还要覆盖版本、状态、异常、成本、评价、可回放性、幂等采集及隐私边界。

---

## Q：SFT 训练阶段不使用测试集时，如何评估训练效果？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)；[科大讯飞后训练强化学习一面](https://www.nowcoder.com/discuss/952962325076635648)

**新手答**：“不使用测试集时，可以从训练集划分验证集，用验证集 loss、准确率等指标观察泛化效果，并在训练结束后再用测试集做最终评估。”

**高手答**：

SFT 阶段可以从训练数据中按样本或按任务来源划分独立验证集，测试集全程封存，只在最终模型和候选 checkpoint 确定后评估。训练过程中同时观察训练/验证 loss、困惑度、长度分布、重复率和异常输出，并用覆盖真实场景的任务评测集检查指令遵循、事实性、安全边界和格式正确率。验证集应去重、避免同源样本泄漏，时间序列或用户数据还要按主体隔离；否则指标会虚高。选择 checkpoint 不能只看单一 loss，可设定多指标门槛、固定提示和解码参数，保留人工抽检与失败案例回归。若反复根据验证集调参，它也会逐渐成为“间接训练集”，因此应保留另一份未触碰的最终评测集，必要时做多轮交叉验证或按数据来源分层验证。

**差距在哪**：浅层回答只会提到划分验证集，深层考点是防泄漏、指标组合、checkpoint 选择、人工评测以及验证集被反复使用后的偏差。

---

## Q：Prompt Engineering 与模型微调如何结合以提升模型能力？

> 来源：[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)；[虾皮agent开发一面](https://www.nowcoder.com/feed/main/detail/4d4b1c6d952942cea43417678fe5ea53)

**新手答**：“先用Prompt规范任务和输出格式，再用微调让模型稳定学会领域知识或特定行为。”

**高手答**：

Prompt和微调应按职责分工结合：Prompt负责即时注入任务目标、上下文、约束和输出格式，适合快速迭代、个性化及需要动态变化的信息；微调则通过高质量样本改变模型的稳定行为，例如领域术语理解、分类边界、工具调用格式或语气。通常先用基线Prompt和检索增强验证需求，再收集覆盖正常、边界、拒答和错误输入的样本进行微调，最后把固定规则保留在Prompt或代码校验中。评估要使用独立测试集，比较准确率、格式合规、幻觉、拒答安全性、延迟和成本，并检查数据泄漏、过拟合及版本回归。微调不能替代实时知识库和权限控制；Prompt更灵活但可能较长且不稳定，微调更稳定高效却有训练成本、数据治理和更新滞后问题。上线应保留回滚、灰度和幂等的调用流程。

**追问补充**：可以不微调：先用结构化 Prompt、工具调用和代码侧时间约束实现任务流程，例如设置 deadline、阶段超时、取消与降级，并通过 schema 校验输出。只有当行为仍不稳定、重复依赖复杂提示或成本过高时，再用微调固化模式；实时知识和权限仍由工具及程序控制。

**差距在哪**：浅层回答只说明“Prompt管格式、微调管能力”，深入回答还应说明数据构造、评估指标、动态知识边界、失败模式与上线回滚。

---

## Q：大模型架构近年来有哪些主要演进方向？各类结构变化解决了什么问题？

> 来源：[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)；[小鹏二面](https://www.nowcoder.com/feed/main/detail/7c2fa3dd92014d038603ba388fb078f4)

**新手答**：“主要方向包括从循环网络转向Transformer、从编码器结构转向解码器结构、引入稀疏混合专家、扩展上下文和支持多模态，以提升并行训练、生成能力、计算效率与适用范围。”

**高手答**：

近年的主线不是单一结构替代，而是围绕规模、上下文和模态扩展做组合优化。Transformer以自注意力建立全局依赖，解决循环网络难并行和长距离建模弱的问题；以解码器为主的自回归架构简化生成链路，但推理存在逐 token 延迟。稀疏混合专家通过路由让每个 token 只激活部分参数，在控制计算量的同时扩大容量，却引入负载不均、通信和路由稳定性问题。为支持长上下文，工程上会改进位置表示、注意力或缓存机制，但显存、延迟和上下文噪声仍是边界。多模态架构通过投影层、交叉注意力或统一 token 接入图像、音频等输入。评估不能只看参数量，应分别验证困惑度、任务准确率、长文检索、吞吐、峰值显存、故障降级和安全表现，并权衡效果、成本、复杂度与可维护性。

**追问补充**：在经典 Transformer 中，Encoder 使用双向自注意力；Decoder 使用因果自注意力，并通过交叉注意力读取 Encoder 输出。Decoder-only 去掉独立 Encoder 及这条交叉注意力路径，按自回归目标生成。结构与预训练目标要分开讨论，Encoder 不等于必须使用掩码语言建模。参见 [Transformer 原论文](https://arxiv.org/html/1706.03762v7)。

**差距在哪**：浅层回答只能罗列Transformer、MoE和多模态等名词，深入回答还应说明每种变化解决的瓶颈、引入的通信与推理代价，以及如何用效果和系统指标验证取舍。

---

## Q：模型蒸馏有哪些主要方式？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)；[华为 后训练与强化学习实习一面](https://www.nowcoder.com/feed/main/detail/bd8dc3f838c541bfbf8c5689f2fc2bac)

**新手答**：“除了结果蒸馏，还常见中间特征蒸馏、注意力蒸馏、关系蒸馏、表示蒸馏和基于样本或轨迹的蒸馏。”

**高手答**：

蒸馏方式可按监督信号划分：结果蒸馏约束教师与学生的 logits、概率分布或生成结果；中间特征蒸馏对齐隐藏表示；注意力蒸馏对齐关注位置；关系蒸馏保持样本间距离、相似度或排序关系；生成式蒸馏还可用教师产生的序列、解释轨迹或偏好数据训练学生。工程上需处理层数、维度和 tokenizer 不一致，并控制蒸馏损失与真实标签损失的权重，避免学生复制教师错误或过拟合伪标签。应分别做仅监督训练、仅蒸馏和混合训练的验证，并按任务指标、校准性、鲁棒性及推理成本比较。特征和关系信号通常更稳定，但实现复杂、显存开销更高；结果蒸馏简单通用，却可能丢失中间结构信息。

**追问补充**：TinyBERT 可以作为多种蒸馏信号协同工作的例子：学生采用更小的 Transformer，同时学习教师的 embedding、隐藏表示、注意力矩阵与预测输出；训练分为通用领域蒸馏和任务相关蒸馏，任务阶段还结合数据增强（[原论文方法](https://aclanthology.org/2020.findings-emnlp.372.pdf)）。它不是只删掉几层后直接使用，也不等同于量化。落地时需核对教师与学生的层映射、表示维度和任务数据，再对比任务效果、延迟和内存；论文在指定实验上的压缩与加速比例不能直接当作自己设备的收益。

**差距在哪**：浅层回答只会罗列蒸馏名词，深层回答还要说明各类监督信号、适用边界、损失组合及如何用对照实验验证收益。

---

## Q：MMoE 是什么？如何通过多专家结构解决多任务学习中的任务冲突？

> 来源：[敦煌网推荐算法](https://www.nowcoder.com/feed/main/detail/915613d6a3274e87b815a85ca8002a45)；[华为 后训练与强化学习实习一面](https://www.nowcoder.com/feed/main/detail/bd8dc3f838c541bfbf8c5689f2fc2bac)

**新手答**：“MMoE 是一种多任务学习结构，通过共享多个专家网络，并为每个任务学习不同的门控权重，从而在共享知识的同时减少任务之间的相互干扰。”

**高手答**：

MMoE（Multi-gate Mixture-of-Experts）由共享的多个专家网络和每个任务独立的门控网络组成。输入先经过各专家得到表示，任务门控输出一组权重，对专家表示加权组合，再连接各自的任务塔和损失函数。不同任务拥有不同路由，因此能共享通用特征，同时避免所有任务被迫使用同一表示；但它不是冲突消除的保证，任务数据不平衡、门控塌缩或专家冗余仍可能发生。工程上要处理缺失标签、损失权重、训练与线上特征一致性，并监控各任务指标、门控分布和延迟。应通过单任务模型、共享底座和不同专家数的消融实验验证收益，同时关注参数量、过拟合及线上资源约束。

**追问补充**：LightGBM属于基于树的梯度提升实现，可结合直方图等机制构建树，见 [官方特性说明](https://lightgbm.readthedocs.io/en/stable/Features.html)。DCN-V2的显式交叉与MMoE的任务门控解决不同问题；从一种模型迁移到组合模型应分别做消融，固定特征、数据划分与预算，不能把项目演进叙述当成必然优越的架构。

**差距在哪**：浅层回答只描述“多个专家加门控”，深层回答还应说明任务塔、冲突缓解机制、训练不平衡与门控塌缩等失败模式，并用消融实验和线上指标验证收益。

---

## Q：RLVF（基于可验证反馈的强化学习）是什么？

> 来源：[9.18快手可灵策略梯度岗一面](https://www.nowcoder.com/discuss/933402920173699072)；[科大讯飞后训练强化学习一面](https://www.nowcoder.com/discuss/952962325076635648)

**新手答**：“RLVF 是让模型根据验证器对输出是否满足条件的反馈获得奖励，再用强化学习优化生成策略。”

**高手答**：

RLVF（Reinforcement Learning from Verifier Feedback）把验证器作为反馈来源：模型生成答案或程序，verifier 检查其是否满足可计算的正确性、格式或约束，并将结果或评分转成奖励，用于策略优化，而不是依赖人工逐条偏好标注。相关训练设置可参考 [Reinforcement Learning from Verifier Feedback](https://openreview.net/pdf?id=5WtovCb1ZE)。工程上关键是验证器的覆盖率、稳定性和抗投机性；奖励过稀会导致训练困难，验证器有漏洞则可能被模型钻空子。应使用独立题集、人工抽检、对抗样例和过程日志评估，并检查奖励与真实目标的一致性。它适合数学、代码测试等可验证任务，但对开放式质量的刻画有限，通常需要与人工偏好或其他评估信号结合。

**差距在哪**：浅层回答只说明“验证器给奖励”，面试官还会考查验证器设计、奖励投机、评估闭环，以及它与人工反馈或其他可验证奖励方法的边界。

---

## Q：多层网络同时施加 Loss 会带来哪些问题？如何平衡各层损失？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)；[小米预测算法一面](https://www.nowcoder.com/feed/main/detail/f4e8f2bb1f254bc29b2e22d2b9dfadaa)

**新手答**：“多层同时加 Loss 可能导致不同层的优化目标互相冲突，因此通常需要给各层损失设置合适权重。”

**高手答**：

多层监督常用于深监督，但直接求和可能带来梯度冲突：浅层损失偏好保留局部或低级特征，深层损失更关注任务语义，二者会争夺共享参数；若某层 loss 数值或梯度过大，还会主导训练，造成表示受限、收敛震荡或过拟合中间标签。工程上应先统一各损失的尺度与标签定义，再比较加权和、分阶段启用、停止梯度或仅训练部分层。权重不能只按 loss 数值决定，应监控各分支梯度范数、余弦相似度、主任务验证集和校准指标；可做单层、全层及不同权重的消融，并在多随机种子下确认收益。若辅助 loss 只改善训练集、不改善主任务验证集，就应降低权重或移除，而不是继续堆叠监督。

**差距在哪**：浅层只指出“梯度冲突”，深层还要分析目标与尺度不一致、权重策略、梯度诊断、停止梯度和以主任务验证集为准的消融验证。

---

## Q：VLM 与 VLA 的核心架构、能力边界和应用场景有什么区别？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)；[汇川技术 应用软件工程师面试](https://www.nowcoder.com/discuss/947892354675961856)

**新手答**：“VLM 主要理解图像和语言，VLA 在此基础上进一步输出机器人动作。”

**高手答**：

VLM 通常把视觉输入与文本对齐，用于识别、问答、定位或推理；VLA 则在视觉和语言条件之外增加动作表示与控制输出，使模型直接给出机器人可执行的动作，或给出供控制器使用的动作序列。因此 VLM 的“理解正确”不等于机器人能安全执行，VLA 仍受训练数据、观测分布、动作空间和控制器限制。以 OpenVLA 为例，部署时必须匹配具体模型的图像预处理、动作归一化、相机视角与控制频率。[OpenVLA 官方实现](https://github.com/openvla/openvla) 这些是工程约束，不是安全保证。建议先在离线回放和仿真中评估任务成功率、动作越界、延迟及分布外场景，再以限速、急停、权限隔离和人工接管做真实机器人灰度验证。

**差距在哪**：浅层只区分“看懂”和“做动作”，深层还要讲动作接口、感知到控制的误差、部署匹配条件及安全评测边界。

---

## Q：Softmax 如何通过数值稳定技巧防止溢出？

> 来源：[1009 苏州睿芯一面（算子开发）](https://www.nowcoder.com/feed/main/detail/e364b45f08e24699865b8f19a56f49c4)；[科大讯飞算子开发一面](https://www.nowcoder.com/feed/main/detail/018754ed1e144a33a5f0a1616ba45859)

**新手答**：“计算 softmax 前先减去这一行 logits 的最大值，再做指数和归一化，就能避免指数运算溢出。”

**高手答**：

Softmax 的作用是把 logits 转成和为 1 的概率分布，但直接计算 exp(logit) 可能因大正数溢出，或大负数下溢。常用做法是先取该行最大值 m，计算 exp(logit-m)，再除以这些指数的总和；由于 softmax 具有平移不变性，结果不变，也不应通过随意截断 logits 来“防溢出”。实现时需指定稳定的数据类型，并对全 mask、全非有限值、空行等输入单独处理，否则可能得到 NaN。建议用极端正负 logits、重复最大值、混合精度和 mask 边界做单元测试，并检查输出和是否接近 1。减去最大值的实现可参考 [SciPy softmax 文档](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.softmax.html)。非有限值和全 mask 的检查是工程上的输入校验建议，不能靠数值平移代替上游 NaN 排查。

**追问补充**：一行数据能放入片上存储时，可把求最大值、指数、求和与归一化合并，减少中间张量的读写。行太长时要分块并正确合并局部统计，不能把每块独立归一化。参见 [Triton 融合 Softmax 教程](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)。

**差距在哪**：浅层只会说“减最大值”，深入回答还应说明平移不变性、mask/非有限值边界、混合精度测试及稳定性与开销权衡。

---

## Q：生成式推荐如何返回多个有效 item 候选，并处理 ID 对齐与检索开销？

> 来源：[荣耀 线下一、二面](https://www.nowcoder.com/feed/main/detail/9f9ebb029e964a76869a22d639ebc7b2)；[百度推荐算法日常实习面试](https://www.nowcoder.com/discuss/953259010898079744)

**新手答**：“生成多个候选ID后，需要核验它们能映射到有效物品，再去重、过滤和排序，不能把生成文本直接当物品。”

**高手答**：

先明确生成的是业务ID、Semantic ID还是其它代码序列，并维护带版本的“代码→物品”映射；一个代码可能碰撞到多个物品，过期或非法代码也可能无法命中。[TIGER论文](https://arxiv.org/html/2305.05065v3)以语义代码做生成检索，并明确讨论扩大beam后过滤无效ID的做法及额外推理成本，不能声称生成模型天然不会输出不存在的物品。

工程上可按任务选择多候选beam或采样，再执行有效性、可售状态、权限及去重校验；必要时用有效代码前缀约束解码，若候选不足则走明确的补召回，而非随意把相似字符串映射成某个item。这些策略需单独验证，不是所有生成式推荐的固定实现。优化同时比较候选覆盖、Recall/NDCG、无效ID率、重复率和端到端延迟，限制beam、代码长度与补召回预算。上线还要同步物品新增删除与码本版本，避免离线ID可用、线上映射已失效。

**追问补充**：可以把有效物品编码组织成前缀树，每一步只允许当前前缀的合法后继，见 [Transformers 的前缀约束](https://huggingface.co/docs/transformers/en/internal/generation_utils)。要区分“得到合法 ID”和“商品仍有库存”，后者还需实时业务过滤。

**差距在哪**：应把生成、有效ID映射和业务过滤拆开，并同时核算候选覆盖与生成搜索成本。

---

## Q：多轮对话 RL 如何设计过程奖励与终局奖励，并避免用户模拟器过拟合？

> 来源：[阿里云 AI Infer 一面](https://www.nowcoder.com/discuss/921086976030150656)（2026-08-23）

**新手答**：“每轮回答打一个分，任务完成再给最终奖励。”

**高手答**：

终局奖励衡量任务是否完成、约束是否满足和用户目标是否达成；过程奖励只评价可验证的中间进展，例如正确澄清、合法工具调用、状态更新和避免重复动作。过程分不能盖过终局失败，可使用终局门控或较小权重，并对奖励模型做一致性和抗投机测试，防止模型学会讨好模拟器。

用户模拟器应覆盖不同目标、表达、耐心、改口、中断和异常工具反馈，并按真实线上分布分层采样。训练与评测使用不同的模拟器 Prompt、模型和场景模板，保留真人对话与可执行环境作为外部验证；若策略只在某个模拟器上提升而跨模拟器、真人集下降，应判定为过拟合。还要监控对话长度、无效澄清率和奖励组成，识别 Reward Hacking。

**追问：多轮对话 RL 如何冷启动并保证业务约束？**

先用 SFT、规则策略或可验证的专家轨迹把策略拉进有效动作分布，再逐步增加在线探索；一开始就让随机策略跑长链路，会把大部分算力浪费在无效状态。业务硬约束应由环境和程序门禁强制执行，奖励只负责优化“在合法空间里哪条路径更好”，不能用一个负分代替权限、金额上限或合规校验。冷启动阶段按任务难度做 curriculum，并用独立规则集检查约束遵循，避免策略只学会迎合用户模拟器。

**差距在哪**：新手只是把奖励拆成两段，高手处理信用分配、终局门控、模拟器分布和跨环境验证。面试官考的是 RL 指标提升是否代表真实交互能力提升。

---

## Q：为什么 SFT 后继续做 DPO/PPO 等偏好优化可能导致基础能力退化？

> 来源：哔哩哔哩 AI 后端开发凉经（2026-08-22）

**新手答**：“偏好数据太少或学习率太大，模型过拟合了。”

**高手答**：

偏好数据通常覆盖窄、风格偏置强，优化会把概率质量推向少数偏好模式；奖励模型或偏好标签的系统误差会被策略放大。训练分布偏离 SFT 分布、KL 约束不足、重复离线数据导致过优化，以及长回答更易获高分等偏差，都可能让通用知识、指令遵循和多样性下降。

治理上混入高质量 SFT/通用 replay 数据，控制学习率、步数和 KL，按能力分桶监控而不是只看总 reward；在通用、领域、安全和格式评测集上设置不可回退门槛。DPO 还要检查 chosen/rejected 长度与来源偏差，PPO 要监控 reward、KL、熵和 value loss 的联动。必要时使用 adapter 隔离或回滚，而不是追求单一偏好榜分。

**差距在哪**：新手把退化归因于“过拟合”，高手说明了分布漂移、奖励偏差和策略过优化的具体机制，并给出多能力门禁。

---

## Q：Agent 动作空间过大导致探索低效时，如何裁剪和分层？

> 来源：阿里千问 C 端算法实习一面（2026-08-10）

**新手答**：“减少工具数量，或者让模型先做工具检索。”

**高手答**：先按任务阶段、权限和前置条件形成动态可行动作集，再用分层策略让高层选择子目标、低层选择具体工具；同义动作合并为参数化能力，非法和无效动作由环境 mask。训练时采用课程学习，从短链和小动作集逐步扩展，并监控有效动作率、探索熵、无效调用和各阶段成功率。裁剪不能删除恢复动作，否则策略一旦偏离就无法回到有效状态。

**差距在哪**：新手只缩工具列表，高手同时设计层级策略、环境约束和训练分布。

---

## Q：LLaMA-Factory 和 TRL 等 SFT / RL 工具如何对比和选型？

> 来源：[MiniMax 大模型算法岗一面](https://www.nowcoder.com/discuss/926272883872075776)

**新手答**：“LLaMA-Factory 配置简单，TRL 更灵活；做 SFT 用前者，做 RL 用后者。”

**高手答**：两者不是按算法阶段互斥。当前 [LLaMA-Factory 官方仓库](https://github.com/hiyouga/LlamaFactory)强调统一训练入口、模型/数据模板、参数高效微调、量化和可视化配置，适合需要快速覆盖多模型与复现实验配方的团队；[TRL 官方文档](https://huggingface.co/docs/trl/index)提供围绕 Transformers 的 SFT、偏好优化与强化学习 Trainer，适合直接扩展数据 Collator、Reward、Trainer Loop 和研究算法。具体支持列表会变化，选型必须绑定版本验证。

我会先比较数据与模板契约、目标算法是否原生支持、分布式后端、显存优化、断点恢复、评测/日志、扩展点和团队维护能力，再跑同一小数据集的 smoke test。无论选哪个，都要检查 chat template、special token、loss mask、packing、梯度累积和 checkpoint 能否一致；“命令能跑”不代表两套实现训练语义相同。

生产上可以用 LLaMA-Factory 管标准化批量配方，用 TRL 承载需要改 Trainer 的实验，但要共享数据版本、模型制品、评测集和实验追踪。若二次封装过深，升级成本和行为漂移可能超过框架带来的便利，因此还要评估退出路径。

**差距在哪**：新手按“易用 / 灵活”贴标签，高手按训练语义、扩展边界、可复现性和团队生命周期做条件化选择。

---

## Q：自研自动驾驶方法与 UniAD 的主要区别应如何比较？

> 来源：[本轮面经（文章 30）](https://www.nowcoder.com/feed/main/detail/2981f94b70954a38bd30804a7a3071af)

**新手答**：“我们的模型结构不同，效果更好。”

**高手答**：先固定比较坐标：输入传感器和历史窗口、感知/预测/规划任务、监督标签、时序融合方式、坐标系和评测指标。再分别说明差异落在共享 BEV 表征、任务查询、规划头、损失权重还是数据闭环，给出消融实验而不是只比较总分。若方案减少模块，需解释延迟、显存和长尾场景的代价；若增加模块，要证明增益覆盖复杂度和数据要求。UniAD 的具体实现会随版本变化，回答应以论文或代码版本为边界。

**差距在哪**：新手用“结构不同”结束，高手能把架构差异映射到训练目标、消融证据和部署约束。

---

## Q：如何把“减速多少”映射为是否碰撞的风险？

> 来源：[本轮面经（文章 30）](https://www.nowcoder.com/feed/main/detail/2981f94b70954a38bd30804a7a3071af)

**新手答**：“减速越多，碰撞概率越低。”

**高手答**：不要把动作与结果硬编码成单调规则。把当前状态、相对距离/速度、道路约束和候选减速度输入风险模型，输出未来时间窗内的碰撞概率或安全余量；用仿真和真实轨迹标注碰撞、近失效和舒适性代价。决策器再对风险、进度、乘坐舒适度做约束优化，并加入不确定性阈值和紧急制动兜底。要按场景校准概率，区分“未碰撞但过度保守”和“低概率高损失”，否则单一准确率会掩盖安全问题。

**差距在哪**：新手凭直觉假设单调关系，高手把状态、概率校准、安全约束和兜底策略串起来。

---

## Q：LightGBM 和 XGBoost 有什么区别，如何选型？

> 来源：[本轮面经（文章 39）](https://www.nowcoder.com/discuss/927969546672046080)

**新手答**：“LightGBM 更快，XGBoost 更稳定。”

**高手答**：两者都是梯度提升树，差异要落到实现和数据形态。LightGBM 常用 histogram、leaf-wise 生长和特征/数据采样，训练速度与大规模稀疏特征上有优势，但 leaf-wise 在小数据或参数不当时更易过拟合；XGBoost 的 level-wise/近似分裂、正则和工程生态成熟，便于控制树深和复现。实际选择要用同一切分、特征、早停和资源预算做基准，比较分层指标、训练时间、内存、模型大小和线上延迟，而不是依据固定结论。

**差距在哪**：新手背性能标签，高手从树生长、数据规模、正则和可复现实验说明取舍。

---

## Q：树模型需要哪些特征工程？缺失值、初始化、默认值和分桶怎么处理？

> 来源：[本轮面经（文章 39）](https://www.nowcoder.com/discuss/927969546672046080)

**新手答**：“做归一化、填充缺失值，再把特征分桶。”

**高手答**：树模型通常不要求统一尺度，但仍需处理类型、缺失、异常、时间泄漏和高基数类别。先定义特征 schema 与默认值语义：缺失是未知、未发生还是采集失败，不能用一个常数混淆。若引擎原生学习缺失方向，训练和推理必须保持一致；否则用训练集统计量填充并增加缺失指示。分桶适合表达非线性、稳定线上分布或降低噪声，但会损失精度，应通过分位点、业务边界和 OOS 验证选择。所有统计量只在训练集拟合，特征版本和初始化规则要可追溯。

**差距在哪**：新手罗列预处理，高手关注缺失语义、泄漏、线上一致性和分桶的信息损失。

---

## Q：连续特征离散化有什么作用和代价？

> 来源：[本轮面经（文章 39）](https://www.nowcoder.com/discuss/927969546672046080)

**新手答**：“把连续值变成区间，模型更容易学习。”

**高手答**：离散化能把非线性关系变成桶特征，提升鲁棒性、可解释性和线上缓存命中，也可降低异常值影响。常见做法有等宽、分位点、业务阈值和目标编码的变体；桶边界只能用训练数据拟合，并冻结版本。代价是边界不连续、细节丢失、桶稀疏和分布漂移，过细会过拟合，过粗会欠拟合。应与原始特征、样条/单调约束或树模型做消融，按切片和校准评估收益。

**差距在哪**：新手只说“更容易学”，高手能讲清收益、边界、漂移和验证方法。

---

## Q：机器学习、LSTM 和大语言模型之间是什么关系？

> 来源：[本轮面经（文章 40）](https://www.nowcoder.com/feed/main/detail/ac25d49b0692473c8f65654adda82b9b)

**新手答**：“LSTM 是机器学习模型，LLM 是更大的神经网络。”

**高手答**：机器学习是从数据学习映射的总范畴，深度学习是其中使用多层神经网络的方法；LSTM 是带门控循环状态的序列模型，适合按时间递推处理序列；LLM 通常以 Transformer 为骨干，通过大规模自监督预训练获得语言建模能力，再进行指令微调或偏好优化。三者不是并列产品：LSTM 可以用于时间序列或低延迟场景，LLM 适合复杂语义与生成任务，选型取决于数据、上下文、延迟、成本和可验证性。

**差距在哪**：新手按模型大小分类，高手说明范畴关系、结构差异与工作负载边界。

---

## Q：图召回主要解决什么问题？如何划分负责环节？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)

**新手答**：“图召回通过用户和物品关系找相似内容。”

**高手答**：图召回把用户、物品、行为、内容或业务实体建成带权、带时间的图，通过邻居扩展、路径规则或图表示学习补足协同信号稀疏、冷启动和多跳关系。职责要拆成图构建与特征更新、候选生成、过滤去重、排序特征、在线服务和效果评估，并明确数据延迟与回滚。评估不能只看召回率，还要按新用户、长尾和时效切片看覆盖、重复率、延迟及下游转化。

**差距在哪**：新手只说“找相似”，高手能讲清图数据、链路边界、时效和评测。

---

## Q：为什么用图召回，而不是用户—物品行为模型、矩阵分解或双塔模型？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)

**新手答**：“图召回能利用更多关系，效果更好。”

**高手答**：先看信号和约束。矩阵分解适合稳定的用户—物品交互，双塔便于大规模向量检索，图方法适合多类型节点、多跳关系和显式路径，但图构建、增量更新、邻居爆炸和在线解释成本更高。可采用混合召回：双塔覆盖主流语义，图路径补长尾与关系约束，再统一去重、配额和排序。最终以冷启动覆盖、时效、延迟、存储和增量维护成本做对照实验。

**差距在哪**：新手宣称图方法更强，高手按信号、规模、更新和成本做条件化选型。

---

## Q：静态分和动态分在推荐链路中分别起什么作用？

> 来源：[本轮面经（文章 77）](https://www.nowcoder.com/feed/main/detail/19d5ea0eda0e40de8a060ac516703c58)

**新手答**：“静态分长期稳定，动态分根据实时行为变化。”

**高手答**：静态分可表示内容质量、长期偏好或离线画像，适合缓存和稳定基线；动态分来自近期行为、上下文、库存或实时热度，能响应时效但受延迟、噪声和反馈回路影响。两者应在特征版本中明确时间窗、更新频率、缺失回退和归一化，再由排序模型或可解释加权融合。上线要监控新鲜度、缓存命中、漂移、冷启动和动态信号异常，防止短期热点吞没长期质量。

**差距在哪**：新手只区分长期/实时，高手能讲更新契约、融合方式和反馈风险。

---

## Q：模型剪枝有哪些方法，如何评估是否值得？

> 来源：[本轮面经（文章 93）](https://www.nowcoder.com/feed/main/detail/9b4cee70522d4e7aa771e222aeb28169)

**新手答**：“删掉不重要的权重，再微调恢复精度。”

**高手答**：剪枝可按结构分为非结构化、通道/层结构化和块稀疏；按时机分为训练后、渐进式或联合蒸馏。非结构化稀疏率高但需要硬件稀疏 Kernel 才可能加速，结构化更易获得实际吞吐收益却可能损失更多容量。应在目标硬件和真实 batch/序列上测端到端延迟、显存、能耗、质量切片与恢复训练成本，并保留未剪枝回退版本。剪枝阈值、校准集和微调步数必须版本化。

**差距在哪**：新手把剪枝等同于删权重，高手能区分稀疏形式并用真实硬件验证收益。

---

## Q：序列较稀疏时，建模如何处理稀疏性？

> 来源：[本轮面经（文章 101）](https://www.nowcoder.com/discuss/927381090602348544)

**新手答**：“把缺失值补零，或者用插值补齐。”

**高手答**：先区分结构性缺失、未观测和真实零值，并记录观测 mask、时间间隔和数据质量。可按任务选择事件驱动建模、带 mask/Δt 的 RNN/Transformer、稀疏卷积、分层聚合或基于业务先验的插值；插值只能作为特征，不能伪造标签。评估要做按缺失率、时间跨度和冷启动切片的回测，比较插值误差、预测误差、延迟和存储成本，并防止用未来观测填补过去。

**差距在哪**：新手只会补值，高手先定义缺失语义，再选择模型并检查时间泄漏。

---

## Q：视频没有语音时，视觉与多模态分析如何降级？

> 来源：[本轮面经（文章 159）](https://www.nowcoder.com/feed/main/detail/bfd43b5c66784add8fbf5893c164697a)

**新手答**：“没有语音就只看视频帧。”

**高手答**：把音频当可选模态，先由媒体探针确认“无语音”与“音轨损坏”的区别。无语音时提高镜头变化、OCR、目标/动作和视觉摘要的预算；若有环境声但无 ASR 文本，可保留音频事件特征。融合层要支持 modality mask 和质量分数，按置信度动态选择视觉、OCR、元数据或人工复核，并在输出中标记证据来源。评测需单独报告无语音、低光、遮挡等切片，不能用有语音平均分掩盖降级失败。

**差距在哪**：新手简单删掉音频，高手设计模态质量检测、降级路径和可审计证据。

---

## Q：一条 VideoSegment 数据结构应保存哪些内容？

> 来源：[本轮面经（文章 160）](https://www.nowcoder.com/feed/main/detail/ed25d2f60ddc4436b0139a7c52e62a61)

**新手答**：“保存开始时间、结束时间和视频帧。”

**高手答**：至少包含稳定的 `segment_id`、视频/版本标识、起止时间与帧索引、关键帧或媒体引用、ASR/OCR 文本、模态质量与采样策略；若有摘要或 embedding，还要记录模型版本、时间范围和来源证据。把原始媒体引用与派生特征分开，支持重算和缓存失效；schema 需有单位、时区、缺失语义和校验规则。不要把大对象直接塞进消息，使用可寻址存储并保留血缘和权限。

**差距在哪**：新手列三个字段，高手覆盖时序对齐、派生版本、存储边界和可追溯性。

---

## Q：持续学习有哪些方法，如何避免旧能力退化？

> 来源：[本轮面经（文章 185）](https://www.nowcoder.com/discuss/926467109717118976)

**新手答**：“定期用新数据继续训练，或者增量微调。”

**高手答**：方法可分为回放式（混入代表性旧数据）、正则约束式（限制关键参数漂移）、参数隔离式（Adapter/专家）和蒸馏式（保持旧模型输出），也可通过主动学习只采集新分布中的高价值样本。上线前固定旧能力回归集与新分布评测，监控漂移、遗忘和数据污染；训练制品绑定数据窗口、模型版本和回滚点。持续学习不是自动吸收所有线上日志，必须先做隐私、质量和标签门禁。

**差距在哪**：新手把增量训练当持续学习，高手能讲方法分类、遗忘评测和数据门禁。

---

## Q：Qwen-VL 的动态分辨率如何实现？

> 来源：[本轮面经（文章 186）](https://www.nowcoder.com/discuss/926463586325495808)

**新手答**：“根据图片大小动态调整输入分辨率。”

**高手答**：动态分辨率的核心是让视觉编码器按输入尺寸或切片网格产生可变数量视觉 token，再通过投影层接入语言模型；实现时要定义最大 token 预算、长宽比策略、位置编码/网格映射和 batch padding。高分辨率能保留小目标细节，但会增加显存、Prefill 延迟和上下文占用，因此应按任务在原图、缩略图和局部 crop 间分配预算。具体 Qwen-VL 版本的视觉编码器与模板会变化，可对照 [Qwen2-VL 官方仓库](https://github.com/QwenLM/Qwen2-VL)确认实现边界，并用不同分辨率切片评估 OCR、定位、延迟和成本。

**差距在哪**：新手只说“尺寸自适应”，高手能说明 token 预算、位置映射和精度成本权衡。

---


## Q：重要性采样机制的原理、估计偏差与适用场景是什么？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)

**新手答**：“重要性采样是从一个更容易采样的分布中取样，再用目标分布与采样分布的概率比值加权，从而估计目标分布下的结果。”

**高手答**：

重要性采样用于在难以直接从目标分布 p(x) 采样时，改从易采样的提议分布 q(x) 取样，并以 w(x)=p(x)/q(x) 修正估计：E_p[f(x)] 可由样本上的 w(x)f(x) 平均得到。q 在 p 有概率的区域必须覆盖目标分布，否则会产生不可修正的偏差；权重极端集中还会导致方差爆炸。工程上常用自归一化权重、权重裁剪或设计更接近 p 的 q 来稳定训练，但前两者可能引入偏差。应通过有效样本量、权重分布、重复抽样和已知分布上的误差验证效果，并结合计算成本、覆盖率和偏差—方差权衡选择方案。

**差距在哪**：浅层回答只说明“按概率比加权”，深入回答还应覆盖支持集条件、偏差—方差风险、权重稳定化及有效样本量等验证方法。

---

## Q：SFT 冷启动有哪些常见问题，如何诊断和解决？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)

**新手答**：“SFT冷启动常见问题包括数据质量差、格式不一致、过拟合和泛化能力不足，可以通过清洗数据、增加样本和调参改善。”

**高手答**：

SFT 冷启动的风险不只是样本少，还包括指令与答案格式不一致、错误答案或隐含偏好、任务分布失衡、长短样本比例失控，以及训练目标让模型过度模仿表面措辞。诊断时应分桶查看训练与验证 loss，并按任务、长度、难度和语言分别评测；同时抽样检查输出格式、拒答边界、事实性和重复率，确认问题来自数据、模板、mask、学习率还是解码配置。解决通常包括去重、纠错、统一模板、控制采样权重、保留通用能力数据、使用参数高效微调或早停。不能只看平均 loss；应建立固定回归集、对照基线和人工盲评，验证收益是否稳定，并警惕数据泄漏、评测集污染和安全能力退化。

**差距在哪**：浅答停留在清洗和调参，深答要能把冷启动症状映射到数据、目标、训练和评测环节，并用分桶指标与回归实验定位问题。

---

## Q：如何进行样本难度分层、课程学习与有效样本选择？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)

**新手答**：“可以按样本长度、质量和模型错误率划分难度，先训练简单样本，再逐步加入困难样本，并优先保留高质量有效数据。”

**高手答**：

样本难度应由可解释信号共同决定，例如标签复杂度、推理步骤、长度、历史模型 loss、置信度、人工质量和任务稀有度，不能把高 loss 直接等同于高价值。可先去重、纠错和过滤异常，再按任务与难度分桶，采用由易到难、混合采样或动态重加权的课程策略；若模型已掌握简单样本，应降低其权重，把预算投向能区分能力边界的样本。有效样本选择还要控制类别覆盖、分布代表性、近重复和数据泄漏。验证时比较随机采样、课程学习和主动选择的固定回归集表现，同时观察训练稳定性、长尾任务、校准和安全指标；若课程顺序过硬，可能导致分布偏移或遗忘，因此需要保留回放数据并做消融实验。

**差距在哪**：浅答只是按难度排序，深答要定义可验证的难度信号、处理代表性与长尾权衡，并用对照和消融证明样本选择确实有效。

---

## Q：强化学习训练中的 reward、KL 与 clip fraction 等指标如何解读并定位异常？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)

**新手答**：“一般看 reward 是否上升、KL 是否过大，以及 clip fraction 是否异常，再结合训练曲线判断训练是否稳定。”

**高手答**：

Reward 衡量策略在任务目标上的得分，但必须结合奖励定义、长度、奖励模型偏差和评测集，避免把“奖励上涨”误认为真实能力提升。KL 通常表示当前策略相对参考策略的偏移：过大可能导致策略漂移、语言质量下降，过小则可能更新受限；应同时观察近似 KL、参考模型设定和学习率。Clip fraction 是 PPO 更新中被裁剪的样本比例，持续偏高往往说明步长过大或优势估计波动，过低也可能代表学习信号不足。定位时按时间对齐 reward、KL、clip fraction、loss、熵、梯度范数和有效样本数，并用固定离线集、人工抽检及极端样本复盘验证。调参要权衡探索、稳定性与目标收益，不能只追单一指标。

**差距在哪**：浅层回答只会看曲线涨跌，深入回答还应解释指标机制、相互关系、异常模式及用离线评测和样本复盘验证。

---

## Q：VLM 中如何减少 vision token？

> 来源：[pdd 9.19 线下面试](https://www.nowcoder.com/feed/main/detail/7c13db0617cd41f49ed495cebfe04482)

**新手答**：“可以通过降低输入分辨率、合并相邻图像块、只保留重要区域或使用更高效的视觉编码器来减少 vision token。”

**高手答**：

减少 vision token 的目标是在尽量保留任务相关视觉信息的前提下降低上下文长度、显存和推理延迟。常见做法包括增大或合并 patch、对视觉特征做 pooling，采用按图像尺寸自适应的分辨率，以及基于文本问题或显著性进行 token 筛选；对文档场景还可先定位文字、表格等区域，避免整图高分辨率编码。工程上要保留位置关系和多尺度信息，并特别防止小字、细粒度目标被删除。应在固定模型、数据和输出长度下，比较准确率、OCR/定位能力、延迟、显存与成本，并做长图、密集目标和无关背景等分桶评估。压缩越激进越便宜，但信息损失、任务迁移风险和实现复杂度也越高。

**差距在哪**：浅层回答只会列举降采样或池化，深入回答还要说明任务相关保真、动态筛选、评估指标及信息损失权衡。

---

## Q：多模态训练中的模态偏置如何诊断与纠正？

> 来源：[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)

**新手答**：“可以通过消融图像输入、观察梯度和分别评估各模态，确认文本是否主导，再增加图像权重或调整融合方式。”

**高手答**：

先诊断再纠正：分别遮蔽文本或图像，比较准确率、置信度、梯度范数、注意力/门控权重，并按“文本可独立解决”和“必须依赖图像”的样本分组评估；仅看注意力不能证明真正使用了图像。若图像贡献低，可检查图像质量、增强、编码器冻结、投影层和配对噪声，采用模态丢弃、分支辅助损失、梯度均衡或分阶段解冻，避免强行增大图像权重导致噪声放大。验证要看跨模态反事实测试、分组指标、校准和鲁棒性，并保留单模态基线；核心权衡是融合能力、训练稳定性、成本与过拟合风险。

**差距在哪**：浅层回答只停留在“加大图像权重”，深入回答需要用反事实与分组评估定位偏置，并结合数据、梯度、融合结构和训练稳定性治理。

---

## Q：大模型生成复读和语句冗余的成因是什么？如何从数据、算法和参数侧优化？

> 来源：[小红书多模态秋招二面](https://www.nowcoder.com/discuss/930755993066041344)

**新手答**：“复读通常来自训练数据重复、解码过于确定或模型陷入高概率循环，可以清洗数据、调整采样和解码参数来缓解。”

**高手答**：

复读和冗余通常是多因素叠加：数据侧存在重复模板、低质续写和答案边界噪声，算法侧的下一词训练只奖励局部高概率，长上下文中还可能出现注意力或位置建模退化，参数侧则可能有学习率、训练步数、正则化和解码设置不合适。先用重复率、n-gram循环、段落级相似度按长度和任务分桶定位，并区分训练期退化与推理期采样问题。治理可去重和重采样，补充高质量终止样本；训练中加入去冗余偏好或重复惩罚、改进数据配比并监控验证集；推理侧调整温度、top-p、重复惩罚和停止条件。需同时评估事实性、完整性、困惑度与多样性，避免简单惩罚造成漏答、语义重复被误杀或事实表达变差。

**差距在哪**：浅层回答只列举清洗数据和调参数，深入回答要区分数据、训练目标与解码成因，用分桶指标验证，并说明降低复读与保持事实性、完整性的权衡。

---

## Q：模块化、端到端与 VLA/VLM 路线在自动驾驶中如何演进和取舍？

> 来源：[蔚来——大模型算法岗（智能座舱/自动驾驶）实习一面](https://www.nowcoder.com/discuss/930755708008558592)

**新手答**：“VLM更偏向看懂环境，VLA进一步把感知和语言决策连接到动作，但自动驾驶仍需要模块化安全机制兜底。”

**高手答**：

在自动驾驶中，VLM可用于场景理解、目标与关系描述、长尾事件解释及人机交互，VLA则尝试把视觉、语言和驾驶动作建立统一映射；两者更适合作为增强组件，不能因端到端形式就绕过安全约束。模块化方案便于定位、验证和替换，但接口误差与级联延迟可能放大；端到端方案能联合优化全局目标，却面临数据覆盖、可解释性、分布外输入和责任边界问题。工程上可按 ODD 分层：让模型承担提议、预测或局部策略，保留规则/规划器、独立安全监控和可降级接管。验证应结合闭环仿真、回放、对抗长尾、硬件在环和道路影子测试，分别看舒适性、碰撞风险、规则遵守、稳定性与接管率；路线取舍取决于风险、数据、算力和可验证性，而非模型规模。

**差距在哪**：浅层回答只罗列 VLM/VLA 概念；面试官考察其与模块化、端到端的边界，以及 ODD、长尾安全、闭环验证、降级和责任约束。

---

## Q：数字人或 TTS 生成中如何保证音色一致性？

> 来源：[携程 AI 应用开发二面（已oc）](https://www.nowcoder.com/feed/main/detail/781cfc04e3bc4697acf0a5c913543a28)

**新手答**：“可以固定参考音频、统一模型和参数，并在生成后进行音色相似度检查。”

**高手答**：

音色一致性首先要固定说话人身份条件：使用质量稳定、单一说话人的参考音频，统一采样率、响度、文本清洗、模型、推理参数和随机种子，并避免把情绪、环境噪声或发音差异混入音色提示。多段生成时应优先采用同一会话或说话人 embedding；若系统支持，可先生成整段音频再切分，减少每段重新采样造成的漂移。工程上要校验参考音频有效性、缓存并版本化 speaker 条件，记录模型和参数，失败时重试或转人工，而不是无限调 Prompt。验证应结合说话人相似度模型、人工盲听、跨文本和跨情绪测试，并监控断句、音高、语速和噪声。相似度指标不能完全代表自然度与情感表现，过度约束又可能牺牲表达，因此需按业务设定容差和回退策略。

**差距在哪**：浅层回答停留在“固定参考音频和参数”，面试官更关注说话人条件、随机性控制、分段漂移、客观评估与表现力权衡。

---

## Q：MLP Adapter 和 Q-Former Adapter 有什么区别？为什么 MLP 更常用？

> 来源：[pdd 9.19 线下面试](https://www.nowcoder.com/feed/main/detail/7c13db0617cd41f49ed495cebfe04482)

**新手答**：“MLP Adapter 结构简单、计算开销小，通常用于把视觉特征投影到语言模型的输入空间；Q-Former 通过查询向量和跨注意力提取视觉信息，表达能力更强但更复杂。”

**高手答**：

MLP Adapter 的主要角色是做特征接口对齐：对视觉编码器输出逐 token 或经池化后的表示进行线性层、激活和投影，使其维度、分布与语言模型输入空间匹配。Q-Former 则引入可学习查询，通过跨注意力从大量视觉 token 中选择、压缩并重组信息，适合需要显式信息瓶颈的场景。MLP 更常用，通常不是因为能力绝对更强，而是参数和显存开销低、训练链路短、优化更稳定；若视觉编码器已完成较好的语义提取，复杂查询模块的边际收益可能有限。工程上仍需考虑图像分辨率、token 数、序列长度、冻结策略和推理延迟。应做同数据、同预算的消融，比较任务指标、长图或细粒度能力、收敛稳定性及资源占用，不能仅凭 Demo 结论；Q-Former 的复杂度换来的压缩与选择能力也可能值得付出。

**差距在哪**：浅层只比较结构和开销，深入回答还要说明两者的信息路由、适用前提、训练约束，并用公平消融验证“更常用”而非“必然更好”。

---

## Q：什么是模型熵坍塌？如何诊断、定位原因并进行缓解？

> 来源：[滴滴一些面经合集（算法）](https://www.nowcoder.com/feed/main/detail/37cae17c5f2a49ee81375721f53bbf9b)

**新手答**：“模型熵坍塌是输出分布变得过于集中，模型只会少数模式，通常可以通过调整学习率、数据和采样策略缓解。”

**高手答**：

熵坍塌指模型输出分布过度集中，表现为生成多样性下降、重复或固定模板增多，甚至拒答和错误模式占比上升；它不等同于单纯的 loss 变低。诊断应按训练步记录 token 熵、logit 温度、重复率、有效词表覆盖率，并在固定提示集、验证集和任务集上对比质量，区分模型退化与解码参数造成的假象。常见原因包括数据分布单一、过强或过久的 SFT、奖励/偏好优化信号尖锐、学习率过大，以及掩码或标签错误。缓解可采用更均衡和去重的数据、早停或降低学习率、混入通用数据、限制偏好损失权重、熵正则或温度相关策略，并比较 checkpoint 回退效果。工程上要防止只追求熵而损害准确性，所有改动都需用独立验证集和固定解码配置回归。

**差距在哪**：浅层回答只描述“输出变单一”和调参，深层回答应能区分诊断指标、训练原因、解码假象与质量权衡。

---

## Q：卷积神经网络和 Transformer 在建模原理、计算方式与适用场景上有什么区别？

> 来源：[腾讯 TEG 云架构平台部一面、二面面经](https://www.nowcoder.com/feed/main/detail/6aa13bf7472441bb9c5174ee8e7af078)

**新手答**：“卷积神经网络擅长提取局部特征，Transformer 通过注意力机制建模全局依赖，前者常用于图像，后者常用于文本和多模态任务。”

**高手答**：

卷积神经网络以局部感受野、权重共享和滑动计算提取平移相关特征，计算量通常随输入规模近似线性增长，并可通过步幅、池化扩大感受野；Transformer 用自注意力计算任意位置间的相关性，标准注意力在序列长度为 n 时计算和显存开销通常为 O(n²)，但更易并行并直接建模长距离依赖。卷积有较强局部归纳偏置，数据较少或空间结构稳定时更高效；Transformer 表达能力和跨模态扩展性强，却更依赖数据、显存和位置编码设计。工程上应按延迟、上下文长度、输入结构和硬件选型，并用独立验证集、吞吐、延迟及长距离任务指标比较，不能只看训练损失。

**差距在哪**：浅层只停留在“局部对全局”的类比，深层还应说明计算复杂度、归纳偏置、硬件约束和如何用实验验证选型。

---

## Q：卷积神经网络处理图像有哪些优势？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)

**新手答**：“卷积神经网络通过局部感受野和权重共享提取图像特征，能较好识别边缘、纹理和形状，同时参数量通常比全连接网络更少。”

**高手答**：

卷积的核心角色是把图像中的局部结构转化为层级特征：小卷积核在邻域内滑动，通过共享参数检测边缘、纹理、角点等模式，堆叠多层后逐步形成形状和语义表示。局部连接带来平移等变性，池化或步幅还能扩大有效感受野、降低计算量。工程上要关注输入分辨率、边界填充、步幅、显存和小目标细节损失；卷积并不天然解决旋转、尺度或遮挡变化，通常需要数据增强、合适的网络结构或注意力机制。验证时应分别观察分类、检测或分割指标，并用可视化特征图、遮挡实验和跨场景测试确认模型确实利用了局部结构，而非背景捷径。

**差距在哪**：浅层回答只停留在“参数少、提特征”，深入回答还应说明局部连接、权重共享、感受野、边界条件及对平移和细节的实际影响。

---

## Q：在视觉模型中引入深度信息有什么作用？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)

**新手答**：“深度信息可以补充物体与相机之间的距离和空间层次，帮助视觉模型理解三维结构、前后关系和目标尺度。”

**高手答**：

深度信息的角色是为 RGB 提供显式几何线索，例如距离、遮挡顺序、表面布局和尺度，从而改善仅依赖颜色纹理时容易产生的歧义。接入方式有两类：一是使用传感器或外部深度模型生成深度图，与 RGB 对齐后作为额外通道或经过独立编码器融合；二是让网络增加深度预测分支，用深度监督或自监督学习得到中间几何表示，再与主任务特征融合。前者实现直接但依赖深度质量、标定和域一致性，后者更灵活却会引入多任务损失、误差传播和训练成本。验证应做 RGB-only、外部深度、预测深度和缺失深度的消融，并检查尺度、遮挡、噪声及传感器失效场景。

**差距在哪**：浅层回答只说“增加三维信息”，深入回答需要区分外部深度输入与联合预测，说明对齐、噪声、损失权重、缺失模态和消融验证。

---

## Q：知识蒸馏中教师模型如何选择？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)

**新手答**：“教师模型通常选择能力更强、输入信息更丰富或在目标任务上表现更好的大模型，用它指导较小的学生模型。”

**高手答**：

教师模型的选择应围绕“能提供可迁移监督”而不是单纯追求参数规模。在 RGB-D 蒸馏中，可以选择输入模态更丰富、容量更大、验证集表现稳定的多模态教师，再让 RGB 或轻量 RGB-D 学生学习其 logits、中间特征或关系结构；如果教师依赖学生部署时不存在的深度输入，蒸馏目标必须明确为迁移几何知识，而不是要求学生复制不可获得的原始信号。工程上要检查教师在目标域的泛化、标注质量、置信度校准、推理成本和模态对齐误差，并冻结教师、避免其训练噪声传给学生。验证应比较无蒸馏基线、不同教师、不同蒸馏层和教师单独上限，同时测试遮挡、深度缺失及跨域数据；更大的教师若与目标域不匹配，可能传递错误偏差。

**差距在哪**：浅层回答只看教师“更大更强”，深入回答还要考察输入模态、目标域泛化、监督可迁移性、对齐误差、冻结策略和消融验证。

---

## Q：特征蒸馏的 Loss 如何设计？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)

**新手答**：“特征蒸馏通常先对齐教师和学生的中间特征，再使用 MSE 或余弦损失约束学生学习教师的表示。”

**高手答**：

RGB-D 蒸馏的 loss 不能笼统地说成某两张特征图直接做 MSE，首先要明确教师、学生、蒸馏层和输入模态。常见做法是冻结教师，用 RGB-D 教师特征指导 RGB 学生特征；若尺寸或通道不同，先用投影层、插值或 token 对齐，再计算归一化特征之间的 MSE，也可使用余弦损失、关系蒸馏或注意力图损失。总损失通常由任务损失与蒸馏损失加权组成，权重应通过验证集和训练曲线调整，避免学生过度拟合教师噪声或压制自身判别特征。若教师输出 logits，还可加入带温度的软目标损失，但不能替代任务监督。验证时应做无蒸馏、不同层、不同损失和权重的消融，并检查特征尺度、梯度稳定性、类别不均衡及深度缺失场景。

**差距在哪**：浅层回答只记住“教师和学生特征做 MSE”，深入回答还要说明蒸馏对象、层与尺寸对齐、损失组合、权重稳定性及消融验证。

---

## Q：中间特征蒸馏如何选择蒸馏层？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)

**新手答**：“蒸馏层通常选择能代表不同语义层次的浅层、中层和深层，并通过实验比较对齐效果。”

**高手答**：

选层的目标不是越多越好，而是在低层局部模式、中层组合语义和高层任务表示之间取得平衡。通常先按网络深度或模块边界选择少量层，再用投影层解决教师与学生的维度差异；若架构不对齐，可按归一化后的分辨率、感受野、注意力模块或语义功能匹配，而不是机械匹配层号。浅层特征可能带来较强的结构约束，深层特征更贴近任务但也更容易把教师偏差传给学生。工程上应控制额外显存和反向图，避免蒸馏层过多造成优化冲突。可做单层、分组层和逐步增加层的消融实验，观察验证集主指标、收敛速度、迁移能力及训练稳定性，并设置无蒸馏基线；若损失下降但任务指标不升，应降低权重或移除冲突层。

**差距在哪**：浅层回答只说浅中深三类层，深层回答要结合架构对齐、投影成本、教师偏差和消融验证来确定蒸馏层。

---

## Q：模型蒸馏后效果不佳如何系统排查与优化？

> 来源：[地平线算法面经](https://www.nowcoder.com/feed/main/detail/e3c8122f9f8d4b0db8ab1f41c012a18f)

**新手答**：“应先检查数据、教师输出、损失权重和训练配置，再通过基线与消融实验定位问题并调整蒸馏策略。”

**高手答**：

先建立可复现的监督训练基线、教师评测结果和学生不蒸馏基线，再按链路排查：确认数据清洗、标签、划分和预处理一致；抽样检查教师输出是否正确、是否存在过度自信、错误伪标签或训练集泄漏；核对温度、蒸馏权重、学习率、有效 batch size、梯度裁剪、混合精度和 checkpoint 恢复。随后分别关闭标签损失、蒸馏损失或特征损失做消融，记录训练与验证曲线，区分欠拟合、过拟合、梯度冲突和分布偏移。优化可从降低蒸馏权重、提高真实标签占比、筛选高置信样本、温度校准、选择更匹配的蒸馏层或采用分阶段训练开始。最终要在独立验证集上比较任务指标、长尾与困难样本、校准性、鲁棒性和推理成本；不能只看蒸馏损失下降。

**差距在哪**：浅层回答停留在调参，深层回答会按数据、教师、损失、优化和评估链路定位失败模式，并用基线与消融证明改动有效。

---

## Q：SFT 应如何选择优化器？

> 来源：[淘天集团 Agent算法 一面](https://www.nowcoder.com/discuss/931957859154132992)

**新手答**：“SFT 通常优先使用 AdamW，并结合合适的学习率、权重衰减和学习率调度进行训练。”

**高手答**：

SFT 没有绝对唯一的优化器，实践中通常以 AdamW 作为默认起点，因为它对稀疏梯度、不同参数尺度和 Transformer 微调较稳健；全参数训练与 LoRA 等参数高效微调也可分别设置学习率和权重衰减。选择时要区分哪些参数应衰减，通常不对偏置、归一化参数或低秩适配器盲目施加相同衰减，并配合 warmup、调度器、梯度裁剪和混合精度。显存紧张时可考虑 8-bit 优化器或其他低状态优化方案，但必须验证数值稳定性、吞吐和收敛，而不是把省显存当作效果保证。排查应记录有效 batch size、梯度累积、学习率、损失曲线和验证集指标，比较 AdamW 与备选方案的固定预算实验。学习率往往比优化器名称更敏感，还要防止 SFT 过拟合、灾难性遗忘和数据泄漏。

**差距在哪**：浅层回答只报出 AdamW，深层回答还要说明参数分组、显存与稳定性约束、调度配置，以及用固定预算实验验证选择。

---

## Q：拉格朗日对偶原理是什么？

> 来源：[小红书广告交易算法日常实习面经](https://www.nowcoder.com/feed/main/detail/e91bea35822a44cda5192ea9c5efea0d)

**新手答**：“拉格朗日对偶原理是把原约束优化问题转成一个对偶问题，通过对偶变量和拉格朗日函数求解，并用弱对偶或强对偶分析最优值。”

**高手答**：

拉格朗日对偶把原问题的约束通过乘子并入目标函数，得到拉格朗日函数；对原变量取下确界形成对偶函数，再最大化该函数。它的核心作用是把难处理的原问题转成可能更易求解的问题，并提供原问题最优值的下界。任何满足适当条件的原问题解都满足弱对偶；凸优化中，若满足如Slater条件等约束资格，常可达到强对偶，原、对偶最优值相等。工程上要明确变量域、约束方向、可行性和是否存在间隙，不能仅因写出对偶形式就声称等价。验证时可检查原始可行性、对偶可行性、互补条件及原始—对偶间隙。对偶方法通常便于分解和并行，但可能带来迭代收敛、数值尺度和恢复原解的代价。

**差距在哪**：浅层只会背“把约束加进目标函数”，深层需要说明弱/强对偶、约束资格、可行性、对偶间隙及算法和数值稳定性。

---

## Q：KKT 条件是什么？各条件分别有什么含义？

> 来源：[小红书广告交易算法日常实习面经](https://www.nowcoder.com/feed/main/detail/e91bea35822a44cda5192ea9c5efea0d)

**新手答**：“KKT条件是约束优化中判断最优解的一组条件，包括原始可行性、对偶可行性、互补松弛和梯度驻点条件。”

**高手答**：

KKT条件是约束优化的一阶最优性条件。对不等式约束，原始可行性要求候选解满足原约束；对偶可行性要求不等式乘子满足非负性；互补松弛要求每个乘子与对应约束的乘积为零，表示约束未激活时其乘子必须为零；驻点条件则要求目标函数梯度与各约束梯度按乘子加权后平衡。对一般非凸问题，KKT通常是满足约束资格后的必要条件，不保证全局最优；对凸问题，在目标和不等式约束满足相应凸性、且存在合适约束资格时，KKT常可成为充分条件。验证时要检查符号约定、所有约束、梯度和互补残差，不能只看目标值。数值求解还需设置容差，并警惕退化约束、尺度差异和非光滑点。

**差距在哪**：浅层只会列出四个条件，深层还要说明它们的数学含义、约束资格、凸与非凸场景下的必要/充分性，以及如何用残差验证。

---

## Q：Slater 条件是什么？对凸优化有什么作用？

> 来源：[小红书广告交易算法日常实习面经](https://www.nowcoder.com/feed/main/detail/e91bea35822a44cda5192ea9c5efea0d)

**新手答**：“Slater 条件是指凸优化问题存在一个严格满足所有不等式约束、同时满足等式约束的可行点，它通常保证强对偶性成立。”

**高手答**：

Slater 条件针对凸优化：目标函数为凸函数，不等式约束函数为凸函数，等式约束为仿射函数，并且存在一点满足所有等式约束、所有不等式约束严格小于零。这个“严格可行点”排除了约束边界退化，通常可推出原问题与对偶问题的最优值相等，并使 KKT 条件成为最优性的可靠刻画。工程上应分别检查凸性、等式可行性和不等式余量，而不是只验证求解器返回了可行解。它是充分条件而非必要条件；若不满足，强对偶性仍可能成立，但不能仅凭 Slater 条件推出，需要结合约束资格条件、对偶间隙和残差进一步验证。

**差距在哪**：浅层回答只会背“严格可行点保证强对偶”，深层需要说明适用的凸性假设、KKT关系、验证方式及其只是充分条件。

---

## Q：Stackelberg 博弈和 Nash 博弈有什么区别？

> 来源：[小红书广告交易算法日常实习面经](https://www.nowcoder.com/feed/main/detail/e91bea35822a44cda5192ea9c5efea0d)

**新手答**：“Stackelberg 博弈有先行动的领导者和后响应的跟随者，而 Nash 博弈通常假设参与者同时选择策略并达到相互最优。”

**高手答**：

Nash 均衡通常把参与者视为同时决策：在其他人的策略固定时，任何一方单独改变都不能提高收益。Stackelberg 博弈则有明确的领导者与跟随者，领导者先选策略，跟随者观察后按自身最优响应，领导者再把该响应函数纳入优化，因此是“先承诺、后响应”的层级决策。实现时要先定义信息可见性、行动顺序、响应是否唯一，以及跟随者多解时采用乐观还是悲观选择；否则模型可能不适定。可用反向归纳、均衡残差和扰动实验验证结果。Stackelberg 可能带来先手优势，但依赖承诺可信、观测准确和响应求解稳定；Nash 更对称，却可能存在多个均衡或难以协调。

**差距在哪**：浅层回答只区分先后手，深层考察信息结构、反向归纳、多重响应、均衡验证和先手优势的适用边界。

---

## Q：随机傅里叶特征（RFF）的原理是什么？

> 来源：[九方智投 一面凉经](https://www.nowcoder.com/feed/main/detail/92efed84eb68493d82132e03b7e43ae0)

**新手答**：“RFF 用随机采样的傅里叶频率把核函数近似成有限维特征内积，从而用线性模型近似核方法。”

**高手答**：

随机傅里叶特征（RFF）利用平移不变核的傅里叶表示：从与目标核谱密度对应的分布中采样频率，再构造 cos(ωᵀx+b) 等随机特征，使有限维特征的内积近似原核函数。这样可把核回归或核分类转化为线性模型，降低保存核矩阵和重复计算核函数的成本。工程上要关注特征维度、频率采样、随机种子和输入归一化；维度过小会有较大近似方差，维度过大则增加训练和推理开销。应在独立验证集比较核值近似误差、任务指标和不同随机种子的稳定性，并与精确核方法或其他近似方法对照。RFF不保证在有限样本下保持原模型效果，尤其要警惕高维输入和分布漂移。

**差距在哪**：浅层回答只说“随机特征近似核”，深层还要解释频谱采样、计算权衡、方差来源以及如何验证近似和任务效果。

---

## Q：CLIP 的原理、训练方式和应用是什么？

> 来源：[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)

**新手答**：“CLIP 用图像编码器和文本编码器把匹配的图文映射到相近的向量空间，通过对比学习支持图文检索和零样本分类。”

**高手答**：

CLIP 使用图像编码器和文本编码器分别提取表示，再通过对比学习拉近配对图文、拉远批次中的非配对样本；训练时通常计算归一化向量的相似度矩阵和温度缩放的对比损失。推理时可把类别名称写成文本提示，与图像向量比较相似度，从而实现零样本分类，也可用于图文检索、筛选和多模态系统的初始化。其公开仓库说明了训练目标、编码器接口和零样本用法：[OpenAI CLIP Repository and Model Card](https://github.com/openai/CLIP)。工程上需固定预处理、提示模板和相似度校准，并在目标分布的独立数据上评估准确率、召回率、鲁棒性与偏差。CLIP 可能继承训练数据的噪声和分布偏差，对细粒度关系、计数和安全内容不一定可靠，不能把 Demo 的零样本结果直接当生产能力。

**差距在哪**：浅层回答只描述图文向量对齐，深层考察对比损失、负样本与提示推理、评估校准，以及数据偏差和生产边界。

---

## Q：长思维链与短思维链推理数据分别适合哪些任务？

> 来源：[阿里千问C端一面凉经-7.2](https://www.nowcoder.com/discuss/932006434923958272)

**新手答**：“长思维链更适合多步、复杂推理，短思维链更适合简单、明确且强调效率的任务。”

**高手答**：

长思维链数据适合需要多步分解、规划、计算、代码调试或约束检查的任务，能让模型学习中间决策结构，但数据成本高，也可能放大冗余、错误推理或不必要的敏感信息暴露。短思维链更适合分类、抽取、改写、简单问答和低延迟场景，训练与推理更省资源，但面对长依赖问题容易跳步。工程上不应只按长度选数据，而要按任务难度、可验证性和延迟预算分层；用独立答案正确率、过程一致性、拒答安全性、token成本和端到端延迟做对照评估，并保留人工抽检。

**差距在哪**：浅层只记住“复杂任务用长、简单任务用短”，深入回答还应说明数据噪声、推理成本、隐私风险与分层评估方法，考查的是训练数据和产品约束的结合。

---

## Q：Adam 和 Muon 优化器有什么区别？分别适合什么场景？

> 来源：[淘天集团 Agent算法 一面](https://www.nowcoder.com/discuss/931957859154132992)

**新手答**：“Adam按参数的一阶、二阶梯度统计自适应调整更新，Muon更强调对权重更新做正交化处理，通常需要按参数类型选择。”

**高手答**：

Adam为每个参数维护梯度的一阶矩和二阶矩，再进行自适应缩放，适用面广、实现成熟，代价是优化器状态占用显存，并依赖学习率、权重衰减等调参。Muon的核心是对部分权重更新做矩阵正交化，使更新方向具有不同的几何约束，更偏向适合矩阵形状明确的参数；它并非所有参数都直接使用，实际方案通常需要对嵌入、标量或其他不适配参数保留Adam等优化器。官方实现也说明了参数范围、辅助Adam和正交化细节，不能把Demo配置直接当成通用生产配方。[Muon Official Repository](https://github.com/KellerJordan/Muon) 选型时应在目标模型和硬件上对比收敛速度、最终质量、显存、吞吐及训练稳定性，并检查混合参数组、分布式实现和异常梯度。

**差距在哪**：浅层只描述“Adam自适应、Muon正交化”，深入回答还要覆盖参数适用范围、状态与显存成本、混合优化器配置及可复现实验，考查对优化机制和工程落地的理解。

---

## Q：SAC 相比其他强化学习算法有什么优势？什么场景适合使用？

> 来源：[小红书广告交易算法日常实习面经](https://www.nowcoder.com/feed/main/detail/e91bea35822a44cda5192ea9c5efea0d)

**新手答**：“SAC 通过最大化奖励和策略熵来鼓励探索，训练通常更稳定，适合连续动作控制和环境交互成本较高的任务。”

**高手答**：

SAC 是面向连续动作的最大熵、off-policy actor-critic 算法：除了最大化期望回报，还奖励策略保持一定熵，从而减少过早收敛并提升探索能力；经验可存入 replay buffer，样本复用率通常高于纯 on-policy 方法。它适合奖励较稀疏、动作连续、数据采集昂贵且允许随机策略的控制任务。代价是需要维护 actor、双 critic、目标网络和温度系数，超参数、奖励尺度及终止状态处理都会影响稳定性；离散动作或强安全约束场景未必合适。工程上应对比 TD3、PPO 等基线，固定评估环境，检查多随机种子的回报、成功率、Q 值过估计和策略熵，并通过消融自动温度调节与 replay 配置验证收益。

**差距在哪**：浅层只会说“熵促进探索、训练稳定”，深层还要说明 off-policy 机制、适用边界、额外组件、失败模式及如何用基线和多次实验验证。

---

## Q：Llama 1、Llama 2 与 Llama 3 在架构、训练数据和能力上有哪些演进？

> 来源：[字节多模态大模型面经一面](https://www.nowcoder.com/discuss/932594519835443200)

**新手答**：“Llama 1 奠定了基础架构，Llama 2 加强了数据、对齐和安全训练，Llama 3 则扩大了训练规模并改进了 tokenizer、能力和工具使用。”

**高手答**：

三代都以 decoder-only Transformer 为主，但重点逐步从“高效开放基础模型”转向更大规模数据训练和更成熟的后训练。Llama 1 建立了较小参数规模、较高质量数据与高效训练的路线；Llama 2 扩展预训练数据和上下文能力，并增加监督微调、偏好优化及安全评估，形成基础模型与聊天模型两类发布物，细节可参考 [Llama 2: Open Foundation and Fine-Tuned Chat Models](https://ai.meta.com/research/publications/llama-2-open-foundation-and-fine-tuned-chat-models/)。Llama 3 进一步改进 tokenizer、数据配比、指令后训练和工具调用，并覆盖更广任务；其架构、数据与评测应以 [The Llama 3 Herd of Models](https://ai.meta.com/research/publications/the-llama-3-herd-of-models) 为准。面试不能只背参数，需说明不同 tokenizer、上下文、训练数据和对齐策略会共同影响效果，并用同一评测集、提示模板和推理配置做公平比较。Llama 1 的设计背景可参考 [LLaMA: Open and Efficient Foundation Language Models](https://ai.meta.com/research/publications/llama-open-and-efficient-foundation-language-models/)。

**差距在哪**：浅层只罗列版本和参数变化，深层要区分架构、数据、预训练与后训练演进，并说明评测口径、能力提升来源和公平对比方法。

---

## Q：具身智能中如何统一建模 Observation 与 Action？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“通常把 Observation 表示为图像、状态和历史信息，把 Action 表示为机器人关节、末端位姿或速度等控制指令，并通过统一接口连接策略模型。”

**高手答**：

Observation 不只是图像，应建模为带时间戳的多模态状态：相机帧、关节位置与速度、末端位姿、任务指令及历史窗口，并明确坐标系、缺失值和时间同步。Action 则要区分离散技能与连续控制量，例如抓取、末端位姿增量或关节速度，同时定义单位、范围、频率、持续时间和停止语义。参考 [OpenVLA 官方实现](https://github.com/openvla/openvla)，图像预处理、动作归一化、相机视角和控制频率必须与具体模型匹配。工程上建议用版本化 schema、归一化/反归一化校验和离线回放验证接口，再做闭环仿真与受限实机测试；主要权衡是表示越丰富越有利于泛化，但同步、带宽、训练数据一致性和安全约束也更复杂。

**差距在哪**：浅层回答只列举输入输出类型；深入回答还应说明时空对齐、动作语义、归一化、控制频率、接口验证与安全权衡。

---

## Q：VLA 模型在真实机器人部署中有哪些工程挑战？如何解决？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“真实部署主要会遇到延迟、传感器噪声、仿真与现实差异以及动作不安全等问题，通常需要校准、限幅和充分测试。”

**高手答**：

真实机器人部署的难点包括观测分布变化、相机与机器人标定误差、推理和通信延迟、动作尺度或频率不匹配，以及碰撞、失控和恢复失败。参考 [OpenVLA 官方实现](https://github.com/openvla/openvla)，预处理、相机视角、动作归一化和控制频率不能脱离具体模型配置。工程上建议让策略输出经过独立的受限控制器再驱动执行器，增加速度/力/工作空间限幅、急停、超时和人工接管，并记录每次观测、动作、版本与环境状态；对失败动作采用可重试但有边界的恢复流程，避免重复执行造成损害。应先用离线回放、仿真和分级实机评测验证成功率、延迟、越界率及恢复率，再逐步放权。上述安全措施属于工程判断，不是模型或论文的安全保证；核心权衡是更强约束会降低灵活性，却能缩小不可控风险。

**差距在哪**：浅层回答只罗列延迟和 sim-to-real；深入回答要覆盖接口一致性、控制屏障、故障恢复、日志评测、分阶段放权及安全责任边界。

---

## Q：已有原始数据时，为什么仍需要使用 BERT 等预训练语言模型进行表示或微调？

> 来源：[高斯信息技术，ai开发工程师，一面](https://www.nowcoder.com/feed/main/detail/80a2ffb74adf42d9adec69ee3b7c73eb)

**新手答**：“原始数据只是任务样本，BERT提供经过大规模预训练的上下文表示，可以减少标注需求并提升下游任务效果。”

**高手答**：

原始数据集只说明拥有任务样本，不等于模型已经学会词义、句法、上下文依赖和领域迁移所需的表示。BERT先通过预训练获得可迁移的上下文编码，再用已有标注数据进行微调或作为表示提取器，通常能降低从随机初始化学习的难度；但它不是必然更好，数据规模、领域差异、序列长度、延迟、成本和隐私约束都可能使轻量模型或从头训练更合适。工程上应以严格划分的验证集和独立测试集比较基线，检查数据泄漏、类别不均衡、校准与线上分布漂移，而不是只看训练集指标。[BERT 论文](https://arxiv.org/abs/1810.04805)支持“预训练表示可迁移并用于下游微调”的具体范围；是否采用仍需通过任务评估决定。

**差距在哪**：浅层回答只强调“BERT更强”，面试官更关注预训练带来的迁移机制、任务适配成本、数据泄漏与计算约束，以及如何用基线实验验证收益。

---

## Q：Action Chunking 的原理及其在机器人策略学习中的应用是什么？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“Action chunking 是让策略一次预测一段连续动作，而不是每次只预测一个动作。”

**高手答**：

Action chunking 指策略在当前观测下，一次输出长度为 H 的连续动作片段，再按控制频率执行其中一部分，并滚动预测下一段。它能减少逐步决策的抖动、提高动作连贯性，也可能降低高频重规划开销。ACT 是采用条件 VAE 的一种具体实现，不能把所有 action chunking 都等同于 ACT；其项目说明也强调，片段长度与反馈频率存在取舍。[ACT 项目页](https://tonyzhaozh.github.io/aloha/) 关键工程约束包括控制延迟、执行中断、片段过长导致纠错变慢，以及多步预测误差累积。应在未见任务、扰动恢复、成功率、轨迹平滑度和端到端延迟上验证，并通过截断、重规划、动作限幅和安全停止处理失败状态。

**差距在哪**：浅层只描述“一次输出多个动作”，深层还要说明滚动执行、长度与反馈频率的权衡，以及如何评估误差累积和恢复能力。

---

## Q：Autoregressive Policy 与 Diffusion Policy 的原理、差异和适用场景是什么？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“Autoregressive Policy 按顺序生成动作，Diffusion Policy 通过多步去噪生成动作序列。”

**高手答**：

Autoregressive Policy 通常根据观测和已生成的动作，逐步预测后续动作；它天然适合建模时序依赖，但推理步骤多时会带来延迟，早期预测错误还可能传递到后续。Diffusion Policy 则从噪声动作序列开始，在条件观测引导下反复去噪，得到一段动作并用于滚动时域控制；项目资料指出这种机制可表示多峰动作分布。[Diffusion Policy 项目页](https://diffusion-policy.cs.columbia.edu/) 选型应同时看动作多样性、推理预算、控制频率、显存和数据规模，不能笼统断言扩散模型更好。工程上要用闭环成功率、扰动恢复、延迟抖动和安全约束验证，并测试噪声采样、动作越界和分布外观测下的失败模式。

**差距在哪**：浅层只说生成方式不同，深层要比较时序依赖、多峰分布、推理延迟、滚动控制和闭环失败验证，而不是把扩散等同于更优。

---

## Q：行为克隆（Behavior Cloning）的原理和训练方法是什么？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“Behavior Cloning 是把专家示范中的状态和动作作为监督数据，训练策略模仿专家。”

**高手答**：

Behavior Cloning（BC）把专家轨迹中的观测或状态作为输入、专家动作作为标签，直接用监督学习拟合策略，训练和实现都较简单。主要问题是分布偏移：策略一旦产生小误差，就可能进入专家数据未覆盖的状态，随后误差累积并导致失败。DAgger 的思路是让当前策略访问状态，再由专家为这些状态补充标签，从而逐步扩大训练分布；这不是说所有模仿学习都必须在线调用专家。[DAgger 论文](https://arxiv.org/abs/1011.0686) 工程上还要处理示范质量、动作噪声、类别或连续动作损失、数据去重和隐私边界。应按任务和扰动分层验证闭环成功率、恢复能力、分布外表现与安全违规，并用回放、人工接管或约束控制降低错误动作风险。

**差距在哪**：浅层只说“监督学习模仿专家”，深层要解释分布偏移和误差累积、DAgger 的数据收集机制，以及闭环评测和安全约束。

---

## Q：分布偏移（Distribution Shift）的类型、影响和应对方法是什么？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“分布偏移是指训练数据和模型实际使用时遇到的数据分布不一致，可能导致性能下降。”

**高手答**：

分布偏移指训练阶段与部署或评估阶段的输入、标签或输入到标签关系发生变化。常见类型包括协变量偏移（输入变了）、标签偏移（类别比例变了）和概念偏移（映射关系变了），也可能按时间、设备或用户群体产生。它会造成泛化下降、置信度失真和线上误差累积。以行为克隆为例，策略犯错会进入训练集未覆盖的状态，误差可能继续扩大；[DAgger 论文](https://arxiv.org/abs/1011.0686)讨论了该范围内的状态分布问题。工程上建议按场景切分数据，做时间切片、群体切片和漂移监控，并用回放或线上标注验证。重采样、加权、数据增强、领域适配或持续训练各有代价，需权衡标注成本、稳定性、泄漏风险与延迟。

**差距在哪**：浅层回答只会说“训练集和线上数据不同”，深入回答还应区分偏移类型、解释误差机制，并给出切分验证、监控和治理权衡。

---

## Q：Imitation Learning 与 Reinforcement Learning 有什么区别？分别适用于什么场景？

> 来源：[原力灵机具身智能算法工程师面经](https://www.nowcoder.com/discuss/939528346956726272)

**新手答**：“Imitation Learning 从专家示范中学习行为，Reinforcement Learning 通过与环境交互并依据奖励试错学习。”

**高手答**：

Imitation Learning（IL）的目标是拟合专家行为，通常利用状态—动作示范进行监督学习或逆向推断，适合已有可靠专家、探索代价高且希望快速复现策略的场景。Reinforcement Learning（RL）以最大化累计奖励为目标，可使用在线交互数据，也可从已有数据进行离线训练，适合奖励可定义、可安全模拟或需要超越示范的优化问题，但训练可能样本昂贵、不稳定且有探索风险。两者也可结合：先用示范预训练，再用奖励微调。工程上建议明确专家质量、奖励是否可被投机、环境模拟与安全约束，并分别用离线回放、反事实测试和受控线上评估验证。IL仍可能遭遇行为克隆的分布偏移；[DAgger 论文](https://arxiv.org/abs/1011.0686)在其讨论范围内通过策略访问状态并收集专家标签缓解这一问题，但不能据此推断所有IL都需要专家在线。

**差距在哪**：浅层回答只比较“示范学习”和“奖励试错”，深入回答还要说明数据与探索机制、适用边界、安全约束、评估方式及两者结合的代价。

---

## Q：梯度提升模型的基本原理、训练过程和常见应用是什么？

> 来源：[写面经攒人品来了](https://www.nowcoder.com/feed/main/detail/bf4fca22e8ed4731bc4fe45173d1abf5)

**新手答**：“梯度提升模型通过逐轮训练弱学习器，持续拟合前面模型的错误，最后把它们加权组合成强模型。”

**高手答**：

梯度提升模型是一类加法模型，通常以决策树为弱学习器，逐轮让新树拟合当前损失函数对预测结果的负梯度，再用较小学习率累加到已有模型中。训练流程包括初始化预测、计算残差或梯度、拟合新树、线搜索或缩放更新，并通过轮数、树深、学习率和子采样控制复杂度。它适合表格数据中的分类、回归和排序等任务，能处理非线性与特征交互，但对噪声、异常值和参数配置较敏感，训练过程也可能失去并行效率。工程上建议使用独立验证集或交叉验证做早停，检查特征泄漏、时间切分和类别不平衡，并以校准、分群指标和线上回放验证，而不只看总体准确率。与随机森林相比，它通常更偏向逐步降低训练损失，过拟合风险和调参成本也需单独管理。 负梯度与加法模型的推导可参考 [XGBoost 模型文档](https://xgboost.readthedocs.io/en/latest/tutorials/model.html)。

**差距在哪**：浅层回答只描述“不断拟合错误并叠加树”，深入回答还应说明梯度机制、正则化参数、损失与评估边界，以及与其他树模型的权衡。

---

## Q：持续新增翻译数据会让模型输出风格趋于一致还是扩散？如何分析和控制？

> 来源：[10.8号顺丰AI全栈一面](https://www.nowcoder.com/discuss/937690332462927872)

**新手答**：“新增翻译数据可能让风格更统一，也可能因来源和标注不一致而产生风格漂移。”

**高手答**：

持续加入翻译数据不会必然趋同或扩散，结果取决于数据分布、标注规范、采样权重和训练方式。若术语表、语气标签和译后编辑标准稳定，且新旧数据质量一致，模型可能收敛到更稳定的风格；若来源、领域、地区或译者偏好混杂，模型则可能出现风格漂移、术语冲突和长尾表达扩散。建议为样本保存领域、客户、语种、时间、风格标签和质量来源，去重并隔离低置信度或未经复核的数据，训练时控制旧数据回放比例。评估不能只看平均自动指标，应建立固定测试集和分领域盲评，分别检查术语一致性、正式度、忠实度和异常风格，并按数据版本做回归对比。可通过风格分类器或规则监测分布变化；统一风格提升一致性，但过度约束可能损失领域适配和表达自然度。

**差距在哪**：浅层只给出“可能统一也可能扩散”，深层要解释数据分布与训练机制，并用版本化数据、分层评估和风格监控控制漂移。

---

## Q：空洞卷积的原理、优势与适用场景是什么？

> 来源：[小米预测算法一面](https://www.nowcoder.com/feed/main/detail/f4e8f2bb1f254bc29b2e22d2b9dfadaa)

**新手答**：“空洞卷积通过在卷积核采样点之间加入间隔来扩大感受野，因此能在不明显增加参数的情况下获取更大范围的信息。”

**高手答**：

空洞卷积通过 dilation 拉开卷积核采样点的间距，在核大小不变时扩大感受野；有效核宽可表示为 d*(k-1)+1。根据 [PyTorch Conv2d 文档](https://docs.pytorch.org/docs/2.14/generated/torch.nn.Conv2d.html)，它通常扩大上下文而不是默认下采样，也不会增加同一卷积核的参数数量。它适合语义分割、时序或需要保留分辨率又要聚合远距离信息的任务。代价是高膨胀率可能产生栅格效应、遗漏局部细节，且不能据此宣称必然更快。工程上应在固定数据划分上比较精度、边界质量、显存和延迟，并通过多尺度或混合普通卷积缓解缺陷。

**差距在哪**：浅层回答只说“扩大感受野且参数少”，深层回答还应解释采样机制、分辨率边界、栅格效应、适用场景及实验验证。

---

## Q：如何根据学习率、训练 loss 与评估 loss 判断大模型训练是否异常？应如何调整学习率？

> 来源：[佰聆数据 助理AI应用开发工程师](https://www.nowcoder.com/feed/main/detail/3e95d47e9d4d40e09b1e5f2e8daf06c9)

**新手答**：“一般要同时观察训练和评估 loss，学习率过高时可降低学习率并增加 warmup。”

**高手答**：

不能仅凭一次训练 loss 上升、eval loss 下降就判定学习率过高；还要确认评估集、分词、有效 batch、梯度累积和日志口径一致。学习率过高常见信号是训练 loss 剧烈震荡或发散、梯度异常、验证指标恶化，过低则是收敛缓慢且长期无改善；训练 loss 降而 eval loss 升更像过拟合或分布差异。应结合滑动趋势、多个 checkpoint、固定评估集和生成样例判断。调整时可降低峰值学习率、延长 warmup、使用合理衰减、检查梯度裁剪与异常 batch，并从最近稳定 checkpoint 重跑；也要避免只调学习率掩盖数据或实现错误。每次改动应记录配置并做小规模对照实验，比较收敛稳定性、验证指标和最终任务质量。

**差距在哪**：浅层回答只会把 loss 异常归因于学习率并直接调小，深层考察曲线诊断、过拟合与数据问题区分、调度策略、checkpoint 回滚和可复现实验。

---

## Q：梯度累积是什么？为什么使用？如何实现？

> 来源：[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)

**新手答**：“梯度累积就是先对多个小批次分别反向传播、累加梯度，达到设定次数后再更新一次参数，从而模拟更大的 batch。”

**高手答**：

梯度累积把一个大批次拆成多个微批次：每个微批次执行 forward 和 backward，只累加梯度，累计到目标次数后再 optimizer.step() 并清空梯度。这样可在显存有限时扩大有效 batch，但必须按真实有效样本数或 token 数归一化 loss；尾部不足整步时不能机械使用固定累积次数。实现时还要处理 AMP 的 loss scaling、梯度裁剪以及 DDP 中不必要的梯度同步，避免缩放或通信错误。它不一定等价于真实大 batch，因为 BatchNorm、随机层、动态 padding 和数值舍入会改变路径。应验证参数更新次数、梯度范数、有效样本计数和单卡/多卡结果，并测试异常中断与尾批逻辑。[PyTorch 梯度累积示例](https://docs.pytorch.org/docs/2.14/notes/amp_examples.html#gradient-accumulation)

**差距在哪**：浅层回答只说明“省显存、累加后更新”，深入考察归一化、尾批、AMP、DDP同步及其与真实大批次不等价的边界。

---

## Q：Scaling Law（缩放定律）是什么？有哪些应用？

> 来源：[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)

**新手答**：“Scaling Law 是描述模型规模、训练数据和计算量变大时，模型损失通常如何变化的经验规律，可用于规划训练资源。”

**高手答**：

Scaling Law 是在特定数据分布、模型族、优化方法和训练设置下，观察损失随参数量、数据量或训练算力变化的经验关系。它可用于训练预算规划、模型与数据规模选型、外推预期损失，以及判断继续扩大模型还是补充数据更划算，但不是对所有能力和任务都成立的定律。[Scaling Laws 原论文](https://arxiv.org/abs/2001.08361)强调了这种条件性。固定算力下，参数量和训练 token 需要共同平衡；Chinchilla 相关工作说明不能把某个参数/token 比例当成所有任务、数据质量或部署成本下的万能最优方案。[Chinchilla 论文](https://arxiv.org/abs/2203.15556)工程上应在目标分布上拟合多组实验，并用独立验证集、下游任务和推理成本检验外推；数据污染、分布变化、上下文长度和架构变化都可能使规律失效。

**差距在哪**：浅层回答停留在“模型越大越好”的趋势描述，深入考察其经验性、适用条件、参数与数据的预算权衡及外推验证。

---

## Q：强化学习中的回报与贝尔曼方程是什么关系？

> 来源：[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)

**新手答**：“回报是未来奖励的折扣和，贝尔曼方程则把当前价值表示为当前奖励加上下一状态的折扣价值。”

**高手答**：

在 MDP 中，回报通常定义为从当前时刻开始的未来奖励折扣和：G_t=R_{t+1}+γR_{t+2}+…；价值函数是给定状态或状态动作条件下回报的期望。由于回报可拆成当前奖励加折扣后的下一时刻回报，得到贝尔曼期望方程：Vπ(s)=Eπ[r+γVπ(s')]，它描述固定策略下的递推关系；最优方程则把对动作的策略期望替换为 max。终止状态之后的价值应设为 0，γ 越小越重视近期奖励。[Spinning Up 强化学习基础](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)工程实现中可用采样回报估计价值、用 TD 误差检查更新方向，并在仿真或离线数据上验证策略；偏差、方差、终止标记错误和奖励尺度都会影响训练。最大化长期回报与探索、稳定性和安全约束之间也存在权衡。

**差距在哪**：浅层回答只背诵“奖励加折扣价值”，深入考察 MDP 假设、策略期望与最优 max 的区别、终止处理、TD 验证及训练偏差。

---

## Q：什么是马尔可夫决策过程（MDP）？下一状态为什么只依赖当前状态和动作？

> 来源：[10.13三一树根机器人强化学习算法面经](https://www.nowcoder.com/feed/main/detail/53d2967fbb8449e7a3589186a15c4df9)

**新手答**：“MDP 用状态、动作、转移概率和奖励描述决策过程，并假设下一状态只由当前状态和动作决定，而不需要完整历史。”

**高手答**：

MDP 是强化学习中描述序贯决策的模型，核心对象包括状态、动作、转移概率、奖励和折扣因子；策略依据状态选择动作，目标是最大化未来折扣奖励的期望。Markov 性不是说真实世界天然没有历史影响，而是假设当前状态已包含预测未来所需的信息，因此有 `P(s′∣历史,a)=P(s′∣s,a)`。若状态遗漏用户历史、隐藏库存或延迟观测，这个假设就会失效，需要扩展状态、维护信念状态或采用部分可观测模型。工程上要明确终止状态、奖励尺度和状态表示，防止奖励投机。可用轨迹统计诊断状态表征遗漏，但有限数据不能证明 Markov 假设，在模拟器或离线数据上做回测，并比较策略期望与最优 Bellman 备份；价值估计依赖数据分布，不能把离线相关性直接当因果效果。相关概念可参考 [Spinning Up 强化学习基础](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)。

**差距在哪**：浅层回答只背诵“只依赖当前状态”，深层回答会说明状态充分性假设、奖励与转移机制、部分可观测失效及离线验证方法。

---

## Q：贝叶斯公式如何用于后验概率推断？

> 来源：[slam算法面试记录](https://www.nowcoder.com/feed/main/detail/0fabde0c61b54c90af527c51d845437b)

**新手答**：“贝叶斯公式通过先验概率和观测证据，计算事件发生的后验概率。”

**高手答**：

贝叶斯公式用于把新证据纳入原有判断：`P(A∣B)=P(B∣A)P(A)/P(B)`，其中分母非零。A是待推断假设，B是观测到的证据；先验P(A)反映已有知识，似然 `P(B∣A)`表示假设成立时出现证据的可能性，后验 `P(A∣B)`则是更新后的判断。工程上要明确事件定义、证据来源和条件独立等建模假设，避免把相关性误当因果，也要注意先验偏差、数据漂移和概率校准。可用留出集或交叉验证检验预测概率，比较校准曲线、对数损失和实际命中情况；证据不足时应保留不确定性。它适合持续更新，但结果依赖模型与数据质量，不能替代业务规则或直接证明事实。

**差距在哪**：浅层只会套公式，面试官更关注事件定义、先验与似然的含义、建模假设、概率校准及不确定性边界。

---

## Q：语音识别漏词时，如何检测并补全关键内容？编辑系统为什么需要支持插入操作？

> 来源：[10.12字节推荐算法实习](https://www.nowcoder.com/feed/main/detail/b1c21204dc174dab82206bb3a2f94902)

**新手答**：“插入操作可以补回识别结果中缺失的词，但补全必须有音频证据或人工确认，不能只靠模型猜测。”

**高手答**：

编辑系统支持插入，是因为 ASR 错误不只有替换或删除，也可能在词、短语或句子之间出现漏识别；没有插入标签，系统无法表达“原文本中缺少内容”这一编辑目标。实现上可把插入建模为字符或词间隙预测、APPEND 等标签，也可采用候选生成后再排序的流程；相关编辑标签模型并不天然排斥插入，[GECToR 论文](https://arxiv.org/abs/2005.12592)可作为设计参考。处理漏词时应优先回溯音频、时间戳、声学置信度和上下文候选，再由模型提出有限候选，低置信度交给人工确认。必须保留原文、修改记录和证据定位，防止语言模型凭上下文臆造事实。评估应分别统计漏词召回、误插入、关键实体准确率和人工确认率，并覆盖噪声、口音、重叠说话等场景。

**差距在哪**：浅层只会说“增加插入标签”，面试官更关注插入的表示方式、音频证据链、误插入风险、人工兜底和可量化评估。

---

## Q：同层神经元采用相同权重初始化时，为什么会产生对称性？会影响训练的哪些能力？

> 来源：[卓望 人工智能工程师 AI 面试](https://www.nowcoder.com/discuss/948185029677477888)

**新手答**：“相同初始化会让神经元学到一样的东西，所以通常要随机初始化。”

**高手答**：

要区分隐藏层权重与偏置，不能说所有参数都禁止置零。同层神经元若具有相同输入、相同激活及对称的连接参数，就会输出相同表示；确定性训练下相应梯度也相同，更新后仍难以分工，相当于多个神经元重复计算，网络宽度的表达能力没有得到利用。[《Deep Learning》初始化章节](https://www.deeplearningbook.org/contents/optimization.html)据此解释随机权重的作用。

全一权重也不能打破这种对称，还可能改变激活和梯度尺度。实际应结合激活函数与fan-in/fan-out选择初始化，而不是随便加大随机数。偏置常可相同或为零；[LoRA原论文](https://arxiv.org/html/2106.09685v2)以A随机、B置零保持初始增量为零，不能套用隐藏层全同权重的结论。验证时可在小网络中比较各单元激活、梯度及训练损失，并用多随机种子排除偶然性；“随机”只解决对称性的一部分，不保证训练必然收敛。

**差距在哪**：关键是说清相同表示和梯度为何持续，而不是背“零初始化不好”；还要限定权重、网络对称条件及合法的零初始化例外。

---

## Q：DQN 的核心机制是什么？Q-learning、经验回放和目标网络如何协同？

> 来源：[中兴 GPU 算子开发技术面试](https://www.nowcoder.com/feed/main/detail/634456784b3347c395dfac00bc24c0a5)

**新手答**：“DQN用神经网络估计动作价值，再通过回放和目标网络让训练更稳定。”

**高手答**：

DQN用Q网络估计状态下各离散动作的长期折扣回报，行为策略通常通过ε-greedy兼顾探索与利用。交互得到的(s,a,r,s′,done)进入经验池；训练随机采样小批次，让当前Q(s,a)接近r+γmaxₐ′Q_target(s′,a′)，终止状态不再加后续价值。随机回放降低连续样本相关性并提高数据复用，目标网络暂时固定或缓慢更新，缓解训练目标随当前网络一起剧烈变化，具体实现见[PyTorch DQN教程](https://docs.pytorch.org/tutorials/intermediate/reinforcement_q_learning.html)。

三者职责不同：Q-learning给出自举更新目标，回放管理数据分布，目标网络控制目标漂移。它们并不保证稳定，仍可能有过估计、稀疏奖励和分布偏移；应比较多种子回报、TD误差、Q值尺度与探索率，并做关闭回放或目标网络的消融。基本DQN适合可枚举的离散动作，连续动作不能直接照搬max枚举。

**差距在哪**：要把目标公式、终止处理和三个组件的职责串起来，并知道稳定技巧不能消除所有值函数估计风险。

---

## Q：召回与推荐中如何区分用户标签权重、正负偏好和硬约束？

> 来源：[阿里健康 Agent 算法工程师实习一面](https://www.nowcoder.com/feed/main/detail/4543b76d09404ce7aa4530f448fb7715)

**新手答**：“先分清必须满足的条件和可以排序权衡的偏好，不能把所有标签都简单乘一个权重。”

**高手答**：

标签至少分成资格硬约束、正向软偏好和负向软偏好，并保留来源、时间、置信度与用户是否明确确认。“想做保姆”可限定候选职业，“不接受夜班”若是明确底线，应在召回过滤或资格校验中排除夜班岗位；若只是“尽量少夜班”，才进入排序惩罚。不能只给夜班负分，因为其它高分可能抵消惩罚，让不合格结果重新出现。

可先生成可解释的约束对象，再做候选过滤与软偏好打分，融合后重新校验硬约束。[TensorFlow Recommenders排除接口](https://www.tensorflow.org/recommenders/api_docs/python/tfrs/layers/factorized_top_k/ScaNN)展示按ID排除候选的具体能力，但业务条件识别和上述流程是工程设计，并非该API自动保证。权重可由数据学习，也可配置；冲突、缺失或候选为空时应澄清或解释无结果，不擅自放宽底线。验证分别统计硬约束违规率、可召回覆盖、偏好满足度与排序收益，并测试否定、双重否定及过期画像，避免把标签置信度误当业务偏好强度。

**差距在哪**：核心差异是可行集合与集合内排序；硬约束不能被其它分数抵消，负偏好也不都等于硬排除。

---

## Q：Leader-Follower 规划与执行模型如何联合或交替训练？

> 来源：[阿里健康 Agent 算法工程师实习一面](https://www.nowcoder.com/feed/main/detail/4543b76d09404ce7aa4530f448fb7715)

**新手答**：“可以联合训练，也可以冻结一方交替训练，关键是明确接口、目标和对照实验。”

**高手答**：

这里没有统一标准流程，先定义Leader输出的计划格式、Follower接收的信息，以及最终成功率、成本和各自训练目标。若计划是离散文本或动作，不能默认最终loss能直接反传穿过计划选择；需要说明使用监督轨迹、策略梯度或其它具体训练机制。先分别建立规划与执行基线，再讨论联合优化，避免两个模型同时变化后无法归因。

一种可检验的工程方案是先固定Leader训练Follower，使执行接口稳定；随后冻结Follower，用可验证执行反馈改进Leader，定期重采样轨迹，再比较联合更新与交替更新。冻结要控制实际梯度和优化器参数，[PyTorch文档](https://docs.pytorch.org/docs/stable/notes/autograd.html)明确eval模式本身不关闭梯度。实验统一数据、调用预算、初始化和评测集，比较计划有效率、端到端成功率、错误恢复与成本，并做只训练一方的消融。交替训练可能减少目标漂移，也可能让对方过时；最终以跨场景验证决定，而非宣称交替天然更稳定。

**差距在哪**：要解释离散接口、目标和冻结边界，并用可归因实验比较方案；不能把“联合/交替”当固定算法答案。

---

## Q：TTS 模型的架构、训练与推理流程是什么？

> 来源：[昆仑万维 多模态算法面试](https://www.nowcoder.com/feed/main/detail/2b41f626926d4284bf98a5973eabc1ca)

**新手答**：“TTS把文本转换成语音，但不同模型可能先预测声学特征再合成，也可能端到端生成波形。”

**高手答**：

先确定模型路线，不能给所有TTS套一条固定管线。传统两阶段系统可把文本规范化、音素等表示映射为声学特征，再由声码器生成波形；[Tacotron原论文](https://arxiv.org/abs/1703.10135)是从字符预测频谱并重建波形的具体方案。[VITS论文](https://arxiv.org/abs/2106.06103)则结合条件变分建模、流、时长预测和对抗训练，采用并行端到端合成，说明声学模型与波形模块可以联合训练。

不论路线，都要明确文本/音频配对、采样率、分句、说话人授权及训练测试隔离，再按目标选择重建、对齐或其它适用损失，而不是堆同一组loss。推理需处理数字、缩写、发音、韵律、音色与流式分块；流式低延迟不等于整段语音一定自然。工程评估同时看可懂度、漏读误读、音色一致性、主观听测和首包/持续生成延迟，并按语言、长句及噪声分桶。论文指标只属于其数据与设置，不能作为新业务的质量保证。

**差距在哪**：要先说明具体架构和训练目标，再连接数据、推理与听测；把所有TTS都说成文本加某个声码器会遗漏路线差异。

---

## Q：DCN-V2 的网络结构与特征交叉机制是什么？

> 来源：[阿里健康 Agent 算法工程师实习一面](https://www.nowcoder.com/feed/main/detail/4543b76d09404ce7aa4530f448fb7715)

**新手答**：“DCN-V2用显式交叉层学习特征组合，并可与深层网络结合用于推荐排序。”

**高手答**：

DCN-V2的基础交叉层是xₗ₊₁=x₀⊙(Wₗxₗ+bₗ)+xₗ：先对当前表示做矩阵变换，再与原始输入x₀逐元素相乘，最后加残差。[原论文第3.2节](https://arxiv.org/html/2008.13535v2#S3.SS2)给出这一计算，因此不能说它只把两个向量点积成一个分数。按坐标展开，x₀ᵢ会乘上不同特征的加权和，显式引入交互；矩阵参数比原始DCN的向量形式有更强表达能力。

Cross与Deep可串联或并联，取舍依赖数据，而非固定哪种最好。多层基础Cross可提高显式多项式交叉阶数，但不保证所有有用关系都被学到。论文还用低秩分解及门控低秩专家控制成本，它们是变体，不是每个实现都必须有MoE，更不能与多任务MMoE混同。工程上应比较无Cross、不同层数/秩和组合方式的离线指标、延迟、参数量，再以线上实验验证收益，并检查训练服务特征一致性。

**差距在哪**：要写出矩阵变换、逐元素乘和残差的角色，再说明低秩及Deep组合的取舍；只说“显式特征交叉”还不够。

---

## Q：RQ-Kmeans 与普通 K-means 的原理、参数选择和码本设计是什么？

> 来源：[10.28字节搜索大模型一面凉经](https://www.nowcoder.com/feed/main/detail/f3991feac126477cb244984b8ea09d94)

**新手答**：“普通 K-means 只用一个码本表示向量；RQ-Kmeans 会逐级量化残差，用多个码本叠加逼近原向量。K 和码本大小应通过验证集比较召回、重构误差、内存、编码速度和查询延迟。”

**高手答**：

普通 K-means 在原向量上学习一个大小为 K 的码本，每个向量只选一个中心；RQ-Kmeans 先用第一组码本近似向量，再对残差聚类，后续码本继续量化残差，最终用多个码字的组合表示向量。这样在相近存储预算下可以获得更细的组合表达，但编码涉及逐级搜索，误差会受早期码本和各阶段训练分布影响；Faiss 将残差量化描述为连续细化残差并使用多个码本。[Faiss Additive Quantizers](https://github.com/facebookresearch/faiss/wiki/Additive-quantizers)

K 不应只凭经验固定。先按向量维度、数据规模、候选码长、内存上限和查询延迟列出配置，在独立训练/验证划分上比较重构误差、余弦或内积误差，以及最终 ANN 的 Recall@k、nDCG、延迟、吞吐和索引大小。RQ 中可分别测试阶段数 M 与每阶段 K；码本组合数虽可快速增长，但训练、编码和搜索成本也会上升，且过大的 K 可能导致训练不稳定或收益递减。最终应以真实查询集和端到端召回为主，并检查不同数据簇、长尾向量和分布漂移，而不是只看聚类目标值。

**差距在哪**：浅答说明了残差逐级量化和基本评估，但没有解释多阶段误差、训练验证划分及内存、延迟与召回之间的选择。

## Q：如何训练小学英语问答模型，让拓展内容不超出指定年级？

> 来源：[天娱数科算法工程师一面](https://www.nowcoder.com/feed/main/detail/f2c669157ef04a088d4b384798106a4f)

**新手答**：“在系统提示词里要求模型回答得简单一点。”

**高手答**：

把年级要求拆成词表、语法点、先修知识和例句复杂度。为同一问题制作基础版、允许的拓展版和明显越级的反例；标注具体越界处。训练时显式输入目标年级和上限，先监督学习合格示例，再用内容同样正确但难度不同的成对样本学习偏好。

按知识点和教材章节划分留出集，避免同一道题换词泄漏。分开测答案正确率、超纲率、必要术语解释率与教师抽评。不能靠惩罚长句把模型训成一律拒答；推理时优先检索允许范围内的材料，无法降级解释时提示需要教师帮助。

**差距在哪**：难度控制需要可标注的边界和反例，不能拿字数替代学习目标。

---

## Q：DeepFM 如何同时学习低阶和高阶特征交互？

> 来源：[百度推荐算法日常实习面试](https://www.nowcoder.com/discuss/953259010898079744)

**新手答**：“把 FM 和深度网络的预测做平均。”

**高手答**：

[DeepFM 论文](https://arxiv.org/abs/1703.04247)让两条分支共享特征嵌入。FM 用一次项和特征嵌入的两两内积刻画低阶交互，深度分支拼接各字段的嵌入，经非线性网络学习更复杂的组合；两路输出相加后经 sigmoid 得到点击概率估计。

例如用户兴趣和品类的组合可以走二阶项，兴趣、时段和设备的联合影响交给深度分支。用同一时间切分分别去掉两条分支，除排序指标外检查概率校准和推理开销。共享参数省去了两套表示，也可能让两路梯度相互牵制。

**差距在哪**：说清共享什么、在哪里融合，再说明怎样证明两条分支都有贡献。

---

## Q：轨迹偏好优化中怎样比较两条轨迹？模仿学习和强化学习如何衔接？

> 来源：[卓驭实习一面](https://www.nowcoder.com/feed/main/detail/6c1f9e3f8d2145f2b8e028eeec0967ab)

**新手答**：“先模仿好轨迹，再用奖励选得分高的。”

**高手答**：

只有起点、目标和环境约束可比时才做配对。先剔除违反硬约束的候选，再评价完成度、平滑性和代价；差距落在标注噪声内就记为难分。记录偏好理由，避免仅凭最后一个位置判断整条路径。

可先用示范学习建立能完成任务的基线，再用成对偏好或可验证奖励改进。二者不必固定串联。离线比较偏好一致率，闭环测试加入扰动和长尾场景，检查失败率、最差分组和代价，防止模型靠不前进换取低风险分。

**差距在哪**：要分别证明排序可信、训练有效，以及闭环行为没有退化。

---

## 这类题的答题模式

训练与数据题的核心是**全链路思维**：

```text
1. 数据质量 > 数据数量——"不真实"比"不够"更致命
2. 训练集不只要正样本——负样本和边界样本决定线上表现
3. 微调方法按场景选——不是"哪个好"，而是"什么场景用哪个"
4. 对齐方法看数据形态——PPO/DPO/GRPO 的核心差异在数据需求
```

下一篇建议继续看：

- [AI 代码分析与测试：覆盖率、插桩、代码过滤](../11-ai-code-testing/index.html)
