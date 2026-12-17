# Organize Shared Design Work

## Learning Outcomes

- Distinguish Figma teams, projects, and files.
- Place work where the correct people can discover and review it.
- Publish, consume, and update library assets with controlled changes.

## Teams, Projects, and Files

A team is the broad collaboration or ownership boundary. Projects organize related work within that team, and files contain the actual design canvases, prototypes, and supporting pages.

Draft work can be useful for early exploration, but it is harder for collaborators to discover if every file remains in personal drafts. Move shared work into an appropriate project when the file needs an agreed owner, regular access, or structured review. Confirm whether a project is intended to be private or visible within the team; do not treat a familiar-looking share link as proof of the correct permission.

## Use a Library as a Shared Source

A library publishes selected styles, components, and related assets from an originating file for use in other files. A consuming file enables the library, then receives updates when maintainers publish changes and collaborators accept or review those updates.

Keep library sources stable and intentional. A main component or style should not be published merely because it was convenient in one screen; it should represent a reusable rule with a clear owner and naming convention.

## Govern Updates

Before publishing:

1. Confirm the change is reviewed and has an identified purpose.
2. Check affected variants, instances, styles, and documentation.
3. Add a concise update note when the change can affect consumers.
4. Publish only the intended assets.
5. Inspect a consuming file and verify that instances and styles update safely.

Library permissions and plan capabilities can change, so verify the current organization and Figma settings rather than relying on historical availability claims.

## Practice

Create a source file with a dedicated components page, place it in an appropriate team project, and publish one reviewed style or component. Enable that library in a second file, use the asset, change the source, and review the incoming update.

## Development Note

A library is most valuable when its tokens and components correspond to a maintained production contract. Coordinate ownership, release notes, version expectations, and the mapping from Figma assets to application components and tokens; otherwise teams may receive visual updates that the codebase cannot yet support.
