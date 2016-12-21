# What is an IMU?
An inertial measurement unit (IMU) is an electronic device that measures and reports an object's specific force (G), angular rate, and magnetic field surrounding the object, using a combination of accelerometers, gyroscopes, and magnetometers. For our project, we used the 9DOF Sensor Stick IMU which utilizes the LSM9DS1 motion-sensing chip and houses a 3-axis accelerometer, 3-axis gyroscope, 3-axis magnetometer, and temperature reader. We have provided a datasheet for the LSM9DS1 in our repository as well as an object class for the IMU that is used in our car system.

## Hardware 
Users need to solder four male headers or four wires to the sensor stick, and the other end of the wires are connected to the Raspberry Pi via I2C by physically connecting to the 3.3V, Ground, SDA, and SCL pins.

To enable to IMU for I2C connections, please follow this guide. [Adafruit Guide](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c)

![](https://cdn.sparkfun.com//assets/parts/1/1/6/3/3/13944-01.jpg)


[Link to IMU product](https://www.sparkfun.com/products/13944)


## Software
We utilized an existing API, the BerryIMU repository, and modified it completely for our specific IMU LSM9DS1 chip. [Link to BerryIMU](https://github.com/mwilliams03/BerryIMU) 

The IMU object that we created can measure:
- acceleration (x,y,z)
- angular rate (x,y,z)
- magnetic field (x,y,z)
- temperature (Celsius)

It imports a file that houses all of the data registers from the chip, called LSM9DS1.py. 
We also included separate python code to read accelerometer, gyroscope, magnetometer, and thermometer, and users may change the sensor's modes as needed. For more information, please check [imu modes](https://github.com/hgonzale/PiCar/blob/master/docs/imu/imu%20modes) and [imu datasheet](https://github.com/hgonzale/PiCar/blob/master/docs/datasheets/LSM9DS1_Datasheet.pdf).

In our actual car system, we ended up only sampling for acceleration in y axis, yaw rate, and temperature. Using the raw data, we did some simple calculation such as converting acceleration to velocity and converting angular rate to turning angle. Note that we also used the encoder velocity to initialize V0 which is used to calculate the imu velocity. [IMU.py](https://github.com/hgonzale/PiCar/blob/master/PiCar%20Program/IMU.py)

##How to test:
Please download the LSM9DS1.py along with the python code for specific sensor, and run the sensor's code in python module.
1. Hook up the IMU to Ground, 3.3V, and I2C bus (SDA and SCL).
2. Enable Raspberry Pi for I2C connections (See guide above for instructions). 
3. Check I2C connections. In the console, type **i2c-detect -y 1**. Make sure there are two buses connected. 
4. Run the main_sensors.py or main_all.py programs to test the IMU for the acceleration in y axis, yaw rate, and temperature readings. 
5. Check the imu-simul-results.txt file for the IMU data samples. 

##Credits
### Code modified and tested by:
Kristen Koyanagi and Meizhi Wang