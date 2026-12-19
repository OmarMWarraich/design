# Use AI as a Reviewed Design Aid

## Learning Outcomes

- Select tasks where AI can reduce repetitive effort without deciding product intent.
- Provide scoped prompts and inspect generated output before use.
- Protect confidential, personal, and licensed material.
- Record the human decisions that remain after AI assistance.

## Frame the Task Before Prompting

Define the desired artifact, audience, constraints, and rejection criteria. For text, specify tone, length, vocabulary, and prohibited claims. For images, specify purpose, context, required accessibility, and licenses.

Do not send unnecessary private, customer, or proprietary information to an AI tool. Replace real sensitive details with representative test data where possible.

## Build a Review Gate

Treat AI output as a draft. Check:

- factual accuracy and product terminology;
- visual hierarchy and brand consistency;
- accessibility and inclusive representation;
- copyright, trademark, and licensing risks;
- privacy and data-minimization requirements;
- responsiveness and production feasibility.

Discard a result that looks polished but violates an important constraint. The model cannot make the product decision on the team's behalf.

## Integrate into a Repeatable Workflow

Use AI for bounded steps such as layer renaming, asset search, realistic-content replacement, first-draft copy, translation, image-background preparation, image editing, or prototype generation. Features such as Replace Content or First Draft can save setup time, but their limitations remain part of the review; generated interactions and edited media do not become correct merely because they are usable.

Keep a human review point after each consequential generation step. Periodically audit the workflow to remove automations that no longer save time or introduce too much correction work.

For team use, document approved tools, permitted input, prompt patterns, review responsibility, and retention rules. A pilot with an internal ambassador can establish realistic boundaries before broader adoption. This makes the process auditable and reduces inconsistent use between designers.

## Verify Generated Components

Generated layouts, including Figma Make prototypes or output from external generation tools, are not automatically accessible, responsive, or connected to the production design system. Rebuild or revise them with real components, semantic content, state coverage, and token references.

## Development Note

AI-generated UI must still be implemented with correct route behavior, validation, permissions, persistence, and loading or failure states. Generated descriptions are not substitutes for actual accessibility names or user testing.

## Practice

1. Choose one low-risk repetitive task.
2. Write a prompt containing the goal, inputs, constraints, and acceptance criteria.
3. Compare three outputs and document the one retained, if any.
4. Record the manual changes required before the output is safe to share.
