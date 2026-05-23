# Versioning rules

The export schema follows semantic versioning with one critical addition: **CSV columns are append-only across minor versions**. Inserting a column in the middle requires a major version bump even if no field is removed or renamed.

## Why the CSV rule matters

Position-based CSV parsers exist in the wild — they reference columns by index, not by name. If we insert a column between two existing ones in a minor version, those parsers will silently corrupt every downstream record. This is the worst class of bug: no error, wrong data, undetected until someone spot-checks.

The cost of "we have to bump the major version" is much smaller than the cost of "silent data corruption in N consumer implementations."

## Minor version bumps (1.0 → 1.1 → 1.2)

Allowed within a minor:

- Add a new optional field to an existing file
- Add a new optional file to the bundle
- **Append** a new column to an existing CSV file (always at the end, never inserted)
- Add a new enum value (consumers should treat unknown values as "ignore" not "fail")
- Add a new entry to `redirect_map/` (new web-server target)
- Add a new file under `bridge/` (e.g., `cart_sync_newplatform.js`)
- Clarify documentation; tighten type guarantees on existing fields (e.g., "string" → "ISO 8601 datetime")
- Mark a previously-required field as optional

Producers should bump to the latest minor when they implement new fields. Consumers should declare which minor they support and gracefully degrade on unknown fields.

## Major version bumps (1.0 → 2.0)

Required for:

- Remove a field
- Rename a field
- Restructure a type (e.g., `affiliate.name` becoming `affiliate.firstName` + `affiliate.lastName`)
- Move a file from optional to required
- **Insert** a CSV column in the middle of an existing file
- Semantic change to an existing field's meaning (e.g., "commission_amount: gross" → "commission_amount: net")
- Change to the bundle's top-level structure (e.g., new required top-level directory)

Major bumps SHOULD provide a migration guide in the spec repo. Consumers SHOULD declare both the minimum and maximum major versions they support so producers can pick the right level.

## Version stamping

Every export bundle stamps its schema version in three places:

1. `manifest.json` → `version` field at top level
2. Every individual file → `schema_version` field (so consumers can handle bundles whose manifest has been mislaid or modified)
3. Every CSV file → header row uses `snake_case` field names; one of those columns is `schema_version` containing the literal version string

The redundancy is intentional. A consumer should never assume; always read the stamped version.

## Implementer policy

If you implement this spec:

- Pick which versions you produce (e.g., "Udeely 1.4 produces v1.0 bundles")
- Pick which versions you consume and stay-current cadence (e.g., "we read v1.0 and v1.1 bundles; we'll add v1.2 support within 30 days of release")
- Surface mismatches loudly. If a v1.5 bundle hits a v1.0-only consumer, fail with "this bundle is v1.5; this consumer supports v1.0–v1.1; upgrade the consumer or downgrade the bundle." Don't silent-degrade.

## Release process

Spec changes happen via PR to this repo:

- **Minor bump:** open a PR with the SPEC.md change + a note on what changed. Merge after 3 days of review by other implementers OR after explicit sign-off if no other implementers exist yet (i.e., during the spec's early life).
- **Major bump:** open an RFC issue first (no code), gather discussion, then a separate PR. At least 14 days between RFC and merge. Required to provide a migration guide.

Until adoption signals warrant otherwise, Udeely is the sole maintainer and major bumps are at Udeely's discretion. As implementers add their products to the table in [README.md](./README.md), they get review-equivalent standing on major bumps.
