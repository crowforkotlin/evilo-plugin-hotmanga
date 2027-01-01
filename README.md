# evilo-plugin-hotmanga

Evilo plugin for HotManga. Supports manga search, details, chapter groups, images and reopening saved works.

## Commands

Build and test with JDK 21:

```sh
./gradlew :evilo-plugin-hotmanga-core:jvmTest
./gradlew :evilo-plugin-hotmanga:assemble
```

## Configure

- `evilo-plugin-hotmanga/plugin-spec.json`: metadata, version, filters.
- GitHub secret `EVILO_PRIVATE_KEY_HEX`: publisher Ed25519 seed (64 hex characters).
- Publish: raise `descriptor.version` and `versionCode`, push `v<version>`, then dispatch the signing workflow or export locally. Pushing a tag alone does not publish. See [docs/publishing.md](docs/publishing.md).

Catalog: https://raw.githubusercontent.com/crowforkotlin/evilo-plugin-hotmanga/main/catalog.json
