# Build and Maintain Components

## Learning Outcomes

- Distinguish a main component from its instances.
- Use and reset instance overrides safely.
- Recover or detach components with an understanding of the consequence.
- Organize component sources with consistent names.

## Component and Instance

A main component defines the shared source structure. Instances reuse that definition while allowing supported local overrides, such as a button label, color choice, or swapped icon. When a shared property changes on the main component, eligible instances update as a group.

Start with a structure that is stable enough to reuse. Use semantic Auto Layout, named layers, and intentional constraints inside the component; otherwise, every update can introduce inconsistent instances.

## Manage Overrides

Override an instance for information or presentation that is specific to that use. When unexpected differences accumulate, inspect the overrides before deleting or rebuilding the object. Reset only the overrides you intend to restore to the main component, and confirm the result across multiple examples.

Publishing or propagating a shared update can affect many screens. Review the current file version, changes to the component, and downstream impact before finalizing a broad update.

## Recover, Detach, and Replace

Use the current Figma command for finding the main component when an instance's source is unclear. Detaching disconnects an instance from shared updates; do it only when the design genuinely needs a separate structure, not merely as a shortcut for one override.

When recovering an apparently missing source, check other files, libraries, and version history before recreating a duplicate main component. Figma stores work in the cloud, but local copies and named historical versions can still support controlled backup and review workflows.

## Organize Sources

Keep main components on a dedicated component page or in a clear library structure. Do not scatter component sources unpredictably across production screens if other people will maintain the file.

Use descriptive names and a repeatable hierarchy. A slash-based convention can group related assets in the Assets panel, for example `Button/Primary/Large` or `Icon/Action/Add`. Choose conventions with the existing design system rather than inventing a separate scheme for one course exercise.

## Practice

Create a dedicated `Components` page. Build light and dark versions of one reusable control, name them predictably, create several instances, change one shared property, and reset one overridden instance. Document why the main component is located where it is.

## Development Note

A Figma component should correspond to a meaningful reusable interface concept, but it does not have to match one production component exactly. Coordinate naming, properties, state coverage, and token usage with the codebase so changes can be translated without duplicating logic or inventing unsupported behavior.
