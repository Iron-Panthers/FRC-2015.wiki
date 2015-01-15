# Logger(Singleton)

- Logs all button presses, actions, time when occurred.
- Outputs logs to a .txt file.

- `public static Logger *get()`
  - Returns instance of log.

- `private void log(message)`
  - Outputs the message to a .txt file.

- `private static Logger instance`

- `private Timer timer`
  - Timer from WPILib `Timer`.
  - Time of when action occurred.

- `public RobotLocation loc`
  - Used for logging where action occurred.

- `private std::string fileName`
  - File that logs get outputted to.