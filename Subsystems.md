# Overview

I'll give a brief description of the role of Subsystems in the FRC/WPILib API.  For any particular robot, a Subsystem represents a physical piece of the robot that needs controlling.  Usually, a Subsystem will consist of one motor (really it can be more, but I like to use just one) and one or many sensors.  A Subsystem acts as a middleman between your Commands and the physical components on the robot (i.e. the motors and sensors).  Inside of a Subsystem class, safety checks can be implemented (such as stopping at limit switches) as well as special controls such as PID.

## [Drive](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Drive.java)

The Drive subsystem utilizes 1829's CarbonCANTalon class for its motors in order to take advantage of the built-in ramps for smoother driving.  Originally, Drive was written to use four motors but was later cut down to two, though it is an easy transition either way.  The Drive subsystem is really just a wrapper for its RobotDrive object that gives a hook into the Subsystem framework.  The CarbonCANTalons can be made to use PID feedback easily by configuring encoders to track either side of the drive train.  

## [Turret](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Turret.java)

The Turret subsystem controls the physical swiveling base on our 2015 bot.  The base is designed to start facing parallel with the drive base and swivel 90 degrees left to the pickup configuration.  There are limit switches at each position, parallel and perpendicular.  Most of the significant code in Turret is based on providing safety from overextending in either direction.

## [Elevator](https://github.com/Carbonauts/FRC-2015/blob/master/src/org/usfirst/frc/team1829/robot/subsystems/Elevator.java)

The Elevator 