# Building a project harness from an agent's temporary scripts {#agent-harness-growth}

!!! principle "Engineering principle"
    Suppose you have assigned an agent to fix several errors in the application. To verify each correction, the agent writes the code for the application again, creates test data, and collects logs. **Identify the repetitive actions within the project tools, and define success criteria in specific scenarios.** For example, when the input form is changed, only one common action needs to be updated. The scenarios that use this form will still check different user permissions.

The first script for reproducing an error is often only useful to its author. It includes the address of the local server, assumes that the application is already open, and the result has to be found among hundreds of lines of output. In a similar task next, the developer has a choice. They can either ask the agent to set up the environment again, or they can keep the part of the work that has been replicated and verified.

In the [agent’s working environment](#agent-harness), the application framework for a specific project is gradually developed. For example, developers of a collaborative editing system constantly need two users, a document with specified permissions, and the ability to wait for synchronization. If these operations are available through ready-made commands, the agent can immediately check, for example, whether the second user has seen the latest changes made by the author.

```{.text .ascii-diagram role="img" aria-label="Extract common operations from temporary scripts. Each scenario combines those operations with its own expectations. A single command runs the checks."}
One-off scripts
   |
   v
Shared steps         Create a document, invite a collaborator
   |
   +--> Scenario A   Author saves an edit, reader sees it
   +--> Scenario B   Author revokes access, read request denied
   |
   v
Catalog and runner   One scenario or a group of checks
   |
   v
Short result + artifacts from this run
```

!!! analogy "Everyday analogy"
    In a workshop where identical holes are created, a template is used. This saves time during marking, but the diameter of the finished hole still needs to be checked against the drawing. If the results are only compared with the template itself, it’s easy to overlook any errors in the template.

## Which temporary scripts are worth keeping in the repository? {#agent-harness-reuse}

**Review the scripts after the check.** Ask the agent to collect the temporary scripts it used to verify the last change and group them by purpose. For each one, record the input data, the action, the expected result and the cleanup procedure. A full response printed for debugging can usually stay in the investigation log. Repeated user profile setup belongs in a shared helper. If a particular dataset helped reproduce a real bug, keep it with the regression test even if you discard the rest of the script.

**Separate what the test does from what it expects.** A shared helper might create a document and return its ID. One test checks that the author sees the document in the list. Another checks that an unrelated user cannot read it. If the setup code calculates expected permissions using the service’s own logic, a bug can affect both the response and the expected value. The test could pass even if the unrelated user receives the document. In the [command-line example](#agent-script-parity), each test specifies its own expected output and exit code.

**Provide a clear and intuitive interface for command-line tools.** In a collaborative document editing project, the team could provide the agent with three ways to handle checks: viewing the list, running one script, or running the entire group. The following commands illustrate this example. There’s no need to run these commands in the exercise folder.

```text
python3 -m tools.check list
python3 -m tools.check run sharing.revoke --env local
python3 -m tools.check run --group sharing --env local
```

For each scenario in the catalog, list the error it detects, the roles and services it needs, the data it changes and its usual runtime. The agent can then select a check before starting the application. Provide a way to run one scenario to investigate a failure and a group of related checks for acceptance. If descriptive test names and the standard test runner suffice, you can skip a separate wrapper.

For example, for `sharing.revoke`, a record like this can be stored in the directory.

| Scenario property | What you need to know before running it |
| --- | --- |
| Purpose | Check that after the access review is completed, the reader can no longer obtain the text of the document. |
| Setup | Create a document under the author’s name. Grant the read-only permission to the second user. Make sure that they can see the text. |
| Action | The reviewer comments on the resolution. The reader requests the document again. |
| Criterion | According to the service’s terms of service, a repeated request results in a failure, with no text document being returned. The author is still reading the document. |
| Cleanup | Delete the document created by the program. Close both test sessions. |

The first attempt at reading here is essential. If the agent forgets to grant access, the second request will also result in a refusal. Without checking the initial state, this scenario will wrongly confirm that the access review mechanism works.

**Check for transitions to the common tool.** Compare the old and new tests, both on the working version and on versions with known defects. Make sure that all original versions actually run. [How to compare scripts and tests from older versions](#agent-script-inventory)

!!! result-check "How to verify the result"
    Start a new conversation and ask the agent to find the test for revoking access. It should be able to identify the prerequisites, select the scenario from the catalog, run it and report what data remains afterward. If the agent writes another login script, check whether someone looking for that task could find the existing command.

## API harnesses, UI harnesses, and other ways to test a system {#agent-harness-interfaces}

!!! principle "Engineering principle"
    Let’s say that the user has renamed the project. The server has saved the new name, but the old name remains on the screen. **For each requirement, select a point where you can see the desired result.** The API response, the records in the database, and the application’s interface all answer different questions.

You can give an agent two complementary sets of tools for automated checks. An **API harness** sends requests through a service’s application programming interface (API) and checks the responses. In this example, a **UI harness** drives the graphical user interface (UI) and verifies what the user sees after each action.

| What to check | What to make available to the agent | What you can verify |
| --- | --- | --- |
| Command line (CLI) | Running the program with the specified arguments, reading the standard output and error stream. | The output and exit code match the command’s contract |
| Service API | Test accounts, data preparation, sending requests, reading responses | Response code, required fields, refusal for inappropriate roles |
| Web interface | Browser actions, stable methods for finding elements, logs of requests, and snapshots in case of failures. | The user sees the changes, and can complete the action. |
| Dialog appearance | Setting the theme, language, window size, test data, and [comparison with the approved image](#agent-ui-golden) | In the selected state, it’s possible to notice any displacement of the button or a cut-off of the signature. To verify the actions performed by the button, a separate step is required. |
| Mobile app | Management of the emulator, simulation of network failures, restart, application log | The draft version survived the restart and was synchronized when the connection was restored. |
| Data store | Isolated database, reproducible dataset, and comparison of states | The migration preserved the connections between elements. Re-importing the data did not create duplicates. |
| Queues and background jobs | Sending an event, monitoring its processing, testing the notification recipient | One letter was delivered to the intended recipient for a specific event. |

**Where to store the common code.** In `tools/api_harness/`, you can organize the preparation for test users and handling documents. In `tools/ui_harness/`, you can manage the entry into the application and interactions with form elements. For example, if in five scenarios, participants choose from the same list, you can integrate this selection into a single UI harness function. After making changes to the form, it’s sufficient to update the selection method in one place. Each scenario will still check its own results (e.g., whether a user has the right to read or edit certain content).

**How to combine API and UI checks.** Suppose a user renames a project in a diagram editor, but the old name reappears after a page refresh. The agent can create a test project through the API. It needs to rename the project through the browser form because that’s the action under test. Have the agent compare the request sent by the browser, the service response, the value read back from the service and the name displayed on screen.

For [visual reviews](#agent-ui-review), keep a separate action called “harness”. This action opens a form with an already occupied name, and waits for an error to occur. In this way, different agents can obtain images of the desired state in both topics, without the need for manual data configuration.

```{.text .ascii-diagram role="img" aria-label="For a project rename, compare the entered text, request body, service response and subsequent read. Find where the new name disappears."}
Input field      “Alpha” -> “Beta”
      |
Browser request  Old name sent?       -> Check the form handler
      |
Service response Request rejected?    -> Check the reason
      |
Read again       Got “Beta”?
      |
      +-- yes, screen shows “Alpha”   -> Check UI state
      +-- no                          -> Check persistence and cache
```

If there is a delay in the result, determine an acceptable time limit in advance. For background exports, the script waits for the final state of the task based on its identifier. It saves the last available response when the limit is exceeded. A fixed delay can slow down fast executions, and it can also cut off slow executions before the deadline.

**How to detect duplicate notifications.** Suppose, within ten seconds after the event occurs, exactly one email should be sent to the specified recipient. The first email arrived at the second second. If the check is performed immediately, you might miss the copy that arrived at the fifth second. After the interval ends, select all the emails that occurred during those ten seconds from the log of deliveries. Make sure there’s only one email, and verify the recipient’s address. Emails from parallel runs with different IDs won’t be counted. This test doesn’t provide any information about later deliveries.

**Isolation of data.** Assign a unique identifier to each execution. Record which objects were created by that execution. When the process is completed, only those objects should be deleted, including those that resulted from failed checks. If the test service is unavailable or the role cannot be prepared, indicate that the check is blocked. This differs from both successful execution and confirmed program defects.

!!! result-check "How to verify the result"
    Check one of the incorrect name assignments with the browser’s request. If the browser has already sent the old name, it’s too early to start investigating from the database. If both the request and the re-reading are correct, and the screen still shows the old name, then examine the state of the interface and the order in which responses are processed.

## Measuring token savings from a harness {#agent-harness-cost}

!!! principle "Engineering principle"
    Calling a ready-made command can be shorter, while its output is more expensive than writing the code from scratch. **Compare the costs of the entire process, including the creation of tools, reading logs, and repeated attempts.** Savings make sense when the quality of the verification is comparable.

Instead of the entire browser log, the team can return the name of the scenario, the first step in the process, and the path to the details. For example, in case of a renaming failure, the agent will receive such a summary.

```text
FAIL project.rename / run-42
Step: reopen the project
API: “Beta”    Screen: “Alpha”
artifacts/run-42/  request.json  response.json  screen.png
```

The agent starts with a brief summary of the results, and only opens the necessary materials. If every complete log is still included in the request to the model, then the abbreviated summary will be of little help.

Compare [the same tasks in the new dialogues with the agent, without any history of previous attempts](#agent-workflow-eval). Combine the input tokens and output tokens for all calls until acceptance is reached or the task is abandoned. Take into account the repeated attempts and the results of the tools passed to the model.

Let’s say that 2,400 tokens were used to create these common actions. With a single script, one task required 1,400 tokens. With a ready-made script, it required 600 tokens. For three tasks, the total number of tokens used is equal. For four single scripts, it will require 4 × 1,400 = 5,600 tokens. A ready-made script, along with the necessary preparations, will require 2,400 + 4 × 600 = 4,800 tokens. This means that 800 tokens can be saved. This is just a theoretical calculation. In your project, include this in [total costs](#agent-context-cost) and also include support for checks, such as updating actions after changes to the form.

!!! result-check "How to verify the result"
    Provide the agent with the same set of tasks under two conditions: with single scripts, and with pre-written project commands. Compare the percentage of solutions that passed the acceptance process, as well as the total number of tokens used in all attempts, including those that were unsuccessful. Consider the costs incurred in creating and maintaining the harness once only. Ensure that the checks still detect known defects.

A short team can save tokens, but it still takes half an hour to rebuild the environment. Next, we’ll discuss [how to speed up the process from editing to testing in staging](#agent-feedback-cycle). Then, we’ll look at [what makes a successful test run different from a successful acceptance test](#agent-acceptance).
