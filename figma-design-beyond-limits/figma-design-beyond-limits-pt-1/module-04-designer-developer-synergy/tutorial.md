# Align Design and Implementation

## Learning Outcomes

- Translate visual intent into shared product and engineering objectives.
- Communicate state, content, interaction, and responsive behavior explicitly.
- Use Dev Mode as an inspection aid rather than a substitute for conversation.
- Resolve differences before they become implementation churn.

## Agree on the Problem and Contract

At the start of a feature, share the user goal, product constraint, success criteria, platform, and data source. Designers and developers can work faster when they are optimizing the same outcome.

Use a project-based, quarterly, or branch-based file structure only when the team can still identify one reliable production reference. Give the file standard pages for cover and project context, documentation, components, active exploration, and archive material. Keep experimental work from masquerading as approved behavior.

Record the component-level contract:

- expected inputs and default values;
- supported variants and states;
- responsive and overflow rules;
- keyboard, pointer, touch, and focus behavior;
- loading, empty, validation, error, and success behavior;
- routes and navigation ownership.

## Make the File Inspectable

Name frames, components, variants, properties, and variables consistently with the production vocabulary. Group related behavior and add concise annotations where inspection cannot express the intent.

Dev Mode can expose measurements, exact tokens, assets, component properties, comparisons, and code-oriented suggestions. A **Ready for Dev** view or equivalent status should reduce noise, while a playground or Code Connect mapping can clarify how an approved component is used in code. These features still need to be mapped to the application's actual framework, tokens, and APIs.

## Close the Communication Loop

Use a short implementation review while the first screen is being built, not after the entire feature is complete. Keep conversations in searchable, owned threads with explicit acknowledgements and deadlines. A product, design, and engineering trio can resolve trade-offs early rather than passing decisions through successive handoffs. Compare the design and implementation at:

1. base or empty state;
2. populated and long-content states;
3. narrow and wide layouts;
4. keyboard and focus flows;
5. loading and error conditions.

Resolve whether a mismatch comes from a changed requirement, a design defect, a platform constraint, or an implementation defect.

## Development Note

Figma inspection values do not guarantee CSS, React, or native APIs. Production code still needs semantic elements, accessible names, form behavior, security, state management, data validation, and performance work.

## Practice

1. Select one component and map every visual property to a design token or a documented exception.
2. Add a state matrix covering default, hover, focus, active, disabled, loading, and error.
3. Review it with a developer using Dev Mode and identify all behavior that inspection cannot show.
4. Record one required implementation test for each non-visual behavior.
