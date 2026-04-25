# Releasing

## Versioning

Version lives in two places inside `odd/odd.php` — they must agree:

- the `Version:` header comment (`* Version: 0.X.Y`)
- the `ODD_VERSION` constant (`define( 'ODD_VERSION', '0.X.Y' );`)

All other script / style / REST calls compute their cache-busting version from `ODD_VERSION` at runtime, so you never need to bump anything else.

## Cutting a release

1. **Bump both version strings** in `odd/odd.php`. The pre-commit hook will reject the commit if they drift.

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
