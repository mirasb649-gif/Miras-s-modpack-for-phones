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
> Both **MMFP** (Main) and **MMFP Lite** are available in the **Versions** tab on Modrinth.
> This GitHub repository is the official **open configuration reference, documentation hub, and issue tracker**.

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

## Why MMFP?

**MMFP (Miras's Modpack for Phones)** is a Fabric client-side modpack designed specifically for mobile devices (Android/iOS), while also being suitable for low-end PCs. Its goal is to provide a fast, stable, visually appealing, and convenient Minecraft Java experience on smartphones by combining carefully selected performance mods, optimized default settings, and useful quality-of-life improvements.

Mods and configurations are tested on real mobile hardware with ARM thermal limits, big.LITTLE CPUs, and 3–4 GB RAM budgets in mind — balancing frame pacing, stability, and visual quality without conflicting mod duplicates.

> Prefer a lighter Minecraft experience? Try **MMFP Lite**, which retains the core performance optimizations, lightweight QoL features, and resource packs while removing more demanding and optional features.

---

## 🚀 Performance First

MMFP comes with pre-configured graphics settings and tuned mod configurations designed specifically for mobile devices out of the box. Every modified file included in the `.mrpack` archives is mirrored transparently in [`configs/`](./configs/README.md).

<details>
<summary>Performance improvements include:</summary>

- Reduced memory usage (`FerriteCore`, `ModernFix` dynamic resources, capped `Xaero` region cache)
- Optimized rendering and optional sharp-UI 3D resolution scaling (`RenderScale`)
- Controlled chunk mesh threads (`chunk_builder_threads: 2`) for ARM big.LITTLE stability
- Optimized game logic and block entity rendering
- Reduced unnecessary CPU/GPU work without breaking vanilla gameplay
- Improved responsiveness and more consistent frame pacing

</details>

<details>
<summary>Performance &amp; optimization mods:</summary>

- **Sodium**
- **Lithium**
- **ModernFix**
- **FerriteCore**
- **ImmediatelyFast**
- **RenderScale** — **Settings:** `U` *(or via Video Settings; defaults to `100%` to avoid double downscaling)*
- **Entity Culling**
- **More Culling**
- **Better Block Entities**
- **Fast Noise**
- **BadOptimizations**
- **FastQuit**
- **Podium** *(launch compatibility for PojavLauncher forks and Amethyst Launcher)*

</details>

---

## 🛠️ Quality of Life

MMFP includes a carefully selected set of QoL features that improve everyday gameplay without unnecessarily increasing load on mobile hardware. MMFP Lite retains lightweight conveniences while excluding more demanding additions.

<details>
<summary>Included QoL features:</summary>

**Available in both MMFP and MMFP Lite:**

- **Mod Menu** (view installed mods and access their settings)
- **AppleSkin** (additional hunger and saturation information)
- **ZoomX** (zoom) — **Zoom:** `V`
- **Durability Tooltip** (numerical item durability)
- **Status Effect Bars** (progress bars showing remaining status effect durations)
- **Language Reload** (faster language reloading and language fallbacks)

**Additional features in the main MMFP edition:**

- **Continuity** (connected textures)
- **Xaero's World Map** (fullscreen world map and navigation) — **Open map:** `M`
- **LambDynamicLights** (dynamic lighting from held items and other light sources)

</details>

---

## 🎨 Additional Features

The main MMFP edition includes an optional pre-configured shader pack, while both MMFP and MMFP Lite include the same curated collection of lightweight resource packs.

<details>
<summary>Pre-configured shader (MMFP only):</summary>

- **Iris Shaders:** Provides support for shader packs.
- **Miniature Shader:** A lightweight shader configured specifically for MMFP (`Profile: Low`, `shadowMapResolution=256`, `maxShadowRenderDistance=5`, player-only entity shadow, hand dynamic lighting off).
- **Toggle shaders:** `K`

The shader is disabled by default to avoid additional graphics load.

</details>

<details>
<summary>Built-in Resource Packs (both editions):</summary>

- **Translations for Sodium** *(enabled by default)*
- **Low On Fire** *(cleaner screen when burning)*
- **Default Dark Mode** *(eye-friendly dark interfaces)*
- **Low Shield** *(lowered position of the shield)*

</details>

---

## ⚡ MMFP vs MMFP Lite

**MMFP** is the main edition offering a balanced mix of performance, visual enhancements, and extra gameplay features, while **MMFP Lite** strips out heavier optional components for maximum simplicity and lower resource usage.

| Feature | MMFP | MMFP Lite |
| :--- | :---: | :---: |
| **Core Performance Mods** | ✅ | ✅ |
| **Optimized Configurations** | ✅ | ✅ |
| **Lightweight QoL Mods** | ✅ | ✅ |
| **Xaero's World Map** | ✅ | ❌ |
| **Dynamic Lighting** | ✅ | ❌ |
| **Connected Textures Support** | ✅ | ❌ |
| **Included Shader Support** | ✅ | ❌ |
| **All Resource Packs** | ✅ | ✅ |
| **Simplified Feature Set** | ❌ | ✅ |

See [`MODLIST.md`](./MODLIST.md) for the full version matrix across Minecraft `26.1.2`, `26.2`, and `26.3` (plus `4.0.0-beta.1` Beta on `26.4.1`).

---

## 📲 Installation

<details>
<summary>Direct installation via launcher (Recommended):</summary>

1. Open a compatible launcher (such as **MojoLauncher**, **Zalith Launcher**, **Amethyst Launcher**, **FoldCraft Launcher**, or another launcher with Modrinth / `.mrpack` support).
2. Click **"Create Instance"**.
3. Go to **"Download a Modpack"**.
4. Search for `Miras's Modpack for Phones` (or `MMFP`).
5. Select the **MMFP** or **MMFP Lite** release matching your desired Minecraft version (`3.5.0` for `26.3`, `2.10.0` for `26.2`, `1.5.0` for `26.1.2`, or `4.0.0-beta.1` Beta for `26.4.1`).
6. Click **"Install / Download"**.

> Exact menu names may vary slightly depending on your launcher.

</details>

<details>
<summary>Manual .mrpack import:</summary>

1. Download the **MMFP** or **MMFP Lite** `.mrpack` file for your Minecraft version from [Modrinth Versions](https://modrinth.com/modpack/mirass-modpack-for-phones/versions).
2. In your launcher, choose **"Import .mrpack"** and select the downloaded file.

⚠️ **Important:** Do not unzip the `.mrpack` file like a regular ZIP archive; compatible launchers import it directly as a complete modpack package.

</details>

---

## 🎮 Recommended Renderers

Choosing an appropriate graphics renderer in your mobile launcher has a major impact on frame rates, stability, and shader compatibility.

| Renderer | FPS / Performance | Shaders (`Miniature Shader`) | Recommendation |
| :--- | :---: | :---: | :--- |
| **Freedreno (KGSL)** | ⚡ High | ✅ Full support (with shadows) | **Best for main MMFP with shaders** *(Snapdragon / Adreno devices)* |
| **LTW (OpenGL ES 3)** | 🚀 Highest | ⚠️ Partial (missing shadows) | **Best for maximum FPS without shaders, MMFP Lite &amp; non-Adreno GPUs** |
| **Zink (Vulkan)** | ❌ Low | ✅ Full support | **Not recommended** due to significantly lower performance |

- **Playing with shaders?** Select **Freedreno (KGSL)** on Snapdragon (Adreno) devices for full shader and shadow support.
- **Playing without shaders or using MMFP Lite?** Select **LTW (OpenGL ES 3)** for the highest overall FPS (also the primary choice for MediaTek / Mali and Exynos devices).
- **Avoid Zink (Vulkan):** Although shaders render accurately, overall FPS is noticeably lower compared to Freedreno and LTW.

⚠️ **Important:** Legacy **GL4ES / Holy GL4ES** renderers are **not supported** by modern Sodium and will crash on startup — always use **Freedreno (KGSL)**, **LTW (OpenGL ES 3)**, or **MobileGlues**.

ℹ️ **Minecraft `26.1.2` note:** On `26.1.2`, the `LTW` renderer has a known driver crash (`libltw.so` PBO/BGRA texture upload bug) with **Xaero's World Map** in the main MMFP edition. On `26.1.2`, use **Freedreno (KGSL)** or **MobileGlues** for main MMFP, or choose **MMFP Lite** if playing on **LTW**. *(Minecraft `26.2+` works cleanly with `LTW` in both editions.)*

> Tested on **Samsung Galaxy S24 Ultra** (Snapdragon 8 Gen 3 / Adreno) in MojoLauncher. Available renderers may vary across launchers and Android versions.

---

## 💡 RAM Allocation &amp; Java Arguments

- **RAM:** **3 GB minimum**, **4 GB recommended** for most smartphones with sufficient system RAM. Never allocate your device's entire physical RAM to Minecraft.

<details>
<summary>Minecraft 26.1+ (Java 25) JVM arguments:</summary>

```text
-XX:+UseZGC -XX:+UseCompactObjectHeaders -XX:+UseStringDeduplication
```

- **ZGC** reduces garbage collection pauses and improves frame pacing.
- **Compact Object Headers** reduce Java heap memory overhead.
- **String Deduplication** saves additional memory by sharing duplicate strings.

> Configure RAM separately using your launcher's RAM slider. Do not add `-Xms` or `-Xmx` manually.

</details>

---

## Repository Structure

```text
.
├── assets/                   # Pure vector branding (icon & banner in SVG/PNG)
├── configs/
│   ├── main/overrides/       # All 12 tuned config files shipped in MMFP (Main)
│   ├── lite/overrides/       # All 7 tuned config files shipped in MMFP Lite
│   └── README.md             # Engineering rationale for every config & exclusion
├── .github/ISSUE_TEMPLATE/   # Structured bug/crash report & feedback forms
├── MODLIST.md                # Full component & version matrix (26.1.2 / 26.2 / 26.3)
├── LICENSE                   # CC BY-NC-SA 4.0
└── README.md                 # Project overview & setup guide
```

---

## Support &amp; Bug Reports

Found a crash, rendering glitch, or performance regression?

1. Make sure you are running a supported renderer (**Freedreno (KGSL)**, **LTW (OpenGL ES 3)**, or **MobileGlues** — not `GL4ES`).
2. Open an issue using the **[Bug / Crash Report form](https://github.com/mirasb649-gif/Miras-s-modpack-for-phones/issues/new/choose)**.
3. Include your device model/SoC, launcher, renderer, MMFP version/edition, and your `latest.log` / `hs_err_pid.log`.

---

## Credits &amp; License

- Thanks to the creators of all the resource packs, shader packs, performance mods, and QoL mods included in MMFP.
- **License:** [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](./LICENSE).
