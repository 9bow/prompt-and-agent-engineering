# Continuing when the agent becomes unavailable {#agent-execution}

!!! principle "Engineering principle"
    Imagine that the dialogue with the agent was interrupted during the editing of the project. **First, determine which actions have been completed and which processes are still ongoing.** This determines whether it’s possible to transfer the task to another agent, without losing the files or having to re-run the operations.

The client may stop responding when the limit is reached, the model becomes unavailable, or the connection is severed. If it’s possible to wait for the service to be restored, save a working copy of the data and continue in the same dialog window. If it’s necessary to transfer the work immediately, determine which parts of the system are unavailable. Two different applications can use the same model provider or share the same account limit. Switching to another application in such cases may not result in any changes.

It is important to distinguish the state of the dialog from the state of the project itself. For example, if an agent starts generating the client library based on the API description, but then the response stops coming in, the generator process can still continue to write files. If another agent starts modifying the same files at the same time, one process may interfere with the work of the other.

## What to save before pausing an agent session {#agent-handoff}

To continue the short task with another agent, it’s usually sufficient to have a working copy of the original code, an understanding of the changes that need to be made, and a team of people who have already tested the changes. For tasks that can be continued by another person, it’s useful to divide the information related to where the work will be done.

During [long periods of autonomous operation](#agent-autonomy-run), save the results after each completed set of changes. If the agent client is disconnected, the next executor will still have the edits, report, and identifier of the last task that was executed.

| What to hand over | Why the conversation alone isn’t enough |
| --- | --- |
| Purpose, acceptance criteria, and the status of the proposed solution | If the developer requests cache addition several times in the communication process, the next agent may consider the [hypothesis regarding the reason for the delay](#agent-design-brief) as an agreed-upon decision. Please indicate what has been measured so far, and what still needs to be verified. |
| Revisions, local changes, new files, and data for verification | The name of a branch does not indicate any uncommitted changes or files that still exist in Git. |
| Environment and exact command | In the other terminal, the working directory, the version of the program, and the available services may differ. |
| The final actual results and open questions | The phrase “I’ll start the tests now” indicates a certain intention. It doesn’t prove that the checks were carried out successfully. |
| Running processes and pending external operations | A new attempt may result in the files being overwritten or the external actions being repeated. |

In the Git repository, start by checking the current revision using `git rev-parse HEAD`. Also, check the status of the working copy using `git status --short --branch`. Finally, compare the differences between the tracked files and the commit history using `git diff HEAD`. The new untracked files should not be included in this diff. If you continue working in a different environment, transfer the necessary files along with their changes. Make sure that the same version of the source code is still available there. Do not include any working secrets in the protocol.

**If the agent client automatically truncated the conversation history.** After compacting, the agent may remember the command to run the generator, but it may have lost the last output of that command. First, [compare the task status with the protocol](#agent-compact-check) and check whether the process is still running. If there is no result from the command in the summary, it’s not yet time to re-run the command.

If the generation process is still running, check to see if it is writing files. Wait for the process to complete, or stop it in a coordinated manner. Only then should you transfer the rights of writing to those same files. Meanwhile, another agent can investigate the documentation or take a separate copy of the source code.

!!! result-check "How to verify the result"
    Imagine that access to the email correspondence has been lost. Can another developer obtain the same version of the code, find new tests, and distinguish between a completely generated library and a partially updated one? For a repository without Git, prepare a snapshot of the working directory with the source code and new tests. An example of a minimal such directory can be found in the practice examples - [source file](#agent-order-example) and [test set](#agent-script-parity).

## One Markdown log per agent session {#agent-work-journal}

!!! principle "Engineering principle"
    The agent’s promise to check the compatibility within an hour can easily be taken as a completed task. **Separate the actions that have been taken from the plans, and also distinguish observations from assumptions.** In case there is a sudden interruption, it will be possible to continue from the last confirmed point.

One of the options for the team is to save the [working protocols](#agent-project-records) in `md_protocols/`. In the file name, specify the start time of the session in UTC, the task, and the name of the agent client. For example, `20261210T101500Z-api-client-codex.md`. It’s useful to add new entries after reproducing errors, making significant changes, completing checks, and before performing actions whose consequences are difficult to recover from.

```markdown
# Client library update

- Goal - handle server responses that omit an optional field.
- Base - commit 829af17. Local edits in api/schema.json.
- The new file tests/test_optional.py is still untracked.
- At 10:15 UTC, python3 -m unittest -v tests.test_optional
  exited with code 1. The client requires the description field.
- Generator started at 10:20 UTC. Completion unconfirmed.
- Next step - check the generator's status and rerun the test.
```

The complete build log can be stored separately. In the protocol, it’s sufficient to include links, commands, and a detailed description of any errors that occur. If the command triggers checks in CI, save the link to the specific execution, rather than the URL of the last build of that branch.

!!! result-check "How to verify the result"
    Please find one statement in the last entry that describes the result and the basis for it. If the protocol ends with the words “run the generator”, it cannot be concluded that all output files are already ready.

## Resuming work from a previous session log {#agent-resume-journal}

!!! principle "Engineering principle"
    After the last entry is recorded in the log, the agent can still modify the project files. **Compare the log with the actual state of the working copy before making any new changes.** Any discrepancies may indicate that some of the work has already been completed, or that the new agent has opened a different version of the project.

Start with a [brief review in read mode](#agent-session-warmup). First, perform a safe local check. If the version, data, and environment are consistent, and the error has disappeared, then check what files have changed between two runs. In another versioning scenario, first determine which version needs to be committed.

> Read the client update log. Check the source code, new files, and the status of the generator. Do not make any changes yet. If the generation is complete, repeat the test for the optional field. Report what has been confirmed, where the log is outdated, and what the next steps are.

Suppose the generator log contains the exit code. The next agent has located the updated response class and rerun the test. Here is what the agent might record in its session log.

```markdown
# 11:00 UTC. Verification after handoff

The generator log shows exit code 0. The response class changed in the working tree.
Rerunning python3 -m unittest -v tests.test_optional succeeded with exit code 0.
The schema changes still await acceptance.
Check responses from the previous server version and run the full test suite.
```

For [operations involving lost service responses](#agent-recovery), first determine its actual outcome. A retest and re-sending of the email have different consequences. If the task is expected to take several days, please [select the steps to be tested in advance](#agent-multi-session).

!!! result-check "How to verify the result"
    The next agent should report the already confirmed results and the nearest unfinished checks. If no new tests are found, check whether the file itself was transferred. Creating a second test based on a summary might conceal the original error.

## Continuing on your own without the agent or the chat history {#agent-human-handoff data-edition-fallback="agent-resume-journal"}

!!! principle "Engineering principle"
    If the work stops after the agent is disabled, the cause may be related to the infrastructure, inaccessible data, or simply because no one understands the latest changes. **Determine the first step that a developer cannot perform independently.** Each type of dependency requires its own solution.

The availability of the agent and the ability to maintain the code created by it are two different aspects of the project. [Switching to another model provider](#agent-portability) can help in cases where the first provider is not available. This option allows the team to keep their tools and materials. However, it does not restore the test files, which existed only in the temporary directory of the previous agent.

**How to verify the independence of the team.** Choose one important task for the project (for example, releasing a client library). Suggest that the developer who did not participate in the dialogue with the agent go through the following steps based on the materials in the repository.

1. Determine which revisions are being checked, and which actions have already been completed. If the code generator is still working, wait for confirmation that it has completed its tasks before making any further changes.
2. In a clean, working copy of the original code, prepare the environment and the data required for the project documentation. To reproduce the results, use a safe local example.
3. Formulate the expected result based on the description of the function. Execute the standard command, and explain the first discrepancy that occurred.
4. Please indicate the portion of the code from which the diagnosis should begin. Also, name the test that will help distinguish the suspected cause from other possible causes.
5. Save the missing instructions, anonymous data, or tests that are still present in the project. Repeat the problematic steps on a clean copy of the project.

**Example from a client library project.** The older version of the server sometimes returns documents without the optional `description` field. According to the contract, the client must display an empty description. The agent updated the library, but became unavailable before the acceptance process could be completed. How can we figure out what exactly is missing from the command line?

| First obstacle | Where to look for the cause | What to change in the project |
| --- | --- | --- |
| The test can only be executed using the button in the agent client. | The command doesn’t have a separate command for starting or accessing the environment. | Describe the dependencies and add a command available from the terminal to the harness. |
| There is a team, but the file with the old response is missing. | Sample data stayed in the agent’s working directory | Save a minimal, anonymous response, along with its way of being uploaded. |
| The test indicates that there is no field available. The developer doesn’t know whether this is acceptable or not. | No active requirements have been found for the old version of the server. | Verify the contract and write down an example of the expected behavior alongside the test. |
| The expected behavior is known, but the location of the failure is unclear. | It’s not clear at what stage the field becomes mandatory. | [Follow the data path](#agent-trace-behavior) from reading the response to outputting the description. |

If the client library interrupts the process of parsing the server’s response when there is no `description` field, then changing the description in the window won’t fix the issue. If the library returns an empty description, and the application fails to open the document, then check the code that displays the description on the screen. One user complaint can lead to both of these issues.

!!! result-check "How to verify the result"
    Give a colleague two server responses. The first omits the field, and the second contains the text “May”. Without reading the chat history, your colleague should be able to run the check, show where a missing field becomes an empty description and verify that “May” survives. The second case rules out a fix that always displays an empty string.
