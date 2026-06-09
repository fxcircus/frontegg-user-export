# Frontegg User Export

A single-file, read-only script that exports **every user** in your Frontegg environment — with their tenant memberships and per-tenant roles — into one JSON document.

Useful for user audits, access reviews, offboarding checks, analytics pipelines, and migration testing.

- **Users only** — full, focused user export. (If you also want tenants, plans, features, entitlements and hierarchy, use the companion [frontegg-account-backup](https://github.com/fxcircus/frontegg-account-backup) project.)
- **Roles resolved** — each user's role assignments are looked up per tenant and labelled with human-readable role `key` + `name` (roles are *not* included in Frontegg's bulk users response)
- **Zero dependencies** beyond Python 3.10+ stdlib (no `pip install` step)
- **Single output file** — one self-contained JSON
- **Read-only** — never issues a write of any kind against your Frontegg environment

## Quick start

```bash
git clone https://github.com/fxcircus/frontegg-user-export.git
cd frontegg-user-export
cp .env.example .env
# edit .env and fill in your FRONTEGG_CLIENT_ID, FRONTEGG_CLIENT_SECRET, FRONTEGG_BASE_URL
python3 export.py
```

That's it. The script prints clear per-step progress and writes:

- `frontegg_user_export_<YYYYMMDDTHHMMSSZ>.json` — your export
- `export.log` — per-call audit trail

## What gets exported

A single JSON document:

| Key | What it contains |
|---|---|
| `schemaVersion` | `"1.0"` — version of this export format |
| `exportRun` | Run metadata: start/end timestamps, duration, baseUrl, vendorId, API-call count, error count, 429 count, rate-limit-header observations, last `frontegg-trace-id` |
| `counts` | Quick-glance counts: total users, users with at least one role, role-assignment records, role-catalog size |
| `users` | Every user in the environment (see below) |

Each entry in `users` is the full user object straight from Frontegg — `id`, `email`, `name`, `tenantIds[]`, `tenants[]` (memberships), `metadata`, `vendorMetadata`, timestamps, etc. — **plus one added field**:

```jsonc
"tenantRoles": [
  {
    "tenantId": "tenant-abc",
    "roles": [
      { "id": "role-123", "key": "Admin", "name": "Administrator" }
    ]
  }
]
```

`tenantRoles` gives you, per tenant the user belongs to, the roles they hold there — already resolved to names so you don't have to join against a separate role catalog. A user with no roles in a tenant gets an empty `roles` array for that tenant.

## Configuration

Three values, all in `.env` (or as environment variables — the script falls back to `os.environ` if a value is missing from the file):

```ini
FRONTEGG_CLIENT_ID=
FRONTEGG_CLIENT_SECRET=
FRONTEGG_BASE_URL=https://api.frontegg.com
```

### Where to find the credentials

In the **Frontegg Portal**: **Settings → API Keys → Vendor Key**. That page shows the `clientId` and `secret` to use.

### Regional base URLs

| Region | Base URL |
|---|---|
| EU (default) | `https://api.frontegg.com` |
| US | `https://api.us.frontegg.com` |
| Canada | `https://api.ca.frontegg.com` |
| Australia | `https://api.au.frontegg.com` |

If unsure, your environment's correct host is shown in the Frontegg Portal API docs page for that environment.

## What the terminal looks like

```
========================================================================
 Frontegg User Export
 started 2026-06-09T10:00:00Z  base=https://api.frontegg.com
========================================================================
      Output dir: /path/to/frontegg-user-export
      Log file  : export.log
      Read-only — GET requests only (plus one POST /auth/vendor/ for the token).

[1/5] Authenticate with vendor endpoint
      ✓ Authenticated. Token valid ~24h.

[2/5] Pull role catalog (to resolve role ids → names)
      ✓ Roles: 40  (used only to label each user's role assignments)

[3/5] Pull users (200/page, vendor-wide, no tenant header)
      users total reported: 5247 across 27 pages
      ✓ Users: 5247  (each includes tenantIds[], tenants[], metadata, vendorMetadata)

[4/5] Pull user-role assignments (batched per tenant)
      tenants with users to query: 2959
      tenants 100/2959  assignments=180  elapsed=37s  eta≈1063s
      ...
      ✓ Role assignment records: 5272

[5/5] Enrich users with roles + write single export JSON
      ✓ Wrote frontegg_user_export_20260609T100000Z.json (14.2 MB)

========================================================================
 Done
 duration=920s  api_calls=2965  errors=0  429s=0  rate_limit_headers_seen=0
========================================================================
```

## Expected runtime

The script is dominated by the **per-tenant role-assignment pull** — one batched call for each tenant that has users (up to 100 user IDs per call). Pulling the users themselves is fast (200/page).

Rough sizing observed in the field:

| Env scale | Calls | Runtime |
|---|---|---|
| Small (~1K users, ~1K tenants) | ~1,000 | ~4–7 min |
| Medium (~5K users, ~5K tenants) | ~3,000 | ~15–20 min |
| Large (~28K users, ~17K tenants) | ~12,000 | ~70–80 min |

Sustained pace is ~3 req/sec (bound by Frontegg's network latency). Throttle ceiling is set to ~12 req/sec to stay well inside Frontegg's documented 1000 req/min/IP default for Scale & Enterprise tiers. No 429s observed in long live runs.

## Frontegg API quirks the script handles

Several Frontegg API behaviours don't match the public docs cleanly. These are encoded in the script — if you write your own tooling, save yourself the time:

1. **`_offset` on `/users/v3` is a PAGE INDEX**, not item offset. `_limit=200&_offset=200` returns empty (page 200 doesn't exist), not items 200+. Valid range: `_offset=0..(totalPages-1)`.
2. **`/users/v3` uses `_limit`/`_offset` (underscored).** Using the un-underscored `limit`/`offset` returns a stale-cached small response, with no error.
3. **`/identity/resources/users/v3/roles` is a batched LOOKUP, not a listing.** It takes `ids=<csv>` of up to 250 user IDs per call, tenant-scoped via the `frontegg-tenant-id` header. A cross-tenant header returns an empty `[]`.
4. **Roles are NOT embedded in the bulk `/users/v3` response** — `tenants[]` only carries `{tenantId, isDisabled, temporaryExpirationDate}`. You still need the per-tenant role-batch calls to know what each user can do. (As a bonus, `/identity/resources/vendor-only/users/v1/{userId}` *does* return a single user with `tenants[].roles[]` inflated — useful for spot-checks but too slow for bulk export.)
5. **A URL with 250 user UUIDs (~9 KB) can trigger HTTP 414 "URI Too Large"** on tenants with many users. The script chunks at 100 IDs per call to stay safely under any reasonable web-server URL limit.
6. **`x-rate-limit-*` headers appear only on some `/identity/*` endpoints**, and not consistently. The script counts whichever it sees but falls back to a static throttle since most calls don't expose a live remaining-quota.
7. **Vendor token TTL is `expiresIn: 86400` (24 h).** Long-running exports do not need to re-auth mid-run; the script does so anyway as a defensive measure if you customise it for very long runs.

## Safety

- This script issues only `GET` requests, plus a single `POST /auth/vendor/` to mint the token. It NEVER creates, updates, or deletes any Frontegg resource.
- The vendor token is held in memory only — never written to disk.
- `.env` is excluded from version control via the shipped `.gitignore`.
- Output files are written only into the script's directory.

## Troubleshooting

**`Missing required configuration: ...`**
Check that `FRONTEGG_CLIENT_ID`, `FRONTEGG_CLIENT_SECRET`, and `FRONTEGG_BASE_URL` are all set in `.env`, or exported as environment variables.

**`Vendor authentication failed: HTTP 401`**
Invalid credentials, or wrong region. Re-check the values from Frontegg Portal → Settings → API Keys → Vendor Key, and confirm `FRONTEGG_BASE_URL` matches your environment's region.

**Script aborts mid-run (network, transient 5xx)**
It is safe to re-run from scratch — each run produces a fresh timestamped JSON. The append-only `export.log` will have a new `=== run start ===` separator for the new attempt.

**A user is missing roles you expected**
The role lookup is tenant-scoped. A user's roles only come back when queried with that user's own tenant in the `frontegg-tenant-id` header — which the script does automatically. If roles are still missing, raise an issue with the `frontegg-trace-id` from `export.log`.

**Output file is very large (hundreds of MB)**
Expected at very large environment scale. The JSON is pretty-printed (`indent=2`) for readability — strip whitespace post-hoc with `jq -c . input.json > compact.json` to shrink by ~3×.

## Versioning

The export's top-level `schemaVersion` field starts at `"1.0"`. If the structure of the JSON ever changes in a non-additive way, this version will bump.

## Contributing

Issues and PRs welcome — especially:

- New Frontegg API quirks observed in the wild
- CSV / flattened output option
- Incremental / resumable run support for very large environments
