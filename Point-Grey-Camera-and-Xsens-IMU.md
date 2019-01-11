# Setup
In this setup a Point Grey camera measurements are synched with an Xsens MTI IMU. The basic principle is that both sensors can be externally triggered my a microcontroller.

## Hardware
* Point Grey [Chameleon 3](https://www.ptgrey.com/chameleon3-usb3-vision-cameras). In theory you could also use a [Blackfly S](https://www.ptgrey.com/blackfly-s-usb3-vision-cameras). The important constraint is that the camera uses a **global shutter** and not a rolling shutter.
* Xsens [MTI 100 5th gen](https://www.xsens.com/products/mti-100-series/)
* Arduino Uno, although any microcontroller could be used as long as it has enough GPIOs and uses 3.3v logic or greater. In this setup the Uno uses 5v logic which is good enough for both sensors.

## Software
Create a catkin workspace with the following packages:
* Point Grey [ROS driver](git@github.com:raabuchanan/flir_camera_driver.git): this is a fork of the official driver but with options to enable external triggering through the launch file. 