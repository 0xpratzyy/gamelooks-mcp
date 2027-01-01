# Gamelooks MCP

An MCP server that gives a coding agent visual references from real games, and tested Three.js code to get there.

Ask Claude Code, Codex or Cursor for a game and it often comes back flat: gray light, default shapes, a menu that looks like a website. The agent has nothing real to look at. With Gamelooks it can look up how 6,012 published games handle interface, characters, maps, light and color, name what looks wrong in yours, and build the fix from 64 Three.js effects.

- Endpoint: `https://gamelooks.dev/mcp` (streamable HTTP)
- Sign-in: OAuth, no API key to copy
- Price: with a free account your agent can search and ask what looks wrong. The tools marked Pro below need a paid plan, see https://gamelooks.dev/pricing. On the website, 300 games, 16 effects and one art kit are open without an account
- Setup for every app: https://gamelooks.dev/connect

This repository holds the setup notes and the skill file. The server is hosted, and its source is not public.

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

## Questions it answers

None of these pages needs an account. The ones called "the fix" have the cause, one paragraph you can paste to any agent, and a way to prove it worked.

**Why does my Three.js game look flat?** Light comes equally from everywhere. Lower the ambient light, choose one key light with a clear direction, and add a rim light. [The fix](https://gamelooks.dev/fixes/game-looks-flat)

**How do I stop a character's feet from sliding?** The walk animation and the speed don't belong together. Move the animation forward by the distance really covered, not by time, then hold each planted foot until it lifts. [The fix](https://gamelooks.dev/fixes/feet-slide-on-the-ground)

**How do I make hits feel powerful?** Freeze both for about 70 ms on contact, flash the target, shake the camera a little, and apply the knockback after the freeze. [The fix](https://gamelooks.dev/fixes/hits-feel-weak)

**How do I give an AI coding agent visual references from real games?** Pictures with notes that say what to look at, and numbers it can check. It also works by hand, without Gamelooks. [The guide](https://gamelooks.dev/blog/game-references-for-claude-code-and-cursor)

**How do real games design a HUD, a shop or an inventory?** [Game UI, by kind of screen](https://gamelooks.dev/game-ui)

More: [all 35 problems](https://gamelooks.dev/fixes) and [all 64 effects, before and after](https://gamelooks.dev/effects).

## How it compares

These pages also say when to pick the other one.

- [OpenGame, Gamefeelings and GamRef](https://gamelooks.dev/compare/game-reference-mcp-servers), other MCP servers with game references
- [Game UI Database](https://gamelooks.dev/compare/game-ui-database)
- [Interface In Game](https://gamelooks.dev/compare/interface-in-game)
- [Mobbin](https://gamelooks.dev/compare/mobbin)
- [AI art generators such as PixelLab and Meshy](https://gamelooks.dev/compare/ai-art-generators)

## Tools

| Tool | What it does |
|---|---|
| `get_skill` | The working method on one page. Does not count towards the daily limit |
| `diagnose` | Turns "it looks flat" into the problem, its cause and the fix |
| `search_effects` | Finds an effect by name or by how it looks |
| `see_effect` (Pro) | The same scene without and with the effect |
| `get_effect` (Pro) | Steps, Three.js code, tuned numbers and a check |
| `get_look` (Pro) | Ordered recipes for a whole look |
| `plan_effects` (Pro) | Build order and frame cost for several effects |
| `study_game` (Pro) | One game taken apart, part by part |
| `find_games` | Games by art style, mood, place, light and play |
| `find_pictures` | Close-ups from real games by what is in them |
| `find_screens` | One kind of screen across many games |
| `see_pictures` (Pro) | Up to four pictures of one game |
| `rebuild_look` (Pro) | Layout, colors, camera and fonts as numbers |
| `real_examples` | Games, sites and demos that show an effect |
| `get_kit` (Pro) | A complete original art set for one kind of game |

Game pictures belong to their owners and are shown from their own stores.

## License

The files in this repository are under the [MIT license](LICENSE). It does not cover the hosted server, the Gamelooks library or the game pictures.
