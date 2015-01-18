### Background ###

Generally, the simplest type of control system is of an open-loop design. Open-loop implies there is **no** feedback from the robot to its own control algorithm. The control algorithm can only command motor values; it has no knowledge of what the result of those commanded values was. We must rely _solely_ on the driver to provide proper inputs to achieve the desired motion.

![Open-Loop](http://i.imgur.com/rKFnafY.png)

This architecture will form the basis of our first control strategy.

### Open Loop Control Algorithm ###

We assume the following inputs are available to our control algorithm:

* X = driver desired side-to-side motion
  * Assume motion to the right is positive, motion to left is negative
* Y = driver desired forward or reverse motion
  * Assume forward is positive, reverse is negative
* Z = driver desired rotation
  * Assume clockwise rotation is positive, counterclockwise rotation is negative.

As per our [theoretical drivetrain model](https://github.com/RobotCasserole1736/RobotCasserole2015/wiki/Drivetrain-Theoretical-Model), we have three motor outputs to command (M1, M2, and M3)