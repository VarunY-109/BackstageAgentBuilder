# Using the Catalog

## Browse and filter

Open **Catalog** in the sidebar. Use the filters to narrow by **Kind** (Component, API, System,
Resource, User), **Type**, **Owner**, **Lifecycle**, or **Tags**. Click any entity to open its
page.

## Entity pages

- **Overview** — description, owner, system, tags, links, and metadata.
- **Relations** — ownership and dependency graph (provided APIs, consumed APIs, dependsOn).
- **API tab** — rendered OpenAPI/AsyncAPI definition for API entities and components that provide
  an API.
- **Docs tab** — TechDocs site generated from the repository's `mkdocs.yml` and `docs/` folder.
- **Refresh** — re-read the entity source after pushing changes to GitHub.

## Adding a repository

1. Add a `catalog-info.yaml` at the repository root with `apiVersion`, `kind: Component`,
   metadata, and `spec` (`type`, `lifecycle`, `owner`).
2. Optionally add API/System/Resource entities in `catalog/entities.yaml` and reference them
   using `providesApis` and `dependsOn`.
3. Add the GitHub blob URL of the catalog file to `catalog.locations` in `app-config.yaml`, or
   register it from **Create → Register Existing Component** in the UI.
4. For TechDocs, add `backstage.io/techdocs-ref: dir:.` (or `dir:./subfolder`) plus a
   `mkdocs.yml` with the `techdocs-core` plugin and `docs/index.md`.

## Writing a catalog file

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: my-service
  description: What it does
  annotations:
    github.com/project-slug: VarunY-109/my-service
    backstage.io/techdocs-ref: dir:.
  tags: [typescript, api]
spec:
  type: service
  lifecycle: experimental
  owner: user:default/varuny-109
  system: my-system
  providesApis: [my-service-api]
  dependsOn: [resource:default/my-database]
```
