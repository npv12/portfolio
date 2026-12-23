# Portfolio

Personal portfolio and engineering blog for Pranav Nedungadi, built with Next.js (App Router) and deployed to Firebase Hosting.

- Live site: https://pnpv12.web.app
- Writing: https://pnpv12.web.app/blogs
- RSS feed: https://pnpv12.web.app/feed.xml

## Stack

- **Framework:** Next.js 16, React 19, TypeScript
- **Styling:** Tailwind CSS v4 (`@tailwindcss/postcss`, `@tailwindcss/typography`) with custom CSS design tokens
- **Blog pipeline:** `gray-matter`, `marked`, `shiki` (dual light/dark themes), `mermaid` v13, `html-react-parser`
- **Icons:** `react-icons`
- **Hosting:** Firebase Hosting via GitHub Actions

## Features

- Static prerendered pages for the home page, blog index, individual posts, OG cards, RSS (`/feed.xml`), `robots.txt`, and `sitemap.xml`
- Light and dark color scheme with `light-dark()` OKLCH tokens and persistence
- Markdown blog with code highlighting, copy-code controls, Mermaid diagrams with an expand dialog, sticky table of contents, reading progress bar, and related-post suggestions
- Generated OpenGraph social cards per route and post, plus JSON-LD structured data
- Interactive 3D skill sphere in the intro section

## Local Development

Requires Node.js 20+.

```bash
git clone https://github.com/npv12/portfolio.git
cd portfolio
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Scripts

- `npm run dev` — start local dev server
- `npm run build` — type-check and build all static routes
- `npm run start` — serve the production build locally
- `npm run lint` — run ESLint (`eslint-config-next`)
- `npm run beautify` — format JS/TS/JSON files with Prettier

## Content & Customization

Personal data lives under `src/data/`:

- `src/data/basic.ts` — name, role, site URL, contact and social links
- `src/data/experience.ts` — work history
- `src/data/projects.ts` — featured projects and blog links
- `src/data/skills.ts` — skill groups and icons

Resume PDF lives at `public/resume.pdf`.

### Adding a Blog Post

Drop a Markdown file in `public/blogs/<slug>.md` with frontmatter:

```markdown
---
title: "Post Title"
date: "2026-12-23"
description: "One-line summary shown in the index, meta tags, and OG card."
author: "Pranav Nedungadi"
tags: ["PostgreSQL", "Python"]
---
```

All `.md` files in `public/blogs/` are picked up automatically by `src/lib/blogs.ts` and prerendered during `npm run build`.

## Project Structure

```text
public/
├── blogs/        # Markdown blog posts
└── resume.pdf    # Downloadable resume
src/
├── app/          # App Router pages, layout, OG images, RSS feed, sitemap, robots
├── components/   # Shared UI components (article/ holds TOC, copy-code, reading progress)
├── data/         # Personal info, experience, projects, skills
├── lib/          # Blog loader, Markdown/Shiki renderer, OG card renderer
├── sections/     # Home page sections (Intro, Experience, Projects, Writing, Skills, Contact)
├── styles/       # Design tokens, base styles, component/section/blog stylesheets
├── theme/        # Light/dark scheme helpers and build-time palette mirror
└── types/        # Shared TypeScript interfaces
```

### Color System

`src/styles/tokens.css` defines two OKLCH scales (`sage` neutral and `blue` accent) as `light-dark()` pairs and maps them onto semantic tokens (`--paper`, `--ink`, `--line`, `--signal`, etc.).

`src/theme/palette.ts` mirrors those values at build time for OG cards, icons, and browser `theme-color` metadata. Keep both files in sync when changing colors (and update `src/app/icon.svg` if the static favicon colors change).

## Deployment

Merges to `main` build and deploy automatically to Firebase Hosting via `.github/workflows/firebase-hosting-merge.yml`. Pull requests create preview channels via `.github/workflows/firebase-hosting-pull-request.yml`.

## License

MIT — see [LICENSE](LICENSE).
