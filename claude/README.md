# Agents

## Link configuration files
> This is done in the top-level configure script, but if you just want to
> symlink these specifically, run the following commands

**NOTE** Below is the setup for my work computer using claude.

```bash
# Ensure the directories are created
mkdir -p ~/.claude/skills

# Link my Agents files globally
ln -s "$(pwd)/claude/AGENTS.md" ~/.claude/CLAUDE.md

# Link my skills globally
ln -s "$(pwd)"/claude/skills/* ~/.claude/skills/
```

## Skills not fully configured and should be used with caution
- `no-comment`
