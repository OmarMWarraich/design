# Prepare the Final Handoff

## Learning Outcomes

- Duplicate, restore, and archive design history deliberately.
- Share the right prototype flow and recover original assets.
- Export optimized formats with agreed dimensions and quality.
- Document a component and provide a reviewable Dev Mode handoff.

## Protect File History

Use version history to inspect prior states, share a historical reference, duplicate a branch, or restore a stable version. A duplicated file starts a new history; it does not carry the original version timeline with it.

Archive outdated pages or components with a clear date and purpose rather than assuming deleted work is permanently recoverable. Retention can depend on the current Figma plan and file location, so critical archives should use an explicit duplicate or other agreed backup strategy.

## Share the Correct Flow

A prototype can expose multiple named starting flows for different review tasks. Give each flow a concise name, description, and direct link. Remove obsolete flows so reviewers do not enter the wrong journey.

A section or frame can provide deep links into the same prototype. Use that for documentation, review notes, or developer instructions without making every screen a separate share artifact.

## Export Reliable Assets

Use slices when a repeatable export area must stay the same across multiple frames or revisions. Use the original media object when engineering needs an uncropped and unscaled source; an exported screenshot of a rounded, masked frame is not interchangeable with the original image.

Choose formats and dimensions with implementation needs:

- SVG for suitable vector interface assets
- PNG when transparency or crisp raster output matters
- JPEG for photographic work without transparency
- WebP when the application supports it and file-size testing justifies it

Compression should be measured visually and by file size. A 2x export may be a useful default for some screens, but the actual target density, responsive source set, and asset pipeline should be agreed with engineering.

## Document a Component

A component specification should explain intent and usage, not only measurements. Include states, allowed content, properties, token references, anatomy, spacing, sizing, accessibility, motion, exceptions, and links to the production component when one exists.

Remove implementation-irrelevant layer noise from generated documentation, and verify that the output reflects the main component rather than a broken or detached copy.

## Use Dev Mode as a Review Surface

Dev Mode can identify development-ready areas, compare changes, inspect selected objects, expose assets, and make code suggestions available. Treat generated CSS, iOS, or Android snippets as starting points, not as proof that the element matches the actual framework.

Link developers to the exact section or component, mark intended scopes, and annotate behavior that cannot be inferred visually. A developer still needs real navigation, state, responsive, validation, accessibility, and performance requirements.

## Finish the Project

Complete the primary responsive flow, checkout or equivalent task journey, reusable component set, and at least one component document. Review the design with a developer or engineering-minded collaborator, remove experimental artifacts, and retain stable links to the prototype and handoff areas.

For a portfolio, present the brief, process, reusable system, decisions, tests, and final prototype alongside the screens. Do not present generated code or a static design as evidence that the product is implemented.

## Practice

1. Name and share separate flows for the core review journeys.
2. Restore one historical version into a review copy and document the change.
3. Export one uncropped source image and one optimized delivery image.
4. Produce a component specification and check it against Dev Mode inspection.
5. Run a handoff review that compares the design with a production implementation or a developer's interpretation.

## Development Note

The handoff is complete only after the actual implementation has been compared with the design. Verify token names, font and image delivery, component props, routes, media behavior, responsive breakpoints, keyboard interaction, accessibility, error states, and exported asset formats in the running application. Maintain versioned references so design and code changes can be reviewed together.
