# Which engineering skills still need practice in the age of AI? {#agent-core-skills data-edition-fallback="agent-methods"}

Imagine two developers working on a ticket booking service. The first developer writes a query to the database by memory. The second developer opens a reference guide to SQL. Both developers get the correct results using the test data. Then, the second developer asks what will happen if two people try to occupy the last available seat at the same time. This question changes the plan for the testing process.

**What parts of the work do you need to be able to do on your own, even if the agent is willing to take over those tasks?** The answer depends on the decisions you make, how much time you have to spend testing, and who will be responsible for dealing with any consequences of mistakes.

## What to remember, what to look up, and what to practice yourself {#agent-skill-priorities}

!!! principle "Engineering principle"
    **Choose the solution that you will implement at work.** Determine what needs to be noticed without any hints or guidance from others. Identify which details can be clarified as the project progresses, and decide which actions should be taken in advance. To open the desired page of the documentation, it’s necessary to first identify the problem itself.

Let’s go back to the example of selling movie tickets. The agent suggested checking the number of available seats before making a booking. The developer sees two requests to the database. First, the program calculates the remaining seats; second, it assigns those seats to the users who have made reservations. What is important to remember before asking the agent to explain the code?

| What the engineer needs to do | Booking service example |
| --- | --- |
| Spot a risk while reading code | While reading the remaining text and its changes, another request may take the last position. |
| Find precise information | Install the correct version of the database, and check its documentation to see what will happen when a single line is changed at the same time. |
| Verify the mechanism independently | Organize two competing requests and check the responses, the remaining seats, and the number of confirmed reservations. |

**Why isn’t one correct answer enough?** Let’s assume that there’s only one free spot at the beginning. Both handlers read the remaining value before either of them writes a new value. In this example, each handler keeps its own booking and writes the previously calculated remainder. The database allows both entries to be written.

```{.text .ascii-diagram role="img" aria-label="Both handlers see one available seat and each writes zero. Two bookings are confirmed for a single seat."}
Time      Anna's request          Boris's request
  |       Reads 1 seat left
  |                               Reads 1 seat left
  |       Writes 0
  |       Confirms booking
  |                               Writes 0
  v                               Confirms booking

Result    0 seats left. 2 confirmed bookings.
```

The “remaining bookings are non-negative” test will pass. The developer, who understands the service’s limitations, will require that we also check the number of bookings. In this example, with two allowed requests for the last available spot and a functioning system, one customer should receive confirmation, while another customer will receive a message indicating that no spots are available. After both requests are completed, there should be only one confirmed booking remaining in the database.

**How to evaluate the proposed correction.** One option is to have the database reduce the remaining amount by one unit, only if it is still greater than zero. The checking of the condition and the reduction should be performed as a single, inseparable operation. If no lines have changed, the handler has no right to confirm the booking. Combine the reduction of the remaining amount with the creation of a booking into one transaction, so that any errors during the saving of the booking do not result in a session having a lost seat. Please clarify the documentation of your database regarding conflicts between simultaneous entries, and what the handler should do in such cases.

You can assign an agent to assemble the staging environment. You determine the sequence of events in which the error occurs. If both requests are sent from the developer’s computer at the same time, the server can still process them in order. Ask for a log to show that both reads on the original version were completed before the first entry. If the correction requires the second request to wait for the completion of the first one, the original sequence of events is no longer possible. Check that the second request has indeed waited for the completion of the first operation and received the correct response. Attempting to make both requests read the remaining data before the first entry may block the entire test process.

!!! result-check "How to verify the result"
    Let’s say that the agent presented a log with two successful bookings in one second. What information needs to be requested before an error is reported? Check which movie theaters the two bookings correspond to, and how many seats were available before they were booked. It’s allowed by the service’s rules to have two successful bookings for different theaters, or for two available seats.

## Choosing a skill to practice on your next task {#agent-skill-practice}

!!! principle "Engineering principle"
    **Look at the solution you decided to use in a recent problem.** Turn it into something concrete that you can implement yourself. It’s easier to evaluate one questionable solution than trying to understand the intentions behind the “better database solutions”.

For the engineer who is on duty in the service department, there may be moments when they need to choose a method to restore the system. For the developer who is working on a new feature, they have the opportunity to study the documentation and conduct experiments. The priorities for the same technology will vary from one situation to another.

| Area | What to delegate to the agent | What to learn to do yourself |
| --- | --- | --- |
| Languages and libraries | Write a routine data converter | Based on the code, it can be predicted what will happen when there’s empty input, and who will handle any exceptions. |
| Working with data | Write a query and prepare a dataset | Determine how the repetition of operations or simultaneous writing will affect the data. |
| Design | Find several ways to modify the interface of the module. | Name the consumer for whom one of the options violates the agreement. |
| Diagnostics | Collect logs from several services based on the request number. | Choose an observation that distinguishes between two plausible causes of the failure. |
| Performance | Prepare a load test | Check whether the load corresponds to the actual situation, and where the delay has been shifted. |
| Requirements analysis | Group user requests by topic | Determine which actions the user cannot complete, and what would constitute success. |

**How to conduct such a training session.** Take a solution from a recent review. For example, following the advice of an agent, you added an index for searching documents. For now, you can only repeat their command. Choose a more precise goal - according to the plan, you need to explain why the search was slowed down for one client.

1. Before contacting the agent, write down your assumptions. For example, one customer may choose almost all of the documents, while another customer may choose just a few out of a million documents.
2. Please find two reproducible cases in the test data. Compare the number of lines that had to be processed in each case, and how many of those lines were returned to the user.
3. Please ask the agent to suggest another reason for the difference in search time, and how both hypotheses can be tested. For example, one execution might be able to read the already prepared data from memory.
4. In the next task with a different request, please choose the appropriate comparison method and explain the result to your colleague. If you get stuck again while reading the plan, work through this step separately.

Keep in mind what will help you to ask the right questions at the right time. Have readily available reliable sources and commands for finding accurate information. Practice the actions that need to be taken under time constraints in a safe environment.

!!! result-check "How to verify the result"
    Imagine that you are on duty and you need to decide whether it’s possible to re-run a task that was interrupted. Which exercise should you choose? In the training set, the processing is interrupted after the first saved record. Predict the state of the data after re-running the task. Run the task again and check how the already completed work is recognized. If you can explain when rerunning a task becomes dangerous, then you have a basis for making a decision.
