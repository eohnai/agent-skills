---
name: plan-architecture
description: Use when the user wants to design or revise a project's system architecture, tech stack, component boundaries, or cross-area contracts. Not for splitting areas or listing specs (use plan-project) or planning one feature (use plan-feature).
disable-model-invocation: true
---

# Plan architecture

## Overview

Decide how a project's parts fit together before or while you split it into areas and specs. This skill writes `ARCHITECTURE.md` and records cross-cutting choices in its **Decisions** section. It does not list specs (that is `plan-project`) and it does not write code.

Skip this skill for a small single-area repo whose stack and boundaries are already settled. Use it when a project is greenfield, spans multiple areas or services, or needs a structural change.

## Where it fits

```text
plan-architecture -> plan-project -> plan-feature -> next-task
(system shape)       (areas, specs)  (one feature)   (one task)
```

`ARCHITECTURE.md` states what is true about the system right now, plus dated bullets in its **Decisions** section for project-level trade-offs made before feature specs exist. When a later choice changes the system shape, update `ARCHITECTURE.md` in place so later sessions do not have to rebuild the map from older specs.

## Finding the records

Same rule as `ketchup`: if `./STATUS.md` exists, the records folder is `.`. Else if `./docs/STATUS.md` exists, it is `docs/`. If neither exists, ask whether this is a workspace (records at root) or a single repo (records in `docs/`), and write `ARCHITECTURE.md` there. Do not create `STATUS.md` unless the user asks, because `plan-project` or `checkpoint` sets it up.

## Steps

1. **Read first.** Read `STATUS.md`, `ARCHITECTURE.md`, any area files in `specs/`, and any brief in `notes/`. Inspect the code layout if code already exists. If the codebase is unfamiliar and spans several modules or services, use `how` on it first.
2. **Clarify scope and constraints.** Ask in one message if most of it is clear, or one question per message if it is vague. Cover:
   - What the system must do for v1, and what is out of scope.
   - Real limits: traffic or data size, latency, hosting, budget, offline needs, team size, or stack rules.
   - Outside systems, APIs, or services other teams own.
   - What is already fixed versus what is still open to decide.
3. **Compare structural options.** When the system shape is not obvious (such as monolith versus separate services, sync versus async work, or where data lives), draft two options with different structures rather than minor variations. Give one strength and one cost for each, then wait for the user to pick. Skip this step when one shape is the obvious choice.
4. **Settle boundaries and contracts.** Walk through each major component: what it owns, what data it stores, and how other parts call it (HTTP routes, events, shared packages, auth). Name what is shared and who owns the schema. Label your guesses as guesses and wait for the user to confirm.
5. **Record real decisions.** For every choice between real options (stack, storage, service split, auth model, wire contract), **REQUIRED:** use `record-decision` to add a dated bullet to `ARCHITECTURE.md`'s **Decisions** section with the user's reasoning.
6. **Separate risky unknowns into spikes.** If a choice depends on something nobody has verified yet (a library limit, an external API behavior, a performance target), do not guess and freeze it. List it under **Open spikes** in `ARCHITECTURE.md` with the exact question to answer and a time box. Answer spikes in a throwaway check, write the findings to `notes/<topic>.md`, and record the resulting choice in **Decisions**.
7. **Write or update `ARCHITECTURE.md`** from `references/architecture-template.md`. Edit existing sections in place so every line matches the current system. Keep the whole file under about 150 lines.
8. **Hand off.** Show the components and any open spikes. Suggest running `/plan-project` next to turn components into areas, ordered specs, and milestones, or `/plan-feature` if areas already exist.

## Common mistakes

- Designing every endpoint, table column, or internal class up front. Leave feature details to `plan-feature` once the first tracer bullet runs.
- Splitting components by code layer (frontend, backend, database) when one team owns the whole vertical slice.
- Writing long essays in **Decisions**. Keep each decision to a 1 to 3 line dated bullet in `record-decision` format, and link feature-level decisions to their feature spec.
- Adding dated revision logs or history sections to `ARCHITECTURE.md`. Rewrite sections in place. Git keeps old versions.
- Mixing unverified assumptions into the design instead of listing them as open spikes.

Do not commit. The user commits.
