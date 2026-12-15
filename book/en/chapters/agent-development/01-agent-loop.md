# Part 4. Agentic software development {#agent-development}

!!! principle "Engineering principle"
    Suppose an agent describes how it plans to fix a bug. How can you tell what it has done so far? **Ask the agent to show the command it ran and the result** (for example, an order status query and the program’s response). Use the output to check whether the agent reproduced the user’s problem.

**How to read this part.** You can read the chapters on choosing an approach, preparing a repository, reviewing changes and handing off work independently. Each addresses a practical engineering problem. Example instructions for hypothetical projects illustrate the workflow. The hands-on exercises include files and expected results so you can run them on your computer.

**Workspace for the order lookup exercise.** Create an empty directory. You need an editor, a terminal and Python 3 with the standard library. Check `python3 --version`. You should be able to read Python functions and run a command from the directory containing a file. Save [orders.py](#agent-order-example) first, then add [the tests](#agent-script-parity). Keep both files for the acceptance and review exercises. You can also check the lookup manually.

Suppose you maintain order lookup for two stores in the same chain, Depot and Passage. An operator at Passage reports “I’m looking up A-17. The screen says ‘Ready for pickup’, but the customer has already received a shipping notification.” Support checks the records. The order at Passage has indeed shipped. Depot has **a different order with the same number**, and that one is ready for pickup. You have a complaint and two known results. Where should you start?

If you already delegate development tasks, [choose which skills to keep sharp](#agent-core-skills) and [test your understanding of changes to the project](#agent-engineering-control). To learn a new technology, [try using the agent as a mentor](#agent-learning).

For your own project, start with [the agent’s working environment](#agent-harness) and [the project directory structure](#agent-project-records). After the first changes, decide [whether to start the next increment](#agent-entropy-routine). Use the [checklist](#agent-practice-checklist) to assess your current practices.

## How an agent works in a repository {#agent-loop}

To have an agent fix the lookup, open the directory containing the exercise file `orders.py` in [Claude Code](https://code.claude.com/docs/en/overview), [OpenCode](https://opencode.ai/docs/) or another agent client. We’ll call the conversation and the actions the agent takes during it an **agent session**. Allow local access to this directory and permission to run Python. The three fictional orders require no network connection, store credentials or access to a production database. The listings were tested with Python 3.12.

You define the goal and decide what result you want to achieve. The model suggests a step, such as finding a search function. The agent client checks the permissions, runs the allowed command, and returns its output to the model. Based on this output, the model can choose the next check, ask you a question, or show you the result. [How the model calls the tool](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="The model proposes the next step. The client executes a permitted command and returns its output to the model. The model uses that evidence to decide what to do next."}
Goal and acceptance criteria
  |
  v
Model chooses the next step <----------------+
  |                                          |
  +--> Question for you or a results report  |
  |                                          |
  v                                          |
Client checks permissions                    |
  |                                          |
  +--> Permitted command --> output ---------+
```

!!! result-check "How to verify the result"
    Take the first command, `python3 --version`. From its output and the code it produces, you can determine whether Python is running and which version is available. To get information about the search process, you need to run the command with a specific order number.

## Testing order lookup across two stores {#agent-first-observation}

!!! principle "Engineering principle"
    An algorithm with errors may still produce correct answers randomly. **Choose two requests where one of the significant parameters differs (for example, a store with the same order number, but different responses).** This way, it can be seen whether the program takes into account this feature.

### The orders.py lookup program and its test data {#agent-order-example}

<span id="agent-index-example"></span>

Start with the **correct version of the order search program**. Order A-17 is present in two stores, and each order has its own status. Then, you need to change one line in the copy of `orders.py`, which will cause the search to return the status of an order from another store. `depot` and `passage` are the codes for the two stores that are accessible to the operator. Pay attention to the third order as well. The cashier has saved its number, with spaces at the ends.

| Store | Order number as stored | Status |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | Ready for pickup |
| `passage` (Passage) | `A-17` | Shipped |
| `depot` (Depot) | `" B-04 "` | Being packed |

Save the working example as `orders.py`. The `main` function passes the order list, store code and order number to `find_status`. The lookup returns the status of the first record matching both the store and the normalized order number. The `number_key` function applies the same two operations to the input and the stored number. It strips leading and trailing whitespace and folds case for comparison. On success, the command prints the status and exits with code 0. If the order is missing from the selected store, it prints “Order not found” and exits with code 1.

```python
import argparse

ORDERS = [
    ("depot", "A-17", "Ready for pickup"),
    ("passage", "A-17", "Shipped"),
    ("depot", " B-04 ", "Being packed"),
]


def number_key(text):
    return text.strip().casefold()


def find_status(orders, store, number):
    key = number_key(number)
    for order_store, order_number, status in orders:
        if order_store == store and number_key(order_number) == key:
            return status
    return None


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--store", required=True)
    parser.add_argument("--number", required=True)
    args = parser.parse_args()
    status = find_status(ORDERS, args.store, args.number)
    if status is None:
        print("Order not found")
        return 1
    print(status)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

!!! result-check "How to verify the result"
    Based on the order table, predict what status A-17 should have for each store’s operator. In the working version of `orders.py`, run `python3 orders.py --store depot --number A-17`. Then, replace `depot` with `passage` and run it again. Compare each result with the data for order A-17 from the corresponding store.

### Reproducing the lookup bug and verifying the fix {#agent-first-run}

!!! principle "Engineering principle"
    If the error doesn’t occur again, it’s difficult to determine whether the changes have actually helped. **Before making any changes to the code, keep at least one example of the error (the command, test data, expected and actual responses).** The same example will show what has changed after the correction.

Save the correct `orders.py` file in the adjacent folder for later verification. In the training folder, open the `orders.py` file and remove only the condition `order_store == store and` from the search criteria. The remaining line should be `if number_key(order_number) == key:`.

In the training folder, execute `python3 orders.py --store depot --number A-17` and `python3 orders.py --store passage --number A-17`. Due to the missing verification of the store, both requests will return “Ready for pickup”. However, in Passage, the order has already been sent. Open this folder in the agent client and assign the task to the agent.

> The order A-17 has been sent to the store. However, the search result shows “Ready for pickup”. Please reproduce the complaint and correct the search result. Save the commands and actual responses for both stores before and after editing in the Markdown protocol `md_protocols/20261210T101500Z-order-status-claude.md`. The original order records should be preserved.

Here are two commands for checking the text before and after editing. These commands can be executed independently.

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

Before the correction, both requests target the first entry with the number A-17. Both commands print “Ready for pickup” and end with the code 0. Compare the corrected version with the original sample. The store name and number must match in the same entry. Repeat both commands. In Bash, execute `echo $?` immediately after each command, so you can see its exit code.

!!! result-check "How to verify the result"
    Compare the search results for A-17 in both stores before and after correcting `orders.py`. After the correction, `depot` should still return “Ready for pickup”, and `passage` should return “Shipped”. Both commands should end with a code of 0.

## What to do when an agent keeps making changes but the bug remains {#agent-debug-hypotheses}

!!! principle "Engineering principle"
    Let’s say that the agent changed one of the modules several times, and the bug remained. **Stop making changes and investigate which data is transmitted between the modules when processing a single request. For example, determine which code from the store was passed to the form, and which code was received by the search function.** The first discrepancy with the expected data will help us determine which hypothesis to test next.

Imagine that the service already has a web form available. In the command line for A-17 in Passage, you get “Shipped”, but on the operator’s screen, it still shows “Ready for pickup”. The agent suggests rewriting `find_status` again. Perhaps the form is sending code from another store. Or maybe it’s receiving the correct response, but it’s displaying the old one. Another correction of the search won’t help to distinguish between these two situations.

!!! analogy "Everyday analogy"
    Imagine that you ordered tea, but instead, they served coffee to you. The receipt says “tea”, and the waiter placed a cup of tea on the counter. Now it’s clear where the mistake lies. Which cup did the waiter take away from the counter and bring to which table?

> Pause the edits. Select Passage in the test form and enter A-17. For that same request, record three things in the agent’s Markdown log in `md_protocols/`. Capture the store code the form sent, the status in the API response and the text on screen.

Let’s say that the request contains the parameter `passage`, and the response is “Shipped”. If the form shows “Ready for pickup”, ask the agent to check how the received response is processed. On the other hand, if the request already contains the parameter `depot`, first check how the selection of the store is incorporated into the request. When the agent has access only to the console, you can simulate the process of sending requests and receiving responses in a test browser. The reason for this remains unknown until it’s resolved. After fixing the issue, repeat the same process with the operator’s eyes.

!!! result-check "How to verify the result"
    For one order of type A-17, find out where the incorrect status first appeared. If only the result on the screen is known, then also check the server’s response. This will help distinguish between a search error and an display error.

In this practice exercise, the desired answer is already known. In the next chapter, we will discuss other situations where it’s necessary to first determine the cause of the failure or to coordinate the behavior of the program. [How to choose the appropriate approach for solving the problem](#agent-methods)
