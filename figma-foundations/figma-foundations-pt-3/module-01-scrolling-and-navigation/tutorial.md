# Prototype Scrolling and Navigation

## Learning Outcomes

- Keep important navigation fixed while page content scrolls.
- Build a clipped horizontal collection that communicates overflow.
- Link controls to meaningful positions within a long screen.

## Fixed Navigation

In prototype mode, mark an element as fixed when it should remain in the viewport while other content scrolls. Apply the setting to the correct layer or parent frame and verify its position in a scrollable presentation, not only on the design canvas.

Review which horizontal and vertical constraints belong to the fixed element's children. A responsive fixed header can distort if only the outer frame changes and its internal items still use inconsistent constraints.

Also decide what fixed behavior is appropriate for the product. A footer action bar, header, or transient message can support orientation, but persistent elements consume viewport space and should not obscure focused controls or the end of long content.

## Horizontal Scrolling

Create a horizontally arranged set of items whose content is wider than the visible frame. Clip the viewport frame and configure the prototype's scroll behavior so the content moves horizontally while the surrounding layout remains stable.

Use Auto Layout to preserve predictable gaps as items change. Keep enough of the next item visible to suggest that more content is available; otherwise, add another clear overflow cue. Horizontal scrolling should not hide the only access to important information when a conventional vertical layout would work better.

## Scroll to an Anchor

Connect a navigation item or action to a destination layer in the same scrollable flow. Prototype navigation can scroll to a frame, component, text layer, shape, or other stable target; rename and organize those layers so the intended destination is clear.

Choose instant or animated movement according to the interaction, and allow for a fixed header by adjusting the target or its visual offset. Test from the top, middle, and end of the page.

## Practice

1. Add a fixed top navigation to a long page and test it at mobile and desktop widths.
2. Create one horizontally scrolling card row and provide a visible overflow hint.
3. Connect the navigation to at least two positions in the page and verify that the destination is not hidden.

## Development Note

Communicate the intended behavior rather than relying on the Figma animation alone. For implementation, specify sticky or fixed positioning, scroll offsets, touch and keyboard access, focus behavior, motion preferences, and fallback layouts when horizontal scrolling is not appropriate.
