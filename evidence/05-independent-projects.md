# Independent and partner projects

Outside Early, Eugene runs a small two-person studio with a partner. Some projects below are the partner's, with Eugene contributing design; authorship is stated for each.

| Project | His role | Status | Overall |
|---|---|---|---|
| **Portfolio site** (eugene-merkulov.com) | Sole author | **Live**, last deploy Oct 23, 2026 | **4.3** |
| **Dead Man's Hand** (his partner's game) | UX/UI contributor | 39 commits merged Dec 14, 2026; auto-deploys to a live web build | **4.0** |
| **GetBody** (fitness exercise library) | Co-founder, main committer | **Live**, early stage | **4.0** |
| **Gmail cleanup agent** | Sole author, personal tool | Repeated real use | **4.6** |
| **Plan int** (studio task tracker) | Sole author | Built and pushed to a private repo | **3.8** |
| **iHelpWork redesign** (a third party's marketplace) | Redesign on a branch | Uncommitted, stalled Nov 19 | **3.3** |
| **Design feedback-loop service** | Sole author | Pilot code only | **2.8** |
| **First portfolio attempt** (Astro) | Sole author | Abandoned after 3 days, replaced | **2.5** |

## Portfolio site: 4.3

- **What:** a rebuild of eugene-merkulov.com as a hand-built static site, deployed on Cloudflare Pages.
- **Case studies:** Early, ROI4Presenter, Quanti, ONOFFLINE shop.
- **Quality checks:**
  - 17 check scripts;
  - comparisons against production;
  - SSIM-gated media;
  - 930 QA screenshots;
  - every claim traced to his candidate profile. A copy audit caught and removed a wrong homepage number.
- **Craft:** editorial serif display type, restrained palette, real product screenshots, proof-first cards. Senior quality.
- **Weakness:** not under git, so rollback relies on saved build folders.

## Dead Man's Hand: 4.0

- **The game:** his partner's Wild West poker game (Texas Hold'em plus a roguelike "hunt" mode). React, TypeScript, three.js; web and Android.
- **Eugene's role:** UX/UI contributor.
- **What he did:**
  - a 395-line UX audit with 106 screenshots;
  - a design-system layer: tokens, buttons, modals, keyboard and gamepad input;
  - the title screen;
  - a 3D hunt duel;
  - frame-by-frame teardowns of reference games.
- **Shipped:** 39 of his commits merged by the owner on Dec 14, 2026 (PRs #11–#15). Every visual change needs the owner's approval.
- **Claimed improvement, unverified:** cold start on 4G fell from 24.6 s to about 6 s.
- **Weakness:** no automated tests in the game. Parallel agent sessions on one repo caused git churn.

## GetBody: 4.0

- **What:** a Ukrainian-language fitness exercise library that Eugene co-founded with his partner.
  - 1,414 exercise pages, 204 articles, 25 programmes.
  - Ukrainian, English and Russian.
  - Static site with a CI release gate.
- **AI:**
  - Content skills for writing, translating and rewriting blog posts.
  - A quality skill with evals and a benchmark: 100% with the skill vs 90% ± 16% without.
- **Quality:** 89 tests.
- **Honest outcome:** live but early, with a small audience so far. A mobile-app MVP is planned, not started.
- **Weakness:** content was produced at scale without search traction; recent fixes are not deployed.

## Gmail cleanup agent: 4.6

- **What:** a personal tool, safe by design.
- **Workflow:** scan → Claude classifies → he reviews the decisions → dry run → one-sender pilot → real run → undo.
- **Guardrails:**
  - The mail scope cannot delete permanently.
  - Every email field is treated as untrusted input, which guards against prompt injection.
  - Senders he has written to are never touched.
  - Everything is labelled and logged so it can be undone.
  - 32 tests.
- **Results:** the primary inbox went from 2,322 to 285 messages, and was cleaned again twice.
- **Why it matters:** the clearest example of his safety-first agent design.

## Plan int: 3.8

- **What:** a Linear-style local task tracker for the studio.
- **Design:**
  - Merges agent-produced task files with a defined data contract.
  - Keeps human edits on re-import.
  - A pre-commit hook blocks private projects from the shared copy.
  - 20 unit tests, plus end-to-end and accessibility gates.
- **Weakness:** planning outruns execution; 1 of 75 tasks is done.

## iHelpWork redesign: 3.3

- **What:** a redesign of someone else's two-sided local-services marketplace (Next.js, Supabase).
  - 19 documented changes, each with a brief, rounds and before/after screenshots.
  - A 7-step "post a task" flow with three options.
- **Weakness:** never committed or handed back; many variants still "awaiting pick".

## Design feedback-loop service: 2.8

- **What:** a plan and Next.js dashboard for side-by-side review of a design PR against main.
- **Weakness:** stopped at the pilot; no evidence of use.

## YouTube content studio: a 3-month multi-agent experiment (Sep 25 – Dec 13, 2026)

**What:** a Claude + Codex video studio for faceless long-form channels.
- **Roles:** Claude produced; Codex researched, wrote scripts, engineered voices and generated images.
- **Shared state:** a handoff file, a journal and claims between the two agents.
- **Three studios, all his:**
  - the main studio, 1,347 commits;
  - a 2D/3D explainer studio, 299 of his commits on a base from his partner;
  - a one-day ambient split.

**Scale:**

| Measure | Value |
|---|---|
| Channel concepts tried | About 17: history (The Ending Atlas, Animated Maps), mythology, ambient (nature, focus, Pomodoro, 432 Hz), and mascot explainers (money, science "what if", disasters, military tech, space) |
| Finished narrated films | **About 50, roughly 580 minutes**, plus about 470 minutes of ambient finals |
| Largest single series | A 20-episode money series, 178.8 minutes, rendered in batches |
| Codex research subagents | 100 |
| Image-generation calls | About 770 |

**Gates in code:**
- **Brief approval:** across six films the owner made zero factual corrections.
- **Primary-source fact gate.**
- **Voice check:** every clause is checked by speech recognition; 191/191 clauses passed on one narrator.
- **Frame QA** and sweeps that catch whole classes of error.
- **Cost-accounted retrospectives.**

**Published:**
- **3 confirmed public uploads** on The Ending Atlas: Roman Republic, Alexander's successors, Scientific Frauds.
- Up to 6 videos on Animated Maps, totalling 288 views and 1 subscriber. They disappeared on Nov 5; the reason is unrecorded.
- A few more were saved as private.
- No channel analytics were ever imported.

**Research quality:** the strongest part.
- YouTube monetization policy research built on 14 official sources, with inference labelled.
- A data study of thumbnail text against titles (n=100).
- A voice-dataset feasibility study with a clear consent rule.
- Scored 4–5 of 5.

**Why so little was published:**
- Production capacity went into craft: 362 owner notes over 43 review rounds.
- Strategy kept expanding: 4 channels became 12.
- Publishing was a manual step that kept being deferred.
- The few uploads were never measured, so there was no signal to steer by.
- The project was archived on Dec 13, 2026.

**For employers, one line:** designed and ran a Claude + Codex multi-agent video studio (100 research agents; code-enforced fact, voice and QA gates) that produced about 50 finished long-form films in three months. The lesson he takes from it: publishing and measurement, not production, were the bottleneck.

**Assessment:** engineering 4.0, system 3.3, outcome 2.
