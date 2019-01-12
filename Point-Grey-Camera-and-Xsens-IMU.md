# Setup
In this setup a Point Grey camera measurements are synched with an Xsens MTI IMU. The basic principle is that both sensors can be externally triggered my a microcontroller.

## Hardware
* Point Grey [Chameleon 3](https://www.ptgrey.com/chameleon3-usb3-vision-cameras). In theory you could also use a [Blackfly S](https://www.ptgrey.com/blackfly-s-usb3-vision-cameras). The important constraint is that the camera uses a **global shutter** and not a rolling shutter.
* Xsens [MTI 100 5th gen](https://www.xsens.com/products/mti-100-series/)
* Arduino Uno, although any microcontroller could be used as long as it has enough GPIOs and uses 3.3v logic or greater. In this setup the Uno uses 5v logic which is good enough for both sensors.

## Software
Create a catkin workspace with the following packages:
* Point Grey [ROS driver](https://github.com/raabuchanan/flir_camera_driver): this is a fork of the official driver but with options to enable external triggering through the launch file. You will also need to install the official Spinnaker SDK.
* Xsens SDK and Xsens ROS driver. The versions we used are currently closed source but the only feature needed is to enable SyncIn. This will make the IMU only record a measurement when is receives a trigger.
* Message correction software. Our package is closed source but you can read about how it works [here](https://github.com/leggedrobotics/hardware_time_sync/wiki/Timing-Synchronization). 