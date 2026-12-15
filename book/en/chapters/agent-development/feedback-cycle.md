# Speeding up agentic development from the first edit to testing on a staging server {#agent-feedback-cycle data-edition-fallback="agent-harness-design"}

Imagine that your document importer drops the last page of a multipage document. You ask an agent to fix it. The agent edits the importer in two minutes, then spends another twenty-eight minutes installing dependencies, building the application, running tests and waiting for results in staging. Half an hour later, you find out the last page is still missing. The agent changes the loop condition and starts the whole process again.

Ten attempts in a row take five hours. Even if the agent cuts the time it spends writing each change to one minute, that saves just ten minutes across all ten attempts. What if you could spot the missing page in seconds, before building the application?

**Measure two intervals from the beginning of the editing process.** The first interval ends when the developer or agent determines that a specific error has been corrected. The second interval ends when all versions of the code have been reviewed and approved by the team. These intervals have different reasons for causing delays, and they also involve different methods of shortening the process.

## Measuring the time from a code change to a test result {#agent-cycle-timing}

!!! principle "Engineering principle"
    **Follow one of the edits from the beginning until the final check is completed.** For each stage, record the waiting time and the actual execution time. In the test report, you may see that it took 40 seconds to complete the tests, but you might not notice that it actually took a quarter of an hour to run these tests at all.

Let’s take an example of importing a document. It takes 30 minutes from the start of editing until the result is ready in staging. The steps are carried out in sequence. The time taken for each step is hypothetical.

| Stage | Minutes | What to check in the log |
| --- | ---: | --- |
| Agent edits the code | 2 | When was the first revision ready? |
| Waiting for a CI runner | 3 | How many tasks have been waiting in the queue before starting to be processed? |
| Installing dependencies | 4 | Which packages had to be downloaded again |
| Building images | 5 | Why was the web application recompiled together with the importer, when the code didn’t change at all? |
| Preparing the database | 3 | Time spent on migrations and loading sample data |
| Running tests | 8 | When the test for the last page finished |
| Deploying to staging | 3 | How much time was spent on conveying the image, and waiting for it to be ready? |
| Checking in a browser | 2 | When the user was able to open the imported document |
| **Time to a result in staging** | **30** | **At what point was the error first detected?** |

**When stages run in parallel**, adding their durations measures the combined work. Elapsed time depends on the *critical path*, the longest sequence of dependent operations required to finish verification. Suppose a build completes, then API tests run for four minutes and browser UI tests run for seven minutes in parallel. The next stage can start only after both suites finish.

```{.text .ascii-diagram role="img" aria-label="After a three-minute build, four minutes of API checks and seven minutes of UI checks run in parallel. Acceptance takes two more minutes, for a total of twelve."}
                   +--> API, 4 min ---------+
Build, 3 min ------+                        +--> Acceptance, 2 min
                   +--> UI, 7 min ----------+

Time to result: 3 + max(4, 7) + 2 = 12 min
```

**Asking the agent to locate delays**

> Follow one of the imports through the logs of the local execution, CI, and staging environment. For each stage, show the time it took to queue up, the start and end times, the input data, and the resulting output. Mark the parallel operations. Identify the first check that can detect any missing pages.
>
> Compare several runs on the same performer. Distinguish the first run in a blank environment from the repeated runs after changing one function. Show that what is downloaded, reassembled, and created anew. Propose a way to test each hypothesis about delays. Do not change the settings for now.

Compare runs with the same set of tests and data volume. For each series, indicate the number of runs, the median (the middle value of a sorted sequence), and the duration of the slowest runs. Also, analyze errors and repeated attempts separately. If the interrupted builds are no longer included in the statistics, the average time to successful completion may decrease, although the team has to wait longer.

**How to distinguish between a cold run and a repeated run.** Test one iteration on a new executor without cache, then repeat the test on the same executor. In the third iteration, measure the usual changes made to a single function. If only the second iteration was fast, investigate what saved results no longer need to be used when modifying the original code.

