# Homepage + CV — maintenance notes

This repo is the only copy. Nothing lives locally.

- Homepage: `index.html` (GitHub Pages, deploys from `main`).
- CV source: `cv/cv.tex`. `cv/cv.pdf` is produced only by `.github/workflows/build-cv.yml` on `main`; never edit or commit it by hand.
- PRs touching `cv.tex` get a compile check. Before handing a PR back, make sure that check passes.
- Fonts are loaded by file name (see `cv/README.md`). Do not change that.

## Content rules (owner's decisions)
- Every change goes into BOTH `index.html` and `cv/cv.tex` (Publications, News, Profile paper count, reviewer lists).
- Only accepted papers are listed. Papers under review are added after acceptance.
- "Research Questions" (homepage) / "Current Research Questions" (CV): first-author directions only; no method names
  or numbers from unpublished work.
- This repo is public. Never write submission details, unpublished results, or plans into it.
