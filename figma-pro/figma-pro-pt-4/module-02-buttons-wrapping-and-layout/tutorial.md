# Constrain Wrapping Layouts

## Learning Outcomes

- Add minimum and maximum dimensions to reusable controls.
- Wrap a group of children without losing parent alignment.
- Decide whether a stroke participates in layout measurements.
- Handle intentional custom gaps without creating fragile layer hacks.

## Define Minimum and Maximum Sizes

Use minimum and maximum dimensions to keep a component usable across content changes. A button may need a minimum height or width for a target size, while a pill or badge may need a maximum width to prevent an unusually long label from dominating the layout.

These constraints should be applied to the correct Auto Layout container. Plain text boxes or shapes may not support the same options. Review the current Figma behavior because sizing features change over time.

## Enable Wrapping

Wrap a collection of chips, tags, or buttons when they should flow into additional rows. Keep a defined horizontal and vertical gap, and test the parent with widths that produce one, two, and multiple rows.

Combine wrap with sensible maximum dimensions for each child if extremely long labels would otherwise break the collection into unstable shapes.

## Account for Strokes

Including a stroke in layout treats the border as part of the measured geometry. Excluding it lets the stroke render outside the layout box. The difference is small for a one-pixel border and obvious for a large stroke.

Compare this behavior with the production box-sizing model. A handoff that matches the stroke treatment in Figma but not in CSS can produce one- or multi-pixel spacing drift across repeated controls.

## Use Custom Spacing Deliberately

An Auto Layout normally uses a uniform gap. When one relationship is intentionally different, use the simplest supported method, such as a nested layout group or a dedicated spacer. Confirm the current Figma capability before relying on an older workaround like invisible frames.

Do not hide numerous unrelated layers to create one measurement. A custom gap should remain understandable, named, and easy to remove when the underlying layout changes.

## Practice

1. Build a button with minimum width and maximum width constraints.
2. Wrap a collection of tags across two widths and test a long tag.
3. Compare a 1-pixel and a 10-pixel stroke with stroke included and excluded.
4. Create one intentional larger gap using the simplest stable method.

## Development Note

Communicate minimum and maximum dimensions, wrap behavior, gaps, and stroke box model to engineering. Verify browser or native `box-sizing`, wrapping order, line gaps, truncation, and keyboard/touch target behavior in the actual framework.
