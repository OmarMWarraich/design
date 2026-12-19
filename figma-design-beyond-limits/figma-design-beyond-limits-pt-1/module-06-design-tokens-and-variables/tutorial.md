# Build a Token Architecture

## Learning Outcomes

- Distinguish raw values, semantic tokens, and component-level decisions.
- Use Figma variables for available value types and modes without treating the file as the entire token system.
- Structure token names and export formats for implementation.
- Change themes or modes without weakening accessibility.

## Separate Meaning from Raw Values

Primitive tokens store raw values such as a blue scale or spacing increment. Semantic tokens describe use, such as text-primary, action-background, or space-input-gap. Components should usually reference semantic tokens so themes can change without rebuilding component structure.

Choose names that communicate intent and scope. Avoid names tied only to a current color or an implementation-specific class.

## Relate Figma Variables to Design Tokens

Figma variables provide collections, modes, aliases, property scoping, and values inside the design tool. A complete design-token system may additionally require source storage, composite values, descriptions, platform transforms, version control, and automated distribution.

Use native variables where they satisfy the workflow. A token plugin such as Token Studio may cover composite tokens, synchronization providers, Git-backed storage, or code-export needs, but it creates another dependency that must be reviewed and governed. Recheck capabilities because the line between native variables and plugin features changes.

## Design for Themes and Modes

Validate every mode combination against contrast, state differentiation, and data legibility. Light and dark are not merely inverted colors. Keep responsive modes separate from theme modes when one represents layout behavior and the other represents semantic appearance.

Keep typography, motion, density, and platform-specific values in the same architectural discussion even when not every value can use the same Figma variable type.

## Export Without Losing Meaning

Agree on token JSON or platform formats before naming is frozen. Include:

- token path and description;
- value and type;
- inheritance or alias relationship;
- mode-specific value;
- deprecation status and replacement;
- owner and release version.

Core and semantic token sets should use aliases so a broad primitive change propagates intentionally. Component-level tokens are useful when a component needs an explicit contract, but avoid over-tokenizing every one-off composition.

## Development Note

The application should consume a transformed artifact rather than manually duplicating values from Figma. Add tests for missing aliases, invalid types, inaccessible color pairs, and unrecognized themes.

## Practice

1. Convert five repeated raw values into primitive and semantic tokens.
2. Alias one button, form, and status color to semantic tokens.
3. Create light and dark modes and inspect the same component in each.
4. Document how the design token becomes a CSS, iOS, or Android value.
