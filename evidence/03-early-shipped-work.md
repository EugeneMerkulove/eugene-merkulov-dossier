# What shipped at Early (Aug–Dec 2026)

In his last months at Early, Eugene ran design for the company's production marketing website (Astro) through his own AI agent pipeline. Status comes from local changelogs and git reflogs. GitHub itself was not checked.

## Website pages and sections

| Work | Dates | Pull request | Status |
|---|---|---|---|
| Design-system foundations: fonts (Inter / JetBrains Mono), fallbacks that don't shift layout, tokens, type roles, class grammar ("frozen class debt 83 → 11"), one shared hero for five page heads | Sep 9–21 | 42 foundations entries (#430–#479) | **Merged** (changelog) |
| Home sections and announcement bar | Oct 20–21 | #558 | **Merged** |
| Release Guard page, variant D (four stage cards in orbit) | Oct 21 | #560 | **Merged** (v1.41.0, Oct 22) |
| Home redesign: case cards with type badges, For Teams index, PHP2Shell block | Oct 26 – Nov 2 | #598 | **Merged** (v1.47.0, Nov 3) |
| Why Early page: head, work list, research graphs redrawn, white-paper form | Oct 28 – Nov 2 | #601 | **Merged** (v1.47.0) |
| Comparison page vs AI code review | Oct 29–30 | #606 | **Merged** (v1.47.0) |
| Release Guard page, second version | Oct 29 – Nov 4 | #605 | Not merged; replaced by #613 |
| Release Guard pilot page | Nov 1 | #607 | Submitted; merge unverified |
| Three For Teams pages (quality teams, engineering leaders, developers) | Nov 1–5 | #608 | In review; merge unverified |
| Release Guard page, third version (2×2 stage cards) | Nov 7 | #613 | Submitted; merge unverified |
| Why Early head, three concepts | Nov 8 | #614 | Submitted; merge unverified |

**Process for every PR:**
1. Options, then the owner's choice.
2. Measured design rounds.
3. A 61-item pre-PR checklist.
4. An engineering check.
5. Pixel comparisons across all 25 routes that share the page head.

**Volume:** at least 281 of his commits in readable branch logs (a lower bound, because some logs are offloaded), plus 861 design-record commits in his design-agent repo.

**Weaknesses:**
- Stacking PRs on top of each other caused rework.
- The last five PRs have no confirmed merge in the evidence.

## Design-system agent (the tool behind the pages)

- **What it does:** a Claude Code agent that designs in the site's real code and opens PRs. It is **never allowed to merge**.
- **How it works:**
  - concept and production modes;
  - a fixed order of trust between sources;
  - 6 skills;
  - 41 memory files in version control, each rule tied to the incident that caused it. Example: "never change copy without approval" was added after a draft invented a product claim.
  - 186 tests and 1,349 frozen design values.
- **Commits:** about 861, Aug 24 – Nov 5, all his.
- **Assessment:** 4.3 of 5 (evidence/04).

## White paper redesign

- **What:** a print redesign of Early's 4-page "Release Confidence" research brief. The CEO wrote the content; Eugene did the design only.
- **Process:** variants A–F over 17 review rounds; final variant F, Oct 6–10, 2026.
- **Guardrails:** content is hash-locked; all 142 chart strings are checked automatically on every build; colours meet WCAG AA.
- **Output:** the PDF exists. Whether it was published is unverified. The Why Early page gained a white-paper form block (#601).
- **Assessment:** 4.3.

## Blog visuals (Graphic Studio)

- **What:** an AI image pipeline he built. Each article gets a brief, one image generation per slot, single-slot regeneration, a typography check and a final review.
- **Output:** 46 visual slots for 16 articles per his audit, shipped to the site in PR #287 (Sep 2026).
- **Caveats:**
  - Eugene signed off the images himself as the studio's owner; this was not a separate company approval.
  - An independent recount found 37 newly briefed slots plus reused ones.

## Product films (Video Studio)

- **What:** code-first video with TTS narration and checks on every frame.
- **Review loop:** each review note is tied to a render hash and an error class, and recurring classes become automated checks.
- **Output:** one Release Guard film, 8 versions in about 8 hours, shown to the CEO. Not published.

## TeamEarly UX review (Nov 29 – Dec 12)

- **What:** a UX audit of Early's "AI employees" plugin for non-technical marketers.
- **Contents:**
  - a proposed value loop: task → draft → review with a lesson → accepted work;
  - a redesigned dashboard;
  - 17 recommendations with 8 mockups;
  - automated behaviour checks (32 plus 7 screens);
  - an 8-minute narrated walkthrough.
- **Delivered:** to Early's founder in five versions, the last on Dec 12. The outcome is not recorded in the evidence.

## Earlier Early work (2025)

- Web platform, VS Code extension UX and agent workflow log: see evidence/02.
- Website design in Figma, reviewed by Early's CTO in Aug 2025 ("It looks like what we need": TESTIMONIALS.md).
