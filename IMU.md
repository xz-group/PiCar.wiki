# What is an IMU?
An inertial measurement unit (IMU) is an electronic device that measures and reports an object's specific force (G), angular rate, and magnetic field surrounding the object, using a combination of accelerometers, gyroscopes, and magnetometers.

## Hardware 
For our project, we used the 9DOF Sensor Stick IMU which utilizes the LSM9DS1 motion-sensing chip and houses a 3-axis accelerometer, 3-axis gyroscope, 3-axis magnetometer, and temperature reader. We have provided a datasheet for the LSM9DS1 in our repository as well as an object class for the IMU that is used in our car system.
![](https://cdn.sparkfun.com//assets/parts/1/1/6/3/3/13944-01.jpg)


[Link to IMU product](https://www.sparkfun.com/products/13944)

## Software
We utilized an existing API, the BerryIMU repository, and modified it for our specific IMU LSM9DS1 chip. The IMU object that we created can measure acceleration (x,y,z), angular rate (x,y,z), magnetic field (x,y,z), and temperature (Celsius). It imports a file that houses all of the data registers from the chip, called LSM9DS1.py. 

In our actual car system, we ended up only sampling for [**Maggie can you add more stuff here**]



### Code modified and tested by:
Kristen Koyanagi and Meizhi Wang