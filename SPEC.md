# Affiliate Export Schema — v1.0

**Status:** specification draft. Source of truth for the Udeely export workstream and the public-facing `Andrew10008/open-affiliate-export` repo.

**Purpose:** define a portable, vendor-neutral format for exporting an affiliate program's complete state — affiliates, links, coupons, conversions, payouts, configuration, and the infrastructure needed to move attribution to a different platform. Any platform implementing this spec can produce or consume compliant exports.

**Schema version:** `1.0`. Versioning rules in [Schema versioning](#schema-versioning) below.

**License (when published in the open repo):** CC0 — no rights reserved. Anyone may implement, fork, or propose changes.

---

## Why this spec exists

Affiliate-app lock-in is structurally bad for merchants and historically reinforced by the category. Most affiliate apps make export grudging, undocumented, or actively degraded on canceled accounts. This spec defines a portable bundle that contains everything a merchant needs to move their program elsewhere — including the cookie-bridge infrastructure that makes attribution continuity possible.

Udeely commits to producing v1.0-compliant exports. We invite other platforms to do the same. The spec is published openly with examples, schema definitions, and reference importer scaffolding so adoption costs nothing beyond engineering time.

---

## The bundle

A single `.zip` archive containing the structure below. Filename convention: `affiliate-export-<shopslug>-<YYYYMMDD-HHMMSS>.zip`.

```
affiliate-export-acmestore-20260601-103045.zip
├── manifest.json
├── README.md
├── MIGRATION_GUIDE.md
│
├── affiliates.csv
├── affiliates.json
├── links.csv
├── links.json
├── coupons.csv
├── coupons.json
├── conversions.csv
├── conversions.json
├── payouts.csv
├── payouts.json
├── pending.csv
├── pending.json
│
├── commission_rules.json
├── attribution_config.json
├── obligations.json                 ← stub in v1.0, populated in v1.1
│
├── redirect_map/
│   ├── nginx.conf
│   ├── apache.htaccess
│   ├── cloudflare_worker.js
│   ├── vercel.json
│   └── netlify_redirects
│
└── bridge/
    ├── cookie_bridge.js             ← universal core
    ├── cart_sync_shopify.js         ← optional shim
    ├── cart_sync_woocommerce.js     ← optional shim
    └── cart_sync_custom.md          ← documented pattern for other backends
```

Every file in the bundle is required except `cart_sync_woocommerce.js` (omitted when the source platform doesn't know how to generate it). The bundle is self-describing — `manifest.json` lists every file with its hash so consumers can detect corruption or tampering.

---

## `manifest.json`

Generated first; describes the rest of the bundle. Consumers should read this before opening any other file.

```json
{
  "schema": "https://github.com/Andrew10008/open-affiliate-export",
  "version": "1.0",
  "generatedAt": "2026-06-01T10:30:45.123Z",
  "generatedBy": "udeely@1.4.2",
  "shop": {
    "domain": "acmestore.myshopify.com",
    "platform": "shopify"
  },
  "counts": {
    "affiliates": 487,
    "links": 612,
    "coupons": 423,
    "conversions": 18931,
    "payouts": 142,
    "pending": 23,
    "obligations": 0
  },
  "files": [
    {
      "path": "affiliates.csv",
      "sha256": "9b29038a...",
      "rowCount": 487,
      "encoding": "utf-8-bom"
    },
    {
      "path": "affiliates.json",
      "sha256": "...",
      "recordCount": 487
    }
    // ... one entry per file
  ],
  "signature": "..."
}
```

`generatedBy` follows `<platform>@<version>` for traceability.

`signature` is optional in v1.0 (reserved for v1.1's signed-provenance feature). Consumers should ignore an empty or missing value gracefully.

---

## File-by-file reference

### `affiliates.{csv,json}`

One row per affiliate.

| Field | Type | Notes |
|---|---|---|
| `id` | string | Source-platform-internal ID. Opaque to consumers. |
| `external_id` | string\|null | Stable identifier suitable for cross-platform reference (e.g., email hash). Recommended source: SHA-256 of `email`. |
| `email` | string | The affiliate's contact email. Primary lookup key during import on the destination. |
| `first_name` | string\|null | |
| `last_name` | string\|null | |
| `status` | enum | `active` \| `pending` \| `suspended` \| `rejected` |
| `referral_code` | string | The URL tracker code (e.g., `ALICEHJK4`). |
| `discount_code` | string\|null | Shopify discount code if distinct from referral_code. |
| `signup_date` | ISO 8601 datetime | When the affiliate joined. |
| `approved_date` | ISO 8601 datetime\|null | When the merchant approved them. |
| `tier_depth` | integer | 0 for root affiliates; 1+ for sub-affiliates. |
| `sponsor_email` | string\|null | Email of the upline / sponsor (the affiliate who recruited this one). Lookup key for hierarchy reconstruction on the destination. NEVER an ID — emails travel; IDs don't. |
| `payout_method` | enum | `paypal` \| `wise` \| `payoneer` \| `manual` \| `other` |
| `payout_email` | string\|null | The PayPal / Wise / Payoneer account email. **Decrypted at export time** (audit event written; see [Sensitive data policy](#sensitive-data-policy)). |
| `payout_instructions` | string\|null | Free-text instructions for `manual` method. Same decryption + audit treatment. |
| `tax_form_status` | enum | `not_collected` \| `submitted` \| `verified` \| `expired`. Status only — never the form itself. |
| `commission_override` | decimal\|null | Per-affiliate custom rate. Null = uses program default. Same units as program rate. |
| `notes` | string\|null | Free-text internal notes. |
| `schema_version` | string | `"1.0"`. Stamped per-file, not just on the manifest. |

CSV variant: UTF-8 with BOM (Excel-friendly). Header row uses `snake_case` field names as above. **Columns are append-only across schema versions** — never inserted in the middle. Positional CSV parsers in the wild will silently corrupt data otherwise.

JSON variant: array of objects. Pretty-printed (2-space indent). No compact variant in v1.0.

### `links.{csv,json}`

Every tracking URL ever generated for any affiliate. Includes deprecated/disabled links so consumers can detect and honor legacy URLs.

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `affiliate_email` | string | Lookup key for the owning affiliate. |
| `url` | string | The full tracking URL as the affiliate would distribute it. |
| `slug` | string | The path/query parameter encoding the affiliate. |
| `created_at` | ISO 8601 datetime | |
| `disabled_at` | ISO 8601 datetime\|null | Set when the merchant or affiliate disabled the link. |
| `click_count` | integer | All-time count for analytics continuity. |
| `last_click_at` | ISO 8601 datetime\|null | |
| `schema_version` | string | `"1.0"` |

### `coupons.{csv,json}`

Coupon-code attribution. Most portable piece of the export — discount-code-based attribution survives almost any platform transition since it's just a name-to-name mapping.

| Field | Type | Notes |
|---|---|---|
| `code` | string | The Shopify discount code name (e.g., `ALICE10`). |
| `affiliate_email` | string | |
| `created_at` | ISO 8601 datetime | |
| `disabled_at` | ISO 8601 datetime\|null | |
| `total_uses` | integer | |
| `shopify_discount_id` | string\|null | Reference to the Shopify-side discount record. Helpful for continuity within a Shopify-to-Shopify migration. |
| `schema_version` | string | `"1.0"` |

### `conversions.{csv,json}`

Historical sales attributed to affiliates. The export's largest file by row count for established programs.

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `affiliate_email` | string | |
| `order_id` | string | Source-platform order ID. |
| `created_at` | ISO 8601 datetime | When the order was placed. |
| `sale_amount` | decimal | Gross sale value. |
| `currency` | ISO 4217 currency code | |
| `commission_amount` | decimal | What the affiliate earned. |
| `status` | enum | `pending` \| `approved` \| `paid` \| `refunded` \| `void` |
| `attribution_method` | enum | `cookie` \| `cart_attribute` \| `discount_code` \| `legacy_import` \| `recurring` |
| `is_recurring` | boolean | True for renewal orders of subscription products. v1.0 sets false; v1.1 may set true. |
| `tier_depth` | integer | 0 for direct commission; 1+ for override commission on a downline sale. |
| `source_conversion_id` | string\|null | When `tier_depth > 0`, the conversion that generated this override. |
| `refunded_at` | ISO 8601 datetime\|null | |
| `paid_at` | ISO 8601 datetime\|null | |
| `schema_version` | string | `"1.0"` |

**Default scope:** all-time. The exporting platform should warn the operator if the projected uncompressed size exceeds 50 MB and offer to narrow by date range. (50 MB threshold tuned for typical Shopify SMB scale; larger thresholds are appropriate for B2B SaaS.)

### `payouts.{csv,json}`

Commissions actually paid out.

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `affiliate_email` | string | |
| `paid_at` | ISO 8601 datetime | |
| `amount` | decimal | |
| `currency` | ISO 4217 | |
| `method` | enum | `paypal` \| `wise` \| `payoneer` \| `manual` \| `other` |
| `transaction_id` | string\|null | Rail-side transaction reference (PayPal payout batch ID, Wise quote ID, etc.). |
| `included_conversion_ids` | array of string | The conversion IDs aggregated into this payout. |
| `schema_version` | string | `"1.0"` |

### `pending.{csv,json}`

Unpaid commissions + in-flight conversions still in the refund clawback window. Critical for migration — the destination platform needs to honor these to avoid double-paying or missing payouts.

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `affiliate_email` | string | |
| `conversion_id` | string | Reference into `conversions.{csv,json}` |
| `amount` | decimal | |
| `currency` | ISO 4217 | |
| `becomes_payable_at` | ISO 8601 datetime | When the refund clawback window expires. |
| `schema_version` | string | `"1.0"` |

### `commission_rules.json`

Program-level commission configuration.

```json
{
  "schema_version": "1.0",
  "programs": [
    {
      "id": "prog_abc",
      "name": "Default affiliate program",
      "default_rate": 25.0,
      "rate_type": "percentage",
      "tier_enabled": true,
      "tier2_rate": 8.0,
      "tier3_rate": null,
      "performance_tiers": [
        { "threshold_amount": 10000, "period": "quarter", "bumped_rate": 30.0 },
        { "threshold_amount": 50000, "period": "quarter", "bumped_rate": 35.0 }
      ],
      "recurring": {
        "enabled": false,
        "rate": null,
        "duration_months": null
      }
    }
  ]
}
```

The `performance_tiers` and `recurring` blocks will be populated by Udeely once the corresponding commission features ship (see `commission-features-plan.md`). v1.0 exports include them as empty/disabled but reserved.

### `attribution_config.json`

Shop-level attribution settings.

```json
{
  "schema_version": "1.0",
  "cookie_window_days": 30,
  "hold_period_days": 30,
  "attribution_model": "last_click",
  "tracker_params": ["aff"],
  "cookie_names": ["_aff"],
  "cookie_domain": "acmestore.myshopify.com",
  "cart_attribute_keys": ["aff_ref"],
  "consent_required": false
}
```

`cookie_domain` is the critical field — it tells the destination's bridge JS where the existing cookies live.

### `obligations.json` ← STUB in v1.0

Future commission liabilities (recurring obligations that haven't yet fired). v1.0 emits an empty array with a documented placeholder:

```json
{
  "schema_version": "1.0",
  "_note": "obligations are populated starting in v1.1 once recurring commissions ship",
  "obligations": []
}
```

v1.1 will define the full shape. Consumers should treat an empty array as "no recurring liabilities" and re-check on schema version bump.

### `redirect_map/`

Pre-generated server configurations that, when installed on the merchant's domain, preserve every old affiliate URL's behavior — redirecting to the new platform's equivalent or passing through with a tracking parameter.

Each file is platform-specific. The exporter generates all five; the merchant installs the one matching their hosting setup.

- `nginx.conf` — drop into `/etc/nginx/conf.d/` and reload
- `apache.htaccess` — drop into the document root
- `cloudflare_worker.js` — paste into a Cloudflare Worker bound to the site's hostname
- `vercel.json` — `redirects` block to merge into the project's `vercel.json`
- `netlify_redirects` — append to `_redirects`

Each file contains a header comment explaining how to install it.

### `bridge/cookie_bridge.js`

Universal cookie-translation core. ~20 lines, works on any site. Reads the source platform's affiliate cookies and writes whatever cookie the destination platform expects, as configured at install time:

```js
// Example install
installBridge({
  sourceCookieName: "_aff",
  sourceDomain: "acmestore.myshopify.com",
  destinationCookieName: "rfsn",
  destinationDomain: "acmestore.myshopify.com",
  cookieDurationDays: 30,
});
```

The bridge is destination-agnostic. The merchant fills in the destination's cookie name from the destination platform's docs.

### `bridge/cart_sync_<platform>.js`

Optional platform-specific shims that handle the *cart attribute* side of attribution continuity. The cookie bridge can write a cookie on any site, but writing a cart attribute requires platform-specific code:

- `cart_sync_shopify.js` — calls `/cart/update.js`
- `cart_sync_woocommerce.js` — sets the WooCommerce session
- `cart_sync_custom.md` — documented pattern for merchants on a custom backend

### `bridge/cart_sync_custom.md`

Pattern documentation, not code. Tells custom-backend merchants exactly what to write (~10 lines) using their own platform's session/cart API. The contract:

> When the bridge fires and sets `destinationCookieName`, also update the cart/session with whatever key the destination platform expects in the order webhook.

### `README.md`

Human-readable explanation of every file in the bundle. Generated per-export so it includes the actual file counts and the source platform's name.

### `MIGRATION_GUIDE.md`

Step-by-step procedure for moving to a new platform:

1. Sign up for the destination platform
2. Import `affiliates.csv` into the destination
3. Import `coupons.csv` (or recreate codes on Shopify-side)
4. Install the matching `redirect_map/` file on your hosting
5. Install `cookie_bridge.js` + the matching `cart_sync_*` shim
6. Run both platforms in parallel for 30 days to verify
7. Uninstall the source platform

The guide is generic — destination-specific instructions belong on the destination platform's import page, not in our bundle.

---

## Sensitive data policy

Documented in every export's `README.md` so the operator sees the policy at the moment they're about to send the bundle somewhere.

**What we include:**

- Affiliate emails (required for cross-platform identity)
- Payout method type + account reference (PayPal email, Wise email — the rail-side identifier)
- Conversion records with order IDs (referenceable back to Shopify if needed)

**What we never include, regardless of operator request:**

- Raw bank account numbers, routing numbers, or other banking credentials. Udeely doesn't store these in the first place; the spec forbids them even if a future implementing platform did.
- Tax form documents (W-9, W-8BEN). Status only.
- Plaintext payment processor secrets.
- Customer PII beyond what's necessary for attribution traceability.

**Encryption:**

`payout_email` and `payout_instructions` are encrypted at rest in Udeely's database (`/// @encrypted` annotation). Export decrypts them so the destination platform can use them. Each decryption writes a `export.decrypted_payout_fields` audit row with shopId + actor + count. Restricted to shop owner (not collaborators).

**Bundle integrity:**

`manifest.json` lists SHA-256 hashes of every file in the bundle. Consumers should verify before processing. Tampered files should be rejected loudly. v1.1 adds a signed `manifest.json` for cryptographic provenance.

---

## GDPR right-to-erasure interaction

If an affiliate exercises a right-to-erasure request after an export was generated, the export retains their data — we cannot retroactively redact exports already in the merchant's possession.

The README in every bundle states:

> This export was generated on YYYY-MM-DD. Affiliate erasure events that occurred after this date are not reflected. Regenerate to incorporate erasures, and ensure any third party in possession of older exports also destroys their copy.

This documents the limitation honestly without committing implementing platforms to an impossible "rewrite history" feature.

---

## Idempotency + failure semantics

**Idempotency:** the same shop state, exported twice within the same second, produces byte-identical bundles modulo the `generatedAt` timestamp and the resulting hashes. No row ordering noise, no JSON key ordering noise.

**Concurrency:** export generation acquires a per-shop lock for the duration. A second export request while the first is running returns the in-flight job's status, not a queued duplicate.

**Failure:** export jobs hard-timeout at 5 minutes for v1.0. Larger programs surface "your export is too big for v1.0 generation — narrow by date range or wait for v1.1 streaming exports." Permanent failures email the operator with a "try again" CTA. Transient failures (network blip during S3 upload) auto-retry once before surfacing.

**Resumability:** not in v1.0. v1.1 adds chunked + resumable generation.

---

## Schema versioning

Stamped as `"version": "1.0"` in `manifest.json` AND as `"schema_version": "1.0"` in every individual file (so consumers can handle bundles whose manifest has been mislaid or modified).

**Allowed within a minor bump (1.0 → 1.1):**

- New optional fields
- New optional files
- **Appended** CSV columns (always at the end, never inserted)
- New enum values (consumers should treat unknown values as "ignore" not "fail")

**Required for a major bump (1.0 → 2.0):**

- Removed fields
- Renamed fields
- Restructured types
- Files moving from optional to required
- **Inserted** CSV columns (position-sensitive parsers exist; never do this in a minor version)
- Semantic changes to existing field meanings

Consumers should declare which versions they support. Producers should embed the version on every emit. Mismatches should surface a useful error, not a silent partial parse.

---

## Email-delivery UX (Udeely-specific implementation detail; not part of the spec)

Udeely's export delivery uses email-with-link, not direct download:

- Operator clicks "Export All Data" → background job runs → operator receives an email
- The email links to a status page (not a direct download). The status page always serves the latest export for that shop, regenerating if the previous file expired. No 24-hour timer to miss.
- Authenticated by shop session — only the shop's owner can access the status page

This avoids the hostage-situation feel of "you missed the link, sorry." Other platforms implementing the spec are free to use direct-download links if they prefer; the spec only governs the bundle contents, not the delivery mechanism.

---

## Reference implementations (deferred)

The spec repository (`Andrew10008/open-affiliate-export`) is the canonical home for:

- This document (mirrored as `SPEC.md`)
- JSON Schema files for machine validation
- Example bundles
- Reference importer scripts (community-contributed)

Udeely commits to publishing:

- A v1.0-compliant exporter (in our codebase, not the spec repo)
- A reference *importer* in the spec repo that reads v1.0 bundles and produces Tapfiliate, Rewardful, and Refersion import payloads. Built and maintained by the community wherever possible.

Other platforms are invited to contribute their own importers / exporters / validators.

---

## What's open for v1.0 finalization

Resolve before publishing v1.0 to the open repo:

| # | Decision | Recommendation |
|---|---|---|
| 1 | Per-destination CSV presets in v1.0, or v1.5? | v1.5 — survey first 20 beta merchants on where they'd actually go before picking targets. The universal export + bridge is the load-bearing piece. |
| 2 | License — CC0, MIT, or Apache-2.0? | CC0. We want zero adoption friction. |
| 3 | Does v1.0 include the JSON Schema files in the spec repo? | Yes, simple ones for each file type. ~half day to generate from this doc. |
| 4 | Should `external_id` default to `sha256(email)` or be left null in v1.0? | Default to `sha256(email)`. Gives the destination a stable cross-platform identifier without exposing the actual email as a primary key. |
| 5 | `manifest.json` signature — required in v1.0 or deferred to v1.1? | Deferred. Adds key-management complexity. v1.1 + signed-provenance. |
| 6 | Spec repo's first reference importer — which destination? | Tapfiliate. They have the cleanest documented CSV import format. Once the first one works, the others follow the same pattern. |

---

## v1.1 — what changes

For planning visibility. Not committed to a date; ships after Udeely's recurring-commissions feature lands.

- `obligations.json` shape defined and populated (the headline v1.1 addition — see `commission-features-plan.md`)
- `signature` field in `manifest.json` becomes required; signed-provenance shipped
- Streaming / resumable export generation for programs over 50 MB
- `S3 + Dropbox + Google Drive` delivery destinations added alongside email
- First reference importer published in the open repo
