# Walkthrough Report Template

Use this structure verbatim when writing the report. Replace `{placeholders}` with concrete content. Don't reorder sections — consistency across reports is what makes walkthrough-to-walkthrough comparison possible.

**This is the Full-weight structure.** Lighter runs produce a subset — see "Walkthrough weight" in SKILL.md:
- **Quick** — header, At a glance (no score row, no "up from"), a flat Findings list under the named lens, Prioritised Fix List. Nothing else.
- **Standard** — the above plus What's working and the Dimension Audit.
- **Full** — everything below.

Never reorder or restyle the sections you *do* produce; a lighter report is a subset, never a variant. The header always carries `**Weight:**` so a later run knows whether this report is a baseline.

**Scanability rules** (apply throughout):
- The reader should get the verdict from the **At a glance** block alone — everything below it is drill-down.
- One idea per bullet. If a bullet has "and", split it.
- Bold the finding titles; keep Where/Impact/Fix to one line each. Wrap only when a line genuinely can't be cut.
- Tables beat prose for anything enumerable. Prose explains; tables locate.

---

```markdown
# UX Walkthrough — {Surface name or product name} ({Month YYYY})

**Date:** {DD Month YYYY}
**Weight:** {Quick | Standard | Full}
**Method:** Codebase walkthrough (component deep-read) against persona goals, known pain points, and design system standards.
**Personas:** {Name (Role)}, {Name (Role)}, {…} — from {persona pack / user prompt / repo docs}
{Quick weight: replace the Personas line with **Lens:** {first-time visitor / mobile user / …} and omit the Previous-walkthrough line entirely.}
**Previous walkthrough:** `{path/to/previous-report-OF-THIS-SAME-SCOPE}` ({month YYYY} — score {N}/10)
{First walkthrough of this feature? Write "First walkthrough of this feature" and cite the app-wide score as context only — not as an "up from" number. See SKILL.md step 3(a).}

## At a glance

{Quick weight: drop the Overall score row — a Quick run carries no score and sets no baseline. Keep the other three rows.}

| | |
|---|---|
| **Overall score** | **{N}/10** ({↑/↓/→} from {previous}/10) |
| **Findings** | {n} Critical · {n} Important · {n} Polish |
| **Fix list** | {n} P0 (this week) · {n} P1 (next sprint) · {n} P2 (polish) |
{If any finding was closed as by-design, append it to the Findings row above: "(+{n} raised and closed as by-design)".}
| **Biggest win available** | {One sentence: the single fix with the best impact-to-effort ratio} |

**If you fix only three things:**
1. {C/I/P-ref: one-line fix} — {persona it unblocks}
2. {…}
3. {…}

---

## Executive Summary

{2-4 sentences. What's improved since the previous walkthrough (or what's strong if this is the first). The 2-3 biggest remaining friction points — each tied to a persona. No score here — it's already in At a glance.}

---

## Persona 1 — {Name} ({Role})

> "{Mission statement — verbatim from the persona pack or user prompt}"

### What's working

- {Concrete bullet, names a component or pattern}
- {…}

### Critical Issues

**C1 — {Title}**
- **Where:** `{FileName.tsx}` — line ~{N}
- **Impact:** {What the user experiences, concrete and behavioural} *({Principle, if one applies — see ux-principle.md})*
- **Fix:** {Minimal change. Name the exact prop / class / handler.}

**C2 — {Title}**
- {…}

### Important Issues

**I1 — {Title}**
- {Same shape as Critical}

{A finding the user has confirmed is intentional is rewritten in place — same ID, same Where — never deleted. See "Findings the user has rejected" in SKILL.md.}

**I{n} — {Original title}** — ❌ **Not a defect. Closed as by-design ({DD Mon YYYY}).**
- **Where:** `{File.tsx}` — line ~{N} {the exact condition, unchanged}
- **Raised as:** {the original argument, 1-2 lines, so a future reader sees why it looked wrong}
- **Resolution:** {why it's intentional, in the user's terms}. **Do not re-raise.**
- **Consequence:** {optional — what *is* wrong, if the rejection exposed something. Often a doc asserting the opposite intent.}

---

## Persona 2 — {Name} ({Role})

> "{Mission statement}"

{Same structure as Persona 1}

---

## Persona {n} — {Name} ({Role})

{Repeat for each persona in scope. If a pack persona is out of scope for this surface, omit their section entirely and note it in the Executive Summary ("{Name} is out of scope — no {surface} touched").}

---

## Visual Aesthetics & System Design

### What's excellent

- {Pattern that should propagate — name a component and what's strong about it}
- {…}

### Polish Opportunities

**P1 — {Title}**
{One- or two-sentence description.}
**Fix:** {Concrete change}

**P2 — {Title}**
{…}

---

## Dimension Audit

Cross-cutting checks grounded in `dimensions.md`. Findings here are tagged with their code and flow into the Prioritised Fix List and scorecards like any other finding — this section is the diagnostic, not a separate backlog.

### COG — cognitive load (per screen)

| Screen | Decisions | Completion paths | New concepts | Body words | Flag |
|---|---|---|---|---|---|
| {Screen} | {n} | {n} | {n} | {n} | {🚩 COG.x, … / —} |
| {Screen} | {n} | {n} | {n} | {n} | {—} |

{One line per flagged row: `**[COG.x] {Screen}** — `{File.tsx}` line ~{N}: {what the count means for the user}. Fix: {minimal change}.`}

### FTU — first-time user

{One bullet per finding, or "No FTU issues on the surfaces in scope."}
- **[FTU.x] {Title}** — `{File.tsx}` line ~{N}: {impact}. Fix: {minimal change}.

### TRUST — high-stakes safety

{Only if a high-stakes action is in scope. Otherwise the single line: "No high-stakes actions in scope."}
- **[TRUST.x] {Title}** — `{File.tsx}` line ~{N}: {impact}. Fix: {minimal change}.

---

## Cross-Persona Status Matrix

| Scenario | Status | Notes |
|---|---|---|
| {Primary user-journey scenario} | ✅ Fixed | {Reference to fix or code citation} |
| {Another scenario} | ⚠️ Partial | {What's good, what's missing} |
| {Another scenario} | ❌ Missing | {What needs to happen} |

---

## Persona Scorecards

| Persona | Score | Primary Driver |
|---|---|---|
| **{Name} ({Role})** | {N}/10 | {Single-sentence driver of the score} |
| **{Name} ({Role})** | {N}/10 | {…} |
| **Overall** | **{N}/10** | {Trend statement} |

---

## Prioritised Fix List

### P0 — Fix This Week

| # | Issue | File | Effort | Status |
|---|---|---|---|---|
| 1 | C{n}: {short title} | `{File.tsx}` | {XS\|S\|M\|L} | {Open \| ✅ Fixed {DD Mon YYYY}} |
| 2 | {…} | {…} | {…} | {…} |

### P1 — Next Sprint

| # | Issue | File | Effort | Status |
|---|---|---|---|---|
| {n} | {…} | {…} | {…} | {…} |

### P2 — Polish

| # | Issue | File | Effort | Status |
|---|---|---|---|---|
| {n} | {…} | {…} | {…} | {…} |

---

## Implementation notes

Every fix gets both axes considered. Use the fix's `#` from the Prioritised Fix List as the row key.

