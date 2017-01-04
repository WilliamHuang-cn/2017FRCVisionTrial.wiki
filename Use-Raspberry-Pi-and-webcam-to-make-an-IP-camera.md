# Use Raspberry Pi and webcam to make an IP camera (Under construction)
Since GRIP does not support USB webcam, we can utilize Raspberry Pi to stream images to RoboRIO, turning it into a self-made IP camera. Original method is contained in [this page](https://github.com/WPIRoboticsProjects/GRIP/wiki/Running-GRIP-on-a-Raspberry-Pi-2).

## Setting up the Raspberry Pi

### Installing mjpg-streamer

>[This fork](https://github.com/jacksonliam/mjpg-streamer) of mjpg streamer does everything we need. It can stream USB input or Raspberry Pi camera input (or both) on any port with many different configurations. The Pi will need to be connected to the internet in order to install these programs.

*     Install git `$ sudo apt-get install git`
*     Install cmake `$ sudo apt-get install cmake`
*     Install libjpeg8-dev `$ sudo apt-get install libjpeg8-dev`
*     Create your vision directory `$ mkdir ~/vision`
*     Navigate to your vision directory `$ cd ~/vision`
*     Clone mjpg-streamer `$ git clone https://github.com/jacksonliam/mjpg-streamer.git`
*     Navigate to subdirectory `$ cd ~/vision/mjpg-streamer/mjpg-streamer-experimental`
*     Build mpjg-streamer `$ make clean all`
*     Install mpjg-streamer `$ sudo make install`