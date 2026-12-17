# Prototype Overlays and Flows

## Learning Outcomes

- Reuse layout, styles, and components in a complete screen.
- Model modal and tooltip overlays with explicit dismissal behavior.
- Organize a large prototype into named flows.
- Prototype a mobile navigation overlay with realistic entry and exit behavior.

## Assemble a Cohesive Screen

A final screen should reuse the same layout rules, styles, and components established earlier rather than introducing one-off measurements. Use Auto Layout where content should expand, keep main components consistent, and inspect the result at intended viewport sizes.

Use the desktop version as another layout of the same task, not as an unrelated visual design. Compare navigation, content priority, and behavior with the mobile flow.

## Model Modal Overlays

Place modal content in a separate frame and connect a trigger to it using an overlay interaction. Configure the position, animation, background treatment, and dismissal behavior. A timed overlay is suitable for a prototype demonstration, but a real product should not use arbitrary interruptions without a clear user need.

For implementation, a modal usually needs focus management, a meaningful accessible name, keyboard dismissal, a focus return target, and protection against interacting with the obscured page. The Figma overlay communicates appearance and prototype behavior, not those complete accessibility mechanics.

## Model Tooltips

Connect the information trigger to a tooltip frame, then show the tooltip manually or on the intended prototype interaction. Define how it closes and ensure it is positioned so it does not obscure critical content.

Tooltips should provide brief supplemental information. Essential input requirements should remain visible near the field. An implementation should also work with keyboard focus and not depend exclusively on hover or a pointer click.

## Name Separate Flows

A flow is a named starting point in a prototype. Use separate flows when reviewers need to enter disconnected journeys, such as a logged-in purchase flow and an unauthenticated login flow. Rename defaults such as `Flow 1` to reflect the task.

Test every flow from its own starting frame and remove accidental or obsolete start points that make the prototype confusing.

## Prototype Mobile Navigation

Place the menu in its own frame, open it as an overlay, and define a close control and dismissal behavior. Test the direction, easing, and backdrop with the menu closed and open. Connect menu items to the intended screens without leaving broken connections.

For production, preserve keyboard order, communicate expanded state, prevent hidden links from receiving focus, and ensure the menu is usable without relying on the slide animation.

## Practice

Create a newsletter or confirmation modal, a form tooltip, and a mobile navigation overlay. Add a named flow for each main user journey, then test every trigger, close action, and destination in presentation mode.

## Development Note

Document each interaction's trigger, destination, dismissal rule, focus behavior, motion, and state changes. Prototype connections are useful review artifacts, but modal, tooltip, and navigation behavior must be implemented and tested in the actual application.
