---
name: precise-vocab
description: Translate vague user requests ("make it smooth", "feels off", "make it pop", "faster", "cleaner") into precise domain terms, propose one binary acceptance check, and confirm before building.
---

# Precise Vocabulary Manual

## How to use
1. Spot the vague phrase in the request.
2. Pick the domain from the index below and **read only that file** (two at most, if the phrase spans domains). Do not load the others.
3. Find the matching entry. If it says `ambiguous: Qn`, ask question n below. Don't guess.
4. Restate the request with the precise term, a concrete spec, and **one binary check** (pass/fail, observable by a tool, a measurement, or "user confirms against reference X").
5. When the entry was ambiguous or uses `e.g.` defaults, wait for a quick confirmation. Then build to the check.

## Number and source rules
- `e.g.` numbers are team-chosen examples. Say so, and let the user change them. Never present one as a standard.
- Distinguish requirements from attributed guidance. WCAG success criteria, RFC requirements, and published metric thresholds have their stated conformance level and scope; guidance from Nielsen, Bringhurst, McCabe, vendors, or a design system is attributed guidance, not a universal standard.
- Keep a source beside each standards claim, number, formula, and attribution. Check that it supports the specific claim.
- If no honest measurable check exists, write `check: user confirms against <named reference>`.
- No match in any file? Build the entry the same way: candidate terms, a spec, and a binary check. Ask if more than one candidate fits.

## Domain index
- UI motion & animation (easing, springs, jank, stagger, scroll) → [references/ui-motion.md](references/ui-motion.md)
- Layout & spacing (cramped, misaligned, responsive layout, overlap) → [references/layout-spacing.md](references/layout-spacing.md)
- Typography (readability, scale, tracking, figures, wrapping) → [references/typography.md](references/typography.md)
- Color & visual design (pop, dark mode, disabled, gradients, modern/premium) → [references/color-visual.md](references/color-visual.md)
- UX & interaction (feels off/broken, targets, accessible, intuitive, simpler) → [references/ux-interaction.md](references/ux-interaction.md)
- Copywriting & tone (AI-sounding, wordy, CTAs, plain language) → [references/copywriting.md](references/copywriting.md)
- Code quality & architecture (spaghetti, duplication, types, simpler code) → [references/code-quality.md](references/code-quality.md)
- Performance (faster, snappy, load, INP, bundle, backend) → [references/performance.md](references/performance.md)
- Reliability & ops (production-ready, robust, scalable, retries, deploys) → [references/reliability-ops.md](references/reliability-ops.md)
- Testing (add tests, flaky, slow, coverage, contracts) → [references/testing.md](references/testing.md)
- Data & SQL (slow query, pagination, migrations, mismatched numbers, bloat) → [references/data-sql.md](references/data-sql.md)
- APIs (errors, versioning, rate limits, idempotency, webhooks, CORS) → [references/apis.md](references/apis.md)
- Security (login, IDOR, XSS, SQLi, CSRF, SSRF, brute force) → [references/security.md](references/security.md)
- Audio & music (muddy, harsh, loudness, thin, punch, professional) → [references/audio.md](references/audio.md)
- Video, photo & image editing (jerky, grading, skin, sharpness, noise) → [references/video-photo.md](references/video-photo.md)
- Product, business & marketing (retention, PMF, CAC, positioning) → [references/product-marketing.md](references/product-marketing.md)
- AI & LLM (prompting, evaluation, context, tool use) → [references/ai-llm.md](references/ai-llm.md)
- Data visualization (chart choice, comparison, annotation, accessibility) → [references/data-viz.md](references/data-viz.md)
- Game feel (input response, movement, camera, feedback) → [references/game-feel.md](references/game-feel.md)
- Writing craft (voice, pacing, scene structure, prose) → [references/writing-craft.md](references/writing-craft.md)

## Disambiguation questions
1. **"Make it faster"**: initial load (LCP), click/typing response (INP), backend latency (p95), or batch throughput?
2. **"Make it pop"**: stronger luminance contrast, one focal accent on the CTA, or depth (elevation/shadow)?
3. **"Make it cleaner"**: fewer visible elements (progressive disclosure), more whitespace, fewer borders, or a strict alignment grid?
4. **"Hard to read"**: line too long/short, lines too tight, text too small, or low contrast?
5. **"Make it smooth"**: frame drops/jank while it moves, or the shape of the motion (easing/spring)?
6. **"Feels off"**: alignment/spacing, unclear hierarchy, motion timing, slow feedback, or wording? Can you point at the spot or a reference that feels right?
7. **"Clean up this code"**: local readability (nesting/duplication), module boundaries/coupling, or removing dead abstractions?
8. **"Add tests"**: pure-logic unit tests, real DB/API integration tests, or a critical-path E2E test?
9. **"Not loud / clear enough" (audio)**: overall loudness for a named platform, vocal presence, or dynamic punch? For platform selection, see Q30.
10. **"Growth / conversion is weak"**: acquisition, landing-page clarity, onboarding activation, or retention/NRR?
11. **"Feels broken / unresponsive"**: no visible feedback after you act, the page freezes or stutters, or something actually errors? Steps to reproduce?
12. **"Make it responsive"**: layout that adapts to screen size, or UI that reacts faster to input?
13. **"X and Y fight each other"** (UI): both look equally important, one draws over/under the other, or they overlap in the layout?
14. **"Sounds thin"**: lacking low-mid body, lacking low end, or too narrow in stereo?
15. **"Numbers don't match"**: which numbers, compared with what source, and since when? (Late data, timezone cutoff, a double-loaded rerun, a changed metric definition, or a backfill?)
16. **"Make it scalable"**: more users/traffic (target RPS), more data volume, or more engineers working on it?
17. **"Modern / sleek / premium"**: which existing product looks the way you want?
18. **"Make it simpler"**: fewer steps to finish a task, fewer choices on screen, or less code and fewer concepts?
19. **"Scroll feels jarring"**: it stutters, the speed feels hijacked, or jumps land in the wrong place?
20. **"Video looks jerky"**: too sharp/strobing (shutter), uneven cadence on pans (judder), or skipped frames during playback?
21. **"Make it robust"**: which failures worry you: a dependency down, bad input, traffic spikes, or crashes mid-write?
22. **"The AI is dumb"**: is it misunderstanding instructions, missing facts or context, reasoning incorrectly, or failing to use a tool?
23. **"Make it smarter"**: do you need better factual accuracy, instruction following, domain knowledge, or output style?
24. **"Make the chart clearer"**: what should readers compare: magnitude, rank, distribution, composition, relationship, or change over time?
25. **"Floaty"** (game feel): low gravity, slow acceleration, weak air control, or delayed input?
26. **"This feels flat"** (writing): voice, emotional arc, sentence rhythm, or lack of conflict?
27. **"That doesn't land"** (writing): the argument's conclusion, a scene payoff, or an emotional beat?
28. **"Make login secure"**: password/MFA, passkeys, session handling, or API authentication?
29. **"Encrypt it"**: in transit, at rest, or end-to-end?
30. **"Make it louder"** (audio): music streaming, podcast, broadcast, or local playback?
31. **"Pagination feels inconsistent"**: should pages reflect a changing live collection or a stable snapshot?
32. **"Keep the API compatible"**: which client versions must remain supported, and until when?
