<p align="center">
  <img src="assets/banner.jpg" alt="Awesome GPT-6.3 Astra Games — Viral 3D Demos, Prompts & 60fps Game-Feel Skills" width="100%">
</p>

<h1 align="center">Awesome GPT-6.3 Astra Games</h1>

<p align="center">
  <b>Curated Viral Games, Blender-Python → Three.js / WebGPU / C++ / Unreal Worlds, Reproducible Prompts &amp; 60fps Game-Feel Skills (<code>SKILL.md</code>) Built with OpenAI <code>GPT-6.3 Astra</code></b><br>
  <a href="README.md"><b>English</b></a> · <a href="README.zh-CN.md"><b>简体中文</b></a>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="https://github.com/gdfsdjj145/awesome-gpt-6.3-astra-games/stargazers"><img src="https://img.shields.io/github/stars/gdfsdjj145/awesome-gpt-6.3-astra-games?style=flat&color=ffd23f" alt="GitHub Stars"></a>
  <a href="https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=badge&utm_campaign=awesome-gpt-6.3-astra-games"><img src="https://img.shields.io/badge/Play%2060fps%20Labs-28%20Live%20Benchmarks-4ade80" alt="28 Live 60fps Labs"></a>
  <a href="https://github.com/gdfsdjj145/awesome-game-skill"><img src="https://img.shields.io/badge/Main%20Skill%20Library-awesome--game--skill-38bdf8" alt="awesome-game-skill"></a>
  <a href="https://x.com/kajianAI"><img src="https://img.shields.io/badge/X-@kajianAI-000000?logo=x&logoColor=white" alt="Follow @kajianAI on X"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981.svg" alt="MIT License"></a>
</p>

> **Why this repo exists:** Within hours of OpenAI launching **`GPT-6.3 Astra` (`gpt-6.3-astra`)** on Dec 11–12, 2026, developers started one-shotting 3D urban destruction games, 80-mesh Blender-Python zombie cities (`9.86 MB`), 50,000-species ocean simulators, and 3-hour *Qingming Shanghe Tu* 3D worlds in **Persistent Reasoning Mode**.
>
> We curate every verified viral game & 3D demo + reproducible prompts — and pair **every entry** with a **zero-signup 60fps interactive Game-Feel Lab on [gameskill.dev](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=hero&utm_campaign=awesome-gpt-6.3-astra-games)** so you can fix the **floaty physics, zero hit-stop, 20-enemy same-frame dogpiles, and draw-call spikes** that raw one-shot LLM builds still miss.

---

## ⚡ Install the `GPT-6.3 Astra` 60fps Game-Feel Skill (`SKILL.md`) in 1 Command

Drop our production `gpt-6-3-astra-game-feel` contract directly into **Codex**, **Claude Code**, **Cursor**, or **Antigravity** before starting a **Persistent Mode** game run:

```bash
# Install the GPT-6.3 Astra 60fps Game-Feel guardrails (MIT)
npx skills add gdfsdjj145/awesome-gpt-6.3-astra-games

# Or install all 25+ battle-tested game-feel skills from our main library
npx skills add gdfsdjj145/awesome-game-skill
```

- 📄 Read the skill spec: [`skills/gpt-6-3-astra-game-feel/SKILL.md`](skills/gpt-6-3-astra-game-feel/SKILL.md)
- 📋 Copy battle-tested Persistent Mode prompts: [`prompts/persistent-mode-prompts.md`](prompts/persistent-mode-prompts.md)
- 🎮 Try the full 28-Lab 60fps Game-Feel Suite (extracted from a 2-month, `59,094`-LOC Steam game): **[gameskill.dev/game-feel-skill](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=install_box&utm_campaign=awesome-gpt-6.3-astra-games)** *(Holiday code `XMAS20` → `$3.27/mo` billed annually)*

---

## 🔬 Why One-Shot `GPT-6.3 Astra` Games Look Insane — Yet Still Need 60fps Feel Guardrails

