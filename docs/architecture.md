# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `orchard_row_coverage_planner/server.py` | OR-01 | Loopback entry point and static resource allowlist. |
| `orchard_row_coverage_planner/maps.py` | OR-01 | Define orchard junctions and rows. |
| `orchard_row_coverage_planner/paths.py` | OR-02 | Compute odd junctions and shortest paths. |
| `orchard_row_coverage_planner/coverage.py` | OR-03 | Solve the repeat pairs and final walk. |
| `orchard_row_coverage_planner/oracle.py` | OR-04 | Compare with exhaustive coverage states. |
| `orchard_row_coverage_planner/browser.py` | OR-05 | Build the map and replay controls. |
| `orchard_row_coverage_planner/verification.py` | OR-06 | Connect saved maps and offline exports. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
