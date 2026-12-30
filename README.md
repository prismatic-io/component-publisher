# Prismatic Component Publisher

This GitHub Action publishes a custom connector to [Prismatic](https://prismatic.io/docs/) using the Prism CLI. The CLI and this action's inputs call a connector a "component". If the built connector matches the version that is already published, the action skips the publish.

For a full walkthrough, see [GitHub Actions](https://prismatic.io/docs/api/github-actions/) in the Prismatic docs.

## Example usage

Check out your repository, install dependencies, and build the connector before you run this action. This workflow publishes a connector in `src/my-component` on each push to `main`:

```yaml
name: Publish connector

on:
  push:
    branches:
      - main

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Install dependencies
        run: npm install
        working-directory: src/my-component

      - name: Build component bundle
        run: npm run build
        working-directory: src/my-component

      - name: Publish component
        uses: prismatic-io/component-publisher@v2
        with:
          COMPONENT_PATH: src/my-component
          PRISMATIC_URL: ${{ vars.PRISMATIC_URL }}
          PRISM_REFRESH_TOKEN: ${{ secrets.PRISM_REFRESH_TOKEN }}
          PRISMATIC_TENANT_ID: ${{ vars.PRISMATIC_TENANT_ID }}
```

The example reads `PRISMATIC_URL` and `PRISMATIC_TENANT_ID` from GitHub Actions variables and `PRISM_REFRESH_TOKEN` from a secret. If you store them in a GitHub environment, add `environment: <name>` to the job.

`v2` tracks the latest 2.x release. To pin an exact version, see [releases](https://github.com/prismatic-io/component-publisher/releases).

## Authentication

[Install Prism](https://prismatic.io/docs/cli/) and log in to the tenant you want to publish to. Then print a refresh token, and save it as a GitHub Actions secret named `PRISM_REFRESH_TOKEN`:

```sh
prism me token --type refresh
```

To check which Prismatic URL and tenant ID Prism is using, run:

```sh
prism me
```

See [Authentication in a CI/CD system](https://prismatic.io/docs/api/ci-cd-system/) for more on refresh tokens, including how to revoke them.

## Inputs

| Input                           | Required | Default         | Description                                                                                                       |
| ------------------------------- | -------- | --------------- | ----------------------------------------------------------------------------------------------------------------- |
| `PRISMATIC_URL`                 | Yes      |                 | The Prismatic API to publish to, such as `https://app.prismatic.io`.                                              |
| `PRISM_REFRESH_TOKEN`           | Yes      |                 | The token granting access to the API at `PRISMATIC_URL`.                                                          |
| `PRISMATIC_TENANT_ID`           | No       |                 | The ID of the tenant to publish to. Required if your user is associated with multiple tenants in a single region. |
| `COMPONENT_PATH`                | No       | Repository root | The path to the directory where you build the connector.                                                          |
| `CUSTOMER_ID`                   | No       |                 | The ID of the customer to associate the connector with.                                                           |
| `COMMENT`                       | No       |                 | A comment to associate with the published version.                                                                |
| `SKIP_COMMIT_HASH_PUBLISH`      | No       | `false`         | Omit the commit hash from the published metadata.                                                                 |
| `SKIP_COMMIT_URL_PUBLISH`       | No       | `false`         | Omit the commit URL from the published metadata.                                                                  |
| `SKIP_REPO_URL_PUBLISH`         | No       | `false`         | Omit the repository URL from the published metadata.                                                              |
| `SKIP_PULL_REQUEST_URL_PUBLISH` | No       | `false`         | Omit the pull request URL from the published metadata.                                                            |
| `PRISM_VERSION`                 | No       | `^9`            | The version of the Prism CLI to install. Ignored if `prism` is already installed on the runner.                   |

## Outputs

| Output            | Description                                                                                               |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| `PUBLISH_SKIPPED` | `true` if the publish was skipped because the connector matches the published version, otherwise `false`. |

## Documentation

- [GitHub Actions](https://prismatic.io/docs/api/github-actions/): publish connectors and integrations, including connectors that must be published before the integrations that use them
- [Publishing a custom component](https://prismatic.io/docs/custom-connectors/publishing/): versioning, and publishing from other CI/CD systems
- [Custom connectors](https://prismatic.io/docs/custom-connectors/): build a connector

## Related repositories

- [integration-publisher](https://github.com/prismatic-io/integration-publisher): GitHub Action that publishes integrations
- [example-project-structure](https://github.com/prismatic-io/example-project-structure): example repository that builds and publishes connectors and integrations with both actions

## Development

See [DEV.md](DEV.md).

## License

This repository is [MIT licensed](LICENSE).
