# When to turn a check into an agent skill {#agent-skills}

!!! principle "Engineering principle"
    If you keep explaining the same procedure to different agents, **write a skill that specifies when to use it, which steps to follow and what results to expect**. The next agent can choose the right procedure for the task, and the developer can check the report to see which steps actually ran.

Imagine developing a multilingual web application. Button labels and error messages change frequently. One agent adds English text, another completes the translation and a third verifies the release. Occasionally users see the internal key `save` in place of a button label. Each time, the engineer has to explain where the locale files live, which file is authoritative and what to do when their keys differ.

A **skill** describes a repeatable procedure. Try it *manually* first to see which steps a program can handle. If one known command is enough, put it directly in the project rules. A skill earns its place when the agent has to choose an action, interpret the result and pass it to the next step.

| Where to record the agreement | Localization example |
| --- | --- |
| Project rules (`AGENTS.md`) | Before making any changes to the set of messages, check all the supported languages. |
| Script or [a set of tests](#agent-regression-suite) | Read two dictionaries, find discrepancies and return an exit code. |
| Skill (`SKILL.md`) | Identify the reference dictionary, check the translations, investigate mismatches and report the results. |
| Automated CI check | Run the same script whenever the dictionaries change, even if the agent skips the check. |

You can [divide the work of checking documentation](#agent-docs-rules) the same way. The skill helps the agent identify which versions of the guide a change affects. A script checks the commands in the examples.

**Drafting a skill from completed work.** Ask the agent to [compare several successful implementations](#agent-rule-examples) and identify the steps where the developer had to make a choice. For example, a skill for [creating a dialog](#agent-ui-brief) could cover how to find a suitable template, choose which UI states to compare and investigate visual differences. Keep field dimensions and colors in the components and theme. Test the skill on a dialog outside the original set of examples.

## Writing a SKILL.md that checks translation keys {#agent-skill-authoring}

Let’s create a `check-locales` skill for the agent. It checks that the English and Russian locale files have the same message keys (for example, `save` for the Save button). Translation quality requires a separate review.

**For this exercise**, create an empty directory with four subdirectories, `locales`, `tools`, `check-locales` and `md_protocols`. You’ll need Python 3 and a text editor. Run the commands from the project root. You can perform every step manually. To test automatic skill selection, you’ll need an agent client that supports it.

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

The script compares sets of keys. It won’t detect any errors in the translation, and it will ignore empty lines. If the application substitutes a user’s name for `{name}`, this substitution needs to be verified separately. Specify these restrictions directly in the skill description. Otherwise, the agent might declare the translation ready after just one successful execution.

In the Agent Skills format, the `name` value corresponds to the name of the skill category. The agent client can choose an appropriate procedure based on the `description` field. Add the following instruction to `check-locales/SKILL.md`.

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
    In the table of contents of the cookbook, you will find the recipe for “Apple Pie”. The recipe specifies when to turn on the oven and how to check if the pie is ready using a toothpick. The process is structured similarly. The description helps you choose the right recipe, while the instructions guide you through the steps. Finally, checking whether the task has been completed allows you to see if everything was done correctly.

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
    Suppose the agent runs a localization check when all you asked for was the meaning of a word. **Clarify when to use the skill in its description.** Test requests that use similar words for different purposes. Too broad a description triggers unnecessary runs. Too narrow a description can keep the agent from finding a useful procedure.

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
| “Explain why it’s better to translate ‘Cancel’ as ‘Cancellation’ here.” | Discuss the translation, taking into account the purpose of the button. Checking the keys to this question won’t be sufficient. |
| “There’s an extra comma left in the dictionary. Why did the script crash?” | According to the error message, you need to distinguish between errors in reading JSON data and cases where there is no translation at all. |

!!! result-check "How to verify the result"
    Open individual dialogues with the agent to compare keys and discuss translations. Note in which cases the agent chose a skill without any direct hints. If explicit selection works, but automatic selection doesn’t, check the description and settings of the client.

## What to check before updating an agent skill {#agent-skill-provenance}

!!! principle "Engineering principle"
    Suppose you receive an updated skill. The name is unchanged, but the commands it runs may have changed. **Check where the update came from and review changes to the instructions, scripts and dependencies.** For example, a skill that used to compare dictionaries locally might now send strings to a translation service.

Imagine the team has moved the localization checks into `scripts/check_all.py` in the skill directory. Compare the old and new procedures before letting an agent run the update in your project.

1. Identify the source repository and the revision at which the installed skill was tested. Compare the entire skill directory with the proposed revision, including the script and its dependencies. Record the verified commit ID so you can retrieve that exact version later. If you check an archive’s checksum, compare it with the value the skill developer published through a trusted channel.
2. Read the revised command. If comparing dictionary keys suddenly requires a networking library, a production credential or permission to write to the dictionaries, find out which agreed task requires that access. Check where the new package comes from and what else it installs. A name that matches the model’s suggestion is insufficient evidence.
3. Test the update in a scratch directory with sample dictionaries and no production credentials. In a Markdown log under `md_protocols/`, record the revision and the output for both the original dictionaries and a pair with a deliberate mismatch. For an MCP server, likewise verify its source, version and the command that will actually run. [Where permissions are checked](#agent-tool-identity) · [Agent Skills directory structure](https://agentskills.io/specification)

!!! result-check "How to verify the result"
    Run the old and updated skills in isolation on the same test data. Compare the commands they run, the permissions they request and the lists of keys they produce. Also check how each version reports a missing file.

## Reference guide to instruction files in Codex {#agent-instruction-discovery}

!!! principle "Engineering principle"
    A client launched from the project root may miss instructions in a module’s directory. **Check how the working directory affects which instructions the client loads and which rules take precedence.** For example, a module that imports translations may have extra rules for preserving message placeholders.

**Check the final “S”.** By default, Codex looks for `AGENTS.md`. If your project already uses `AGENT.md`, you can set `project_doc_fallback_filenames = ["AGENT.md"]`. Within a directory, the standard filename takes precedence over the fallback. Check how other clients discover instructions before relying on the same behavior. [Project instructions in Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

When you start Codex in a Git repository, it first reads your personal instructions from the Codex home directory (usually `~/.codex`). It then collects project instructions from the repository root down to the working directory. It reads at most one nonempty instruction file per directory. Within a directory, `AGENTS.override.md` takes precedence over `AGENTS.md`. Files closer to the working directory refine the general rules.

Suppose your team keeps translation import rules in `services/import/AGENTS.md`. If you start Codex at the project root, the initial instruction chain won’t automatically include this nested file. If you start it in `services/import` and the rule still has no effect, check the combined size of the project instructions. The default limit for `project_doc_max_bytes` is 32 KiB. If higher-level instructions use the entire allowance, the client may never reach the local rule. [How Codex discovers instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

!!! result-check "How to verify the result"
    Suppose the local instructions require checking for missing placeholders in translations. Start Codex twice, once from the project root and once from `services/import`. Give both sessions the same task using a sample file with a missing placeholder. Ask the agent to identify the source of the rule. Compare the file paths, the commands actually run and the messages about the missing placeholder. If the results match, check where each session got the rule.
