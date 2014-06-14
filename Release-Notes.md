### Update Instructions (Raspberry Pi) 
SSH to your FirePick Raspberry Pi, get the latest and build.

1. `ssh pi@firepick`
1. `cd FireREST`
1. `git pull`
1. `sudo ./build`

On a minor version change (e.g., 0.6 -> 0.7), this will take about 30m,
since dependent FireSight and FireFUSE modules will be rebuilt as well.

### Update Instructions (Unix)
On Unix you can also launch and test a static FireREST service:

1. `cd FireREST`
1. `git pull`
1. `sudo ./build`

##### FireREST 0.7.3
You can now get and post properties.json for each CVE.
CVE properties provide dynamic reconfiguration of CVE parameters,
and you can now change reticle color, ROI, etc. on the fly.

http://firepick1.github.io/firerest/cvtest.html

To change the properties for a CVE:

1. Open the FireREST CV Test Page http://firepick:8080/firerest/cvtest.html
1. Click on the CVE wrench icon
1. Select properties.json
1. Click GET until you see the JSON properties 
1. Copy the current properties.json to the text area for POST.
1. Change your JSON
1. Click POST, which will be enabled if your JSON is valid


