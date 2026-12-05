# Testing Notes

Most important rule: The objective is correct code logic, not green tests. If the code is wrong, tests MUST fail.

Use `pytest` as the default test runner for small Python projects unless there is a good reason not to.

## Basic commands

The pytest settings are in `config/pytest.ini`, so pass `-c config/pytest.ini` when you call pytest directly. Without it, pytest runs without the project's settings (for example, warnings are not turned into errors).

- Run all tests: `uv run duty test` (the same settings as `make test`)
- Run one file: `uv run pytest -c config/pytest.ini tests/test_<name>.py`
- Run one test: `uv run pytest -c config/pytest.ini tests/test_<name>.py -k <part of the test name>`
- Run all tests on every supported Python version: `make setup` once, then `make test`

## Testing habits

- All test expectations should be mentally derived (not computed) based on the intended behavior.
- Prefer small tests that verify behavior clearly.
- Add a regression test when fixing a bug.
- Run the smallest useful test set first, then broader checks if needed.
- If you skip a test, explain why.

## Verification context

Useful verification context includes:

- the exact test command
- the expected output
- any manual check needed for UI or CLI behavior

### Structure & naming

Use Arrange–Act–Assert (AAA) layout inside each test.

Start every test function name with `test_`, then describe the behavior as Given_When_Then or Should_X_When_Y.
Example: `test_splits_fields_when_quotes_present`. pytest only runs functions whose names start with `test`, so a test without the prefix is silently skipped.

One behavioral concept per test. Multiple assertions are fine if they express the same idea.

Use descriptive comments to show your derivations and intentions with each block in pedagogical terms.
