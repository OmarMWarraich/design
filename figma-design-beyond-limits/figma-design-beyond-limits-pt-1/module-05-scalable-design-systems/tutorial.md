# Scale a Design System

## Learning Outcomes

- Define the supported platforms, teams, and product needs for a system.
- Decide when to adopt, extend, or build a component foundation.
- Document component contracts and lifecycle rules.
- Create an adoption path that keeps implementation and design synchronized.

## Define the Scope

Inventory the interfaces the system must support: web, mobile, internal tools, marketing surfaces, and accessibility or localization requirements. A system built without that scope will accumulate contradictory exceptions.

Separate:

- foundations such as color, type, spacing, and elevation;
- reusable primitives;
- product components;
- patterns that may remain team-specific.

## Decide What to Reuse

Pre-built libraries can accelerate work, but they require review against the same concerns as custom code: accessibility, theming, licensing, support, maintainability, and platform fit.

Choose pre-built foundations when they meet most requirements and have a credible update path. Customize when the business need is unique and the team can own the resulting contract.

## Document for Adoption

For each component, explain:

- purpose and correct use;
- properties, variants, and states;
- content and responsive guidance;
- accessibility requirements;
- token dependencies;
- do and do-not examples;
- migration or deprecation guidance.

Adjust examples to team size. A small team may need a concise decision log, while multiple product groups need ownership, contribution, release, and support processes.

Give documentation a clear audience. Designers, engineers, content specialists, and product reviewers may need different entry points, but the component contract should remain consistent. Use helper-component naming conventions when they improve search and distinguish reusable system pieces from a product-specific assembly.

## Govern Change

Define how requests enter the system, who approves breaking changes, how branches are tested, how releases are communicated, and how consumers migrate. Track actual usage, not just published components, and use available library analytics or feedback channels to decide which work has value.

Deprecate components deliberately. Mark the replacement, support period, migration owner, and removal condition. Modular updates and isolated branches reduce the risk of a small repair replacing unrelated approved behavior.

## Development Note

A Figma library and a production component library are separate artifacts. Keep identifiers and semantics comparable, but document any intentional difference. System health requires automated tests and versioned production releases in addition to neat design files.

## Practice

1. Inventory three recurring interface patterns across current products.
2. Mark which should be a foundation, component, or product-specific pattern.
3. Write an ownership and contribution rule for one component.
4. Plan a non-breaking update and a breaking update for the same component.
