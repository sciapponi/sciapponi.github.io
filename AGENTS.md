# AGENTS.md

## Goal
Build a quiet, minimal, unhurried personal website for Stefano Ciapponi (`sciapponi.github.io`) hosted on GitHub Pages.
Aesthetic: calm conservation-tech + embedded/DSP field notebook. Avoid generic AI/SaaS templates, multi-column card grids, pill/badge clouds, glowing effects, or busy widgets.

## Stack & Fonts
- Static site compatible with GitHub Pages (keep build simple and dependency-light).
- Fonts: `JetBrains Mono` for headings, navigation, metadata, and links; `IBM Plex Sans` for longer body text.
- Generous line-height (`1.65–1.75`), comfortable measure (~65ch for prose), and generous vertical spacing between entries.

## Palette (CSS Custom Properties)
- `--bg: #182026;`
- `--surface: #1f2a32;`
- `--border: #2b3a44;`
- `--text: #dce5e2;`
- `--muted: #8fa3a0;`
- `--accent: #5fa89b;`
- `--accent-hover: #86c7ba;`

## Pages & Structure
- `/` (Home): concise bio, current roles (FBK, University of Trento), research focus, links to sections and profiles.
- `/projects`: single-column, spacious entries separated by subtle borders/spacing (no card boxes or tag pills).
- `/publications`: clean chronological/year-grouped academic entries with venue and links (`pdf`, `arxiv`, `code`/`bibtex`).
- `/showcases`: quiet showcase items (audio/spectrogram notes, hardware demos, talks, artifacts) with short notes.

## Workflow Rules
- Make small, scoped changes and explain what files changed.
- Do not invent publication details, URLs, or metrics not provided in the repo or prompt.
- Always run the local build/check command after edits and verify there are no broken internal links.

## Content 

Keep the content currently the same but make it simple to add content into newer sections, if something is currently empty leave it as an empty page with WIP.
