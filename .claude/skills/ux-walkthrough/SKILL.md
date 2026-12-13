---
name: ux-walkthrough
description: Run a persona-based UX walkthrough **from the codebase** — reading the actual source files for a feature, page, or area of any project and citing `file:line` for every finding. Use when the audit target is a repo, feature, screen, component, or flow the assistant can open and read. Personas resolve from the user's prompt, a saved persona pack in `references/personas/`, or persona docs discovered in the repo — and new personas can be saved as a pack for reuse. Produces a structured Markdown report at `docs/UX-WALKTHROUGH-<NAME>-<MMM-YYYY>.md`, and on request a styled, self-contained HTML export (same name, `.html`) with visuals tied to findings, with an At-a-glance summary, per-persona findings with file:line citations, severity-tagged issues (Critical/Important/Polish) grounded in named UX principles, a cross-persona status matrix, persona scorecards, and a prioritised P0/P1/P2 fix list with effort estimates (XS/S/M/L). Use whenever the user asks for a UX walkthrough, UX audit, UX review, design review, persona audit, "review the UX of X", "audit the [feature/page] from a UX perspective", wants to evaluate UX quality, or asks for a structured prioritised list of UX improvements — even when they don't explicitly say "audit" or "walkthrough". Scales to the request: also fires on quick, single-flow looks — "take a quick look at this screen", "any UX issues with X?", "give this flow a once-over", or a review of a rough prototype or spike — which run as a lightweight pass with no personas and no scorecards. Also triggers on the dimension lenses it carries: a "cognitive load" / "cognitive load audit" check, a "first-time user" / FTU review of a screen, a "trust" / "trust and safety" / "dark patterns" review of a high-stakes flow, or any request to "count the decisions / jargon / concepts" on a screen. Also surface proactively as a follow-up when reviewing a freshly-shipped feature for soundness before announcement, or when the user is stuck deciding what to fix next on a finished feature. **Do NOT use when the only material is images** — a screenshot, a folder of captured screens, or a Figma frame link with no readable source; a screenshot-based heuristic audit is a different job. When both exist (a repo AND screenshots of it), this skill is correct — the code is the stronger evidence, and the screenshots become the visuals in the HTML export.
---

# UX Walkthrough

## Am I the right skill? (check before step 1)

The discriminator is **the evidence available**, never the words the user used. "Audit", "UX review", and "design review" are used for both codebase walkthroughs and screenshot-based heuristic audits, so the phrasing tells you nothing.

| What the user has given you | Verdict |
|---|---|
| A repo, feature, page, component, or flow you can open and read | **This skill.** Continue. |
| Only images — screenshot file/folder, pasted screen, Figma frame URL, no readable source | **Not this skill.** Hand off to a screenshot-based audit skill if one is installed; otherwise say plainly that findings won't carry `file:line` citations and ask whether to proceed anyway. |
| Both a repo and screenshots of it | **This skill.** Code is the stronger evidence; the screenshots become the annotated visuals in the HTML export (step 10b). |
| A live URL for a product with no source you can read | **Not this skill.** Capture the screens first, then run a screenshot-based audit. |

A walkthrough without `file:line` citations is the exact failure mode this skill exists to prevent — don't run a degraded version of it from pictures.

---

Produces a structured persona-based UX walkthrough report for any project. The format was established on GigHub (`docs/UX-AUDIT-REPORT-2026.md`, May 2026), where it generated 12 actionable items across P0/P1/P2 that all closed cleanly in four commits and three review sessions, raising the overall score from 6.5 → 7.5 over two months.

## Why this format pays off

Each element earns its place in the structure:

- **Persona-grounded.** Findings are framed through a real user's mental model. Stops vague "this looks off" feedback that has no fix.
- **Citation-driven.** Every Critical and Important issue cites `FileName.tsx` line ~N. Findings without a citation get cut. Fixes become unambiguous.
- **Principle-grounded.** Findings name the heuristic or law they violate (see `references/ux-principle.md`), so severity debates resolve against shared vocabulary instead of taste.
- **Severity and Effort separated.** Severity (Critical / Important / Polish) describes user pain. Effort (XS / S / M / L) describes implementation cost. Priority (P0 / P1 / P2) is the cross of the two — never assigned by gut feel.
- **Status matrix at the end.** A single table captures "what's working / what's partial / what's missing". Walkthrough-to-walkthrough comparison becomes trivial.

