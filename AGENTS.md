# Project Dashboard - AGENTS.md

## What
Personal project dashboard with MEOW chat assistant. Shows all project statuses, YouTube channels, emails, URLs.

## Tech Stack
- Single-page HTML/JS (no framework)
- Orbitron + Rajdhani fonts
- Sunset sky theme with clouds
- GitHub Pages hosting

## Key Files
- index.html - Everything (sections, MEOW assistant, YouTube status checker, URL tracker)

## Sections (in order)
1. Header (name, title, location)
2. Stats Row (repos, channels, websites, emails)
3. YouTube Status (3 channels: AI Content Network, Cat Podcast, AI News Bot)
4. Quick Links
5. Websites & Portfolio
6. Infrastructure
7. Future Tools to Adopt
8. Email Accounts (with copy buttons)
9. GitHub Repositories
10. Project URLs

Removed 2026-12 (do not re-add without asking): Airdrop & Testnet Activities, Book Upload & Prompts, LinkedIn Content, Cat Countdown (header box). The 19 airdrop URLs were added to `retiredUrls` so saved localStorage copies get purged on load.

## How to Deploy
```
git push origin main
# Auto-deploys to GitHub Pages
```

## How to Add a Section
1. Add HTML div with class="section" data-section="name"
2. Add to scrollToSection() map in JS
3. Add to websiteControl.scrollTo map in JS
4. Add to priorityMap in sortSectionsByPriority() — otherwise it gets default priority 5 and the YT status checker reorders it below other sections on load
5. Add to hide/show commands in MEOW

## MEOW Commands
- tasks: add/list/complete/remove task
- notes: add/list/delete note
- reminders: remind me... in X min
- timer: start/stop timer
- calculator: calculate 2+2
- converter: convert 5 km to miles
- URLs: list/add/remove/open url
- weather/joke/quote/news
- scroll to [section]
- hide/show [section]
- themes: apply [theme]

## Dashboard Rules
- New repo: Add to Quick Links, GitHub Repos, PROJECT URLS
- New email: Add to Email Accounts section
- New YouTube channel: Add to YT_REPOS in checkYouTubeStatus()
- Project status change: Update badge
- Always commit + push after edits

## LinkedIn Content Section
(REMOVED 2026-12 — section no longer exists in index.html; do not re-add without asking)

## .gitignore
None needed (single HTML file, no secrets)
