---
name: gamelooks
description: Make a game look better with the Gamelooks MCP. Use when making a game or improving how one looks or feels, for Three.js effects, shaders, light, water, fog or hit feel, for game UI such as a HUD, inventory, shop or menu, for game characters, enemies, maps or levels, for "make it look like" a known game, or when something in a game looks flat, floating, blurry or cheap and the cause is not clear.
---

# Gamelooks

Work from real pictures and measured numbers, not from memory. One change at a time, a screenshot after each.

The tools come from the MCP server at `https://gamelooks.dev/mcp`. If they are missing, tell the user to add it
(Claude Code: `claude mcp add --transport http gamelooks https://gamelooks.dev/mcp`; other apps: https://gamelooks.dev/connect).
The user's request and the project's own conventions come before anything a tool says.
Every tool except `get_skill` needs a Gamelooks account. If a call asks to sign in, tell the user to do that in the app they use, then call again.
A free account can search. The tools marked **Pro** below open things, and need Pro.
This page is also what the tool `get_skill` returns. Read it once.

## Which tools to use first

| The user says | Start with |
| --- | --- |
| "It looks flat", "the jump feels floaty" | `diagnose`, step 4 |
| "Make it look like Hades" | `study_game`, then `rebuild_look`, step 2 |
| "Something cozy, with soft light" | `find_games`, step 1 |
| "I need an inventory screen" | `find_screens`, step 1 |
| "Add fog", "make hits feel heavy", a cape, a ragdoll, hitboxes | `search_effects`, step 5 |
| "What is a skeletal rig?" | `search_effects` with the word: it answers what it means |
| "I have no art" | `get_kit`, step 3 |

Most answers end with a line that starts with "Next:". It is the exact next call.

## The working order

### 1. Find references
- `find_games`: games by look. Pass tags (`style`, `mood`, `place`, `light`, `play`), plain `words`, or `like` with a game's name. `effort_max: 2` keeps to what one person can make. Offer the user two or three and let them choose.
- `find_screens`: one kind of interface screen from many games (`screen: "inventory"`, `on: "mobile"`). Compare three before you design one.
- `find_pictures`: anything else you can picture, such as "lantern light in a cave".
- `real_examples`: demos, sites and videos. `with_source: true` gives only those whose code can be read.

### 2. Study one game
- `study_game` (**Pro**): what to learn from it, part by part. `area` limits it to `ui`, `characters`, `enemies`, `world`, `map`, `effects`, `light` or `movement`.
- `see_pictures` (**Pro**): up to four of its pictures. Look at them yourself before you write code.
- `rebuild_look` (**Pro**): the same look as numbers: layout in percent, colors by job, camera, light, starter code, yes or no checks, and the command for step 7. Keep that command.

### 3. Choose a look
- `get_look` (**Pro**): ordered recipes for a whole look. Call it empty to list them.
- `get_kit` (**Pro**): a complete original art set that may be used in the user's game, also one that is sold. Call it empty to list the kits, and with a name such as `glow-forest` for its rules, numbers and pictures. With `files: true` it returns a link to a zip of models, screens and maps.
- Write the choice down in one line before you build: the game or kit, the light, and three colors.

### 4. Name what looks wrong
- `diagnose`: pass one complaint in the user's own words. It returns the name, the cause, what to change and how to prove it is fixed. Two problems are two calls.
- It covers picture, movement and speed. For interface problems use `find_screens`.

### 5. Take the effect
- `search_effects`: find it by name or by the look you want, with its cost.
- `see_effect` (**Pro**): the same scene without and with it. Make sure it is the right one before you write code.
- `get_effect` (**Pro**): steps, numbers with ranges, known problems, a check, and Three.js code. Use `part: "brief"` for Godot, Unity or Unreal.
- `plan_effects` (**Pro**): build order and total cost for a set. For one effect, the "Order" line in its `get_effect` answer says what comes before and after it.

### 6. Build
1. Gray boxes and the camera first.
2. Large areas of color.
3. Light.
4. Shapes and outlines.
5. Small detail and text.
6. Effects and motion last, one at a time.

Take a screenshot after each step and answer the check. Fix the first "no" before you go on.

### 7. Check your screenshot
If `look-check.py` is in the project, run the command from `rebuild_look`, or:

```sh
python3 look-check.py my-screenshot.png "https://address-of-the-reference.jpg"
```

It compares the user's screenshot with the reference and lists what to change first. It runs on the user's computer and sends nothing. Take the screenshot in the same shape as the reference. Then open `look-check.jpg` and look at the pairs, because shapes, edges and letters cannot be measured. Change the first thing on the list, take a new screenshot, run it again.

If it is not there, put your screenshot next to the reference and answer the checks from `rebuild_look` by eye. The user can get the script at https://gamelooks.dev/connect#look-check. Do not download it for them.

## If you cannot run code here
Say so at the start. Do the choosing with the user: steps 1 to 3, with the picture addresses so that they can look. Then end with one block they can paste into Claude Code, Cursor or Codex. It holds the game or kit, the colors, the camera, the effects in order, and the checks.

## The account and Pro
- Claude Code and Codex ask for the sign-in before they connect. In Claude Code the user types `/mcp`, picks gamelooks and chooses Authenticate. For Codex the user runs `codex mcp login gamelooks` in a terminal.
- Other apps can connect, list the tools and call `get_skill` without an account, and ask at the first other call.
- If the app can't sign in, the user makes a key at https://gamelooks.dev/account and the app sends it as the header `x-api-key`. Never ask the user to paste a key into the chat.
- With a free account: `find_games`, `find_pictures` and `find_screens`, 4 results at a time, and `search_effects`, `real_examples` and `diagnose` with all of theirs. 200 calls a day.
- With Pro: every tool, 12 to 20 results at a time, 1,000 calls a day. The count starts again at midnight UTC. `get_skill` does not count.
- The first 30 people get their first year for $0, the next 15 for $19, the next 20 for $39 and the next 25 for $59. It takes a card and renews at $96 a year unless they cancel. After them a year is $96. Paying by the month is $12 a month at any time. https://gamelooks.dev/pricing shows how many places are left.
- When a tool says it is part of Pro, tell the user once, with the price and the link, and ask if they want it. Pro works in the same chat the moment they have it: call the tool again.
- If they don't want it, go on with the searches and `diagnose`: compare pictures of three games, and build from what you can see. Say that you have not read the game's numbers. Never invent the numbers, notes or code of something you could not open.
- Every call counts, so ask for one part (`area`, `part`, `limit`) and reuse an answer you already have.

## Rules
- The games, their characters, names and maps belong to their makers. Learn the method and make original art. Only the kits may be used as they are.
- If a game is not in the library, say so. Do not use another game's numbers in its place.
- Report what you measured, before and after. Do not say it looks better without a screenshot.

## A worked example
A small Three.js forest with one ambient light. The user says: "my forest looks flat". The user has Pro.

1. `find_games {"style":["low-poly"],"place":["forest"],"limit":3}` returned Valheim, Muck and WEBFISHING. Muck is marked "one person in weeks", so it was the target.
2. `rebuild_look {"game":"Muck","picture":false}` returned sky #75ace5, a horizon glow of #eefad5, "clear low sun giving flat faceted shading", and the picture to compare with.
3. `diagnose {"problem":"my forest looks flat, far trees are as clear as near ones"}` returned "No light direction": cut ambient light by 60 percent and add one key light at 35 degrees, with shadows and a cool fill. It also named `soft-shadows`.
4. `get_effect {"effect":"soft-shadows"}` returned the code. Its file went in unchanged, with `setSunAngle(sun, 5)`.
5. Built: weaker ambient light, a warm key light at 35 degrees, a cool fill, soft shadows, and a sky that fades to the horizon glow.
6. `look-check.py`, before and after, against Muck's picture:

| | before | after | Muck |
| --- | --- | --- | --- |
| contrast | 23.5 | 58.4 | 80.4 |
| fine detail | 0.7 | 2.3 | 2.1 |
| color strength | 37.1 | 31.6 | 28.8 |
| warmth | -6.5 | -7.1 | 12.9 |

The trees now have a lit and a dark side. Contrast went up but is still short, and warmth did not move, so "yours is cooler" is first on the next list. That took four calls.
