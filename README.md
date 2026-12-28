# Skills

Agent skills for reviewing and improving code.

## Engineering Practices Review

An agent skill that finds strategic design improvements that make code easier to understand and change: shallow modules, complexity pushed up to callers, leaked design decisions and vague names. It reports ranked improvements with concrete scenarios, proposed changes and effort, plus a table of naming fixes.

## Delete Comments

An agent skill from Matt Pocock that reviews every code comment in a codebase or section of code and categorises each one as tautology, excuse, stale or decision record. It deletes tautologies and stale comments, files issues for excuses, moves decision records into ADRs, adds a ratchet lint rule banning comments, creates a `/delete-comment` skill for repeat use and estimates how many lines of code deleting all comments would shed.

## Install

Using the [skills](https://skills.sh) CLI:

```bash
# Install all skills globally for all detected agents
npx skills add medjmalami/skills -g

# Or install a specific skill
npx skills add medjmalami/skills --skill engineering-practices-review -g
npx skills add medjmalami/skills --skill delete-comments -g

# Or install for a specific agent
npx skills add medjmalami/skills --skill engineering-practices-review -g -a opencode
```

Or copy the skill folders into your agent's skills directory:

```bash
git clone https://github.com/medjmalami/skills.git /tmp/skills
mkdir -p ~/.agents/skills
cp -r /tmp/skills/skills/engineering-practices-review ~/.agents/skills/
cp -r /tmp/skills/skills/delete-comments ~/.agents/skills/
```

Project-level install works the same way under `.agents/skills/` (or `.opencode/skills/`).

## Use

For Engineering Practices Review, ask your agent whether a file, folder, module, branch or diff is well designed or too complex, or ask for refactoring opportunities. You can also invoke the skill by name (`engineering-practices-review`).

For Delete Comments, ask your agent to review and delete comments in a codebase or section of code, or invoke the skill by name (`delete-comments`).

## License

MIT
