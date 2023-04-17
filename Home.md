
![image](https://user-images.githubusercontent.com/71940725/230475580-5629ceb4-1d52-4ee5-91ab-38a32c23f51e.png) Garden Defender
===============

Description
===========

Protect your garden from unwanted animals with the garden defender. The garden defender is a robotic water pellet gun that deters unwanted animals by shooting at them with a water pellet. The robotic gun will continuously scan your garden with a webcam. With the combination of computer vision and a deep learning algorithm “YOLO”, the garden defender can detect and distinguish between a “friendly” and “unwanted guest” before shooting a water pellet.

Details
-------

In most cases, a fence or a garden wall is not enough to prevent unwanted animals visiting your garden. This is particular true for gardeners who like to grow vegetables. Animals such rats and birds might see your vegetables as free food. Or your neighborhood’s cat might have taken a liking to your lawn as its personal toilet.

One solution to deter these “unwanted guest” is by shooting at them with a water gel pellet. The garden defender has a webcam that continuously scans your garden. When an “unwanted guest is detected”, the garden defender with aim and shoot.

Features
--------

*   Detect unwanted guests: OpenCV and a deep learning algorithm “YOLO” was used for object detection.
    

*   Aim and shoot: When an unwanted guest is detected will aim and shoot
    

*   Garden surveillance - large field of view: Robot will continuously move web cam left and right to maximize the field of view when an unwanted guest not detected.
    

Build
=====

Components
----------

#### Parts List

<html>
<body>
<!--StartFragment--><br class="Apple-interchange-newline">

Optional | Name | Cost | Amount | Total | Link
-- | -- | -- | -- | -- | --
Required | RPI 4 | 80 | 1 | 80 |  
Required | PCA9685 Servo Driver | 8 | 1 | 8 | https://www.amazon.co.uk/PCA9685-Channel-12-Bit-Driver-Arduino/dp/B06XSFFXQY/ref=sr_1_3?keywords=PCA9685&qid=1673873856&sr=8-3
Required | LDX-227 Servos | 21 | 2 | 42 | https://www.amazon.co.uk/LewanSoul-LDX-227-Standard-Digital-Bearing/dp/B077TXLWZS/ref=sr_1_9?crid=28R7WR7KWFNEU&keywords=servo+gimbal&qid=1673873683&sprefix=servo+gimbal%2Caps%2C155&sr=8-9
Required | Gel Blaster | 40 | 1 | 40 | https://www.amazon.co.uk/Blaster-Electric-Automatic-Shooter-Silencer/dp/B0BL47MN8N/ref=sr_1_5?crid=2KREQJQNG61CA&keywords=pellet+gun&qid=1673874194&sprefix=pellet+gun%2Caps%2C169&sr=8-5
Optional | Primer Black | 10.79 | 1 | 10.79 | https://www.amazon.co.uk/dp/B08NF7PCHR?psc=1&ref=ppx_yo2ov_dt_b_product_details
Optional | Paint Silver | 6.89 | 1 | 6.89 | https://www.amazon.co.uk/dp/B09GB6QCYN?psc=1&ref=ppx_yo2ov_dt_b_product_details
Required | Hex Flat Head Bolt Metric | 6.99 | 1 | 6.99 | https://www.amazon.co.uk/dp/B097B6KPXB?psc=1&ref=ppx_yo2ov_dt_b_product_details
Required | PLA Filament | 18.04 | 1 | 18.04 | https://www.amazon.co.uk/dp/B07TMKGGS3?psc=1&ref=ppx_yo2ov_dt_b_product_details
Required | USB Webcam | 14.99 | 1 | 14.99 | https://www.amazon.co.uk/dp/B0891YNFQT?psc=1&ref=ppx_yo2ov_dt_b_product_details
Required | Relay breakout | 4.99 | 1 | 4.99 | https://www.amazon.co.uk/dp/B07GXC4FGP?psc=1&ref=ppx_yo2ov_dt_b_product_details
Required | Screw kit | 13.59 | 1 | 13.59 | https://www.amazon.co.uk/Hexagon-Countersunk-Washers-Assortment-Fastener/dp/B09BJKWLBG/ref=sr_1_19?keywords=allen+screws+set&sr=8-19
Required | Threaded inserts | 7.49 | 1 | 7.49 | https://www.amazon.co.uk/Embedment-Assortment-Threaded-Printing-Specifications/dp/B09QLSYV2N/ref=sr_1_6?keywords=threaded+inserts&sr=8-6
Required | Bearing 6905-2RS | 3.99 | 1 | 3.99 | https://www.amazon.co.uk/dp/B08H27MLNM?psc=1&ref=ppx_yo2ov_dt_b_product_details
Optional | Led ring 38mm | 8.99 | 1 | 8.99 | https://www.amazon.co.uk/dp/B07TZK9DNT?psc=1&ref=ppx_yo2ov_dt_b_product_details

<!--EndFragment-->
</body>
</html>

Tools
-----

1.  3D printer

2.  Tweezers

3.  Soldering Iron

4.  Glue for plastic parts

5.  Phillips screwdrivers

6.  Hex key set (Millimetric)

7.  Sandpaper

Build and assembly
------------------

1.- 3D print STL files.

2.- Using the soldering iron insert the threaded inserts into the plastic parts. They must be flush.

3.- Build blaster: Insert Neopixel led rings with their cables on blaster cases, and route the cables.

4.- Add the servos cable and route it inside the blaster case.

5.- Place the camera and blaster inside de blaster case. Double check that the cables are routed correctly.

6.- Align the camera cable and close the blaster case. Optionally, you can add cord protector wire loom.

7.- Add x7 M3 screws using a hex key M2.5.

8.- Paint plastic parts. Optionally, first, use a primer.

9.- Add x4 feet into the main base and secure them with x4 M5 screws using a Hex key M4.

10.- Add the switch into the main base and secure it with x2 M2 screws using a Phillips screwdriver.

11.- Add the servos driver into the main base and secure it with x2 M2 screws using a Phillips screwdriver.

12.- Add the relay modules into the main base and secure it with x2 M2 screws using a Phillips screwdriver.

13.- Add the Raspberry pi into the main base and secure it with x2 M2 screws using a Phillips screwdriver.

14.- Connect the servos cable.

15.- Add one of the two servos into the main base and secure it with x4 M2 screws using a Phillips screwdriver.

16.- Press fit the bearing into the cover.

17.- Snap the cover into the main base and secure it with x2 M4 screws using a Hex key M3.

18.- Add the second servo into the link and secure it with x5 M2 screws using a Phillips screwdriver.

19.- Press fit the link into the bearing and secure it with an M3 screw using a Hex key M2.5.

20.- Add the servo’s base into the blaster and secure it with x4 M2 screws using a Phillips screwdriver.

21.- Press fit the magazine base into the blaster.

22.- Press fit the lights diffusers into the blaster (both sides).

23.- Connect the servo’s cable.

24.- Add the blaster into the assembly and secure it with x8 M2 screws using a Phillips screwdriver.

25.- Finally, add the magazine to the blaster.

Connection Diagram
------------------
![image](https://user-images.githubusercontent.com/71940725/230476380-5034512b-4c62-4647-8463-a26a12c68a19.png)


3D Models
---------

Go to the GitHub and download the 3D Files in the “Mechanical Design/STL Files” Folder

https://github.com/Ernestoflores27/Garden\_Defender

or download them from Printables:

[

Printables

![](https://www.printables.com/assets/favicons/favicon-32x32.png)https://www.printables.com/model/439424-garden-defender



](https://www.printables.com/model/439424-garden-defender)

Drivers setup
=============

**Required packages:**

*   Raspberry Pi OS (previously called Raspbian): [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)

*   Cmake: [https://cmake.org/download/](https://cmake.org/download/)

*   Pigpio: [https://kalitut.com/control-gpio-pigpiod-commands/](https://kalitut.com/control-gpio-pigpiod-commands/)

*   PCA9685: [https://www.adafruit.com/product/815](https://www.adafruit.com/product/815)

*   OpenCV for C++ with DNN support: [https://opencv.org/](https://opencv.org/)

**Installing Raspberry Pi OS:**

1.  Download package.

2.  Install Raspberry Pi OS on your PC.

3.  Insert SD card into your PC.

4.  Open Raspberry Pi Imager.

5.  In Operating system select: Raspberry Pi OS (32-bit)

6.  In Storage select your SD card.

7.  Select setting and add your WIFI name (SSID) and password.

8.  Finally, click on Write.

**Installing Cmake on RPI:**

1.-Open terminal.

2.-Installation:

    cd
    sudo apt-get install cmake

3.-Verification:

    cmake --version

**Installing Pigpio on RPI:**

1.-Open terminal.

2.-Installation:

    cd
    sudo apt-get install pigpio

3.- Verification:

    pigpio --version

**Installing PCA9685 on RPI:**

1.Follow the installation as shown here: [https://github.com/vanvught/rpidmx512/tree/master/lib-pca9685](https://github.com/vanvught/rpidmx512/tree/master/lib-pca9685)

**Installing OpenCV on RPI:**

1.-Open terminal

2.-Download:

    wget https://github.com/sol-prog/raspberry-pi-opencv/releases/download/opencv4rpi2.1/opencv-4.1.0-armhf.tar.bz2

3.-Extract:

    tar xvf opencv-4.1.0-armhf.tar.bz2

4.-Move folder:

    sudo mv opencv-4.1.0 /opt

5.-Remove folder:

    rm opencv-4.1.0-armhf.tar.bz2

6.-Install requisites:

    sudo apt install libtiff-dev zlib1g-dev
    sudo apt install libjpeg-dev libpng-dev
    sudo apt install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
    sudo apt-get install libxvidcore-dev libx264-dev

7.-Add OpenCV to the system library path:

    cd ~
    echo 'export LD_LIBRARY_PATH=/opt/opencv-4.1.0/lib:$LD_LIBRARY_PATH' >> .bashrc. .bashrc

8.-Clone config file:
```bash
cd ~
echo 'export LD_LIBRARY_PATH=/opt/opencv-4.1.0/lib:$LD_LIBRARY_PATH' >> .bashrc. .bashrc
```

Clone this repo using 
```bash
git clone https://github.com/Ernestoflores27/Garden_Defender.git
```
Build using cmake
```bash
cd Garden_Defender
make
```

# Run
```bash
sudo Garden_Defender/build/garden_defender
```


Code
====

Go to the GitHub:

https://github.com/Ernestoflores27/Garden_Defender

Also, you can see the documentation in the following link: [https://ernestoflores27.github.io/Garden\_Defender/html/index.html](https://ernestoflores27.github.io/Garden_Defender/html/index.html)

GUI
===

Garden Defender has two different modes that can be switched in the GUI pressing Q:

*   Manual mode: You can use the arrow keys to move the Garden Defender and the space key to shoot.
*   Automatic mode: It will be surveilling, once it detects, it will auto aim and shoot.
   

Project management
==================

*   In the first meeting everyone presented their skills, previous experience, and based on the available resources, we created roles for everyone:

At the same time, everyone had the opportunity to learn from others and participate in the development of the whole project. Each member was essential and we are more than satisficed of what we could achieve as a team.

*   We created a One Drive folder to kick off the project and for the files that were not necessary to add to GitHub:

*   We had weekly meetings to discuss tasks, track progress, present issues and bugs, and celebrate achievements during the week. When needed, we had more than one meeting per week. We created minutes to track activities.

*   Using GitHub was essential for our collaboration.

Marketing
=========

We decided to call our project “Garden Defender” since our project purpose is to protect your garden from unwanted visitors.

For the logo, we decided to use a gnome because it is the perfect representation of our project. The gnome is attributed to protecting your garden. We also 3D printed the logo character, and mounted it into our turret.

Our project has presence in social media and many people has shown interest in a tutorial to build our open source project. Even, one of our TikTok videos reached almost 3000 views.

Our strategy was to use TikTok as our main social media an direct the audience to our different channels. We continuously uploaded content about the project development and we used Facebook and Instagram stories to show our progress.

Our team
============
Maël Dorne 2806329D
Ernesto Flores 2659823F
Ming Jiao Wang 2834505W

Social media
============

*   Facebook: [https://www.facebook.com/profile.php?id=100089644931372](https://www.facebook.com/profile.php?id=100089644931372)

*   Instagram: [https://instagram.com/gardendefender\_info?igshid=YmMyMTA2M2Y=](https://instagram.com/gardendefender_info?igshid=YmMyMTA2M2Y=)

*   YouTube: [https://www.youtube.com/@gardendefender](https://www.youtube.com/@gardendefender)

*   Twitter:

[https://twitter.com/garden\_defender](https://twitter.com/garden_defender)

*   TikTok:
    
    [https://www.tiktok.com/@gardendefenderinfo](https://www.tiktok.com/@gardendefenderinfo)
    

License
=======

    MIT License
    
    Copyright (c) 2023 Ernestoflores27
    
    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:
    
    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.
    
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.