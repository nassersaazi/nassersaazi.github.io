# Portfolio Site — Design

**Date:** 2026-06-09
**Owner:** Nasser Ssessaazi
**Status:** Approved

## Goal

A simple single-page portfolio site for Nasser Ssessaazi, aimed primarily at
employers/recruiters, with an Osaka Jade theme in dark and light variants
(default dark). Hosted on GitHub Pages at `nassersaazi.github.io`.

## Stack & Hosting

- **Astro** static site, project root `~/Work/portfolio`.
- No client-side framework. The only JavaScript is the theme toggle.
- Deployed to **GitHub Pages** via the official `withastro/action` GitHub
  Action on push to `main`.
- Site language: **English**.

## Layout

Single page, terminal-inspired. The whole page reads as one terminal window:

- Window chrome: traffic-light dots and a `nasser@portfolio` title bar.
- Monospace typography throughout.
- Each section is introduced by a shell-prompt header (`❯ command`).

### Sections (in order)

| Prompt | Content |
|---|---|
| `❯ whoami` | Hero: name, "Software Engineer", Duisburg DE, one-line bio |
| `❯ cat experience.md` | Ubuntunet Alliance (Senior SWE, 2021–2024, Lilongwe), Pegasus Technologies (Software Developer, 2019–2021, Kampala), Btrust Builders (Software Engineer), Universität Duisburg-Essen (student tutor, 2025) |
| `❯ ls projects/` | pickhardtpayments (Python, Lightning payments), peer-observer (Rust, Bitcoin P2P monitoring), ml_models (Python/Jupyter ML implementations) — each linked to GitHub |
| `❯ cat writing.md` | Technical Medium posts: coin selection in Bitcoin Core, BIP324 privacy, transaction malleability, Git history, quantum computing. The German travel article is excluded. |
| `❯ printenv skills` | Languages: C#, Python, SQL, Java, Rust. Tech: AWS, Git, Docker, .NET, Prometheus, Grafana, Linux, Ansible. Languages spoken: English (C1), German (B2) |
| `❯ contact --list` | GitHub (github.com/nassersaazi), LinkedIn (linkedin.com/in/nassersaazi), Medium (medium.com/@nassersaazi), email nasserssazi@gmail.com, CV download |

Education (MSc Computer Engineering, Universität Duisburg-Essen, Oct 2024–present)
appears in the hero/about area.

## Theming

Two themes implemented as CSS custom properties on `:root` (dark) and
`[data-theme="light"]`.

### Dark (default) — exact Osaka Jade palette from Omarchy

- Background: `#111c18`; window/card surface: `#0c1512` / `#23372B`
- Foreground: `#C1C497`; bright text: `#F6F5DD`
- Accents: `#2DD5B7` (prompt/highlights), `#509475` (titles), `#9eebb3` / `#8CD3CB` (links)
- Muted: `#53685B`; warning/dots: `#FF5345`, `#E5C736`, `#549e6a`

### Light — cool mint (derived; user-selected variant B)

- Background: `#eef5ef`; window/card surface: `#e2ece4`, border `#b5cbbb`
- Text: `#111c18` headings, `#33443a` body
- Accents: `#0f8a6d` (prompt), `#2e7d5b` (titles), `#1c8a80` (links)
- Muted: `#6d8576`

### Toggle behavior

- Default **dark**. Toggle button (☾/☀) in the terminal title bar.
- Choice persisted to `localStorage`.
- Tiny inline script in `<head>` applies the stored theme before first paint
  (no flash of wrong theme). No `prefers-color-scheme` override — dark is the
  default for first-time visitors per requirement.

## Components

- `src/layouts/Layout.astro` — `<head>`, inline theme script, global CSS import.
- `src/components/Terminal.astro` — terminal window chrome (dots, title bar, toggle).
- `src/components/Prompt.astro` — renders a `❯ command` section header.
- `src/data/site.ts` — single data file with all content (experience entries,
  projects, posts, links, skills) so content updates never touch markup.
- `public/nasser_cv.pdf` — German CV copied from
  `~/Downloads/nasser_cv.docx (2).pdf`, served as the download link target.

## Error Handling & Testing

- Static site: `astro build` passing is the CI gate before deploy.
- Manual checks: all external links resolve; theme toggle works and persists
  in both modes; layout is readable on mobile (terminal window goes full-width,
  sections stack).

## Out of Scope

- Blog hosted on the site (writing links out to Medium).
- EN/DE language toggle.
- Analytics, contact forms, custom domain.
