# What is MoCap

Motion capture system set up in Humberto Gonzalez's dynamics lab -- consists of 16 infrared cameras from [Optitrack](http://optitrack.com/products/motive/), which can track fluorescent marker positions within the lab space. Interfaces with 'Motive' software, where rigid body tracking and recording configurations can be modified.

In this Pi Car project, Motive is used to obtain position measurements of the car at any given time in the lab. Frames of data are then streamed to a distributive server program (running on the same PC), which broadcasts the data to any listening Raspberry Pis. This is a central (MoCap PC) -> peripheral (Pi) setup performed over a WiFi connection.

# Tools and languages used
**PC-side**:
* Windows 7 Professional OS
* Motive 1.6
* NatNet SDK 2.8.0
* Microsoft Visual Studio 2010 (C++10)

**Raspberry Pi**:
* Raspbian Jessie OS

**Both**:
* Python 2.7.11 (or 2.7.12)
* Twisted-Python 16.6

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

### Future Work


## Extraction client (C++, NatNetSDK)

The C++ extraction client makes use of the company-provided NatNet API to read in MoCap frames from Motive, whose cameras run with Windows drivers. You can find the application within the Visual Studio project under "PiCar\ Program/MoCap/Motive/Samples/MotiveClient2/MotiveClient2.cpp". Note the includes and DLLs in the Motive base directory, as they are needed to compile and run the program.

Concretely, the extraction client performs the following functions:
* Declares, instantiates a NatNetClient object that handles the connection to the Motive streaming server. Callback functions for interpreting packet data are appended to this object.
* Sets up an 'export server' using [Microsoft Winsock](https://msdn.microsoft.com/en-us/library/windows/desktop/ms738545(v=vs.85).aspx). Application waits until the server distribution program (discussed later) connects via localhost. **
* Receives Motive's FrameOfMocapData structs contained within UDP packets, and extracts relevant data (xyz coordinates, quaternions) for rigid bodies only. This data is then stored in a smaller, custom payload struct. **
* When payload struct is filled (37 bytes) with position and timestamp, Winsock 'send' function is called to immediately pass payload into server distribution program. **
* Actively listens for user-supplied keyboard interrupts (e.g. quit).

This program was based upon the SampleClient program contained within the [NatNet API download](http://optitrack.com/downloads/developer-tools.html#natnet-sdk). The bullet points ending in '**' denote significant modifications made to the original sample. Consult the [API guide](https://optitrack.com/public/documents/natnet-api-user-guide-2.10.0.pdf) for details on custom objects and callbacks, but note that both of the above URLs pertain to a more recent version of NatNet SDK.

### Future Work
**Handling multiple Pi Cars**

 