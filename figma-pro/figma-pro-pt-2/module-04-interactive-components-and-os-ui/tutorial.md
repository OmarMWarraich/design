# Build Interactive Components and System UI

## Learning Outcomes

- Connect hover and tap states inside a component set.
- Animate a selection indicator across navigation choices.
- Use sections to organize and enter distinct prototype regions.
- Model status bars and temporary feedback with current platform guidance.

## Create Interactive States

A reusable component can contain interactions between its variants. A desktop button may change to a hover variant, while a checkbox or segmented control changes on click or tap. Preview the correct device type because hover has limited meaning in a touch-first interface.

Use descriptive variant names and visible non-color differences. A checkmark's selected state should remain understandable when color is unavailable, and a hover treatment should not be the only indication that a control is actionable.

## Move a Navigation Indicator

For a sliding indicator, every state should use the same matching layer name and stable hierarchy so Smart Animate can move the line or selected background instead of crossfading unrelated objects. Connect the destination pages and verify the active state on every page.

Changing a one-line indicator into a filled sliding button may require all states to move as a group and may also require text colors to change together. Test navigation forward, backward, and directly from a non-linear starting point.

## Use Sections

Sections organize groups of frames, such as mobile, desktop, account, or checkout flows. A link can target a selected section, and prototype flows can help a reviewer enter a later stage without navigating from the beginning.

Section organization is not the same as application routing. Use the prototype's back or previous-state behavior intentionally and check that a reviewer can still understand the path through the product.

## Model Platform UI Carefully

Status bars, notches, and other device chrome can improve portfolio presentation, but they can also become inaccurate as devices change. Reusable community assets can save time; verify their license, current dimensions, and source before including them.

For actual usability testing, prioritize the app's content and safe areas over decorative device chrome. A snack bar or toast should have a clear message, an appropriate lifetime, and an action that remains reachable. Do not rely on temporary feedback for information the user must retain.

## Practice

1. Build one hover button and one on/off checkmark component.
2. Create a three-state sliding navigation with a line or selected background.
3. Organize mobile, desktop, and checkout areas into named sections.
4. Add one system-inspired status or feedback element using current platform guidance.
5. Trigger the feedback in a prototype and provide a clear dismissal or completion path.

## Development Note

Implement state transitions as real component state rather than copied screens. Navigation requires visible focus, accessible current-state information, keyboard and touch operation, and reduced-motion behavior. Toasts and snack bars may need an accessible live region, pause or dismissal controls, and enough duration for the message to be understood.
