Running vision processing code is expensive. It takes up a considerable amount of processing power of the RoboRIO. Therefore, some teams come up with ways to work around this problem: using a co-processor to do vision processing.

An example project with demonstration code could be found [here](https://github.com/WilliamHuang-cn/2017FRCSerialCommunicationTest).

# Communication between co-processor and RoboRIO

Communicating with the co-processor is mainly done through network, either by network tables or by sending TCP/UDP packages. These methods, however, has been found to have noticeable lagging. 

This section offers a way to allow RoboRIO communicating with the co-processor through RS-232 serial port. In this example, a Raspberrypi with Raspberrian is used, and library installation is done on Mac OSX. For other co-processors and operation system, the set up should be similar. 

## Installing Python Serial Port Extension

Python Serial Port Extension, aka. pyserial, enables python code to access the serial port on Raspberrypi.

### Install pyserial from pip

It is assumed that you already have the latest pip installed.

Run the following code in the console:

`$ sudo pip install pyserial`

### Install pyserial from release

You could the latest pyserial release from [here](https://github.com/pyserial/pyserial).

After you download the code, decompress the .zip file. In a console, change directory the decompressed folder:

`$ cd <yourdir>/pyserial-3.2.1`

Then run the following in the console:

`$ sudo python setup.py install`

## Wiring Raspberrypi and RoboRIO

To physically connect Raspberrypi and RoboRIO, you need to wire the following three pairs of pins on the two devices:

* Ground pin (in this case, pin 6) on Raspberrypi to Ground pin on RoboRIO
* UART-TXD pin (in this case, pin 8) on Raspberrypi to UART-RXD pin on RoboRIO MXP
* UART-RXD pin (in this case, pin 10) on Raspberrypi to UART-TXD pin on RoboRIO MXP

**Please notice that RXD pins are wired to TXD pins instead of other RXD pins, and vice versa.**

There are also RXD, TXD, and ground pins in the RS232 port of the RoboRIO. However, the RS232 port is used for console output for RoboRIO, and may not be available when running the robot code. 

## Code running on RoboRIO

### Setting up a serial port

You should be able to use the SerialPort class from WPILib. You should be able to create the instance by calling constructor `SerialPort(final int baudRate, Port port)`. The port should be set to `SerialPort.Port.kMXP`, and `baudRate` should be consistent with that set on the Raspberrypi. 

### Reading data from the serial port

Use method `public byte[] read(final int count)` to read a fixed number of bytes, and use method `toString()` to turn the bytes into a string.

## Code running on Raspberrypi

### Disable serial getty

Before writing and running code on the Raspberrypi, you should disable the getty function on Raspberrypi which interferes with the Serial port. 

**Note: Doing this is a bit different on Pi2 from Pi3. Detailed explanation could be found [here](https://github.com/WilliamHuang-cn/2017FRCSerialCommunicationTest).**

### Using pyserial

In your python code running on Raspberrypi, import the serial library:

`import serial`

To create an instance of serial port, use the following:

`ser = serial.Serial('/dev/ttyAMA0')`

Use `ser.open()` to open the serial port, and use `ser.write(MyData)` to transmit data to RoboRIO. Do not forget to use `ser.close()` to close the serial port after you finish transmitting. 

