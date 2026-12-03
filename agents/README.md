# Agents

## Link configuration files
> This is done in the top-level configure script, but if you just want to
> symlink these specifically, run the following commands

**NOTE** Below is the setup for my work computer using claude.

```bash
# Ensure the directories are created
mkdir -p ~/.claude/skills

# Link my Agents files globally
ln -s "$(pwd)/agents/AGENTS.md" ~/.claude/CLAUDE.md

# Link my skills globally
ln -s "$(pwd)"/agents/skills/* ~/.claude/skills/
```

## Skills not fully configured and should be used with caution
- `no-comment`

## Hermes Integration
My personal computer will be using Hermes more than likely. So the AGENTS.md
file will more than likely be split up, and placed into the `~/.hermes/SOUL.md`
file and project local settings. The skills can be loaded by creating a
`~/.hermes/config.yaml` and adding a `skills.external_dirs` configuration
pointing to the skills here. Eventually, `personal` will contain home computer
configurations only and `work` will contain work specific config.
