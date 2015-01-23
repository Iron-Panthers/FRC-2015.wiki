# RobotLocation
- This class manages all of the sensors of the robot in order to give us an accurate idea of where the robot is relative to the field.

- `private const std::shared_ptr<Gyro> gyro`
- `private const std::shared_ptr<Encoder> left, right`
- `private std::pair<float, float> pos`
- `private float direction`
  - Stores the direction as an angle from 0 - 360 degrees.
- `public RobotLocation()`
  - Calls the default constructor of `Gyro`, `Encoder`, and `std::pair<float, float>`.
- `public void update()`
  - Aggregates the data from the `Gyro `and `Encoder `to update `pos `and `direction`.