# Keeping project documentation up to date when working with agents {#agent-docs data-edition-fallback="agent-project-records"}

Let’s consider a scenario where the update to the documentation concealed an error in the program. The agent added the ability to export reports in JSON format. Upon checking, it noticed that the program now generates JSON reports even without specifying the format. So, it corrected the `README.md` file to reflect the actual result. The code and instructions are now consistent with each other. But why did the nightly processing of reports stop working?

The night-time processing script called the utility without any parameters and expected a CSV file as input. The team agreed to keep this behavior unchanged. The agent interpreted this as a new rule and ignored the discrepancies that would otherwise help in detecting errors before they were reported.

## When to update specifications, instructions, and architecture documents {#agent-docs-timing}

!!! principle "Engineering principle"
    **Before implementation, identify what needs to be changed and which behaviors should be preserved.** Before merging the code, test it on a single version of the code and implementation, as well as the instructions for users. The specifications provide an independent criterion for testing, and an example from the documentation shows whether the reader can achieve the desired results.

**Example for processing.** In version 1.4 of the tool, the command `report export` produces a CSV file. In version 1.5, a new command will be available: `report export --format json`. The old command will still produce a CSV file. There’s no need to install any additional tools for processing purposes.

| When | What the developer and agent do together |
| --- | --- |
| Before the first edit | It compares the specification with version 1.4 and identifies the users who rely on the old command. This includes the nightly script. In `md_specs/export.md`, it records both the calls and the expected formats for version 1.5. |
| During implementation | If the boundaries of the modules change, the diagram in `docs/architecture/` is updated accordingly. For example, it shows that the reporting module selects certain lines of text, while the export module determines the desired format. The protocol also indicates which commands have been checked already. |
| Before merging | It updates the command reference and the examples in Markdown within the same editing interface. During the build process, it duplicates both examples from the checked branches and compares the contents of the exported files with the original data. |
| At release | It checks which version of the instructions is being published. Currently, only version 1.4 is available to users. The example with JSON indicates “Starting from version 1.5” or leaves it as a note for future releases in the documentation. |

It’s useful to write a draft of the instructions before actually implementing them. If it’s not clear from the draft how to choose the report format, then clarify the syntax of the export commands (for example, `report export --format json`). During internal refactoring, without changing the commands, behavior, or devices of the modules, it’s sufficient to ensure that the original instructions remain valid.

