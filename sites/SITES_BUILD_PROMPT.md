# Prompt for ChatGPT Sites

Use @Sites to create a new website named **Takasan Stock Hunter Sites v1**.

Use the GitHub repository `takasan-stock/takasan-stock-app` as the source reference. Reproduce the current frontend under `web/` as faithfully as possible.

Use the branch `sites-v1-migration` for migration notes and constraints. Use the current `main` branch implementation under `web/` as the UI behavior reference.

Do not modify the existing Render API or any existing production service.

Use this API as the backend:

```
https://takasan-stock-hunter-api-ue7i.onrender.com
```

Required pages:

- TODAY
- EARLY HUNTER
- WATCHLIST
- RANKING
- CHART

Preserve the current light visual design and current workflows.

CHART requirements:

- Default = 日足
- Timeframes = 日足 / 週足 only
- 日足 MA = 5 / 21 / 200
- 週足 MA = 5 / 40
- Candlesticks
- Volume
- Price axis
- Time axis
- Crosshair
- Zoom and scroll
- Daily/weekly decision summary
- ENTRY CHECK
- WATCHLIST previous / next navigation

ENTRY CHECK must distinguish:

- green = condition passed
- red = data exists but condition failed
- gray = source data unavailable / N/A

Never convert missing values to zero.

TODAY requirements:

- Preserve TODAY ACTION QUEUE
- CHART button must open the exact selected ticker
- WATCHLIST registration state must remain synchronized with the API

WATCHLIST requirements:

- gold filled star = registered
- outline star = not registered
- preserve memo saving
- preserve delete confirmation

Do not change:

- Google Sheets
- J-Quants
- Render API
- API Secrets
- existing database/storage
- EARLY screening logic
- Entry Hunter core logic
- WATCHLIST persistence

Create a private preview only.
Do not publish or deploy until I explicitly approve it.

After the preview builds, report:
1. which pages were reproduced
2. which API endpoints are connected
3. any feature that could not be reproduced exactly
4. whether WATCHLIST writes work
5. whether daily/weekly CHART switching works
6. whether ENTRY CHECK distinguishes pass/fail/N/A correctly


## Browser / preview safety instruction

Do not inspect, infer, copy, or navigate using the user's current browser URL.

Do not use browser history, address-bar inspection, or an inferred local/current URL to locate the Site.

Work only from:
- the ChatGPT Sites project context created in this task,
- the connected GitHub repository,
- and the explicit Render API base written above.

If opening the private preview requires a browser action that is blocked by a safety confirmation:
1. do not retry by guessing the URL,
2. do not navigate to an inferred URL,
3. leave the Site saved as a private draft,
4. report the exact blocked action and the exact UI step the user should click manually.

A browser safety block must not prevent completing code generation, API wiring, or saving the private Site draft.


## Version 3 retry / cold-start hardening

For the next Sites revision, read and apply:

```
sites/SITES_V3_RETRY_SPEC.md
```

This Version 3 change is Sites-only. Do not modify Render API or upstream data systems.


## Version 4 embedded preview fallback

If the embedded ChatGPT Sites editor/preview reports API connection failure while Render receives no upstream request, read and apply:

```
sites/SITES_V4_PREVIEW_FALLBACK_SPEC.md
```

This keeps Version 3 retry behavior and adds a GET-only direct Render fallback. Do not change Render API.


## 429 diagnostics

If Sites returns HTTP 429 before reaching Render, read and apply:

```
sites/SITES_429_DIAGNOSTICS_SPEC.md
```

Do not change retry policy for 429 until diagnostics identify the source.


## Version 6 Cloudflare 429 circuit breaker

If Version 5 diagnostics show Cloudflare 429 before Render application logs, read and apply:

```
sites/SITES_V6_429_COOLDOWN_SPEC.md
```

Do not add aggressive retries for 429. Use single-flight requests and a 60-second circuit breaker.


## Version 7 persistent last-known-good cache

If Cloudflare/Render edge 429 persists even with Version 6 circuit breaker, read and apply:

```
sites/SITES_V7_PERSISTENT_CACHE_SPEC.md
```

Keep Version 6 network behavior unchanged. Version 7 is a display-resilience layer only.


## Version 8 GitHub bootstrap fallback

If first-run local cache is empty and Cloudflare/Render 429 prevents live data, read and apply:

```
sites/SITES_V8_GITHUB_BOOTSTRAP_SPEC.md
```

The GitHub bootstrap is public market data only. Never publish WATCHLIST or memo data.


## Version 9 GitHub chart bootstrap

If Live chart API is unavailable and no local chart cache exists, read and apply:

```
sites/SITES_V9_CHART_BOOTSTRAP_SPEC.md
```

GitHub chart snapshots contain public J-Quants OHLCV only. Never include WATCHLIST or personal data.


## Version 10 snapshot-primary read/write split

After Version 9 proves GitHub Snapshot can serve TODAY/EARLY/RANKING/CHART during Render 429, read and apply:

```
sites/SITES_V10_READ_WRITE_SPLIT_SPEC.md
```

Version 10 makes Snapshot the normal public-market read path and reserves Render primarily for WATCHLIST/private writes.


## Version 10.1 stop automatic Render public reads

If Version 10 still generates Render requests for summary/early/chart during normal Snapshot use, read and apply:

```
sites/SITES_V10_1_STOP_AUTO_RENDER_READS_SPEC.md
```

Normal TODAY/EARLY/RANKING/CHART navigation must produce zero Render public-read requests.


## Version 10.2 WATCHLIST sync fix

