# Roadmap template

Write this as `ROADMAP.md` in the records folder (`.` or `docs/`) when a project has several areas or explicit release targets. Skip this file for a single-area project with no release phases, because `specs/<area>/area.md` already holds its build order.

```markdown
# Roadmap

## M1: MVP demo (target 2026-11-15)
A client can request a trainer and see the booking confirmed end to end.
- `auth/login`
- `booking/scaffold`
- `booking/requests`
- `web/request-form`

## M2: Payments and cancellations (target 2026-12-01)
Sessions charge on completion and either side can cancel.
- `booking/sessions`
- `billing/scaffold`
- `billing/charges`

## Later
- Trainer payouts and tax receipts
- Recurring weekly bookings
```

## Rules

- List each spec by its `<area>/<feature>` ID. Every ID must appear in that area's `specs/<area>/area.md`.
- Put the target date in the heading only when the user gives one.
- Use plain `-` bullets, never `- [ ]` checkboxes. `progress` computes spec status from the specs themselves, so `ROADMAP.md` never tracks done or open counts.
- Put work cut from the current milestones under **Later** so later sessions do not add cut features back.
- Edit milestones in place as scope changes. Delete finished milestones only when the user asks, or keep them short. Git keeps earlier versions.
