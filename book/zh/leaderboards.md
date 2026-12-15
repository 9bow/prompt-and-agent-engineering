<details markdown="1" open>
<summary>选择模型</summary>

- [Artificial Analysis · Models][artificial-analysis-models] - 比较模型的质量、费用和速度，选出值得用自己的数据测试的候选模型。
- [Text Arena][text-arena] - 在不知道模型身份的情况下，参与者更喜欢哪种回答？注意票数和评分区间。
- [Stanford HELM Capabilities][stanford-helm-capabilities] - 按场景比较结果。打开每条提示词，查看模型在具体场景中的得分。
- [LiveBench][livebench] - 比较模型在实际任务中的表现，例如修复后的代码或生成的报告。记得核对使用的是哪一版任务集。
- [Epoch Capabilities Index][epoch-capabilities-index] - 查看模型在多项测试中的综合表现如何变化，留意相邻分数的差异是否足以区分模型。
- [Vals Index][vals-index] - 比较执行专业任务时的准确率、成本和耗时。可以按任务类别查看结果。

</details>

<details markdown="1" open>
<summary>编程与代码仓库任务</summary>

- [Artificial Analysis · Coding Agents][artificial-analysis-coding-agents] - 比较同一个模型在不同智能体客户端中完成任务的表现。表中列出了每项任务的费用。
- [SWE-bench][swe-bench] - 源自真实仓库的任务有多少成功完成？打开 Bash Only，可在相同条件下比较模型。
- [SWE-Bench Pro V2][swe-bench-pro] - 这套公开的仓库任务集会更新，评分流程统一。与以往成绩比较前，先核对任务集的版本。
- [SWE-bench-Live][swe-bench-live] - 查看智能体对 GitHub 问题的修复效果。比较前请确认每个智能体使用的任务样本。
- [Terminal-Bench][terminal-bench] - 哪种模型与智能体的组合能在终端里完成任务并通过验证？代价是多少？
- [LiveCodeBench][livecodebench] - 按难度比较模型首次尝试就能解出的编程题。
- [Aider Polyglot][aider-polyglot] - 查看模型通过 Aider 修改代码的表现。练习涵盖六种语言，包括 Python、Go 和 Rust。
- [WebDev Arena][webdev-arena] - 看看用户更喜欢两个生成的网页界面中的哪一个。

</details>

<details markdown="1" open>
<summary>智能体与工具</summary>

- [Berkeley Function Calling Leaderboard][berkeley-function-calling-leaderboard] - 模型能否选对函数并传入正确的参数？单次调用与多轮对话分别评分。
- [MCP Atlas][mcp-atlas] - 查看模型如何选择并组合多个 MCP 服务器提供的工具。
- [τ-bench][tau-bench] - 客服智能体能否问清客户的需求，调用合适的 API，并遵守服务规则？
- [OSWorld][osworld] - 比较智能体通过桌面和应用界面完成任务的表现。
- [WebArena][webarena] - 比较智能体在浏览器中执行可复现任务时的操作，例如在网店中完成一项任务。
- [METR · Time Horizons][metr-time-horizons] - 这是一份历史测量记录。智能体有 50% 或 80% 的概率完成的任务，通常要花多长时间？这里的时长按人完成同一任务所需的时间计算。查看测量日期和参测模型。

</details>

<details markdown="1" open>
<summary>指令、上下文与文档检索</summary>

- [MultiChallenge][multichallenge] - 用户在后续消息中补充细节时，模型还能遵循对话开始时的指令吗？
- [JSONSchemaBench][jsonschemabench] - 不对解码过程施加强制约束时，各模型生成的回答在多大程度上符合 JSON Schema？
- [LongBench v2][longbench-v2] - 哪些模型能从长文档中提取信息，或综合多个来源的资料？
- [MTEB · Embedding Leaderboard][mteb-embedding-leaderboard] - 为知识库检索选择嵌入模型。先按自己使用的语言和检索任务筛选。
- [FACTS Grounding][facts-grounding] - 检查提供的文档能否支持模型在长篇回答中给出的各项说法。
- [AA-Omniscience][aa-omniscience] - 比较模型在什么情况下答对、承认自己不知道，或自信地给出错误答案。
- [DeepResearch Bench][deepresearch-bench] - 比较智能体撰写的研究报告质量，核实支持其结论的引文是否准确。

</details>

<details markdown="1" open>
<summary>俄语任务中的模型表现</summary>

- [MERA Text][mera-text] - 按能力比较模型处理俄语任务的表现，包括推理能力和理解文化背景的能力。
- [LLM Arena RU][llm-arena-ru] - 查看盲评中参与者更喜欢哪些俄语回答，以及各个模型获得的票数。
- [MERA Code][mera-code] - 比较模型生成代码、编写测试和根据俄语注释修改代码的表现。

</details>

<details markdown="1" open>
<summary>价格、速度与使用热度</summary>

- [Artificial Analysis · API Providers][artificial-analysis-api-providers] - 同一模型可能由多家供应商提供。选择前先比较价格和响应时间。
- [MLPerf Inference · Datacenter][mlperf-inference-datacenter] - 给定配置的服务器处理指定负载有多快？请核对模型和测量场景。
- [OpenRouter Rankings][openrouter-rankings] - 按 OpenRouter 处理的词元数了解模型热度。这项指标反映的是该平台内的使用情况。

</details>

<details markdown="1" open>
<summary>SQL、图像及其他任务</summary>

- [BIRD · Text-to-SQL][bird-text-to-sql] - 比较模型将自然语言请求转换为 SQL 查询的能力。主要评判依据是查询的执行结果。
- [Spider 2.0][spider-2-0] - 查看智能体如何处理需要读懂大型数据库模式、考虑 SQL 方言差异的分析任务。
- [Vision Arena][vision-arena] - 比较用户对模型回答图像相关问题的评分。
- [ARC Prize][arc-prize] - 评估系统识别规律和学习解决新问题的能力。比较时请选定同一版本的 ARC-AGI。
- [Hugging Face · Find a Leaderboard][hugging-face-find-a-leaderboard] - 在 Hugging Face 社区目录中查找语言、代码、视觉或音频领域的排行榜。

</details>
