# Dramatic Reading Planner · ARA 4790

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4790/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4790/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Dramatic Reading Planner logo">

**Local dramatic reading planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local dramatic reading planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A premiere date becomes a weekly number: scenes left divided by rehearsal weeks. Adjust the pace, never the warm-up or the rest day.
- A dramatic reading trusts the voice: mark breaths and turns in the text, share cues generously, and keep excerpts short with credit.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47900> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned readings** = `56.0`
- **Already done** = `14.0`
- **Done per week** = `1.0`
- **Weeks in the plan** = `9.0`

Outputs:

- **Still to do**: `42.0`
- **Needed per week**: `4.67`
- **Projected by the deadline**: `23.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4790 demo
Dramatic Reading Planner
{"agent": "ara4790", "name": "Dramatic Reading Planner", "inputs": [56.0, 14.0, 1.0, 9.0], "result": [42.0, 4.67, 23.0, 25.0]}
$ ./bin/ara4790 calculate 56.0 14.0 1.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4790","port":47900}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. A dramatic reading trusts the voice: mark breaths and turns in the text, share cues generously, and keep excerpts short with credit.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
