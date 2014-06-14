### Update Instructions  (~30m)
Update your FireREST to the [latest version](http://firepick1.github.io/firerest/cvtest.html):

##### Raspberry Pi (FireREST FireFUSE content)
1. `ssh pi@firepick`
1. `cd FireREST; git pull; sudo ./build`

##### Unix (FireREST static content)
1. `cd FireREST; git pull; sudo ./build`

### Release Notes

##### FireREST 0.7.3
You can now get and post properties.json for each CVE.
CVE properties provide dynamic reconfiguration of CVE parameters,
and you can now change reticle color, ROI, etc. on the fly.

To change the properties for a CVE:

1. Open the FireREST CV Test Page http://firepick:8080/firerest/cvtest.html
1. Click on the CVE wrench icon
1. Select properties.json
1. Click GET until you see the JSON properties 
1. Copy the current properties.json to the text area for POST.
1. Change your JSON
1. Click POST, which will be enabled if your JSON is valid


