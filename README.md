# Calculus: web edition (sample)

Chapter 6, *The Integral*, built from the LaTeX source by `build_web.py`
(kept with the book's source, not here). This repository holds only the built pages.
The PDF is the main text.

- `index.html`: chapter introduction and contents
- `6-1.html` … `6-5.html`: one page per section, with the lecture video at the top
- `solutions.html`: full solutions to the You Try It problems

Every push to `main` republishes the site through GitHub Actions (`.github/workflows/pages.yml`).
The pages carry a `noindex` tag while this is a sample, so search engines skip them.
