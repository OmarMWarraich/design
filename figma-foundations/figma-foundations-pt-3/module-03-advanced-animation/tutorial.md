# Design Advanced Animations

## Learning Outcomes

- Distinguish narrative or decorative animation from feedback-oriented micro-interaction.
- Build multi-frame transitions with deliberate timing and easing.
- Diagnose mismatched layers and order problems in Smart Animate.

## Start with the Purpose

Animation can explain a change, maintain context, direct attention, or provide feedback. A micro-interaction is usually a small response to a user action or system state, while a larger animation may introduce a screen or guide the eye through a sequence. Similar tools create both, but the product purpose differs.

Avoid making every transition animated. Motion should make a state or relationship easier to understand, and essential information should remain available without relying on the animation.

## Build Matched States

Create a sequence of frames representing the beginning, intermediate, and final states. Corresponding objects should use consistent layer names and structure so Smart Animate can match them. If an object appears to jump or fade unexpectedly, inspect names, grouping, and layer hierarchy before changing timing.

Keep fixed or background elements stable unless they are intentionally part of the transition. For a larger page transition, use intermediate frames to stage entry, reveal, and resting states. Layer order determines which content appears above or below another object during the movement.

## Control Timing and Easing

Duration controls how long a transition takes; easing controls how velocity changes over that duration. A custom easing curve can create a more deliberate start, stop, or overshoot, but unusual curves should not delay feedback or make controls feel unresponsive.

Use the shortest duration that remains legible in context. Test the result repeatedly from the actual starting flow, including a reset from the presentation view.

## Practice

1. Build an action with at least three states, such as a purchase confirmation or product-specific animation.
2. Experiment with one custom easing curve and describe the intended feeling.
3. Build a short page transition with staged background and foreground entry.
4. Review the animation at normal speed and verify that the final state is stable.

## Development Note

Record trigger, start state, duration, easing, final state, and reduced-motion behavior. Figma is suitable for communicating the concept, but production animation requires performance testing and implementation in the application's chosen framework. Do not assume a visual prototype automatically maps to CSS, native, or Lottie behavior.
