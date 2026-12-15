# Using an agent to extract engineering rules from an existing project {#agent-reusable-rules data-edition-fallback="agent-repo-instructions"}

Imagine that you are checking the exported report created by the agent. For the third time in a month, you write to the agent saying, “Look at how it’s done in the export of reports. The user cannot download half of the file, even if the creation of the report was interrupted.” The agent fixes the code. A week later, another agent adds an export in a new format, and you have to explain the reason again.

**Every quality engineering solution that needs to be replicated multiple times in the project makes sense if it can be turned into an accessible rule for agents.** Provide examples of how this rule can be applied, as well as ways in which violations can be detected. If it’s sufficient to call a single common function to implement the rule, then make this function accessible to all the necessary modules.

The agent can handle the most time-consuming part of this work. Ask it to examine several implementations, trace the reasons for their differences and propose a rule you can test on the next task.

## Asking an agent to find good examples for new code {#agent-rule-examples}

!!! principle "Engineering principle"
    **Please specify which properties of the solution you want to preserve.** Ask the agent to find several implementations that meet the same requirements. At least one case should be identified where this approach may not work. This makes it easier to separate the useful aspects of the solution from the details of a single module.

The conditional reporting service is capable of exporting reports in CSV format and documents in PDF format. The download button only appears after the entire file has been successfully saved. While the service is preparing the updated report, users can still download the previous version of the report using the same button. If the creation of a new report is interrupted, users should be informed of the reason for the interruption and be able to keep access to the previous version of the report. The team needs to add several more formats to the service.

**Asking an agent to study existing code**

> Take a look at how the export of invoices and receipts is implemented in our project. Create a set of rules according to which another agent can add a new format. For now, only reading is allowed.
>
> Follow the path from the request to the download process. Identify who is responsible for selecting data, creating files, allowing downloads, and handling errors. Compare the overall code, tests, the current specification, and the architectural solutions. Indicate the revisions, the paths to the files, and the names of the functions involved.
>
> For each proposed rule, explain which type of error it protects against, where it applies, what exceptions you have found, and how violations can be detected. Provide examples of correct implementations and counterexamples. Also, point out any discrepancies between the modules, as well as the issues that require a solution by the team.

**How to read the research results.** Imagine that an agent has returned such a table. The names of the functions and files refer to the training project.

| Where the agent looked | What it found | What you can infer |
| --- | --- | --- |
| `export_invoices` in `invoices/csv.py` | First, it writes to a temporary file. After closing the file, it calls the `publish_report` function. | An example separates writing from publication |
| `export_act` in `acts/pdf.py` | It writes to a closed storage system. The completed object is sent to `publish_report`. | Both modules publish files through the `publish_report` function. However, they prepare these files in different locations. |
| `publish_report` in `reports/catalog.py` | It changes the link in the catalog of ready-made reports. The download process occurs through this catalog. | It’s necessary to check whether it’s possible to obtain the unfinished file without using the directory. |
| Interrupted write test in `tests/test_export.py` | Users still download the previous file after a failure | The test confirms that the previous version remains intact. It does not check whether the unfinished version is still available during the recording process. |

The proposal “All formats must be exported to temporary files on the disk” would prevent proper implementation of PDFs. The general requirement is expressed more precisely in terms of the user’s experience. **Until the new report is completely written up, the latest version is available through a link.** When the final version is exported for the first time, it isn’t yet available, and no download link is provided.

!!! result-check "How to verify the result"
    Give the agent a third case. The ZIP archive is created in parts, stored in a closed storage location. Can this approach be used without a local file? Yes, provided that the incomplete archive is not accessible to the user. Only after the process is successfully completed will the public mechanism open the finished version of the archive. Please show where both conditions are met.

## Distinguishing a project convention from a legacy exception {#agent-rule-exceptions}

!!! principle "Engineering principle"
    **Before recommending a template for new code, it’s important to determine how well the team solved the problem, and whether their solution still works today.** The most common methods might become outdated over time, while the most innovative examples might just be experiments that haven’t yet been fully tested.

Let’s say that the agent examined 30 modules for exporting reports. In 25 of these modules, the file is written directly to the destination where the user will download it. Only five modules call the `publish_report` function, which makes the ready-made file available for downloading. If we simply ask for “do whatever is done in most of the modules”, then the new export method will inherit the same errors as before.

