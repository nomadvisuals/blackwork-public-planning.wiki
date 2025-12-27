# Blackwork — Project Wiki

This wiki documents the architecture, rules, and long-term direction of the Blackwork project.

Blackwork is a cross-platform system composed of:

- A desktop app (Electron)
- A WordPress / WooCommerce website
- A Cloudflare Worker backend
- A shared identity and licensing system

The goal is to keep the system coherent, enforceable, and future-proof as it expands to iPad and web.

---

## What Blackwork Is

Blackwork is a platform for distributing curated visual assets with:

- Native drag-and-drop from desktop
- Secure, server-enforced asset delivery
- A single user account across app and website
- Paid subscriptions and free access tiers
- Long-term support for collections, favorites, notes, and sync

---

## Core Architectural Principles

These rules apply everywhere:

### Identity Is Centralized

- Supabase Auth is the single login system
- One account works on app and website

### Enforcement Is Server-Side

- Cloudflare Worker decides access
- UI never grants permissions

### Billing Is Decoupled

- Stripe handles subscriptions
- WooCommerce handles products
- Neither defines identity or access

### Assets Are Never Public

- Paid assets are delivered only via the Worker
- Image Policy defines what formats and sizes exist

---

## How to Read This Wiki

This wiki is split into three layers:

### 1. ACT Documents (Authoritative Contracts)

These define what must be true.  
They are the highest authority.

Examples:

- Identity & Authentication
- Access Control & Entitlements
- Paywall & License System
- Image Policy

If code disagrees with an ACT, the ACT wins.

---

### 2. DOC Documents (Principles & Constraints)

These explain why things are designed this way.

Examples:

- Billing & License Principles
- Identity and provider constraints

They prevent architectural drift.

---

### 3. FLOW & GUIDE Documents

These explain how things work in practice.

Examples:

- User sign-in and purchase flow
- Support staff guides
- Diagrams and system maps

They are descriptive, not authoritative.

---

## Key Documents to Start With

If you are new, read these first:

- ACT: Identity & Authentication (Supabase)
- ACT: Access Control & Entitlements
- ACT: Paywall & License System
- BLACKWORK: Account, Sign-In, Purchase Flow

These four explain most of the system.

---

## What This Wiki Is Not

- It is not a task tracker
- It is not a changelog
- It is not a tutorial for end users
- It is not tied to a specific implementation detail

The wiki describes intent and rules, not temporary or experimental code.

---

## How to Contribute

When adding or changing documentation:

- Prefer clarity over completeness
- Avoid duplicating rules across documents
- Update ACTs only when behavior must change
- Keep flows and guides simple and readable

If something feels unclear, it probably belongs in the wiki.

---

## Project Status

Blackwork is under active development.

The desktop app and backend are the current focus.  
iPad and web are planned and already accounted for in the architecture.
