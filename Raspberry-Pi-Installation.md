Follow these instructions to install FireREST on your Raspberry Pi and turn it into a smart camera node. 

### Prerequisites
1. Raspberry Pi
1. Raspberry Pi Camera
1. [Pre-configure your Raspberry Pi](https://github.com/firepick1/FirePick/wiki/EPIB)

> **NOTE:** FireREST requires the camera. Both _raspistill_ and _raspivid_ will fail with ENOSPC error as long as FireFUSE is mounted. 

### OPTION 1. Build FireREST (<45m)
If you want to tinker with FireREST software, you'll need to build it:

1. `git clone git://github.com/firepick1/FireREST ~/FireREST; cd FireREST`
1. `sudo ./build`

To test FireREST on a Raspberry Pi with FireFUSE:

1. SSH to your Raspberry Pi
1. `cd FireREST`
1. `node server/firerest.js`
1. Open a browser to view http://firepick:8001/

To test FireREST on any Linux computer:

1. `cd FireREST`
1. `node server/firerest.js`
1. Open a browser to view http://localhost:8001/

### See Also
* [[Raspberry Pi Benchmarks]]
