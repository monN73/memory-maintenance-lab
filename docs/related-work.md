# Agent 上下文与外部记忆冲突：相关工作与研究定位

本页为工作区根目录调研的仓库内快照，调研截至 2026 年 12 月 1 日。论文发表状态按会议正式页面或作者公开说明标注，工业实现以官方文档、公开参考代码和上游议题为依据。

## 目前的研究设想

第一阶段研究有限 context 预算下如何留存和读出记忆。下一阶段想继续追问：**当 Agent 自己的 context 和外部 memory 各自保存、更新和读出信息时，冲突会在哪里出现，又该由谁协调？** 外部记忆可能返回正确值、旧值、错误值、多个候选或空结果。近期原文和压缩摘要也可能各自带着过期或不完整的信息，因此不同来源的有效性需要结合具体查询判断。

当前在讨论两个可能衔接的工作。一是做 benchmark，观察 context 内部和 context 与外部记忆之间的冲突及其影响。二是探索一个协调组件，在最终组装请求时处理版本、来源和有限的 token 空间。这个组件的职责边界、部署位置和是否值得独立实现，都还需要实验来判断。

## Gemini 初筛的五项相关工作

| 工作 | 已核实的范围 | 对本项目的用途 |
| --- | --- | --- |
| **MemoryAgentBench**，ICLR 2026 | 在增量多轮交互中评测记忆。最新版把第四项能力称为 **Selective Forgetting**，其中包含处理已被后续事实取代的信息。论文报告了常规 RAG 在多跳更新任务上的困难。引用 CR 标签时应说明所用版本。 | 作为事实更新基线，借用固定证据序列和可确定判分的更新题。 [ICLR 论文](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html) · [最新版](https://arxiv.org/html/2507.05257v4) |
| **AgentMemBench**，预印本 | 比较窗口 ICW、外部键值 EKV、情景图 GEM、摘要 CBS、Web 增强 WAM 五种配置。覆盖 LoCoMo、MultiDoc2Dial 和 MSC，报告检索、答案质量、内存占用和延迟。 | 与第一阶段的策略比较最接近，可用于讨论策略和成本。 [论文](https://arxiv.org/abs/2608.00009) |
| **Mem2ActBench**，预印本 | 用 400 个工具任务评测能否主动利用长期记忆选择工具和填充参数。其一致性建模主要用于构建数据与处理事实演化。 | 将“回答用了正确值”扩展到“工具实际收到了正确参数”。 [论文](https://arxiv.org/abs/2601.19935) |
| **TANGLE**，预印本 | 541 个实例测范围差异、行为反复、来源矛盾等造成的不可消解冲突，并区分整理好的记忆与端到端抽取两条路线。 | 为澄清和保留分歧提供对照，避免把不同范围都当成同键覆盖。 [论文](https://arxiv.org/abs/2608.13921) |
| **Epistemic Parity**，作者标注为 NeurIPS 2026 Verify-Agents Workshop | 在同一 context 注入情景记忆和程序性技能，比较位置和显式优先级。位置效应因冲突类型而异。静默裁决指未披露分歧，采用的值是否正确需另行判定。 | 作为最终 prompt 跨源冲突的直接对照，借用位置互换、优先级指令和结构化判分。 [论文](https://arxiv.org/abs/2610.33128) |

## 更直接的科研进展

| 研究边界 | 已有结果 | 与拟开展实验的关系 |
| --- | --- | --- |
| **上下文内的旧值误用** | CICM 在受控对话和 Agent 日志中观察到正确更新仍在输入中时，模型可能采用旧值。 | “正确值单独出现”和“新旧同窗”是机制复核。下一阶段需要能追踪证据来自哪个运行时组件。 [When Context Changes](https://arxiv.org/abs/2609.38866) |
| **外部记忆召回冲突** | MemConflict 比较时间有效性、事实正确性和条件适用性。StaleBench 显示首条结果一致时，后续过期候选仍可能改变回答。Supersede 在 LongMemEval 上研究自维护记忆的知识更新差距。 | 固定正确的外部召回结果，改变摘要和近期原文，才能识别检索之后额外产生的干扰。 [MemConflict](https://arxiv.org/abs/2605.20926) · [StaleBench](https://arxiv.org/abs/2611.19752) · [Supersede](https://arxiv.org/abs/2606.27472) |
| **Agent 运行时的过期观察** | Concord 把工具观察绑定到可变来源，发现变化后可在复用前刷新、标注或抑制。 | 来源绑定及刷新是强基线。重点比较对话摘要、近期原文和外部记忆同时存在时的表现。 [Concord](https://arxiv.org/abs/2610.05281) |
| **记忆服务的读一致性** | *Read Boundaries* 在 Hindsight 和 Cognee 中观察到一次召回可能混用不同版本，评估了数据库快照、锁和版本校验。 | 将后端快照一致性作为控制条件，再观察已进入或派生自旧 context 的内容。 [Read Boundaries](https://arxiv.org/abs/2611.19264) |
| **真实任务里的反复压缩** | 微软的 CompactionBench 在可执行长程任务中评估反复 compaction。 | 提供原生压缩的评测先例。可进一步追踪一次压缩如何改变旧值在最终请求中的可见性。 [CompactionBench](https://www.microsoft.com/en-us/research/publication/benchmarking-long-horizon-agent-context-compaction-with-compactionbench/) |
| **派生记忆的失效与修复** | PACMI 依据来源和依赖传播失效，并保留历史证据。*Memory Descendant Repair* 区分历史依赖和更新后实际需要修复的结论。*Source-Judged Compaction* 在摘要条目粒度剔除缺乏来源支持的内容。 | 来源追踪、依赖失效和摘要条目过滤都有先例。本项目重点验证真实 Agent 的原生摘要如何在召回正确时重新引入旧值，以及不同干预粒度的收益与代价。 [PACMI](https://arxiv.org/abs/2610.05732) · [Memory Descendant Repair](https://arxiv.org/abs/2611.35443) · [Source-Judged Compaction](https://arxiv.org/abs/2610.20927) |

## 工业界进展

**Oracle 是最接近的架构与机制先例。** Oracle Agent Memory 的技术报告覆盖数据库原生记忆、生命周期、作用域与检索。公开的 Context Assembly Notebook 进一步展示了一个具体案例：数据库里的事实已纠正，但旧回答和旧摘要仍会参与组装。参考实现对候选做作用域和有效期检查、去重、事实优先级与预算控制，并记录来源、数据库快照和请求哈希。其公开材料核验了请求回放，本次调研未在该材料中找到针对 Hermes 原生压缩、固定召回结果的配对评测。 [Oracle Agent Memory 技术报告](https://arxiv.org/abs/2607.13157) · [Context Assembly 与配套 Notebook](https://blogs.oracle.com/developers/context-assembly-for-multi-tenant-agent-memory-budgets-selection-and-tool-calls-with-mcp)

**Hermes 提供了实际运行时问题和接入点。** 上游议题描述近期原文、压缩摘要、内置记忆和外部召回各自进入请求，却缺少统一的版本仲裁。第三方也已将 MemConflict 接到 Hermes 比较不同 provider。下一步可固定 provider，直接观察原生压缩和最终组装的影响。 [Hermes 上游议题 #99573](https://github.com/NousResearch/hermes-agent/issues/99573) · [Hermes MemConflict 评测](https://github.com/EngTurtle/hermes-memconflict)

**Graphiti、Letta 和 Redis 提供不同层的现成参照。** Graphiti 用时间知识图谱维护当前与历史关系。Letta 将记忆文件放进 Git-backed context repositories。Redis 提供会话与长期记忆分层，以及后台摘要和抽取。 [Zep/Graphiti](https://arxiv.org/abs/2501.13956) · [Letta Context Repositories](https://letta.one/blog/context-repositories/) · [Redis Agent Memory 官方文档](https://redis.io/docs/latest/develop/ai/context-engine/agent-memory/overview/)

**OpenViking 是可直接接入 Hermes 的外部记忆与检索基线。** 它用文件系统式 URI 管理 Memory、知识资源和 Skills，按 L0 摘要、L1 概览和 L2 原文分层读取。会话提交可基于已有记忆创建、合并、编辑或删除条目，也有独立的记忆整理能力。Hermes 插件支持从会话抽取记忆并在后续会话召回。L0/L1/L2 表示内容粒度。查阅的资料未显示插件会统一仲裁 Hermes 原生压缩摘要、近期原文与 OpenViking 召回中同一事实的新旧版本。可固定插件和召回结果，在相同预算下对比原生组装与版本协调后的组装。 [OpenViking](https://github.com/volcengine/OpenViking) · [会话记忆机制](https://github.com/volcengine/OpenViking/blob/main/docs/en/concepts/08-session.md) · [记忆整理](https://docs.openviking.net/en/context-compilation/06-memory-consolidation) · [Hermes 插件](https://github.com/volcengine/OpenViking/blob/main/examples/hermes-plugin/README.md)

**Hermes 历史重放与前缀缓存。** 本地源码核查表明，部分请求路径会重放历史 `api_content`，使以前召回的内容随历史消息再次进入模型。它既可能是旧值的注入路径，也参与维持前缀稳定。CompactionBench 评估过压缩与前缀复用的关系。本项目仍需分别测量改动位置与实际缓存 token，才能评价屏蔽旧摘要或 sidecar 的开销。 [Hermes 接入记录](https://github.com/NousResearch/hermes-agent/issues/99573) · [CompactionBench](https://www.microsoft.com/en-us/research/publication/benchmarking-long-horizon-agent-context-compaction-with-compactionbench/)

## 冲突方向讨论纪要

### 冲突从哪里来

以地址 A 更新为 B 为例。问“现在寄哪里”时，B 是适用值。问“上个月寄哪里”时，A 仍可能是适用值。如果 A 和 B 分别属于工作和家庭，两者也可以同时有效。这里讨论的冲突取决于本次查询的时间、范围和来源。

| 层次 | 讨论过的情况 |
| --- | --- |
| **外部记忆内部** | 库里同时保留 A、B，抽取、版本标记或排序可能出错。即使接口只返回一个值，也可能选中 A。 |
| **Agent context 内部** | 原生压缩摘要仍写 A，近期原文已经说 B。也可能是摘要提前写出尚未生效的计划，而近期对话仍在描述当前状态。 |
| **Context 与外部记忆之间** | 近期原文提供 B，外部召回仍是 A。反过来，外部召回提供 B，原生摘要仍是 A。两侧还可能同时缺失当前值，或分别提供不同时间、范围的有效证据。 |

最初使用 **DB buffer pool** 来类比两层的关系：外部记忆负责持久化，Agent context 像运行时手头正在使用的一组内容，更新可能没有同步过来。讨论中又引入了**物化视图**的类比来解释摘要：摘要是有损派生内容，一条来源变化可能只让其中一部分失效。两种类比分别帮助讨论分层、资源管理与派生内容的失效问题。

### 在考虑怎样测

- **真实链路观察。** 可以让 Hermes 使用原生压缩和真实外部召回，记录近期原文、摘要、召回候选、最终 prompt 和回答，观察两侧分别何时提供新值、旧值、错误值或缺失证据。保留无冲突场景，方便理解发生频率。
- **受控回放。** 可以用同一事实轨迹改变新旧值所在的来源，分别比较“context 更新、召回滞后”和“召回更新、context 滞后”。**固定外部召回正确只是其中一个对照**，目的是观察正确召回之后还能产生多少组装干扰。也可以固定 context 的适用证据，反向观察旧召回带来的干扰。
- **比较可能的处理方式。** 目前讨论过原生拼接、时间与来源标注、按版本过滤、整段摘要失效和仅处理确认失效的陈述。可结合当前查询、历史查询、范围不同或需要澄清的场景，看它们是否会误用旧值或误删有效证据。哪些条件进入正式 benchmark，以及对照、数据和指标如何冻结，仍待确定。

第一阶段的 Plan A/B 提供了冻结快照、共同检查点、最终请求核验和同轮干预，可以继续用来追踪证据在何处变化。 第一阶段修订版 PPT 位于外层工作区，文件名为 `memory_maintenance_report_revised.pptx`。实验协议见 [research-protocol.md](research-protocol.md)。

### 协调组件可能放在哪里

原始设想是把**外部记忆看成类似数据库存储引擎的持久化组件**，上面有一层负责 context 和外部记忆之间的版本管理或资源分配。后续讨论发现，协调逻辑也可以实现在记忆系统内部。若记忆系统只收到查询并返回召回候选，它主要能处理自己看到的数据。若 Agent 把近期原文、摘要、查询和预算一并交给记忆系统，且采用返回的组装结果，它就有机会协调两侧证据。同样的职责也可以实现在 Agent 的组装点或独立组件里。

实现位置是开放选择。还在讨论的是，版本和来源标签能覆盖多少冲突，哪些情况需要处理摘要里的单条陈述，以及在证据不足时是否应保留分歧或澄清。Oracle 的公开组装示例和 OpenViking 的 Hermes 接入分别可作为组装机制和外部记忆接入的参照。 [Oracle Context Assembly](https://blogs.oracle.com/developers/context-assembly-for-multi-tenant-agent-memory-budgets-selection-and-tool-calls-with-mcp) · [OpenViking Hermes 插件](https://github.com/volcengine/OpenViking/blob/main/examples/hermes-plugin/README.md)

Phase 2 计划、接入与指标见 [roadmap.md](roadmap.md)、[agent-integration.md](agent-integration.md) 和 [evaluation.md](evaluation.md)。
