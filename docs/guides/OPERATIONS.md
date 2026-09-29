# Operations reference

## Deployment model — important

- The repo is deployed via **Lovable** to **Cloudflare Workers**. Git sync and production publishing are distinct: pushing code does not replace the published site until Publish completes.
- [`vite.config.ts`](../../vite.config.ts) intentionally re-exports `defineConfig()` from `@lovable.dev/vite-tanstack-config`. That preset already wires up `tanstackStart`, `viteReact`, `tailwindcss`, `tsConfigPaths`, `cloudflare`, `componentTagger` (dev), `VITE_*` env injection, `@` path alias, React/TanStack dedupe, error logger plugins, and sandbox detection.
- **Do not** add any of those plugins manually — duplicates will break the build. If extra Vite config is needed, pass it via `defineConfig({ vite: { ... } })`.
- [`wrangler.jsonc`](../../wrangler.jsonc) points `main` at `@tanstack/react-start/server-entry` with `nodejs_compat`. The Lovable preset handles bundling.
- Routing is file-based via `@tanstack/router-plugin`; adding a route means adding a file under `src/routes/` and letting `src/routeTree.gen.ts` regenerate.

## Local setup and checks

From the root: `bun install` (or `npm install`), `bun run dev`, `bun run lint`, `bun run format`. TypeScript is strict. Run lint and format before committing. Preview checks should include the instant checker and its privacy model; do not make a TIN-bearing network request in that flow. For an independent build use `bun run build` and `bun run preview` when appropriate; the Lovable harness also checks builds automatically.

## CI, preview, production, release and rollback

- Trunk is `main`. On assigned Claude Code web branches (e.g. `claude/add-documentation-*`), develop and push only to the assigned branch; do not push to `main` from automation. Do not open PRs unless asked.
- This project uses Lovable's Cloudflare Worker build/publish path, not a second hand-maintained Vite plugin stack. Confirm the current preview build and relevant checks before publishing. The production site is https://check-tin.asif.dev; verify its pages after publish.
- For rollback, use Lovable's deployment history or restore the previous known-good revision through the normal publishing flow. There is no repo-defined CI workflow or rollback script in this checkout.
- Shipping surface: app routes and assets are built by the Lovable preset; `public/data/audit.json`, `public/llms*.txt`, `public/index.md`, and `public/.well-known/` are public files. Keep agent routers out of `public/`. `src/routeTree.gen.ts` is generated output; do not hand-edit.

## Configuration, secrets, external services

- Umami counter names: `UMAMI_HOST`, `UMAMI_WEBSITE_ID`, `UMAMI_USERNAME`, `UMAMI_PASSWORD` (see [analytics](ANALYTICS.md)). For standalone local Worker development use ignored `.dev.vars`; in production use Worker secrets. If absent, counters are hidden; the checker still works. Keep secret values out of documentation.
- Lovable Cloud authentication and the opt-in watched-TIN store support alerts; these do not change the instant checker's client-only privacy promise. Current alert server functions are in [`src/lib/alerts.functions.ts`](../../src/lib/alerts.functions.ts). Email delivery is not documented as live here.
- Public sources are NBR's published lists. The live site is unofficial; users must verify audit status with NBR.
