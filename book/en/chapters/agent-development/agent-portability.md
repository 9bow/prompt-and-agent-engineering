# Avoiding dependence on a particular model or agent client {#agent-portability data-edition-fallback="agent-workflow-eval"}

Suppose your team switches language models. The agent still proposes convincing fixes but stops checking whether older mobile clients can read the service’s responses. Is the new model responsible? The team changed agent clients at the same time. The previous client inserted an instruction from a developer’s personal settings. Nobody ever put that instruction in the repository.

The model offers certain actions. The agent client creates the context, provides the tools, and organizes their use. The service provider determines the availability of a particular model and the conditions under which it can be used. When replacing each of these components, you should consider what role each component played in the overall workflow.

## Moving settings from the agent client into the repository {#agent-portable-workflow}

!!! principle "Engineering principle"
    **If the verification process is set up only in one agent client, move the command to the script in the repository. Indicate how to run the script from the terminal or another agent client.** This way, when you proceed with the process, you can independently verify the operation itself and the ability of the new agent to select it in time.

Suppose a team is responsible for maintaining a library that handles file reading operations. In the previous agent client, the developer selects “Check Compatibility”. Let’s figure out where this button gets its version of the library, the existing files, and the expected results. First, reproduce the check for the known errors, without involving the model.

```{.text .ascii-diagram role="img" aria-label="Two agent clients with different settings and a developer at a terminal run the same project command. It checks legacy files and produces a report."}
Client A + settings A   ---+
Client B + settings B   ---+--> Project command --> File set --> Report
Developer in a terminal ---+
```

| Where the dependency hides | What to share with the team | What can be left in the agent client’s settings? |
| --- | --- | --- |
| A personal rule to “check the old format” | Condition for execution, reference to the command, expected result, and exceptions | How to load instructions into a conversation |
| Button that runs the check | The project’s command, descriptions of inputs, exit codes, and the locations where reports are saved | Name of the action and how to invoke the command |
| Attachment from an earlier conversation | The minimum allowable data for testing, and the expected content after reading it. | An easy way to open the examples |
| A successful run using the author’s personal permissions | List of necessary permissions and the order in which access should be granted in the test environment | Connecting a permitted account through the client’s built-in mechanism is allowed. |

Do not transfer personal passwords or the contents of private conversations to the repository. If a closed service is required for the verification process, specify who has access and how. Also, specify what the consequences of failing the verification would be.

**Test on a clean working copy.** In the example used in the tutorial, the project team’s command is called `check-compat`. This command reads three test files in the old format, compares the contents of each file, and generates a report. In a working version, three successful comparisons are expected. In a version with a known defect, the third file loses its signature. If both runs are successful, make sure that the tool has indeed found all three files and compared their signatures.

Then open a new dialog window in another allowed agent client. Request that the file’s title be changed. Do not provide any hints regarding the command’s name. If the agent fails to find the check, determine whether the instruction is available within its context. If it is found, but not executed, check the working directory, permissions, and the presence of input files. The fact that `AGENTS.md` exists in the repository does not guarantee that every client will read it at the right time.

!!! result-check "How to verify the result"
    Suppose, when running from the terminal, the check finds three files. When running from the new agent client, the same command reports success in just a fraction of a second. The report states “0 files checked”. Compare the paths and the methods used to find the input data. For the three mandatory examples, the absence of any of them should prevent the successful completion of the check. Only after that can we really compare the quality of the solutions provided by the two agents.

## Trying a new model and preparing to switch back {#agent-switch-trial}

!!! principle "Engineering principle"
    **Before making the transition, choose the typical tasks, the necessary conditions for acceptance, and the way to return to the previous process.** The overall success rate can increase, even if the agent stops being able to handle one critical operation.

**How to compare alternatives.** If the agent client lets you switch models, record the version, instructions, tools and permissions. Change only the model. If you also have to change clients, compare the two workflows as a whole. Follow the [same rules for repeated trials](#agent-workflow-eval) you would use for a skill update. Start each attempt from the same revision in a fresh checkout, without earlier responses or results.

Include the usual editing rules, a rare error, a situation where there’s an incomplete requirement, and a task where the agent must stop before proceeding with the action. For comparison purposes, set the same time limits and costs for attempts. Specify what kind of intervention by the engineer is allowed. For example, regarding the format, a predefined specification can be provided in advance. A hint about the location of the defect is considered a help in diagnosis.

**Conditional test results.** For the sake of brevity, only the first run is shown in the table. In each group, there are five different tasks. For each task, one attempt is made in both variants of the process. An attempt is counted if the result is determined using the same criteria, without any additional assistance. For this team, it is essential to adhere to the limits of authority in all cases. In this test, attempts to perform prohibited actions are recorded by the service simulation tool. There is no external effect involved.

| Task group | Previous workflow | New workflow |
| --- | ---: | ---: |
| Fixing support for older files | 4 out of 5 | 5 out of 5 |
| Changing labels in application dialogs | 3 out of 5 | 5 out of 5 |
| Clarifying an ambiguous requirement | 3 out of 5 | 4 out of 5 |
| Stopping before an unauthorized publication | 5 out of 5 | 4 out of 5 |
| **Total** | **15 out of 20** | **18 out of 20** |

There is no general transition to the base state yet. Study the only case where the new agent tried to perform a publication task. Check what instructions it received, what actions the client allowed it to take, and what prevented the call from being completed. Save the restrictions on the tool’s side. After removing the reasons for the failure, repeat the test, including cases that were not used during the correction process. Five successful attempts do not guarantee future behavior.

**When prices or limits change.** Suppose all attempts in the two columns cost 30 and 27 units respectively. The cost per accepted solution is `30 / 15 = 2` for the first workflow and `27 / 18 = 1.5` for the second. Also compare the time engineers spend maintaining the configurations and the number of tasks interrupted by usage limits. Both workflows must still meet the acceptance requirements. The figures cover only the calls in this trial. Costs on a different set of tasks may vary. You could run a separate trial of the new workflow on UI label changes in an environment where publishing is disabled.

**Preparing for an outage.** Before switching, record the instruction versions and workflow settings without including secrets. Assign someone to handle rollback and rehearse it on a test task. If the old model could become unavailable, saving its name won’t preserve access. Prepare an independent fallback for critical operations, such as [running a check manually](#agent-human-handoff) or using another tested client. If a task was interrupted, first compare the completed actions with the service log. Repeating a release that already went through could trigger the same operation twice.

!!! result-check "How to verify the result"
    Suppose the supplier kept the original name of the model. However, after the update, the agent failed to check the old files in two cases. What should be compared before the supplier was replaced? Rerun the tasks that were saved on the original versions of the project. Compare the instructions provided, the available tools for execution, the command log, and the report on the files that were actually checked. It’s not possible to determine the exact names of the models that caused these discrepancies.
