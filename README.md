# Loan Cost Planner · ARA 3925

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Loan Cost Planner logo">

**Financial planner for interest & loans with adjustable goals, deadlines and priorities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Financial planner for interest & loans with adjustable goals, deadlines and priorities. The demo is offline and deterministic: same input, same output, every time.

- A goal with a deadline turns into a monthly number: remaining divided by months left.
- Priorities are yours to rank: this planner only does the arithmetic you ask for.
- If the monthly amount does not fit, change the deadline or the goal, not the math.
- Review monthly: progress percent shows whether the pace still matches the plan.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:39250> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Goal amount** = `30000.0`
- **Already set aside** = `5000.0`
- **Monthly contribution** = `900.0`
- **Months until the deadline** = `30.0`

Outputs:

- **Still to set aside**: `25000.0`
- **Monthly amount needed**: `833.33`
- **Projected at deadline (current pace)**: `32000.0`
- **Progress so far (%)**: `16.67`

```console
$ ./bin/ara3925 demo
Loan Cost Planner
{"agent": "ara3925", "name": "Loan Cost Planner", "inputs": [30000.0, 5000.0, 900.0, 30.0], "result": [25000.0, 833.33, 32000.0, 16.67]}
$ ./bin/ara3925 calculate 30000.0 5000.0 900.0 30.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3925","port":39250}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your financial numbers never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational organization tool only: no personalized financial advice, no bank connection, no promise of return, and no product, investment, loan, tax or insurance recommendation for your case. Every number is one you type, rates are assumptions you choose, and scenarios are arithmetic, not forecasts. Real decisions need your own research and, when it matters, a qualified professional and official sources (bank statements, contracts, tax authority, insurer).

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked financial case, variant factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
