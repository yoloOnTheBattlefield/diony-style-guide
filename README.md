# Diony style guide

The tokens, type, and component recipes the shipped product actually renders.
Written so a mockup, a new surface, or an external page can be built without
re-deriving the system from source.

**[`index.html`](index.html) is the same guide with live swatches**, rendered
components, and a working mock of the app frame. Open it in a browser — it is a
single self-contained file with no build step and no dependencies, and it
follows your system light/dark setting the way the product does.

This repo is the shareable copy. The canonical one lives beside the code as
`STYLE-GUIDE.md` in the Diony platform monorepo; the paths quoted below refer to
that repo, so they are written as plain paths rather than links.

**Sources of truth** (this doc follows them, never the other way round):

| What | Where |
| -- | -- |
| Lime palette, status tokens, elevation, extended radii | `frontend/src/index.css` |
| The LIME / WARM token sets + accent-ramp rationale | `frontend/src/lib/themes.ts` |
| Base tokens, shadcn aliases, density scale | `@quddify/ui/dist/tokens/{colors,typography,spacing}.css` |
| Button / toggle / page / empty-state recipes | `frontend/src/components/ui/` |
| Frame + nav-item recipe | `frontend/src/components/sidebar.tsx` |
| Chart series palette | `frontend/src/components/crm/dashboard-charts.tsx` |
| Lead-status chip colours | `frontend/src/lib/lead-status.ts` |

---

## 1. Identity — one accent, spent deliberately

Diony is a high-contrast white/black operator UI with a single lime accent. The
palette is doing almost nothing on purpose: the lime is the only saturated thing
on screen, so it only reads as an accent while it stays rare.

- **Lime is a fill, never a foreground.** `#edfc47` on white is ~1.2:1. Lime
  text, lime icons, lime thin strokes and lime chart lines are all invalid. For
  lime-as-a-foreground use `--brand-strong` `#5e6b00` (5.9:1 on white); in dark
  mode `--brand-strong` *is* the lime, which clears 17:1 on near-black.
- **The default button is black, not lime.** Neutral carries the UI. The accent
  is spent on at most one thing per screen: the primary CTA, the active nav
  item's icon, an "on" toggle, an unread badge, the current step. SQTR-348
  pointed `--primary` at `--brand` and turned ~97 buttons lime, "Save" in
  Settings included — the accent then marked nothing.
- **The mark inherits `currentColor`, set to `--ink`.** Asymmetric-stem D on an
  80×96 grid, single path with an evenodd counter
  (`diony-mark.tsx`). No wordmark in
  the app chrome — the mark alone sits in the 56px sidebar header.
- **Black is off-black.** `#191a14`, a faint olive bias. Pure `#000` on `#fff`
  is 21:1 and reads harsh next to the lime.

---

## 2. Colour

Fifteen raw tokens, two modes. Everything themes off these; the shadcn-compat
aliases (`--background`, `--primary`, `--border`, …) point at them through
`var()`, so a mockup only ever needs the raw values.

### Core palette

| Token | Light | Dark | Role |
| -- | -- | -- | -- |
| `--shell` | `#f2f2ef` | `#0a0a09` | Ground under the chrome. The page panel floats on it. |
| `--cream` | `#ffffff` | `#121210` | Page + component surfaces (inputs, popovers, menus) |
| `--paper` | `#ffffff` | `#1a1a17` | Cards and the routed panel; read against shell, not cream |
| `--ink` | `#191a14` | `#f4f4ee` | Body text, the mark, default button fill |
| `--ink-soft` | `#3d3e35` | `#cfd0c7` | Secondary text, secondary button label |
| `--mute` | `#6f7066` | `#8f9086` | Meta text, table headers, inactive nav. 5.0:1 on white |
| `--line` | `#e4e4de` | `#2b2b26` | Every border, divider, input edge |
| `--line-soft` | `#f4f4f0` | `#1f1f1b` | Muted/secondary fills, table head, hover ground |
| `--brand` | `#edfc47` | `#edfc47` | The accent fill. Same in both modes |
| `--brand-soft` | `#f8fdd6` | `#242b06` | Tinted accent surface (selected card, callout) |
| `--brand-hover` | `#e5f53d` | `#e5f53d` | Accent hover — steps down in shade, never fades to white |
| `--brand-ink` | `#191a14` | `#191a14` | What sits ON the lime. 15.4:1 |
| `--brand-strong` | `#5e6b00` | `#edfc47` | Accent as a foreground: text, icons, focus ring, chart stroke |
| `--destructive` | `#d92d20` | `#ff6b6b` | Danger text + 10% tint fill |
| `--destructive-soft` | `#fdecea` | `#2e1414` | Danger surface |

