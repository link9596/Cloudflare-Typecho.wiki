Welcome to the Cloudflare-Typecho wiki!

Cloudflare‑Typecho is a Typecho‑compatible blog system built on Astro + Cloudflare Workers + D1.
Run your blog entirely on Cloudflare serverless, **no traditional server / PHP / MySQL required**.

## Installation & Setup
- [Deployment‑Guide](Deployment‑Guide) — Deploy to Cloudflare Workers

## Project Overview

Cloudflare‑Typecho (former Typecho‑CF) is a modern rewrite of traditional PHP‑based Typecho, running on Cloudflare serverless stack.

- Keep original Typecho core database schema, support migrate articles, categories, tags, comments, attachments from PHP‑Typecho.
- Powered by Cloudflare Workers, D1(SQLite), R2 Object Storage. Personal usage within free tier is available.
- Written in TypeScript + Astro. **PHP‑original themes/plugins are NOT compatible, need re‑development**.

## Features

### Front‑end
- Article list, single post, category, tag, author archive pages
- FTS5 full‑text search, fallback to `LIKE` for short keywords
- Nested comment, Gravatar support
- RSS2.0 / Atom1.0 / RSS1.0 feed
- Article password protection
- Responsive default theme, mobile‑friendly

### Admin Panel (`/admin`)
- Create / edit / delete posts & pages
- Comment view & moderation
- Media management, drag‑drop upload to R2
- User management with 5 role permissions
- Theme switch management
- Plugin manage: enable/disable & config
- Site basic settings
- Web installer at `/install` for first‑time setup

### Compatibility with PHP Typecho

| Aspect | Status |
|--------|--------|
| Database schema | ✅ Seven core tables remain compatible; runtime setup adds login-rate-limit and password-reset helper tables |
| Default theme style | ✅ CSS & HTML structure matches Typecho default theme |
| URL structure | ✅ Routes match Typecho default permalink settings |
| Password hashing | ⚠️ Reset required after migration (different algorithm) |
| PHP themes / plugins | ❌ Must be repackaged in the new format (TypeScript / npm) |

## Navigation
- [Deployment‑Guide](Deployment‑Guide) — Deploy to Cloudflare Workers
- [Directory‑Structure](Directory‑Structure) — Repository structure
- [Migrate‑From‑PHP‑Typecho](Migrate‑From‑PHP‑Typecho) — Migrate from PHP‑Typecho
- [CLI‑Commands](CLI‑Commands) — CLI commands reference
- [Theme‑Plugin‑Dev](Theme‑Plugin‑Dev) — Theme & plugin development
- [Security‑Notes](Security‑Notes) — Security notes

## License
MIT License
