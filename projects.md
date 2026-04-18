These are projects I'm actively working on:

## MoonMath
- repo: https://github.com/uebermensch/moonmath
- working_dir: ../ohc/moonmath

## GroundCtrl (gctrl)
- repo: (ohc/gctrl)
- working_dir: ../ohc/gctrl
- description: Local-first operating system for human+agent teams. Rust daemon with DuckDB, OTel, MITM proxy, guardrails. Includes gctl-board (Effect-TS) for project management.
- role: Infrastructure layer for uebermensch — provides context management (DuckDB storage, R2 sync), project management (Issues, Kanban, dependencies), agent observability (OTel sessions/spans), and guardrails (cost budgets, loop detection). See `specs/gctrl-integration.md`.

## Uebermensch
- repo: https://github.com/debuggingfuture/uebermensch
- working_dir: ../debuggingfuture/uebermensch
- description: Personal AI Chief of Staff agent — watches, briefs, takes orders, reports back.
- depends_on: gctrl (local-first infrastructure for observability, project management, guardrails)
