# Source map

| Folder or file | What lives there | Read before changing |
| --- | --- | --- |
| [routes/](routes/README.md) | Checker, content routes, alerts, auth, SEO | [Product map](../docs/map/PRODUCT.md) and [dataset guide](../docs/guides/DATA.md) |
| [lib/analytics.ts](lib/analytics.ts) | Browser event wrapper | [Analytics guide](../docs/guides/ANALYTICS.md) |
| [lib/umami.functions.ts](lib/umami.functions.ts) | Server-side aggregate counter | [Analytics guide](../docs/guides/ANALYTICS.md) |
| [lib/alerts.functions.ts](lib/alerts.functions.ts) | Authenticated watched-TIN operations | [Routes map](routes/README.md) |
| [i18n/](i18n/index.tsx) | English/Bangla strings and numeral helpers | [Checker route](routes/index.tsx) |
| [styles.css](styles.css) | Tailwind v4 and semantic theme tokens | [components/ui/](components/ui/) |
| [components/ui/](components/ui/) | shadcn primitives; avoid hand-editing lightly | [styles.css](styles.css) |
| [router.tsx](router.tsx), [start.ts](start.ts) | Router and server-function middleware | [Operations map](../docs/map/OPERATIONS.md) |
| [routeTree.gen.ts](routeTree.gen.ts) | Generated routing output; never hand-edit | [Routes map](routes/README.md) |