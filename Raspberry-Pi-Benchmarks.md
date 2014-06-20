[[Home]] | [[FireREST-CV]]

### Reference Implementation: Raspberry Pi
In the following, the server part of the URL is omitted.
[Load test results](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-dd-wired.log)
were obtained using the following hardware:

* Raspberry Pi Model B 512MB
* Wired Ethernet
* Raspberry Pi camera
* 16GB 30MB/s SD card, heavily used, but freshly built according to [FireREST instructions](https://github.com/firepick1/FireREST/wiki/Raspberry%20Pi%20Installation)

Response times shown were reported by [siege](http://www.joedog.org/siege-home/):

* _Example:_ siege -b - c 1 -r 100 http://firepick:8080/firerest/cv/1/camera.jpg

### Camera Benchmarks

* `/firerest/cv/1/camera.jpg` 0.07s
* `/firerest/cv/1/monitor.jpg` 0.11s
* `/firerest/cv/1/output.jpg` 0.11s

### CVE Benchmarks
The [calc-offset](https://github.com/firepick1/FireFuse/blob/master/cv/1/gray/cve/calc-offset/firesight.json)
computer vision endpoint shows the performance tradeoffs between the _bgr_ and _gray_ camera profiles.

save.fire:

* `/firerest/cv/1/gray/cve/calc-offset/save.fire` 0.13s
* `/firerest/cv/1/bgr/cve/calc-offset/save.fire` 0.17s

process.fire:

* `/firerest/cv/1/gray/cve/calc-offset/process.fire` 0.12s
* `/firerest/cv/1/bgr/cve/calc-offset/process.fire` 0.19s

### See Also

* [[Performance]]
