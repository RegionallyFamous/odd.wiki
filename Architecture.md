# Architecture

## File tree

```
odd/
├── odd.php                          main bootstrap + ODD_VERSION constant
├── includes/
│   ├── enqueue.php                  odd / odd-panel / odd-gear script handles + localized config
│   ├── rest.php                     /odd/v1/prefs (GET+POST)
│   ├── migrate.php                  activation-time b-roll -> odd migration (idempotent)
│   ├── native-window.php            wp_register_desktop_window('odd', ...)
│   ├── wallpaper/
│   │   ├── registry.php             scenes.json reader + slug helpers
│   │   └── prefs.php                per-user pref getters (odd_wallpaper_*)
│   └── icons/
│       ├── registry.php             scans assets/icons/*/manifest.json, tints SVGs
│       └── dock-filter.php          wp_desktop_dock_item + wp_desktop_icons @ priority 20
├── src/
│   ├── gear.js                      floating gear pill (bottom-left) → opens 'odd' window
│   ├── panel/
│   │   └── index.js                 native-window render callback (sidebar + sections)
│   └── wallpaper/
│       ├── index.js                 boot + registerWallpaper('odd') + shared mount runner
│       ├── picker.js                legacy in-canvas picker (hidden, kept for fallback)
│       ├── audio.js  easter-eggs.js
│       ├── scenes.json  drifters.json
│       └── scenes/*.js              self-registering scene modules
├── assets/
│   ├── wallpapers/  previews/  cutouts/  atlases/  drifters/
│   └── icons/
│       └── <slug>/                  manifest.json + 13 SVGs
└── bin/
    ├── build-zip                    → dist/odd.zip
    ├── validate-scenes
    ├── validate-icon-sets
    └── check-version
```

## Single-window contract

Both the floating gear (`src/gear.js`) and the registered desktop icon (`includes/native-window.php`) call `wp.desktop.registerWindow({ id: 'odd', baseId: 'odd', ... })`. WP Desktop's window manager reuses any window with a matching `baseId`, so there's always at most one Control Panel on screen.

The panel body renders from `window.wpDesktopNativeWindows.odd = body => { … }` in `src/panel/index.js`. Layout is a fixed-width sidebar (Wallpaper / Icons / About) + a scrollable content pane. All state flows through REST.

## Single REST namespace

`POST /wp-json/odd/v1/prefs` accepts any subset of:

| Key | Shape | Written to |
|---|---|---|
| `wallpaper` | scene slug, validated against `odd_wallpaper_scene_slugs()` | `odd_wallpaper` |
| `favorites` | `slug[]` capped to 50 | `odd_favorites` |
| `recents` | `slug[]` capped to 12 | `odd_recents` |
| `shuffle` | `{ enabled: bool, minutes: 1..240 }` | `odd_shuffle` |
| `audioReactive` | bool | `odd_audio_reactive` |
| `iconSet` | set slug or `"none"` | `odd_icon_set` |

`GET /wp-json/odd/v1/prefs` returns the user's prefs plus the catalog of installed scenes and icon sets so the panel can hydrate without re-fetching. Permission callback is `is_user_logged_in`. The panel also ships the same state inlined via `wp_localize_script( 'odd-panel', 'odd', … )` so first paint doesn't wait on a round-trip.

## Live scene swaps

Panel clicks fire `wp.hooks.doAction( 'odd/pickScene', slug )` in parallel with the REST POST. The wallpaper engine subscribes under the `odd/wallpaper` namespace and swaps the scene immediately — same transition contract as the legacy picker, no reload.

## Icon swaps (server-canonical)

Icon-set changes trigger a 180 ms fade + `window.location.reload()` after the POST succeeds. Re-render happens server-side through two filters in `includes/icons/dock-filter.php`:

- **`wp_desktop_dock_item`** (priority 20, 2-arg): per-tile swap keyed by `odd_icons_slug_to_key( $menu_slug )`, e.g. `edit.php` → `posts`. Falls back to the set's `fallback` icon when a set ships no specific match.
- **`wp_desktop_icons`** (priority 20): re-skins desktop shortcuts by the same key logic, but **skips** the ODD Control Panel icon itself so its gear stays recognizable regardless of the active set.

Why server-canonical: the v0.1.4 lesson from the legacy `b-roll-icons` plugin was that `data-menu-slug` on dock DOM is the *sanitized CSS ID* (`menu-posts`), not the raw menu slug (`edit.php`) — client-side DOM surgery was unreliable. Don't regress.

