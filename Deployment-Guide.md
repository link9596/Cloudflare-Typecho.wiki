## Installation & Deployment

### Prerequisites

- Node.js **22.12+**
- [pnpm](https://pnpm.io) (`npm install -g pnpm`)
- A Cloudflare account (only required for Cloudflare deployment)

### Install via Cloudflare Dashboard

- A Cloudflare account and a GitHub account are required.

1. Click the `Deploy to Cloudflare` button on the README page.

2. Follow the cloudflare deploy instrution:

![deploy](https://r2-slow.lkin.cn/wiki%2FCloudflare-Typecho%2Fdeploy.jpg)

Expand the `Advansed settings`, add variable name `INSTALL_TOKEN`, and a custom token.

Finally click "deploy", wait for the deployment to complete, visit your domain name, and finish the initial setup following the installation wizard.

### Local development (zero to running)

```bash
git clone https://github.com/eslizn/typecho-cf.git
cd typecho-cf
pnpm install

# Create local Wrangler config (placeholder database_id is fine for local D1/R2 simulation)
cp wrangler.toml.example wrangler.toml

# Optional: protect the local install window (restart dev after writing)
# echo 'INSTALL_TOKEN=your-secret' >> .dev.vars

pnpm run dev
```

1. Open http://localhost:4321 — uninstalled sites redirect to `/install`
2. Complete the install form: site title / description, admin username, password (min 12 chars), email; if `INSTALL_TOKEN` is set, enter the install token too
3. After submit, tables and the admin user are created; sign in at `/admin`

`wrangler.toml` is gitignored — do not commit real `database_id` values or secrets.

### CLI Deploy to Cloudflare via CLI (zero to production)

**1. Log in to Cloudflare**

```bash
pnpm exec wrangler login
```

**2. Create resources**

```bash
pnpm exec wrangler d1 create typecho-cf-db
pnpm exec wrangler r2 bucket create typecho-cf-uploads
```

Note the D1 `database_id` from the create output.

**3. Configure `wrangler.toml`**

```bash
cp wrangler.toml.example wrangler.toml
```

Replace `database_id` with the real ID:

```toml
[[d1_databases]]
binding = "DB"
database_name = "typecho-cf-db"
database_id = "your-actual-database-id"
```

If you used a different R2 bucket name, update `[[r2_buckets]].bucket_name` to match.

**4. Set an install token (recommended)**

```bash
pnpm exec wrangler secret put INSTALL_TOKEN
```

Install still works without it, but anyone who reaches `/install` first can claim the initial administrator. With the secret set, the install form requires the same token.

**5. Build and deploy**

```bash
pnpm run deploy
```

**6. Finish installation**

Visit the Worker URL → `/install` → submit site + admin details (and `INSTALL_TOKEN`) → sign in at `/admin`.

---

## Command Reference

| Command | Description |
|---------|-------------|
| `pnpm run dev` | Start local dev server |
| `pnpm run build` | Production build |
| `pnpm run deploy` | Build + deploy to Cloudflare Workers |
| `pnpm run lint` | Type-aware static checks, including floating Promises |
| `pnpm run types:workers` | Generate Worker binding and runtime types from Wrangler config |
| `pnpm run typecheck` | Generate Workers / Astro types and run the TypeScript check |
| `pnpm run test` | Run all tests |
| `pnpm run test:watch` | Watch mode |
| `pnpm run test:coverage` | Generate coverage report |
| `pnpm run db:generate` | Generate Drizzle migrations |
| `pnpm run db:studio` | Launch Drizzle Studio |
| `pnpm run db:migrate:local` | Migrate PHP Typecho data to local |
| `pnpm run db:migrate:cloudflare` | Migrate PHP Typecho data to Cloudflare D1 |
| `pnpm run db:migrate:dry-run` | Preview migration (no writes) |
| `pnpm run reset-password` | Reset user password (local) |
| `pnpm run reset-password:cloudflare` | Reset user password (Cloudflare) |

After changing bindings in `wrangler.toml` or `wrangler.toml.example`, run `pnpm run types:workers`. Generated `worker-configuration.d.ts` is for local/CI use only and is not committed. On a clean checkout without `wrangler.toml`, type generation falls back to `wrangler.toml.example`.

The example config persists searchable Workers Logs and records traces at about 1% sampling; tune for production traffic and cost. Put secrets via `wrangler secret put` (or `.dev.vars` locally), never in tracked config files.