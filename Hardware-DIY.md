# IOIOFlux - Hardware
![IOIOFlux](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/ic_launcher.png)

This is not an in depth step-by-step DIY page... it's an outline intended for someone who is already adept at little DIY projects.  There should be enough information here to easily complete an IOIOFlux Capacitor.

** Table of Contents **

[TOC]

## Materials List
* [6"x4" PVC Electrical Junction Box](http://www.homedepot.com/p/Carlon-6-in-x-4-in-Junction-Box-E987RR/100404096)
* [6"x6" of MDF Chalk Board](http://www.homedepot.com/p/Unbranded-3-16-in-x-2-ft-x-4-ft-MDF-Black-Chalk-Board-151267/203408981)
* [A couple of feet of 1/2" OD clear hose](http://www.homedepot.com/p/Watts-1-2-in-x-100-ft-Clear-PVC-Tubing-RVIG/100176292)
* [IOIO Control Board v1 or v1.5](http://www.sparkfun.com/products/retired/10748) (Should work with an IOIO-OTG, but I have not tried it)
* [String of 9 or 10 12mm RGB LED Pixels](http://www.adafruit.com/product/738)
* [4 plastic shelf pegs](http://www.homedepot.com/p/Prime-Line-5-lb-1-4-in-Plastic-Shelf-Support-Pegs-8-Pack-U-10137/100575299)
* [6"x6" of clear Polycarbonate](http://www.homedepot.com/p/LEXAN-12-in-x-24-in-Clear-Polycarbonate-Sheet-GE-33/202038063)
* (optional) [USB Bluetooth Dongle](https://github.com/ytai/ioio/wiki/IOIO-Over-Bluetooth)
* [6-pin jumper wire](https://www.adafruit.com/products/206)


## Modify the Main Electrical Junction Box
I used a 6x6 pvc plastic junction box from Home Depot and modified it to fit the parts.
Start by cutting an access hole in the side at the back for the IOIO boards USB connection.
Then, using some plastic washers as standoffs, secure down the IOIO Board to the back of the junction box with sheet metal screws.

The hole in the top right back corner is where I ran my main power wire.  I happened to use an ATX power molex, hence the size of the hole.

Find the mid point, and drill 4 snug fitting holes to insert the plastic shelf pegs.  These pegs are what the black chalk board MDF will sit up against.

(optional) Drill a hole in the top left back where the optional flashing status indicator LED will go.  This is not necessary if you don't want to include it.

When you're done with the body of the Junciton Box, it should look like this.

![](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/ioio_mounted_in_box.jpg)
[View Full Size](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/ioio_mounted_in_box.jpg)


## Modify the Junciton Box Cover
I used a pneumatic body saw to cut the junction box cover and the clear plastic sheet.  Cut out a nice clean hole in the junction box cover.
The junction box cover has a small lip on the inside to help water-proof and secure it to the main box portion.
I used a rotary tool to sand down that lip.  This is needed so the clear sheet can fit nicely inside the cover.
Cut the clear lexan sheet to nicely fit inside the now modified box cover.

![](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/box_cover_with_plastic.jpg)
[View Full Size](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/box_cover_with_plastic.jpg) / [Alternate View](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/box_cover_plastic_cut.jpg)


## RGB LED Pixels
Cut the chalk board to snugly fit inside the junction box up snug against the plastic shelf pins.  Friction is all that keeps the board in place.
Measure and drill the 3 rows of 3 holes that make up each arm of the flashing flux capacitor lights.
I suggest you drill from the black side as it will minimize any chipping around the hole where the LED fits through.
Here is a bit of a trick with the hole positions, you can't just measure the middle point of the board and make a Y from there.
The pixels won't fit nice an evenly if you do this.  The center point of the Y is actually a little above center.

The board I have measured 5-7/8" x 5-7/8".  The center point of the Y is 2-1/2" down from the top.
This provided enough room for all 3 light arms to use a 1" spacing between the pixels.
Drill a hole 3/4" from the center point of the Y to the first pixel in each arm of lights.
From that first hole, space the remaining 1" apart.  Be sure to drill the hole such that the LED Pixel fits nicely.

** The direction of the pixels is important as well as the order.  The side of each LED Pixel has a small arrow to indicate the direction. **

![](https://learn.adafruit.com/system/assets/assets/000/001/022/medium640/led_pixels_flat-io.jpg?1396768168){width=100px height=100px}

![](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/rgb_leds_mounted_back_view.jpg)


The order the Pixels are put into the board are important.  Following the red 6-pin jumper plug at the left of the image, the
pixels are ordered 1-9. Pixels 1-3 are the bottom arm from the middle down.  Pixels 4-6 are the top left arm (from the back).
Pixels 7-9 are the top right arm.  There is one extra (10th) pixel at the top right of the screen.  This is the pixel I used at the
top of the junction box as an optional status pixel.  Again, this isn't needed, and if you leave it off, it won't affect the functionality.
I used a small dab of hot-glue to lock each pixel in place.

With a pair of side-cutters, trim the PVC hose to fit over top of the 3 arms of LED Pixels.  Cut small holes along one side just large enough to stretch
over the head of the Pixel.   I used a dab of hot-glue on the ends of the PVC to hold them snug in place.
![](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/rgb_leds_mounted_front_view.jpg)


## Power
Decide how you want to power your IOIOFlux.  I chose to wire into a near by 5v power supply I already had for another purpose.
The IOIO Board can handle between 5v and 15v of DC supply power.   I'd consider at least providing 500mA.
With only 9-10 LEDs to power, and the IOIO Board, that should be more than enough.

The wiring configuration I chose, used the +5v input pin on the IOIO Board to feed power to.  If you follow these instructions, you WILL need a 5v power supply.
If you connect 12v to the +5v pin, you will damage the IOIO Board. If you prefer to instead use another voltage, you'll need to connect it's (+)
to the VIN pin on the IOIO Board (other side of the board near pin #1).  Doing this will output +5v on the +5v pin on the IOIOBoard to power your RGB LED Pixels.

You could also power it with a small battery pack if you preferred.  Which ever suits your needs.

The USB connection to the IOIO Board can also be used to recharge your Android device.  A word of caution though, I've had difficulty getting it to charge my tablet.
I think it has something to do with how many amps of power my tablet tries to pull.   I seem to have no trouble charging most of my phones though.

## Wiring
** [See a Wiring Diagram Here](http://easyeda.com/file_view_IOIOFlux_TZz86iSQO.htm) **
The LEDs and IOIO bard are all powered and controlled from a single 6-pin jumper wire.
One end of the 6-pin jumper will be cut off and it's wires connected to power and the LED pixels.

The Pins on the IOIO Board that will be used are the (+5v, GND, GND, GND, 48, 47, 46, 45).

* +5v will power the board and the LED Pixels
* The 3 GND pins beside the +5v pin ground everything, thoguh I only use one of them.
* PIN 48 = SPI-MOSI (Master Out - Slave In)
* PIN 47 = SPI-CLOCK
* PIN 46 = SPI-MISO (Master In - Slave Out) - This pin is not actually connected to anything, though it's configured in the IOIOFlux Code.
* PIN 45 = Slave Select - This pin is also not connected to anything, but is configured in the IOIOFlux Code.

![](https://camo.githubusercontent.com/71e6812d1ca19109ebb893e684ddaa783c86eee0/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f2d644167645a705a6c636c492f546272457252336c434f492f4141414141414141546f4d2f65566e33575265535f70732f733539392f70696e732e6a7067)

The [6-pin jumper wire](https://www.adafruit.com/products/206) from ADAFruit has the following order of wire colors (Black/Brown/Red/Orange/Yellow/Green).
The IOIO Board pins will line with as follows:

 * +5v -> Black
 * GND -> Brown
 * GND -> Red (not used)
 * GND -> Orange (not used)
 * 48 -> Yellow
 * 47 -> Green

Cut one of the 6-pin plugs off of the jumper wire and strip the ends of the wire.


Referencing the [ADAFruit web site](https://learn.adafruit.com/12mm-led-pixels/wiring), the pixels wires are as follows:

* Pixel Red Wire = +5v            --> black wire on 6-pin connector (IOIO +5v)
* Pixel Blue Wire = Ground        --> brown wire on 6-pin connector (IOIO GND)
* Pixel Yellow Wire = Data (MOSI) --> yellow wire on 6-pin connector (IOIO Pin 48)
* Pixel Green Wire = Clock        --> green wire on 6-pin connector (IOIO Pin 47)

![](https://learn.adafruit.com/system/assets/assets/000/001/023/medium640/led_pixels_bullet-io.jpg?1396768174)



##Assemble it all

Now.. just button it all up.  Plug in the wires as you see here, power it up with your +5v.  When you power up the IOIO Board, you should see the red indicator LED on the IOIO light up.

![](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/ioio_mounted_and_wired.jpg)

![](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/flux_without_cover.jpg)

![](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/flux_finished.jpg)


Now, go to the [Google Play Store](https://play.google.com/store/apps/details?id=org.bitbucket.shaneapowell.ioioflux), and install the IOIOFlux application to control you new time manipulation device (aka Flux Capacitor).

[ ![Google Play](https://raw.githubusercontent.com/shaneapowell/IOIOFlux/master/wiki/img/google-play-button.jpg) ](https://play.google.com/store/apps/details?id=org.bitbucket.shaneapowell.ioioflux)

