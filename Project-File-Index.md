```
AGENTS.md                            # Cross‑client Agent specifications
.agents/
└── skills/                          # Cross‑client Agent Skills (SKILL.md)
src/
├── middleware.ts                    # Request entry point
├── db/
│   ├── index.ts                     # Drizzle DB factory
│   └── schema.ts                    # Definitions for 9 database tables
├── lib/
│   ├── plugin.ts                    # Core plugin system (Hook event bus)
│   ├── theme.ts                     # Theme system
│   ├── context.ts                   # Request context (reuses middleware bootstrap)
│   ├── client‑ip.ts                 # Unified client‑IP extraction
│   ├── content‑visibility.ts        # Public content visibility rules
│   ├── permalink‑pattern.ts         # Unified syntax for permalink rendering & matching
│   ├── pagination.ts                # Keyset‑based pagination & total count for archives / comments
│   ├── auth.ts                      # Password hashing + Session + CSRF
│   ├── admin‑auth.ts                # Admin backend auth middleware + secure redirects
│   ├── options.ts                   # CRUD for site configurations
│   ├── options‑snapshot‑generation.ts # Options snapshot generation & invalidation
│   ├── cache.ts                     # Options cache (Cache API + cacheVersion version stamp)
│   ├── fulltext.ts                  # FTS5 full‑text search (runtime index DDL + MATCH expressions)
│   ├── schema‑sql.ts                # Reflect‑based table‑creation SQL generator
│   ├── sidebar.ts                   # Sidebar / navigation data loading
│   ├── comment‑page.ts              # Comment pagination + root‑count cache
│   ├── request‑bootstrap.ts         # Request bootstrap + edge cache writes (finalizeRequestResponse)
│   ├── theme‑props.ts               # Theme props type definitions
│   ├── security‑headers.ts          # Security HTTP headers (CSP, HSTS, X‑Frame etc.) + csp:directives filter
│   ├── markdown.ts                  # Markdown rendering + HTML sanitization
│   ├── http.ts                      # Standardized HTTP responses (textError / jsonError / jsonOk)
│   ├── constants.ts                 # Cross‑module constants (password rules, rate‑limits, cache TTL)
│   └── url.ts                       # URL normalization and validation
├── integrations/
│   ├── plugin‑loader.ts             # Build‑time plugin discovery
│   └── theme‑loader.ts              # Build‑time theme discovery
├── pages/
│   ├── [slug].astro                 # Post / page route
│   ├── admin/                       # Admin backend pages
│   │   └── plugin/
│   │       └── [slug].astro         # Container for plugin‑specific admin pages (admin:page hook injection point)
│   └── api/
│       ├── comment.ts               # Front‑end comment API
│       └── admin/                   # Admin API endpoints
├── plugins/                         # Built‑in plugins (workspace packages)
│   ├── README.md                    # Full plugin development specification
│   ├── typecho‑plugin‑antispam/     # Anti‑spam comment (basic reference plugin)
│   ├── typecho‑plugin‑webdav/       # WebDAV protocol + file manager (advanced reference plugin)
│   ├── typecho‑plugin‑turnstile/    # Cloudflare Turnstile human‑verification
│   ├── typecho‑plugin‑scribe/       # AI writing assistant
│   └── typecho‑plugin‑wechat‑publisher/ # WeChat Official Account publisher
└── themes/                          # Built‑in themes (workspace packages)
    └── README.md                    # Full theme development specification
tests/
├── setup.ts                         # Global test setup
├── helpers.ts                       # Test helper utilities (createTestDb, seedAdmin, makeAuthCookie)
├── __mocks__/cloudflare‑workers.ts  # cloudflare:workers stub + caches mock
├── unit/                            # Unit tests
└── integration/                     # Integration tests
scripts/
├── migrate.ts                       # PHP Typecho data migration tool
└── reset‑password.ts                # Password reset utility
```