# Prepare a Precise Handoff

## Learning Outcomes

- Specify asset formats, sizes, naming, and export boundaries.
- Separate visual behavior from implementation requirements.
- Prepare variables for the target platform without losing shared meaning.
- Build content and interaction QA into the handoff workflow.

## Make Assets Exportable

Flattening, clipping, effects, masks, and nested vector layers can produce unexpected assets. Mark the export boundary, format, device scale, color profile, background behavior, and name for every required asset. Organize icons and modular exports with clear wrappers so a small asset request does not depend on unrelated layers.

Use SVG only when the target rendering and optimization constraints are understood. Remove unnecessary metadata, ensure accessible treatment in the consuming interface, and preserve brand or icon behavior after optimization.

## Specify the Platform Mapping

Group shared tokens by meaning, then define platform-specific transforms. Numeric precision, units, naming, and theming syntax can differ across web, iOS, and Android.

Do not assume that a Figma variable name or Figma value is a valid production identifier. Agree on the platform-specific code syntax, export pipeline, review checkpoint, and staging-access path, then test them before the component is considered ready.

## Use Realistic Content

Test minimum and maximum lengths, multilingual text, long names, missing images, large numbers, and empty values. Perfect sample content hides overflow and responsive failures. Localized or realistic content should reveal those edge cases without introducing private information.

Specify what should truncate, wrap, scroll, collapse, or request an alternate layout. These are implementation decisions, not cosmetic details.

## Document Interaction Triggers

For each transition, state the trigger, source and destination states, conditions, delay, duration, interruptibility, fallback, performance constraint, and reduced-motion alternative. Reusable motion should be documented as a pattern rather than repeatedly defined as a one-off effect.

Prototype links help reviewers experience a flow, but production transitions still need route, state, and accessibility logic.

## Add a Handoff Gate

Review tokens, assets, component properties, accessibility annotations, route states, unresolved comments, and version history before marking the work ready. Keep open dependencies and approved implementation deviations visible. Test representative output on real devices rather than relying only on the prototype or design canvas.

## Development Note

Quality assurance should compare implementation to the component contract at multiple viewports and with real assistive technology. Visual snapshot checks are useful but insufficient.

## Practice

1. Prepare one raster and one SVG asset with explicit export settings.
2. Map five tokens to the target platform.
3. Replace placeholder copy with long and missing-data cases.
4. Write trigger conditions for one animated state change and its reduced-motion alternative.
