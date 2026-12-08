# Site state

Snapshot of what the site contains and how it is built, last checked against the repo on 9 December 2026. If anything here disagrees with the actual files, the files win. Update this doc when the structure changes.

## History in one paragraph
The site was generated in a Claude chat as a full Astro project, deployed to GitHub Pages, then edited over many rounds. Amogh applied most changes by hand on github.com (uploading files into folders and pasting snippets), so the repo may differ from what the chat believed. Several earlier uploads landed at the repo root by mistake; those were deleted on github.com and each one was confirmed to be an older copy of the file under src. On 9 December 2026 the repo was audited, the missing manual snippets were applied, and these docs were added to the repo. Treat the repo as the source of truth and verify before assuming a change was applied.

## Stack
* Astro 6, content collections with the glob loader (src/content.config.ts), plain CSS, no Tailwind.
* astro.config.mjs: site https://amowgh.github.io, base /amogh_website, trailingSlash 'always'.
* Fonts loaded from Google Fonts: Fraunces, IBM Plex Sans, IBM Plex Mono.
* Contact form posts to Formspree (endpoint still has the placeholder YOUR_FORM_ID).
* Contact map is a Google Maps embed built from site.json contactLocation.
* Deploy: .github/workflows/deploy.yml using withastro/action and actions/deploy-pages.

## Pages (src/pages)
index.astro (Home), about.astro, projects/index.astro, projects/[id].astro, research.astro, music.astro, gallery.astro, resume.astro, blog/index.astro, blog/[id].astro, contact.astro.
Nav items are defined in src/utils/nav.js.

## Components (src/components)
Nav, Footer, SocialIcons (hides any icon whose URL is an empty string), GrainDivider, AvatarPlaceholder (unused since profile.jpg was added), HeroCurve, ProjectCard (optional cover), ResearchCard, MusicCard (optional link, shown as a "Watch on ..." button when there is no YouTube embed), BlogCard, Timeline, SkillBars.

## Collection schemas (src/content.config.ts)
* projects: title, summary, date, category[] (Research, Engineering, Programming, Materials, Manufacturing, 3D Printing, Other), status (Completed, In Progress, Planned), cover? (path under public/, e.g. images/projects/foo.jpg), tools[], technologies[], github?, paper?, presentation?, download?, lessonsLearned?, featured (bool). The futureImprovements field was removed on 9 December 2026 (no forward looking text).
* research: title, type (Publication, Conference Presentation, Poster, Report), status (Published, In Preparation, Submitted, Presented), date, authors, venue?, abstract, pdf?, doi?, citation?, tags[]
* music: title, type (Video, Performance, Collaboration), date, youtubeId?, platform?, duration?, description?, link? (full URL, used when there is no YouTube embed), featured, draft (bool, default false; true hides the entry on Home and Music)
* blog: title, date, category (Metallurgy, Materials Science, Engineering, Research Notes, Music, Learning, Life), tags[], excerpt, draft

## Data files (src/data)
* site.json: name, fullName (first name only), role, tagline, location ("Mumbai and Nagpur, India"), contactLocation ("IIT Bombay"), email, social{github, linkedin, youtube, instagram} (all empty strings for now, so no icons show), intro{short, long}
* resume.json: summary, education[{degree, institution, years, details}], experience[{role, organization, years, bullets}], technicalSkillGroups[{group, items}], leadership[], achievements[], certifications[]. The unused resumePdf field was removed. An empty details string hides that line.
* skills.json: [{category, items[{name, level}]}] levels are 0 to 100, drawn as bars on About
* timeline.json: [{year, title, description, category}] shown on About and the last four on Home
* gallery.json: [{category, items[{caption, src}]}] empty src shows a placeholder tile
* influences.json: not in the repo. The influences snippet was never pasted in; the Music page has Amogh's own hand written "Musical Influences" section instead.

