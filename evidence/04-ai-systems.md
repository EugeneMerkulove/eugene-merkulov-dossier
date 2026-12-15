# AI systems he built, scored

Every system below was built by Eugene **directing AI coding agents** (Claude Code and Codex). His part was the framing, architecture, rules, review and decisions. Agents wrote most of the code. Scores use the rubric in METHOD.md: Framing / Architecture / Reliability / Context engineering / Outcome / Craft, each 1–5.

## Scored systems

| System | What it does | F | A | R | C | O | Cr | Overall |
|---|---|---|---|---|---|---|---|---|
| **Early design-system agent** | Designs in the production site's code, opens PRs, never merges | 5 | 4 | 4 | 5 | 4* | 4 | **4.3** |
| **YouTube-studio engines** (HTML motion, TTS, QA) | Data-driven motion components with schemas, deterministic rendering, TTS checked by speech recognition | 4 | 5 | 4 | 5 | 3 | 3* | **4.0** |
| **Video Studio** (Early product films) | Code-first films; review notes become automated checks | 4 | 4 | 5 | 4 | 3 | 4* | **4.0** |
| **Researcher + writer blog pipeline** | Two agents with three human approvals: plan and cost, topic, each article plan | 4 | 4 | 4 | 4 | 4 | 3 | **3.8** |
| **Job-search engine** (his own tool) | Scraping, AI fit analysis, tailored letters, one model boundary, writing-preference memory | 4 | 4 | 4 | 4 | 4 | 3 | **3.8** |
| **Graphic Studio** | Blog image sets, one generation per slot, sign-off on each | 4 | 4 | 4 | 4 | 3 | 3 | **3.7** |
| **research-os** | Lead researcher (Opus) + 3 workers (Sonnet) + an evaluator that tries to fail the brief | 4 | 4 | 3 | 5 | 3 | 3 | **3.7** |
| **Shader engine** (motion graphics) | Seeded, byte-identical renders across browsers | 4 | 4 | 4 | 4 | 2 | 4 | **3.7** |
| **Website audit skills** | Raw audit → client-ready report (Word/PDF) | 4 | 3 | 3 | 4 | 3 | 4 | **3.5** |
| **Life-assistant prototype** | Telegram text + voice, safety gate before the model, audited memory, 1,661 tests | 4 | 5 | 3 | 4 | 2 | 3 | **3.5** |
| **TeamEarly review toolkit** | Reproducible prototype fixes and screenshots for the UX review | 4 | 3 | 4 | 3 | 2 | 4 | **3.3** |
| **YouTube content studio** (system level) | Claude + Codex studio: about 50 finished films, 100 research subagents, fact/voice/QA gates; 3 confirmed uploads | 3 | 4 | 4 | 5 | 2 | 3 | **3.5** |
| **YouTube research agents** (Codex, 100) | Policy, strategy, scripts with primary sources, packaging, voice feasibility | 4 | 3 | 4 | 4 | 3 | – | **3.6** |
| **designer-os** (June starting point) | 8 role agents for a design process | 4 | 3 | 2 | 3 | 3 | – | **3.0** |

\* rests on his own records, not externally checked.

## What the systems show, by skill

- **Context engineering (strongest).**
  - Rules written after incidents and kept in git.
  - One rulebook shared by Claude and Codex, with a handoff protocol.
  - Memory files that record "why" and "how to apply".
  - New lessons enter memory only after a human approves them.
- **Human-in-the-loop design.**
  - Approval gates at plan, topic and article level.
  - A QA agent that cannot sign its own work.
  - Review notes promoted to automated checks.
  - A design agent that may open PRs but never merge.
- **Guardrails.**
  - Shell-command guard hooks that block git-history destruction, hook bypass and secret files.
  - Hooks that lock company context from agent edits.
  - A single model-call boundary in his job-search tool.
  - A safety gate in front of the model in the life-assistant prototype.
- **Multi-agent orchestration.**
  - Lead, workers and adversarial evaluator.
  - A two-agent researcher and writer with measured run data: 12 dispatches, 82 minutes, 4 drafts.
  - Parallel Claude and Codex sessions with explicit claims.
- **Multimodal pipelines.**
  - Image generation with per-slot review.
  - TTS narration with model files pinned by hash.
  - Speech recognition used to align and verify audio.
  - Deterministic motion rendering.
- **Model routing.** He switches between Codex and Claude per task, uses a provider gateway, and runs two accounts to manage rate limits.
- **Evals (weakest).** Only the design agent's 18 behaviour probes were ever scored, on one day. Golden sets in research-os and the life assistant were never scored.

## Third-party code he integrated (not his)

- A voxel video engine and a base video pipeline from his studio partner.
- A 2D animation kit received from a third party.
- Upstream TTS and speech-recognition projects.
- Public skill packs: Matt Pocock's skills, taste-skill, Impeccable.

These are listed so that nobody credits him with authoring them.
