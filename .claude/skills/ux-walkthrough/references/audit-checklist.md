# Audit Checklist — patterns to scan for

Use this as a mental scaffold while reading the surface files. It's not exhaustive — it's the patterns that have produced findings in past audits.

---

## Universal (every persona, every surface)

- **Loading states.** Skeleton card matching the real component shape — not bare "Loading…" text. From May 2026: I4 (`GroupList` had text loading state).
- **Error states.** Recoverable with a Retry action. Not just a Toast that vanishes. Reference: `Venues.tsx` Retry button.
- **Empty states.** Warmer than "No results" — short copy plus a call-to-action when one exists.
- **Mobile gating.** Search for `hidden sm:` and `hidden md:` — anything critical hidden at mobile width is a finding for mobile-first personas (Jamie always).
- **Focus rings.** `focus-visible` on every interactive element. Especially the custom buttons that don't extend shadcn `Button`.
- **Touch targets.** `min-h-11` (44px) on mobile tap targets. Most common offender: icon-only buttons.
- **Tooltip-only meaning.** If a piece of UI (badge, icon) only makes sense with a tooltip, the tooltip is mandatory — never just colour.
- **Status by colour alone.** Audit any badge / pill / dot that doesn't pair colour with a text label or icon.
- **Inline form validation.** When a button is disabled by a form condition, the user must be able to see *why*. May 2026 I2 — Share disabled with no hint.
- **Optional field markings.** `(optional)` in muted label text. No asterisks on required.
- **Dropdown alignment.** Trigger on the left → `align="start"`, trigger on the right → `align="end"`. Wrong alignment causes off-screen spills on mobile.

---

## Priya (MD) — patterns to scan for

- **Coverage at a glance.** Can she see the gig's coverage status without opening detail? Look for Covered / Pending / Offered badges on `GigCard` and list rows.
- **Required field discoverability.** In multi-step forms (Add Gig, Share), is the *required* field visible above the fold, or does she scroll past optionals to reach it? May 2026 C1 — Dep Fee was after group selection.
- **Recipient confirmation.** "Send" / "Share" button — does it confirm scope ("Send to 3 deps") or stay generic ("Send")? May 2026 C2.
- **Bulk and retry.** Re-post a depped-out slot, withdraw an offer, undo a decline — these should exist and be one tap.
- **Owner-only actions on shared gigs.** Delete / Edit / Post should hide for non-owners. Check `gig.isShared` gating.

## Jamie (Dep) — patterns to scan for

- **Above-the-fold trinity:** when, where, fee. On `OfferDetailSheet` and `OfferListView` rows.
- **Decision speed.** Accept / Decline reachable in ≤1 tap from a notification. May 2026 C3 — list-row Accept hidden on mobile.
- **Fee absent vs zero.** "TBD" or "—" displayed when fee is null / 0 — never a blank space (looks like a bug). May 2026 C4.
- **Confirmation finality.** Post-accept state is *definitive*: title flip ("You're confirmed!"), checkmark, calendar CTA. Not just a toast.
- **Conflict warning before accept.** `DateConflictWarning` rendered above the Accept button. Reference: `useDateConflicts` hook + `OfferDetailSheet`.
- **Role explanation.** Role on this gig is shown plainly, with a tooltip if it differs from the dep's primary instrument. (May 2026 I5 — was paragraph, became tooltip.)

## Alex (Freelance Gig Seeker) — patterns to scan for

Only relevant when Job Board / Apply / public-facing surfaces are in the audit scope.

