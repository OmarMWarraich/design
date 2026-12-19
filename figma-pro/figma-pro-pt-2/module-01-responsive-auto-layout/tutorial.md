# Build Nested Responsive Layouts

## Learning Outcomes

- Refactor frames and main components into an understandable source structure.
- Place images as reusable fills without multiplying component sources.
- Nest Auto Layouts for cards, pricing, variants, and responsive text.
- Test one component structure across narrow and wide devices.
- Introduce a simple animated background without letting motion become the primary layout system.

## Establish a Stable Source Structure

Before adding motion, tidy the Part 1 file. Keep main components in a dedicated area, name production instances by purpose, and remove abandoned duplicates. Production-cleanup videos may look mechanical, but a predictable structure is necessary when interactions and nested variants begin sharing the same layers.

Use the [project instructions](https://www.coursera.org/learn/figma-pro-pt-2-interactions-prototyping--ui-motion/supplement/cPJq4/project-instructions) to define the Part 2 goal: transform the static project into a responsive, interactive multi-page prototype. The first pass should make the static system resilient enough to support interaction testing.

## Add Imagery as Reusable Content

Use Unsplash or another approved source to choose representative imagery, then copy the image fill into the main card or image component where the shared behavior belongs. Verify the source license and retain source attribution required by the provider.

Prefer cropping and fill behavior that survives realistic content changes. A card image that only works in one aspect ratio is not yet reusable. Test the crop in the narrow and wide card variants and ensure important focal areas remain visible.

## Nest Auto Layouts

Build the smallest independent layout first. A pricing region, date badge, text block, or action row can each become a local Auto Layout. Then place those regions inside larger Auto Layout frames that control page order, distribution, and wrapping.

Treat each parent-child boundary as a deliberate contract:

- The child explains how its local content responds.
- The parent explains how the child participates in the larger layout.
- Padding remains inside the parent.
- Gaps remain between sibling regions.
- Fixed, fill, and hug behavior stays explicit on each axis.

Avoid solving every local problem by adding more nesting. More structure helps only when each level has a clear responsibility.

## Combine Variants with Responsive Text

Use a variant for a meaningful structural alternative, such as showing or hiding an early-bird price. Allow nearby text to reflow when that region appears or disappears. Keep layer names stable between related variants so animation and replacement remain predictable.

Test a narrow card and a wider card with short, medium, and long labels. Prefer fill and auto-height behavior for text that must wrap rather than fixing a height that clips a translated or longer string. Use a special multi-line treatment only when it preserves the intended hierarchy at all supported widths.

## Introduce the Animated Background

A simple motion layer can be built from blurred or gradient image states and connected with a timed transition or Smart Animate. Keep it behind readable content, verify contrast throughout the animation, and choose a duration that does not trap attention.

The prototype may use a bitmap or effect as a shortcut to establish motion. The production application can implement the same intent differently, such as with CSS, a video, or a dedicated animation asset.

## Practice

1. Tidy the main components and frame hierarchy from Part 1.
2. Add image-filled cards from a licensed source.
3. Build nested pricing, label, and action regions with intentional resizing modes.
4. Add an on/off variant and confirm that surrounding text reflows.
5. Test narrow and wide device frames with realistic text.
6. Add one restrained animated background state and review it in presentation mode.

## Development Note

Map each Auto Layout level to a real production primitive and avoid unnecessary wrapper depth. Specify responsive breakpoints, text wrapping, image aspect ratios, crop behavior, reduced-motion fallback, and asset optimization. The Figma variants and animated preview communicate intent but do not provide runtime data, navigation, performance, or accessibility behavior.
