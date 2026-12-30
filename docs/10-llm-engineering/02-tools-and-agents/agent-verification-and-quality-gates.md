# Agent Verification and Quality Gates

## TL;DR

Agent verification establishes whether an agent's work satisfies independently defined requirements. A quality gate is an explicit condition that must pass before work can advance, for example before a pull request is merged.

A model's confidence, a completion message, or a second agent's opinion is not sufficient evidence on its own.

## Layers of Verification

| Layer | Example | What it establishes |
|---|---|---|
| Codebase design | Clear module boundaries, narrow APIs | Makes correct behavior easier to implement |
| Static analysis | Type checking, linting, dependency checks | Detects certain problems without executing the application |
| Runtime verification | Unit, integration, and end-to-end tests | Observes behavior for specified inputs and conditions |
| Formal verification | Model checking, proofs of invariants | Establishes properties of a defined model under explicit assumptions |
| Human review | Inspecting changes and accepting trade-offs | Evaluates intent, maintainability, and consequences |

Instructions and agent guidelines are useful, but they are not enforcement mechanisms. A rule such as "do not merge without approval" should also be enforced by the application that performs the merge.

## Quality Gates

A quality gate should define:

- **Requirement:** What must be true?
- **Evidence:** Which observable result demonstrates it?
- **Scope:** Which exact code revision, environment, and configuration were checked?
- **Decision:** Is the gate passed, failed, or not checked?
- **Consequence:** What happens if the gate is not passed?

For a coding agent, typical gates include a successful test suite, type checking, an architecture-boundary check, dependency and secret scanning, and independent review of the proposed change. Missing or skipped mandatory checks must remain unverified.

## Example: Revision-Bound Approval

An agent proposes a change and produces test evidence for revision A. A reviewer approves revision A. If the agent later changes the code to revision B, the previous evidence and approval do not automatically apply.

The following simplified predicate expresses the merge gate:

```python
def can_merge(current_revision, tested_revision,
              approved_revision, tests_passed):
    return (
        tests_passed is True
        and current_revision == tested_revision
        and current_revision == approved_revision
    )

assert can_merge("A", "A", "A", True)
assert not can_merge("B", "A", "A", True)
assert not can_merge("A", "A", "A", False)
```

This example illustrates a deterministic check. In a real system, revisions and approval records must come from trusted services, rather than from model-generated claims.

## Formal vs. Runtime Verification

Runtime tests establish that the implementation behaved as expected in the tested scenarios. They cannot establish correctness for all possible inputs or execution orders.

Formal verification starts with a mathematical model and properties that should always hold. For example, an agent workflow might have states such as pending, running, awaiting approval, approved, and completed. A model checker could examine whether any valid transition sequence reaches the completed state without approval. A proof only covers the specified model and assumptions; the implementation must still be checked against them.

## Independent Verification

The agent responsible for implementation should not be the sole judge of its own work. An independent reviewer should compare the original requirements against the actual artifacts, reproduce relevant tests when possible, and distinguish verified results from claims or assumptions.

For agent applications, verification should cover not only the final answer but also tool calls, authorization, project isolation, cancellation, retry behavior, and changes to persistent state. Test both successful and unsuccessful paths with controlled fixtures.

## Practical Checklist

- Define acceptance criteria before implementation.
- Make mandatory checks machine-enforceable where possible.
- Keep evidence linked to the exact artifact or revision.
- Preserve failure, cancellation, and skipped-check states.
- Require explicit approval for consequential actions.
- Invalidate stale evidence when the relevant state changes.
- Use human review for decisions that cannot be verified automatically.

## Further Reading

- Lauren Tan, [All Code Is Slop (Except Mine)](https://www.youtube.com/watch?v=O_zcc6Xl12g), AI Engineer Code Summit. The talk introduces a layered approach to improving trust in agent-generated code, including verification.
