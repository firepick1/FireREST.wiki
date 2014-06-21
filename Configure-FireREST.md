[[Home]] | [[FireREST-CV]]

### Overview
To configure FireREST, you'll need to change your [[config.json]] file. 
The easiest way to do this is to create a Git branch for your changes.
This will let you maintain history of your changes while still being able 
to merge in new FireREST releases.

### Create a Git branch named "custom"
1. `git checkout -b custom`

### Customize FireREST
Login to your Raspberry Pi:

1. `ssh pi@firepick`
1. `cd FireREST`
1. Edit config.json with the editor of your choice
1. `git commit -am "my own special customization"`
1. `sudo cp config.json /var/firerest/config.json`
1. Reboot your Pi
1. `cat /var/log/firefuse.log`
1. Verify your changes
1. `node server/firerest.js`


### Update FireREST 
From your custom branch:

1. `git fetch`
1. `git merge origin/master`

