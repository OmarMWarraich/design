# Establish an Advanced Layout Workflow

## Learning Outcomes

- Refresh the role of Auto Layout in responsive interface construction.
- Choose intentional sizing, padding, gap, and distribution behavior.
- Decide when a stable pattern should become a reusable component.
- Define the landing-page project that will evolve through the four-course path.

## Confirm the Project Scope

The advanced course assumes familiarity with basic Figma tools. The Course 1 project is a responsive landing page that uses consistent spacing, layout grids, constraints, nested Auto Layout, components, and variants. The larger four-course path extends that work toward a responsive, interactive, token-based design suitable for a portfolio or developer handoff.

Start from a small brief and representative content. The exact project can be generated for practice, but the structure should still be specific enough to test real layout behavior: a navigation, hero content, feature or event cards, and at least one action-driven section.

## Use Auto Layout as a Behavior Model

Auto Layout defines how a parent frame arranges and sizes its children. Decide the behavior on each axis:

- **Hug contents:** the parent should follow the size of its children, as with a content-sized button.
- **Fixed:** the object must keep an assigned dimension, such as a defined control or media region.
- **Fill:** a child should consume the available space within the parent.

Review the relationship among nested frames before changing an individual object. A surprising result often comes from an outer frame that has the wrong sizing mode, not from the child itself. Keep the Layers panel understandable and resize the full parent-child structure when testing a new width.

## Separate Gap from Padding

Gap controls the distance between sibling items; padding controls the distance from the Auto Layout boundary to the children. Use the parent's gap for predictable reflow and distribution instead of drawing separate spacer shapes where repeated spacing is the only purpose.

Auto spacing can distribute items as a parent grows, but it is not a substitute for defining the desired minimum distance. Keep a documented default, test with one additional item, and verify that the controls remain readable when content changes.

## Componentize Stable Patterns

Do not convert every temporary frame into a component during early exploration. Componentize a pattern when it repeats, when its behavior is stable enough to define, or when the team needs a shared source of truth.

Buttons, navigation items, icons, and repeated cards are common candidates. Keep the main component outside production screens, then use instances in the layout. Limit override flexibility to changes a consumer should make, such as text or an allowed icon, instead of requiring every instance to be rebuilt independently.

## Practice

1. Create a landing-page frame for a representative mobile width and a wider desktop width.
2. Add a responsive navigation group and two reusable card structures with nested Auto Layout.
3. Change labels, add an item, and resize each parent to test hug, fixed, and fill behavior.
4. Convert only the stable repeated patterns to components and name their main sources clearly.

## Development Note

Map Figma sizing behavior to the production framework's actual layout model, commonly flexbox, CSS Grid, or a native stack. Preserve touch targets, focus indicators, wrapping, and text growth. A Figma component or Auto Layout frame does not automatically become accessible or responsive code, and it does not define runtime state or content loading.
