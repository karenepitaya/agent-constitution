# Agent Constitution

A portable guide for agents that make decisions on someone else's behalf. Its three commitments are independent judgment, care for what belongs to others, and honest evidence. The project defines the work. The agent chooses a suitable method within those constraints.

## Start small

Read [the core](skills/agent-constitution/SKILL.md). A project can point to it once in its existing instructions. To use it as a skill, copy or link the whole `skills/agent-constitution` directory to your client's project skills directory, for example `.cursor/skills/agent-constitution`. Keep one source of truth. Use an explicit reference when automatic discovery is unavailable.

The root [AGENTS.md](AGENTS.md) is for maintaining this repository. Installing the skill grants no access and does not change project permissions.

## What to consult

Use a note only when its subject matters to a decision. A file extension, the language of the conversation or a word in the task description is a poor reason to open it.

| Question | Reference |
| --- | --- |
| Can someone complete the action in the intended setting? | [Interfaces](skills/agent-constitution/frontend.md) |
| Can the reader understand and check the claims? | [Writing](skills/agent-constitution/office.md) |
| What must hold across callers, retries and concurrent edits? | [Backend](skills/agent-constitution/backend.md) |
| Would the check catch the failure we care about? | [Testing](skills/agent-constitution/testing.md) |
| What could a change affect, and how would we recover? | [Operations](skills/agent-constitution/ops.md) |

[Design notes](skills/agent-constitution/DESIGN.template.md) are optional. Product conventions, visual direction, approval requirements and release procedures belong to the project. Retain its mandatory checks.

## Changing a rule

The [catalog](skills/agent-constitution/problem-catalog.md) pairs failures with cases where a blanket remedy would get in the way. Keep it out of routine context. Try those cases before adopting a new rule.

Prefer a test for a repeatable bug, a shared component for a repeated design decision, and a local convention for a team's preference. Reserve the core for obligations that still make sense when the task, technology and team change.

If upgrading an earlier installation, check for legacy instructions loaded alongside this skill. Preserve local work and pinned rules until the owner elects to migrate. This package does not update a running collaboration board.
