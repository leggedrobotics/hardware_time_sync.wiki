# Scope
What this guide covers is the process for correcting timestamps from multiple sensor measurements. Some sensors pocess the ability to timestamp their measurements directly. However, the sensors' clocks will drift with respect to each other. Many sensors don't even have this ability and timestamping must be done on the PC.

The goal is to correct the timestamps for all sensors to be with respect to the same clock. Additionally we want the timestamps to be as close as possible to the instant in time the measurement was taken. There are a couple important points to make note of:

* Multiple sensors do not necessarily record their measurements at the same time.
* We assume a sensor measurement can be triggered by an external signal.
* While the timstamp will be correct, there will be an increase in delay of arrival of a measurement.

# General Hardware Setup
We treat all sensors in the same way: triggering them externally from a microcontroller.


file:///home/raab/Downloads/general_hardware_setup.pdf


# Evaluation
## Kalibr

## Rovio
According to experiments from ASL within **2ms** delay there is no improvement in tracking for Rovio. Within **5ms** general movement is fine for fast motions can cause divergence.

