# Mokza Studio website redesign: Cobalt identity, light and dark

Status: PR 1 (tokens and theme engine) built on branch `redesign/cobalt-tokens`; PRs 2-7 not started. Written 2026-12-06 from a full read of the repository on
`mozora/verify-supabase-ca` (same site code as `main` at 3b5bc10).

Goal: replace the current indigo/purple look with a cobalt-blue studio identity, with two
equally designed themes, applied to every part of the site: public pages, header, footer, modals,
admin panel, Office Hub, the Workspace tools, and the loading, toast and empty states.

---

## 1. What exists today

| Area | Files | Notes |
|---|---|---|
| Public SPA (vanilla JS, no framework) | `index.html`, `public/js/app.js` (2,614 lines), `public/js/admin.js` (757), `public/js/hub.js` (533), `public/api-client.js` | Pages are HTML strings built in `render*()` functions and swapped into `#pageContent`. Routing is `?page=` + `changePage()` + `history.pushState`. |
| Stylesheet | `assets/style.css` (1,068 lines) | One file. Tokens at the top (`:root` = dark, `[data-theme="light"]`), then components, then three later "compat / v2" layers that re-declare earlier rules (`.admin-panel` is defined 3 times, `.btn-primary` twice, `.verified-img` twice). |
| Theme | inline script in `index.html` `<head>`, `initTheme/applyTheme/toggleTheme` in `app.js:1148` | Already correct in principle: `data-theme` on `<html>`, `localStorage['mokza_theme_forced']`, OS preference when nothing is saved, live follow of OS changes. Only one sun/moon button, no transition, no `color-scheme`. |
| Pages | `home`, `about`, `contact` (general + project request tabs), `community`, `roblox`, `creations` (projects grid + search), `tos`, `workspace` (iframe), plus a generic page for admin-created nav links | Most page bodies are admin-editable "feature cards" and "custom elements" stored in the shared state. |
| Overlays | auth modal, account modal, element modal (all admin forms), admin side panel, Office Hub (full-screen, `hubx-*` v2 shell), Settings modal, mobile drawer, toasts, auto-save pill, edit-texts banner, loading screen, back-to-top, scroll progress | |
| Workspace tools | `workspace/index.html` (Nexus, 2,608 lines), `mokza-clock`, `mokza-devforge`, `mokza-nexus-mail`, `mokza-notepad`, `mokza-passwords`, `mokza-snippets` | Seven standalone HTML apps loaded in an iframe. Each has its **own** palette (indigo `#5E6AD2`, `#5B8DF6`, `#4A80F5`, cyan, mint...), own fonts (Plus Jakarta Sans, Syne, DM Mono, Fira Code) and is dark-only. None reads `data-theme`. |
| Mozora | `mozora/` (React 19 + Vite) | Reads the host tokens from `assets/style.css` at build time through `mozora/vite-plugin.mjs` (only the `:root` and `[data-theme="light"|"dark"]` blocks). Has axe tests in both themes. Keeps its own `--mz-*` accent on purpose (`docs/mozora-design.md`). |
| Data | `website_state` table, one JSON blob (`saveToFirestore()` -> `/api/website-state/save`) | No server-side schema for projects/cards, so new optional fields are backward compatible. |
| i18n | `state.translations.en/es/fr` in `app.js` | Every new string needs three entries. |

Inline styling to clean up: 99 `style="..."` attributes in `app.js`, 32 in `admin.js`, 3 in `hub.js`,
9 in `index.html`; about 20 hardcoded colours in the `hubx-*` block (`rgba(127,127,160,...)`,
`#3ecf8e`, `#f0616d`, `#f5b041`); emoji used as UI icons (`📢`, `💡`, `🚨`, `📦`, `✓`, `✗`) in about 160 places
across `app.js`/`admin.js`; `--shadow-sm` and `--shadow-lg` are used but never defined.

### Existing bugs the redesign will touch anyway

- `renderFooter()` and `renderLanguageSelector()` write into `#footerLinks`, `#footerCopy`, `#langSelector`,
  `#mobileLangWrap`, none of which exist in `index.html`. Result: the footer never translates, never
  shows the ToS link, and **the EN/ES/FR switcher is never shown**.
