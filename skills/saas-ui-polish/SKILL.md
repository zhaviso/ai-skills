---
name: saas-ui-polish
description: Catches and fixes the "vibe-coded" tells that make AI-generated SaaS dashboards, admin panels, pricing pages, and landing pages look amateurish — emoji-as-icons, harsh AI-picked colors, duplicated KPIs, bloated sidebars, oversized side flyouts for tiny forms, dead/non-interactive cards, confusing pricing tiers, and generic bar charts. Use this whenever building, redesigning, or reviewing any SaaS dashboard, admin UI, settings page, pricing/billing page, analytics view, or marketing landing page — even if the user just says "build a dashboard" or "make a pricing page" without mentioning design quality. Also use when the user explicitly asks to review, audit, or critique a UI, or asks "does this look AI-generated" or "does this look vibe-coded."
---

# SaaS UI Polish

AI defaults produce working UIs with a recognizable set of tells: emoji icons, neon color picks, duplicated stats, oversized flyouts for two-field forms, and pricing tables that bury the price under a big plan name. None of these are *wrong* exactly — they just read as unpolished the moment a real designer looks at them. This skill is a checklist of the specific tells and the professional pattern that replaces each one.

Apply this in two modes:
- **Generating new UI**: bake these patterns in from the start instead of reaching for the AI defaults.
- **Reviewing existing UI**: scan for these tells, report what you find, and apply the fixes directly in the code unless the user asked for a report only.

## 1. Icons & color

**Tell:** emoji used as functional icons (📊 💰 🚀); bright, mismatched, or generic-dark-blue color schemes picked without reference to a brand palette.

**Fix:**
- Replace emoji with a real icon set — Lucide or Phosphor — matched in stroke width and size across the whole UI.
- Don't use color as decoration (a vivid icon background, a gradient button for no reason). Use color *functionally* — in a sparkline, a status dot, a chart segment — so every colored pixel is carrying information.
- Pick one or two muted, intentional brand tones (deep slate, forest green, warm neutral) instead of defaulting to bright blue. If the project already has a palette or theme, use it instead of introducing a new one.

## 2. Layout & information hierarchy

**Tell:** the same KPI shown twice on one screen; sidebars cluttered with billing, account settings, and profile info competing with primary navigation.

**Fix:**
- Each metric appears once per viewport. If a number matters in two contexts, link to the detail view instead of repeating the number.
- Sidebars carry only frequent, primary navigation. Move billing, account settings, and usage into a single account popover (click an avatar/name to open it) rather than permanent sidebar real estate.
- On data-row cards/lists: collapse multiple action buttons into one ellipsis (`⋯`) menu, right-align numeric metrics, center dates, and turn wide category labels into compact icons.

## 3. Component choice: modal vs. side panel

**Tell:** a full-height slide-out panel used for a form with only 2-3 fields, leaving most of the panel empty.

**Fix:**
- Match the component to content density. A handful of fields → a centered modal dialog. A panel/flyout is for content that's genuinely long or needs to show context alongside a list (e.g., a record detail view).
- Hide advanced/optional fields behind a collapsed "Advanced options" toggle or accordion rather than showing every field by default — this keeps the modal small and keeps cognitive load low for the common case.
- Leave deliberate room in the layout for fields you know are coming later (e.g., a toggle between two related options) rather than retrofitting the layout when they arrive.

## 4. Billing, usage & pricing architecture

**Tell:** static cards that show a number but do nothing when clicked; pricing tiers where a "cheaper-sounding" plan name actually costs more than a pricier-sounding one due to missing discount context; five or more overlapping plan tiers.

**Fix:**
- Every card on a usage/billing page should be either genuinely interactive or replaced with a chart. A doughnut chart showing quota used/remaining communicates more at a glance than a static number card and isn't a dead element.
- Separate "Usage" and "Billing" into their own tabs rather than mixing analytics and payment info on one screen.
- Limit pricing to 3-4 tiers max. If two tiers overlap in audience, merge or drop one.
- In the pricing table: make the **price** the largest, boldest element on each plan card and shrink the plan *name*. Buyers scan for the number first.
- Name tiers by buyer intent, not internal vocabulary ("Enterprise" reads better than "Business" for a top tier).
- Show the upgrade path explicitly: state what the next tier up unlocks that the current selection lacks.
- Keep billing email and payment method management visible near the bottom of the billing page — these are the two things every admin eventually needs to find.

## 5. Analytics & landing page presentation

**Tell:** a plain bar chart for geographic/multi-dimensional traffic data; landing pages built from flat stock imagery or raw screenshots.

**Fix:**
- For geographic data, use a shaded heatmap with a left-aligned data table alongside it, not a bar chart — bar charts flatten the spatial dimension that makes geo data interesting.
- Offer a quick toggle to break an aggregate metric down by its components (e.g., total clicks → per-link clicks). This is usually a small addition to existing data and meaningfully increases perceived polish.
- For landing page hero imagery, use a styled product mockup with a slight 3D skew/perspective rather than a flat screenshot — and pull mockup content from real, already-redesigned screens (analytics view, a polished feature) rather than placeholder graphics.

## Applying this when reviewing

When asked to review/audit a UI (or when you notice these tells while doing other UI work), check each of the five categories above against the actual code or screenshots, then:

1. List what you found, organized by category, each with a one-line "why this reads as vibe-coded" and the specific fix.
2. Apply the fixes directly in the code — this skill defaults to fix-in-place, not report-only. Skip a fix only if it requires a design decision only the user can make (e.g., which brand color, which icon set if the project doesn't already have one) — ask briefly rather than guessing.
3. If the codebase already has a chosen icon library, color palette, or chart library, use it. Don't introduce a second icon set or charting library alongside an existing one.

## Quick reference

| Category | Vibe-coded default | Professional pattern |
| :--- | :--- | :--- |
| Icons | Emoji | Lucide / Phosphor, consistent stroke |
| Color | Bright/generic, decorative | Muted brand tones, color carries data |
| Layout | Duplicated KPIs, cluttered sidebar | One metric per spot, nav-only sidebar, account popover |
| Overlay | Sparse full-height flyout | Modal for few fields, progressive disclosure for advanced ones |
| Cards | Multiple visible buttons | Ellipsis menu, right-aligned stats |
| Pricing | Small price, large plan name, 5+ tiers | Large price, small plan name, 3-4 tiers, explicit upgrade path |
| Charts | Generic bar chart for geo data | Heatmap + left-aligned table |
| Landing visuals | Flat screenshots | Skewed 3D product mockups |
