# Recovering the outcome of an operation after a connection failure {#agent-recovery}

!!! principle "Engineering principle"
    An agent may lose the response to a creation request after the service has already saved the object. **Before sending the request, record its operation key and parameters. After a failure, look up the outcome using the original key if the service supports it.** Repeating the request with a new key can create a duplicate.

Imagine the nightly build fails. An engineer asks an agent to open a support ticket. The client sends the request and times out. The [agent’s work log](#agent-work-journal) describes the failure and records that the request went out, but there’s no ticket number. The service may already have created a ticket, may still be processing the request or may never have received it.

**What to keep between runs.** Use the Markdown work log to describe the operation and how to verify it. The application also needs an operation log that survives a restart. Record the task ID, operation key, agreed parameters (project, build number and failure description) and the most recent confirmation from the service. If the agent’s working directory disappears when the session ends, store the operation log elsewhere.

**What to ask the next agent to investigate.** Find out how the service identifies retries, where to look up the result and how long it retains the mapping from a key to a ticket. An [idempotency key](#tool-idempotency) helps only if the service treats repeated requests with that key as a single operation.

**Deciding what to do after a timeout.** Look up the outcome using the operation key. Follow the first applicable row in the table. Whenever new information arrives, start at the top again.

| What you know after the failure | Next action |
| --- | --- |
| The service confirms that it created the ticket and the parameters match | Save the assigned ticket number in the application log. Recovery is complete. |
| The parameters differ, the guarantee has expired, retries are prohibited or you cannot establish that a retry is safe | Stop automatic retries. If possible, read the service history without modifying it. Tell the engineer what you could verify. |
| The service is still processing the request or the status check is temporarily unavailable | Leave the outcome unresolved. Repeat only the status check, within the time and attempt limits. Escalate to an engineer when you reach either limit. |
| Reconciliation is complete, no ticket was found, the contract permits a retry in this state, the guarantee still applies and attempts remain | Resend the original request with the same key and data. Verify the result. |
| No condition above applies, or you’ve reached the limit on unconfirmed submissions | Record what you know about the request. If the outcome is unknown, say so. Stop sending requests until an engineer decides how to proceed. |

Suppose the status service is unavailable and the key has already expired. Even after connectivity returns, resending the request with that key could create a second ticket. You can inspect the history without writing to it. If the service has already confirmed the ticket number and parameters, there is no reason to wait for the key to expire.

Searching by ticket title can turn up similar failures from previous builds. An empty result doesn’t prove the ticket is missing, especially if search indexing lags behind. Report exactly what you could confirm.

In this example, the service created ticket `T17`. The `X` marks the lost response.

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

In this exercise, a script files a ticket about a failed build. The connection drops before the response reaches the client. On the next run you’ll recover the existing ticket number without sending another creation request.

**For practice.** In an empty directory, run `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`. A version number confirms that the module is available. Use a separate directory for each scenario so that the script cannot pick up a `session.db` log from a previous attempt.

For this optional exercise, familiarity with SQLite tables and transactions will help. Save `recover_ticket.py` in an empty directory. One SQLite database represents the application log and the other stands in for the issue tracker.

**How do the three identifiers fit together?** Suppose the application restarts after sending a request to file a ticket about a failed nightly build.

1. The application knows the request ID, `request-7`. It uses that ID to retrieve the operation key `op-42` from `session.db`. The application saved this key before sending the request.
2. With this key, the application requests a result from the service. In our example, the service searches for `op-42` in its database, which is named `service.db`.
3. If the ticket exists, the service returns the assigned number `T17`. The application records it alongside the request in `session.db`.

The script uses three fixed identifiers to demonstrate how to recover from a lost response. It omits the build parameters. In production, give each new task a distinct key. `INSERT OR IGNORE` prevents a second insert for a unique key but doesn’t compare the parameters. Store the parameters alongside the key on the server and reject requests that reuse the key with different parameters.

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
    Suppose you lose the connection while signing up for a class and no confirmation email arrives. Before taking a second place in the class, you ask the organizer to look up your first registration by its number.

!!! result-check "How to verify the result"
    In step 1 the service created a ticket, but its response was lost. In step 2, repeating `resume` should confirm the same number. The `tickets` table in `service.db` should contain one row, `[('op-42', 'T17')]`. In step 4 the script exited before creating a ticket in the service database. The table stays empty (`[]`), so the client cannot confirm ticket creation.
