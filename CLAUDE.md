# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a static personal portfolio site hosted on GitHub Pages. It consists of a single `index.html` with all CSS inlined in a `<style>` block — no build step, no framework, no dependencies beyond a Google Fonts CDN link.

## Deployment

Pushing to `main` deploys automatically via GitHub Pages. There is no build or test command.

## Structure

- `index.html` — the entire site: HTML, CSS (in `<style>`), no JavaScript
- `_config.yml` — Jekyll config (title/description only); Jekyll processing is effectively bypassed since the site is pure HTML
- `Ori_Picture.jpg` — profile photo referenced in `index.html`

## Design system

Built for a recruiter or manager who gives the site a few seconds. Shared by `index.html`, `resume.html`, and `thesis.html`: white page, dark ink `#14202b`, Public Sans, blue links, one dark primary button. Each page defines its tokens in `:root` inside its own `<style>` block.

- `<mark>` is a yellow highlighter: once on the homepage (the bottom line), a few strong facts on the résumé.
- The homepage reveals more as you scroll: bottom line (one screen), three proof numbers, two pieces of work, then experience and details. Résumé sections are `.row`s with the heading on the left. No JavaScript, no animation on either.
- Keep the homepage under about 200 words, with no paragraphs and no job descriptions; details belong in the résumé.
- The résumé is `noindex`, and is the only page that mentions looking for roles or relocating. Its print stylesheet fits one letter page; recheck after editing.
- Thesis diagrams keep their color coding: blue = FORWARD-PF and the robots, teal = MARL, amber = baseline. Its photos open in the "morphing" viewer (`data-gallery` groups).
- Homepage images are small crops in `images/web/home/`.
- `designs/` holds earlier design previews; `images/web/mosaic/` is used only by them.

Photos: publish web copies only, with EXIF/GPS stripped (sips keeps GPS; re-encode with ImageIO or similar).
