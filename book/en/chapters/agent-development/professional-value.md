# What makes an engineer valuable in the age of AI? {#agent-professional-value data-edition-fallback="book-conclusion"}

Let’s compare two approaches to solving the same problem. Suppose two developers are given the same task and access to the same model. Every morning, the team members download a large amount of results again. The manager asks them to double the speed of the export process. One developer managed to achieve the desired speed within a day. The other developer spent the morning working with the team members and suggested changing the task itself.

Which one contributed more? For now, we only know what each of them did. To answer this question, we need to find out why people needed to export data, what limitations the system has, and what has changed in the operation of the laboratory.

## Which decisions still belong to the engineer? {#agent-value-decisions}

!!! principle "Engineering principle"
    **Trace the request for a change through to the decision the user makes with the software. Compare how each option helps that person and what new errors it could introduce.**

Let’s go back to the example with the laboratory. Every morning, the employees would open the exports from yesterday and today. They were interested in knowing what results had been obtained, which issues had been resolved, and which issues had been returned. Even the immediate export would still provide them with enough work, compared to the two tables. In addition, the complete file was also needed by another department for monthly comparisons.

**Options to discuss with the agent and users**

| Option | Benefit to users | What the engineer needs to find out |
| --- | --- | --- |
| Speed up the full export | Everyone who receives the file waits less | How long does the waiting time take, and how much time is spent on manual comparison? |
| List the changes made in the past 24 hours | Staff can see recent changes immediately | Who will notice the correction made on Friday, if the employee returns on Monday? |
| Show the changes from the last confirmed comparison. | Work can resume after an interruption | Who verifies whether the returned results are accurate? And how can incorrect verifications be corrected? |

**What the trial revealed.** The developer and the lab staff laid two printouts side by side. Someone had corrected one row and removed another in the newer table. The printouts showed that a row had disappeared, but they couldn’t say why. Someone might have withdrawn a result or changed the export filter. Comparing files without access to withdrawal records can trigger a false alert.

Then, the engineer asked where the reviews were stored and who had the right to access them. Since the source of the problem hasn’t been found yet, it’s possible to display a list of discrepancies, marked with the label “The cause requires further investigation”. The decision on whether this is sufficient for the morning’s work is made together with the employees from the laboratory. If skipping the reviews is not allowed, the team will continue to perform the usual mandatory checks until a new method is determined.

The agent here has work to do before writing the code. Ask him to find out from the project where the lines of code that are exported come from, and what conditions exclude them from being included in the file. Then suggest to him that he should refute your idea.

> Let’s assume that we are showing the changes from the last confirmed verification. Identify three situations where a user might overlook an issue or see a false review. For each of these situations, distinguish what can be seen from the code from what needs to be determined from the users. Propose a way to verify one of these situations without changing the working system.

**When is it appropriate to stick to the original request?** Imagine another laboratory where the program automatically compares files, and the recipients have to wait for the export process to complete. In this case, speeding up the export process can be more beneficial than creating a new screen with differences. Being able to abandon one’s own beautiful idea also helps, as it saves time and takes into account the actual conditions.

!!! result-check "How to verify the result"
    Let’s say that on Friday, the laboratory technician opened the list of changes, but didn’t have time to check it. On Monday, the list is empty. What solution needs to be found in the code? Determine when the program should remember which changes have been checked by the technician. If this is sufficient, then the unchecked changes can be removed from the list. Test these two scenarios separately: when leaving before confirmation, and when there’s a completed check.

## Demonstrating your contribution and choosing where to grow {#agent-value-evidence}

!!! principle "Engineering principle"
    **For a significant problem, it is necessary to keep the existing solution, its rationale, the observed results, and any remaining uncertainties.** After a few months, based on such records, it can be determined under what conditions the solution should be re-evaluated or revised.

Let’s assume that the laboratory has agreed to test the preliminary list of differences. The staff still compare the results with the complete set of data. The team measures the time it takes from the start of the process until the verification of the comparison is completed. This includes also the analysis of the rows that are disputed. The numbers below are fictional.

| Over five business days | Previous workflow | With the new list |
| --- | ---: | ---: |
| Completed comparisons | 20 | 25 |
| Total staff time | 200 minutes | 175 minutes |
| Average time per comparison | 10 minutes | 7 minutes |

The observed difference is three minutes per comparison. Can we really say that this function saves 30% of the time? Indeed, the average time for both groups does differ by 30%. But in the second week, there might have been fewer corrections per comparison. Compare the volume and complexity of the work, as well as the number of errors and false messages. To test this, participants can be given comparable sets of data with known changes, and the order in which they are presented can be changed in two ways. The time required to prepare and support the function also needs to be taken into account.

**How to describe your contribution to the project**

- **What was discovered.** From the two images of the data, it’s not possible to determine the cause of the disappearance of the results. It’s possible that the employees misinterpreted the change in the filter as a review.
- **What solution was proposed?** It was suggested to highlight the differences separately from the reasons for them. This would also allow for a full review of the situation, as well as taking into account the confirmation provided by the employee.
- **What the team has checked.** On the prepared examples, it was clear that the difference between a review and changes to the filter was evident. During the pilot run, the processing time was measured. The long-term effects still need to be evaluated.
- **What can colleagues use.** We have saved two sets of data that have the same external symptoms, but different causes. We’ve added these data to the test for the next version of the export process.

When you refuse to proceed with dangerous or unnecessary refinements, it can be difficult to demonstrate the benefits. Keep a reproducible case where the original proposal led to incorrect results, and document how this affected the team’s decision-making process. The potential losses and costs associated with the rejected option remain estimates. Separate these estimates from the actual results obtained from the rejected options.

**If you’re afraid of falling behind your colleagues who use AI more frequently…** Take a familiar task for example, where you often don’t have enough time. For example, when reviewing code, you have to manually find all the places where the program generates exports. In one of the completed tasks, you can assign this task to an agent. Compare its list with the known places where calls are made. Identify at least one missing item in its list. If you can learn to get a list of the same completeness in less time, and also notice its limitations, then you’ll be able to work more efficiently. You can test its effectiveness in the next review.

**How to choose the next goal for yourself.** Remember the recent situation where you waited for guidance from an experienced colleague. If the colleague identified a hidden requirement, observe the user’s behavior together with them. If you can identify the reasons from the log, try to implement a similar approach yourself. If you have developed a testing method that is now used by the entire team, track how it influenced subsequent changes. In every case, clearly define the action you want to learn to perform without guidance.

Over time, the usual way of writing code may change several more times. It’s useful to keep returning to those two questions from time to time. What solutions are now available to me thanks to this agent? What solutions can I use to explain and re-evaluate these solutions, if circumstances change tomorrow?

!!! result-check "How to verify the result"
    Imagine that, one month later, another developer added an export filter. The new test noticed that the line that was hidden by the filter was marked as “returned”. What can you say about the value of the previous work? There’s a specific case where reusing this test could have prevented errors from occurring before the product was released. It’s unclear how many such errors would have occurred without it, over the course of a year.
