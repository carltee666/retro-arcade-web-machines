# Retro Arcade Web Machines (1968–1997)

A curated open-source collection of **4 browser-based retro arcade & mechanical coin-machine tributes** built with pure HTML/CSS/JS, procedural vector SVG, Web Audio API synthesis, and Three.js + Cannon-es 3D rigid-body physics.

> **Purely Educational & Nostalgic Tribute** — All machines run 100% locally in the browser using **free virtual credits only**. No real money, no deposits, no withdrawals, no backend required.

🎮 **Play All Live Demos & Read Full Arcade History on [Demoslot World / Retro](https://demoslotworld.com/retro/)**

---

## Machines Included

| Machine | Era / Style | Key Web Tech | Live Demo & History | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Super Mary 1992 (小玛莉)** | 1992 Asian 24-slot LED fruit machine | Skeuomorphic CSS, 7-seg LED, Web Audio 8-bit synth | [Play Live Demo →](https://demoslotworld.com/retro/little-mary/) | [`little-mary-1992/`](./little-mary-1992/index.html) |
| **VEGAS 777** | 1968 Las Vegas brushed-chrome mechanical 3-reel | Pure CSS 3D 12-face cylinder reels, SVG gears & spring lever | [Play Live Demo →](https://demoslotworld.com/retro/vegas-777/) | [`vegas-777-mechanical/`](./vegas-777-mechanical/index.html) |
| **VEGAS GOLD 3D** | 1968–1986 3D physics coin pusher (*Penny Falls*) | Three.js PBR + `InstancedMesh` + Cannon-es 3D rigid-body | [Play Live Demo →](https://demoslotworld.com/retro/vegas-gold-3d-coin-pusher/) | [`vegas-gold-3d-pusher/`](./vegas-gold-3d-pusher/index.html) |
| **Super Star 97 (明星 97)** | 1997 3×3 8-line CRT video slot | CRT scanline overlay, SVG paylines, skill-stop & poker double-up | [Play Live Demo →](https://demoslotworld.com/retro/star-97/) | [`super-star-97-crt/`](./super-star-97-crt/index.html) |

---

## Screenshots

| Super Mary 1992 (小玛莉) | VEGAS 777 (Mechanical Chrome) |
| :---: | :---: |
| ![Super Mary 1992](./screenshots/little-mary-1992.png) | ![VEGAS 777 Chrome](./screenshots/vegas-777-chrome.png) |

| VEGAS GOLD 3D (Rigid-Body Coin Pusher) | Super Star 97 (1997 CRT 8-Line) |
| :---: | :---: |
| ![VEGAS GOLD 3D](./screenshots/vegas-gold-3d-pusher.png) | ![Super Star 97 CRT](./screenshots/super-star-97-crt.png) |

---

## Engineering Highlights（技术亮点）

- **Zero External Media Assets (No PNGs / No MP3s)**: Every cabinet, fruit symbol, brass gear, metallic coin face, and arcade chime is generated procedurally with inline SVG, Canvas PBR textures, and the **Web Audio API**.
- **True CSS 3D Cylindrical Reels (`vegas-777-mechanical`)**: 12-face 3D drums driven by a custom damped-overshoot brake curve (`requestAnimationFrame`), synchronized in real time with an exposed SVG brass gearbox, ratchet pawls, and a pointer-draggable spring-loaded lever.
- **60FPS 3D Rigid-Body Coin Pusher (`vegas-gold-3d-pusher`)**: Uses **Three.js `RoomEnvironment` PBR** + **`THREE.InstancedMesh`** (constant 2 GPU draw calls for all coins) paired with **Cannon-es** velocity-driven kinematic pusher friction and shared 8-segment cylinder collision shapes.
- **Period-Accurate 90s Arcade Feel (`little-mary-1992` & `super-star-97-crt`)**: Authentic 8-tone betting scale (`Do–Do`), 6 classic `LUCK` bonus events (Train, Small/Big Three, Four Apples, Scatter, Grand Slam), 1997 CRT scanline vignette, instant-stop (`STOP`) button feel, and poker high-low double-up.

---

## Quick Start（本地运行）

No build step or bundler required:

```bash
# Option 1: Open any HTML file directly in your browser (works for 2D/CSS machines)
# Option 2: Run a local static server (recommended for Three.js ESM modules)
python -m http.server 8080
```

Then visit:
- `http://localhost:8080/little-mary-1992/`
- `http://localhost:8080/vegas-777-mechanical/`
- `http://localhost:8080/vegas-gold-3d-pusher/`
- `http://localhost:8080/super-star-97-crt/`

---

## Deep-Dive History & Behavioral Psychology Articles

For the full historical archives, hardware breakdowns (8051/EPROM boards, 1895 *Liberty Bell* & *Bell-Fruit Gum* `BAR` origins, *Penny Falls* mechanics), and behavioral psychology essays (Variable Ratio Reinforcement, Near-Miss Effect, Sunk Cost Fallacy), visit the original collection at **[demoslotworld.com/retro/](https://demoslotworld.com/retro/)**.

---

## License

MIT License — see [LICENSE](./LICENSE).
