# Build an Intentional AI Design Practice

## Learning Outcomes

- Identify where AI can accelerate a design task without replacing design judgment.
- Distinguish a plausible generated draft from a correct product solution.
- Define the human checkpoints required for evaluation and release.
- Assign responsibility for every accepted AI-assisted decision.

## Start with the Design Decision

AI works best when the designer can state the user problem, desired change, and acceptance criteria before generation. "Make this better" leaves quality to an inferred default; a task such as "reduce this menu to three prioritized actions without changing its destination routes" gives the tool a meaningful boundary.

Useful decisions remain human-owned:

- the product goal and target audience;
- the content and claims;
- the interaction and navigation model;
- accessibility and inclusive use;
- brand meaning and visual hierarchy;
- production constraints and release readiness.

## Select a Feature for the Job

Figma AI features are task- and context-specific. A layout generator may help explore structure, while text actions refine copy, presentation AI helps sequence a story, and FigJam tools organize collaborative material.

Do not begin with a feature and search for a problem. Begin with the problem, choose the smallest relevant tool, and keep a fallback that does not depend on AI.

## Treat Output as a Draft

Generated output is often plausible because it follows common patterns. Plausibility does not prove usability, correctness, accessibility, data fit, or technical feasibility.

Review the draft against the original intent. Keep parts that solve the task, revise parts that merely look polished, and discard output that violates an important constraint. Generic alternatives should not be accepted merely to avoid another iteration.

## Keep Accountability Visible

Record the prompt or input boundary, the generated area, the person who reviewed it, and the decision that changed it. This helps a team distinguish a human-approved component from an experimental draft and reduces accidental reuse later.

## Development Note

AI-generated files do not provide production behavior. Implement routes, validation, permissions, persistence, loading, empty, success, and error states separately. Test keyboard use, accessible names, focus, responsive content, and reduced motion in the actual application.

## Practice

1. Select a low-risk design task and define its user goal.
2. Write three acceptance criteria before generating output.
3. Generate two drafts and classify each change as keep, revise, or reject.
4. Record the final rationale and one production risk that remains unresolved.
