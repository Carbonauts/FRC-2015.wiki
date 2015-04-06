# Overview

I'll give a brief description of the role of Subsystems in the FRC/WPILib API.  For any particular robot, a Subsystem represents a physical piece of the robot that needs controlling.  Usually, a Subsystem will consist of one motor (really it can be more, but I like to use just one) and one or many sensors.  A Subsystem acts as a middleman between your Commands and the physical components on the robot (i.e. the motors and sensors).  Inside of a Subsystem class, safety checks can be implemented (such as stopping at limit switches) as well as special controls such as PID.

## [Drive](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Drive.java)

