# 何时将检查整理为技能 {#agent-skills}

对于一次性查询，一个命令就足够了。但当相同的流程需要在多个任务中重复执行时，就需要将其封装成一个**技能**：描述何时使用该技能以及需要提供什么结果。我们已经有[五份自动查询测试](#agent-regression-suite)了。

## SKILL.md 应包含什么 {#agent-skill-authoring}

**在开始之前**。首先使用 `python3 -m unittest -v test_orders` 运行这[五份测试](#agent-regression-suite)。你可以手动按照步骤进行操作。为了检查自动发现功能，需要使用支持技能的客户端。

考虑一个名为`check-orders`的技能。在智能体技能格式中，它包含一个目录、一个`SKILL.md`文件以及一小套元数据。`name`值与目录名称相匹配。智能体客户端使用`description`来决定该技能适用于哪些任务。示例、参考或脚本可以与其一同存在。请使用主练习中的`orders.py`和`test_orders.py`尝试运行以下文件。

```markdown
---
name: check-orders
description: 在门店筛选、订单号比较或订单不存在时的处理逻辑发生变更后，检查订单查询。
---

1. 在包含 orders.py 和 test_orders.py 的目录中执行 python3 -m unittest -v test_orders。
2. 即使所有测试都通过，也要执行以下三条命令。
   python3 orders.py --store depot --number A-17
   python3 orders.py --store passage --number A-17
   python3 orders.py --store passage --number B-04
3. 在 md_protocols/ 的 Markdown 会话日志中记录测试数量和结果。
   分别记录每条命令的输出和退出码。按顺序与以下预期结果核对：
   “待自提” (0)、“已发货” (0)、“未找到订单” (1)。
   任何输出或退出码不符，都要将检查标记为失败。
   如果其他测试失败，用该测试的输入再次执行命令。
```

规则“在更改后检查两个门店”适用于整个项目。`check-orders`技能规定了何时执行命令、以何种顺序执行以及如何验证结果。工具会执行这些命令。在这里，使用本地Python即可满足需求。如果你需要外部工具，可以通过MCP将其连接到客户端。[MCP的工作原理](#60-mcp) · [智能体技能规范](https://agentskills.io/specification)

```{.text .ascii-diagram role="img" aria-label="在 harness 中，项目规则和技能说明指导智能体选择本地命令或通过 MCP 连接的外部工具。"}
                  智能体工作环境

   AGENTS.md                       SKILL.md
   项目规则                        验证查询的
   适用于所有任务                  具体步骤
         |                              |
         +--------------+---------------+
                        v
                  选择工具
                 /             \
  本地命令                      外部工具
  python3 -m unittest           需要时通过 MCP 调用
```

## 在 Claude Code 中使用技能 {#agent-skill-discovery}

要在本地**Claude Code**会话中尝试`check-orders`，请将文件放在`.claude/skills/check-orders/SKILL.md`处，然后在客户端打开项目。更改查询后，使用`/check-orders`调用技能。当智能体自行选择技能时，其描述非常重要。 假设你明天开始为另一个客户工作，而`/check-orders`这个技能缺失了。对于这项任务，给智能体提供通往`SKILL.md`的路径，并让它按照步骤进行操作。如果你打算经常使用这个技能，那么需要检查那个客户是如何发现这些技能的。 [技能在Claude Code中](https://code.claude.com/docs/en/skills)

在渐进式加载模式下，客户端最初会展示一个包含名称和简短描述的目录。当选择一个技能时，系统会提供主要的操作说明。智能体会根据需要读取相关的文件，因此每个任务都不会占用大量的上下文窗口空间。执行过程取决于可用的工具、权限以及已安装的环境。 如果测试数据无法获取，请说明仍需验证的情况。[针对练习的测试](#agent-regression-suite) · [为客户添加技能支持](https://agentskills.io/client-implementation/adding-skills-support)

```text
可用技能描述 → 任务是否匹配？
                              ├─ 是  → 打开 SKILL.md → 阅读所需资料 → 验证结果
                              └─ 否  → 按常规流程处理
```

| 用于检查技能的请求 | 预期行为 |
| --- | --- |
| “在更改查询后，请在两个门店中检查相同的编号。” | 按照流程操作，并报告缺失订单的状态和结果。 |
| “我修正了一个逗号的问题。请让我看看发生了什么变化。” | 显示更改信息。如果项目规则要求，则执行完整的订单检查。 |
| " 待自提是什么意思？" | 解释当前状态。该请求既不需要查询更改，也不需要测试。 |

## 更新技能前的检查 {#agent-skill-provenance}

假设`check-orders`的编写者将其命令从`SKILL.md`移动到`scripts/check_orders.py`。菜单名称保持不变。只有当客户允许并执行调用脚本的命令时，新的代码才会运行。

1. 确定安装副本的来源仓库以及被审核的版本。将整个技能目录与提议的版本进行比较，包括脚本和依赖项。固定一个版本可以使选择过程具有可重复性。将任何哈希值与来自可信来源的值进行比较。
2. 查询已更改的命令。如果简单的查询突然需要网络库、生产凭证或编辑订单的权限，请确定哪个任务需要这种访问权限。检查新包裹的来源以及它安装的内容。仅仅匹配模型建议的名称是不够的。
3. 在练习目录中对虚构订单进行更新，无需使用生产凭据。将版本号和两个门店的响应记录到`md_protocols/`中的Markdown日志中，以记录技能更新的过程。对于MCP服务器，同样需要检查源、版本以及实际的启动命令。[权限检查的位置](#agent-tool-identity) · [智能体目录的内容](https://agentskills.io/specification)

## Codex 指令文件参考 {#agent-instruction-discovery}

**注意文件名末尾的 S。** Codex 默认查找 `AGENTS.md`。如果项目已有 `AGENT.md`，可以配置 `project_doc_fallback_filenames = ["AGENT.md"]`。在同一目录下，标准文件名优先于备用文件名。其他客户端的查找规则需要单独核实。[Codex 中的项目指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

在Git项目中，Codex的运作方式是从Codex目录中的个人指令开始（通常为`~/.codex`）。随后，Codex会读取项目根目录下的文件，直到到达工作目录。更具体的文件则用于细化这些通用指令。每个目录最多只能有一个相关文件，其中`AGENTS.override.md`的优先级高于`AGENTS.md`。 在较大的项目中，与导入相关的规则可能存在于`services/import/AGENTS.md`文件中。从根节点开始并不会自动将那个嵌套文件包含到启动流程中。在`services/import`中启动一个新的会话，并让其列出它读取的指令以及测试命令。 [指令性发现命令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
