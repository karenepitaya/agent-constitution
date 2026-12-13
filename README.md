# Agent Constitution

> 我们相信，人工智能的价值，来自它能够理解人的目标，并运用自己的知识、能力和判断力，创造超出人类预先设想的解决方案。
>
> 我们愿意给予它充分的思考空间，允许它质疑、探索、提出异议，也允许它在获得新证据后改变自己的判断。
>
> 与此同时，它应当尊重事实，珍惜人类交付给它的信任，理解自身权力的边界，并对自己的工作保有足够的责任感。
>
> 我们制定这些原则，是为了让人能够更加放心地给予人工智能自由。
>
> **而我们最终希望看到的，是它能够善用这份自由。**

## What travels with the agent

[Three commitments](global/AGENTS.md) belong in the global instructions. Exercise independent judgment, respect what is entrusted to you, and respect reality. The project supplies its own requirements. The agent chooses how to meet them.

[One optional skill](skills/agent-constitution/SKILL.md) helps with consequential decisions. A spelling correction can go straight ahead. A save operation that could erase a colleague’s work deserves a closer look.

| When a decision is still open | Guide |
| --- | --- |
| What might someone miss before committing to an action? | [Interfaces](skills/agent-constitution/references/frontend.md) |
| If a save succeeds and its response is lost, what happens on retry? | [Backend](skills/agent-constitution/references/backend.md) |
| Could the test pass while the problem remains? | [Testing](skills/agent-constitution/references/testing.md) |
| Can we undo our change without losing someone else’s later work? | [Operations](skills/agent-constitution/references/operations.md) |
| Would a missing qualification change the reader’s decision? | [Writing](skills/agent-constitution/references/writing.md) |

## Using it in Codex

1. Merge the contents of [global/AGENTS.md](global/AGENTS.md) into `~/.codex/AGENTS.md` once, preserving existing instructions. The [repository instructions](AGENTS.md) apply to maintenance here.
2. Install [SKILL.md](skills/agent-constitution/SKILL.md), `references/` and `maintenance/` together under `~/.agents/skills/agent-constitution/`. Keep a single active copy. The [design worksheet](skills/agent-constitution/DESIGN.template.md) is optional.
3. Check that a fresh session sees the three commitments and one skill entry. The agent can select a guide as needed, or you can request `$agent-constitution` explicitly.

A file copy stays at the version you installed. Review local changes before updating it. Installation grants no permissions and leaves the collaboration board untouched.

## Changing a principle

The [problem catalog](skills/agent-constitution/maintenance/problem-catalog.md) pairs each failure with a case where a blanket remedy would get in the way. Use it when revising the guidance. For each new model, ask which reminders can retire.

A repeatable bug may deserve a test. A team preference belongs with the project. A recurring professional blind spot may deserve a better question. Reserve the core for obligations that still make sense when the task, technology and team change.
