[[Home]] | [[FireREST-CV]]

### CVE Operation
Return image for operator monitoring. This will either be the current camera image or 
the latest FireSight pipeline output image for the camera.
The returned image is lossy and compressed for best bandwidth usage.

* _Example:_ http://firepick:8080/firerest/cv/1/gray/monitor.jpg

### HTTP GET
* **output:** image/jpeg
* **status 404:** Unknown CVE; pipeline never processed

### See Also
* [[FireREST-CV]]
* [[FireREST-CV-PnP]]
* [[camera.jpg]]
* [[output.jpg]]
* [[monitor.jpg]]

