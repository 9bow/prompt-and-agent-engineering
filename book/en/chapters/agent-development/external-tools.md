# When an agent calls an external service {#agent-external-tools}

!!! principle "Engineering principle"
    The request “find out why the build didn’t succeed” may lead to reading the log files, re-running the CI process, or changing the project settings. **Determine what actions are required of the agent, who is responsible for performing each action, and who will verify the rights for a specific resource.** A properly structured request to obtain access isn’t enough.

Let’s consider a problem from a GitHub project. The developer requests that the agent determine why the build for the merge request failed. The agent needs a list of the files that were modified, the results of the CI process, and a snippet of the log with errors. For this task, three operations can be performed: writing comments on behalf of the developer, running the build again, or publishing the package. These operations require separate solutions.

| Task | Which tool to offer the agent | What to restrict and verify |
| --- | --- | --- |
| Find a CI failure | Get the result of the task and the lines from the log, based on the execution identifier. | Check whether the execution belongs to the allowed repository. Indicate which part of the log has been received. |
| Check whether the import finished | Read the status of the task through the API, or via the prepared database representation. | Limit the sample to the relevant project and fields. For a response to be sufficient, it is enough to have a certain number of processed rows and to know the reason for the stoppage. |
| Correlate a release with a rise in errors | Request the monitoring system to report the error rates for the application, its version, and the time interval. | Compare the same intervals and the volume of requests. Distinguish between the absence of data and zero errors. |

