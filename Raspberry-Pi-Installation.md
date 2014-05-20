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

### OPTION 1. FireREST Quick Installation (~15m)
For a quick installation:

1. Unzip and install the prebuilt
[FireREST Raspberry Pi image](https://drive.google.com/file/d/0Bxwx5FQhk4CvYXFMUG84WXN3dGM/edit?usp=sharing)
1. `ssh pi@raspberrypi`
1. `sudo raspi-config`
1. **Expand Filesystem** `Yes`
1. **Change User Password** change your password or allow the world to hack your home!
1. **Advanced Options|Hostname** `firepick`
1. **Would you like to reboot now?** `Yes`

Now launch the FireREST web service and test it:

1. `ssh pi@firepick`
1. `cd FireREST; node server/firerest.js`
1. Open a browser to view [http://firepick:8001](http://firepick:8001)

### OPTION 2. FireREST Custom Installation (~60m)
For a custom installation, start with a standard Raspberry Pi:

1. [Pre-configure your Raspberry Pi](https://github.com/firepick1/FirePick/wiki/EPIB)

Now install and build FireREST components (e.g., OpenCV, FireSight, FireFUSE, FirePiCam, jannson, etc.).
This process will take some time, but gives you more control over how things fit together.

From your main computer:

1. `ssh pi@firepick`
1. `git clone git://github.com/firepick1/FireREST; cd FireREST`
1. `time sudo ./build`
1. `node server/firerest.js`
1. Open a browser to view [http://firepick:8001](http://firepick:8001)

For best performance, be sure to defragment the Linux partition after you customize your FireREST installation.
This will squeeze all the unchanging files together for efficient SD access.
For example, you can use [gparted](http://gparted.org/) to shrink the Linux partition to its minimum size. 
After you minimize the partition, go ahead and Expand the Filesystem (see above) to use the entire SD card for
normal write operations. Defragmenting your SD card can increase FireREST performance by 3x or more.

### Read Me
Your FireREST installation behaves differently than a standard Raspberry Pi:

* FireREST requires the camera, which cannot be shared. Both _raspistill_ and _raspivid_ will fail with ENOSPC error as long as FireFUSE is mounted. 

### See Also
* [[Raspberry Pi Benchmarks]]