### Status colours

App-level semantics, separate from the accent. Used for scores, outcomes, trend,
call/upload state. Before these existed, status UI hardcoded raw `emerald-*` /
`amber-*` utilities that didn't adapt to dark mode.

| Token | Light | Dark | Meaning |
| -- | -- | -- | -- |
| `--success` / `--success-soft` | `#047857` / `#ecfdf5` | `#4ade80` / `#0c2a1c` | Closed, on pace, up |
| `--warning` / `--warning-soft` | `#b45309` / `#fffbeb` | `#fbbf24` / `#2c2008` | Follow-up due, at risk |
| `--info` / `--info-soft` | `#1d4ed8` / `#eff6ff` | `#60a5fa` / `#0e1d33` | In progress, neutral state |

### Lead-status chips

Six colour tokens a workspace can assign to its own statuses. The recipe is
always **border 30% · fill 10% · solid text**:

| Colour | Classes |
| -- | -- |
| slate | `border-border bg-muted text-muted-foreground` |
| blue | `border-blue-500/30 bg-blue-500/10 text-blue-600 dark:text-blue-400` |
| green | `border-success/30 bg-success/10 text-success` |
| amber | `border-warning/30 bg-warning/10 text-warning` |
| red | `border-destructive/30 bg-destructive/10 text-destructive` |
| violet | `border-violet-500/30 bg-violet-500/10 text-violet-600 dark:text-violet-400` |

In a filter row only the **active** chip carries its status colour; the rest
render neutral (SQTR-374). A wall of red/amber/green counts has no entry point
and makes the loudest chip the least actionable.

### Semantic aliases

```
--background: var(--cream);      --foreground: var(--ink);
--card: var(--paper);            --popover: var(--paper);
--primary: var(--ink);           --primary-foreground: var(--cream);
--secondary: var(--line-soft);   --secondary-foreground: var(--ink-soft);
--muted: var(--line-soft);       --muted-foreground: var(--mute);
--accent: var(--line-soft);      --accent-foreground: var(--ink);
--border: var(--line);           --input: var(--line);
--ring: var(--brand-strong);     /* NOT --brand: a lime ring is invisible on white */
```

---

## 3. Surfaces and elevation

Depth is `shell < cream < paper` — three grounds, not a stack of shadows.

On light, elevation adds a two-layer shadow: a tight contact layer plus a wide,
very soft ambient one. A single blurry shadow is what makes a lifted surface look
cheap; the contact layer is what sells the lift.

```css
--lift-1: 0 1px 2px rgb(25 26 20 / 0.05), 0 12px 28px -18px rgb(25 26 20 / 0.25); /* panels, FAB */
--lift-2: 0 1px 2px rgb(25 26 20 / 0.06), 0 4px 10px -6px rgb(25 26 20 / 0.14);   /* active nav row, small cards */
```

In dark mode a drop shadow reads as dirt, so elevation switches to depth-by-tone
with only a faint contact edge:

```css
--lift-1: 0 1px 2px rgb(0 0 0 / 0.6), 0 12px 28px -18px rgb(0 0 0 / 0.8);
--lift-2: 0 1px 2px rgb(0 0 0 / 0.5);
```

---

## 4. Typography

Inter Variable with stylistic alternates on:
`font-feature-settings: 'cv11', 'ss01'`, antialiased. One family across the
whole product. Any column of figures gets `tabular-nums`; the lead workspace
additionally uses a mono face for figures.

| Role | Spec |
| -- | -- |
| Page `h1` | 30px / 600 / -0.025em (`text-3xl`), drops to 24px under 640px |
| Shell header `h1` | 20px / 600 / -0.015em |
| Card / section `h2` | 14px / 600 |
| Body | 14px / 400 / 1.5 |
| Meta | 12px, `--mute` |
| Table head + micro label | 10–12px / 600, uppercase, `--mute` |
| Figures | `tabular-nums`, -0.02em |

**Density matters.** The workspace shell runs tight: a 56px header, 32px
controls, 13–14px body. It is an operator tool people sit in all day — a mockup
with generous 16px body text and 48px buttons will not look like Diony.

---

## 5. Geometry

### Radius (`--radius` base = 8px)

| Step | Value | Used on |
| -- | -- | -- |
| `sm` | 4.8px | Inline tags |
| `md` | 6.4px | Nav rows, xs/sm buttons |
| `lg` (base) | 8px | Buttons, inputs, chips, stat cards |
| `xl` | 11.2px | The routed panel, card toggles |
| `2xl` | 14.4px | Detail sections, chat bubbles |
| `3xl` | 17.6px | Roleplay participant cards |
| full | 999px | Status pills, unread badges, avatars |

