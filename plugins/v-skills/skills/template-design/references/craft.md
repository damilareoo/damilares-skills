# House craft rules

These carry over to every template. They come from the user's direct feedback.

## Taste
- Refine, don't add. "Make it better" means sharpen what is there. Never add stats rows, tickers or extra modules unless asked.
- Quiet UI, loud work. The interface is paper and ink; colour is earned by the work or used for one job only.
- One idea per section. Each section answers a visitor question: who is this, what have they made, can I see one up close, how do I reach them.
- Effects, transitions, micro-interactions and easter eggs sell templates. Put them in service of the concept, a few per page, each one polished.
- When given an external reference, borrow layout, structure and treatment. Keep the template's own palette unless told to match exactly.

## Banned unless the user asks
- Hairlines, rules and borders as structure. Use space and tone.
- Decorative dots, corner brackets, crop-mark ornaments used as decoration, tag pills/chips.
- Scroll-jacking: long sticky heroes, horizontal scroll sections.
- Hard cuts between media. Crossfade.
- Blank gaps between sections. Rhythm should feel continuous.
- Hex codes or technical tokens as visible UI text (outside the style guide).
- Dark mode by default. Decide light or dark from the references.
- Literary copy, narration, "golden hour"/"sun" poetry.

## Layout
- 12-column grid, gutter `clamp(16px,2.2vw,32px)`, sections `clamp(112px,12vw,224px)`.
- The hero fits one viewport at 1440×900 and at 390×844.
- Mobile is designed on its own: compact, content-first, sometimes reordered. Never just stacked desktop.
- Work index offers two views of the same set (e.g. grid + list, grid + reel), switched in one tap.

## Type
- Two families maximum, often one family plus a mono or a second voice. Pick faces that have not been used before (see past-templates.md).
- Display sizes large and tightly tracked; body 14–16px with generous line height.
- `h1–h4 {text-wrap: balance}`, `p, li, dd {text-wrap: pretty}`, plus a JS no-break-space fallback where `pretty` is unsupported.
- Fonts must be licensable for a sold template. Prefer OFL faces (Google Fonts, Geist, Fontshare free). If a paid face is used, the README says buyers need a licence. Name the CSS family exactly as installed, or Figma captures fall back.

## Colour
- Define tokens in `:root`. Foreground alphas as tokens, not ad hoc rgba.
- One accent at most, with one job (live state, focus, emphasis). Zero is fine.

## Motion (emil-design-eng)
- Easings: `cubic-bezier(.23,1,.32,1)` for entrances, `cubic-bezier(.77,0,.175,1)` for moves, `cubic-bezier(.4,0,.2,1)` for hovers.
- Durations: 120/200/300/450ms for UI; up to 1.2s for media reveals.
- Animate transform, opacity, clip-path, filter. Never layout properties.
- Hover effects inside `@media (hover:hover)`. Press = `scale(.97)`.
- Respect `prefers-reduced-motion`.
- Cross-document view transitions (`@view-transition {navigation:auto}`) where media continues between pages.

## Imagery
- One art-direction brief for the whole site: who shot it, camera, light, palette, people, composition. Every image obeys it.
- No image repeated across pages.
- Source: user's own work > generated with a brief > curated Unsplash/Pexels with the user's key. Keys never enter the repo. Keep `img/credits.json`.
- Before selling, the README states what must be replaced.

## Copy
- Short, plain, concrete. One line per idea. No AI slop.
- Fictional studio with real-feeling details: two cities, a founding year, clients, awards, prices where relevant.
- Credit line: "Template by Florence".

## Verification
- Screenshot with agent-browser at 1440, 1024, 768, 390, 360.
- Measure: no horizontal overflow, no widows, hero fits viewport, tap targets ≥ 40px on mobile.
- Serve with a no-cache server; `python3 -m http.server` can serve stale CSS. Bump `?v=` on CSS/JS when deploying.
- The user browses in Dia: open pages for them with `open <url>` and give steps.