| # | Test approach | Paper sync? |
|---|---|---|
| 1 | TDD — `newHelperName(args)` in `src/lib/{name}.ts` ({2-3} vitest cases) | No (logic only) |
| 2 | No test — purely visual className swap | Yes — `/push-to-paper` after fix |
| {n} | {…} | {…} |

**Test approach:** "TDD — `helperName(args)` (N vitest cases)" when the fix introduces or extracts a pure function. "No test" when it's a purely visual change.

**Paper sync?** "Yes — `/push-to-paper` after fix" when the fix changes layout, hierarchy, or visual presentation. "No" when it's pure logic / a helper / a rules change.

---

## Out of scope (forwarded)

{Things found during the walkthrough that aren't UX issues but shouldn't be lost. Each line names the workflow to forward to.}

- {Finding} — Roadmap (feature gap, not a bug)
- {Finding} — Performance (refer to `/benchmark`)
- {Finding} — Security (refer to `/cso`)
- {Finding} — Architectural — needs a planning doc, not a fix-list line

{Omit this section if the walkthrough produced nothing for it.}

---

*Walkthrough based on codebase review only. Validate {P0|critical} fixes with task-based runs at mobile width (375px) using the emulator.*
```

---

## Notes on filling the template

- **At a glance comes first and is non-negotiable.** People often read this block on a phone between other tasks — score, counts, and the top-3 list must stand alone without scrolling.
- The mission-statement quotes go directly under the persona heading. Don't paraphrase them — they're anchors, not flavour text.
- "What's working" bullets reference real components, not vibes. If you can't name the component, the bullet isn't earning its place.
- Critical issues should be rare — typically 2-4 across all three personas. 8+ Criticals means the surface is structurally broken and needs a different intervention than a walkthrough.
- Principle citations (from `ux-principle.md`) are optional per finding and italicised at the end of the Impact line. At most one per finding. Never write a finding *from* the principle.
- The Cross-Persona Status Matrix carries report-to-report. Items resolved since last walkthrough move to ✅. New items added. This is how the report becomes a living document.
- The Prioritised Fix List drives the work. Numbering is continuous (1, 2, 3, …) so commits and tickets can reference "P0 #3" unambiguously.
- The Implementation notes table uses the same continuous numbering — every fix row gets both Test approach and Paper sync explicitly considered, so neither axis is silently skipped.
- The Dimension Audit grounds findings in `dimensions.md` (FTU/COG/TRUST). The COG count table is the section's anchor — every number cites a screen and a line. Tag each finding with its code (`[COG.1]`). Flagged dimension findings feed the Prioritised Fix List and scorecards; don't maintain a parallel backlog. Cite a dimension *or* a principle on a given finding, never both. Omit the TRUST sub-section's body when no high-stakes action is in scope (keep the heading with the "No high-stakes actions in scope" line).
- The Out of scope section is the release valve for findings that aren't UX issues. If something doesn't fit a persona section and isn't a system-design / polish finding, it belongs here — not jammed into the persona prose.
