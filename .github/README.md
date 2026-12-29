# Viet Anh Vu — CV & personal site

Source for **[vuvietanh2309.github.io](https://vuvietanh2309.github.io/)**. The LaTeX CV is the single source of truth:
the PDFs and the website are both built from it on every push.

| Download | |
|---|---|
| [Full CV (PDF)](https://vuvietanh2309.github.io/VuVietAnh_CV.pdf) | complete, English |
| [CV tiếng Việt (PDF)](https://vuvietanh2309.github.io/VuVietAnh_CV_vi.pdf) | complete, Vietnamese |
| [2-page academic](https://vuvietanh2309.github.io/VuVietAnh_CV_2p_academic.pdf) | research first |
| [2-page industry](https://vuvietanh2309.github.io/VuVietAnh_CV_2p_industry.pdf) | engineering first |

## How it works

```
resume.tex, resume_vi.tex ──► cv/*.tex  ─┐
resume_academic.tex       ──► cv_v2/*.tex ├─► xelatex ──► 4 PDFs ─┐
resume_industry.tex       ──► cv_v2/*.tex ┘                       ├─► GitHub Pages
site/build.py  reads resume(.vi).tex + cv/*.tex  ──► HTML site ──┘
```

- `resume*.tex` – entry points; each `\input`s its sections in order. Class: `russell.cls`.
- `cv/` – sections of the full CV (`*_vi.tex` = Vietnamese). `cv_v2/` – shorter sections for the 2-page versions.
- Frozen versions, kept as they were before the 3-page rewrite (not built by CI, not on the site):
  `resume_full.tex` → `cv_full/` (4-page English, 2026-12-09), `resume_vi_full.tex` → `cv_vi_full/` (5-page
  Vietnamese), `resume_2page.tex` → `cv_2page/`. `publish.sh` still compile-checks them.
- `site/` – `build.py` turns the CV sections into the website (`template.html`, `style.css`, `portfolio.py`,
  `content.json`, `posts/`).
- `.github/workflows/deploy.yml` – compiles the four PDFs, builds the site, deploys to Pages. On pull requests it
  only runs the build (compile check); nothing is deployed until the change is on `main`.
- `private/` (git-ignored) – phone and address; only used for local PDFs, never published.

## Edit & publish

```bash
./publish.sh               # compile-check every PDF + the site, then commit and push (site updates in ~2 min)
./publish.sh "message"     # same, with your own commit message
./publish.sh --watch       # auto-publish 30 s after you stop editing resume.tex, resume_vi.tex or cv/*.tex
```

Build locally without publishing:

```bash
latexmk -xelatex resume.tex          # or resume_vi / resume_academic / resume_industry
python3 site/build.py --out _site    # then open _site/index.html
```

Needs a TeX distribution with `xelatex` (MacTeX / TeX Live) and Python 3.10+.
