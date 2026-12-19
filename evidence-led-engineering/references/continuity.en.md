[简体中文](continuity.md) · English

# Decisions and continuity

## Before changing anything

- **Baseline management.** Distinguish the running build, last user-accepted stable version and unpublished candidate. Preserve a recovery point, compatible data and comparable conditions.
- **Change impact analysis.** Trace entry points, dependencies, shared state, formats and external effects. Use test impact analysis to select regressions. Retain mandatory acceptance checks.
- **Root cause analysis.** Record the symptom, first divergence, hypotheses, disconfirming cases and unknowns. Defensive programming should handle invalid input, missing state and recovery. Keep failures visible.

## Decision record

Check project capabilities first. Inspect representative upstream code, tests, licensing and failure cases. If offline, record gaps. An upstream report alone cannot establish a local diagnosis. Weigh outcomes, fit, dependencies, replacement and lifetime costs. Preserve dependencies, licenses and attribution when adapting parts. Reuse related findings for small changes.

Record the problem and evidence → candidates and versions → reuse, adapt, borrow design, build or reject → trade-offs → experiment → reconsideration trigger.

## Checkpoint template

- Goal and acceptance criteria ____
- Main stage, verified results, candidate and accepted recovery point ____
- Failure evidence, rejected ideas and unresolved risks ____
- Running jobs, permission scope and usage, transactions and receipts ____
- Side tasks, return point and single next action ____
- Deployment and user acceptance status ____

## Resume

### Checkpoint and resume

Update the agreed checkpoint at the start of long work, stage changes, detours and around important actions. Verify the actual build, process owner, start time, output and receipts. A process ID can be reused. Return to the main task after a detour and recheck affected dependencies.

### Idempotency

Use existing job identities and transactions. Bind costly or consequential work to a target version, input, action and batch. Exclusively register the start, then record outcomes and evidence locations.

| Evidence | Next action |
| --- | --- |
| Same task running | Observe it without starting another copy |
| Target committed, report missing | Verify receipts and results. Complete the report only. |
| Start recorded, process gone, outcome missing | Mark unknown and investigate read-only before any retry |
| Failure recorded | Preserve the failure. Retry only if conditions and permission allow. |
| Work unstarted, approvals and prerequisites valid | Continue from that step and record execution |

### Authorization lifecycle

Track the source, target, scope, validity, count, consumption rule, revocation and remaining allowance for each live test, deployment and launch separately. Keep necessary references only. Exclude passwords and keys. Interruptions, new chats and “continue” never reset counts, extend validity or expand scope. Reuse applicable permission. A consumed one-time approval stays consumed even if the result is missing. Check coverage for changed candidates. Never reassign approval yourself. Ask only about the uncovered scope and continue independent work.

### Context recovery cost

Start with current rules, the latest checkpoint and relevant receipts. Read changed files or failure logs as needed. Reuse evidence only when dependencies, inputs, conditions and criteria remain applicable. Broaden checks on conflict and pause affected actions. Retain mandatory acceptance and safety checks.

If offline rehearsal finished during an interruption and live testing has yet to start, verify rehearsal evidence and current live permission and prerequisites. If live testing already started and the outcome is missing, investigate the receipt before doing anything else.
