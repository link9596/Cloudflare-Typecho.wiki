## Migrating from PHP Typecho

It shares the same database schema as the original PHP‑Typecho, so you can migrate your existing blog data directly.

> Note: Regenerate passwords after migration.⚠️

```bash
# Cloudflare (production)
pnpm run db:migrate:cloudflare \
  --source /path/to/typecho.db \
  --uploads /path/to/usr/uploads

# Local (development)
pnpm run db:migrate:local \
  --source /path/to/typecho.db \
  --uploads /path/to/usr/uploads

# Preview (no writes)
pnpm run db:migrate:dry-run \
  --source /path/to/typecho.db \
  --uploads /path/to/usr/uploads
```

⚠️ Password hashing is incompatible (PHP phpass → PBKDF2-SHA256), so reset passwords after migration:

```bash
pnpm run reset-password              # local
pnpm run reset-password:cloudflare   # Cloudflare
```

| Option | Description | Default |
|--------|-------------|---------|
| `--source`, `-s` | Source SQLite database path | (required) |
| `--uploads`, `-u` | Source `usr/uploads/` directory; omit to migrate database data only | (optional) |
| `--prefix` | Source table prefix | `typecho_` |
| `--dry-run`, `-n` | Preview mode | `false` |
| `--site-url` | New site URL (for rewriting attachment URLs) | — |
| `--d1-name` | D1 database name | `typecho-cf-db` |
| `--r2-bucket` | R2 bucket name | `typecho-cf-uploads` |

> **Q: Why is there an extra `typecho_contents_rendered` table in D1 after installation?**
>
> A: This project‑specific derived cache table stores pre‑rendered content. It does not alter native PHP‑Typecho tables.
