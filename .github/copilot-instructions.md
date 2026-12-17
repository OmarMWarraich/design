# GitHub Copilot Project Instructions

## Purpose

This repository is a structured Figma learning and implementation knowledge base. Its current content documents the `Beginner: Figma UI / UX Design Essentials` specialization as original study notes that connect design concepts to practical application development.

Apply these instructions to every task in this workspace unless the user explicitly requests a different workflow.

## Repository Model

Use this hierarchy for each course family:

```text
<course-family>/
  description.md
  <course-family>-pt-<n>/
    description.md
    specialization-project-instructions.pdf
    module-<nn>-<kebab-case-topic>/
      description.md
      tutorial.md
```

For this specialization, use:

```text
figma-foundations/
  description.md
  figma-foundations-pt-1/
  figma-foundations-pt-2/
  figma-foundations-pt-3/
```

- Keep folder and file names lowercase and kebab-case.
- Use two digits for module sequence numbers, such as `module-01-` and `module-11-`.
- Give every module folder a descriptive topic suffix, not a generic `module-01` name.
- Keep the course-family, part, and module descriptions in their own `description.md` files.
- Keep the synthesized study guide for a module in `tutorial.md` unless the user requests a different artifact.
- Do not flatten parts or modules into one large document.
- Add Part 4 or later only when a source course establishes that a later part exists.

## Source-Discovery Workflow

When the user supplies a Coursera course and asks for documentation:

1. Inspect the connected Coursera tab and confirm the exact course title, module count, module titles, lesson titles, and lesson URLs.
2. Inventory videos and readings module by module. Do not infer lesson names from URL slugs when rendered titles are available.
3. Exclude quizzes, graded assignments, discussion prompts, and coaching dialogues unless the user explicitly asks to include them.
4. Save only the course's `specialization-project-instructions.pdf` under the correct part folder. For all other readings, open the rendered reading page, synthesize its key points into the module's `tutorial.md` in your own words, and list the reading URL under `## Lessons` in `description.md`. Do not download or copy those readings into the repository.
5. Open each video lesson and use its transcript instead of watching or recording the video when the transcript is available.
6. Pause video playback while navigating or extracting transcript text.
7. Use the browser button with `data-testid="item-tool-panel-button-transcript"`. Inspect `aria-pressed` so an already-open transcript is not accidentally closed.
8. Wait for the transcript to finish loading before reading or summarizing it.
9. Review every requested video in course order. If a transcript fails or is truncated, state that limitation in the relevant `description.md` and continue only with supported conclusions.

## Content Integrity

- Write original tutorials, not verbatim transcripts.
- Do not reproduce a complete Coursera lesson, reading, caption file, quiz, or other protected course material in the repository, except for the permitted `specialization-project-instructions.pdf`.
- Synthesize the demonstrated workflow, decisions, constraints, and important examples in your own words.
- Preserve short factual terminology needed for accurate instruction, but avoid extensive quotations.
- Include direct source lesson URLs in module descriptions for traceability.
- Distinguish course demonstrations from additional engineering judgment. Add implementation advice in clearly named sections such as `## Development Note`.
- Treat product UI, plan limits, and feature availability as time-sensitive. Prefer statements such as "check the current Figma workflow" when the source may have changed.
- Respect licenses and attribution requirements for fonts, icons, images, plugins, and code assets referenced by the tutorials.
- Never move Coursera credentials, browser cookies, tokens, account data, or private learner information into this repository.

## Course Description Format

Every course-family `description.md` must explain:

- The family or specialization purpose.
- The supported parts with relative links.
- The intended relationship between Figma learning and design-to-development work.
- That notes are original study guides rather than verbatim transcripts.

Every part `description.md` must include:

- The exact Coursera course title and source URL.
- Instructor when available.
- Scope and module count.
- Learning goals for the part.
- Coverage rules and exclusions.
- Links to every module description.
- A link to the downloaded project-instructions PDF when one was saved.

