# What is the scheduler?
The Twisted Scheduler is a program that compiles data from different sources: encoders, IMU, and MoCap. It aggregates the data at a frequency of 50HZ (samples every 20 ms), but can be changed depending on user preference. Overall, this scheduler was created in order to give the end-user access to the data inputs in a reliable and consistent manner. The data payload is updated at this given frequency, and can be supplied to other external programs or applications. 

# Main Programs
There are two scheduler programs we created, main-sensors.py and main-all.py.
## main-sensors.py
- samples the sensors and not the MoCap system
## main-all.py
- samples the sensors and the MoCap system
- pushes most recent payload to an external web server to show data in a basic form

# Web Server Example
main-all.py opens a web socket, to which it outputs the most recent position, acceleration, and velocity in HTML. To view while running, open a browser tab on any device and enter <Raspbery Pi's wlan IP>:<web socket port>

# Why Twisted?
In order to get reliable and consistent data, in which data pipelines are non-blocking, we opted to use Twisted instead of only Python. We use Twisted's LoopingCall function to simulate an almost multi-processing scenario. The sampling calls coupled with Twisted asynchronous nature allows us to sample data reliably and consistently. If one pipeline is blocking, Twisted will move on to sample the other components within the given time period instead of waiting on one component. 