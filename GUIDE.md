# How to use this dossier

## What this is

This repository is an evidence file about **Eugene (Yevhenii) Merkulov**, a product designer in Vancouver.

An AI evaluator read his work files, git history and AI-tool logs, then wrote down what he did and how good it is. Each claim is labelled as verified, self-reported or an assessment, and the weaknesses are included.

It comes with an **evaluator agent**: an AI you can question about Eugene. It answers only from these files, cites them, and does not oversell.

## Why it exists

Portfolios show best work. They don't show what didn't work, what was checked, or who wrote the code. This dossier answers those questions up front, so a hiring team can decide faster and with fewer surprises.

## Three ways to ask the evaluator

### 1. In any AI assistant (about 1 minute)

Paste this into ChatGPT, Claude, Gemini or any assistant that can read a web link:

```
Read this file in full: https://raw.githubusercontent.com/EugeneMerkulove/eugene-merkulov-dossier/main/DOSSIER-ALL.md
Follow the rules in its AGENTS.md section exactly. Then answer my question about Eugene,
cite the file for each claim, and tell me the caveats:

<your question>
```

`DOSSIER-ALL.md` is the whole dossier in one file, built for this purpose.

### 2. With Claude Code or Codex (best: uses the evaluator subagent)

```
git clone https://github.com/EugeneMerkulove/eugene-merkulov-dossier
cd eugene-merkulov-dossier
claude          # or: codex
```

Then ask in plain language. Claude Code loads `CLAUDE.md` → `AGENTS.md` and can hand the question to the `evaluator` subagent. Codex reads `AGENTS.md` automatically. For a one-off answer:

```
claude -p "Is he strong at designing agent UX? What is the evidence against?"
```

### 3. Without AI (5 minutes)

Read four files in this order:

1. [evidence/01-summary.md](evidence/01-summary.md)
2. [TESTIMONIALS.md](TESTIMONIALS.md)
3. [evidence/07-gaps-and-risks.md](evidence/07-gaps-and-risks.md)
4. [FAQ.md](FAQ.md)

## Questions worth asking

- "What did he ship at Early, and what is confirmed merged?"
- "Is he an AI-native designer or just a heavy user? Where is he weak?"
- "Did he write the code in his AI systems?"
- "Would he fit a consumer product with voice and SMS agents?"
- "What did his former colleagues say, and how much weight should I give it?"
- "What should we test in an interview?"

## What the evaluator will and won't do

| Will | Won't |
|---|---|
| Answer from the evidence and cite the file | Fill gaps from general knowledge |
| Label verified, self-reported and assessed claims | Round numbers up or merge metrics |
| Raise weaknesses that bear on your question | Turn farewell messages into references |
| Say "that isn't in the evidence" | Discuss immigration, finances, health or family |

## How Eugene was evaluated

**Sources:**
- His working files, project rules, tests and outputs, read-only.
- Git history.
- Usage logs from Claude Code and Codex, metadata only (no conversation text).
- His consolidated candidate profile.
- 2025–2026 public surveys for comparison.

**Six independent review passes:** all AI systems; the configuration layer; a deep score of each system; games and side businesses; engines and media tooling; portfolio and Early's website branches. When passes disagreed, the checkable number won.

**Rubric.** Each system was scored 1–5 on six axes: Framing, Architecture, Reliability, Context engineering, Outcome, Craft.

**AI level.** On a five-level scale (L1 ad-hoc chat to L5 designs systems others adopt), he assesses at **upper L4**. On shipped outcomes he is at **L3–L4**.

**Labels:**
- *Verified*: checked against files, commits or logs.
- *Self-reported*: from his own records.
- *Unverified*: GitHub, live sites and company systems were not accessed.

**Context he asked to be weighed:** during this period he was settling into a new country on another continent, working two jobs and studying. Many personal projects were deliberate experiments. Follow-through is therefore judged mainly on work with an owner and a deadline.

Full detail: [METHOD.md](METHOD.md).

## An example answer

Question: *"I'm hiring an AI Product Designer for a consumer small-business product with voice and SMS agents. Is Eugene a fit?"*

> **Short answer:** partial fit. Strong on AI-agent design (Early's agent workflow log; his own systems with approval gates and guardrails; about 10 production PRs at Early, at least 5 confirmed merged). The evidence doesn't support the consumer, small-business, voice and SMS parts. **Risks:** no customer-facing voice or SMS product; no consumer product at scale; none of his AI systems is run by anyone but him; evals mostly designed but not run. **Test in interview:** design an SMS agent flow for a small-business owner, including failures and handoff to a human.

That answer is abridged from a real test run of the evaluator.

## Contact

Portfolio https://www.eugene-merkulov.com · LinkedIn linkedin.com/in/eugene-merkulove
