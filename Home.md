# FRC 2015 Wiki
> Tom Cargill, "The first 90% of the code accounts for the first 90% of the development time. The remaining 10% of the code accounts for the other 90% of the development time."

This wiki contains detailed documentation about the behavior of classes and descriptions of expected behaviors for member functions and variables.

### Overall robot
* [[Robot notes and specifications]]
* [[Robot : public IterativeRobot]]

### Joystick event system
These set of classes will make it easier to maintain joystick controlled logic during the teleop phase of the game. The design takes much inspiration from game programming patterns.
* [[Action]]
* [[JoyButton]]
* [[JoystickWrapper]]
* [[ActionMap]]
* [[EventRelay]]

### Autonomous drive system
This set of classes provides easy interfaces for controlling the subsystems of the robot without joystick input.
* [[DriveAuto]]
* [[TwoMotorGroup]]

### Autonomous decision making systems
This set of classes is where the autonomous instructions go.
* [[Autonomous]]
* [[GoalOrientedAuto]]
* [[Goal]]

### Sensor and information systems
This set of classes puts our robot into context of the real world, as well as logs important information for us to view post match.
* [[RobotLocation]]
* [[Vision]]
* [[Logger]]

### Robot subsystem control
This set of classes comprise the separate modular functions of the robot.

### Robot Electronics
This lists the parts needed for the robot. 
* [[6 Sims]]
* [[2 Minisims]]
* [[8 Motors]]
* [[Driving]]
    ** Gear Shifting
* [[Tote Lift]] 
    * Two motors and their encoders
    ## Piston(s)
* [[Container Lift]]
    - Piston