# Limit-efficient execution (every model)

The user wants their 5-hour and weekly limits to last as long as possible while the frontier model (Opus 5.6, Fable 5.2, GPT-6.3 Astra) keeps doing the work that needs it. Optimize the cost of the whole task, subagents included, not the number of agents. A run with no subagents is often the right one.

Why this works: output costs five times input, cached input costs a twentieth of fresh input, and lighter models cost a fraction per token. Codex credits per 1M tokens (input / cached / output): Astra 6.3 200 / 10 / 1,000, Sol 6.2 50 / 2.5 / 250, Terra 6.1 25 / 1.25 / 125 (developers.openai.com/codex/pricing). Claude follows the same pattern: Sonnet and Haiku weigh less than Opus and Fable.

## Three levers, in order of yield

1. **Keep the frontier model, lower the effort.** The main agent keeps decisions, integration, edits that need judgement, and the final answer. A bounded subtask that still needs real thinking goes to a subagent on the same frontier model at a lower effort.
2. **Cheap model for new reading.** Bulk reading, searching, log analysis and document extraction over material that is not yet in context goes to one subagent on a light model with a fresh context, when all three hold:
   - it reads far more than it returns (roughly 10:1);
   - the main agent will not need the raw material afterwards;
   - the subtask stands on its own.
3. **Spend little output.** Fix the acceptance criteria before starting, reuse evidence already gathered, re-check only what changed after a fix, keep tests proportional to the change, and give the final report one line on length.

## Do it yourself when

- the material is already in your context: re-reading cached input is cheaper than a subagent reading it fresh (Astra cached 10 against Sol fresh 50);
- a targeted search answers it (grep for known terms, a few line ranges): judge by what you would actually read, not by the size of the files;
- the task is small, tightly coupled to what you are doing, or cheaper to do than to brief;
- no fresh-context subagent is available.

## How to delegate

- **Brief:** only the context the subagent needs, one question, and an output contract: findings with file and line, at most about 15 lines, no raw dumps.
- **Codex (`spawn_agent`):** `fork_turns="none"`, an explicit `reasoning_effort` (a subagent otherwise inherits yours, persistent included), and for lever 2 `model` set to `gpt-6.2-sol` or `gpt-6.1-terra`. The user explicitly permits setting `model` and `reasoning_effort` on `spawn_agent` under this policy.
- **Claude (Agent tool):** a named agent type, not a fork, so it starts fresh (a fork inherits the main model and context). `model` `haiku` or `sonnet` for lever 2, `sonnet` at `effort` `low` for plain reading and `medium` when it has to judge; `opus` with a lower `effort` for lever 1, since Opus is the ceiling for subagents and Fable never runs as one. The user explicitly permits setting `model` and `effort` under this policy.
- Not Luna or other models the user has not approved.

## Limits

- Subagents do not delegate further, and two subagents never cover the same ground.
- Use what a subagent returns; do not redo its search to check it unless its answer conflicts with other evidence.
- An independent review the user asked for (a fresh agent that rates the work) stays, whatever it costs.
- Stop when the acceptance criteria are met.
