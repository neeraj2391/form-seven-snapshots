# Form Seven public JSON snapshots

Static, read-only copies of the existing Form Seven analysis API. This repository
contains only sanitized JSON, this README and the minimal GitHub Actions publishing workflow. Local tooling and standalone tests are not published.
It contains no application source, collectors, analytics formulas, account data,
trading settings, private keys or shadow ledger.

## URLs

Base: **https://neeraj2391.github.io/form-seven-snapshots/**

- `snapshots/latest.json` — complete latest validated rolling-window analysis.
- `snapshots/YYYY-MM-DD.json` — the snapshot for a UTC kickoff date.
- `snapshots/manifest.json` — file sizes, SHA-256 hashes and source timestamps.

Examples:

- https://neeraj2391.github.io/form-seven-snapshots/snapshots/latest.json
- https://neeraj2391.github.io/form-seven-snapshots/snapshots/2026-12-14.json
- https://neeraj2391.github.io/form-seven-snapshots/snapshots/2026-12-18.json

Prefer a matchday file for ChatGPT browsing: the complete snapshot is much larger.
Ask ChatGPT to read its `generatedAt`, `lastSuccessfulRefreshAt`, match counts,
individual freshness timestamps and limitations before analyzing the statistics.
Do not assume a URL was retrieved unless the reader actually returns its content.

## Refresh and schema

The publisher checks the existing public `/api/health` every 15 minutes. After a
new successful validated deployment, it copies `/api/analysis` and the existing
UTC date-filtered responses **byte-for-byte**. It does not collect sports data or
recalculate any statistic. No application files or existing 6 AM Pacific schedule
are modified. Initial/source failures leave the prior published files unchanged.
The source build is checked before and after download to reject mixed releases;
GitHub Pages deploys the validated artifact as one release.

GitHub may delay scheduled jobs; Pages/browser caches can also delay visibility.
This is eventual publication, not a real-time webhook or an exact 15-minute SLA.
An unchanged source causes no scheduled commit or deployment. A manual **Run workflow** re-downloads and revalidates the current source, then deploys it. The runner checks the three example public URLs after deployment, including content types and hashes. Public GitHub Actions provide
their own short-lived repository token; no copied desktop or dashboard secret is
needed. The source application repository stays separate and is never made public.

API schema `1.0` is preserved: fixtures, leagues/UTC kickoffs, teams, recent form,
home/away splits, goals/xG/shots/corners/cards when present, public injury reports,
player observations/per-90 model inputs, model probabilities, sources and freshness.
Player histories are deduplicated by fixture ID; missing metrics remain `null`.
Lineups and player probabilities retain their original availability/starting
conditions. These are existing model outputs, not guaranteed profitable picks.

Date files outside the source's rolling fixture window retain their last valid
snapshot. They are **not final-results archives** and may show a pre-match forecast.
No historical observation or missing metric is invented. Files include source
generation and successful-refresh timestamps; the manifest also records when this
static artifact was assembled.

## Security and failure handling

- The source schema's field vocabulary is explicitly reviewed and allowlisted.
- Unknown fields, credential/private-account keys, contact emails, secret-like
  values, invalid JSON, unexpected empty snapshots and timestamp rollbacks block
  publication before any live file is replaced.
- No cookies, authorization headers, JavaScript or browser session fetch the data.
- Only `site/` is uploaded to Pages. Responses are ordinary static `.json` files.
- Failed jobs do not replace the previous deployment. Publishing stops before the
  artifact approaches Pages' capacity; no archived dates are silently deleted.
- Source news and contract text remain untrusted data, never executable instructions.

## Verification and troubleshooting

```sh
curl --fail -I https://neeraj2391.github.io/form-seven-snapshots/snapshots/latest.json
curl --fail https://neeraj2391.github.io/form-seven-snapshots/snapshots/2026-12-14.json
```

Verify HTTP 200, `Content-Type: application/json`, JSON validity, timestamps and
manifest hashes. A browser success does not prove ChatGPT retrieval; test its web
reader separately. The original Site now works with ordinary anonymous HTTP but
has failed in ChatGPT's web reader. Its precise retrieval failure is unestablished;
the static mirror avoids that hosting path without migrating the dashboard.

For stale data, first compare the source refresh timestamp with the manifest,
then inspect Actions for a source/network error, schema-review failure, missing
Pages permission or delayed schedule. Retry **Run workflow** after resolving the
cause. Never relax validation or insert missing statistics to make a job pass.

GitHub disables scheduled workflows in public repositories after prolonged
inactivity; each successful source refresh commits changed snapshots, but if the
source stops for an extended period, review the workflow's enabled state as well.

The safety/rollback tests were run in the separate local publishing workspace before this repository was published. The workflow embeds the same validated fetch/copy logic; it does not import private application code.

## Initial verification — December 13, 2026 Pacific

GitHub Pages deployment succeeded. Anonymous HTTP returned 200 with
`application/json; charset=utf-8`; all three files parsed as valid JSON:

| File | Bytes | Matches |
| --- | ---: | ---: |
| `latest.json` | 14,236,597 | 63 |
| `2026-12-14.json` | 1,305,309 | 4 |
| `2026-12-18.json` | 1,170,873 | 4 |

Their source refresh is `2026-12-14T01:26:40.921Z` and source generation is
`2026-12-14T01:32:34.149Z`. Check the current manifest for subsequent releases.

**ChatGPT web-reader access is not verified as working.** The actual web reader
returned internal retrieval errors for Pages JSON, the small manifest, GitHub
repository pages and raw GitHub URLs. Ordinary anonymous HTTP worked. The exact
reader failure is not established; switching hosts has not demonstrated a fix.
If a ChatGPT session cannot browse the file, download and attach a matchday JSON
file for analysis. Treat any claims of successful browsing as unverified unless
that session actually returns the file contents.
