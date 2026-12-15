<details markdown="1" open>
<summary>Choosing a model</summary>

- [Artificial Analysis · Models][artificial-analysis-models] - Compare the quality, price, and speed of the models before choosing a few for your tests.
- [Text Arena][text-arena] - What are the responses that people prefer when making a blind comparison between the two models? Look at the number of votes and the ranges of ratings.
- [Stanford HELM Capabilities][stanford-helm-capabilities] - Compare the results based on the scenarios. Open each prompt individually to see what score the model has received for each scenario.
- [LiveBench][livebench] - Compare the models based on the results of practical tasks. For example, compare the corrected code or the prepared report. Also, compare the versions of the code set.
- [Epoch Capabilities Index][epoch-capabilities-index] - Take a look at how the overall performance of the models changes across several tests. Also, see how accurately we can distinguish between neighboring results.
- [Vals Index][vals-index] - Compare the accuracy, cost, and execution time of professional tasks. It’s possible to view the results for each category separately.

</details>

<details markdown="1" open>
<summary>Coding and repository tasks</summary>

- [Artificial Analysis · Coding Agents][artificial-analysis-coding-agents] - Take a look at how one model handles tasks in different agent clients. The table shows the cost of each task separately.
- [SWE-bench][swe-bench] - What percentage of tasks from real repositories have been completed? To compare the models under the same conditions, open Bash Only.
- [SWE-Bench Pro V2][swe-bench-pro] - Compare the results on the updated public set of tasks from repositories with a unified scoring protocol. When comparing with previous results, make sure to check the version of the set being used.
- [SWE-bench-Live][swe-bench-live] - Please evaluate the corrections made to the tasks collected from GitHub. When comparing them, make sure to determine which sample was used to run the agent.
- [Terminal-Bench][terminal-bench] - What is the connection between the model and the agent that brings the task to a verified result in the terminal? And how much does it cost?
- [LiveCodeBench][livecodebench] - Compare the solutions to the programming problems from the first attempt, separately in terms of the level of difficulty.
- [Aider Polyglot][aider-polyglot] - Check how the models edit the code using Aider in the exercises for six languages, including Python, Go, and Rust.
- [WebDev Arena][webdev-arena] - Let’s see which of the two generated web interfaces is preferred by users.

</details>

<details markdown="1" open>
<summary>Agents and tools</summary>

- [Berkeley Function Calling Leaderboard][berkeley-function-calling-leaderboard] - Does the model call the appropriate function with the correct arguments? There are separate scores for individual calls and dialogues across multiple steps.
- [MCP Atlas][mcp-atlas] - Check how the model selects and connects multiple tools that are available through the MCP servers.
- [τ-bench][tau-bench] - Can the support agent clarify the customer’s request, call the appropriate API, and ensure compliance with service regulations?
- [OSWorld][osworld] - Compare the agents that perform tasks through the desktop interface and applications.
- [WebArena][webarena] - Compare the actions of agents in a browser during reproducible tasks, such as in an online store.
- [METR · Time Horizons][metr-time-horizons] - Archive of measurements. What is the duration of the task that an agent can solve with a probability of 50% or 80%? The duration is measured in terms of the time it takes for a person to complete such a task. Compare the measurement date with the list of models that have been tested.

</details>

<details markdown="1" open>
<summary>Instructions, context and document retrieval</summary>

- [MultiChallenge][multichallenge] - Does the model retain the instructions from the beginning of the dialog, when the user adds new details in the following messages?
- [JSONSchemaBench][jsonschemabench] - Compare how the models generate responses in JSON Schema format, without any forced restrictions on how the generation is done.
- [LongBench v2][longbench-v2] - What types of models extract information from long documents, or combine information from multiple sources?
- [MTEB · Embedding Leaderboard][mteb-embedding-leaderboard] - Choose the appropriate embedding model for searching the knowledge base. Start with your own language and the retrieval tasks.
- [FACTS Grounding][facts-grounding] - Please check how well the statements in the detailed response of the model are supported by the provided documentation.
- [AA-Omniscience][aa-omniscience] - Compare when the model gives the correct answer, recognizes a gap in knowledge, or makes a mistake confidently.
- [DeepResearch Bench][deepresearch-bench] - Compare the quality of the research reports and the accuracy of the references that the agency uses to support its findings.

</details>

<details markdown="1" open>
<summary>Russian-language models</summary>

- [MERA Text][mera-text] - Compare the models used in Russian-language tasks, and analyze the results based on skills, including reasoning abilities and an understanding of cultural contexts.
- [LLM Arena RU][llm-arena-ru] - Let’s see what the responses in Russian are for the participants who voted blindly, and how many votes each model received.
- [MERA Code][mera-code] - Compare the generation of code, tests, and Russian-commented changes to the code.

</details>

<details markdown="1" open>
<summary>Price, speed and popularity</summary>

- [Artificial Analysis · API Providers][artificial-analysis-api-providers] - One model can be serviced by different providers. Compare their prices and delivery times before making a decision.
- [MLPerf Inference · Datacenter][mlperf-inference-datacenter] - How quickly does the server configuration handle the specified load? Compare the model and measurement scenario.
- [OpenRouter Rankings][openrouter-rankings] - Evaluate the popularity of these models based on the number of tokens processed by OpenRouter. This metric reflects the usage of the service.

</details>

<details markdown="1" open>
<summary>SQL, images and other tasks</summary>

- [BIRD · Text-to-SQL][bird-text-to-sql] - Compare the solutions that convert a normal language query into SQL syntax. The main metric is the result of executing the query.
- [Spider 2.0][spider-2-0] - Let’s see how the agents handle analytical tasks, where it’s necessary to understand the large-scale diagrams and take into account SQL dialects.
- [Vision Arena][vision-arena] - Compare the user-generated scores for the models’ responses to questions involving images.
- [ARC Prize][arc-prize] - Evaluate how the system identifies patterns and learns to handle new tasks. Choose a specific version of ARC-AGI for comparison purposes.
- [Hugging Face · Find a Leaderboard][hugging-face-find-a-leaderboard] - Find a specialized rating for language, code, vision, or audio in the catalog of the Hugging Face community.

</details>
