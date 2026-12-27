# FloksBLOOD

Native **Blood** (`.blood`) variant of the Skipo **Floks** UI authoring and graph framework (`Gut -> Krnl -> Frnl -> Kloks -> Floks -> Skipo`).

## Modules

- `floks_blood.authoring` — Authoring session tree (`Page`, `Section`, `Component`), property bindings, cycle-safe reparenting, and cascading subtree deletion.
- `floks_blood.graph_edit` — Typed graph editor (`Signal`, `Data`, `Control`, `Any` sockets), compatibility validation, edge management, and position-locked move guards.
- `floks_blood.viewport` — 2D canvas viewport pan and cursor-preserving zoom-at-point transforms.
- `floks_blood.theme` — Design token registry with fallback lookup.

## Verification

```sh
blood check
blood test
```
