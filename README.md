# open-affiliate-export

**Portable, vendor-neutral schema for affiliate program data.** A canonical bundle format that any affiliate-tracking platform can produce or consume — affiliates, links, coupons, conversions, payouts, plus the cookie-bridge JavaScript and pre-generated server redirects that make migrating between platforms actually work, not just theoretically possible.

Published openly because affiliate-app lock-in is structurally bad for merchants and the category historically reinforces it. Any platform that wants to be honest about portability can implement this spec.

---

## What's here

| File | Purpose |
|---|---|
| [`SPEC.md`](./SPEC.md) | Canonical v1.0 schema. Every file, every field, every design decision. |
| [`VERSIONING.md`](./VERSIONING.md) | Schema versioning rules — minor (append-only) vs major (breaking). |
| [`examples/`](./examples/) | Example bundle for a tiny test program (Alice + Bob + Carol). |
| [`schemas/`](./schemas/) | JSON Schema files (Draft 2020-12) for machine validation of every bundle file. |
| [`importers/`](./importers/) | Reference importer scripts. Community contributions welcome. (Coming.) |
| [`LICENSE`](./LICENSE) | CC0 — no rights reserved. Use, fork, propose changes, ship competing implementations. |

---

## Spec at a glance

A compliant export is a `.zip` containing:

```
affiliate-export-<shopslug>-<YYYYMMDD-HHMMSS>.zip
├── manifest.json
├── README.md, MIGRATION_GUIDE.md
├── affiliates.{csv,json}, links.{csv,json}, coupons.{csv,json}
├── conversions.{csv,json}, payouts.{csv,json}, pending.{csv,json}
├── commission_rules.json, attribution_config.json, obligations.json
├── redirect_map/ (nginx, apache, cloudflare, vercel, netlify)
└── bridge/cookie_bridge.js + cart_sync_<platform>.{js,md}
```

The two pieces that make the spec **structurally novel** (vs. competitors who quietly support "export your CSV"):

- **`redirect_map/`** — pre-generated server configs for the merchant's exact affiliate links. The merchant drops the right file onto their server and old URLs keep working day one.
- **`bridge/cookie_bridge.js`** — a 20-line JavaScript snippet the next platform installs to read this spec's cookies and translate to whatever the destination expects. Returning visitors keep their attribution. Only works because cookies live on the merchant's domain, not the platform's — see [`SPEC.md`](./SPEC.md) for the architectural detail.

Without these two, "export" is a checkbox feature. With them, migration is actually a 30-minute exercise instead of a quarter-long project.

---

## Who maintains this

Currently: [Udeely](https://udeely.com), as the first implementing platform. The repo is structured to invite other maintainers.

**Mode of governance:** lazy consensus. Open a PR. Substantive changes (anything bumping the major version) require ≥3 days for review by other implementers before merge. Minor additions (new optional fields, appended CSV columns) merge fast.

**Implementations:**

| Platform | Export | Import | Status |
|---|---|---|---|
| Udeely | Planned (v1.0 build after recurring commissions ship) | n/a | First implementing platform |

PRs welcome to add other implementations to this table.

---

## Why we made this open

Three reasons spelled out, since "open standard" is a phrase that has been thoroughly debased:

1. **Lock-in is a strategy we refuse.** Every affiliate platform we've used relied on the friction of leaving to retain customers. We'd rather earn the relationship every month than trap it.

2. **The architectural decisions are reversible.** Most competitors built their cookie infrastructure on subdomains they own (e.g. `track.theirapp.com`), which means a successor platform literally cannot read it. We set first-party cookies on the merchant's domain. That choice — and the published bridge format — is what makes this spec real, not aspirational.

3. **Credibility through schema, not marketing.** Saying "we don't believe in lock-in" is a billboard claim. Publishing the export schema with examples and inviting competitors to adopt it is a verifiable commitment. The schema commits us; we'd have to rewrite our product to break it.

---

## Quick links

- **Read the spec:** [SPEC.md](./SPEC.md)
- **License:** [CC0](./LICENSE) — no rights reserved
- **Issues / proposals:** [GitHub Issues](https://github.com/Andrew10008/open-affiliate-export/issues)
- **The first implementer:** [Udeely](https://udeely.com) — Shopify affiliate marketing without lock-in

---

## What this repo doesn't promise

To be honest about the limits:

- **No guarantee competitors will adopt this.** Most won't. That's expected. Adoption isn't the metric; the spec's existence and Udeely's compliance with it are what create the merchant-facing trust signal.
- **No automated migration tool.** This is a spec + reference code. Actually moving from platform A to platform B is platform B's import work + the merchant's operational steps.
- **No legal portability guarantee.** GDPR right-to-erasure, tax obligations, contractual commitments to affiliates — all out of scope. The spec is technical; the legal layer is the merchant's responsibility.

What we DO promise: this schema stays stable per the [versioning rules](./VERSIONING.md). Implementers can build against it without fear of a silent breaking change.
