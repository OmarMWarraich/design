# Prepare a Precise Handoff

## Learning Outcomes

- Specify asset formats, sizes, naming, and export boundaries.
- Separate visual behavior from implementation requirements.
- Prepare variables for the target platform without losing shared meaning.
- Build content and interaction QA into the handoff workflow.

## Make Assets Exportable

Flattening, clipping, effects, masks, and nested vector layers can produce unexpected assets. Mark the export boundary, format, scale, color profile, background behavior, and name for every required asset.

Use SVG only when the target rendering and optimization constraints are understood. Remove unnecessary metadata, ensure accessible treatment in the consuming interface, and preserve brand or icon behavior after optimization.

## Specify the Platform Mapping

Group shared tokens by meaning, then define platform-specific transforms. Numeric precision, units, naming, and theming syntax can differ across web, iOS, and Android.

Do not assume that a Figma variable name is a valid production identifier. Agree on the export pipeline and test it before the component is considered ready.

## Use Realistic Content

Test minimum and maximum lengths, multilingual text, long names, missing images, large numbers, and empty values. Perfect sample content hides overflow and responsive failures.

Specify what should truncate, wrap, scroll, collapse, or request an alternate layout. These are implementation decisions, not cosmetic details.

## Document Interaction Triggers

For each transition, state the trigger, source and destination states, conditions, delay, duration, interruptibility, and reduced-motion alternative.

Prototype links help reviewers experience a flow, but production transitions still need route, state, and accessibility logic.

## Add a Handoff Gate

Review tokens, assets, component properties, accessibility annotations, route states, unresolved comments, and version history before marking the work ready. Keep open dependencies visible.

## Development Note

Quality assurance should compare implementation to the component contract at multiple viewports and with real assistive technology. Visual snapshot checks are useful but insufficient.

## Practice

1. Prepare one raster and one SVG asset with explicit export settings.
2. Map five tokens to the target platform.
3. Replace placeholder copy with long and missing-data cases.
4. Write trigger conditions for one animated state change and its reduced-motion alternative.
