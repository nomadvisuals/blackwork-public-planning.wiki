# Blackwork Archive – Cloudflare Data & Runtime Architecture

This document explains how data, storage, and runtime execution are structured in **Blackwork Archive**, and how Cloudflare Workers, R2, and D1 work together to serve assets and generate previews.

The goal is clarity: what lives where, why it lives there, and how requests flow through the system.

---

## 1. High-level overview

Blackwork Archive is built on **Cloudflare Workers** as the execution layer, with:

- **R2** for file storage (original assets and generated previews)
- **D1** for structured application data (metadata, licenses, users)
- **Service bindings** for secure internal calls

The Worker is the single authority that:
- Receives all HTTP requests
- Applies access rules
- Reads and writes metadata
- Fetches or generates files
- Serves responses to browser, Electron, or admin tools

There is no direct public access to R2 or D1. Everything goes through the Worker.

---

## 2. What a Cloudflare Worker is

A **Cloudflare Worker** is a serverless runtime that executes JavaScript / TypeScript at the edge.

In Blackwork it acts as:

- API server
- Asset gateway
- Preview generator
- Access control layer

Key properties:

- Stateless execution
- No filesystem
- No direct global access to Cloudflare resources
- Everything is injected via **bindings**

Each environment (DEV, STAGING, PROD) runs the same code, but with different bindings.

---

## 3. R2 – ASSETS_BUCKET (file storage)

### What R2 stores

R2 stores **all binary files**:

- Original uploaded assets
  - SVG
  - PNG
  - JPG
- Generated raster previews
- Generated exports

R2 is the **source of truth for bytes**, not for structure or meaning.

### Folder conventions

Blackwork uses logical prefixes:

- `assets/elements/...`
- `assets/scenes/...`
- `previews/elements/{size}/...`
- `previews/scenes/{size}/...`

R2 does not enforce folders. These are naming conventions managed by the Worker.

### How R2 is accessed

R2 is never accessed directly by the client.

All access goes through the Worker using:

```
env.ASSETS_BUCKET
```

Operations include:

- `get()` – read originals or previews
- `put()` – write generated previews
- `head()` – existence checks
- `delete()` – admin cleanup

---

## 4. D1 – LICENSE_DB (primary application database)

Despite the name, **LICENSE_DB is the main application database**.

It contains both **access control data** and **asset catalog data**.

### Tables inside LICENSE_DB

From the current schema:

- `assets_metadata_v2`
  - Canonical asset index
  - Asset key
  - Type (element / scene)
  - Original dimensions
  - Format
  - Tags, category, source
  - Metadata JSON

- `auth_users`
  - Users
  - Admin identities

- `licenses`
  - License records
  - Access tiers

- `d1_migrations`
  - Schema versioning

- `sqlite_sequence`
  - Internal SQLite bookkeeping

This database answers questions like:

- What assets exist?
- What type are they?
- What previews are allowed?
- Who can access what?

### Why metadata is not in R2

R2 is object storage. It cannot:

- Run queries
- Filter
- Sort
- Join

D1 provides:

- Search
- Listing
- Pagination
- Filters
- Integrity

**An asset only really exists if it exists in both R2 and D1.**

---

## 5. D1 – AUDIT_DB (audit and logging)

AUDIT_DB is used for **observability**, not core logic.

Typical contents:

- Upload logs
- Admin actions
- Preview rebuild traces
- Debug events

This DB can be shared across environments because:

- It does not control access
- It does not define assets
- It is append-only and informational

---

## 6. Service binding – SELF

The **SELF service binding** allows the Worker to call itself internally.

```
env.SELF.fetch(...)
```

This is used for:

- Internal raw asset fetches
- Preview rebuild pipelines
- Admin operations

Benefits:

- No public HTTP
- No CORS
- No auth headers
- Faster
- Safer

This is critical for preview rebuild and internal asset access.

---

## 7. How assets are served

### Public asset access

When a client requests an asset:

1. Request hits the Worker
2. Worker checks access level (ANON / FREE / PAID)
3. Worker checks metadata in D1
4. Worker decides what representation is allowed
5. Worker fetches from R2
6. Worker returns the response

Clients never receive direct R2 URLs.

---

## 8. Preview generation model (Image Policy)

### No eager generation

Previews are **not generated on upload**.

Upload only stores:

- Original file in R2
- Metadata record in D1

### Lazy generation

Previews are generated when:

- A preview is requested for the first time
- An admin explicitly calls `rebuild-previews`

### Generation flow

1. Worker receives preview request
2. Worker checks if preview exists in R2
3. If yes → return it
4. If no:
   - Fetch original from R2 (internal route)
   - Rasterize according to policy
   - Store preview in R2
   - Return preview

### Size policy

Current policy:

- Elements: 512, 1024
- Scenes: 1024

This policy is enforced by the Worker.

---

## 9. Why this architecture works

- Strong separation of concerns
- No direct storage exposure
- Environment isolation
- Deterministic preview generation
- Full control over access and formats

The Worker is the brain.
R2 is the disk.
D1 is the memory.

---

## 10. Environment isolation

Each environment has:

- Its own Worker deployment
- Its own R2 bucket
- Its own LICENSE_DB
- Its own secrets

Same code. Different bindings.

This allows safe testing, rebuilds, and destructive operations without risk to production.

---

## 11. Summary

- Cloudflare Worker = execution and policy layer
- R2 = binary storage
- LICENSE_DB = primary application database (metadata + access)
- AUDIT_DB = logging
- SELF binding = secure internal calls

Blackwork’s asset system only works because these parts are designed to work together.


<img width="8865" height="8857" alt="Blackwork App Environments-2026-01-04-083955" src="https://github.com/user-attachments/assets/4206a1d3-836b-4d01-8e1b-5ca23a0bde60" />
