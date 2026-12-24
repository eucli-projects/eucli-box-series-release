# eucli-box-series-release

Pure static release index repository for the eucli-box Agent ecosystem.

- This repository stores **no binaries or GitHub Releases**.
- `release-catalog/index.json` (schemaVersion: 2) indexes AI tools (`cli-box-ai-tools`), system plugins (`cli-box-system-plugins`), and future Agent artifact kinds with full version history and direct download URLs pointing to each source repository's own GitHub Releases.
- Index updates are committed atomically by [`eucli-projects/release-workflows`](https://github.com/eucli-projects/release-workflows) during manual cloud or local release runs.