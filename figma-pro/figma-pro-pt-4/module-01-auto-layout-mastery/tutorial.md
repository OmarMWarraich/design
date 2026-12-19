# Control Advanced Auto Layout Behavior

## Learning Outcomes

- Switch between Fixed, Hug, and Fill with an explicit axis-level intent.
- Place a true out-of-flow element inside an Auto Layout parent.
- Anchor absolute children so they respond to parent resizing.
- Let a visual treatment grow with text without duplicating content logic.

## Decide Fixed, Hug, or Fill Per Axis

A child can have different resizing behavior horizontally and vertically. Use Fixed when the dimension is intentional, Hug when content defines the size, and Fill when the child should consume available parent space.

Text is commonly auto-height when labels or body content can wrap. The parent may hug the text's natural height while filling a defined width. Test the resulting behavior by changing the copy rather than only dragging the frame.

## Use Absolute Positioning Sparingly

Absolute positioning removes an object from the normal Auto Layout flow. It is useful for a badge, avatar, decorative image, or action that should overlap a parent, but it is a poor substitute for ordinary page structure.

After setting a child to absolute, choose the appropriate edge or anchor relationship. A top-left child and a bottom-right child should continue to occupy their intended corners as the parent grows. Padding may need to increase so the absolute element does not cover the flow content.

Clipping is a separate decision. The parent may clip the child to its boundary or allow the artwork to extend beyond it. Confirm that any spillover remains purposeful at smaller and larger parent sizes.

## Match Decorative Boxes to Text

When a visual rail, accent, or background must grow with text, do not draw it at a fixed height and hope that the content stays the same. Nest an appropriate background or accent frame with the text container, constrain it to the text region, or use a fill-height relationship that responds to the parent's content.

Avoid duplicating text merely to create a matching visual layer. The production version should still have one logical content source.

## Control Packing and Padding

Packed arrangement groups children without consuming extra free space. Space-between distributes available space across a fixed dimension. The latter is useful when the parent has a deliberate fixed width or height; it may not apply when the parent hugs its contents.

When changing symmetric padding, use the current Figma shortcuts or direct panel values, then inspect every edge. A shortcut can update opposite sides or all sides at once, so verify that the operation matched the intended axis.

## Practice

1. Make a comment card where an avatar is absolute at its top edge.
2. Add a responsive badge that remains attached to the top-right corner.
3. Add a bottom-right masked image and confirm the crop follows the card boundary.
4. Create one accent region that stretches with a multi-line text block.
5. Test Fixed, Hug, Fill, Packed, and Space-between behavior separately.

## Development Note

Map ordinary layout to the framework's flow layout, flex, grid, or native stack. Reserve absolute positioning for genuine overlays and decorative exceptions. Document the anchor, z-order, content overflow, focus target, and responsive fallback so the implementation does not treat the Figma exception as the normal layout model.