Consider the cost of obtaining an answer. To read all five builds in pages of two, an agent needs three calls if the service marks the last page. If the build number is known, a direct lookup may take just one call. First [check whose permissions apply](#agent-tool-identity), then [compare two ways of searching](#agent-tool-evals).

## How an external service identifies the caller {#agent-tool-identity}

Let’s assume that the developer has the right to read the results of the CI process for the project `editor`. The other project, `renderer`, is not accessible to him. When the agent requests the `get_run(project="editor", run=42)` function, the project name and the run number are provided, allowing the developer to find the relevant information. In this example, the gateway receives information about the developer from a confirmed application session.

```text
Developer signs in to the app --> verified account
                                          |
Agent proposes a project and run ID ------+
                                          v
                              Gateway checks read access
                                  |                |
                               allowed           denied
                                  v                v
                           Call the CI API    No data returned
```

!!! analogy "Everyday analogy"
    The employee knows the number of the room where the archive is located. The access control system helps to determine who has entered the building. Based on the access list, it can be determined whether this employee is allowed to enter the archive.

**When contacting the service on behalf of a user, it is necessary to establish the identity of the caller and to check whether the requested action is allowed in this project.** For example, it is possible to inquire about the status of a task, but it is not possible to repeat the execution of the same task. If the call is performed by a background task, then there may be a separate service account for that task. It is important to determine which projects the user has access to, and which application restricts the actions of the task in the interests of that specific user.

**When working through an intermediary (for example, an API gateway before the CI service), the gateway can verify the developer’s permissions based on the information from their session.** The gateway then uses the service token to communicate with the CI service. If the token covers multiple projects, the gateway must ensure that the requested operation actually relates to the allowed project. Otherwise, the service will see as if the authorized account has been called, even though the developer themselves doesn’t have access to the result.

The token is stored outside of the process in which the agent’s scripts are executed. The service checks whether the token is intended for it, and what operations it allows. For example, when using OAuth with MCP, the token for the MCP server provides access to that specific server. If the server needs to call the API of the CI system, it requires permissions for that API. In the log, it’s possible to store the identifier of the request, the initiator, the project, the action, and the decision regarding access, without having to include the token itself. [Authorization in MCP](https://modelcontextprotocol.io/specification/latest/basic/authorization)

!!! result-check "How to verify the result"
    In the test environment, under one account, try to execute the command. Request the necessary data from the inaccessible project. Then, try executing the command again with only read-only access. In the first case, compare the result with the data from CI. In the other two cases, check for any failures, ensure that there are no closed data entries in the message, and verify that the number of executions remains unchanged.

## Exercise. Compare two order lookup tools for an agent {#agent-tool-evals}

!!! principle "Engineering principle"
    The status of an order can be determined in two ways: either by viewing the list of orders in the store, or by requesting one order by its number. This may require calling the tool a certain number of times. **Compare them on the same tasks and with the same permissions.** This way, it’s possible to see how many times each tool is called, and how much redundant data is obtained before a correct response is given.

**For practice purposes.** You need Python 3 and [orders.py](#agent-order-example), which contains three example orders. In the output, each pair contains both the result and the number of calls made. All pages of the list are generated locally.

In this local exercise, we will compare the ways in which orders can be retrieved from the code. We assume that access to the test data is already granted. There are no checks on user accounts in the script. The operator needs to have access to just one order. We can provide an agent called `list_orders`, which returns one record from the selected store and a pointer to the next page. We can also provide a function called `find_order`, which accepts the order number as well. Both tools only perform reading operations within the already granted access to the store. How can we determine which tool is better suited for retrieving a single order?

Keep the file `compare_tools.py` next to the correct `orders.py` file. This is a local simulation of the responses of the tools. The page size is set to one unit, so that the transition between pages is visible even on three learning records. The script shows what data an agent would receive if it sequentially processed the list until a match or the last page was reached.

```python
from orders import ORDERS, find_status, number_key


def list_orders(store, offset, page_size=1):
    if page_size < 1:
        raise ValueError("page_size must be positive")
    rows = [(number, status) for shop, number, status in ORDERS if shop == store]
    end = offset + page_size
    page = rows[offset:end]
    next_page = end if end < len(rows) else None
    return page, next_page


def find_order(store, number):
    return find_status(ORDERS, store, number)


def scan(store, number):
    offset = 0
    calls = 0
    while offset is not None:
        page, offset = list_orders(store, offset)
        calls += 1
        for raw_number, status in page:
            if number_key(raw_number) == number_key(number):
                return status, calls
    return None, calls


for shop, number in [("depot", "b-04"), ("passage", "B-04"), ("passage", " a-17 ")]:
    status, calls = scan(shop, number)
    direct = find_order(shop, number)
    print(shop, repr(number), (status, calls), (direct, 1))
```

Run `python3 compare_tools.py`. In the first line of output, the result is presented in the form of a list, along with the number of calls made. In the second line, the same values are presented for the brute-force search.

| Request | Reference answer | Calls to `list_orders` | Calls to `find_order` |
| --- | --- | ---: | ---: |
| `depot / b-04` | Being packed | 2 | 1 |
| `passage / B-04` | Order not found (`None`) | 1 | 1 |
| `passage / ' a-17 '` | Shipped | 1 | 1 |

**What was measured?** Both viewing the list of orders and searching by number provided accurate answers to all three questions. In the first scenario, the list initially shows A-17, although the operator actually needs B-04. When searching for a missing number, it’s important to wait until the last page is displayed.

**What will change when the page size is increased?** In the copy of the example, set `page_size=2` in the `list_orders` definition. The trimming boundary and the starting point of the next page are calculated from the same `end` value. Now, for `depot / b-04`, both tools only need to make one call each time. Did the agent obtain the same amount of data?

In the `scan` function, immediately after `page, offset = list_orders(store, offset)`, insert `print(page)` with the same indentation. Repeat the `python3 compare_tools.py` command and check the first page. There are both A-17 and B-04 on that page. The point call returned only the status of B-04. Remove the temporary print statements. Try increasing the number of orders and the size of the page separately. The number of calls and the amount of unnecessary data can vary in different directions.

**What should be checked with the agent already?** The script `compare_tools.py` calculates the number of calls to search functions, without involving the model. To determine which tool the agent is better at handling, you need to conduct separate tests.

1. For all executions, use the same model, identical instructions, operator permissions, time limits, and tokens. Write down the correct answers for each query in advance. In one group of executions, only the tool for viewing the list `list_orders` should be used; in another group, only the tool for searching by number `find_order` should be used.
2. Provide the agent with the same tasks in both groups. Include the request B-04 in the passage (since there is no such order). Also include the request A-17, without specifying the store. If the operator has access to both stores and neither store is selected, the agent should ask for clarification regarding which store is being referred to.
3. Please write down the percentage of correct sources, the number of calls and repetitions, the actual number of input and output tokens from the model’s statistics, and the time taken to receive a response in the `md_protocols/20261211T130000Z-order-tools-eval.md` file.

If you have changed the description of the search tool, please check how the agent uses it in new queries. Count both methods if the agent provides a correct answer and adheres to the operator’s access restrictions. [Examples of scoring tools](https://www.anthropic.com/research/writing-tools-for-agents)

!!! result-check "How to verify the result"
    Compare the search by list and the search by number for orders that exist in the selected store, as well as those that do not exist there. For each tool, calculate the percentage of correct answers, the number of calls made, and the amount of data transmitted to the agent. Additionally, measure the number of tokens used until an accepted answer is obtained.
