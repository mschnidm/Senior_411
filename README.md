# Senior 411

A public, large-type website for seniors that mirrors the
[Senior Safety Facebook page](https://www.facebook.com/profile.php?id=61597276285032):
daily scam warnings, senior health and money news, two daily podcasts
(Morning Security Brief with Alex and Jordan, and The AI Hotline),
a Cyber Attack Guide for Seniors, and a tap-to-call Who to Call directory.

Live site (once GitHub Pages is enabled): https://mschnidm.github.io/Senior_411/

## How it works

- `index.html` — the whole page (styles and script inline; banner and logo
  embedded as compressed images). It renders the latest posts by fetching
  `data/posts.json` in the browser, with filters for
  Scam warnings / Health & money / Podcasts and an A / A+ / A++ text-size control.
- `data/posts.json` — the newest posts, newest first. Each post has:
  `object_id` (the Facebook post ID, used for de-duplication), `date`,
  `category`, `title`, `summary`, `facebook_url`, and optional
  `source_name` / `source_url`.

## Daily update flow

An automation runs every day in late morning, after that day's Senior Safety
Facebook posts go live:

1. Pull the Page's recent posts from Facebook.
2. Prepend any posts whose `object_id` is not already in `data/posts.json`
   (keep the newest 14).
3. Commit and push the updated `data/posts.json` to `main`.
4. GitHub Pages rebuilds automatically, so the public page shows the new
   posts at the same URL.

Only `data/posts.json` changes day to day; `index.html` changes only when
the page design or the guide/podcast sections change.

## One-time setup: enable GitHub Pages

In this repository: **Settings → Pages → Build and deployment →
Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
The site then serves at https://mschnidm.github.io/Senior_411/ and
rebuilds on every push to `main`.

Questions or a scam to warn about: Schniddy@muse.ai
