# UX Principles — Heuristics & Laws

Use this file to **name the principle behind a finding**. A finding that cites a principle ("violates Visibility of System Status") is harder to argue with and easier to prioritise than "this feels off". Cite at most one principle per finding — the one doing the most work. If no principle fits, the finding can still stand on persona impact alone.

**How to cite in a finding:** add the principle in the Impact line, e.g.
> **Impact:** The user taps Confirm and nothing changes for ~2s — no spinner, no optimistic update *(Visibility of System Status / Doherty Threshold)*.

**In the HTML export, link the citation** — see "Citation links" at the bottom of this file.

---

## Which principle to lead with, by screen type

Different kinds of screen fail in different ways. Use this to pick the lens *before* you start reading, so you're scanning for the right thing rather than pattern-matching whatever you noticed first.

| Screen type | Lead with | Also worth checking |
|---|---|---|
| Onboarding, first-run, signup | FTU.1–FTU.5, Hick's Law | Nielsen #6, COG.3 |
| Empty states | FTU.4, Nielsen #10 | Von Restorff, COG.4 |
| Lists, feeds, card grids | Law of Proximity, Von Restorff, Nielsen #8 | Miller's Law, COG.2 |
| Decision points (accept/decline, pick a plan) | Nielsen #6 (recall), Fitts's Law, COG.1 | Hick's Law, Zeigarnik |
| Multi-step forms and wizards | COG.1, Nielsen #5 | Miller's Law, Tesler's Law |
| Destructive / financial / publishing actions | TRUST.1–TRUST.7 | Nielsen #3, Nielsen #5 |
| Post-action confirmation screens | Peak-End Rule | Nielsen #1 |
| Anything that writes to a backend | Nielsen #1, Doherty Threshold | Nielsen #9 |
| Mobile-width (375px) versions of any of the above | Fitts's Law | Jakob's Law, COG.2 |

Pick the lens, then find the concrete issue. Never write a finding *from* the lens — that's padding, and `## What NOT to do` in the SKILL forbids it.

**Deeper shelves.** This file is deliberately short — Nielsen plus the laws that bite most often. When a surface needs a framework this file doesn't carry (Shneiderman's 8 for a builder or dashboard, Gerhardt-Powals for a dense data table, Bastien & Scapin for a granular teardown, Gestalt for a layout problem, Brignull's taxonomy to name a dark pattern precisely, F/Z-pattern for scanning), read a reference that actually documents it and cite from that. Don't reconstruct a framework from memory — a misattributed heuristic discredits the whole report.

---

## Nielsen's 10 Usability Heuristics

| # | Heuristic | What to check in a walkthrough |
|---|---|---|
| 1 | **Visibility of system status** | Loading states, optimistic updates, confirmation after writes, counts that update live. Any write to the backend without immediate visible feedback is a finding. |
| 2 | **Match between system and real world** | Does the copy use the words the user uses, or the words the database uses? System jargon ("document updated", "entity created") is a finding. Domain language the audience genuinely speaks is not. |
| 3 | **User control and freedom** | Undo / withdraw / cancel paths. Can the user reverse the action they just took? Dead ends without an exit are Critical candidates. |
| 4 | **Consistency and standards** | Same action = same word, colour, placement across surfaces. A primary action that moves position between a card and a detail view is a finding. |
| 5 | **Error prevention** | Confirm before destructive actions, disable invalid options, warn *before* commit — not error messages after. |
| 6 | **Recognition rather than recall** | Is the context needed for a decision visible at the decision point, or must the user remember it from an earlier screen? |
| 7 | **Flexibility and efficiency of use** | Shortcuts for repeat actions and bulk operations. Power-user paths that don't clutter the first-run experience. |
| 8 | **Aesthetic and minimalist design** | Every element earns its place. Information competing with the primary action is a finding. |
| 9 | **Help users recognise, diagnose, recover from errors** | Error states in plain language with a next step. A silent failure (swallowed catch, console-only error) is automatically Critical. |
| 10 | **Help and documentation** | Contextual hints at the moment of need (tooltips, empty states that teach). If a flow needs explaining, the flow is the finding. |

---

## Laws of UX (the ones that bite most often)

