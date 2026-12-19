# Choose and Govern Figma Plugins

## Learning Outcomes

- Select plugins around a defined workflow problem rather than novelty.
- Evaluate plugin security, privacy, licensing, reliability, and team fit.
- Use accessibility and brand tools as checks, not automatic proof of correctness.
- Decide when integration is better than another manual step or a custom plugin.

## Start with the Workflow Problem

Write the task, current failure mode, expected time saved, and acceptance criteria before searching for a plugin. A plugin that automates a rare task may add more maintenance than value.

Test representative files, including large pages and unusual component names. Confirm that the result is reversible and does not silently alter approved layers, styles, or variables.

## Evaluate the Plugin

Review:

- audience size and task frequency;
- publisher and update history;
- company backing and support model;
- requested permissions and data destinations;
- behavior with confidential or regulated project content;
- supported Figma features and plan requirements;
- alternatives and the cost of replacing the plugin;
- export or migration path if the plugin is removed;
- accessibility and localization quality;
- team license and cost.

For an accessibility tool such as Stark, use contrast, vision-simulation, typography, and target-size results to investigate issues rather than as automatic proof of accessibility. Automated checks cannot replace keyboard, screen-reader, zoom, and user testing.

For a brand-asset tool such as Brandfetch, verify that an imported logo or image has an approved source and license. Asset availability is not permission to redistribute it.

Common productivity categories include token synchronization, CSS or JSON export, realistic-content insertion, image automation, charts, documentation, and design-to-code assistance. Select a category only after defining the manual failure it should remove.

## Integrate Deliberately

Cross-platform integrations should have an explicit source of truth and a direction of synchronization. Prevent duplicate identifiers, circular updates, and silent overwrites.

Document the owner, trigger, failure behavior, and recovery procedure. If another tool updates the design file, expose that action in the workflow so reviewers can see what changed.

## Build a Small Governance Rule

Keep an approved-plugin list with version or review date, permitted data types, supported use cases, and an owner. Reassess plugins after permission, pricing, or security changes.

Connect Figma with issue trackers, project tools, Git platforms, or site builders only when the integration has a clear source of truth. Prefer a supported integration over a custom plugin unless the marketplace cannot meet a measurable workflow need; a custom plugin becomes another product the team must maintain.

## Development Note

Plugin output is design-file data, not production code. Name and map exported tokens or assets before importing them into an application repository. Never publish secrets, internal URLs, or customer data through a plugin configuration.

## Practice

1. Define one repetitive task and two measurable acceptance criteria.
2. Compare two plugins using security, privacy, quality, and reversibility.
3. Run an accessibility plugin and manually verify at least three findings.
4. Document the approved use and the conditions for removing the plugin.
