# Recovering the outcome of an operation after a connection failure {#agent-recovery}

!!! principle "Engineering principle"
    If the agent does not receive a response to the request to create an object, it is possible that the service has already saved this object. **Before sending the request, record the operation key and the parameters of the request. After a failure occurs, check the result using the original key, if the service allows this.** Repeating with a new key can create a second object.

Imagine that the night build didn’t succeed in your project. The engineer asked the agent to create a ticket in the project support system. The client submitted a request, but it was closed due to a timeout. The [agent’s work log](#agent-work-journal) describes the build failure, and there’s a record of the request being sent, but no ticket numbers are available. For the engineer, the outcome is still unknown. The service might have created a ticket, continued processing the request, or simply not received any requests at all.

**What to store between runs.** In the Markdown protocol, it’s useful to specify the purpose of the operation and the method of verification. The application needs access to a log of the operations that occur after a restart. Save in this log the identifier of the request, the key of the operation, the agreed-upon parameters (project, build number, description of the failure), and the last confirmation from the service. If the working directory of the agent disappears after the session ends, the log of the operations should be stored separately.

**What should be assigned to the new agent?** First, it’s necessary to determine how the service recognizes duplicates, where to find the results, and how much time it takes for the key and its corresponding address to be matched. [The “key idempotency”](#tool-idempotency) helps only if the service actually processes duplicate requests as a single operation.

**How to make a decision after the timeout period has passed.** Check the source code against the key operation parameters. In the table, select the first suitable row. Once you have new information, start checking from the first row again.

| What you know after the failure | Next action |
| --- | --- |
| The service confirms that it created the ticket and the parameters match | Save the assigned ticket number in the application log. Recovery is complete. |
| The parameters differ, the guarantee has expired, retries are prohibited or you cannot establish that a retry is safe | Stop automatic retries. If possible, read the service history without modifying it. Tell the engineer what you could verify. |
| The service is still processing the request or the status check is temporarily unavailable | Leave the outcome unresolved. Repeat only the status check, within the time and attempt limits. Escalate to an engineer when you reach either limit. |
| Reconciliation is complete, no ticket was found, the contract permits a retry in this state, the guarantee still applies and attempts remain | Resend the original request with the same key and data. Verify the result. |
| None of the conditions were met. The limit for submissions without confirmation has been reached. | Write down what is known about the request. If the source is unknown, make sure to indicate that as well. Stop sending requests until the engineer has made a decision. |

Suppose the status service is unavailable and the key has already expired. Even after connectivity returns, resending the request with that key could create a second ticket. You can inspect the history without writing to it. If the service has already confirmed the ticket number and parameters, there is no reason to wait for the key to expire.

Searching by the name of the request can help find similar errors from previous builds. Even if no results are found, it doesn’t guarantee that the new request isn’t present, especially if the search index is updated with a delay. Please indicate in the report what exactly was confirmed.

In the following example, the service created an issue with the ID `T17`. The `X` symbol indicates that the response was lost.

```{.text .ascii-diagram role="img" aria-label="The client saves op-42 before sending the request. The service creates T17 but the response is lost. After a restart the client queries the result with the same key and saves the confirmation."}
Client                 Service
  |                       |
  | save op-42            |
  |--- create (op-42) --->|
  |                       | T17
  |          X <-- reply -|
  |                       |
  | restart               |
  |--- lookup (op-42) --->|
  |<--------- T17 --------|
  | save T17              |
```

## Finding a ticket after a restart without creating a duplicate {#agent-recovery-exercise}

In this example, the script sends a support ticket to the support service regarding a build failure. The connection is terminated until a response is received. On the second attempt, we will see how to determine the number of an already created ticket and avoid sending it again.

**For practice.** In an empty directory, run `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`. A version number confirms that the module is available. Use a separate directory for each scenario so that the script cannot pick up a `session.db` log from a previous attempt.

For this optional exercise, familiarity with SQLite tables and transactions will help. Save `recover_ticket.py` in an empty directory. One SQLite database represents the application log and the other stands in for the issue tracker.

**How do the three identifiers fit together?** Suppose the application restarts after sending a request to file a ticket about a failed nightly build.

1. The application knows the request ID, `request-7`. It uses that ID to retrieve the operation key `op-42` from `session.db`. The application saved this key before sending the request.
2. With this key, the application requests a result from the service. In our example, the service searches for `op-42` in its database, which is named `service.db`.
3. If the ticket exists, the service returns the assigned number `T17`. The application records it alongside the request in `session.db`.

In the script, all three identifiers are defined in advance. The script shows the loss of response and comparison, but it does not store the parameters of the build. In the working system, each new task gets its own key. The `INSERT OR IGNORE` command prevents reinsertion based on the unique key, but it does not check for consistency between the parameters. On the server side, store these parameters along with the key, and reject any duplicates with other parameters.

```python
import argparse
import sqlite3

parser = argparse.ArgumentParser()
parser.add_argument("step", choices=["send", "resume"])
step = parser.parse_args().step

request_id = "request-7"
session = sqlite3.connect("session.db")
with session:
    session.execute(
        "CREATE TABLE IF NOT EXISTS operations "
        "(request TEXT PRIMARY KEY, operation TEXT UNIQUE, ticket TEXT)"
    )
    if step == "send":
        session.execute(
            "INSERT OR IGNORE INTO operations (request, operation) VALUES (?, ?)",
            (request_id, "op-42"),
        )

row = session.execute("SELECT operation FROM operations WHERE request = ?", (request_id,)).fetchone()
if row is None:
    raise SystemExit("No such operation in the log.")
operation = row[0]

service = sqlite3.connect("service.db")
with service:
    service.execute("CREATE TABLE IF NOT EXISTS tickets (operation TEXT PRIMARY KEY, ticket TEXT)")
    if step == "send":
        service.execute("INSERT OR IGNORE INTO tickets VALUES (?, ?)", (operation, "T17"))

if step == "send":
    print("Service response lost. Operation", operation, "awaits reconciliation.")
    raise SystemExit(75)

receipt = service.execute("SELECT ticket FROM tickets WHERE operation = ?", (operation,)).fetchone()
if receipt is None:
    raise SystemExit("Creation has not yet been confirmed.")
with session:
    session.execute("UPDATE operations SET ticket = ? WHERE request = ?", (receipt[0], request_id))
print("Service confirmed ticket", receipt[0])
```

1. Run `python3 recover_ticket.py send`. The script records the operation key `op-42` in the application log `session.db` and creates ticket `T17` in the service database `service.db`. It then exits with code 75 to simulate a lost response. The ticket number in the application log is still blank.
2. Run `python3 recover_ticket.py resume` in the same directory. The new process reads the key, asks the service for the result and prints “Service confirmed ticket T17”. Run `resume` again. You get the same number and the service still has exactly one ticket.
3. The script uses the filenames `session.db` and `service.db` without absolute paths. The process resolves both against its working directory. Change to a new empty directory and run the same script by absolute path with `resume`. The program creates an empty log here and prints “No such operation in the log”. The log from step 2 remains in the previous directory. If the operation key is present but the service cannot confirm the outcome, record that ticket creation remains unconfirmed.
4. Copy the script to another empty directory. Insert `raise SystemExit(75)` immediately before `service = sqlite3.connect("service.db")` with no indentation. Run `send`, remove the line you inserted and run `resume`. Expect “Creation has not yet been confirmed” and exit code 1. The log contains the operation key but the service has no ticket. The key alone cannot establish success.

After running `resume`, inspect the tickets table in both directories. Run the command first in the directory from step 2 and then in the one from step 4.

```sh
python3 -c "import sqlite3; print(list(sqlite3.connect('service.db').execute('SELECT operation, ticket FROM tickets')))"
```

After successful reconciliation, record in the recovery log in `md_protocols/` that the service confirmed ticket `T17` for operation `op-42`. If an engineer later asks whether the build now passes, retrieve the current result from CI with the necessary permissions. The ticket number confirms only that the ticket was created. The build status may have changed since then.

!!! analogy "Everyday analogy"
    Imagine that the connection is lost during the registration process, and no confirmation email has been sent. Before filling in another spot, you ask the administrator to check the first application with that number.

!!! result-check "How to verify the result"
    In step 1 the service created a ticket, but its response was lost. In step 2, repeating `resume` should confirm the same number. The `tickets` table in `service.db` should contain one row, `[('op-42', 'T17')]`. In step 4 the script exited before creating a ticket in the service database. The table stays empty (`[]`), so the client cannot confirm ticket creation.
