# Organizing AI use across a team {#agent-team-policy data-edition-fallback="agent-action-permissions"}

Let’s consider the situation in a team that is responsible for developing the calendar. On Monday, the manager noticed that the agent had prepared an import of the schedule within an hour. On Tuesday, they asked to have the same import ready for another client by noon. The first developer worked with fictional data and only checked the addition of meetings. The second developer was given a file from the existing system. There were already some meetings in the calendar, and some of them had been manually transferred by the users.

The phrase “we have an agent” doesn’t tell us anything about what data is allowed to be transferred, who will be responsible for deciding the fate of manual edits, and how much time will be needed for the acceptance process. It’s easier to reach an agreement on these matters before the first disputed changes occur.

## Agreeing on tasks, data, and tools for AI-assisted work {#agent-team-data}

!!! principle "Engineering principle"
    **Describe the resolution through specific tasks, data, the environment, and the actions taken by the agent.** Employees should understand how to proceed according to the rules, and who they should contact if their situation doesn’t fall under these rules.

Let’s go back to the example of importing the schedule. In the client’s file, the team found the names of participants, their addresses, and the topics of the meetings that were closed. To simulate an error, it’s sufficient to create two fake meetings with the same time and different identifiers. The developer can create such a file manually, without transferring the original schedule to an external service.

Below is an example of an agreement between a team. The list of permitted methods and the order in which these methods should be used are determined by the organization.

| Situation | What this project allows | Where to stop |
| --- | --- | --- |
| Investigating the import format | Use a coordinated client, along with published diagrams and fictional files. | A piece of closed source code is required for which the client has not agreed to collaborate. |
| Fixing the importer | Change the working copy in the approved development environment, and run the tests with an isolated database. | It is necessary to have access to the calendars of users, or to send invitations externally. |
| Investigating a customer report | Obtain a reproducible example from the responsible staff member, with the data replaced. | Without the source file, the error disappears. The person who owns the data chooses an acceptable way to investigate it. |
| Preparing a release | Create a list of changes and a plan for testing in staging. | To apply this to work calendars, a separate solution is required for managing the issuance process. |

**What is included in the agent’s context.** The developer can only specify “find the cause of the failure” in the request. The connected tool will then return the contents of the log file, which contains the addresses of the participants. Check what files the client automatically adds, what results the tools send to the models, and where the reports are stored. In the example command, a separate working folder contains only allowed materials. The test environment is not capable of sending actual invitations.

