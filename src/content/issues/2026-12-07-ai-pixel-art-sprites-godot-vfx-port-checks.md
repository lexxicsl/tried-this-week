---
issue: 4
title: "Pixel-art sprites, VFX from JSON and proof your port plays the same: 3 open-source AI tools, tested in Godot"
seoTitle: "AI Pixel Art, Godot VFX and Port Checks: 3 Tools Tested"
description: "We ran RD Flow 64, maneki-vfx and rea-games on a CPU-only box with Godot 4.7.2: AI pixel-art sprites, JSON-to-shader VFX and port checks. Verdicts inside."
date: 2026-12-07
slug: "ai-pixel-art-sprites-godot-vfx-port-checks"
tags:
  - Godot
  - AI coding agent
  - vibe coding
  - pixel art
  - AI sprite generator
  - game VFX
  - shaders
  - game porting
  - open source
brief: "Three new open-source tools for the parts of a game your agent can't fake: RD Flow 64 draws real 64x64 pixel-art sprites on a CPU, maneki-vfx lets an agent write effects as JSON that compile to Godot shaders, and rea-games checks that a Godot rebuild plays exactly like the original. We ran all three on a CPU-only Linux box with Godot 4.7.2."
tools:
  - name: "RD Flow 64"
    url: "https://github.com/Retro-Diffusion/rd-flow-64"
    label: "Tried"
    verdict: "Keep"
    job: "Generate pixel-art sprites for a small platformer and load them in Godot"
    stack: "rd-flow-64 inference code (Nov 25, 2026 checkout), torch 2.15 CPU, Python 3.13, Godot 4.7.2, CPU only"
    license: "MIT (code); RD Flow 64 Model License 1.0: model non-commercial, your images are yours to use commercially, no training on them"
    licenseUrl: "https://github.com/Retro-Diffusion/rd-flow-64/blob/main/MODEL_LICENSE.md"
  - name: "maneki-vfx"
    url: "https://github.com/francosae/maneki-vfx"
    label: "Tried"
    verdict: "Keep"
    job: "Write a 2D coin-pickup effect as JSON, render it, and spawn it from game code"
    stack: "maneki-vfx 0.2.0 (addon + agent skill), Godot 4.7.2, Xvfb with Mesa llvmpipe (OpenGL, no GPU)"
    license: "MIT (code); the Maneki name and cat are trademarks"
    licenseUrl: "https://github.com/francosae/maneki-vfx/blob/main/LICENSE"
  - name: "rea-games"
    url: "https://github.com/erkamyaman/rea-games"
    label: "Tried"
    verdict: "Keep"
    job: "Check four Godot game rebuilds against recordings of the originals, then plant bugs"
    stack: "rea-games 1.2.1, Node 24, Godot 4.7.2 headless"
    license: "MIT (code); bundled original games keep their own MIT or BSD-3 licences"
    licenseUrl: "https://github.com/erkamyaman/rea-games/blob/main/LICENSE"
faq:
  - q: "Can I sell a game that uses RD Flow 64 sprites?"
    a: "Its model licence says yes for the images: 'You own the Outputs you generate' and you may 'generate images in advance and include them in a game'. The model itself is non-commercial, so a game can't ship it or call it while it runs, and you may not use the images to train any AI model. Disclose the sprites as AI-made on Steam and itch.io."
  - q: "Does RD Flow 64 run without a GPU?"
    a: "Yes. On our 8-core, GPU-less box (busy with other jobs at the time), each batch of four 64x64 sprites took 96 to 182 seconds to draw, plus 1.6 to 10 seconds to read the prompt. Peak memory was 7.2 to 7.7 GiB, and the first run downloaded 6.4 GiB of weights."
  - q: "Does maneki-vfx need a GPU?"
    a: "Its README says rendering needs 'a display and a GPU'. On our box with no GPU, Godot 4.7.2 fell back to its OpenGL Compatibility renderer on Mesa's llvmpipe software driver under a virtual display, and maneki-vfx rendered both our effect and its own sword-slash example. Its docs list the Compatibility renderer as untested, and we didn't try a web export. Validation and the 552 unit tests run headless."
  - q: "Does a rea-games pass prove my port is bug-free?"
    a: "No, only that it matches on what the recordings cover. When we broke 2048's scoring for merges into 1024 and up, 16 of 19 cases still passed. Only the three recordings that reach a 2048 tile caught it. A tiny gravity change, on the other hand, failed 28 of 29 Dino cases at the seventh step."
  - q: "Do I need to disclose these tools as AI on Steam or itch.io?"
    a: "RD Flow 64 is a generative image model, so sprites from it need Steam's Pre-Generated disclosure and itch.io's AI disclosure, which itch says it strictly enforces on asset pages. maneki-vfx and rea-games run no model themselves. But if an AI agent wrote the effects or drew the art that ships, we would disclose that too."
