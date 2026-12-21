---
name: engineering-practices-review
description: "Review code against the repo's documented coding standards, a Fowler code smell baseline and core engineering practices: separation of concerns, error handling, type safety, DRY, edge cases, design, performance and scalability, security, and integration. Use when the user asks if code is well engineered, meets standards or follows best practices, or asks for a code quality or architecture review of a diff, branch, PR, file, folder or module. Not for checking code against a spec, or for debugging a specific failure."
license: MIT
metadata:
  opencode/slash: "true"
---

# Engineering practices review

Answer one question: does this code meet the repo's standards and good engineering practices, and where does it not?

This is a read-only review. Do not edit files, commit, or change branches. Whether the code matches a spec, test coverage and release readiness are out of scope.

## 1. Pick the target

- The user names a commit, branch or tag: review `git diff --merge-base <ref>` plus untracked files (`git ls-files --others --exclude-standard`).
- The user names files, a folder or a module: review that code as it stands.
- The user names nothing: review uncommitted changes (`git diff HEAD` plus untracked files). If there are none, ask what to review.

If a ref does not resolve or the target is empty, say so and stop. If the target is too large to read carefully, review it in passes, starting with entry points and code that handles untrusted input or writes data. Say what you did not read.

## 2. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list. Also look at `AGENTS.md`, `CLAUDE.md`, style guides and decision records under `docs/`, and linter and type-checker config.

Then read neighbouring code and callers to learn the existing conventions, and work out what the software is (script, prototype, library, production service) so you judge it accordingly.

## 3. Check the documented standards

Report every place the target breaks a documented standard. Cite the file and the rule, and quote the code. These can be hard violations. If no standards are documented, say so.

Two rules apply to the rest of this review:

- **The repo overrides.** Where a documented standard endorses something a smell or check below would flag, suppress it. The exception is a real security hole or data-loss risk: report it and note that the repo rule allows it.
- **Skip what tooling enforces.** Leave out anything a formatter, linter or type checker already catches.

## 4. Match the smell baseline

This baseline applies even when the repo documents nothing. It is adapted from Fowler's _Refactoring_, ch. 3. Each smell reads _what it is_ → _how to fix_.

- **Mysterious Name**: a name that does not reveal what something does or holds. → Rename it; if no honest name comes, the design is murky.
- **Duplicated Code**: the same logic shape in more than one place. → Extract it and call it from both.
- **Feature Envy**: a method that uses another object's data more than its own. → Move it next to that data.
- **Data Clumps**: the same fields or parameters travelling together. → Bundle them into one type.
- **Primitive Obsession**: a primitive or string standing in for a domain concept. → Give the concept a small type.
- **Repeated Switches**: the same `switch` or `if` cascade on the same type in several places. → Use polymorphism, or one shared map.
- **Shotgun Surgery**: one logical change forces edits across many files. → Gather what changes together.
- **Divergent Change**: one module changes for several unrelated reasons. → Split it.
- **Speculative Generality**: abstraction, parameters or hooks with no present need. → Delete or inline them.
- **Message Chains**: long `a.b().c().d()` navigation the caller should not depend on. → Hide it behind one method.
- **Middle Man**: a class or function that mostly delegates onward. → Call the real target directly.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → Use composition.

A smell is always a judgement call, never a hard violation. Label it that way ("possible Feature Envy").

## 5. Run the nine checks

Report each problem once. If a smell already covers it, leave it as a smell unless it also causes a concrete bug, security hole or data loss.

### Code quality

1. **Separation of concerns.** Flag business rules inside route handlers, UI or data-access code. Do not flag a small, readable script or thin handler just because it is not layered.
2. **Error handling.** Flag swallowed errors; broad catches that hide the cause; failures reported as success; external calls with no timeout; multi-step writes that can be left half done; internal details shown to end users. Letting an error reach a central handler is fine.
3. **Type safety.** Use the idioms of the language under review. Flag, when there is no good reason: escape hatches that weaken type checking, unchecked casts and suppressed type errors. Also flag external data used without validation and missing types where the codebase uses them.
4. **DRY without premature abstraction.** Flag a rule written twice where both copies must change together, and abstraction that makes the code harder to follow than the repetition would. Code that looks alike but changes for different reasons is not duplication.
5. **Edge cases.** Consider empty, missing, zero, boundary, duplicate and very large inputs, encodings, time zones, concurrency and retries. Flag only when you can name what triggers it and what goes wrong.

### Architecture

6. **Design.** Flag unclear responsibilities, circular or backwards dependencies and shared mutable state. Say which future change the problem makes harder.
7. **Scalability and performance.** Flag queries or remote calls inside loops; unbounded reads of growing data; quadratic work on growing input; blocking calls in async code; expensive clients or models rebuilt per request. Do not flag micro-optimisations or ask for caching without a realistic load that needs it.
8. **Security.** Flag injection, path traversal, server-side request forgery, unsafe deserialisation, missing authentication or per-object authorisation, and secrets in code or logs. State how untrusted input reaches the code and what an attacker gains. This is not a full security audit or a dependency scan.
9. **Integration.** Flag ignoring an existing helper or convention; a second library for the same job; broken callers, API contracts or stored data; dead code left behind.

## 6. Verify every finding

Check that the problem is not already handled elsewhere (a caller, middleware, a database constraint, a framework default). Each finding needs:

- `file:line` and the relevant code
- the concrete consequence
- a suggested fix
- **kind**: _violation_ (breaks a documented rule or clearly causes harm) or _judgement call_
- **severity**: _critical_ (security hole, data loss, wrong results on realistic input), _important_ (likely to cause bugs or make changes costly), or _minor_

List unconfirmed suspicions under "Needs checking". Do not invent findings: a clean result is a valid result.

## 7. Report

```
## Verdict
<One or two sentences: does the code meet the bar, and what matters most.>

## Repo standards
<Files found, then each breach with its file and rule. Say if none were found or none broken.>

## Nine checks
| Check | Result |
|---|---|
| ...all nine... | Follows / Follows with notes / Does not follow / Not applicable / Not checked |

<Findings, grouped by severity, critical first.>

## Smells
<Each as "possible <name>" with location and fix. Omit if none.>

## Needs checking
<Omit if none.>

## Scope
<What was reviewed, what was not read, and any repo rules that suppressed a finding.>
```

"Does not follow" requires at least one violation. Judgement calls alone give "Follows with notes". "Follows" means no problems found in the code you read, not proof that none exist.
