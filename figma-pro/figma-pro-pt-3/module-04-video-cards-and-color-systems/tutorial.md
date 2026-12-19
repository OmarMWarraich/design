# Build Video Cards and Governed Color Styles

## Learning Outcomes

- Build a video card with clear play, pause, mute, and seeking controls.
- Replace local colors with shared styles safely.
- Define light and dark color roles and document their usage.
- Publish, hide, and edit library styles with controlled permissions.

## Build the Video Card

Create the visual card as a responsive component and keep the media layer separate from metadata and controls. Use named icon components for play, pause, mute, and any seek action. Connect each control to the media behavior in Prototype mode and verify the state after repeated interaction.

A single toggle can alternate play and pause if the component variants have matching structure and the video state is preserved. Separate controls can be easier to understand in a prototype, but a reusable card should present only the controls a real product will support.

Review title, poster state, duration, progress, mute status, and the visual control target. Avoid assuming the icon alone communicates each action in every locale or for every user.

## Replace Colors Safely

A raw hex value and a shared style can look identical while behaving differently during a global change. Search for the intended color scope and distinguish direct values from style uses before replacing anything.

Use style-based replacement for shared design changes and local replacement only for exceptions. Record why an exception exists rather than leaving an unexplained one-off color. Layer opacity and fill opacity can produce different outcomes, especially when text or child elements must remain clear.

## Create Light and Dark Themes

Start with semantic roles rather than mirroring every color swatch in both themes. Define roles for backgrounds, surfaces, primary content, secondary content, borders, actions, overlays, and status feedback. Generate candidate palettes with a trusted color tool, then review every actual pairing for contrast and meaning.

Light and dark modes are not simply inverted RGB values. Images, shadows, icon treatments, and depth can require separate decisions.

## Organize and Describe Styles

Group styles with a slash-based hierarchy or folder arrangement that matches the design system's semantic structure. Avoid creating a folder for every temporary project artifact; a style should have a known role and audience.

Add descriptions that explain intended use, such as a background role or an overlay treatment. Descriptions become useful when another person can decide whether to use the style without asking the original author.

## Govern Shared Libraries

Editing a shared style requires permission on the source library. Follow the style definition to the origin file, coordinate changes with the owner, and publish only reviewed updates. A local change in a consuming file is not the same as a shared library update.

Hide unfinished or internal styles from publication using the current Figma mechanism, such as an internal naming prefix, and then publish the library. Existing instances or style uses may remain in consuming files, so hiding a source does not guarantee that every previous use disappears.

## Practice

1. Build a reusable video card with play/pause, mute, and at least one visible state indicator.
2. Replace a direct color usage with a shared style and review the affected instances.
3. Define a small light and dark role set and test content contrast in both.
4. Group and describe the shared color styles.
5. Hide one work-in-progress asset, publish a test library update, and inspect a consumer file.

## Development Note

Implement video controls with keyboard focus, accessible labels, captions, transcript access, and explicit play/pause state. Provide a poster and loading or error state. For color systems, map semantic Figma roles to production tokens and test contrast, forced-color behavior, dark-mode surfaces, and state colors rather than exporting isolated hex values as a flat list.
