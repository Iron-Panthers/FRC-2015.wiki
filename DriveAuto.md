# DriveAuto
- This class will contain everything needed to move the robot without joystick input.
- `private const std::unique_ptr<TwoMotorGroup> leftMotors`
- `private const std::unique_ptr<TwoMotorGroup> rightMotors`
- `private DriveAuto()`
- `public const static DriveAuto* get()`
- `private static DriveAuto* instance`
- `public void move(float feet, float motorVelocity)`
- `public void axisTurn(float degrees)`
