# Write Prompts that Constrain the Task

## Learning Outcomes

- Use selection and canvas context as explicit inputs.
- Separate goal, scope, constraints, and acceptance criteria.
- Avoid vague, overloaded, and one-shot prompts.
- Iterate toward a testable result instead of accumulating generic output.

## Make Context Visible

A Figma prompt may be interpreted through the selected layers, nearby frames, current text, and the chosen tool. Inspect the selection before asking for a change. A poorly selected parent can cause the model to edit unrelated content or infer the wrong boundary.

Describe the scope in language:

- "Change only the selected button labels."
- "Preserve route names, character counts, and the existing component."
- "Return three alternatives without altering the layout."

## Use an Operational Structure

A reliable prompt contains:

1. context: audience, artifact, and current state;
2. action: the exact transformation;
3. constraints: fixed elements, prohibited changes, and limits;
4. quality checks: criteria used to accept or reject the result.

Prefer a specific transformation over a broad desired feeling. "Reduce each supporting sentence to 12 words without changing the claim" is more testable than "make this concise and engaging."

## Use Repeatable Patterns

Useful patterns include:

- **compare and refine:** retain the current structure while changing one property;
- **scope then detail:** state the boundary before describing options;
- **transform, not reinvent:** change only length, tone, format, or hierarchy;
- **alternatives with criteria:** ask for a limited set and compare each against the goal;
- **canvas as input:** name the selected frame as the source of truth.

If the first result is wrong, refine the missing constraint. Adding adjectives rarely fixes an ambiguous task.

## Limit Risk

Do not include secrets, personal data, confidential customer material, or restricted source assets in a prompt. Replace them with representative content when the tool can perform the task without real data.

Complex product strategy, legal claims, and safety-critical behavior require more than prompt improvement; they require qualified human review.

## Development Note

Generated output should remain compatible with the production component and token system. Add constraints for supported states, responsive limits, semantic meaning, and actual APIs rather than allowing the model to invent them.

## Practice

1. Write a prompt with context, action, constraints, and four acceptance checks.
2. Generate a result, then revise only the missing constraint.
3. Compare the result to the selected canvas structure.
4. Save the prompt pattern in a team guide only after it works on two representative inputs.
