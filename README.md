# DAWN — FISAT Rover 3D Experiment

Interactive 3D Mars rover web experience for the **FISAT Rover Team** (Federal Institute of Science and Technology, Angamaly, Kerala). Drive **DAWN** across a Mars terrain to explore team departments, competitions, sponsors, achievements, timeline, gallery, rover specs, and recruitment.

> Full app documentation lives in [`apps/dawn-3d/README.md`](apps/dawn-3d/README.md).

## Repository Structure

```text
rover3dexperiment/
├── apps/dawn-3d/            # Vite + 3D interactive web app
│   ├── content/*.json       # All site copy, team roster, POIs, and rover specs
│   ├── src/                 # Scene, camera rig, audio engine, input, and core loop
│   ├── DESIGN.md            # Design documentation
│   ├── DEPLOY.md            # Static hosting instructions
│   └── ROADMAP.md           # Project roadmap
├── DAWN – FISAT Rover Team.html
└── LICENSE
```

## Quick Start

```bash
cd apps/dawn-3d
npm install
npm run dev
```

Build for production:

```bash
cd apps/dawn-3d
npm run build
npm run preview
```

## Controls

- **W A S D / Arrow Keys** — Drive rover
- **Space** — Brake
- **C** — Cycle camera
- **E** — Interact at a point of interest
- **Esc** — Close open panel
- **R** — Respawn at landing zone

## URL Flags

| Flag | Effect |
| --- | --- |
| `?debug=1` | Verbose console logs |
| `?a11y=1` | Skip 3D and render content as plain HTML |
| `?nointro=1` | Skip the intro overlay |
| `?free=1` | Open POIs without proximity gating |

## License

See [`LICENSE`](LICENSE).