- **Trust signals before signup.** Real venue names, real band names, dates that aren't months in the past. If the public Job Board looks like a demo, Alex bounces.
- **Fee visible without auth.** `AvailableGigCard` should show fee at glance. The Apply gate goes *after* the decision, not before.
- **Filters are scannable.** Date / location / instrument / fee filters. If filters drop empty result sets without explanation, Alex assumes the platform is dead.
- **Application flow is single-screen.** No multi-step wizard. From "Apply" tap → submission confirmation in ≤2 screens.
- **Confirmation is definitive.** "Application received" with a path forward (you'll hear back / view your application). Not just a toast.
- **Profile setup is progressive.** Alex doesn't need a full bio to apply — minimum viable profile (instrument + name + maybe one credit) gets him through. Extended profile prompts after the first application, not before.
- **Empty state for "no matching gigs".** Friendly copy, "broaden your filters" CTA. Not bare text.
- **Signup-from-share-link path.** When a band shares a private link with Alex (who isn't yet a user), the post-signup flow lands him at the gig he was invited to — not the homepage.

## Cal (Band Member) — patterns to scan for

- **List-level conflict badge.** A `⚠ Conflict` badge on `GigCard` and list rows when two gigs share a date. May 2026 C5.
- **Dep-out coverage visibility.** When Cal deps out and someone covers, his card shows "Covered by {name}". May 2026 I6.
- **Fan-out of dep-out notifications.** Verify the whole band gets `member_depped_out` notifications, not just the owner. Reference: `useDepOut.ts`, `getBandMembersToNotify()`.
- **Shared-view permissions.** On a shared gig in Cal's diary, owner-only actions hide and the "shared via {band}" indicator shows.
- **Pre-availability signal (gap).** No way for Cal to mark dates unavailable in advance. Flag as roadmap, not as a Critical — this is a feature, not a bug.

---

## Visual / system design — patterns to scan for

- **FormSidePanel usage.** Any side panel that doesn't use this shared component. Reference: GigDetail, OfferDetail, GroupItem, VenueDetail.
- **Card flatness.** `shadow-sm` / `shadow-md` on Cards in chrome (vs hover lift) — flatten unless it's a hover state.
- **Stagger animations.** Lists without `staggerListContainer`/`staggerItem`. May 2026 #9 — `GigCardGrid` lacked it; `GigListView` already had it.
- **Hover lift.** `hover:-translate-y-0.5` on cards, `hover:bg-{primary}/5` on pills. References: `docs/DELIGHT-OPPORTUNITIES.md`.
- **Raw colour scales.** `bg-blue-500`, `text-gray-700`, etc. in chrome — should be semantic tokens.
- **Motion accessibility.** Animations without `prefers-reduced-motion` handling. Check `src/index.css` globals.

---

## Surface-specific cues

### Add / Edit Gig
- Step indicator copy matches what's gated by the Next button (May 2026 I1 — Step 1 Next is gated by location which lives on Step 2)
- Venue picker autocomplete + free-text fallback works
- Required fields visible without scrolling

### Share flow (`ShareWithGroupContent`)
- Fee field reachable as soon as a roster is selected
- Recipient count on the action button
- Ordered mode discoverable (tip text or progressive disclosure)
- Inline reason on disabled action

### Offers (`OfferListView` / `OfferDetailSheet`)
- Mobile quick-actions present at list width
- Fee always rendered (TBD when absent)
- Conflict warning above the Accept button
- Definitive accept confirmation
- Decline + Undo on the list

### Groups
- Loading state is skeleton cards, not text
- Member view shows the role/permissions explanation
- Roster ordering is drag-and-drop with clear affordance

### My Gigs (`GigList` / `GigListView` / `GigCardGrid`)
- Conflict badge on cards and list rows
- Coverage / Pending / Offered badges with tooltips
- Stagger on the list / grid
- Hover lift on cards
- Search and date filters present + responsive

### Notifications
- Body never falls back to literal "Gig" string (means a merge function returned undefined upstream)
- Icon present in both `NotificationsPanel.tsx` and `Notifications.tsx` (legacy split)
- Deep link works to the source object

### Job Board (`AvailableGigCard`, `Board.tsx`, filters)
- Fee visible at card level without signup
- Real-data trust signals (venue names, band names, dates)
- Filter empty-state has helpful copy + Clear Filters action
- Apply button reachable in 1 tap from the card
- Card hover lift (`-translate-y-0.5`)
- Application flow: ≤2 screens to confirmation

---

## Things that look like findings but aren't

- **Long help text in popovers** — fine if it's user-initiated (tooltip on hover/tap). Only flag inline paragraphs that load on every render.
- **Two different empty states.** Sometimes intentional — search empty vs list empty are different.
- **Mobile layout differences.** Audit at 375px. If the desktop layout collapses *correctly* to mobile, that's design working — not a finding.
