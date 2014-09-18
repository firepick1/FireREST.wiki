Follow these instructions to install FireREST on your Raspberry Pi and turn it into a smart camera node. For best results, start with a blank SD card and dedicate that card to FireREST only. FireREST installation on an existing Raspberry Pi SD card with other software is not supported.

### Prerequisites
We recommend that you use two SD cards, one for a standard Raspberry Pi image, and one for FireREST. This will help you diagnose any hardware problems you may have. It will also give you experience installing a Raspberry Pi image:

1. Raspberry Pi
1. Raspberry Pi Camera
1. Two SD cards (30MB/s or faster for best performance)
1. On the first SD card, install the [standard Raspberry Pi image](http://elinux.org/RPi_Easy_SD_Card_Setup).
1. [Test the camera](http://www.raspberrypi.org/wp-content/uploads/2013/07/RaspiCam-Documentation.pdf)

At this point, you have working hardware and are ready to install 
FireREST on the second SD card, choosing one of the options below.

### OPTION 1. FireREST Quick Installation (~10m)
For a quick installation, download, unzip and install a pre-built FireREST Raspberry Pi image on an SD card in 
place of the standard Raspberry Pi image: 

* [FireREST sd-image-070614.gz](https://drive.google.com/file/d/0Bxwx5FQhk4CvWGk5QzJ2QVZQbUE/edit?usp=sharing)

Your newly installed SD image is named `firepick` instead of `raspberrypi`.
Login and complete your Raspberry Pi installation:

1. `ssh pi@firepick` password is _raspberry_ but you should change it
1. `cd FireREST; node server/firerest.js`
1. Open a browser to view [http://firepick:8080](http://firepick:8080). 

Once you've verified that FireREST works, go ahead and customize your Raspberry Pi:

1. `sudo raspi-config`
1. **Expand Filesystem** `Yes`
1. **Change User Password** _change your password or allow the world to hack your home!_
1. **Advanced Options|Hostname** `firepick`
1. **Internationalisation Options | Change Locale** _choose a UTF-8 locale such as en_US.UTF-8_
1. **Internationalisation Options | Change Timezone** _where you live_
1. **Enable Camera** `Yes`
1. **Overclock** `Turbo` _If your RPi freezes intermittently, choose a lower speed or [add a heat sink](http://www.amazon.com/s/?ie=UTF8&keywords=raspberry+pi+heatsink&tag=googhydr-20&index=aps&hvadid=19545147444&hvpos=1t1&hvexid=&hvnetw=g&hvrand=4750683557984902252&hvpone=&hvptwo=&hvqmt=e&hvdev=c&ref=pd_sl_1zakvwnp1y_e)_
1. **Advanced Options|Memory Split** `16` _Provide more RAM for compiler, etc._
1. **Would you like to reboot now?** `Yes`

Once you have installed a FireREST image, you can [update it periodically](Raspberry-Pi-Update):

### OPTION 2. FireREST Custom Installation (~60m)
For a custom installation equivalent to OPTION 1, start with a standard Raspberry Pi:

1. [Pre-configure your Raspberry Pi](https://github.com/firepick1/FirePick/wiki/EPIB)

Now install and build FireREST components (e.g., OpenCV, FireSight, FireFUSE, FirePiCam, jannson, etc.).
This process will take some time, but gives you more control over how things fit together.

From your main computer:

1. `ssh pi@firepick`
1. `git clone git://github.com/firepick1/FireREST; cd FireREST`
1. `./tinypi`
1. `. ./build`
1. `fire/web -s`
1. Open a browser to view [http://firepick:8080](http://firepick:8080)

For best performance, be sure to defragment the Linux partition after you customize your FireREST installation.
This will squeeze all the unchanging files together for efficient SD access.
For example, you can use [gparted](http://gparted.org/) to shrink the Linux partition to its minimum size. 
After you minimize the partition, go ahead and Expand the Filesystem (see above) to use the entire SD card for
normal write operations. Defragmenting your SD card can increase FireREST performance by 3x or more.

Once you have installed a FireREST image, you can [upgrade it periodically](Upgrade-FireREST):

### Read Me
Your FireREST installation behaves differently than a standard Raspberry Pi:

* FireREST requires the camera, which cannot be shared. Both _raspistill_ and _raspivid_ will fail with ENOSPC error as long as FireFUSE is mounted. 
#### Troubleshooting

#### I can't ssh to firepick
Your local network should detect your Raspberry Pi as `firepick` when it boots up. Things to try:

1. Verify that SD card is fully inserted 
1. Attach monitor and keyboard to your Raspberry Pi and use
[ifconfig](http://en.wikipedia.org/wiki/Ifconfig) to determine the IP address of your Raspberry Pi, 
1. Reboot your router and it may wake up and see your Raspberry Pi

#### How do I turn off firerest web server?
When you type `node FireREST/server/firerest.js`, you launch the FireREST web server and you command prompt 
is no longer available as long as the web server is running. 
If you want to kill the web server:

* `CTRL-C`

If you want to interrupt the web server temporarily:

* `CTRL-Z` to pause the web server and see the command prompt
* `fg` to resume the web server or 
* `kill %1` to kill the paused web server or
* `bg` to resume the web server in the background

### See Also
* [[Raspberry Pi Benchmarks]]
* [[Upgrade-FireREST]]
