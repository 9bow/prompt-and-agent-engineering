# 高效使用智能体进行开发的检查清单 {#agent-practice-checklist}

!!! principle "工程原则"
    有规则文件并不代表团队实际遵守了规则。**用近期工作的证据评估每项实践。**运行过的命令、执行结果或可复现的评审发现能说明何时真正用到了这项做法。

从最近完成的任务开始。在命令、代码变更或测试记录中查找每项实践的依据。选择“经常使用”之前，再核实最近几个适用的任务。可选等级为<span data-rating="regular">经常使用</span>、<span data-rating="sometimes">偶尔使用</span>、<span data-rating="next">值得采用</span>、<span data-rating="unneeded">暂不需要</span>。

| 这项任务中可以核实什么？ | 延伸阅读 | 自评 |
| --- | --- | --- |
| **选择开发方法。**{data-practice="agent-method-fit"} 首次改动前，我能说明从哪里入手。对于已知缺陷，我有办法复现。新功能需要作出决策时，我与负责人将规则和示例写入 `md_specs/` 中的 Markdown 规格说明。 | [选择开发方法](#agent-method-fit) · [规格说明示例](#agent-spec-example) | |
| **启动会话。**{data-practice="agent-repo-instructions"} 新智能体在 `AGENTS.md` 中找到了项目规则，并根据 `S.MD` 中的引导提示词确定先读哪些文件。我能直接交代任务，无需复述上次对话。 | [项目规则](#agent-repo-instructions) · [引导提示词](#agent-session-warmup) | |
| **环境与权限。**{data-practice="agent-harness-design"} 我知道智能体可以运行哪条命令验证改动，也知道它能访问哪些数据。例如，只提供虚构记录、文件读取权限和测试执行权限，就能检查订单查询。 | [项目环境](#agent-harness-design) · [允许的操作](#agent-action-permissions) | |
| **上下文预算。**{data-practice="agent-context-window"} 我能指出哪些文件和日志行帮助定位了问题。后续请求中，智能体只收到相关片段和完整日志的路径。 | [上下文应包含什么](#agent-context-window) · [任务的总成本](#agent-context-cost) | |
| **验收。**{data-practice="agent-order-criteria"} 我以用户实际操作的方式检查了结果。对于缺陷修复，我有一个测试能在改动前失败、改动后通过。 | [检查操作员看到的结果](#agent-order-criteria) · [测试修改前后的版本](#agent-independent-verification) | |
| **任务交接。**{data-practice="agent-work-journal"} 如果智能体用完额度，接手的智能体能在 `md_protocols/` 下带时间戳的 Markdown 日志中找到代码版本、最后执行的命令、实际结果和下一步。根据这条记录就能重复检查。 | [会话日志](#agent-work-journal) · [恢复工作](#agent-resume-journal) | |
| **独立审查。**{data-practice="agent-review-input"} 对于风险较高的改动，另一个智能体验证了具体的故障场景，并在 `md_reviews/` 保存了 Markdown 报告。我可以根据报告复现问题并核实修复结果。 | [向审查者交代任务](#agent-review-input) · [选择审查角度](#agent-review-example) | |
| **控制重复。**{data-practice="agent-entropy-routine"} 我检查了还有哪些代码实现了本次修改的规则。如果合并了临时脚本，我能证明新测试套件仍覆盖所有原始场景。 | [发现重复](#agent-entropy-signals) · [从临时脚本到 harness](#agent-harness-growth) | |
| **推进下一个功能增量。**{data-practice="agent-increment-readiness"} 我端到端验证了新场景，重新运行了原有检查，并确认规则仍位于约定的模块中。 | [何时暂停](#agent-entropy-routine) · [验证验收测试](#agent-independent-verification) | |
| **可重复的流程。**{data-practice="agent-skill-authoring"} 有项检查以前每次都要从头解释，我把它写成了 `SKILL.md` 中的一项技能。在新会话中，智能体找到了说明、执行了检查并得到预期结果。 | [编写技能](#agent-skill-authoring) · [评估技能的效果](#agent-workflow-eval) | |

下次任务先选一项改进，针对实际发生过的延误或错误。例如，Codex 用完了额度，你用 Claude Code 花了半小时才重建调查过程，那就先写交接日志。下一次看看接手的智能体能否仅凭日志一次就复现最后的检查。

!!! result-check "如何验证结果"
    下次遇到同类任务时再评估一次。比较人工介入次数，以及验收前发现了哪些错误。