---

This week, three new open-source tools for the parts of a game a coding agent usually fakes: the sprites, the hit effects, and the proof that a rebuilt game actually plays the same.

**Test rig:** the same CPU-only Linux box as the last three issues (8 cores, no GPU, 15 GB RAM) with Godot 4.7.2 stable. The box is shared with other jobs, and its load average sat around 11 during the sprite runs, so treat our timings as a slow, busy machine. Every number below comes from our own logs on Dec 7, 2026. We wrote the sprite captions and the effect ourselves, by following each tool's own guide the way an agent would. We didn't run a full coding agent loop on any of them, so we didn't test how well a model drives them.

## 1. RD Flow 64: real pixel-art sprites, drawn on a CPU. Verdict: Keep (for pre-made assets)

**What it is:** a [271M-parameter text-to-image model](https://github.com/Retro-Diffusion/rd-flow-64) from Retro Diffusion that draws 64 x 64 pixel art directly on the pixel grid, with its own palette and real transparency, instead of shrinking a big image. The [weights](https://huggingface.co/Retro-Diffusion/rd-flow-64) went up on Hugging Face on Nov 24, 2026. The inference code runs on Windows, Linux and macOS, and it doubles as a ComfyUI node pack. We spotted it in a [post by @cutetoxicguy](https://x.com/cutetoxicguy/status/2126677498553307197).

**What we built:** sprites for a small platformer: a knight, a slime enemy and a star coin, four of each. RD Flow 64 wants long, plain captions of 120 to 200 words, so we wrote three (156 to 182 words) by following its [prompting guide](https://github.com/Retro-Diffusion/rd-flow-64/blob/main/PROMPTING.md). Then we locked a second batch to the 16-colour PICO-8 palette, and loaded the sprites into a Godot 4.7.2 scene.

**What happened:**

- **Setup took about 25 s** with `uv`: a Python venv with CPU-only PyTorch and the requirements, 995 MB in all. The first run downloaded **6.4 GiB of weights** (most of it is the prompt reader, a cut-down Qwen3-VL-4B). Loading took 45 s the first time, including the download, and 10 s after that.
- **Each batch of four sprites took 96 to 182 s to draw**, plus 1.6 to 10 s to read the caption. Peak memory was 7.2 to 7.7 GiB. The README's own CPU figure is 95 s on 10 Xeon cores; our busy 8-core box was in the same range or slower.
- **The pixels are real.** All 20 sprites came out exactly 64 x 64, with alpha that is only fully on or fully off (no soft edges). The 12 with a free palette used 18 to 43 colours each. The coins and slimes matched our captions closely, and all eight looked usable to us.
- **It didn't follow every instruction.** We asked for a knight "facing right in side view". All four faced the viewer in a three-quarter pose. Plan to pick the best of a batch, or redraw.
- **The palette lock works.** With PICO-8 locked, the 8 sprites used 6 to 13 colours and not one pixel fell outside the palette. A couple had stray pixels, and one coin had a notch in its rim.
- **Godot 4.7.2 imported all 12 PNGs in 6.1 s with no errors**, and they drew crisp once we set the project's default texture filter to Nearest. Godot's default is Linear, which blurs pixel art.

**What we didn't test:** the `--expand` option that has an LLM write captions for you, the ComfyUI nodes, a GPU, animation frames (it draws single images), and tiles.

**Commercial use:** the code is [MIT](https://github.com/Retro-Diffusion/rd-flow-64/blob/main/LICENSE). The weights are under the [RD Flow 64 Model License](https://github.com/Retro-Diffusion/rd-flow-64/blob/main/MODEL_LICENSE.md): the model is non-commercial, so no "game that ships the Model or generates images with it while it runs". But "You own the Outputs you generate", and you may "generate images in advance and include them in a game". You may not use the images to train or improve any AI model.

**Store disclosure:** this is a generative image model, so sprites made with it are what [Steam's content survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) calls **Pre-Generated** AI content. On itch.io, use the [AI disclosure](https://itch.io/docs/creators/quality-guidelines#accurately-tag-your-use-of-generative-ai). itch says it is "strictly enforcing disclosure for all game asset" pages, so tag any sprite pack you sell.

**Why Keep:** clean, game-ready 64 x 64 sprites with real transparency, on a plain CPU, with no account and no API key. Use it for placeholders and small assets you generate ahead of time. Don't build it into a commercial game or tool.

## 2. maneki-vfx: an agent writes game VFX as JSON, Godot compiles it. Verdict: Keep

**What it is:** a [Godot 4 addon plus an agent skill](https://github.com/francosae/maneki-vfx) from Pluh Inc. An effect is one JSON file of layers on a timeline, and the addon compiles each layer's material into a Godot shader, so neither you nor your agent writes shader code. It comes with 63 example effects and 12 styles, and it installs into Claude Code, Codex, Gemini CLI, Cursor and others. Version 0.2.0 was tagged on Nov 29, 2026. We spotted it in a [post by @pvvlvx](https://x.com/pvvlvx/status/2126963746958680233).

**What we built:** a fresh Godot 4.7.2 project with the addon, then a 2D "coin pickup" in the built-in pixel-art style: a ring that pops out, a four-point twinkle and rising sparks. We followed the skill's loop: plan, copy the closest example, validate, render a contact sheet, look at it. Then we spawned it from GDScript the way a game would.

**What happened:**

- **Setup took 1.3 s.** `install-addon.sh` copied the 3.1 MB addon, turned on the plugin, registered a `ManekiVfx` autoload and backed up `project.godot` first. It left HDR 2D (needed for 2D glow) off and printed the flag to turn it on, and the skill tells the agent to ask you first, because it changes how all 2D art blends. That's good manners for a tool your agent runs.
- **`check.sh` passed in 19.6 s:** all 63 examples validated (with 4 polish warnings), and it rendered the sword-slash example to a contact sheet.
- **It rendered with no GPU.** The README says you need "a display and a GPU". We had neither, so we used a virtual display (Xvfb). Godot fell back to its OpenGL Compatibility renderer on Mesa's llvmpipe software driver, and both effects drew correctly. maneki-vfx's [versioning page](https://github.com/francosae/maneki-vfx/blob/main/docs/versioning.md) lists the Compatibility renderer as untested, so this is a data point, not a promise. We didn't try a web export.
- **Our first effect validated with no warnings and rendered in 10.3 s.** It was readable: the ring stepped from white to yellow to orange to red at 12 drawings a second. Two things weren't what we wrote. The pixel-art style swapped our colours for its own fixed palette (its brief says it will), and the sparks were mostly lost behind the ring. An agent would catch that on the contact sheet and do a second pass. We didn't.
- **The validator is built for agents.** We planted four mistakes. It caught all of them with fix hints, for example `unknown node "shapez" (did you mean "shape"?)` and `no color named "$gold"`, plus the list of names you can use. One of the four messages was a knock-on from the typo, not a separate bug. In the game, `spawn` refused the broken file, logged the same errors and returned null instead of crashing.
- **Spawning from game code, headless:** the first spawn took 68 ms for our 2D effect and 183 ms for the 3D explosion example. Later spawns took 1 to 5 ms. The docs say to call `warm_up` on a loading screen to pay that first cost early.
- **The 552 unit tests all passed** on Godot 4.7.2 in 124 s.

**What we didn't test:** effects that follow a character's bones, matching a reference clip, the other 11 styles, a GPU, and how a coding model does with the skill over several rounds.

**Commercial use:** [MIT](https://github.com/francosae/maneki-vfx/blob/main/LICENSE). The addon's textures are drawn by its own scripts and are MIT too. The demo fighter and game screenshot in the README are not ([THIRD_PARTY.md](https://github.com/francosae/maneki-vfx/blob/main/THIRD_PARTY.md)), and "Maneki" and the cat are [trademarks](https://github.com/francosae/maneki-vfx/blob/main/TRADEMARKS.md). The README says it collects nothing and the addon makes no network calls.

**Store disclosure:** maneki-vfx runs no AI model. It compiles JSON into shaders. If you write the effect files yourself, there's nothing AI to disclose. If an AI agent wrote the effects that ship, Steam's "created with the help of AI tools" wording covers it, so we'd tick **Pre-Generated**, and we'd use itch.io's AI disclosure too.

**Why Keep:** it gives an agent a format it can't get wrong in silence. Every mistake comes back as a plain error with a fix, and every valid file plays. It installed in seconds, passed its own checks on Godot 4.7.2, and rendered even on a box with no GPU. MIT, no account, no telemetry.

## 3. rea-games: prove your Godot rebuild plays exactly like the original. Verdict: Keep (for ports and regression tests)

**What it is:** [rea-games](https://github.com/erkamyaman/rea-games) by Erkam Yaman records an open-source game with a fake clock and every random number saved, writes a behaviour spec (`GAME.md`), and checks a rebuild in any engine frame by frame against those recordings. It ships 10 rebuilt games, four of them as Godot ports (2048, Dino, Canvas Bird and Blocks), and a skill for Claude Code and Codex: "rea this game: <link>, rebuild it in Godot." The repo started on Nov 25, 2026, and 1.2.1 was tagged Dec 2. We found it in a GitHub search for new Godot repos.

**What we tested:** we didn't run the agent loop. We ran the part that makes it trustworthy: its verifier against all four Godot ports, then planted bugs in them to see whether it notices. We also re-recorded 2048 from the original to check the recordings repeat.

**What happened:**

- **No install step.** It's plain Node with no dependencies to install. We pointed it at our Godot binary with `REA_GODOT`.
- **All four Godot ports passed on Godot 4.7.2:** 114 of 114 cases identical, 259,661 recorded inputs, in 77 s in total (2048 took 9 s, Blocks 30 s). Its README says CI runs Godot 4.4.1, so 4.7.2 didn't break anything here.
- **Small physics changes get caught at once.** We changed Dino's gravity from 0.6 to 0.62. 28 of 29 cases failed, with the first difference printed: `trace[7].tRex.jumpVelocity: -10.000088 != -9.980088`. A 0.6 to 0.65 change to the obstacle gap also failed 28 of 29.
- **But a pass only covers what the recordings hit.** We broke 2048's scoring for merges into 1024 and up. **16 of 19 cases still passed.** Only the three recordings that reach a 2048 tile caught it. The README says this plainly ("Coverage is what the cases hit"), and each `GAME.md` lists its gaps. Read them before you trust a green run.
- **The recordings repeat.** Re-recording 2048 from the original game wrote 19 cases in 0.4 s, byte-for-byte the same as the ones in the repo.
- **The playable Godot scenes ran** in their own headless smoke tests (start, jump or flap, crash, restart). The README says nobody has checked how they look. We didn't either.

**What we didn't test:** the agent skill rebuilding a new game from scratch, the Bevy and Unity ports, and recording a browser game, which needs Playwright and Chromium.

**Commercial use:** the code is [MIT](https://github.com/erkamyaman/rea-games/blob/main/LICENSE). The original games in `originals/` keep their own MIT or BSD-3 licences ([NOTICE](https://github.com/erkamyaman/rea-games/blob/main/NOTICE)). The project's rule is that rebuilds use "no art, sound, names or code from the originals", and you should "check its licence first and do not use a trademarked name." Its README credits CodeRabbit as a sponsor. That's their sponsor, not ours.

**Store disclosure:** rea-games runs no model. Steam's survey is about AI content that players consume, "artwork, sound, narrative, localization", rather than code. But if your agent also drew the art for a rebuild, disclose that art as Pre-Generated. The bigger store risk with clones isn't AI: itch.io's [quality guidelines](https://itch.io/docs/creators/quality-guidelines#do-not-impersonate-other-creators-or-companies-by-uploading-confusingly-similar-content) forbid "projects that mimic the look, feel, or functionality of another creator's work without permission". Only rebuild games whose licence allows it, and give them your own name and look.

**Why Keep:** "the agent says the port works" becomes a check that fails on a 0.02 gravity change and points to the exact frame. It ran on Godot 4.7.2 with no setup. Even if you never port a game, steal the idea: record seeded runs of your own Godot game and replay them after every agent change. Just remember the 2048 result. A green run means "matches on what we recorded", not "bug-free".

## Skip list

- [Sprite32](https://sprite32.com): another small open-source model, for 32 x 32 sprites from text, shown as a Show HN on Hacker News on Dec 3 with weights on Hugging Face. One sprite model per issue is enough, so it's queued for a head-to-head.
- [Game DNA](https://game-dna.pages.dev/site/preview/): a library of 100+ playable game elements (damage numbers, grappling hooks, wave spawners) with prompts your coding agent can paste into a browser game. It's web-only, so we're saving it for a web-stack week.
- [godot-skills by EL4CTEO](https://github.com/EL4CTEO/godot-skills) (MIT): Godot 4.7 skills for coding agents. We tested a Godot skills pack in Issue 02, so this one waits for a head-to-head.

## Shipping in Godot?

Agents still hand you Godot 3 code. The free [Godot Ship Kit Lite](https://alexandelexx.itch.io/godot-ship-kit-lite?utm_source=site&utm_medium=referral&utm_campaign=godot-ship-kit-launch&utm_content=lite) has our agent rules for writing real Godot 4 code. It's our own product.

Got a tool you want us to test, or a question about this week's results? Reply to the newsletter or mention [@ItsLexxbox](https://x.com/ItsLexxbox).

## Disclosures

There are no affiliate links in this issue. We couldn't find an affiliate program for any of these three projects, and all three are free to use. Nobody paid to be included, and there's no sponsor this week. Retro Diffusion sells a paid pixel-art service built on larger models. We didn't use or buy it. The Godot Ship Kit plug above is for our own product. Scouting came from public X posts by [@cutetoxicguy](https://x.com/cutetoxicguy/status/2126677498553307197) (RD Flow 64) and [@pvvlvx](https://x.com/pvvlvx/status/2126963746958680233) (maneki-vfx), plus a GitHub search (rea-games).

## Sources

- RD Flow 64: [repo](https://github.com/Retro-Diffusion/rd-flow-64), [weights on Hugging Face](https://huggingface.co/Retro-Diffusion/rd-flow-64), [prompting guide](https://github.com/Retro-Diffusion/rd-flow-64/blob/main/PROMPTING.md), [model licence](https://github.com/Retro-Diffusion/rd-flow-64/blob/main/MODEL_LICENSE.md), [code licence](https://github.com/Retro-Diffusion/rd-flow-64/blob/main/LICENSE), [technical report](https://retrodiffusion.ai/blog/rd-flow-64-technical-report)
- maneki-vfx: [repo](https://github.com/francosae/maneki-vfx), [limits](https://github.com/francosae/maneki-vfx/blob/main/docs/limits.md), [versions and platforms](https://github.com/francosae/maneki-vfx/blob/main/docs/versioning.md), [in your game](https://github.com/francosae/maneki-vfx/blob/main/docs/in-your-game.md), [license](https://github.com/francosae/maneki-vfx/blob/main/LICENSE), [third-party files](https://github.com/francosae/maneki-vfx/blob/main/THIRD_PARTY.md), [trademarks](https://github.com/francosae/maneki-vfx/blob/main/TRADEMARKS.md)
- rea-games: [repo](https://github.com/erkamyaman/rea-games), [v1.2.1](https://github.com/erkamyaman/rea-games/releases/tag/v1.2.1), [NOTICE](https://github.com/erkamyaman/rea-games/blob/main/NOTICE), [license](https://github.com/erkamyaman/rea-games/blob/main/LICENSE)
- Engine: [Godot 4.7.2-stable](https://github.com/godotengine/godot/releases/tag/4.7.2-stable) ([MIT](https://godotengine.org/license/))
- Store rules: [Steamworks Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey), [itch.io AI disclosure](https://itch.io/docs/creators/quality-guidelines#accurately-tag-your-use-of-generative-ai), [itch.io rule on confusingly similar content](https://itch.io/docs/creators/quality-guidelines#do-not-impersonate-other-creators-or-companies-by-uploading-confusingly-similar-content)
