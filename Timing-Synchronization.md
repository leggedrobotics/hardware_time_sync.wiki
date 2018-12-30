What this guide covers is the process for correcting timestamps from multiple sensor measurements. Some sensors pocess the ability to timestamp their measurements directly. However, the sensors' clocks will drift with respect to each other as well as to the PC's clock. Many sensors don't even have this ability and timestamping must be done on the PC. This means delays from capturing the measurement and data transfer affect the timestamp. 

The goal is to correct the timestamp to be as close as possible to the instant in time the measurement was taken. There are a couple important points to make note of:

* Multiple sensors do not necessarily make their measurements at the same time.
* We assume a sensor measurement can be triggered by an external signal.
* While the timstamp will be correct, there will be an increase in delay of arrival of a measurement.