- `updateStaticTranslations()` targets `#devToggleLabel`, `#adminBtnLabel`, `#editTextsBtnLabel`, which
  also do not exist, so those header labels stay English.
- The "Dev Mode" switch is actually the sign-in / sign-out control (`toggleDevMode()`), which is unclear to visitors.
- `.navbar` background is hardcoded `rgba(15,12,41,.85)` (purple) in dark mode; `.btn-primary` shadow is a
  hardcoded purple `rgba(102,126,234,.4)`; `<meta name="theme-color" content="#667eea">` is purple.
- Footer text is `rgba(255,255,255,.6)`, which ignores tokens.

---

## 2. Constraints that shape the plan

1. **Mozora depends on the token names and the token-block layout in `style.css`.** Renaming
   `--bg-primary`, `--bg-card`, `--text-*`, `--accent-primary`, `--ov-*`, `--radius-*` would break
   Mozora's build and its axe tests. Plan: keep every existing token name as an alias of the new
   semantic tokens, and keep the token blocks as top-level `:root` / `[data-theme=...]` blocks.
2. **Navigation, feature cards, texts and projects live in the shared JSON state, not in code.**
   Changing `DEFAULT_NAV` or `DEFAULT_CARDS` only affects a fresh database. Any label or content change
   on the live site goes through the Admin Panel or an explicit, one-time migration in `ensureDefaults()`.
3. **No framework, no build step for the public JS.** Stay with vanilla JS and plain CSS; add no
   dependencies. CSS custom properties carry the whole theme.
4. **Do not invent content.** The redesign only restyles and reorganizes copy that exists (README,
   translations, admin-managed cards, announcements, projects). Sections with no real data hide
   themselves instead of showing placeholders.
5. **Reference images** (shared 2026-12-06): a palette card, a light/dark pair of the same card, and a
   staff dashboard mockup. Section 3.0 lists what they decide. Their sample data (player counts,
   project names, activity) is mockup content and is not copied to the site unless the owner confirms it.
6. `docs/mozora-design.md` says the next website redesign "moves the public site to ivory, charcoal and
   copper". The cobalt brief replaces that; the doc must be updated in the same PR so it does not
   contradict the site.

---

## 3. Design system

### 3.0 What the reference images decide

From the palette card and the light/dark pair:

- **Wordmark**: "MOKZA" in bold uppercase ink (white in dark), followed by a small "STUDIO" pill
  (brand-subtle background, brand text, radius 6). This is the header logo; it needs no image, so it
  works in both themes. The mascot stays for the favicon, splash and footer. The name is "Mokza Studio".
- **Two-tone headline**: first phrase in ink, second phrase in brand colour:
  "Creating worlds. **Building experiences.**" Lede: "An independent game studio focused on
  creativity, technology, and memorable experiences." The same pattern is used for page titles
  ("Welcome back, **Gabriel**!" in the dashboard).
- **Primary button is solid cobalt `#3569D4` with white text in both themes**, as the dark card
  shows (5.09:1). Light blue `#6D98EE` is only for text, links, icons and active states in dark mode.
- **Secondary button**: white surface (dark: surface), 1px border, ink text, same height and radius
  as the primary button (about 8px radius, 40-44px tall, 600 weight).
- Thin divider lines between content groups; cards with about 14-16px radius and a 1px border; no
  shadows on the dark card.

From the dashboard mockup:

- **Theme toggle** is a two-segment pill showing both sun and moon; the active segment is a solid
  cobalt circle with a white icon. It replaces the single icon button everywhere.
- **Icon tiles**: outline icons in a rounded brand-subtle square (stat cards, quick actions, section
  titles). Section titles carry a brand outline icon to their left ("Your Projects", "Recent Activity").
- **Active navigation item**: solid cobalt fill with white text and icon (sidebar); inactive items are
  ink text with outline icons, no fill.
