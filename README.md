# Gittle

🇬🇧 English | [🇯🇵 日本語](README.ja.md)

**Gittle** is a playful GitHub explorer: search repositories and developers, meet random developers, and keep your favorites. It is a single static HTML file built with [MateCha (Matecha Expressive Web)](https://matecha-expressive.github.io/matecha-purejs/), a Material 3 Expressive UI library.

## Features

- **Explore**: search repositories and users/orgs with quick filter chips, sorting and an advanced filter sheet (language, license, stars, forks, topics, owner, location and more).
- **Developers**: browse presets such as popular developers, Japan, organizations and Rustaceans.
- **Random discovery**: "random developer" and "random repository" buttons, a developer carousel, and XP / levels for fun.
- **Details**: user profiles with repositories; repository pages with clone / download (HTTPS, SSH, GitHub CLI, ZIP), links, topics, languages, contributors, file browser, issues / PRs and the latest release.
- **Favorites**: save developers and repositories locally.
- **My (account)**: sign in with a Personal Access Token (identity check only). See your profile, starred repositories, recommended repositories, organizations, followed developers and repositories you have not updated lately. A "New repository" button opens <https://github.com/new>.
- **Embed code**: copy an `<iframe>` snippet that shows a profile or repository card. The card is static and read-only, built from the data already fetched, and uses **no CDN and no GitHub API**. Drag and drop a card (or a GitHub URL) onto the drop area to generate it.
- **Settings** (open the gear icon on the My screen, or the settings FAB): theme color engine (seed color, tonal / expressive / vibrant, **GH gray** monochrome scheme), light / dark / auto, language, animations, GitHub API token and rate limit, data management, app info.
- **Setup wizard**: language, color, interests and optional sign-in on first launch.
- **Languages**: Japanese and English.
- **Privacy policy**: a simple static page shown under a "System WebView" top bar.

## Getting started

1. Open `gittle.html` in a modern browser (no build step, no install).
2. Optional: sign in with a [Personal Access Token](https://github.com/settings/tokens) to raise the API rate limit and use the My screen. No write scope is needed.

Without a token the GitHub API allows about 60 requests per hour.

## Tech

- One HTML file with plain JavaScript.
- UI: MateCha 3.9.5, loaded from jsDelivr.
- Data: GitHub REST API (`api.github.com`) and avatar images from `avatars.githubusercontent.com`.
- Storage: `localStorage` only (keys start with `gittle_`).

## Privacy

Gittle sends nothing to the developer's servers. Settings, favorites, history and the token you enter stay in your browser. Use **Settings → Data → Reset app** to delete everything.

## Credits

- Developer: [PolandBallHub-Operator (DeveloperTangle)](https://github.com/PolandBallHub-Operator)
- UI library: [Matecha-Expressive](https://github.com/Matecha-Expressive) / [Matecha Expressive Web](https://matecha-expressive.github.io/matecha-purejs/)

Gittle is not an official GitHub product and is not affiliated with GitHub, Inc.
