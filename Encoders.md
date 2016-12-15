
##Hardware
Our PiCar uses two quadrature encoders to calculate position and velocity.
- 400 pulses per revolution
- 1 K pull-up resistors

**add the product information**

##Software
Implemented using code that hrvoje shared on the raspberry pi website as a foundation. [Link to forum](https://www.raspberrypi.org/forums/viewtopic.php?f=37&t=140250)

###IMU Object Class
The encoder program uses rotary interrupts to count the incremental rotations for the position. Whenever it senses an interrupt, it increments the count. 
In the sample() method, the encoders test for:
- position (m)
- velocity (m/s)

###Testing in main_sensors.py or main_all.py
The encoders are connected to these GPIO pins and instantiated as objects: 
- Right encoder pins: 19, 26
- Left encoder pins: 6, 13

They are sampled at a specified frequency.

Code written and tested by: 
Reese Frerichs and Kristen Koyanagi