## Icon accent pipeline

Every icon set declares an `accent` hex in its manifest. For sets whose SVGs opt in by using `stroke="currentColor"` / `fill="currentColor"`:

1. `odd_icons_tint_svg_data_uri()` in `includes/icons/registry.php` reads the SVG, substitutes `currentColor` with the manifest hex, returns a `data:image/svg+xml;utf8,<url-encoded>` URI.
2. `odd_icons_get_sets()` returns tinted data URIs in the `icons` map instead of plain URLs.
3. Dock + desktop-icon filters and the panel thumb grid all consume the same field — one manifest edit retints the entire set.

Sets that hardcode hex in their SVGs (e.g. the legacy `code-rain`) return plain URLs and are unaffected. Mixed-style sets "just work".

Why data URIs: WP Desktop renders icons via `<img src="">`, and browsers sandbox `<img>`-loaded SVGs — CSS variables on the surrounding page can't reach inside. Baking the accent into the SVG payload is the only reliable way to make one `accent` value actually drive the paint.

## Scene module API

Every `odd/src/wallpaper/scenes/<slug>.js` self-registers:

```javascript
( function () {
    'use strict';
    window.__odd = window.__odd || {};
    window.__odd.scenes = window.__odd.scenes || {};
    var h = window.__odd.helpers;

    window.__odd.scenes[ '<slug>' ] = {
        setup:          function ( env ) {},               // required
        tick:           function ( state, env ) {},        // required; env.dt clamped to 2.5
        onResize:       function ( state, env ) {},        // optional
        cleanup:        function ( state, env ) {},        // optional
        stillFrame:     function ( state, env ) {},        // optional — reduced-motion pose
        transitionOut:  function ( state, env, done ) {},  // optional
        transitionIn:   function ( state, env ) {},        // optional
        onAudio:        function ( state, env ) {},        // optional — only when env.audio.enabled
        onEgg:          function ( name, state, env ) {},  // 'festival' | 'reveal' | 'peek'
    };
} )();
```

`env` carries `{ app, PIXI, ctx, helpers, dt, parallax: {x,y}, reducedMotion, tod, todPhase, season, audio: {enabled, level, bass, mid, high}, perfTier: 'high'|'normal'|'low' }`. Scenes that ignore new fields are unaffected.

The shared mount runner in `src/wallpaper/index.js` owns:

- Pixi app creation (`await app.init`, `app.canvas`)
- The `wp-desktop.wallpaper.visibility` subscription + `document.visibilitychange` pause
- Per-minute `env.tod` recompute, rolling-FPS `env.perfTier` sampler
- The chaos-cast overlay (two random `weird: true` drifters from `drifters.json` per swap)
- The shuffle scheduler (every `odd_shuffle.minutes`)
- Audio analyser sampling

**Swap-in-place**: the same `PIXI.Application` is reused across scene swaps. `app.stage.removeChildren()` runs between swaps; scenes must tolerate a fresh-but-reused app. Anything allocated outside the Pixi scene graph (timers, `window` listeners) belongs in `cleanup`.

## Pixi v8 conventions

- `new PIXI.Application()` + `await app.init({ … })` — v7 constructor options don't work.
- `app.canvas`, not `app.view`.
- Fluent Graphics: `g.rect(…).fill({…})`, `g.moveTo().lineTo().stroke({…})`.
- `app.ticker.add( ticker => { const dt = ticker.deltaTime } )` — callback receives a `Ticker`, not a number.
- Bloom layers: `h.makeBloomLayer(PIXI, strength)` returns a `Container` with `blendMode='add'` + `BlurFilter`.
- Teardown: `app.destroy(true, { children: true, texture: true })` — the shared runner does this.

`ticker.deltaTime` after a backgrounded tab can be huge. The runner clamps it to 2.5 before `tick` receives it.

## Migration from b-roll / b-roll-icons

ODD replaced two earlier plugins, `b-roll` (wallpapers) and `b-roll-icons` (dock icons). An activation-time migration in `includes/migrate.php` copies every `b_roll_*` / `b_roll_icons_set` user_meta key into the matching `odd_*` key non-destructively, and rewrites each user's `wpdm_os_settings.wallpaper` from `'b-roll'` to `'odd'` so WP Desktop picks up the renamed wallpaper.

GitHub keeps a permanent redirect from the old `RegionallyFamous/b-roll` repo so historical Playground links keep working — but new content should always use the canonical `RegionallyFamous/odd` URL.
