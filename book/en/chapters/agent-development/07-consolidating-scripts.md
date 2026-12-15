# Automating checks for a command-line program {#agent-script-workshop}

!!! principle "Engineering principle"
    In the order lookup exercise, every change means running `orders.py` for two stores and comparing the displayed statuses with the order records. **Move the repeated steps into a shared function. For each case, specify the store, order number, expected message and exit code separately.** You can then add a case without copying the entire test.

**For practice purposes.** In the terminal, navigate to the directory containing the corrected `orders.py` file. The `unittest` module is included in Python 3. The `sh` shell is only needed for [comparing with older scripts](#agent-script-inventory).

We’ll turn the manual verification process for the A-17 into a set of tests that can be carried out in two separate stores. The entire group can be managed by one team, starting from the project’s root.

## Four order lookup tests in one file {#agent-script-parity}

Save the example below as `test_orders.py` next to the working copy of [orders.py](#agent-order-example). Run `python3 -m unittest -v test_orders` from that directory. Each test runs the same command an operator would use. All four call `check_lookup` with a store code, order number, expected message and expected exit code. For example, when the order is missing, we expect `orders.py` to exit with code 1. If it does so and prints “Order not found”, the test passes.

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
    Let’s say that the lock in the hotel has been replaced. The key opens the door. This test will still work even with a lock that allows everyone to enter. Add also a key from the neighboring room. The door should remain closed. The same role is played by finding an order in the store that doesn’t exist there.

If the lookup compares order numbers alone, two tests for Passage will expose the same bug in different ways. Look at the order of the two assertions in `check_lookup`.

- For A-17 at Passage, both versions find an order, whether or not they check the store. Exit code 0 satisfies the first assertion. The second catches the error because the program prints “Ready for pickup” instead of “Shipped”.
- For B-04, the expected result is “Order not found” and code 1. If the search returns a foreign order from Depot with code 0, then the test will stop after just one comparison. It won’t get far before there’s a comparison of the text itself.

**Open a new dialog with the agent, without any history of test development.** Python 3 is required, as well as a folder containing the correct `orders.py` and `test_orders.py` files from this chapter. Ask the agent to find test A-17 in Passage and reproduce it without using any new scripts. In this project, the directory names serve as identifiers for the tests. Execute the commands one by one.

```sh
python3 -c "import unittest, test_orders as t; print(unittest.defaultTestLoader.getTestCaseNames(t.OrderLookupTests))"
python3 -m unittest -q test_orders.OrderLookupTests.test_same_number_in_passage
python3 -m unittest -q test_orders
```

The first command lists four test names without running them. The second runs one test and the third runs all four. In a copy of `orders.py`, remove `order_store == store and ` from the lookup condition. Repeat the last two commands. The single test fails because the program returns “Ready for pickup” instead of “Shipped”. In the full suite, two tests fail because the lookup also returns B-04 from the wrong store. Restore the working version.

In the next chapter, we will discuss how to develop a harness for a project. [How to develop a harness for a project](#agent-harness-growth)

!!! result-check "How to verify the result"
    Run the four tests for order retrieval from `test_orders.py` using the correct version of the program. In a copy of `orders.py`, remove the condition `order_store == store and`, leaving the tests unchanged. Both tests for `passage` should fail, and both tests for `depot` should pass. Restore the condition and ensure that all four tests pass.

## Moving checks from one-off scripts into a test suite {#agent-script-inventory}

!!! principle "Engineering principle"
    When you replace one-off order lookup scripts with a shared test suite, it’s easy to lose an assertion. **Match each old scenario to a new test and check that they verify the same properties, including whitespace in the status message and the command’s exit code.** Even a small change in how the test handles output can hide a regression.

This comparison requires a POSIX `sh` shell. Suppose the support team has built separate checks for Depot and Passage over the past month. Compare them with the first two tests above.

Here are two scripts from the working directory. Save them next to `orders.py`. The first script, `check-depot.sh`, checks whether the input number contains spaces and lowercase letters.

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "Ready for pickup" ]
```

The second script, `check-passage.sh`, checks whether the command for A-17 will print “Shipped” in the Passage.

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "Shipped" ]
```

Run `sh check-depot.sh`. Immediately afterwards, run `echo $?`. Repeat this process for `check-passage.sh`. In a working version, both checks return 0, indicating that everything is correct. In the version that only compares the order number, the script for Depot still returns 0, while the script for Passage returns 1.

Both scripts run `orders.py` for different stores. In `test_orders.py`, this command is called by the `check_lookup` method. The tests `test_depot` and `test_same_number_in_passage` check the same status A-17 as the scripts do. The other two tests check for the search for B-04 with spaces in the Depot record, and also check that there is no such order in the Passage.

**Checking for extra spaces.** The `$(...)` syntax in `sh` removes the trailing newline characters and preserves the spaces. To demonstrate this example in Python, simply use `rstrip("\n")`. In the copy of `orders.py`, replace `print(status)` with `print("  " + status + "  ")`. The script for Depot will return 1; overall, there will be three checks for status. With `strip()`, they would miss this flaw. For the next steps, go back to the corrected version.

!!! result-check "How to verify the result"
    Compare the results of the old scripts and the new tests on two versions of `orders.py`. Both checks A-17 in Passage should pass on the working version, and errors should be detected on the version without comparing stores. Before replacing the scripts in CI, analyze the differences and restore the lost tests. Save the individual integrations tests with the real service.
