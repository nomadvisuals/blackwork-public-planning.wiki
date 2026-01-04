# Blackwork Promotion Flow (DEV → STAGING → PROD)

This document explains how promotion works in Blackwork Archive.
It covers code, data, and operational safety.
It assumes the current Blackwork architecture:

- Worker is the only public gateway.
- R2 is private.
- D1 is the source of truth for catalog and metadata.
- DEV, STAGING, PROD are fully separated.
- Frontend uses environment injected `VITE_*` URLs.
- All asset access is via `/api/...`.

## Why promotion exists

You want two things at the same time.

- You want to move fast in DEV.
- You want PROD to stay stable and predictable.

Promotion is how you move a change safely:

1. Build and test it in DEV.
2. Verify it in STAGING with the staging Worker, staging D1, staging R2.
3. Release it to PROD using the same git commit.

Promotion is needed because each environment is isolated.
Code and data do not magically sync between envs.
That is a feature.

## What gets promoted in Blackwork

Blackwork has two separate tracks.

### Track A. Code promotion

This is the Worker code, plus the Electron and web frontend code.
It is promoted by deploying the same git commit to another environment.

- DEV Worker deployment uses DEV bindings.
- STAGING Worker deployment uses STAGING bindings.
- PROD Worker deployment uses PROD bindings.

Same code, different backing services.

### Track B. Data and files promotion

This is optional and depends on your workflow.

It includes:

- D1 rows, mainly `assets_metadata_v2`.
- R2 objects, originals and previews.

Because each env has its own D1 and R2, you must copy data and files if you want content parity.

## Mental model

### What “same commit” means

A release is a git commit.
You deploy a specific commit to STAGING, then deploy the same commit to PROD.

Do not deploy from a dirty working tree.
Do not deploy a different commit to PROD than the one you tested in STAGING.

### What “same content” means

If STAGING should look like DEV, you must promote:

- D1 rows that describe assets.
- R2 objects that store original files and previews.

Both must match.

If D1 references an object key that does not exist in R2, delivery will 404.
If an object exists in R2 but D1 has no row, it will not show in listings.

## Recommended structure

### Branching

- Feature branches for work.
- `main` is the approved line.
- Optional: a release tag per PROD deploy.

Example:

- `fix/electron-admin-window-drag` (feature branch)
- merge to `main`
- deploy `main@<commit>` to STAGING
- deploy the same commit to PROD

### Deployment configs

Wrangler configs are local and gitignored.
That is fine.
The rule is simple:

- Use the DEV config when deploying DEV.
- Use the STAGING config when deploying STAGING.
- Use the PROD config when deploying PROD.

Each config binds the Worker to the correct D1 and R2.

### Frontend environment URLs

Each environment must point to its own Worker domain.

DEV
- `VITE_PUBLIC_ASSET_BASE=https://dev-assets.blackwork-assets.com`
- `VITE_ADMIN_API_BASE=https://dev-assets.blackwork-assets.com/api`

STAGING
- `VITE_PUBLIC_ASSET_BASE=https://staging-assets.blackwork-assets.com`
- `VITE_ADMIN_API_BASE=https://staging-assets.blackwork-assets.com/api`

PROD
- `VITE_PUBLIC_ASSET_BASE=https://assets.blackwork-assets.com`
- `VITE_ADMIN_API_BASE=https://assets.blackwork-assets.com/api`

These are runtime verified.

## Promotion paths you can choose

Pick one. Stay consistent.

### Path 1. Code only promotion

Use this when:

- DEV has messy test data.
- STAGING is used to validate behavior only.
- PROD has curated assets.

In this path:

- You promote code to STAGING and PROD.
- You do not copy D1 or R2 content between environments.

### Path 2. Code + content promotion

Use this when:

- You want STAGING to mirror DEV.
- You want PROD to receive approved content from STAGING.

In this path:

- You promote code.
- You also copy D1 rows and R2 objects.

You must treat content promotion as a controlled operation.
It should be scripted and repeatable.

## Step by step: Code promotion

### Step 0. Preconditions

- DEV works and you tested the change.
- You have a clean git state.
- You know which commit is approved.

### Step 1. Merge to main

- Open a PR or merge locally.
- Ensure tests pass.
- Merge feature branch into `main`.

### Step 2. Deploy to STAGING

- Checkout the approved commit.
- Deploy using the staging wrangler config.

Then validate:

- Open STAGING UI.
- Open STAGING Admin.
- Run a few curl checks.

Suggested checks:

- `GET /api/auth/me`
- `GET /api/admin/assets-v2` with admin token
- One asset delivery request for a known key in that env

### Step 3. Deploy to PROD

