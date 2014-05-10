### Reference Implementation: Raspberry Pi
In the following, the server part of the URL is omitted.
Results shown are elapsed time divided by 100 trials as tested by _siege_:

* _Example:_ siege -b - c 1 -r 100 http://firepick:8000/firerest/cv/1/camera.jpg

### Supported URLs
The following URLs are currently supported:

* **/firerest/cv/1/camera.jpg** 0.17s
* **/firerest/cv/1/output.jpg** 0.54s
* **/firerest/cv/1/monitor.jpg** 0.15s
* **/firerest/cv/1/gray/cve/calc-offset/save.json** 0.60s
* **/firerest/cv/1/gray/cve/calc-offset/process.json** 0.68s
* **/firerest/cv/1/bgr/cve/calc-offset/save.json** 0.10s
* **/firerest/cv/1/bgr/cve/calc-offset/process.json** 1.12s
