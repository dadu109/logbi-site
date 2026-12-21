---
name: Logbi
description: A quiet, private logbook for medicine taken on a schedule; waitlist site at logbi.app.
colors:
  ink: "#1c1640"
  ink-soft: "#4a4470"
  ink-faint: "#615c86"
  daylight-lavender: "#f1ecff"
  daylight-peach: "#fff5ee"
  peach-glow: "#ffd9c7"
  card: "#ffffff"
  line: "#e6e0f7"
  tint: "#f4f0ff"
  violet: "#6b4cf5"
  violet-ink: "#ffffff"
  violet-soft: "#e9e3ff"
  ok-green: "#0f7550"
  ok-soft: "#dff5ea"
  warn-amber: "#b4561f"
  warn-soft: "#ffeadc"
  night-band: "#1c1640"
  night-band-ink: "#f3efff"
  night-band-soft: "#bdb4e6"
  mark-peach: "#ffc2a8"
  dark-ink: "#f1edff"
  dark-ink-soft: "#c2bbe4"
  dark-ink-faint: "#9a93c2"
  dark-ground-a: "#15112b"
  dark-ground-b: "#1d1426"
  dark-card: "#211c3c"
  dark-line: "#2f2852"
  dark-tint: "#2a2449"
  dark-violet: "#9c87ff"
  dark-violet-ink: "#140f2e"
  dark-violet-soft: "#2d2660"
  dark-ok: "#5fd3a3"
  dark-warn: "#ffab7a"
  dark-band: "#0d0a1e"
typography:
  display:
    fontFamily: "Nunito Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(44px, 6.4vw, 78px)"
    fontWeight: 850
    lineHeight: 1.02
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Nunito Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(34px, 4.4vw, 52px)"
    fontWeight: 850
    lineHeight: 1.06
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Nunito Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "24px"
    fontWeight: 850
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  lead:
    fontFamily: "Nunito Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.55
  body:
    fontFamily: "Nunito Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Nunito Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "14px"
    fontWeight: 700
    lineHeight: 1.5
  button:
    fontFamily: "Nunito Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "17px"
    fontWeight: 800
    lineHeight: 1.2
rounded:
  row: "14px"
  card: "28px"
  sheet: "32px"
  band: "40px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "24px"
  lg: "52px"
  xl: "56px"
  section: "104px"
components:
  button-primary:
    backgroundColor: "{colors.violet}"
    textColor: "{colors.violet-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "14px 26px"
  button-on-gradient:
    backgroundColor: "{colors.card}"
    textColor: "#3a22b8"
    rounded: "{rounded.pill}"
    padding: "18px 34px"
  email-field:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "6px"
  chip:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "7px 14px 7px 10px"
  feature-card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "28px"
  vignette-row:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.row}"
    padding: "10px 12px"
  wont-do-band:
    backgroundColor: "{colors.night-band}"
    textColor: "{colors.night-band-ink}"
    rounded: "{rounded.band}"
    padding: "104px 0"
  document-sheet:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sheet}"
    padding: "48px 52px"
---

# Design System: Logbi

## Overview

**Creative North Star: "Thursday, 8:00"**

Logbi looks like a calm, well-made phone app seen in morning light. It is the category standard (a friendly modern app page) done carefully, at the level of Oura and Bearable. One thing is its own: the lock-screen moment. One glass "Weekly injection due" notification turns into "✓ Logged at 8:01" with one tap on Taken. Everything else on the page supports that moment and the promise behind it: your health entries stay on your phone.

The ground is a soft lavender-to-peach daylight gradient with a warm peach glow at the top right. Text is a deep ink-violet, and there is one confident violet for actions. Surfaces are white cards with generous radii and soft violet-tinted ambient shadows. Every control is a pill. In dark mode the daylight becomes a deep violet night: the glow goes away, cards darken to violet-grey, and the violet gets lighter. The system rejects the cream-paper editorial look with serifs, flat grey templated sections, and the generic phone mockup made of stacked grey cards.

**Key Characteristics:**
- Daylight gradient ground (lavender to peach) with white, softly lifted cards
- One violet action colour; green only for "done/free", amber only for "won't/error"
- Nunito Sans in a single family, heavy display weight (850) with tight negative tracking
- Pills for every control; large rounded cards; one dark band per page
- A single authored motion moment (the lock-screen reminder), played once

## Colors

Cool lavender daylight warmed by peach, anchored by ink-violet and one saturated violet.

