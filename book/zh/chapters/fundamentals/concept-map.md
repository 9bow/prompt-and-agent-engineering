# 附录　概念图 {#vi}

选择术语或任务，跳转到相应章节。

!!! map-legend ""
    - **架构**{.cat-arch}
    - **训练**{.cat-train}
    - **提示词工程**{.cat-prompt}
    - **生成**{.cat-gen}
    - **质量与安全**{.cat-quality}
    - **RAG 与数据**{.cat-rag}
    - **现代模型的能力**{.cat-modern}
    - **生产实践**{.cat-prod}

!!! concept-group cat-arch "模型架构"
    - [1. Transformer](#1-transformer)
    - [2. 词元与子词](#2-token-subword)
    - [3. 分词器与分词](#3-tokenizer-tokenization)
    - [4. BPE（字节对编码）](#4-bpe-byte-pair-encoding)
    - [5. BOS、EOS 和 PAD 词元](#5-bos-eos-pad-tokens)
    - [6. 嵌入向量（Embedding）](#6-embedding)
    - [7. 位置编码](#7-positional-encoding)
    - [8. 注意力与自注意力](#8-attention-self-attention)
    - [9. 多头注意力](#9-multi-head-attention)
    - [10. KV 缓存](#10-kv-cache)
    - [11. 上下文窗口](#11-context-window)
    - [12. 困惑度](#12-perplexity)
    - [原始分数（logits）](#logits)

!!! concept-group cat-gen "生成与推理"
    - [13. 推理](#13-inference)
    - [14. 预填充与解码阶段](#14-prefill-decode-phases)
    - [15. 延迟与首词元时间（TTFT）](#15-latency-ttft-time-to-first-token)
    - [16. 吞吐量（词元数/秒）](#16-throughput-tokenssec)
    - [17. 批大小与连续批处理](#17-batch-size-continuous-batching)
    - [18. 推测解码](#18-speculative-decoding)
    - [19. 束搜索（Beam Search） (beams)](#19-beam-search)
    - [20. 词元概率与对数概率 (log-probability)](#20-token-probability-log-probability)
    - [如何选择下一个词元](#sampling)

!!! concept-group cat-train "训练与适配"
    - [学习预测下一个词元（损失函数，loss）](#pretraining-next-token)
    - [21. 指令微调与指令遵循](#21-instruction-tuning-instruction-following)
    - [22. RLHF、DPO 与 PPO](#22-rlhf-dpo-ppo)
    - [23. 微调、LoRA 与 QLoRA](#23-fine-tuning-lora-qlora)
    - [24. 量化（GGUF、GPTQ、AWQ、EXL2）](#24-quantization-gguf-gptq-awq-exl2)
    - [25. 知识蒸馏](#25-distillation)
    - [26. 混合专家模型（MoE）](#26-mixture-of-experts-moe)
    - [27. 灾难性遗忘](#27-catastrophic-forgetting)
    - [28. 过拟合与欠拟合](#28-overfitting-underfitting)
    - [29. MMLU、HumanEval、GSM8K 等基准测试（基准饱和，benchmark saturation）](#29-benchmark-mmlu-humaneval-gsm8k)
    - [29a. 训练数据如何影响模型行为](#29a-training-data)

!!! concept-group cat-prompt "提示词工程实践"
    - [将需求转化为可检验的任务](#task-acceptance)
    - [消息角色与信任边界](#messages-trust)
    - [30. 提示词模板与对话模板](#30-prompt-template-chat-template)
    - [31. 系统提示词](#31-system-prompt)
    - [32. 少样本、零样本与单样本提示](#32-few-shot-zero-shot-one-shot)
    - [33. 上下文学习（ICL）](#33-in-context-learning-icl)
    - [34. 思维链（CoT）](#34-chain-of-thought-cot)
    - [34a. 其他提示技巧](#34a-advanced-prompting)
    - [35. 多轮与单轮对话](#35-multi-turn-single-turn)
    - [35a. 长对话中的上下文管理](#35a-context-management)
    - [36. 词元限制与请求限流](#36-token-limit-rate-limit)
    - [37. 提示词缓存](#37-prompt-caching)

!!! concept-group cat-quality "质量与安全"
    - [38. 幻觉](#38-hallucination)
    - [39. 依据来源生成回答（Grounding）](#39-grounding)
    - [42. 结构化输出](#42-structured-output)
    - [重试、幂等性与智能体的停止条件](#tool-idempotency)
    - [43. 工具使用与函数调用](#43-tool-use-function-calling)
    - [44. 智能体工作流](#44-agentic-workflow)
    - [45. 支撑框架与编排](#45-scaffold-orchestration)
    - [46. 对齐](#46-alignment)
    - [47. 防护措施（Guardrails）](#47-guardrails)
    - [48. 安全过滤与内容审核](#48-safety-filter-content-moderation)
    - [49. 提示词注入](#49-prompt-injection)
    - [50. 越狱（Jailbreak）](#50-jailbreak)
    - [50a. 数据隐私与泄露](#50a-data-privacy)

!!! concept-group cat-rag "RAG 与数据"
    - [如何诊断 RAG 故障并核对引文](#rag-evidence)
    - [40. 检索增强生成（RAG） (Retrieval-Augmented Generation)](#40-rag-retrieval-augmented-generation)
    - [41. 文本分块](#41-chunking)
    - [41a. 嵌入模型与向量数据库](#41a-embedding-models-vector-db)
    - [重排与混合检索](#41b-reranking)
    - [更新文档与遵守访问权限](#rag-document-lifecycle)
    - [11. 上下文窗口](#11-context-window)
    - [54. 中间信息丢失（Lost in the Middle）](#54-lost-in-middle)

!!! concept-group cat-modern "现代模型的能力"
    - [51. 推理模型与思考词元](#51-reasoning-models)
    - [52. 多模态模型](#52-multimodal)
    - [60. 模型上下文协议（MCP）](#60-mcp)

!!! concept-group cat-prod "生产实践"
    - [如何检验评估方法](#eval-verifier-quality)
    - [留出数据与提示词配对比较](#eval-paired-holdout)
    - [置信度校准与转交人工处理](#calibration-abstention)
    - [发布后的可观测性](#observability-trace)
    - [53. 评估（Evals）](#53-evals)
    - [55. 提示词串联与任务分解](#55-prompt-chaining)
    - [56. 词元成本](#56-token-economics)
    - [57. 如何按任务选择模型](#57-model-selection)
    - [58. 提示词的版本管理与生命周期](#58-prompt-versioning)
    - [59. 错误处理与回退策略](#59-error-handling)
    - [逐步发布变更与回滚时机](#production-rollout)

!!! concept-group cat-prod "智能体辅助软件开发"
    - [智能体如何在代码仓库中工作](#agent-loop)
    - [智能体反复修改代码却未能解决问题时](#agent-debug-hypotheses)
    - [从哪里开始一项任务](#agent-methods)
    - [规格驱动开发](#agent-spec)
    - [何时应在第一次改动前要求制定计划](#agent-research-plan)
    - [词元与上下文空间预算](#agent-context)
    - [何时将检查整理为技能](#agent-skills)
    - [更新技能前的检查](#agent-skill-provenance)
    - [智能体的工作目录需要哪些内容](#agent-harness)
    - [把手动检查变成自动化测试](#agent-script-workshop)
    - [从智能体的临时脚本到项目专用 harness](#agent-harness-growth)
    - [API harness、UI harness 与其他应用检查方式](#agent-harness-interfaces)
    - [如何判断 harness 是否节省词元](#agent-harness-cost)
    - [修改指令或技能是否有效？](#agent-workflow-eval)
    - [AGENTS.md 的位置与内容](#agent-repo-instructions)
    - [项目结构与智能体工作记录](#agent-project-records)
    - [何时推进下一个功能增量，何时暂停](#agent-entropy-routine)
    - [删除前如何确认代码已无用](#agent-dead-code)
    - [智能体可以执行哪些操作？](#agent-action-permissions)
    - [服务如何判断可以查询谁的订单](#agent-tool-identity)
    - [比较两种订单查询工具](#agent-tool-evals)
    - [智能体不可用时如何接手](#agent-execution)
    - [每次会话一份 Markdown 日志](#agent-work-journal)
    - [恢复工作](#agent-resume-journal)
    - [跨多个会话交付变更](#agent-multi-session)
    - [在收到响应之前执行中断](#agent-recovery)
    - [从用户视角验证变更](#agent-acceptance)
    - [验证验收检查本身](#agent-independent-verification)
    - [控制代码库的熵](#agent-code-entropy)
    - [基于风险的独立审查](#agent-cross-review)
    - [将一个调查问题交给子智能体](#agent-delegate-research)

在[全书总结](#book-conclusion)中回顾这个实践案例。

---
