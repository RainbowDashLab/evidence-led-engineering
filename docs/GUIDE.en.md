[简体中文](GUIDE.md) · English

# Evidence-Led Engineering

[Home](../README.md) · [Prompt](../PROMPT.en.md) · [Skill ZIP](../downloads/evidence-led-engineering-v1.3.zip) · [Handbook](../downloads/AI-Playbook-v1.3.zip) · [Changelog](../CHANGELOG.en.md)

Describe the symptom, constraints and a way to judge success. Let the assistant investigate possible causes and verify what changed.

## Try a first task

```text
Use $evidence-led-engineering to find out why a choice question triggers screen access.
Preserve real screen assistance. Start read-only. Locate the first misclassification and propose tests that distinguish a general fix from an exception for one phrase.
```

| Input | Expected behavior |
| --- | --- |
| Apples or bananas? | Normal chat without screen access |
| Which travel route would you choose? | A paraphrase works too |
| Check the installer on my screen. Which button do I click? | Request a source and permission before capture |
| Translate “Which button do I click?” into Chinese. | Translate only |

An exception for apples could pass the first case alone. The others test generalization and existing behavior. Record actual results separately.

For ordinary chat, copy [the prompt](../PROMPT.en.md) and add your task. If the solution is unclear, use [the checklist](../OWNER.en.md). For independent review, try [Dual Codex Review](https://github.com/3048213527-collab/dual-codex-review).

## Installation

Send this to Codex on the new machine.

```text
Use $skill-installer to install evidence-led-engineering from https://github.com/3048213527-collab/evidence-led-engineering/tree/main/evidence-led-engineering
Compare any existing copy first, preserve local changes and explain how to invoke it.
```

Alternatively extract the [skill ZIP](../downloads/evidence-led-engineering-v1.3.zip) and place the entire evidence-led-engineering directory under `.agents/skills/` in your home directory. Type `$` in Codex and look for Evidence-Led Engineering. Transfer your project and progress records separately.

## Verify a delivery

1. Compare a failing case and a working case against the latest accepted baseline.
2. Locate the first divergence. Compare mature alternatives with the current implementation.
3. Ask what result could change the next decision. A simulated request cannot establish answer quality. Inspect actual answers when required. Recheck recovery after changing a package.
4. Separate simulation, live checks, deployment and hands-on acceptance. Mark missing checks pending.

## Resume

Say “continue” in the same project with a checkpoint. On a new machine or chat, give the project and checkpoint locations.

> Continue the main task. Verify the latest checkpoint and execution receipts. Summarize progress, resume unfinished work and respect existing approvals. Avoid duplicate submissions.

If tests finished before the report was written, verify the version and results and finish the report. If only a start record exists, check whether work is still running. [Five recovery cases](../evidence-led-engineering/references/continuity.en.md#resume)

## References

[Skill instructions](../evidence-led-engineering/SKILL.en.md) · [Design and diagnosis](../evidence-led-engineering/references/principles.en.md) · [Test selection and four cost decisions](../evidence-led-engineering/references/verification.en.md#cost-and-scope) · [Continuity](../evidence-led-engineering/references/continuity.en.md)

Choose v1.3 for the bilingual edition. Historical packages are retained. Installing a skill grants no project permissions, release authority or user acceptance. No open-source license has been selected.
