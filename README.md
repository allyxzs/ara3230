# Glassblowing Project Planner · ARA 3230

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans how much glass batch a glassblowing project needs, with waste allowance and cost.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans how much glass batch a glassblowing project needs, with waste allowance and cost. The demo is offline and deterministic: same input, same output, every time.

- Measure twice, cut once: check the gross figure before ordering.
- The waste allowance covers offcuts, defects and one honest mistake.
- Round up to whole units: suppliers rarely split a unit for you.
- Keep leftovers labelled; they become the next small project.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:32300> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Pieces to make** = `12.0`
- **Material per piece (yield units)** = `0.35`
- **Waste allowance (%)** = `20.0`
- **Price per unit of glass batch** = `9.8`

Outputs:

- **kg to buy**: `6.0`
- **Material cost**: `58.8`
- **Gross material (yield units)**: `4.2`
- **Bench hours**: `10.0`

```console
$ ./bin/ara3230 demo
Glassblowing Project Planner
{"agent": "ara3230", "name": "Glassblowing Project Planner", "inputs": [12.0, 0.35, 20.0, 9.8], "result": [6.0, 58.8, 4.2, 10.0]}
$ ./bin/ara3230 calculate 12.0 0.35 20.0 9.8 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3230","port":32300}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a planning aid, not a substitute for bench experience: yields, waste and prices are your inputs, and real material varies. Check critical figures against a test piece before committing expensive stock. Currency is unitless — use your own.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
