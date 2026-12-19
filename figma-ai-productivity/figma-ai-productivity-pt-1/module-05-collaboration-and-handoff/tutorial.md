# Prepare AI-Assisted Work for Handoff

## Learning Outcomes

- Evaluate generated work for structure, hierarchy, content, and component fit.
- Replace one-off generated details with governed design-system elements.
- Make AI-generated regions and unresolved decisions visible to collaborators.
- Use Dev Mode without treating inspected values as production code.

## Decide What Survives

Review the generated design as a proposal:

- Is the hierarchy meaningful for the user task?
- Does the content use approved language and real data shapes?
- Are spacing, components, and tokens consistent?
- Does the responsive behavior remain useful?
- Are interaction and accessibility states present?

Keep a strong structural idea, regenerate a bounded weak area, or discard an output that requires more correction than rebuilding it.

## Normalize Before Sharing

Rename layers and replace one-off styles with existing components, variables, and assets. Remove experimental fragments and mark any intentionally AI-assisted region that still needs special review.

For every shared frame, include:

- source and current status;
- supported variants and states;
- responsive and content limits;
- keyboard, pointer, touch, and focus behavior;
- loading, error, empty, and success behavior;
- unresolved product or technical questions.

## Use Dev Mode as a Conversation

Dev Mode can expose measurements, styles, variables, assets, and code-oriented suggestions. Generated snippets are not guaranteed to match the production framework or accessibility requirements.

Inspect a component with an engineer, identify where production values differ, and update the file or implementation contract. Add annotations for behavior that inspection cannot show.

## Run a Pre-Handoff Gate

Check the file with non-default content, narrow and wide layouts, every key interaction state, and reduced motion. Confirm that comments are resolved and that all assets have names, formats, licenses, and export boundaries.

## Development Note

Production implementation must map the design to semantic elements, real component APIs, tokens, routes, form behavior, data contracts, and automated tests. Dev Mode values are evidence for discussion, not validation of the application.

## Practice

1. Classify one generated screen into keep, revise, and discard regions.
2. Replace each retained one-off element with a system component or approved exception.
3. Complete a handoff checklist with one engineer.
4. Identify three behaviors that Dev Mode cannot communicate and document them explicitly.
