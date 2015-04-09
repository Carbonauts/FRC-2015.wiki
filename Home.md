# Welcome to the FRC-2015 wiki!  
While reading the code from this project, keep in mind that a lot of the code is pulled from our team's standard library [CarbonLibrary] (https://github.com/Carbonauts/CarbonLibrary), in which we placed some useful additions to the WPILib classes, notably CarbonTalon and CarbonCANTalon for motor ramping.

## Table of Contents by Package  

[Robot](https://github.com/Carbonauts/FRC-2015/wiki/Robot)  
[Subsystem](https://github.com/Carbonauts/FRC-2015/wiki/Subsystems)  
[Command](https://github.com/Carbonauts/FRC-2015/tree/master/src/org/usfirst/frc/team1829/robot/command)  
[Util](https://github.com/Carbonauts/FRC-2015/tree/master/src/org/usfirst/frc/team1829/robot/util)

## SmartDashboard Setup

In conjunction with the Driver Station, the Java SmartDashboard can be used to display subsystem statuses, states, variables, etc.  Values are published from within the robot code using a String key system (i.e. SmartDashboard.putNumber("drive_encoder", 4.00))  The first time a value is published under a certain key, the SmartDashboard automatically creates an indicator of a corresponding type for it named after the key.  Afterwards, each write to the SmartDashboard with the same key name will simply update the value in the existing indicator.  Depending on type, the appearance of the indicators can be changed.  After customizing and configuring indicators, the layout of the SmartDashboard can be saved in an xml file, called by default "SmartDashboardConfiguration.xml".  The configuration file for this project is located in the project home folder, and can be loaded into the SmartDashboard program using File > Open > SmartDashboardConfiguration.xml.