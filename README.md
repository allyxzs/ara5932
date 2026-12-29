# Fairs & Selling the Harvest Chronicler · ARA 5932

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5932/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5932/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Fairs & Selling the Harvest Chronicler logo">

**Diary of sales at the fair and at the gate.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Diary of sales at the fair and at the gate. The demo is offline and deterministic: same input, same output, every time.

- Write the field diary while it is warm: rain, germination, harvest and the fix you will thank yourself for next season.
- Selling the harvest well is arithmetic plus trust: know your costs, pack and transport with care, record every fair day, and never promise a price the season has not given yet.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59320> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Field events to record (fair and sales tasks)** = `36.0`
- **Already recorded** = `9.0`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `7.0`

Outputs:

- **Still to record**: `27.0`
- **Needed per week**: `3.86`
- **Projected recorded**: `30.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5932 demo
Fairs & Selling the Harvest Chronicler
{"agent": "ara5932", "name": "Fairs & Selling the Harvest Chronicler", "inputs": [36.0, 9.0, 3.0, 7.0], "result": [27.0, 3.86, 30.0, 25.0]}
$ ./bin/ara5932 calculate 36.0 9.0 3.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5932","port":59320}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. Selling the harvest well is arithmetic plus trust: know your costs, pack and transport with care, record every fair day, and never promise a price the season has not given yet.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
