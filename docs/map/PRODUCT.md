# Product map

| Task                             | Where                                                                                                  | Notes                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| Instant TIN lookup and result UI | [src/routes README](../../src/routes/README.md) → [index](../../src/routes/index.tsx)                  | Browser-only flow; read [dataset guide](../guides/DATA.md) first.          |
| Audit data and source flags      | [dataset guide](../guides/DATA.md) → [audit.json](../../public/data/audit.json)                        | Public static data; avoid reading the whole large file for a small change. |
| Opt-in alerts and authentication | [src/routes README](../../src/routes/README.md), [alerts functions](../../src/lib/alerts.functions.ts) | Separate privacy model; auth-gated dashboard.                              |
| Analytics and public counters    | [analytics guide](../guides/ANALYTICS.md) → [src README](../../src/README.md)                          | Never include a TIN in an event.                                           |
| Styles and UI controls           | [src README](../../src/README.md) → [styles](../../src/styles.css)                                     | Tokens in global CSS; shadcn primitives in components/ui.                  |
| Routing and SEO                  | [src/routes README](../../src/routes/README.md) → [root route](../../src/routes/__root.tsx)            | Leaf routes own content metadata.                                          |
| Public discovery files           | [documentation map](DOCS.md)                                                                           | Public content ships as-is.                                                |
