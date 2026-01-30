# Go + .NET gRPC Finance Stack — Architecture Overview

## Purpose of This Document

This README is **not** a setup guide.

It exists to explain **why** this architecture was chosen, **how** the pieces fit together, and **what kind of system this can evolve into**. It is written for:

- Engineers
- Architects
- Curious engineers thinking beyond CRUD
- Anyone evaluating trade‑offs, not tutorials

The implementation details live elsewhere. This document explains the *thinking*.

---

## High‑Level Goal

Build a **financial platform foundation** that is:

- Performant on hot paths
- Safe and explicit in domain logic
- Language‑agnostic at boundaries
- Docker‑native
- Ready for automation, AI, and orchestration

Without prematurely over‑engineering.

---

## Architecture at a Glance

```
┌─────────────┐
│  Frontend   │  (Next.js 16, TypeScript ,App Router, shadcn, LLM)
└──────┬──────┘
       │ REST
┌──────▼──────┐
│ Go Gateway  │  (Fast I/O, routing, aggregation)
└──────┬──────┘
       │ gRPC (internal)
┌──────▼────────────┐
│ .NET Domain Core  │  (Business rules, invariants)
└──────┬────────────┘
       │ EF Core
┌──────▼──────┐
│ SQLite / DB │  (Persistent state)
└─────────────┘
       │ Build & Housing
┌──────▼──────┐
│ Docker      │  (Works everywhere)
└─────────────┘
```

---

## Why Split Go and .NET?

This is **intentional**, not accidental.

### Go is used for:

- Hot paths
- Network I/O
- REST exposure
- Request fan‑out / aggregation
- Acting as a *boundary layer*

Go is extremely good at:
- Low‑latency networking
- Predictable memory behavior
- Simple concurrency

We do **not** put business rules here.

---

### .NET is used for:

- Domain logic
- Business invariants
- Transactions
- Persistence
- Modeling financial rules

.NET excels at:
- Rich type systems
- Mature ORM tooling
- Complex domain modeling
- Long‑term maintainability

The domain service is **not optimized for raw throughput** — it is optimized for **correctness**.

---

## Why gRPC Between Services?

We deliberately avoid REST internally.

### Benefits:

- Strong contracts (proto files)
- Compile‑time safety
- Explicit schemas
- Language neutrality
- Faster than JSON over HTTP

The proto file is the **source of truth**.

If the proto is wrong, the system is wrong.

---

## Why REST Externally?

Because:

- Browsers
- Tools
- Simplicity
- Debuggability

REST is a **presentation protocol** here.

It is not the core of the system.

---

## Docker‑First, Not Docker‑Later

Every component is container‑friendly by design:

- Absolute paths
- Explicit volumes
- No reliance on local filesystem quirks
- No environment‑specific hacks

SQLite is used **deliberately** at this stage:

- Zero infrastructure cost
- Perfect for local / early deployments
- Easy to migrate to Postgres later

The persistence layer is isolated enough to swap.

---

## Database Philosophy

This is *not* an anemic CRUD database.

The database stores:

- Users
- Accounts
- Transactions
- Preferences

But:

- Rules live in code
- Invariants live in domain services
- The DB is not trusted to enforce business logic

This keeps the system adaptable.

---

## Why Not a Single .NET App?

You *could* build this as one monolith.

But this architecture optimizes for:

- Future scale
- Team boundaries
- Language strengths
- Replaceability

If Go is replaced later → domain survives
If .NET is replaced later → gateway survives

That is a **senior‑level trade‑off**.

---

## Where Automation and AI Fit (Future)

This architecture intentionally leaves room for:

- n8n workflows
- MCP agents
- Local LLMs (Ollama)
- Scheduled financial analysis
- Auto‑investment rules

These systems will:

- Call the same REST APIs
- Or call gRPC directly
- Never bypass domain rules

AI is a **client**, not the authority.

---

## What This Can Become

This foundation can evolve into:

- Personal finance manager
- Automated savings engine
- Investment recommendation system
- Banking simulator
- Financial AI assistant

Without rewriting the core.

---

## Engineering Principles Followed

- Clear boundaries
- Explicit contracts
- Boring technology choices
- Performance where it matters
- Correctness over cleverness

This is not a demo architecture.

It is a **long‑term system skeleton**.

---

## Final Note

If you understand *why* this architecture exists,

then you already understand how to extend it.

That is the point.

## Prototype

Working Prototype on the way.

![Prototype](screenshots/go-net-prototype.png)

![Prototype Test](screenshots/go-net-prototype-test.png)
