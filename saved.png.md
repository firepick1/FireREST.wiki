[[Home]] | [[FireREST-CV]]

### CVE Operation
Returns camera image last saved by [[save.fire]] CVE operation.
The saved image is lossless and is available to the CVE FireSight pipeline as "saved.png".

* _Example:_ http://firepick:8080/firerest/cv/1/gray/cve/calc-offset/saved.png

### HTTP GET
* **output:** image/png
* **status 404:** Unknown CVE; image never saved

### See Also
* [[FireREST-CV]]
* [[FireREST-CV-PnP]]

