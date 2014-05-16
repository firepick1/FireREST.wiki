Follow these instructions to install FireREST on your Raspberry Pi and turn it into a smart camera node. For best results, start with a blank SD card and dedicate that card to FireREST only. FireREST installation on an existing Raspberry Pi SD card with other software is not supported.

### Prerequisites
1. Raspberry Pi
1. Raspberry Pi Camera
1. An 80MB/s SD card (for best performance)
1. [Pre-configure your Raspberry Pi](https://github.com/firepick1/FirePick/wiki/EPIB)

### Build FireREST (<45m)
FireREST has many components (e.g., OpenCV, FireSight, FireFUSE, FirePiCam, etc.) which will be installed and even built on your Raspberry Pi. This process will take some time. In the future, we will provide SD card images to expedite installation.

From your main computer:

1. `ssh pi@firepick`
1. `git clone git://github.com/firepick1/FireREST; cd FireREST`
1. `sudo ./build`
1. `node server/firerest.js`
1. Open a browser to view [http://firepick:8001](http://firepick:8001)

> **NOTE:** FireREST requires the camera, which cannot be shared. Both _raspistill_ and _raspivid_ will fail with ENOSPC error as long as FireFUSE is mounted. 

### See Also
* [[Raspberry Pi Benchmarks]]