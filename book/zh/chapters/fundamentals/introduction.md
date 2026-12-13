# 本书使用指南 {#-}

**没有机器学习经验的工程师**可以先看下面五个简短的例子。只要能读懂表格和 JSON 即可，所需数据都在书中。建议先预测结果，再阅读解析。

1. [给四条评论分类](#task-acceptance)。哪些话表达了作者本人对商品的看法？
2. [用 100 个样本比较两版提示词](#eval-paired-holdout)。新版纠正了多少错误，又引入了多少错误？
3. [找出丢失的段落 P2](#rag-evidence)。为什么引文完全准确，回答却错了？
4. [跟踪一次词元选择](#greedy-sampling)。排在第二位的候选词元有可能被选中吗？
5. [检查一个未写完的 JSON 对象](#11-temperature00-top_k1-grammar)。为什么前缀合法，答案却可能不完整？

**必修课程**标出了第一遍通读时需要掌握的章节。看完五个例子后，从[语言模型的工作原理](#i)开始。遇到选读章节时，点击“继续必修课程”就能跳到下一个必读章节。**进阶阅读**可以留到第二遍，**参考资料**可按需查阅。学习进度栏分别显示全书和必修课程中已完成的主题数。

**时间安排。**完成必修课程和相应测验约需 9–17 小时。通读全书，包括进阶阅读和参考资料，约需 13–24 小时。动手运行示例另需 4–8 小时。以上估算基于单个语言版本的内容量。配置环境和下载模型还需要额外时间。

**如果你已有具体任务**，可以从下表中选一条阅读路线。

| 想完成的任务 | 阅读路线 |
| --- | --- |
| 给模型布置任务并检查答案 | 先[定义成功标准](#task-acceptance)，再[检查上下文能容纳多少输入](#11-context-window)，然后[用相同数据比较两版提示词](#eval-paired-holdout)。如果回答依据文档，还要[核对引文](#rag-evidence)。 |
| 控制生成过程 | 了解[如何选择词元](#greedy-sampling)、[温度的作用](#21-temperature)和[停止条件](#6)。用 JSON [检验语法约束能保证什么](#11-temperature00-top_k1-grammar)。 |
| 选择提示词的写法 | 判断[是否需要使用模型](#1-llm)，[比较提示词中各部分的排列顺序](#2)，再试用[模板](#11_1)和[检查清单](#14-)。 |
| 为智能体辅助开发配置项目 | 查看[项目目录结构](#agent-project-records)，在 [`AGENTS.md` 中写明规则](#agent-repo-instructions)，并为新会话准备[阅读指南](#agent-session-warmup)。 |
| 搭建并验证智能体工作环境（harness） | 准备[数据和命令](#agent-harness)，[限制权限](#agent-action-permissions)，在[新会话中重复检查](#agent-harness-levels)。 |
| 把智能体的临时脚本整合为可复用的 harness | [提取通用操作](#agent-harness-growth)，[组合 API 和 UI 检查](#agent-harness-interfaces)，再[测量节省了多少词元](#agent-harness-cost)。 |
| 让智能体修复缺陷 | [复现 A-17 的问题](#agent-first-observation)，[记录需求](#agent-spec-example)，再[实现自动化检查](#agent-script-parity)。 |
| 分步交付新功能 | [选定一个场景](#agent-feature-milestones)，[检查用户实际看到的结果](#agent-order-criteria)，再判断[能否开始下一轮开发](#agent-entropy-routine)。 |
| 稳定本次变更并维护现有架构 | [查找重复规则](#agent-entropy-signals)，[检查模块边界](#agent-review-example)，再[解决不一致之处](#agent-entropy-refactor)。 |
| 验证测试能否发现缺陷 | 在代码副本中[引入已知缺陷](#agent-independent-verification)，[补充缺失的测试](#agent-regression-suite)，再[验证预期结果是否独立于被测实现](#agent-verifier-audit)。 |
| 组织独立审查 | 让所有审查者[使用同一版代码](#agent-review-input)，[分配需要调查的风险](#agent-review-example)，在合并前[复查修复结果](#agent-review-decision)。 |
| 在另一个会话中继续工作 | [保存工作日志](#agent-work-journal)，[复现上次的结果](#agent-resume-journal)，再[回到功能开发计划](#agent-next-milestone)。 |

遇到不熟悉的术语，可以打开[概念图](#vi)。每个术语都有指向相应章节的链接。要查询某个生成参数，请查看[解码参数速查表](#appendix-a)。

想动手编程，可以在空文件夹中用 Python 3 完成[订单 A-17](#agent-development) 的练习。在[提示词顺序实验](#prompt-order-reproduction)中，可以先准备输入，再启动本地模型服务器。

“模型知道”“模型选择”等说法描述的是模型在给定输入下可观察到的行为。翻译提示词会改变实验条件，因此书中的对照实验保留了原始指令。如果你的应用使用中文，可以用中文指令和同一批记录重复比较。
