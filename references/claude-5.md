# Claude 5 overlay (Opus 5.6, Sonnet 5.6, Opus 5.5, Opus 5, Fable 5.1)

Apply this on top of `rules.md` and `delegation.md` when the running model ID starts with `claude-` and the Fable 5.2 overlay does not apply. Sources as in `rules.md`.

- Never ask the model to write out its internal reasoning in the response; that can be declined as `reasoning_extraction`. A short explanation of the answer, or a summary of what was done, is fine. [O55, F5]
- Strip "keep progress text brief" lines and anti-formatting blocks from the original: Fable 5.1 already under-formats. [F51]
- Subagents: name the Agent-tool model per `delegation.md`: `haiku` or `sonnet` for reading work, `opus` at a lower `effort` for subtasks that need judgement. Pick the cheapest model that can do the subtask, with Opus as the ceiling.

## Opus 5.6 only (`claude-opus-5-6`)

The Opus 5.5 rules still hold. Add a line below only when the task matches it. [O56]

- **A number as the answer:** add `Work the calculation out step by step, in your thinking or with a tool, before giving the number.` This is the one exception to rule 5; without it the model sometimes skips steps at low or medium effort.
- **A full record (legal review, minutes, tender check):** the model is already concise, so replace the length line from rule 8 with `Keep each point tight, but leave no point out; the reader will not re-read the sources.` Only the summary and the closing report stay short.
- **Terse-style rules in the original** ("sacrifice grammar for concision", "telegram style", a bare "be concise"): remove them without a substitute; the model is already concise and follows the first two literally, which makes its text hard to read. Keep a concrete length, and keep a style the reader needs, limited to the text meant for that reader.
- **A time estimate or planning:** state who does the work. The model otherwise assumes it does the work itself. If the original does not say, put the reading on the `Assumptions:` line.

## Sonnet 5.6 only (`claude-sonnet-5-6`)

Add a line below only when the task matches it. Also use these lines when briefing a Sonnet subagent. [S56]

- **Changes to files, or messages to people:** add `Make the smallest change that fully does this. If another change or a message to someone would help, suggest it instead of doing it.` Name the small fixes the original does want, because the model may skip them otherwise.
- **Work that ends in a report:** let the length line from rule 15 leave room for `Mention every change you made and anything important that failed, that you assumed, or that you did not read or test.` The model sometimes leaves these out.
- **Web research:** add `Run only a few searches at a time, and answer once each part of the question has a good source.`
- **Judging against rules with exceptions** (triage, review, classification): state how far each exception reaches and ask for a one-line verdict per item before the overall verdict. The model reads loosely worded exceptions broadly. [measured on a 29-case judge set, 2026-12-21]
- **Formatting rules in the original:** keep only those the user wants applied everywhere; the model follows them very closely.
- **A time estimate or planning:** as for Opus 5.6.

The response header is `Rewritten prompt (Claude 5):`.
