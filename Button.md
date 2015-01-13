# Button

- This class has two similar but symbolically different purposes:
  - To represent the real state of a button on the joystick.
  - To represent a potential state of a button on the joystick.
  - TODO add an example explaining differences.

- `public bool down`
  - True at the instant a joystick button is pressed.
  - False at all other times.

- `public bool pressed`
  - True when a joystick button is pressed for more than one instant.
  - False at all other times.

- `public bool up`
  - True at the instant a joystick button has been released.
  - False at all other times.

- `private ButtonNames name`
  - Stores the enumerated name of what this `Button `represents.

- `public inline bool operator==(const Button& left, const Button& right)`
  - Compares two `Button `states.
  - This function would usually be used to compare a real state of a `Button `with a potential state of a `Button`.

- `public Button(ButtonNames name)`
  - Sets down, pressed, and up to false and copies name to `this->name`.
  - Param name: The name for what this `Button `will represent.

- `public Button(bool wouldBeDown, bool wouldBePressed, bool wouldBeUp, ButtonNames name)`
  - Should only be used to represent _potential _states of a `Button`.
  - Param `wouldBeDown`, `wouldBePressed`, `wouldBeUp`: describes what state of `Button `this instance of `Button `should satisfy
  - Copy all parameters to their respective members.

