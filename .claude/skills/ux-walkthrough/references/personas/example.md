# Example Context — Personas + Design System

This is an **example persona pack** showing the format the skill expects. Copy it to
`references/personas/<your-project>.md` (matching your repo name) and replace the contents with
your own product's personas and design system. Mission statements are direct quotes — use them
verbatim as section headers in the walkthrough doc so each persona's context anchors the findings
beneath.

The product below is a fictional **checkout flow for an online shop**, used only to demonstrate the
structure.

---

## Personas

Pick the personas that match the surface you're auditing. Skipping a persona is fine — note it in the
executive summary with one sentence ("Returning customer is out of scope — no account surface touched").

### Sam — First-time Buyer

> "I just found this product from a link. I want to buy it without making an account or hunting for the total."

**Context:** Arrives from a search result or shared link, usually on mobile. Has low patience and no
existing trust in the brand. If the checkout asks for an account before showing the total, or hides the
delivery cost until the last step, they abandon the basket.

**Primary surface:** Product page, Basket, Guest checkout, Payment step

**Worst case:** Reaches the payment step, sees an unexpected delivery fee for the first time, and leaves.

**What they value:** Total cost (including delivery) visible early, guest checkout, a clear single primary
action on each step.

### Jordan — Returning Customer

> "I've bought here before. Just let me reorder with my saved details in under a minute."

**Context:** Has an account and saved payment details. Shops on desktop during the working day. Wants speed
and confirmation, not re-entry. Gets frustrated if saved details aren't pre-filled or order status is unclear
after paying.

**Primary surface:** Account, Saved addresses, Reorder, Order confirmation

**Worst case:** Has to re-enter a saved address because the form didn't pre-fill, and isn't sure the order
went through.

**What they value:** Pre-filled saved details, one-tap reorder, a definitive "Order confirmed" state with a
reference number.

---

## Design System — what to check against

Replace this section with your project's real tokens, surfaces, typography, motion, and component patterns.
The walkthrough checks the audited screens against these.

### Tokens
- Define semantic tokens (e.g. CSS variables for light and dark themes).
- Use semantic classes (`bg-background`, `text-muted-foreground`, `border-border`) — not raw colour scales
  for chrome / layout.
- Communicate status with text or icon, never colour alone.

### Surfaces
- Card radius, button radius, base radius — list your real values.
- Note shadow vs flat-border conventions.

### Typography
- Heading font and weight, body font, the scale contrast between them.

### Motion
- Page transition and list-stagger patterns, easing, duration, and a `prefers-reduced-motion` fallback.

### Component patterns
- Name the premium / canonical components the audit should expect (e.g. a shared form panel, a card badge
  system) so any screen that re-invents them gets flagged.

### Design principles
1. Content first — every element earns its place.
2. Scannable — strong hierarchy, glanceable density.
3. One clear primary action per screen.
4. Simple changes only — minimal diff.

---

## Anti-patterns to call out

- Raw colour scales (`bg-blue-500`) in chrome / layout where a semantic token belongs.
- Status communicated by colour alone (no text or icon).
- Loading states with bare text instead of skeletons.
- Critical actions hidden on mobile (`hidden sm:flex` on primary controls).
- Generic indigo/purple gradient "AI slop" aesthetic.
- Animations without a `prefers-reduced-motion` fallback.
