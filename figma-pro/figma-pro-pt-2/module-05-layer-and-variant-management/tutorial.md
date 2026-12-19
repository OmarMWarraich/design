# Manage Complex Layers and Variants

## Learning Outcomes

- Decide when prototype detail is worth its production and maintenance cost.
- Navigate, isolate, hide, and lock large layer trees.
- Search, replace, and rename layers in bulk without widening scope accidentally.
- Swap instances through controlled component properties.

## Match Prototype Effort to the Question

An advanced prototype can look and behave like a complete product, but the added detail may not improve the next research or stakeholder decision. Choose fidelity by the question being tested. A cheap flow may be enough to validate structure; a polished motion study may be justified when the animation itself is the risk.

Also confirm that proposed interactions are realistically buildable. A prototype can combine techniques that require disproportionate engineering effort, and a design that surprises engineering late in the process is expensive to recover.

## Keep the Layer Tree Navigable

Use keyboard navigation to move into and across layers, and collapse or expand the Layers panel to reduce noise. Layer order determines drawing and selection behavior, so a visually confusing file often has a structural order problem rather than a canvas-position problem.

Hide and lock elements to isolate the current task, but remember that a locked parent can prevent editing its children. When inheriting a file, unlock deliberately rather than assuming every visible object is directly editable.

## Search and Rename in Bulk

Layer search can filter by relevant object characteristics and select similar results. A broad search is dangerous when a term appears in text, frames, main components, and instances at the same time. Narrow the result set, inspect the object types, and rename the smallest correct selection.

Use bulk rename to introduce predictable hierarchies such as component, state, and asset categories. Test the resulting names in the Assets panel and component search rather than checking only the Layers panel.

## Replace Instances Predictably

Replacement is more reliable when related layers have compatible structure and similar roles. If an automatic replacement misses some items, inspect layer hierarchy and instance boundaries instead of forcing a visual match.

Use an instance-swap property when consumers should select from an approved set, such as a defined icon family. Preferred values can make the allowed choices obvious without exposing every unrelated asset in a library. Keep property names and values specific enough that a consumer does not need to understand the internal layer tree.

## Practice

1. Collapse a complex page and select the intended nested layer using keyboard navigation.
2. Hide unrelated screens, lock the stable background, and edit only the active region.
3. Find all instances of one component and rename a clearly scoped subset.
4. Replace a repeated icon or control while preserving the component's dimensions and states.
5. Add one instance-swap property with a short approved set of preferred values.

## Development Note

Layer hygiene and component properties should make handoff easier, but they do not define the production component API by themselves. Coordinate allowed child swaps, property names, state combinations, and destructive bulk edits with the design-system owner and implementation team.
