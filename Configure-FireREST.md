[[Home]] | [[FireREST-CV]]
### Synopsis
**fire/config** _myconfig.json_

### Description
To customize FireREST, you'll need to provide a custom version of [[config.json]] file. 
This documentation assumes that your current directory is FireREST:

1. `ssh pi@firepick`
1. `cd FireREST`

### Create a custom configuration
You may find it convenient to store all your custom configurations in the same folder,
such as `~/.firerest`:

1. `mdkir ~/.firerest`
1. Copy default configuration to start with:
1. `cp www/firerest/config.json ~/.firerest/myconfig.json`
1. Edit `~/.firerest/myconfig.json` with your favorite editor
1. For more configuration information see [[config.json]]

### Update FireREST configuration
1. `fire/config ~/.firerest/myconfig.json`
1. Verify your changes
1. `node server/firerest.js`

