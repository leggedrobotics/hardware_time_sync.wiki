# Setup
This setup differs somewhat from the Point Grey example. One difference is the hardware as the Intel Realsense D400 series cameras must be triggered with a 1.8v 100us (50us depending on firmware) signal. This is an uncommon voltage for most microcontrollers so a logic shifter is required. Some have also had success using a simple voltage divider.

Another major difference is an important detail about the D400 series cameras. They cannot be externally triggered. Instead, the on board clock can be synchronized with an external pulse wave. The distinction is that if the external pulses are removed, the Realsense snaps back to it's own unsyncronized clock and continues to record images.

## Hardware
* Intel Realsense D435, although in theory the D415 would also work. Make sure to use **firmware v5.10.3** as newer versions appear to have different and much more strict electrical requirements for the pulse wave (see [this issue](https://github.com/IntelRealSense/librealsense/issues/2890)).
* Xsens [MTI 100 5th gen](https://www.xsens.com/products/mti-100-series/)
* Arduino Uno, although any microcontroller could be used as long as it has enough GPIOs.

## Software
** 