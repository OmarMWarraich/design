# Model Variants and Forms

## Learning Outcomes

- Combine related components into a single variant set.
- Separate independent component properties from their values.
- Model form-field states that developers can implement consistently.

## Build a Variant Set

A variant set groups related component states or options under one asset. First make the individual components or state frames consistent in structure; then combine them and define clear property names and values.

Treat a property as a question the component must answer, such as `Size`, `Tone`, `State`, or `Checked`. Treat the property values as the possible answers, such as `Small` or `Large`, `Primary` or `Secondary`, and `Default` or `Error`.

Use boolean properties only where the condition is genuinely on or off. Descriptive names are better than positional names such as `Option1` and `Option2` because they remain understandable when used in another screen.

## Add Independent Dimensions

A multi-dimensional variant set can combine independent properties, such as size and color. Review every resulting combination. If two properties cannot coexist, the visual model may be presenting unsupported combinations that the code cannot safely honor.

Keep structure and content aligned across variants. Large differences in layer names or object hierarchy make swapping states less predictable and can produce confusing overrides.

## Model Form Fields

A reusable form field should account for the states the real application needs. Common states include default, hover, focus, disabled, filled, success, and error, though not every field needs every state.

For each field, distinguish:

- Persistent label
- Placeholder or example
- Current value
- Help text
- Validation message
- Required or optional status
- Relevant input mode and constraints

Do not rely on red color alone for errors. Combine the visual treatment with a clear message and identify the problem close to the relevant field.

## Practice

1. Build rating-star, checkbox, and button variant sets.
2. Give the button at least two independent properties, such as size and tone.
3. Build one reusable form field and model realistic default, focus, and error states.
4. Apply the field to a checkout form and test long labels and error messages.

## Development Note

Map Figma properties to meaningful component props and application states. A visual variant can represent a disabled or error treatment, but validation rules, focus behavior, keyboard use, autocomplete, and form submission remain implementation responsibilities.
