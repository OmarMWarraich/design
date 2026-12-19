# Build Reusable UI Motion

## Learning Outcomes

- Reuse interactions without leaving stale or incorrect destinations.
- Animate independent visual regions with component variants.
- Create a text-mask reveal with its own timing.
- Choose or customize a spring curve deliberately.
- Diagnose why a click or tap trigger is unavailable.

## Copy Interactions Carefully

Copied prototype interactions carry their transition settings and original destinations. After pasting an interaction onto multiple frames or controls, inspect every destination. The shared animation can be correct while several links still point to the original screen.

Prefer the main component as the shared interaction source when every instance should navigate the same way. Use frame-local interactions for destinations that genuinely differ.

## Animate Independent Regions with Variants

A component set can hold several visual states and the interactions between them. Placing a gradient or background animation inside a component keeps the outer prototype cleaner and gives the animation an independent timing loop.

Use variants for states that are intentional and named. Match layer names and structure where Smart Animate should interpolate shapes, fills, or position. If a transition suddenly fades instead of moving, inspect matching names and verify that the correct trigger and transition are attached to the intended layer.

A masked text reveal uses the same state concept but adds a visible clipping boundary. Keep the content and mask in a stable hierarchy so the reveal remains understandable when dimensions change.

## Choose the Spring Behavior

Spring presets provide a quick way to choose a feel, but the product context should determine the result. Gentle, quick, bouncy, and slow settings imply different priorities and are not interchangeable.

Custom spring motion is commonly controlled by stiffness, damping, and mass:

- Stiffness affects how strongly the motion responds toward its target.
- Damping controls how quickly oscillation is reduced.
- Mass changes the perceived weight and response.

Tune one value at a time and review the final resting state. A playful animation is not useful if it slows a repeated task or makes controls appear unstable.

## Troubleshoot Missing Triggers

A click or tap option can be unavailable because the selected layer or frame already has another interaction and Figma will not attach two conflicting navigations. Remove or revise the existing interaction before adding the intended one.

Figma may label the equivalent trigger as click for desktop-oriented presentation or tap for mobile. Confirm the prototype device setting rather than assuming the label is a different capability.

## Practice

1. Copy one repeated interaction and verify every destination.
2. Build an animated background inside its own component set.
3. Create a masked text reveal with independent timing.
4. Compare spring presets, then tune one custom spring setting.
5. Review the animation at normal speed and record any unnecessary delay.

## Development Note

Document each motion's trigger, state change, duration or spring settings, and final state. Provide a reduced-motion alternative and avoid making essential status depend on movement. A Figma spring curve or mask transition is a design reference; production implementation still requires framework-specific testing for performance, interruption, and accessibility.
