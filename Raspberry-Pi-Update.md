[[Home]] | [[FireREST-CV]]

### Update existing FireREST implementation
Once you have installed a FireREST image, you can update it periodically:

1. `ssh pi@firepick`
1. `cd FireREST`
1. `git pull`
1. `sudo -E ./build`
1. `node server/firerest.js`

Updates are typically quick. 
However, with new major or minor versions will run longer (<30m) as dependencies are built.

### Release Notes

* **0.8.0** Added [synchronous, blocking requests](Synchronous-Requests)
