# agent-setup-personal

Personal skills, scripts and settings for the AI agent tools; kept out of the shared `agent-setup` repo.

Kept in [agent-setup](https://github.com/leon-hemme/agent-setup) as the submodule `layers/personal`. Set up on a new machine:

```sh
git clone --recurse-submodules <agent-setup URL> ~/agent-setup
~/agent-setup/install
```

Same layout as `agent-setup`: `rules/` (instructions, `<name>.instructions.md`), `skills/`, `scripts/`, `claude/hooks/`, `claude/agents/`, `claude/settings.json` (merged into Claude Code's settings), `mcp/servers.json`. `~/agent-setup/install` installs them from `~/agent-setup/layers/personal`. After `git pull` or an edit to `claude/settings.json`, run `~/agent-setup/install` again.
