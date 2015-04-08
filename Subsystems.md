# Overview

I'll give a brief description of the role of Subsystems in the FRC/WPILib API.  For any particular robot, a Subsystem represents a physical piece of the robot that needs controlling.  With the exception of Drive, a Subsystem will usually consist of one motor (really it can be more, but I like to use just one) and one or many sensors.  A Subsystem acts as a middleman between Commands and the physical components on the robot (i.e. the motors and sensors).  Inside of a Subsystem class, safety checks can be implemented (such as stopping at limit switches) as well as special controls such as PID.

## [Drive](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Drive.java)

The Drive subsystem utilizes 1829's CarbonCANTalon class for its motors in order to take advantage of the built-in ramps for smoother driving.  Originally, Drive was written to use four motors but was later cut down to two, though it is an easy transition to add or remove motors.  The Drive subsystem is really just a wrapper for its RobotDrive object that gives a hook into the Subsystem framework.  The CarbonCANTalons can be made to use PID feedback easily by configuring encoders to track either side of the drive train.  

## [Turret](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Turret.java)

The Turret subsystem controls the physical swiveling base on our 2015 bot.  The base is designed to start facing parallel with the drive base and swivel 90 degrees left to the pickup configuration.  There are limit switches at each position, parallel and perpendicular.  Most of the significant code in Turret is based on providing safety from overextending in either direction.

## [Elevator](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Elevator.java)

The Elevator was responsible for the vertical movement of our entire grab arm.  Some of the key features in this subsystem are the soft limits for the top and bottom of the elevator, as well as the use of motor ramps using CarbonTalon to provide a smooth acceleration that wouldn't jerk the arm around.  Also, the public set() method (which is available for commands to use) has a built-in top speed limiter based on a constant defined for the subsystem.  These limitations on the acceleration and top speed combined to give a very graceful movement which make it impossible for dangerous motion regardless of how erratic the driving command or input is.

## [Conveyer](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Conveyer.java)

The Conveyer represents the polycord slider on our robot's arm responsible for moving the containers into or out of the robot.  This is one of the simpler subsystems, as it simply consists of a set() method for driving the motor, without the need for any safety checks with limit switches or other sensors.  

## [Jaw](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Jaw.java)

The Jaw is a linearly-actuating appendage made for picking up and setting down containers.  The mechanical system on the robot does not have any safe hard stops, so limit switches are critical for making a reliable soft-stop system.  All safety precautions are implemented through the public set() method so that they are applied regardless of where the call comes from.  Additionally, the Jaw has two analog distance sensors, one for detecting how far extended or retracted it is at any point in time (though it is currently unused due to unreliability), and another for detecting how far away a container entering the Jaw is.

## [Feeder](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Feeder.java)

The Feeder has rollers that clamp against a container when the Jaw retracts and lifts it onto the arm.  The Feeder is much like the Conveyer in that it is not reliant on any safety switches since no mechanisms can have a critical failure based on improper movement.  The interface for controlling this subsystem from a command is the same as all other subsystems, a public set() method.