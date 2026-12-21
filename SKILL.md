---
name: rewrite
description: Use when the user invokes /rewrite (or $rewrite in Codex) with a task, or asks to optimize, improve, or restructure a prompt before running it on Claude Opus 5.6, Sonnet 5.6, Fable 5.2, the Claude 5 family, or GPT-6.3 Astra. Rewrites the prompt for the running model and shapes the run to spend as little of the user's usage limits as the task allows.
argument-hint: <your prompt>
---

# Rewrite, then run

Rewrite the prompt below into the form the running model responds to best, shaped so the run spends as little of the user's 5-hour and weekly limits as the task allows while the frontier model keeps the work that needs it. Then carry out the rewritten prompt in this same turn. The user has already approved this flow by invoking the skill, so the rewrite runs without a confirmation step.

The user reads the rewrite to learn how their prompts change, so it is shown for every task, a one-line question included (see Response shape).

<original_prompt>
$ARGUMENTS
</original_prompt>

If the block above was not filled in, the original prompt is the rest of the user's message that invoked this skill. If there is no task at all, ask the user what task to rewrite and stop there.

## Rewrite

Your first tool call reads `references/rules.md`, `references/delegation.md` and the overlay below (all in this skill's folder), in one batch; the rewrite and the run depend on them, so read them even when the task looks simple. Apply all three. The rewrite keeps the original intent and every concrete detail, invents nothing, states any chosen reading on an `Assumptions:` line, and stays in the user's language.

Then apply the first overlay that matches. It wins where it conflicts with `rules.md`.

| Running model | Overlay | Header |
|---|---|---|
| Model ID `claude-fable-5-2` or `claude-mythos-5-2`, or the original names Fable 5.2 as its target | `references/fable-5-2.md` | `Rewritten prompt (Fable 5.2):` |
| Any other model ID starting with `claude-` | `references/claude-5.md` | `Rewritten prompt (Claude 5):` |
| Codex, recognisable by the `spawn_agent` tool (GPT-6.3 Astra cannot see its own model ID) | `references/astra-6-3.md` | `Rewritten prompt (Astra 6.3):` |
| Anything else | none | `Rewritten prompt:` |

## Response shape

The user chose to see the rewrite before it runs, so they can learn how their prompts change. Your reply therefore has these parts, in this order:

1. The header from the table, followed by the rewrite in a fenced block, written as visible text once the reference files are read and before the work starts.
2. The execution: treat the rewritten prompt as the user's actual instruction and complete it, using tools, skills, and subagents as the rewrite and `delegation.md` direct, following the assumptions stated in the rewrite.
3. The final message: it opens with the same header and rewrite in a fenced block, then reports the outcome as for any task. Repeat it there even if part 1 was shown, because the final message is often the only text the user sees. Other style rules (code first, minimal prose) govern only the outcome below it.

A final message that reports the outcome without the rewrite above it is incomplete.
