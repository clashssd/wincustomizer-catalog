# WinCustomizer Marketplace Catalog

Extension catalog for **WinCustomizer** — the Uni-Hub customization manager plugin
([binary distribution](https://github.com/clashssd/win-customizer-plugin) · source is private).

The WinCustomizer manager fetches this catalog at:

```
https://raw.githubusercontent.com/clashssd/wincustomizer-catalog/main/catalog.json
```

## Extensions

| Entry | Type | Version | Archive |
|---|---|---|---|
| `stub-ext` — Stub Extension | `feature` | 0.1.0 | [v0.1.0 stub-ext.zip](https://github.com/clashssd/wincustomizer-catalog/releases/download/v0.1.0/stub-ext.zip) |
| `music-widget` — Music Widget | `widget` | 0.1.0 | [v0.1.1 music-widget.zip](https://github.com/clashssd/wincustomizer-catalog/releases/download/v0.1.1/music-widget.zip) |

### Music Widget

A frameless, transparent desktop widget that mirrors whatever is playing in any Windows music player through SMTC:

- **4 skins** — Aura (portrait blurred-art card), Onyx (dark landscape card), Glass (translucent compact bar) and Mono (square minimal).
- **5 audio visualizers** — Bars, Mirror, Radial, Wave and Dots, driven by a real WASAPI loopback capture with AGC (no microphone, no network).
- **Custom media covers** — any photo, GIF or video instead of album art.
- **Personalization** — 8 accent presets plus a custom color, 0–85% transparency, corner radius, 4 font styles and toggles for source label, album, volume, progress and like button.
- **Free resizing** — drag any edge or corner; the size is saved between launches. Overlays temporarily expand tiny windows so settings stay readable.
- **Mini bar** — the minimize button collapses the widget into a compact bar; double-click it to restore.
- **Local track search** — searches your own Music folder for audio files (metadata read locally via lofty).
- **No console, no taskbar button** — runs as a tool window; all settings live in a local JSON file.

Install it from **WinCustomizer → Marketplace → Music Widget → Install**, then **Start**.

## Format

```json
{
  "catalog": "wincustomizer",
  "version": 1,
  "updated": "2026-12-19T09:30:00Z",
  "entries": [
    {
      "id": "music-widget",
      "name": "Music Widget",
      "version": "0.1.0",
      "type": "widget",
      "description": "Short human-readable description",
      "zip_url": "https://github.com/clashssd/wincustomizer-catalog/releases/download/v0.1.1/music-widget.zip",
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

`music-widget` (v0.1.0) was published with release `v0.1.1`:

```
c8b3d330fa6ed1abe22a17ea50c260cefc456ed1c6e2c3634b06465ea4eb30a1  music-widget.zip
bbb201ee59021e54a6eb1d9d144a7901f1266b06ce01cdcc935ced2f64d663a7  stub-ext.zip (bundled copy in the plugin)
```

The original `stub-ext` release asset (`v0.1.0`) is unchanged and remains pinned by its published hash.
