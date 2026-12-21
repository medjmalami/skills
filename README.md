# Engineering Practices Review skill

An agent skill that reviews code against a repo's documented coding standards, a Fowler code-smell baseline and core engineering practices, and reports concrete findings with file:line, consequences, fixes and severity.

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

Ask your agent to review a branch, PR, diff, file, folder or module against engineering practices, or invoke it by name (`@engineering-practices-review` in OpenCode).

## License

MIT
