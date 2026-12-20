# Local Development

## Start and stop

```bash
cd ~/Documents/backstage
yarn start
```

The frontend runs at <http://localhost:3000> and the backend at
<http://localhost:7007>. Logs for the detached local process are written to
`/tmp/opencode/backstage-dev.log`.

```bash
pkill -f "backstage-cli repo start"
```

## Database

SQLite (better-sqlite3) stores each plugin database under
`packages/backend/data/sqlite/*.sqlite`. The directory is git-ignored. To reset the catalog,
stop Backstage, delete `catalog.sqlite`, and start again.

## Auth and secrets

- Guest auth is enabled in `app-config.yaml` (`auth.providers.guest`).
- GitHub OAuth client ID/secret belong in untracked `app-config.local.yaml`.
- A GitHub Personal Access Token (`GITHUB_TOKEN`) is optional for public reads and required for
  private repos, GitHub plugins, and scaffolder PR creation.

## TechDocs

TechDocs runs locally with MkDocs and the `techdocs-core` plugin (installed via `uv`/pip, no
Docker). Each component's docs build from its `backstage.io/techdocs-ref` annotation:

- This repo: `dir:./techdocs`
- `improved-broccoli`: `dir:.`
- `TimesFMSmartBand`: `dir:.`
