### Synopsis

`. ./build` _note that there are two (2) periods in this command!_

### Description
Rebuild FireREST. Also rebuild the dependent components if the FireREST major/minor version has changed:

* FireSight
* FireFUSE

You can force the rebuild of dependent components by deleting the version files:

* `rm version-*`

### OPTIONS
If `LGPL2_1=ON` has been set in your environment, then FireREST and it's components will be built with LGPL features such as QR code recognition.

### See Also
* [[Upgrade-FireREST]]
* [[FireREST-Utilities]]