How do you know which example to use as a basis?

1. **Check the assignments of the modules.** The report for downloading and the flow of diagnostic events solve different problems. The event observer may require that each entry be displayed immediately. Check whether the compared implementations belong to the same category of problems.
2. **Find the moment when the decision was changed.** Ask the agent to trace the appearance of the general function in the Git history. In our example, after the incident with the incomplete file, the team wrote in the solution that all new exports for download should go through a specific directory. Five modules have already been transferred, and the rest are waiting to be migrated.
3. **Compare the agreed-upon conditions with the actual code used.** Make sure that the reference module is used in the released version, and that it passes the testing without any errors. If the only example is found in a disabled prototype, indicate this in the report.
4. **Consider the contradictions before making any changes to the instructions.** If the current specification and the architectural decisions conflict with each other, provide both the specification and a detailed scenario in which the results differ. Until further clarification is provided, leave the disputed conclusions as proposals.

**How to limit exceptions.** In the migration log, record which old modules still use direct writing. Indicate what the risks are, and who is responsible for the migration. Also, specify the path and the location where the call occurs. Temporarily allowing a specific old call does not apply to new functions in the same directory.

!!! result-check "How to verify the result"
    Let’s say that yesterday, 25 modules wrote their reports directly into the download directory. Today, one old module was transferred to the general `publish_report` function, and a direct reporting mechanism was added to the new module. The counter still shows 25. Compare the lists of calls before and after the changes. The new approach should be included in the report, while the corrected section should be removed from the list of exceptions.

## Turning a code example into a project rule, a skill, and a check {#agent-rule-adoption}

!!! principle "Engineering principle"
    **Fix each part of the solution in places where it will be useful in the next task.** The general function eliminates the need for repeated implementation. A brief description helps to identify it. The skill describes the sequence of solutions. The test indicates which promises of the program are not fulfilled.

```{.text .ascii-diagram role="img" aria-label="An agent proposes a rule from several implementations. The team checks it against a new case and an exception before adopting it."}
Implementations + requirements + change history
                     |
                     v
            Agent's proposal
                     |
           New case and exception
                     |
                     v
           Developer's decision
             /       |       \
            v        v        v
      Instructions  Code    Checks
```

**Example entry in AGENTS.md**

> When adding a report for download, publish the completed file using `reports/catalog.py::publish_report`. Keep access to the previous version of the file until the recording is completed. For a closed storage system, use `acts/pdf.py::export_act`. Check whether the publication was successful and whether the recording was interrupted. There are separate requirements for event streams.

| Where to record the decision | What will remain in the project after the dialog is completed? |
| --- | --- |
| Library code | It’s an operation that switches to the available version of the report. The exporters send it a ready-made file. |
| Architecture documentation | The reasons for choosing this option, the boundaries of its application, and the conditions for reviewing the decision |
| [Skill in SKILL.md](#agent-skill-authoring) | How to find a suitable exporter, choose the method of preparing the file, simulate the recording pause, and present the review results. |
| Structural checks in CI | The list of new locations where the exporter writes directly into the downloadable file, or where they change the link in the directory themselves. The report indicates which modules have been successfully checked. |
| Behavioral test | During the writing process, after a failure occurs, and after the publication is successful, the user receives exactly the version they expected. |

If an agent only needs a single reference to the functions and commands used to run tests, then it’s not necessary to create a separate skill. The instructions with the complete algorithm from the library will quickly become outdated. When the publishing mechanism changes, make sure to keep the rule of having visible results, and update the reference to the implementation.

**How to test the rule on another agent.** Open a new dialog without any previous discussion history. Ask the agent to export the file into a ZIP format in a separate working copy. Specify the user’s task in the request, but do not suggest the function’s name. See if the agent can find a common operation, avoid copying temporary exceptions, and what tests it will propose. Then, give the agent a task to output the event flow. If the agent delays all events until the task is completed, narrow down the scope of the instructions.

!!! result-check "How to verify the result"
    For a new export, prepare two versions with distinct contents. Pause the recording of the second version in the middle, and then download the report using the usual method. Repeat the downloading process after simulating a failure, and then after a successful re-launch. The expected sequence is: first version, first version, second version as a whole. If this sequence is violated, identify where the rules are broken, and investigate the implementation and verification processes.
