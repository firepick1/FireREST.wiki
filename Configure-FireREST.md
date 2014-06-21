[[Home]] | [[FireREST-CV]]

### Overview
To customize FireREST, you'll need to provide a custom version of [[config.json]] file. 
This documentation assumes that your current directory is FireREST:

1. `ssh pi@firepick`
1. `cd FireREST`

### Create a custom configuration
1. `mdkir custom`
1. `cp www\firerest\config.json custom\myconfig.json`
1. Edit `custom\myconfig.json` with your favorite editor
1. For more information see [[config.json]]

### Update FireREST configuration
Login to your Raspberry Pi:

1. `fire/config custom/myconfig`
1. Verify your changes
1. `node server/firerest.js`

