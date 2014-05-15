Follow these instructions to install FireREST on your Raspberry Pi and turn it into a smart camera node. 

### OPTION 1. Build FireREST Demo (<5m)
Launch FireREST with demonstration images and data:

1. `git clone git://github.com/firepick1/FireREST ~/FireREST; cd FireREST`
1. `sudo ./build`
1. `node server/firerest.js`
1. Open a browser to view [http://localhost:8001](http://localhost:8001)

### OPTION 2. Build FireREST on a Raspberry Pi (<45m)
First set up your Raspberry Pi:

1. Raspberry Pi
1. Raspberry Pi Camera
1. [Pre-configure your Raspberry Pi](https://github.com/firepick1/FirePick/wiki/EPIB)

Now set up FireREST on your Raspberry Pi:

1. `ssh pi@firepick`
1. `cd FireREST`
1. `node server/firerest.js`
1. Open a browser to view [http://firepick:8001](http://firepick:8001)

> **NOTE:** FireREST requires the camera, which cannot be shared. Both _raspistill_ and _raspivid_ will fail with ENOSPC error as long as FireFUSE is mounted. 

### See Also
* [[Raspberry Pi Benchmarks]]