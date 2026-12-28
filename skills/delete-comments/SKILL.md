---

name: delete-comments
description: "Review every code comment in a codebase or section of code, categorise it as tautology, excuse, stale or decision record, then delete, track or document it. Use when the user wants to remove code comments, audit comment quality, or repeat a comment cleanup."
license: MIT
---

# Delete comments

Take a look at every code comment in the codebase or section of code the user names. If nothing is named, ask which codebase or section to review.

Categorise each comment as:

- Tautology: simply repeats what is already visible from the code
- Excuse: many comments allow the agent to get away with a hacky implementation, which then gets propagated through the code
- Stale: references code or implementation information that is no longer relevant
- Decision Record: documents an important, non-obvious decision about the code

For each comment, take this action:

- Tautology/Stale: delete the comment
- Excuse: delete the comment and file an issue to fix the hacky implementation
- Decision Record: move it into an ADR. Follow the repository's existing ADR folder, naming and template. If the repository has no ADR setup, create `docs/adr/` and add a numbered file such as `0001-short-title.md` covering context, decision and consequences.

Once this is done:

- Create a lint rule banning comments for the codebase or section of code.
- If some comments remain, take a ratchet approach: establish a baseline of the remaining comments so no new comments can be added, and remove the baseline over time. If all comments were deleted, enforce the ban with no exceptions.
- Report how many lines of code were shed by deleting comments. If any comments remain, also estimate how many additional lines deleting them would shed.
