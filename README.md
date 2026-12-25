# DAWN — FISAT Rover 3D Experiment

Interactive 3D Mars rover web experience for the **FISAT Rover Team** (Federal Institute of Science and Technology, Angamaly, Kerala). Drive **DAWN** across a Mars terrain to explore departments, competitions, sponsors, achievements, timeline, gallery, rover specs, and recruitment.

![Vite](https://img.shields.io/badge/vite-build-646cff?logo=vite) ![JavaScript](https://img.shields.io/badge/app-JavaScript-F7DF1E?logo=javascript&logoColor=000) ![License](https://img.shields.io/badge/license-MIT-green)

> Full app documentation lives in [`apps/dawn-3d/README.md`](apps/dawn-3d/README.md).

---

## ✨ Features

**Interactive Mars World**
- No traditional navigation — drive **DAWN** directly through a 3D Mars environment where each structure represents a slice of the team's work
- Points of interest for departments, competitions, sponsors, achievements, timeline, gallery, rover arm specs, roster, and recruitment
- Procedural/modular audio engine, ambience, camera rig, and input loop

**JSON-Driven Content**
- All copy, team members, POIs, sponsors, FAQs, timeline, and missions live in `apps/dawn-3d/content/*.json` — edit content without touching JavaScript
- Move a world building just by changing its `[x, z]` coordinates in `pois.json`

**Accessibility & Controls**
- Plain-HTML fallback mode via `?a11y=1`
- Automatically honors `prefers-reduced-motion: reduce` (skips intro and disables camera easing)

---

## 🚀 Quick Start

```bash
cd apps/dawn-3d
npm install
npm run dev
```

Open the URL printed by Vite.

Production build:

```bash
cd apps/dawn-3d
npm run build
npm run preview
```

---

## 📁 Folder Structure

```text
rover3dexperiment/
├── apps/dawn-3d/
│   ├── content/            # All site copy, team roster, POIs & rover specs (*.json)
│   ├── src/
│   │   ├── audio/          # AudioEngine & Ambience
│   │   ├── camera/         # CameraRig
│   │   └── core/           # App, AssetLoader, ContentStore, Debug, EventBus, Input, Loop
│   ├── DESIGN.md           # Design notes
│   ├── DEPLOY.md           # Static hosting guide
│   ├── ROADMAP.md          # Planned updates
│   └── README.md           # Detailed app docs
├── DAWN – FISAT Rover Team.html
└── LICENSE
```

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **W A S D / Arrow Keys** | Drive rover |
| **Space** | Brake |
| **C** | Cycle camera |
| **E** | Interact at a point of interest |
| **Esc** | Close open panel |
| **R** | Respawn at landing zone |

---

## ⚙️ URL Flags

| Flag | Effect |
| :--- | :--- |
| `?debug=1` | Verbose console logs |
| `?a11y=1` | Skip 3D and render content as plain HTML |
| `?nointro=1` | Skip the cinematic intro overlay |
| `?free=1` | Open POIs without proximity gating |

---

## 📄 License

See [`LICENSE`](LICENSE).