A brief guide with information on the scope of application, links to current regulations, and contact details for responsible persons should be placed next to the [project instructions](#agent-repo-instructions). Technical limitations should be set in the tools and during the execution process. If the working process requires constant exceptions, discuss with the team what is necessary. It may be useful to have a general generator for testing schedules.

!!! result-check "How to verify the result"
    Please ask a colleague to reproduce the error with fictional data. In the startup log, the original name of the closed meeting was displayed. Is it possible to transfer the log to the agent under the same conditions as the test file? Determine where the name came from, and prepare a valid log. The permission for one set of data is not automatically extended to the execution log.

## Who is accountable when agents write and review the code? {#agent-team-ownership}

!!! principle "Engineering principle"
    **Please name the person who makes every controversial decision, and indicate the basis upon which they make such decisions.** If two agents borrow one wrong assumption from the description of the task, their mutual agreement will leave that mistake unnoticed.

Let’s say that, upon re-importing the appointments, the agent suggests restoring the time from the file. The agent-reviewer confirms that, after importing the calendar, it will match the file’s content. Meanwhile, the user has moved an appointment from 10 o’clock to 11 o’clock, and has already agreed to this change with the participants. Who can decide whether it’s allowed to cancel such a change?

| Decision | Who makes the decision on this team | What you can prepare with an agent |
| --- | --- | --- |
| Whose change takes precedence | The person who owns the function (for example, the product manager) must agree on the rules with the users. | List of conflicting cases and examples of the final schedule |
| Where to apply the rule | Developer responsible for the change | The path of data from the time it is loaded into the system until it is saved, along with a list of other methods of importing it. |
| Whether the rule holds | A reviewer who checks the results against the agreed-upon requirements | An independent example of a conflict, and how to replicate it in a staging environment |
| Whether to release | Designated release engineer | The crash protocol, known limitations, and a proven method for recovery |

In a small team, one person can take on multiple roles. It’s important that for a given task, it’s possible to determine who and why someone was allowed to modify the user’s data.

**How to stop the exchange of comments between agents.** Suppose a team decides to keep the manual transfer process and show the conflict to the user. If the meeting wasn’t changed manually, its status is updated from the file. One agent requires an exact match with the file, while another returns the conflict for processing. Stop automatic editing. Provide a coordinated example for the task: “In the file, it was transferred manually to 11. After importing, it still remains at 11, and the conflict is visible.” Also check the meeting that wasn’t changed manually. The re-review should indicate in which case and which requirement was violated.

**How to evaluate a developer’s contribution.** When evaluating a task, ask about the assumptions he made, why he chose this particular check, and what the potential consequences of his actions are. Compare the results across several tasks of similar complexity. An engineer may make fewer accepted corrections in a week simply because he identified a dangerous scenario and prepared checks for the entire team. Save a useful example [along with the rule](#agent-rule-adoption), and see if it was useful to the next developer.

!!! result-check "How to verify the result"
    Let’s assume that two agents have approved the changes to the code for importing meetings, and all tests have passed. From the test data, it seems that each meeting is created again in every case. Who and what should be checked before re-importing the data? The person responsible for the function confirms the expected behavior in case of conflicts, while the reviewer reproduces the re-loading process after manual transfer. The tests for creating meetings leave this question open.

## Estimating delivery time with an agent and testing that estimate {#agent-team-deadlines}

!!! principle "Engineering principle"
    **Show what the outcome will be at each deadline, what risks remain, and who can change the scope of the task.** This allows the team to agree on a balance between acceleration and maintaining necessary checks and balances.

In the import example, the team has two hours until noon. The developer estimated the work after examining the reference files. The estimates below assume one person working through the steps in sequence, an agreed conflict resolution rule and an available staging environment.

| Stage | Score | What the team gets |
| --- | ---: | --- |
| Prepare data and reproduce the conflict | 30 min | An example where a manual reschedule is lost |
| Implement a preview | 60 min | Report on proposed changes, without recording in the calendar |
| Compare the report with a reference schedule | 30 min | Verified preview |
| Implement the write operation, check for repetitions, and restore the state to its original form. | 90 min | Test results for a copy of the schedule |
| Review the change and run acceptance tests in staging | 60 min | Evidence for the release decision |

**How to respond to “With an agent you can do it in an hour”**

> In the time available, I will be able to prepare the test data and start the review process. In two hours, I should be able to present a verified list of changes, without any need to record it in the calendar. For the version with a recorded score, the total time from the start of the work is four and a half hours, provided that the staging environment is available and the review will be completed on the first attempt. If only a list of conflicts is needed by lunchtime, I suggest accepting it separately. Until the re-import of the working data is completed, we will keep the working data unchanged.

When the second engineer arrives, determine that it’s possible to start working independently (for example, preparing the schedule). Discuss when the reviewer will be available. The total number of hours can only be divided equally if the work itself is also divided equally.

**How to test the tool before it’s released for use with commands.** Choose one type of task and several participants with varying levels of experience. Agree in advance on the criteria for acceptance, acceptable data, budget, and reasons for stopping the project. Compare the [efforts required before acceptance](#agent-team-effort), returns, and defects after release. Note separately who prepared the environment and helped colleagues. If one participant only worked on familiar tasks, while the other participant was learning a new module, comparing their speeds will not tell much about the usefulness of the tool.

During the review of the pilot launch, decide where to continue working, what changes to make to the rules, and what to abandon. For example, leave the task of preparing test data and checking for conflicts to the developer. The developer can then decide on the update policy. Allocate time in the plan to review one of the disputed cases. Suggest that the colleague who did not participate in the pilot launch re-evaluate the decision based on the project materials. This way, the team can see if they can get used to the new process without constant assistance from the developer.

!!! result-check "How to verify the result"
    Let’s say that by noon, the manager asked to have only a preliminary review of the schedule prepared. The agent has already prepared and recorded the entry in the calendar. Does this mean that the schedule can be implemented according to the new agreement? It’s necessary to submit a report and ensure that the schedule remains unchanged. The possibility of implementing the entry was available earlier than the team had time to consider the consequences and make a decision regarding its implementation.
