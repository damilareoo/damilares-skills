# Deliverables

## Folder
`/Users/v/<template-slug>/`, private GitHub repo under damilareoo. Shared `site.css` / `site.js` (or one short prefix, e.g. `ls.css`), tokens at the top. If pages share chrome, use a tiny `build.py` with `src/pages` + `src/partials` and never hand-edit the built HTML.

## Page set (minimum)
| Page | Notes |
| --- | --- |
| Home | Hero, selected work, about strip, footer. Only sections with a job. |
| Work | Two views of every project, filterable by kind. |
| Project | The case-study page, with a strong "next project" exit. |
| About / Studio | Can be an overlay or a page. |
| Contact | Can be an overlay or a page. One obvious action. |
| 404 | On-concept and playful. |
| Style guide `system.html` | Colour, type, buttons, cards, motion, imagery brief. |
| Start here `guide.html` | Buyer setup in ~5 numbered steps with time estimates, then a page map. |

Optional by profession: journal + article, services/pricing, process.

## Guide and style guide copy
Describe the template as Framer: CMS collections (name them, list their fields), components (Header, Footer, overlays), variants, Site Settings, SEO panel, Publish, connect domain, swap social image (1200×630). Never mention HTML, CSS, JS files or data.js. The footer base row links "Start here" and "Style guide".

## Meta
`og.jpg` 1200×630, favicon, apple-touch-icon, page titles and share descriptions on every page.

## Figma
- One file. Pages: Cover (OG 1200×630 + thumbnail 1920×960), Web 1440 (final desktop frames only, named `01 Home`, `02 Work — grid`, ...), Foundations (variables, text styles, components).
- No earlier iterations in the file. Desktop breakpoint only unless asked.
- Load `figma:figma-use` before any write. The user sets the file thumbnail manually.
- Captures: add Figma's capture script only to local builds; strip it from deploys.

## Deploy
- Cloudflare Pages: build a clean copy in the scratchpad (drop labs, explorations, credits, capture scripts, harness files), then `npx wrangler@3 pages deploy <dir> --project-name <slug> --branch main`.
- Bump `?v=` on CSS/JS links.
- Update README (pages table, run locally, structure, deploy, "Before selling") and push. No emojis in README. Never commit keys.
- Save a project memory with the live URL, repo, palette, type, signatures and anything the user loved or rejected, then add the template to `references/past-templates.md` in this skill.
