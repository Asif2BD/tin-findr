# Analytics and counters

- Tracker: self-hosted Umami at `agent-analytics.asif.dev`, `data-website-id="dff585f9-cb8c-44a9-84a7-fc45e2eca443"`. The `<script>` is injected via `__root.tsx` `head.scripts`.
- `window.umami.track(name, params)` is wrapped by `trackEvent` / the `analytics` object in [`src/lib/analytics.ts`](../../src/lib/analytics.ts).
  Event names and params already in use:
  - `tin_lookup` (`tin_length`)
  - `tin_found` (`zone`, `year`)
  - `tin_not_found`
  - `source_document_viewed` / `source_document_downloaded`
  - `external_link_click` (`url`)
  - `error` (`where`, `message`)
- Public counter (`getUmamiCounts` in [`src/lib/umami.functions.ts`](../../src/lib/umami.functions.ts)) is a TanStack `createServerFn` that calls the Umami **Admin** API with username/password to mint a JWT (cached 6h, re-issued on 401). It returns `{ visitors, tinChecks, error }`. If env vars are unset or auth fails, it returns zeros and the UI hides the counter — never throws.
- Required env var names (Worker secrets in production): `UMAMI_HOST`, `UMAMI_WEBSITE_ID`, `UMAMI_USERNAME`, `UMAMI_PASSWORD`. Do not commit values.

## Known caveat

- Token cache in `umami.functions.ts` lives in a module variable — it's per-Worker-isolate, not global. Cold isolates re-login. That's fine; just don't expect strict 1-token-per-deployment.
