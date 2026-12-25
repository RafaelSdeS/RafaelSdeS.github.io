# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, no-build personal portfolio site (in Portuguese, "SitePessoal"). Plain HTML/CSS with two small inline vanilla-JS scripts (no package manager, no build step). GitHub Pages publishes `main` at `https://rafaelsdes.github.io/`: **a push to `main` is a release**.

## Running locally

There is no build/test/lint tooling. Open the HTML files directly in a browser, or use the VS Code "Live Server" extension (`.vscode/settings.json` sets its port to 5503) for auto-reload while editing.

## Architecture

- `index.html` — **English homepage, the default/primary version.**
- `indexpt.html` — Portuguese translation of the same page. **All four pages share identical structure, section IDs, and classes** — they are kept in sync manually. Any structural or styling change to one almost always needs the same change in the others; only the text content and the `.lang` language-toggle link differ (`index.html` links to `indexpt.html` and vice versa).
- `indexes.html` / `indexfr.html` — Spanish and French translations, same structure and classes again, built from `index.html` (the `<head>` scripts/styles and the end-of-body script are copied byte for byte). Kept deliberately quiet: they're reached only from the footer's `.langs` links (present on all four pages, `aria-current` on the current one) and `hreflang`; their header `.lang` pill points to `index.html` (EN), and their CV pill/links to `resumees.html` / `resumefr.html`. Content changes on the site go into all four pages.
- `style.css` — base styles, reset, design tokens and every component. Colors/fonts are CSS custom properties in `:root` (`--bg`, `--tile`, `--border`, `--border-hi`, `--text`, `--muted`, `--faint`, `--accent`, `--on-accent`, `--header-bg`, `--sans` Space Grotesk, `--mono` JetBrains Mono) — change a token rather than hardcoding values. Dark theme is the default. Light-mode token values are duplicated in two places: a `@media (prefers-color-scheme: light)` block (guarded by `:root:not([data-theme="dark"])` so an explicit manual choice can override system preference) and a `:root[data-theme="light"]` block for the manual toggle. `.theme-toggle` (in the sticky `.top` header, all four pages) calls the inline `toggleTheme()` defined in each page's `<head>`, which flips `data-theme` on `<html>` and persists it to `localStorage`; the same head script re-applies the stored choice before first paint. A second inline script at the end of `<body>` adds `.scrolled` to the header, sets the reading-progress `--p` on it, highlights the nav link of the section in view, pins the other cards of a row to their height while one card's `details` is open (so only that card grows), slides the `.shots` figures, and wires the copy-email button (`data-copy` / `data-done` hold the per-language text, so the script stays identical; hidden without the Clipboard API). Keep both scripts identical across all four `index*.html`.
- Motion layer (end of `style.css`, `/* MOTION */`): the head script adds `.motion` to `<html>` unless `prefers-reduced-motion` is set; only then do `main`'s direct children start hidden and rise in once via an IntersectionObserver in the body script (`.in` + stagger `--d`; the animation uses `backwards` fill so `:hover` transforms still work afterwards). The body script also writes the pointer position `--mx/--my` on the hovered `.tile` for the accent spotlight (`@property --spot`). `toggleTheme()` uses `document.startViewTransition` (when available and `.motion` is on) for a circular wipe from the toggle (`--vx/--vy`). `media.css` disables all transitions/animations under reduced motion and forces revealed tiles visible in print.
- `media.css` — all responsive overrides, loaded after `style.css`. Breakpoints: `max-width: 1080px` (tablet: tiles full width, project tiles pair up, intro/about stay 8 + portrait/photo 4), `680px` (phone: one column), `540px` (nav links hidden, header actions stay; the PT nav needs ~530px). Keep breakpoint-specific rules here.
- `assets/images/` — `rafael-portrait.jpg` (hero), `ufrgsmun-rafael.jpg` (next to Background, no caption on purpose — a Rafael-only 4:5 crop of `_DSC0863.jpg`, the in-focus shot, cut above the country placard so it doesn't read as an event photo; he faces left, so it sits right of the text), `ufrgsmun-press.jpg` (3:2 figure of the Activities card: Rafael speaking at the press interview), `ufrgsmun-committee.jpg` (the whole committee holding placards, shown inside that card's `details` — a `details` may hold one photo, wrapped in `<div class="pic">` so it zooms on hover inside its frame), `nasa-space-apps-certificate.jpg` (linked only from the LUNAX sublinks) and `projects/*.webp` (one 3:2 figure per tile: real screenshots, figures from the user's slides, or renders; `diplomacy.svg` is the app's logo on navy, the globe "D" of its `static/favicon.svg`, and that card's site links go to `/conheca`; `pam.svg` is the wordmark of `logo-nome.svg` from its repo, centered on the same blue; `research.webp` is the older Pareto chart, kept because the user prefers it to the study's newer figures; `file-organizer.svg` is `docs/logo.svg` from its repo on the light blue of its website; `conecta.svg` is `SVG/conecta-vertical-escuro.svg` from its repo on its navy; `lunax-logo.webp` is the team emblem from its Space Apps page, which only serves it at 300×250 (enlarged on black: replace it if the original turns up); `*-app.webp` are the second slides of the five logo cards, 3:2 screens of the real apps, never mockups: retake them when the app changes), plus `og-en.jpg` / `og-pt.jpg` / `og-es.jpg` / `og-fr.jpg` (1200×630 link-preview cards). Three figures (Quant, Winograd, Local LLM) are inline SVG diagrams in the HTML, styled by `.diagram` in `style.css` — schematic only, never invented data.
- `assets/docs/voris-report.pdf` — the VORIS research report, linked from that card's sublinks. Built from the LaTeX source (abnTeX2) and compressed with `gs -sDEVICE=pdfwrite -dPDFSETTINGS=/ebook` (18.5 MB → ~0.6 MB); this machine's TeX lacks babel-portuges and cm-super, so the build used a CTAN copy of babel-portuges via `TEXINPUTS` and `\usepackage{lmodern}` in a scratch copy of the source.
- `assets/docs/ibm-skillsbuild-certificate.pdf` — IBM SkillsBuild completion certificate for submitting the AI Experiential Learning Lab project (10 Dec 2026), linked from the Conecta+ sublinks.
- `assets/icons/` — a custom icon font (generated via IcoMoon, per `assets/icons/Read Me.txt`) with its own `style.css`, `fonts/`, and `selection.json` (reimport into icomoon.io to change icons; don't hand-edit the font). Covers `icon-gmail`, `icon-github`. LinkedIn has no glyph, so the contact tile uses an inline SVG.
- `404.html` — `noindex` error page; also redirects old `/PersonalSite/...` links to the same file at the root (the site moved when the repo became `rafaelsdes.github.io`).
- `<head>` of all four pages (public URL `https://rafaelsdes.github.io/`, GitHub Pages from `main`): absolute canonical / `og:url` / `hreflang` (+ `x-default` → EN), `og:image` = that language's card, `twitter:card`, `favicon.svg` + `apple-touch-icon.png` (root), and an identical JSON-LD `Person` block — facts only from the site. The résumés link the favicon too.
- `tools/og-card.html` — template for the link-preview cards (EN by default, `?lang=pt` / `es` / `fr` for the others; texts mirror the hero). Regenerate after changing the hero or portrait: `chromium-browser --headless --hide-scrollbars --virtual-time-budget=3000 --window-size=1200,630 --screenshot="$PWD/og-en.png" "file://$PWD/tools/og-card.html"` (and `?lang=pt|es|fr` → `og-pt.png` / `og-es.png` / `og-fr.png`), then save each as `assets/images/og-*.jpg` (JPEG q85) and delete the PNGs. `apple-touch-icon.png` is `favicon.svg` rendered the same way at 180×180 with `--default-background-color=0e0f11ff`.
- `resume.html` / `resumept.html` / `resumees.html` / `resumefr.html` + `resume.css` — one-page printable résumé (EN/PT/ES/FR; the ES/FR ones are linked only from their own site pages and link back to `resume.html`), linked from the `CV` pill in each page's `.header-actions`. Deliberately standalone (does not load `style.css`): white, single column, semantic `h2`/`h3`/`ul` for ATS/AI parsing, must print to exactly 1 page (Letter and A4). It restates the site's facts in condensed form — when a project/experience changes on the site, update all four résumés too. Each résumé's `.actions` bar offers its PDF — `resume.pdf` / `resumept.pdf` / `resumees.pdf` / `resumefr.pdf` (`download` names them `Rafael-Silva-de-Souza-CV.pdf` / `-Curriculo.pdf` / `-CV-ES.pdf` / `-CV-FR.pdf`); **regenerate a résumé's PDF whenever it changes**: `chromium-browser --headless --no-pdf-header-footer --print-to-pdf="$PWD/resume.pdf" "file://$PWD/resume.html"` (same for `resumept`, `resumees`, `resumefr`), and check `pdfinfo` reports `Pages: 1`.

## Page layout

All four `index*.html` use one 12-column "bento" grid (`main.bento`, tiles `.tile` sized with `.s4/.s6/.s8/.s12`). Section headings are `h2.group` (big title plus a hairline that fades from the accent); tile titles are `h3`. In order:

1. Intro (`.intro`) + portrait.
2. `#work` ("Current work"): kernel-size study (s6) + Winograd FPGA accelerators with Thomas Schmitz (s6), then Quant as a `.wide` card whose two details texts sit side by side in `.cols`, then the `.focus` strip ("Next steps").
3. Background (`.about`, s8) + photo (`.photo`, s4).
4. `#experience`: VORIS + E3.
5. `#projects`: Diplomacy + Local LLM as an s6 pair, then six s4 tiles (LUNAX, Conecta+, LLM benchmark, File Organizer, PAM, Breakout).
6. `#activities`: one UFRGSMUN card (`.tile.s12.p.wide`): the same card shape, but the figure sits left of a `<div>` holding label → desc, and `details` + `.tags` span the full width below. Inside `details`, `.cols` repeats the split (a `<div>` with both texts, and the extra photo) so the open card stays balanced; `.flip` alternates the photos — figure left in the top row, details photo right — so the details text sits under the toggle. One column on phones.
7. `#contact`: full-width skills tile with groups in two columns, then a full-width `.contact` band: `.pitch` on the left, link rows on the right with a copy-email `.pill.copy`.
8. `footer.credit`.

The sticky `.top` header holds the section nav, the theme toggle and the CV / language pills (`index.html` → `resume.html` + `indexpt.html`; `indexpt.html` → `resumept.html` + `index.html`; `indexes.html` / `indexfr.html` → their own résumé + `index.html`).

## Card shape

Work, experience and project tiles share one shape (`.tile.p`); keep it on every card:

`a.shot-link` figure (links to the live demo when there is one, else the title link) → `.label` → `h3` title link → `.hl` subtitle → `.metric-label` facts line → optional `.sublinks` → `.desc` → `details` ("How I contributed / What I learned") → `.tags`

- **Title (`h3`): what the project is**, in words someone outside the field follows. A bare acronym or name gets a short description ("PAM UFRGS: course enrollment assistant") unless the subtitle right below already explains it.
- **Subtitle (`.hl`): what the project shows.** Never use the finding as the title, and never replace it with bare "effect numbers".
- **App with a logo** (Diplomacy, LUNAX, Conecta+, File Organizer, PAM): the figure is a `.shots` with two slides, logo first and app screen second. It is a native scroll-snap row (touch swipes on its own); the `.slide` arrow (`aria-label` / `data-back` hold the per-language text) goes to the other slide. The second link has `tabindex="-1"` because it repeats the first.
- **Private repo:** no links that would 404. The figure is a `div.shot-link` and the title plain text (Local LLM today).

## Where the card facts come from

Check a card against its repo (cloned next to this one in `~/Documents/`) before changing a number.

- **Kernel-size study** — `alexnet_rafael` (GitHub `dnn_study`), full study in `report/artigo_kernel/`. Three papers drafted, not submitted.
- **Winograd accelerators** — private repo `thschmitz/Winograd-FPGA`, `artigos/OJCAS/overleaf/main.tex` on branch `origin/ojcas` (the submitted version). The OJCAS and ISCAS 2027 papers are under review since November 2026: when a decision arrives, update this card, "Next steps", the README and the résumés.
- **Quant** — `docs/NEXT_STEPS.md` in `finance_analysis`. Any return from before 2026-12-23 has lookahead and must not be quoted.
- **Diplomacy** — `diplomacy`; the card's site links go to `/conheca`.
- **PAM** — `pam-ufrgs` (the fork, live on its own GitHub Pages); figure and title go to its landing page, `/pam-ufrgs/#/sobre` (the bare URL skips it once a course was chosen), and the closed pull request is in the sublinks. The schedule generator, blocked times and preferred professors come from the original project by vkveiga: credit them, never list them as Rafael's.
- **Local LLM** — `low_cost_llm`, private; if it goes public, bring the card's links back.
- **File Organizer** — README of the latest release in `File-Organizer`; figure and title go to its website, `/File-Organizer/`, and the repo is in the sublinks.
- **LUNAX** and **Breakout** — GitHub `jacquesbelmont/lunax-fire-calendar` and `RafaelSdeS/alg_prog_jogo`. Their `.desc` ends with a shout-out to the teammates; the roles come from `submission/` (Tiara Martell: submission and slides) and from `TODO.md` plus the commits (Felipe Portinho: brick collisions and the first power-ups, later rewritten by Rafael). Keep "How I contributed" consistent with them.
- `econ_sim` (private) is not on the site.

## Updating content

1. Edit all four `index*.html`, then the four résumés if they list the fact, then their PDFs.
2. Check that the four pages still have the same tags, classes, links and numbers, that both scripts are identical, that new links answer 200, and that each PDF has 1 page.
3. Look at the result in a browser, desktop and phone width. The snap Chromium can't write screenshots to `/tmp` or hidden folders; use `~/snap/chromium/common/`.
