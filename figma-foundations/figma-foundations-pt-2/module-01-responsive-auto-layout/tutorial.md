# Build Responsive Structures

## Learning Outcomes

- Build controls and groups that respond to content with Auto Layout.
- Use gaps, padding, and item resizing intentionally.
- Combine constraints with Auto Layout in nested frames.
- Allow text containers to grow when content changes.

## Start with the Parent-Child Relationship

Auto Layout makes a frame manage its child layers in a direction with consistent spacing. Decide how the parent should size itself and how each child should behave before adjusting visual details.

Use **Hug contents** when the frame should grow or shrink around its children, such as a button whose label changes. Use a fixed size when the component must maintain a specific dimension, and use fill behavior when the item should consume available parent space. Check the horizontal and vertical resizing independently rather than assuming one setting fits both axes.

## Control Spacing

Set the space between siblings as a gap and the space around them as padding. These values are easier to maintain than positioning every child manually and preserve a clear relationship when items are added, removed, or reordered.

Use a predictable order in the Layers panel. A confusing layer order makes future insertion and alignment harder, even if the current canvas looks correct.

## Combine Auto Layout and Constraints

Constraints describe how an object should remain attached to its parent frame when that frame changes size. For example, a logo might remain near the top-left edge while an action group remains near the top-right edge.

Auto Layout and constraints solve related but different problems:

- Auto Layout manages the relationship and spacing among children.
- Constraints manage the relationship between an object and its parent frame.

Group related elements into an appropriately sized frame before applying constraints. A constraint on a raw child may produce a result different from the constraint intended for the whole navigation group.

## Nest for Real Layouts

Use nested frames to separate local behavior from page-level behavior. A card can contain an Auto Layout stack of content while the card itself is constrained within a larger feature grid. This makes the same component easier to reuse across mobile and desktop layouts.

For text, allow the box to grow vertically when content wraps. Keep the width rule tied to the parent layout, and test longer labels, translated content, and error messages rather than only the short course example.

## Practice

1. Create two content-hugging buttons, including an outline treatment.
2. Create one button or action group that fills or stretches within a parent frame.
3. Build a mobile navigation, a feature card, and a vertical review stack with Auto Layout.
4. Change labels, add an item, and resize each parent frame to verify that spacing remains intentional.
5. Create at least two viewport examples and identify what should change between them.

## Development Note

Map Auto Layout decisions to the application's layout primitives, often flexbox or grid, and map spacing and padding to design tokens where they already exist. Constraints are design intent, not a guarantee of browser positioning. Document intermediate widths, wrapping, overflow, keyboard behavior, and content growth for implementation.
