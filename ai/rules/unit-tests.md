# Unit tests

Applies to: `tests/**`

## Test scope and naming

- Before adding tests for a change, check whether existing tests can be updated or extended to cover it.
- Name test cases in plain English describing the behavior. The test file should read as documentation for the unit it tests.

## Test structure

- Follow Arrange–Act–Assert (AAA).
- Separate the phases with blank lines; omit phase-label comments.
- Keep Act to one line invoking a single entry point.

## Assertions

- Use PHPUnit's `expectException()` and related expectations instead of `try`/`catch`. Place expectations before Act.
- Prefer assertions on observable Apple request, response, and compatibility behavior over implementation details.
