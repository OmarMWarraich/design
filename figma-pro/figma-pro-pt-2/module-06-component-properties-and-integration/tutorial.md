# Design Component Property Systems

## Learning Outcomes

- Use text and boolean properties for independent content controls.
- Combine properties with variants without producing an unmaintainable matrix.
- Apply properties to an existing component system safely.
- Control consumer exposure for nested instances.
- Handle long text and font defaults consistently.

## Choose the Right Property Type

Component properties reduce the need to create a separate variant for every small change:

- **Text properties** expose a controlled text value.
- **Boolean properties** expose an on/off choice such as a label, helper text, or icon.
- **Instance-swap properties** allow a controlled child component to be replaced from an approved group.
- **Variants** remain useful for meaningful structural, color, size, and interactive state combinations.

Name the property for its purpose, not for its appearance. Prefer `Show helper text` to `Line two` and `Leading icon` to `Blue thing`. Order the properties in the same sequence a consumer will need to complete the component.

## Build a Property-Driven Input Field

A form field can expose the label text, placeholder or value, helper text, optional/required indication, and icon visibility through properties. Use variants for states such as default, focus, error, disabled, or size when the visual structure materially changes.

Do not expose both an incomplete and a contradictory set of options. A component should not allow every property combination merely because Figma can represent it; it should offer the states the product actually supports.

## Migrate an Existing System Carefully

When adding properties to an older component set, first inventory the repeated layer differences. Preserve unrelated overrides and variant behavior. Apply shared properties in a controlled batch, then inspect every representative combination in the Property panel.

Use simplify instances to reduce the number of internal controls shown to everyday consumers. This can communicate the approved editing surface without requiring every designer to understand the component's internal layers.

Expose nested instances only where consumers need direct control of a child. If the child is an icon, for example, exposing it may be useful; exposing every nested container can create accidental overrides and weaken the component contract.

## Build the Main Button

Create one primary button system with meaningful size and tone variants. Use a boolean property for optional icon visibility, a text property for the label, and an instance-swap property for an approved leading or trailing icon. Add default, hover, pressed, and disabled states only where those behaviors exist in production.

Inspect the full matrix and remove combinations the product does not support. Turn on simplified instances when consumers need the clean editing panel rather than the source hierarchy.

## Manage Typography and Overflow

Use consistent shortcuts, text styles, and local font availability. Auto-height text can expand as content changes; fixed-height or constrained text may truncate with an ellipsis when a maximum number of lines is required.

Do not use truncation where the full content is needed to make a decision. When truncation is necessary, provide a way to access the complete text in the production interface. Test long words, translated content, and browser zoom rather than only the displayed sample.

Figma editor defaults are not a replacement for a shared type style. Choose a persistent text style for headings, labels, and body content, and do not assume a temporary default will remain across sessions or collaborators.

## Practice

1. Add text and boolean properties to a button and an input field.
2. Combine those properties with only the variants required for real size, tone, and state changes.
3. Expose one nested icon instance and simplify the rest of the component inspector.
4. Build a short, long, and truncated text case for the same component.
5. Apply the final system to the Part 2 project and test every meaningful property combination.

## Development Note

Map Figma properties to application component props, but preserve the codebase's existing state model and naming. A property exposed in Figma does not guarantee that the production component supports the same combination. Document validation, keyboard behavior, accessible names, error messages, autocomplete, loading state, and text overflow in the actual implementation.
