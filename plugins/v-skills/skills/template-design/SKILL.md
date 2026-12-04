---
name: template-design
description: Design and build premium website templates (Framer templates sold to studios and creatives) to the bar set by Longtake, Taller Cielo and Low Season. Covers concept, references, art direction, type, imagery, signature interactions, page set, style guide, buyer guide, Figma and deploy. Use this whenever the user starts, plans, critiques or iterates on a website template, a template for a profession (videographers, architects, production companies, graphic designers, photographers, studios, agencies, portfolios), a homepage/hero for a template, or says "next template", "new template", "portfolio template", even if they don't say "Framer". Also use when reviewing whether a template direction repeats earlier ones.
---

# Template design

Florence's templates are sold on Framer. Each one is a fictional studio with its own world, built first as an HTML prototype, then captured to Figma, then handed off for Framer. The goal of every new template: **better than the last, and unlike it.** Quality comes from one strong idea executed with restraint, not from adding sections or effects.

Read before starting:
- `references/past-templates.md` — fingerprints of every shipped template. Anything listed there is taken. Do not reuse its concept, metaphor, palette, type pairing, hero, footer or signature interactions.
- `references/craft.md` — the house rules (layout, type, colour, motion, copy, imagery) that every template shares, and the things the user has rejected.
- `references/deliverables.md` — the page set, style guide, buyer guide, 404, Figma, deploy and README requirements.

## Why the past rounds failed or succeeded

The user judged early rounds "rubbish" when they were: a whole site built before the direction was agreed, generic stock footage, dark mode by default, decoration standing in for an idea (dots, hairlines, corner brackets, tag chips), scroll-jacking, "showing off craft" sections with no job for the visitor (edit timelines, call sheets, physics footers), and copy written like narration.

Rounds landed when there was: a single concept taken from the profession itself (a film being made; a drawing becoming a building), a framed and confident hero, imagery that looks like one photographer shot it, a footer worth remembering (Longtake end-credits panel, Cielo's photo-window wordmark), small effects and easter eggs that reward attention, and quiet UI that lets the work be loud.

## Workflow

Follow the order. Skipping straight to a full build is the most expensive mistake this user has seen.

1. **Brief.** Confirm the profession, the fictional studio (name, cities, what they make), who the buyer is, and the 3 reference sites. If the user has references, ask for them before proposing a direction. Open every reference and write down what specifically to borrow: layout, structure, pacing, interaction. Borrow structure, not colours, unless the user says to match colours exactly.

2. **Originality check.** Read `references/past-templates.md`. List the moves this template must not repeat. Then find the concept in the profession's own material: its tools, artefacts, rituals and output formats. A graphic designer has grids, specimens, proofs, crop marks, swatches, mockups, process files, printed matter, posters, identities on many surfaces. Pick one artefact as the organising metaphor and let it shape the hero, navigation, work view and footer. One metaphor, held all the way through, beats five clever ideas.

3. **Design questions.** Before any UI, ask 3–4 direction questions with concrete options (concept, palette/type, hero behaviour, imagery source). Use AskUserQuestion with previews. The user expects alignment before code.

4. **Imagery first.** Decide the image source before building, because weak media sinks everything. Options in order of preference: the user's own work; generated imagery with a written art-direction brief (one photographer, one camera, one light, one palette); curated Unsplash/Pexels via the user's key (key stays in the scratchpad, never the repo). Record credits and licences. Never Mixkit or obvious stock.

5. **One screen first.** Build the hero only (desktop 1440 and phone 390) as a static comp on a local server. If useful, build a `hero-lab.html` with several options inside the agreed language. Get approval before the next section.

6. **Section by section.** Add sections one at a time, each with a clear job for the visitor (see craft.md). Show each. When the user says "lean on X", iterate within X's language; don't invent a new concept.

7. **Inner pages.** Work index (at least two views), detail page, about, contact, plus 404, style guide (`system.html`) and buyer guide (`guide.html`). Shared CSS/JS, tokens in `:root`.

8. **Polish pass.** Run the quality bar below at 1440, 1024, 768, 390, 360. Verify by measuring, not by trusting CSS.

9. **Ship.** Clean deploy copy to Cloudflare Pages, Figma file with final desktop frames only, README updated and pushed. Details in deliverables.md. Save a project memory with locked decisions.

## The quality bar

Check every item before calling anything done:

- The concept reads in the first viewport without explanation, and the hero fits the viewport.
- Nothing in the template could be swapped into one of the past templates unnoticed.
- No hairlines, dots, tag pills, corner brackets or decorative lines. Structure comes from space, tone and type.
- Every section has a job for the visitor. If its only job is to look clever, cut it.
- At least one memorable signature per surface: hero, work view, detail page, footer. Plus 2–3 easter eggs (a key shortcut, a live clock, a playful 404).
- Mobile is its own layout, compact and content-first, not squished desktop. Tagline and key copy still show.
- No widows: `text-wrap: pretty` on text, `balance` on headings, plus a no-break-space fallback for Firefox. Measure last lines.
- Motion follows emil-design-eng: custom easings, hover gated by `(hover:hover)`, transforms and opacity only, crossfades not hard cuts, `prefers-reduced-motion` honoured.
- Copy is short, plain and concrete. One line per idea.
- Media loads fast: sized images, `loading="lazy"` below the fold, posters on videos.
- Guide and style guide describe Framer (CMS collections, components, Site Settings, Publish), never HTML/CSS/JS.

## Related skills

Load `emil-design-eng` for motion and component polish, `frontend-design` for aesthetic direction, `agent-browser` for screenshots and measurement, and `figma:figma-use` before writing to Figma.
