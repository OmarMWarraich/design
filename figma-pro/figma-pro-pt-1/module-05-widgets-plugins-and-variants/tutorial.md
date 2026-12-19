# Use Plugins and Widgets Responsibly

## Learning Outcomes

- Import and simplify an external vector asset without treating it as a finished brand mark.
- Distinguish the roles of Figma plugins and widgets.
- Generate color levels while retaining deliberate names and contrast decisions.
- Remove tool-generated artifacts that are not part of the final design.

## Create a Placeholder Logo

Asset plugins such as Iconscout can provide a quick visual starting point for a portfolio or course project. Inspect an imported icon's groups, masks, clipping, and path structure before using it. A simple-looking icon may contain unnecessary nested geometry or effects that complicate resizing and export.

Simplify the asset only as needed, preserve its license information, and check whether modifications are permitted. A free icon available to many users is not a distinctive registered trademark or a substitute for a commissioned brand identity. Treat it as a placeholder unless a real project establishes the necessary rights and uniqueness.

## Distinguish Plugins from Widgets

Plugins are typically invoked as temporary tools that perform an operation, such as inserting assets or generating styles. Widgets are embedded elements that can remain in the file and can sometimes run alongside one another for collaboration or lightweight interaction.

The details can change as Figma evolves. Before installing either, review the publisher, permissions, update history, requested network access, and organizational policy. Remove an unneeded widget and verify the file after plugin-generated changes rather than leaving a temporary tool as part of the deliverable.

## Generate Color Variants

A color-level widget can create lighter and darker variants from primary, secondary, neutral, and other base colors. Define which levels are actually useful, keep the generation order predictable, and rename styles before generation can overwrite a different shared value.

Generated colors are candidates, not automatically accessible or semantically correct. Assign each useful value a stable role and test it in text, controls, surfaces, borders, disabled states, and overlays. Delete unused levels and redundant widget output so the style list remains understandable.

## Practice

1. Import one licensed icon, simplify its geometry, and record the asset source and terms.
2. Place the icon in a component and verify it at multiple sizes.
3. Install or use one approved widget and one approved plugin, then remove unneeded generated artifacts.
4. Generate a controlled set of color levels for no more than four base roles.
5. Name and test the resulting styles before applying them to the project.

## Development Note

Do not treat third-party generated assets or styles as production-approved. Coordinate plugin or widget use with security and design-governance expectations, keep licenses with assets, verify exported SVG output, and map stable color roles to the application's token system rather than exposing every generated shade as an unrelated constant.