`GPT-6.3 Astra` writes working Blender Python meshes and WebGL shaders in one pass — **but raw LLM gameplay code still writes `if (isGrounded) jump()`, lets 20 procedural zombies hit on the exact same frame (`1.45s` unfair wipe), and skips `110ms` Hit-Stop.** Test the raw-LLM vs. production-fixed feel live in your browser:

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://gameskill.dev/labs/coyote-time-jump-buffer?utm_source=github&utm_medium=gif_wall&utm_campaign=awesome-gpt-6.3-astra-games">
        <img src="assets/demo-ep32-coyote-time.gif" alt="Coyote Time & Jump Buffer 60fps Lab" width="100%">
      </a>
      <br><b>110ms Coyote Time &amp; Jump Buffer</b><br>
      <sub>Raw <code>isGrounded</code> <b>22% clear</b> vs Fixed <b>100%</b><br><a href="https://gameskill.dev/labs/coyote-time-jump-buffer?utm_source=github&utm_medium=gif_wall&utm_campaign=awesome-gpt-6.3-astra-games"><b>👉 Play 60fps Fixed Remake</b></a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://gameskill.dev/labs/attack-token-queue?utm_source=github&utm_medium=gif_wall&utm_campaign=awesome-gpt-6.3-astra-games">
        <img src="assets/demo-ep30-attack-token.gif" alt="Sifu 2-Token Horde Attack Director 60fps Lab" width="100%">
      </a>
      <br><b>Sifu 2-Token Horde Director</b><br>
      <sub>Raw Horde: <b>1.45s death</b> vs 2-Token <b>100% fair</b><br><a href="https://gameskill.dev/labs/attack-token-queue?utm_source=github&utm_medium=gif_wall&utm_campaign=awesome-gpt-6.3-astra-games"><b>👉 Play 60fps Fixed Remake</b></a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://gameskill.dev/labs/boss-phase-transition?utm_source=github&utm_medium=gif_wall&utm_campaign=awesome-gpt-6.3-astra-games">
        <img src="assets/demo-ep27-boss-phase-lock.gif" alt="Boss Half-HP Phase Lock Split A/B Lab" width="100%">
      </a>
      <br><b>Boss Phase-Lock &amp; Hit-Stop</b><br>
      <sub>Split A/B: <b>Hard HP Clamp</b> vs <b>Phase-Skip Bug</b><br><a href="https://gameskill.dev/labs/boss-phase-transition?utm_source=github&utm_medium=gif_wall&utm_campaign=awesome-gpt-6.3-astra-games"><b>👉 Play 60fps Fixed Remake</b></a></sub>
    </td>
  </tr>
</table>

---

## 🔥 Top 12 Viral `GPT-6.3 Astra` Games & 3D Worlds (Verified Dec 12, 2026)

*Engagement snapshot verified on `2026-12-12 17:15 UTC+8`. "Not stated" = not disclosed in the creator's original thread (we never guess numbers).*

