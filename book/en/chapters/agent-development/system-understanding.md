# Keeping up with a system as agents change it rapidly {#agent-system-understanding data-edition-fallback="agent-entropy-routine"}

Imagine that you have been developing the calendar using agents for several months. You’ve taken each function into consideration, watched the demonstrations, and read the test reports. Today, the organizer has moved the meeting time from 10:00 to 14:00. The calendar already shows 14:00 as the meeting time. But at 09:00, a message appears on the participant’s screen: “There’s still one hour left before the meeting starts.” Where did the program get the previous meeting time?

Perhaps you still remember the code used for scheduling meetings. It’s more difficult to remember which parts of the application have been able to work with schedules on their own over the past months. One part reads the schedule when the screen is opened; another prepares the email in advance; and yet another repeats the sending process after a failure occurs. **Understanding the system as a whole means being able to figure out where the key decisions are made, who uses those decisions, and under what conditions those decisions become obsolete.** The names of functions and details of implementation can be determined by referring to the source code.

## How a few changes can obscure the architecture {#agent-system-drift}

!!! principle "Engineering principle"
    When accepting a new function, the developer usually checks what was requested to be added. **It’s important to determine separately whether the previous assumptions about how the system works are no longer valid.** Otherwise, the next task can be easily implemented based on the design of the previous version.

Let’s go back to the example with the calendar. In its initial version, to schedule a meeting, it was sufficient to simply change the time in the schedule. Let’s see when this condition stopped being valid. Each row in the table can be considered as a separate task for the agent to handle.

| New calendar feature | What the acceptance check established | What you now need to know about the system |
| --- | --- | --- |
| Editing the meeting time | The new time appears after a refresh | The screen reads the time from the meeting record |
| A reminder one hour before the meeting | For a 10:00 meeting, the email arrives at 09:00 | The scheduler (the component that determines the execution time) stores the sending time and the completed email text in separate tasks. |
| Rescheduling a meeting from a phone | Both the browser and the phone show 14:00 | Both clients are updating their schedules. However, the tasks that were created earlier remain in the queue. |
| Retrying after a temporary failure | The email arrives when the connection recovers | Even after the first attempt, there may still be a copy of the email saved in the service for future use. |

**Where did the concept of a developer first become obsolete?** It was already obsolete when the scheduler came into existence. The timing of meetings began to affect the future operations that were prepared in advance. The mobile application merely provided another way to reproduce discrepancies. If we start our investigation from the last version of the mobile client, it will be difficult to find errors in the correct code.

All the checks from the table can be carried out simultaneously. There’s still one question left among the checked scenarios that hasn’t been addressed during the acceptance process. What will happen to the prepared reminder if the meeting is postponed until after the submission? To answer this question, we need to compare the solutions with several possible changes.

!!! result-check "How to verify the result"
    Let’s say that at 08:00, the organizer moves the meeting from 10:00 to 14:00 on the same day. According to the agreement, a reminder should be sent one hour before the actual start time. What will be the result if the only change is the schedule, and the handler continues to perform its previous tasks without any adjustments? At 09:00, the outdated email will be sent. If no new tasks are created, then there won’t be any reminders at 13:00. It’s necessary to check both scenarios.

## Why several agents can change a system faster than you can learn it {#agent-review-capacity}

!!! principle "Engineering principle"
    Agents can prepare multiple revisions at the same time. It often falls to a single developer to figure out how these revisions will affect each other. **Limit the number of simultaneous changes made by a single subsystem, so that the team can verify their interactions before they are combined.**

When one agent is working on transferring meetings, and another agent is working on resending emails, they may not need to change the same files at all. But both agents decide what to do with the already prepared reminders. Git can merge both branches without any conflicts, even if, after transferring the meeting, the participant receives an email with an older date.

**How does the queue for reviews arise?** Suppose, in one working day, agents have prepared six changes. The team has managed to review the consequences of four of these changes. If there were no changes waiting to be reviewed at the beginning of the day, by the end of the day there will be two such changes. With this same pace, after five working days, there will be ten such changes. This is a hypothetical calculation, assuming equal levels of work involved. When one change affects the overall rules, the amount of work to be reviewed also depends on the number of scenarios that are affected.

**Dividing work among agents**

1. Before starting the implementation, ask each agent to specify which data it will read and modify, and what background tasks it can perform. Compare the plans and solutions regarding overall data and processing aspects.
2. If agents depend on one rule, then it’s important to agree on that rule for a specific sequence of events. Also, determine who is responsible for checking the coordination between the components in the common code version.
3. As the coordination process is not yet completed, please assign independent tasks to the agents. For example, one agent can be responsible for determining how long messages are stored for reuse purposes, while another agent can be responsible for collecting examples of meetings transferred from different clients.
4. If the queue of unreviewed changes continues to grow, it’s necessary to complete the reviews for those changes that other agents are already planning to work on. Starting new dependent tasks will increase the amount of work that needs to be processed.

