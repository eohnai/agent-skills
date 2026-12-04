---
name: record-decision
description: Use when a project choice or open trade-off belongs in a feature spec’s Decisions section, or when the user asks to record what was chosen and why.
---

# Record Decision

Record a choice in the **Decisions** section of the feature spec that motivated it. Add the section when the spec has its first decision. If another spec depends on the choice, link from that spec to the original spec's **Decisions** section. The rationale stays with the feature even when the choice applies across areas.

If the spec is being drafted, include the decision in that draft. If you can't identify which feature the decision belongs to, ask the user which spec should hold it.

## What to write

Use a dated bullet of one to three lines. State what was chosen, which alternative was genuinely considered, and what tipped the choice. Use the reasoning given by the user or in the conversation. Ask if the reason is missing and mark any inference with `^[inferred]`.

```markdown
- **Store request expiry as a timestamp.** We need to list requests that expire soon. A Redis TTL only lets us check a known key. (2026-10-20)
```

- For an unresolved choice, write `**Open:** <question>` in **Decisions** and add a task in the same spec to settle it.
- When an accepted choice changes, add the new decision and mark the old bullet `(replaced YYYY-MM-DD)` so readers can tell which applies.
- Plans and checks go under **Tasks**. Small implementation choices made without asking go under **My calls**.

Do not commit; the user commits.
