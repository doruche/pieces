# Pieces

A small, evolving collection of methods for working with capable software
engineering agents. Each piece stands on its own. Start with a decision you
want to improve.

| Question | Piece | Form |
| --- | --- | --- |
| When should an agent tell me what it learned or pause for a decision? | [Delegation and Escalation](pieces/delegation-and-escalation/README.md) | Rule |
| Can a handoff lose work or leave a caller waiting forever? | [Owner-Centered Review](pieces/owner-centered-review/README.md) | Review skill |

## Adoption

Read the piece's README and adapt only what changes a decision in your
setting. Choose the narrowest scope that serves the people involved.

- Use personal instructions for how you want an agent to work with you.
- Use project instructions for obligations shared by contributors.
- Keep specialist perspectives available as skills for relevant tasks.

A `rule.md` supplies standing guidance. A `SKILL.md` supplies a task-specific
method. Files in this library are examples for adoption. You control where
each piece applies and maintain any copy you adopt.

## Maintenance

Ask what a capable agent would do differently with the guidance. Compare
outcomes as capabilities change, including the cost of unnecessary
interruption. Retire guidance that no longer earns its place.

The main branch holds the current recommendations. Git preserves earlier
versions. [AGENTS.md](AGENTS.md) describes how to maintain the library.