When the agent transfers the agreed-upon terms from written communication to specifications, check whether your [implementation proposal](#agent-design-evidence) has become a mandatory requirement. For example, the team has agreed to support JSON, but you suggested creating a registry for formats. Since the decision regarding the registry has not yet been made, keep it as one of the implementation options. Otherwise, the next agent might start by creating a registry, even if adding just one function for JSON serialization is sufficient.

**How to resolve the discrepancies.** First, make sure that you’re comparing the description and the program for one version. Then, find a consistent requirement for correction. In the example of night processing, both the code and the new version of the README file need to be corrected.

```{.text .ascii-diagram role="img" aria-label="If the expected behavior is agreed, compare both code and documentation with it and correct each mismatch. If it is unclear, resolve the requirement first."}
              What format is promised by default?
                     /                       \
             Spec says CSV                 Undecided
                    |                            |
        +-----------+-----------+                v
        v                       v          Ask the person
  What did the code      What do the       responsible for
  produce?               docs promise?     the feature
        |                       |
  If JSON,               If JSON,
  fix the code           fix the docs
```

After correcting the brief instructions in the README file, it can be reworded as follows:

> The `report export` command generates a CSV file. Starting from version 1.5, you can use `report export --format json` to export the results in JSON format. The scripts that read CSV files can be run without any changes.

If the developers decide to change the default format, please first discuss the transition with the owners of the scripts that read CSV files. Update the requirements, tests, and instructions for the transition. Also, keep track of how version 1.4 was handled.

!!! result-check "How to verify the result"
    Let’s assume that in version 1.5, both commands used to export the report ended with a code of 0. Read the first result in the same way as the nightly script did. The second result should be analyzed as JSON. Compare the identifiers and sums in both reports with the expected values for the given set of data. The code 0 alone does not indicate any format or completeness of the report.

## Dividing documentation work among AGENTS.md, agent skills, and CI {#agent-docs-rules}

!!! principle "Engineering principle"
    **In the project rules, specify under what circumstances the agent is required to review the documentation.** The repeated procedures should be established as skills, and the one-time verifications should be automated. This way, developers won’t have to remember every step involved with each revision.

**Example rule for `AGENTS.md`**

```markdown
When a command, setting, or API response changes, find the instructions
and examples it affects. Check the behavior against the specification.
Report discrepancies to the developer. Get approval before changing a requirement.
Update instructions and examples in the same patch as the code.
Before handoff, list the examples checked, the version, and the results.
If an example failed to build or run, explain why.
```

For one command, it’s sufficient to have the rules and references to the test script. If there’s a manual in the project, along with instructions for using the command line interface, and several versions of the API, then the process of checking consistency can be conveniently described in the [Skills for the agent](#agent-skill-authoring).

**Excerpt from a `SKILL.md` procedure**

1. Based on the changes to the code, determine what has changed for the user. If a parameter has been renamed, look for both names in the documentation. Check the examples of calls and the descriptions of the results without any parameters.
2. Determine the source from which each piece of text comes. If the API reference is compiled from a diagram, correct the error in the source and recompile the reference. Manual editing of the completed page will be eliminated during the next compilation.
3. In a clean, working copy of the original code, repeat the instructions on the test data. Record both the expected and actual results. Also, specify which questions require a solution from the developer.

**What to assign to the automation system.** Include a check for links and examples from the documentation in the harness. Run it in the CI phase before merging. For example, the script extracts the exported examples marked in the documentation, compares them with the allowed set of commands, and executes them in an isolated environment using fictional data. If the test runs its own version of the command, errors in the documentation may go unnoticed.

!!! result-check "How to verify the result"
    In a separate copy of the documentation, replace `--format` with the non-existent parameter `--fromat`. The check should indicate that the example is corrupted. Restore the correct spelling and re-run the check. If both runs are successful, determine what text is actually being checked by CI.

## Finding outdated or contradictory Markdown files {#agent-docs-audit}

!!! principle "Engineering principle"
    **For each rule, determine where the reader will find its current version of the rule, and which version it belongs to.** When several agents independently update copies of the instructions, even a recent date of revision does not guarantee that you are getting the correct description.

Start with one user-defined action. Ask the agent to find all the places where the report’s description is described, including the links from `AGENTS.md`, as well as the skills and initial instructions for the project. For each match, determine the purpose of the document.

| What the agent found | What to do |
| --- | --- |
| The complete instructions for exporting are included in the README file and the user guide. | Please include a short working example in the README file, along with a reference to the parameters in `docs/export.md`. Please review the example along with the instructions. |
| The 1.4 help text omits `--format` | Save the reference with a clear version tag. The version 1.4 utility does not yet support this parameter. |
| In `md_protocols/`, there’s an unsuccessful execution that needs to be corrected. | Save the original observation. Add a link to the recheck and the version with corrections. |
| The internal instructions have become obsolete, but the skill of the agent still refers to them. | First, move the useful information and update the links. If the old address is still used from outside, keep a pointer to it for replacement purposes. |

**When to re-review the checks.** When removing a function, also remove any outdated examples, references, and tips for fixing errors from the current documentation. Before releasing the version, perform basic checks according to the instructions for this version. Regularly review pages that change frequently, such as instructions for restoring from a backup after updating the storage system. If errors are frequently found in one section, include that section in the review of the corresponding module.

If a guide points to a module as an example for new code, check [whether the team still recommends that approach](#agent-rule-exceptions). A link may still work long after the module has been retained only for compatibility. Identify the current replacement and explain why the old example is still there.

**Instructions for an independent reviewer**

> Please refer to the specifications for instructions on exporting data in version 1.5. Start by examining the README file as a new user. Compare the commands described in the README file with the actual results obtained from the test data. For each discrepancy, specify the file, line number, version, expected result, and actual result. Also, list any outdated references and questions for which there is no consensus regarding requirements. Do not make any changes for now.

!!! result-check "How to verify the result"
    Open a new dialog with the agent, without any previous correspondence. Provide it with the version of the tool, test data, and a link to the README file. Can it obtain both reports, explain the choice of format for the night-time script, and identify the limitations of version 1.4, without any hints from the author regarding editing?
