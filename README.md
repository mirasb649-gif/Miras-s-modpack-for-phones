![Miras's Modpack for Phones (MMFP)](./assets/banner.png)

<p align="center">
  <a href="https://modrinth.com/modpack/mirass-modpack-for-phones">
    <img src="https://img.shields.io/modrinth/dt/mirass-modpack-for-phones?label=Modrinth%20Downloads&logo=modrinth&color=1bd96a&style=flat-square" alt="Modrinth Downloads" />
  </a>
  <a href="https://modrinth.com/modpack/mirass-modpack-for-phones/versions">
    <img src="https://img.shields.io/badge/Minecraft-26.1.2%20%7C%2026.2%20%7C%2026.3%20%7C%2026.4.1%20(Beta)-62b47a?style=flat-square" alt="Minecraft Versions" />
  </a>
  <a href="https://fabricmc.net/">
    <img src="https://img.shields.io/badge/Loader-Fabric%200.20.1-dbb692?style=flat-square" alt="Fabric Loader" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square" alt="License CC BY-NC-SA 4.0" />
  </a>
</p>

> **Official downloads and changelogs are hosted exclusively on [Modrinth](https://modrinth.com/modpack/mirass-modpack-for-phones).**
> This repository hosts MMFP's open config files, component matrix, documentation, and issue tracker.

<p align="center">
  <a href="https://modrinth.com/modpack/mirass-modpack-for-phones"><b>Download on Modrinth</b></a>
  &nbsp;•&nbsp;
  <a href="./configs/README.md"><b>Open Configs (<code>configs/</code>)</b></a>
  &nbsp;•&nbsp;
  <a href="./MODLIST.md"><b>Component Matrix (<code>MODLIST.md</code>)</b></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/mirasb649-gif/Miras-s-modpack-for-phones/issues/new/choose"><b>Report an Issue</b></a>
</p>

---

**MMFP (Miras's Modpack for Phones)** is a client-side Fabric modpack built and tested for Minecraft Java on smartphones (Android/iOS), and equally at home on low-end PCs. Instead of stacking every optimization mod on Modrinth, MMFP uses a conflict-free mod list with custom configs tuned for mobile CPUs, 3–4 GB RAM budgets, and high-DPI phone screens.

**MMFP Lite** is a lighter edition available alongside the main release in the **Versions** tab on Modrinth. It keeps the core optimization mods, mobile configs, lightweight QoL tools, and all resource packs, without shaders, dynamic lighting, connected textures, or the world map.

---

## Performance & Mobile Tuning

Every modified game and mod config file included in the `.mrpack` archives is mirrored openly in [`configs/`](./configs/README.md):

- **Mobile CPU thread control:** Sodium chunk mesh building is capped to `2` threads so ARM big.LITTLE smartphone chips do not saturate efficiency cores or throttle under movement.
- **Sharp UI with 3D RenderScale (`U`):** Lower internal 3D render resolution to boost FPS on high-resolution screens while keeping menus, text, and touch controls crisp. Defaults to `100%` so it never double-scales with launcher resolution sliders.
- **Low RAM and storage overhead:** Lazy model loading via ModernFix, reduced mipmap atlas footprint (`1x`), and capped region caching / disk writes in Xaero's World Map.
- **No duplicate or vanilla-breaking mods:** Conflicting culling duplicates, redundant XP mergers, and non-vanilla redstone replacements are excluded; `.mrpack` archives include only manually modified config files.

<details>
<summary>Included performance &amp; compatibility mods</summary>

- **Sodium** (+ **Sodium Extra** &amp; **Reese's Sodium Options**)
- **Lithium**
- **ModernFix**
- **FerriteCore**
- **ImmediatelyFast**
- **RenderScale** (settings key: `U`, or via Video Settings)
- **Entity Culling**
- **More Culling**
- **Better Block Entities**
- **Fast Noise**
- **BadOptimizations**
- **FastQuit**
- **Podium** (launch compatibility for PojavLauncher forks and Amethyst Launcher)

</details>

---

## Quality of Life & Visuals

Both editions include lightweight HUD utilities and 4 built-in resource packs (only **Translations for Sodium** is enabled by default). The main **MMFP** edition adds connected textures, a world map, dynamic lighting, and an optional pre-tuned shader pack (disabled by default; toggle with `K`).

<details>
<summary>QoL mods, shader &amp; resource packs</summary>

**Included in both MMFP and MMFP Lite:**

- **Mod Menu** (mod list and configuration screens)
- **AppleSkin** (hunger and saturation overlay)
- **ZoomX** (zoom, key: `V`)
- **Durability Tooltip** (numeric item durability)
- **Status Effect Bars** (remaining duration bars on HUD)
- **Language Reload** (fast language switching and fallbacks)

**Main MMFP edition only:**

- **Xaero's World Map** (fullscreen world map, key: `M`)
- **LambDynamicLights** (dynamic lighting set to `Fastest`, entity/water checks disabled)
- **Continuity** (connected textures)
- **Iris Shaders** + **Miniature Shader** (configured to `Low` profile with 5-chunk shadow cap and duplicate hand lighting off; toggle key: `K`)

**Built-in resource packs (both editions):**

- **Translations for Sodium** *(enabled by default)*
- **Default Dark Mode** *(dark UI theme)*
- **Low On Fire** *(lower burning overlay)*
- **Low Shield** *(lower held shield position)*

</details>

---

## MMFP vs MMFP Lite

| Feature | MMFP | MMFP Lite |
| :--- | :---: | :---: |
| **Core Performance Mods** | ✅ | ✅ |
| **Tuned Mobile Configurations** | ✅ | ✅ |
| **Lightweight QoL Mods** | ✅ | ✅ |
| **Built-in Resource Packs (4)** | ✅ | ✅ |
| **Xaero's World Map (`M`)** | ✅ | ❌ |
| **Dynamic Lighting** | ✅ | ❌ |
| **Connected Textures** | ✅ | ❌ |
| **Shader Support (`Miniature Shader`, `K`)** | ✅ | ❌ |

See [`MODLIST.md`](./MODLIST.md) for the full component matrix across Minecraft `26.1.2`, `26.2`, and `26.3` (plus `4.0.0-beta.1` Beta on `26.4.1`).

---

## Installation

Install directly from the built-in Modrinth catalog in **MojoLauncher**, **Zalith Launcher**, **Amethyst Launcher**, **FoldCraft**, or any `.mrpack`-compatible launcher, or import a downloaded `.mrpack` file manually.

<details>
<summary>Direct installation via launcher</summary>

1. Open your launcher and tap **Create Instance** (menu names vary slightly by launcher).
2. Open **Download a Modpack** / **Modrinth**.
3. Search for `Miras's Modpack for Phones` or `MMFP`.
4. Pick the **MMFP** or **MMFP Lite** release (`3.5.0` for `26.3`, `2.10.0` for `26.2`, `1.5.0` for `26.1.2`, or `4.0.0-beta.1` Beta for `26.4.1`) and tap **Install**.

</details>

<details>
<summary>Manual .mrpack import</summary>

1. Download the **MMFP** or **MMFP Lite** `.mrpack` file for your Minecraft version from [Modrinth Versions](https://modrinth.com/modpack/mirass-modpack-for-phones/versions).
2. In your launcher, select **Import .mrpack** and choose the downloaded file.

> **Important:** Do not extract the `.mrpack` file as a `.zip` archive. Import the `.mrpack` package directly through your launcher.

</details>

---

## Mobile Renderers

Modern Sodium requires an OpenGL 3.2+ / Vulkan mobile renderer: use **Freedreno (KGSL)**, **LTW (OpenGL ES 3)**, or **MobileGlues**. Legacy **GL4ES / Holy GL4ES** renderers are unsupported and crash on startup.

| Renderer | Performance | Shaders (`Miniature Shader`) | Best Use Case |
| :--- | :---: | :---: | :--- |
| **Freedreno (KGSL)** | High | Full support (with shadows) | **Main MMFP with shaders** *(Snapdragon / Adreno only)* |
| **LTW (OpenGL ES 3)** | Highest | Partial (no shadows) | **Maximum FPS without shaders, MMFP Lite &amp; Mali / Exynos GPUs** |
| **Zink (Vulkan)** | Low | Full support | **Not recommended** (much lower FPS) |

- **With shaders on Snapdragon (Adreno):** pick **Freedreno (KGSL)** for full shadow support.
- **Without shaders, on MMFP Lite, or on MediaTek (Mali) / Exynos:** pick **LTW (OpenGL ES 3)** for the highest raw FPS.

> **Minecraft `26.1.2` + `LTW` note:** On `26.1.2`, `libltw.so` has a PBO/BGRA texture upload crash with **Xaero's World Map** in main MMFP. On `26.1.2`, use **Freedreno (KGSL)** / **MobileGlues** for main MMFP, or run **MMFP Lite** if using **LTW**. Minecraft `26.2+` works cleanly with `LTW` in both editions.
>
> *Tested on Samsung Galaxy S24 Ultra (Snapdragon 8 Gen 3 / Adreno 750) in MojoLauncher. Available renderers depend on your launcher and Android build.*

---

## RAM & Java Arguments

- **RAM allocation:** **3 GB minimum**, **4 GB recommended** on devices with 8 GB+ system RAM. Never assign all physical RAM to Minecraft; Android, the launcher, and the GPU driver need free memory outside the Java heap.
- **JVM arguments:** Modern launchers pick the required Java runtime automatically. Optional flags below cut garbage-collection pauses and heap usage on phones:

<details>
<summary>Java 25 arguments (Minecraft 26.1+)</summary>

```text
-XX:+UseZGC -XX:+UseCompactObjectHeaders -XX:+UseStringDeduplication
```

- `-XX:+UseZGC`: low-pause garbage collector for steadier frame pacing.
- `-XX:+UseCompactObjectHeaders`: shrinks object header overhead in the Java heap.
- `-XX:+UseStringDeduplication`: deduplicates identical strings in memory.

Paste into your launcher's **Java Arguments / JVM Arguments** field. Set RAM via the launcher's RAM slider rather than adding `-Xms` or `-Xmx` manually.

</details>

---

## Repository Structure

```text
.
├── assets/                   # Pure vector branding (icon & banner in SVG/PNG)
├── configs/
│   ├── main/overrides/       # All 12 tuned config files shipped in MMFP (Main)
│   ├── lite/overrides/       # All 7 tuned config files shipped in MMFP Lite
│   └── README.md             # Technical notes for every config & exclusion
├── .github/ISSUE_TEMPLATE/   # Structured bug/crash report & feedback forms
├── MODLIST.md                # Full component & version matrix (26.1.2 / 26.2 / 26.3)
├── LICENSE                   # CC BY-NC-SA 4.0
└── README.md                 # Project overview & setup guide
```

---

## Bug Reports

1. Confirm you are using a supported renderer (**Freedreno (KGSL)**, **LTW (OpenGL ES 3)**, or **MobileGlues**, not `GL4ES`).
2. Open an issue via the **[Bug / Crash Report form](https://github.com/mirasb649-gif/Miras-s-modpack-for-phones/issues/new/choose)**.
3. Include your device model/SoC, launcher, renderer, MMFP version/edition, and your `latest.log` / `hs_err_pid.log`.

---

## Credits & License

- Thanks to the authors of every mod, resource pack, and shader pack included in MMFP.
- **License:** [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](./LICENSE).
