# 🕳️ 3D Supermassive Black Hole (SMBH) Relativistic Simulator (WebGL2)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0A84FF?style=flat-square&logo=github)](https://kenzohikari.github.io/smbh-3d-relativistic-simulator/)
![Three.js](https://img.shields.io/badge/Three.js-v0.169.0-111827?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-GLSL%20ES%203.00%20%2B%20RGSS-0284C7?style=flat-square&logo=webgl&logoColor=white)
![Zero Build](https://img.shields.io/badge/Zero--Build-Single%20HTML-6366F1?style=flat-square&logo=html5&logoColor=white)
![UI](https://img.shields.io/badge/UI-Tailwind%20Glass%20HUD-0EA5E9?style=flat-square&logo=tailwindcss&logoColor=white)
![Language](https://img.shields.io/badge/Language-EN%20%2F%20ID-10B981?style=flat-square)

![Sagittarius A* 3D Relativistic Simulation Preview](./sgr-a.png)

An interactive, zero-build single-file HTML/WebGL2 simulator for exploring rotating Kerr supermassive black holes in real time. The engine pairs a real-time spin-coupled GLSL ES 3.00 geodesic raymarcher with exact analytical Kerr metric telemetry, 3D spacetime geometry overlays, and six presets (five observationally grounded astrophysical SMBHs plus the cinematic Gargantua profile).

> 🌐 **Live Demo (GitHub Pages):**  
> 🚀 **[Launch Simulator Live](https://kenzohikari.github.io/smbh-3d-relativistic-simulator/)** *(runs directly in any WebGL2-capable browser with no installation required)*

---

## 🌌 Astrophysical & Cinematic Presets

| Key | Object | Mass (`M☉`) | Default Spin (`a*`) | Accretion Regime / Profile | Distance |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | **Sagittarius A\*** | `4.30 × 10⁶` (`log10 = 6.633`) | `+0.90` | RIAF / ADAF (`230 GHz`) | `27,000 ly` |
| `2` | **Centaurus A** | `5.5 × 10⁷` (`log10 = 7.740`) | `+0.70` | RIAF + Limb-Brightened Jet | `12.4 Mly` |
| `3` | **M87\* (Pōwehi)** | `6.5 × 10⁹` (`log10 = 9.813`) | `+0.90` | RIAF / MAD + Jet | `54.8 Mly` |
| `4` | **TON 618** | `4.07 × 10¹⁰` (`log10 = 10.610`) | `+0.95` | Quasar Thin Disk (Blue-White UV/Optical) | `10.4 Gly (z=2.22)` |
| `5` | **Phoenix A\*** | `2.0 × 10¹⁰` (`log10 = 10.301`) | `+0.85` | UMBH / RIAF + Jet | `5.8 Gly (z=0.60)` |
| `6` | **Gargantua** *(Interstellar)* | `1.0 × 10⁸` (`log10 = 8.000`) | `+0.998` | Fictional DNGR Cinematic (`22°` Tilt) | `~10 Gly (Fictional)` |

*Note: Polar relativistic jets default to `OFF` across all six presets so the lensed accretion flow and photon ring remain unobstructed on first load. Default `a*` values for real SMBHs represent illustrative astrophysical model parameters (except Gargantua's canonical `+0.998`). Switching presets updates physical parameters while preserving your current camera angle and display toggles; press `Reset` to restore a preset's default framing, tilt, and display settings.*

---

## ✨ Key Features

### 📐 Signed Kerr Metric & Live Telemetry
- **Exact CODATA & IAU 2015 Constants:** Uses `GM☉ = 1.3271244 × 10²⁰ m³ s⁻²` and `c = 299,792,458 m s⁻¹` across a continuous signed Kerr spin range from `-0.998` (retrograde) to `+0.998` (prograde).
- **Real-Time Metric Readouts:** Computes the Schwarzschild radius (`R_s = 2r_g`), Kerr outer event horizon (`r_+`), equatorial photon orbit (`r_ph`, spanning `1.0` to `4.0 r_g`), Bardeen-Press-Teukolsky ISCO (`r_ISCO`), Novikov-Thorne radiative efficiency (`eta_NT`), and dynamic effective emission temperature (`T_eff`).

### 🔦 Custom GLSL ES 3.00 Relativistic Raymarching
- **Spin-Coupled Verlet Geodesic Integrator:** Traces photon paths with an effective-potential approximation and moderate Kerr D-shape shadow coupling (`0.42 * uSpin * spinAlign`) aligned consistently with the 3D jet axis and metric contours, complementing the exact analytical Kerr metric readouts.
- **Winding-Free Accretion Disk & Photon Sub-Ring:** Resolves equatorial `y = 0` disk intersections at sub-step precision using winding-free dual-band orbital filaments (staying clean and crisp even at `2.0×-3.0×` simulation speed), smooth outer radial tapering, and a softened inner photon sub-ring (`rCrit * 1.008`) properly occluded by the foreground disk.
- **Doppler Beaming & Polar Jets:** Switch between **Cinematic (DNGR)** (mild Doppler attenuation matching *Interstellar*) and **Relativistic `g³·⁵`** Doppler brightness profiles, and toggle optional collimated polar relativistic jets with an adjustable power fader.
- **Cube-Face UV Lensed Starfield:** Renders a three-layer pinpoint starfield and galactic dust band using cube-face UV coordinates to eliminate voxel artifacts.

### 🧭 3D Metric Overlays & Spacetime Geometry
- **Horizon & Critical Orbit Contours:** Toggleable 3D line overlays showing the event horizon, photon sphere, and ISCO boundaries directly around the raymarched shadow.
- **Orbiting Clumps & Plasma Knots:** Instanced plasma clumps and orbiting test matter scaled to local gravitational radii (`r_g`).
- **Flamm's Paraboloid:** Toggleable 3D wireframe overlay illustrating the static Schwarzschild equatorial spatial curvature slice (`a* = 0`, `r >= R_s`) at constant coordinate time.

### ⚡ WebGL2 Pipeline, Anti-Aliasing & Power Management
- **Photon-Shell-Aware 5-Sample RGSS:** Runs a single call-site 5-sample rotated-grid supersampling loop with Karis perceptual tone-space averaging triggered adaptively along shadow edges, photon rings (`-0.998` through `+0.998`), and steep brightness gradients, keeping thin inner rings smooth on both desktop and mobile screens.
- **Adaptive AA & Mobile Desktop-Site Optimization:** Supports lazy-instantiated `SSAARenderPass` (`SSAA 2x`), `SMAAPass`, and half-resolution `UnrealBloomPass` inside `EffectComposer`. Automatically switches to `SMAAPass` on Firefox and Mobile Desktop-Site viewports (across all browsers) while enforcing a mobile pixel-budget cap in `getTargetPixelRatio()` to keep frame rates smooth.
- **Async Compilation & Idle Sleep:** Compiles shaders asynchronously via `renderer.compileAsync` behind a startup loader overlay, offers a `60 FPS` power-saver cap, and drops to `0 FPS` idle sleep whenever the simulation is paused or the browser tab is hidden.

### 🎛️ Camera Controls, Video Recorder, HUD & Persistence
- **Camera Dock & 3-Way Cinematic Tilt (`T`):** Includes four quick elevation angles (**Equator 3.8°**, **EHT 17°**, **Oblique 45°**, **Polar 85°**), hold-to-zoom **Zoom In / Zoom Out** buttons, spring-bounce recentering (`R`), a 3-state **22° Camera Tilt** cycle (`0°` / `+22°` Right / `-22°` Left), an expandable mobile Speed Dial FAB, and responsive portrait FOV scaling.
- **Built-In Canvas Video Recorder (`REC`):** Uses hardware-friendly WebCodecs (`VideoEncoder` + `VideoFrame`) with lazy-loaded `mp4-muxer` (`fastStart: 'in-memory'`) and automatic `MediaRecorder` fallback to export standard MP4 recordings (or WebM via fallback when MP4 encoding is unavailable) in **Full Screen**, **16:9 (`1920×1080`)**, or **9:16 (`1080×1920`)** at `30` or `60 FPS`, complete with local `YYYYMMDD-HHMMSS` timestamped filenames and live crop guides.
- **Clear Obsidian Crystal Glass UI & Ergonomic Sliders:** Uses pitch-black clear obsidian glass (`backdrop-filter: blur(18px) saturate(185%)`) with pure frosted crystal-white active highlights, spring-animated modals and popovers, custom SVG header emblems tailored to each SMBH preset, a collapsible inspector panel that adapts into a mobile bottom sheet below `1024 px` (with portrait desktop-site sizing), distraction-free Zen Mode (`H`), magnetic snap detents (`0.000` Spin and `1.0×` rates), `−` / `+` fine-step buttons, clickable spin ticks, and double-tap/double-click single-slider reset.
- **Bilingual Support & Local Persistence:** Instant **EN / ID** language switching stored synchronously in `localStorage`, paired with automatic simulation state persistence in IndexedDB (`SMBH_RelativisticLab_DB`).

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause simulation (enters `0 FPS` idle sleep when paused) |
| `F` | Toggle Fullscreen viewport |
| `C` | Toggle Simulation Controls panel |
| `H` | Toggle Zen Mode (hide / show HUD overlays) |
| `T` | Cycle cinematic camera tilt (`0°` / `+22°` Right / `-22°` Left) |
| `R` | Recenter camera with spring-bounce animation |
| `+` / `-` | Zoom In / Zoom Out |
| `J` | Toggle Polar Relativistic Jet |
| `1` - `6` | Switch SMBH preset (`Sgr A*`, `Cen A`, `M87*`, `TON 618`, `Phoenix A*`, `Gargantua`) |

---

## 🚀 Running Locally

Because the app loads **Three.js `0.169.0`** via ES Module `importmap` (`esm.sh`) and Tailwind CSS via CDN, no build step or package installation is needed:

1. Download or clone this repository.
2. Serve the directory over HTTP (required for ES Modules and IndexedDB):
   ```bash
   npx serve .
   # or
   python -m http.server 8000
   ```
3. Open `http://localhost:8000/index.html` in any WebGL2-capable browser (Chrome, Edge, Firefox, or Safari).

---

## 🛠️ Tech Stack & References

- **Rendering & Video:** WebGL2, Three.js (`v0.169.0`), `EffectComposer`, `RenderPass`, `SSAARenderPass`, `SMAAPass`, `UnrealBloomPass`, `OutputPass`, custom GLSL ES 3.00 shaders, WebCodecs (`VideoEncoder`), and `mp4-muxer` (`v5.1.3`).
- **UI & Storage:** Tailwind CSS CDN, clear obsidian crystal glass styling with frosted-white accents, `localStorage` (`smbh_lang`), and IndexedDB (`SMBH_RelativisticLab_DB`).
- **Scientific References:**
  - Bardeen, J. M., Press, W. H., & Teukolsky, S. A. (1972): Kerr ISCO & circular orbit equations.
  - Novikov, I. D., & Thorne, K. S. (1973): Radiative accretion efficiency `eta(a*)`.
  - James, O., von Tunzelmann, E., Franklin, P., & Thorne, K. S. (2015): Double Negative Gravitational Renderer (DNGR) for *Interstellar*'s Gargantua.
  - Event Horizon Telescope Collaboration (2019, 2021, 2022, 2024): `M87*`, `Centaurus A`, and `Sagittarius A*` observational parameters.
  - GRAVITY Collaboration (2023): `Sagittarius A*` mass (`4.297 × 10⁶ M☉`).
  - Ge, X. et al. (2019), Brockamp, M. et al. (2016), & King, A. (2016): `TON 618` and `Phoenix A*` mass estimates and thin-disk fragmentation limits.
