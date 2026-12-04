# Orchard Row Coverage Planner

Agriculture orchard inspection coverage. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8835/ in Chrome.

    python -m orchard_row_coverage_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a local route coverage solver from exact graph parity and repeated-edge proofs through constrained routes, multiple inspectors and saved map revisions. Write the optimizer and route verifier locally.

**Score.** Count wrong optimal lengths, missed edge visits and invalid route witnesses against a small exhaustive reference. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Prove an orchard coverage loop and show repeated rows. Match exact lengths with the coverage-state oracle on 250 small graphs. The spur map proves 13 m, including two repeat metres. | 78 | [#1](https://github.com/jortega0033/orchard-row-coverage-planner/issues/1) |
| 2 | Required and optional rows. Sixty routed toy maps agree with independent optimal coverage costs. | 85 | [#9](https://github.com/jortega0033/orchard-row-coverage-planner/issues/9) |
| 3 | Open inspection routes. Fifty endpoint cases match exhaustive costs. | 87 | [#10](https://github.com/jortega0033/orchard-row-coverage-planner/issues/10) |
| 4 | Directed access rows. Seventy small directed cases agree with a reference circulation. | 88 | [#11](https://github.com/jortega0033/orchard-row-coverage-planner/issues/11) |
| 5 | Multiple inspector routes. Fifty bounded partition cases match exhaustive makespan. | 89 | [#12](https://github.com/jortega0033/orchard-row-coverage-planner/issues/12) |
| 6 | Map edits and replay. One hundred map revisions preserve every closed-route witness. | 90 | [#13](https://github.com/jortega0033/orchard-row-coverage-planner/issues/13) |

Phase 1 is estimated at 78 engineer hours. The full program is estimated at 517 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/orchard-row-coverage-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