!!! result-check "How to verify the result"
    In the diagram, reduce the time required for API verification from four minutes to one minute. The acceptance process will still start at the tenth minute. Now, reduce the time required for browser-based verification from seven minutes to five minutes, with the original API verification time still being four minutes. The result will be ready within ten minutes. Check the calculations against the marks indicating the start and end of the entire process.

## Selecting tests for the components that changed {#agent-affected-tests}

!!! principle "Engineering principle"
    **Start with a test that simulates the defect.** Then, test the users of the modified code and ensure that a complete execution is performed. The location of the file in the repository indicates where to find the tests. The boundary for testing is determined by the behavior that might have changed.

Selecting checks based on which parts of a system a change affects is called *Test Impact Analysis*. Suppose a document editor uses a shared page parser in the preview window, the background importer and a conversion utility. An agent changes one parser function. If it only runs the tests in the importer directory, a user could be the first to notice a conversion error.

1. **After making any adjustments, run a quick test with the document that consists of two different pages.** Compare the content of the last page. The time required to prepare such a document should be included in the estimation.
2. **Before transferring the increment**, identify the direct and indirect consumers based on module dependencies, calls, queues, and data diagrams. Verify the pre-viewing, import, and conversion processes. Save the list of selected tests and the basis for the selection.
3. **In CI, run the necessary tests for the final version.** If the entire set of changes can be implemented within an acceptable time frame, then proceed with each change. In a complex project, the team can perform quick reviews for minor changes, while allowing for longer compatibility tests to be carried out according to the schedule and before the product is released. Indicate in advance which tests must be completed before merging and releasing the product.

| Change | What to check first | When to expand the scope |
| --- | --- | --- |
| Button label | Screen, translations and accessibility of the label | The overall component of the button has been changed. Alternatively, the key can be used on multiple screens. |
| API response field | Code that writes and reads the field | In this system, both old and new clients are working at the same time. |
| Database migration | Creating an empty database and updating the database with the original schema and data | The general tables have changed, or there are two versions of the service coexisting during the release process. |
| General library, access rights, build configuration | Test for the specific change | If the group of consumers is unknown, immediately start with the full set of participants. |

The coverage history helps to identify tests that previously executed the modified lines of code. The new branch has not been executed yet, and the subscriber for this event might be in another repository. Therefore, it’s useful for the agent to compare the coverage history with the system’s configuration. If the list of affected tests is empty, determine the reason for this. For the modified behavior, a new test may be needed.

!!! result-check "How to verify the result"
    Compare the selective and full runs for one revision. If an error is found outside of the selected set, reproduce it in the original version as well. If the error is caused by modifications made to the importer, add the missing connections to the rules for selecting tests. Recheck the selection process. Additionally, identify the cause of the program’s errors.

## Why container images get rebuilt and dependencies get downloaded again {#agent-cycle-cache}

!!! principle "Engineering principle"
    **For each repetitive operation, determine which input data determines its outcome.** The resulting value can be used again, as long as those data and conditions remain compatible.

In the Docker project, the image of the import service is created. First, the entire repository is copied into the image. Then, the Python packages are installed. A single change in the handler changes the contents of the copied files. The collector can no longer use the same result from this step and the subsequent steps that depend on it.

```{.text .ascii-diagram role="img" aria-label="The original build copies all source code before installing packages. The revised build copies dependency files and installs packages before copying application code."}
On each source change
    copy the whole project --> install packages --> build the app

When installation only needs the dependency file
    dependency file --> install packages --> source code --> build app
    |__________________________________|
          reusable from cache
```

