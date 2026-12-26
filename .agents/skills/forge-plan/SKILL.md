---
name: forge-plan
description: >-
  Master project plan, phase tracker, workflow rules, model guide, and case
  study blueprint for Forge (a "learn how to learn" product built code-first
  without Figma). Use whenever the user asks what phase they are on, what comes
  next, phase rules/inputs/outputs/exit criteria, model selection per phase,
  repo/versioning conventions, case study structure or metrics, or updates to
  the Forge workflow plan.
---

# Forge Project Plan & Workflow Runbook

**Product Goal:** Build an app that helps people *learn how to learn* (meta-learning).  
**Case Study Dual Focus:**
1. Turning a **vague, ambiguous topic** into a **tangible, testable surface**.
2. Shipping a **functional code prototype without Figma** using AI agents, validated through moderated and public stranger testing.

---

## 1. Live Status Check Procedure

Whenever the user asks *"what phase am I on?"*, *"what's next?"*, or *"remind me of the rules/outputs"*, inspect the workspace before answering:
1. Check which files exist in `docs/` (`01-research.md`, `02-product-flow.md`, `03-design-tokens.md`, `04-test-plan-v1.md`, `04-test-results-v1.md`, `04-test-results-public.md`, `05-decision-log.md`, `docs/assets/`) and `case-study/draft.md`.
2. Check Git tags (`git tag --list`) for milestones (`v1-prototype`, `v2-post-testing`, `v3-public`).
3. Reply concisely with:
   - **Current Phase / Status** (inferred from existing files/tags; clearly distinguish **In Progress** vs. **Ready to Start**—a new phase only begins when the user opens a fresh dedicated chat for it)
   - **Recommended Model & Effort Level** for this phase
   - **Inputs needed** from the user
   - **Rules & guardrails** for this phase
   - **Expected outputs & Exit Criteria**
   - **What’s next**

---

## 2. Repo Structure & Versioning

Keep one living app at the repo root. **Do not create `prototypes/v1/`, `prototypes/v2/` folders.** Use Git commits for everyday checkpoints and Git tags for milestone versions.

```text
Forge/
├── src/ (or app/)              # Single living prototype (Next.js or Vite + Tailwind + shadcn/ui)
├── docs/                       # External memory & phase handoffs
│   ├── 01-research.md
│   ├── 02-product-flow.md
│   ├── 03-design-tokens.md
│   ├── 04-test-plan-v1.md
│   ├── 04-test-results-v1.md
│   ├── 04-test-results-public.md
│   ├── 05-decision-log.md      # Running log: Phase | What changed | Why
│   └── assets/                 # Desktop + mobile screenshots per version (v1-*.png, v2-*.png)
├── case-study/
│   └── draft.md                # Living case study updated after each phase
└── .agents/skills/
    ├── forge-plan/SKILL.md     # Master workflow & phase runbook
    └── forge-design-system/SKILL.md  # Created in Phase 5 (ongoing design system rules)
```

---

## 3. Overall Cross-Cutting Rules

- **One Fresh Chat per Phase + One Living Case Study Chat:** **A new phase officially starts only when the user opens a new dedicated chat for that phase.** Never paste long `.md` files into chat; reference file paths directly. Use `/compact` if any chat gets heavy.
- **Critical Partner Rule:** Never act as a yes-man. Actively surface blind spots, untested assumptions, leading test questions, or places where the concept is still too abstract.
- **Incremental Build & Commit Rule:** Build one flow or screen at a time → verify → commit. Avoid giant "build everything at once" edits.
- **Privacy & Anonymization:** Never commit tester names, emails, or PII into `docs/` or GitHub. Label participants `P1`, `P2`, etc., and keep stranger feedback anonymous.
- **Change & Plan Sync Rule:**
  - *Product/content change* (e.g., updating a flow or insight mid-phase): Edit the relevant `docs/0X-*.md` in place and add a 2-line entry to `docs/05-decision-log.md`. Do **not** edit `forge-plan`.
  - *Process/workflow change* (adding/removing a phase, changing output filenames/rules, or adding a new workspace skill): Update `.agents/skills/forge-plan/SKILL.md` immediately, add a 1-line entry to the Changelog below, and log the full "why" in `docs/05-decision-log.md`.
- **End-of-Phase Handoff Rule:** Whenever finalizing a phase's `.md` file, end the reply with two **live** copy-pasteable 2-line prompts grounded in that session's actual outputs and open questions:
  1. **Next Phase Chat starter prompt** (referencing the exact `.md` file path(s) to read)
  2. **Living Case Study Chat update prompt** (referencing the new `.md`, `docs/05-decision-log.md`, and any new screenshots/metrics)

---

## 4. Phase-by-Phase Execution Plan

> **Rule:** Mirror each phase's **Exit Criteria** as a checklist inside that phase's output `.md` file.

