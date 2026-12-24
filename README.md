# eucli-box-series-release

Pure static release index repository for the eucli-box Agent ecosystem.

- This repository stores **no binaries, no GitHub Releases, and no workflow code**.
- `release-catalog/index.json` (schemaVersion: 2) indexes AI tools (`eucli-box-ai-tools`), system plugins (`eucli-box-system-plugins`), provider plugins (`eucli-box-provider-plugins`), and future Agent artifact kinds with full version history and direct download URLs pointing to each source repository's own GitHub Releases.
- Index updates are committed atomically by the **Eucli Box domain release hub** [`eucli-projects/eucli-box-release-workflows`](https://github.com/eucli-projects/eucli-box-release-workflows) (dynamically stitching the pure universal core [`eucli-projects/release-workflows`](https://github.com/eucli-projects/release-workflows) at runtime) during manual cloud or local release runs.
