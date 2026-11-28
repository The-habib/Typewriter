<div align="center">
  <a href="https://typewriter-beta.vercel.app/#workbench">
    <img src="docs/assets/repo-banner.png" alt="Typewriter — Open-Source Mechanical Typewriter Keyboard for Android & Interactive 3D CAD Showcase" width="100%" />
  </a>

  <br /><br />

  <h1>Typewriter</h1>
  <p>
    <strong>Mechanical typewriter Android keyboard (Flutter + Kotlin IME &amp; Companion Studio) paired with an interactive Three.js + GLSL 3D CAD workbench.</strong>
  </p>

  <p>
    <a href="https://typewriter-beta.vercel.app/">Live 3D Studio</a> &bull;
    <a href="https://the-habib.github.io/Typewriter/">GitHub Pages</a> &bull;
    <a href="https://github.com/The-habib/Typewriter/releases/latest">Download Android APK</a> &bull;
    <a href="#interactive-mode-explorer">Interactive Modes</a> &bull;
    <a href="#3d-cad-workbench">3D CAD Workbench</a> &bull;
    <a href="#system-architecture">Architecture</a> &bull;
    <a href="#quick-start">Quick Start</a>
  </p>

  <p>
    <a href="https://typewriter-beta.vercel.app/">
      <img src="https://img.shields.io/badge/Launch-Interactive%203D%20Studio-b51d29?style=for-the-badge&logo=vercel&logoColor=white" alt="Launch Interactive 3D Studio" />
    </a>
    <a href="https://github.com/The-habib/Typewriter/actions/workflows/flutter-ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/The-habib/Typewriter/flutter-ci.yml?branch=main&label=Android%20CI&style=for-the-badge&logo=flutter&logoColor=white&color=02569B" alt="Android CI" />
    </a>
    <a href="https://github.com/The-habib/Typewriter/actions/workflows/web-ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/The-habib/Typewriter/web-ci.yml?branch=main&label=Web%203D%20CI&style=for-the-badge&logo=threedotjs&logoColor=white&color=14171f" alt="Web 3D CI" />
    </a>
    <a href="https://github.com/The-habib/Typewriter/releases/latest">
      <img src="https://img.shields.io/github/v/release/The-habib/Typewriter?style=for-the-badge&color=1b1e25&label=APK%20Release" alt="Latest Release" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge" alt="MIT License" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Android-InputMethodService-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android IME" />
    <img src="https://img.shields.io/badge/Dart%20%2B%20Kotlin-Flutter%203-02569B?style=flat-square&logo=kotlin&logoColor=white" alt="Flutter & Kotlin" />
    <img src="https://img.shields.io/badge/Three.js-React%2019%20%2B%20GLSL-000000?style=flat-square&logo=react&logoColor=61DAFB" alt="Three.js & React 19" />
    <img src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%C2%B7%20Zero%20Telemetry-14171f?style=flat-square" alt="100% Offline Privacy" />
  </p>
</div>

