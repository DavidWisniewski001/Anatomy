# Anatomy

A skill for Claude and other coding agents that explains an idea by building it as a small working machine. You ask how something works; it draws a detailed, interactive isometric figure whose moving parts are the explanation.

<img src=".github/assets/ripple-tank.webp" width="560" alt="A school ripple tank on four tall legs with a lamp above it. Two dippers make interfering waves, projected onto a paper screen under the tank.">

This is a modified copy of an open-source project by Ryan. See [Credits and license](#credits-and-license).

## What it does

- Turns a technical idea into a physical object: a rate limiter, a cache key or a push button becomes a machine with parts that move.
- Writes the figure as a standalone web page, a single SVG file, or React components, in a light or dark theme.
- Can add WebGL effects such as fire, water and lamp light, and parts that turn in 3D (beta).
- Can print a finished figure as an A4 or US Letter PDF: a poster, a technical drawing or a handout.
- Checks its own drawings for parts that pass through each other and lines that end in mid-air.

It is not a chart tool, and it does not draw people or exact maps. Figures are slow to make: expect a long session for a detailed one.

## Install

You need Node.js 20.10 or later, and Chrome or Chromium for the drawing checks and PDFs. There is nothing to install with `npm`, except React 18 or later if you want React components.

For Claude Code, with git:

```sh
git clone https://github.com/DavidWisniewski001/Anatomy.git ~/.claude/skills/anatomy
```

For another agent, use its folder from this table instead:

| Agent | Folder |
|---|---|
| Claude Code | `~/.claude/skills/anatomy` |
| Codex | `~/.agents/skills/anatomy` |
| OpenCode | `~/.config/opencode/skills/anatomy` |
| Antigravity | `~/.gemini/antigravity/skills/anatomy` |
| MiniMax Code | `~/.minimax/skills/anatomy` |

Without git, [download the ZIP](https://github.com/DavidWisniewski001/Anatomy/archive/refs/heads/main.zip), unpack it, rename the folder to `anatomy` and move it to the folder in the table. `SKILL.md` must sit directly inside it.

For one project only in Claude Code, use `.claude/skills/anatomy` inside that project. If the skill does not appear, restart the agent.

## Commands

In your agent, say what the figure should explain and give the real numbers:

```text
/anatomy explain how a token bucket rate limiter works, interactive
```

In Codex, type `$anatomy` instead of `/anatomy`.

The skill runs these scripts for you. You can also run them yourself from this folder:

| Command | What it does | Writes files? |
|---|---|---|
| `node examples/dial-indicator/build.mjs --light` | Rebuilds an example page. Leave out `--light` for the dark theme. | Yes, replaces the page beside the script |
| `node examples/raptor-engine/build.mjs --audit` | Rebuilds the page and checks its geometry | Yes, replaces the page |
| `node scripts/capture.mjs page.html --out shot.png` | Takes a screenshot | Yes, the image you name |
| `node scripts/lines.mjs page.html` | Checks that every line ends on something | Only with `--out` |
| `node scripts/drive.mjs page.html '[["wait",500],["shot","shot.png"]]'` | Clicks, types and films a page | Only the images you ask for |
| `node scripts/print.mjs examples/push-button/sheet.mjs --format all` | Makes PDFs of a built figure | Yes, PDF and HTML files beside the sheet |
| `node scripts/turn-check.mjs page.html --lines` | Checks a 3D figure | See `references/3d.md` |

## Examples

Open any `.html` file in [`examples/`](examples) in a browser.

| Example | What it shows |
|---|---|
| `push-button` | How a switch closes a circuit |
| `dial-indicator` | A dial gauge measuring blocks; the shortest build script |
| `desk-computer` | A 1984-style computer you can type on |
| `arcade-cabinet` | A coin's path through an arcade machine |
| `ripple-tank` | Interfering water waves, with WebGL light |
| `raptor-engine` | A rocket engine that comes apart and fires; takes the longest to build |
| `turning-dial` | The 3D mode |
| `test-rig`, `spot-plate` | React source only, with no page to open |

## Settings

There is no settings file. Say the theme, the format and where the figure will be used in your request. Set the `CHROME_PATH` environment variable if Chrome is not found.

## Limits

- The 3D mode is beta. The speed figures in `SKILL.md` and `references/` are the original author's measurements and have not been repeated for this version.
- WebGL effects need a browser with WebGL. The drawing still shows without them.
- Three example pages (`turning-stress-light.html` and the two `raptor-engine` pages) differ in their last rounding digits when rebuilt on Linux. They look the same. The automated tests therefore run on macOS.

## Security and privacy

- No accounts, keys or tracking. The scripts and example pages contact no outside service; the scripts talk only to the copy of Chrome they start on your own computer.
- Chrome is a separate program and may contact Google on its own. If you give a script a web address, Chrome opens it.
- The scripts start Chrome with a temporary profile, not your own, and delete it afterwards.
- On Linux they start Chrome with its sandbox turned off, and on every system they let a local page read other local files. Use them only on pages you trust.
- `drive.mjs` runs any JavaScript you pass it in the page.

See [SECURITY.md](SECURITY.md) to report a problem.

## Update and remove

To update, run `git pull` inside the `anatomy` folder, or replace it with a newer ZIP. To remove it, delete that folder. It leaves nothing elsewhere apart from the figures you made.

## Credits and license

Released under the [MIT License](LICENSE), copyright (c) 2026 Ryan. Based on [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) and its contributors. [NOTICE.md](NOTICE.md) lists the source and every change.

Raptor is a SpaceX engine name, used here only to describe the example. This project is not connected with SpaceX. The engine's figures are published ones: thrust (230 tf), dry mass (1,630 kg) and mixture ratio (3.6 : 1) from [Wikipedia](https://en.wikipedia.org/wiki/SpaceX_Raptor), and chamber pressure (300 bar) from [Everyday Astronaut](https://everydayastronaut.com/spacex-raptor-engine-comparison/). The 1.3 m shown as the nozzle exit in the PDFs is published by Wikipedia as the engine's diameter. The drawing is simplified and not to scale.
