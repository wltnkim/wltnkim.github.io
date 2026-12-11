# CLAUDE.md

## Project Purpose
Academic personal website and CV for Jisu Kim (Jekyll + GitHub Pages).
This repo is the single source of truth for the website and CV management.

## Key Files
- `_pages/publications.md` — publication list (website)
- `_pages/cv.md` — CV page with PDF link (about.md also links the CV PDF)
- `_pages/about.md`, `_pages/etc.md`, `_pages/projects.md` — other pages
- `_layouts/modern.html` + `assets/css/modern.css` — site look (top nav, profile sidebar) for about/publications/projects/etc/cv; sidebar fields come from `author:` in `_config.yml`, nav from `_data/navigation.yml`. Publication `J3`/`C10` prefixes and `[[pdf](...)]` links are turned into badges/pills by a small script in the layout, so keep that markdown format
- `files/main.tex` — LaTeX source for CV (git-ignored, local only)
- `files/JisuKim_CV_YYYYMMDD.pdf` — compiled CV PDF

## Workflow: Updating CV
1. Edit `files/main.tex`
2. Compile: `cd files && pdflatex main.tex`
3. Copy: `cp files/main.pdf files/JisuKim_CV_YYYYMMDD.pdf`
4. Update PDF link in BOTH `_pages/cv.md` and `_pages/about.md` (grep `JisuKim_CV_` to confirm none are stale)
5. Commit and push

## Publication Conventions
- Numbering: oldest = smallest number (J1, C1), newest = largest. New papers get next number at top.
- Display order: newest first (top of list)
- Author name: always **Jisu Kim** (bold)
- Corresponding author: marked with \* after name
- Co-author names: spell each one exactly as that paper was published — do NOT unify spellings across entries. C10 is "Benjamin S. Riggan", C8 is "Benjamin Riggan", and both are correct. Never blanket find-and-replace an author name.
- Advisor/supervisor mentions outside publication lists (about.md EDUCATION/POSITIONS, CV) use the full name: "Benjamin S. Riggan"
- Abstract presentations: tagged with (__abstract__)
- Do NOT add papers in preparation or under blind review to the public site

## Markdown Gotchas
- kramdown collapses consecutive lines into one paragraph. One-item-per-line blocks outside tables/lists (e.g. SKILLS, Contacts in `about.md`) need a trailing `<br>` on every line but the last.
- Institution names that already contain a city don't repeat it: "University of Tennessee, Knoxville, TN, USA", not "..., Knoxville, Knoxville, TN, USA"
