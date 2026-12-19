# Run a Collaborative Design Workflow

## Learning Outcomes

- Give every design iteration a clear owner, status, and review purpose.
- Capture feedback in a way that supports resolution and later traceability.
- Surface technical constraints before they become implementation defects.
- Preserve design intent while allowing the solution to evolve.

## Establish One Reviewable Source

Start with one file or branch that the team agrees is the current source. Separate exploration from approved design so feedback is not given against an obsolete frame.

Use predictable page and frame names. For a feature, include at minimum:

- problem and requirements;
- current approved flow;
- exploration or alternatives;
- implementation-ready component states;
- handoff notes and unresolved decisions.

Avoid relying on visual position alone. A renamed page, status label, and responsible owner make the file understandable to people who did not attend the latest review.

## Design the Feedback Loop

Define what reviewers should evaluate before sharing the file. A copy review, interaction review, accessibility review, and technical review should not all produce unstructured comments in the same pass.

For each comment:

1. State the affected frame or component.
2. Describe the observed issue and user impact.
3. Record the owner and requested decision.
4. Resolve the comment only after the change has been applied or the rationale has been documented.

Keep long-lived rationale in the file or linked project documentation. Do not make comments the only record of a structural decision.

Use the lightest channel that preserves context. Place frame-specific feedback next to the design, link the corresponding work ticket, and add a short recorded walkthrough when a sequence or branch decision is difficult to explain in comments. Standardize page types, annotations, and component-state cards so reviewers do not need to relearn the file.

## Discover Technical Constraints Early

Invite engineering into a narrow, practical design review before final polish. Check data shape, content limits, loading and error behavior, browser or platform limits, animation cost, and the production component system.

Treat a missing technical answer as an open dependency rather than filling it with an unsupported assumption. Mark the frame with the assumption and identify what must be confirmed.

## Protect Design Intent Through Iteration

Compare versions around intent, not only pixels. Ask whether hierarchy, interaction, accessibility, responsive behavior, and content remain correct after a change.

Use branches or explicit checkpoints for risky experiments. Give stable handoff versions predictable names, restrict edit access according to the workflow, and record the component or token impact before merging. External sharing should expose the minimum file and permission needed for the review.

## Development Note

A prototype does not define production validation, persistence, permissions, performance, or analytics. Translate each approved interaction into required application behavior, including keyboard input, focus order, loading, empty, success, and error states.

## Practice

1. Organize a feature page into exploration, approved design, and handoff sections.
2. Run a structured review with one designer, one product stakeholder, and one developer.
3. Record three unresolved dependencies and assign each one an owner.
4. Create a named checkpoint before a major revision, then document what changed and why.