- **Project card**: artwork thumbnail on top, title, coloured status dot + word ("Live", "In
  Development", "Research"), round chevron button on the right.
- **Featured project banner**: full-bleed artwork with a dark scrim on the left for text, a "Featured
  Project" chip, primary + outline-on-dark buttons, carousel dots.
- **Header**: wide rounded search field, theme pill, notification bell with a dot, avatar + name +
  chevron menu.
- **Decorative accent**: angled cobalt bands in the top-right corner of the page header. This is the
  one allowed gradient/shape; use it once per page at most, behind the page header, hidden on mobile
  and `aria-hidden`.
- The mockup is a staff dashboard, so its layout is applied to the **Office Hub** (section 8); the public
  pages borrow its components (cards, chips, featured banner, icon tiles), not its sidebar.

### 3.1 Token architecture

Three layers, all in CSS custom properties:

1. **Primitives** (`--cobalt-500: #3569D4`, `--midnight-900: #111722`, ...). Theme independent.
2. **Semantic tokens**, defined per theme: `--color-bg`, `--color-bg-subtle`, `--color-surface`,
   `--color-surface-raised`, `--color-border`, `--color-border-strong`, `--color-text`,
   `--color-text-muted`, `--color-brand`, `--color-brand-hover`, `--color-brand-subtle`,
   `--color-on-brand`, `--color-focus`, `--color-success|warning|danger` (+ `-subtle` backgrounds),
   `--shadow-sm|md|lg`, `--overlay` (modal scrim).
3. **Legacy aliases** so existing code and Mozora keep working:
   `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-bg-subtle)`,
   `--bg-card: var(--color-surface)`, `--accent-primary: var(--color-brand)`,
   `--text-primary/secondary/muted`, `--on-accent: var(--color-on-brand)`, `--accent-success|warning|error`,
   and the `--ov-*` overlay ramp (re-based on the new ink colours).

Location: move tokens to a new `assets/tokens.css`, loaded before `style.css` by `index.html` **and** by
every workspace tool, so the iframe apps share one source of truth. Point `mozora/vite-plugin.mjs`
`HOST_CSS` at `assets/tokens.css` (one-line change plus its error text); the regex already accepts
`[data-theme="dark"]`. `:root` holds the light values as the no-JS fallback, `[data-theme="dark"]`
holds dark, `[data-theme="light"]` is explicit too. Add `color-scheme: light` / `dark` in each block so
native scrollbars, date pickers and `<select>` popups follow the theme (this also removes the
`[data-theme="light"] select option {...}` hack).

### 3.2 Colour tokens (contrast measured, WCAG 2.1)

Light

| Token | Value | Check |
|---|---|---|
| `--color-bg` | `#F4F6FA` | |
| `--color-bg-subtle` | `#EBEEF4` | section bands |
| `--color-surface` | `#FFFFFF` | |
| `--color-surface-raised` | `#FFFFFF` + `--shadow-md` | menus, modals |
| `--color-border` | `#DDE2EC` | decorative only (1.30:1) |
| `--color-border-strong` | `#8A94A6` | input outlines, 3.06:1 on white (meets 1.4.11) |
| `--color-text` | `#171D2A` | 15.58:1 on bg |
| `--color-text-muted` | `#606B7D` | 4.98:1 on bg, 5.39:1 on white |
| `--color-brand` | `#3569D4` | link text 4.71:1 on bg, 5.09:1 on white |
| `--color-brand-hover` | `#244B9B` | |
| `--color-brand-solid` | `#3569D4` (hover `#244B9B`) | primary button fill, active nav fill |
| `--color-on-brand` | `#FFFFFF` | 5.09:1 on cobalt, 8.22:1 on deep blue |
| `--color-brand-subtle` | `#E8EFFC` | selected nav, badges |
| `--color-focus` | `#3569D4` | ring 4.71:1 on bg |
| success / warning / danger text | `#1E7A4C` / `#B4501A` / `#C2333A` | 5.33 / 5.12 / 5.49 on white |

Dark

| Token | Value | Check |
|---|---|---|
| `--color-bg` | `#111722` | |
| `--color-bg-subtle` | `#171D2A` | section bands, header |
| `--color-surface` | `#20283A` | 1.22:1 vs bg, so cards also get a 1px `--color-border` |
| `--color-surface-raised` | `#252F43` | menus, modals |
| `--color-border` | `#303B51` | decorative |
| `--color-border-strong` | `#7A879E` | inputs, 4.06:1 on surface |
| `--color-text` | `#F4F6FA` | 16.60:1 on bg |
| `--color-text-muted` | `#A6B0C2` | 8.22:1 on bg, 6.74:1 on surface |
| `--color-brand` | `#6D98EE` | link text 6.31:1 on bg, 5.17:1 on surface |
| `--color-brand-hover` | `#8BAFF5` | |
| `--color-brand-solid` | `#3569D4` (hover `#244B9B`) | primary button fill, same as light (reference dark card) |
| `--color-on-brand` | `#FFFFFF` | 5.09:1 on `#3569D4`, 8.22:1 on hover. Never put white text on `#6D98EE` (2.85:1, fails) |
| `--color-brand-subtle` | `rgba(109,152,238,.14)` | |
| `--color-focus` | `#6D98EE` | 6.31:1 on bg |
| success / warning / danger text | `#4CC38A` / `#F0B35B` / `#F27A80` | 6.65 / 7.93 / 5.52 on surface |

Rules: no gradients except one optional, very low-contrast hero backdrop; no glow shadows; the
`.dot-*` glow and `@keyframes glow` go away. Status is never colour alone (icon + word).

### 3.3 Typography

- Inter for UI and headings (already loaded); JetBrains Mono for code. Load weights 400/500/600/700
  only (drop 300 and 800), `font-display: swap`. Enable `font-feature-settings: "cv11", "ss01"` and
  `tabular-nums` for numbers.
- Scale (rem): display `clamp(2.5rem, 5vw, 3.75rem)` / 1.05 / 700 / -0.025em; h1 2.25; h2 1.75; h3 1.25;
  body 1rem / 1.6; small 0.875; caption 0.75. Max text width 68ch.
- Remove the forced uppercase + wide tracking on `.badge`, `.announcement-type`, `.hub-card h3`,
  `.task-priority`, table headers. Uppercase is kept only for the small "eyebrow" label above section
  titles (0.75rem, 600, +0.06em).

### 3.4 Space, radius, elevation, motion

- 4px base: `--space-1..10` = 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
- Radius: 6 (badges, inputs-inner), 10 (buttons, inputs), 14 (cards), 20 (modals, hero media), 999 (pills).
- Shadows (light only, near-invisible in dark, where borders do the work): `--shadow-sm: 0 1px 2px
  rgba(23,29,42,.06)`, `--shadow-md: 0 4px 16px rgba(23,29,42,.08)`, `--shadow-lg: 0 16px 40px
  rgba(23,29,42,.12)`.
- Motion: `--ease: cubic-bezier(.2,.0,.0,1)`, `--dur-fast: 120ms`, `--dur: 200ms`. Hover lift max 2px.
  Replace the global `transition: all` with explicit properties. A single
  `@media (prefers-reduced-motion: reduce)` block removes transforms and animations site-wide
  (today only the Hub sidebar honours it), and the existing `animationsEnabled` site setting keeps working.

---

## 4. Theme switching

Keep the current mechanism (it is what Mozora and its tests use) and harden it:

1. Theme toggle becomes the two-segment sun/moon pill from the reference: a `role="radiogroup"` (or
   two `aria-pressed` buttons) labelled "Theme", segments "Light" / "Dark" (translated), active segment
   solid cobalt with a white icon, the active circle slides between segments (no slide with reduced
   motion). Also in the mobile drawer and in Settings (already there).
2. Add a third state, "System", in Settings only (clears `mokza_theme_forced`); the header button stays
   a simple two-way switch.
3. Theme transition: add `html.theme-switching * { transition: background-color .2s, color .2s,
   border-color .2s }` for 250 ms around the change, skipped when reduced motion is on, so the page
   never animates on first load.
4. Update `<meta name="theme-color">` per theme (two `media`-scoped tags plus a JS update).
5. Sync to the iframe: workspace tools read the same `localStorage` key at load, and `applyTheme()` posts
   `{type: 'mokza-theme', theme}` to `#wsFrame` so an open tool switches without a reload. Each tool
   listens and also handles the `storage` event.
6. Remove `.app.dark/.app.light` class writing in `applyTheme()` once nothing reads it (grep shows no CSS
   uses it).

---

## 5. Components

| Component | Current | New treatment |
|---|---|---|
| Buttons | `.btn-primary` with purple shadow and `translateY(-2px)`; duplicated rule sets; `.btn-outline` has a hardcoded white border | One `.btn` base + variants `primary` (solid brand), `secondary` (surface + `border-strong`), `ghost`, `danger`, sizes `sm/md/lg`, icon-only `.btn-icon`. Height 40/44, radius 10, no shadow, hover = colour change, active = 1px press. Disabled and loading (`aria-busy` + spinner) states. |
| Nav links | filled accent pill when active | Text links, muted; active = `--color-text` + 2px brand underline offset 6px and `aria-current="page"`. Mobile: full-width rows, active row brand-subtle. |
| Header | sticky, blur, 72px, many controls in one row | See section 6.1. |
| Feature cards | 56px solid accent icon tile, lift + shadow on hover | Surface card, 1px border, 40px icon in brand-subtle square with brand stroke icon, title 1.125rem/600, body muted. Hover: border to `border-strong`, no lift. Drag/edit controls unchanged in behaviour, restyled as small icon buttons. |
| Project cards | 200px panel with an emoji | Artwork-first: 16:9 media (`artwork` URL, `loading="lazy"`, real `alt`), status badge over the media, title, 2-line description, meta row (date, platform), "View project" link. Without artwork: brand-subtle panel with the project icon. See 7.3 for the data change. |
| Badges | uppercase, coloured fills | Sentence case, 0.75rem/600, radius 6. Variants neutral, brand, success, warning, danger; each with an icon where it carries status. Rank badges (`badge-blue/gold`) keep their verified images. |
| Forms | `.input-base`, `.modal-input`, `.s-input`, `.hubx-dialog input` all different | One field style: 44px, surface background, `border-strong`, radius 10, focus = 2px focus ring + brand border, error state with message (`aria-describedby`). `<label for>` instead of `div.label-base`. Custom select chevron as an inline SVG using `currentColor` via `mask`. |
| Modals | blur scrim, `slideUp` | `--overlay` scrim (no blur), surface-raised panel, radius 20, header/body/footer spacing on the 4px grid, focus trap and focus return, `role="dialog" aria-modal aria-labelledby`. Same for Settings and the `hubx-dialog`. |
| Dropdowns | none on the public site | New small menu component for the header account/staff menu (`button[aria-expanded]` + `role="menu"`), Esc and outside-click close, arrow-key navigation. |
| Toasts | left colour border, emoji icons | Surface-raised, 1px border, status icon (SVG), title + message, close button, `role="status"` (`alert` for errors), auto-dismiss pauses on hover. Bottom-right on desktop, top on mobile. |
| Loading | full-screen splash with pulsing logo and fake progress bar | Keep a splash only until first render, but shorter: static logo + a thin indeterminate bar, no pulse. Skeletons for project grid and news while data loads. |
| Empty states | 4rem emoji/icon at 30% opacity | Outline icon in a 48px brand-subtle circle, one-line title, one-line hint, optional action. |
| Announcements | coloured left border strip above every page | Becomes a slim dismissible notice bar under the header for the newest public announcement; staff announcements stay staff-only and use the warning style. Full list moves to the News section (8.4). |
| Scroll progress, back-to-top | brand bar / round brand button with shadow | Keep scroll progress as a 2px brand line. Back-to-top becomes a secondary icon button. |
| Admin panel | brand-coloured header bar | Surface-raised side sheet, neutral header with title and close, tabs with brand underline, rows as bordered list items. |
| Office Hub (`hubx-*`) | hardcoded greys and status colours | Map every literal to tokens: `rgba(127,127,160,.x)` -> `--color-border` / `--ov-*`, `#3ecf8e/#f0616d/#f5b041` -> success/danger/warning, active nav -> brand-subtle + brand text (white-on-brand only in light). |
| Focus | mixed, often `outline: none` | Global `:focus-visible { outline: 2px solid var(--color-focus); outline-offset: 2px }`, remove every `outline: none` without a replacement. |
| Icons | emoji + `svgIcon()` | `svgIcon()` everywhere (outline, 1.75 stroke). Emoji stay allowed only inside user-written content (card icons an admin types). Defaults like `'📦'` become icon names. |

---

## 6. Global layout

### 6.1 Header

`[MOKZA (STUDIO)]  [Home  About  Games  Roblox  Community  Contact]  [lang] [sun|moon] [Sign in | avatar + name + chevron]`

- 64px, solid `--color-bg` with a 1px bottom border once the page is scrolled (no blur).
- Logo: the text wordmark from 3.0 (no image, so no black square on light backgrounds). The mascot
  `logo.png` stays as favicon, splash and footer image.
- Language switcher: mount the existing `renderLanguageSelector()` into a real `#langSelector`
  (compact "EN" menu button using the new dropdown).
- Replace "Dev Mode" switch + separate Account / Admin Panel / Edit Texts buttons with: a "Sign in"
  secondary button when signed out, and an avatar menu when signed in containing Account, Admin Panel,
  Edit texts, Office Hub, session time, Sign out. Same handlers (`showAuthModal`, `showAccountModal`,
  `openAdminPanel`, `toggleTextEditMode`, `handleLogout`), only the entry point moves.
- Primary CTA: "Contact" rendered as the last nav item styled as a primary small button on desktop
  ("Work with us" text only if the owner wants it).
- Below 960px: hamburger opens a right-side drawer (not the current full-height slide-down), with nav,
  language and theme rows; focus trapped, Esc closes (Esc already handled).
- Terms of Service and Workspace leave the main bar by default: ToS lives in the footer, Workspace in the
  avatar menu for staff. Because nav links are stored in the database, this is done by the owner in
  Admin -> Navigation (disable the ToS link), not by code; the code only adds a footer ToS link that is
  always present.

### 6.2 Footer

Four columns on desktop, stacked on mobile, on `--color-bg-subtle`:
brand (logo, one-line tagline from README: "Games worth remembering.") / Studio (About, Games, Roblox,
News) / Community (Discord if `siteSettings.discordUrl` is set, Contact, email if
`siteSettings.contactEmail` is set) / Legal (Terms of Service). Bottom row: "(c) 2026 Mokza Studio. All
rights reserved." (year computed) and the theme toggle repeated. Built by `renderFooter()` into the ids
it already expects, so it translates.

---

## 7. Pages

### 7.1 Home

1. **Hero** (two columns >= 960px, stacked below):
   - Eyebrow: "Independent game studio".
   - Headline from the reference: "Creating worlds." + brand-coloured "Building experiences."
     (replaces "Building the Future"; two translation keys so es/fr keep the two-tone split; still
     editable through `textOverrides`).
   - Lede: "An independent game studio focused on creativity, technology, and memorable experiences."
   - Actions: primary "Explore our games" -> `creations`, secondary "About us" -> `about` (as in the
     reference card). "Join the community" moves to the Community band lower on the page.
   - Visual: the decorative angled cobalt bands from 3.0 behind the right side, and the logo mascot.
   - Directly under the hero: a **featured project banner** (reference style) for the project marked
     `featured`, only when that project has `artwork`. No invented screenshots.
   - Remove the three stat cards. "Open Tasks" exposes internal workload, and counts like "0 Projects"
     undersell the studio. (Kept in the Office Hub dashboard, where they belong.)
2. **Studio introduction**: short block from the README (who we are, mission) + the existing home
   feature cards (Game Development, Roblox Projects, Software Development) as a 3-column grid.
3. **Games and projects**: the first 3 projects from `state.projects` as artwork cards + "All games"
   link. Hidden when there are no projects.
4. **Studio highlights**: genuine items only: the DTS -> Mokza Studio rebrand (README) and the five values
   from the README (Creativity, Quality, Originality, Community, Growth) as a compact list. No numbers.
5. **Latest news**: the 3 newest public announcements as dated cards (title, excerpt, author, date).
   Hidden when there are none.
6. **Suggestions**: kept, restyled as a two-column band (intro left, form right), recent suggestions as a
   compact list, approve/deny buttons as small secondary/danger buttons (same handlers).
7. Raid-mode notice uses the warning notice component, no emoji.

### 7.2 About

Page header (eyebrow + title + lede), then "Our story" (rebrand text from the README), mission, values
grid, "What we do" list from the README, then the admin-managed cards and custom elements as today.

### 7.3 Games / Creations (`?page=creations`, id unchanged)

- Toolbar: search field with icon, result count, "Add project" for staff.
- Artwork-first grid, 3/2/1 columns.
- **Data change (backward compatible):** projects gain optional `artwork` (https URL), `status`
  (`live | in-development | research | on-hold`, the reference's labels plus on-hold), `platform` (free
  text, e.g. "Roblox"), `featured` (boolean, one at a time). The admin form
  (`projectForm/readProjectForm` in `admin.js`) gets four fields; `safeUrl()` validates the URL. Old
  projects render with the icon fallback. Status dots: live = success green, in development = brand,
  research = slate (not the mockup's purple, which the brief rules out), on hold = warning. Labels
  translated in en/es/fr.
- Card link opens the project's own link (there are no per-project detail pages today; building them
  is out of scope unless the owner wants them, see open questions).

### 7.4 Roblox

Same artwork-card component for its cards. Flag for the owner: the seeded card text "for millions of
players" is a claim; keep it only if true.

### 7.5 Community

Discord card becomes a prominent panel (Discord icon, short text, primary button); the "invite not
set" path stays. Admin cards below.

### 7.6 Contact

Segmented control (proper `role="tablist"`) for "General" / "Request a project", replacing two
buttons that swap `btn-primary`/`btn-outline`. Forms use the new field component in a 2-column layout
on desktop (name/email side by side). Direct email line shown only when configured. Same submit
handlers and validation.

### 7.7 Terms of Service

Readable article layout: 72ch column, table of contents generated from `h2`s on wide screens, styled
tables and callouts. The stored ToS HTML has inline `style=` callouts using `--ov-12` and
`--accent-*`; those tokens stay as aliases, so the stored content renders correctly without editing it.

### 7.8 Workspace (staff)

Locked states use the empty-state component. Signed in: page header + toolbar of secondary buttons
(Office Hub, Team chat, Task board, Fullscreen with an SVG icon instead of `&#x26F6;`) + iframe in a
bordered frame.

### 7.9 Generic admin-created pages

Use the same page header and card grid, so new pages look designed by default.

---

## 8. Workspace tools and Office Hub

The seven `workspace/*.html` tools are big, self-contained apps (~10,600 lines) with their own palettes.
Plan, in a separate PR so the public redesign is not blocked:

1. Each tool links `/assets/tokens.css` and maps its local variables to the semantic tokens at the top of
   its `<style>` (e.g. in Nexus: `--bg: var(--color-bg); --card: var(--color-surface); --indigo:
   var(--color-brand); --mint: var(--color-success)`). This recolours most of each tool with a few
   lines and gives them a light mode for free.
2. Then sweep each tool for literal colours (52 in Nexus, 69 in Mail, 198 in Notepad, 46 in Clock, 27 in
   DevForge, 14 in Passwords, 16 in Snippets) and replace them with tokens.
3. Fonts: standardize on Inter + JetBrains Mono (drop Syne, DM Mono, Plus Jakarta Sans, Fira Code).
4. Add the theme listener from section 4.5.
5. Office Hub (`hubx-*` in `style.css` and `hub.js`): tokenise as listed in section 5, then lay out its
   Dashboard view like the reference mockup: wordmark + sidebar with solid-cobalt active item, search,
   theme pill, avatar menu; "Welcome back, **{name}**!" header with the angled cobalt accent; stat cards
   with icon tiles built only from real state (project count, open tasks, announcements, last save
   time; no player or growth figures unless a real data source exists); featured project banner;
   "Your Projects" row; Quick Actions grid wired to existing functions (`addProject`,
   `createAnnouncement` as "Create News", Analytics view, `openSettings`); Recent Activity from
   `state.activityLog`. The notification bell is shown only if it can be backed by real events
   (announcements, role requests, suggestions waiting for review); otherwise it is left out.

---

## 9. CSS restructuring

Rewrite `assets/style.css` in place (same file, same URL, so nothing else changes), ordered as:

```
tokens.css (new file): primitives, semantic tokens per theme, legacy aliases
style.css:
  1 base / reset / typography
  2 layout (container, page header, section, grid helpers)
  3 components (button, field, badge, card, project-card, modal, menu, toast, notice, empty, skeleton)
  4 site chrome (header, drawer, footer, splash, back-to-top, edit banner)
  5 pages (home hero, highlights, news, contact, tos article)
  6 admin panel, office hub (hubx), chat, tasks, settings
  7 utilities (kept: the small set app.js actually uses)
  8 reduced-motion and print
```

Delete the duplicated "compat" layers once their rules are merged. Move the inline `style="..."` in the
render functions to classes as each page is rebuilt; inline styles in user-stored content (ToS HTML,
custom elements) are left alone.

---

## 10. Delivery: branches and PRs

Work on a new branch from `main` (not the Mozora branch). Suggested PRs, each reviewable and
shippable on its own:

1. **Tokens and theme engine.** `assets/tokens.css`, legacy aliases, Mozora plugin path, `color-scheme`,
   `theme-color`, transition, focus ring, reduced motion. Visual change: colours only. Run
   `npm run mozora:test` and `npm run mozora:e2e` (axe, both themes) here, since Mozora inherits the
   new neutrals.
2. **Components.** Buttons, fields, badges, cards, modals, toasts, empty states, menu; remove duplicated
   rules; emoji -> icons in `app.js`/`admin.js`.
3. **Header, drawer, footer.** Avatar/staff menu, language switcher mounted, footer ids fixed (fixes the
   translation bugs in section 1).
4. **Pages.** Home sections, About, Games (with the project `artwork/status/platform` fields), Roblox,
   Community, Contact, ToS, Workspace. New strings in en/es/fr.
5. **Admin panel and Office Hub.** Tokenise `hubx-*`, admin sheet restyle.
6. **Workspace tools.** Section 8.
7. **Docs.** Update `docs/mozora-design.md` (cobalt instead of copper), add a short
   `docs/design-system.md` with the token tables.

---

## 11. QA checklist (per PR)

- Every page (`?page=home|about|contact|community|roblox|creations|tos|workspace` + one admin-created
  page) in light and dark at 375, 768, 1024, 1440 px.
- Theme: toggle updates everything without reload; choice survives navigation and reload; with
  `mokza_theme_forced` cleared, the site follows the OS and reacts to an OS change; no flash of the
  wrong theme on load; workspace iframe follows.
- Reduced motion: no transforms, no theme cross-fade, no shimmer.
- Keyboard: tab through header, drawer, menus, modals (focus trapped and returned), Office Hub, admin
  panel; visible focus everywhere.
- Contrast: re-run the numbers in 3.2 for any changed token; axe on home, contact and creations in both
  themes (add a small Playwright spec next to Mozora's, reusing its setup).
- Signed-out, signed-in Apprentice, Developer, CoOwner: staff controls appear where they did before.
- Forms: suggestion, contact, project request, every admin form still submits and validates.
- Language: EN/ES/FR switch now visible and translates header, footer and new sections.
- `npm run build` succeeds; `dist/` contains the tokens file; Vercel preview checked.

---

## 12. Open questions for the owner

Answered by the reference images: name is "Mokza Studio" (all "Mokza Studios" strings change); the
header uses a text wordmark, so no new logo file is needed for it.

1. **Mockup projects**: are Nova Browser, D.I.C.M.O.S, Michca AI and Agenda real Mokza projects? If so,
   please send their real descriptions, statuses and artwork (the mockup images) so they can be added
   through the Admin Panel. The "12.5K players" and "+8%" figures will not be used unless there is a
   real source.
2. **Transparent mascot** (nice to have): a version of `logo.png` without the black background for the
   splash and footer on light backgrounds.
3. **Navigation**: OK to move Terms of Service to the footer only and Workspace into the staff menu?
   And to show the "Creations" page as "Games" in the menu (page id unchanged)?
4. **Project pages**: do you want individual game pages (`?page=game&id=...`) now, or keep cards that
   link out?
5. **Claims to confirm**: "Building immersive Roblox experiences for millions of players" (seeded Roblox
   card) and the "Mokza Adventure" project card. Keep only if accurate.