> [!TIP]
> **Try the Live Interactive UI:** Open [**typewriter-beta.vercel.app/#workbench**](https://typewriter-beta.vercel.app/#workbench) to type on the 3D keyboard with real mechanical WAV strikes, scrub the **6-tier exploded CAD slider**, switch **Crystal X-Ray / Inside View**, and swap between 4 brushed-metal finishes in real time.

---

## Live Interactive Previews

<div align="center">
  <table>
    <tr>
      <th align="center" width="50%">Android Mechanism Mode Switcher (<code>Classic</code> &bull; <code>Crystal</code> &bull; <code>Blueprint</code>)</th>
      <th align="center" width="50%">Three.js + GLSL 3D Studio (<code>Full Keys</code> &bull; <code>Split X-Ray</code> &bull; <code>Inside</code> &bull; <code>Exploded</code>)</th>
    </tr>
    <tr>
      <td align="center">
        <a href="#interactive-mode-explorer">
          <img src="docs/assets/preview-android-modes.gif" alt="Live Android mode switching between Classic, Crystal X-Ray, and Blueprint" width="100%" />
        </a>
        <br />
        <sub>Swipe live inside Android via the Companion App or Quick Studio Menu (<code>&#8862;</code>)</sub>
      </td>
      <td align="center">
        <a href="https://typewriter-beta.vercel.app/#workbench">
          <img src="docs/assets/preview-3d-cad.gif" alt="Three.js interactive CAD modes cycling through Full Keys, Split X-Ray, Inside View, and 6-Tier Exploded" width="100%" />
        </a>
        <br />
        <sub><a href="https://typewriter-beta.vercel.app/#workbench"><strong>Launch Interactive 3D Workbench &rarr;</strong></a></sub>
      </td>
    </tr>
  </table>
</div>

---

## Why Typewriter?

Most retro keyboard skins are flat textures pasted over generic keys. **Typewriter** engineers an authentic mechanical deck from the undercarriage up—**32 sculpted porcelain-dish keys**, **17 tempered steel lever bars**, **split gimbal C-arcs**, **hourglass Z-strut &amp; Shift slider blocks**, and **twin 12-turn Spacebar coil springs**—driven by deterministic spring-damper kinematics and 7 sampled mechanical WAVs.

| Subproject | Stack | Role |
| :--- | :--- | :--- |
| **[`app/`](app/)** | **Flutter + Kotlin** | Native Android `InputMethodService` keyboard + Companion App (`Classic`, `Crystal X-Ray`, `Blueprint`, `0.25×` Slow-Mo) |
| **[`web/`](web/)** | **React 19 + Three.js + GLSL** | Parametric 3D CAD showcase, procedural shaders, 6-tier explode choreography, and hybrid Web Audio synth |

---

## Interactive Mode Explorer

Explore all four updated screens from the **`app/`** build—plus click any expandable engineering tab below to inspect its kinematics and mechanical layers.

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <img src="docs/screenshots/companion-and-ime.png" alt="Typewriter Companion Studio and Classic IME" width="210" />
        <br />
        <sub><strong>Companion Studio</strong><br /><code>Classic &#124; Crystal &#124; Blueprint</code> &amp; <code>Slow-Mo</code></sub>
      </td>
      <td align="center" width="25%">
        <img src="docs/screenshots/ime-predictions.png" alt="Typewriter 3-slot offline prediction bar" width="210" />
        <br />
        <sub><strong>Offline Predictions</strong><br />4,770-word local trie &amp; autocorrect</sub>
      </td>
      <td align="center" width="25%">
        <img src="docs/screenshots/ime-dark-host.png" alt="Crystal X-Ray translucent keycaps showing lever bars and springs" width="210" />
        <br />
        <sub><strong>Crystal X-Ray (0.25&times;)</strong><br />Acrylic caps &amp; twin 12-turn springs</sub>
      </td>
      <td align="center" width="25%">
        <img src="docs/screenshots/ime-blueprint.png" alt="Blueprint engineering view showing gimbal C-arcs and lever bars" width="210" />
        <br />
        <sub><strong>Blueprint Mode</strong><br />Split C-arcs, Z-strut &amp; torsion bail</sub>
      </td>
    </tr>
  </table>
</div>

<details open>
<summary><strong>1. Classic Porcelain Deck &amp; Companion Studio</strong> &mdash; Tactile daily driver with committed plunge physics</summary>

- **Porcelain &amp; Chrome Bezels:** Concave ivory caps, crimson `#b51d29` Backspace (`⌫`), brushed steel side bezels, and exposed twin Spacebar coil springs.
- **Timing Curve:** `44 ms` plunge down &rarr; `46 ms` bottom dwell &rarr; `118 ms` spring return (`56 / 54 / 145 ms` on Spacebar, Return, Shift, Backspace) with sympathetic neighbor tremor across the 17 steel bars.
- **Companion Control Deck:** Instant toggles for **Classic / Crystal / Blueprint**, **0.25× Slow-Mo**, sound volume, 3 haptic weights (*Off / Crisp / Heavy*), and a live test input sandbox.

</details>

<details>
<summary><strong>2. Crystal X-Ray &amp; <code>0.25&times;</code> Slow-Mo Inspection</strong> &mdash; See every lever move beneath transparent keycaps</summary>

- Replaces opaque ivory surfaces with optical glass rims so you can watch key plungers engage the vertical lever bars, bolted Shift slider blocks, and dual Spacebar return springs during live typing.
- Enabling **`0.25×` Slow-Mo** from either the Companion header pill or the in-keyboard Quick Studio Menu (`⊞`) stretches the full kinematic envelope to 4× slow motion for mechanical verification.

</details>

<details>
<summary><strong>3. Blueprint Undercarriage Mode</strong> &mdash; Pure mechanical schematic without keycap shells</summary>

- Strips away the keycap housings completely to expose the **split gimbal C-arc cradles**, **hourglass Z-strut stabilizers**, **Return oval cradle**, and **17-bar crossbar pivot comb**.
- Preserves crisp key legend callouts (`Q–P`, `123`, `EMOJI`) in an overhead engineering drafting layout.

</details>

---

## 3D CAD Workbench

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="docs/screenshots/studio-3d-full.png" alt="3D Full Keys Overhead Render" width="100%" />
        <br />
        <sub><strong>Full Keys View</strong> &bull; Anisotropic GLSL turned chrome rims &amp; 32-key SDF shadows</sub>
      </td>
      <td align="center" width="50%">
        <img src="docs/screenshots/studio-3d-split-xray.png" alt="3D Split X-Ray Isometric Render" width="100%" />
        <br />
        <sub><strong>Split X-Ray View</strong> &bull; Left opaque porcelain transitioning smoothly to glass keycaps</sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="50%">
        <img src="docs/screenshots/studio-3d-inside.png" alt="3D Inside Lever Rack Render" width="100%" />
        <br />
        <sub><strong>Inside View</strong> &bull; 17 steel lever bars, top pivot comb &amp; bolted Shift sliders</sub>
      </td>
      <td align="center" width="50%">
        <img src="docs/screenshots/studio-3d-exploded.png" alt="3D 6-Tier Exploded View Render" width="100%" />
        <br />
        <sub><strong>6-Tier Exploded Assembly</strong> &bull; Scrub 0&ndash;100% live in the <a href="https://typewriter-beta.vercel.app/#workbench">Vercel 3D Workbench</a></sub>
      </td>
    </tr>
  </table>
</div>

---

## System Architecture

```mermaid
flowchart LR
    T["Touch &amp; Gesture Input<br/>(Pointer / Trackpad / Swipe)"] --> P["Flutter CustomPainter<br/>&amp; KeyboardPhysicsController"]
    P -->|"classic / crystal / blueprint"| V["3 Live Render Modes<br/>(44 / 46 / 118 ms + 0.25x Slow-Mo)"]
    T --> E["Offline PredictionEngine<br/>(4,770-word en_common.txt + Bigrams)"]
    E --> B["MethodChannel Bridge<br/>(typewriter/keyboard)"]
    P --> B
    B --> K["Kotlin TypewriterInputMethodService<br/>(Text / Selection / EditorInfo)"]
    B --> A["Native SoundPool + Vibrator<br/>(7 Sampled WAVs + 3 Haptic Profiles)"]

    W["Three.js + React 19 UI<br/>(Scroll &amp; Orbit Workbench)"] --> S["GLSL Shaders &amp; Parametric CAD<br/>(Anisotropic Metal + 32-Key SDF Shadows)"]
    W --> WA["Hybrid Audio Engine<br/>(7 Sampled WAVs + Web Audio Synth)"]
```

---

## Interactive Technical Reference

<details>
<summary><strong>Power Gestures, Shortcuts &amp; Quick Studio Menu (<code>&#8862;</code>)</strong></summary>

<br />

| Gesture / Action | Behavior in Android IME |
| :--- | :--- |
| **Hold &amp; Slide Spacebar** | Precision cursor trackpad (character-by-character scrubbing) |
| **Double-Tap Spacebar** | Inserts `. ` with smart next-sentence capitalization |
| **Swipe Left on Backspace (`⌫`)** | Deletes whole words before the cursor (`deleteWordBeforeCursor`) |
| **Immediate Backspace after Autocorrect** | Undoes autocorrection and restores your original raw token |
| **Chorded `Shift` / `123` Drag** | Hold Shift or `123`, slide onto any target key, release to commit &amp; revert |
| **Long-Press Letter Key** | Opens accented character alternates popup |
| **Quick Studio Menu (`⊞`)** | Live-switch `Classic / Crystal / Blueprint`, toggle `0.25× Slow-Mo`, open 15-clip Clipboard, or launch Companion |

</details>

<details>
<summary><strong>Hardware &amp; Engineering Specifications</strong></summary>

<br />

| Subsystem | Metric / Design Spec |
| :--- | :--- |
| **Key Deck** | 32 sculpted keys across `ABC`, `123`, and `#+=` layers (26 round caps + 6 wide modifiers) |
| **Lever Architecture** | 17 tempered steel lever bars anchored to rear pivot comb with adjacent bar tremor coupling |
| **Spacebar Stabilizer** | Hourglass Z-strut + bottom crossbar anchored by twin 12-turn helical return springs |
| **Actuation Timing** | Standard keys: `44 ms` plunge, `46 ms` dwell, `118 ms` settle &bull; Heavy keys: `56 / 54 / 145 ms` |
| **Sampled Audio Bank** | `key_strike_1..4.wav`, `key_backspace.wav`, `key_mode.wav`, `key_space_return.wav` (`48 kHz` / pitch jitter) |
| **Offline Dictionary** | Bundled `en_common.txt` (`4,770` frequency-ranked words) + bigram context + user learning |
| **Web 3D Material Finishes** | *Dark Steel*, *Raw Silver*, *Matte Black*, *Warm Brass* with custom GLSL SDF contact shadow pass |

</details>

<details>
<summary><strong>Monorepo Layout</strong></summary>

<br />

```text
Typewriter/
├── .github/                 # CI/CD (Flutter APK CI, Web 3D CI, GitHub Pages) & PR/Issue templates
├── app/                     # Flutter + Kotlin Android IME & Companion Settings App
│   ├── android/             # TypewriterInputMethodService, SoundPool & Haptics engine
│   ├── assets/              # Official logo, Arvo fonts, 4,770-word en_common.txt corpus
│   ├── lib/                 # Parametric CustomPainter (Classic/Crystal/Blueprint), physics, predictions
│   └── test/                # Widget & physics verification suite
├── web/                     # React 19 + Three.js + GLSL Landing Page & Interactive 3D Workbench
│   ├── public/              # Favicons, PWA manifest, updated OG social card, WAVs, synced screenshots
│   └── src/                 # 3D CAD assembly, scroll choreography, custom shaders, Engineering Dossier
├── docs/                    # Updated repo banner, animated showcase GIFs & high-res screenshots
├── LICENSE                  # MIT License
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── CHANGELOG.md
```

</details>

---

## Quick Start

### 1. Install or Build the Android IME (`app/`)

- **Fastest Install:** Download the signed APK from [**Latest Releases**](https://github.com/The-habib/Typewriter/releases/latest).
- **Build from Source** *(Flutter `>= 3.x`, Dart `^3.14.0`, Android SDK, Java 17)*:

```bash
git clone https://github.com/The-habib/Typewriter.git
cd Typewriter/app
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

After installation, open **Typewriter** on Android and complete the 2-step Companion onboarding card:
1. Tap **Enable** to turn on *Typewriter* in Android **Languages &amp; Input**.
2. Tap **Select** to set *Typewriter* as your active system keyboard.

### 2. Run the 3D Showcase Locally (`web/`)

```bash
cd Typewriter/web
npm install
npm run dev       # Local Vite dev server
npm run lint      # TypeScript typecheck (tsc --noEmit)
bun test          # Kinematics & scroll choreography unit suite
npm run build     # Production bundle -> web/dist/
```

---

## Privacy, Contributing &amp; License

> [!IMPORTANT]
> **100% On-Device Privacy:** **Typewriter** runs entirely offline with zero network permissions in the IME, zero analytics, and zero keystroke telemetry. All predictions, bigram weights, and clipboard items stay strictly in local device storage. See [SECURITY.md](SECURITY.md).

- **Contributions Welcome:** Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening a Pull Request.
- **License:** Open-source under the [MIT License](LICENSE).

<div align="center">
  <br />
  <a href="https://github.com/The-habib/Typewriter/stargazers">
    <strong>⭐ If Typewriter inspires you, star the repository and try the Live 3D Workbench!</strong>
  </a>
</div>