!!! result-check "How to verify the result"
    Imagine that one agent changes the color of the calendar’s headings, another changes the reminder time, and yet another changes the rules for resending messages. Which two tasks require joint verification? Changing the reminder time and resending the message need to be checked together. Is it allowed to resend an email that was prepared according to the old schedule? Changing the color of the headings can be done separately, provided that it doesn’t affect the behavior of the calendar.

## Recognizing when you are losing track of a growing project {#agent-understanding-signals}

!!! principle "Engineering principle"
    The forgotten name of a class can be easily found using an editor. **Pay attention to the repeated errors in your predictions regarding the consequences of changes.** These errors help determine which parts of the architecture need to be studied again.

Before discussing the next task with the agent, write down a brief prediction. What components, in your opinion, need to be changed? Which data will be retained after the restart? Which previous scenarios might no longer work? Review the agent’s plan and identify the most significant differences in the original code.

| What you notice | What to ask yourself | Where to start checking |
| --- | --- | --- |
| You have once again asked the agent to create a function that already exists in another section of the application. | Where else does the user get the same results? | Map user actions to commands, API calls and background jobs |
| Adjusting one setting often requires unexpected changes in several other areas. | Which components store their own configuration values? | Find out who reads the value when it’s started, and who reads it every time a request is made. |
| You cannot explain why removing the old module is dangerous. | Who else relies on it outside of the main application? | Check the released clients, schedules, and methods for reading archives. |
| When evaluating the complexity of the task, you repeatedly overlook the same steps. | What obligations have you failed to take into account towards other components? | Compare the initial plan with the actual changes and the reasons for the refinements. |

**How to distinguish between a lack of understanding and excessive complexity in terms of the agent’s functionality.** Ask for a minimal case that requires unexpected modifications. For example, the agent suggests adding a table for watches. If the watch is already stored in the participant’s profile, ask what differentiates the meeting watch from the participant’s watch. The answer may reveal new requirements for the product, or it may lead to the reimplementation of existing mechanisms.

!!! result-check "How to verify the result"
    Choose one of the discrepancies between the forecast and the plan. End the analysis with a conclusion that can be verified. For example, “I thought that changing the settings would immediately affect all tasks. The tasks in the queue still have the previous settings. I will compare the task created before the change with the new task.” Just the difference in the number of files that were changed doesn’t explain the reason for this discrepancy.

## Maintaining a map of system components and architectural decisions {#agent-architecture-map}

!!! principle "Engineering principle"
    The list of catalogs becomes outdated quickly when files are moved around. **On the system map, mark the responsibilities of each component, the direction of data transfer, and the locations where the data is stored for future use.** With such a map, it’s possible to assess the consequences of a new task before even reading the actual implementation details.

It’s particularly useful to mark the **moment of data reading**. The two components can receive their start times from the same schedule. If the screen displays the time when the task starts upon opening, and the scheduler copies the data when creating the task, then after transferring the task to another device, they may display different times.

```{.text .ascii-diagram role="img" aria-label="The screen reads the current schedule when opened. When creating a job, the scheduler saves the send time and message. The handler later receives that snapshot from the queue."}
                          +--> Screen when opened
Meeting schedule ---------+
                          +--> Scheduler when it creates a job
                                           |
                                  Send time and text
                                           v
                                       Job queue
                                           |
                                           v
                                    Delivery worker
```

**What should be updated along with the code?** For small projects, it’s sufficient to have a page in the repository (e.g., `docs/architecture.md`). For larger projects, keep an overview of the interconnections between subsystems. The details can be included in the documents of the respective modules.

- **Handler.** What decision does the component take, and where can it be found in the code? For example, the scheduler calculates the delivery time, while the handler sends the email to the mail service.
- **Connection.** Who is responsible for transmitting data, who receives the data, and what remains after the request is completed? Mark the queue, the saved file, or a local copy of the data.
- **Rationale for the decision.** Why did the team choose this option? Which alternatives were rejected? Under what conditions should the choice be re-evaluated? For example, the existing text can be kept, so that the sender can continue working without having access to the schedule. When scheduling meetings, it’s necessary to decide how to handle outdated tasks.
- **Confirmation.** What kind of tests or observations can be used to verify the described behavior? Please mark the desired behavior separately, if it currently only exists in the specifications.

