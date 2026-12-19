# Build Constrained Cards and Grids

## Learning Outcomes

- Anchor a card element consistently as its parent changes size.
- Distinguish the roles of layout grids, constraints, and Auto Layout.
- Create and maintain reusable column and row grid styles.
- Apply page-level and nested grids without confusing design guides with runtime behavior.

## Build a Resilient Event Card

Start with the card's outer frame and place its content within a clear parent-child structure. A date badge that should remain in a corner belongs inside the card frame and uses constraints that anchor it to that corner. Give the badge a documented offset from the edges rather than positioning it by eye on each instance.

Use Auto Layout for card content that should stack and grow, such as text blocks, metadata, and actions. Create a main component only after the card structure is stable, then keep that main component off the production frame and use instances throughout the layout.

Test the card with different widths and content lengths. The card can remain visually consistent even while its text wraps or its image crop changes.

## Distinguish the Three Systems

- **Auto Layout** manages the order, spacing, and resizing of content inside a parent frame.
- **Constraints** control how an object behaves relative to the edges of its parent when that parent changes size.
- **Layout grids** are visual guides for consistent alignment, columns, rows, margins, and gutters.

These systems complement one another. A grid can guide the placement of card instances, constraints can keep a local badge or fixed navigation anchored, and Auto Layout can arrange the contents inside each card. A layout grid does not itself move or resize objects; the actual layer behavior must be configured separately.

## Maintain Reusable Grids

Create a column grid for page alignment and an 8-point or other agreed row grid for repeated local spacing. Copy a grid to other frames when the same behavior is needed, then convert stable definitions into a named grid style.

When requirements change, edit the shared grid style rather than detaching every use and rebuilding it. Review all consumers after an update because the shared change can affect several screen types. Toggle grids off while judging final appearance and back on while aligning or measuring.

## Use Grids in Child Frames

A main page is not the only valid place for a grid. A nested content frame can have columns that exclude a fixed sidebar, and a card can have its own local grid. A fixed navigation region and a flexible content region should use different constraints and, when needed, different grid definitions.

## Establish Project Branding

Use the project brief to create a small, coherent identity: a suitable name, a simple mark or licensed icon, a primary typeface, and a restrained palette. Define primary, secondary, neutral, accent, and optional interface colors according to purpose. A palette is not complete until its text, control, border, and background combinations have been checked for contrast and state clarity.

## Practice

1. Build a reusable event-card component with a corner-anchored date badge.
2. Place instances on at least two viewport frames with a reusable grid style.
3. Update the grid style once and confirm that all intended consumers respond.
4. Add one child frame with its own grid, such as a flexible content region beside fixed navigation.
5. Create a small brand treatment and apply it to the landing page and cards.

## Development Note

Map a Figma grid to the production layout system intentionally. CSS Grid, flexbox, or native layout containers may represent the same intent differently, and a 12-column overlay is not automatically a 12-column implementation. Document fixed regions, fluid tracks, breakpoints, maximum widths, gaps, overflow, and content order for the actual framework.
