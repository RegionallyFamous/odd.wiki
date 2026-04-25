# Releasing

## Versioning

Version lives in **three** places that must agree:

- the `Version:` header in `odd/odd.php` (`* Version: 0.X.Y`)
- the `ODD_VERSION` constant in `odd/odd.php` (`define( 'ODD_VERSION', '0.X.Y' );`)
- the `?v=<x.y.z>` cache-buster on the ODD ZIP URL in `blueprint.json`

The third one is the one that's easy to forget and exists for a real reason. See [the Playground cache-buster gotcha](./Gotchas#playground-service-worker-caches-plugin-zips-by-url) — without it, Playground's service worker will serve a months-old cached ZIP to anyone who ever visited the demo before, even after you cut a new release.

All other script / style / REST calls compute their cache-busting version from `ODD_VERSION` at runtime, so you never need to bump anything else.

## Cutting a release

1. **Bump all three version strings with one command**:

   ```bash
   odd/bin/bump-version 0.X.Y
   ```

   This updates `odd/odd.php` (both header + constant) and `blueprint.json` in sync. Use `--dry-run` first if you want to preview. The pre-commit hook will reject your commit if any of the three drift.

2. **Confirm they match**:

   ```bash
   odd/bin/check-version --expect 0.X.Y
   ```

3. **Commit + push** the version bump on `main`.

4. **Tag**:

   ```bash
   git tag v0.X.Y
   git push origin v0.X.Y
   ```

5. `.github/workflows/release-odd.yml` fires on the `v*` tag and does:

   - `check-version` — the tag matches the header + constant.
   - `validate-scenes` + `validate-icon-sets`.
   - `odd/bin/build-zip` — produces `dist/odd.zip`.
   - `gh release create v0.X.Y dist/odd.zip --latest=true`.
   - HTTP probe on `https://github.com/RegionallyFamous/odd/releases/latest/download/odd.zip` to confirm the asset is reachable.
   - Retries the upload once on a 3-second delay if GitHub returns a 409 "Error creating policy" flake (see [Gotchas](./Gotchas)).

## What ends up in the ZIP

`odd/bin/build-zip` stages only the `odd/` plugin directory — no `_tools/`, no `.github/`, no `blueprint.json`. Current size is well under the 35 MB CI budget; `zip-budget` in CI enforces that cap.

`blueprint.json` at the repo root pins the release asset via
`https://github.com/RegionallyFamous/odd/releases/latest/download/odd.zip` — so once the tag workflow finishes, the Playground demo starts serving the new version automatically. No blueprint edit needed for a normal release.

## If something goes wrong

- **Workflow failed before `gh release create`** — delete the tag locally + remotely (`git tag -d v0.X.Y && git push origin :refs/tags/v0.X.Y`), fix the issue, re-tag.
- **Release created but asset upload flaked** — the workflow retries once automatically. If that still fails, re-run the failed job from the Actions UI; `release-odd.yml` is idempotent on `gh release create --clobber`.
- **Released a broken build** — bump a patch version and release again. Don't force-push over a published tag; Playground users may have cached the URL.
