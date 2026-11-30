# Example run: how to improve this skill

Real run on 2026-11-30. The question was how to improve `research-before-decide` itself and whether it was ready to publish. Search: one Sonnet subagent, 6 searches, 3 pages opened. Quote check: one fetch subagent re-opened the 3 cited pages.

## Report

**What pros do**

- Anthropic's skill guide: description max 1,024 characters, saying what the skill does and when to use it, in third person; SKILL.md body under 500 lines; build evaluations before extensive documentation and test with Haiku, Sonnet and Opus; avoid time-sensitive information. [from sources]
  - Quotes: "Maximum 1,024 characters"; "Always write in third person."; "Keep the `SKILL.md` body under 500 lines for optimal performance."; "Create evaluations BEFORE writing extensive documentation."; "Don't include information that will become outdated"
  - Source: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices (page date not shown)
- Research agents invent citation URLs, and a URL-check tool cuts broken ones sharply. [from sources]
  - Quotes: "We find that 3--13% of citation URLs are hallucinated"; "reduce non-resolving citation URLs by 6--79× to under 1%"
  - Source: arXiv 2604.03173, "Detecting and Correcting Reference Hallucinations in Commercial LLMs and Deep Research Agents", 3 Apr 2026
- Valid links do not mean supported claims. [from sources]
  - Quote: "yet achieve only 39-77% factual accuracy"
  - Source: arXiv 2605.06635, "Cited but Not Verified: Parsing and Evaluating Source Attribution in LLM Deep Research Agents", 7 May 2026
- Lateral reading (SIFT: trace claims to the original) and Architecture Decision Records (record context, decision, alternatives). [unverified: the subagent found these pages, but the quote check did not re-open them]
- People choose confirming queries ("positive tests"); neutral phrasing helps. [unverified for LLMs: the study is about humans]

**Where they disagree:** none found.

**How our case differs:** the skill relied on the agent's own `[from sources]` tags with no check; the papers above show those tags can be wrong even when links resolve.

**Recommendation:**
1. Require a verbatim quote per claim and re-open each page to confirm it.
2. Run one neutral query and one failure query per option.
3. Add "rejected options" to the report, following the ADR idea.
4. Label the 5-search, 3-source and 6-month numbers as defaults.
5. Remove project-specific paths and agents so others can use it.

**Rejected options:**
- Use Haiku for the search: cheaper, but it judges source quality poorly. [AI view]
- Adopt the full CRAAP rubric: too long for a short skill and no source was retrieved for it. [AI view]
- Publish without evals: allowed by the format (only `name` and `description` are required), but against Anthropic's checklist. Deferred, not rejected.

## Cost

About 103k subagent tokens: 72k for the search, 31k for the quote check.