### Spacing tokens

| Token | Value |
| -- | -- |
| `--space-button-py` | 10px |
| `--space-input-py` | 12px |
| `--space-card-p` | 24px |
| `--space-dialog-p` | 24px |
| `--space-row-h` | 40px |
| `--space-section-gap` | 24px |
| `--space-field-gap` | 8px |
| `--space-field-stack` | 16px |

A `data-density="compact"` set exists in `@quddify/ui` (button 6px, card 16px,
row 32px) but the platform does not currently switch it on — the comfortable
values above are what ships.

### Page measures (`page.tsx`)

| Width | Max | For |
| -- | -- | -- |
| `narrow` | 672px | Forms, settings |
| `default` | 896px | Detail pages |
| `wide` | 1024px | Lists |
| `full` | 1152px | Dashboards |
| `table` | 1400px | The leads grid |
| `bleed` | none | Edge-to-edge boards |

Gutters: 16px, rising to 32px at ≥640px. Inside the CRM shell it is 24px
horizontal so the body lines up with the header title above it.

---

## 6. Components

### Buttons — 32px tall, 8px radius

| Variant | Recipe |
| -- | -- |
| `default` | `bg-primary text-primary-foreground` — black fill. The workhorse |
| `accent` | `bg-brand text-brand-ink hover:bg-brand-hover` — the one-per-screen CTA |
| `outline` | `border-border bg-background hover:bg-muted` |
| `secondary` | `bg-secondary text-secondary-foreground` |
| `ghost` | transparent, `hover:bg-muted` |
| `destructive` | `bg-destructive/10 text-destructive` — tint, not a red slab |
| `link` | `text-brand-strong underline-offset-4` — never `text-brand` |

Sizes: `xs` 24px · `sm` 28px · `default` 32px · `lg` 36px, plus square
`icon-*` equivalents. Focus is a 3px ring at 50% `--brand-strong` plus a solid
border. Press nudges the button down 1px. Disabled is 50% opacity, pointer
events off.

### Toggles (`toggle-button.tsx`)

Geometry matches `Button` (same radius, heights, focus ring), which is what makes
a toggle next to a button look like it belongs. Three shapes:

- **chip** — the default. Many can be on at once (filters, statuses), so the
  selected state stays neutral; spending the accent here means a screen of lime.
- **accent** — one-of-N pickers where the choice is the point (a call slot, a
  calling day). Lime fill under `--brand-ink`.
- **card** — large selectable tiles. A filled tile that size is fatiguing, so
  selection reads as a tinted surface plus a ring.

### Stat tiles

8px radius, 1px `--line` border, 16px pad, no shadow. Value 22px/600 tabular;
label 11.5px `--mute`; delta in `--success` or `--destructive`.

### Empty state (`empty-state.tsx`)

40px muted circle icon → 14px/500 title → 14px muted description (max ~38ch) →
inline CTA, all centred with 44px vertical padding.

---

## 7. Screen anatomy

The frame every screenshot sits in. Sidebar on `--shell` with no right border;
the routed page is a `--paper` panel with a 12px margin, 12px radius, 1px line
border and `--lift-1`. **That gutter of shell showing around the panel is the
single most recognisable thing about the app.**

| Part | Spec |
| -- | -- |
| Sidebar | 240px expanded / 64px collapsed rail. Transparent on shell, no right border. 56px brand header with a bottom rule, mark only |
| Nav row | 12×8px pad, 6px radius, 14px text. Inactive `--mute`. **Active lifts onto `--paper`** with `--lift-2`, 500 weight, ink text, icon in `--brand-strong` — never a filled lime block |
| Unread badge | Full-radius lime pill, 10px `--brand-ink` text, right-aligned. On the collapsed rail it degrades to an 8px lime dot |
| Panel | 12px margin off every edge, 12px radius, 1px `--line`, `--lift-1`, `--paper` fill. Below 768px it goes edge-to-edge with a mobile top bar |
| Shell header | 56px tall, bottom rule, 16→24px gutter. Title 20px/600, actions right. A second ~36px filter row underneath, same rule, holds the status chips |
| Data table | 13–14px, fixed layout. Head `--line-soft` at 40%, 12px muted labels, 12×6px cells. Rows divided by `--line` at 60%, 12×9px cells, no zebra |
| Lead workspace | Its own tighter world: 13px base, a 300px lead list pane, 11px pills at full radius, mono tabular figures. Scoped under `.lw`, mapped onto the same tokens |

