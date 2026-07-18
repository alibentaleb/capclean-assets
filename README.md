# CapClean Assets

Static asset catalog served over GitHub Pages. The app reads `catalog.json`
(the single source of truth) and downloads entries on demand.

```
catalog.json      ← the app's entry point (STYLE_CATALOG_URL)
caption-styles/   ← downloadable CaptionSpec JSONs (+ fonts if any)
templates/        ← downloadable CapTemplate recipe JSONs
sound-fx/         ← downloadable SFX wav files
previews/         ← card preview images (future)
```

Publishing an update = edit files in the app repo's `catalog/` dir and run
`tool/publish_catalog.ps1`. New styles/templates reach every installed app
with no store release.
