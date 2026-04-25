# Adding an Icon Set

An icon set is a folder under `odd/assets/icons/<slug>/` with a `manifest.json` + 13 SVGs. The registry scans the folder at boot, so no PHP or JS edit is required.

## 1. Create the folder

```
odd/assets/icons/my-set/
```

## 2. Write the manifest

`odd/assets/icons/my-set/manifest.json`:

```json
{
  "slug": "my-set",
  "label": "My Set",
  "franchise": "Original",
  "accent": "#4ea1ff",
  "description": "One-line pitch for the panel card.",
  "preview": "dashboard.svg",
  "icons": {
    "dashboard":  "dashboard.svg",
    "posts":      "posts.svg",
    "pages":      "pages.svg",
    "media":      "media.svg",
    "comments":   "comments.svg",
    "appearance": "appearance.svg",
    "plugins":    "plugins.svg",
    "users":      "users.svg",
    "tools":      "tools.svg",
    "settings":   "settings.svg",
    "profile":    "profile.svg",
    "links":      "links.svg",
    "fallback":   "fallback.svg"
  }
}
```

- `slug` must match the folder name exactly.
- `accent` must match `^#[0-9A-Fa-f]{3,8}$`.
- All 13 icon keys are canonical; see the filter in `odd/includes/icons/dock-filter.php` for the admin-menu-slug → key mapping. Skipping a key just means that admin page gets the `fallback` icon.

## 3. Author the SVGs

Every icon is a single SVG file, flat in the set's folder. Recommended contract:

- **`viewBox="0 0 24 24"`** — one coordinate system for all icons in the set.
- **1.5-unit baseline stroke** for line-based sets; pure fills for stencil sets.
- **No detail finer than 2 units** — anything smaller disappears at 20 px on the dock.
- **One `<title>` element** — used by screen readers. Plain text, no control bytes (see [Gotchas](./Gotchas)).
- **`role="img"`** + **`aria-label`** on the root `<svg>` for accessibility.

### The three sizes an icon has to survive

Every icon is rendered in three contexts. A design only ships if it reads at all three:

| Size | Context | Constraints |
|---|---|---|
| ~20–24 px | Dock tile | Strokes under 1.5u smear; interior detail under 2u disappears. Squint-test before shipping. |
| ~48 px | Desktop shortcut | Room for one distinguishing detail. Still monochrome — WP Desktop tints the container. |
| ~96–128 px | Panel preview | The hero view, on the accent-tinted card. Line-weight hierarchy becomes visible here. |

Design rule that falls out: stick to a 24-unit viewBox, 1.5u baseline stroke, no detail finer than 2u, one optional secondary element at 1u opacity 0.6.

## 4. Respect the `accent` — use `currentColor`

To make the manifest's `accent` actually drive the rendered paint, author your SVGs with `currentColor`:

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" role="img" aria-label="Dashboard">
  <title>Dashboard - My Set</title>
  <g fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
    <rect x="3" y="3" width="18" height="18" rx="1"/>
  </g>
</svg>
```

The registry in `odd/includes/icons/registry.php` detects `currentColor` in the file, substitutes it with the manifest's `accent` hex, and serves the icon as a `data:image/svg+xml;utf8,...` URI. One hex edit retints the whole set.

Use `opacity="0.4"` (or similar) for secondary detail rather than a second hardcoded color — it stays tint-friendly.

Sets that hardcode hex values in their SVGs (e.g. the legacy `code-rain`) still work — the registry returns plain URLs for them. Mixed-style sets work too.

### Why data URIs and not CSS variables

WP Desktop renders icons via `<img src="">`. Browsers sandbox `<img>`-loaded SVGs — CSS variables on the surrounding page can't reach inside. Baking the accent into the SVG payload is the only reliable way.

## 5. Validate

```bash
odd/bin/validate-icon-sets
```

Checks:

- `manifest.json` parses and has `slug / label / franchise / accent / icons`.
- `manifest.slug` matches the directory name.
- `accent` is a `#hex` color.
- Every icon referenced in `manifest.icons` exists on disk.
- Every `.svg` parses as well-formed XML, with a `viewBox` or `width+height`.
- No control bytes `< 0x20` (outside `\t\n\r`) in any SVG body — catches the [v0.1.0 em-dash bug](./Gotchas).
- No orphan `.svg` files on disk that aren't referenced by the manifest (warning).

CI runs this on every PR.

## Existing sets as reference

| Set | Accent | Style |
|---|---|---|
| `blueprint` | `#4ea1ff` | Draftsman line art, 1.5u strokes + dimension ticks |
| `monoline` | `#6c5ce7` | Single unbroken stroke per icon, 2u round caps |
| `brutalist-stencil` | `#ff7a00` | Filled monolithic glyphs, no outlines — best 20px survivor |
| `arctic` | `#a3d9ff` | Frost-blue line icons + small magenta accent dot |
| `filament` | `#9be6ff` | Hair-thin single-stroke line icons |
| `fold` | `#d6b48a` | Flat folded-paper icons (hardcoded palette, non-tintable) |
| `code-rain` | `#00ff41` | Matrix wireframe (legacy hardcoded palette) |

## Generator script

The reboot's three icon sets (`arctic`, `filament`, `fold`) are generated from a single source of truth: `_tools/gen-icon-sets.py`. Adding a fourth generative set is a small edit to that script — define the palette and line-weight tokens, run the script, commit the output.
