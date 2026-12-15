# Using test coverage to improve code quality {#agent-coverage data-edition-fallback="agent-independent-verification"}

Imagine that in the CI report, you see that the coverage of code tested has increased from 82% to 90%. The manager asks what kinds of errors will be detected before the product is released. The agent shows the number of new tests that have been performed. How can we determine whether these tests can detect data loss, incorrect calculations, or failures of the program at the boundaries of acceptable values?

The *code coverage* report shows which parts of the program ran during measurement. It helps you locate code the tests never exercised. To judge test quality, look at **what each test expected and which errors it could detect**.

## Reading line and branch coverage reports {#agent-coverage-report}

!!! principle "Engineering principle"
    **First, determine what is included in the numerator and denominator of the expression.** Then, compare these values with the behavior of the program. Two reports with the same percentage may have different file structures, the tests performed, and even the units of measurement used.

| What was measured | How to interpret the result | What the metric leaves out |
| --- | --- | --- |
| Line coverage | Out of the 200 lines of code that were executed during the tests, 164 lines were actually executed. The coverage rate is 82%. | I checked whether the test result was calculated in each line. |
| Branch coverage | Out of the two possible transitions after the condition tests were passed, only one of them was successful. The success rate for these transitions is 50%. | Was the exact boundary between the two cases verified? |
| Coverage of changed lines (*diff coverage*) | Out of the 20 added or modified executable lines, 15 have been executed relative to the selected version. The coverage rate is 75%. | Are there still spaces in the old code that trigger the new function? |

**How does the overall percentage mask the local risk?** Suppose there are 10,000 lines of code in the project, and 9,500 of them are tested. The agent adds 20 lines of recovery code after a failure occurs, but none of these lines are actually executed. The overall percentage will remain high - 9,500 / 10,020 ≈ 94.8%. With the new recovery logic, this coverage rate drops to 0%. A total threshold of 90% will still allow such corrections to pass.

Please ask the agent to show you the names of the missing files, the line numbers, and the unverified conditions. Make sure that the tool also takes into account the modules that were never imported by the tests. If the handler operates in a separate process, check whether the data comes from exactly that process. A blank space in the report can indicate either a gap in the tests or a gap in measurement.

!!! result-check "How to verify the result"
    Let’s say that yesterday’s report showed 80 lines of code executed out of 100. Today, it shows the same 80 lines out of 90. Before we can count any increase from 80% to 88.9%, we need to determine whether any unnecessary code has been removed, or whether those ten unverified lines of code have disappeared from the measurement range. In both cases, there are no additional lines of code that have been executed yet.

## Exercise. What can tests with 100% coverage miss? {#agent-coverage-lab}

!!! principle "Engineering principle"
    **Please check separately whether the test has passed through the correct branch, and whether it has detected any incorrect results.** Two values can lead to different branches, and both of them can be located far away from the boundary where the developer made a mistake.

**For practice** you need Python 3.12 with the `venv` module, a terminal and an empty directory. These commands apply to Linux and macOS. Installation requires access to the coverage.py package. On Windows, use `.venv\Scripts\python.exe` in place of `.venv/bin/python`. Run every command from the directory you created.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install coverage==7.6.1
```

The editor should choose a large thumbnail size for the image, with a width of **at least 1920 pixels**. Save this implementation in `preview.py`.

```python
def preview_size(width):
    size = "small"
    if width >= 1920:
        size = "large"
    return size
```

In the same folder, save three tests in `test_preview.py`. Let’s start with one test, and gradually add the remaining ones.

```python
import unittest
from preview import preview_size


class PreviewTests(unittest.TestCase):
    def test_wide(self):
        self.assertEqual(preview_size(2560), "large")

    def test_narrow(self):
        self.assertEqual(preview_size(1280), "small")

    def test_boundary(self):
        self.assertEqual(preview_size(1920), "large")
