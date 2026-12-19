# Control Advanced Typography

## Learning Outcomes

- Align text metrics to a deliberate spacing system.
- Use leading trim, hanging punctuation, and advanced font features selectively.
- Evaluate variable fonts, curved type, and local font sources for production use.
- Preserve component text overrides through predictable layer naming.

## Align Metrics to the Layout

Auto line height is convenient, but its text-box boundaries may not consistently align with an 8-point or token-based grid. Choose line-height values that produce a repeatable baseline rhythm for each text style, then test the full type scale rather than only one sample.

Line height affects readability as well as alignment. A value that fits a grid numerically can still be too tight for a paragraph, language, or larger zoom level. Keep the grid discipline without sacrificing the text's natural shape.

## Use Leading Trim Carefully

Leading trim, cap-height-to-baseline behavior, or an equivalent metric control reduces the extra font box above and below the visible glyphs. It can make a button, icon, and text appear more evenly centered and make top padding closer to the intended value.

The exact glyph bounds vary by typeface. Capital letters may sit slightly above a nominal cap-height line, and a font can behave differently in a browser or native platform. Use the Figma feature as a visual aid, then verify the production text metrics. Do not convert live text to outlined shapes merely to force perfect-looking alignment; the resulting content loses editability and semantic behavior.

## Refine Punctuation and Font Features

Hanging punctuation can place opening punctuation outside the main text edge for pull quotes and callouts. Hanging lists can produce a comparable optical effect for bullets. Treat both as editorial refinements, not a universal rule for interface labels.

Advanced type controls vary by font. Kerning, ligatures, alternate glyphs, numeral styles, and other OpenType features can improve the appearance of a particular typeface, but they are not available in every font and may differ in implementation. Store important settings in text styles and review the result with real interface copy.

## Evaluate Variable Fonts

A variable font exposes adjustable axes, such as weight or width, through one font resource rather than multiple static files. This can provide flexible typography and reduce file overhead, but the actual axes, language support, licensing, browser support, and performance must be verified.

Choose axis ranges that support the design, not every extreme the font contains. Define stable text styles around usable values and document the needed font file and fallback behavior for the application.

## Curve Text with Care

Figma may not provide every type-on-path workflow natively. Plugins can create curved text, but their output may be editable only with the plugin or may become a set of outline shapes. A vector tool such as Illustrator can provide more control, while also making the result less like live text in the final application.

Use curved type for decorative, nonessential treatment. Keep critical labels, navigation, and instructions as normal accessible text.

## Manage Adobe and Local Fonts

Adobe Fonts, local fonts, browser access, and desktop access depend on the current machine and account. A font can appear in one collaborator's file and be missing for another. Confirm the license, activation state, available weights, and web delivery before committing to the family.

Use shared, supported font sources and document a fallback stack. Do not assume that a locally installed typeface is available to the developer, the build system, or end users.

## Preserve Text Overrides

Variant swapping preserves or replaces text according to layer matching. Keep corresponding text layers named identically when an override should carry across states; use intentionally different names when the state should start from a different value.

Test the consumer workflow, not only the main component. Switch through every variant after entering custom copy and confirm that the correct label, width, and line behavior remain intact.

## Development Note

Define typography through semantic production styles and tokens, including family, fallback, size, line height, weight, and responsive behavior. Verify leading-trim or font-metric effects in the actual framework, preserve meaningful text as text, and test zoom, localization, long strings, and dynamic content before approving a visual-only metric adjustment.