**Example of a rule for the `AGENTS.md` file.** When a new data source, background operation, or consumer appears, ask the agent to show what has changed in the relationships between components. For simple renaming of variables, it’s sufficient to check that the references to the code have been preserved.

> If you change the interactions between components, show how the data was transmitted in the past and how it will be transmitted in the future. Indicate which components now make decisions independently, where the copies are stored, and what factors determine their relevance. Update the relevant sections of the system diagram. Provide a reference to the code and ways to verify each new connection.

!!! result-check "How to verify the result"
    According to the calendar schema, find the path by which the handler receives information about the rescheduling of an already scheduled meeting. There is no such path in the schema. This is a good opportunity to check whether the task in the queue is updated, or whether the handler reads the schedule itself. The absence of an arrow in the documentation does not necessarily mean that there is no mechanism for this functionality in the program.

## Using agents to take inventory of a project {#agent-system-inventory}

!!! principle "Engineering principle"
    Over several releases, the team was able to change the way a particular function was executed in different parts of the project. **Compare the latest version, whose implementation you understand, with the current version. Assign agents to independently investigate different aspects of the same scenario.** Their findings can be compared based on specific data and user actions.

It’s useful to perform an inventory check before adding a new client, transferring a subsystem to another team, or after a series of changes whose consequences you can no longer predict accurately. Start with the function where a mistake could have serious consequences for the user. For a calendar, this might involve sending reminders after meetings are moved or canceled. If there are no previous system maps available, start by [restoring one scenario](#agent-rebuild-understanding).

**Prepare the general conditions.** Specify two versions of the original code, the settings under which the function is enabled, and one example for all participants. In a system with multiple services, record the versions of each service. Assign agents to conduct the research without any modifications. Otherwise, one agent might change the behavior that another agent is still studying.

| Area to investigate | Assignment for the agent | What the report should contain |
| --- | --- | --- |
| Functionality | Find all ways to change the meeting, including importing and background operations. | User actions and automatic operations, with indications of where they begin. |
| Dependencies | Please note who is reading the meeting time, and where the copies of that information are stored. | List of users with the time of reading and the method of updating |
| Partial duplication | Compare how different handlers handle the decision of whether to send an email or not. | An example where two solutions differ from each other, along with information about whether such differences are allowed. |
| Unnecessary complexity | For each new layer, find a task that cannot be solved without it. | A confirmed obligation or an open question regarding simplification |
| Architectural changes | Compare the data paths in the two versions, and explain what new relationships have emerged. | What has changed in the responsibilities of the components, and at which stage? |
| Design intent and documentation | Check the original requirements, the system diagram, and the current behavior of the system. | Separate discrepancies with requirements and outdated information in the documentation |

For a small project, these questions can be addressed sequentially, with just one agent involved. In a parallel approach to the research, ask each agent to first write down their findings. Then, ask them to check the disputed areas in one version of the application. The overall conclusion should explain why the findings agree or disagree with each other.

**How to resolve this discrepancy.** One agent reports that moving an appointment updates the reminder. The other agent finds the old text in the queue. Both may be correct. For example, the scheduler has already created a new task, while the old task remains in the queue until it is verified as valid. To determine whether both messages will be processed, it’s necessary to see which tasks the handler is responsible for processing.

!!! result-check "How to verify the result"
    For each significant finding, indicate the observation, the consequences, and the team’s solution. If you see two entries in the queue, but you haven’t checked which of them is actually being executed, leave the question about duplicate deliveries open. The presence of two entries doesn’t necessarily mean that the code for duplicate deliveries should be removed.

## Rebuilding your understanding of a system that has grown {#agent-rebuild-understanding}

!!! principle "Engineering principle"
    If you have been involved in demonstrations for a long time, even a detailed diagram provided by the agent can be difficult to verify. **Recreate your understanding of the project’s structure based on one scenario. Then, determine which other functions depend on the solutions that have been identified.** In this way, each additional connection will have a verifiable basis for verification.

1. **Please write down your version of what happened before you contact the agent.** To schedule an appointment, indicate where the time needs to be changed, what kind of email you expect to receive, and which components you cannot yet identify.
2. **Please select one object that can be traced.** For example, a meeting with the number 42. Ask the agent to find all the tasks related to that meeting, including those that were canceled and those that were rescheduled. A single meeting can have multiple tasks associated with it. Therefore, make sure to distinguish between the meeting number and the specific task number.
3. **Compare the actual sequence with the forecast.** For each event, find a basis in the code and a confirmation of its occurrence (e.g., a log of the test run). Mark the first point of discrepancy.
4. **Determine the origin of the solution.** Through the history of Git, find the change that led to the emergence of the second way of sending files. Compare this change with the description of the task and the tests from that time period. If the reason isn’t clearly documented, ask the team about it or leave it as a hypothesis.
5. **Check the neighboring functions.** Who else changes the meeting time? How are rescheduling, canceling, and resending related? Where else is the same queue used? Add confirmed connections to the map.
6. **Test your understanding on a new situation.** Before you actually try it, predict the outcome. Ask the agent to reproduce the sequence of events and return to the actual situation, without any hints about what you expect to happen.

**Explanation on paper.** Imagine that after a complaint about the old reminders, the team has changed the calendar. For simplicity, we assume that there is only one participant and one reminder per meeting. All times are indicated in the same time zone. When moving a meeting, the scheduler creates a new task and saves its number in the schedule. Now, the handler checks whether the received task number matches the current number in the schedule before sending it. Sending is allowed only when there is a match. In this example, we assume that the schedule remains unchanged during the verification and sending process.

Follow the log to track the fate of each task. At what point can we determine that an old email shouldn’t be sent? What information is needed to confirm the delivery of the new email?

| Time | Events in the test run log |
| --- | --- |
| 07:30 | Meeting 42 is scheduled for 10:00. The system creates reminder job 81 for 09:00 and records it in the schedule. |
| 08:00 | The meeting moves to 14:00. The system creates job 92 for 13:00 and updates the schedule to point to job 92. |
| 09:00 | The handler receives job 81. The schedule lists job 92. |
| 13:00 | The handler receives job 92. The schedule still lists job 92. |

Job 81 became obsolete at 08:00. By checking each job against the schedule, the handler will skip job 81 at 09:00 and try to send the email for job 92 at 13:00. Receiving a job from the queue, handing the email to the mail service and delivering it to the recipient are three distinct events. To confirm delivery you need further evidence, such as the email arriving in a test inbox.

!!! result-check "How to verify the result"
    Change one condition. Suppose the organizer cancels the meeting at 12:00 and the schedule no longer lists a current job ID. At 13:00, the handler should skip job 92. For a transient failure, check separately whether the handler verifies the job ID again on retry. If the cancellation happens after this check, determine how late the system guarantees that cancellation will take effect.

## When to slow development and how to resume feature work {#agent-development-pace}

!!! principle "Engineering principle"
    When new consumers are connected to a subsystem, it becomes more expensive to change its behavior. **Before expanding a subsystem, check whether you can predict the consequences of any subsequent modifications for its consumers. If not, first address the specific issue at hand.** Sometimes, it’s enough to improve the documentation; other times, code corrections are necessary.

| Situation | How to divide the work | When to start the next feature |
| --- | --- | --- |
| Do you understand who makes the decisions, and who is dependent on those decisions? | Continue with small, self-contained changes | Both the new and previous behaviors have been confirmed on one version. |
| The scheme is outdated, but its actual behavior meets the requirements. | Please clarify the map and add the missing example of the verification process. | Another developer can explain and verify the disputed transition based on the map. |
| Several agents interpret one rule differently. | Pause the dependent changes, agree on the rules, and verify them in the combined version. | All of the scenarios that are touched upon follow an agreed-upon set of rules. Any differences between these scenarios are clearly justified. |
| After each correction of the error, it is returned through a different path. | Set aside time for investigating the common causes and [verifying for duplicates](#agent-growth-duplicates). | The reason is known. The fix has been applied to all the methods that were affected by this issue. The test still detects the same error that existed before. |

**How to alternate between development and stabilization.** Before starting the development of a new function, identify the general solutions on which it relies. After acceptance, update the relationships that have changed on the map. Before connecting to the next user, check the interactions between the functions that have already been released. Choose the depth of the verification based on the consequences of any errors. A fixed number of tasks between reviews doesn’t take into account the difference between changing the signature and having a second way of sending emails.

Let’s assume that the team wants to add reminders to the mobile application. It’s not yet known how the system handles outdated tasks. Therefore, it’s possible to prepare the appearance of the notification using test data. Connecting to real data should be postponed for now. First, determine where the validity of the reminder is checked, and whether this rule applies in cases of repeated reminders. Then, decide whether the mobile channel can use the same mechanism.

!!! result-check "How to verify the result"
    Before continuing development, pick a case missing from the agent’s report. Suppose the organizer reschedules a meeting twice before the first reminder goes out. If the meeting requires one reminder, only the most recent job should remain active. Show where the program makes this decision and what observation would disprove your prediction. If your prediction fails, find the discrepancy between the requirements, the map and the program’s behavior. If the check passes, decide [whether the feature needs another change](#agent-good-enough). For recurring defects, [investigate how inconsistencies accumulate in the codebase](#agent-code-entropy).
