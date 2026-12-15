# Organizing an independent code review based on risk {#agent-cross-review}

!!! principle "Engineering principle"
    The author of a change and the tests they wrote may share the same mistaken assumption. **Give an independent review agent the relevant requirement, the exact code revision and the command to run it. Ask for an input that makes the program violate that requirement.** A fresh reviewer adds value when they can work out the expected result independently.

Imagine that, at your request, the agent added a page-by-page display of the builds in the API. Its test generates ten builds, requesting five entries per page, and it shows two pages that are filled. To sample the next page, the agent used the time of the last build from the previous page. The service stores the time with precision to the second. If two builds are completed within one second, and the page boundaries are crossed between them, will both pages be included in the history? With data that has unique time labels, this error can be easily overlooked.

Give the second agent the original requirement: “When iterating through the unchanged history, each completed build should be encountered exactly once.” Let the review agent choose the data to be used for the verification process. This can be done by opening a new session in the usual client, or using another tool like [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code). The independence of the results depends on whether the second agent can verify the results without any hints from the author regarding which cases should be considered sufficient.

If you insist on sorting builds by time alone, then the request “Confirm that sorting by time is sufficient” suggests the desired outcome to the reviewer. [Leave the controversial decision open for verification](#agent-design-evidence). Ask for an explanation of when a build might disappear between pages, and compare this scenario with the limitations of the database.

## What to give a review agent {#agent-review-input}

Please specify the source and the commit(s) that need to be reviewed. If there are uncommitted changes in the working copy, please attach the patch and the new files. Provide the agent with the criteria for acceptance, the commands to run, and how to prepare the test data. Indicate which operations are allowed, where the results should be recorded, and which files cannot be changed by the agent. The standard `git diff` without arguments does not show uncommitted files and changes that have already been added to the index. Make sure that the reviewer sees the same version that you want to accept.

**Choose questions related to the potential consequences of possible errors.** For local editing, one reviewer can be assigned several questions. When changing the overall API, it’s useful to divide the checks for storage, clients, and tests among different agents. Each agent should record their findings before comparing them with those of their colleagues.

| Review perspective | What to ask about the build history feature |
| --- | --- |
| Architecture | Follow the request from the project page to the database. Check whether the available configurations in the service are still valid, or whether the new handler is reading the table bypassing the project rules. |
| Partial duplication | Find out how the list in the browser and its export to a file determine the order of the results. Compare the behavior when there are equal dates, even if the functions are named differently. |
| Functional correctness | Take three builds with one temporal label, and two page sizes. Check the identifiers on both pages, ensure there are no duplicates, and complete the inspection process. |
| Ability of tests to catch errors | In a separate copy of the corrected code, remove the condition that requires transitioning to the next page for comparing the numbers of builds with the same time. Make sure that the test detects any loss of a specific build. The test, which calculates the expected list of themes using the same query, may fail to detect errors. |
| Performance | Compare the number of requests to the database and the time taken to respond to these requests for identical stories, both before and after the editing. Check whether each detail is loaded as a separate request for each line. |
| Compatibility | Run the old client with the new API. Determine whether it can distinguish between the last page and an error. Also, check whether it can continue processing pages using the old pointer, if such support is promised. |
| Maintainability | Simulate the addition of a new sorting field. List the places where it is necessary to modify the request, the page pointer format, and the comparison rules simultaneously. |

To correct the errors in the column’s caption, it’s sufficient to check the display and translations. To replace the method of bypassing the history, it’s useful to both verify the data and to run the old client again. An additional agent is justified when it checks for significant risks, for which the team still doesn’t have a reliable answer. Seven rows in the table don’t require seven separate runs.

When reviewing a new dialog, ask the agent to [compare it with an approved dialog serving the same purpose](#agent-ui-review). “I don’t like the button layout” gives the author little to work with. A useful finding identifies where the action order changed, shows the difference in two screenshots and explains what will happen when users press Enter out of habit.

!!! result-check "How to verify the result"
    Open the reviewer’s report and try to repeat the most serious comments. You should be familiar with the code version, source data, queries, expected results, and actual responses. If the agent has only read the code, find the specified condition and decide which execution will confirm his conclusion.

## Reconciling review findings and deciding whether a change is ready {#agent-review-decision}

!!! principle "Engineering principle"
    Several agents may notice different manifestations of the same error. **Group the observations by the confirmed causes, while preserving all ways in which the error can be reproduced.** Check each of them after correcting the issue. One of the clients may continue to use the old implementation.

An example of a task for verifying the correctness of the API in the testing environment of the project.

```text
Check whether you can page through the full build history without gaps or duplicates.
Keep the history fixed during the test. Pick a case at a page boundary.
For each finding, include revision, file, function, inputs, steps to reproduce,
and impact on the client. Distinguish run results from code inspection.
Report any scenarios you could not verify.
Save the report in md_reviews/build-history-pages.md. Leave the implementation unchanged.
```

This is how a report snippet might look. In this example, the API sorts the builds based on the time they were created. If there are multiple builds with the same time, it sorts them based on their IDs. The value returned by the cursor refers to the information that the client sends to the server in order to obtain the next page of data.

```markdown
# Build history review

Revision 82bd913, clean working tree. Finding R1 is open.
The [specification](../md_specs/build-history.md) requires each build to appear once.
Project 7 has only builds 43, 42, and 41. All finished at 10:00:00 UTC on the same day.
GET /projects/7/builds?limit=2 returned [43, 42] and a cursor.
I repeated the request with the same limit and the cursor from the first response.
Expected [41], got []. Build 41 is unreachable through the list in the UI.
In history.py, list_builds discarded all three rows with finished_at < cursor_time.
Verified via the API. I did not run the report export.
```

If the second agent reports that a line is missing from the export, check whether the export uses the same function `list_builds`. For common reasons, add another way of reproducing the issue to the description for R1. If the export loses a line when saving the file, note this separately.

!!! analogy "Everyday analogy"
    Imagine that the lights in two rooms went out at the same time. If only one of the automats was activated, then after removing the cause of the problem, the lights are checked in both rooms. It’s possible that the light in the second room also went out at the same time.

| Situation | Decision before merging |
| --- | --- |
| The reviewer sees the omission, and the performer gets a complete list. | Verify the commits, local changes, time-stamped data, commands, and environment. Re-run the requests for the same set of data. |
| The agents agree on what to do when a new build appears during the inspection process. | Please find the requirement regarding the changing story. If such a requirement does not exist, please discuss the expected behavior with the function’s owner, and document the boundaries of the current release. |
| A mandatory criterion failed | Please provide the performer with an example of a failure scenario. After the issue is corrected, ask the reviewer to repeat the scenario in a new version and check the neighboring scenarios as well. |
| A simplification that can wait | Please write down the consequences of delaying the process, the responsibilities involved, and the conditions for returning to the original situation. For any comments that are delayed, please also include the rationale behind those comments. |

For the unchanged history, you can write the cursor in time and the unique number of the last build from the page. In our example, after build 42, there remains a build 41 with the same timestamp. If the order is chosen correctly, the next page will show earlier builds and builds with the same timestamp but a smaller number. Test this case with three identical timestamps, then add an earlier build and repeat the process. This way, you will test both parts of the condition.

According to the [rules for storing work results](#agent-project-records), the executor saves the commands and results in the `md_protocols/` directory. The agent-reviewer then performs a recheck in a new file called `md_reviews/`, indicating the original comments and the corrected revisions. In the specifications, it’s sufficient to keep the links intact.

```markdown
[Build history acceptance](../md_protocols/build-history.md)
[Recheck of R1](../md_reviews/build-history-recheck.md)
```

**When to complete the review.** According to the required criteria, there must be reproducible results; the comments are blocked by rechecking; the remaining risks are understood by the person responsible for the release. If agents repeat the same finding, it’s better to verify it against the overall code version. A new round of testing is needed when the correction affects another contract or when there are specific doubts that can be verified. The decision to release the product is made by the responsible engineer. If there are only new requests left, [rate them separately from the comments related to the current task](#agent-improvement-triage).

!!! result-check "How to verify the result"
    Please find in the report on the re-verification the version with corrections marked as R1. Also, indicate the versions used on both pages, as well as the results of the export verification. If any issues were encountered during the verification process, it should be clearly stated in the report. It should also be clear what risks remain unresolved, and who made the decisions regarding these issues.

## Do you need to read every line an agent writes? {#agent-review-depth data-edition-fallback="agent-review-decision"}

!!! principle "Engineering principle"
    **First, determine the complete set of changes that need to be made.** Then, select the depth of verification for each part, based on the error price, reversibility of the action, and the quality of independent verification. One line in the conditions for deletion may require more attention from the engineer than a thousand lines of reproducible output from the generator.

Before the review, create a list of all the files that have been changed, added, or removed. Compare this list with the requirements given to the agent. Individually note what has changed in the settings, dependencies, tests, and the build process. If you expected to see changes to the form, but instead, a database migration appears in the list, first determine why this is necessary. To verify a specific solution, sometimes it’s necessary to read the original code that calls the modified function.

| What the agent changed | Where to start reviewing | When to investigate further |
| --- | --- | --- |
| Tooltip text | Verify the meaning, translation and rendering in the dialog | The hint indicates the consequences of an irreversible action. Compare the promises made by the program with what it actually does. |
| A standard form from the UI kit | Study how to connect to the general template. Go through the process of inputting and correcting any errors that may exist. | The agent added its own storage handling or redefined the behavior of the template. |
| One-of-a-kind transformations created by the generator | Read the original schematic and the changes made to the generator. Re-run the generation process. Compare the results and check for any typical cases. | The output cannot be reproduced. There are manual edits or individual fields that are converted according to special rules. |
| Business rules, access rights, transaction boundaries | Read all the decision-making processes in detail, including premature exits and error handling. | It’s not clear which customers use the common path. Find them before acceptance occurs, or connect the system owner to them. |
| A one-off data migration or deletion script | Check the selection of records, the order in which the records are arranged, interruptions, repetitions, and the restoration of data on the copied copies. | The source cannot be restored, and the trial run may have affected additional records. Stop the process until the issue is resolved. |

**When selective reading is justified.** Imagine that the agent added an optional date field to the API description. This resulted in 1,800 lines of code being changed. Of these, 1,760 lines were generated automatically by the system’s generator, while the remaining 40 lines were written manually. The numbers are placeholders. How should we allocate our attention?

1. Please read the changes to the schema and all the manual edits. Clarify the difference between the missing date, a clearly empty value, and a specific date. Check how the previous client will handle the new response.
2. Determine whether the version of the generator, its templates, and parameters have changed. On a clean copy with the new schema, repeat the generation process. Compare **all** of the resulting files with the proposed version. This way, you can detect any manual insertions within the identical code.
3. Check the behavior of the client using independent examples of responses. If there is a match, it means that these files can be obtained from the specified schema under given conditions. The same template error will also be reproduced. For each different way of representing the date, check a separate example.
4. If the output matches expectations, and the templates are known and tested, and all relevant cases are covered, then the team can simply review the characteristic parts of the generated code. If there have been changes to the template itself, then it’s necessary to identify all its users and re-evaluate the scope of the testing.

**What to do when the changes are too significant for a confident decision to be made?** Ask the agent to separate the mechanical changes from the behavioral changes. Require that each part can be tested on its own version, and then repeat the acceptance process for the combined version at the end. A large number of identical lines, written by a model without a reproducible generator, does not provide any basis for selective reading.

> Separate the changes based on the method of obtaining the files. For the generated files, specify the original schema, the version of the generator, and the command to reproduce them. List any manual modifications, including configuration and testing. For each modification, describe the behavior it affects, and show the input data on which this is visible. For now, leave the working copy unchanged.

In the review report, indicate which sections were read in detail, what was verified through re-generation and execution, and any remaining doubts. If the project requires the thorough review of certain files, then adhere to this requirement.

!!! result-check "How to verify the result"
    Let’s say you have re-generated the files and compared them with the edited version of the agent. There’s only one line that differs. In the agent version, this line contains the current date, if there’s no date field available. Can we accept the rest of the changes based on this comparison? First, determine the source of the discrepancy and the requirement for the missing date. Check the client with the old response, without the date field. Even if all the other lines are identical, this one line changes the meaning of the document.

## Checking your own understanding of an agent's fix {#agent-review-prediction data-edition-fallback="agent-review-decision"}

!!! principle "Engineering principle"
    An example from an agent’s report can still be valid even when the data selection criteria are incorrect. **In the new example, first determine the expected result based on the requirements. Then, independently predict the result based on the code.** Any discrepancies indicate a defect or a condition that was overlooked in the requirements.

**Self-review rules**

1. Please define a property that should be preserved for all valid data. For example, when iterating through an immutable list, each element is encountered exactly once.
2. Find the place in the program where it decides whether to include the entry in the results. Adjust the data on both sides of this condition, and make sure to place it exactly at the boundary.
3. Extract the expected result from the requirements. Then, manually process the conditions from the code, including the order of sorting and the limitation on the number of lines.
4. Compare the forecast with the actual implementation. If there are errors in the forecast, identify the first step of the discrepancy. If the program itself is incorrect, pass the input data and the violated requirements to the agent.
5. Change one of the conditions, and repeat the reasoning. This will show whether you understand what factors determine the correctness of the correction.

**Example for independent analysis.** In the API, there are four records related to builds. Builds 43, 42, and 41 were completed at 10:00:00 on the same day. Build 40 was completed at 09:59:59 of the same day. The server first displays the builds that are more recent. If the times are the same, then the build with the higher number is displayed. Two records are placed on the page. The first page contains records for builds 43 and 42. During the traversal of the history, nothing changes.

The agent suggests including all rows with a completion time that is **less than or equal to** the time of the last record on the previous page in the sample. The cursor only shows the time of 10:00:00. Write down the numbers on the second page before proceeding with the analysis.

| Selection rule | Matching records in result order | Second page |
| --- | --- | --- |
| Strictly before 10:00:00 | 40 | 40 |
| At or before 10:00:00 | 43, 42, 41, 40 | 43, 42 |
| Before 10:00:00, or at 10:00:00, if the number is less than 42. | 41, 40 | 41, 40 |

In the sentence, the agent “build 41” passes the selection process, but it doesn’t make it to the second page. The top two positions are still occupied by other candidates. For the last position, the server needs both the time it took to reach that position and the number of the last entry that was displayed. The test, which only counts the number of lines on the second page, will ignore any repetitions.

!!! result-check "How to verify the result"
    Now return the lower build number first when timestamps match. The first page contains 41 and 42. For the same timestamp after 42, select numbers **greater than** 42. Builds with earlier timestamps still follow. Expect 43 and 40 on the second page. Changing the sort order without changing the cursor comparison would be a bug.

## When to use one review agent and when to divide the work {#agent-work-patterns}

!!! principle "Engineering principle"
    Implementers can create incompatible parts of the system. **Before working in parallel, coordinate the terms of the contract, the control examples, and the boundaries of modifications.** After the integration is completed, verify the interaction between the components on the common version.

For now, the reason for skipping the build process is unknown. One agent can sequentially compare the API response, the data in the client’s memory, and the rows in the table. If it’s necessary to verify the corrected solution, assign an independent agent to compare the results with the specifications. If both the client and the service need to be developed simultaneously, first describe the format for data exchange (*contract-first* approach).

For example, agree that the last page should contain `next_cursor: null`. An empty history will return an empty array, along with the same completion indicator. Provide both agents examples of the first, last, and empty pages. Otherwise, the server may return `null`, and the client will have to wait for an empty string and reload the first page again.

Separate the changes made by the client and the service according to the categories. Assign one person to be responsible for the overall API schema, and agree on who will update the generated client code. [Git working trees](https://git-scm.com/docs/git-worktree) help to isolate files. Make sure that agents do not overwrite each other’s test data in the shared database. [Options for organizing agent operations](https://www.anthropic.com/research/building-effective-agents)

!!! result-check "How to verify the result"
    Connect a real client to the modified service. Check that the client outputs all three builds in two requests, and stops after the second page. Repeat the check on the project without any builds.

## Delegating one research question to a subagent {#agent-delegate-research}

!!! principle "Engineering principle"
    Finding dependencies can take up a significant portion of the context of the main agent. **Give the subagent a limited number of questions, a range of search areas, and a format for the verified answers.** The main agent will be able to verify the found dependencies using the original code.

A **subagent** handles a separate task and reports back to the main agent. Suppose `build-status` prints a single word, `passed`. Developers want it to return JSON containing the build number and completion time. Before changing the default output, find out what reads standard output (`stdout`). If you know there’s just one script, open it. If callers are scattered across the project, you can delegate that investigation separately from implementation.

> In this review, check the CI directories, the release scripts, and the examples in the documentation. Identify the consumers of the build-status output. For each of them, specify the file and the line where the response is processed, and what will happen when transitioning to JSON format. Provide one reproducible example. Do not change the files. List the boundaries of the search.

If the execution script compares the entire line with `passed`, then the response `{"status":"passed"}` will violate the comparison, even when the exit code is 0. The main agent opens the found script, checks the condition, and records the dependency in the protocol. Now, it’s possible to implement a separate mode `--json`, where the original format is retained by default. External command consumers can remain outside of the repository. [Example of script analysis](#agent-script-inventory) · [Delegating investigations](https://www.anthropic.com/research/building-effective-agents)

!!! result-check "How to verify the result"
    Take the condition from the found script and test it on both the old line and the new JSON format. Indicate which consumers have been confirmed, and which ones you currently do not have any information about.

## Exercise. How two order lookup bugs can hide each other {#agent-review-example}

!!! principle "Engineering principle"
    The expected response sometimes occurs for the wrong reason. **Check how the program’s response changes when each defect is corrected individually.** Compare the names of the tests that fail. The total number of errors may remain the same, although now a different scenario is causing the failure.

In this exercise, a single function must restrict the search to the selected store and handle whitespace consistently in the order numbers it receives and reads from storage. Work through the three questions in the diagram yourself or assign them to agents reviewing the same revision. Then [compare the findings](#agent-review-decision).

```{.text .ascii-diagram role="img" aria-label="Review behavior, interfaces and duplication in parallel on a single revision. Reproduce the findings and verify the fixes."}
One specification and one revision
  |
  +--> Behavior: whose status does the operator see? ---+
  +--> Interface: where does store go? -----------------+
  +--> Duplication: where are numbers compared? --------+
                                                        |
  +-----------------------------------------------------+
  v
Compare the agents' reports and reproduce the failures
  |
  v
Decide what to do about each finding
```

For each request, obtain the expected result from the original data. [Example of independent acceptance](#agent-independent-verification)

**For practice purposes, you will need Python 3 and a terminal.** Save the [working service](#agent-order-example) and the [set of five tests after acceptance](#agent-regression-suite) in a separate directory. Make sure that `python3 -m unittest -v test_orders` runs successfully. Below is an “simplified” version that the agent might propose. To test its consequences, replace only the `find_status` definition in the copy.

```python
def find_status(orders, store, number):
    key = number.strip().casefold()
    for order_store, order_number, status in orders:
        if order_number.casefold() == key:
            return status
    return None
```

Before reading the analysis, examine `find_status` from three angles. What status will the operator at Passage see for A-17? Where does the function use the supplied store code? Does it treat spaces in the input number and the stored number the same way?

| Reviewer | Observation | Implication |
| --- | --- | --- |
| Agent reviewing lookup behavior | The command `python3 orders.py --store passage --number A-17` prints “Ready for pickup”. The expected output would be “Shipped”. | The error was confirmed by the operator’s request. Such a status does exist, but it applies to another store. |
| Agent reviewing the function’s interface | The team passes in `store`. The function reads `order_store` from each order record. However, it does not compare it with `store`. Instead, it returns the status of the first matching number. | The cause of the first error has been identified. There is no need to change the arguments of the command to correct this error. |
| Agent checking for duplicate code | The number from the request is processed using `strip().casefold()`. The number from the order record is processed using only `casefold()`. For `depot / b-04`, the program returns “Order not found”. | A separate discrepancy has been identified. The existing rule `number_key` works for both sides of the comparison. |

**Why did one of the tests pass by chance?** In these data, only Depot has the value `" B-04 "`. In the incorrect function, spaces in the input data hide another error - a missed comparison between stores. Check how the two results change after making corrections step by step.

| Lookup version | `depot / b-04` | `passage / B-04` |
| --- | --- | --- |
| Code above | Order not found (incorrect) | “Order not found” is the expected response, but the lookup failed because of whitespace. |
| Only the order number comparison has been fixed | Being packed (correct) | Being packed (wrong store’s order) |
| Store comparison restored as well | Being packed (correct) | Order not found (correct) |

**Compare the names of the failed tests.** With the erroneous function from the listing, run `python3 -m unittest -v test_orders`. Then, list the names of the tests marked as `FAIL`. To get the average line number of the table, replace only the condition in the loop, `if order_number.casefold() == key:`, with `if number_key(order_number) == key:`. Run the test again.

In both runs, three out of five tests failed. The composition of this trio has changed. Now, `test_spaces_in_source` passes, but `test_missing_in_selected_store` fails. We’ve learned how to find B-04 with spaces in the source code. At the same time, it became clear that the store filter was missed, because the program found this order for Passage.

After checking the reviews, return the correct function and run all five tests. If you still find copies of the same rule for different tasks during the review process, [evaluate whether it’s necessary to change the boundaries of the modules](#agent-codebase-growth). Summarize the results based on the [checklist for agentic development](#agent-practice-checklist). How to [document repetitive checks as skills](#agent-skills) will be discussed using an example of checking the translation of text in a web application.

!!! result-check "How to verify the result"
    For each risk mentioned in the report by the agent-reviewer, find the results of the verification for the specified version of the code. For example, the risk of handing over someone else’s order can be confirmed using the A-17 command and the program’s response. If the verification couldn’t be carried out, indicate what exactly remains unknown and why.
