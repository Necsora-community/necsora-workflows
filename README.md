# workflows

Reusable GitHub Actions workflows shared by [Necsora](https://necsora.com) repositories. A fix here reaches every component at once, without touching their repositories.

## `python-component.yaml`

CI for Python components generated from [`component-template`](https://github.com/necsora-community/component-template). It runs four parallel jobs:

| Job | What it checks |
|---|---|
| `lint` | `ruff check` and `ruff format --check` |
| `test` | `pytest` (no external services needed) |
| `manifest` | `component.yaml` against the [conventions](https://github.com/necsora-community/necsora-conventions) schema and rules, including referenced files |
| `docker` | The image builds (not pushed) |

### Usage

```yaml
# .github/workflows/ci.yaml in the component repository
name: ci

on:
  push:
  pull_request:

jobs:
  component:
    uses: necsora-community/necsora-workflows/.github/workflows/python-component.yaml@v0
    with:
      python-version: "3.12"
```

### Inputs

| Input | Default | Description |
|---|---|---|
| `python-version` | `3.12` | Python version for lint and tests |
| `conventions-ref` | `main` | Git ref of `necsora-community/necsora-conventions` used for manifest validation |
| `docker-build` | `true` | Build the Docker image |

## `report-deployment.yaml`

Tells the [Necsora catalog](https://github.com/necsora-community/necsora-catalog) where a component runs, so that people and agents can ask "where does identity run, in test or in production?". Call it after your deploy job succeeded.

```yaml
# .github/workflows/deploy.yaml in the component repository
jobs:
  deploy:
    # ... your deployment ...
  report:
    needs: deploy
    uses: necsora-community/necsora-workflows/.github/workflows/report-deployment.yaml@v0
    with:
      catalog-url: https://catalog.example.org
      environment: production              # test | production
      url: https://identity.example.org    # optional
    secrets:
      oidc-client-id: ${{ secrets.CATALOG_CLIENT_ID }}
      oidc-client-secret: ${{ secrets.CATALOG_CLIENT_SECRET }}
```

The component name and version are read from `component.yaml`. The catalog stores the latest report per component and environment, and accepts only versions it has indexed: release (tag) first, then deploy and report.

| Input | Default | Description |
|---|---|---|
| `catalog-url` | required | Base URL of the catalog |
| `environment` | required | `test` or `production` |
| `action` | `report` | `report` records the deployment, `remove` records that the component no longer runs there |
| `component`, `version` | from `component.yaml` | Override the name or version to report |
| `url` | none | Where the deployed component is reachable |
| `oidc-token-url` | none | Token endpoint, used with the `oidc-*` secrets |

Authentication, one of: the secret `catalog-token` (a bearer token with scope `catalog:report`), or `oidc-token-url` with the secrets `oidc-client-id` and `oidc-client-secret` (client credentials grant, scope `catalog:report`). Prefer client credentials: bearer tokens expire.

## Versioning

Releases are tagged `v0.1.0`, `v0.2.0`, … and the moving major tag (`v0`) always points to the latest compatible release. Components reference `@v0`, so they receive fixes automatically; breaking changes go to `v1`.

```bash
git tag v0.2.0 && git tag -f v0 && git push origin v0.2.0 && git push -f origin v0
```

## License

[GNU AGPL-3.0](LICENSE), with the attribution requirement in [`NOTICE`](NOTICE).
