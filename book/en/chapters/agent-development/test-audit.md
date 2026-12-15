# Do the agent's tests actually catch bugs? {#agent-test-audit data-edition-fallback="agent-independent-verification"}

!!! principle "Engineering principle"
    When the agent writes both the code and the tests, a single mistake in understanding the requirements can lead to errors in both files. **Please specify the exact defect that the test should detect. For a critical scenario, reproduce the defect in a separate copy of the code, and check whether the test fails for the expected reason.**

**All lines have been executed correctly; no errors were encountered.** Let’s assume that, for each message, up to ten files can be attached. The agent has checked that the program accepts nine files and rejects eleven. In Python, the `assert` statement raises an `AssertionError` exception if the condition is false.

```python
def within_limit(count):
    return count <= 10

assert within_limit(9)
assert not within_limit(11)
```

For the experiment, save the code in `check_limit.py` and run `python3 check_limit.py` without any optimizations. The script will end without any output. Replace `<=` with `<` and run the script again. Now, the program will skip ten files, but both checks will still be performed. Even when all lines are covered by the tests, an error can still be overlooked at the boundary of the allowed values.

Add `assert within_limit(10)` at the end of the file. In the version with `<`, you will get an `AssertionError` specifically in that new line. Switch back to `<=`, and make sure that all three checks pass.

This is an example of **mutation testing**. In this approach, a small change is made to the code, and it’s checked whether the tests detect this change. If the tests pass, make sure that the change actually violates the requirement. If the test fails when the module is imported, then it hasn’t actually been tested against the requirement yet.

In the [practice guide with coverage.py](#agent-coverage-lab), you will see how this same error remains unnoticed even after both branches of the condition have been processed.

**What to look for in tests written by an agent**

| Warning sign | How to investigate and fix it |
| --- | --- |
| The test requests a list of documents through the API. It only checks for a response code of 200. | For users who have two documents, return an empty list. If the test passes, add a check to compare the document identifiers with the expected ones. |
| The test calculates the expected result using the same function that it is being tested against. Or, it simply copies the formula of that function. | Calculate the sum manually for a small example, according to the specifications in the TZ document. [How to obtain an independent reference standard](#agent-independent-verification) |
| The developer asked to check the number of attempts made in each component. However, the requirement specifies a [general limit for the task](#agent-design-pressure). | Run the entire process for one task, and calculate the number of times it is referred to the recipient. Two attempts in each of the two nested calls can result in four references to the recipient. |
| Instead of reporting success in saving the file, a mocking error message is displayed. | Such a test can determine whether a message indicating success will appear in the window. To verify the preservation of the data, load the file through the service in the test storage. Read the file again and compare its contents with those before processing. |
| The test catches the error and keeps going | If the exception is unexpected, let the test fail. If you expect a failure, check the type of error and ensure that the operation has indeed been aborted. |
| The agent replaced a precise comparison with a check for the presence of a value, or updated the reference response. | Check the changes against the specifications. If the requirements remain the same, return to the original review process and investigate the reason for the failure. |
| After editing, all tests pass. However, the desired scenario isn’t included in the report. | Compare the names of tests run and skipped in CI before and after the change. Check `skip` markers, test selection filters and [test method names](#agent-dead-code) |

**Instructions for the review agent**

> Compare the modified tests with the requirements. Check whether the previous checks have disappeared. For the most risky scenario, reproduce one defect in a separate copy of the code. Provide the command used, the name of the test, and the results before and after introducing the defect. If the test failed to detect the error, suggest the minimum necessary modification to the test.

!!! result-check "How to verify the result"
    Let’s assume that the user has access to documents 17 and 23. The agent has added a test API to check the length of the list. Will the test return `[17, 17]`? The length of the list is still two. If the order of the documents is arbitrary, compare the sorted list of identifiers with `[17, 23]`.
