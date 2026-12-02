# Agents

## Link configuration files
> This is done in the top-level configure script, but if you just want to
> symlink these specifically, run the following commands

```bash
# Ensure the directories are created
mkdir -p ~/.claude/skills
mkdir -p ~/.hermes/skills

# Link my Agents files globally
ln -s "$(pwd)/agents/AGENTS.md" ~/.claude/CLAUDE.md

# Link my skills globally
ln -s "$(pwd)"/agents/skills/* ~/.claude/skills/
ln -s "$(pwd)"/agents/skills/* ~/.hermes/skills/
```

### NOTE about SOUL.md
I am not using Hermes yet, it will be installed on my new machine when it
arrives. The link (`ln -s "$(pwd)/agents/AGENTS.md" ~/.hermes/SOUL.md`) may
not work for a few reasons:

- Hermes may not follow the symlink
- Hermes may setup a default SOUL.md if I install it before linking it
- The contents may interfere with Hermes, so best approach is to let Hermes
  generate one first and add some additions to it if I want.
