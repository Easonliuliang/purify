# Purify Search — Visual Lock V1

Status: implementation baseline. Motion is intentionally paused.

## 1. Typography

Purify uses three functional type roles rather than one font everywhere.

| Role | English | Simplified Chinese | Use |
|---|---|---|---|
| Display | Newsreader Variable | Noto Serif SC Variable | Hero, chapter titles, manifesto lines |
| Interface | Geist Variable | Noto Sans SC Variable | Navigation, body copy, captions, CTA |
| Evidence | Geist Mono Variable | Geist Mono Variable | Source, state, time, section index |

All five fonts are self-hosted under `assets/fonts/`. The Chinese fonts are page-specific
WOFF2 subsets; they must be regenerated when new Chinese copy is introduced. Font licenses
are stored beside the font files.

The choice follows the strongest pattern in the reviewed AI and developer sites: a custom or
distinctive display voice, a restrained UI sans, and a separate technical mono. OpenAI Sans,
Anthropic Sans, Söhne, GT America, Reckless, and other proprietary brand faces are references,
not assets to copy. Newsreader + Geist gives Purify the same role separation with an open,
commercially usable stack.

Type scale at 1440 px:

- Hero: 86 px maximum, 0.95 line-height.
- Chapter title: 64 px maximum, 1.01 line-height.
- Manifesto / quotation: 46 px maximum.
- Lead: 20 px.
- Body: 16 px.
- Evidence label: 11 px Geist Mono.

At 390 px, Hero is 46 px in English / 40 px in Chinese, chapter titles are 38 px / 34 px,
and body copy remains at least 16 px.

## 2. Grid and whitespace

- Desktop canvas: 1440 px reference viewport.
- Content maximum: 1312 px, producing 64 px outer margins at 1440 px.
- Desktop: 12 columns, 24 px gutters.
- Tablet: 8 columns, 20 px gutters.
- Mobile: 4 columns, 20 px outer margins, 12 px gutters.
- Section space: 176 px desktop, 128 px tablet, 96 px mobile.
- Chapter-to-primary-visual gap: 112 px desktop, 88 px tablet, 56 px mobile.
- Major intra-chapter hand-off: 160 px desktop, 128 px tablet, 96 px mobile.

Whitespace is structural. No decorative card grid is added merely to fill empty areas.

## 3. Copy hierarchy

Every chapter has exactly four possible levels:

1. 11 px mono index and kicker.
2. One display title.
3. One lead paragraph.
4. Optional caption or evidence label attached to media.

The Hero contains one proposition, one explanation, and two actions. Middle narrative acts
contain no conversion CTA. The evidence record gets one contextual text link only.

## 4. CTA hierarchy

- Primary action: `Build with Purify Search` / `使用 Purify Search 构建`.
- It appears only in the Hero and final act, with identical destination and solid treatment.
- Secondary Hero action: `Read our vision` as a text link.
- Secondary final action: `Follow our work` as a text link.
- Navigation `Docs` remains a utility link, not a competing filled button.

## 5. Image language

There are only two image families:

1. Documentary reality: wide natural-light images of the physical world and human observation.
2. Mineral evidence: square, tactile paper/water/mineral abstractions for Search, Assimilation,
   and Self-healing.

The flat Purify Matrix is graphic grammar, not a third photo style. It is allowed in the Hero
and once in Living Memory. Photography carries natural color; no global blue wash is applied.
Titles remain outside images. Image radii are 8 px; the evidence record uses 12 px.

## 6. Static lock

`VISUAL_LOCK_STATIC` is enabled in `prototype/app.js`, and `<html>` carries
`visual-lock-v1`. All autoplay, staged reveals, scroll transforms, Canvas loops, video playback,
and long transitions are paused. Tabs and language switching remain available for layout QA.

Motion work resumes only after the 1440 px desktop and 390 px mobile long pages are approved.
