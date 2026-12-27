# Design System — *Nice Guys Win* (Track 1: The Editorial Story)

## 1. Visual Anchor
**Reference:** *The New York Times* Longform ("Snow Fall") × *Kinfolk* / *The New Yorker* Print

Opening the link should feel like opening a quiet, museum-grade hardcover biography — never a software dashboard or cluttered web app. Nothing competes with the reading experience.

## 2. Color Palette (Archival Print)
| Token | Value | Role |
|---|---|---|
| `--paper` | `#FAF7F2` | Warm archival ivory page ground |
| `--paper-warm` | `#F3EDE3` | Subtle callout / archive section surface |
| `--ink` | `#1C1917` | Primary reading text (warm charcoal, never harsh `#000`) |
| `--ink-muted` | `#6B645C` | Captions, chapter numbers, dates, metadata |
| `--accent` | `#9A5B32` | Heirloom terracotta / aged leather accent (links, progress bar, drop caps) |
| `--rule` | `#E3DCD0` | Delicate `1px` hairline dividers |

## 3. Typography
* **Display & Body Serif:** `'Newsreader', Georgia, 'Times New Roman', serif` (optical sizing enabled for crispness at both `64px` display and `19px` body).
* **UI & Archival Sans:** `'Inter', -apple-system, BlinkMacSystemFont, sans-serif` (reserved strictly for small-caps eyebrows, dates, captions, chapter drawer, and media archive labels).
* **Reading Measure:** `max-width: 65ch` centered column, `font-size: clamp(1.06rem, 0.98rem + 0.35vw, 1.2rem)`, `line-height: 1.78`.
* **Drop Caps:** First paragraph of each chapter opens with a quiet serif drop cap in `--accent`.

## 4. Narrative & Voice Anchor
**Reference:** Mitch Albom (*Tuesdays with Morrie*) × Laura Hillenbrand (*Unbroken*)
* **Mitch Albom:** Short, plain, deeply human sentences; framed around sitting with Grandpa Bill at **The Covington** in January 2023 over tomato soup, pecan praline ice cream, and 5.8 hours of voice memos.
* **Laura Hillenbrand:** Scene-driven storytelling built 100% from primary records (1927 birth certificates, *USS McCracken*, the 1949 Tarrytown bridge game, 1972 Paris *"NO!!!"*, law school at 50, Grandma waking up for baby Parker) without inventing a single fact or quote.
* **Anti-Clutter Rule:** No multi-tab dashboards, no sidebars, no card grids inside the story. Voice-memo quotes appear as quiet indented pull-quotes. Photos break out cleanly (`min(92vw, 900px)`) with archival captions and tap-to-zoom native `<dialog>` lightbox.

## 5. Print & Epilogue
* Full `@media print` stylesheet hides navigation/lightbox and formats cleanly as a keepsake printout.
* `#family-videos` sits at the end as a calm **Family Archive** epilogue linking the 5 digitized home movies, 10 California voice memos, and downloadable heirloom PDF.