If a section doesn't help one of those five jobs, cut it.

**Quick weight knowingly trades two of the five** — persona grounding and the status matrix — for speed. That's the cost of a ten-minute pass, and it's why a Quick run isn't a baseline. The other three (citations, principles, severity/effort separation) are never traded, at any weight.

## Walkthrough weight (pick this before step 1)

Not every request wants a full audit. A ten-minute look at one flow shouldn't produce persona scorecards and a status matrix — that's the kind of ceremony that stops a useful tool getting used.

**Weight and persona are independent.** Weight comes from the *scope* (one flow vs the whole app) and decides which sections get produced. The persona comes from the *prompt or the pack* and decides whose eyes you look through. "Quick pass on the new checkout journey as Priya" is a coherent request, not a contradiction.

Pick the weight from the scope, state it in one line at the start ("Running this as a Quick pass — findings and a fix list, no scorecards"), and put it in the report header.

| Weight | Use when | Sections produced | Personas |
|---|---|---|---|
| **Quick** | One flow, one screen, "take a look at X", a code prototype or spike | At a glance · Findings · Prioritised Fix List | **None required** — a named lens is enough ("first-time visitor", "mobile user"). But if the user *names* a persona, use it: see step 1. |
| **Standard** | A feature or area (the default when unsure) | The above + What's working + Dimension Audit | 1–2, from the pack or the prompt |
| **Full** | Whole app, or a scored re-audit against a previous report | Every section in steps 5–9 | All relevant, with scorecards + status matrix |

**Constant at every weight** — this is what makes a report trustworthy, and none of it is what makes a report long:

- `Where` (`file:line`) on every Critical and Important finding
- Severity assigned honestly, and separated from effort
- The self-review pass (step 9b)
- The observed-session line, if a browser was used
- No speculation — if you didn't open it, you don't claim it

**Quick weight explicitly drops:** persona resolution, scorecards, status matrix, Visual Aesthetics, Dimension Audit, Implementation notes, Out of scope forwarding, and score continuity.

**A Quick run is not a baseline.** It doesn't produce an overall score, doesn't set an "up from" number, and a later Standard or Full run must not treat it as the previous report. Mixing weights into one continuity chain turns the score history into noise. Mark it in the header so a cold reader knows.

If the user asks for something Quick doesn't cover ("what's the score?", "how does this compare to May?"), that's a signal to escalate to Standard or Full — say so and re-run rather than half-filling a Quick report.

## Workflow

### 1. Resolve the personas

**A named persona always wins, at any weight.** If the user names one — "walk the new booking journey as Jamie", "review this as Priya" — use it, pull its mission quote and context from the pack, and frame every finding through it. Weight controls the *report shape*; the persona controls the *lens*. They're independent axes.

**At Quick weight with no persona named,** skip the resolution ladder below. Use the most obvious lens for the surface ("first-time visitor" for a signup flow, "mobile user" for a mobile-specific screen) and say which you picked. Don't ask the user to choose personas for a quick look — that's the friction the tiering exists to remove.

A Quick run through one named persona's eyes is a normal, useful thing: light report, real lens.

At Standard and Full weight, work through this order and stop at the first hit:

1. **Personas in the user's prompt.** If the user describes or names personas (or says "as a first-time visitor…"), use those. A persona needs at minimum: a name/role, a one-line mission statement (quote it verbatim as the section anchor), and the context that shapes their judgement (device, time pressure, what they fall back to when the UI fails them).
2. **A saved persona pack.** Check `references/personas/<project>.md` in this skill's directory, matching the repo/project name (e.g. `personas/checkout.md` for a `checkout` repo; see `personas/example.md` for the format). Packs define mission statements verbatim plus primary surfaces and worst cases.
3. **Personas documented in the repo.** Look for `docs/research/`, `docs/personas*`, `.cursor/rules/project-context.mdc`, and persona sections in the project's `CLAUDE.md`. If found, extract name, mission quote, and context.
4. **Ask.** If none of the above produce personas, ask the user: provide one inline, point at a file, or approve 2-3 provisional personas you draft from the product context. Don't run a walkthrough with personas the user hasn't seen.

