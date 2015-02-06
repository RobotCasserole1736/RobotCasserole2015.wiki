### Introduction ###
We tried to use the KOP gyro. Unfortunately, although accurate, there was a lot of lag between a change in angle and registering it in the RoboRio. In addition, the gyro could only read up to 250 deg/sec, which was a major limitation. As a result, we decided to use a more expensive gyro, the L3G4200D (https://www.sparkfun.com/products/10612). This gyro communicates over I2C, so we needed to develop a new API. Although libraries do exist, a more "homebrewed" approach was taken for learning and to make sure it performed exactly as needed.

### Background on I2C ###
For a brief primer on what "I2C" is, check out SparkFun's tutorial:
https://learn.sparkfun.com/tutorials/i2c

Also, reference the wikipedia page:
http://en.wikipedia.org/wiki/I%C2%B2C

## Cliffs-notes on what I2C Is ##

* I2C is a method of communicating between a processor and an auxilary device.
* This communication is accomplished by changing voltages on a bus of wires.
* Data is sent in "Serial" fashion (each 1/0 bit is sent one after another).
* Any I2C bus will have to consist of a Clock (SCL) line and a Data (SDA) line.
* There will also be power supply lines (Vcc and Gnd. Vcc = 3.3V for our gyro).
* All devices that are part of the I2C bus are either "Masters" or "Slaves".
* There is only one Master device. In our case, it is the RoboRio.
* There can be many Slave devices. In our case, the only Slave is the gyro.
* To "Control" either the Clock or Data lines is to apply a voltage to them.
* Only the Master will control the Clock line.
* The Master and Slaves take turns controlling the Data line.
* The Master can only communicate with one Slave at a time.
* To exchange data, the Master sends three things:
  * First, the device's 7-bit "Address"
  * Second, a single bit indicating "Read" or "Write"
  * Third, a memory address pointing to some location in the Slave's memory registers.
* All slaves sit idle until they hear their own address. 
  * At this point, they start listening to the next things on the bus.
* If the Master desires to Write to the Slave, the Master will put more 8-bit  packets onto the data bus. 
  * The slave will listen for these packets, and write them into its own memory registers at the specified locations.
* If the master desires to Read from the Slave, the Master will wait until the slave acknowledges that the registers are ready to produce data. 
  * Then, the master controls the Clock line, and the Slave writes data bits onto the Data line. 
  * The Master listens for these data bits and stores them.
* Although not technically required, the Slave device is almost always set up to act like a piece of RAM. The master reads from and writes to the RAM.
* You must look at the Datasheet of the slave chip in order to figure out what each register address in the slave device represents.
* The registers will usually represent things like configuration (eg, write "10001000 to enable the device and set its sample rate") or important data (eg, "the current rotational velocity in radians/sec")
* Our Gyro's datasheet can be found at: http://dlnmh9ip6v2uc.cloudfront.net/datasheets/Sensors/Gyros/3-Axis/CD00265057.pdf

***

**READ THE DATASHEET!!!! ALL OF IT!!!!! ALWAYS!!!!!1!!!!**

***
### Gyro Setup Details ###

## Gyro Address Setup ###

Our Gyro actually can have two addresses, you switch between them by applying Vcc or Gnd to the "SDO" pin on the gyro breakout board. This is so you could have two gyros on the same I2C line, and be able to talk to the independently. We assume SDO is grounded, which makes our I2C address

    private static final int I2C_ADDR = 0b01101000; 

## Auto Address Increment ##

When reading multiple bytes from the gyro, you have the option of causing the pointer into the gyro's memory registers to "auto-increment". This means that after each read, the pointer will be moved to point to the next register. This means that the communication can occur almost twice as fast. 

It is only useful when reading consecutive registers in a short period of time. Without auto-increment, you would have to send "mem_addr, read, next mem_addr, read, next mem_addr, read," etc... But with auto-increment, you can instead just send "mem_addr, read, read, read, read, ..." See? You get your reads faster!

## WHOAMI Register ###
