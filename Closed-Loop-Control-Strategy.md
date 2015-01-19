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

![img](http://www.sciweavers.org/tex2img.php?eq=%20%5Cint_a%5Eb%20x%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)


