# What is MoCap

Motion capture system set up in Humberto Gonzalez's dynamics lab -- consists of 16 infrared cameras from [Optitrack](http://optitrack.com/products/motive/), which can track fluorescent marker positions within the lab space. Interfaces with 'Motive' software, where rigid body tracking and recording configurations can be modified.

In this Pi Car project, Motive is used to obtain position measurements of the car at any given time in the lab. Frames of data are then streamed to a distributive server program (running on the same PC), which broadcasts the data to any listening Raspberry Pis. This is a central (MoCap PC) -> peripheral (Pi) setup performed over a WiFi connection.

# How it works
## Motive
The cameras are linked to a desktop PC in the lab, running on Windows 7 Professional. To run the actual [software application](http://optitrack.com/software/) that interfaces with the cameras, a valid Optitrack USB hardware key must be plugged in prior to opening.

Once the cameras are online and a new project is opened, several configurations must be performed to set up a data streaming session. It is assumed that you have the following tools available: a marker wand, a calibration square, and individual infrared marker bearings.

Please refer to the [Optitrack documentation wiki](http://wiki.optitrack.com/index.php?title=OptiTrack_Documentation_Wiki) for a guide to working in Motive. The following key actions are most relevant:
* [Camera calibration](http://wiki.optitrack.com/index.php?title=Calibration): for initial setup
* [Rigid body tracking](http://wiki.optitrack.com/index.php?title=Rigid_Body_Tracking): for appending infrared markers to the Pi Car and tracking them as one, cohesive 'rigid body'
* [Data streaming](http://wiki.optitrack.com/index.php?title=Data_Streaming): for enabling position frame streaming on the Motive server

Note that you do not have to start 'recording' at any point in running Motive. Instead, by enabling Optitrack Engine data streaming (under View > Data Streaming), UDP packets containing MoCap frames are automatically sent over a multicast connection. 
![data streaming pane](http://wiki.optitrack.com/index.php?title=File:Stream_StreamingPane.png)

When running a data stream, ensure that:

**(1) The multicast IP address is 239.255.42.99**. This IP is what is used in the extraction program further down the pipeline.

**(2) You have defined at least one rigid body in Motive**, as that is what the extraction program selectively filters for.

## Extraction client (C++, NatNetSDK)

