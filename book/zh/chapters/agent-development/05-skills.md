# 何时将检查整理为技能 {#agent-skills}

!!! principle "工程原则"
    每换一个智能体，都要重新解释同一套流程。**把流程整理成技能，写清适用条件、执行步骤和报告要求。**智能体就能在合适的时候选用该技能，并报告各个关键步骤的结果。

一次性检查用一条命令就够了。下面把[五个查询测试](#agent-regression-suite)和手动核对步骤整理成一项**技能**（*skill*）。

## SKILL.md 应包含什么 {#agent-skill-authoring}

**开始之前。** 先用 `python3 -m unittest -v test_orders` 运行这[五个测试](#agent-regression-suite)。你可以手动执行流程。要检查自动发现功能，需要使用支持技能的客户端。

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

!!! analogy "生活中的例子"
    你从食谱目录里找到了苹果蛋糕的做法。配方告诉你什么时候开烤箱，怎样用竹签检查蛋糕中心是否烤熟。技能描述帮你选对流程，正文指导操作，最后的检查告诉你任务是否完成。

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

!!! result-check "如何验证结果"
    在新会话中，告诉智能体任务和 `SKILL.md` 的路径。对照流程核实实际执行的命令和报告内容。接下来再单独检查智能体能否自行选中这项技能。

## 在 Claude Code 中使用技能 {#agent-skill-discovery}

!!! principle "工程原则"
    客户端能列出技能，智能体却把它用在了不合适的任务上。**在描述中写清哪些任务特征应触发该技能。**描述过宽会引发多余操作，过窄又会错过适用场景。

要在本地 **Claude Code** 会话中试用 `check-orders`，请把文件放在 `.claude/skills/check-orders/SKILL.md`，然后在客户端打开项目。修改查询后，用 `/check-orders` 调用技能。智能体自行选择技能时，技能描述很重要。假设明天你换了一个客户端继续工作，发现没有 `/check-orders` 命令。要完成当前任务，只需告诉智能体 `SKILL.md` 的路径，让它按步骤执行。如果打算经常使用这项技能，请确认新客户端在哪些位置查找项目技能。[Claude Code 中的技能](https://code.claude.com/docs/en/skills)

采用渐进式加载时，客户端先提供一份包含名称和简短描述的目录。选中技能后，客户端才提供主要指令。智能体按需读取辅助文件，这样就不必在每个任务中都把几十份长流程放进上下文窗口。命令能否执行取决于可用的工具、当前权限和已安装的环境。如果缺少测试数据，请说明还有哪个用例需要验证。[练习所用的测试](#agent-regression-suite) · [为客户端添加技能支持](https://agentskills.io/client-implementation/adding-skills-support)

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

!!! result-check "如何验证结果"
    分别给出一个适用请求和一个措辞相似但目的不同的请求。记录智能体是否选择了技能、实际执行了什么。

## 更新技能前的检查 {#agent-skill-provenance}

!!! principle "工程原则"
    技能名称没变，实际执行的命令却可能变了。**核实来源和版本，再检查指令、脚本和依赖项的变化。**新命令可能需要过去从未用过的权限。

假设`check-orders`的编写者将其命令从`SKILL.md`移动到`scripts/check_orders.py`。菜单名称保持不变。只有当客户允许并执行调用脚本的命令时，新的代码才会运行。

1. 确定安装副本的来源仓库以及被审核的版本。将整个技能目录与提议的版本进行比较，包括脚本和依赖项。固定一个版本可以使选择过程具有可重复性。将任何哈希值与来自可信来源的值进行比较。
2. 查询已更改的命令。如果简单的查询突然需要网络库、生产凭证或编辑订单的权限，请确定哪个任务需要这种访问权限。检查新包裹的来源以及它安装的内容。仅仅匹配模型建议的名称是不够的。
3. 在练习目录中对虚构订单进行更新，无需使用生产凭据。将版本号和两个门店的响应记录到`md_protocols/`中的Markdown日志中，以记录技能更新的过程。对于MCP服务器，同样需要检查源、版本以及实际的启动命令。[权限检查的位置](#agent-tool-identity) · [智能体目录的内容](https://agentskills.io/specification)

!!! result-check "如何验证结果"
    在隔离环境中用测试数据重做熟悉的场景。对照已审核的版本，比较实际操作、申请的权限和结果。

## Codex 指令文件参考 {#agent-instruction-discovery}

!!! principle "工程原则"
    会话开始时，智能体可能还没收到目标模块的规则。**确认工作目录如何影响指令文件的加载范围和规则的优先级。**从项目根目录和模块目录启动时，客户端加载的指令可能不同。

**注意文件名末尾的 S。** Codex 默认查找 `AGENTS.md`。如果项目已有 `AGENT.md`，可以配置 `project_doc_fallback_filenames = ["AGENT.md"]`。在同一目录下，标准文件名优先于备用文件名。其他客户端的查找规则需要单独核实。[Codex 中的项目指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

在Git项目中，Codex的运作方式是从Codex目录中的个人指令开始（通常为`~/.codex`）。随后，Codex会读取项目根目录下的文件，直到到达工作目录。更具体的文件则用于细化这些通用指令。每个目录最多只能有一个相关文件，其中`AGENTS.override.md`的优先级高于`AGENTS.md`。 在较大的项目中，与导入相关的规则可能存在于`services/import/AGENTS.md`文件中。从根节点开始并不会自动将那个嵌套文件包含到启动流程中。在`services/import`中启动一个新的会话，并让其列出它读取的指令以及测试命令。 [指令性发现命令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

!!! result-check "如何验证结果"
    分别在根目录和子目录开启新会话。找到每条生效规则的来源文件，核对它的适用范围。
