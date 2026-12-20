# Three Kingdoms: Iron Vow · 三国 · 铁血誓

A browser-based 3D melee action and formation-tactics game built with **Three.js / WebGL2 / TypeScript**. Zero backend — everything runs in the browser with local assets only. Published and playable on **Bilibili Toy**.

## Features

- **240 Hz physics blade combat** — real 3D line-segment sword collision, parries, stop-on-hit, flesh bite, spear impales and momentum-assisted swings.
- **Formation tactics sandbox** — up to 2,000 instanced soldiers, 5 historical formations, unit counters, morale and a real-time top-down command map.
- **62 weapons** — 9 core weapons (Green Dragon Crescent Blade, Sky Piercer, Dragon Gall Spear, ...) plus 53 procedural weapons from the `swordsmith` library.
- **7 voiced generals, 425 spatial voice lines**, 6 Three Kingdoms battlefields, endless horde mode and 1v1 arena.
- **Bilibili Toy ready** — relative-path build, no external CDN, no backend; `npm run pack:toy` produces the submission ZIP.

## Repository layout

| Path | Contents |
| --- | --- |
| `sword-arena/` | The game — Vite 6 + TypeScript + Three.js r170 |
| `swordsmith/` | Procedural 53-weapon GLB model and FX library used by the game |
| `docs/IRON-VOW-HANDBOOK.md` | Full project handbook (architecture, systems, voice pipeline) |
| `docs/BILIBILI-TOY-RELEASE-PLAN.md` | Bilibili Toy packaging, review and release plan |
| `docs/RELEASE-HANDOFF-FOR-AI.md` | Packaging / QA handoff checklist |

## Quick start

```bash
cd sword-arena
npm install
npm run dev        # http://0.0.0.0:5173
npm run build      # type-check + production build -> sword-arena/dist
npm test           # weapon physics + tactics/voice data checks
npm run pack:toy   # build + verify + flat ZIP for Bilibili Toy
```

## License

MIT © 2026 mijjjad — see [LICENSE](LICENSE).
