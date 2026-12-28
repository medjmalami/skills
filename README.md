# Engineering Practices Review skill

An agent skill that finds strategic design improvements that make code easier to understand and change: shallow modules, complexity pushed up to callers, leaked design decisions, comments that repeat the code and vague names. It reports ranked improvements with concrete scenarios, proposed changes and effort, plus a table of comment and naming fixes.

## Install

Using the [skills](https://skills.sh) CLI:

```bash
# Install globally for all detected agents
npx skills add medjmalami/skills --skill engineering-practices-review -g

# Or install for a specific agent
npx skills add medjmalami/skills --skill engineering-practices-review -g -a opencode
```

Or copy the skill folder into your agent's skills directory:

```bash
git clone https://github.com/medjmalami/skills.git /tmp/skills
mkdir -p ~/.agents/skills
cp -r /tmp/skills/skills/engineering-practices-review ~/.agents/skills/
```

Project-level install works the same way under `.agents/skills/` (or `.opencode/skills/`).

## Use

Ask your agent whether a file, folder, module, branch or diff is well designed or too complex, or ask for refactoring opportunities. You can also invoke the skill by name (`engineering-practices-review`).

## License

MIT
