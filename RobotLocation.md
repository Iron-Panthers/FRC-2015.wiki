# RobotLocation
- This class manages all of the sensors of the robot in order to give us an accurate idea of where the robot is relative to the field.

- `private const std::unique_ptr<Gyro> gyro`
- `private const std::unique_ptr<Encoder> left, right`
- `private std::pair<float, float> pos`
- `private float direction`
  - Stores the direction as an angle from 0 - 360 degrees.
- `private static RobotLocation instance`
- `private RobotLocation()`
  - Calls the default constructor of `Gyro`, `Encoder`, and `std::pair<float, float>`.
- `public const RobotLocation& get()`
- `public void update()`
  - Aggregates the data from the `Gyro `and `Encoder `to update `pos `and `direction`.
- `public std::pair<float, float> getPosition() const`
  - return: pos