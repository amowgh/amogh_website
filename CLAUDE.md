# Amogh's portfolio site

Personal portfolio and notes site for Amogh. Astro static site, plain CSS, minimal JS, deployed to GitHub Pages.

Live: https://amowgh.github.io/amogh_website/
Repo folder on his machine: ~/Documents/GitHub/amogh_website

Read these before making changes:
* docs/SITE-STATE.md : what exists, schemas, design decisions, what is applied vs unverified
* docs/TODO.md : audit checklist, placeholders that need his input, open decisions

## Commands
* npm install : once per machine
* npm run dev : local preview at http://localhost:4321/amogh_website/
* npm run build : must pass before any commit
* Deploy: pushing to main runs .github/workflows/deploy.yml (withastro/action then deploy-pages). Takes 1 to 2 minutes. Check the Actions tab.

## Config that must not break
* astro.config.mjs: site is https://amowgh.github.io, base is /amogh_website, trailingSlash is 'always'.
* Internal links and public assets must use import.meta.env.BASE_URL. Hardcoded "/about/" style links will 404 on GitHub Pages.
* All internal links end with a trailing slash.

## Where things live
* src/content/{projects,research,music,blog}/*.md : one Markdown file per entry. Frontmatter is validated by src/content.config.ts. A bad or missing field fails the whole build.
* src/data/*.json : site.json, resume.json, skills.json, timeline.json, gallery.json, influences.json
* src/pages/*.astro : routes. Some text is hardcoded here (About page sections, Research page lab experience and reading list, Music page bio and equipment).
* src/components/ : reusable UI. src/layouts/BaseLayout.astro : head, fonts, theme script, nav and footer.
* src/styles/global.css : all design tokens and shared styles. No Tailwind, no UI framework.
* public/ : favicon.svg, robots.txt, profile.jpg, images.

## Writing rules for any text on this site (strict)
* Never use em dashes or en dashes anywhere, including year ranges and lists. Use periods, commas, colons, or the word "to" ("2022 to 2026"). Hyphens inside words are fine.
* Plain, direct, first person voice. No marketing language, no AI sounding phrasing.
* Amogh is an M.Tech student in Computational Materials Engineering at IIT Bombay, after a B.Tech in Metallurgical and Materials Engineering at VNIT Nagpur. His real depth is experimental: SEM fractography, mechanical testing, failure analysis, additive manufacturing, investment casting. Describe computational work at a beginner level. Do not use heavy jargon he has not used (ICME, CALPHAD, DFT, machine learned potentials).
* No goals, aspirations or forward looking career statements anywhere on the site.
* Education lists IIT Bombay first, VNIT immediately after.
* Getting admitted to a college is not an achievement. Do not list it under achievements.
* Public site uses first name only. Never add his surname or phone number anywhere in the repo or site.
* Home role line is exactly: Materials Engineer · Guitarist
* Resume page location reads "Mumbai and Nagpur, India". Contact page and map use "IIT Bombay" (site.json contactLocation).
* The Resume page has no Download PDF button and there is no resume.pdf on the site. Keep it that way unless he asks.

## Working rules
* Run git pull first. He sometimes edits files directly on github.com.
* He hand edited several files (music bio, equipment, philosophy, footer text, home captions). Always read a file before editing it. Never overwrite a whole page file from memory or from a template.
* Prefer small targeted edits over rewrites.
* Run npm run build after every change and fix errors before committing. A single missing import in index.astro once broke every deploy.
* Show him the diff and wait for approval before committing or pushing.
* After any structural change (new field, new page, new data file), update docs/SITE-STATE.md in the same commit.
* Do not commit node_modules, dist, or .astro. They are in .gitignore.

## Design system (keep consistent)
* Palette called patina: blue green oxide tones with a brass secondary accent. Light and dark themes via CSS variables in global.css.
* Fonts: Fraunces for headings, IBM Plex Sans for body, IBM Plex Mono for all metadata (dates, tags, status, categories).
* Recurring motifs: faceted GrainDivider line between sections, hexagon logo, stress strain curve in the hero.
* Scroll reveal and skill bars are progressive enhancement: content is visible by default and only animates when the html.js class is present.
