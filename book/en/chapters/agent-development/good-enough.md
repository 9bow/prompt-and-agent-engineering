# Good enough - knowing when to stop improving a feature {#agent-good-enough data-edition-fallback="agent-entropy-routine"}

Suppose you ask an agent to improve CSV export. It fixes a bug that dropped rows and makes exports faster. At the next review, it suggests caching reports. One more round adds a configurable expiration time and a background job to clear the cache. Now you have to investigate why users sometimes download an outdated report after correcting the data. When should you have stopped?

**The “Good Enough” principle helps to determine when it’s appropriate to stop further refinement.** The user can perform the task under real-world conditions, with all required requirements being met and verified. However, the expected benefits of the next iteration no longer justify the costs and risks involved. This decision applies to the current version of the product. If there are changes in the load, the emergence of new users, or the discovery of defects, the issue can be revisited again.

For the developer, there are two separate questions here. **Can we accept the current version? Is it worth ordering another improvement?** Sometimes, the answer to both questions is “no”. For example, the export process loses lines of text, and the agent has already exhausted its budget for attempts at fixing the issue, so it repeats the same correction. Automatic editing should be stopped. The defect remains unresolved.

## Why “improve it again” can turn into an endless task {#agent-improvement-loop}

!!! principle "Engineering principle"
    The instruction “find five more improvements and implement them” specifies the number of sentences required. It leaves open the question of what properties of the product need to be changed. **Before making any new changes, you must specify a specific deficiency in the current version, and determine how to ensure that it is fixed.**

Imagine that the agent is given two instructions in a row. First, “make the export more flexible.” The agent chooses to set the delimiter for CSV fields in its settings. Then, “simplify the report processing.” Another agent removes this setting, because the only program that can read the report accepts only commas as delimiters. If we ask to increase the flexibility again, we can go back to the first option.

```{.text .ascii-diagram role="img" aria-label="A request for flexibility adds a setting. A request to simplify the form removes it. Without a real use case to decide between them, the cycle repeats."}
     +----> “Make exports more flexible” ----> Add delimiter picker
     |                                              |
     |                                              v
     +----- Remove delimiter picker <---- “Simplify the export form”
```

**How does excessive complexity arise?** If every sentence is accepted, then the previously added capabilities themselves become a source of new challenges. To configure this, there needs to be a way to store the values. For the stored values, it’s necessary to choose between user settings and project settings. For incompatible separators, error handling is required. All three tasks seem reasonable, until someone asks whether it’s necessary to choose a separator at all.

