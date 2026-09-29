# Audit dataset and lookup

## Data: `public/data/audit.json`

```ts
type AuditDB = {
  zones: string[]; // index → zone name
  circles: string[]; // index → circle name
  data: Record<
    string, // TIN (12 digits, string key)
    [
      zoneIdx: number,
      circleIdx: number,
      submissionType: string,
      assessmentYear: string,
      source?: 0 | 1 | 2 | 3 | 4 | 5 | 6,
    ]
  >;
};
```

- `source`: `0` = list 1 (49-zone master, 72,196 entries), `1` = list 2 (8-zone supplementary, 15,489), `2` = both, `3` = V3 (5,014 additional entries); `4`–`6` encode overlaps with V3.
- **Total**: 92,699 records. The older guide said `87,685` before V3 was merged; do not reuse that as the current total. The press release headline figure of **72,341** comes from the original NBR announcement and predates the other published lists. The headline number `72,341` should only appear in references to the press release itself (e.g. its alt text). The user-facing dataset size is `92,699`, sourced from `totalRecords` in [`src/routes/index.tsx`](../../src/routes/index.tsx).

If the dataset changes, update both:

1. `totalRecords` constant in [`src/routes/index.tsx`](../../src/routes/index.tsx).
2. The two SEO descriptions: [`src/routes/__root.tsx`](../../src/routes/__root.tsx) (root meta) and [`src/routes/index.tsx`](../../src/routes/index.tsx) (route head meta). Also check translated counts and public discovery text for drift.

## TIN handling rules

- TINs are **12 digits**, string-keyed in the JSON.
- Input field strips non-digits and clamps to 12 chars (`src/routes/index.tsx`, the `onChange` handler).
- Submit is disabled until length === 12.
- TINs are **masked** for display (`maskTin()`): first 2 + bullets + last 2. Keep this when rendering TINs anywhere user-visible.
- **Never log, send, or persist a TIN in the instant checker.** Even analytics events only record `tin_length`, never the digits themselves (`src/lib/analytics.ts`). The separate opt-in alerts feature stores TINs with explicit consent; do not conflate its privacy model with the instant checker.
- These rules make the privacy claims on `/how-it-works` honest.

## Known caveats

- `audit.json` is roughly 4 MB. The site warm-loads it after first paint (`loadDB()` in `index.tsx`). Don't move this to a per-lookup fetch.
- `routeTree.gen.ts` regenerates on dev/build. If you add or rename a route file, let the dev server regenerate it; never edit it by hand.

## Styling reference

- Tailwind v4 with `tw-animate-css`. Theme tokens (e.g. `--gradient-hero`, `--shadow-elegant`, `--success`, `--warning`, `--accent`) are defined in [`src/styles.css`](../../src/styles.css) and used through `bg-[image:var(--gradient-hero)]` etc. Add new tokens there rather than hardcoding colors.
- shadcn/ui config: [`components.json`](../../components.json) — style `new-york`, base `slate`, alias `@/components/ui`.
- Use `cn()` from [`src/lib/utils.ts`](../../src/lib/utils.ts) to compose class strings.
