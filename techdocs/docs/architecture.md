# Architecture

```text
Browser (React frontend, port 3000)
        │  Backstage REST APIs
        ▼
Backstage backend (Node.js, port 7007)
        ├── Auth plugin (guest + GitHub OAuth)
        ├── Catalog plugin ──► GitHub URL reader ──► repo catalog-info.yaml
        ├── TechDocs plugin ──► local MkDocs generator (mkdocs + techdocs-core)
        ├── Scaffolder plugin
        ├── Search plugin
        └── SQLite (better-sqlite3) ──► packages/backend/data/sqlite/*.sqlite
```

## Repository layout

| Path | Purpose |
|---|---|
| `app-config.yaml` | Base configuration: app metadata, backend, catalog locations, TechDocs, auth |
| `app-config.local.yaml` | Untracked local secrets (GitHub OAuth client ID/secret) |
| `packages/app` | Customized frontend app (sign-in page with Guest + GitHub) |
| `packages/backend` | Example backend adding plugins and modules |
| `catalog-info.yaml`, `catalog/` | Portal component, system, resources, and OpenAPI API entities |
| `techdocs/` | Project-specific TechDocs site for this portal |
| `packages/backend/data/sqlite` | Local SQLite databases (git-ignored) |

## Catalog entity model

Backstage links entities through `spec` relations:

- `system` groups components/resources into a product.
- `providesApis` / `consumesApis` connect components to `kind: API` entities.
- `dependsOn` connects components to `Resource` entities such as databases, caches, external
  services, models, and tools.
- `owner` points to the `User` entity `user:default/varuny-109`.
