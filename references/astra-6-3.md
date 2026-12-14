# GPT-6.3 Astra overlay (Codex)

Apply this on top of `rules.md` and `delegation.md` when the skill runs in Codex. Astra cannot see its own model ID or effort, so the Codex harness (the `spawn_agent` tool) is the signal. Where this file conflicts with `rules.md`, it wins.

Sources: A6 = developers.openai.com/api/docs/guides/latest-model/gpt-6-astra, A63 = developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra.

## What changes in the rewrite

- **Delegation, made concrete.** Astra delegates less often than a workflow may want and responds well to being told when and how [A6]. When `delegation.md` lever 1 or 2 applies, the rewrite names the part that goes out, the model and effort, and the output contract, for example: `Hand the search across the 40 log files to one subagent (spawn_agent, fork_turns="none", model gpt-6.2-sol, reasoning_effort low); it returns the five most frequent errors with file and line, at most 15 lines.` When no lever applies, the rewrite says nothing about subagents.
- **Proportional testing.** Astra tends to test broadly even for small changes [A6]. For code tasks add: `Run the tests that fit this change. Once they pass, test further only when a new change, a failure or an open concern calls for it.`
- **Report shape.** Astra defaults to long, formatted answers [A6], and its output costs five times its input. Give one line on the length and form of the final report.
- **Lean instructions.** Astra follows skill and `AGENTS.md` text closely and can pause on conflicting guidance [A6]. Keep the rewrite short, and where a skill could pull against the task, add: `My instructions here take precedence over guidance in a skill.`
- **Keep going.** For unsupervised work [A63]: `If your approach runs into an obstacle, change approach within the task scope and continue; finish the parts a blocker does not touch and say what it left open.` Pair it with the scope line from `rules.md`, because Astra 6.3 is more likely to act beyond the request.
- **Long runs.** Reuse tool output already in context instead of re-reading files, and re-check only what changed.

The response header is `Rewritten prompt (Astra 6.3):`.
