---
title: "When a Database Clone Leaves S3 Assets Behind"
date: "2026-10-28"
description: "Cloning 24 challenge themes in PostgreSQL broke image rendering because S3 keys were derived from database IDs. How I repaired the assets, re-encoded mismatched formats, and tightened our content release checks."
author: "Pranav Nedungadi"
tags: ["Python", "PostgreSQL", "S3", "Deployment", "Architecture"]
---

# When a Database Clone Leaves S3 Assets Behind

We cloned 24 challenge configurations into new rows in our staging database. The Alembic migration finished cleanly, all foreign keys lined up, and the new rows pointed at valid cloned theme IDs. When we opened the challenges, the question images and audio were missing.

Looking at the asset loader showed why right away. The database did not store S3 URLs for those files; the application constructed each S3 key from the row's `theme_id`:

```text
PostgreSQL:
  theme 73  -> original questions
  theme 290 -> cloned questions

S3:
  themes/73/question.png
  themes/290/question.png   (missing)
```

Cloning rows in SQL minted new IDs (`287` through `310`), so every derived key pointed at an empty path in object storage. Because nothing in Postgres referenced the bucket, schema validation and foreign-key constraints passed without complaint. Different activity types also used different key layouts (single images, ordered multi-question image paths, and separate audio prefixes), so a generic table clone knew nothing about the files behind the rows.

```mermaid
flowchart TD
    C[Clone theme rows in SQL] --> D[New theme IDs created]
    D --> Q[Question rows point to new IDs]
    D --> K[App derives S3 keys from theme_id]
    O[Source files under old IDs] -. not copied by SQL .-> K
    K --> M[404 during render]
    X[Copy and verify S3 assets] --> K
    K --> R[Rendered output]
```

## Copying the objects and catching a format mismatch

I mapped each of the 24 cloned themes back to its source theme, derived the expected destination keys per activity type, and copied the missing files in S3.

Two of the cloned themes hit a second issue: the source theme stored `.jpg` files, while the cloned destination path expected `.png`. Copying JPEG bytes to a `.png` key makes `HEAD` and `GET` return `200 OK`, even though the file is still a JPEG. Browsers often sniff magic bytes and render it anyway, while stricter image pipelines and downstream encoders fail on the format mismatch. Those files had to be decoded and re-encoded as real PNGs before uploading.

Checking only that an S3 object exists at the target key is not enough; the bytes and content type also have to match what the consumer expects.

## Limits of config-as-migrations

In the same backend, game definitions, progression rules, and frontend config flags live in PostgreSQL. We promote them from staging to production by diffing an allowlist of configuration tables and generating reviewable Alembic data migrations:

```text
diff allowlisted config tables
  -> generate Alembic data migration
  -> review generated ops
  -> test against target schema revision
  -> ship with the release
```

That workflow works well for keeping database-driven config under version control without leaking test users or runtime rows into production, provided both environments are on the same schema revision and environment-specific values stay out of the diff.

The missing assets showed where that boundary stops. A data migration only captures rows inside the database; any external file whose key is computed from a database ID has to be copied and verified alongside the migration.

## Rendering and publication boundaries

After a user completes a challenge, the backend renders a shareable card from Jinja templates using a headless browser and uploads the resulting image to S3. That pipeline has its own failure modes on top of missing inputs:

- A headless browser will exit `0` and save a screenshot that contains a broken image icon.
- An S3 upload can succeed while the database update storing the key fails, leaving an orphaned object and a stuck row.

Three rules kept that pipeline predictable:

1. **Store object keys, generate signed URLs on read.** Signed URLs expire (12 hours by default here), so persisting them in DB columns or retryable job payloads causes delayed jobs to fail with expired signatures.
2. **Restrict network access inside the headless browser.** Any URL rendered inside an HTML template triggers an outbound request from inside our infrastructure. Locking the renderer's network requests to allowed asset origins and font hosts prevents untrusted content fields from becoming an SSRF vector, in addition to normal HTML escaping.
3. **Mark a record ready only after both storage and DB agree.** Process exit code `0` means the browser finished, not that the uploaded object is readable and linked to the record.

## Release checks from the consumer backward

For the 24 cloned challenges, verifying every derived S3 key and re-encoding the mismatched JPEGs fixed the release. Going forward, checking content releases from what the client loads backward catches gaps across all three layers:

| Layer | What to verify |
| --- | --- |
| Database config | Schema revision, allowlisted rows, and foreign keys |
| Object keys | Every derived S3 path resolves to an object |
| Asset format | File bytes match expected media format (not just extension) |
| Rendered output | Required images load cleanly in the generated artifact |
| Publication state | Stored key in DB matches a readable object in S3 |

Database migrations are still the right tool for promoting relational config, but a content release is only complete once its derived storage objects and rendered outputs are verified too.