### Phase 1: Research Synthesis & Gap Check
- **Model:** **Gemini 4 Neon (High)** — deep synthesis and critical gap-finding.
- **Inputs:** User's primary & secondary research notes and initial insights.
- **Rules & Focus:**
  - Initialize local Git repo (`git init`) and `docs/` folder if not yet initialized.
  - Synthesize insights and **actively challenge gaps, biases, or unanswered questions** the user may have missed.
- **Outputs:** `docs/01-research.md`, initial `docs/05-decision-log.md`.
- **Exit Criteria:**
  - [ ] Core user pain points & research evidence captured clearly.
  - [ ] Explicit "Gaps & Unvalidated Assumptions" section reviewed by user.
  - [ ] Repo initialized and Phase 1 docs committed.

### Phase 2: Core Flow & Tangible Wedge
- **Model:** **Gemini 4 Neon (High)** — narrowing ambiguity into a sharp interaction model.
- **Inputs:** `docs/01-research.md`.
- **Rules & Focus:**
  - Back-and-forth exploration to turn "learn how to learn" into **one concrete, repeatable core loop**.
  - **Anti-Scope-Creep Guardrail:** v1 proves ONE loop end-to-end; move all other ideas to a *"Parked for Later"* section.
- **Outputs:** `docs/02-product-flow.md` (chosen wedge, rejected concepts, screen-by-screen flow, parked features).
- **Exit Criteria:**
  - [ ] Single core loop and user journey agreed (no sprawling LMS scope).
  - [ ] At least 1–2 rejected concepts documented (for case study contrast).
  - [ ] Success criteria for v1 usability testing defined.

### Phase 3: Lightweight Token Seed + Prototype v1
- **Model:** **Gemini 4 Neon (High)** for architecture & core loop build; **Medium** for quick visual/copy tweaks.
- **Inputs:** `docs/02-product-flow.md`.
- **Rules & Focus:**
  - **Default Stack:** Next.js (or Vite) + React + TypeScript + Tailwind + `shadcn/ui` (overriding CSS variables with custom tokens; use `taste-skill` anti-slop principles).
  - **Token Seed Only (Not Full Design System):** Override `shadcn/ui` CSS variables (semantic colors, typography scale, spacing, radii) and visual rules in `docs/03-design-tokens.md` + token CSS before building screens. Do not over-build custom design system docs yet—that happens in Phase 5 after user validation.
  - **No Auth / No DB for v1:** Use client state / `localStorage` so there is zero signup wall.
  - **Real-Browser Verification Gate:** Verify live app in a real browser on **desktop + mobile viewports** with zero console errors, clicking through the full core loop.
  - **Evidence Capture:** Save desktop + mobile screenshots to `docs/assets/v1-*.png` and log key decisions in `docs/05-decision-log.md`.
- **Outputs:** `docs/03-design-tokens.md`, working Prototype v1, `docs/assets/v1-*.png`, Git tag `v1-prototype`.
- **Exit Criteria:**
  - [ ] Token seed + rules created and used (no random hardcoded styling).
  - [ ] Full core loop works end-to-end on desktop & mobile with zero console errors.
  - [ ] Screenshots saved and Git tag `v1-prototype` created.

