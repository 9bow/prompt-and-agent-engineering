# When to stand your ground and when to reconsider a design {#agent-design-decision data-edition-fallback="agent-research-plan"}

Suppose you propose moving notification delivery into a separate service. The agent examines the project and objects. You point out that you have ten years of experience and that this architecture worked well on your last project. The agent agrees and draws up a plan. Do you now have stronger reasons to create a service **in this project**?

The developer may have a valid reason for making such a decision, which the agent currently doesn’t know about. In the past, sending emails in previous projects required updating the system several times a day, and the main application was released once a month. First, determine whether there is a similar limitation here. This determines what should be entrusted to the agent and how to evaluate their objections.

## When to give precise instructions and when to ask for alternatives {#agent-design-brief}

!!! principle "Engineering principle"
    **Please state clearly what has already been decided, what you expect, and what the agent still needs to find out.** If you have assigned a specific technology to be implemented, then the agent can spend all their research efforts on how to integrate that technology. Whether it will actually solve the problem remains open.

**When it’s useful to provide a precise instruction.** Suppose in the project, all the importers call a common function for processing date and time information. The team agreed to use Universal Time Coordinate (UTC) for determining the time, without specifying the time zone. The project’s rules establish a uniform way of processing this information, so that different importers can interpret the same data in the same way. It’s appropriate to ask the agent to perform a specific adjustment here.

> In the new importer, use the shared date and time parser. Verify that both importers interpret `2026-03-01 09:00` as 09:00 UTC even on a computer in a different time zone.

**When it’s appropriate to keep the choice open.** Imagine that users are waiting for the report for a long time. The developer suspects that the application is spending time re-reading data from the database. He wants to store the already read lines in a fast Redis cache, so that they can be retrieved from the cache during the next request. Compare the three requests.

| Assignment for the agent | The problem the agent is asked to solve |
| --- | --- |
| “Add Redis and use it to cache database rows” | Choose the cache keys, the storage period, and the method of updating the data. The reason for the delay is already known to the developer. |
| “Study why the report opens slowly. Suggest some solutions.” | Find the source of the delay. It’s still unknown at what load level the options should be compared, and what speed is considered sufficient. |
| With 100 simultaneous requests, each report should open within two seconds. Measure the time taken for each step of the process, and compare the ways in which this goal can be achieved within that time frame. | Reproduce the load, find the longest duration of the process, and assess which change will enable the requirement to be met. |

Let’s say that one of the requests took five seconds. The application read the lines from the database in sequence, taking 0.3 seconds each time. It took another 4.7 seconds to generate the diagram. Even the immediate reading of lines from cache would still take 4.7 seconds. This is calculated for one request, assuming that the time taken to generate the diagram remains constant. To make a decision, we need to figure out why it takes so much time to generate the diagram, and whether there is any delay under heavy load.

**Example research assignment**

> Don’t change the code yet. On the staging environment, figure out where time is lost between the request and the display of the report. The goal is to reduce the time from each of the 100 simultaneous requests to two seconds. The user should be able to see all the changes that have been made up to the time when their request starts.
>
> My hypothesis is that caching of strings in Redis could help reduce the latency. It’s important to determine which part of the latency this can eliminate, and how it can ensure the data remains up-to-date. Compare this with the situation without the new service, using the same data and under the same load. Indicate what measures you have taken, what you have evaluated, and what tests are still needed before making a decision. If the staging environment isn’t available, propose a plan for measurement.

If you want to get an independent proposal, first inform the agent about the purpose, the workload, and the requirements regarding the report’s accuracy. Ask for the reasons for the delay. You should present your idea related to Redis after the first discussion, and ask to compare it with the proposed solution. Always mention any mandatory constraints of the project in both cases.

!!! result-check "How to verify the result"
    Suppose the agent reports a tenfold increase in the rate of repeated reading of lines. With the current time of 4.7 seconds, the entire request would take 0.03 + 4.7 = 4.73 seconds to complete. Check whether the agent’s report includes information about the time it takes for the completed diagram to appear for all 100 users, as well as the result of the request immediately after the input data is changed.

## How insisting on a particular implementation can cause a design flaw {#agent-design-pressure}

!!! principle "Engineering principle"
    **If the agent changed their recommendation after your objection, find out what new circumstances have influenced their decision.** After the phrase “I’ve already made a decision,” the agent may move from evaluating the project to implementing the decision. Their willingness to write the code doesn’t mean that the identified risk has disappeared.

Imagine that the application sends emails through an external mail provider. The background handler takes the task from the queue. If the provider fails to respond in time, the handler makes another attempt. The team has set a limit of two attempts per task to contact the provider.

> **Developer.** Move email delivery to a separate service. Retry failed sends.
>
> **Agent.** The queue handler already retries failed jobs. With both mechanisms in place we could exceed the limit. Which component should own retries?
>
> **Developer.** Leave the queue handler alone. Each service needs its own failure handling. Give the new service two attempts, including the initial send.
>
> **Agent.** I’ll leave the queue handler as it is and limit the new service to two attempts.

Both instructions are precise. The agent can follow them to the letter and still violate the team’s agreement. Suppose the email provider times out on every attempt. After two attempts, the new service returns an error. The queue handler retries the entire job, and the service starts counting from zero again.

```{.text .ascii-diagram role="img" aria-label="The handler calls the service twice for one job. Each call makes two attempts to contact the email provider, for a total of four attempts."}
One email delivery job
  |
  +-- service call 1 --> provider attempts 1 and 2 --> error
  |
  +-- service call 2 --> provider attempts 3 and 4 --> error

Limit per job: 2 provider attempts. Actual count: 4.
```

