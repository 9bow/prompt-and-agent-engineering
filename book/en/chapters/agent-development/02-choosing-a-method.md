# Choosing an approach for an agent task {#agent-methods}

!!! principle "Engineering principle"
    The request to “fix the synchronization” may indicate a software malfunction, lack of information about the system, or a dispute over the behavior of the product. **Before making any changes, determine which issue is preventing decision-making.** For reproducible defects, a test is needed; for unknown causes, research is required; for disputed requirements, the person responsible for the product needs to be involved in resolving the issue.

The agent can quickly implement one of the possible ways of behaving. The value of such speed becomes evident during a review, when the team first discusses whether the requirement itself is correct. It’s useful to divide the two questions in advance. What does the program do right now? What should it do under the same conditions? The answer to the first question can often be found by running the program. For the second question, coordinated requirements are needed.

## When to fix a bug, investigate, or clarify requirements {#agent-method-fit}

Let’s consider three situations, and determine where an agent should start in each of them.

**An error occurs during reproduction.** After updating the library for importing tables, the application loses the last line of the CSV file, if the file ends without a newline character. According to the agreement, the application accepts both versions of the file. Please ask the agent to prepare two files with identical data, and to check the number and content of the imported lines. If the test detects an error in the current version, then corrective actions can be taken.

**The reason is unknown.** Let’s assume that the application’s build time in the CI system has increased from six minutes to eighteen minutes. The agent suggests enabling caching. First, it’s necessary to compare the duration of the steps between two runs on comparable executors. If an additional twelve minutes are spent waiting in the queue before the build starts, then caching the dependencies won’t be able to eliminate this delay.

If you enable caching, the phrase “configure caching” already tells the agent how to handle this issue. As of now, the reason for the delay is unknown. [Please consider your idea as a hypothesis](#agent-design-brief), and ask to find out how long it takes to load the dependencies. If the compilation and testing processes happen simultaneously, [find out which step is responsible for determining the time it takes to get the results](#agent-cycle-timing).

A limited study before choosing a solution is called a *spike*. Ask the agent questions regarding the available data and the conditions for completion. For example, “Compare the logs from two builds. Determine at which stage a delay occurred. If the execution time of the executor is not recorded in the logs, identify the missing data. Keep the CI configuration unchanged.” The result may be a justified conclusion that there is still insufficient data available.

**The behavior needs to be agreed upon.** Imagine that the user changed the label on the phone without a network connection, and deleted it on the laptop. What should be done after connecting the phone again? Restoring the label will preserve the changes made, but it will also undo the intentional deletion. Deleting the label on both devices could result in the loss of text. The agent is capable of showing the consequences of both decisions and preparing a third option that preserves a conflicted copy of the label. The choice should be made by the product owner.

!!! result-check "How to verify the result"
    After the first stage, identify what uncertainties have been resolved. The developer now has a test result for a specific CSV file. It’s also known where the delay in building occurs, or there’s an agreed-upon rule for resolving conflicts. If the agent only sent a list of files that have been modified, then the original question might remain unanswered.

## Combining development methods within one agent task {#agent-method-combine}

!!! principle "Engineering principle"
    The user describes the desired outcome. The commands are agreed upon for the exchange of data. The developer then checks the implementation. **Choose a method to document each of these agreements.** Several methods can complement each other in the same task.

| Method | When it helps | What to ask the agent for |
| --- | --- | --- |
| Direct edit | The local cause is known, and the consequences can be easily determined. For example, a mistake in the signature can be easily identified. | A small change and a check to ensure that the screen shows the signature properly. |
| Test-driven development (TDD) | The required behavior can be expressed through an automated test. | First, there’s the test that fails for the expected reasons. Then, there’s the minimal improvement and simplification of the code during ongoing tests. |
| Spec-driven development (SDD) | Several performers must understand the boundaries of their tasks equally well. | [Specifications](#agent-spec) include conditions, exceptions, and examples of acceptance before implementation. |
| Behavior-driven development (BDD) | It’s necessary to check the understanding of the scenario together with those people who will be using the function. | Example of “given - when - then” in the user’s language |
| Contract-first development | The client and service are developed independently | Agreed requests, responses, errors, and compatibility rules |

Let’s assume that the team has chosen to keep a conflicted copy of the note. In the BDD scenario, it can be stated that after the network is restored, the deleted note remains in the queue, while the unsynchronized text is available in a separate copy. The synchronization contract determines how the client reports the version of the note, and how the server returns the identifier of the copy. The automated test ensures that re-sending the same change does not create a second copy of it. [Gherkin script format](https://cucumber.io/docs/gherkin/reference/) · [Contract-based tests](https://martinfowler.com/bliki/ContractTest.html)

!!! result-check "How to verify the result"
    Compare the same scenario in the script, contract, and test. If the script promises to preserve the text, but the test only checks the successful response from the server, then add a check for the content of the copy. For a small task, it’s sufficient to have descriptions that eliminate any real uncertainties.
