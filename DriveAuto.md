# DriveAuto
- This class will contain everything needed to move the robot without joystick input.
- `private const std::shared_ptr<Encoder> leftEncoder`
- `private const std::shared_ptr<Encoder> rightEncoder`
- `private const std::shared_ptr<Gyro> gyro`
- `private const std::unique_ptr<TwoMotorGroup> leftMotors`
- `private const std::unique_ptr<TwoMotorGroup> rightMotors`
- `public void move(float feet, float motorVelocity)`
- `public void axisTurn(float degrees)`
