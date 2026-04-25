# ODD Developer Wiki

Technical documentation for contributors to [ODD — Outlandish Desktop Decorator](https://github.com/RegionallyFamous/odd).

End users should start with the [README](https://github.com/RegionallyFamous/odd#readme) or [try the Playground demo](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/RegionallyFamous/odd/main/blueprint.json).

## Pages

- **[Architecture](./Architecture)** — file tree, the single-window / single-REST / server-canonical-icons contracts, live scene swaps, icon accent pipeline.
- **[Developing](./Developing)** — local iteration workflow, CI checks, validators.
- **[Adding a Scene](./Adding-a-Scene)** — four-file contract for a new wallpaper, the scene module API.
- **[Adding an Icon Set](./Adding-an-Icon-Set)** — manifest + 13 SVGs, the `currentColor` accent convention, the three-size rule.
- **[Releasing](./Releasing)** — version bumps, tagging, the `release-odd.yml` workflow.
- **[Gotchas](./Gotchas)** — prior incidents worth remembering: SVG control bytes, client-side live-swap rabbit hole, Playground CORS, Pixi v8 ticker traps.

## Host plugin contract

ODD layers on top of **[WP Desktop Mode](https://github.com/WordPress/desktop-mode)** v0.5.0+. Everything ODD does happens through documented extension points:

- Registers a wallpaper (`wp.desktop.registerWallpaper`) and a native window (`wp_register_desktop_window`).
- Filters dock tiles (`wp_desktop_dock_item`) and desktop shortcuts (`wp_desktop_icons`) at priority 20.
- Subscribes to the wallpaper visibility hook (`wp-desktop.wallpaper.visibility`).

The plugin ships no host-side patches and never reaches into WP Desktop internals.
