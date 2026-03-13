# CLAUDE.md — AI Assistant Guide for vuepress-blog-template

This file provides context for AI assistants (e.g., Claude) working in this repository.

---

## Project Overview

This is a **VuePress 1.x blog template** built with the `vuepress-theme-modern-blog` theme. It serves as a starter template for creating a personal website and blog with posts, a projects showcase, social links, comments (Disqus), analytics (Google Analytics), and live chat (Crisp).

- **Author:** Ahmad Mostafa (zoaby.am@gmail.com)
- **License:** MIT
- **Upstream:** https://github.com/z3by/vuepress-blog-template

---

## Repository Structure

```
vuepress-blog-template/
├── .github/
│   └── workflows/
│       ├── lint.yml               # CI: runs markdownlint on every push
│       └── docker/lint/
│           ├── Dockerfile         # Docker image with markdownlint-cli
│           └── entrypoint.sh      # Runs: markdownlint '**/*.md' --ignore node_modules --fix
├── .vuepress/
│   ├── config.js                  # PRIMARY config — theme, nav, plugins, SEO
│   ├── public/                    # Static assets served at site root
│   │   ├── images/                # hero.jpeg, bg_1.png, post images
│   │   ├── favicon*.png           # Favicons (multiple sizes)
│   │   ├── apple-touch-icon.png
│   │   ├── site.webmanifest
│   │   ├── robots.txt
│   │   └── safari-pinned-tab.svg
│   └── styles/
│       ├── palette.styl           # Color variables ($accentColor, $secondaryColor, etc.)
│       └── index.styl             # Custom CSS overrides (Stylus syntax)
├── _posts/                        # Blog post Markdown files
├── _projects/                     # Project showcase Markdown files
├── deploy.sh                      # Manual GitHub Pages deployment script
├── .markdownlint.yml              # Relaxed markdownlint rules
├── .gitignore                     # Ignores node_modules/ and dist/
├── package.json
├── yarn.lock
├── README.md
└── jjNotes.md                     # Personal setup/learning notes (not published)
```

---

## Development Commands

```bash
# Install dependencies
yarn

# Start local dev server at http://localhost:8080/
yarn dev

# Build static site to .vuepress/dist/
yarn build
```

Use **yarn** (not npm) — a `yarn.lock` is present.

---

## Key Dependencies

| Package | Version | Role |
|---|---|---|
| `vuepress` | ^1.2.0 | Static site generator |
| `vuepress-theme-modern-blog` | ^2.4.1 | Blog theme (navbar, hero, cards, footer) |
| `vuepress-plugin-crisp` | ^1.0.0 | Live chat widget integration |

---

## Configuration: `.vuepress/config.js`

This is the **single most important file** to edit when customizing the site.

### Placeholder values that must be replaced before deploying

| Placeholder | Purpose |
|---|---|
| `<TITLE>` | Site title shown in browser tab and SEO |
| `<DESCRIPTION>` | Site meta description |
| `<YOUR NAME> or <YOUR SITE NAME>` | About card display name |
| `<BIO>` | Short bio shown on home page |
| `<DISQUS SITE ID>` | Disqus short name for comments |
| `<GOOGLE ANALYTICS ID>` | GA tracking ID (format: `UA-XXXXXXXXX-X`) |
| `<YOUR SITE DOMAIN NAME>` | Used to generate the sitemap |
| `<CRISP SITE ID>` | Crisp chat widget site ID |

### Theme features configured here

- **`heroImage`** — path to the home page banner image (relative to `public/`)
- **`nav`** — top navigation items; uses Element UI icon names (`el-icon-*`)
- **`about`** — home page about card (`fullName`, `bio`, `image`)
- **`footer.contact`** — social link icons; supported types: `github`, `instagram`, `facebook`, `linkedin`, `youtube`, `twitter`
- **`footer.copyright`** — copyright text and link
- **`socialShare` / `socialShareNetworks`** — floating share button on posts
- **`summary` / `summaryLength`** — post preview card settings (default 300 chars)
- **`sitemap` + `hostname`** — auto-generates `sitemap.xml` for SEO
- **`disqus`** — comment threads per post
- **`googleAnalytics`** — site traffic analytics

---

## Theming: `.vuepress/styles/`

### `palette.styl` — Color variables

```stylus
$accentColor = #5377A6      // Primary accent (blue)
$secondaryColor = #024873   // Secondary accent (dark blue)
$textColor = #2c3e50        // Body text
$codeBgColor = #273859      // Code block background
```

Change these to rebrand the entire site color scheme.

### `index.styl` — Custom overrides

Add any additional CSS here using Stylus syntax. Use `!important` sparingly (only when theme styles cannot be overridden otherwise).

---

## Content: Blog Posts (`_posts/`)

