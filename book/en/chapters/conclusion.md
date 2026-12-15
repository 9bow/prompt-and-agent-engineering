# What are engineers responsible for when agents write the code? {#book-conclusion}

Imagine it takes just one minute to go from an idea to a working program. What will you do with the second minute?

You could ask the agent to add another feature. Or you could show the program to the person you built it for and watch them try to get their work done. A few minutes of conversation might persuade you to drop half the features you had in mind. The agent’s speed helped you discover sooner **what was worth building in the first place**.

At the start of this book we looked at how a model chooses the next token. By the end we were discussing how to entrust several agents with a change to a large system. One question runs through all four parts. **What gives us reason to trust the result?**

We saw how context and generation settings affect the choice of the next token. A grammar can constrain the form of an answer. To check a fact, we still need [a reliable source](#rag-evidence). Even swapping two blocks in a prompt can change the model’s decision. To find out whether that helped, we have to compare both versions under the same conditions and examine the errors.

In agentic development, a single mistaken assumption can travel from the task description into the code, tests and documentation. All three will agree. Yet when we [walk through the entire user journey](#agent-acceptance), we may discover that we’ve cut a two-second step down to one second. The rest of the job still takes the user half a day.

**There’s another side to faster development.** In a day, agents can make more changes than a team has time to understand. A month from now, someone will need to revisit an earlier decision. Who will be able to explain why it was made, which other systems depend on it and what will happen if we reverse it?

The more we delegate to agents, the more often we have to design the development process itself. **Whenever a sound engineering decision will need to be repeated across a project, it’s worth [turning it into a rule an agent can use](#agent-reusable-rules).** Leave an example, explain the reasoning and show how to verify the result. The next agent can apply the rule without a reminder. A future colleague will know when to reconsider it. That way, what we learn on one task stays with the project long after the conversation ends. Sometimes [the value of that decision](#agent-professional-value) only becomes apparent a month later, when a check you wrote helps a colleague catch a bug before release.

Perhaps one day agents will handle everything from the first conversation with a user to release and maintenance. Even if an agent can predict the consequences of every option accurately, **the people who authorize the release remain responsible for the choice**. Whose convenience are we buying at the cost of more work for someone else? What risk are we willing to take, and who will bear the consequences? When is [the result good enough](#agent-good-enough)?

We can start preparing for that future today. Before asking an agent to explain unfamiliar code, try to predict how the program will behave if something fails. Ask the agent to find a counterexample. If your prediction was wrong, find out why. As you work on the software, you also develop your ability to spot what the agent overlooked.

Think back to that second minute. You already have a working program and the time you would once have spent writing it.

**What questions about people, the system and the consequences of your decisions do you now have time to ask?**
