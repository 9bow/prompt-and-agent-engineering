# Spec-driven development {#agent-spec}

!!! principle "Engineering principle"
    Please allow for different solutions when asking to “import data”. One developer might reject the entire file due to an error, while another might keep all the valid lines intact. **Please discuss the observed behavior in the edge cases before implementing this solution.** In this way, both the executor and the independent review agent can verify the results based on a common understanding.

In *spec-driven development* (SDD), the team works to document the requirements along with the code. In this new dialog, the agent receives the current agreement, even if the initial discussion took place in a different client. One example of how this process is organized is the [GitHub Spec Kit](https://github.com/github/spec-kit).

**What should be included in the technical specification?** Start by determining who will be using the function and what actions it can perform. Then, specify the input data, output results, possible errors, and limitations. Also, clearly state what remains outside of this scope of work. For example, importing one file can be done earlier than automatically loading all files from the directory.

A functional requirement defines what the system must do. For an import that validates the entire file, you might specify “If even one row is invalid, the database must contain no new records.” A nonfunctional requirement specifies a measurable property. To define a fast import, specify the file size, environment, measurement and time limit. For example, in an agreed test environment, importing a reference file with 50,000 rows must take at most 30 seconds from the first read to confirmation of the database commit. The numbers illustrate how to make the agreement testable.

## A short specification for order lookup {#agent-spec-example}

In the [practice guide with orders.py](#agent-order-example), the operator needs to have an order status in the selected store. This is how the content of `md_specs/order-status.md` might look like. Both stores are accessible to the operator, and within each store, the normalized number is unique.

| Rule | Acceptance example |
| --- | --- |
| Look up an order by store and order number | For A-17 the program prints “Ready for pickup” at Depot and “Shipped” at Passage. Both lookups return exit code 0. |
| Ignore case and leading or trailing spaces in the order number | The input `" a-17 "` matches A-17. The input `b-04` matches the stored number `" B-04 "`. |
| Restrict the search to the selected store | Only Depot has order B-04. At Passage we expect “Order not found” and exit code 1. |
| Leave order records unchanged | After a successful search, and after an error occurs, the contents of the list are identical to the copy before the call. |

**What should be left to the author’s discretion.** The requirement “considering the store and number” will still apply when transitioning from a list-based search to an index-based search. If there are no restrictions on how the data is stored in the specification, then the acceptance test should work with both implementations.

If two numbers are imported into one store, and these two numbers match after removing spaces and converting the characters to uppercase/lowercase, then the original condition of uniqueness will be violated. The rules for resolving such conflicts need to be agreed upon with the data owner. The choice of the first entry in the list would be a decision made by the developer.

!!! analogy "Everyday analogy"
    Imagine that you are ordering a wardrobe. The long coat should be able to hang freely, without touching the floor. During acceptance, it’s enough to simply hang the coat and check the gap between the coats. How to secure the rod will be decided by the carpenter.

!!! result-check "How to verify the result"
    Please ask a colleague to predict the results based on the specifications. To ensure that there are no changes in the data, it’s not enough to simply recalculate the records. Also, compare their contents. [Data integrity check](#agent-acceptance-evidence) · [Where to store the specifications and results](#agent-project-records)

## Breaking a specification into testable steps {#agent-spec-to-change}

!!! principle "Engineering principle"
    If all requirements are only checked after the development is completed, there is a risk of incorrect understanding of the requirements. This can affect the behavior of the input form, the service code, and the testing processes. **Divide the work into results, each of which can be evaluated separately.** For each result, determine in advance what inputs are required and how the consequences of those actions can be understood.

Such a small, completed result is called a **functional increment**. For example, in the case of importing CSV files, the first increment could be a preliminary review. The user selects a file and sees the recognized columns and rows. The base structure remains unchanged at this stage. At this point, it’s possible to check whether the encoding and separators have been processed correctly.

In the second increment, saving is added to the preliminary review process. Now, it’s necessary to check both the successful loading and the file with errors in the last line. In the specifications, for each check, the expected state of the database and the message displayed on the screen are specified. After implementation, links to the tests and the results of the execution with the current version of the code are added.

The brief specification for order processing also sets two independent conditions for acceptance. The same number A-17 applies to different orders placed at different stores. After requesting the information, it’s necessary to compare the status with the records of the specifically selected store, and to check the contents of all records before and after the search. Just the number of orders alone cannot indicate whether the search has changed the status.

**If the requirements change.** Suppose the team decides to keep the correct lines of code even if there are some errors. Describe both the old and new behaviors in one file. Discuss the transition period and update the specifications, tests, and documentation related to file loading and import. Make sure to specify how to re-load the corrected lines of code without duplicates. Until a decision is made, it’s important for the agent to document this open issue and continue working on independent tasks.

!!! result-check "How to verify the result"
    Select one of the modified requirements. Follow the path from the example in the specification to the test command, and to the result for that version of the code that the command is supposed to produce. Check whether there are any tests that are still waiting for the previous behavior to be implemented.

## When to ask for a plan before the first edit {#agent-research-plan}

!!! principle "Engineering principle"
    If the desired function is not available in the application window, check whether the server supports it. For example, see if the server can report on the progress of the import process. **Ask the agent to first investigate the current data path and list all available operations.** This helps to identify the available implementations before creating a copy of them.

Imagine that the editor should be able to show the progress of imports. The agent suggests creating a task table and a new API. However, the scheduler already stores the number of rows that have been processed. Before choosing a solution, determine whether it’s possible to link the scheduler’s records with the current loading, and whether the counter is updated frequently enough.

> Study the code without making any changes. Follow the process of how the import is executed, from the form to the background task. Determine who stores the progress and who has already read it. Provide references to the functions, list the missing data, and propose a minimum plan with checks for each step. Indicate separately which conclusions are currently based on assumptions.

Please keep the agreed-upon plan alongside the requirements listed in the specification document. If the plan changes after the first review, indicate which observations made the previous steps unnecessary. For [local reproducible errors](#agent-first-run), it’s sufficient to perform just one test. For longer tasks, it’s useful to have a [path to the repository](#agent-session-warmup) and an [example of the execution plan](https://developers.openai.com/cookbook/articles/codex_exec_plans).

!!! result-check "How to verify the result"
    Open the handler specified by the agent. Make sure that it returns the progress of a specific task, rather than the entire queue. If it’s not possible to check this in the current environment, add the necessary startup method in the [project working environment](#agent-harness).

## Checking the task description before implementation {#agent-spec-challenge data-edition-fallback="agent-research-plan"}

!!! principle "Engineering principle"
    In the command “Load all records into memory and sort them”, the method of implementation has already been selected. **Separate the user’s goal from the proposed method of implementation. Ask the agent to test the most controversial point under the actual project constraints.** Sometimes, performing the command correctly can make the function unusable for the user.

**When to request objections.** A critical analysis is particularly useful when the task requires changing the overall data structure, adding new services, processing all the data in one go, or copying a function from a neighboring module. For local modifications for known reasons, it’s sufficient to check whether the solution eliminates those reasons.

**What to do after an objection.** If you have repeated the “sort in memory” command, and the agent agrees, then the available memory for the process has not increased. Before finalizing the sorting method in the specification, [find out what has changed in the calculations](#agent-design-decision). It’s possible that the developer is aware of the new memory limit, while the agent has examined the configuration of the previous environment.

**How to evaluate an agent’s argument**

1. Formulate the observed results independently of the implementation details. Keep any necessary constraints, such as working without a network connection. Ask the author about the requirements that led to the chosen method of implementation.
2. Please provide a specific case in which the solution violates one of the constraints. Separate the known facts, estimates, and unknown quantities. If the unknown value is critical, start by measuring it.
3. Compare the proposed options based on the same set of data. If the simpler option achieves the goal with lower costs, note under what conditions it becomes unsuitable. If the requirements are not compatible, then it’s up to the person responsible for the product to decide which option needs to be changed.

**Example from an event export service.** The user wants the most recent events first in the exported file. The developer’s original proposal was to sort the records in the export process’s memory. Suppose the largest dataset requires holding two million records of 400 bytes each in memory at once. That’s 800 million bytes, about 763 MiB (one MiB is 1,048,576 bytes). The process limit is 512 MiB. The records alone exceed the limit before we account for the application’s own memory use.

Here is an example of **what to ask the agent before the first edit**.

> The goal is to export all events for the selected period, from the newest to the oldest. I suggested sorting the data during the export process. Check the code and configuration to see if the data will fit into memory. Show how the same order is used in the history screen. Compare my approach with the approach that uses already sorted data in parts. Indicate the source of the numbers and how to verify the output. If no conflicts were found, then write down that information. Do not change the code yet.

Let’s say that the request to display the history is already sorting the events on the database side. However, it only returns the first 100 rows of events. For exporting, you can reuse the sorting rule. If you copy the request along with the restrictions, only the first 100 events will be included in the file. Also, specify the order in case two events have the same time. For example, the command can agree on sorting by the unique number within one second.

**Example of a rule for `AGENTS.md`** (the file containing instructions for the agent in the repository).

```markdown
If the proposed approach violates a project constraint, flag the conflict
before implementation. Identify the requirement, point to the code or
configuration, and give an example that exposes the issue. Suggest a
simpler alternative and a way to test it. Refer any changes to the
requirements to the developer. If permission to delete or overwrite
data is unclear, pause that operation and ask for clarification.
```

!!! result-check "How to verify the result"
    Please check the two risks separately. On event number 101, including those with the same time, compare the composition and order of the exports with the expected results. For a larger set of measurements, measure the peak memory usage of the entire process within the limit of 512 MB. Even if the database returns only one row at a time, the export library may still store the entire file before sending it.
