# Refactor Libraries and Refine Vectors

## Learning Outcomes

- Review a library update before accepting shared changes.
- Move styles and components to a dedicated source file while preserving consumers.
- Swap libraries using compatible names and inspect unmatched items.
- Clean and control custom vector paths.

## Review Before Applying Updates

When a shared library changes, use side-by-side and overlay comparisons before accepting the update. Toggle the overlay or review a limited sample first when the source and consumer appear visually identical; a spacing, text, or nested-instance change can be easy to miss.

Record the purpose of the update and test representative screens after applying it. A visual match in one component is not proof that every variant or override remains valid.

## Refactor Styles to a Source File

Move shared styles from a working project into a dedicated source file when the styles are meant to serve multiple products or future work. Preserve the original publication relationship, then publish the new source so consuming files can relink to the moved definition.

Migrate colors, text styles, grids, and effects in controlled groups. Verify a consumer file's style definition now points to the intended source rather than assuming a copied value is connected correctly.

## Move Components and Nested Dependencies

A main component can depend on nested icons, pricing regions, or other component instances. When moving components to a new source file, include the dependencies and inspect nested links. Moving only the visible outer component can leave the new library pointing back to the old file.

Use a dedicated test consumer to confirm every nested reference resolves to the new source. Publish reviewed updates, then unpublish or retire the old source only after consumers are migrated.

## Swap Libraries Safely

Library swapping is based on matching asset identities, such as names and structure. Matching styles and components can move to the new source, while missing names or incompatible structures retain the old definition or fail to map.

Treat a library swap as a migration:

1. Name and structure the target library deliberately.
2. Save or duplicate the consumer state.
3. Swap and inspect unmatched assets.
4. Review representative states and overrides.
5. Reset only deliberate incompatible overrides.
6. Publish and communicate the migration separately from routine visual updates.

## Refine Vectors

Use temporary alignment groupings and selection shortcuts to organize imported icons without permanently adding unnecessary groups. Keep fill and stroke behavior clear, avoid excessive points, and use outline only when editing the path is the intended outcome.

With the Pen tool, place few deliberate anchor points, adjust handle length and direction, and remove or break points only where the contour requires it. Re-enable snapping after a precision drawing task if it was changed to position anchor points freely.

## Development Note

A cross-file library migration is a contract change. Coordinate versioning, rollback, and consumer validation with the design-system owner. Exported vectors must be checked for unnecessary paths, naming, dimensions, and SVG output before implementation; visually correct artwork can still be heavy or hard to style in code.
