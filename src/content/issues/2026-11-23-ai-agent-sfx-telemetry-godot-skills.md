---
issue: 2
title: "Ears, player data and a Godot rulebook: 3 free tools for your AI coding agent, tested"
seoTitle: "Free AI Agent Tools for Godot: SFX, Telemetry and Skills"
description: "We installed earshot SFX, Glitchless player telemetry and 79 game-dev agent skills in Godot 4.7.2 on a CPU-only box: what worked, what broke, verdicts."
date: 2026-11-23
slug: "ai-agent-sfx-telemetry-godot-skills"
tags:
  - Godot
  - AI coding agent
  - vibe coding
  - game sound effects
  - game telemetry
  - MCP
  - agent skills
  - open source
brief: "Your coding agent can write a game, but it can't hear it, can't see anyone play it, and often writes Godot 3 code. We tested three free, open-source tools for those gaps on a CPU-only Linux box with Godot 4.7.2: earshot, which makes sound effects in code; Glitchless, which shows an agent where players stutter, crash and quit; and a pack of 79 game-dev agent skills."
tools:
  - name: "earshot"
    url: "https://github.com/Leonxlnx/earshot"
    label: "Tried"
    verdict: "Keep"
    job: "Have an agent make a full platformer SFX set and drop it into Godot"
    stack: "earshot 1.0.0 (base + mcp extras), Python 3.13, Godot 4.7.2, CPU only"
    license: "MIT (code); README says rendered sounds are yours for any use, commercial too, no credit needed"
    licenseUrl: "https://github.com/Leonxlnx/earshot/blob/main/LICENSE"
  - name: "Glitchless"
    url: "https://github.com/glitchless-gg/glitchless"
    label: "Tried"
    verdict: "Keep"
    job: "Let an agent find a planted stutter, error and difficulty wall in a Godot game, then check the fix"
    stack: "Godot addon 0.7.0, self-hosted Node server, glitchless-mcp 0.22.0, Godot 4.7.2 headless"
    license: "MIT"
    licenseUrl: "https://github.com/glitchless-gg/glitchless/blob/main/LICENSE"
  - name: "awesome-gamedev-agent-skills"
    url: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills"
    label: "Tried"
    verdict: "Keep"
    job: "Give an agent current Godot 4.7 rules, and check its code examples and project checker"
    stack: "v2.0.0 via the skills CLI, Godot 4.7.2 headless parser, router + Godot bundle"
    license: "Apache-2.0"
    licenseUrl: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/LICENSE"
faq:
  - q: "Can an AI coding agent make sound effects for my game without an audio model or GPU?"
    a: "Yes, for common game sounds. earshot 1.0.0 renders sounds in code on the CPU, with no model loaded. In our test it made a 22-sound game set in 8.2 seconds on a fresh install and 6.6 seconds on a second run. All 32 files we made loaded in Godot 4.7.2. We checked them with measurements, not by ear, so listen before you ship."
  - q: "Do I need to disclose earshot sounds as AI content on Steam or itch.io?"
    a: "It's unclear. earshot's make command uses no machine-learning model. Its realistic sounds are rebuilt in code from public-domain recordings. itch.io says self-contained algorithms without large external datasets don't need an AI disclosure. Steam asks about content made with the help of AI tools, and earshot is built for AI agents. If you're unsure, disclose it. It costs you nothing."
  - q: "Can Glitchless run without a cloud account?"
    a: "Yes. The server is open source (MIT) and runs on Node with no npm install. In our test, a local server, the Godot addon and the glitchless-mcp server found a planted script stutter, a push_error and a level nobody finished. After we fixed the stutter, compare_versions showed hitches per minute dropping from 3.36 to 0. Glitchless Cloud has a free plan of 5,000 play sessions a month."
  - q: "Does awesome-gamedev-agent-skills write Godot 3 code?"
    a: "Not in what we checked. We ran all 91 GDScript blocks in its Godot skills through the Godot 4.7.2 parser. 52 parsed cleanly, and none of the other 39 failed because of Godot 3 syntax or a removed API. They depended on helper functions, classes or scene files defined elsewhere. Whether the skills make your agent's finished work better is a separate question. One third-party blind test scored it a tie."
