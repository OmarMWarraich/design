# Create Consistent Responsive Spacing

## Learning Outcomes

- Define spacing as a small, repeatable system rather than unrelated values.
- Select Auto Layout or constraints based on the behavior being modeled.
- Speed up repeated layout edits without losing structural control.
- Build a lower navigation that responds across three viewport sizes.

## Build a Spacing Scale

A spacing reference makes common gaps and sizes easier to choose and review. The course demonstrates a compact scale built around values such as 4, 8, 12, 16, 20, and larger multiples, but these numbers are starting points rather than universal rules.

Choose a scale that matches the product, platform, and implementation system. Review current platform documentation and the framework's grid or spacing conventions when the project targets iOS, Android, web, or an existing design system. Consistency matters more than forcing one number into every relationship.

Use the scale for padding, gaps, margins, and commonly repeated component dimensions. Store agreed values as styles, variables, or named tokens when the Figma workflow and production code support them.

## Choose Auto Layout or Constraints

Auto Layout controls relationships among siblings. It is useful for navigation lists, card content, button groups, and any region where adding, removing, or resizing children should reflow the layout.

Constraints control how a child relates to the edges of its parent when the parent changes size. They are useful for keeping a logo at the left, an action at the right, or a lower bar attached to the bottom.

Constraints depend on the correct parent frame. Inspect the Layers panel before adjusting a setting: if the child is not inside the intended frame, the desired constraint may not exist or may respond to a different boundary. Often, a page combines both techniques: Auto Layout inside a panel and constraints or parent resizing around that panel.

## Work Faster Without Losing Structure

The course demonstrates shortcuts for creating and removing Auto Layout, inserting objects into an Auto Layout frame, changing padding, changing direction, and moving items. Learn the commands that fit the current Figma version, but verify the layer hierarchy after bulk edits and paste operations.

Use selection commands to update repeated fields, and keep main components separate from instances. A main component nested inside another component can create restrictions that an instance would avoid; decide whether an icon or control should be referenced or embedded before reorganizing the layer tree.

## Practice

Create one lower-navigation component in three frame widths. It should:

1. Attach to the bottom and side boundaries intentionally.
2. Reflow or redistribute its items as the frame width changes.
3. Preserve defined padding and minimum touch-target sizes.
4. Contain instances rather than accidental duplicate main components.
5. Demonstrate one active state and one inactive state.

Resize each frame and inspect the result in presentation mode.

## Development Note

Communicate spacing and layout as an agreed token scale, but confirm the final units and framework APIs with engineering. For lower navigation, include safe-area behavior, keyboard order, route state, readable labels, visible focus, and touch/pointer targets. A fixed design frame does not define what happens in landscape, with large text, or on devices with different safe-area insets.
