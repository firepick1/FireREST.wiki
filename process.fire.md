[[Home]] | [[FireREST-CV]]

### CVE Operation
Process current camera image using CVE FireSight pipeline and return 
resulting JSON computer vision data model. 

* _Example:_ http://firepick:8080/firerest/cv/1/gray/cve/calc-offset/process.fire

The latest CVE pipeline output image for a camera is available as [[output.jpg]]:

* _Example:_ http://firepick:8080/firerest/cv/1/output.jpg

### HTTP GET
* **output:** application/json
* **status 404:** Unknown CVE
* **status 500:** Internal application error

### JSON Output
The general JSON output format is described on the [FireSight wiki](https://github.com/firepick1/FireSight/wiki).
Individual CVE's may mandate stage naming standards, etc.

### See Also
* [[FireREST-CV]]
* [[FireREST-CV-PnP]]
* [[output.jpg]]