When personas come from sources 1, 3, or 4, offer once at the end of the walkthrough: "Want me to save these as `references/personas/<project>.md` so future walkthroughs pick them up automatically?" When a pack exists but the user names a subset ("just Jamie's mobile experience"), audit that subset and mark the others out of scope in the executive summary.

**Don't invent personas mid-walkthrough.** If a surface needs a persona that doesn't exist yet, ask whether to add them to the pack permanently or one-off for this walkthrough.

### 2. Identify the walkthrough surface

- If the user names a feature, page, or **journey** ("audit the checkout flow", "walk the new onboarding journey"), the surface is that area's files — every screen the journey touches from entry to completion, including the states between them (loading, empty, error, confirmation). A journey is a path, not a page: miss the transitions and you miss most of the findings.
- **A new journey usually deserves Standard, not Quick**, even though it's one flow. It's unreviewed, so the Dimension Audit (cognitive load counts, first-time-user checks) earns its keep. Use Quick for a *re-look* at something already reviewed.
- If they say "do a full UX walkthrough", the surface is the primary persona-touching screens — derive these from the persona pack's "primary surface" entries (for GigHub: My Gigs, Offers, Groups, Share flow, Job Board, Notifications).
- Ask one clarifying question only if the surface is genuinely ambiguous. Otherwise infer and proceed — interrupting for clarification costs more than getting it right on a second pass.

### 3. Read project context (silently)

Always read these first. Don't echo their contents to the user.

