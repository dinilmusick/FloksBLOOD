# FloksBLOOD 0.3.0 — TypeScript Parity & Blood Ecosystem Matrix

Pinned TypeScript reference: `dinilmusick/Floks@2a4cf96`.

| Floks TypeScript Package / Subsystem | FloksBLOOD Native Module | Verified GitHub Blood Ecosystem Replacement |
|---|---|---|
| `packages/contracts` & `frnl-editable-node-graph` | `contracts.blood`, `graph_edit.blood`, `viewport.blood` | Native Blood (`anomalyco/blood/pkg/ui`, `pkg/motion`) |
| `packages/ui` (theme, tokens, routing) | `theme.blood`, `router.blood` (`FastRouteDispatcher`) | `anomalyco/blood-web`, `caionunespn/rubro`, `rishabhx29/serumui`, `anomalyco/blood/pkg/color` |
| `packages/canvas-ui/src/authoring` | `authoring.blood` | `anomalyco/blood/pkg/ui`, `pkg/svg` |
| `packages/canvas-ui/src/dock` | `dock.blood` | `anomalyco/blood/pkg/tui`, `orhun/batatui`, `caionunespn/rubro` |
| `packages/canvas-ui/src/fod` (Remote Kloks / FOD) | `fod_remote.blood` | `anomalyco/blood/pkg/http`, `pkg/mcp`, `lestercrafton/blood-mcp-http` |
| `packages/canvas-ui/src/editor` & `graph-2d` & `aiko` | `editor_bridge.blood` | `anomalyco/blood/pkg/svg`, `pkg/text`, `hlix-ai/bloody-agents` |

## Verification
- Toolchain: Blood `v0.0.26`
- Commands: `blood check`, `blood lint` (0 findings), `blood test --engine vm`