## Module Documentation Format

Every module `description.md` must include:

- The exact module title or a concise faithful equivalent.
- A `## Purpose` section.
- A `## Lessons` section with numbered source links in course order.
- A `## Study Notes` section linking to `tutorial.md`.
- Any limitations, exclusions, or missing source material that affect interpretation.

Every module `tutorial.md` should follow a practical shape:

1. `# Descriptive Tutorial Title`
2. `## Learning Outcomes`
3. Focused workflow sections using clear, action-oriented headings.
4. `## Practice` when the module includes exercises or class projects.
5. `## Development Note` for implementation, accessibility, responsiveness, performance, handoff, or design-system implications.

Use concise prose, short paragraphs, and numbered steps for sequences. Prefer bullets for checks and criteria. Do not pad a tutorial with repeated course narration.

## Engineering Translation

Treat a Figma design as interaction and visual intent, not as production behavior by itself.

Always document relevant implementation concerns when the lesson implies them, including:

- Semantic structure and accessible names.
- Keyboard, pointer, touch, hover, and focus behavior.
- Visible state, disabled state, validation, loading, empty, success, and error handling.
- Responsive behavior across more than only the example viewport frames.
- Reduced-motion behavior for transitions and animation.
- Real navigation and route behavior.
- Modal focus management and dismissal behavior.
- Image alternatives, asset licensing, formats, naming, and optimization.
- Form validation, input modes, autocomplete, and current form values.
- Mapping Figma components, styles, and variables to the application's component and token systems.
- The difference between generated inspection values and the production framework's actual APIs.

Do not claim that a visual prototype automatically provides security, persistence, validation, performance, accessibility, or production code.

## Validation Before Completion

After editing documentation, run the narrowest available validation immediately. For a completed course part, verify at least:

- The expected number of `module-<nn>-*` directories exists.
- Every module has `description.md` and `tutorial.md`.
- Every local Markdown link resolves.
- Every course lesson has one correct source URL and duplicate lesson URLs are identified.
- The course and part indexes link every module.
- Any saved `specialization-project-instructions.pdf` exists under its part folder and begins with the `%PDF-` header.
- VS Code diagnostics report no errors for the changed files.

Do not claim that transcript extraction or validation is complete based only on an outline or filenames.

## Scope Discipline

- Keep edits focused on the requested course, part, module, or instruction change.
- Do not silently rewrite previously completed course parts.
- Do not remove an existing `description.md`, PDF, source link, or implementation note without a clear reason.
- Preserve user-authored changes and generated course artifacts.
- Do not commit, stage, publish, or push unless the user explicitly asks.

## Commit Message Rules

When the user asks for a commit message or asks to commit this repository, use this mandatory header format:

```text
feat(scope): subject
```

Rules:

- Use lowercase `feat` exactly as shown.
- `scope` is required and uses lowercase kebab-case.
- Prefer a narrow repository scope such as `figma-foundations`, `figma-foundations-pt-1`, `figma-foundations-pt-2`, `figma-foundations-pt-3`, `copilot`, or `docs`.
- Write the subject in the imperative mood and lowercase, such as `add`, `document`, `organize`, or `validate`.
- Keep the subject concise, specific, and ideally no longer than 50 characters. Keep the complete header within 72 characters when practical.
- Do not end the header with a period.
- Do not use generic subjects such as `update files`, `changes`, or `misc`.
- Add a body only when the reason or scope is not obvious. Separate the header and body with one blank line and wrap body lines at about 72 characters.
- Do not include credentials, private Coursera details, account names, or generated browser session data in commit messages.

Valid examples:

```text
feat(figma-foundations-pt-3): add prototype and handoff tutorials
feat(copilot): define repository documentation workflow
feat(figma-foundations): link all course parts
feat(docs): validate course module links
```

Invalid examples:

```text
Added tutorials
feat: add tutorials
feat(Figma): Add tutorials.
feat(figma-foundations): update files
```