The `.lw` subtree carries a hard reset (`.lw *` zeroes margin/padding) that ties
with a single Tailwind utility and wins on load order — a shared `<Button>`
dropped inside it silently loses all padding. Style controls there with the local
two-class idiom (`.lw .btn`, `.lw .minput`).

---

## 8. Charts

Recharts. Series use literal hexes rather than tokens, so they stay put across
themes. Chrome does track the tokens: grid `--border` dashed `3 3`, horizontal
only; axes stroked `--muted-foreground` with 11px ticks; bars 2–3px top radius.
Chart cards: 8px radius, 1px border, 16px pad, 14px/600 title, 12px muted
subtitle, no shadow.

| Series | Hex | Where |
| -- | -- | -- |
| `booked` | `#94a3b8` | Volume bars |
| `held` | `#6243ff` | Volume + close-rate bars |
| `closed` | `#16a34a` | Volume, outcome mix, score bands |
| `followUp` | `#f59e0b` | Outcome mix |
| `lost` | `#ef4444` | Outcome mix |
| `noShow` | `#64748b` | Outcome mix |

**Known drift:** `held` `#6243ff` is the *previous* brand purple, left over from
the warm theme. It is still what ships, so a faithful screenshot includes it —
but anything aspirational should swap it for a neutral or `--brand-strong`, and
keep lime out of thin strokes either way.

---

## 9. Producing mock screenshots

What makes a fake screenshot read as real:

- **Budget one lime element per frame.** Two lime things in one screenshot is the
  fastest tell that a mockup wasn't built from this system. The primary CTA *or*
  the active nav icon *or* the unread badge — pick one hero.
- **Keep the shell gutter.** Crop wide enough that the 12px band of `#f2f2ef`
  shows around the floating panel, with the sidebar on that same ground.
- **Light mode is the default look.** Dark is fully supported and shoots well for
  a "live call" or night-shift narrative, but the identity is white-and-lime.
- **Fill it with plausible sales data.** Named reps, real-looking company emails,
  cash in whole dollars, scores to one decimal, dates as `Aug 12`. Round numbers
  (100 leads, 50% close rate) look staged.
- **Never ship a real client's data.** Use invented names, or the synthetic
  *Northwind Group* demo tenant that exists for exactly this.
- **Numbers line up.** Any column of figures is tabular; currency and percentages
  right-align.
- **Density over drama.** 32px buttons, 14px body, 56px header, tight rows.
- **Don't invent chrome.** No breadcrumb bars, no top nav, no card grids with
  accent rails. The app is: shell → sidebar → one floating panel → header →
  content.

---

## 10. Paste-ready tokens

```css
:root {
  --shell:#f2f2ef; --cream:#ffffff; --paper:#ffffff;
  --ink:#191a14; --ink-soft:#3d3e35; --mute:#6f7066;
  --line:#e4e4de; --line-soft:#f4f4f0;
  --brand:#edfc47; --brand-soft:#f8fdd6; --brand-hover:#e5f53d;
  --brand-ink:#191a14; --brand-strong:#5e6b00;
  --destructive:#d92d20; --destructive-soft:#fdecea;
  --success:#047857; --success-soft:#ecfdf5;
  --warning:#b45309; --warning-soft:#fffbeb;
  --info:#1d4ed8;    --info-soft:#eff6ff;

  --radius:8px;               /* sm 4.8 · md 6.4 · lg 8 · xl 11.2 · 2xl 14.4 */
  --lift-1:0 1px 2px rgb(25 26 20/.05), 0 12px 28px -18px rgb(25 26 20/.25);
  --lift-2:0 1px 2px rgb(25 26 20/.06), 0 4px 10px -6px rgb(25 26 20/.14);

  --font-sans:'Inter Variable','Inter',ui-sans-serif,system-ui,-apple-system,sans-serif;
  font-feature-settings:'cv11','ss01';
}

.dark {
  --shell:#0a0a09; --cream:#121210; --paper:#1a1a17;
  --ink:#f4f4ee; --ink-soft:#cfd0c7; --mute:#8f9086;
  --line:#2b2b26; --line-soft:#1f1f1b;
  --brand:#edfc47; --brand-soft:#242b06; --brand-hover:#e5f53d;
  --brand-ink:#191a14; --brand-strong:#edfc47;
  --destructive:#ff6b6b; --destructive-soft:#2e1414;
  --success:#4ade80; --success-soft:#0c2a1c;
  --warning:#fbbf24; --warning-soft:#2c2008;
  --info:#60a5fa;    --info-soft:#0e1d33;
  --lift-1:0 1px 2px rgb(0 0 0/.6), 0 12px 28px -18px rgb(0 0 0/.8);
  --lift-2:0 1px 2px rgb(0 0 0/.5);
}
```
