# Routes map

| Folder or file                                                              | What lives there                            | Read before changing                                        |
| --------------------------------------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------- |
| [index.tsx](index.tsx)                                                      | Browser-only TIN checker and result display | [Dataset guide](../../docs/guides/DATA.md)                  |
| [\_\_root.tsx](__root.tsx)                                                  | Root shell, shared head, analytics script   | [Analytics guide](../../docs/guides/ANALYTICS.md)           |
| [how-it-works.tsx](how-it-works.tsx), [faq.tsx](faq.tsx)                    | Privacy explainer and FAQ                   | [Dataset guide](../../docs/guides/DATA.md)                  |
| [alerts.tsx](alerts.tsx)                                                    | Public opt-in privacy explanation           | [alerts.dashboard.tsx](_authenticated/alerts.dashboard.tsx) |
| [auth.tsx](auth.tsx), [\_authenticated/](_authenticated/route.tsx)          | Sign-in and dashboard gate                  | [alerts functions](../lib/alerts.functions.ts)              |
| [\_authenticated/alerts.dashboard.tsx](_authenticated/alerts.dashboard.tsx) | Saved TIN controls                          | [alerts functions](../lib/alerts.functions.ts)              |
| [sitemap[.]xml.ts](sitemap%5B.%5Dxml.ts)                                    | Sitemap route                               | [public sitemap](../../public/sitemap.xml)                  |
