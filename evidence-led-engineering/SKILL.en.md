[简体中文](SKILL.md) · English

# Evidence-Led Engineering

Use this skill for development, debugging, technology choices, release checks and interrupted work. Simple questions and writing tasks need no full engineering process.

Respect the user’s scope. A review request permits analysis only. Examples, historical permission and “continue” do not grant new authority. Follow project rules and hardware protections.

1. Establish the user action, expected behavior, actual outcome and working behavior to preserve. Check available evidence first. Ask only about gaps that affect goals, irreversible risks, permissions or acceptance. For complex changes define testable outcomes.
2. Reproduce the first divergence against a comparable stable baseline. Distinguish a regression, dormant defect and environmental change. If reproduction fails, state the limits and propose a minimal discriminating test.
3. For substantial choices inspect existing capabilities and mature upstream implementations. Compare evidence, version, cost, license and risk. Reuse, adapt, borrow a design, build independently or reject it. Fix common causes and avoid example-specific exceptions or unrelated rewrites.
4. Keep failing cases and controls that should change or stay unchanged. Cover boundaries, faults, performance and user journeys based on risk. Follow safety procedures for missing data or resource limits. Revisit the hypothesis if attempts bring no improvement.
5. Compare the next step’s cost and benefit. State the risk, decision and cheaper equivalent checks. Reuse valid evidence and retain mandatory tests. Explain blockers without lowering criteria. See [cost and scope](references/verification.en.md#cost-and-scope).
6. Record the main task and return point in approved records. Before release check the target, permission, recovery point and pending transactions. Separate automated checks, live tests, deployment receipts and user acceptance. Only the user can sign off on their experience.
7. Report changes first, then evidence, untested areas, limitations and the shortest acceptance check. Execution counts do not measure completion.

## Resume

Read [continuity](references/continuity.en.md#resume). Start from the checkpoint and receipts. Read changes as needed. Observe active work, verify completed results and investigate unknown states. Check permission scope and usage before action. Never silently renew permission or repeat a valid request.

## References

[Principles and diagnosis](references/principles.en.md) · [Testing and counterexamples](references/verification.en.md) · [Decisions and continuity](references/continuity.en.md)
