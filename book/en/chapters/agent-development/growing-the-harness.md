# Growing a project harness from an agent’s one-off scripts {#agent-harness-growth}

!!! principle "Engineering principle"
    A new session produces almost the same script again. **Extract repeated operations into shared commands and document where to find existing scenarios.** An agent can compose the next check from familiar steps and spend less time on setup.

An agent wrote a script to compare two stores for A-17. A week later, B-04 comes up. What should the next agent find so it only has to supply the inputs and expected result?

The [agent harness](#agent-harness) includes rules, tools and permissions. Start with the checks. Extract a shared operation to run the lookup and compare results. Keep the inputs and expected results in each scenario.

```{.text .ascii-diagram role="img" aria-label="Two one-off scripts yield a shared check_lookup operation. At Passage, A-17 should be shipped and B-04 should be missing."}
Script for A-17                 Script for B-04
      |                                |
      +---------------+----------------+
                      v
              check_lookup(...)
          run and verify the result
                      |
            Scenarios for Passage
             /               \
  A-17: Shipped          B-04: Order not found
  exit 0                 exit 1
```

As you add operations to seed orders, switch stores and check the order card, the agent can combine them into new scenarios. Together they form a **framework specific to the application**.

!!! analogy "Everyday analogy"
    A carpenter marks out the first shelf with a ruler. For the next ones, she makes a drilling template and labels which brackets it fits. Another carpenter can reuse the template without redoing the calculations. Each shelf’s height still needs to match its own plan.

## What to keep after solving a task {#agent-harness-reuse}

1. **Review the temporary scripts.** For each one, identify the question the agent was trying to answer, the data it prepared, the command it ran and how it checked the result. Dumping every field helped the agent understand a format once. Comparing two stores will be useful whenever the lookup changes.
2. **Extract shared operations.** In the [four tests](#agent-script-parity), `check_lookup` already runs the program and checks the result. The B-04 case at Passage takes just one call to `self.check_lookup("passage", "B-04", "Order not found", 1)`. The scenario author sets the expectation from known records. Using the function under test, `find_status`, to compute it could put the same error on both sides of the comparison.
3. **Compare the old and new checks** [on working and broken versions](#agent-script-inventory). Keep the useful scenario with the code. In `AGENTS.md`, document where to find scenarios, how to run one and when to run the suite.

**Try it in a fresh session.** You need Python 3 and the directory with working copies of `orders.py` and `test_orders.py` from the previous chapter. Ask the agent to find and reproduce the Passage A-17 check without writing another script. Here, the test names serve as the catalog. Run the commands in order.

```sh
python3 -c "import unittest, test_orders as t; print(unittest.defaultTestLoader.getTestCaseNames(t.OrderLookupTests))"
python3 -m unittest -q test_orders.OrderLookupTests.test_same_number_in_passage
python3 -m unittest -q test_orders
```

The first command lists four names without running the tests. The second runs one test and the third runs all four. In a copy of `orders.py`, remove `order_store == store and ` from the lookup condition. Repeat the last two commands. The single test gets “Ready for pickup” instead of “Shipped.” The suite has two failures because the lookup also finds B-04 in the wrong store. Restore the working version.

!!! result-check "How to verify the result"
    Give a fresh agent different input data. See whether it finds and reuses a suitable scenario without building another runner.

## API harnesses, UI harnesses and other ways to check an application {#agent-harness-interfaces}

!!! principle "Engineering principle"
    The service returned the right data, yet the user sees a stale value. **Check each requirement where its outcome becomes visible.** An API response lets you verify the data returned for one request. To check the screen or notification delivery, follow that request further.

Imagine the store adds a web interface and a background notification job. This is a design exercise. The exercise directory contains only the command-line application.

| Where to check | What the harness does and what to verify for A-17 |
| --- | --- |
| Command line (CLI) | Runs the program with arguments and reads its output. For `passage`, expect “Shipped” and exit code 0. |
| Service (API harness) | Sets up test records and looks up A-17 at Passage as the operator. Check the response for `store=passage` and `status=shipped`. HTTP 200 alone is insufficient. |
| Screen (UI harness) | Finds controls by stable identifiers, types the number and clicks the button. After switching from Depot to Passage, wait for the A-17 card to show “Shipped.” Set a timeout. |
| Background job | Sends an event and uses its ID to find the notification in a test inbox. Verify that the recipient is the Passage customer. |

**Combining API and UI checks.** An agent might start with two temporary scripts. One creates the orders through the API. The other opens the page and repeats the operator’s actions. Extract the setup from the first script and the form actions and card checks from the second. The store switch scenario now fits in five lines of pseudocode.

```text
api.seed_orders(two_stores)
ui.lookup("depot", "A-17")
ui.expect_card("depot", "A-17", "Ready for pickup")
ui.lookup("passage", "A-17")
ui.expect_card("passage", "A-17", "Shipped")
```

Suppose the old status stays on screen after the switch. Save a screenshot, the browser request and the server response for that step, omitting secrets. Find the first mismatch on the path from the form to the card.

```{.text .ascii-diagram role="img" aria-label="After seeding data via the API, check the selection in the UI, the browser request, the server response and the displayed status in turn."}
API harness: seed both A-17 orders
  |
  v
UI harness: switch from Depot to Passage and look up A-17
  |
  v
Browser sends store=passage?  -- no --> check the form
  | yes
  v
API returns status=shipped?   -- no --> check data and API
  | yes
  v
Card shows Shipped?           -- no --> check the UI update
```

If the browser sent `depot`, the server may have answered the wrong request correctly. A direct API call in place of the click would miss both that bug and a failure to refresh the card.

In this example, keep requests in `checks/api.py`, form actions in `checks/ui.py` and the scenario in `checks/cases/switch_store.py`. If a search box replaces the store list, update the selection step in `ui.lookup`.

**Extending the harness.** First look for an existing scenario. If it’s missing, try combining the available operations. For B-04, just change the inputs and expectations. To check an order export, the agent may have to write a script to download the file. When the returns export needs the same step, extract a shared download action. Each scenario keeps its own checks on file contents.

**As the suite grows**, give each scenario a catalog entry with its name, purpose, role, data and dependencies. The agent can browse it without signing in. A shared runner checks prerequisites, isolates each run’s data and records step results. If the test operator account is missing, mark the scenario as blocked. The lookup is still unverified. After each run, even a failed one, use the recorded IDs to clean up only the records that run created.

!!! result-check "How to verify the result"
    After switching stores, match the store and order number in the request to the operator’s selection. For A-17 at `passage`, a status of `shipped` in the API response should appear as “Shipped” on screen. For a notification, find the message by event ID and check the recipient.

## How to tell whether a harness saves tokens {#agent-harness-cost}

!!! principle "Engineering principle"
    A reusable command can save tokens on each run. **Count harness setup and maintenance alongside the cost of all runs.** Reuse pays off once the savings cover these costs at the same level of verification.

Calling an existing command can save the tokens the agent would spend writing a script. A concise result with a link to the details can also reduce model input. For instance, a failed store switch could produce this summary.

```text
FAIL switch_store   passage / A-17
API=shipped
UI="Ready for pickup"
expected="Shipped"
logs/42/passage/
```

When debugging, open the evidence for Passage and rerun just the store switch on fresh data. Run the full required suite before acceptance. A short summary saves little if the agent still loads every log into context.

Compare [the same tasks in fresh sessions](#agent-workflow-eval). Sum input and output tokens across all calls until each task is accepted or work stops. Include retries and tool results sent to the model.

Suppose building the shared operations took 2,400 tokens. Each task took 1,400 tokens with a one-off script and takes 600 with the reusable scenario. The totals break even after three tasks. For four tasks, one-off scripts use 4 × 1,400 = 5,600 tokens. The reusable scenario takes 2,400 + 4 × 600 = 4,800 including setup, a saving of 800 tokens. These are illustrative figures. For your project, include maintenance in the [total](#agent-context-cost), such as updating the actions when a form changes.

!!! result-check "How to verify the result"
    Use the same tasks for both approaches. Compare acceptance rates and total tokens across all attempts, including failed ones. Count harness setup and maintenance once. Verify that the checks still catch known defects.

Now [check whether four tests are enough for acceptance](#agent-acceptance).
