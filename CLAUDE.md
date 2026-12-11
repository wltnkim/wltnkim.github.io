# CLAUDE.md

## Project Purpose
Academic personal website and CV for Jisu Kim (Jekyll + GitHub Pages).
This repo is the single source of truth for the website and CV management.

## Key Files
- `_data/publications.yml` — publication list (website). Rendered at the bottom of the About page (`/#publications`) by `_includes/publications.html`; domestic (Korea) entries sit in a collapsed block.
- `_pages/cv.md` — CV page with PDF link (about.md also links the CV PDF). cv/projects/etc pages still build but are hidden from the nav
- `_pages/about.md` — the single main page. Section ids `{#about}`, `{#research}`, `{#education}`, `{#positions}` are nav anchors (`_data/navigation.yml`); keep them when editing headings
- `_pages/etc.md`, `_pages/projects.md` — hidden pages
- `_layouts/modern.html` + `assets/css/modern.css` — site look (top nav, profile sidebar) for about/publications/projects/etc/cv; sidebar fields come from `author:` in `_config.yml`, nav from `_data/navigation.yml`.
- `files/main.tex` — LaTeX source for CV (git-ignored, local only)
- `files/JisuKim_CV_YYYYMMDD.pdf` — compiled CV PDF

## Workflow: Updating CV
1. Edit `files/main.tex`
2. Compile: `cd files && pdflatex main.tex`
3. Copy: `cp files/main.pdf files/JisuKim_CV_YYYYMMDD.pdf`
4. Update PDF link in BOTH `_pages/cv.md` and `_pages/about.md` (grep `JisuKim_CV_` to confirm none are stale). Change only the filename and keep the trailing `{:target="_blank" rel="noopener"}` so the PDF opens in a new tab
5. Commit and push

## Publication Conventions
- Numbering: oldest = smallest number (J1, C1), newest = largest. New papers get next number at top.
- Display order: newest first (top of list)
- Author name: always **Jisu Kim** (bold). In `publications.yml` write it plain; the include bolds it automatically
- Corresponding author: marked with \* after name
- Co-author names: spell each one exactly as that paper was published — do NOT unify spellings across entries. C10 is "Benjamin S. Riggan", C8 is "Benjamin Riggan", and both are correct. Never blanket find-and-replace an author name.
- Advisor/supervisor mentions outside publication lists (about.md EDUCATION/POSITIONS, CV) use the full name: "Benjamin S. Riggan"
- Abstract presentations: `tags: [abstract]` in `publications.yml`
- Do NOT add papers in preparation or under blind review to the public site

## Markdown Gotchas
- kramdown collapses consecutive lines into one paragraph. One-item-per-line blocks outside tables/lists (e.g. SKILLS, Contacts in `about.md`) need a trailing `<br>` on every line but the last.
- Institution names that already contain a city don't repeat it: "University of Tennessee, Knoxville, TN, USA", not "..., Knoxville, Knoxville, TN, USA"; "University of Nebraska-Lincoln, NE, USA", not "..., Lincoln, NE, USA"
