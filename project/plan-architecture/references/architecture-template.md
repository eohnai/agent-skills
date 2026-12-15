# Architecture template

Write this as `ARCHITECTURE.md` in the records folder (`.` or `docs/`). Keep the whole file under about 150 lines. Every line must be true today.

````markdown
# Architecture

## Context and constraints
2 to 4 sentences: what the system does for v1, who uses it, and what is out of scope.
- Constraint 1 (hosting, scale, latency, team, or required stack)
- Constraint 2

## System map
```text
Client (Next.js) --HTTPS--> API (Node) --SQL--> Postgres
                                |
                                +--> Worker (BullMQ) --> External API
```

## Components and data ownership
| Component | Owns | Data store | Maps to area |
|---|---|---|---|
| `booking` | Requests, trainer answers, sessions | `requests`, `sessions` tables | `specs/booking/` |
| `billing` | Charges, payouts, invoices | `charges` table | `specs/billing/` |

## Boundaries and contracts
- **Client to API:** REST JSON over HTTPS, session cookie auth.
- **`booking` to `billing`:** `booking` emits `session.ended` with `{ sessionId, clientId, amountCents }`. `billing` owns retries and idempotency.
- **External systems:** Stripe for card charges (see `notes/stripe.md`).

## Stack and runtime
- Runtime and language: TypeScript on Node 22
- Database: Postgres 16 with Drizzle ORM
- Hosting and CI: Fly.io, GitHub Actions

## Cross-cutting rules
- Every write endpoint takes an idempotency key.
- Components never query another component's tables directly.

## Decisions
- **Use a modular monolith with one Postgres database.** Two engineers own both areas, and separate services add deploy and network overhead without independent scaling needs. (2026-10-20)

## Open spikes
- **Webhook latency:** Verify whether Stripe test webhooks arrive within 2 seconds on Fly.io (1 hour time box, blocks `billing/webhooks`).
````

## Sections

- **Context and constraints:** short product anchor so the architecture makes sense on its own. Link any external brief in `notes/` instead of copying it.
- **System map:** one small ASCII or Mermaid diagram showing how runtime pieces talk.
- **Components and data ownership:** one row per component this project builds. Every table or store has one owner. The last column links each component to its `specs/<area>/` folder once `plan-project` creates it.
- **Boundaries and contracts:** how components and external systems talk (protocol, auth, event or API shape, ownership of retries).
- **Stack and runtime:** chosen languages, frameworks, stores, and deploy targets.
- **Cross-cutting rules:** invariants every area and feature spec must follow (auth, error shape, logging, schema rules). Drop the section if there are none.
- **Decisions:** dated 1 to 3 line bullets (per `record-decision`) for project-level architecture trade-offs made before feature specs exist, or links to a feature spec's **Decisions** section when a feature changed the architecture. Drop the section if there are none.
- **Open spikes:** unverified technical questions to answer before a spec starts. Remove each item once answered, record the result in `notes/<topic>.md` and **Decisions**, and drop the section when empty.

## What stays out of ARCHITECTURE.md

- Feature specs, task lists, and build order (those belong in `specs/<area>/area.md` and `specs/<area>/<feature>.md`).
- Feature-level decisions (those stay in the motivating feature spec's **Decisions** section).
- Dated sections or changelog entries. Edit sections in place. Git keeps history.
