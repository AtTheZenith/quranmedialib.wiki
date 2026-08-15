# Spatial Sidecars

Introduced in **v5.0.0**. File-writing workflows (`SurahWorkflow`, `VerseRangeWorkflow`) can emit a deterministic JSON sidecar beside every PNG. The sidecar records the page's exact layout state — the same state the compositor draws — so it agrees with the pixels **by construction**, never by re-parsing rendered output.

## Enabling Sidecars

`emit_sidecar=True` requires `output_dir`:

```python
from quranmedialib import SurahWorkflow, LANDSCAPE_PRESET

preset = LANDSCAPE_PRESET["default"]["1080p"]
workflow = SurahWorkflow(preset)

iterator = workflow.get_iterator(
    surah=112,
    output_dir="output/surah112",
    emit_sidecar=True,
)
for page_num, page_images in enumerate(iterator, 1):
    for img in page_images:
        img.save(f"surah112_p{page_num}.png")
```

Every `page_N.png` gains a sibling `page_N.json`. `emit_sidecar` defaults to `False` — explicit opt-in. Bytes mode (`use_bytes=True`) never produces sidecars.

## Schema (`spatial-1`)

```json
{
  "schema": "spatial-1",
  "surah": 112,
  "ayah": 1,
  "page": 1,
  "dimensions": {"width": 1920, "height": 1080},
  "rows": [
    {
      "row": 0,
      "y": 120,
      "width": 900,
      "height": 80,
      "words": [
        {"index": 1, "text": "قُلْ", "wbw": "Say", "class_type": "word",
         "x": 100, "y": 130, "width": 90, "height": 60}
      ]
    }
  ],
  "translation": {
    "bbox": {"x": 0, "y": 0, "width": 1500, "height": 120},
    "position": {"x": 200, "y": 900},
    "exceeded_bounds": false
  }
}
```

- **`index`** — 1-based word position in the surah/verse sequence (matches `surah:verse:word` keys). Combined annotation batches emit **one record per source word**, sharing the batch's pixel box.
- **`class_type`** — `"word"` or `"verse_number"` (the record discriminator).
- **`translation`** — optional; present only when a translation image was placed on that page.
- **Integer, page-relative coordinates; no config snapshot, no fonts, no absolute paths, no timestamps.**

## Properties

- **Deterministic** — identical input produces byte-identical sidecar bytes.
- **Schema versioning is independent of the library version.** Consumers key off `schema` alone. Universal-contract changes bump to `spatial-2`; type-declared metadata additions do not.
- **Dual-axis validation** — `quranmedialib.check` hashes sidecar geometry per page alongside pixels during `update`/`validate`. A subtle layout shift that passes the pixel diff fails the geometry hash.

## Consumer

Sidecars are the input contract for the **agent loop**: an external agent reads structured geometry, adjusts layout *parameters*, and re-invokes the deterministic core. See the [Developer Guide](Developer-Guide.md) for validation details.