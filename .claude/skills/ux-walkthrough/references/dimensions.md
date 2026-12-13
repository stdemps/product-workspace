# UX Dimensions — FTU / COG / TRUST

A second grounding vocabulary, sitting alongside `ux-principle.md`. Where the principles file names *abstract* heuristics ("violates Hick's Law"), this file gives **operational, countable** checks for three recurring problem areas: what a brand-new user can do (**FTU**), how heavy the screen is (**COG**), and whether high-stakes moments are safe (**TRUST**).

Not a formal framework — a shared language for recurring UX problems. Use the codes the same way you use a principle: to ground a finding so severity resolves against vocabulary instead of taste.

**How to cite in a finding:** tag the code in the Impact line, the same slot a principle would go:
> **Impact:** A first-time user lands on the dashboard with five competing cards and no obvious next step *([COG.1] 5 decisions before progress)*.

**Cite a dimension OR a principle, not both** — pick the one doing the most work. Many dimensions overlap a Nielsen heuristic or Law of UX (mapped below); when they do, the dimension code is usually the more concrete citation because it carries a count or a named moment.

---

## FTU — First-time user

Five checks for what a brand-new user can do on **this screen**. Screen-level, not journey-level — assume the user arrived here cold, with no onboarding memory.

| Code | Check | What to look for |
|---|---|---|
| **FTU.1** | Next action obvious | Within ~5 seconds, can a first-time user identify what to do next? More than one co-equal "primary" pulls this down. |
| **FTU.2** | No required prerequisite knowledge | Does the screen assume a concept that hasn't been introduced yet? (Overlaps Nielsen #6 — cite FTU.2 when the gap is *first-run* specific.) |
| **FTU.3** | Recoverable mistakes | Is the cost of being wrong clear *before* they commit? Destructive or paid actions without a visible cost signal fail this. |
| **FTU.4** | Empty states do work | Empty states should teach the next action, not just announce emptiness. (Overlaps the "Empty states" item in `audit-checklist.md` — cite FTU.4 when judging it through first-run eyes.) |
| **FTU.5** | Jargon budget | Count product-specific terms a first-timer wouldn't know. **More than 2 is a warning sign.** Report the count and the terms. |

---

## COG — Cognitive load

Simple counts that act as warning flags. These produce the **per-screen count table** in the report — the most defensible artifact the walkthrough generates, because every number cites a screen and a line.

| Code | Count | Flag threshold | Notes |
|---|---|---|---|
| **COG.1** | Decisions before progress | **> 3** is usually a problem | A "decision" = any choice the user must resolve before advancing (field with no safe default, fork in the flow, modal that demands an answer). Overlaps Hick's Law — prefer COG.1 because it carries the number. |
| **COG.2** | Completion paths | should be **1** obvious next step | Count *functional* ways to finish/commit the task — not just visually-primary buttons. Three separate "submit" paths (send / copy link / post) is a COG.2 of 3 even if two are styled as outline. More than one = no clear primary. |
| **COG.3** | New concepts | **> 1** per screen is often too much | A "concept" = a term, model, or mechanic the user must learn to proceed. |
| **COG.4** | Body-copy words | **> 50** is worth reviewing | Count visible body copy (not labels/nav/headings). Overlaps Nielsen #8. |

**Measured or estimated — say which.** "Visible on first render at 375px" is only truly answerable in a browser. Two cases, and the report must be explicit about which one it's in:
- **Browser pass ran** (step 4b): counts are *measured* off the rendered DOM. Say so under the table — measured counts are the most defensible artifact a walkthrough produces.
- **Code-only run** (auth-gated surface, app won't start, no browser pass): counts are *estimated from component structure*. Add this line under the COG table verbatim:
  > Counts are estimated from code, not measured in a browser — {reason, e.g. "this surface is auth-gated, so no browser pass ran"}.

  Estimated counts still belong in the report; they're a reasonable reading of the component tree. What's not acceptable is presenting them as measured. Conditional rendering, responsive hiding, and lazily-revealed content are exactly what a code read gets wrong.

**Counting rules (keep them honest):**
- Count what's visible on first render at 375px — not what's behind a tooltip or a user-initiated popover.
- COG.2 counts functional completion paths, not visual primaries. Any control that finishes or commits the task counts — even if styled as outline/ghost. A true *navigation* secondary (Cancel, Back, Close) does not count.
- When a count sits exactly on the threshold, report it un-flagged with a note — don't round up to manufacture a finding.

---

## TRUST — Trust & safety at high-stakes moments

**Conditional.** Only run TRUST when the surface in scope includes a high-stakes action — destructive (delete, remove), irreversible, financial (charges, payouts), or publishing/broadcast (goes live, notifies others). If no such action is in scope, **omit the TRUST block entirely** and note "No high-stakes actions in scope" in the Dimension Audit section.

| Code | Check | What to look for |
|---|---|---|
| **TRUST.1** | Preview before commit | Can users see what will happen before it happens? (Overlaps Nielsen #5.) |
| **TRUST.2** | Test mode | Can they experiment without affecting real customers or data? |
| **TRUST.3** | State clarity | Is it obvious whether something is draft, live, paused, or scheduled? |
| **TRUST.4** | Reversibility | How hard is it to undo? (Overlaps Nielsen #3 — cite TRUST.4 at a high-stakes moment.) |
| **TRUST.5** | Audit trail | Can users see what happened, who did it, and when? |
| **TRUST.6** | Volume signposting | Before high-impact actions, is the scale obvious? ("Send to 47 people", not "Send".) |
| **TRUST.7** | No dark patterns | No forced choice. No hidden cancellation. No guilt copy. No fake scarcity. **No equivalent elsewhere in the refs — this is the one to reach for first.** |

---

## Severity still comes from impact, not the code

Same rule as `ux-principle.md`: a dimension flag does **not** set severity on its own. A COG.1 of 4 on a rarely-touched admin screen is Polish; the same count on a first-time user's primary flow is Critical. The count grounds the finding; the persona impact prioritises it.

Don't write a finding *from* a dimension ("the screen should respect the jargon budget"). Find the concrete issue first — the term, the extra decision, the missing preview — then tag the code it breaks.

---

*Source: FTU / COG / TRUST dimensions as published by the author (LinkedIn, Jun 2026). Mapped against `ux-principle.md` (Nielsen heuristics + Laws of UX) to avoid double-citation.*
