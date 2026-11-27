---
name: readme-visual-craft
description: >-
  Craft open-source README layouts, Hero showcase banners, and multi-theme
  gallery graphics that remain crisp and legible inside GitHub's ~850 px
  markdown column. Use when designing README structure, generating product
  hero images, composing theme comparisons, or calibrating typography inside
  documentation graphics.
---

# README & Showcase Visual Craft

Use this skill when designing GitHub `README.md` layouts and programmatic showcase graphics (Cairo/Pango, HTML-to-PNG, Figma exports) so visuals stay sharp, legible, and maintainable in real browsers.

## 1. Calibrate Typography to the Real Browser Container (Never 1:1)

GitHub's `.markdown-body` column renders at roughly **`830–890 px` CSS width** (`16 px` body copy, `13.6 px` code font). A `1600 px` wide banner is downscaled to **`~0.53×`** in real browsers.

- **Exact sizing math (96 DPI / Pango `pt` on a `1600 px` canvas):**
  $$\text{Rendered CSS px} \approx \text{pt} \times 1.333 \times 0.53 \approx \text{pt} \times 0.71$$
  Conversely, multiply your target GitHub CSS pixel size by **`~1.42`** to choose the source `pt` size:
  - **Minimum legible caption / label** (`12–13 CSS px`, matching GitHub code font): **`17–18 pt` minimum**.
  - **Secondary subline / UI snippet text** (`11–12 CSS px`): **`15.5–17 pt`**.
  - **Section heading / hero headline** (`19–26 CSS px`): **`26–36 pt`**.
- **Hard rule:** Never place `8–11 pt` annotations, preset IDs, or micro-footers inside a `1600 px` banner — they shrink to `6–8 CSS px` and blur on 1080p monitors. If the surrounding Markdown already states a detail (like copyable preset IDs or feature lists), delete it from the image rather than shrinking it.

## 2. Hero Banner Discipline (Less Density, Bigger Product)

A README Hero image is a product storefront, not a crowded flyer.

- **Widescreen proportion (`~2:1`, e.g. `1600×820`):** Fits inside the first viewport above the fold alongside the title and badges.
- **Left column — at most 3 text tiers (+ optional trigger snippet):** Brand mark + name, 1 crisp headline, 1 short subline. Omit 4-card metric grids and 5 tech-stack pills inside the image — those belong in README badges and prose.
- **Right stage — 1 hero window + at most 1 secondary window:** Enlarge the primary UI capture to `1.1×–1.15×` native scale so real UI details read effortlessly. Never stack 4 miniature windows with floating callout pills.
- **Optical edge alignment:** When layering a foreground window over a background window, check exact row coordinates so the foreground border never slices halfway across text lines or emoji/icon faces.
- **Quiet backdrop:** Match the product's own restraint (flat dark/neutral canvas + at most one subtle ambient backlight behind the product stage; skip decorative neon blobs and busy dot grids).

## 3. Cascading Card Deck for Multi-Theme Galleries

When showcasing 4–8 color themes that share the **same layout**, a uniform `3×2` grid shrinks every window to postage-stamp size (`~250 px` wide on GitHub).

- **Use a staggered cascading deck instead:**
  - Draw every theme at large **`~1.04×`** scale, stepping horizontally so each back card exposes its feature-rich left slice (active accent tab + hovered item + footer), with the flagship theme displayed in full at the front right.
  - **Alternate Light and Dark cards** (`Light → Dark → Light → Dark → ...`) and cast a soft directional shadow from each card onto the one behind it so every overlapping edge separates cleanly.
  - Anchor one large, crisp theme label (`>= 18 pt` bold + accent dot) directly below each exposed strip.

## 4. README Structure: Focused Visuals + Native Markdown (Not a Mega-Poster)

Prefer **1 Hero Banner + modular paired visuals + native Markdown** over one giant `1600×4000` promotional poster:

1. **Why native Markdown wins for text:** Browser `Ctrl+F`, GitHub/Google search indexing, one-click browser translation for international users, crisp rendering on mobile GitHub apps, and zero image re-layout when fixing a typo.
2. **Pair screenshots directly with capabilities:** Avoid dumping 6 raw screenshots in a wall above a separate bullet list. Use a `2×2` HTML `<table>` where each screenshot sits immediately above a bold title and one crisp sentence.
3. **Put Quick Start high and fold secondary paths:** Lead with the fastest path (AI-assisted setup or one-line release installer), and collapse distro-specific build deps or secondary package managers inside `<details><summary>` blocks.
4. **Use compact tables for structured catalogs** (tabs, themes, CLI flags) rather than long prose bullet walls.

## 5. Clean-Room Captures & Mandatory Read-Back

- **Isolate demo state:** Always render public showcase PNGs against a clean temporary `$HOME` with curated example data so personal phrases, history, or paths never leak into public assets (remember to symlink user font dirs if fonts live in `~/.local/share/fonts`).
- **Always visually inspect every rendered PNG** at actual proportions before committing or publishing — catch glyph fallbacks, clipped labels, tight bottom margins, and awkward overlaps immediately.
