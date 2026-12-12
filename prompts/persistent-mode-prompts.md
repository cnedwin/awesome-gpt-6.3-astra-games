# Reproducible GPT-6.3 Astra (`gpt-6.3-astra`) Game & 3D World Prompts

These three battle-tested prompt templates synthesize the exact workflows behind the top viral **GPT-6.3 Astra** launches of December 12, 2026 (Blender-Python procedural mesh generation, multi-subagent Persistent Mode visual critique loops, and zero-external-asset WebAudio synthesis) — **upgraded with GameSkill's 60fps Game-Feel guardrails** so your build actually *plays* as good as it looks.

> 💡 **Pro Tip**: Run `npx skills add gdfsdjj145/awesome-gpt-6.3-astra-games` in Codex / Claude Code / Cursor first so `gpt-6.3-astra` automatically loads the `SKILL.md` 60fps invariants and `< 272K` input-token guard.

---

## Prompt 1 — Zero-External-Asset Blender-Python → Three.js Action Game (`< 10 MB`)

*Inspired by `@TokenGremlin`'s 50-minute 9.86 MB Storm City Zombie Survival & `@kimmonismus`'s GILT TIDE, upgraded with Sifu 2-Token Horde AI + 5-Layer Hit Feel + `-8.5dB` WebAudio Ducking.*

```text
Build a complete, browser-playable 3D [GENRE / THEME, e.g., neon-storm urban survival / naval cannon battle] game in Three.js with ZERO external paid assets, keeping total bundle size under 10 MB and locked 60fps (`drawCalls <= 120`).

Execute strictly in 3 passes using Persistent Mode:

PASS 1 — 60fps Greybox & Game-Feel Core (Before Any Blender Meshes):
1. Fixed timestep `dt = 1/60` (clamp tab-blur `dt <= 0.05s`) with zero per-frame Vector3/Quaternion heap allocations inside `requestAnimationFrame`.
2. Combat & Movement Feel:
   - Frame-1 Dodge/Evade I-Frames (`300ms` hurtbox disabled, `200ms` vulnerable recovery tail).
   - 5-Layer Hit Feel on every hit: physical gap closure (`0px` air-swing ban), `100ms` Hit-Stop freeze (`133ms` on crits/explosions), `2-frame` pure white unlit flash + `4-frame` accent flash, critically damped knockback spring, and `±18px` staggered damage popups.
   - Global `AttackTokenPool` (`maxMeleeTokens = 2`, `maxRangedTokens = 1`) so 20+ enemies flank/circle menacingly instead of attacking on the exact same frame.
3. Procedural WebAudio 4-Bus Mixer:
   - Synthesize all SFX (impacts, weapons, footsteps, thunder/wind ambience) via WebAudio API.
   - Route through 4 buses (`Combat`, `UI`, `Ambience`, `BGM`) into a master `DynamicsCompressorNode`, ducking `Ambience` + `BGM` by `-8.5 dB` (`15ms` attack / `220ms` release) on heavy impacts and capping identical SFX at `maxPolyphony = 4` with `±6%` pitch detune.

PASS 2 — Procedural Blender-Python `.glb` Asset Pipeline:
1. Write headless Python scripts (`blender --background --python`) to generate original stylized low-poly PBR meshes (`<= 6,000` tris for rigged characters, `<= 1,200` tris for props).
2. Lock every root pivot strictly at ground-contact `(0, 0, 0)`, `1 unit = 1m`, apply transforms, export compressed `.glb`, and record metadata in a compact `< 4 KB` `SCENE_MANIFEST.json` (never dump raw `.gltf` JSON into chat context).
3. Batch repeated props, debris, and horde enemies via `THREE.InstancedMesh`.

PASS 3 — Visual & Frame-Time Critique Loop:
1. Render 4 multi-angle gameplay screenshots + capture FPS/draw-call telemetry in headless Chromium.
2. Self-critique silhouette readability, lighting contrast, ground-contact shadows, and HUD clarity; iterate until zero floating meshes and steady 60fps.
```

