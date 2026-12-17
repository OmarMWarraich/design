# Use Visual Effects with Restraint

## Learning Outcomes

- Configure drop and inner shadows.
- Distinguish blur applied to an object from blur applied to content behind it.
- Recognize the usability limitations of low-contrast depth treatments.

## Build Shadows Deliberately

A shadow generally has an offset, blur, spread, color, and opacity. Start with small values and increase only until the intended separation is visible. Multiple shadows can represent different kinds of lighting, such as a broad ambient shadow and a smaller contact shadow, but excessive shadowing can make an interface feel noisy or less stable.

Inner shadows place the effect within an object. They can suggest an inset or pressed surface, but the appearance should not be the only indication of state. Keep foreground contrast and control boundaries readable.

Save reusable effects as styles when the project repeatedly uses the same elevation or surface treatment.

## Choose the Correct Blur

- **Layer or object blur** softens the selected layer itself.
- **Image blur** is useful when depth or focus needs to be simulated on a raster image.
- **Background blur** softens visible content behind a semi-transparent surface, such as an overlay or floating panel.

For background blur, verify that the surface has suitable transparency, that content is actually behind it, and that the foreground remains readable. Test the result with different backgrounds rather than one favorable screenshot.

## Evaluate Neumorphism

Neumorphic controls use related light and dark shadows to make surfaces appear raised or recessed. The effect depends on low contrast and subtle boundaries, which can make controls difficult to identify for people with low vision or in bright environments.

Treat neumorphism as a visual experiment unless the design has explicit focus, hover, pressed, disabled, and text treatments that remain distinguishable. Do not depend only on a soft shadow to communicate interactivity or state.

## Practice

Apply one subtle shadow to text or a card, one background blur to an overlay, and one inner-shadow treatment. Build a neumorphic sample, then critique it for contrast, discoverability, and state clarity. Keep only the effects that help the user understand the interface.

## Development Note

Document the intended CSS-like shadow and blur values rather than handing over only a screenshot. Background blur and complex layered effects can vary across browsers and carry rendering costs; test performance and provide a readable fallback when effects are unsupported or disabled.
