### Theory of operation ###
The 2015 robot is equipped with five drive wheels. All drive wheels are "omni" wheels, similar to [these](http://www.andymark.com/product-p/am-0094.htm)

![omni wheel](http://www.vexrobotics.com/media/catalog/product/cache/11/image/296x/5e06319eda06f020e43594a9c230972d/2/1/217-2584-950x950.jpg)

These wheels can be modeled as devices which can provide a force parallel to their rotational direction, but offer no resistance to motion in a perpendicular direction. 

Furthermore, for all control strategies it is assumed the wheels do not slip relative to the ground.

From the below image, it can be seen that wheels A, C, D, and E will provide force enabling forward and backward motion, while wheel B can provide a force causing side-to-side motion.

![DriveTrain](https://github.com/RobotCasserole1736/RobotCasserole2015/blob/master/RobotCasserole2015/RobotCasserole2015/src/designdocs/pics/2015DriveTrain1.png)

Since wheel sets (A, D) and (C, E) are tied together to a single gearbox, we will assume a simpler model of the drivetrain, wherein each wheel group exerts a point force at some location relative to the robot's center of mass. The magnitude of each force is assumed to be proportional to the motor command set in software.

![RobotFBD](http://i.imgur.com/CJ0DDhM.jpg)

As seen here, 