<details markdown="1" open>
<summary>选择模型</summary>

- [Artificial Analysis · Models][artificial-analysis-models] — 比较候选项的模型质量、价格和速度，以用于自己的测试。
- [Text Arena][text-arena] — 查看人们更倾向于选择哪两种匿名答案。检查投票计数和不确定性区间。
- [Stanford HELM Capabilities][stanford-helm-capabilities] — 按场景比较分数，并查看各个提示词，了解是什么使得模型获得了相应的分数。
- [LiveBench][livebench] — 在诸如错误修复和研究报告等交付成果方面比较模型的表现。在比较分数时，确保与基准发布版本相匹配。
- [Epoch Capabilities Index][epoch-capabilities-index] — 通过多个基准测试来评估模型的能力，并了解接近理想分数的不确定性。
- [Vals Index][vals-index] — 比较专业任务中的准确率、成本和时间消耗，然后查看各个基准测试背后的具体情况。

</details>

<details markdown="1">
<summary>编码和代码仓库工作</summary>

- [Artificial Analysis · Coding Agents][artificial-analysis-coding-agents] — 观察同一模型在不同智能体环境下的表现，并比较每项任务的成本。
- [SWE-bench][swe-bench] — 查看实际仓库中问题的解决比例。选择“仅Bash”模式，以在同一智能体环境下比较模型的表现。
- [SWE-Bench Pro][swe-bench-pro] — 在固定的评估协议下，比较更新后的公共仓库任务的结果。
- [SWE-bench-Live][swe-bench-live] — 检查从GitHub收集的任务的修复情况，了解每个智能体所针对的分支版本。
- [Terminal-Bench][terminal-bench] — 在经过验证的终端任务上比较模型与智能体的性能，包括完成率和成本。
- [LiveCodeBench][livecodebench] — 比较编程问题的首次尝试成功率，并按难度进行区分。
- [Aider Polyglot][aider-polyglot] — 查看模型如何通过Aider工具在六种语言中编辑代码，包括Python、Go和Rust。
- [WebDev Arena][webdev-arena] — 了解用户更倾向于使用哪一种生成的网页界面。

</details>

<details markdown="1">
<summary>智能体和工具</summary>

- [Berkeley Function Calling Leaderboard][berkeley-function-calling-leaderboard] — 模型是否使用了正确的函数以及正确的参数？分别检查单轮和多轮的结果。
- [MCP Atlas][mcp-atlas] — 了解模型如何选择和组合MCP服务器提供的工具来完成任务。
- [τ-bench][tau-bench] — 智能体能否明确处理客户的需求，使用正确的API并遵循服务政策？
- [OSWorld][osworld] — 比较通过桌面应用程序执行任务的智能体。
- [WebArena][webarena] — 在可复现的网站任务中，比如购物流程中，比较浏览器智能体的表现。
- [METR · Time Horizons][metr-time-horizons] — 比较智能体在何种任务长度下能够成功完成50%或80%的任务。任务长度以人类工作时间为单位来衡量。

</details>

<details markdown="1">
<summary>指令、上下文和检索号文件</summary>

- [MultiChallenge][multichallenge] — 当用户在后续的回合中添加细节时，模型是否会保留早期的指令？
- [JSONSchemaBench][jsonschemabench] — 比较模型在没有受限解码的情况下，是否能够自行生成符合模式的JSON格式数据。
- [LongBench v2][longbench-v2] — 观察哪些模型能够回答关于长文档的问题，或者整合不同来源的信息。
- [MTEB · Embedding Leaderboard][mteb-embedding-leaderboard] — 为知识库搜索选择一个嵌入模型。首先根据你的语言和检索任务来选择合适的模型。
- [FACTS Grounding][facts-grounding] — 查看模型长形式回答中的主张是如何得到提供文档支持的。
- [AA-Omniscience][aa-omniscience] — 比较正确答案、对不确定性的承认以及知识问题中的错误答案。
- [DeepResearch Bench][deepresearch-bench] — 比较研究报告的质量以及支持其结论的引用资料的准确率。

</details>

<details markdown="1">
<summary>俄语任务模式</summary>

- [MERA Text][mera-text] — 比较在俄语任务上的模型表现，分别考察其推理能力和对当地文化背景的了解程度。
- [LLM Arena RU][llm-arena-ru] — 通过盲测来查看选民更倾向于选择哪些俄语答案，以及每个模型获得了多少投票。
- [MERA Code][mera-code] — 比较代码生成、单元测试以及代码中俄语语言的评审意见。

</details>

<details markdown="1">
<summary>费用、速度和使用</summary>

- [Artificial Analysis · API Providers][artificial-analysis-api-providers] — 不同的提供商可以为同一个模型提供服务。比较它们的价格以及开始测试前的延迟时间。
- [MLPerf Inference · Datacenter][mlperf-inference-datacenter] — 在指定的工作负载下，比较服务器的吞吐量和延迟情况。将模型与测试场景进行匹配。
- [OpenRouter Rankings][openrouter-rankings] — 通过OpenRouter处理过的词元数量来探索模型的受欢迎程度。排名反映了该平台上的使用情况。

</details>

<details markdown="1">
<summary>SQL，愿景和其他任务</summary>

- [BIRD · Text-to-SQL][bird-text-to-sql] — 比较那些将自然语言请求转换为SQL的系统的性能。执行准确率则用于检验查询结果的正确性。
- [Spider 2.0][spider-2-0] — 了解智能体如何处理需要遍历大型模式并采用特定SQL方言的分析工作流程。
- [Vision Arena][vision-arena] — 对比用户对于关于图像的问题的模型回答的偏好。
- [ARC Prize][arc-prize] — 观察系统如何推断出模式，并适应那些陌生的任务。在比较结果时，请选择相同的ARC-AGI版本。
- [Hugging Face · Find a Leaderboard][hugging-face-find-a-leaderboard] — 在Hugging Face的社区目录中，可以找到更多针对语言、代码、视觉或音频的专门化排名信息。

</details>
