# ThreeMotorGroup : SpeedController

- This class groups three motor controllers together.
- Robot has three motors on each side, with this class we transform this into practically only two motors for drive.

- `private Talon one, two, three`
  - Stores three motors in those objects.

- `public ThreeMotorGroup (int portOne, int portTwo, int portThree)`
  - Constructs this class with the PWM channels of each motor controller.

- `public void Set(float speed)`
  - Precondition: `speed `≥ -1.0f && `speed `≤ 1.0f
  - Passes the speed argument to each of the three motor controllers.

- `public float Get()`
  - Averages the speed of the motor controllers and returns the average.

- `public void Disable()`
  - Calls `SpeedContoller::Disable()` on `one`, `two` and `three`.