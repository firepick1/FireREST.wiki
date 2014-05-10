### Reference Implementation: Raspberry Pi
In the following, the server part of the URL is omitted.
Results shown are elapsed time divided by 100 trials as tested by [siege](http://www.joedog.org/siege-home/):

* _Example:_ siege -b - c 1 -r 100 http://firepick:8000/firerest/cv/1/camera.jpg

### Camera Benchmarks

* `/firerest/cv/1/camera.jpg` 0.17s
* `/firerest/cv/1/monitor.jpg` 0.15s
* `/firerest/cv/1/output.jpg` 0.54s

### CVE Benchmarks
The [calc-offset](https://github.com/firepick1/FireFuse/blob/master/cv/1/gray/cve/calc-offset/firesight.json)
computer vision endpoint shows the performance tradeoffs between the _bgr_ and _gray_ camera profiles:
* `/firerest/cv/1/gray/cve/calc-offset/save.json` 0.60s
* `/firerest/cv/1/gray/cve/calc-offset/process.json` 0.68s
* `/firerest/cv/1/bgr/cve/calc-offset/save.json` 0.10s
* `/firerest/cv/1/bgr/cve/calc-offset/process.json` 1.12s
