# Build Accessibility into the System

## Learning Outcomes

- Design contrast, focus, keyboard, and screen-reader behavior as component requirements.
- Test more than the default visual state.
- Connect Figma annotations to real semantic implementation and assistive-technology tests.
- Train the team to treat accessibility as a continuous quality practice.

## Define Accessible Component Contracts

An accessible component contract includes:

- required text or accessible name;
- role and semantics;
- heading level or relationship where applicable;
- focus order and visible focus state;
- keyboard interactions;
- pointer and touch target expectations;
- contrast and non-color state cues;
- reduced-motion behavior;
- error association and announcement behavior.

Figma cannot prove these behaviors by appearance alone. Document them beside the component.

## Verify Color and State

Check text, icons, controls, and state indicators at the required contrast in every theme and mode. Do not communicate validation, selection, or status by color alone. Use enhanced checks or token-specific test sets for difficult combinations, and evaluate emerging contrast guidance such as APCA separately from the WCAG criteria the project is required to meet.

Test disabled, hover, focus, active, selected, loading, and error states. Transparent or low-contrast boundaries may work visually only on one background.

## Test with Keyboard and Screen Readers

Run a production component using keyboard only. Confirm focus is visible, the order matches the task, controls are reachable, and dialogs manage and restore focus.

Use a real screen reader in the supported platforms. Confirm the announced role, accessible name, state, description, grouping, and updates. Design meaningful alternative text and semantic headings, keep form labels persistent, and connect grouped feedback to its fields. Automation and static inspection can assist, but cannot replace these checks.

## Make the Practice Repeatable

Add accessibility to tokens, typography, motion, component review, pull-request checks, acceptance criteria, and release testing rather than postponing it to a final audit. Keep examples of correct components and common failures in the system documentation. Train the team on supported keyboard, browser, device, and assistive-technology combinations.

## Development Note

Prefer native semantic elements and platform controls before custom roles. For web implementation, validate forms, landmarks, names, dynamic announcements, modal focus, zoom, reflow, and reduced motion. For mobile, test platform accessibility services and touch exploration.

## Practice

1. Audit one form component in all themes and states.
2. Write a keyboard interaction map and expected accessible names.
3. Compare automated findings with a screen-reader test.
4. Add an accessibility acceptance checklist to the component documentation.