| Law | One-liner | Walkthrough signal |
|---|---|---|
| **Fitts's Law** | Time to hit a target scales with distance and size | Tap targets < 44px; primary actions far from the thumb zone at 375px width. |
| **Hick's Law** | More choices = slower decisions | Cards with 4+ equally-weighted actions; settings screens without grouping. |
| **Jakob's Law** | Users expect your app to work like the apps they already use | Navigation patterns, swipe expectations, share behaviour. Deviating from platform convention needs a reason. |
| **Miller's Law** | Working memory holds ~7±2 chunks | Forms or lists that make users hold context in their head; chunk groups of fields/rows. |
| **Tesler's Law** | Complexity can't be removed, only moved | If the UI is simple but the user does the bookkeeping (manually cross-checking, keeping notes), complexity was shifted onto the persona — flag it. |
| **Doherty Threshold** | < 400ms response keeps users in flow | Spinners on cached data; blocking writes without optimistic UI. Pair with Heuristic 1. |
| **Peak-End Rule** | Experiences are judged by peak moment + ending | What does the user see *after* completing the key action? A flat ending is a Polish finding worth raising. |
| **Aesthetic-Usability Effect** | Pleasing designs are perceived as more usable | Cuts both ways: polish buys forgiveness, but it can mask real friction — don't let a pretty surface lower severity. |
| **Zeigarnik Effect** | Incomplete tasks occupy the mind | Half-finished flows and unanswered requests: show progress/pending states so the app holds the open loop, not the user. |
| **Law of Proximity** | Items close together read as related | Data grouped with the wrong parent, actions visually orphaned from their card — grouping errors are cheap XS fixes. |
| **Von Restorff Effect** | The one different thing gets noticed | The single most important element per screen should be the visually distinct one — not everything bold. |

---

## Severity guidance

- A principle violation alone does **not** set severity — persona impact does. A Fitts violation on a rarely-used admin control is Polish; the same violation on the primary persona's main action is Critical.
- If a finding violates 2+ principles at the persona's primary decision point, lean toward Critical.
- Principles are for grounding, not padding. Never write a finding *from* the principle ("the app should consider Hick's Law") — find the concrete issue first, then name the law it breaks.

---

## Citation links

In the **HTML export** (step 10b), wrap the principle name in the `Why` block in an anchor pointing at its canonical page, so a reader who doesn't know the principle can check it in one click. Link the principle name only — never the finding title, and never the `file:line` citation.

```html
<a href="https://lawsofux.com/fittss-law/" target="_blank" rel="noopener">Fitts's Law</a>
```

In the **Markdown report**, leave citations as plain italic text. Links clutter the diff and the `.md` is read in-editor by the team, not by a cold audience.

| Citation | URL |
|---|---|
| Nielsen #1 Visibility of system status | `https://www.nngroup.com/articles/ten-usability-heuristics/#1` |
| Nielsen #2 Match between system and real world | `…/ten-usability-heuristics/#2` |
| Nielsen #3 User control and freedom | `…/ten-usability-heuristics/#3` |
| Nielsen #4 Consistency and standards | `…/ten-usability-heuristics/#4` |
| Nielsen #5 Error prevention | `…/ten-usability-heuristics/#5` |
| Nielsen #6 Recognition rather than recall | `…/ten-usability-heuristics/#6` |
| Nielsen #7 Flexibility and efficiency of use | `…/ten-usability-heuristics/#7` |
| Nielsen #8 Aesthetic and minimalist design | `…/ten-usability-heuristics/#8` |
| Nielsen #9 Recognise, diagnose, recover from errors | `…/ten-usability-heuristics/#9` |
| Nielsen #10 Help and documentation | `…/ten-usability-heuristics/#10` |
| Fitts's Law | `https://lawsofux.com/fittss-law/` |
| Hick's Law | `https://lawsofux.com/hicks-law/` |
| Jakob's Law | `https://lawsofux.com/jakobs-law/` |
| Miller's Law | `https://lawsofux.com/millers-law/` |
| Tesler's Law | `https://lawsofux.com/teslers-law/` |
| Doherty Threshold | `https://lawsofux.com/doherty-threshold/` |
| Peak-End Rule | `https://lawsofux.com/peak-end-rule/` |
| Aesthetic-Usability Effect | `https://lawsofux.com/aesthetic-usability-effect/` |
| Zeigarnik Effect | `https://lawsofux.com/zeigarnik-effect/` |
| Law of Proximity | `https://lawsofux.com/law-of-proximity/` |
| Von Restorff Effect | `https://lawsofux.com/von-restorff-effect/` |

The Nielsen rows share one base URL (`https://www.nngroup.com/articles/ten-usability-heuristics/`) with the heuristic number as the anchor. All links above were verified live (Aug 2026).

**FTU / COG / TRUST codes have no external URL** — they're defined in `dimensions.md`. Leave them as plain text in both outputs.

---

*Sources: Nielsen Norman Group — 10 Usability Heuristics for UI Design (nngroup.com/articles/ten-usability-heuristics); Jon Yablonski — Laws of UX (lawsofux.com).*
