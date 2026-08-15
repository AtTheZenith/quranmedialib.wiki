# Developer Guide

This guide is for those who wish to extend the library's functionality or contribute to its core.

## Core Engineering Principles

QuranMediaLib is built on the principle of **Predictable Performance**.

1. **Mask-First Rendering**: We render text as grayscale masks (`'L' mode`) to decouple shape from color. This allows us to apply glows and colors without re-rendering fonts.
2. **Sub-pixel Precision**: All layout calculations use floats to prevent cumulative rounding errors in long lines.
3. **Memory-First Design**: We use `__slots__` in high-frequency classes like `StyledWord` and `Line` to reduce the memory footprint during bulk rendering. For bulk operations, prefer streaming generators over list accumulation — a single 1080p verse is ~6MB (286 verses accumulated is ~3.7GB).
4. **Natural Chunking**: Default batch sizes use `ceil(tasks / workers)`. Never hardcode low caps — each IPC round adds overhead; 58 rounds vs 12 adds ~0.5s.
5. **Throttled Monitoring**: Check memory every 10 verses during bulk rendering. Per-iteration monitoring adds measurable overhead without catching more OOMs.
6. **Memory Enforcement**: `DEFAULT_AGGREGATE_LIMIT_MB = DEFAULT_WORKERS * DEFAULT_PROCESS_LIMIT_MB`. Per-process limit is enforced synchronously in the worker (`worker_heartbeat` → `check_process_memory`). Aggregate is enforced after each parallel batch (`check_aggregate_memory`). No background monitor thread, no log spam.
7. **File-Based Benchmarks**: Avoid deserializing RGBA images over IPC. Use `output_dir` + file counting for benchmark timing. Compute SHA-256 hashes from saved files outside timing.
7. **Boring Code Rule**: We prioritize clarity and maintainability over "clever" abstractions. If a piece of logic is not immediately obvious, it is considered a liability.

## 🛡️ Security Standards

We implement a "zero-trust" approach to external input and file system access.

- **Path Validation**: All paths are validated using `_ensure_within_working_dir()` to block path traversal attacks.
- **Explicit Opt-in**: Accessing resources outside the working directory requires the `unsafe_paths=True` flag.
- **Config Trust**: Custom SQL identifiers in database configurations are rejected by default unless `trust_config=True` is provided.
- **Resource Capping**: Hard limits (e.g., `MAX_FONT_SIZE`) are enforced to prevent decompression bomb attacks.
- **Input & Canvas Bounds**: Untrusted text is rejected before measurement (`MAX_TEXT_CHARS`, `MAX_TEXT_WORDS`) and any rendered canvas is clamped to `MAX_CANVAS_DIMENSION`, so an over-wide single word cannot force an unbounded image allocation.

## 🧪 Validation, Benchmarking & Reference Management

We maintain a zero-regression policy using the `quranmedialib.check` module — the canonical entrypoint for all regression testing. It wraps pixel validation, performance benchmarks, and unit tests into a single command.

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `list` | Enumerate canonical validation scenarios |
| `run` | Quick pixel validation (no benchmarks, no unit tests) |
| `test` | Full suite: pixel validation + benchmarks + unit tests |
| `update` | (Re)generate reference images for a specific version |
| `compare` | Cross-version pixel comparison |
| `benchmark` | Standalone performance benchmarks |

### Usage

```bash
# Full suite (pixel validation + benchmarks + unit tests)
uv run -m quranmedialib.check test

# Quick pixel validation only
uv run -m quranmedialib.check test --no-benchmark

# Unit tests only
uv run -m quranmedialib.check test --unit

# (Re)generate reference images for v4.1.0
uv run -m quranmedialib.check update --version v4.1.0

# Cross-version pixel comparison
uv run -m quranmedialib.check compare v4.0.0 v4.1.0

# Standalone benchmark run
uv run -m quranmedialib.check benchmark

# List canonical scenarios
uv run -m quranmedialib.check list
```

### Reference Pipeline

The `update` command renders all canonical scenarios to PNG files under `src/quranmedialib/check/references/<version>/`. Each reference set includes:

- `scenarios.json` — scenario metadata
- `sha256sums` — integrity hashes for every page
- `perf.json` — benchmark timing artifact, plus per-page `sidecar_hashes` for `emit_sidecar` scenarios

The `compare` command performs pixel-level diffs between versions.

### Dual-Hash Geometry Validation

Since v5.0.0 the harness hashes **sidecar geometry** per page alongside pixels. During `update`, sidecar scenarios (`emit_sidecar=True`, e.g. `surah_kawthar_sidecar`) persist a SHA-256 of each page's sidecar JSON into `perf.json`; during `validate`, both hashes are recomputed from the same render path and fail on *either* mismatch. This closes the second axis: a subtle layout shift (e.g. 2px) that passes a pixel diff is caught by the geometry hash. `ValidationResult.sidecar_mismatch` is surfaced in `check run`/`check test` output. See [Spatial Sidecars](Sidecars.md) for the schema.

The harness reads only **per-page sidecar siblings** (`*_page_*.json`). The per-task `task.json` (`schema: task-1`) is documentation — absolute paths expected — and is intentionally excluded from hashing so it never invalidates cross-run refs.

### Performance Benchmarks

The benchmark path uses file-based rendering — workers save PNGs to disk via parallel async I/O, and the main process counts pages — to avoid deserializing ~3.8GB of RGBA image bytes over IPC. Memory is checked every 10 verses. Batch sizes use natural chunking (`ceil(tasks / workers)`) rather than hardcoded caps.

A dedicated per-solver regression benchmark (`test_balance_solver_regression_benchmark`, `@pytest.mark.benchmark`) times the line-balancing paths to cement the complexity contract:
- `FORWARD` (greedy) is single-pass **O(n)** — 4× the words stays ~4× the time.
- `SMOOTH` is a quadratic DP capped at `PYRAMID_MAX_WORDS` (256) — 2× the words stays ~4× the time.
It records timings and asserts generous absolute and relative-scaling bounds, so an order-of-magnitude cost regression in either solver fails loudly while remaining robust to machine speed. Run it alone with `uv run -m pytest tests/modules/test_layout_boundaries.py -k benchmark --benchmark`.

### Primary Validation Scenario

Full Surah Al-Baqarah (286 verses, surah 2) at 1080p landscape, covering all layout modes (default, arabic, translation) and every workflow type (Verse, VerseRange, Surah, IsolateWords).

### Linting and Formatting

We use Ruff for fast, consistent linting and formatting.

```bash
# Check for lint errors
uv run -m ruff check .

# Format code
uv run -m ruff format .
```

## 🚀 Extending the Library

### Type System (Python 3.13+)

We use Python 3.13 `type` statements for clear, validated type aliases. When adding new types, follow this pattern:

```python
type Color = tuple[int, int, int] | tuple[int, int, int, int]
type SurahNumber = Annotated[int, range(1, 115)]
```

### Creating a Custom Workflow

Inherit from `BaseWorkflow` and implement `get_iterator`.

- **Step 1**: Use `self.layout_config`, `self.text_config`, and `self.word_config` for sizing.
- **Step 2**: Fetch data via `DatabaseManager`.
- **Step 3**: Generate masks via `get_wimage` and `get_timage`.
- **Step 4**: Create a `VImage` to handle RTL and balanced layout, then layer it onto a `Frame` canvas.

### Adding a New Image Effect

Add your function to `modules/image.py`. Ensure the function:

1. Returns a **new** image object (do not mutate the input).
2. Supports RGBA transparency.
3. Is optimized for large images.
