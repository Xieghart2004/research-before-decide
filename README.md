# research-before-decide

A Claude Code skill that stops the agent from deciding on its own priors. Before a non-trivial, hard-to-reverse choice (architecture, library, data model, pricing, SEO, a big UX change, a content method, any field), the agent sends a subagent to find what working professionals actually do, checks every cited claim against a quoted sentence from its source, and only then recommends.

## Why

Research agents cite badly. One 2026 study found 3-13% of citation URLs from commercial LLMs and deep-research agents were hallucinated ([arXiv 2604.03173](https://arxiv.org/abs/2604.03173)). Another found links over 94% valid for the strongest models, yet only 39-77% factual accuracy ([arXiv 2605.06635](https://arxiv.org/abs/2605.06635)). A working link does not prove the page says what the agent claims, so this skill requires a quote and a second fetch to confirm it.

## What it does

1. Checks saved research notes first; reuses a note younger than 6 months.
2. Sends the search to a Sonnet-level subagent (`sonnet-worker` if you have one, else `general-purpose` with `model: "sonnet"`).
   - At least one neutral query and one query for each option's failures ("why we moved off X").
   - Source rubric: official docs, company engineering blogs, maintainers, talks, papers count; HN/Reddit/Stack Overflow count with low weight; content farms and vendor marketing do not count.
   - Each claim carries a verbatim quote. Default budget: 5 searches, 3 independent sources.
3. Re-opens each page to confirm the quote. Claims are tagged `[from sources]`, `[unverified]` or `[AI view]`.
4. Reports in a fixed format, including rejected options and why.
5. Your own rules (CLAUDE.md, AGENTS.md, memory) win over professional practice; the agent flags the conflict and never edits your rules.
6. Saves the result where your project keeps research, else `docs/research/<topic>.md`.

See [examples/skill-design-research.md](examples/skill-design-research.md) for a real run.

## Install

```bash
git clone https://github.com/Xieghart2004/research-before-decide ~/.claude/skills/research-before-decide
```

Use `.claude/skills/` inside a project instead to install it for that project only.

### Make it trigger reliably

A skill loads only when its description matches the task, and "I am about to decide" is easy to miss. Add this line to `~/.claude/CLAUDE.md` (all projects) or a project's `CLAUDE.md`:

```markdown
Before making or recommending a non-trivial decision (two or more real options, hard to reverse: architecture, library, data model, pricing, business, SEO, big UX change, content method), use the `research-before-decide` skill: check what professionals in the field do, with sources, before recommending.
```

You can also call it directly: `/research-before-decide <question>`.

## Cost

One measured run (the example above) used about 103k subagent tokens: 72k for the Sonnet search, 31k for the quote-check fetch. The main session receives only the short report. Small decisions are skipped by design.

## Limits

- No formal evals yet against a no-skill baseline.
- The 5-search, 3-source and 6-month numbers are defaults, not measured optima. Change them in `SKILL.md`.
- The quote check confirms a sentence exists and supports the claim; it cannot judge whether the source itself is right.

## License

MIT
