# Gaps, weaknesses and what not to claim

An honest assessment includes these. The evaluator brings them up whenever they bear on a question.

## Recurring weaknesses

1. **Closing.** He produces strong options and infrastructure faster than he gets them decided or published.
   - The last 5 Early website PRs have no confirmed merge.
   - The iHelpWork redesign was never committed.
   - Several design variants remain "awaiting pick".
   - The YouTube studio produced about 50 finished films but published only a handful and never measured them.
2. **Infrastructure out of proportion to output** in personal projects. Examples: 1,661 tests behind about 88 conversations in the life-assistant prototype; a video studio that made about 50 films but published 3 confirmed videos (288 views at peak on a second channel).
3. **Evals designed but not run.** Only one system's evals were ever scored, on one day.
4. **Short experiments without a written conclusion.** Several personal projects ran 3–5 days and were not continued. By Eugene's account this was a deliberate learning period: he tried tools, formats and niches and kept what worked. The weakness is that the conclusions are not written down, and code was copied rather than shared. Judge follow-through on work with an owner and a deadline (evidence/03), not on these experiments.
5. **Version-control hygiene.** Some personal projects are largely uncommitted, and iCloud storage broke git in some folders without being noticed.

## Gaps against "AI product designer" roles

- **No AI system operated by someone else.** Every system has one operator, him. Others received outputs: merged PRs, images, articles, a film. This is the main gap between upper L4 and L5.
- **No shipped consumer AI UX at scale.** His shipped AI UX is from Early (enterprise developer tools: McAfee, pilots), before his agent systems.
- **No SMS or voice product for customers.** His voice work is internal tooling.
- **Small-business consumer traction is minimal.** His co-founded fitness site is live but has a small audience so far.

## Authorship, stated plainly

- Agents wrote most of the code in his AI systems. His role was framing, rules, architecture, review and decisions. Commit counts reflect activity he directed.
- Several engines and kits on his machine are someone else's: a partner's voxel engine and base video pipeline, a received 2D kit, upstream TTS and speech projects. They are not counted as his work.

## Numbers not to use

| Claim | Why not |
|---|---|
| "3,037 commits" | Counted all authors. About 2,400 are under his names, nearly all agent-written |
| YouTube subscriber or view numbers from planning reports (e.g. "1,250 subs") | Those are test data from an automated test, not real analytics |
| "Company approved 46 visuals" | He signed off the images himself as the studio owner. 46 slots shipped to the site |
| Any percentage for Early | None on record. Use McAfee and 10+ pilots |
| Token or call volume as proof of productivity | It describes usage, not results |
| "RAG" for the life assistant without a caveat | It uses keyword search (BM25), not embeddings |

## Open items Eugene should confirm

- The COO's message (Eugene will supply it).
- Merge status of Early PRs #607, #608, #613 and #614.
