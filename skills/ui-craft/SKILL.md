---
name: ui-craft
description: >-
  Practical UI craftsmanship and micro-interaction taste guidelines for desktop
  apps, floating utilities, web popovers, modals, and theme systems. Use when
  designing, reviewing, or refining UI hierarchy, color restraint, hover states,
  multi-level navigation, or settings entry points — especially to prevent both
  AI decorative clutter and over-corrected washed-out minimalism.
---

# UI Craft: Quiet Restraint with a Clear Anchor

Use this skill when building or refining an interface so it feels calm, deliberate, and tactile — avoiding both noisy decorative clutter and bloodless, anchor-free minimalism.

## 1. The Squint Test & Single Solid Anchor (Prevent Over-Restraint)

Removing borders, gradients, and competing badges is necessary, but stripping accent color down to a 2 px sliver leaves the screen flat and makes dark/light themes indistinguishable.

- **Run the squint test:** Blur your eyes (or view the UI at 50% scale). You should immediately spot **one** clear, confident visual anchor carrying the active theme's solid accent color.
- **One primary protagonist per layer:**
  - Never light up 4–5 unrelated regions with the solid accent at once (logo + tab + sub-tab + hover outline + footer badge).
  - Never drop to ~0% accent either. Give **one** high-value anchor (such as the active primary tab pill or the modal's primary submit button) a clean, flat solid accent fill with high-contrast text.
- **Secondary actions step back:** When the screen already has a solid accent anchor (e.g., an active tab pill), demote toolbar actions on the same view (e.g., `+ Add`) to a soft tinted surface (`accent_soft`) or ghost style, reserving solid fill for hover or the modal's final commit CTA.

## 2. Chromatic Safety Over Vivid Content (Theme-Tinted Hover)

Hover states must adapt to what sits inside the cell:

- **Never put a high-saturation solid accent fill behind colorful content** (emojis, avatars, illustrations, rich icons). Green emojis disappear on green fills; warm yellow/red icons clash harshly against bright backgrounds.
- **Avoid sterile monochrome grey across every theme** when the product supports multiple color themes — it severs visual kinship with the active theme.
- **Sweet spot — subtle theme-tinted wash:** Use the active theme's accent at **12%–17% opacity** (`rgba(accent, 0.14–0.17)` in dark mode, `0.12–0.15` in light mode) with **no border** and unchanged foreground text. Reserve the full solid accent fill for brief click-confirmation flashes.

## 3. Mutually Exclusive Multi-Level Navigation

When two navigation rows sit directly above one another (e.g., primary tabs over sub-categories), they must use **distinct visual forms** so parent and child never blur together:

- **Solid Pill (Level 1) + Plain Bold Text (Level 2):** Primary active tab uses a flat solid accent capsule; active sub-category drops its box entirely and uses crisp bold primary text (inactive in muted text).
- **Underline Indicator (Level 1) + Soft Neutral Pill (Level 2):** Primary active tab uses a crisp bottom hairline indicator; active sub-category uses a subtle neutral fill.
- **Avoid:** Two stacked rows of pill boxes, or a recessed segmented-control track for more than 4 tabs (recessed tracks feel heavy once stretched across 5–7 items).

## 4. Micro-Interaction Stability (Beyond Static Screenshots)

Static visual audits miss motion and pointer edge cases. Enforce these interaction defaults:

- **Zero-flicker sticky hover for auxiliary bars:** Whenever a footer, status bar, or preview strip displays details for the hovered grid/list item, **never clear it to blank** while the pointer crosses the 4–8 px gap between items or briefly leaves the grid. Latch onto `last_hovered_item` so the bar stays rock-solid; reset only on tab/category switch, search change, or empty list.
- **Never hijack an existing input for an unrelated task:** A search bar is for searching. Creation/editing flows (e.g., adding a custom phrase) deserve their own dedicated modal or composer.
- **Cut self-evident UI copy:** Do not explain universal conventions (`Click to insert`, `Click × to close`, `Press Tab to switch fields`, `Ctrl+V to paste`). Keep the shortcuts working silently without cluttering the interface with tutorial prose.

## 5. Quiet Surfaces & Low-Frequency Entry Points

- **Remove resting boxes on dense grids:** Let icons, emojis, and compact list items sit directly on a flat, quiet canvas. Paint surfaces only on hover, selection, or click.
- **Lead with the job, not a brand banner:** In quick-invoke utilities (popovers, command palettes, pickers), skip the decorative logo/title header so the eye lands directly on search or selection.
- **Single-column rows for variable-length text:** Use airy single-column rows (primary value left-aligned, muted metadata right-aligned, subtle delete action on hover) instead of cramped multi-column bordered cards that truncate commands or phrases.
- **Tuck low-frequency preferences out of the main flow:** Theme switching and default-tab settings do not deserve a top-level tab, yet should remain discoverable without editing config files manually. Place a low-contrast vector tune/sliders icon at the trailing edge of the navigation bar; clicking opens a compact modal with live-preview theme swatches that auto-save atomically.

## 6. Pre-Ship Visual Self-Audit

Before finalizing any UI change, render real captures (both dark and light themes if supported) and check every item:

1. **Squint test:** Is there exactly one unmistakable accent anchor on screen, and can themes be told apart at a glance?
2. **Chromatic safety:** Do colorful icons/emojis stay crisp and un-clashed in both resting and hovered states?
3. **Hierarchy separation:** Do adjacent nav levels use distinct visual treatments?
4. **Pointer sweep:** Does sliding the cursor across item gaps cause any status bar or preview area to flash blank?
5. **Copy hygiene:** Is every remaining word necessary for the task (zero redundant shortcut tutorials)?
6. **Zero font/glyph surprises:** Are UI control icons (search, close, settings) drawn as vectors or verified glyphs rather than fragile PUA codepoints?
