# Blackwork Archive – Cloudflare Architecture (Q&A Guide)

This document explains the Blackwork Archive architecture as a **question & answer guide**.

Each answer has two layers:
- a **technical explanation** (how it actually works)
- a **human-oriented explanation** (what it means in simple terms)

The goal is to make the system understandable even if you are not a Cloudflare expert.

---

## Q: What is Blackwork Archive, technically?

**Technical explanation**

Blackwork Archive is an application built on **Cloudflare Workers** that serves illustrated assets (elements and scenes) to browsers and an Electron app.

It uses:
- **Cloudflare Workers** as the execution and policy layer
- **R2** for file storage (original assets and generated previews)
- **D1** for structured application data (metadata, licenses, users)

The Worker is the only public entry point.

**Human explanation**

Think of Blackwork as a guarded library.

- The books (images) are stored in a warehouse.
- The catalog (what exists, what it is, who can see it) is in a database.
- There is a librarian at the entrance.

That librarian is the Worker. No one can walk into the warehouse directly. Everyone must ask the librarian first.

---

## Q: What is a Cloudflare Worker and what does it do in Blackwork?

**Technical explanation**

A Cloudflare Worker is a **serverless runtime** that executes JavaScript / TypeScript code at the edge.

In Blackwork, the Worker:
- Exposes all APIs
- Enforces access rules (ANON / FREE / PAID / ADMIN)
- Reads and writes metadata
- Fetches original files
- Generates previews
- Decides what a user is allowed to receive

There is no direct access to storage or databases from the client.

**Human explanation**

The Worker is the brain of the system.

It is a small program that wakes up for every request and decides:
- Who is asking?
- What are they allowed to do?
- What version of an asset should they get?

It does not store files itself. It just decides and coordinates.

---

## Q: What is R2 used for?

**Technical explanation**

R2 is **private object storage**.

It stores only binary data:
- Original uploaded assets (SVG, PNG, JPG)
- Generated raster previews
- Generated exports

R2 does not know anything about users, licenses, or permissions.

R2 is never accessed directly by the browser or Electron app.

**Human explanation**

R2 is like a hard drive in a locked room.

It only knows how to store and return files. It does not know:
- who owns a file
- who is allowed to see it
- what the file represents

That knowledge lives elsewhere.

---

## Q: What is stored in D1 and why?

### LICENSE_DB (primary application database)

**Technical explanation**

Despite the name, this is the **main application database**.

It contains:
- Asset catalog and metadata (`assets_metadata_v2`)
- Users and admin identities (`auth_users`)
- License and access data (`licenses`)
- Schema migrations

This database answers questions like:
- What assets exist?
- What type are they?
- What previews are allowed?
- Who can access what?

**Human explanation**

This is the catalog and rulebook.

If R2 is the warehouse, D1 is the index card system that says:
- what each item is
- where it belongs
- who is allowed to see it

Without this database, files would be meaningless blobs.

---

### AUDIT_DB (logging and observability)

**Technical explanation**

AUDIT_DB is used only for:
- Upload logs
- Admin actions
- Debug traces
- Preview rebuild logs

It does not control access and is not part of core logic.

**Human explanation**

This is the notebook where the system writes down what happened.

It is useful for understanding mistakes, debugging issues, and auditing actions, but it does not decide anything.

---

## Q: Why is there a Service Binding called SELF?

**Technical explanation**

The SELF service binding allows the Worker to call itself internally.

This is used for:
- Internal raw asset fetches
- Preview rebuild pipelines
- Admin-only operations

Benefits:
- No public HTTP
- No CORS
- No auth headers
- Faster and safer

**Human explanation**

SELF is like the Worker talking to itself in a private room.

Instead of going out to the internet and coming back in, it stays inside and does things securely and quietly.

---

## Q: How are assets protected from public access?

**Technical explanation**

Assets are protected by design:

1. R2 is private
2. All access goes through the Worker
3. Access rules live in code
4. Internal routes are token-gated

**Human explanation**

There is no secret URL to guess.

Even if someone knows the filename, they cannot get the file unless the Worker explicitly allows it.

The protection is architectural, not accidental.

---

## Q: How does the API fit into this?

**Technical explanation**

The API is the set of HTTP endpoints implemented by the Worker.

It:
- Identifies users
- Checks permissions
- Returns metadata or files

**Human explanation**

The API is how the outside world talks to Blackwork.

Every question, from “who am I?” to “give me this preview”, goes through the API.

---

## Q: How are assets served on demand?

**Technical explanation**

Assets are fetched only when requested:
- metadata first
- previews when visible
- exports when dragged or downloaded

**Human explanation**

Nothing is prepared just in case.

The system waits until a user actually needs something, then prepares exactly that and nothing more.

---

## Q: How does preview generation work?

**Technical explanation**

Previews are generated lazily and cached.

Sizes:
- Elements: 512, 1024
- Scenes: 1024

**Human explanation**

Think of previews as photocopies.

They are made the first time someone asks for them, then reused.

---

## Q: Why is CORS needed in Blackwork?

**Technical explanation**

CORS allows browser JavaScript to read responses from another origin.

**Human explanation**

Browsers are suspicious by default.

CORS is how the Worker says:
“Yes, this website is allowed to read my answers.”

---

## Q: Why disable the R2 Public Development URL?

**Technical explanation**

Because it bypasses the Worker.

**Human explanation**

It would be like leaving the warehouse door open while having a librarian at the front desk.

---

## Q: How are environments isolated?

**Technical explanation**

Each environment has its own bindings.

**Human explanation**

DEV, STAGING, and PROD are separate buildings with the same blueprint.

---

## Glossary

### API (Application Programming Interface)
A controlled way for software to talk to another system.

In Blackwork, the API is the set of HTTP endpoints exposed by the Cloudflare Worker. It is the only official way for the frontend, Electron app, or admin tools to interact with assets, metadata, and access control.

### CORS (Cross-Origin Resource Sharing)
A browser security mechanism that controls whether JavaScript running on one origin (domain) is allowed to read responses from another origin.

In Blackwork, CORS exists so that the frontend application can safely read responses from the Cloudflare Worker API, even though they live on different domains.

### Runtime
The environment where code actually runs.

### Worker
A serverless program that handles requests.

### R2
Object storage for files.

### D1
SQL database for structured data.

### Service Binding
A private connection between Workers.

### Preview
A generated, cached image representation.

### Access Level
The permissions assigned to a user.

---

End of document.

