# Multiplayer game skills

Agent skills for making browser games online multiplayer. They work with Claude Code, Codex, Cursor, and any agent that reads `SKILL.md`.

| Skill | What it does |
|---|---|
| [`build-multiplayer-web-games`](skills/build-multiplayer-web-games/SKILL.md) | Makes a browser or Three.js game multiplayer with no server to write. Covers who owns each piece of state, sending on a tick, interpolation, prediction, server-authoritative rules, reconnects, and testing as two players. |

## Install

```sh
npx skills add multiplayeragent/multiplayer-game-skills
```

Or copy `skills/build-multiplayer-web-games/` into `~/.claude/skills/` (Claude Code) or your agent's skills folder.

Then ask your agent: "make this game multiplayer so a friend can join from a link."

## Backend

The skills use [Multiplayer Agent](https://multiplayeragent.com), a hosted multiplayer backend for browser games: one script tag and a publishable key, with no server to write or deploy. Connecting its MCP server needs no signup, so the agent can build the game and hand you a share link in one session. The advice on state ownership, interpolation and prediction applies to any backend.

## License

MIT