- **Previous reports — read them for two different things, and pick the baseline by scope.** Check both filename patterns: `docs/UX-WALKTHROUGH-*.md` (current) and `docs/UX-AUDIT-*.md` (legacy, pre-Aug 2026 — still valid, don't rename them).

  **(a) The baseline, matched to this walkthrough's scope.** Do *not* just take the most recent file. A project accumulates feature reports and whole-app reports, and they are different chains:
  - Auditing a **feature** → baseline is the previous report *of that feature*. If there isn't one, this is that feature's first walkthrough: say so, and cite the app-wide score as context, not as an "up from" number.
  - Auditing the **whole app** → baseline is the previous whole-app report. Ignore feature reports for scoring.
  - **Skip any report whose header says `Weight: Quick`** — Quick runs aren't baselines and carry no score.

  **(b) Findings already closed as by-design.** Read every previous report's rejected findings before you draft (see "Findings the user has rejected", below). A rejection that isn't carried forward gets re-raised on every future run, and each one costs the reader the same five minutes to reject again.
- The project's `CLAUDE.md` — design principles, tokens, conventions.
- `docs/ARCHITECTURE.md` (or equivalent) if touching an unfamiliar area.
- `references/ux-principle.md` — the heuristics/laws vocabulary used to ground findings.
- `references/dimensions.md` — the FTU/COG/TRUST vocabulary (counts and high-stakes checks) used to ground findings.
- The persona pack (or user-provided personas) from step 1 — mission statements verbatim.

### 4. Read every file in the surface

This is non-negotiable. The walkthrough's authority comes from grounding — if you haven't opened the file, you cannot cite it. Speculation hidden in confident prose is the failure mode this skill exists to prevent.

Take notes as you read. Don't try to compress findings from memory at the end.

`references/audit-checklist.md` lists patterns to scan for, organised per persona and per surface. It ships calibrated to one example product; use its categories as prompts and `references/ux-principle.md` as the scan vocabulary, then recalibrate it to your own product as findings accumulate.

#### Before you write a finding, check two things

**1. Verify absences and negatives.** Findings of the form "there's no X", "this is hidden on mobile", "this control has no label" are claims about code you *haven't* found. Grep for it before asserting it. A `hidden sm:` class is not a finding if a mobile alternative exists elsewhere; a role-less element is not a finding until you've opened the component that renders it. Three of the most confident-looking findings in a typical pass evaporate on this check.

**2. Check intent before calling something a mistake.** This is the one that actually bites. Any finding asserting that something is *wrong* — an inconsistency, an omission, an asymmetry between two adjacent behaviours — is a claim about the author's intent, and code reads identically whether a decision was deliberate or accidental. Reading it harder will never tell you which.

Before flagging, spend one command finding out:
- `git log -S'<the exact condition or class>' --oneline -- <file>` — the commit that introduced it, usually with a ticket ID
- the project's plan or ticket docs (`docs/plans/`, a ticket referenced in the commit subject)
- a previous report's **Closed as by-design** entries (see step 3)

If the history shows intent, don't raise it — or raise it as a *question* in Out of scope. If you genuinely can't establish intent, write "appears unintentional" and say what you checked. Never assert drift you haven't tested for.

The tell that you need this check: the finding's strength comes from an *inconsistency* ("X does this but Y doesn't"). Consistency arguments are exactly where deliberate decisions look like bugs.

Before reading each screen, pick the lens that fits its type — the **"Which principle to lead with, by screen type"** table in `references/ux-principle.md` maps screen types (onboarding, empty state, decision point, destructive action, post-action confirmation, mobile width) to the principles and dimension codes that catch their characteristic failures. Choosing the lens first stops you pattern-matching whatever you happened to notice.

### 4b. Observe it running (when you can)

**Optional at every weight, and skipped without ceremony when it doesn't apply.** Run it when the app starts and the surface is reachable **logged out** — public pages, first-run flows, code prototypes, previews. If the surface needs a session, or the app won't start, say so in one line and continue from code alone. A code-only walkthrough is the normal case, not a degraded one.

Read `references/browser-capture.md` and follow it. In short: drive the journey with the Playwright MCP in a clean context (no session — an FTU check in a logged-in browser is worthless), capture at 375 and 1280, and read the accessibility tree at each meaningful state.

What this earns you, none of which a code read can supply:
- **Keyboard reachability and tab order** — invisible in code review, invisible in a screenshot
- **Accessible names, heading structure, focus visibility, target size** — currently deferred to a manual pass
- **Measured COG counts** instead of estimates
- **Console errors and failed requests** that look fine on screen
- **Screenshots that are correctly framed by construction**, feeding step 10b

**Read-only, even logged out.** Don't submit public forms — they reach real inboxes and real databases. Capture the form, its validation, and its button copy instead; that's where the findings are. Deliberately submitting *invalid* input to see error states is usually fine, once you've checked it doesn't send.

**Boundary:** this is the accessibility subset that's also a usability problem. Full WCAG conformance is the `a11y-audit` skill's job — if this pass turns up more than two or three accessibility issues, recommend it rather than expanding scope here.

### 5. Structure findings per persona

**At Quick weight there are no persona sections.** Findings go in one flat list under the named lens, using the same `Where / Impact / Fix` shape and the same `C` / `I` / `P` numbering. Everything below about the finding shape still applies — it's the grouping that's dropped, not the rigour.

At Standard and Full weight, for each persona section:
- **Mission quote** — verbatim from the persona pack or the user's prompt
- **What's working** — 3-6 bullets, concrete and specific. Name components and patterns, not feelings. ("Coverage badges on cards" beats "feels organised".)
- **Critical Issues (C1, C2, …)** — issues that block the persona's primary job or directly contradict the persona's documented context (e.g. a mobile-hidden control for a persona who is "always on mobile"). Each entry uses this shape:
  - **Where:** `FileName.tsx` — line ~N. Use `path/to/File.tsx:NNN` when path disambiguates.
  - **Observed:** *(only if step 4b ran)* `URL` at `{viewport}`, logged out — what actually happened. All three parts, or omit the line. Never write this for something you didn't observe.
  - **Impact:** what the user actually experiences. Concrete and behavioural, not abstract. Where a named heuristic or law applies, cite it in italics at the end of the Impact line — see `references/ux-principle.md` for the vocabulary and citation format. At most one principle per finding; persona impact, not the principle, sets severity.
  - **Fix:** the minimal change that resolves it. Name the exact prop / class / handler when possible.
- **Important Issues (I1, I2, …)** — friction, not blocking. Same shape.

### 6. Cross-persona sections

**Weight gate:** skip this whole step at Quick. At Standard, produce the Dimension Audit only. At Full, produce all four.

After the persona sections:
- **Dimension Audit** — cross-cutting FTU/COG/TRUST checks grounded in `references/dimensions.md`. Build the per-screen COG count table first (decisions / completion paths / new concepts / body words per screen, flagged against the thresholds) — it's the section's anchor and every number cites a screen and a line. Then FTU findings, then TRUST findings. **Only run TRUST when a high-stakes action (destructive / irreversible / financial / publishing) is in scope** — otherwise keep the heading with the line "No high-stakes actions in scope". Tag each finding with its code (`[COG.1]`), and cite a dimension *or* a principle per finding, never both. Flagged dimension findings flow into the Prioritised Fix List and scorecards like any other finding — don't keep a parallel backlog.
- **Visual Aesthetics & System Design** — "What's excellent" (3-5 bullets pointing at specific patterns that should propagate) and "Polish Opportunities" (P1, P2, P3, …). Polish entries use a shorter shape: `**Pn — Title** \n Description \n Fix.`
- **Cross-Persona Status Matrix** — table with `Scenario | Status (✅ / ⚠️ / ❌) | Notes`. Aim for 8-12 rows covering the primary user journeys.
- **Persona Scorecards** — table with `Persona | Score (n/10) | Primary Driver`. Overall = average rounded to nearest 0.5. Primary Driver is one sentence naming what's holding the score back or driving it up.

### 7. Prioritised Fix List

**All weights produce this** — it's the section people act on. At Quick, one table is fine if everything lands in the same bucket.

Three small tables: P0 (this week), P1 (next sprint), P2 (polish). Each row: `# | Issue | File | Effort`.

- Issue is `Cn / In / Pn: short title`.
- File is the primary file the fix touches.
- **Effort** uses real-anchored buckets (examples below are from the GigHub May 2026 close-out — calibrate to fixes that actually shipped in the project where possible):
  - **XS** — a one-line className or prop change. Example: hover lift (`hover:-translate-y-0.5` added to one line of `GigCard.tsx`).
  - **S** — single file, fewer than ~30 lines changed, no new logic. Example: a tooltip swap, a stagger wrap on a grid component.
  - **M** — introduces a new pure helper, or wires across multiple files. Example: a conflict badge (`findConflictingGigIds` + 5-file wire-up).
  - **L** — introduces a new component, new hook, new data-access rule, or schema change. **Don't use L without flagging** — at L scope, the fix usually deserves its own ticket and a planning pass, not a fix-list line.

### 8. Implementation notes

**Weight gate:** Standard and Full only. Skip at Quick.

After the fix list, add a single combined section that maps every fix to its implementation approach. Two-column table:

```markdown
## Implementation notes
| # | Test approach | Paper sync? |
|---|---|---|
| 1 | TDD — pure helper `findConflictingGigIds` (3-4 unit test cases) | No (logic only) |
| 2 | No test — purely visual className swap | Yes — `/push-to-paper` after fix |
| 3 | No test — tooltip vs paragraph swap | Yes |
```

- **Test approach.** "TDD — `helperName(args)` (N cases in the project's test runner — vitest on GigHub)" when the fix introduces or extracts a pure function (date math, sorting, lookup, formatting, predicate). "No test" when it's a className tweak, tooltip swap, layout reorder, or other purely visual change. Don't force tests onto visual changes — render assertions on animation classes are brittle.
- **Paper sync?** Only for projects with a design-tool sync workflow (GigHub uses `/push-to-paper`). "Yes" when the fix changes layout, hierarchy, or visual presentation; "No" when it's pure logic. If the project has no design-sync workflow, replace this column with "Design review?" or drop it.

### 9. Out of scope (forwarded)

**Weight gate:** Standard and Full only. At Quick, mention anything notable in the end-of-turn summary instead of building a section for it.

Sometimes during a walkthrough you find things that aren't UX issues but should not be forgotten. Add a short section at the end:

```markdown
## Out of scope (forwarded)
- {Finding} — Roadmap (feature gap, not a bug)
- {Finding} — Performance (refer to the project's perf workflow)
- {Finding} — Security (refer to the project's security review)
- {Finding} — Architectural — needs a planning doc, not a fix-list line
```

This keeps the persona and visual sections clean and surfaces things that need a different workflow.

### 9b. Self-review before writing

**Required at every weight — including Quick.** A short report is not an excuse for a loose one; if anything, the checks are faster when there's less to check.

 After drafting the findings but *before* writing the doc, re-read your own output once against these five checks. This is a distinct pass — not something to fold into drafting. Fixing a finding is cheap now and expensive after the report has been read.

1. **Citation integrity.** Does every Critical and Important issue have a `file:line` you actually opened? A remembered path is not a citation. Anything you can't point at gets cut or demoted to a question in "Out of scope" — never dressed up in confident prose.
2. **Severity calibration.** Is every Critical genuinely blocking the persona's primary job, or contradicting their documented context? The common failure is inflating polish to Important. Walk the Criticals and ask: would this persona actually abandon the task? If not, demote. A report where everything is Critical gets ignored.
3. **Effort honesty.** Does each XS/S/M/L match the fix as written? An "XS" that needs a new prop threaded through three components is an M. Check any L is flagged for its own ticket per step 7.
4. **Chat-context leakage.** Does any line reference *this conversation* rather than the walkthrough itself? "The files we looked at", "as discussed", "the other issue you mentioned", counts that only parse if you followed the session. Strip them. The report is a standalone artifact that someone opens cold in three months.
5. **Fix specificity.** Could a developer act on each Fix line without asking what you meant? "Improve the empty state" fails. "Replace the bare `<p>No results</p>` in `ResultsList.tsx:88` with the `EmptyState` component and a 'Broaden your filters' CTA" passes. If you genuinely don't know the fix, say so — "needs a design pass, three options worth testing" is honest and useful; a vague instruction is neither.

Fix the findings, then write the doc. If a check fails on more than a third of the findings, that's a signal you drafted from memory rather than notes — go back to the files.

### 10. Write the doc

Save to `docs/UX-WALKTHROUGH-<NAME>-<MMM-YYYY>.md` (e.g. `UX-WALKTHROUGH-CHECKOUT-AUG-2026.md`). For a whole-app walkthrough, use `UX-WALKTHROUGH-REPORT-<MMM-YYYY>.md`.

**If a project has existing `UX-AUDIT-*.md` reports**, that was this skill's prefix before Aug 2026. Leave them exactly as they are — renaming breaks the links and history that make report-to-report comparison work. New reports use `UX-WALKTHROUGH-`; step 3 reads both patterns, so the chain is unbroken.

**Put the weight in the report header** (`**Weight:** Quick | Standard | Full`). It's what tells a future run whether this report is a baseline, and tells a cold reader why there's no score.

Use the template at `references/report-template.md`. Sections are weight-gated per the table above, but don't abbreviate the sections you *are* producing — consistency is what makes report-to-report comparison possible. The "At a glance" block at the top of the template is mandatory — it's the part read on a phone.

### 10b. Styled HTML export (on request only)

Markdown is the default deliverable — most walkthroughs never need more. Produce the styled HTML **only when the user asks for it** — at invocation ("…and give me an HTML version", "export as HTML") or as a follow-up after the `.md` is written. Don't generate it by default; offer it once in the end-of-turn summary so it stays discoverable.

When asked, produce a styled HTML copy alongside the Markdown: same filename, `.html` extension (`docs/UX-WALKTHROUGH-<NAME>-<MMM-YYYY>.html`). The `.md` is the editable, diffable source for the team; the `.html` is the shareable, scannable artifact. Write the `.md` first, then transcribe the findings into the HTML shell. The HTML is a curated *presentation* of the `.md`, so two intentional trims (already baked into the template):
- It **omits the Implementation notes and Out of Scope sections** — those stay in the `.md` for the team, not the report's audience.
- It **drops the leading issue-ID** (`I3:`, `C1 —`) in the At-a-glance lists and the screenshot legend, for scannability. The ID still anchors each finding card and the Fix List table. Don't reintroduce ID prefixes in the at-a-glance/legend.

Keep the findings themselves identical across the two — don't let those drift.

Copy `references/report-template.html` verbatim and fill in every `{placeholder}`. It's a single self-contained file (inline CSS + a tiny inline script) so it opens anywhere and emails cleanly. It ships a clean editorial case-study layout — a display/body type pairing, a single accent colour, light/dark theme. It is **responsive** (sticky sidebar nav on desktop; a sticky top bar + hamburger drawer below 900px) and built to **pass the `a11y-audit` skill** (skip link to a focusable `<main>`, one `<h1>`, logical headings, focus-visible rings, reduced-motion catch-all, `aria-expanded` nav toggle with focus trap, contrast-checked tokens). To re-skin to a project's brand, override the CSS custom properties in `:root` / `[data-theme="dark"]` (colours, fonts, radius) — that's the one place to touch, but re-check contrast after. Keep the sidebar `<a href="#…">` ids — and the mobile drawer's copy of them — in sync with the `<section id="…">` ids: one per persona plus the fixed sections. Don't strip the accessibility scaffolding when filling the template.

**Voice — hard caveman.** Short declarative fragments, present tense, filler cut. High signal, scannable. A finding title is a verdict: "Fee hidden on the alert." not "The fee is not currently surfaced." Caveman trims prose, **never evidence** — keep every `file:line` citation exact.

**Three-speed reading (PM / eng lead / designer)** is structural, built into each `.finding`:
- **PM speed** — the finding **title** (one-line verdict) + the severity badge. Skim only these.
- **Eng speed** — the `Where` (file:line) and `Intent` lines.
- **Designer speed** — the `<details class="why">` block: principle + rationale, collapsed by default.

Don't move content across speeds: verdict in the title, specifics in the body, rationale in `why`.

**Link the principle in the `why` block.** Wrap the principle name in an anchor to its canonical page (`<a href="…" target="_blank" rel="noopener">Fitts's Law</a>`) — URLs are in the "Citation links" table in `references/ux-principle.md`. A reader who doesn't know the principle can check it in one click, which is what makes a citation load-bearing rather than decorative. Link the principle name only: never the finding title, never the `file:line`, never an FTU/COG/TRUST code (those are internal). Leave the Markdown report's citations as plain italics.

**Suggestions are design intent, not orders.** Use the `Intent` line, not "Fix". State the end-state the design should reach, caveman.

**Visuals — annotated screenshots, tied to the feedback.** A finding screen carries a `<figure>` SHOT BLOCK: the live `<img>` plus CSS overlay **pins** positioned by `left%`/`top%` (estimate from the screenshot you took), a **marker colour key**, and an `<ol class="legend">` linking each numbered pin to its finding (`href="#c1"`). Colour convention is by **severity** — Critical = `.pin-crit` (red), Important = `.pin-imp` (amber), Polish = `.pin-polish` (blue) — matching the badges. Pins are `aria-hidden`; the legend list is the accessible version, so every pin needs a legend entry. Resolve visuals in this order, stop at the first that applies:
1. **Capture.** Reuse the screenshots from step 4b if it ran — they're already framed around real findings. Otherwise, if the app is runnable, capture the exact screen behind a finding (375px where mobile-specific) following `references/browser-capture.md`, and embed it (relative path or inline data URI). Place a pin per visible finding.
2. **Reference provided assets.** If the user points at existing images, embed and annotate those.
3. **Omit gracefully.** If no real visual exists, delete the whole `<figure>`. **Never ship an empty box or a fabricated/placeholder screenshot** — a text-only finding is correct; a faked visual is not.

Captions tie the shot to the findings ("Baseline — three completion paths on one scroll, no single primary"), not just label the screen.

### 11. End-of-turn summary

**At Quick weight** the summary is three lines: where the doc is, the finding counts, and the next move. Skip points 2, 4, 5, 7 and 8 below — there's no score, no implementation notes, and no out-of-scope section to report.

At Standard and Full weight, tell the user, briefly:
1. Where the doc was saved (with the file path). If you produced the HTML export, give its path too; otherwise offer it once: "Want a styled HTML version to share?"
2. The overall score and direction ("7.5/10 — up from 6.5")
3. Counts: how many P0 / P1 / P2 items
4. How many are TDD vs No-test, and how many need design sync
5. Any items in the "Out of scope" section, with the workflow each needs
6. One-sentence "your next move" — usually "Want me to start on the P0 items?"
7. If the fix list spans more than one sprint or is likely to take multiple sessions, suggest filing a tracking ticket in the project's backlog (Notion for GigHub) so progress stays visible.
8. If personas came from the prompt or repo discovery, offer to save them as a pack (see step 1).

## What NOT to do

- **Don't speculate.** If you haven't opened the file, do not make claims about it. The walkthrough format makes the bluff visible because findings are cited by line.
- **Don't propose architectural rewrites.** This walkthrough is about UX polish and persona alignment. Major architectural changes belong in a separate doc or epic.
- **Don't pad with general principles.** "Should consider accessibility" is filler. "`OfferDetailSheet.tsx` line 162 — Accept button below the fold on iPhone SE" is a finding. Cut anything that doesn't name a location or persona. Principles ground findings (see `references/ux-principle.md`); they never replace them.
- **Don't invent personas.** Resolve them via step 1. Unseen personas produce findings the user can't trust.
- **Don't promise to fix things in the report.** The walkthrough is the brief, not the work. The end-of-turn summary is where you offer to do the fixes.

## Findings the user has rejected

When the user says a finding is intentional — "that was deliberate", "we did that on purpose", "not a bug" — **the report is where that goes.** Not the chat, which evaporates. Reports are standing artifacts that future runs read; a rejection recorded nowhere gets re-raised on every walkthrough of that surface, forever.

Rewrite the finding in place. Keep its ID and its `Where` citation — the next run needs to recognise the same code:

```markdown
**I1 — {original title}** — ❌ **Not a defect. Closed as by-design ({DD Mon YYYY}).**
- **Where:** `File.tsx:NNN` — {the exact condition, unchanged}
- **Raised as:** {the original argument, in one or two lines — so a future reader can see why it looked wrong}
- **Resolution:** {why it's intentional, in the user's terms}. **Do not re-raise** — a future walkthrough hitting this same code should read this entry and move on.
- **Consequence:** {optional — what *is* wrong, if the rejection exposed something. Often a doc that documents the opposite intent.}
```

Then reconcile the rest of the report, because a rejected finding usually has echoes:
- **At a glance** — correct the counts (`0 Critical · 4 Important (+1 raised and closed as by-design)`) and the "biggest win" row if it named this finding
- **Executive Summary** — if it argued the finding's case, rewrite that paragraph. A summary still asserting drift under a by-design entry is a contradiction that discredits the whole report.
- **Fix list** — remove the row entirely
- **Dimension Audit** — if a count or code leaned on it

**A rejection is signal, not just a correction.** Ask what made the deliberate thing look accidental. Usually it's a doc, a comment, or a naming choice that describes the opposite intent — and *that* is the real finding, worth forwarding to Out of scope. It's also worth checking whether step 4's intent check would have caught it, and saying so plainly if it would.

## Working with a previous report

If a previous report exists — `docs/UX-WALKTHROUGH-*.md` or a legacy `docs/UX-AUDIT-*.md`:
- Use its overall score as the "up from" number in the new report's At-a-glance block
- Mark resolved items ✅ in the status matrix
- If a previously-Critical issue still exists, escalate to "🚨 Unresolved Critical" — when items are sticky, surface that

## References

- `references/personas/` — persona packs, one file per project (`example.md` shows the format: personas with verbatim mission quotes, plus a design-system summary and anti-patterns to check against)
- `references/report-template.md` — exact Markdown structure for the report (copy verbatim, fill in)
- `references/report-template.html` — self-contained styled HTML export; re-skin via the CSS custom properties in `:root` (copy verbatim, fill in; see step 10b)
- `references/audit-checklist.md` — patterns to scan for, organised per persona and per surface (ships calibrated to one example product; use as category prompts and recalibrate to your own)
- `references/ux-principle.md` — Nielsen heuristics + Laws of UX, the screen-type → lens guide table, the citation format, and canonical URLs for linking principles in the HTML export
- `references/browser-capture.md` — the logged-out browser pass (step 4b): Playwright protocol, the accessibility and COG checks it unlocks, the read-only rule, and the `Observed:` evidence format
- `references/dimensions.md` — FTU/COG/TRUST dimensions: countable cognitive-load checks, first-time-user screen checks, and conditional high-stakes safety checks, with the same citation format
