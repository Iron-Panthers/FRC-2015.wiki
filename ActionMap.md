# ActionMap

- Stores actions to specific button presses.

- `private std::map<JoyButton, Action> buttonMap`
  - Stores pair of button to an action.
  - Buttons and actions stored by register.

- `public void associate(JoyButton button, Action action)`
  - Stores `Buttons `and `Action `in `buttonMap`.

- `public bool eventOcurredFor(JoyButton button)`
  - Accesses `buttonMap `after `JoyButton `is pressed for corresponding `Action`.
  - Param button: checks `buttonMap` for `Action `corresponding to `JoyButton`.
  - call the action associated with `button` using `action::run()`
  - If corresponding `Action `for `Button` is found, return true.
  - If `Action `for `button` is not found, return false.
