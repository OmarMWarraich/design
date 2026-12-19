# Animate Around Vector Limits

## Learning Outcomes

- Refine curves with bend and mirror-angle controls.
- Distinguish supported Smart Animate properties from arbitrary path morphing.
- Simulate a complex navigation shape with component states.
- Create deliberate overlap inside Auto Layout.

## Refine Paths with Bend and Mirror

The bend tool can reshape a path by dragging its geometry rather than reconstructing every point. Mirror-angle controls keep the handles on either side of an anchor symmetric; mirror angle and length also maintain the handle length relationship.

Use the simplest path that communicates the intended shape. Fewer points make the asset easier to edit, scale, and animate through supported properties.

## Understand the Morphing Limit

Figma's Smart Animate does not directly interpolate arbitrary anchor-point movement or boolean topology in the same way as a dedicated vector-animation tool. Variants may fade or otherwise transition instead of smoothly morphing the path geometry.

When the product needs a path to change shape, simulate the result with matching states that alter position, scale, opacity, masks, or a secondary background shape. For true path morphing, use a suitable production animation approach rather than presenting a Figma fade as a completed morph.

## Simulate a Dipped Mobile Navigation

A dipped or notched navigation can be represented by a moving background shape and separate repeated icon states. Keep the active marker and icon naming consistent across variants, then connect the corresponding states with Smart Animate.

Clip the oversized shape where needed, and keep the visible center or dip aligned with the selected destination. The visual effect should not reduce target size or hide the navigation underneath it.

## Stack Elements in Auto Layout

Items can overlap inside Auto Layout through controlled negative spacing and canvas stacking order. This is useful for compact avatar groups, reaction counts, or small layered controls.

Keep one clear stacking rule, such as first item on top or last item on top, and scale the children before tuning the negative spacing. Verify that focus, hit targets, and reading order still make sense; visual stacking does not change the underlying source order automatically.

## Practice

1. Refine one curved icon using bend and mirror controls.
2. Attempt a path morph, observe the limitation, and redraw it as a supported variant transition.
3. Build an alternate mobile navigation with a moving dip or indicator.
4. Stack three or more avatars with consistent negative spacing and canvas order.

## Development Note

Document the production representation for path-based motion. If the application uses CSS, SVG animation, Lottie, or another vector runtime, validate the exact effect there and provide a reduced-motion version. Auto Layout overlap should use a deliberate DOM or native layout order, keyboard order, and collision-safe target sizing rather than only negative visual spacing.
