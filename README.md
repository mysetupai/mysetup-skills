# MySetup skills

Official skills and the connection for [mysetup.ai](https://mysetup.ai). MySetup keeps your agent skills the same everywhere you work, and is a community for sharing how people work with AI.

## Install

In Claude Code, run:

```
/plugin marketplace add mysetupai/mysetup-skills
/plugin install mysetup@mysetup-skills
```

In any other agent that reads Agent Skills, copy the folders in `plugins/mysetup/skills/` into its skills folder, then connect the agent at [mysetup.ai/connect](https://mysetup.ai/connect).

## What is here

- `plugins/mysetup/skills/update-my-setup`: keeps your setup page current by saving a private draft for you to review.
- `plugins/mysetup/skills/compare-setup`: compares someone else's public setup with how you work.
- `plugins/mysetup/.mcp.json` and `plugins/mysetup/mcp.json`: the connection to `https://mysetup.ai/mcp`, in the two file names different agents read. In agents that support Skills over MCP, it also serves the skills in your library and the groups you follow.

Saving never publishes. Your page changes only after you have reviewed the exact version.

More in the [plugin README](plugins/mysetup/README.md). Every tool, permission, error and limit is in [the connection reference](docs/connection.md).

## Licence

MIT. See [LICENSE](LICENSE).
