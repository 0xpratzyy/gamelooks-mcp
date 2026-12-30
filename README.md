# Gamelooks MCP

Real game references and tested Three.js effects for AI coding agents.

Your agent can look up how 6,012 published games handle interface, characters, maps, light and color, then build with 64 tested effects. Describe a problem in plain words, such as "the feet slide on the ground", and it names the technique and gives the fix.

This repository holds the setup notes and the skill file. The server is hosted, and its source is not public.

- Endpoint: `https://gamelooks.dev/mcp` (streamable HTTP)
- Sign-in: OAuth, no API key to copy
- Price: a free account can search. Pro opens the rest, see https://gamelooks.dev/pricing
- Setup for every app: https://gamelooks.dev/connect

## Add it

Claude Code:

```
claude mcp add --transport http gamelooks https://gamelooks.dev/mcp
```

Then type `/mcp`, pick gamelooks and choose Authenticate.

Codex:

```
codex mcp add gamelooks --url https://gamelooks.dev/mcp
codex mcp login gamelooks
```

Cursor, in `.cursor/mcp.json`:

```json
{ "mcpServers": { "gamelooks": { "url": "https://gamelooks.dev/mcp" } } }
```

The skill, which tells an agent which tool to use when:

```
npx skills add 0xpratzyy/gamelooks-mcp
```

## Tools

| Tool | What it does |
|---|---|
| `get_skill` | The working method on one page. Works without an account. |
| `diagnose` | Turns "it looks flat" into the problem, its cause and the fix |
| `search_effects` | Finds an effect by name or by how it looks |
| `see_effect` | The same scene without and with the effect |
| `get_effect` | Steps, Three.js code, tuned numbers and a check |
| `get_look` | Ordered recipes for a whole look |
| `plan_effects` | Build order and frame cost for several effects |
| `study_game` | One game taken apart, part by part |
| `find_games` | Games by art style, mood, place, light and play |
| `find_pictures` | Close-ups from real games by what is in them |
| `find_screens` | One kind of screen across many games |
| `see_pictures` | Up to four pictures of one game |
| `rebuild_look` | Layout, colors, camera and fonts as numbers |
| `real_examples` | Games, sites and demos that show an effect |
| `get_kit` | A complete original art set for one kind of game |

Game pictures belong to their owners and are shown from their own stores.

## License

The files in this repository are under the [MIT license](LICENSE). It does not cover the hosted server, the Gamelooks library or the game pictures.
