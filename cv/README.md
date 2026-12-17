# CV — auto-built from `cv.tex`

**Source of truth:** `cv.tex` (XeLaTeX). **Output:** `cv.pdf` — built by GitHub Actions, never edit or upload it by hand.

## Update
1. Edit `cv/cv.tex` on GitHub (pencil icon; or press `.` for the web editor), or let Claude open a PR.
2. Commit to `main` (or merge the PR).
3. `Build CV` compiles it and commits `ci: rebuild cv.pdf` (~3 min). The homepage "Download CV" link (`cv/cv.pdf`) updates by itself.

Pull requests that touch `cv.tex` are compiled as a check; the PDF is attached to the run as artifact `cv-preview`.
If a build fails, the live PDF stays at the previous version — check the Actions tab.

## Fonts
Fonts are loaded by **file name** (`texgyreheros`, `FandolHei-Regular.otf`), both shipped with TeX Live.
Do not switch back to family names (`Noto Sans CJK SC`, `Droid Sans Fallback`, ...): those depend on the host's
fontconfig, and that broke every CI build from May to Dec 2026.

## Conventions
- `\me{Tianle Zhang}` bold name · `\eq` equal contribution (*) · `\corr` corresponding author (†)
- Section heads use `\section*{...}`

## Local preview (optional)
Requires a full TeX Live: `cd cv && latexmk -xelatex cv.tex`