---

Your coding agent can write a game. But it can't hear the game, it can't see anyone play it, and half the time it writes Godot 3 code. This week we tested three free, open-source tools aimed at those gaps.

**Test rig:** the same CPU-only Linux box as last week (8 cores, no GPU, 15 GB RAM) with Godot 4.7.2 stable. Every number below comes from our own logs on Nov 23, 2026. We drove each tool the way an agent would: through its CLI or its MCP server, from a script. We didn't run a full coding agent on any of them. A faster machine will be faster.

## 1. earshot: sound effects an agent can make without hearing them. Verdict: Keep

**What it is:** a CLI, Python package and MCP server that [turns a request in words into a rendered sound](https://github.com/Leonxlnx/earshot). It draws on a catalogue of 922 designs, and [version 1.0.0](https://github.com/Leonxlnx/earshot/releases/tag/v1.0.0) shipped Nov 20, 2026. The README says it's CPU only, loads no model to make a sound, and stores no audio files. Its realistic sounds are rebuilt in code from public-domain recordings. The [earshot site](https://leonxlnx.github.io/earshot-site/) plays every sound in the browser.

**What we built:** a "Coin Run" platformer sound bank. One command made the whole game set: `earshot make --set game -o sfx --format ogg`. Then we added ten one-off requests, and a 25-line Godot autoload that reads earshot's `manifest.json` and exposes `Sfx.play("coin")`.

**What happened:**

- **Install took 3 seconds** with `uv` (some wheels may already have been in the box's cache). The base and MCP extras came to 427 MB on disk.
- **The 22-sound game set (menus, coin, gem, heal, power-up, checkpoint, win, lose, jump, land, step, hit, hurt, explosion, splash, door) rendered in 8.2 s** on a fresh install and 6.6 s on a second run. That's 267 KB of Ogg, every file marked "clean" by earshot's own click and clipping check. The 16-sound `arcade` chiptune set took 5.1 s.
- **Single requests took 1.9 to 4.5 s.** "8-bit coin pickup" became `coin/chip`. "Three variations of a footstep on gravel" gave three different takes of `step/pebbles`. "A sword swing" became `sword/swing`. A 20-second "rain on a tent" came back as a seamless loop.
- **It's honest when it's guessing.** For "a fire alarm" it handed over the nearest sound it had and said: *"earshot makes no fire alarm; timer/done is only the nearest sound it has,"* then printed the `earshot build` command to make one. "A laser blaster shot" came back flagged *"the pick is a guess."* "A zombie groan" used a cookbook recipe: a yawn and a snore, pitched down.
- **Godot 4.7.2 loaded all 32 files** we made as `AudioStreamOggVorbis` (48 kHz stereo) with no import errors. The simulated jump, land, coin, hurt and win events all played under the headless dummy audio driver.
- **Gotcha:** Godot imports Ogg with `loop=false`, so the rain loop only loops if you set `stream.loop = true` (or tick Loop in the import dock).
- **MCP:** `earshot mcp` exposed 20 tools and connected in about 1.5 s, and a `make` call took 0.86 s. Our first call failed because we guessed the argument names. They are `want` and `out`, so read the tool schema first.

**What we couldn't check:** how good the sounds are. Our test box has no speakers, so we checked the files with measurements (loudness, peaks, length, a waveform plot), not by ear. The README is upfront here too: the maintainer judged the sounds by ear, not blind, and the newest sets have "been measured but not yet judged by anyone." We didn't install the optional `listen` extra (torch plus about 1.1 GB of models) or try `earshot build`.

**Commercial use:** the code is [MIT](https://github.com/Leonxlnx/earshot/blob/main/LICENSE). The README says everything earshot renders "belongs to whoever rendered it: free for any use, commercial too, without credit." The source recordings are CC0 or public domain, and each one is credited in the repo. Note that the name `earshot` on PyPI belongs to another project, so install it from GitHub.

**Store disclosure:** it's a gray area. `earshot make` is code-based synthesis with no ML model, and [itch.io says](https://itch.io/docs/creators/quality-guidelines#ai-disclosure) self-contained algorithms without large external datasets don't need an AI disclosure. But [Steam's Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) asks about content, sound included, that ships "created with the help of AI tools," and earshot is built for AI agents. If an agent picked your sounds and you aren't sure, disclose them as **Pre-Generated** on Steam and tick itch's AI disclosure. It costs you nothing.

**Why Keep:** a whole game's placeholder (or jam-ready) SFX set in under 10 seconds, on a CPU, under a license you can ship. And it tells you when it doesn't have what you asked for. Listen to every file before it goes in your build.

## 2. Glitchless: let your agent see where players stutter, crash and quit. Verdict: Keep (self-hosted)

**What it is:** [game observability for coding agents](https://github.com/glitchless-gg/glitchless). An SDK in your game reports frame times, hitches with likely causes, errors and level funnels to a server, and the `glitchless-mcp` server lets Claude Code, Cursor or another agent read the results. It's MIT licensed and self-hostable, and there's a [hosted free plan](https://www.glitchless.gg/pricing.html) for 5,000 play sessions a month. We spotted it in a [post by @AKhomssi](https://x.com/AKhomssi/status/2122811660293251161).

**What we built:** we reused Coin Run, the earshot project from tool 1, with three autoplayed levels and three planted problems. In "caves," a coin magnet sorts 400,000 floats in one frame. In "summit," the game fires a `push_error` that contains a file path, and every run dies there. Setup was copying the 352 KB [Godot addon](https://github.com/glitchless-gg/glitchless/tree/main/godot), adding one autoload line and calling `Glitchless.init()`, plus `level_start`, `level_complete`, `level_fail`, `death` and `count` calls. The server ran locally with `node server/src/local.js`, and its package says it has no dependencies.

**What happened:**

- **Debug builds send nothing by default.** We had to pass `--glitchless`, which is a sensible guard so your editor runs don't pollute player data.
- **One session wasn't enough.** After one run, `glitchless_triage` said "Nothing unusual," although `glitchless_performance` already showed the hitch in caves.
- **After five sessions, triage found all three problems,** ranked: **[HIGH]** the summit error (with file and line, `main.gd:52`, and the gameplay just before it), **[MEDIUM]** "Hitches on caves: 15 a minute, from long game code frames," and **[MEDIUM]** "summit is a wall: 0% of the sessions that reach it get through." It also suggested where to start on the error.
- **The `--glitchless-measure=8` agent flag** printed the hitch as JSON: **119.3 ms** in caves, cause `script`, with the preceding `magnet` event attached. Most frames were about 7 ms.
- **The fix-and-check loop worked.** We shrank the sort, bumped the version to 0.2.1 and ran five more sessions. `glitchless_compare_versions` showed **hitches per minute going from 3.36 to 0.** The error and the wall correctly stayed open.
- **It's fast.** The MCP server listed 25 tools in about 0.6 s, and each query returned in under 0.1 s.
- **Privacy:** it runs in anonymous mode by default. The error's path came back as `/home/~/secret/path/save.cfg`, so the user name was cut but the rest of the path was kept. Don't put secrets in error messages.
- **Gotchas:** headless runs report a made-up 144 Hz frame budget and zero draw calls, so treat headless numbers as a smoke test, not real performance. Our bot quit right after failing the last level, and Glitchless counted every run as a **rage quit**. That's fair for real players but noise for bots. All our runs were tagged `synthetic`, and we passed `session_type: "all"` to see them.

**What we didn't test:** Glitchless Cloud, the web dashboard (we didn't build it, so the server's `/` returned 404), real devices, web exports, playtest bots and the Steam Deck tools.

**Commercial use:** MIT for the SDK, server and MCP server. The addon ships inside your game, so keep its license file with it.

**Store disclosure:** Glitchless isn't generative AI and puts no AI content in your game, so Steam's AI section and itch's AI tag don't apply to it. It does collect play data, though, so say so in your privacy policy. Its [PRIVACY.md](https://github.com/glitchless-gg/glitchless/blob/main/godot/addons/glitchless/PRIVACY.md) lists every field each mode sends and includes notes for store privacy forms. If you want players to choose, the SDK has an `opt_in` option and a player off switch.

**Why Keep:** this is the missing half of vibe coding. The agent got a ranked to-do list from play data, fixed the worst item, and proved the fix with numbers, all on our own machine.

## 3. awesome-gamedev-agent-skills: a Godot 4.7 rulebook for your agent. Verdict: Keep (router + Godot bundle only)

**What it is:** [79 game-dev skills for 12 engines](https://github.com/gamedev-skills/awesome-gamedev-agent-skills), plus a router that reads your project files (a `project.godot` means Godot) and loads only the 2 or 3 skills that fit. The README says [v2.0.0](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/tag/v2.0.0) (Nov 11, 2026) is pinned to Godot 4.7.2. It was all over X this week (for example, [@chrispapa](https://x.com/chrispapa/status/2123757760143626614)).

**What we tested:** we didn't run a coding agent with the skills. Instead, we checked what an agent would read: the install, the pack's own test suite, every GDScript example in the Godot skills, and its project checker.

**What happened:**

- **Install took about 2 s and installed everything** when we ran `npx skills add gamedev-skills/awesome-gamedev-agent-skills -a cursor -y`: 80 skill folders (79 plus the router), 3.1 MB, for all 12 engines. Adding `--skill router` and the 16 Godot skill names installed 17 folders (576 KB). Do that instead: the pack's own [install guide](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/docs/INSTALLATION.md) warns that long skill lists get cut off.
- **The pack's own Godot tests passed on our 4.7.2 build:** 56 of 56 in 5.5 s (9 example tests and 47 project-checker tests).
- **We ran all 91 GDScript blocks in the Godot skills through the 4.7.2 parser.** 52 parsed cleanly, 5 of them once we gave them the right base class (such as `CharacterBody2D` or `TileMapLayer`). We read all 39 that failed. Every failure came from something defined elsewhere, such as a helper function, a custom class like `ItemResource`, or a scene like `res://player.tscn`, or the block was a one-line API cheat sheet. **None failed because of Godot 3 syntax or a removed API.** Godot 3 forms like `yield(` and `setget` appear only in "don't do this" warnings.
- **The project checker caught all four breaks we planted** in a copy of our project: a scene that points at `res://mian.gd`, `main_scene` with the wrong letter case, a `load()` with the wrong case, and a `preload()` of a missing file. One miss on severity: it called the missing `preload()` a warning, but Godot treats that as a parse error. On the real Godot Ship Kit project it reported 0 errors and 0 warnings in 0.06 s.

**Does it make the agent's work better?** We didn't test that. LOADOUT's [blind A/B on a finished Godot game](https://secondhandsaves.com/loadout/field-tests/gamedev-agent-skills/) (Nov 15) scored it **22 of 30 with the skills and 23 without**, which they call "essentially a tie" from one run. They also flag a hit-stop recipe that uses `Engine.time_scale` and would break replays. The README's figure, the right skill for 98.7% of 366 test prompts, is a routing number from the pack's own [RESULTS.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/evals/RESULTS.md), not a quality number.

**Commercial use:** [Apache-2.0](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/LICENSE). It's editor-side, so nothing ships unless your agent copies its code into your game, and Apache-2.0 allows that. The skills CLI's own help mentions an install telemetry event. The README has a paid sponsor slot, which is labeled. We have no relationship with that sponsor.

**Store disclosure:** Steam [says](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) efficiency gains from AI dev tools aren't the focus of its disclosure. What it asks about is AI-made content that ships and players see. Skills that shape your agent's code don't change that, but anything the agent generates for players still counts.

**Why Keep:** the Godot examples we checked are current 4.7 code, and the checker script alone is worth having. Install the router and the Godot skills, not all 12 engines, and still write tests that fail when you delete the feature.

## Mailbag

After Issue 01, [@Wbackdown asked on X](https://x.com/Wbackdown/status/2122917410969932203) whether our local-LLM NPCs fell over on latency or on nonsense. The answer was nonsense, not latency. Qwen3 1.7B gave full replies in under a second on CPU. Qwen3 0.6B was even faster, but it offered to help rob a bank. [Full Issue 01 results](https://lexxicsl.github.io/tried-this-week/issues/gta-vi-week-open-world-ai-tools/). Send us questions and tool suggestions by replying to the newsletter or mentioning [@ItsLexxbox](https://x.com/ItsLexxbox).

## Skip list

- [Sprite Sage](https://github.com/keystoneintelligence/spritesage): open-source sprite and animation workspace with a Godot 4 export (GPLv3). Its prebuilt app is Windows 64-bit only, and we didn't try a source build on our Linux box this week.
- [Godot AI (hi-godot)](https://github.com/hi-godot/godot-ai): a popular MIT MCP server for the live Godot editor. We covered a Godot MCP server last week, so we're saving this one for a head-to-head.
- [OhMyGame](https://github.com/WhiteTowerAI/ohmygame): an open-source (Apache-2.0) "AI game studio" app. It's bring-your-own-key, and this week we stuck to tools that run without a paid model API.

## Shipping in Godot?

If your agent keeps handing you Godot 3 code, the free [Godot Ship Kit Lite](https://alexandelexx.itch.io/godot-ship-kit-lite?utm_source=site&utm_medium=referral&utm_campaign=godot-ship-kit-launch&utm_content=lite) has our agent rules for writing real Godot 4 code. It's our own product.

## Disclosures

There are no affiliate links in this issue. We couldn't find an affiliate program for any of these three projects, and all three are free and open source. Nobody paid to be included, and there's no sponsor this week. Glitchless also sells a hosted plan. We used only the free, self-hosted version. The Godot Ship Kit plug above is for our own product. Scouting came from public X posts by [@AKhomssi](https://x.com/AKhomssi/status/2122811660293251161) (Glitchless) and [@chrispapa](https://x.com/chrispapa/status/2123757760143626614) (gamedev skills), plus a web search (earshot).

## Sources

- earshot: [repo](https://github.com/Leonxlnx/earshot), [v1.0.0 release](https://github.com/Leonxlnx/earshot/releases/tag/v1.0.0), [license](https://github.com/Leonxlnx/earshot/blob/main/LICENSE), [sound browser](https://leonxlnx.github.io/earshot-site/)
- Glitchless: [repo](https://github.com/glitchless-gg/glitchless), [Godot addon](https://github.com/glitchless-gg/glitchless/tree/main/godot), [PRIVACY.md](https://github.com/glitchless-gg/glitchless/blob/main/godot/addons/glitchless/PRIVACY.md), [pricing](https://www.glitchless.gg/pricing.html), [glitchless-mcp on npm](https://www.npmjs.com/package/glitchless-mcp)
- awesome-gamedev-agent-skills: [repo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills), [v2.0.0 release](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/tag/v2.0.0), [install guide](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/docs/INSTALLATION.md), [RESULTS.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/evals/RESULTS.md), [LOADOUT field test](https://secondhandsaves.com/loadout/field-tests/gamedev-agent-skills/)
- Engine: [Godot 4.7.2-stable](https://github.com/godotengine/godot/releases/tag/4.7.2-stable) ([MIT](https://godotengine.org/license/))
- Store rules: [Steamworks Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey), [itch.io AI disclosure](https://itch.io/docs/creators/quality-guidelines#ai-disclosure)
