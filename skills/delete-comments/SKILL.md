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
- Decision Record: move it into an ADR

Once this is done:

- Create a lint rule banning comments for the codebase or section of code
- Take a ratchet approach, assuming not all comments will be deleted this PR
- Estimate for me how many lines of code we'll shed by deleting all comments