### Phase 4: Test Design & Research Analysis
- **Model:** **Gemini 4 Neon (Medium)** for drafting the test script; **High** for analyzing raw results & spotting missed patterns.
- **Inputs:** `docs/02-product-flow.md` + live Prototype v1 (then raw test notes + user's observed patterns).
- **Rules & Focus:**
  - Step A: Design moderated test script (5-second clarity prompt, unguided core-loop tasks, non-leading follow-ups, UMUX-Lite / clarity rating).
  - Step B: After user runs 5–6 sessions and shares notes/patterns, **flag subtle patterns, tester workarounds, or biases the user may have missed**, and prioritize fixes by impact.
  - Anonymize all participants (`P1`, `P2`, ...).
- **Outputs:** `docs/04-test-plan-v1.md` → `docs/04-test-results-v1.md`.
- **Exit Criteria:**
  - [ ] Raw findings synthesized with anonymized quotes & baseline metrics.
  - [ ] Top 3–5 prioritized v2 changes agreed and logged in `docs/05-decision-log.md`.

### Phase 5: Post-Test Iteration (v2) & Design System Crystallization
- **Model:** **Gemini 4 Neon (High)** for structural/flow pivots; **Medium** for isolated UI polish.
- **Inputs:** **Fresh chat** reading `docs/03-design-tokens.md`, `docs/04-test-results-v1.md`, and current repo code.
- **Rules & Focus:**
  - Implement validated UX/flow fixes from Round 1 testing.
  - Crystallize surviving Forge-specific UI patterns (on top of `shadcn/ui`) into clean, reusable token-backed components (`src/styles/tokens.css`, `src/components/ui/`).
  - Create `.agents/skills/forge-design-system/SKILL.md` pointing to your tokens/components and enforcing visual/token rules; from Phase 5 onward, treat the design system as **ongoing** and use `/forge-design-system` in all UI changes.
  - **Real-Browser Verification Gate:** Verify desktop + mobile viewports, zero console errors, full core loop.
  - Capture before/after screenshots (`docs/assets/v2-*.png`) and update `docs/05-decision-log.md`.
- **Outputs:** Updated app, crystallized components/tokens, `.agents/skills/forge-design-system/SKILL.md`, `docs/assets/v2-*.png`, Git tag `v2-post-testing`.
- **Exit Criteria:**
  - [ ] Every P0/P1 issue from `04-test-results-v1.md` addressed.
  - [ ] `.agents/skills/forge-design-system/SKILL.md` created and linked to live tokens/components.
  - [ ] Desktop + mobile verified in browser with zero console errors.
  - [ ] v2 screenshots saved and Git tag `v2-post-testing` created.

### Phase 6: Public Deployment & Stranger Testing
- **Model:** **Gemini 4 Neon (Medium)** for deploy & telemetry setup; **High** for analyzing stranger data.
- **Inputs:** Live v2 app, `docs/04-test-results-v1.md`, and `/forge-design-system`.
- **Rules & Focus:**
  - Add lightweight telemetry (core-loop completion, TTFV) and a zero-friction in-app feedback prompt (5-sec clarity or UMUX-Lite + optional 1-line comment) styled with `/forge-design-system`.
  - Deploy publicly (e.g., Vercel).
  - **Incognito Cold-Start Check:** Open the deployed URL in a fresh incognito window and verify a stranger with zero context understands what to do within 5 seconds before sharing the link.
  - Share for unmoderated stranger testing and synthesize metrics & qualitative feedback into `docs/04-test-results-public.md`.
- **Outputs:** Public live URL, `docs/04-test-results-public.md`, Git tag `v3-public`.
- **Exit Criteria:**
  - [ ] Public URL passes incognito cold-start check on desktop & mobile.
  - [ ] Anonymous telemetry / feedback capture verified end-to-end.
  - [ ] Stranger testing metrics logged in `docs/04-test-results-public.md`.

### Parallel Living Chat: Case Study Companion
- **Model:** **Gemini 4 Neon (Medium)** for incremental section updates; **High** for final narrative polish & tightening.
- **Inputs:** Completed `docs/0X-*.md`, `docs/05-decision-log.md`, and `docs/assets/*` after each phase.
- **Outputs:** `case-study/draft.md` updated incrementally so nothing is reconstructed from memory.

---

## 5. Case Study Blueprint & Target Metrics

### Structure (`case-study/draft.md`)
1. **TL;DR / Outcome Snapshot** (problem, live prototype, 2–3 headline metrics)
2. **The Ambiguity Problem** (why "learn how to learn" fails + research insights)
3. **From Abstract Insight to Tangible Surface** (rejected concepts vs. chosen core loop)
4. **The Figma-less, Agentic Workflow** (why code-first beat static mocks; token seed + rules as guardrails)
5. **Prototype v1 → Round 1 Testing & Key Pivots** (before/after screenshots + anonymized quotes)
6. **Public Deployment & Stranger Testing** (cold-start behavior, real-device data, public metrics)
7. **Systemizing What Worked** (crystallized tokens & reusable code components)
8. **Reflection & Tradeoffs** (honest pros/cons of Figma-less agentic design)

### Target Metrics to Track
- **Product / UX:** 5-second comprehension rate, core-loop completion rate, Time to First Value (TTFV), before-vs-after usability shift (`v1 → v2`), UMUX-Lite / clarity rating, return or save intent.
- **Process / Craft:** Insight-to-live-URL cycle time, iterations shipped, unique strangers tested (desktop vs. mobile), Lighthouse/a11y score, 100% token-backed styling.

---

## 6. Changelog
- `2026-12-26`: Created initial `forge-plan` skill covering Phases 1–6, Living Case Study chat, model recommendations, repo/Git conventions, and Plan Sync rules.
- `2026-12-26`: Added explicit Phase Start rule (a new phase starts only when a dedicated new chat is opened) and updated Status Check to distinguish "Ready to Start" vs. "In Progress".
- `2026-12-26`: Clarified Phase 3 as `shadcn/ui` token-seed theming only, added `.agents/skills/forge-design-system/SKILL.md` creation in Phase 5 (ongoing thereafter), and added new-skill registration to the Plan Sync Rule.
- `2026-12-26`: Fixed Phase 6 deploy-before-incognito order and linked `/forge-design-system` in Phase 6 inputs.