## Content inventory
Projects (src/content/projects):
* mishin-eam-nickel-validation (M.Tech course project MM722, Autumn 2026, Completed)
* solidification-enthalpy-finite-difference (M.Tech course project MM6103, Autumn 2026, Completed)
* perovskite-photodetectors-review (M.Tech seminar, Autumn 2026, Completed)
* petg-vs-petg-cf-fdm-study (featured, In Progress)
* investment-casting-art-objects-recycled-aluminium (final year project, Completed)
* fracture-tensile-3d-printed-pla
* aluminium-foam-fabrication
* mn-ore-beneficiation
Deleted on purpose: investment-casting-wax-patterns, aluminium-scrap-recycling, phase-field-simulation-paraview.
The three M.Tech entries, the IIT Bombay education details, the Computational Methods skill groups and the PG Coordinator role were added from his resume PDF on 9 December 2026. The Resume page lists the 6 newest projects. The perovskite entry leaves out "DFT" and "ab initio MD" from his resume wording, per the jargon rule in CLAUDE.md.

Research: petg-petg-cf-doe-paper (In Preparation, authors "Amogh", no venue yet).
Music: acoustic-cover-session, electric-tone-demo, singer-collaboration. All three are draft: true (hidden) until they have a real youtubeId or link and real titles. With no published entries, the Music page hides the videos section and Home hides the music card.
Blog: dic-pipeline-elastic-region-detection, why-mechanism-not-numbers.

The PETG vs PETG-CF study is a separate, newer project from the PLA study. Keep them listed separately.

## Decisions Amogh made
* Home role line is "Materials Engineer · Guitarist".
* Home intro and About "Who I am" say he is a VNIT graduate doing an M.Tech in Computational Materials Engineering at IIT Bombay, mostly experimental so far, just beginning the computational side (phase field mentioned once, as a starting point). No jargon.
* IIT Bombay education entry first, VNIT second. About page Education card reads from resume.json (first two entries).
* Admission to IIT Bombay is not listed as an achievement.
* Resume page keeps all content but has no Download PDF button.
* Resume location "Mumbai and Nagpur, India". Contact page location "IIT Bombay".
* No full surname and no phone number anywhere on the site. Known exception: the contact email address contains the surname. Kept on purpose (9 December 2026) because it is the only working contact method until the Formspree form is set up. His LinkedIn profile URL also contains the surname, so it is left out on purpose (decided 9 December 2026); keep site.json social.linkedin empty.
* No goals or future aspirations anywhere. Removed so far: the timeline goal entry, the About "Future goals" block, the Research "Future research ideas" block, futureImprovements on all projects, the Music "Upcoming performances" section, and "Target journals" wording on the PETG project and paper.
* Placeholders stay hidden until real values exist, rather than showing fake text or links.
* No setup instructions on public pages (text like "add a Markdown file to ..." belongs in docs, not on the site).
* Research "Laboratory experience" does not list phase field simulation.
* Profile photo is public/profile.jpg, shown on Home with a circular crop. The uncropped profile.jpeg was deleted.

## Edits that were given as manual snippets (status on 9 December 2026)
1. index.astro: import resume, Recent achievement card renders resume.achievements[0] (already applied); featured ProjectCard passes cover (applied 9 December 2026).
2. about.astro: Education card maps resume.education.slice(0, 2) (applied 9 December 2026); Future goals block removed (already applied; a missing closing div left behind by that edit was fixed).
3. music.astro: link={e.data.link} passed to MusicCard (applied 9 December 2026, with the link field in the schema and MusicCard). The influences.json section was not applied and is not needed: Amogh wrote his own influences text.
4. contact.astro: map query and Location line use site.contactLocation (already applied).
5. resume.astro: Download PDF button removed (already applied).
6. projects/index.astro and projects/[id].astro: cover support (applied 9 December 2026).

## Hand edited by Amogh (do not overwrite)
Music page bio, Musical Influences text, equipment list (guitars, amplifiers, recording setup), About philosophy paragraph, footer sentence, hero caption under the curve, profile photo.
