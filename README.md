# Open Feedback Page

A minimal, zero-dependency static HTML page for collecting open-ended human feedback on anything I've built.

## Features

- **Open-ended first:** One main textarea with no forced rubric or required categories.
- **Anonymous by default:** Name, reply email, project, and note-type chips are all optional.
- **Zero-backend email delivery:** Wired to [FormSubmit](https://formsubmit.co/) (`ajax` POST with standard HTML form + `mailto:` fallback).
- **Query-string support:** Link directly from any project using `?project=repo-name` to pre-fill context.
- **Accessible & responsive:** Light/dark mode via `prefers-color-scheme`, keyboard shortcut (`Ctrl/⌘ + Enter`), and honeypot spam trap.

## First-Time Setup (FormSubmit Activation)

1. Once published, submit one test message from the live page.
2. Check the inbox for `afflatedskills@gmail.com` and click FormSubmit's one-time **Activate Form** link.
3. Optional: FormSubmit emails you a random alias string — replace `afflatedskills@gmail.com` in `index.html` (`action` attribute + `CONFIG.ajaxEndpoint`) with that alias so your email isn't visible in page source.

## Publishing Note (Private Repo vs. GitHub Pages)

- **GitHub Free** only serves GitHub Pages from **public** repositories.
- **GitHub Pro / Team** allows GitHub Pages from a private repo, though the published site itself is still publicly viewable.
- To keep this repo **private** and still host it free, connect it to **Cloudflare Pages**, **Netlify**, or **Vercel** (all deploy static sites from private GitHub repos on their free tiers) — or switch this repo to public if you prefer GitHub Pages.