### Primary
- **Logbook Violet** (#6b4cf5; dark #9c87ff): the only action colour. Used for buttons, focus rings, `<em>` emphasis in headlines, chip icons, the selected injection site, links in the privacy document, and the brand mark tile.
- **Violet Mist** (#e9e3ff; dark #2d2660): soft accent fill for the focus halo around the email field and for selected states.

### Neutral
- **Ink Violet** (#1c1640; dark #f1edff): headlines and body emphasis.
- **Soft Ink** (#4a4470; dark #c2bbe4): leads, paragraphs, and secondary copy.
- **Faint Ink** (#615c86; dark #9a93c2): placeholders, captions, timestamps, and inactive language links. Keep it on text no smaller than 12.5px.
- **Daylight Lavender / Daylight Peach** (#f1ecff / #fff5ee; dark #15112b / #1d1426): the two stops of the 170deg ground gradient.
- **Peach Glow** (#ffd9c7; dark transparent): a radial glow at the top right of the page.
- **Card White** (#ffffff; dark #211c3c), **Hairline** (#e6e0f7; dark #2f2852), **Tint** (#f4f0ff; dark #2a2449): surfaces, 1px borders, and recessed in-card rows.

### Semantic
- **Logged Green** (#0f7550; dark #5fd3a3): confirmation, the "Free forever" tier heading, success messages, and the check on confirmed.html.
- **Won't Amber** (#b4561f; dark #ffab7a): form errors, and the X marks in the "won't do" band.

### Named Rules
**The One Violet Rule.** Violet is the only colour that means "act" or "you are here". Green means done or free, amber means refused or error, and nothing else gets a hue.

**The Daylight Ground Rule.** Pages sit on the lavender-to-peach gradient with a fixed attachment, never on flat white. White is for cards.

## Typography

**Display / Body Font:** Nunito Sans (self-hosted variable, weights 200 to 1000, latin + latin-ext for Polish), with a fallback of -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif. It is a soft humanist sans, warm without the childish roundness of Nunito. A single family carries everything, and hierarchy comes from weight and tracking.

### Hierarchy
- **Display** (850, clamp(44px, 6.4vw, 78px), 1.02, -0.035em): the hero h1 only. A key phrase may be wrapped in `<em>`, which is rendered upright in violet.
- **Headline** (850, clamp(34px, 4.4vw, 52px), 1.06, -0.03em, max 16em): section h2s. The end card uses up to 56px.
- **Title** (850, 24px, -0.02em; pricing tiers 28px): card and tier headings.
- **Lead** (400, 20px, 1.55, max 36em): the hero lead in Soft Ink. A second lead line steps up to 800 weight in Ink.
- **Body** (400, 18px, 1.6; 17px on confirmed, privacy, and under 560px): running copy. Card body copy is 16.5px.
- **Label** (700, 14 to 14.5px): chips, the launch pill, the language switch, consent text.
- **Button** (800, 17px; 18px for the large button).

**The Heavy-But-Soft Rule.** Headings are always 850 weight with negative tracking and `text-wrap: balance`. Never use a second display face or italic for emphasis: emphasis means violet colour.

## Layout

The container is 1160px wide with 24px side padding (600px on confirmed, 800px on privacy). The hero is a two-column grid (1.08fr / .92fr, 56px gap, centred): the copy and form sit on the left and the lock-screen device on the right. Sections have 104px of vertical padding, dropping to 72px under 560px. Content starts 52px below a section heading. Card grids use a 20px gap: three columns for features, two for pricing and the "won't do" list (gap 16px 48px). Small gaps follow an 8px step (6, 8, 10, 16, 22, 24).

Breakpoints: at 960px everything goes to one column. At 560px the email field stacks vertically (24px radius), buttons become full width, and the device shrinks to 300 x 614.

## Elevation & Depth

Depth is soft and ambient, tinted violet rather than grey. Most surfaces use a single shadow token. The device gets a deep, long drop shadow. Notification glass is the only place with blur.

**Shadow Vocabulary**
- **Card lift** (`0 1px 2px rgba(40,24,110,.06), 0 12px 32px -8px rgba(60,40,140,.16)`; dark `0 1px 2px rgba(0,0,0,.3), 0 16px 40px -10px rgba(0,0,0,.55)`): cards, the email field, the active language pill, and the free tier.
- **Device drop** (`0 50px 90px -30px rgba(50,30,130,.55), 0 18px 40px -20px rgba(50,30,130,.4)`): the lock-screen phone only.
- **Notification float** (`0 8px 24px -12px rgba(30,10,90,.35)`): lock-screen notifications.

**The Glass-Only-On-Glass Rule.** `backdrop-filter` blur (22px, saturate 1.6) belongs only on the lock screen, where iOS really uses it. Page cards are opaque or color-mix translucent, never frosted.

## Shapes

Everything is generously rounded and nothing is sharp. Controls, chips, and the language switch are pills (999px). Feature cards and pricing tiers use 28px corners (24px on mobile). The confirmation card and privacy sheet use 32px. The dark band and end card use 40px (28px on mobile). In-card rows use 12 to 14px, and the privacy table uses 18px. The device has 58px corners outside and 48px for the screen. Borders are 1px Hairline. Status marks are circles: dots, the X discs, ticks, and the 56px check.

## Components

### Buttons
Confident, soft, and decisive. A violet pill (`button-primary`) with 800-weight text. Hover raises brightness (`filter: brightness(1.08)`), active scales to .97 (.15s ease), and disabled drops to .6 opacity with a progress cursor. On the violet end-card gradient the button inverts to a white pill with deep violet text (#3a22b8), 18px, padded 18px 34px.

### Email Field
The pill form. A white pill wrapper (6px inset padding, hairline border, card lift) holds a borderless 600-weight input and the violet button. On focus-within the border turns violet and a 3px Violet Mist outline appears 2px out. Below 560px it stacks vertically with a 24px radius. The consent checkbox under it uses `accent-color` violet, and the status message is 700-weight green (amber on error).

### Chips
Quiet proof points (no account, no ads or tracking, never sold). A translucent card pill (color-mix with 75% card) with a hairline border, a 700-weight label, and an 18px violet line icon.

### Cards
Feature cards are white with 28px radius, a hairline border, card lift, and 28px padding. Each holds a 24px title, 16.5px Soft Ink copy, and an illustrative app vignette below a hairline: a header row (in-app screen name and time), Tint rows with coloured dots, site-picker tiles, or a summary sheet. Vignettes are synthetic and `aria-hidden`.

### Navigation
The header has the logo (a violet rounded-square mark with an ink "L" and a peach dot, plus 850 wordmark), a translucent launch-date pill, and a pill language switch where the active language is a white pill with card lift.

### Signature: Lock-Screen Moment
A 340 x 696 device (#231d3d bezel, inset 2px #4a4170 rim, side buttons) holds a wallpaper made of lavender, peach, and violet radial gradients. It shows a 92px weight-300 tabular clock, then frosted notifications (white at 62%, 24px radius) with a 12.5px app header, an 800 title, and two action tiles (Done in ink, In 1 hour in white). When 60% of it is visible it plays once: the notification drops in (.7s, cubic-bezier(.16,1,.3,1)), a tap ring presses the Taken capsule, the action capsules fold away and the same notification updates in place to "✓ Logged at 8:01 · Weekly injection" with a green tick. There is only ever one notification. The lock icon is shown unlocked, because the actions need an unlocked phone. Reduced motion shows the end state with no tap ring. The locked screen never names the medication.

### Won't-Do Band
The one dark band on the page: Ink Violet (dark mode #0d0a1e) with a 40px radius, inset 16px from the page edges. It holds a two-column list with hairline (white 12%) top rules, 36px translucent discs with amber X marks, 21px 800 titles, and Band Soft descriptions. Headline emphasis is light violet.

### End Card
The closing call to action: a 150deg gradient (#4a2fcc to #5f40e6 to #9a4fa6), 40px radius, centred white type, and the inverted white pill button.

## Do's and Don'ts

### Do:
- **Do** set every page on the daylight gradient (#f1ecff to #fff5ee, 170deg, fixed) with the #ffd9c7 top-right glow, and ship both light and dark token sets through `prefers-color-scheme`.
- **Do** keep violet (#6b4cf5 / #9c87ff) as the only action and emphasis colour, and emphasise headline words with upright violet `<em>`.
- **Do** set headings in Nunito Sans 850 with -0.02em to -0.035em tracking and balanced wrapping.
- **Do** make every control a pill (999px) and every container a large rounded card (28 to 40px) with a 1px hairline and the card-lift shadow.
- **Do** self-host fonts (latin + latin-ext) so Polish renders in the same face.
- **Do** keep motion to one authored moment that plays once on view and resolves to a still end state under reduced motion.
- **Do** label app UI as illustrative, and keep the lock screen self-explanatory but generic ("Weekly injection due"; name the routine, never a medicine).

### Don't:
- **Don't** return to cream paper, serif display type, or the green editorial palette.
- **Don't** use a generic phone mockup with stacked grey placeholder cards. The device exists only to show the lock-screen moment.
- **Don't** use frosted glass outside the lock screen.
- **Don't** introduce a second accent hue, or use green or amber decoratively.
- **Don't** use more than one dark band per page.
- **Don't** add testimonials, user counts, ratings, or badges. None exist.
