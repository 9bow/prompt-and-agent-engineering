# Building a feature across multiple agent sessions {#agent-multi-session}

!!! principle "Engineering principle"
    Let’s say that the agent has created the tables, written the API code, and reported that 80% of the work has been completed. However, the user still cannot run any tasks yet. **Divide the work into completed scenarios with observable results.** After each stage, the team can make a decision about the next step, based on the working version of the system.

Let’s consider the development of background processing for videos. The user uploads the video, starts the encoding process, and then downloads the result later. The processing takes a few minutes. During this time, the user can close their browser, and the processing service can be restarted. This function can be assigned to an agent over several sessions. It’s important that the completion of each step can be determined without any dialog history being kept.

```{.text .ascii-diagram role="img" aria-label="Record the verified revision and scenario after each milestone. The next agent repeats the scenario and investigates any discrepancy before making changes."}
Scenario in spec -> Working version -> Test result
                                           |
                                           v
                                 New agent session
                                           |
                              Repeat accepted scenario
                                /                     \
                      Results match               Mismatch
                               |                     |
                         Next stage         Check code and data
```

## Defining the scope of each functional increment {#agent-feature-milestones}

Choose a quick check for each increment in advance, and specify [when to test the whole system](#agent-affected-tests). For example, you can test adding a video to the queue in isolation. Before release, also verify that the user can download their own processed video.

Developers can divide the work among different components: the video storage system, API, queue handler, and the web page for loading videos. This makes it easier to distribute tasks. For acceptance purposes, another division is more useful. In each line of the specification, it should be clear what new actions are available to the user, and how their results can be confirmed.

| Increment | What you can already test | What failure you can detect |
| --- | --- | --- |
| Adding a job to the queue | The user submits the video, and sees the identifier and the status “In queue” after updating the page. | There was a confirmation message on the page, but the server lost the task. |
| Running the handler | In the short video, you can see the beginning of the processing and how it transitions to the “Completed” state. | The task has been written down, but the handler doesn’t receive it yet. |
| Saving the result | After re-entering the system, the user downloads and opens the completed file. | The result was only stored in the temporary process folder. |
| Errors and retries | After a temporary failure, a retry attempt can be seen. If the format is incorrect, it indicates the reason for the failure. | Infinite repetitions, or several results of the same operation |
| Cancellation | For tasks that are in the queue and already being processed, coordinated behavior has been verified. | The handler published the result after the cancellation was confirmed. |
| Observability | Based on the task identifier, the developer can determine the waiting time and the reason for the stoppage. | The malfunction is visible to the user, but it cannot be investigated. |

For each step, determine the scenario in which the action cannot be completed. For example, if a user has no tasks, an empty list will be displayed. If there’s an error in obtaining the list, a message indicating an error will be displayed. If, instead of a message, an empty screen is displayed, the user might think that the download process failed, and they might try to upload the video again.

This is an example of the boundaries of acceptance. A minimal log of events is useful from the first stage. The diagnostic panel can be completed later. Until the actual encoder is connected, it is acceptable to replace the handler with a test version, provided that the specification clearly states that the quality of the final output has not been verified yet.

**What to store between sessions.** In the `md_specs/video-jobs.md` specification, specify the state, dependencies, test data, and a link to the result of the last check for each scenario. If the API returns a status, but it isn’t yet visible on the screen, then just record that as well. This is more accurate than marking the entire task as “completed” for the next agent.

!!! result-check "How to verify the result"
    Select the first increment and provide a brief demonstration. The user sends the request, closes the tab, opens the list again, and finds the task with the same identifier. If the command can only display the table in the database, then the user-side part of the first step is still open.

## Starting a new conversation with an agent {#agent-next-milestone}

!!! principle "Engineering principle"
    Acceptance applies to a particular version of the source code. **Before you continue, rerun the last accepted scenario on the same data.** That helps you distinguish handoff problems from the effects of new changes.

Let’s assume that it was successful yesterday to queue up the task. Today, the developer needs to execute the handler. In the new dialog box, it’s sufficient to provide the path to the specification, the protocol of the previous session, the version number, and the nearest unfinished script.

> Check that, after updating the page, the submitted video remains in the queue with the same identifier. If the result matches the protocol, then attach the handler for the short test video. For now, leave the cancellation and retries attempts aside. Show how the entry in the queue, the execution of the handler, and the status on the screen are related.

If the previous scenario doesn’t work today, stop developing the new phase. Compare the versions of the service and web application, the test script, the queue status, and the environment settings. For example, if the handler is already enabled in the new environment, the short test script can be processed until the page is updated. To replicate the original experience, it’s necessary to temporarily pause the handler on an isolated staging environment.

When working with multiple agents simultaneously, it’s important to coordinate the states of the tasks and the allowed transitions between them in advance. For example, if one agent considers canceling the final action, while another allows the handler to replace it with “Completed” later, both parties can pass isolated tests. However, when they are combined together, there may be issues. If the developer cannot respond immediately to questions regarding cancellation, [set a breakpoint for the autonomous operation](#agent-autonomy).

Before releasing the final version, recheck all the scenarios that have been implemented in one final version. If several agents are working on a function simultaneously, [verify how the relationships between components have changed](#agent-system-understanding). When alternative solutions become available, [evaluate whether it’s time to stop adding functions](#agent-code-entropy). [Experience in organizing long-term work with agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

!!! result-check "How to verify the result"
    In the confirmation step for canceling the request, send two different tasks. Wait for confirmation that one of them has been canceled. Make sure that the second task has been completed, and that its result is available. Then restart the application and open the list again. Both agreed-upon states should still be preserved in the list.
