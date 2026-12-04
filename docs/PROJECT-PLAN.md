# Orchard Row Coverage Planner

Phase 1 of [the program](https://github.com/jortega0033/orchard-row-coverage-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Walk every row | Compute a closed route with every required edge ID | The spur map covers four rows |
| See which rows repeat | Explain odd junction pairs and added distance | The solver repeats B-D and adds two metres |
| Share the inspection loop | Export the ordered route and map revision | A saved run reopens with the same sequence |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 uses connected undirected maps, up to 100 junctions, 220 rows and 16 odd-degree junctions. Inputs are integer metres and all open rows require a visit.

### Core method

1. Build a weighted multigraph with stable edge IDs and a named starting junction. Reject a required component that the start cannot reach. Sum lengths once and list odd-degree junctions.
2. Run Dijkstra from each odd junction and retain shortest edge paths. Use a subset DP that pairs the lowest remaining odd vertex with each possible partner. Minimize the sum of shortest path lengths with a stable tie order. Duplicate the chosen pair paths.
3. Run Hierholzer on the resulting even-degree graph. Independently check the start and end, consecutive endpoints, counts of required edge IDs and total length. Compare lengths with exhaustive shortest search over current node and covered-edge bitmask on small graphs.

### Data contracts

- Map has junction IDs, undirected rows with integer lengths and a start ID. Parallel rows keep separate IDs.
- Walk has ordered edge traversals, base length, added length, odd pairs and source revision.

### Local workflow and failure boundaries

Open the four-row orchard, prove the 13 m loop, replay the repeated spur and export the route. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Rows A-B 2 m, B-C 3 m, C-A 4 m and B-D 2 m have total 11 m. Only B and D are odd. Repeat B-D for an optimal 13 m closed walk.
2. A three-edge triangle has no odd nodes and uses every edge once.
3. A required row in another component returns its IDs and no walk.

Match exact lengths with the coverage-state oracle on 250 small graphs. The spur map proves 13 m, including two repeat metres.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/orchard-row-coverage-planner/issues/1) lists the finish line. Estimated effort is 78 engineer hours.

1. Match exact lengths with the coverage-state oracle on 250 small graphs. The spur map proves 13 m, including two repeat metres.
2. Verify every returned walk independently for continuity, complete coverage and total. Reject the disconnected fixture with row IDs.
3. In offline Chrome, open the spur map, replay and highlight the repeated row, then reopen and export the same traversal order.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 OR-01 Define orchard junctions and rows | The current scaffold | 13 |
| 2 | #3 OR-02 Compute odd junctions and shortest paths | #2 OR-01 | 13 |
| 3 | #4 OR-03 Solve the repeat pairs and final walk | #3 OR-02 | 13 |
| 4 | #5 OR-04 Compare with exhaustive coverage states | #2 OR-01 | 13 |
| 5 | #6 OR-05 Build the map and replay controls | #4 OR-03 | 13 |
| 6 | #7 OR-06 Connect saved maps and offline exports | #5 OR-04, #6 OR-05 | 13 |

Freeze the input format in OR-01. The engine follows OR-02 and OR-03. The reference work in OR-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