If WATCHLIST同期 produces no Render health/watch request and leaves the UI at 前回同期, read and apply:

```
sites/SITES_V10_2_WATCHLIST_SYNC_FIX_SPEC.md
```

The explicit WATCHLIST sync must never silently no-op. Keep Version 10.1 public Render reads at zero.


## Version 13 no health preflight

If explicit WATCHLIST sync reaches an edge 429 on the health preflight before watch-board is attempted, read and apply:

```
sites/SITES_V13_NO_HEALTH_PREFLIGHT_SPEC.md
```

Normal user operations should call the target endpoint directly and use /api/health for diagnostics only.


## Version 14 Site Database WATCHLIST

After Version 13 confirms Render edge 429 still blocks the single WATCHLIST request, move private WATCHLIST state to the Site's built-in database:

```
sites/SITES_V14_SITES_DB_WATCHLIST_SPEC.md
```

Keep Snapshot as public-market source. Keep the Site private. Do not delete legacy Render/Sheets WATCHLIST data during migration.


## Version 14.1 full WATCHLIST context

If Version 14 DB migration succeeds but non-TOP20 WATCHLIST rows show データなし, read and apply:

```
sites/SITES_V14_1_WATCH_CONTEXT_SPEC.md
```

Use the full public watch-context Snapshot for promotion-board enrichment. Keep WATCHLIST membership and memo in Site DB only.


## Version 16 WATCHLIST promotion history

After Version 15 stabilizes Sites DB WATCHLIST + full watch-context, add persistent status-change history:

```
sites/SITES_V16_WATCHLIST_PROMOTION_HISTORY_SPEC.md
```

Keep Version 15 promotion thresholds unchanged and keep normal Render request count at zero.


## Version 17 TODAY priority engine

After Version 16 adds WATCHLIST status history, improve TODAY ACTION QUEUE with explainable priority tiers and scoring:

```
sites/SITES_V17_TODAY_PRIORITY_SPEC.md
```

Do not change promotion or ENTRY CHECK thresholds. Keep normal Render request count at zero.


## Version 18 morning operations mode

After Version 17 stabilizes TODAY priority ordering, turn TODAY into a morning operating workflow:

```
sites/SITES_V18_MORNING_OPS_SPEC.md
```

Keep Version 17 tier/score logic unchanged. Add Site DB-backed morning review state and action bands only.


## Version 19 promotion + morning notification center

After Version 18 creates stable action bands and morning review state, add persistent in-Site notifications:

```
sites/SITES_V19_NOTIFICATION_CENTER_SPEC.md
```

Notify only meaningful promotions and one morning summary per market_date. Keep Render request count at zero.


## Version 20 external notifications

After Version 19 stabilizes internal notification events, deliver them externally with linked ChatGPT Site Automations:

```
sites/SITES_V20_EXTERNAL_NOTIFICATIONS_SPEC.md
```

Use ChatGPT task Push/Email notifications, Site DB, and GitHub Snapshot. Do not add third-party email secrets or Render dependencies.


## Version 20.1 external automation registry fix

Version 20 production testing showed that Site-created scheduled tasks can have blank internal titles and that MORNING/PROMOTION need separate explicit automation identities.

Apply:

```
sites/SITES_V20_1_AUTOMATION_REGISTRY_FIX_SPEC.md
```

Register the owner-approved Site-created task IDs explicitly, revoke the old paused IDs, remove title-based identity resolution, and keep schedules at weekdays 05:30 / 19:00 JST.


## Version 21 notification health monitor

Use:

```
sites/SITES_V21_NOTIFICATION_HEALTH_SPEC.md
```

for owner-facing read-only notification health diagnostics.

## Version 21.1 receipt reconciliation / claim health fix

After Version 21 exposes expired CLAIMED rows for notifications that were actually delivered, apply:

```
sites/SITES_V21_1_RECEIPT_RECONCILE_SPEC.md
```

Separate claim lease expiry from receipt verification. Reconcile previous completed same-role task results before new sweep claims, allow safely fenced late ACK after lease expiry, and treat weekend receipt wait as warning rather than failure.


## Version 21.2 cloud-probe regression fix

If Version 21.1 causes real scheduled MORNING/PROMOTION tasks to fail cloud_probe with `リンク済みcloud taskが必要です`, apply:

```
sites/SITES_V21_2_CLOUD_PROBE_REGRESSION_FIX_SPEC.md
```

Restore the proven Version 20.1 role + explicit automation ID authorization boundary. Roll back only the broken linked-cloud-task caller classification, while preserving Version 21.1 receipt reconciliation, late ACK, fencing, and health semantics. Never auto-pause schedules on runtime failure.


## Version 21.3 unverifiable historical receipt closeout

If a verified role is permanently blocked because an old receipt can no longer be matched to Automation history, apply:

```
sites/SITES_V21_3_UNVERIFIABLE_RECEIPT_CLOSE_SPEC.md
```

Do not fabricate DELIVERED. Add a terminal non-delivered CLOSED_UNVERIFIABLE state after bounded real-cloud reconciliation attempts, preserve audit history, do not resend the historical payload, and allow future sweeps to continue.


## EARLY HUNTER open regression fix

If EARLY HUNTER fails to open while the rest of the Site is usable, apply:

```
sites/SITES_EARLY_HUNTER_OPEN_FIX_SPEC.md
```

Pass the existing health/status state into the EARLY page component and prevent a page-only ReferenceError. Do not change EARLY screening logic or normal Snapshot/Render policy.
