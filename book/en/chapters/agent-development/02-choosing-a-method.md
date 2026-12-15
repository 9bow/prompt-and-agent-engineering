# Choosing an approach for an agent task {#agent-methods}

!!! principle "Engineering principle"
    A request to “fix sync” could point to a bug, a gap in your understanding of the system or a disagreement about what the product should do. **Before editing the code, identify what’s holding up the decision.** A reproducible bug calls for a test. An unknown cause calls for investigation. A disputed requirement needs a decision from the person responsible for the product.

The agent can quickly implement one of the possible ways of behaving. The value of such speed becomes evident during a review, when the team first discusses whether the requirement itself is correct. Divide the two questions in advance. What does the program do right now? What should it do under the same conditions? The answer to the first question can often be found by running the program. For the second question, coordinated requirements are needed.

## When to fix a bug, investigate, or clarify requirements {#agent-method-fit}

Consider three situations, and determine where an agent should start in each of them.

**An error occurs during reproduction.** After updating the library for importing tables, the application loses the last line of the CSV file, if the file ends without a newline character. According to the agreement, the application accepts both versions of the file. Ask the agent to prepare two files with identical data, and to check the number and content of the imported lines. If the test detects an error in the current version, then corrective actions can be taken.

**When the cause is unknown.** Suppose a CI build that took six minutes now takes eighteen. The agent suggests caching dependencies. First, compare the time spent at each stage across two builds on comparable runners. If the extra twelve minutes went into waiting in the queue, a dependency cache won’t help.

If you enable caching, the phrase “configure caching” already tells the agent how to handle this issue. As of now, the reason for the delay is unknown. [Please consider your idea as a hypothesis](#agent-design-brief), and ask to find out how long it takes to load the dependencies. If the compilation and testing processes happen simultaneously, [find out which step is responsible for determining the time it takes to get the results](#agent-cycle-timing).

A short investigation to inform a design choice is called a *spike*. Give the agent a question, the available evidence and a stopping condition. For example, “Compare the logs from two builds. Identify the stage that introduced the delay. If the logs omit the wait for a runner, say which measurements are missing. Leave the CI configuration unchanged.” A clear explanation of why the evidence is inconclusive can be a useful result.

**The behavior needs to be agreed upon.** Imagine that the user changed the label on the phone without a network connection, and deleted it on the laptop. What should be done after connecting the phone again? Restoring the label will preserve the changes made, but it will also undo the intentional deletion. Deleting the label on both devices could result in the loss of text. The agent is capable of showing the consequences of both decisions and preparing a third option that preserves a conflicted copy of the label. The choice should be made by the product owner.

!!! result-check "How to verify the result"
    After the first stage, identify what uncertainties have been resolved. The developer now has a test result for a specific CSV file. It’s also known where the delay in building occurs, or there’s an agreed rule for resolving conflicts. If the agent only sent a list of files that have been modified, then the original question might remain unanswered.

## Combining development methods within one agent task {#agent-method-combine}

!!! principle "Engineering principle"
    The user describes the desired outcome. The commands are agreed upon for the exchange of data. The developer then checks the implementation. **Choose a method to document each of these agreements.** Several methods can complement each other in the same task.

| Method | When it helps | What to ask the agent for |
| --- | --- | --- |
| Direct edit | The local cause is known, and the consequences can be easily determined. For example, a mistake in the signature can be easily identified. | A small change and a check to ensure that the screen shows the signature properly. |
| Test-driven development (TDD) | The required behavior can be expressed through an automated test. | First, there’s the test that fails for the expected reasons. Then, there’s the minimal improvement and simplification of the code during ongoing tests. |
| Spec-driven development (SDD) | Everyone working on the change needs to agree on the scope of each task. | [Specifications](#agent-spec) include conditions, exceptions, and examples of acceptance before implementation. |
| Behavior-driven development (BDD) | Check the understanding of the scenario together with those people who will be using the function. | Example of “given - when - then” in the user’s language |
| Contract-first development | The client and service are developed independently | Agreed requests, responses, errors, and compatibility rules |

Suppose the team has chosen to keep a conflicted copy of the note. In the BDD scenario, it can be stated that after the network is restored, the deleted note remains in the queue, while the unsynchronized text is available in a separate copy. The synchronization contract determines how the client reports the version of the note, and how the server returns the identifier of the copy. The automated test ensures that re-sending the same change does not create a second copy of it. [Gherkin script format](https://cucumber.io/docs/gherkin/reference/) · [Contract-based tests](https://martinfowler.com/bliki/ContractTest.html)

!!! result-check "How to verify the result"
    Compare the same scenario in the script, contract, and test. If the script promises to preserve the text, but the test only checks the successful response from the server, then add a check for the content of the copy. For a small task, it’s sufficient to have descriptions that eliminate any real uncertainties.
