# WinCustomizer Marketplace Catalog

Extension catalog for **WinCustomizer** — the Uni-Hub customization manager plugin
([binary distribution](https://github.com/clashssd/win-customizer-plugin) · source is private).

The WinCustomizer manager fetches this catalog at:

```
https://raw.githubusercontent.com/clashssd/wincustomizer-catalog/main/catalog.json
```

## Format

```json
{
  "catalog": "wincustomizer",
  "version": 1,
  "updated": "2026-12-19T00:00:00Z",
  "entries": [
    {
      "id": "stub-ext",
      "name": "Stub Extension",
      "version": "0.1.0",
      "type": "feature",
      "description": "Short human-readable description",
      "zip_url": "https://github.com/clashssd/wincustomizer-catalog/releases/download/v0.1.0/stub-ext.zip",
      "sha256": "<64 lowercase hex chars>"
    }
  ]
}
```

- `type` — `widget` | `theme` | `feature`
- `zip_url` — direct download URL of the extension ZIP (must be HTTPS or a path bundled inside the plugin);
- `sha256` — SHA-256 of the ZIP; WinCustomizer verifies it before extracting anything.

## Extension ZIP layout

```
manifest.json     # { "id", "name", "version", "type", "entry": "bin/<app>.exe" }
bin/<app>.exe
```

The extension manifest `id` must match the catalog entry `id`.

## Publishing an extension

1. Build the extension ZIP and upload it as a release asset in this repository (tag `v<version>`).
2. Add an entry to `catalog.json` with the release asset `zip_url` and its SHA-256.
3. Commit and push to `main`. The manager picks it up on **Refresh catalog** (or its next catalog refresh).

The first entry, `stub-ext` (`v0.1.0`), is the demo extension bundled with the plugin.
