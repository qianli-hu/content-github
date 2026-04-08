# Storage And Hosting

## Recommended Setup

- code: GitHub
- app hosting: Vercel
- database: Postgres
- blob storage: Cloudflare R2 or S3
- queue/cache: Redis if needed

## Important Separation

Use GitHub for:

- code
- migrations
- prompt templates
- schemas
- docs
- CI

Do not use GitHub for:

- runtime story history
- branch data
- generated assets
- manga panel storage

## Storage Principles

### Store In Full

- full text
- semantic manifests
- reviews
- diffs
- config provenance

Text is cheap. Do not over-optimize it.

### Store As References

- grounding images
- panel renders
- thumbnails
- temporary previews

### Dedupe By Hash

For assets, use exact hashes for identity and dedupe.

Use perceptual hashes only for:

- near-duplicate detection
- trim logic

## What Needs To Be Stable

- semantic commits
- branch ancestry
- config provenance
- grounding refs
- review evidence

## What Can Drift

- exact wording polish
- exact image render
- exact panel layout nuance

## Asset Retention Policy

Keep permanently:

- canonical grounding refs
- preferred published render variants
- PR-linked render variants when needed for audit

Allow cleanup for:

- abandoned previews
- duplicate render attempts
- low-value temporary assets

## Why This Works

This model saves space because:

- text is stored fully, which is cheap
- semantics are stored once per commit
- images are stored as reusable blobs
- renders do not have to be frozen forever if their semantics are preserved
