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
