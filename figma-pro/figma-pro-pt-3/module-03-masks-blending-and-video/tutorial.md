# Build Custom Masks and Media Effects

## Learning Outcomes

- Draw a controllable vector mask with the Pen tool.
- Evaluate layer blend modes for images, fills, and live text.
- Add video with explicit play, pause, loop, and audio behavior.
- Distinguish desktop hover playback from touch and keyboard behavior.

## Draw a Vector Mask

Use the Pen tool when the subject needs a custom contour that a rectangle, circle, alpha image, or text mask cannot provide. Add only the anchor points needed to describe the silhouette and adjust handles around curves. Delete stray anchor points carefully so the path remains closed and the mask is usable.

Pen-tool detail should match the output size. A path made for a tiny card may not justify the time needed for high-precision cutout work; a bitmap mask prepared in an image editor can be more practical. Turn snapping and related settings back to their intended state after a detailed drawing session.

Keep the source image and vector mask editable until the composition is approved. A vector cutout can remain sharp when scaled, but it is still artwork rather than live semantic content.

## Use Blend Modes Deliberately

Blend modes change how a layer interacts with the pixels beneath it. They can tint an image, preserve texture beneath color, integrate a logo into a surface, or create a duotone-like treatment.

Compare the result against varied backgrounds rather than one favorable image. Common settings can produce weak contrast, unexpectedly hide detail, or look different when the stack order changes. If the product will be built for the web, inspect whether the target platform can reproduce the chosen mode with a supported CSS blend mode.

Use the simplest mode that produces the intended effect. A complex stack of layers may be expensive to recreate and maintain.

## Add Video

Import a supported video as a media fill or object, then configure playback in Prototype settings. Keep the source file within a reasonable size and verify its license and required attribution.

Decide each playback property:

- Autoplay or user initiated
- Loop or one-time play
- Muted or audible
- On-tap play/pause or separate controls
- Poster frame and loading behavior

Do not treat an embedded Figma video as a production media pipeline. The application still needs encoding, hosting, responsive sizing, network loading, and fallback behavior.

## Use Autoplay and Hover Carefully

A background video should usually be muted, loopable, and decorative. Avoid motion that competes with reading or contains information available nowhere else. A hover-triggered preview is a desktop-only enhancement because touch users cannot hover.

Provide a keyboard-accessible and touch-accessible alternative, and respect reduced-motion preferences. Users should be able to pause decorative media that runs continuously.

## Practice

1. Create a Pen-tool cutout for one small visual subject.
2. Build a social advertisement that combines a fill, a mask, and one restrained blend effect.
3. Add one embedded video and prototype a play/pause interaction.
4. Add a separate autoplaying muted background loop.
5. Build a desktop hover-play card and record its full interaction.

## Development Note

Specify poster image, video format, file size, captions, transcript, audio behavior, autoplay policy, preload strategy, and failure state. Avoid flashing or disorienting motion, provide pause controls for ongoing media, and do not use hover as the only route to essential content or action.
