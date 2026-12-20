# Backstage Agent Builder

This repository runs a customized Backstage developer portal locally without Docker. It hosts a
software catalog for all of Varun Y's GitHub projects, TechDocs generated from each repository,
search, and the Backstage scaffolder.

## What is configured

- **Local runtime** — `yarn start` launches the example frontend (`:3000`) and backend (`:7007`).
- **Database** — SQLite via `better-sqlite3`, stored in `packages/backend/data/sqlite`.
- **Auth** — Guest sign-in and GitHub OAuth sign-in (credentials live in untracked
  `app-config.local.yaml`).
- **Catalog** — URL locations for each project's `catalog-info.yaml` and `catalog/entities.yaml`.
- **Ownership** — user `user:default/varuny-109` (Varun Y) owns the catalog components.
- **TechDocs** — local MkDocs generator (no Docker) with project-specific documentation under
  `techdocs/` and in each component repository.
- **Search** — indexes catalog entities, TechDocs, and tools.

## Catalog contents

| Component | System | API | TechDocs |
|---|---|---|---|
| `backstage-agent-builder` | `backstage-portal` | `backstage-portal-api` | Yes |
| `improved-broccoli` (ExpertSignal) | `expertsignal` | `expertsignal-api` | Yes |
| `timesfm-smart-band` | `timesfm-smart-band` | `miband4-ble-protocol` | Yes |
| `agent-dev-kit-google` | — | — | — |

## Portal links

- Local portal: <http://localhost:3000>
- Backend API: <http://localhost:7007>
- GitHub repository: <https://github.com/VarunY-109/BackstageAgentBuilder>
