# Development

- Trace the affected execution flow.
- Inspect relevant code, configuration, and callers.
- Fix the root cause rather than masking symptoms.
- Keep changes within the requested scope.
- Reuse established patterns and abstractions.
- Justify new dependencies and abstractions.

## Planning

For complex tasks, define:

- Implementation steps.
- Affected components.
- Acceptance criteria.
- Risks and recovery strategy.
- Human approval checkpoints where required.

## Test-Driven Development

Derive tests from the acceptance criteria and cover each of these scenario types
that applies to the feature.

- **Positive.** Verify that a valid request in a supported state succeeds as specified.
- **Negative.** Verify the specified response to invalid input, a disallowed state,
  or a failure.
- **Boundary.** Verify behavior at and immediately around a limit or state transition.

Structure each test as **Arrange–Act–Assert (AAA)**.

- **Arrange.** Prepare the inputs and starting state.
- **Act.** Exercise the behavior through a public interface.
- **Assert.** Check the observable outcome against the expected result.

1. **Red.** Write a test for one scenario and confirm it fails because the
   expected behavior is missing.
2. **Green.** Implement the minimum change that makes the test pass, then rerun it.
3. Repeat for the remaining scenarios. If you refactor during review,
   rerun the relevant tests.

## Delegation

When using subagents, specify:

- Objective.
- Relevant files and context.
- Scope boundaries.
- Excluded approaches.
- Expected deliverables.

## Review

Use independent review for high-risk or complex changes.

Provide the reviewer with requirements, relevant
code, and the diff rather than the implementer's
conclusions.

Record unrelated findings for future work.
