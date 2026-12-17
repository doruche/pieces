# Owner-Centered Review

Use this perspective when a change raises a question about who may change
state, who takes over after a handoff, or who cleans up after partial failure.
It works on a diff or a bounded subsystem.

Adapt [SKILL.md](SKILL.md) as an optional review skill. Give the reviewer the
behavior to protect and the scope to inspect. For example, ask whether closing
a session releases every pending request, including requests already in flight.

This review can uncover a concrete failure even when tests pass. A clean
review covers only the paths and obligations examined.
