# Prototype with Variables and Modes

## Learning Outcomes

- Distinguish number, boolean, and color variables.
- Update a prototype state with Set Variable and conditional actions.
- Connect a boolean variable to a component variant.
- Use collections and modes for themes and spacing alternatives.

## Model Variable Types

A variable stores a value that multiple prototype actions or design properties can reference. Common types include numbers, booleans, strings, and colors, subject to current Figma support.

Use variables for shared state rather than duplicating frames for every value. A cart total is a number, whether a cart is considered full is a boolean, and a semantic surface color is a color variable. Choose a variable type that matches the actual decision rather than the visible representation.

## Mutate Number State

Bind a displayed total to a number variable. An interaction can set the value to an expression, such as adding one or subtracting one. Add a condition for boundaries, for example only decrementing while the value is greater than zero.

Reset and exit the prototype in a predictable way. A demo can be confusing if the variable retains state from the previous run or starts from an unintended value.

## Connect Boolean Variables to Variants

Create a boolean variable such as `Cart is full` and bind it to a component's variant selection or visibility. When a number condition sets the variable to true, the full-cart variant appears. When the total returns to zero, a second condition sets it to false.

Keep the variable, variant property, and displayed content consistent. A true value that changes one visual state but not the accessible or textual meaning would be incomplete in the production application.

## Combine Variables with Other Actions

The action panel can set variables, evaluate conditions, and also trigger familiar prototype behaviors such as opening an overlay or navigating. Build each action in a clear order: update state, then show the resulting interface when needed.

A variable is not required merely to open an overlay. Use it when the state should persist, be referenced elsewhere, or control a visible property.

## Organize Collections and Modes

A collection groups variables that share a context. Modes provide alternate values for the same variables. Color variables can have `Light` and `Dark` values, while number variables can have `Compact` and `Comfortable` values.

Apply a mode to an appropriate parent frame or layer. If the object below uses a variable from the selected collection, it resolves to the active mode's value. Do not bind raw visual values everywhere and expect a mode to change them.

Use semantic names such as `Surface/Primary` and `Space/Page` rather than one-off names tied to a specific screen.

## Practice

1. Create a cart total with add and remove actions.
2. Prevent the total from going below zero.
3. Change the cart icon variant when the value is greater than zero and reset it at zero.
4. Open a success overlay from an action.
5. Create Light and Dark color modes and Compact and Comfortable spacing modes.
6. Apply both modes to the same screen and inspect every variable binding.

## Development Note

Figma variables can communicate prototype state, token modes, and shared values, but they are not production database or application state. Document actual validation, concurrency, persistence, pricing rules, localization, and server behavior separately. Map modes and collections to the application's token architecture and verify the generated or exported names with engineering.
