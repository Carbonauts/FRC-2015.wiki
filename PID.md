# Overview

PID is a closed-loop control system in which a system knows a *setpoint* that it must reach by setting an *output* which is changed based on the system's *error*.  In the application of robotics, a PID controller may be used to maintain an exact speed, or to arrive at a precise position.  The speed or position that we want the system to achieve is the setpoint.  The output is a value that the PID controller generates in an attempt to change the state of the system.  The difference between the current state (e.g. speed or position) and the desired state of the system is the error.

## Understanding the PID Gains

A PID controller is composed of three mathematical components, **Proportional**, **Integral**, and **Derivative**.  Each of these components plays a unique role in guiding the system from its current state to the desired state (setpoint).  Gains are used to adjust how strongly each component affects the system.  Let's take a quick look at how each component affects the system and how adjusting the gains can make the system react.

* **Proportional:**  
The proportional component provides a linear relationship between the current state and the desired state.  This can easily be represented as `y=Px` where y is the P-generated output, P is the proportional gain, and x is the error (desired state - current state).

* **Integral:**
In a robotic system, mechanical systems have inertia other forces that resist the effort of motors.  Due to this, a purely Proportional based system often has a fault in which a small error fails to generate a large enough output to move the system.  The output of the Integral component records the error as it grows over time.  If the system is held away from the setpoint for a period of time, the integration of the error (desired state - current state) 