If you have requested to have the separator settings changed several times, [give the agent the opportunity to review the original idea](#agent-design-pressure). Ask them to find a program that requires a different separator, and a file example that it cannot read. Make sure to note that if there is no such user who requests this, then the settings can be left unchanged for this release.

**How to break out of a loop.** Separate the identification of flaws from the decision to modify the code. Ask the agent to first show us who is facing the problem, under what conditions it occurs, and what will happen if the program remains unchanged. Allow the agent to complete the review without any objections. If two recommendations conflict with each other, note which property is more important to the user and why.

If you want to **compare several options**, ask the agent to consider them on a single original version. For example, compare three ways of speeding up the export process using the same files. Based on the results, you can choose one option or keep the original version. When applying all three modifications in sequence, it will be difficult to determine which one was more effective.

!!! result-check "How to verify the result"
    Let’s say that the agent offers to revert the choice of the separator, so that the user can open the report in another program. Determine whether this program is among the supported users, and which files it cannot read. If there is no such need for now, save the option to revert to the previous choice and conclude the discussion regarding the setting.

## Deriving feature requirements from real operating conditions {#agent-real-constraints}

!!! principle "Engineering principle"
    The function can have many technically possible applications. **Select the scenarios in which the team is responsible, and describe the consequences of failing to fulfill those responsibilities in each of them.** The frequency of use helps to assess the benefits that can be gained, while the severity of the consequences helps to identify rare situations that cannot be ignored.

To evaluate the task, it is necessary to observe the user’s behavior, use anonymized sample files, data on load, and contact support for assistance. Please specify for which period the data will be collected. A weekly sampling may not provide any useful information for preparing the annual report.

| What to find out before optimizing | How the answer affects the decision |
| --- | --- |
| Who receives the result and what do they do next? | If a program is used to automatically read CSV files, then the format is limited by the requirements of that program. |
| How often is this operation performed, and who is waiting at that time? | In an interactive report, it’s important to have a delay before the next action is taken by the person. For night-time processing, it’s crucial to ensure that it’s ready by the start of the next stage. |
| What is the usual volume, and what maximum volume is promised to be supported? | Check both the characteristic set of data and the upper limit. Write down the forecast for growth separately from the measured volumes. |
| What will happen in case of an error, and is it possible to fix it? | Re-downloading the file and restoring the lost data require different measures. |
| Who will be responsible for supporting this additional mechanism? | For a new batch of tasks, someone will have to go through the pauses, repetitions, and unfinished operations. |

**Example project.** Five analysts upload reports once a week. On a regular week, there are about 200 lines of text in each report. By the end of the quarter, the number can reach up to 500 lines. After that, the analysts upload the reports in CSV format into the verification program. The team has agreed to support reports with up to 500 lines. Increasing the amount of data to a million lines is currently only mentioned in the proposal submitted by the agent.

To compare, let’s consider another project. In this case, the report for a single day contains millions of lines of text, and it cannot be stored in the process’s memory. Reading and writing in parts eliminates any potential failures during reproduction. In the first project, similar processing will require its own justification. For example, measurements show that even 500 lines with large text fields exceed the available memory.

!!! result-check "How to verify the result"
    Ask why the team chose a limit of 500 lines. In this example, there are both quarterly data and agreements with customers. If only the average size of the files is known, then please request information about the peaks in file sizes. Additionally, agree on what the user will see when the limit is exceeded.

## Defining completion criteria before the first edit {#agent-done-criteria}

!!! principle "Engineering principle"
    If the team clarifies the goal after each report from the agent, the work can continue even after the initial task is completed. **Please write down the required results, testing conditions, and boundaries for the current release in advance.** Consider the new requirements separately, even if they can be implemented easily together with the main revision.

When working with agents, it’s convenient to combine several engineering rules together.

- **Definition of Done (criteria for the team’s readiness).** Discuss what needs to be done for any accepted changes (for example, passing mandatory tests, obtaining reviews, and updating the relevant documentation). Add these criteria to the list of acceptance criteria for a specific function.
- **KISS - Keep it simple.** Among the options that meet the requirements, choose the one that is easiest to explain, verify, and maintain. A short function that silently loses some of its data doesn’t qualify as a good choice.
- **YAGNI (Postpone what isn’t necessary for now).** Document the events that will require expansion in the future. For example, you can return to the choice of format when there is a second user with different requirements for the file.

**Example of acceptance of export.** Suppose the analysts agree to wait for the finished file for up to five seconds. They confirmed that they can continue the verification process without any significant interruptions. This threshold applies to this workflow. For another team, the acceptable time may be different.

| Requirement for this release | How to demonstrate compliance |
| --- | --- |
| All selected lines, up to 500 in length, will be included in the CSV file without any loss or repetition of data. | Upload the test exports to the comparison program. Compare the numbers and values of the fields with those in the original text, including the commas, quotes, and line breaks. |
| An oversized report cannot pass for a complete one | Select 501 lines. In this project, it is expected to have a clear message indicating the limit on publishing a file that has been truncated. |
| The file is available for download no later than 5 seconds from now. | On the configured staging environment, perform five runs for 500 identical lines of code, without having a pre-made copy of the report available. Measure the time taken from the request to the moment when the entire file is available. |
| Recipients cannot download a partially written file | Stop the recording in the middle in the test environment. Make sure that no new incomplete exports have appeared among the available files. |

**What was left outside the scope of support.** In this release, only one CSV format is supported. Scheduling deliveries and configuring the format by the user require separate tasks. Even with five successful runs, the time taken will still be as described above. If multiple analysts are downloading reports at the same time, add corresponding load testing measures.

!!! result-check "How to verify the result"
    Let’s say that the first four runs of the export process took 4.1 seconds, 4.3 seconds, 4.2 seconds, and 4.4 seconds respectively. The fifth run took 5.5 seconds. The average time is 4.5 seconds. Can we accept this speed of export? The team has limited the duration of each test run. Therefore, the last result needs to be analyzed further. We cannot simply change the criterion to the average over the last few runs.

## Diminishing returns - what would one more iteration buy? {#agent-diminishing-returns}

!!! principle "Engineering principle"
    The first adjustments can eliminate the most expensive part of the operation. **To decide whether to proceed with the next iteration, compare its expected benefits with those of the last verified version.** The savings that have been achieved through previous adjustments will continue to be available even if you decide to stop now.

**Decreasing returns** occurs when, for comparable costs, each subsequent change brings a smaller additional benefit. The overall improvement may still seem significant. Ask the agent the following question: “If we keep the last verified version, what exactly will be lost for the user?”

Let’s consider the conditional results of the acceleration for one report. On the horizontal axis, the successive changes in implementation are shown. On the vertical axis, the practical benefits for the expected user are indicated in seconds of time saved per export. The original version took 20 seconds. The points after the fourth iteration show what would happen if the optimization continued.

```{.text .ascii-diagram role="img" aria-label="Time saved relative to the original 20 seconds rises quickly to 15 seconds at iteration four and then barely changes."}
Time saved per export, seconds
   ^
16 |
15 |                               *-------*-------*-------*
14 |                       *------/
   |                   ___/
12 |               *--/
   |             /
10 |           /
   |         /
 8 |       *
   |      /
 6 |     /
   |    /
 4 |   /
   |  /
 2 | /
   |/
 0 *-------+-------+-------+-------+-------+-------+-------+--> Iteration
   0       1       2       3       4       5       6       7
                                   |
                         Export time 20 - 15 = 5 s
```

| Iteration | Export time | Total time saved | Time saved by the last change |
| --- | ---: | ---: | ---: |
| 0. Baseline | 20 s | 0 s | - |
| 1 | 12 s | 8 s | 8 s |
| 2 | 8 s | 12 s | 4 s |
| 3 | 6 s | 14 s | 2 s |
| 4 | 5 s | 15 s | 1 s |
| 5 | 4.8 s | 15.2 s | 0.2 s |
| 6 | 4.7 s | 15.3 s | 0.1 s |
| 7 | 4.7 s | 15.3 s | 0 s |

For each version, the time taken for the slowest of the five tests is indicated in the table. On the graph, the values are rounded to whole seconds. On the fourth iteration, the time taken for the slowest test falls within the acceptable range. If all other requirements are also met, then it’s possible to stop here. In a real experiment, repeat the measurements under comparable conditions. If the variation in time is similar to what is expected from the proposed improvement, then it’s too early to claim any improvement.

**How to evaluate the fifth iteration.** In our example, each of the five analysts exports one report per week. We will use 50 working weeks for the calculation. Over the year, that amounts to 250 exports. From the table, we know that the slowest execution time has improved by 0.2 seconds. To evaluate the annual savings, we need to calculate the average improvement in characteristic data. Let’s assume that a series of measurements shows that the improvement is also 0.2 seconds per execution time.

```{.text .ascii-diagram role="img" aria-label="Saving 0.2 seconds per run saves 50 seconds over 250 runs a year. Over 90,000 runs the same improvement saves five hours."}
                Savings per run: 0.2 s
                         |
             +-----------+-----------+
             |                       |
       250 runs/year          90,000 runs/year
             |                       |
        250 x 0.2 s            90,000 x 0.2 s
             |                       |
             v                       v
      50 seconds/year          5 hours/year
```

In the right branch, another project is considered. This project has more frequent exports. The savings over one year amount to 18,000 seconds, or five hours of total waiting time. To evaluate the savings in working time, it’s necessary to determine whether the waiting time interrupts the person’s work. If the exports occur in the background, it’s also important to see whether the next stage starts earlier and whether the computational costs decrease.

**How to compare the benefits with the costs.** Suppose it takes one hour of developer time to implement and maintain the optimization in the first year. To achieve a total reduction in expected time of one hour, it would be necessary to perform `3 600 / 0.2 = 18 000` runs. This is an estimate of the time required. For a monetary evaluation, consider the cost of labor involved, the expenses related to infrastructure, and what proportion of the expected time can actually be utilized.

**Why the overall value can decrease.** Suppose an agent offers to save another 0.2 seconds by using the cache of already generated reports. If, after updating the original data, the cache still returns the same values, analysts will have to spend time rechecking the data. But if the current values are mandatory, then this option won’t even be considered for acceptance. The chart shows just one possible scenario. Sometimes, a subsequent fix can correct a serious flaw and bring more benefits than all previous fixes combined.

!!! result-check "How to verify the result"
    In our example, the export process was accelerated by 14 seconds for the first three iterations. However, it still takes one more second to reach the threshold. The fourth improvement is justified by the agreed-upon requirements. For the fifth iteration, with 250 exports per year, a separate improvement is needed. If cache management requires monthly checks, explain what real problems this will solve, beyond saving 50 seconds in waiting time per year.

## Which of the agent's suggestions should you implement? {#agent-improvement-triage}

!!! principle "Engineering principle"
    The reviewer’s report may contain violations of the contract, ideas for the future, and comments regarding style. **For each sentence, determine what would happen if no corrections were made in this edition.** Based on the feedback, it’s easier to decide whether to make corrections, conduct additional reviews, or complete the work.

| What the agent reported | What the developer should verify | What to do |
| --- | --- | --- |
| Confirmed bug | On what data is it reproduced, and what are the consequences for the user? | Fix the blocking defect before acceptance. For the rest, make a clear decision regarding their priority. |
| Violation of a mandatory requirement | Which condition was not met during the acceptance process, up to a specific value. | Leave the task open and re-check it after making any corrections. |
| Plausible failure with serious consequences | Under what conditions can a failure occur, and what measures are already in place to address such situations? | Run a targeted check before deciding to release |
| Measurable improvement | How much benefit does correcting the characteristic load bring? And what is the value of its support? | Agree that if the benefits outweigh the costs, and all other conditions are met, then it’s acceptable. |
| A feature for a possible future user | Whether a confirmed need and a deadline exist | If there is no need to specify the condition for returning to the original idea, then |
| Different code structure or style | Is there any violation of the project’s rules, or is there a specific challenge in terms of support? | In cases where the options are equivalent, it’s better to keep the current setting, so as to avoid unnecessary rechecks that wouldn’t bring any real benefit. |

**Example from a mobile application.** The team is working on improving the search functionality for the address book. The agent suggests searching by part of the phone number, taking into account any spaces in the number, and creating a separate search service. It’s known from support requests that users often copy the number with spaces, resulting in users not being able to find the contact information. This issue can be addressed by correcting the handling of spaces in the search results. To solve the problem with a separate service, it’s necessary to determine what’s missing from the existing search functionality (for example, at what point the number of contacts becomes too large for the current system to handle).

**How to account for the benefits of the team’s efforts.** If eliminating duplicates allows for changes to the rule in one place next time, then the user may not notice any difference today. The basis for such adjustments is based on the history of discrepancies and repeated corrections. Evaluate [how many future changes will be required to make the refactoring worthwhile](#agent-growth-lab).

!!! result-check "How to verify the result"
    Let’s say that the agent found a violation of the project’s mandatory rules in the code, and suggested that the currently used library should be replaced. Please explain why it’s not possible to follow those rules using the current library. A confirmed problem doesn’t necessarily justify the entire proposed solution.

## Which release requirements must hold even under deadline pressure? {#agent-quality-gates}

!!! principle "Engineering principle"
    The average response time, or the percentage of successful operations, may seem good when there’s only one serious violation. **Please check the mandatory restrictions separately. Winning on one criterion does not compensate for violating another mandatory condition.**

For a specific project, list the violations that prevent its release from happening. Indicate who makes the decisions when data-related risks are insufficient. The list can include aspects such as data integrity, access control, confidentiality, accuracy of calculations, mandatory security requirements, and compatibility with existing clients.

**Example:** The service generates calculation reports for several departments. Each recipient should only see their own department’s report, and the completed file should be delivered within no more than five seconds. After optimization, the report can be generated in just one second. However, there is a row from another department in the exported file. Even if all other files are correct, this violates the required access conditions. The release of this flawed file should be stopped. Also, check how the service selects rows during a re-question and when delivering a previously generated file.

```{.text .ascii-diagram role="img" aria-label="Report acceptance. A shows another department’s rows in one second. B shows the correct department in seven seconds. C shows only the correct rows in four seconds and passes both checks."}
                   Does every row belong to the right department?
                                Yes                   No
                       +---------------------+---------------------+
 Up to 5 s             | C. 4 s              | A. 1 s              |
 inclusive             | Both criteria met   | Other team's rows   |
                       +---------------------+---------------------+
 More than 5 s         | B. 7 s              | Both criteria       |
                       | Over time limit     | violated            |
                       +---------------------+---------------------+
```

**If the necessary conditions haven’t been checked yet.** Identify which evidence is missing. For example, the test set contains only one subgroup. With such data, it’s impossible to distinguish between a valid sample and an error-prone result. Add a second subgroup, and determine in advance which rows should be included in the file. This can be done using fictional data.

!!! result-check "How to verify the result"
    Version C meets both conditions in the diagram. Does that prove every amount was calculated correctly? To check the arithmetic you need an independent example with a known result. If accurate calculations are a release requirement, acceptance remains open until you have that evidence.

## Setting an iteration budget and stopping the agent at the right time {#agent-iteration-budget}

!!! principle "Engineering principle"
    **Specify the maximum number of attempts and separate conditions for early termination of the process.** In the instruction “up to N iterations,” the number N defines the upper limit on the number of attempts. Proofs that the task has been solved are required for acceptance. If the conditions are met from the first attempt, the remaining attempts can be skipped.

**What counts as an iteration?** It’s convenient to consider the testing of one hypothesis as an iteration for refining a single function. The agent proposes a hypothesis regarding the cause of the problem, makes limited adjustments, repeats the agreed-upon tests, and compares the results with the previous version. Running five tests with one adjustment in this process constitutes part of one iteration. If the costs are significant, additionally limit the working time and [the cost of all model calls](#agent-context-cost).

**How to make a decision after another review.** First, evaluate the current version according to the agreed-upon criteria, including the mandatory review. If an important review has not been carried out, the readiness remains unconfirmed. In the case where only assumptions about defects exist, the next step could be collecting data without changing the code.

```{.text .ascii-diagram role="img" aria-label="Check the mandatory conditions first. When they hold, close the original task and evaluate any further improvements separately."}
           Are all mandatory conditions verified?
                    /                    \
                  yes                     no
                  |                        |
                  v                        v
        Finish the task           Budget left and a
        Log new ideas separately  testable next step?
                                      /         \
                                    yes          no
                                    |             |
                                    v             v
                            Test the step    Stop trying
                            Reassess         Leave task open
```

**When to stop before reaching the limit.** If the agent repeats the same changes over and over again, or alternates between already tested options, or suggests weakening the test in order to ensure successful execution, ask for a new reason for the next attempt. If no such reason exists, keep the results and decide which data or assistance is needed to continue. Going beyond the agreed-upon limits requires a separate decision from the developer.

**Example with a limit of five iterations.** The importer loses the last line of the file. On the first iteration, the agent corrected the processing of files with line breaks within quotes. There was still an error in the file during the subsequent checks, without any final translation of the lines. On the second iteration, the agent corrected this issue. Both previous and new checks have been passed, and the results have been confirmed during the review. To replace the import library, separate justification is required. The remaining three attempts can be skipped.

If, after the second revision, the error still persists, and the agent suggests returning to the first version with the same data, then stop the loop. Save the original file, the tested hypotheses, the results of each run, and the last version without any further regressions. Also, indicate that the original defect remains.

!!! result-check "How to verify the result"
    Please read the final report. Can you distinguish between the function that was adopted and the operation that was interrupted due to the known defect? There’s also a third possible outcome. Its readiness is currently unknown, as the necessary checks are not available. The number of attempts made doesn’t determine any of these outcomes.

## Writing a good enough rule in AGENTS.md and in an agent task {#agent-good-enough-rules}

!!! principle "Engineering principle"
    **In the repository’s rules, establish the order in which decisions are made.** In a specific task, specify the data, thresholds, and budget involved. This way, the stopping rule will apply both to exports and to searches, as well as to background tasks with different requirements.

Below is an example of a `AGENTS.md` file for a team that accepts changes after independent reviews.

```markdown
## When to stop refining a feature

- Before editing, identify the problem, the affected scenario, and how to test it.
- Compare each attempt with the last verified version.
  Report regressions and skipped checks as well.
- Once the criteria are met, stop editing and submit the result for review.
- If there is no new testable hypothesis or the budget runs out, stop.
  State what remains unresolved and what you need to continue.
- Never weaken checks to make the tests pass. If requirements change,
  agree on new criteria with the developer before editing tests.
- List ideas outside the scope of the task separately. For each, name the
  beneficiary, the expected benefit, and when to revisit the idea.
- A review may end with no findings. List what you verified.
```

**Example of assigning tasks to executors.** To speed up the process of converting reports into CSV format, the criteria and constraints can be specified directly in the request.

> Speed up the export of 500 lines in staging. First, measure the initial time. Perform five runs for each modification, without having a ready-made copy of the report available. It should take no more than five seconds from the request to the file being available. Repeat the checks for content, exceeding limits, and interrupted writes from the specification. Allow up to four iterations per hypothesis. After each iteration, indicate the result and the remaining problems. If there are no new hypotheses or the limit is exhausted, stop editing and list the unmet conditions. If everything is done correctly, stop and pass the version for review. Do not include support for other formats or background processing in this task.

**Example of assigning a reviewer agent.** Please specify the version to be reviewed, and request that any obstacles related to acceptance be separated from any further requirements.

> Check the export against the agreed-upon specifications for the delivered version. For each violation, provide the condition, input data, expected results, and actual results. If it was not possible to check the condition, indicate the reason. Do not make any changes to the code. If no violations were found, list the checks that were performed and conclude the review.

**When to reopen the task again.** Instead of leaving an indefinite task with the instruction “continue optimizing”, leave a condition that allows you to check whether the load exceeds 500 lines or measurements indicate that available memory is insufficient for the supported volume. When such a signal appears, first recheck the problem. During this time, the load and implementation may have changed.

!!! result-check "How to verify the result"
    Read the instructions from the perspective of the new agent. Is it clear when work can be completed without further revisions? What should be considered a failed attempt, and when should the decision be handed over to a human being? If the only instruction is “do better”, start with the user’s goals in mind. If the agent suggests new components, [check whether the complexity is justified](#agent-complexity).