```

**Step 1. Measure one test.** Only run the test for wide images.

```sh
.venv/bin/python -m coverage run --branch -m unittest test_preview.PreviewTests.test_wide
.venv/bin/python -m coverage report -m preview.py
```

In the report for `preview.py`, `Stmts` lists 5 executable statements and `Miss` shows 0 missed. The count includes executing the function definition at import time. Line coverage is 100%. The test has yet to take the branch from the condition straight to `return`, skipping the assignment of `"large"`.

With `--branch`, coverage.py counts both statements and branch destinations in the final `Cover` percentage. This run exercised five statements and one of two branch destinations. That gives `(5 + 1) / (5 + 2) ≈ 86%`. The `Missing` column shows `3->5`, the missing transition from line 3 to line 5. [How coverage.py measures branch coverage](https://coverage.readthedocs.io/en/latest/branch.html)

**Step 2. Exercise both outcomes of the condition.** Include a narrow image in the run. In this example each `coverage run` records results for that run alone.

```sh
.venv/bin/python -m coverage run --branch -m unittest test_preview.PreviewTests.test_wide test_preview.PreviewTests.test_narrow
.venv/bin/python -m coverage report -m preview.py
```

Both tests pass and `Cover` is 100%. Now replace `>= 1920` with `> 1920` in the exercise copy of `preview.py` and repeat the commands from step 2. Both tests still pass. They still exercise both branches and coverage remains at 100%. Yet the editor now selects a small thumbnail for images exactly 1920 pixels wide.

**Step 3. Test the requirement.** Run all three tests against the faulty version.

```sh
.venv/bin/python -m coverage run --branch -m unittest -v test_preview
.venv/bin/python -m coverage report -m preview.py
```

The `test_boundary` test will detect the discrepancy between `"small"` and `"large"`. The first command will fail, while the second command will show 100% coverage. In CI, it’s important to check the status of the tests and the results separately. A successful report should not hide the failed tests.

!!! result-check "How to verify the result"
    Return the condition `>= 1920` to `preview.py`, and repeat step 3. All three tests should pass. Compare them with the two tests from step 2. The percentage is the same, but now errors are detected at the boundary. This improvement should be noted in the agent’s report.

## Setting a coverage target and assessing the value of new tests {#agent-coverage-target}

!!! principle "Engineering principle"
    **Connect the numerical target with the risks to the user.** Determine in advance the measurement domain, the required scenarios, and the defects that the tests must detect. There isn’t a universal percentage that applies to all projects.

Suppose a team is improving document import. The module has 200 executable lines. The initial run exercises 164 of them, or 82%. The team chooses a target of 90% line coverage for this exercise. With the code and measurement settings unchanged, the tests must exercise at least 180 lines, another 16. This number alone cannot tell you how many tests to write.

1. **Fix the original measurement.** Save the code, command, configuration, test sets, exceptions, and reports for each file. For the row threshold, use the row counter. In the practice exercise, the overall percentage with `--branch` also included transitions.
2. **Determine the priorities based on the consequences.** First, check that when an error occurs on the last page of the source document, the original document remains accessible. Additionally, ensure that no copies of the pages appear when the document is reloaded. An additional test for the output of the report may cover more lines of text, but this still leaves both risks unchecked.
3. **Set independent expectations.** For two different pages, compare their number of elements, content, and order of elements according to the original file. In a separate copy, reproduce the known defect (for example, replace the second page with the first one). Check that the test involves comparing the contents of the pages.
4. **Measure the cost.** Compare the execution times, and run the new tests separately as well as together. If they only pass after the adjacent test, find a common solution. The first candidates for replacement are those slow duplicates that test the same scenario over and over again.
5. **Ensure that the checks are carried out in the CI phase.** Compare the overall module performance and the coverage of the fixes with the agreed-upon thresholds. In older projects, you can start by prohibiting any attempts to worsen the results, and then control new branches separately. For critical scenarios, keep performing mandatory tests, regardless of the percentage achieved.

**When a gap in the coverage indicates a problem with the code’s functionality.** For example, to detect a failure, it’s necessary to run the entire editor on the last page and wait for a real network failure to occur. Discuss this with the agent to determine where the module receives the page’s content and where it decides whether to save the document or not.

If the reading function is passed as a parameter to the importer, then in the test, we can substitute a function that returns two pages and reports an error on the third page. Now, every time the test is run, we can ensure that the original document remains intact in the storage. Save the integration test with the actual reading. If the agent is only responsible for testing, then discuss any changes to the importer separately.

**An example for the training folder from the previous section.** Here, only the coverage of the lines in one file is measured again. A threshold of 90% is chosen for demonstration purposes.

```sh
.venv/bin/python -m coverage run -m unittest test_preview
.venv/bin/python -m coverage report --fail-under=90 preview.py
```

If the result is below the threshold, the report will end with a code score of 2. This threshold refers to the set of files that make up the current report. If you need to check for changed lines, compare the line-by-line report with the changes made relative to the selected baseline. [Threshold coverage.py](https://coverage.readthedocs.io/en/latest/commands/cmd_reporting.html)

!!! result-check "How to verify the result"
    Suppose that the agent has increased the coverage of the importer’s product to 91%. However, when the second page is replaced with the first one, all tests still pass. The threshold has been reached; there’s no need to check the content anymore. Please clarify the task and require the agent to demonstrate the test on both working and defective versions of the product. For a large number of such tests, it’s useful to use the [task for independent work](#agent-autonomy-coverage).
