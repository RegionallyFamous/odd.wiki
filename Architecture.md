# Architecture

## One-line summary

ODD is an apps-only WordPress plugin for OpenStation. The plugin provides a native Shop, a verified `.wp` app installer, and the WordPress storage/REST service used by ODD Notes. The app itself ships through the production catalog.

## Active runtime

`odd/odd.php` loads one canonical path:

```text
odd.php
├── includes/dependencies.php       OpenStation availability and feature checks
├── includes/apps/bootstrap.php     app storage, validation, serving, and native surfaces
├── includes/content/bootstrap.php  catalog, archive validation, install, and reconciliation
├── includes/notes/bootstrap.php    ODD Notes service, REST controller, and template
├── includes/enqueue.php            Shop assets and session-bound config
└── includes/native-window.php      ODD Shop native window and launcher
```

The old decoration modules remain in the repository but are not required by the bootstrap. `_tools/catalog-sources/catalog.json` is the production allowlist and currently enables only `odd-notes`.

## Native windows

ODD registers through OpenStation's public PHP APIs:

| ID | Surface | Owner |
| --- | --- | --- |
| `odd` | ODD Shop window and desktop launcher | Plugin runtime |
| `odd-app-odd-notes` | ODD Notes native window and launcher | Installed app + Notes runtime |

OpenStation owns placement through `itemVisibility`, window lifecycle, desktop/dock rendering, focus, resize, and surrounding chrome. ODD does not patch those surfaces.

## App catalog and installation

The production registry is `https://odd.regionallyfamous.com/catalog/v1/registry.json`. ODD fetches it with a bounded, HTTPS-only request and retains a verified fallback. Catalog installs:

1. Resolve the requested row from the server-owned registry.
2. Download the `.wp` archive.
3. Verify size and SHA256.
4. Validate the archive, manifest type/slug/version, paths, and allowed files.
5. Replace an existing install only after the replacement has passed validation.
6. Store app files under the WordPress uploads directory so plugin upgrades do not erase them.

Important catalog routes include:

| Route | Purpose | Capability |
| --- | --- | --- |
| `GET /odd/v1/bundles/catalog` | Apps visible to the current user | `read` |
| `POST /odd/v1/bundles/install-from-catalog` | Verified install/update | `manage_options` |
| `POST /odd/v1/bundles/refresh` | Refresh the remote registry | `manage_options` |
| `POST /odd/v1/bundles/upload` | Sideload a validated `.wp` bundle | `manage_options` |
| `DELETE /odd/v1/bundles/{slug}` | Uninstall a bundle | `manage_options` |

## ODD Notes storage

ODD Notes uses OpenStation's `wpd_note` post type. Title and body live in WordPress posts; tags, favorite/archive state, and an optimistic-concurrency version live in post meta. Pinned/public state uses the OpenStation note model.

The authenticated `odd-notes/v1` namespace provides:

| Route | Purpose |
| --- | --- |
| `GET /notes` | Visible note library and tag index |
| `POST /notes` | Create a note |
| `POST /notes/{id}` | Update a note using Playground-safe editable transport |
| `DELETE /notes/{id}` | Move a note to WordPress Trash |
| `GET /notes/{id}/revisions` | List WordPress revisions |
| `POST /notes/{id}/revisions/{revision}/restore` | Restore a revision |

Every route requires a logged-in user with `read`, an enabled OpenStation session, and an installed/enabled ODD Notes app. Ownership is checked again for mutations.

## Draft and conflict model

WordPress is the primary store. The browser journal is only a recovery layer.

- Journal keys include a server-generated installation UUID and user ID, preventing temporary Playground sites on the same origin from sharing drafts.
- Client typing updates display timestamps but preserves WordPress's `version` and `updatedAtMs` lock tokens until a save succeeds.
- A recovery draft identical to the WordPress copy is silently removed.
- A stale retry whose requested content is already saved returns the current note instead of a false `409` conflict.
- Only a stale request with genuinely different editable content opens the conflict choice.

## Source and generated artifacts

```text
_tools/catalog-sources/apps/odd-notes/src/   maintainable TypeScript runtime
_tools/catalog-sources/apps/odd-notes/component-snapshot/
                                             pinned OpenStation UI components
_tools/catalog-sources/apps/odd-notes/bundle-src/
                                             installable app source tree
site/catalog/v1/bundles/odd-notes.wp         deterministic production bundle
odd/data/fallback-registry.json              plugin fallback catalog snapshot
```

`npm run build:notes` produces the minified app runtime. `_tools/build-catalog.py` packages the `.wp` archive and registry. CI rejects drift between source and committed generated files.

## Release boundary

ODD Notes app bytes and metadata can ship through the catalog. Changes to PHP services, REST behavior, installer/security logic, or the plugin fallback registry require a versioned plugin release before stable WordPress.org installs receive them. The dev Playground always tests `main` and is therefore the correct lane for unreleased runtime changes.
