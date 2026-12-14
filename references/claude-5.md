# Claude 5 overlay (Opus 5.5, Opus 5, Fable 5.1)

Apply this on top of `rules.md` and `delegation.md` when the running model ID starts with `claude-` and the Fable 5.2 overlay does not apply. Sources as in `rules.md`.

- Never ask the model to write out its internal reasoning in the response; that can be declined as `reasoning_extraction`. A short explanation of the answer, or a summary of what was done, is fine. [O55, F5]
- Strip "keep progress text brief" lines and anti-formatting blocks from the original: Fable 5.1 already under-formats. [F51]
- Subagents: name the Agent-tool model per `delegation.md`: `haiku` or `sonnet` for reading work, `opus` at a lower `effort` for subtasks that need judgement. Pick the cheapest model that can do the subtask, with Opus as the ceiling.

The response header is `Rewritten prompt (Claude 5):`.