The handler test confirms that the handler called the service twice. The service test confirms that the service made two attempts per call. **Both tests can pass even though neither counts requests to the provider across the entire job.** If the provider accepted the email but its response was lost, the recipient might get several copies. The number of attempts alone cannot tell you how many emails arrived.

**Where should we count the attempts?** In the client’s log, you can see the attempts to send requests. In the provider’s log, you can see the requests that have been received. If the connection is interrupted before data is sent, the attempt is considered wasted, and the provider does not receive the request. To check the total number of attempts, count them on the sender’s side, based on the task identifier.

**How to get back to the engineering question.** Separate the two solutions. Is there a separate service needed for sending emails? Which component is responsible for managing the overall limit on attempts? If the handler already adheres to this limit, then the new service can make one attempt at calling the service. If repetitions are handled by the service, determine how it recognizes the already processed tasks when they are re-sent from the queue, and where it stores the number of attempts used.

**If you find any errors in your own instructions**, please explicitly cancel the disputed provisions. Otherwise, the agent may continue to look for alternative ways to preserve both mechanisms for repetition.

> I am canceling my requirement for two attempts within the new service. It is necessary to have a total limit of two attempts per task. Please show the process of handling one task from the queue to the provider. Also, indicate where the decision is made regarding reattempts, and what minimal adjustments are needed to meet the limit.

!!! result-check "How to verify the result"
    Please instruct the agent in the test environment to replace the provider with a dummy device that records the task identifier every time it is called, and simulates the absence of a response. Run the entire process for one task. With repetitions in both components, the dummy device will record four calls. If the handler makes two attempts, and the service makes one attempt per call, expect two calls with the same identifier. Additionally, check that there are no additional calls after the first attempt.

## Testing an agent's objection and justifying your decision {#agent-design-evidence}

!!! principle "Engineering principle"
    **Please state the condition under which you are willing to change the decision.** Ask the agent to do the same for his recommendation. In this way, conflicts can be resolved through verification, even if the developer and the agent have different experiences.

**Before you insist on your original request,** put the agent’s strongest objection into your own words. How would you answer it? “We built a separate service last time” suggests a possible design. “We missed the agreed release date for the sender because we had to rebuild everything together” identifies a problem you can check against the release history. Find out whether a smaller change could solve it before commissioning a new service.

**When the engineer insists on his own way.** Suppose the agent suggests keeping the emails within the main application, in order to avoid additional network calls. The developer knows the conditions of the contract with the client, which aren’t specified in the repository. The team must be able to update and roll back the email module without releasing a new version of the main application. Currently, the email sending functionality is part of the overall build process, and it isn’t updated separately.

> The requirement for an independent release is essential. Show how, in your solution, you can update the sender and restore it to its previous version, while keeping the main application running on the old version. Compare the two options: the handler that is released separately, and the new service with its own API. Keep the overall limit at two attempts per task.

If the handler can be compiled and deployed separately, that’s sufficient. On the staging environment, update the handler, send a request with the previous version of the application, roll back the handler, and then send another request. Compare the versions of the working components and the results of both requests on the testing mail server. This way, the engineer can insist on an independent release, while still abandoning the idea of adding a network API.

| What the developer and agent disagree about | What to insist on | What might change the decision |
| --- | --- | --- |
| Data integrity | If the import fails, the original document remains accessible. | The test with a recording failure indicated that the document was lost. It’s necessary to reconsider the way the data is saved. |
| Compatibility | Old customers should read the responses from the API until the agreed-upon support period has ended. | The support period has expired. The team has checked whether customers have successfully transferred over. |
| Module boundaries | All participants who submit their tasks must adhere to the overall limit on the number of attempts per task. | In the queue, there’s a second handler. It’s necessary to check how both of them learn about each other’s attempts. |
| Library or technology | The solution can withstand the specified load. It can be monitored during the project implementation. | The measurements have refuted the idea of a win, or it has been found that there is a necessary limitation on the environment. |
| Cause of the bug | The fix resolves a reproducible failure | Observations indicate that the data is corrupted before it even reaches the suspected module. |

**What should be written in the project rules.** In the file [`AGENTS.md`](#agent-repo-instructions), it’s possible to agree on how an agent should act in case of conflicts. It’s not necessary to require several architectural options for each local modification.

```markdown
If my proposed solution conflicts with a project requirement, identify
the requirement, give a counterexample, and suggest a test before editing.
Explain which alternative meets the requirement and what it costs.
If I repeat the request and the conflict remains, flag it explicitly.
Before changing the disputed part, confirm what decision was agreed on
and who has authority to revise the original requirement.
```

**What to pass on to the next developer.** In the description of the architecture, keep the adopted decision, its basis, and the conditions for revising it. For example, “The sender is sent out separately, and it reads the existing queue. The repetitions are handled by the queue handler. Let’s return to the issue of the API. If there is a client who needs an answer regarding the sending process before completing his request.” In other words, [when passing the work on](#agent-handoff), the proposal from the communication does not become a mandatory requirement.

!!! result-check "How to verify the result"
    Remove the names of the authors from the reasoning for the decision. Can the colleague who remains with the remaining facts explain why the version sent by the sender should be changed independently? What kind of checks will be used to identify any redundant attempts? And why can we still proceed without a new API for now? If the argument is that “the agent finally agreed”, then go back to the conditions of the task.
