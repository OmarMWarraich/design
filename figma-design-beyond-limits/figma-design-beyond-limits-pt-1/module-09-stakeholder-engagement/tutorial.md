# Run an Effective Design Review

## Learning Outcomes

- Define the decision and feedback required from each review.
- Use a prototype to test a coherent flow instead of disconnected screens.
- Triage stakeholder input without allowing preference to replace evidence.
- Communicate one consistent rationale to different audiences.

## Set the Review Contract

Send the user problem, constraints, specific questions, prototype entry point, and decision deadline before the session. Tell stakeholders which parts are exploratory and which are approved.

During the review, show:

1. the user goal and context;
2. the chosen flow;
3. the key tradeoff or uncertainty;
4. evidence and constraints;
5. the decision requested.

Time-box open exploration after the required decision.

Prepare the file for the audience: add a simple guide, remove unrelated explorations, and verify that the intended starting flow opens correctly. Use a timed agenda and clarification script so participation does not drift into unrelated concerns. Send a concise decision and action summary after the meeting, ideally within 24 hours.

## Use the Prototype as a Test Instrument

A prototype can collect live reactions, but only if the flow is coherent and the task is realistic. Start at a meaningful state and include enough surrounding context to avoid confusing reviewers. Match fidelity to the audience and use progressively richer prototypes when they help answer the next question; stakeholder preference is not a substitute for evidence from real users.

Capture observations separately from proposed solutions. One request may reveal a real problem while proposing a weak fix.

## Triage Feedback

Classify each item:

- decision required now;
- defect or contradiction;
- requirement change;
- usability concern requiring evidence;
- preference or optional enhancement.

Record the owner, evidence, impacted behavior, priority, and follow-up date. Preserve versions before major revisions and state the trade-off when feedback changes scope or delivery expectations. A small implementation change may still be a large scope decision when it affects the system.

## Tailor the Story Without Changing the Truth

Product leaders need user and business impact. Developers need state, data, and constraint details. Accessibility and content specialists need semantic and inclusive-use implications. Use the same underlying rationale, evidence, and design decision record, but lead with the consequences relevant to each group.

Define who has decision authority for each topic. When feedback conflicts, synthesize the positions around the product goal, document the final rationale, and follow up directly with stakeholders whose concerns were not adopted.

## Development Note

Prototype approval is not production sign-off. Confirm routes, browser and device support, component availability, content, accessibility, performance, security, analytics, and release criteria with the implementation team.

## Practice

1. Write a review agenda with two explicit decisions.
2. Run a ten-minute prototype task with a stakeholder.
3. Separate observations, requests, constraints, and decisions in the feedback log.
4. Produce a concise rationale for product, design, and engineering audiences.
