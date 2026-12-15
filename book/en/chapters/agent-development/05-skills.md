# When to turn a check into an agent skill {#agent-skills}

!!! principle "Engineering principle"
    If different agents are required to explain a procedure again, **describe in the skill description the conditions for applying the procedure, the sequence of actions, and the expected results**. This way, the new agent will be able to choose the procedure for the task, and the developer can check the report to see which steps have been carried out.

Imagine developing a multilingual web application. Button labels and error messages change frequently. One agent adds English text, another completes the translation and a third verifies the release. Occasionally users see the internal key `save` in place of a button label. Each time, the engineer has to explain where the locale files live, which file is authoritative and what to do when their keys differ.

A **skill** describes a repeatable procedure. Try it *manually* first to see which steps a program can handle. If one known command is enough, put it directly in the project rules. A skill earns its place when the agent has to choose an action, interpret the result and pass it to the next step.

| Where to record the agreement | Localization example |
| --- | --- |
| Project rules (`AGENTS.md`) | Before making any changes to the set of messages, check all the supported languages. |
| Script or [a set of tests](#agent-regression-suite) | Read two dictionaries, find discrepancies and return an exit code. |
| Skill (`SKILL.md`) | Determine the reference point, verify the translations, identify any discrepancies, and prepare a report. |
| Automated CI check | For every revision of the dictionaries, run the same script. Even if the agent missed a step during the process. |

It’s also possible to [divide up the responsibilities when reviewing the documentation](#agent-docs-rules). For example, the skill helps the agent determine which versions of the documentation are involved. The script then checks the commands in the examples.

**How to obtain the first version of the skill from the finished work.** Ask the agent to [compare several successful implementations](#agent-rule-examples) and to identify the steps where the developer had to make choices. For example, for [creating a window](#agent-ui-brief) in the skill, it’s important to include the search for suitable templates, the selection of states for comparison, and an analysis of visual differences. Leave the field sizes and colors to be determined in the components and theme. Test the skill on a window that wasn’t included in the examples.

## Writing a SKILL.md that checks translation keys {#agent-skill-authoring}

Let’s create a `check-locales` skill for the agent. It checks that the English and Russian locale files have the same message keys (for example, `save` for the Save button). Translation quality requires a separate review.

**For practice purposes**, create an empty directory with subdirectories called `locales`, `tools`, `check-locales`, and `md_protocols`. You will need Python 3 and a text editor to complete this task. Run the commands from the root of this project. All steps can be performed manually. To enable automatic selection of the appropriate skill, you will need an agent client that supports this functionality.

Save `{"save":"Save","cancel":"Cancel"}` in `locales/en.json` and `{"save":"Сохранить","cancel":"Отмена"}` in `locales/ru.json`. Both files in this example use UTF-8 and contain flat JSON objects with unique keys. Save the following code in `tools/check_keys.py`.

```python
import json
import sys
from pathlib import Path


def keys(path):
    data = json.loads(Path(path).read_text(encoding="utf-8"))
    if not isinstance(data, dict) or not all(isinstance(v, str) for v in data.values()):
        raise ValueError(f"{path}: expected an object with string values")
    return set(data)


reference, translation = map(keys, sys.argv[1:])
missing = sorted(reference - translation)
extra = sorted(translation - reference)
print("missing:", missing)
print("extra:", extra)
sys.exit(1 if missing or extra else 0)
```

The script compares sets of keys. It won’t detect any errors in the translation, and it will ignore empty lines. If the application substitutes a user’s name for `{name}`, this substitution needs to be verified separately. It’s useful to specify these restrictions directly in the skill description. Otherwise, the agent might declare the translation ready after just one successful execution.

In the Agent Skills format, the `name` value corresponds to the name of the skill category. The agent client can choose an appropriate procedure based on the `description` field. Please add the following instruction to `check-locales/SKILL.md`.

```markdown
---
name: check-locales
description: Check that the flat dictionaries en.json and ru.json have the same keys after a UI message is added, removed, or renamed.
---

1. Locate tools/check_keys.py and both dictionaries in locales/ from the project root.
   Use en.json as the reference. If a file is missing, report which step is blocked.
2. Run this command from the project root
   python3 tools/check_keys.py locales/en.json locales/ru.json
3. If both lists are empty and the exit code is 0, the keys match.
   For exit code 1 with two lists, report missing and extra keys.
   If no lists were printed, investigate the execution or file read error.
4. Record the file revision, command, output, exit code, and verdict in md_protocols/.
   Do not edit the translations. This check does not assess translation quality.
```

**Test the procedure itself.** Run the command with the original files. Both lists should be empty and the exit code should be 0. Then rename `cancel` to `close` in `ru.json` only. Expect `missing: ['cancel']` and `extra: ['close']`, with exit code 1. The key count stays the same, which is why comparing dictionary sizes would miss the problem. Keep a copy of the faulty example to test the skill and restore the original file. Add both cases to the [regression suite](#agent-regression-suite).

The instructions are read by the agent, and the commands are executed by the available tools. For this experience, local Python is sufficient. If some checks are performed by an external service, then the tool for accessing it can be connected through MCP. [How MCP works](#60-mcp) · [Agent Skills specifications](https://agentskills.io/specification)

!!! analogy "Everyday analogy"
    In the table of contents of the cookbook, you will find the recipe for “Apple Pie”. The recipe specifies when to turn on the oven and how to check if the pie is ready using a toothpick. The process is structured in a similar way. The description helps you choose the right recipe, while the instructions guide you through the steps. Finally, checking whether the task has been completed allows you to see if everything was done correctly.

```{.text .ascii-diagram role="img" aria-label="In the harness, project rules and skill instructions guide the choice of action. A local command and an MCP tool offer two ways to perform it."}
            Agent working environment (harness)

   AGENTS.md                       SKILL.md
   What applies to                 How to check
   the whole project               translation files
         |                              |
         +--------------+---------------+
                        v
                  Choose a tool
                 /             \
  Local command                 External tool
  python3 tools/check_keys.py   via MCP if needed
```

!!! result-check "How to verify the result"
    In the new dialog box, ask the agent to perform the steps outlined in `check-locales/SKILL.md` for the case where the key has been renamed. Based on the report, check where the agent searched for the reference dictionary, how it distinguished between the two lists, and whether the original files were left unchanged.

## Enabling a skill in Claude Code {#agent-skill-discovery}

!!! principle "Engineering principle"
    If the skill of checking dictionaries for localizations is even used when requested to explain a single word, then **clarify the conditions for selecting the appropriate option in the description.** Also, test this skill on queries that have similar vocabulary but different purposes. A too broad description leads to unnecessary executions, while a too narrow description hides useful procedures.

To try out `check-locales` in your local **Claude Code** environment, copy the instructions from `check-locales/SKILL.md` to `.claude/skills/check-locales/SKILL.md`. Then open the project in the client. After modifying the dictionary, call the skill using the command `/check-locales`. If the agent selects a skill automatically, the description matters. For example, tomorrow you might continue working on another client, and you’ll find that the `/check-locales` command isn’t available there. For this task, it’s sufficient to specify the path to `SKILL.md` and ask the system to perform the necessary steps. If this procedure is needed regularly, check where this client is looking for project skills. [Connecting skills to Claude Code](https://code.claude.com/docs/en/skills)

During the step-by-step loading process, first, only the directory of names and brief descriptions is available. When a skill is selected, the client provides its main instructions. The additional files are read by the agent as needed. This way, dozens of lengthy procedures do not occupy the window during each task. The execution of commands depends on the available tools, current permissions, and the environment in which it’s running. If the test data is not available, indicate which scenarios still need to be tested. [Another example of automated testing](#agent-regression-suite) · [How to add skill support to the client](https://agentskills.io/client-implementation/adding-skills-support)

```text
available skill descriptions → does the task match a description?
                                ├─ yes → open SKILL.md → use resource → verify result
                                └─ no  → follow the usual workflow
```

| Prompt for testing the skill | Expected behavior |
| --- | --- |
| “After renaming the message, compare the keys from the Russian and English dictionaries.” | Follow the procedure and report the exit code and both lists. |
| “Explain why it’s better to translate ‘Cancel’ as ‘Cancellation’ here.” | It’s necessary to discuss the translation, taking into account the purpose of the button. Checking the keys to this question won’t be sufficient. |
| “There’s an extra comma left in the dictionary. Why did the script crash?” | According to the error message, it’s necessary to distinguish between errors in reading JSON data and cases where there is no translation at all. |

!!! result-check "How to verify the result"
    Open individual dialogues with the agent to compare keys and discuss translations. Note in which cases the agent chose a skill without any direct hints. If explicit selection works, but automatic selection doesn’t, check the description and settings of the client.

## What to check before updating an agent skill {#agent-skill-provenance}

!!! principle "Engineering principle"
    Let’s say you have received a new version of the agent’s skill. The name remains the same, but the commands that it executes may have changed. **Please check the origin of the new version and any changes to the instructions, scripts, and dependencies.** For example, instead of comparing dictionaries locally, the new version might send texts to a translation service.

Imagine that the team has moved the multi-language verification process to `scripts/check_all.py` within the skill directory. Compare the new procedure with the old one before allowing the agent to run it in a working project.

1. Find out from which repository the installed version of the skill was taken, and on which revisions it was tested. Compare the entire skill catalog with the proposed revision, including the script and a list of its dependencies. Write down the identifier of the verified commit, so that you can get the same version later on. If you are testing the checksum of the archive, compare it with the value that the skill developer published in the trusted source.
2. Read the modified command. If the comparison of keys suddenly requires a networking library, a working key, or the ability to modify dictionaries, determine what this serves for the coordinated task. Check the origin of the added package and which programs it is installed with. It’s not enough to simply have the name of the package match the name of the model proposal.
3. Please check the updates in the training catalog, both with and without working keys. Record the revision and output for the source and clearly conflicting dictionaries in the Markdown protocol for skill updates in `md_protocols/`. For the connected MCP server, similarly check the source, version, and actual command to be executed. [Where the permissions are checked](#agent-tool-identity) · [Composition of the Agent Skills catalog](https://agentskills.io/specification)

!!! result-check "How to verify the result"
    Run both the old and the updated versions of the skill in an isolated environment, using the same test data. Compare the commands executed, the requested permissions, and the list of keys used. Also, check how the skill handles the absence of certain files.

## Reference guide to instruction files in Codex {#agent-instruction-discovery}

!!! principle "Engineering principle"
    When running from the project’s root directory, the agent client may not be able to read the instructions from the directory of a separate module. **Check how the working directory affects the selection of instructions and the priority of rules.** For example, additional rules regarding the storage of substitutions in messages may apply during the import of translations.

**Please pay attention to the letter “S”.** By default, Codex looks for the file named `AGENTS.md`. For the existing file named `AGENT.md`, you can set `project_doc_fallback_filenames = ["AGENT.md"]`. In one directory, the original name has priority over the backup name. In other clients, check their own rules for file detection. [Project instructions in Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

When running in a Git project called Codex, it first takes into account the personal settings from the Codex directory (usually `~/.codex`). Then, it collects the rules from the root of the project down to the working directory. From each directory, only one non-empty file is taken. The file `AGENTS.override.md` has priority over `AGENTS.md`. The file that’s closer to the working directory provides more detailed rules.

Let’s say that the team stores the rules for importing translations in the `services/import/AGENTS.md` file. If you run Codex from the project root, this nested file won’t automatically be included in the initial chain of files. If you still run Codex from `services/import`, but the desired rule still doesn’t take effect, check the total size of the instructions that are being loaded. The `project_doc_max_bytes` parameter defaults to a limit of 32 KB. If the total number of instructions exceeds this limit, the client may not receive the instructions up to the local rule. [Order of finding instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

!!! result-check "How to verify the result"
    For example, let’s say that the local instructions require checking substitutions in translations. Run Codex twice, once from the project root and once from `services/import`. In both dialogs, give the same command to check the training file with the omitted substitution. Ask the agent to specify the source of the rule. Compare the path to it, the actual command executed, and the message indicating the omission. If the results match, check where the client obtained the rule in each case.
