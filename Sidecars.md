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

The page sidecar is a **`layers[]` class-graph**: each placed layer carries a `class_type` discriminator and its own resolved geometry. A verse page is a `vimage` layer (rows → words) plus a `translation` layer when a translation was placed:

```json
{
  "schema": "spatial-1",
  "surah": 108,
  "ayah": 1,
  "page": 1,
  "dimensions": {"width": 1920, "height": 1080},
  "layers": [
    {
      "class_type": "vimage",
      "x": 592, "y": 292, "w": 736, "h": 196,
      "rows": [
        {
          "x": 592, "y": 292, "width": 736, "height": 196,
          "words": [
            {"index": 1, "class_type": "word", "text": "إِنَّآ",
             "x": 1183, "y": 292, "w": 145, "h": 196, "wbw": "indeed, we"}
          ]
        }
      ]
    },
    {
      "class_type": "translation",
      "bbox": {"x": 0, "y": 0, "w": 999, "h": 44},
      "position": {"x": 127, "y": 694},
      "exceeded_bounds": false,
      "text": "Indeed, We have granted you, [O Muhammad], al-Kawthar."
    }
  ]
}
```

- **Keys are chronological, not sorted** — emitted in schema order (`schema → surah → ayah → page → dimensions → layers`, and within a record `bbox → position → exceeded_bounds → text`). This ordering is a spec contract, preserved through serialization.
- **`class_type`** — the per-layer discriminator: `"vimage"` (verse row block), `"translation"` (placed translation paragraph), `"image"` (any other placed image). VImage layers carry `rows`, each with a `words` list.
- **`index`** — 1-based word position in the surah/verse sequence (matches `surah:verse:word` keys). Combined annotation batches emit **one record per source word**, sharing the batch's pixel box. Word records inside rows carry `class_type` `"word"` or `"verse_number"`.
- **`translation`** — optional; present only when a translation image was placed on that page. Carries the raw rich-text translation string in `text` (tags intact) alongside the geometry.
- **Integer, page-relative coordinates; no config snapshot, no fonts, no absolute paths, no timestamps.**

### Self-describing emission

Each `Layerable` owns its sidecar record: `VImage.layer()` accepts an optional `sidecar_sink` and emits its fully-built `vimage` node (block box + per-row boxes + flat word records) straight from its placement loop. `Frame` collects these nodes into `sidecar_layers` when `collect_sidecar=True` (zero-cost otherwise). `build_sidecar` is a thin assembler over the collected `layers[]` that applies only emission-time concerns the renderer must not know: the wbw join and combined-batch expansion. A custom `Layerable` self-describes by accepting `sidecar_sink` in its `layer()` and emitting its own `class_type` node.

## Per-task Sidecar (`task-1`)

Each render task also writes one **`task.json`** at the output root (beside the `page_N.png` set) — a *documentation* record of the process that produced the pages:

```json
{
  "schema": "task-1",
  "workflow": "surah",
  "surah": 108,
  "ayah_range": {"start": 1, "end": 3},
  "annotate": true,
  "separate_translations": false,
  "parallel": false,
  "mode": "default",
  "aspect_ratio": "landscape",
  "resolution": "1080p",
  "config": {
    "frame": {"max_width": 1920, "image_height": 1080, "aspect_ratio": "landscape", "mode": "default"},
    "word": {"font_size": 80, "font": {"name": "Hafs", "path": "…hafs.otf"}},
    "verse": {"word_spacing": 20, "row_spacing": 30, "max_rows_per_page": 2, "balanced_wrapping": true, "balancing_mode": "SMOOTH"},
    "text": {"font_size": 36, "font_path": "…inter.ttf", "highlight_color": [255, 215, 0, 255]}
  },
  "database": [
    {"name": "quran", "filepath": "…quran.db"},
    {"name": "translation", "filepath": "…english_sahih.db"},
    {"name": "wbw", "filepath": "…english_wbw.db"}
  ],
  "fonts": [
    {"role": "word", "name": "Hafs", "path": "…hafs.otf"},
    {"role": "translation", "name": "inter", "path": "…inter.ttf"}
  ]
}
```

- **Not a validation contract.** `task.json` documents a specific machine's run — absolute paths are expected — and the harness hashes **only** per-page sidecar siblings. It exists so an agent or human auditing a page set can reproduce or adjust the task without re-deriving parameters.
- Recorded identity: workflow type (`"surah"` / `"verse_range"`), surah, ayah range, `annotate`, `separate_translations`, `parallel`, plus the resolved `frame`/`word`/`verse`/`text` configs and the database/font resources.

## Properties

- **Deterministic** — identical input produces byte-identical page-sidecar bytes.
- **Schema versioning is independent of the library version.** Consumers key off `schema` alone. Universal-contract changes bump to `spatial-2`; type-declared metadata additions do not.
- **Dual-axis validation** — `quranmedialib.check` hashes sidecar geometry per page alongside pixels during `update`/`validate`. A subtle layout shift that passes the pixel diff fails the geometry hash.

## Consumer

Sidecars are the input contract for the **agent loop**: an external agent reads structured geometry, adjusts layout *parameters*, and re-invokes the deterministic core. See the [Developer Guide](Developer-Guide.md) for validation details.