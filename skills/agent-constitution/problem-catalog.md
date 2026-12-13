# Problem catalog

For maintainers. These examples help evaluate changes to the constitution. They carry no task instructions. IDs preserve links to the original incidents and hypotheses in the Git history at `4ad41d2`.

## Recurring patterns

- **R1 — Habit.** A familiar solution displaces the actual constraints.
- **R2 — Missing feedback.** The deliverable is judged without observing the outcome that matters.
- **R3 — Context leakage.** The agent confuses the history of the work with what its audience needs.
- **R4 — Language assumptions.** A design or expression that works in one language fails in another.

## Paired cases

Each right-hand example tests the cost of overcorrecting. Protect the purpose in both cases. A safeguard can live in the project, a test or a tool instead of adding another standing instruction.

| ID | Failure worth catching | Where a blanket fix goes wrong |
| --- | --- | --- |
| P1 | The same hero and three cards appear in every interface. | Three genuinely comparable offers may deserve three cards. |
| P2 | Placeholder text hides missing data and long names. | A sketch with representative synthetic data can be useful before customer records exist. |
| P3 | Chinese labels render too small or in an unintended font. | A single pixel minimum cannot establish legibility on both a projector and a handheld device. |
| P4 | Essential content disappears on a supported small screen. | A wall display may only support one viewport. |
| P5 | Translated text clips the unit that changes the price. | A short label can safely truncate when the full meaning remains accessible. |
| P6 | A failed save leaves people guessing whether their work survived. | A static slide has no loading or saving state. |
| P7 | Extra explanations compete with the main action. | Hiding a tax exclusion to save space changes the apparent price. |
| P8 | Editing history leaks into the final customer email. | A version comparison needs the old wording. |
| P9 | A stale plan overrides a current correction. | Restarting every long discussion can lose confirmed decisions. |
| P10 | Equal visual weight makes the next action hard to find. | A symmetric grid may make like-for-like comparison easier. |
| P11 | A coined term obscures a simple action. | A specialist audience may use a technical term precisely. |
| P12 | A plausible statistic has no source. | An explicitly labeled estimate can help if its basis and limits are clear. |
| P13 | A test copies expected output from the same faulty implementation. | A characterization test can document current behavior without changing shared code. |
| P14 | A fixture exposes private data or mutates a shared service. | An explicitly authorized integration test can check behavior an offline fake cannot. |
| P15 | Cleanup deletes a volume still needed by someone else. | An authorized cleanup of an isolated disposable fixture need not require a new approval. |
| P16 | An access failure is hidden by widening privileges. | A reviewed, scoped permission change may itself be the requested task. |
| P17 | Evidence exposes a credential. | Publishing the match or rotating a shared key without authority can cause further harm. |
| P18 | A page shipped with a term the team claimed it had checked for. | Requiring raw logs for every task can leak data. A scoped, redacted result may be stronger evidence. |
| P19 | An inside joke slips into an external report. | An author's intentional voice can belong in a personal letter. |
| P20 | Word-for-word translation makes Chinese copy hard to read. | Replacing established terms such as API with unfamiliar paraphrases can make it worse. |
| P21 | Timer digits changed when a remote font failed on a phone. | A font-stack rule alone cannot show what the device rendered. |
| P22 | An unrequested second language doubles UI maintenance. | A bilingual comparison may be the point of the task. |
| P23 | A reversible draft stalls while the agent asks about every preference. | Guessing the recipient of an external message crosses an authority boundary. |

The original global guidance drew on Andrej Karpathy's observations about coding agents. The paired cases above are review examples, not claims about every model.
