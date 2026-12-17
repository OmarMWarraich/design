# Build Interactive Component States

## Learning Outcomes

- Connect component variants with prototype interactions.
- Animate simple on/off and icon state changes.
- Keep micro-interactions aligned with product state and accessibility.

## Connect Variants

Create the component variants first, then connect them within the component set in prototype mode. A hover, tap, or click can move from one state to another while keeping the interaction attached to instances of the reusable component.

Check property names and layer structure across states. Smart Animate is more predictable when the corresponding objects have stable names, dimensions, and hierarchy.

## Toggle Switches

A toggle can animate its thumb position, surface, and color, but the visual movement should reinforce one clear binary state. Use labels that describe the setting, and do not communicate the state with color alone. Include a clear resting state and test repeated switching.

A disabled state or an unavailable feature may need a separate visual treatment and should not look merely like the off state unless that is the product's intention.

## Transform Menu Icons

A burger-to-close transformation can reuse the same lines, rotate them, hide the middle line, and adjust the containing shape. This is a familiar micro-interaction, but consistency matters: the open and closed icons should occupy the same stable target area and return reliably to the original state.

Keep the motion brief so repeated menu use does not feel delayed.

## Practice

Build one hover/tap component, one toggle, and one menu-icon transformation. Add a custom micro-interaction to an element in your project and review it in presentation mode. Confirm that the component can be repeated without modifying the main component for every instance.

## Development Note

A visual micro-interaction should be paired with real state in the application. Communicate toggle state, menu-expanded state, accessible names, keyboard operation, visible focus, and user-motion preferences. Animation must not be the only means by which the result is announced or understood.
