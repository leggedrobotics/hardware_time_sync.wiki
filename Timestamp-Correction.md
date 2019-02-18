# Scope
What this guide covers is the process for correcting timestamps from multiple sensor measurements. Some sensors pocess the ability to timestamp their measurements directly. However, the sensors' clocks will drift with respect to each other. Many sensors don't even have this ability and timestamping must be done on the PC.

The goal is to correct the timestamps for all sensors to be with respect to the same clock. Additionally we want the timestamps to be as close as possible to the instant in time the measurement was taken. There are a couple important points to make note of:

* Multiple sensors do not necessarily record their measurements at the same time.
* We assume ever sensor can be triggered by an external signal. The Intel Realsense D400 is an exception.
* While the timestamp will be correct, there will be an increase in delay of arrival of a measurement.

# General Hardware Setup
We treat all sensors in the same way: triggering them externally from a microcontroller. Once triggered, the sensor send its measurement along to the PC.

![general_hardware_setup](/figures/general_hardware_setup.pdf)
# General Software

# Additional Notes

## Nodelets and message passing
It is generally recommended that all sensor drivers and the timestamp correction node be created as nodelets. This is because nodelets pass messages by reference rather than copying. This greatly speeds up timestamp correction for data such as images.

## Global shutter and rolling shutter cameras
