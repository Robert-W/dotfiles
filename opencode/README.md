# OpenCode

## Link configuration files
These are omitted by the top level configure script and must be run manually
from the repository root.

```bash
# Ensure the directories are created
mkdir -p ~/.config/opencode

# Link all the configuration files
ln -s "$(pwd)/opencode/AGENTS.md" ~/.config/opencode/AGENTS.md
ln -s "$(pwd)/opencode/opencode.json" ~/.config/opencode/opencode.json
ln -s "$(pwd)/opencode/cli.json" ~/.config/opencode/cli.json
```

## Skills with incomplete configuration
- `no-comments`
