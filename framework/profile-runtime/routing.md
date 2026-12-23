# T. Role and profile projection

| Role / task | Base profile | Additional profiles |
|---|---|---|
| researcher: sources, verification, notes | `researcher` | — |
| software: implementation and author checks; only a fresh `tester` performs mandatory C5 acceptance; large multi-stage builds are split into coordinator-led stages; an Orca wave happens only under a separate owner permission, never as an automatic step | `software` | `software-hard` |
| architect: architecture, interfaces, environment | `architect` | — |
| analyst: requirements before start; no code, architecture or source checking | `analyst` | — |
| tester: independent acceptance, never repair | `tester` | — |
| systems: systems, devices, services, diagnosis; split long chains into verifiable steps and read authorized changes back at the exact target | `systems` | — |
| ai: behaviour, instructions, skills, routing | `ai` | — |
| archivist: structure, indexes, links | `archivist` | — |
| editor: document and slide text; preserve editable delivery in the agreed slide editor | `editor` | — |
| visual: deck design in the agreed slide editor, 2D visuals, UI, video | `visual` | — |
| ux: end-to-end experience, journeys, states, usability | `ux` | — |
| game: rules, content, balance | `game` | — |
| finance: Excel model building, revision, audit and summaries; workbook and short report | `finance` | — |
| shopping: public product search, cards, cart links and price comparisons; no transactions during checks | `shopping` | — |
| three-d: 3D, printable products, slicer files | `three-d` | — |

Fifteen roles have sixteen expert profiles (seventeen routes including `default`). Software has two profiles and Tester one. Both Software profiles share the Software SOUL. `software` handles routine implementation. `software-hard` handles complex implementation on a different model. Cross-model checks cannot replace mandatory C5 acceptance by a fresh `tester`. Model, provider and effort come only from [MODEL_POLICY](../MODEL_POLICY.md); source SHA256 `01f5fe0e7e6c85ba744f98d32ab8ccb907b2364f9f11e490be8753d251dfd897`. Dispatch and readiness: [S](scope.md).
