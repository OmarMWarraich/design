# Compose Overlays and Interactive Components

## Learning Outcomes

- Organize component sources with sections and naming hierarchies.
- Build slot components with constrained instance swaps.
- Use imported website structures as reference without treating them as original design source.
- Prototype dropdown, hover, and expanding-search interactions with clear state transitions.

## Organize Component Sources

A main library can be grouped by section or naming hierarchy. Use groups and names that reflect the component's role, not the canvas where it happened to be created. Keep production assets in a known component source and remove obsolete slash names that conflict with section organization.

## Build Slot Components

A slot component contains a stable shell, such as a modal, plus an inner placeholder that consumers can replace. Expose the slot through an instance-swap property and prefer a small approved value set, such as sign-up, confirmation, or destructive-action content.

The slot should define minimum behavior, sizing, padding, and close controls. The inserted component remains responsible for its own content. Test the slot with both short and long replacements and confirm the shell resizes or clips intentionally.

## Use Website Imports as Reference

A website-to-Figma plugin can accelerate reconstruction by producing editable approximations, especially when the original design file is unavailable. Treat the result as reference material, not as production source or proof of the original implementation.

Inspect text, images, licensing, grouping, component structure, and responsive behavior. Rebuild repeated UI as real components instead of carrying over a fragile imported layer tree. Confirm that use of the site's design and assets is permitted.

## Prototype Dropdowns with Overlays

Overlay menus can attach to a trigger and return to the same position on different screens. Keep the trigger, menu container, and items as named components. Use a consistent state model for default, hover, expanded, and selected conditions.

For a nested menu, decide where the second overlay is anchored and how it closes. Test pointer entry and exit, close-on-outside-click, and navigation to a destination. A visually working overlay is not enough for production; the application needs keyboard navigation, focus entry and return, Escape dismissal, and correct expanded state.

## Add Hover Growth to Images

Clip both the resting and expanded image states consistently so a grow transition does not bleed into neighboring cards. Match the corresponding layers and dimensions across variants, then choose a transition that does not cause target areas to jump.

Keep metadata readable and expose component properties for repeated text or image changes. Hover feedback must have an equivalent focus or activation state for keyboard and touch users; it cannot be the sole route to essential content.

## Expand Search Deliberately

An expanding search control can move from a compact icon to a full input. Keep the transition short enough to feel responsive, preserve a stable height for layout neighbors, and test the field's long text and clear action.

In production, the expanded state should focus the input, announce its purpose, support Escape or close, preserve the query when appropriate, and provide a visible submit or keyboard Enter behavior.

## Practice

1. Organize one library section and create a modal shell with an approved content slot.
2. Rebuild one existing website region as real components, noting any imported layers that were discarded.
3. Build a nested dropdown with explicit open, close, and destination behavior.
4. Add a hovered image card with component text and image controls.
5. Build an expanding search component and test compact, open, and text-filled states.

## Development Note

Overlay, menu, and hover prototypes communicate visual behavior, but production controls require keyboard operation, correct semantics, focus management, route behavior, and predictable dismissal. Respect content and design licenses for imported websites and assets, and map slot values and component properties to supported production props rather than arbitrary nested edits.
