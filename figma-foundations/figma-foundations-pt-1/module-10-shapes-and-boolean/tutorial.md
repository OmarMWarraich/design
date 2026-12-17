# Drawing and Boolean Operations

## Use Simple Geometry

Use rectangles, ellipses, polygons, stars, and paths to construct interface graphics. Work at a practical zoom level, keep shapes organized, and inspect their position, dimensions, stroke alignment, and corner behavior before exporting.

Corner rounding changes a rectangular control's silhouette. Corner smoothing can make that contour more squircle-like; use it intentionally and verify whether the implementation needs the same appearance.

## Combine Shapes

Boolean operations calculate a result from overlapping vector shapes:

- **Union:** combine visible shapes into a combined path.
- **Subtract:** remove the upper shape from the lower shape.
- **Intersect:** retain the overlapping area.
- **Exclude:** remove the overlapping area while retaining the rest.

Layer order matters, especially for subtract. Keep a duplicate of complex source geometry until the result is verified.

Flattening can consolidate paths, but it is generally more destructive than retaining an editable boolean relationship. Choose the operation based on the needed appearance, editability, and export requirements.

## Practice

Create one simple interface icon using two or three geometric shapes. Produce one version with a boolean operation and a second using separate editable shapes. Compare their appearance, editability, and exported structure.

## Development Note

Export icons in a format suitable for the application and verify the generated SVG structure, dimensions, color handling, and accessible usage. A visual icon does not define its interactive or screen-reader behavior.
