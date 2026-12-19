# aurora-skylark-flight

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/gia435/aurora-skylark-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/gia435/aurora-skylark-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Aurora Skylark** is an original dawn-courier flight game. First light over the
Aurora Valley, eight golden delivery rings strung over river, fields, pine ridges
and a lamp-lit village, one tank of fuel — and a runway landing to grease at the
end. Thread every ring, mind the stall warning and the wind, then touch down
straight and gentle or the mail stays undelivered.

- ✈ **Real flight feel** — throttle, pitch, roll, boost, flaps, stall, wind gusts
  and fuel burn, in a custom canvas 3D chase view (no libraries, no assets).
- 🧭 **Lit instrument cluster** — artificial horizon, altimeter, airspeed,
  compass and fuel/throttle gauges, plus ALT/SPD tapes, heading readout,
  minimap and a compass arrow to the next ring.
- ⭕ **Scored delivery run** — ring accuracy, landing smoothness, fuel and time
  bonuses, S/A/B/C debrief grade, win and loss endings with stats.
- 🌅 **Procedural valley** — analytic terrain with snow peaks, a winding river,
  lake, patchwork fields, pine forest, village lights, drifting clouds and
  fading aurora ribbons; every sound is synthesized WebAudio.
- ⌨ **Keyboard + mouse** — `W/S` throttle, arrows/`A,D` or mouse steering,
  `Space` boost, `F` flaps, `P` pause, `R` restart, `M` mute. An autopilot
  demo flies the whole route hands-free.
- 📦 **Zero dependencies, zero network** — one static `game/index.html` that
  plays fully offline in desktop Chrome.

![Chase view over the valley, ring and runway ahead](screenshots/1-cover.jpg)

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser — it plays fully offline.
Add `?seed=42` for a different valley dressing, `?demo=1` for the autopilot,
or `?shot=cover|title|ring|end` to render the seeded states used for the
screenshots in `screenshots/`.

To build the make.fun dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How to play

Follow the gold beacon through rings 1–8. Each ring scores up to 1,200 points,
more the closer you pass to its centre. After ring 8, line up on the runway,
slow below 100 kt with flaps, and touch down with a gentle sink rate. Crashing,
a hard arrival, an incomplete delivery or a fuel-empty forced landing all end
the run — the debrief tells you exactly how it went.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?ref=vmkcb50q&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
