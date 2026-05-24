# JSON Schemas

Machine-validatable [JSON Schema](https://json-schema.org/) (Draft 2020-12) definitions for every file in a v1.0 bundle. Use these to validate bundles you receive, or to validate bundles your platform emits before shipping them to a merchant.

## Files

| Schema | Validates | Required in every v1.0 bundle |
|---|---|---|
| `manifest.schema.json` | `manifest.json` | Yes |
| `affiliates.schema.json` | `affiliates.json` | Yes |
| `links.schema.json` | `links.json` | Yes |
| `coupons.schema.json` | `coupons.json` | Yes |
| `conversions.schema.json` | `conversions.json` | Yes |
| `payouts.schema.json` | `payouts.json` | Yes |
| `pending.schema.json` | `pending.json` | Yes |
| `commission_rules.schema.json` | `commission_rules.json` | Yes |
| `attribution_config.schema.json` | `attribution_config.json` | Yes |
| `obligations.schema.json` | `obligations.json` (STUB in v1.0) | Yes |

The CSV variants in a bundle aren't separately schema'd — they mirror the JSON variants field-by-field (`snake_case` headers, UTF-8 with BOM, append-only column order across versions). Validate the JSON variant; the CSV is a representation of the same data.

## Validating a bundle

Most JSON Schema validators accept a directory of schemas and a target file:

```bash
# Using ajv-cli (https://ajv.js.org/)
npx ajv-cli validate -s schemas/manifest.schema.json -d unzipped-bundle/manifest.json
npx ajv-cli validate -s schemas/affiliates.schema.json -d unzipped-bundle/affiliates.json
```

```python
# Using jsonschema (https://python-jsonschema.readthedocs.io/)
import json, jsonschema
schema = json.load(open("schemas/affiliates.schema.json"))
data = json.load(open("unzipped-bundle/affiliates.json"))
jsonschema.validate(data, schema)
```

## What these schemas enforce

- **Required fields** per the spec. Missing required fields → validation failure.
- **Enum values** (status, payout_method, attribution_method, etc.). Unknown values → validation failure for v1.0; future minor versions may add values, in which case consumers should switch to lenient mode (`unknown values → ignore, not fail` per VERSIONING.md).
- **Format hints** (`format: "email"`, `format: "date-time"`, `pattern` for SHA-256 hex). Most validators treat formats as advisory by default — enable strict-format mode to fail on bad emails/dates.
- **`schema_version` constant `"1.0"`** stamped on every record. Bundles emitted by v1.1 producers will fail v1.0 schemas — that's intentional. Consumers should pick the schema matching the bundle's declared version.
- **Additional properties: false** on every object. Producers MUST NOT add unknown fields in a minor bump — append-only fields are allowed but must be added to the schema in lockstep.

## What these schemas do NOT enforce

- **Cross-file referential integrity.** `links.json` records reference `affiliate_email`, but the JSON Schema can't verify the email exists in `affiliates.json`. The producer's exporter MUST guarantee referential integrity; consumers can add their own cross-file checks.
- **Manifest hashes vs. file bytes.** The schema validates manifest *shape*; it doesn't compute SHA-256 over the bundle files. Consumers should verify hashes as a separate step.
- **Business-logic constraints** (e.g., "a paid conversion's `paid_at` MUST be after `created_at`"). These belong in producer-side validators and consumer-side importers, not in the schema.

## Contributing

These schemas are derived from `SPEC.md`. If you find a divergence between the two, the spec wins — file an issue and we'll either fix the schema or clarify the spec.
