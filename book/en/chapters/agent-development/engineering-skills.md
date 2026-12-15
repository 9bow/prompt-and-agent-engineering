# Which engineering skills still need practice in the age of AI? {#agent-core-skills data-edition-fallback="agent-methods"}

Imagine two developers working on a booking service. One writes a database query from memory. The other consults the SQL reference. Both get the right results on the test data. Then the second developer asks what happens when two people try to book the last seat at the same time. That question changes the test plan.

**What do you need to be able to do independently, even if an agent can take over?** That depends on the decisions you make, how much time you have to verify them and who will deal with the consequences of a mistake.

## What to remember, what to look up, and what to practice yourself {#agent-skill-priorities}

!!! principle "Engineering principle"
    **Pick a decision you’ll face at work. Identify what you must spot unaided, what you can look up as you go and what you should practice ahead of time.** To find the right page in the documentation, you first have to recognize the problem.

Consider the movie ticket example again. The agent proposes checking availability before creating a booking. You see two database operations. The first reads the number of seats left and the second subtracts one. What should you recall before asking the agent to explain the code?

| What the engineer needs to do | Booking service example |
| --- | --- |
| Spot a risk while reading code | Another request could claim the last seat between the read and the update. |
| Find precise information | Identify the database version and look up how it handles concurrent updates to the same row. |
| Verify the mechanism independently | Make two requests compete for the last seat. Check both responses, the remaining seat count and the number of confirmed bookings. |

**Why isn’t the final count enough?** Suppose there’s one seat left for a screening. Both request handlers read that count before either writes a new value. Each saves its own booking and writes back the count it calculated earlier. The database accepts both writes.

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

A test that checks only that the number of seats left is nonnegative will pass. An engineer who understands the booking rule will also count confirmed bookings. If two valid requests compete for the last seat and the system is otherwise healthy, one customer should receive a confirmation and the other should hear that the screening is sold out. Once both requests finish, the database should contain just one confirmed booking for that last seat.

**How to evaluate the proposed fix.** One option is to have the database decrement the number of seats left only if it’s still positive. The check and the decrement must be atomic. If the update affects zero rows, the handler must decline the booking. Decrement the count and create the booking in a single transaction so that a failed insert won’t cost the screening a seat. Check the documentation for your database version to see how it handles concurrent writes and what the handler should do if they conflict.

You can ask an agent to set up the test environment. You need to specify the interleaving that triggers the bug. Even if you send both requests at once, the server may process them one after the other. On the original version, ask for a trace showing that both reads finished before the first write. If the fix makes the second request wait for the first, you can no longer force that sequence. Verify that the second request actually waited and got the right response. Forcing both reads to complete before the first write could leave the test blocked indefinitely.

!!! result-check "How to verify the result"
    Suppose the agent shows you a log of two successful bookings in the same second. What else do you need to know before reporting a bug? Check which screening each booking was for and how many seats were available beforehand. Two bookings are legitimate if they’re for different screenings or if two seats were available.

## Choosing a skill to practice on your next task {#agent-skill-practice}

!!! principle "Engineering principle"
    **Think of a decision you took on trust in a recent task. Turn it into an action you can perform independently.** It’s easier to assess whether you can verify one disputed decision than whether you’ve “gotten better at databases.”

An engineer on call may have minutes to choose a recovery strategy. A developer building a feature may have time to consult the documentation and run an experiment. The same technology calls for different priorities in each role.

| Area | What to delegate to the agent | What to learn to do yourself |
| --- | --- | --- |
| Languages and libraries | Write a routine data converter | Read the code and predict what happens with empty input and who handles any exceptions. |
| Working with data | Write a query and prepare a dataset | Predict how retries or concurrent writes will affect the data. |
| Design | Propose alternative changes to a module’s interface. | Identify a caller whose contract one of the alternatives would break. |
| Diagnostics | Collect logs from several services using a request ID. | Choose an observation that distinguishes between two plausible causes of the failure. |
| Performance | Prepare a load test | Check whether the workload is realistic and where the bottleneck has moved. |
| Requirements analysis | Group user requests by topic | Identify what users can’t do and what success would look like. |

**How to practice.** Pick a decision from a recent review. Suppose you added a document search index on the agent’s advice. So far you can only repeat the command. Set a specific goal for practice. Can you use the query plan to explain why search slowed down for one customer?

1. Before asking the agent, write down a hypothesis. Perhaps one customer’s query matches almost every document, while another’s matches just a few out of a million.
2. Reproduce both cases on test data. Compare the number of rows scanned with the number returned to the user in each case.
3. Ask the agent for another possible cause of the timing difference and a way to test both hypotheses. For example, one query might have read data already cached in memory.
4. On a different query, choose the comparison yourself and explain the result to a colleague. If reading the query plan still trips you up, practice that step separately.

Remember enough to ask the right question at the right moment. Keep reliable references and lookup commands handy. Practice time-critical operations in a safe environment.

!!! result-check "How to verify the result"
    Imagine you’re on call and need to decide whether it’s safe to restart an interrupted job. How could you practice that decision? On a test dataset, stop the job after it saves the first record. Predict the state of the data after a retry. Rerun the job and check how it recognizes completed work. If you can explain when a retry becomes unsafe, you have a basis for deciding.