- Deploy the same commit using the prod wrangler config.
- Do not change code between staging deploy and prod deploy.

Then validate:

- Open PROD UI.
- Open PROD Admin.
- Run the same curl checks.

## Step by step: Database migrations

Sometimes a code change includes a D1 schema change.
Treat migrations as part of promotion.

Rules:

- Run migrations in DEV first.
- Then run the same migration in STAGING.
- Then run the same migration in PROD.

Keep migrations idempotent when possible.
Write them in a `migrations/` folder and document the order.

Checklist per environment:

1. Apply migration.
2. Verify schema.
3. Deploy Worker code that expects the new schema.

If you do it in the opposite order, the Worker may crash or behave incorrectly.

## Step by step: Content promotion (D1 + R2)

Only do this if you chose Path 2.

### Step 0. Define what you are promoting

Pick one:

- Promote a full dataset.
- Promote a subset by `assetKey`, date range, or tag.

You want repeatability and auditability.

### Step 1. Promote R2 objects first

Reason:

- D1 rows can reference R2 keys.
- If R2 is not ready, delivery fails.

Copy originals and previews from source env bucket to target env bucket.

Requirements:

- Preserve object keys exactly.
- Preserve content types.
- Copy any derived previews that Worker expects.

### Step 2. Promote D1 rows second

Export rows from `assets_metadata_v2` in source env.
Import into target env.

Requirements:

- Preserve `assetKey` and any key fields used to build R2 keys.
- Preserve fields required by listing and access rules.
- Keep format and types correct.

### Step 3. Verify content integrity in target env

Run:

- Admin listing.
- Public listing.
- A few asset delivery requests for known keys.

Also verify:

- No missing R2 objects for existing D1 rows.
- No unexpected duplicates.

### Step 4. Promote from STAGING to PROD

Repeat the same sequence:

1. R2 STAGING → R2 PROD
2. D1 STAGING → D1 PROD
3. Verify

Do not promote DEV content directly to PROD.
Use STAGING as the gate.

## Operational checklists

### Staging gate checklist

Before releasing to PROD:

- Same commit is deployed to STAGING.
- Admin Dashboard works.
- Public UI works.
- `/api/auth/me` returns 200.
- `/api/admin/assets-v2` returns 200 with admin token.
- One element preview download works.
- One scene preview download works.
- Logs show no errors for normal browsing.

### Prod release checklist

- Deploy exact commit tested on STAGING.
- Verify the same endpoints.
- Watch logs for 5 to 10 minutes.
- If something breaks, roll back by deploying the previous known good commit.

## How to implement promotion in the repo

Add three things.

### 1. A docs page

Keep this file in the repo, for example:

- `docs/ops/promotion.md`

### 2. A release log

Add a simple file:

- `docs/ops/releases.md`

Each entry:

- date
- commit hash
- environments deployed
- short notes
- migration steps run

### 3. Scripts to avoid mistakes

Create commands that force clean, repeatable deploys.

Examples:

- `bun run deploy:dev`
- `bun run deploy:staging`
- `bun run deploy:prod`

Each script should:

- print the git commit hash
- refuse to deploy if working tree is dirty
- run the correct wrangler config for the target env

Add separate scripts for content promotion if you use Path 2:

- `bun run promote:r2:dev-to-staging`
- `bun run promote:d1:dev-to-staging`
- `bun run promote:r2:staging-to-prod`
- `bun run promote:d1:staging-to-prod`

Make them explicit.
Avoid a single “magic promote everything” command at first.

## Common failure modes

### 1. Wrong environment deployed

Symptom:

- Admin UI shows wrong base host.
- Calls go to prod while you think you are in dev.

Fix:

- Confirm `VITE_ADMIN_API_BASE` at runtime in the app.
- Confirm the Worker domain you are using.

### 2. Worker code deployed, but DB schema not migrated

Symptom:

- Worker throws SQL errors.
- Listing endpoints return 500.

Fix:

- Run migrations in the correct env.
- Redeploy after migration.

### 3. D1 rows exist, but R2 objects missing

Symptom:

- Listing shows assets.
- Download returns 404.

Fix:

- Copy R2 objects.
- Verify keys match.

### 4. R2 objects exist, but D1 rows missing

Symptom:

- Assets deliver only by direct key calls.
- Listing shows nothing.

Fix:

- Import D1 rows into `assets_metadata_v2`.

## Summary

Promotion in Blackwork is controlled and explicit.

- Code promotion is deploying the same commit to STAGING, then to PROD.
- Data and file promotion is copying R2 objects and D1 rows between environments.
- Use STAGING as the gate.
- Script it to prevent mistakes.
