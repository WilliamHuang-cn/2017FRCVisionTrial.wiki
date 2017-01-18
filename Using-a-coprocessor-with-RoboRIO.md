Running vision processing code is expensive. It takes up a considerable amount of processing power of the RoboRIO. Therefore, some teams come up with ways to work around this problem: using a co-processor to do vision processing.

# Communication between co-processor and RoboRIO

Communicating with the co-processor is mainly done through network, either by network tables or by sending TCP/UDP packages. These methods, however, has been found to have noticeable lagging. 

This section offers a way to allow RoboRIO communicating with the co-processor through RS-232 serial port. In this example, a Raspberrypi 2 model B with Raspberrian is used. For other co-processors, the set up should be similar. 

## Installing Python Serial Port Extension

Installing Python Serial Port Extension

## Wiring Raspberrypi and RoboRIO

Wiring Raspberrypi and RoboRIO

## Code running on Raspberrypi

Code running on Raspberrypi

## Code running on RoboRIO

Code running on RoboRIO