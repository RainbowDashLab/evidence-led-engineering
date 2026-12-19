[简体中文](verification.md) · English

# From requirements to user acceptance

SDD here means specification-driven development. Follow the project’s terminology where it differs.

| Stage | Action | Evidence |
| --- | --- | --- |
| SDD | Define user, scenario, expected outcome, prohibited outcomes and limits | Positive and negative examples or existing acceptance criteria |
| TDD | Reproduce the failure with a test, make a small fix, then refactor when green | Same case fails before and passes afterward, with controls intact |
| UX | Check steps, waiting, prompts, cancellation and recovery throughout design and implementation | A user can complete the action and recognize feedback |
| UAT | Ask the user or designated reviewer to judge the result in a representative environment | Feedback, accepted scope and open concerns. Mark pending without feedback. |

## Catch an example-specific fix

A text question about choosing between two options triggers screen access. Check whether it reached the model and where the route first changed. Compare the predecessor before calling it a regression.

- Keep meaning and vary words. “Which do you prefer?” and “Pick one” should stay in chat across fruit and technical choices.
- Keep wording and vary intent. An installer question may request a screen source. Translating a quoted button question stays text-only. Require zero captures before permission.
- Change prior state. Pause, cancel or switch conversations. Ensure old grants and focus do not leak between contexts. Check main and quick inputs.
- Keep unseen cases. Avoid keyword exceptions. Routing success alone cannot establish answer quality.

## Cost and scope

Retain user requirements, mandatory acceptance and safety checks. Compare stopping now with the next optional step.

- **Marginal cost** includes extra time, quota, hardware occupancy and ongoing dependency costs. Prior spending alone cannot justify further work.
- **Marginal benefit** measures avoided mistakes, rework or losses. A low-probability irreversible loss may merit a check. Repetitive examples often yield diminishing returns.
- **Engineering cost management** favors inexpensive experiments that distinguish causes. Report observable time and runs if task-level spending is unknown. Avoid attributing account totals to one task.
- **Avoid overengineering.** State the concrete problem before adding abstractions, dependencies or automation. Keep one-time work simple. Consolidate recurring causes where beneficial.

### Choose a retest

1. Rank risk by severity, likelihood and recovery difficulty. Prioritize permissions, data integrity, installation recovery and core journeys.
2. Trace callers, shared state, configuration, data and packages. Expand coverage when impact is broad or uncertain, including full regression where needed.
3. Add affected paths, adjacent working paths and previous failures to mandatory checks. Bound sample size, duration and stopping conditions for variable outputs.
4. Before reusing evidence verify the target, dependencies, environment, inputs, tooling, criteria, completeness and project rules. Retain originals and distinguish new results. Reusing a result grants no new permission.

| Scenario | Decision |
| --- | --- |
| Manual changed outside the package | Check links and examples. Skip optional full device runs if program evidence remains valid. |
| A mock confirms request routing | To verify quality, inspect actual model answers with permission. Repeating the mock cannot answer that question. |
| Package changed, recovery evidence covers an earlier one | Run required recovery checks on the new package. Reuse valid independent evidence. |
| Paraphrases pass but context switches fail | Test transitions and fresh counterexamples. Keep passes and failures. |

For significant decisions record what is known, what is missing, which experiment could change the decision and when to stop. Small changes need no extra report.

## Choose a method by failure risk

| Method | What to check |
| --- | --- |
| Regression | Previously working behavior against an applicable baseline |
| Performance regression | Cold and warm latency, peaks and variation at equal settings, inputs, quality and budget |
| Fault injection | Isolated disconnects, timeouts, missing readings and interruptions after checking test isolation |
| Property-based | Generate inputs for invariants and shrink failures |
| Metamorphic | Expected relationships after input transformations when answers are hard to enumerate |
| State machine | Sequences of cancellation, switching and reconstruction |
| Boundary values | Below, at and above each limit |
| Fuzz testing | Parser behavior and recovery on unusual synthetic inputs in authorized isolation |
| Stress and soak | Bursts and long-term growth with limits on concurrency, duration, logs, resources and exit |
| Differential | Compare implementations on shared input and explain differences. The old version can be wrong. |

Run focused checks per change and combined regressions at delivery. Passing known cases but failing unseen paraphrases suggests overfitting. Retain failures, add fresh examples and prefer local batches. Preserve quality. Stop affected work and retain evidence on protection events, permission concerns or risk of data damage.
