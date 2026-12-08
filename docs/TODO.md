# TODO and audit checklist

## 1. Audit (done 9 December 2026)
Results, so the next audit can start from here:
1. git pull, npm install, npm run build: no errors. npm audit reports 7 vulnerable build time packages (astro, devalue, esbuild, js-yaml, nanoid, postcss, sharp). They only run during the build, not on the live site. `npm audit fix` covers the non breaking ones; `npm audit fix --force` would move to Astro 7, which is a breaking upgrade. Not run yet.
2. Stray root files: none left. resume.astro, resume.json, site.json, skills.json and timeline.json were deleted on github.com, and the four project Markdown files were moved into src/content/projects. Each deleted root copy was compared with its src version and was older, so nothing was lost.
3. Manual snippets: see "Edits that were given as manual snippets" in SITE-STATE.md. The missing ones (cover support, About Education card, music link) are now applied.
4. Em and en dashes: 86 lines in 26 files, all replaced ("to" for ranges, otherwise commas, colons, periods or parentheses). Includes page titles, the ResearchCard and Nav separators, data files, content Markdown, code comments and README.
5. Jargon: only the M.Tech timeline entry (ICME, CALPHAD, phase field, machine learned interatomic potentials). Rewritten at beginner level.
6. Forward looking text: removed (see Decisions in SITE-STATE.md).
7. Surname: was in astro.config.mjs site URL (fixed to amowgh.github.io) and in the paper's authors placeholder (now "Amogh"). Still in the email address on purpose. No phone number anywhere.
8. resume.json achievements have no admission line. Resume page has no Download PDF button; the unused resumePdf field was removed.

## 2. Placeholders that need his input
Hidden for now, so nothing fake shows on the site:
* site.json social links are empty strings, so no icons show. Add real URLs to bring each icon back. GitHub is probably https://github.com/amowgh (the account that owns this repo). LinkedIn stays empty on purpose: his profile URL contains the surname.
* PETG project GitHub button removed (it pointed at a fake repo). Add `github: "..."` to its frontmatter when the repo is public.
* Music: all three entries have `draft: true`. To publish one, add its youtubeId (or `link:` for the Instagram reel), replace "[Song Title]" or "[Singer's Name]", and delete the draft line.
* Resume IIT Bombay details line is empty (hidden). Add coursework or thesis focus when ready.
* Research reading list section was removed. Re-add if he wants one.

Still visible:
* Contact form still posts to YOUR_FORM_ID, so it will not send. Create a Formspree form and replace the ID in contact.astro.
* Gallery: gallery.json has no image paths yet, so every tile is a placeholder, including captions "[Add a travel photo]" and "[Add an event photo]". Photos go in public/images/gallery/.
* Projects: no cover images yet. Cover support works now: add `cover: "images/projects/<file>"` to frontmatter and put the file in public/images/projects/.

No longer needed:
* Influences photos: there is no influences.json; the Music page uses his own written influences section.

## 3. Open decisions
* Blog category list is shorter than his original brief (no Travel, Books, Thoughts). Add if wanted.
* Email: kept for now even though it contains the surname. Revisit once the contact form works.
* Music page bio reads "jamming! with my friends" across a line break. Possibly a typo in his hand edited text; not changed.
* Decided 9 December 2026: remove all forward looking text, hide placeholders, keep the email, delete profile.jpeg, mark the investment casting project Completed, remove setup instructions from public pages, drop the phase field tag.

## 4. Ideas to add as he progresses (confirm before creating anything)
* Done 9 December 2026: project entries for the perovskite seminar, the solidification term project and the Mishin EAM nickel project.
* A project entry or blog note for the Blender ductile versus brittle fracture animation.
* Skill bar levels for the new Computational Methods group and LAMMPS were set as conservative guesses (40 to 45, curve fitting 70). He should adjust them in skills.json.
* Blog notes on things he is learning in the computational courses, written at a beginner level.
* Update the PETG vs PETG-CF project and research entry as results come in.

## 5. Features from the original brief not built
Site wide search (blog has its own search), dedicated Achievements page, Skills dashboard as its own page (skill bars live on About), Equations in blog posts (needs remark-math and rehype-katex), sitemap and RSS, comments, analytics. Suggest adding only if he asks.
