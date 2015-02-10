### FULL DISCLOSURE ###

To write this API, I went to [someone else's github](https://gist.github.com/tech2077/c4ba2d344bdfcddd48d2/download#) to download a file which _strongly_ influenced how this api was written.

# LIDAR Introduction #

LIDAR is a technology. There exists a [wikipedia page](http://en.wikipedia.org/wiki/Lidar) about LIDAR.

In a teeny tiny nutshell, LIDAR works by sending out some light, and measuring how long it takes for light to come back. Any light will do, but using a laser allows you to precisely target objects.

Different types of LIDAR use different methods of measuring the delay between sending light and getting it back. Light travels at like the speed of light, so it's really fast. Very interesting methods get used for figuring out the "time of flight" of the pulse.

Good news everyone! We paid $$$ to some engineers to do that work for us! We just get a nice little I2C communication interface where we can read an *EXTREMELY* precise distance, and the LIDAR unit does the "interesting" work for us.

We will use the LIDAR as a simple distance sensor, looking at the distance to a single point in front of us. Presumably, it will measure the distance to a tote. This will augment information acquired from the camera.

# I2C Communication #

For an excessively laborious explanation of I2C, please read [this](https://github.com/RobotCasserole1736/RobotCasserole2015/wiki/I2C-Gyro-API#background-on-i2c)