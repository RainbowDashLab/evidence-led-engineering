[简体中文](principles.md) · English

# Design qualities and diagnosis

Prefer cohesive modules, low coupling, standard interfaces, mature open-source components and safe hardware use. Store core assets independently. Apply the checks relevant to the change.

| Quality | Question |
| --- | --- |
| Sustainability | Can use and development continue if vendors, costs, hardware or models change? |
| Maintainability | Are responsibilities clear? Does one defect require edits at multiple entry points? |
| Serviceability | Can operators diagnose, recover and automate routine maintenance quickly? |
| Developability | Can a new developer or AI resume from entry points, environment and test instructions? |
| Extensibility | How many unrelated modules must change to add a feature? |
| Reusability | Can we call an existing implementation? Can new modules be tested in isolation? |
| Replaceability | Can a model, service or engine change behind stable interfaces while contract tests still pass? |
| Rollback | After an interrupted migration, how will the old app and user assets recover together? |
| Reproducibility | Can we reconstruct the version, configuration, inputs and environment? What variation is acceptable? |
| Portability | Can we rebuild on another machine or account? Reauthorize credentials and exclude plaintext secrets. |

## Throughout development

- **Regression prevention.** Preserve past failures and check affected features every round.
- **Backward compatibility.** Check older data, settings, interfaces and habits. Document migration and reversal costs.
- **End-to-end testing.** Follow the actual user entry point through visible results and necessary recovery.
- **Observability.** Distinguish input, waiting, execution, cancellation and release using minimal events, metrics and identifiers. Exclude private content, keys and hidden reasoning.

## Diagnose the symptom

| Clue | Possible cause | First check |
| --- | --- | --- |
| Old feature breaks after upgrade | Regression | Replay on predecessor |
| Old build also fails | Latent defect | Did the trigger become more common? |
| Fixing one entry affects another | Unintended side effect | Shared state, callers and defaults |
| Decisions use old readings | Stale state | Timestamp, device, session and expiry |
| Conditions change after a check | Time of check to time of use | Who can change the resource? Can reservation be atomic? Handle failure. |
| Concurrent tasks slow down | Resource contention | Align processes, queues, CPU, memory and GPU use |
| Policies conflict | Scheduling conflict | Priority, state ownership and process handoff |
| Starvation or repeated loading | Scheduling defect | Holders, waiters and cancellation |
| Peaks exceed predictions | Estimation error | Compare like workloads including caches and temporary allocations |
| Promises exceed capacity | Overcommitment | Concurrent reservations, headroom and fallback |
| Usage persists after cancellation | Lifecycle issue | Distinguish caching, leaks and ongoing work. Disconnect alone cannot prove device idle. |
| Rapid switching near a limit | Threshold oscillation | Simulate hysteresis, recovery and cooldown without weakening protection |

Dynamic resource management updates budgets from current readings. Heterogeneous computing divides work across devices. Resource-aware scheduling chooses when to run, stagger, queue or stop. Assess usability, correctness and cost together.

## When to refactor

Assess technical debt through recurring future cost. A code smell warrants investigation. One constant or regular expression alone does not prove a defect. When a single behavior requires scattered edits, inspect separation of concerns and the source of truth. Check for system-wide regressions after local optimization.
