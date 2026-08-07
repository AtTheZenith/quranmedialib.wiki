# Core Modules

The heavy lifting of QuranMediaLib is performed by a set of specialized modules that handle text layout, spatial arrangement, and final composition.

## `VImage` (`modules/vimage.py`)

`VImage` is the central class for representing and rendering a single Quranic verse. It transforms a flat list of word images into a structured 2D arrangement.

### Key Responsibilities
- **Spatial Arrangement**: Calculates how words should be distributed across rows based on the canvas width.
- **Balanced Wrapping**: Implements the **Descending Line Balancing** algorithm (via `text_layout.py`) to ensure the text is visually centered and aesthetically pleasing.
- **Stop-Sign Awareness**: Automatically adjusts page breaks to ensure that a page doesn't end mid-phrase, prioritizing breaks at Quranic stop signs.
- **Direct Layering**: Can render itself directly onto a canvas, optimizing for performance by merging multiple word masks into a single row mask when colors are identical.

### Layout Logic
1. **Greedy Pack**: Initial pass to determine the minimum number of rows needed.
2. **Balance Pass**: If enabled, redistributes words to create a pyramidal effect.
3. **Chunking**: Allows splitting a verse across multiple pages, with backward-adjustment for stop signs.

---

## `text_layout` / `Knuth Plass` (`modules/text_layout.py`, `modules/knuth_plass.py`)

Text layout owns paragraph wrapping and line balancing for translations and rich text. It is selected per-config via `BalancingMode` (`TextConfig.balancing_mode` / `VerseConfig.balancing_mode`).

### Balancing Modes
| Mode | Solver | Complexity | Notes |
|------|--------|-----------|-------|
| `FORWARD` | Greedy max-fill (`_greedy_breaks_forward`) | O(n) | Single pass; always valid; the unconditional fallback. |
| `SMOOTH` (default) | Global flattest-split pyramid (`_global_breaks_pyramid` / `_global_by_line_count`) | O(L·n²), capped at 256 words | Minimal line count, then the least-slanted split. |
| `KNUTH_PLASS` | Optimized guarded quadratic-slack DP | quadratic-slack | Global optimum at higher cost; guarded budgets abort to greedy. |
| `TEX` | Micro-optimized faithful TeX port | quadratic-slack | Byte-identical to TeX for small inputs; budget abort → greedy. |

### Fallback Contract
Every solver returns break indices, `[]` (single line), or `None` (infeasible). A `None` result is replaced by greedy wrapping and logged with a reason and the first 100 chars of source text; `None` is returned to the caller only when greedy itself is unsatisfiable (a line budget even one-word-per-line cannot meet).

### Input & Canvas Bounds
`get_timage` rejects text longer than `MAX_TEXT_CHARS` (10,000) or with more than `MAX_TEXT_WORDS` (1,000) tokens before measuring, and clamps any resulting canvas to `MAX_CANVAS_DIMENSION` (5,000) with a `WARNING`. These keep untrusted input from driving layout-solver, measurement, or image-allocation cost unbounded.

---

## `Frame` (`modules/frame.py`)

`Frame` is the composition engine. It provides a fixed-size RGBA canvas and a set of tools to layer content onto it with precision.

### Key Responsibilities
- **Canvas Management**: Maintains the final high-resolution image.
- **Alignment Engine**: Handles horizontal (`LEFT`, `CENTER`, `RIGHT`) and vertical (`TOP`, `CENTER`, `BOTTOM`) alignment of layered objects.
- **Coordinate Calculation**: Automatically calculates the exact `(x, y)` anchor based on object dimensions, canvas padding, and custom offsets.
- **Polymorphic Layering**: Supports layering different types of content:
  - **`Layerable` objects (like `VImage`)**: Delegates the rendering to the object's own `.layer()` method.
  - **Masks (`'L' mode images`)**: Pastes a solid color using the mask.
  - **RGBA Images**: Performs alpha-compositing for professional transparency effects.

### The Layering Process
When an object is layered, `Frame` performs the following steps:
1. **Sizing**: Retrieves the width and height of the object.
2. **Alignment**: Calculates the base anchor based on `HorizontalAlignment` and `VerticalAlignment`.
3. **Offsetting**: Applies `wimage_x_offset` and `wimage_y_offset` from the configuration.
4. **Execution**: Pastes or composites the image onto the canvas.
