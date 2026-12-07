---
issue: 3
title: "3D levels, 2D animation and auto-playtests: 3 open-source tools for your AI agent, tested in Godot"
seoTitle: "Godot AI Agent Tools: 3D Levels, 2D Animation, Playtests"
description: "We ran mojulo, OpenBone and OpenGame through an AI agent's MCP tools on a CPU-only box with Godot 4.7.2: 3D levels, 2D rigs, auto-playtests. Verdicts inside."
date: 2026-11-30
slug: "ai-agent-3d-levels-2d-animation-playtests"
tags:
  - Godot
  - AI coding agent
  - vibe coding
  - MCP
  - 3D level design
  - 2D skeletal animation
  - automated playtesting
  - open source
brief: "Three new open-source tools that let a coding agent do more than write code: mojulo builds 3D levels and hands them to Godot, OpenBone rigs and animates 2D characters that play in Godot, and OpenGame gives an agent a web-game studio with automatic play-tests. We drove all three through their MCP servers on a CPU-only Linux box with Godot 4.7.2."
tools:
  - name: "mojulo"
    url: "https://github.com/zombico/mojulo"
    label: "Tried"
    verdict: "Keep"
    job: "Have an agent build a small 3D collect level and hand it to Godot"
    stack: "mojulo 3.2.0 via npx (MCP, stdio), Node 24, Godot 4.7.2, CPU only"
    license: "Apache-2.0 (code); its terms say what you make with it is your work product"
    licenseUrl: "https://github.com/zombico/mojulo/blob/main/LICENSE"
  - name: "OpenBone"
    url: "https://github.com/UXCentury/open-bone"
    label: "Tried"
    verdict: "Keep"
    job: "Have an agent rig and animate a 2D character with a state machine, then play it in Godot"
    stack: "@openbone/mcp 0.4.13, OpenBone Godot addon 0.4.13 (GDExtension), Godot 4.7.2"
    license: "MIT (editor, MCP server and every runtime)"
    licenseUrl: "https://github.com/UXCentury/open-bone/blob/main/LICENSE"
  - name: "OpenGame (nexu-io)"
    url: "https://github.com/nexu-io/opengame"
    label: "Tried"
    verdict: "Drop"
    job: "Give an agent a web-game studio, then check whether its tests catch planted bugs"
    stack: "Source checkout of Nov 30, 2026, local MCP server (39 tools), Node 24, headless Chrome, telemetry off"
    license: "Apache-2.0 (code); no per-template asset licence found"
    licenseUrl: "https://github.com/nexu-io/opengame/blob/main/LICENSE"
faq:
  - q: "Can mojulo export a playable game to Godot?"
    a: "Not in our test. mojulo 3.2.0 exported our level as a Godot 4 project with the level mesh, a hero with 23 animation clips, 17 markers, sky and sun. Godot 4.7.2 imported it with no errors. But the scene had no scripts, so nothing moves and nothing can be collected. mojulo's own tour says the web build is the game and a team's engine gets the level and its markers to wire up. One older mojulo page still says 'press play'."
  - q: "Does OpenBone work in Godot 4.7?"
    a: "Yes, in our test. The prebuilt OpenBone 0.4.13 addon loaded an agent-made character in under 1 ms in Godot 4.7.2, and its state machine went from idle to walk to jump and back when we set inputs from GDScript. Two limits: the outlines on vector shapes were not drawn in Godot, and the addon's README says Godot web and iOS exports aren't supported yet."
  - q: "Does OpenGame work without a paid account?"
    a: "The local tools do. Creating a game, validating it, simulating it and play-testing it in headless Chrome all ran offline for us. But the agent brief OpenGame returns tells your agent to push you to sign in or subscribe to OpenDesign Plus for AI art and sound, and not to offer code-made placeholder assets unless you ask. Usage reporting is also on by default; set OPENMOTION_TELEMETRY=0 or DO_NOT_TRACK=1."
  - q: "Do I need to disclose these tools as AI on Steam or itch.io?"
    a: "It depends on what ships. mojulo and OpenBone don't run a generative model themselves; they compile recipes and keyframes. But if an AI agent designed the level or keyed the animation, Steam's content survey asks about content 'created with the help of AI tools', so we would disclose it. OpenGame's default path generates art and sound with AI models, and that clearly needs Steam's disclosure and itch.io's AI tag."
