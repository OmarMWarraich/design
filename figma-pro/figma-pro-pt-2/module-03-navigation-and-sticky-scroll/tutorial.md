# Manage Prototype Navigation and Sticky Scrolling

## Learning Outcomes

- Connect or remove multiple prototype interactions efficiently.
- Update shared navigation from a main component.
- Match design-frame dimensions to prototype presentation settings.
- Build sticky search and stacked sticky-heading behavior.

## Manage Prototype Connections

Large prototypes accumulate many connections quickly. Select matching controls and apply a shared destination when the intended behavior is the same, but inspect every destination after a bulk paste. A copied connection may retain the source destination rather than infer the correct screen for each copied control.

For shared navigation, attach the interaction to the main component. Updating it once then propagates the relationship to its instances. Use this approach for navigation that should behave consistently across screens, while keeping page-specific actions on the relevant local layer.

Bulk removal is useful before rebuilding a confused flow. Preserve a named version or review the existing structure first if the file will be used as a handoff artifact.

## Match the Device Presentation

A prototype device is a presentation setting and the frame's dimensions are a design setting. They are related but independent. First choose a representative frame width and height, then configure the prototype presentation or custom size so the flow is shown without unexpected scaling or empty space.

Phone models and frame presets change over time. Test a few representative current dimensions rather than treating a specific historical device as the only supported target.

## Build Sticky Search and Headers

Set the frame up for overflow and scrolling, then mark the search or heading region as sticky in prototype settings. Confirm that the element reaches its intended resting position after scrolling and remains visible without covering unrelated content.

For stacked sticky headings, each wrapper and heading order matters. Later headings need the correct layer order so they can move over preceding content, while the body should continue to scroll beneath the sticky stack. Build with enough height and background coverage to hide content that should pass behind the stack.

## Practice

1. Connect a repeated navigation component from its main source to every primary screen.
2. Remove stale prototype connections and confirm there is one valid destination per trigger.
3. Preview the flow on a correct mobile frame and a custom presentation size.
4. Add a search bar that becomes sticky after it reaches the viewport edge.
5. Add at least two stacked section headings and verify their order while scrolling.
6. Connect a home-page card into the long scrollable detail page and record the flow.

## Development Note

Document actual route behavior, scroll restoration, safe-area spacing, and focus management for navigation. Sticky and stacked behavior must be keyboard-accessible, avoid obscuring focused content, and have reduced-motion and narrow-viewport fallbacks in the implementation.
