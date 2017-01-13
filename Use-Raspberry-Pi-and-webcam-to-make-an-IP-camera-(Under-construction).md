Since GRIP does not support USB webcam, we can utilize Raspberry Pi to stream images to RoboRIO, turning it into a self-made IP camera. This method is written based on [this page](https://github.com/WPIRoboticsProjects/GRIP/wiki/Running-GRIP-on-a-Raspberry-Pi-2).

# Setting up the Raspberry Pi

## Installing mjpg-streamer

>[This fork](https://github.com/jacksonliam/mjpg-streamer) of mjpg streamer does everything we need. It can stream USB input or Raspberry Pi camera input (or both) on any port with many different configurations. The Pi will need to be connected to the internet in order to install these programs.

*     Install git `$ sudo apt-get install git`
*     Install cmake `$ sudo apt-get install cmake`
*     Install libjpeg8-dev `$ sudo apt-get install libjpeg8-dev`
*     Create your vision directory `$ mkdir ~/vision`
*     Navigate to your vision directory `$ cd ~/vision`

## Using mjpg-streamer with a USB Camera

* Plug in the camera
* Verify which device it is by running is `/dev/` before and after plugging it in. It should be the device which appears after plugging it in, most likely `/dev/video0`, or possibly a higher number if it isn't the only camera device
* Run mjpg-streamer `LD_LIBRARY_PATH=/usr/local/lib  mjpg_streamer -i "input_file.so -f /tmp/stream -existing" -o "output_http.so -w www -p 8080"` This should start streaming your USB camera at `http://<pi-address>:8080/?action=stream` which is able to be viewed by entering that URL into a browser. You should also be able to view the stream with the Simple Camera widget in Smart Dashboard, as well as an IP camera source in GRIP. Input settings (settings after -i) can be modified to stream in different frame rates and resolutions. Output settings (settings after -o) can be modified to stream it over different ports.