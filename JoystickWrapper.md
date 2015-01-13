# JoystickWrapper

- This class will wrap the `Joystick `class given by WPILib. It solves the button bouncing, toggling, and holding down.

- `private Joystick joystick;`
  - This stores the `Joystick `object. This is the only place where the `Joystick `object will be accessible.

- `private std::array<Button> joyButtons;`
  - This stores an array of `Buttons`. This object will indirectly store the states of each button.
  - Array indices directly correspond with the `GetRawButton(buttonIndex)` scheme for referencing the buttons.
    - i.e. `joyButtons[Trigger] == joystick.GetRawButton(1)`


- `public void pollJoystick()`
  - Will be called every frame by `EventRelay`
  - Preconditions: none
  - Post conditions: changes `joyButtons `array
  - Checks through all `GetRawButton(buttonIndex)`
    - Compares each previous Button state to its current boolean status.
    - If previous down, presssed, up == false AND current boolean == true, then down = true

- `public const std::array <Button>& get States()`
  - Preconditions: `joyButtons `completely initialized
  - Post conditions: `joyButtons `not modified
  - Return: `joyButtons `array

- `public JoystickWrapper()`
  - Initialize the `joyButtons `array with all `Buttons `having the default state (down, pressed, up = false).
