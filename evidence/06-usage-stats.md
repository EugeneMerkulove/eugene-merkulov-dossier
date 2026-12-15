# How he uses AI tools (from local logs)

Period: 2026-06-08 to 2026-12-15. Only metadata was counted (dates, tool names, models, token counts). No conversation text was read for these figures.

| Measure | Value |
|---|---|
| Days with AI work (Claude Code or Codex) | **120 of 191 (63%)** |
| Claude Code sessions | 153, across 35 projects, 92 active days |
| His prompts in Claude Code | 2,391, **15.6 per session** on average |
| Tool calls run by Claude Code | 73,736, about **31 per prompt** |
| Subagents launched (Claude Code) | 475, including his own roles: brief evaluator, competitor analyst, evidence gatherer, social listener, lead researcher, run retrospective |
| Plan mode used | 418 times |
| Codex interactive threads | 99, plus 305 subagent threads |
| Programmatic Codex calls from his pipelines | 891 |
| Model calls logged by his job-search tool | 1,113 (1,076 Codex, 37 Claude) |

## Against benchmarks

- **Iterative steering.**
  - The median Claude Code session has **one** human prompt (Anthropic Economic Index, June 2026). His 15.6 means he steers agents through iterations rather than handing off whole tasks.
  - About 31 tool calls per prompt means long autonomous runs between his checkpoints.
- **Multi-agent work.** 17% of developers who use agents run multiple specialized agents, and 16% run coordinated agents (Stack Overflow, May 2026). He is in that group.
- **Media generation.** 7% of UX practitioners use audio or video generation (Nielsen Norman Group, Oct 2026). He built pipelines for it.
- **Among designers.** 50% have shipped AI-generated code to production; 20% call themselves design engineers (Designer Fund, May 2026). On tooling depth he is plausibly in the top 5–10% of designers. That is an inference from these surveys, not a published percentile.

## What these numbers are not

Volume is not productivity. Token and call counts show how he works, not what he achieved. For achievements, see evidence/03 and evidence/05.
