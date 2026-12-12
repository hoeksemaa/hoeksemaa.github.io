# AGENTS.md

This file gives guidance to AI coding agents that work with code in this repository.

## Project Overview

Personal portfolio website built with Jekyll, hosted on GitHub Pages at https://hoeksemaa.github.io.

## Development Commands

```bash
# Install dependencies
bundle install

# Run local development server (http://localhost:4000)
bundle exec jekyll serve

# Build site for production
bundle exec jekyll build
```

## Architecture

- **Static site generator:** Jekyll with kramdown markdown
- **Theme:** minima
- **Collections:** `_projects/` - each markdown file becomes a project page at `/projects/:name`; `_videos/` - each markdown file becomes a video page at `/videos/:name`, listed on `/videos`
- **Layouts:** `_layouts/default.html` - base template: a masthead (name, then text links from `_data/navigation.yml`) over one 640px column. The body gets a class per page type (`page-home`, `page-posts`, `page-projects`, `page-videos`).
- **Navigation:** `_data/navigation.yml` - the single list of masthead links (label, url), in display order. Edit a label here and every page picks it up. The HOME entry is not shown as a link: the name in the masthead links home.
- **Styling:** `assets/css/style.css` - paper and ink: Newsreader (serif) for text, Geist Mono for labels, orange (`--accent`) only on link underlines, focus rings, and the open page. Every color is a variable in `:root`. Essays (`page-posts`) are justified on desktop; other pages are not, because long URLs open wide gaps. Phone text is 16px or larger.
- **Home clips:** `assets/images/home/*.webp` are short animated WebP loops (Kowloon: one day; PorchBench: one delivery; Mars: one full turn), each with a `.jpg` still for readers who ask for reduced motion. They are `<img>`, not `<video>`, on purpose: the visit beacon counts every `<video>`. Make them from Playwright screenshots, `ffmpeg` to crop and scale, and `img2webp -lossy` to encode; keep each loop under about 500 KB.
- **Favicon:** the blackletter H from John's family-tree project (`hoeksemaa/family-tree`, `public/`), on every page. `_layouts/default.html` links `assets/images/favicon.svg` (red, gold in dark mode), `favicon-32.png`, and `apple-touch-icon.png`. `favicon.ico` at the root (16 and 32 px, made from the 32 px PNG) covers pages without the layout, such as `back-room.html`. Pages do not set their own icon.

## Content Structure

All content pages use YAML frontmatter. Project files in `_projects/` require `title` and `date` fields. Video files in `_videos/` require `title` and `date` fields and embed a `<video>` whose file lives in `assets/video/` (mp4, H.264 + AAC, `faststart`, under GitHub's 100 MB file limit). Root pages (`index.md`, `projects.md`, `writings.md`, `videos.md`, `about.md`) use `layout: default`. `about.md` keeps `redirect_from: /contact`, so old `/contact` links still work.

## Resume versions

- `assets/Hoeksema-Resume.pdf` is always the latest resume. `about.md` links it, and links already sent keep working.
- The site lists only the latest resume (John's rule). Never link an old version from any page.
- `assets/resumes/Hoeksema-Resume-X.Y.pdf` keeps every version. A new major number is a rewrite; a new minor number is an edit.
- To publish a new version: add `assets/resumes/Hoeksema-Resume-X.Y.pdf`, copy it over `assets/Hoeksema-Resume.pdf`, and make sure the PDF's title field is `Hoeksema-Resume` (browsers show it as the tab title).

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-09-08 | Google Docs export, "Software Engineer" header |
| 2.0 | 2026-11-04 | Rewrite in Parth Agrawal's layout; source in John's job-search repo (`documents/resume-2026-11/resume.html`) |
| 2.1 | 2026-11-06 | Edit of 2.0 in the same source file: "AI Engineer" at Fractal, a Cerelog role in place of the EOG project, and a "Tech Stack" section above Education |
| 2.2 | 2026-11-10 | Edit of 2.1 in the same source file: a "Projects" section with Kowloon Walled City, no Dialect Modification bullet, each text size 1pt smaller, and 0.4in margins |

## FDE resume

- A second resume track for forward deployed engineer (FDE) roles. Source in John's job-search repo (`documents/resume-fde/resume.html`).
- `assets/Hoeksema-FDE-Resume.pdf` is always the latest FDE resume. John sends this link himself; no site page links it.
- `assets/resumes/Hoeksema-FDE-Resume-X.Y.pdf` keeps every FDE version.

| Version | Date | Notes |
|---|---|---|
| 1.0 (beta) | 2026-12-11 | Copy of resume 2.2 with 4 cuts, then a "Custom Demos for Startups" entry (5 demos) and no "long-horizon tasks"; then demo outcomes, "Built just by me in a week." (Stage Zero), PyTorch and Three.js, and Data and Infra merged into Backend. Then Brain Pong back under the Cerelog role in Experience, without the recordings bullet. 1 page. In beta, each edit overwrites 1.0 (John's rule) |

## Custom domain

The site moved to https://johnhoeksema.com on 2026-09-29. John bought the domain with Cloudflare Registrar, so Cloudflare runs its DNS. `hoeksemaa.github.io`, `www`, and `http://` all redirect to `https://johnhoeksema.com`. John completed these steps:

1. In Cloudflare DNS, he added four `A` records for `@` (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and a `www` `CNAME` to `hoeksemaa.github.io`. All records are "DNS only" (grey cloud).
2. In the repo settings, he set Pages → Custom domain to `johnhoeksema.com`. GitHub committed the `CNAME` file.
3. GitHub issued the HTTPS certificate for both names, and he turned on "Enforce HTTPS".
