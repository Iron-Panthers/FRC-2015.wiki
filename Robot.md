# Robot
- `private EventRelay relay`
- `private Autonomous auto`
- `public Robot()`
  - This constructor will initialize the above members of the class, as well as initialize and pass to those classes objects that are shared in common, i.e. motors, encoders, gyro, camera.
- `private void mapJoystick()`
  - This function accesses the `ActionMap` in `relay` and initializes `Action`s that correspond with `Button`s.
  - Should be called from the constructor.