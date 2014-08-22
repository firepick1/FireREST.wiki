### CVE Operation
Return current raw camera image.
The returned image is lossy and compressed for best bandwidth usage.
For monitoring, use [[monitor.jpg]] instead of [[camera.jpg]], since
the former provides more information.

* _Example:_ http://firepick:8080/firerest/cv/1/gray/camera.jpg

### HTTP GET
* **MIME:** image/jpeg
* **status 404:** Camera not available

### HTTP POST (recommended)
Support for HTTP POST enables additional use cases such as external
image acquistion and camera-less computer vision testing. For example,
this capability was added to FireREST/FireFUSE in order to leverage
existging _raspistill_ software for camera image acquisition.

* **MIME:** image/jpeg
* **status 404:** Camera not available

### Synchronous, Blocking Requests
By default, FireREST requests use cached results and do not block.
If your application requires and is willing to wait for the latest camera image,
use the [synchronous, blocking](Synchronous-Requests) form of the URL.
Blocking requests monopolize FireREST resources, so use them only when needed.

* _Example:_ http://firepick:8080/firerest/sync/cv/1/gray/camera.jpg

### See Also
* [[FireREST-CV]]
* [[FireREST-CV-PnP]]
* [[camera.jpg]]
* [[output.jpg]]
* [[monitor.jpg]]
* [[Synchronous-Requests]]