Each post is a Markdown file. The filename is used internally; the published slug comes from frontmatter.

### Required/recommended frontmatter

```yaml
---
date: 'YYYY-MM-DD'          # Required for sorting
slug: my-post-slug          # URL path segment
title: Post Title
description: Short description shown in SEO and post cards
author: Author Name
location: City, Country
tags:
  - tag1
  - tag2
image: /images/my-image.jpg  # Hero image for the post card
featured: true               # Promotes to featured section on home page
meta:
  - name: title
    content: Post Title
  - name: description
    content: Short description
  - name: keywords
    content: comma, separated, keywords
  - name: author
    content: Author Name
  - name: language
    content: English
---
```

- Images referenced in `image:` must live under `.vuepress/public/` and use the path relative to that directory (e.g., `/images/photo.jpg`).
- `featured: true` pins the post to the featured section on the home page.

---

## Content: Projects (`_projects/`)

Project files follow the same frontmatter structure as posts. They are displayed on the `/projects/` route linked in the navbar.

---

## Static Assets (`.vuepress/public/`)

Files placed here are served at the site root at build time.

- `/images/` — post images, hero image, profile image
- Favicon set — replace all `favicon-*.png`, `apple-touch-icon.png`, `site.webmanifest`, etc. when customizing
- `robots.txt` — already present; edit to adjust crawler rules

---

## Deployment

### Manual (GitHub Pages)

`deploy.sh` builds the site and force-pushes the `dist/` directory to the `gh-pages` branch of a target repository:

```bash
sh deploy.sh
```

Before using, update the `git push` target in `deploy.sh`:

```bash
# Current (upstream author's repo — change this):
git push -f git@github.com:z3by/my-profile.git master:gh-pages

# Replace with your own:
git push -f git@github.com:<USERNAME>/<REPO>.git master:gh-pages
```

The script uses SSH, so an SSH key must be configured with GitHub.

### CI/CD (GitHub Actions)

`.github/workflows/lint.yml` runs on every push:

1. Checks out the code.
2. Runs `markdownlint` (via Docker) with `--fix` to auto-correct markdown issues.
3. Commits any fixes back to the repo.
4. Pushes the commit only when on the `master` branch.

---

## Markdown Linting

Configuration is in `.markdownlint.yml`. Rules in effect are **relaxed** — the following are disabled:

- `whitespace`
- `line_length`
- `ul-start-left`
- `ul-indent`
- `no-inline-html`
- `no-bare-urls`
- `fenced-code-language`

Do not add excessive inline HTML or excessively long lines, but these will not fail CI if present.

---

## Git Conventions

- **Main branch:** `master`
- **Feature branches:** use descriptive names (e.g., `claude/add-claude-documentation-Jiqqp`)
- Commit messages follow a loose convention; CI commits use the prefix `ci:`
- The `yarn.lock` file must be committed — do not delete it

---

## AI Assistant Guidelines

### What to be careful about

1. **Do not modify `.vuepress/config.js` placeholder values** (`<TITLE>`, `<BIO>`, etc.) unless the user explicitly provides replacement values. These are intentional template markers.
2. **Do not change `deploy.sh`'s push target** without explicit instruction — it points to the upstream author's GitHub Pages repository.
3. **Do not rename or restructure `_posts/` or `_projects/`** — the VuePress blog plugin discovers content by these directory names.
4. **Stylus syntax** is used for styles, not CSS or SCSS. Keep `.styl` files in Stylus format.
5. **VuePress 1.x** is in use, not VuePress 2.x. APIs, plugins, and theme configuration differ significantly between versions — do not suggest VuePress 2.x solutions.

### Common tasks

| Task | What to change |
|---|---|
| Add a blog post | Create a new `.md` file in `_posts/` with correct frontmatter |
| Add a project | Create a new `.md` file in `_projects/` with correct frontmatter |
| Change site colors | Edit `$accentColor` / `$secondaryColor` in `.vuepress/styles/palette.styl` |
| Change site title/description | Edit `title` and `description` in `.vuepress/config.js` |
| Add a nav link | Add an entry to `themeConfig.nav` in `.vuepress/config.js` |
| Add a social link | Add an entry to `themeConfig.footer.contact` in `.vuepress/config.js` |
| Add custom CSS | Add Stylus rules to `.vuepress/styles/index.styl` |
| Replace hero image | Update `themeConfig.heroImage` path and place the image in `.vuepress/public/images/` |
| Enable comments | Set `themeConfig.disqus` to your Disqus site short name |
| Enable analytics | Set `themeConfig.googleAnalytics` to your GA tracking ID |
| Replace favicons | Replace all favicon files in `.vuepress/public/` |

### Running the project

Always install with `yarn`, never `npm install`. The dev server runs at `http://localhost:8080/`.