---

Your coding agent can write a game loop. This week we tested three new open-source tools that let it build the other parts: a 3D level, an animated 2D character, and a test run that checks the game actually works.

**Test rig:** the same CPU-only Linux box as the last two issues (8 cores, no GPU, 15 GB RAM) with Godot 4.7.2 stable. Every number below comes from our own logs on Nov 30, 2026. We drove each tool the way an agent would, through its MCP server, from a script. We didn't run a full coding agent on any of them, so we didn't test how well a model uses them. A faster machine will be faster.

## 1. mojulo: an agent builds a 3D level, Godot gets the scene. Verdict: Keep (as a level and greybox source)

**What it is:** a local MCP server that its README calls ["a 3D factory with a media studio"](https://github.com/zombico/mojulo) for coding agents. Everything it makes is a small, deterministic "recipe" that it compiles into geometry, and it exports to the web, Godot, Unity, Unreal, Blender, glTF and STL. [Version 3.2.0](https://www.npmjs.com/package/mojulo) came out on Nov 28, 2026. It needs no API key and no account. Its [terms](https://github.com/zombico/mojulo/blob/main/TERMS.md) say it has no external telemetry. We spotted it in a [post by @cutetoxicguy](https://x.com/cutetoxicguy/status/2127301256213323853).

**What we built:** we called its "quick" game path with one goal, `design_game({ quick: { goal: "collect", hero: { mascot: true }, world: { id: "coin-cave" } }, run: true })`. Then we exported the result to the web and to Godot.

**What happened:**

- **Setup:** `npx -y mojulo` (a 69.8 MB package). The first launch took about 12 s, including the download. After that the server connected in 4 to 5.5 s.
- **It made a whole one-level game in 4.6 s:** a mascot hero, a level and a game shell. We called it Coin Cave, but we gave a name, not a setting, so we got an outdoor trail with gems to collect. mojulo was upfront about the limit. Its guide card says the level is "walkable by construction; whether it can be beaten is the creator's to judge in play, and nothing proved it."
- **The web export took 4.3 s** and wrote a 17.7 MB folder. In headless Chrome we got a title screen and a 3D level with the hero, a gem and a gem counter. It needs a local web server, because opening `game.html` from disk won't load the levels.
- **The Godot export took 3.9 s:** a Godot 4 project with a 6.6 MB `level.glb` (50,990 faces), a rigged hero with 23 animation clips (idle, run, leap, wave and more), 17 level markers, plus sky, haze and sun. **Godot 4.7.2 imported it in 7.3 s with no errors or warnings**, mojulo's own probe script returned `ok: true`, and the scene rendered on our CPU-only box.
- **But it isn't a playable Godot game.** The scene had 104 nodes and no scripts: no player controller, no gem pickup, no win. The export lists what stayed behind, including "a level's rules (its cues, its HUD, its minds' decisions)", which are "carried as data for a developer to wire." mojulo's [tour](https://github.com/zombico/mojulo/blob/main/docs/tour.md) says the same thing plainly: "No engine runs the game: the web build is the game." One older page, [tech-requirements.md](https://github.com/zombico/mojulo/blob/main/docs/tech-requirements.md), and the [specs page](https://mojulo.ai/specs) still say the Godot export is "playable on open". That didn't match what we got.
- **Linux gotcha:** engine detection only looks in macOS paths. Set `MOJULO_GODOT` to your Godot binary and mojulo finds it.
- **Its local state grew to 54 MB** in `~/.mojulo/` during our test.

**What we didn't test:** a real agent designing a multi-level game, the dashboard, the Unity, Unreal and Blender exports, and whether the levels are fun.

**Commercial use:** the code is [Apache-2.0](https://github.com/zombico/mojulo/blob/main/LICENSE). Its [terms](https://github.com/zombico/mojulo/blob/main/TERMS.md) say generated artifacts are "your work product." The name "mojulo" is a trademark, so a fork has to be renamed.

**Store disclosure:** it's a gray area. mojulo itself runs no generative model. It says image and speech models are "driven by the agent; mojulo never calls one." [itch.io](https://itch.io/docs/creators/quality-guidelines#accurately-tag-your-use-of-generative-ai) doesn't ask for a disclosure for procedural level generation. But if an AI agent designed the level that ships, [Steam's content survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) asks about content "created with the help of AI tools". We would tick **Pre-Generated** on Steam to be safe.

**Why Keep:** in under 15 seconds of tool time an agent produced a lit, rigged 3D level that opened cleanly in Godot 4.7.2, with no GPU, no key and no account. Use it to greybox levels and pull in a hero with animations, then write the gameplay in Godot yourself (or have your agent do it). Don't expect it to hand you a finished Godot game.

## 2. OpenBone: an agent rigs a 2D character, and it plays in Godot. Verdict: Keep (desktop builds)

**What it is:** [open-source 2D skeletal animation](https://github.com/UXCentury/open-bone), rigged like Spine and interactive like Rive, with an [MCP server](https://openbone.io/guides/mcp-agent/) where every editor action is a tool. It has runtimes for 19 engines, Godot included. The latest release, [0.4.13](https://github.com/UXCentury/open-bone/releases/tag/v0.4.13), came out on Nov 26, 2026. We spotted it in a [post by @cutetoxicguy](https://x.com/cutetoxicguy/status/2126254713674870784).

**What we built:** "Bolt", a robot made of vector shapes (no art files), built through 53 MCP calls: 7 bones, 7 shape slots, three animations (idle, walk, jump) and a state machine with a `speed` number, a `jump` trigger and three states. Then we loaded it in Godot with the prebuilt addon and drove it from GDScript.

**What happened:**

- **136 MCP tools**, and a `get_guide` tool that explains coordinates and the workflow to an agent. The server connected in 4.8 s on the first `npx` run and 1.2 s after that.
- **The full build, including checks and exports, took 3.7 s.** `validate` said "No issues found."
- **It checks its own work.** `render_frame` returned a PNG with the bones drawn on top, and `render_gif` made a 225 KB GIF of a scripted run in 0.31 s. `simulate_state_machine` printed a log: idle → walk at 0.5 s, walk → jump at 1.5 s, jump → idle at 2.1 s, then straight back to walk because `speed` was still 1. That's correct behavior, and exactly the kind of thing an agent needs to see in text.
- **In Godot 4.7.2 the addon loaded Bolt in under 1 ms.** `use_state_machine("bolt")`, `set_input("speed", 1.0)` and `fire("jump")` moved it from idle to walk to jump and back to idle, both headless and rendered (OpenGL on the CPU). The addon's docs say it was built against Godot 4.4, and it worked on 4.7.2 for us.
- **Gotcha 1: shape outlines don't draw in Godot.** The brown outline on Bolt's body showed in OpenBone's own render but not in Godot. Strokes are listed as out of scope in the [runtime spec](https://github.com/UXCentury/open-bone/blob/main/docs/runtime-spec.md). Use image art for anything you ship.
- **Gotcha 2: no Godot web export yet.** The addon README says "Web and iOS exports aren't supported yet." If you ship HTML5 builds on itch.io, the Godot runtime won't come along. OpenBone's own web runtimes (Phaser, PixiJS, Three.js and others) are a separate route we didn't test.
- **Gotcha 3:** we asked for a sprite sheet named `bolt_sheet.png`. It needed three pages (78 frames), so the file it wrote was really a zip with three PNGs and their JSON. Name the output `.zip` when you export more than one page.

**What we didn't test:** the desktop editor and its live view of an agent's edits, image-based rigs with meshes and auto-weights, lip sync, and the "animate from video" feature, which is still in the unreleased part of the [changelog](https://github.com/UXCentury/open-bone/blob/main/CHANGELOG.md).

**Commercial use:** [MIT](https://github.com/UXCentury/open-bone/blob/main/LICENSE) from the editor down to the runtimes. The Godot addon's licence file also lists its bundled code (QuickJS, nlohmann/json, godot-cpp), all MIT. Keep that file with your game.

**Store disclosure:** OpenBone runs no generative model in anything we used. It is keyframes and bones. If you rig your own art, there's nothing AI to disclose on itch.io. If an AI agent keyed the animation that ships, Steam's "created with the help of AI tools" wording arguably covers it, so we'd disclose it as Pre-Generated.

**Why Keep:** a Spine-style rig and state machine that an agent can build, test in text and export, under MIT, running in Godot 4.7.2 with three lines of GDScript. Desktop and Android builds only, for now.

## 3. OpenGame: an agent's web-game studio with real test tools. Verdict: Drop (for now)

**What it is:** [nexu-io/opengame](https://github.com/nexu-io/opengame), from the team behind OpenDesign, published on Nov 25, 2026 [according to vibegamer.io](https://vibegamer.io/blog/opengame). It's a local MCP server, a set of agent skills and a Studio app for browser games built with HTML5 and Three.js. It isn't the CUHK research project with the same name, and it isn't Godot. We tested it because it was everywhere this week, and because its test tools are the part every vibe coder needs. We spotted it in a [post by @AKhomssi](https://x.com/AKhomssi/status/2127415602184617995).

**What we tested:** we installed it from source, created a game through MCP, then planted three bugs to see whether its checks would catch them. We ran everything with `OPENMOTION_TELEMETRY=0` and `DO_NOT_TRACK=1` (more on that below).

**What happened:**

- **It's a heavy install:** a 357 MB shallow clone, then `npm ci` in 18 s, which pulled in **1.0 GB of `node_modules`**, then a 54 s Studio build. The MCP server itself connected in 0.5 s and exposed 39 tools.
- **We asked for "a tiny one-screen platformer", in landscape, and got a portrait "catch sparks, dodge rocks" starter.** `openmotion_game_create` took 1.1 s. The agent is expected to rewrite it, and `openmotion_game_validate` said so: "Gameplay still equals the starter kit."
- **The test tools are good and fast.** `simulate` ran the game's logic with a built-in reference player (a win at tick 809, in 0.46 s) and with an idle player (a loss at tick 819, in 0.29 s). `playtest` ran the game in headless Chrome in 5.6 s with four passing assertions and screenshots. `capture_cover` made a 1280×720 cover in 2.3 s.
- **The planted bugs:** a missing script file was caught. `validate` failed with "Referenced script not found: ./missing.js". An unwinnable score target showed up in `simulate` as a reference run with no winner, ending on the 60-second timeout. It's reported, but nothing flags it, so the agent has to notice. A JavaScript `ReferenceError` showed up in `playtest`'s `consoleErrors`, **but all four of its assertions still passed.** Tell your agent to read the errors, not just the pass marks.
- **Telemetry is on by default.** The [tracking README](https://github.com/nexu-io/opengame/blob/main/tracking/README.md) says reporting is "on by default in every application environment and version". You can turn it off in Studio, or with `OPENMOTION_TELEMETRY=0` or `DO_NOT_TRACK=1`.
- **The agent brief upsells.** The instructions `game_create` hands your agent say that if you have no usable model provider, it "MUST" open the OpenDesign sign-in page or "explicitly inform the user that multimodal generation requires subscribing to OpenDesign Plus". They also tell it "do not proactively offer or fall back to code-placeholder assets" unless you decline or ask for pure code. That's your agent, working for a vendor, on your time.
- **"Publish to itch.io" means download a zip and upload it yourself.** The `publish` tool lists the game in a local catalogue only ("No internet hosting").
- **Templates:** the README says there are 25 built-in templates. The `templates/games` folder had 277 entries when we cloned it, and 250 of them download from OpenDesign's storage the first time you play one. Some titles echo commercial hits ("Block Blast: Board Sweeper", "archero-bow-legend"), and we found no per-template asset licence in the metadata. We didn't play or remix any templates. vibegamer.io [played three of them](https://vibegamer.io/blog/opengame).

**Commercial use:** the code is [Apache-2.0](https://github.com/nexu-io/opengame/blob/main/LICENSE). Check the rights to any template's art and name before you ship a remix.

**Store disclosure:** OpenGame's default path generates art, music and voice with AI models. If you ship those, disclose them as **Pre-Generated** on [Steam](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) and use itch.io's [AI disclosure](https://itch.io/docs/creators/quality-guidelines#accurately-tag-your-use-of-generative-ai). itch says it is "strictly enforcing" disclosure for asset pages.

**Why Drop:** the validate, simulate and play-test loop is a genuinely good idea, and it ran offline in seconds. But for a Godot dev it's a 1 GB web-only stack, with telemetry on by default and an agent brief that pushes a subscription. Steal the idea instead: have your agent write a scripted "reference player" and an idle player for your Godot game, and fail the build when the reference player can't win.

## Skip list

- [CLI-Anything](https://github.com/HKUDS/CLI-Anything) (Apache-2.0): turns desktop apps, Godot included, into CLIs for agents. A [post on X](https://x.com/anya_yfa7/status/2123497760188256653) said it hit #1 on GitHub Trending on Nov 19. We covered a Godot MCP server in Issue 01, so we're saving this one for a head-to-head.
- [Genex](https://x.com/genex_games/status/2123083570290024472): an open-source "AI-native game dev" app, now at v0.2.1. We ran out of time this week.
- [Catchlight](https://x.com/rickye55/status/2126077948218474626): an open-source, real-time 2.5D character system on wgpu that turns one illustration into a character that turns, blinks and talks. We didn't get to a build this week.

## Shipping in Godot?

Agents still write Godot 3 code half the time. The free [Godot Ship Kit Lite](https://alexandelexx.itch.io/godot-ship-kit-lite?utm_source=site&utm_medium=referral&utm_campaign=godot-ship-kit-launch&utm_content=lite) has our agent rules for writing real Godot 4 code. It's our own product.

Got a tool you want us to test, or a question about this week's results? Reply to the newsletter or mention [@ItsLexxbox](https://x.com/ItsLexxbox).

## Disclosures

There are no affiliate links in this issue. We couldn't find an affiliate program for any of these three projects, and all three are free and open source. Nobody paid to be included, and there's no sponsor this week. OpenGame's team sells a model subscription (OpenDesign Go and Plus). We didn't sign up or use it. The Godot Ship Kit plug above is for our own product. Scouting came from public X posts by [@cutetoxicguy](https://x.com/cutetoxicguy/status/2127301256213323853) (mojulo and [OpenBone](https://x.com/cutetoxicguy/status/2126254713674870784)) and [@AKhomssi](https://x.com/AKhomssi/status/2127415602184617995) (OpenGame).

## Sources

- mojulo: [repo](https://github.com/zombico/mojulo), [npm 3.2.0](https://www.npmjs.com/package/mojulo), [license](https://github.com/zombico/mojulo/blob/main/LICENSE), [terms](https://github.com/zombico/mojulo/blob/main/TERMS.md), [tour](https://github.com/zombico/mojulo/blob/main/docs/tour.md), [tech requirements](https://github.com/zombico/mojulo/blob/main/docs/tech-requirements.md), [specs page](https://mojulo.ai/specs)
- OpenBone: [repo](https://github.com/UXCentury/open-bone), [v0.4.13 release](https://github.com/UXCentury/open-bone/releases/tag/v0.4.13), [changelog](https://github.com/UXCentury/open-bone/blob/main/CHANGELOG.md), [MCP guide](https://openbone.io/guides/mcp-agent/), [runtime spec](https://github.com/UXCentury/open-bone/blob/main/docs/runtime-spec.md), [license](https://github.com/UXCentury/open-bone/blob/main/LICENSE)
- OpenGame: [repo](https://github.com/nexu-io/opengame), [setup guide](https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md), [tracking README](https://github.com/nexu-io/opengame/blob/main/tracking/README.md), [license](https://github.com/nexu-io/opengame/blob/main/LICENSE), [vibegamer.io review](https://vibegamer.io/blog/opengame)
- Engine: [Godot 4.7.2-stable](https://github.com/godotengine/godot/releases/tag/4.7.2-stable) ([MIT](https://godotengine.org/license/))
- Store rules: [Steamworks Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey), [itch.io AI disclosure](https://itch.io/docs/creators/quality-guidelines#accurately-tag-your-use-of-generative-ai)
