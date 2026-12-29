# Walking & Cycling Mobility Planner · ARA 6091

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6091/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6091/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Walking & Cycling Mobility Planner logo">

**Map of sidewalks, bike lanes and crossings.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Map of sidewalks, bike lanes and crossings. The demo is offline and deterministic: same input, same output, every time.

- Map the crossing you actually use at rush hour: signal time, curb ramps and sight lines matter more than a pretty line on a generic map.
- A sidewalk is only as good as its narrowest meter: note poles, parked cars and broken slabs where a wheelchair or stroller cannot pass.
- Bike lanes end abruptly in many cities: mark where the paint stops and which calm side street continues the route.
- Everything stays on this device: export a local JSON backup you control; nothing about your routes or your home is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60910> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Stretches to map (sidewalks, lanes, crossings)** = `64.0`
- **Already mapped** = `18.0`
- **Mapped per week** = `3.0`
- **Weeks of mapping** = `12.0`

Outputs:

- **Still to map**: `46.0`
- **Needed per week**: `3.83`
- **Projected mapped**: `54.0`
- **Progress so far (%)**: `28.12`

```console
$ ./bin/ara6091 demo
Walking & Cycling Mobility Planner
{"agent":"ara6091","name":"Walking & Cycling Mobility Planner","inputs":[64.0,18.0,3.0,12.0],"result":[46.0,3.83,54.0,28.12]}
$ ./bin/ara6091 calculate 64.0 18.0 3.0 12.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6091","port":60910}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. A sidewalk is only as good as its narrowest meter: note poles, parked cars and broken slabs where a wheelchair or stroller cannot pass.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