- **Compare your result against live 60fps reference benchmarks**:
  - [Sifu 2-Token Horde Attack Director Lab (`gameskill.dev/labs/attack-token-queue`)](https://gameskill.dev/labs/attack-token-queue?utm_source=github&utm_medium=prompts&utm_campaign=awesome-gpt-6.3-astra-games)
  - [5-Layer Combat Hit-Feel Lab (`gameskill.dev/labs/hit-feel`)](https://gameskill.dev/labs/hit-feel?utm_source=github&utm_medium=prompts&utm_campaign=awesome-gpt-6.3-astra-games)
  - [Dodge Roll Frame-1 Hurtbox I-Frames Lab (`gameskill.dev/labs/dodge-roll-iframes`)](https://gameskill.dev/labs/dodge-roll-iframes?utm_source=github&utm_medium=prompts&utm_campaign=awesome-gpt-6.3-astra-games)

---

## Prompt 2 — Persistent Mode 3D Historical / World Reconstruction + Subagent Critique Loop

*Inspired by `@Khazix0918`'s 3-hour 3D 《清明上河图》 Northern Song World & `@Dimillian`'s 1851 Crystal Palace Blender reconstruction.*

```text
Reconstruct [HISTORICAL SCENE / PAINTING / ARCHITECTURE, e.g., Song-dynasty Bianjing Rainbow Bridge market / 1851 London Crystal Palace] as a true navigable 3D world in Blender via Python scripting, targeting both a 60s cinematic camera tour AND a real-time WebGL/Three.js walkthrough export.

Workflow requirements (Persistent Mode):
1. Macro-to-Micro Blockout: Establish terrain elevation, waterway/street splines, hero landmark proportions, and golden-hour + warm-lantern dual lighting before detailing props.
2. Multi-Angle Visual Self-Critique Loop:
   - After each major pass, render 6 diagnostic cameras (wide aerial, bridge/street eye-level, water reflection close-up, interior lantern glow, wireframe density check, silhouette depth pass).
   - Inspect every render strictly for "cheap CG giveaways": plastic roughness (`roughness` lacks micro-variation), floating props above ground/water, repetitive clone transforms, flat ambient lighting, or clipped geometry.
   - Fix every visual defect in Python and re-render until lighting, atmospheric fog, and material weathering look film-grade.
3. Real-Time Export Pass:
   - Bake LOD groups + instanced prop transforms + frustum-cullable chunks so the scene can also run interactively at 60fps in Three.js / Godot 4.
```

- **Live 60fps Optimization & Blender Skills**:
  - [Frustum Culling & Viewport Budget Lab (`gameskill.dev/labs/frustum-culling`)](https://gameskill.dev/labs/frustum-culling?utm_source=github&utm_medium=prompts&utm_campaign=awesome-gpt-6.3-astra-games)
  - [Blender Game Optimization Skill (`gameskill.dev/skills/blender-game-optimization`)](https://gameskill.dev/skills/blender-game-optimization?utm_source=github&utm_medium=prompts&utm_campaign=awesome-gpt-6.3-astra-games)

---

## Prompt 3 — One-Command 60fps "De-Float" Retrofit for Existing One-Shot GPT-6.3 Games

*Already generated a one-shot game with GPT-6.3 Astra that compiles cleanly but feels floaty, unfair, or laggy? Paste this retrofit prompt:*

```text
Audit our existing game codebase against the 5 production Game-Feel invariants and fix every failing check without breaking existing art or core loop:

1. Traversal Input Forgiveness: Replace raw `isGrounded` jump checks with `110ms` Coyote Time + `100ms` Jump Buffer + variable jump-release velocity cut (`0.45x`).
2. Combat Impact: Add `83–133ms` Hit-Stop on contact, `2f` pure-white + `4f` accent hit flash, zero-air-swing gap bridge, critically damped knockback recovery, and `±18px` staggered damage numbers.
3. Fair Multi-Enemy Pacing: Gate simultaneous enemy attacks behind a global `2-Token` melee / `1-Token` ranged queue; make waiting enemies strafe or flank.
4. Boss Phase Integrity: Hard-clamp Boss HP at phase transition thresholds (`Math.max(thresholdHp, hp - dmg)`) so high burst DPS cannot skip Phase 2 or trigger state desyncs.
5. Frame & Audio Hygiene: Eliminate per-frame allocations inside the render loop, batch repeated meshes, and add `-8.5 dB` combat-priority audio ducking + `maxPolyphony = 4`.

Report a Before/After metrics table (FPS, draw calls, hit-stop ms, input forgiveness window, max simultaneous attackers) when finished.
```

- **Test all 28 playable 60fps A/B labs side-by-side**: **[gameskill.dev/game-feel-skill](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=prompts&utm_campaign=awesome-gpt-6.3-astra-games)**
