*** Troubleshooting ***

[TOC]

# Unable to connect to my Tablet #
* I hate to admit it, but I've found that some Tablets just don't like talking to the IOIOFlux over USB.  I believe it's related to the amount of power the tablet needs over the USB cable.  Fiddling with the power output of the IOIOFlux "can" help, but sometimes, it's a lost cause.  I've found that connecting to your IOIOFlux over Bluetooth is by far the most reliable, and easiest to setup.  Other than Bluetooth, you might have little other choice than to instead use a Phone.  

# Common Connection Tricks #
* Sometimes the USB or Bluetooth mode on the IOIOFlux gets stuck if it's been powered on for a long time without being connected to an Android device.  Try powering down, and back up your IOIOFlux.
* Try reconnecting your USB cable.
* Not enough power supplied by the IOIOFlux over the USB Cable to keep your Android Device Connected. [Adjusting the USB Power of your IOIOFlux](https://github.com/ytai/ioio/wiki/Power-Supply)

# Unable to connect to IOIOFlux over USB (Open Accessory) #
There are 2 types of USB connections that can be made to the IOIOFlux.  One uses the Android Debug Bridge (ADB), the other uses Androids "Open Connection".  Unless you are an Android developer or hacker, it is very unlikely you have enabled ADB on your device. 
* MTP must be turned on.  
> Home -> Settings -> Storage -> (3-dot menu) -> USB Connection  -> Enable MTP
* I keep getting over-and-over again the same connection dialog box "Open IOIOFlux when this USB accessory is connected?".  This is caused when the usb connection to your Android is not reliable.  Most of the time, I've found this is caused by the Android device pulling too much power out of the USB cable from the IOIOFlux.  

# Unable to connect to IOIOFlux over Bluetooth #
* IOIOFlux pairing code is "4545".

# Unable to connect to IOIOFlux over USB/ADB #
While connecting to your IOIOFlux over ADB works fine, it's recommended that you instead use the "Open Accessory" method.  
* You must have ADB over USB enabled.
> Home -> Settings -> Developer Options -> Enable ADB over USB
* MTP must be turned off.  
> Home -> Settings -> Storage -> (3-dot menu) -> USB Connection  -> Disable MTP
