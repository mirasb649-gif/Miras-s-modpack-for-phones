# MMFP Open Configurations (`overrides/`)

Every `.mrpack` release of **MMFP** and **MMFP Lite** ships **only** intentionally tuned configuration files — zero unedited auto-generated config bloat.

The current active releases (**`3.5.0`** for `26.3`, **`2.10.0`** for `26.2`, and **`1.5.0`** for `26.1.2`) share identical `overrides/` files within each edition:

- **`configs/main/overrides/`** — **12 files** (Main `MMFP` edition)
- **`configs/lite/overrides/`** — **7 files** (`MMFP Lite` edition)

---

## Shared Configs (Both `MMFP` & `MMFP Lite` — 7 files)

### `options.txt`
Balanced mobile baseline (not a broken "potato" preset):
- **Distance:** `renderDistance:5`, `simulationDistance:5`
- **Visual balance:** `ao:true` (Smooth Lighting), `biomeBlendRadius:1` (`3x3`), `particles:1` (Decreased), `entityDistanceScaling:0.75` (`75%`), `mipmapLevels:1` (`1x`), `weatherRadius:6`, `renderClouds:"false"`, `vignette:false`, `cutoutLeaves:false`
- **Draw-call savings:** `entityShadows:false` (avoids extra flat shadow quads in mob clusters/farms)
- **Frame rate & display:** `maxFps:120`, `enableVsync:false`, `guiScale:5`, `bobView:false`, `operatorItemsTab:true`
- **Launcher safety:** explicit `fullscreen:false` (prevents mobile launchers like MojoLauncher from appending a legacy invalid `fullscreen:off` line)
- **Default resource packs:** only `Translations for Sodium` (`file/SodiumTranslations.zip`) enabled out of the box
- **Hotkeys:** `V` (`ZoomX`), `U` (`RenderScale` options); Main edition adds `K` (`Iris` toggle shaders), `I` (shader pack menu), `R` (reload shaders), `M` (`Xaero's World Map`)

> **Tip for 60 Hz or budget devices:** Lower `maxFps` to `60` to reduce heat/throttling, and adjust `guiScale` if `5x` feels too large on `720p` screens.

### `config/sodium-options.json` & `config/sodium-extra-options.json`
- `"chunk_builder_threads": 2` — hard cap instead of automatic scaling (`0`). On ARM **big.LITTLE** smartphone SoCs, letting Sodium spawn too many mesh workers saturates efficiency cores, spikes thermals, and destabilizes frame pacing. Two dedicated threads leave breathing room for the main thread, render thread, and `ZGC`.
- `"pixel_filtering_mode": "NEAREST"`, `"chunk_build_defer_mode": "ALWAYS"`, `"animate_only_visible_textures": true`, `"use_fog_occlusion": true`, `"use_block_face_culling": true`, `"use_no_error_g_l_context": true`.
- `"steady_debug_hud": true` with `refresh_interval: 1` for readable diagnostics.

### `config/modernfix-mixins.properties`
- `mixin.perf.dynamic_resources=true` — loads block/item models lazily on demand instead of holding everything in RAM at startup. Significantly reduces startup time and peak heap usage within 3–4 GB mobile memory budgets.

### `config/moreculling.toml`
- `leavesCullingMode = "CHECK"` (`Check Surrounding`, `leavesCullingAmount = 2`) — trims hidden interior leaf faces while keeping vanilla tree silhouettes intact.
- `includeMangroveRoots = true`, `endGatewayCulling = true`, `rainCulling = true`, `paintingCulling = true`.
- `signTextCulling = false`, `useCustomItemFrameRenderer = false` — conservative defaults to prevent missing sign text or item-frame visual artifacts on servers.

### `config/BBEConfig.json` (Better Block Entities)
- `optimize.master: true` with fast rendering enabled for chests, shulkers, signs, decorated pots, bells, campfires, lecterns, shelves, and copper golem statues.
- `optimize.banner: false` — avoids rendering glitches with animated/layered banners on mobile OpenGL ES / Vulkan translation layers.

### `config/fastquit.toml`
- `renderSavingScreen = false`, `showToasts = false`, `showSavingTime = "FALSE"`, `backgroundPriority = 2` — keeps world-exit saving fast in the background without popup toasts cluttering narrow phone screens.

---

## Main Edition Only (`MMFP` — +5 files)

### `config/iris.properties`
- `shaderPack=miniature-shader-2.19.zip`, `enableShaders=false` — pre-binds the lightweight shader to hotkey `K` while keeping it off by default so first launch stays fast.
- `maxShadowRenderDistance=5` — aligns Iris's shadow pass strictly with MMFP's 5-chunk render distance (instead of Iris's default 32-chunk overhead).

### `shaderpacks/miniature-shader-2.19.zip.txt`
- `shadowMapResolution=256`, `shadowDistance=64.0`, `BLOCK_REFLECTIONS=0`, `SHADOW_DARKNESS=0.1`
- `HAND_DYNAMIC_LIGHTING=-1` (Off) — avoids duplicating dynamic hand lighting already provided by `LambDynamicLights`.
- Tuned water clarity (`WATER_A=0.95`, `WATER_B=1.9`, `WATER_BRIGHTNESS=0.55`).

### `config/lambdynlights.toml`
- `mode = "fastest"`, `chunk_rebuild_scheduler = "culling"`
- `entities = false`, `water_sensitive_check = false`, `tnt = "off"` — keeps held/self lighting smooth while eliminating expensive per-entity and water checks on mobile CPUs.

### `config/xaero/world-map/client.cfg` & `profiles/default.cfg`
- `max_loaded_regions = 50` — hard RAM cap preventing runaway map memory growth.
- `map_writing_distance = 1` — reduces background flash-storage write pressure on phones.
- `biome_blending = false`, `footsteps = false`, `terrain_slopes = 3`, `cave_mode_toggle_timer = 2.0`, `skip_world_render = true` — minimizes CPU overhead when rendering and updating map tiles.

---

## Key Design Decisions & Intentionally Excluded Mods

- **Why `RenderScale` defaults to `100%`:** Mobile launcher users frequently already enable their launcher's built-in *Resolution Scaler* (e.g., `60–75%`). Shipping RenderScale below `100%` by default would trigger double downscaling and blur the screen. Setting the launcher scaler to `100%` and adjusting `RenderScale` via `U` gives sharp pixel-crisp UI and HUD while accelerating the 3D world.
- **`C2ME` (removed in `3.2.0` / `2.8.0` / `1.3.0`):** Even after tuning parallelism (`3`) and `lowMemoryMode = true`, real-device tests showed C2ME caused worse frame-pacing stability on mobile ARM CPUs compared to the vanilla chunk scheduler with `Lithium`.
- **`Clumps` (excluded):** Redundant since vanilla Minecraft (`1.17+`) natively merges nearby XP orbs.
- **`Alternate Current` (excluded):** Avoided to preserve 100% vanilla redstone mechanics on multiplayer servers and technical contraptions.
- **No duplicate leaf-culling mods:** Only `More Culling` is used rather than stacking conflicting leaf cullers (`Cull Leaves` + `Sodium Leaf Culling` + `More Culling`).
