# Browser capture — logged-out pass

Drive the running app in a real browser to ground findings in what actually renders, rather than what the code implies. **This file covers the logged-out scope only:** public surfaces, first-run flows, code prototypes, and anything reachable without a session. Authenticated passes are a separate step, not yet built — if a surface needs a login, note it and fall back to code-only findings for that part.

**This step is optional at every weight.** It runs when the app is runnable and the surface is reachable without auth. When it isn't, say so in one line and continue — a code-only walkthrough is the normal case, not a degraded one.

---

## Which tool

**Playwright MCP** (`mcp__plugin_playwright_playwright__*`) for everything in this file. It opens a clean context with no session, which is the entire point: an FTU pass run in a browser that's already logged in cannot see what a stranger sees.

Do **not** use Claude in Chrome here — it drives the real session, which defeats the logged-out premise and risks acting inside a live account.

---

## Before you start

1. **Get a URL.** Either the project's dev server (check `package.json` scripts, or the project's `/run`-style workflow) or a deployed preview. Ask for one if there isn't an obvious way to start it — don't spend more than a couple of minutes guessing.
2. **Confirm it's the right build.** A stale preview describes an app that no longer exists. If the URL is a deployment, check it matches the branch you read.
3. **State the plan in one line.** "Running the signup journey logged out at 375 and 1280." Then work in tool calls without narrating each one.

If the app won't start after two attempts, stop. Report what failed, and run the walkthrough from code alone. Debugging someone's dev server is not this skill's job.

---

## The read-only rule

Logged out is safer than authenticated, but not risk-free. **Navigate freely; stop before anything that leaves a trace.**

Do not: submit signup or contact forms, trigger transactional email, create accounts, start a checkout that charges, or POST anything that persists. Public forms usually reach a real inbox or a real database.

At a form or a commit boundary, capture instead of submit: the field set, the labels, the validation that fires on blur, the button's label and state, and what the screen claims happens next. That's where the findings are anyway.

**Exception:** deliberately submitting an *invalid* form to inspect error states is usually safe and often valuable. Check the form doesn't send on invalid input first.

---

## Capture protocol

Walk the journey in order — entry to completion — and at each step:

1. **Two viewports.** 375×812 (mobile) and 1280×800 (desktop). Resize, don't guess: `browser_resize`. Mobile first when the persona is mobile-first.
2. **Screenshot the state**, not just the page. Loading, empty, filled, error, and confirmation states are separate captures. The states between screens are where most journey findings live.
3. **Snapshot the accessibility tree** (`browser_snapshot`) at each meaningful state. This is the primitive that makes the checks below possible — it returns roles, accessible names, and structure, not pixels.
4. **Note what required interaction to discover.** Anything you had to hover, scroll, expand, or tab to reach is a candidate finding on its own: discoverability is a UX property.

Record for every observation: **URL · viewport · state**. Without all three it isn't reproducible, and an unreproducible observation is not evidence.

---

## What the browser turns from "manual follow-up" into a finding

This is the payoff. Each of these is currently deferred in a code-only walkthrough. Run them at Standard and Full weight; at Quick, run the first three only.

### 1. Accessible names on interactive elements
From `browser_snapshot`. Every `button`, `link`, and form control should have a non-empty accessible name. Icon-only controls are the usual offender — they appear in the tree with a role and no name.
**Finding shape:** the control, its location, what a screen reader announces (nothing).

### 2. Heading structure
From the snapshot. Exactly one `h1`; no skipped levels; headings describe the section beneath them. A page whose visual hierarchy doesn't match its heading hierarchy is a real finding — it's the structure everyone navigating by headings actually gets.

### 3. Keyboard reachability and tab order
Press `Tab` repeatedly from page load and record focus at each stop:
```js
document.activeElement.tagName + ' · ' +
  (document.activeElement.innerText || document.activeElement.ariaLabel || '').slice(0, 40)
```
Check: does tab order follow visual order? Can you reach every interactive control? Can you escape every menu, drawer, and modal? Is anything focusable that shouldn't be (a decorative div with `tabindex="0"`)?
**This is the single highest-value check here** — it's invisible in code review and invisible in a screenshot.

### 4. Focus visibility
At each tab stop, read the computed outline/box-shadow on the focused element. A focus style of `outline: none` with nothing replacing it is a Critical for keyboard users.

### 5. Target size
`getBoundingClientRect()` on every interactive element at 375px. Flag anything under 24×24 CSS px (WCAG 2.2 AA floor); note anything under 44×44 (the comfortable target, and what the project's own conventions may require).

### 6. Contrast
Read computed `color` and `background-color` and compute the ratio. **Be honest about the limits:** this is reliable for solid backgrounds and unreliable over images, gradients, or transparency stacks. Where it's unreliable, say so rather than reporting a confident wrong number.

### 7. Reduced motion
Re-run a key transition with `prefers-reduced-motion: reduce` emulated. Animation that ignores it is a finding — and it's cheap to check.

### 8. Console and network
`browser_console_messages` and `browser_network_requests` on each screen. Errors in the console, failed requests, or a spinner that never resolves are UX findings even when nothing looks broken.

### 9. COG counts, measured rather than estimated
`dimensions.md` specifies counting "what's visible on first render at 375px" — which a code read can only approximate. From the DOM you can count it: decisions before progress (COG.1), functional completion paths (COG.2), and body-copy words (COG.4). Report the measured number and note that it was measured.

### Boundary with `a11y-audit`
This is the **UX-relevant subset**, not a conformance audit. It catches the accessibility problems that are also usability problems. Full WCAG 2.2 AA coverage — every criterion, every theme variant, screen-reader behaviour — is the `a11y-audit` skill's job. When this pass finds more than two or three accessibility issues, say so and recommend `a11y-audit` rather than expanding scope here.

---

## Recording observations in findings

Browser evidence **adds** an anchor; it never replaces `Where`.

```markdown
**C2 — Fee below the fold on mobile.**
- **Where:** `OfferDetailSheet.tsx` — line ~162
- **Observed:** `/offers/a3f9` at 375×812, logged out — fee needs 1.5 scrolls;
  Accept not visible on first paint
- **Impact:** The decision number sits below the decision point *(Recognition rather than recall)*
- **Fix:** Move `<FeeRow>` above `<VenueBlock>`; sticky action bar at ≤640px
```

Rules:
- **`Where` stays mandatory** when the repo is present. Code shows intent; the browser shows behaviour. A finding carrying both is close to unarguable.
- **`Observed` carries URL · viewport · state.** All three.
- **Emergent behaviour may carry `Observed` alone** — a focus trap arising from component composition, citable to no single line. Flag these; they should be rare. If most findings lack a `Where`, the walkthrough has drifted into a screenshot audit with extra steps.
- **Never write `Observed` for something you didn't observe.** Inventing a viewport measurement is the worst failure available here, because it looks exactly like evidence.

---

## Feeding the HTML export

Captures taken during this pass are the visuals for step 10b, and they're correctly framed by construction — you shot the state behind a finding you'd already written, rather than reverse-engineering a screenshot to fit.

Use the pins convention in the template. Screenshots from a logged-out pass carry no personal data, which makes them safe to embed in a shareable report — one of the quiet advantages of doing the public pass first.

---

## When to stop

- The app won't start, after two attempts.
- The surface needs a login. Note it; code-only for that part.
- The same tool call fails three times. Report and move on.
- You're exploring rather than auditing. The journey was defined in step 2 — walk it, don't wander.
