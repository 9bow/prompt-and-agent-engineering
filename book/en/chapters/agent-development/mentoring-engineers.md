# Helping engineers become independent in the age of AI {#agent-mentoring data-edition-fallback="agent-method-combine"}

Imagine that you have become a mentor to a beginning developer. In her first month of work, she corrected several errors together with the agent. During the review process, she can explain every line of the code that has been revised. On the next task, it’s difficult for her to decide which file to start with for the investigation. In previous tasks, this decision was always made by the agent. How can we give her the opportunity to practice choosing the first step?

People become independent one task at a time. Someone can be comfortable reading code, need help selecting test data and be seeing the release procedure for the first time. A mentor needs to identify which decisions a junior colleague can make independently and which ones still need joint work.

## How mentors can design a task and gradually withdraw support {#agent-mentoring-steps}

!!! principle "Engineering principle"
    **Choose one engineering task that the student will perform independently.** Any additional assistance should be provided in a direct manner. If you are teaching the student how to locate defects today, the agent can prepare the relevant data. If you are teaching the student how to select data for testing, leave this decision to the student.

Suppose an employee submits a weekly timesheet. The application allows between 0 and 24 hours per day, inclusive. The employee enters 0 for the weekend and sees “Complete this field”. The learner’s task is to find where the system loses the distinction between zero and a missing value.

**What the instructor will do.** Take a test version of the application, a fictional employee, and a week without any real records. Make sure that the defect is reproduced. Give the student the requirements and how to open the form. Allow the student to choose the input data and the locations for the first verification. Explain when it’s necessary to stop and call a colleague (for example, if the test version tries to send a report to the working system).

**How to provide assistance in appropriate amounts.** Before giving any hints, ask the student to show what they have already checked and where there are difficulties. Start with the minimum amount of assistance that is necessary for the next step.

| Where the learner got stuck | Hint from a mentor or agent | What the learner still has to decide |
| --- | --- | --- |
| Unsure what to compare the failure with | “What other input would lead to exactly such a message?” | Compare an empty field with an explicit zero |
| Unsure where to look for the bug | “How could you tell whether the server received the request?” | Check the submission of the form and select either client-side or server-side code. |
| Found the request but the cause is unclear | “Show the value before the request is sent, as well as the content of the request itself.” | Identify where the field disappeared |
| The fix works for zero | “What was the previous limitation that could no longer function?” | Check that the empty fields are empty, and that the values do not exceed the allowable range. |

**Asking the agent to act as a mentor**

> First, ask about the behavior I expect, and what I have already observed. Wait for my hypothesis to be developed. Let’s give each other hints, and ask for the result that will change my conclusion. Don’t mention the file with the defects, and don’t show the final edited version until I ask for a joint review.

If a student repeats the same actions without gaining any new knowledge, show them the first difficult step using another small example. Then, return to the original problem and let the student choose the continuation themselves. In urgent situations, an experienced developer can make the necessary corrections immediately, while the detailed explanation can be handled later.

!!! result-check "How to verify the result"
    Let’s assume that in the test application, the value of the form before being sent is equal to the number 0. The request is sent, but the time field is missing from the request body. Where should we look first? We need to trace the process from the state of the form until it is sent. The absence of the time field even before it is sent to the server provides a specific place where we can check for this issue. The exact reason for this is still unknown.

## Checking whether a new skill transfers to a different task {#agent-mentoring-assessment}

!!! principle "Engineering principle"
    **Change just one important condition, and see if the student will reconsider the plan for the review.** Repeating the same correction steps can easily be mistaken for a skill in finding the reasons behind the problem.

Consider a second exercise involving zero. In the notification settings, a delay of zero minutes means “send immediately”. An empty field means “use the team default”. The user enters zero but still receives a notification after 15 minutes. This time the request body explicitly contains the value 0.

```{.text .ascii-diagram role="img" aria-label="In the first exercise a zero disappears before transmission. In the second it survives in the request but is lost when the server chooses a delay."}
                 Form       Request         Server action
Time tracking      0   -->  absent     -->  rejects the report
Notifications      0   -->  includes 0 -->  selects 15 minutes
```

**Provide the student with the data gradually.** First, show them the complaint. When the student asks for the body of the request, show them the value. If they suggest checking the server’s work, tell them that the server has saved 0. When the student asks for the log of the background task, show them that it has read 0 and selected a command delay. Now, there’s a basis to check the condition for selecting a command delay in the background task. Editing the form of sending here won’t help at all.

After analyzing the situation, ask the student to prepare a scenario in which a delay should indeed be applied to the command. Then, change the command settings from 15 minutes to 30 minutes. When the field is empty, a new delay is expected; when it’s zero, immediate sending is required. This check will also detect incorrect edits that state “send immediately whenever the field is empty”.

**What should be written at the end of the session.** For the next meeting, it’s sufficient to write a brief description of the actions taken, any hints given, and the next task to be completed. For example: “I personally selected two entry points and localized the error to a background task. After receiving the hint, I checked the case with an empty field. Next time, I will choose to check the previous behavior myself.” The student should understand how the mentor will evaluate this step. There isn’t enough information to ask the agent about these details.

When the developer can fix the bug themselves and knows how to verify the proposed fixes, they can provide more details to the agent. It’s useful to switch roles here as well. Let the developer review the proposed fixes and help the colleague understand the similar defects. The new powers to modify the working system need to be agreed upon separately.

!!! result-check "How to verify the result"
    Let’s assume that the student immediately found a familiar null check in the notification form. Then, he abandoned this hypothesis when he saw the request with a null value. Is this progress? Yes, the student has changed their plan based on the observed results. Ask him to show us at which stage the delay of 15 minutes first occurred, and how to verify both acceptable settings after making the changes.
