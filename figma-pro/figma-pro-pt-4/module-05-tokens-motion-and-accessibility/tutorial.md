# Systemize Tokens, Motion, and Accessibility

## Learning Outcomes

- Separate primitive values from semantic token aliases.
- Build token structures for color, spacing, and radius.
- Hand off path and Lottie animations with realistic fallbacks.
- Use accessibility checks as one part of a broader review.
- Reduce collaboration friction in shared design files.

## Build a Token Model

A design token is a named decision shared by design and development. A raw value such as a color or size is not automatically a complete token system; the important part is the stable name, role, and relationship to other values.

Use primitive tokens for base values, such as a blue palette scale or spacing increments. Use semantic aliases for purpose, such as `Color/Action/Primary` or `Space/Card/Padding`. An alias references a primitive so a broad scale change can update many consumers while a component-specific relationship can still be changed independently.

Name tokens according to the production architecture and keep the structure small enough for the team to understand. Tokenize only decisions that need shared governance.

## Create Color, Spacing, and Radius Tokens

Create a root collection for base values and a semantic collection that aliases those values. Separate padding from border radius even when both currently reference the same numeric primitive, because they may need to diverge later.

Use modes only for meaningful alternatives such as light and dark, compact and comfortable, or brand variants. Verify every token binding after mode changes.

Token systems are most valuable when multiple surfaces, components, platforms, or teams need consistency. They add process overhead to early exploration, so begin with simple styles and variables when the product is still changing rapidly.

## Hand Off Path and Lottie Motion

Path-based animation may require a dedicated plugin or timeline tool. A plugin export can produce JSON, Lottie data, or a GIF, but the prototype may not support every native format at the time of design.

Use a GIF or similar preview when the Figma prototype needs to demonstrate timing. Send the source animation and supported production format to engineering. Verify current Figma Lottie support rather than assuming the course's recorded limitation remains true.

Keep motion files within an agreed size and license, provide a static poster or nonmoving alternative, and avoid encoding essential interaction information only in the animation.

## Run Accessibility Checks

Accessibility plugins can check text contrast, target size, and limited structural issues. They do not validate keyboard behavior, focus order, accessible names, error announcements, screen-reader output, or real user understanding.

Use plugin results as early design feedback, especially for type scale and contrast, then run manual and production checks. Decorative text may be treated differently from functional text, but the distinction should be explicit and reviewable.

## Collaborate Predictably

Pin useful comments to the exact artifact, provide links to the relevant frame or flow, and keep comments updated as decisions resolve. Control cursor visibility during presentations and use spotlighting when the group needs to follow the same region.

Use clear file, page, section, component, and token ownership. A collaborator should know where the source lives, who can publish it, and which file is a consumer rather than the library origin.

## Practice

1. Create primitive and semantic color, spacing, and radius collections.
2. Add Light/Dark and Compact/Comfortable modes.
3. Review one path or Lottie animation and choose its Figma preview plus production format.
4. Run an accessibility plugin on representative screens and record manual checks it cannot perform.
5. Share a frame-level review link and resolve one issue with a traceable comment.

## Development Note

Agree on a token schema and export format with engineering before publishing broad changes. Store animation source, production asset, and fallback together. Accessibility must be validated in the running application, including keyboard, screen reader, zoom, reduced motion, touch targets, captions, and error handling.
