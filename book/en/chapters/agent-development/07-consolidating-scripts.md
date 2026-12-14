# Turning a manual check into a test {#agent-script-workshop}

!!! principle "Engineering principle"
    Every edit makes you retype commands and compare outputs again. **Move the repeated steps into a shared function. Specify the input and expected result for each case.** You can then add a scenario without copying the entire check.

**Before you start.** In your terminal, switch to the directory containing the working `orders.py`. Python 3 includes `unittest`. You only need `sh` for the [comparison with legacy scripts](#agent-script-inventory).

Turn the manual A-17 lookup in two stores into a set of tests you can run from the project root with one command.

## Four cases in one file {#agent-script-parity}

Save the `test_orders.py` below next to the working [orders.py](#agent-order-example) and run `python3 -m unittest -v test_orders` in that directory. Each test runs the operator’s actual command. All four use `check_lookup` to check the result, supplying their own store, number, and expectations. An exit code of 1 from `orders.py` is expected for a missing order. If the program returns that code and prints “Order not found,” the test passes.

```python
from pathlib import Path
import subprocess
import sys
import unittest

APP = Path(__file__).with_name("orders.py")


class OrderLookupTests(unittest.TestCase):
    def check_lookup(self, store, number, expected_status, expected_code):
        result = subprocess.run(
            [sys.executable, str(APP), "--store", store, "--number", number],
            capture_output=True, text=True,
        )
        self.assertEqual(result.returncode, expected_code, result.stderr)
        self.assertEqual(result.stdout.rstrip("\n"), expected_status)

    def test_depot(self):
        self.check_lookup("depot", " a-17 ", "Ready for pickup", 0)

    def test_same_number_in_passage(self):
        self.check_lookup("passage", "A-17", "Shipped", 0)

    def test_spaces_in_source(self):
        self.check_lookup("depot", "b-04", "Being packed", 0)

    def test_missing_in_selected_store(self):
        self.check_lookup("passage", "B-04", "Order not found", 1)
```

!!! analogy "Everyday analogy"
    After a hotel lock is replaced, the guest’s card opens the door. Even a lock that lets everyone in passes that test. Try the card for the room next door as well. The door should stay locked. Looking up an order in a store that has no such order serves the same purpose.

If the search uses only the number, Passage gets the wrong status for A-17 and finds B-04 in the other store. In the next chapter, [add these checks to the project harness](#agent-harness-growth).

!!! result-check "How to verify the result"
    Start with the four tests above. In a copy of `orders.py`, remove `order_store == store and` from the condition. Keep the tests unchanged. Both `passage` tests should fail and both `depot` tests should pass. Restore the condition and confirm that all four pass.

## If the project already has one-off scripts {#agent-script-inventory}

!!! principle "Engineering principle"
    Moving scripts into a shared suite can silently drop checks. **Match each old scenario to a new test and list exactly what each compares.** Even a small change in output handling can hide a regression.

This example uses a POSIX `sh` shell. Suppose support wrote separate checks for Depot and Passage over the past month. Compare them with the first two tests above.

Here are the two scripts from the working directory. Save them next to `orders.py`. The first, `check-depot.sh`, checks a number entered in lowercase with spaces around it.

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "Ready for pickup" ]
```

The second, `check-passage.sh`, checks the other store.

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "Shipped" ]
```

Run `sh check-depot.sh` and immediately check `echo $?`. Repeat for `check-passage.sh`. On the working version, both checks are silent and exit with code 0. If the lookup compares only the order number, the Depot check still passes and the Passage check returns 1.

The two scripts run the same command with different data. In `test_orders.py`, `check_lookup` runs the command. Two tests preserve the original expectations. Two more cover whitespace in stored data and a miss at the selected store.

**Checking for extra spaces.** The `$(...)` substitution in `sh` removes trailing newlines and preserves spaces. For this output, Python’s `rstrip("\n")` does the same. In a copy of `orders.py`, replace `print(status)` with `print("  " + status + "  ")`. The Depot script exits with 1 and three status checks fail in the combined suite. Using `strip()` would hide the defect. Return to the working version for the next steps.

!!! result-check "How to verify the result"
    For each shared scenario, compare the old and new checks on a working version and one with a known defect. Explain differences and restore lost coverage before switching CI to the shared command. Keep separate integration checks against the real service.
