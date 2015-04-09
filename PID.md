# Overview

PID is a closed-loop control system in which there is a *setpoint* that it must reach by setting an *output* which is changed based on the system's *error*.  In the application of robotics, a PID controller may be used to maintain an exact speed, or to arrive at a precise position.  The speed or position that we want the system to achieve is the setpoint.  The output is a value that the PID controller generates in an attempt to change the state of the system.  The difference between the current state (e.g. speed or position) and the desired state of the system is the error.

## Terminology

### **Gains**
PID gains control how strongly each component of PID affects the system.  The gains are discussed in further detail below.
### **Setpoint**
The Setpoint refers to the currently desired state that we wish for the system to achieve.  The setpoint can be dynamic or static depending on the application.  If PID is being used to control a speed-based drive system, then the setpoint may be continuously updated based on a joystick axis.  If the system is a position-based elevator, then the setpoint may represent a single position that the elevator needs to move to.
### **Output**
The Output of a PID control loop is a number calculated by the algorithm and is directly dependent on all other values present in the system: Gains, the Setpoint, and Error.  The output is essentially the "voice" of the PID controller, and must be used to command the system.  In a robotics application, the output is typically routed directly into a motor output which is responsible for the motion of the system.
### **Feedback**
In order for the PID controller to know it's current state, it must receive feedback from the system.  This feedback typically comes in the form of sensor readings
### **Error**

## Understanding the PID Gains

A PID controller is composed of three mathematical components, **Proportional**, **Integral**, and **Derivative**.  Each of these components plays a unique role in guiding the system from its current state to the desired state (setpoint).  Gains are used to adjust how strongly each component affects the system.  Let's take a quick look at how each component affects the system and how adjusting the gains can make the system react.

* **Proportional:**  
The proportional component provides a linear relationship between the current state and the desired state.  This can easily be represented as `y=Px` where y is the P-generated output, P is the proportional gain, and x is the error (desired state - current state).

* **Integral:**
In a robotic system, mechanical systems have inertia other forces that resist the effort of motors.  Due to this, purely Proportional based systems often have a fault in which small errors fail to generate large enough outputs to move the system.  The output of the Integral component records the error as it grows over time.  The longer that the system remains at a state that is not exactly the desired state, the larger the Integral output becomes.  The Integral Gain acts as a coefficient to the raw Integral output, and can be used to amplify or dampen the effect of the continuous error.

* **Derivative**
The Derivative component of PID brings stability to a system by resisting state change directed away from the setpoint.  If an external force (such as gravity on an elevator) would cause the system to move further from the desired setpoint rather than closer to it, Derivative will apply output to counter that effect.  Furthermore, if the system is moving toward the desired setpoint but Derivative detects that the rate of approach would cause the system to overshoot, then it applies a negative output to ease the system onto the setpoint.

A more detailed explanation of the advanced workings of PID can be found at [wikipedia] (http://en.wikipedia.org/wiki/PID_controller) or other sources.  Now let's look at the tools provided by the WPILib that we can use to implement PID in a robot application.

## PID Implementation in Code

### PIDController

A PIDController is an object that contains all of the active data surrounding the PID, including the gains, setpoint, and feedback/output interfaces (more on that soon).  Each PIDController has its own background thread that actively retrieves feedback, performs calculations based on error and gains, and pushes outputs.  When a PIDController is constructed, it must be given gains to use, as well as a PIDSource object and a PIDOutput object, both of which are described below.

### PIDSource

A PID source is an object that *implements* PIDSource.  A PIDSource is the portal through which the PIDController retrieves feedback regarding the system's current state.  Classes implementing PIDSource must provide a `double pidGet()` function.  By default, sensors in the WPILib all implement PIDSource and thus can be used when constructing a PIDController object.

### PIDOutput

A PID output is an object that *implements* PIDOutput.  Similarly to a PIDSource, a PIDOutput acts as a portal that the PIDController can use to push its most recent calculated output.  Classes implementing PIDOutput provide a `void pidWrite(double output)`, which then allows the PIDOutput object to perform appropriate actions.  By default, all SpeedController objects in WPILib (such as Jaguar, Talon, TalonSRX, Victor, etc.) implement PIDOutput and thus can be used when constructing a PIDController object.