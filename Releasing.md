# Release Runbook

## Production catalog update

1. Build ODD Notes: `npm run build:notes`.
2. Build the catalog: `python3 _tools/build-catalog.py`.
3. Validate: `ODD_VALIDATE_REBUILD=1 odd/bin/validate-catalog`.
4. Run `odd/bin/validate-blueprint`, `npm test`, and `git diff --check`.
5. Commit source and generated catalog artifacts.
6. Push `main` only after production approval.
7. Wait for the `pages` workflow and its published-asset smoke test.
8. Verify the hosted registry version, size, SHA256, and `.wp` bundle.
9. Open https://odd.regionallyfamous.com/go/dev/ and test install/update/open.

## Plugin release

When runtime changes must reach stable users:

```sh
odd/bin/check-version --expect <version>
odd/bin/check-plugin-metadata
npm run build:notes
python3 _tools/build-catalog.py
ODD_VALIDATE_REBUILD=1 odd/bin/validate-catalog
odd/bin/validate-blueprint
npm test
composer phpcs
odd/bin/check-licenses
odd/bin/build-zip
odd/bin/check-zip-contents
```

Then commit the version/readme/changelog changes, tag `v<version>`, push `main` and the tag, and wait for release quality gates. Do not move the stable Playground pin or publish WordPress.org SVN until the matching release artifact exists.

## ODD Notes browser signoff

Before publishing a Notes reliability change, run:

```sh
bash bin/e2e-local.sh all e2e/panel.spec.ts
```

The required path is Shop open → Notes open → create → type → autosave → stale identical retry → refresh → persisted text, with no conflict prompt.

## Playground verification

- **Dev/main:** https://odd.regionallyfamous.com/go/dev/
- **Preview catalog:** https://odd.regionallyfamous.com/go/preview/
- **Stable WordPress.org:** https://odd.regionallyfamous.com/go/

Use dev for pushed runtime changes that have not received a plugin release. Use stable only after the WordPress.org zip and stable blueprint pin agree.

## Rollback

- Catalog: revert the bad catalog/app commit, rebuild deterministically, push `main`, and verify Pages.
- Plugin: issue a forward patch release from the current stable tag; do not silently move published tags.
- Integrity mismatch: preserve SHA256/size verification, deploy matching registry and bundle bytes, then refresh the catalog.

## Documentation

Update the repository README and the current wiki pages when product scope, dependencies, build commands, release lanes, or Playground links change. Historical authoring pages may remain, but the Home page and sidebar must not present retired product departments as active.