| # | Creation & Creator | Stack / Engine | Mode & Time | X Traction | What Astra Nailed vs. What Still Breaks | Live 60fps Game-Feel Lab & Skill Fix |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **The Meridian Job** (10-Player 3D Urban Heist & Destruction)<br>by [@mattshumer_](https://x.com/mattshumer_/status/2131474253505573013) | Web 3D (`spawn.co`) | One-Shot · Not stated | `11.3K ♥`<br>`1.98M` views | ✅ Destructible city blocks, grapple & rockets<br>⚠️ Needs crisp impact freeze & recoil damping | **[👉 Play 5-Layer Hit-Feel Lab](https://gameskill.dev/labs/hit-feel?utm_source=github&utm_medium=table_1&utm_campaign=awesome-gpt-6.3-astra-games)** · [Physics Skill](https://gameskill.dev/skills/physics-tuning?utm_source=github&utm_medium=table_1&utm_campaign=awesome-gpt-6.3-astra-games) |
| 2 | **Slopwater** (3D Bioluminescent Ocean Exploration)<br>by [@theo](https://x.com/theo/status/2131472985521607127) | Browser 3D / WebGL | Iterative · Not stated | `7.2K ♥`<br>`537K` views | ✅ Volumetric underwater glow & jellyfish reefs<br>⚠️ Dense reefs tank FPS without culling | **[👉 Play 60fps Frustum Culling Lab](https://gameskill.dev/labs/frustum-culling?utm_source=github&utm_medium=table_2&utm_campaign=awesome-gpt-6.3-astra-games)** · [Three.js Skill](https://gameskill.dev/skills/threejs-game-skills?utm_source=github&utm_medium=table_2&utm_campaign=awesome-gpt-6.3-astra-games) |
| 3 | **1851 Destroyed Crystal Palace** (Video-Guided Crowd 3D)<br>by [@Dimillian](https://x.com/Dimillian/status/2131468152685121921) | Blender Python + Cycles 4K | Persistent (`4h` build) | `5.7K ♥`<br>`567K` views | ✅ Native video/audio motion understanding<br>⚠️ Raw video timing feels sluggish in real-time | **[👉 Play Video-to-Game Timing Lab](https://gameskill.dev/labs/video-to-sprite-animation?utm_source=github&utm_medium=table_3&utm_campaign=awesome-gpt-6.3-astra-games)** · [Blender Core](https://gameskill.dev/skills/blender-core?utm_source=github&utm_medium=table_3&utm_campaign=awesome-gpt-6.3-astra-games) |
| 4 | **9.86 MB Storm City Zombie Horde** (`759,212` Tris + Synth Thunder)<br>by [@TokenGremlin](https://x.com/TokenGremlin/status/2131546330287784256) | Blender Python (80 meshes) → Three.js + WebAudio | `50m` (`2%` of `$200` Pro) | `4.6K ♥`<br>`506K` views | ✅ 19-bone procedural zombies + live synth thunder<br>⚠️ 20 zombies dogpile frame-1 + synth audio clips | **[👉 Play Sifu 2-Token Horde Lab](https://gameskill.dev/labs/attack-token-queue?utm_source=github&utm_medium=table_4&utm_campaign=awesome-gpt-6.3-astra-games)** · [WebAudio Synth](https://gameskill.dev/skills/web-audio-sfx-synth?utm_source=github&utm_medium=table_4&utm_campaign=awesome-gpt-6.3-astra-games) |
| 5 | **《清明上河图》 3D Northern Song World**<br>by [@Khazix0918](https://x.com/Khazix0918/status/2131535183144996911) ([Prompts](https://x.com/Khazix0918/status/2131543712190837060)) | Blender Python + Multi-Agent Critique | Persistent (`3–4h`) | `3.5K ♥`<br>`494K` views | ✅ Subagent visual critique killed plastic CG look<br>⚠️ Needs LOD + instancing to run 60fps on web | **[👉 Get Blender Game Optimization](https://gameskill.dev/skills/blender-game-optimization?utm_source=github&utm_medium=table_5&utm_campaign=awesome-gpt-6.3-astra-games)** · [Culling Lab](https://gameskill.dev/labs/frustum-culling?utm_source=github&utm_medium=table_5&utm_campaign=awesome-gpt-6.3-astra-games) |
| 6 | **32.4M-Polygon Native C++ 19-Cut 3D Cinema**<br>by [@studio_yebisu](https://x.com/studio_yebisu/status/2131579293029597259) | Native C++ (Zero footage) | `1h 07m` | `2.6K ♥`<br>`178K` views | ✅ 32.4M polygons across 19 procedural cuts<br>⚠️ Hard camera cuts jerk without spring damping | **[👉 Get Camera Spring Systems Skill](https://gameskill.dev/skills/camera-systems?utm_source=github&utm_medium=table_6&utm_campaign=awesome-gpt-6.3-astra-games)** |
| 7 | **GILT TIDE** (GTA-Style Neon Coastal Cruiser)<br>by [@kimmonismus](https://x.com/kimmonismus/status/2131522912675156443) | Blender Python (35 models) → Three.js | 1 Prompt + 1 Follow-up | `1.9K ♥`<br>`123K` views | ✅ Wet neon street reflections, coupe & minimap<br>⚠️ Raw arcade steering lacks drift slip & boost | **[👉 Get Arcade Drift & Boost Skill](https://gameskill.dev/skills/mechanic-kart-drift-boost?utm_source=github&utm_medium=table_7&utm_campaign=awesome-gpt-6.3-astra-games)** · [GLB Assembly](https://gameskill.dev/skills/threejs-glb-scene-assembly?utm_source=github&utm_medium=table_7&utm_campaign=awesome-gpt-6.3-astra-games) |
| 8 | **50,000-Species Living Ocean Ecosystem**<br>by [@pter](https://x.com/pter/status/2131511624758669562) | Custom Simulation (`1hr = 1mo`) | 1-Week Co-Build | `1.7K ♥`<br>`89.5K` views | ✅ 50k species w/ memory, anatomy & lifecycles<br>⚠️ Needs utility-AI curves to prevent population collapse | **[👉 Play Enemy AI & Utility Lab](https://gameskill.dev/labs/enemy-ai-lab?utm_source=github&utm_medium=table_8&utm_campaign=awesome-gpt-6.3-astra-games)** · [Balance Lab](https://gameskill.dev/labs/balance-lab?utm_source=github&utm_medium=table_8&utm_campaign=awesome-gpt-6.3-astra-games) |
| 9 | **Black Tide** (3D Naval Pirate Cannon Broadside)<br>by [@akakuma0219](https://x.com/akakuma0219/status/2131561938668945746) | Pure Three.js (Zero Blender) | `20m` · Playable | `1.3K ♥`<br>`235K` views | ✅ Broadside trajectories, shell timer & wind HUD<br>⚠️ Last-second evasion needs Frame-1 I-Frame window | **[👉 Play Frame-1 Evade I-Frames Lab](https://gameskill.dev/labs/dodge-roll-iframes?utm_source=github&utm_medium=table_9&utm_campaign=awesome-gpt-6.3-astra-games)** · [Clutch HP Lab](https://gameskill.dev/labs/clutch-hp-illusion?utm_source=github&utm_medium=table_9&utm_campaign=awesome-gpt-6.3-astra-games) |
| 10 | **Unreal Engine 5.9 Beta Live-Streamed Game**<br>by [@_MaxBlade](https://x.com/_MaxBlade/status/2131582084250567106) | Unreal Engine 5.9 Beta | Built Live on Stream | `1.1K ♥`<br>`55.3K` views | ✅ Fast UE 5.9 spatial layout & gameplay wiring<br>⚠️ Boss burst DPS skips Phase 2 without HP clamp | **[👉 Play Boss 45% HP Phase-Lock Lab](https://gameskill.dev/labs/boss-phase-transition?utm_source=github&utm_medium=table_10&utm_campaign=awesome-gpt-6.3-astra-games)** |
| 11 | **Pure-Code Chinese Ink-Wash Dragon & WebGPU Bike**<br>by [@j4kcdq](https://x.com/j4kcdq/status/2131519395314925694) & [@daradoescode](https://x.com/daradoescode/status/2131632836381962518) | Procedural Canvas / WebGPU | One-Shot | `804 ♥` & `298 ♥`<br>`101K` views | ✅ Zero-texture procedural ink & WebGPU physics<br>⚠️ Needs deterministic 60fps feel & SFX polish | **[👉 Explore All 28 60fps Game-Feel Labs](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=table_11&utm_campaign=awesome-gpt-6.3-astra-games)** |
| 12 | **Howl's Moving Castle Spatial Browser Game**<br>by [@BlendiByl](https://x.com/BlendiByl/status/2131625330167402954) | Open-Source Web (`patch.gg`) | One-Shot | `176 ♥`<br>`7.1K` views | ✅ Strong spatial taste at ~4x lower cost vs Fable 5.2<br>⚠️ Ledge jumps need `110ms` Coyote forgiveness | **[👉 Play 110ms Coyote Time Lab](https://gameskill.dev/labs/coyote-time-jump-buffer?utm_source=github&utm_medium=table_12&utm_campaign=awesome-gpt-6.3-astra-games)** |

---

## Community-submitted playable games

- **Skybound Press** · ✅ Playable · Edwin Chen (@cnedwin). An ink fox jumps across floating movable type and collects seals to print a letter.
  - **Model and effort** · GPT-6.3 Astra (Ultra) for original models, rigs, procedural textures, shaders, lettering, and UI. Session mode, build time, and cost are not stated.
  - **Engine and stack** · Egret Rebuild World3D / WebGL2.
  - [Play in your browser](https://cnedwin.github.io/PortedGamesEgret/SkyboundPress/) · [English showcase](https://cnedwin.github.io/PortedGamesEgret/?lang=en) · [Game source](https://github.com/cnedwin/PortedGamesEgret/tree/main/SkyboundPress) · [Creator’s model credit](https://github.com/cnedwin/PortedGamesEgret/blob/3ca05a741918763b334c50891147ed10ba3b1a39/SkyboundPress/docs/ART.md#L3)

## 🧠 `GPT-6.3 Astra` Developer Cheat Sheet (Game-Dev Edition)

Verified specs from `@OpenAI` ([launch](https://x.com/OpenAI/status/2131466959531442389)), `@OpenAIDevs` ([API/Codex](https://x.com/OpenAIDevs/status/2131467777986945381)), and `@ArtificialAnlys` ([benchmarks](https://x.com/ArtificialAnlys/status/2131467789378683090)):

- **API Model ID**: `gpt-6.3-astra` (`1.05M` context window, native **video + audio** input understanding).
- **Codex Persistent Reasoning Mode**: Replaces static effort tiers for autonomous multi-hour builds (up to 24h). Ideal for **Blender-Python → Render → Visual Critique → GLB → Three.js** loops (`3x` the cost of `max` effort, so gate Pass 1 on greybox gameplay first!).
- **Subscription Quota Boost**: **3x more usage** on Plus, Pro, and Business plans compared to `GPT-6.2 Astra`.
- **⚠️ Watch the `272K` Input-Token Pricing Cliff**:
  - Below `272K` input tokens: **`$8` / `$40`** per 1M tokens (`~4x` lower cost per Intelligence Index task than Claude Fable 5.2: `$6.13` vs `$26.54`).
  - Above `272K` input tokens: **`$16` / `$60`** applied to the **entire request**. Our [`SKILL.md`](skills/gpt-6-3-astra-game-feel/SKILL.md) enforces a `< 4 KB` `SCENE_MANIFEST.json` contract so Blender-to-Three.js threads never cross `272K`.

---

## 🛠️ Curated Prompt Templates & Workflows

1. **[Zero-Asset Blender-Python → `< 10 MB` Three.js Action Game (`prompts/persistent-mode-prompts.md#prompt-1`)](prompts/persistent-mode-prompts.md)** — Replicates the 80-mesh procedural `.glb` + real-time WebAudio synthesis pipeline with 60fps InstancedMesh & 2-Token Horde AI locked in.
2. **[3-Hour Historical 3D World + Multi-Camera Visual Critique Loop (`prompts/persistent-mode-prompts.md#prompt-2`)](prompts/persistent-mode-prompts.md)** — Replicates the *Qingming Shanghe Tu* / *Crystal Palace* subagent "anti-plastic-CG" critique loop.
3. **[1-Command 60fps "De-Float" Retrofit Audit (`prompts/persistent-mode-prompts.md#prompt-3`)](prompts/persistent-mode-prompts.md)** — Retrofits Hit-Stop, Coyote Time, Boss Phase Clamps, and `-8.5 dB` WebAudio ducking onto any existing one-shot `gpt-6.3-astra` game.

---

## 🔗 Sister Repositories & Production Resources

- 🎮 **[gameskill.dev](https://gameskill.dev?utm_source=github&utm_medium=footer&utm_campaign=awesome-gpt-6.3-astra-games)** — 28 playable 60fps Game-Feel Labs, 140+ free `SKILL.md` specs, and 12 production Pro Packs (Godot 4 / Unity C# / Web source ZIPs + 89 WAV SFX + 12 VFX shaders).
- ⭐ **[gdfsdjj145/awesome-game-skill](https://github.com/gdfsdjj145/awesome-game-skill)** — Main curated directory of AI game-development Agent Skills, MCP servers, and 60fps interactive labs.
- 🎄 **[Advent of Game Feel (Dec 9–25)](https://gameskill.dev/advent?utm_source=github&utm_medium=footer&utm_campaign=awesome-gpt-6.3-astra-games)** — Unwrap 1 free playable 60fps lab + MIT `SKILL.md` daily (`XMAS20` for 20% off Pro → `$39.20/yr` / `$3.27/mo`).

## 🤝 Contributing & License

Built a cool game, shader, or Blender pipeline with `GPT-6.3 Astra`? Open a PR following [CONTRIBUTING.md](CONTRIBUTING.md)! Licensed under [MIT](LICENSE).
