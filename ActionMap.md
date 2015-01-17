# ActionMap

- Stores actions to specific button presses.

- `private std::vector<std::pair<JoyButton, Action>> ButtonMap`
  - Stores pair of button to an action.
  - Buttons and actions stored by register.

- `public void associate(JoyButton button, Action action)`
  - Stores `Buttons `and `Action `in `ButtonMap`.

- `public bool eventOcurredFor(JoyButton button)`
  - Accesses `ButtonMap `after `JoyButton `is pressed for corresponding `Action`.
  - Param button: checks `ButtonMap` for `Action `corresponding to `JoyButton`.
  - If corresponding `Action `for `Button` is found, return true.
  - If `Action `for `Button` is not found, return false.
