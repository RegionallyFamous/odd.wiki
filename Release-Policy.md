# Release Policy

ODD has three separate release lanes. Keep them separate even when one feature touches more than one lane.

## Preview catalog

Use for QA that must not change the live Shop feed.

```sh
npm run catalog:preview
odd/bin/validate-blueprint
git diff --check
```

Launcher: https://odd.regionallyfamous.com/go/preview/

Preview output is generated and ignored. It must not update the bundled fallback registry.

## Production catalog

Use when an app bundle or catalog row should become the live first-party feed.

```sh
npm run build:notes
python3 _tools/build-catalog.py
ODD_VALIDATE_REBUILD=1 odd/bin/validate-catalog
odd/bin/validate-blueprint
git diff --check
```

Commit the app source plus generated `site/catalog/v1/` and `odd/data/fallback-registry.json` changes. Push `main` only after production/main is explicitly approved. Confirm the Pages workflow and hosted artifact integrity checks pass.

A production catalog push is not a plugin release.

## Plugin runtime release

Use when stable installs need changes to PHP, REST behavior, installer/security logic, OpenStation integration, plugin-owned JavaScript/CSS, schemas, or the fallback registry.

A plugin release requires an explicit version decision and release authorization. Update the plugin header/constant, readme/changelog metadata, build the release ZIP, run Plugin Check and install smoke, tag the commit, and publish through the release workflow. WordPress.org SVN publishing remains a separate explicit action.

## Version rules

- ODD plugin version lives in the `Version:` header and `ODDOUT_VERSION` in `odd/odd.php`.
- ODD Notes app version lives in both its source `meta.json` and bundle `manifest.json`.
- App bytes meant for existing installs require an app version bump.
- Catalog-only work does not bump the plugin version or changelog.
- Documentation-only work does not create a plugin/app release unless it changes shipped readme/package metadata that requires one.

## Commit boundaries

Keep catalog/app changes and plugin runtime changes in separate commits. This makes it clear what Pages can publish immediately and what still needs a WordPress.org plugin release.
