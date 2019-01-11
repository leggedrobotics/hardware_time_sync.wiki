# Setup
In this setup a Point Grey camera measurements are synched with an Xsens MTI IMU. The basic principle is that both sensors can be externally triggered my a microcontroller. At t

## Hardware
* Point Grey [Chameleon 3](https://www.ptgrey.com/chameleon3-usb3-vision-cameras). In theory you could also use a [Blackfly S](https://www.ptgrey.com/blackfly-s-usb3-vision-cameras). The important constraint is that the camera uses a **global shutter** and not a rolling shutter.
* 