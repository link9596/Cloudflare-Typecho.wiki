# Welcome to the Cloudflare-Typecho wiki!

Cloudflare‑Typecho is a Typecho‑compatible blog system built on Astro + Cloudflare Workers + D1.
Run your blog entirely on Cloudflare serverless, **no traditional server / PHP / MySQL required**.

## Installation & Setup
- [Deployment‑Guide](Deployment‑Guide) — Deploy to Cloudflare Workers

## Project Overview

Cloudflare‑Typecho (former Typecho‑CF) is a modern rewrite of traditional PHP‑based Typecho, running on Cloudflare serverless stack.

- Keep original Typecho core database schema, support migrate articles, categories, tags, comments, attachments from PHP‑Typecho.![alt](url)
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

### Built‑in System Capabilities
- Hook‑based plugin system with 30+ hooks, lazy‑load support
- One‑click migration tool for PHP‑Typecho
- PBKDF2‑SHA256 password hashing
- CSRF protection, secure HTTP headers, upload file validation
- No built‑in SMTP. Mail notifications rely on third‑party plugin implementing `mail:send` hook.


- [Directory‑Structure](Directory‑Structure) — Repository structure
- [Local‑Development](Local‑Development) — Local development
- [Migrate‑From‑PHP‑Typecho](Migrate‑From‑PHP‑Typecho) — Migrate from PHP‑Typecho
- [CLI‑Commands](CLI‑Commands) — CLI commands reference
- [Theme‑Plugin‑Dev](Theme‑Plugin‑Dev) — Theme & plugin development
- [Compatibility‑Table](Compatibility‑Table) — PHP‑Typecho compatibility
- [Security‑Notes](Security‑Notes) — Security notes
- [FAQ](FAQ) — Frequently asked questions

## License
MIT License
