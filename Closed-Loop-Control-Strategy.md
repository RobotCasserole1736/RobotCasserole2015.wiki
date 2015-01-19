### Background ###
Closed loop control allows the robot to control itself, responding to external influence without requiring driver input. In the context of the 2015 robot, closed loop control will be used to maintain the robot at a given pose angle (orientation of robot with respect to the field). 

A standard PID controller will be used to correct for errors between the desired robot pose angle (from driver input) and the actual pose angle (from gyro sensor).

### PID Control Theory ###
A PID controller is a flexible algorithm which, after proper tuning, converts an error between an actual and desired measurement to a control effort which will correct for that error. A properly tuned PID can quickly correct for sudden changes in the error, as well as small errors that exist in steady-state.

PID stands for Proportional, Integral, Derivative controller. Its output is computed by taking the sum of three terms:

* The error in the current loop
  * AKA "Proportional"
* The change in the error from the last loop to the current loop
  * AKA "Derivative" 
* The sum of all previous error values in each loop
  * AKA "Integral"

Each term is scaled by a constant (P, I, and D). These three constants are the tuning "knobs" that the developer uses to match the controller to the physical system (the robot).

![PID diagram](http://www.mstarlabs.com/docs/graphics/pid_fi03.gif)

In the context of the 2015 robot, the inputs and outputs are as follows:

* Setpoint = Desired Pose Angle
  * Determined from driver input
* Feedback = Actual Pose Angle
  * Determined from Gyro sensor
* Control = Amount of angle correctional effort required to eliminate the angle error
  * Will have to be mapped to motor values to achieve proper rotation

### Robot-Centric Control Derivation ###

To properly leverage PID control, a more general derivation of the mapping from driver input and sensor input to motor outputs is required.

Be sure to review the [drivetrain model](https://github.com/RobotCasserole1736/RobotCasserole2015/wiki/Drivetrain-Theoretical-Model) for information on the robot physical configuration.



We star by positioning an axis over the robot, and define all angles according to this axis:

![robot axis](http://i.imgur.com/16n7fwH.jpg)

We then define variables as follows:

* M1-M3 = Controllable motor outputs
* ![alpha](http://www.sciweavers.org/tex2img.php?eq=%5Calpha&bc=White&fc=Black&im=gif&fs=12&ff=arev&edit=0) = Actual angle from the robot 0 degree line to some line parallel with the field centerline.
  * Derived from gyro sensor
* ![theta](http://www.sciweavers.org/tex2img.php?eq=%5Ctheta%0A&bc=White&fc=Black&im=gif&fs=12&ff=arev&edit=0) = desired angle from the robot 0 degree axis to some line parallel with the field centerline. 
  * Derived from adding up all previous and current values of the driver's right joystick, and multiplying by some constant to control maximum rotation rate.
* ![phi](http://www.sciweavers.org/tex2img.php?eq=%5Cphi%0A&bc=White&fc=Black&im=gif&fs=12&ff=arev&edit=0) = Desired angle of travel with respect to the robot's reference axis
  * Derived from driver's left joystick angle
* ![v](http://www.sciweavers.org/tex2img.php?eq=v%0A&bc=White&fc=Black&im=gif&fs=12&ff=arev&edit=0) = Desired robot speed
  * Derived from how far the driver's left joystick is pushed away from the center position (in any direction)



