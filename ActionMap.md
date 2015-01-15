# ActionMap

- Stores actions to specific button presses.

- `private std::vector<std::pair<Button, Action>> ButtonMap`
  - Stores pair of button to an action.
  - Buttons and actions stored by register.

- `public void associate(Button button, Action action)`
  - Stores `Buttons `and `Action `in `ButtonMap`.

- `public bool eventOcurredFor(Button button)`
  - Accesses `ButtonMap `after `Button `is pressed for corresponding `Action`.
  - Param Button: checks `ButtonMap `for `Action `corresponding to `Button`.
  - If corresponding `Action `for `Button `is found, return true.
  - If `Action `for `Button `is not found, return false.
