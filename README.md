# Swarm Tribunal

> Royal Jelly verdict system — seeded computation, emergent finality.

A working court rendered as motion. Each particle is the **birth of a pair** — a Hive Cell entering the chamber claiming bankable status. Seven Bee Justices hold fixed positions and weigh in. The algorithm animates the lifecycle every Honey datum must survive:

**birth → weight → elimination → comb-fill → finality**

![Swarm Tribunal — preview](preview.png)

## What it is

`index.html` is one self-contained page (p5.js via CDN, no build step). It runs a deterministic generative system:

- **Seven Bee Justices** are seated on a circle (configurable 3–13). Each carries a polarity — Acceptor (+1) or Rejector (−1) — and a radius of influence. They never move.
- **Petitioners** spawn at the canvas rim. They drift inward seeking adjudication, buffeted by a Perlin field and dragged by court gravity.
- As a petitioner crosses each justice's radius, its **JellyScore** ledger increments — vote weighted by proximity × polarity.
- When **enough distinct justices** have weighed in (quorum) and the for/against ratio crosses the threshold, the petitioner transmutes:
  - **Honey** — golden, bloom-haloed, deposited into the central ledger dome
  - **Propolis** — sealed away from the comb, cast outward, fades over ~240 ticks
- The **ledger dome grows visibly** with each honey deposit, count engraved on its face.

The whole apparatus is seeded. Two runs of the same seed produce the same court, the same justices, the same verdicts in the same order. Reseed and you summon a new tribunal — different geometry, same disciplined law.

## The five-act lifecycle

| Act | What's animated |
|---|---|
| **Birth** | A Hive Cell spawns at the rim and is pulled toward the bench |
| **Weight** | Each justice it passes weighs its case — JellyScore accumulates per encounter |
| **Elimination** | Pairs that cross the negative threshold fossilize into Propolis and are cast out |
| **Comb-fill** | Approved pairs transmute to Honey and deposit into the central dome (with a bloom halo) |
| **Finality** | The seed locks the verdict — the same seed always yields the same comb |

## Controls

| Control | Range | Effect |
|---|---|---|
| Justices on the Bench | 3–13 | Number of seated judges (default 7 = the 6+1 RJP gates) |
| Quorum (% in favor) | 30–80% | How many distinct justices must weigh in for verdict |
| Justice Radius | 60–240 px | How far each justice can sense petitioners |
| Petitioner Population | 300–2800 | Particles in the chamber |
| Field Turbulence | 0.002–0.018 | Perlin field scale (lower = laminar, higher = chaotic) |
| Court Gravity | 0–1.4 | How strongly petitioners drift toward center |
| Verdict Pressure | 0.1–1.8 | Force scale on field + tangential motion |
| Ledger Persistence | 0.015–0.18 | Trail decay rate (lower = denser/longer-lasting marks) |

Six color slots: Honey, Propolis, Pollen, Signal, Justice, Void.

## How to view

```bash
xdg-open index.html
```

The page is fully self-contained. No server needed.

## How to render at 4K with the bloom pipeline

Local Brave/Chrome with hardware acceleration is enough for live use. For press-quality stills:

```bash
xvfb-run -s "-screen 0 2800x1800x24" google-chrome \
  --no-sandbox --enable-gpu --use-gl=angle --use-angle=gl \
  --ignore-gpu-blocklist --disable-software-rasterizer \
  --headless=new --hide-scrollbars --window-size=2800,1800 \
  --virtual-time-budget=14000 \
  --screenshot=tribunal.png \
  file://$PWD/index.html
```

The bloom pipeline writes honey particles into a half-resolution second graphics buffer, applies a Gaussian blur, then composites back over the main canvas with `BLEND.ADD`. The result is the soft golden glow visible in `preview.png`.

## Algorithm notes

- **Two graphics buffers**: `pg` (main, 2400×2400) carries everything; `bloom` (1200×1200) carries honey-only and gets blurred per frame.
- **Trail decay**: each frame, the main buffer is overpainted with `voidColor` at low alpha (the `Ledger Persistence` slider). The bloom buffer fades slower so honey halos linger.
- **Quorum**: `round(justice_count × quorum_pct)` distinct justices must have weighed in *and* the for/against ratio must exceed 1.20× before a verdict transitions the state.
- **State machine**: `pollen → honey | propolis`. Propolis particles fade and respawn at the rim after ~240 ticks. Honey particles orbit the ledger dome quietly once deposited.
- **Reproducibility**: `randomSeed` + `noiseSeed` are both set from the seed value, so all `random()` and `noise()` calls are deterministic.

## Self-tests

A small runtime suite runs at boot — it asserts:

- p5 loaded
- API attached (`window.SwarmTribunal`)
- Seed is numeric
- Hex parser correct
- Quorum math ≥ 2
- All justices seated
- Canvas mounted in DOM

Status appears in the bottom-left of the sidebar.

## License

To be determined by the author. This is part of the Swarm & Bee creative system.

---

*Pipeline is the moat. Models come and go. The Honey survives every generation.*
