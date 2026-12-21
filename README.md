# rewrite

A skill for Claude Code and Codex that rewrites your prompt into the form the running model responds to best, shows you the rewrite, and then carries it out in the same turn, spending as little of your 5-hour and weekly usage limits as the task allows.

The base rules come from Anthropic's prompting guides (sources in `references/rules.md`). `references/delegation.md` keeps the run limit-efficient: the frontier model keeps the work that needs judgement, bulk reading of new material goes to a cheaper subagent with a fresh context, and output stays short. One overlay is added per model, and the rewrite's header names it:

| Running model | Overlay | Header |
|---|---|---|
| Claude Opus 5.6, Sonnet 5.6 and other Claude 5 models | `references/claude-5.md` | `Rewritten prompt (Claude 5):` |
| Claude Fable 5.2 | `references/fable-5-2.md` | `Rewritten prompt (Fable 5.2):` |
| GPT-6.3 Astra in Codex | `references/astra-6-3.md` (from OpenAI's GPT-6 and GPT-6.3 guides) | `Rewritten prompt (Astra 6.3):` |

## Install

For all your projects:

```bash
git clone https://github.com/CSundermanDVC/rewrite ~/.claude/skills/rewrite
```

For one project, run this from that project's folder:

```bash
git clone https://github.com/CSundermanDVC/rewrite .claude/skills/rewrite
```

For Codex, clone it into `~/.agents/skills/rewrite` instead (or symlink that folder to the Claude copy).

Then type `/rewrite` followed by your prompt in Claude Code (in Codex: `$rewrite`), for example:

```
/rewrite make the login tests less flaky
```

The reply shows the rewrite under its header, then the work itself. The final message opens with the rewrite again, because it is often the only text you see.

## What it reads

The skill is plain text: `SKILL.md` and five reference files. It contains no program and sees only what your agent can already see.

## License

MIT. Made by [Cas Sunderman](https://cassunderman.nl). How I use it: [cassunderman.nl/werkbank/rewrite](https://cassunderman.nl/werkbank/rewrite).
