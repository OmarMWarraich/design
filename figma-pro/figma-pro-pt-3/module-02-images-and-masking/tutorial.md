# Work with Images and Masks

## Learning Outcomes

- Generate useful placeholder content without treating it as researched product truth.
- Choose among image fills, child images, and mask groups.
- Build text, alpha, luminance, and spillover masks.
- Verify asset licensing, export behavior, and responsive crops.

## Use AI Content as a Temporary Input

AI tools can produce plausible event copy, feature ideas, or a draft persona quickly. Use that output to populate a prototype, explore content length, and expose assumptions. Do not present a generated persona as user research or generated production copy as verified factual or brand-approved content.

Review terminology, inclusivity, claims, and privacy. Replace temporary content with researched or approved material before handoff or launch.

## Choose the Image Structure

An image can be represented in several ways:

- **Image fill:** the image belongs to the shape or frame's fill, which is often the simplest responsive approach.
- **Child image inside a frame:** the image remains a separate layer and can be moved or cropped independently.
- **Mask group:** an explicit mask object controls which part of the image is visible.

The three can look identical while behaving differently. Prefer an image fill for reusable fills and predictable resizing. Use a child image when independent positioning is required. Use a mask group when the visible boundary depends on a separate shape, text, transparency image, or luminance source.

## Reuse Image Styles

Create an image style when the same image or treatment is intentionally shared across several shapes. Confirm the fill mode before publishing the style; a crop created for one frame can behave differently when applied to another aspect ratio. Use `Fill` for broad responsive reuse unless preserving a specific crop is part of the system rule.

## Crop with Intent

Enter crop mode to adjust the visible portion of an image rather than resizing the source proportionally by accident. Check both the frame and the source dimensions, and verify that the focal region survives at every intended size.

A crop in a prototype does not guarantee a matching production crop. Record focal points, aspect ratios, and responsive image requirements for implementation.

## Mask with Text

A text fill can use an image directly, while a true mask keeps the image and text as separate layers. Use an image fill for a simple, stable text treatment. Use a mask group when you need to reposition multiple images, combine assets, or preserve separate editing control.

Remember that masked display text can become artwork rather than live text. Never mask essential navigation or instructions in a way that prevents accessible or production text from existing separately.

## Mask with Alpha and Luminance

An alpha mask uses transparency in a PNG or another source with an alpha channel. A luminance mask uses relative light and dark values from an image to determine visibility. High-contrast source images produce a clearer luminance result; exposure, contrast, highlights, and shadows can improve the intended mask.

Verify the alpha is real transparency rather than a white background disguised as a PNG. Check the source license and retain attribution where required.

## Create a Spillover Effect

A spillover effect places one copy of the image inside a clipped frame and a cut-out copy above its boundary. Align the two copies precisely so the result reads as one subject extending beyond the frame. The cut-out layer may need to be prepared in Photoshop or another image tool before it is used in Figma.

## Practice

1. Generate one realistic placeholder persona or event description, then mark it as unvalidated prototype content.
2. Create two text-mask examples: one as an image fill and one as a mask group.
3. Build an alpha mask from a licensed transparent PNG.
4. Build a luminance mask and test the result with a light and dark overlay.
5. Create one spillover composition and record the source and masking assets.

## Development Note

Track image source, license, focal crop, format, and intended responsive behavior. Supply accessible alternatives and avoid embedding essential copy only in a mask or image. Alpha, luminance, and spillover effects often require separate export and layering decisions in the application, so review the final rendering rather than assuming the Figma blend behavior will transfer automatically.
