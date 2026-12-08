# acul71.github.io

One hand-written page: what I do, what it costs, and how to reach me.
Live at <https://acul71.github.io>.

- `index.html` — the whole site. Plain HTML + one inline CSS block, no JavaScript,
  no framework, no fonts, no analytics, no build step. `cv.pdf` is printed from it
  (`@media print` block in the same file).
- `og.png` / `assets/img/og.svg` — the 1200×630 card that shows up when the link is shared.
- Keep it small: the page must stay under ~60 KB so it loads instantly and can be edited
  in one minute over SSH.

The previous Bootstrap/Start-Bootstrap resume theme (last touched Sep 2026) is preserved
in git history and tagged `pre-reshape-2026-12-08`:

```
git checkout pre-reshape-2026-12-08 -- index.html
```
