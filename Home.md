# ODD — Apps for OpenStation

**ODD is an app shop for [OpenStation](https://github.com/WordPress/openstation).** OpenStation turns WordPress into a desktop; ODD fills that desktop with apps worth opening. It uses OpenStation's native windows, launchers, settings, and `wp.os` APIs rather than replacing the host shell.

The production catalog currently contains one app: **ODD Notes 1.3.0**.

## Try it

- [Current `main` in WordPress Playground](https://odd.regionallyfamous.com/go/dev/)
- [Stable WordPress.org demo](https://odd.regionallyfamous.com/go/)
- [Production catalog registry](https://odd.regionallyfamous.com/catalog/v1/registry.json)

The dev launcher installs OpenStation 1.1.0 and the latest ODD `main` commit. Use it for changes that have reached GitHub but have not received a WordPress.org plugin release.

## Start here

- **[Architecture](./Architecture)** — the apps-only runtime, catalog, native windows, and REST boundaries.
- **[ODD Notes](./ODD-Notes)** — storage, local recovery, concurrency, and source layout.
- **[Developing](./Developing)** — build, validation, and browser-test workflow.
- **[Release Policy](./Release-Policy)** — preview catalog, production catalog, and plugin release lanes.
- **[Releasing](./Releasing)** — operational checklist and Playground verification.
- **[Gotchas](./Gotchas)** — Playground transport, catalog caching, app versions, and draft rules.

## Current baseline

- ODD plugin: **1.1.6** on `main` and WordPress.org
- ODD Notes catalog app: **1.3.0**
- WordPress: **6.8+**
- PHP: **8.1+**
- OpenStation: **1.1.0+** (WordPress.org slug: `desktop-mode`)

## Current product scope

ODD owns two visible surfaces:

1. **ODD Shop**, a native OpenStation window with a single Apps section.
2. **ODD Notes**, an app installed from the verified remote catalog.

Wallpaper, icon-set, cursor, widget, shuffle, and custom-placement systems are no longer loaded or published. Historical pages remain in the wiki for repository archaeology, but they are not part of the active product contract.