Before installing dependencies, copy every file the installer reads, including lockfiles and local package definitions. Use `.dockerignore` to keep unnecessary logs and output directories out of the build context. When a shared library changes, rebuild the images that depend on it. [Docker layer order and build caching](https://docs.docker.com/build/cache/optimize/)

| Repeated work | What to keep | When to rebuild it |
| --- | --- | --- |
| Installing system tools | Base image with compiler and libraries | When switching to a different platform, tools, or during planned updates of the base version |
| Downloading packages | The cache of package managers’ downloads. On one-time CI runners, check where this cache is stored between tasks. | If there isn’t a suitable package available, please download the correct version and check it against the specified dependencies. |
| Loading a large model for a test | Version the model weights separately from the application image | If the required version has changed, or if the verification amount does not match, |
| Installing all services from scratch | Preconfigured environment template | If the versions of the tools or the required environment settings have changed |

**How to distinguish between two reasons for delays.** The installer may have to perform the package installation again, but it will still retrieve the packages from the local cache. In the log, note separately the number of times each step is performed, the amount of network traffic involved, and the time taken to unpack the packages. This will help us understand which operations can be reduced.

!!! result-check "How to verify the result"
    First, only change the text of the message from the importer. Check that the new text has been imported correctly, and that the installation of unchanged packages has not been skipped. Then, in the test branch, change the version of the dependency, and verify the actual version that has been installed. Repeat the build process on a clean executor, without cache, in order to identify any missing files and hidden dependencies.

## Testing the system locally, in CI, and in a staging environment {#agent-test-environments}

!!! principle "Engineering principle"
    **For each important scenario, design a way to prepare the data, run the system, wait for the results, verify them, and restore the original state.** Indicate which actual components are involved in the verification of each environment, and what is replaced by simulation.

Let’s say that a user uploads a two-page document. After the application is restarted, the user should be able to see both pages in their original order. To ensure this, a client, API, queue, handler, and storage are required. If the developer can only call the parsing function locally, it will be difficult for them to replicate the situation where a page is lost between the queue and the storage.

| Environment | How to reproduce the scenario | Remaining risk |
| --- | --- | --- |
| Developer’s machine | Use a single command to bring up the minimum working system with a local database and a queue. Open the document using the client. For the external service, use a managed shutdown mechanism. | The dummy can also respond to an error or a repeated request in a different way. |
| CI | In a clean environment, obtain the same version of the original sources. Unroll dependencies, run the overall scenario, and save the logs. | A specific configuration has been tested. Some of the integrations can be replaced. |
| Isolated staging environment | Unpack the compiled version, and run the script through the application’s network address and testing processes. | There are still differences in the load, data volumes, and configuration settings compared to the operating system. |

If the external device or closed service is not available on the laptop, then keep a local way to reproduce the successful responses, failures, and delays. Additionally, plan to verify the contract with the actual testing integration. In the report, it should be clear where each test was conducted.

**How to prepare the data once.** Create a set of small files that are versionable, with known contents and a snapshot of the test base after loading the source data. For each execution, create a separate copy of the snapshot with the desired version of the schema. Identify your own test accounts, queues, and file directories, or organize the data by the execution identifier. After a failure occurs, only clean up the objects related to that execution.

If you are checking for database updates, restore the snapshot **before the migration** and apply the migration during the testing process. The snapshot of the updated database will allow you to test the document’s readability. However, it will also mask any errors that may arise from transferring old pages. Also, keep the check for creating a database from scratch as well.

!!! result-check "How to verify the result"
    Ask the agent to execute the import process twice, with different documents. First, do it sequentially; then, do it in parallel. Based on the task identifiers, ensure that each execution reads its own pages. For the background operation, wait for a specific state with a time limit. If the time limit is exceeded, save the last state of the task and the logs of its handler.

## Deploying an increment to a virtual machine for testing {#agent-stage-delivery}

!!! principle "Engineering principle"
    **Please create a test version once, and then send the same artifact to the staging environment (for example, the service image).** Successful delivery of the file does not mean that the new version of the application is ready to be used in staging.

Let’s assume that only the import handler has changed in the project. The new handler is compatible with the current versions of the API and web application. There is no need to transfer data. The team uses two virtual machines. On the first machine, the API is tested, and on the second machine, scripts are executed through the browser. The same version of the handler should work on both machines.

```{.text .ascii-diagram role="img" aria-label="CI builds and tests the importer image. Two virtual machines fetch the same image. On each machine, verify the running handler version and run the assigned scenario."}
Source revision --> CI build --> Check image --> Registry
                                                     |
                        +----------------------------+
                        |                            |
                        v                            v
                    API VM                       Browser VM
                    Verify version               Verify version
                    Check response               Open document
```

1. **Record exactly what you deployed.** Save the source revision, build ID and a fingerprint of the image contents (the *digest*). Record compatible versions of the API, web application, database schema and test data. An image name with the tag `latest` can point to different contents over time. [Docker image digests](https://docs.docker.com/dhi/core-concepts/digests/)
2. **Prepare the staging environment.** For parallel branches, create temporary VMs using a verified template. Alternatively, you can use independent instances of the application. Set a deadline for deleting these instances. On the overall staging environment, decide who can update it during the testing process.
3. **Provide the necessary changes.** Obtain the image of the handler from the storage system, based on the specified identifier. Only replace the handler if compatibility is confirmed. When changing the format of messages in the queue, first check the status of the tasks that have already been assigned, and coordinate the order of updating senders and recipients.
4. **Wait for completion and check the version.** Compare the object identifiers of the running instances. Send a control task, and use its identifier to find the version of the handler that actually executed the task. This way, you can identify old processes that are still reading the overall queue.
5. **Check the results and restore the environment.** Save the report, complete the testing tasks, delete the temporary environment, or return to the synchronized version of the staging environment. If the data has changed, check how to restore it in advance. Returning to the previous state does not cancel the migration process.

!!! result-check "How to verify the result"
    Let’s consider the discrepancy between the CI report and the results in staging. According to the CI log, build 42 has passed all tests. On the staging environment, the API responds with version 42, but the control document still processes the version 41 process. The testing of the new handler remains unfinished. Identify the reason for the routing issue, and then repeat the script with a new task identifier.

## Using the project harness to speed up checks {#agent-cycle-harness}

!!! principle "Engineering principle"
    **Give the agent short commands for different stages.** Also, specify what results are sufficient to proceed to the next stage. This way, the speed can be increased, while still ensuring that necessary checks are carried out and any missed scenarios are identified.

In the example project, the developers described the commands for executing tests in the `Makefile` file. Here’s how an agent can invoke these commands from the terminal. There is no need to install any programs in order to read this chapter.

| Example command | What the harness does |
| --- | --- |
| `make test-fast` | It reproduces a specific error in a small file. |
| `make test-affected` | It displays a list of the affected components, the tests that were selected, and the reasons for choosing those tests. When the dependency graph is incomplete, it extends the execution process. |
| `make test-full` | It starts the full set of tests and keeps track of the number of tests that were executed, failed, or skipped. |
| `make env-prepare`, `make env-reset` | It creates isolated data and returns **its own** test environment back to its original state. |
| `make deploy-test`, `make verify-test` | It obtains the specified artifact in the designated staging environment. It also checks the version and the user script. |
| `make profile-development-cycle` | It shows the duration of each stage, as well as the waiting time and rework involved. |

**Example rule for AGENTS.md**

> After making local adjustments, start by reproducing the defect. Before submitting the changes, perform checks on the affected components. Explain the composition of the set and indicate any missing elements. Wait until the CI process is completed for the final version. On the staging environment, verify the version of the working component. If the verification is blocked, indicate the reason and wait until the action that depends on its result is completed.

**When the improvements to the harness will pay off.** Let’s say that the team reduced the entire sequential cycle from 30 minutes to 5 minutes, while still maintaining the necessary checks. With 100 such iterations, the savings would be 2,500 minutes, or 41 hours and 40 minutes. If it took five hours for one engineer to complete the improvements, and all of the saved time actually prevented him from working on other tasks, then the costs will be equal after 12 iterations. If the engineer was working on another task during this time, please estimate the [actual person-hours freed up](#agent-team-effort) separately. Also, consider the maintenance work required for the harness.

!!! result-check "How to verify the result"
    Compare both versions of the process on a working program and on a copy with known defects. Compare the list of actual tests performed, the time taken to detect errors, and the time taken to [accept the results](#agent-acceptance). If the execution became faster due to skipping the last page of the test, the gain in minutes compensated for the loss in testing.
